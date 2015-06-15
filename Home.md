# API Reference

Note
---
These API docs define how the API will most likely work in the near future and **NOT** how it currently works. Almost all of the core technology needed to implement these features has already been developed, but there are some small naming and structural differences. For actual details on how the DB currently works, take a look at the tests at test/e2e/index.js and test/spec/client/client.js. Please check back soon for more an up-to-date spec and proper examples and tutorials.


General
---
† = Function returns a promise.


Functions
---
* DeltaDB
  * [[DeltaDB.client(host, username, password)|DeltaDB.client(host, username, password)]]
  * [[DeltaDB.uuid()|DeltaDB.uuid()]]
* Client
  * [[client.db(name)|client.db(name)]]
  * [[client.on(event, callback)|client.on(event, callback)]]
* DB
  * Use or Create DB
  * Destroy DB
* Collections
  * Create Collection
  * Destroy Collection
  * Collection Events
* Docs
  * Create Doc
  * Update Doc
  * Destroy Doc
  * Doc Events
* Events
  * Doc Events
  * Collection Events
  * DB Events
  * Client Events
* Users
  * Create User
  * Destroy User
* Roles
  * Add Role
  * Remove Role
* Policies
  * Set DB Policy
  * Set Collection Policy