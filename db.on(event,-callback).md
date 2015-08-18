### Usage

```js
db.on(event, callback)
```

### Examples

```js

var attrCallback = function (attr, doc) {
  // e.g. attr = { name: 'priority, value: 'high' }
  // doc.id() is the UUID of the doc 
};

db.on('attr:create', attrCallback);
db.on('attr:update', attrCallback);
db.on('attr:destroy', attrCallback);
db.on('attr:record', attrCallback);

var docCallback = function (doc) {
  // doc is the target document
};

db.on('doc:create', docCallback);
db.on('doc:update', docCallback);
db.on('doc:destroy', docCallback);
db.on('doc:record', docCallback);

var colCallback = function (col) {
  // col is the target collection
};

db.on('col:create', colCallback);
db.on('col:update', colCallback);
db.on('col:destroy', colCallback);
db.on('col:record', colCallback);

var dbCallback = function (db) {
  // db is the target database
};

db.on('db:update', dbCallback);
db.on('db:destroy', dbCallback);
db.on('db:record', dbCallback);
```