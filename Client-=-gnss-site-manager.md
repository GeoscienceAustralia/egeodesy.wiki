The client is written using:
* AngularJS 2
* Typescript
  * With typings to create typescript wrappers for Javascript

# Typings

We had to modify `service_worker_api`.  Here are some details to using [Typings](https://github.com/typings/typings):

## To install initially

1. Locate - most likely in [https://github.com/DefinitelyTyped/DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped) - use `find file` function on the source tab
2. Install and save to the project's `typings.json` file with
    typings install dt~service-worker-api --global --save
3. After modification when you want to use your (forked) version.  See for example [https://github.com/GeoscienceAustralia/DefinitelyTyped/commit/5922786dcbe798fd2295ae94f682f953f45f044e](https://github.com/GeoscienceAustralia/DefinitelyTyped/commit/5922786dcbe798fd2295ae94f682f953f45f044e).

    a. Edit `typings.json` file and add a line such as
        "service_worker_api": "github:GeoscienceAustralia/DefinitelyTyped/service_worker_api/service_worker_api.d.ts#5922786dcbe798fd2295    ae94f682f953f45f044e",
        # id:repository path#SHA

    b. `typings uninstall service-worker-api --global`

    c. `typings install`

# GULP

## Debugging

I first attempted to use https://github.com/s-a/iron-node and it seemed promising but seemed to hang.  It allows an interactive debugger session just like the Chrome or Firefox development tools.

* See [[my attempt at using iron-node]].  