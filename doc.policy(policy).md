### Usage

```js
doc.policy(policy)
```

### Example

```js
var policy = {
  col: {
    create: 'arole',
    read: ['arole', 'brole'],
    update: 'arole',
    destroy: 'arole'
  },

  attrs: {
    thing: {
      create: 'arole',
      read: ['arole', 'brole'],
      update: 'arole',
      destroy: 'arole'
    }
  }
};

doc.policy(policy).then(function (theDoc) {
  // theDoc = doc
  theDoc.once('attr:record', function () {
    // policy was recorded
  });
});
```