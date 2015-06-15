### Usage

```js
db.on(event, callback)
```

### Examples

```js
var callback = function (attr, doc) {
  // e.g. attr = { name: 'priority, value: 'high' }
  // doc.id() is the UUID of the doc 
};

db.on('attr:create', callback);
db.on('attr:update', callback);
db.on('attr:destroy', callback);
db.on('attr:record', callback);
db.on('doc:create', callback);
db.on('doc:update', callback);
db.on('doc:destroy', callback);
db.on('doc:record', callback);
db.on('col:create', callback);
db.on('col:update', callback);
db.on('col:destroy', callback);
db.on('col:record', callback);
db.on('db:create', callback);
db.on('db:update', callback);
db.on('db:destroy', callback);
db.on('db:record', callback);
```