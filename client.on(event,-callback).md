### Usage

```js
client.on(event, callback)
```

### Examples

```js
var callback = function (attr, doc) {
  // e.g. attr = { name: 'priority, value: 'high' }
  // doc.id() is the UUID of the doc 
};

client.on('attr:create', callback);
client.on('attr:update', callback);
client.on('attr:destroy', callback);
client.on('attr:record', callback);
client.on('doc:create', callback);
client.on('doc:update', callback);
client.on('doc:destroy', callback);
client.on('doc:record', callback);
client.on('col:create', callback);
client.on('col:update', callback);
client.on('col:destroy', callback);
client.on('col:record', callback);
client.on('db:create', callback);
client.on('db:update', callback);
client.on('db:destroy', callback);
client.on('db:record', callback);
```