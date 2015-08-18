### Usage

```js
doc.on(event, callback)
```

### Examples

```js
var attrCallback = function (attr, doc) {
  // e.g. attr = { name: 'priority, value: 'high' }
  // doc.id() is the UUID of the doc 
};

doc.on('attr:create', attrCallback);
doc.on('attr:update', attrCallback);
doc.on('attr:destroy', attrCallback);
doc.on('attr:record', attrCallback);

var docCallback = function (doc) {
  // doc is the target document
};

doc.on('doc:update', docCallback);
doc.on('doc:destroy', docCallback);
doc.on('doc:record', docCallback);
```