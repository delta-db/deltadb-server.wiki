### Usage

```js
doc.unset(attrName)
```

### Example

```js
doc.set({ thing: 'sing', priority: 'high' });
doc.unset('thing');
var obj = doc.get(); // obj = { priority: 'high' }
```