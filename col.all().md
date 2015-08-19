### Usage

```js
col.all()
```

### Example

```js
col.all().then(function (docs) {
  docs.each(function (doc) {
    // doc = next doc in collection
  }).then(function () {
    // done iterating through all docs
  });
});
```