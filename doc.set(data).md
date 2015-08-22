### Usage

```js
doc.set(data)
```

### Example

```js
doc.set({ thing: 'sing', priority: 'high' }).then(function () {
  return doc.set({ thing: 'play', type: 'fun' });
}).then(function () {
  // doc data = { thing: 'play', priority: 'high', type: 'fun' }
});
```