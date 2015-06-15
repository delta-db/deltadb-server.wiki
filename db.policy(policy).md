### Usage

```js
db.policy(policy)
```

### Example

```js
var policy = {
  col: {
    create: 'arole',
    read: ['arole', 'brole'],
    update: 'arole'
    destroy: 'arole'
  },
  
  attrs: {
    thing: {
      create: 'arole',
      read: ['arole', 'brole'],
      update: 'arole'
      destroy: 'arole'
    }
  }
};

db.policy(policy).then(function () {
  // policy set
});
```