### Usage

```js
doc.policy(policy)
```

### Example

```js
doc.policy().then(function (theDoc) {
  theDoc.on('attr:record', function () {
    // policy was recorded
  });
});
```