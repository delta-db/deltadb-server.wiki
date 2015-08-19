### Usage

```js
doc.id()
```

### Example

```js
var doc = col.doc({ foo: 'bar'});
doc.save().then(function () {
  var id = doc.id(); // auto generated UUID
});
```