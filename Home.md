# API Reference

Note
---
These API docs define how the API will most likely work in the near future and **NOT** how it currently works. Almost all of the core technology needed to implement these features has already been developed, but there are some small naming and structural differences. For actual details on how the DB currently works, take a look at the tests at test/e2e/index.js and test/spec/client/client.js. Please check back soon for more an up-to-date spec and proper examples and tutorials.


Functions
---
† = Function returns a promise.

α = DeltaDB, Collection & Doc [[extend EventEmitter|Extending-EventEmitter]].

* DeltaDB
  * [[DeltaDB(dbName, host, username, password)|DeltaDB(dbName, host, username, password)]]
  * [[DeltaDB.on(event, callback) α|DeltaDB.on(event, callback)]]
  * [[DeltaDB.uuid()|DeltaDB.uuid()]]
* DB
  * [[db.col(collectionName)|db.col(collectionName)]]
  * TODO: [[db.createUser(uuid, username, password, status) †|db.createUser(uuid, username, password, status)]]
  * TODO: [[db.updateUser(uuid, username, password, status) †|db.updateUser(uuid, username, password, status)]]
  * TODO: [[db.destroyUser(uuid) †|db.destroyUser(uuid)]]
  * TODO: [[db.addRole(userUUID, roleName) †|db.addRole(userUUID, roleName)]]
  * TODO: [[db.removeRole(userUUID, roleName) †|db.removeRole(userUUID, roleName)]]
  * [[db.policy(colName, policy) †|db.policy(colName, policy)]]
  * [[db.on(event, callback) α|db.on(event, callback)]]
  * TODO: [[db.destroy() †|db.destroy()]]
* Collection
  * [[col.doc(obj)|col.doc(obj)]]
  * [[col.get(id) †|col.get(id)]]
  * [[col.all() †|col.all()]]
  * [[col.policy(policy) †|col.policy(policy)]]
  * [[col.on(event, callback) α|col.on(event, callback)]]
  * [[col.destroy() †|col.destroy()]]
  * [[col.find(query) †|col.find(query)]]
* Doc
  * [[doc.set(obj)|doc.set(obj)]]
  * [[doc.save() †|doc.save()]]
  * [[doc.on(event, callback) α|doc.on(event, callback)]]
  * [[doc.destroy() †|doc.destroy()]]
  * [[doc.policy(policy) †|doc.policy(policy)]]
  * [[doc.get()|doc.get()]]
  * [[doc.id()|doc.id()]]
  * [[doc.unset(attrName)|doc.unset(attrName)]]