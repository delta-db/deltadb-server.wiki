### Usage

```js
doc.id()
```

### Example

```js
var doc = col.doc({ foo: 'bar'});
doc.save().then(function () {
  doc.id(); // auto generated UUID
});
```