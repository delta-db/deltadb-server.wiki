### Usage

```js
col.get(id)
```

### Example

```js
var sing = col.doc({ thing: 'sing' });
var play = col.doc({ thing: 'play' });
col.get(sing.id()).then(function (alsoSing) {
  // alsoSing = sing
});
```