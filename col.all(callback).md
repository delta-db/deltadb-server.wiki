### Usage

```js
col.all(callback)
```

### Example

```js
col.all(function (doc) {
  // doc = next doc in collection
}).then(function () {
  // done iterating through all docs
});
```