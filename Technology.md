This page collects thoughts and concepts about the technologies used to build the data models, APIs, back- and frontend of the platform.


## System architecture

* polyglot data storage depending on requirements
* backend is either a node.js cluster or clustered vertex instances
* frontend is a web app designed mostly as single page app using lots of javascript
  * global and local app states designed for immutability
  * component based
  * knockout.js for data binding
  * some form of controller (custom or framework) to manage single components
  * eventing (pub/sub) for controller communication
  * controllers manage lifecycle of components, load data via ajax etc.
* page rendering is done in client side
* client communicates with server via REST-API
* no session data should be maintained at server side to make load balancing very easy
  * request must be self-contained (provide data necessary to complete the request, including auth token)



## Data

+ exchange format between clients and server is json
+ json is validated using json schema


## References

### JS Clientside
* http://singlepageappbook.com/index.html
* http://w2ui.com/web/home
* https://github.com/mroderick/PubSubJS
* https://github.com/hughfdjackson/immutable
* https://github.com/swannodette/mori
* http://amplifyjs.com/api/pubsub/
* http://radio.uxder.com/index.html

### JS Serverside
* https://github.com/mental/webactors

### JS Libraries
* trait.js
  * http://howtonode.org/traitsjs
  * http://static.googleusercontent.com/media/research.google.com/de//pubs/archive/37485.pdf
  * http://soft.vub.ac.be/~tvcutsem/traitsjs/tutorial.html
* in-memory databases
  * http://www.taffydb.com/
  * http://lokijs.org/#/
  * http://entrendipity.github.io/helios.js/

### JSON
* http://json-schema.org/
* http://www.jsonschema.net/
* http://spacetelescope.github.io/understanding-json-schema/basics.html