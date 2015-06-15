### Usage

```js
db.createUser(username, password [, status, uuid])
```

### Example

```js
db.createUser('myuser', 'secret', 'enabled').then(function () {
  // user created
});
```