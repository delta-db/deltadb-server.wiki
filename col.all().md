### Usage

```js
col.all()
```

### Example

```js
doc.set({ thing: 'sing', priority: 'high' });
doc.set({ thing: 'play', type: 'fun' });

col.all().then(function (docs) {
  docs.each(function (doc) {
    // doc = next doc in collection
  }).then(function () {
    // done iterating through all docs
  });
});


// doc now = { thing: 'play', priority: 'high', type: 'fun' }
```