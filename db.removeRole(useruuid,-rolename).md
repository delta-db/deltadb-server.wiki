### Usage

```js
db.removeRole(useruuid, rolename)
```

### Example

```js
var uuid = DeltaDB.uuid();
db.createUser(uuid, 'myuser', 'secret', 'enabled').then(function () {
  return db.addRole(uuid, 'myrole');
}).then(function () {
  return db.removeRole(uuid);
}).then(function () {
  // user removed from role
});
```