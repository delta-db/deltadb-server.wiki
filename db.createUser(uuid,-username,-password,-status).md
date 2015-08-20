### Usage

```js
db.createUser(uuid, username, password [, status])
```

### Example

```js
var uuid = DeltaDB.uuid();

db.createUser(uuid, 'myuser', 'secret', 'enabled').then(function (doc) {
  doc.once('attr:record', function () {
    // user was recorded
  });
});
```