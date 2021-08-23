# Choices

This is a loose description of how choices work now, what needs to be changed, and suggested improvements as we transition to a new UI.

## Currently
There are a bunch of different moving parts here.

### Brewtils
It starts with the `choices` kwarg of the `@parameter` decorator. The "real" choices definition will be a dictionary, but it's allowed (and common) to pass a string. A string will be parsed according to the grammar defined in `choices.py` and used to construct the "real" choices definition dictionary.

This dictionary will be used to construct a Choices model which will be assigned as the Parameter's choices attribute. Here's a brief discussion of what each Choices attribute means:

* `type`: can be "static", "url", or "command".
  * `static`: The value is expected to be a raw list of literal values
  * `url`: The value is expected to be a URL, choices will be populated by querying it. The response from the query is expected to be a JSON list
  * `command`: The value is expected to describe a way to fetch choices by executing a Beergarden Request on another command of the same System.
* `display`: Can be `select` or `typeahead`. Sets the type of widget that will be displayed on the frontend.
* `strict`: Controls whether a parameter value that is not in the choices list will pass validation. For example, if the choices list is `['a', 'b', 'c']` then attempting to create a Request with value `d` will fail IF `strict` is true. This validation occurs both on the frontend and the backend. This value is also used to determine the `display` value if one is not set by the plugin developer - strict=True will result in a select, strict=False will result in a typeahead.
* `value`: The original value passed to the `@parameter` decorator
* `details`: The parsed dictionary.


More on the value/details:
If we have this definition:

```python
@parameter(
    key="message",
    type="String",
    choices="get_choices_with_argument(key=${index})",
)
```

The "value" will be "get_choices_with_argument(key=${index})" (the "raw" value) but "details" will be this (the "parsed" value, aka what Beergarden actually uses):

```
{'name': 'get_choices_with_argument', 'args': [('key', 'index')]}
```

### UI

The Beergarden UI delegates most of the `choices` work to separate libraries, but there are several things to note.

#### Background
This isn't choices specific, but this is how BG shows the "Make a Request" page.

The `command_view.js` controller defines a function `generateSF`. This will ask the [SchemaForm builder](https://github.com/beer-garden/angular-schema-form-builder) to construct a schema/form combination for a command: `SFBuilderService.build($scope.system, $scope.command);`.

The builder will look at different aspects of the Command definition to make the schema/form. There are "standard" controls that [Angular SchemaForm](http://schemaform.io/), provides. However, Beergarden needed additional function not provided by that library, so the [Addons](https://github.com/beer-garden/angular-schema-form-addons) were developed. This is where the frontend implementation of the dynamic choices lives.

#### Addons
The choices directive is defined in `directives/dynamic-choices.js`, and the two templates that use it are `templates/select.html` and `templates/typeahead.html`.

A ton of the stuff in the directive definition is purely to work with/around how Angular SchemaForm expects to do things. That's not really worth diving into, so instead I'll just say: in the new UI things should populate and validate correctly.

The important parts here are:

`populateTitleMap`: This is called to populate the list of choices - what is shown in the select or typeahead dropdown. This needs to be called whenever any parameter this one depends on changes. Typically this is another parameter, but support was recently added for a self-dependent parameter (#439). This returns a promise that is chained to call either `finalizeTitleMap` (on success) or `handleError` (on failure).
`finalizeTitleMap`: This takes the results of `populateTitleMap` and puts them in the right spot so they actually show up.

One important piece that's annoying: `populateTitleMap` needs to be able to create a Beer-garden Request. Rather than re-implement this logic inside of addons, we expect a specific function, `createRequestWrapper`, to be present on the scope. This will be used to create the actual request.

So to bottom-line: The new choices implementation needs to be able to:
- Watch for changes to any parameter value that's used to construct the choices list
- When that watch fires, either query a URL or create a Beergarden Request using the new values
- When that's done, use the return value to re-populate the list of acceptable choices