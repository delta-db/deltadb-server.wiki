### Usage

```js
db.addRole(userUUID, roleName)
```

### Example

```js
var uuid = DeltaDB.uuid();

db.createUser(uuid, 'myuser', 'secret', 'enabled').then(function () {
  return db.addRole(uuid, 'myrole');
}).then(function () {
  // user added to role
});
```