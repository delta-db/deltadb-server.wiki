### Usage

```js
db.policy(colName, policy)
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

db.policy('mycol', policy).then(function (doc) {
  doc.once('attr:record', function () {
    // policy was recorded
  });
});
```