### Usage

```js
doc.on(event, callback)
```

### Examples

```js
var callback = function (attr, doc) {
  // e.g. attr = { name: 'priority, value: 'high' }
  // doc.id() is the UUID of the doc 
};

doc.on('attr:create', callback);
doc.on('attr:update', callback);
doc.on('attr:destroy', callback);
doc.on('attr:record', callback);
doc.on('doc:create', callback);
doc.on('doc:update', callback);
doc.on('doc:destroy', callback);
doc.on('doc:record', callback);
```