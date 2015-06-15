### Usage

```js
db.updateUser(username, password [, status, uuid])
```

### Example

```js
db.updateUser('myuser', 'secret', 'enabled').then(function () {
  // user updated
});
```