### Usage

```js
col.on(event, callback)
```

### Examples

```js
var attrCallback = function (attr, doc) {
  // e.g. attr = { name: 'priority, value: 'high' }
  // doc.id() is the UUID of the doc 
};

col.on('attr:create', attrCallback);
col.on('attr:update', attrCallback);
col.on('attr:destroy', attrCallback);
col.on('attr:record', attrCallback);

var docCallback = function (doc) {
  // doc is the target document
};

col.on('doc:create', docCallback);
col.on('doc:update', docCallback);
col.on('doc:destroy', docCallback);
col.on('doc:record', docCallback);

var colCallback = function (col) {
  // col is the target collection
};

col.on('col:update', colCallback);
col.on('col:destroy', colCallback);
col.on('col:record', colCallback);
```