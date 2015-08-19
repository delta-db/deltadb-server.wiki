### Overview

Note: DeltaDB, DB, Collection & Doc extend [[EventEmitter|https://nodejs.org/api/events.html]].

### Example

```js
DeltaDB.on('db:record', function () {
  // DB created remotely
});

DeltaDB.removeAllListeners('db:record');
```