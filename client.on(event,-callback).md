### Usage

```js
client.on(event, callback)
```

### Examples

```js
var attrCallback = function (attr, doc) {
  // e.g. attr = { name: 'priority, value: 'high' }
  // doc.id() is the UUID of the doc 
};

client.on('attr:create', attrCallback);
client.on('attr:update', attrCallback);
client.on('attr:destroy', attrCallback);
client.on('attr:record', attrCallback);

var docCallback = function (doc) {
  // doc is the target document
};

client.on('doc:create', docCallback);
client.on('doc:update', docCallback);
client.on('doc:destroy', docCallback);
client.on('doc:record', docCallback);

var colCallback = function (col) {
  // col is the target collection
};

client.on('col:create', colCallback);
client.on('col:update', colCallback);
client.on('col:destroy', colCallback);
client.on('col:record', colCallback);

var dbCallback = function (db) {
  // db is the target database
};

client.on('db:create', dbCallback);
client.on('db:update', dbCallback);
client.on('db:destroy', dbCallback);
client.on('db:record', dbCallback);
```