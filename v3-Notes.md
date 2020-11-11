# Notes
This page is going to be very loosely organized. I figured this was probably better than 100 sticky notes all over the place :smile:

## Things that were in v2 that won't be in v3 (at least to start)
* Users / Roles / Permissions
* Event Publishing (to rabbit, mongo)


TODOS:
* The event handlers need `event.error is False` checks so they don't generate their own errors
* Error logging from the http entry point is being eaten


* We could probably get remove `RequestTemplate` as a top-level model. The only real difference with a `Request` is that it's a subset of fields, and that's something we could handle at serialization time.
* I really want to remove the `System` reference from the `Command` model. We have to jump through a lot of hoops to make that work correctly and it's bad. If we do this we need to remove the commands HTTP endpoint, which we wanted to do anyway (but keep the page on the UI - that's useful to people).
* v1 User api allows for /api/v1/users/id OR /api/v1/users/name. This is silly and confusing, we should only support the id in v2.
* It'd be nice to add $BG_PLUGIN_PATH/vendor to the PYTHONPATH environment variable for local plugins automatically.
* We should look into what happens when events are replayed or sent out of order to parents/children

Do we ever use the actual values for the brewtils Events enum? If so they shouldn't be modified from v2 -> v3.

We need to figure out how to query regarding namespaces. Specifically, we need to decide what the behavior should be if a query does not include a namespace query parameter. Does that mean that the namespace field should be empty (as in, return the query result across ALL namespaces) or should we default the namespace query parameter to the garden default?


If a request has a parent that a particular garden does not know about it should be treated as a top-level request.


---------

Stuff to put in the upgrade guide:
- Local plugin logging: streams are not captured by default anymore
- Local plugin: only entry point is required in beer.conf
- PUBLISH_HOSTNAME config change
- Explain all the removed stuff (event publishing, users/roles/login)
- You need a static site server (nginx)