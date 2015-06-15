### Usage

```js
col.on(event, callback)
```

### Examples

```js
var callback = function (attr, doc) {
  // e.g. attr = { name: 'priority, value: 'high' }
  // doc.id() is the UUID of the doc 
};

col.on('attr:create', callback);
col.on('attr:update', callback);
col.on('attr:destroy', callback);
col.on('attr:record', callback);
col.on('doc:create', callback);
col.on('doc:update', callback);
col.on('doc:destroy', callback);
col.on('doc:record', callback);
col.on('col:create', callback);
col.on('col:update', callback);
col.on('col:destroy', callback);
col.on('col:record', callback);
```