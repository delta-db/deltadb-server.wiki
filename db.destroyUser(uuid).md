### Usage

```js
db.destroyUser(uuid)
```

### Example

```js
var uuid = DeltaDB.uuid();

db.createUser(uuid, 'myuser', 'secret', 'enabled').then(function () {
  return db.destroyUser(uuid);
}).then(function (doc) {
  doc.once('attr:record', function () {
    // user destroyed
  });
});
```