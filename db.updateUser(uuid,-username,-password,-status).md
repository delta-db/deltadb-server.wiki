### Usage

```js
db.updateUser(uuid, username, password [, status])
```

### Example

```js
var uuid = DeltaDB.uuid();
db.createUser(uuid, 'myuser', 'secret', 'enabled').then(function () {
  return db.updateUser(uuid, 'myuser', 'secret', 'disabled');
}).then(function () {
  // user updated
});
```