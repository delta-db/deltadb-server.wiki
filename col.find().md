### Usage

```js
col.find(query)
```

### Example

```js
var query = [
  ['age', '>', '20'],
  'and', ['name', '!=', 'chris'],
  'and', [
    ['city', '=', '"Seattle"'],
    'or', ['city', '=', '"New York"']
  ]
];

col.find(query).then(function (docs) {
  docs.each(function (doc) {
    // doc = next doc matching query
  }).then(function () {
    // done iterating through all found docs
  });
});
```