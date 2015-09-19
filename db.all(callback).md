### Usage

```js
db.all(callback)
```

### Example

```js
db.all(function (col) {
  // col = next collection in db
}).then(function () {
  // done iterating through all collections
});
```