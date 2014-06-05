This page collects thoughts and concepts about the technologies used to build the data models, APIs, back- and frontend of the platform.

## General
* page rendering is done in client side
* backend exposes webservices and REST API to the clients
* a minimum amount (none at best) of session data should be maintained at server side to make load balancing very easy
  * request must be self-contained (provide data necessary to complete the request, including auth token)

## Technologies
* [virtually] all code (backend and frontend) written in Javascript
* code is documented using jsdoc (and jsdoc website is built by build system)
* code is unit tested with mocha
* [[koa | http://koajs.com/]] seems to be a very promising framework for the backend. It leverages
ES 6 generators as explained [[here|http://blog.stevensanderson.com/2013/12/21/experiments-with-koa-and-javascript-generators/]]
* build management

  [[gulp.js|http://gulpjs.com/]] is used as the projects build system. Build scripts are standard Javascript such that just anythings is possible. Gulps stream-based approach promotes nodes philosophy of data flow handling and it makes the scripts very comprehensible. Instead of writing shell scripts for the repetitive tasks, gulp tasks will be used.
* data exchange format clients and server is JSON
  * JSON is validated using JSON schema
* data models are mostly document oriented BUT polyglot data storage depending on requirements




### Webapp client

* the frontend is a web app designed mostly as single page app using lots of Javascript
  * global and local app states designed for immutability
  * component based
  * knockout.js for data binding
  * domain specific models encapsulate data and domain logic
  * eventing (pub/sub) for component communication
  * controllers manage lifecycle of components, load data via ajax etc.
* application context
  * is a global object
  * manages the global appstate (persistent trie)
  * provides support for pub/sub eventing
* domain specific models (DSM)
  * either stateless or local, mutable state
  * provide initializer (constructor) to initialize from given state
  * provide semantically meaningful operations to operate on that state
  * by convention provides *getters and setters* for public attributes of the state
  * state is [optionally] observable (using knockout.js) (which works transparently because of getter/setter
  * can be extended with
    * synchronization of local state to global appstate and vice versa
    * to be appcontext aware (have access to global, immutable app state)

* UI-Components
  * have an underlying DSM
  * are connected to DSM via data-binding (knockout.js and custom bindings)



## Tutorials, Libraries & External References

* https://github.com/terryweiss/docstrap

### JS Clientside
* http://singlepageappbook.com/index.html
* http://w2ui.com/web/home
* http://radio.uxder.com/index.html


### JS Libraries
* http://microjs.com/#
* https://github.com/mental/webactors
* https://github.com/mroderick/PubSubJS
* https://github.com/hughfdjackson/immutable
* https://github.com/swannodette/mori
* http://amplifyjs.com/api/pubsub/
* https://github.com/eligrey/FileSaver.js
* trait.js
  * http://howtonode.org/traitsjs
  * http://static.googleusercontent.com/media/research.google.com/de//pubs/archive/37485.pdf
  * http://soft.vub.ac.be/~tvcutsem/traitsjs/tutorial.html
* in-memory databases
  * http://www.taffydb.com/
  * http://lokijs.org/#/
  * http://entrendipity.github.io/helios.js/
* knockout.js
  * https://www.npmjs.org/package/knockout-combinators
  * https://www.npmjs.org/package/knockout-popup-template
  * https://www.npmjs.org/package/ko-stream
  * https://github.com/sunesimonsen/knockout.autocomplete
  * https://www.npmjs.org/package/knockout-template-helper
  * https://www.npmjs.org/package/knockout-dragdrop
  * https://www.npmjs.org/package/knockout-d3-line-graph
  * https://github.com/rniemeyer/knockout-delegatedEvents/
  * http://www.knockmeout.net/2011/04/utility-functions-in-knockoutjs.html
  * http://blog.stevensanderson.com/2013/12/03/knockout-projections-a-plugin-for-efficient-observable-array-transformations/

### Gulp
* http://blog.nodejitsu.com/npmawesome-9-gulp-plugins/
* https://github.com/chevex/yargs
* http://cameronspear.com/blog/handling-sync-tasks-with-gulp-js/
* http://schickling.me/synchronous-tasks-gulp/
* https://github.com/bennidi/medium/wiki/Technology

### Node.js
* http://blog.nodejitsu.com/keep-a-nodejs-server-up-with-forever/
* https://github.com/substack/node-browserify

### NPM
* http://howtonode.org/managing-module-dependencies
* http://blog.nodejitsu.com/package-dependencies-done-right/
* http://blog.nodejitsu.com/npm-cheatsheet/

### JSON
* http://json-schema.org/
* http://www.jsonschema.net/
* http://spacetelescope.github.io/understanding-json-schema/basics.html
* https://groups.google.com/forum/#!topic/json-schema/9vBdgkBGlV4
* https://github.com/daffl/jquery.dform
* https://github.com/joshfire/jsonform/wiki