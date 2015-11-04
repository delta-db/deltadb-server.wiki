### Usage

```js
doc.destroy([name])
```

### Example

```js
doc.destroy().then(function () {
  // doc destroyed
});

doc.destroy('priority').then(function () {
  // priority attribute destroyed
});
```