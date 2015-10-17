### Usage

```js
DeltaDB(dbName[, url])
```
If url is omitted then the DB will be local-only and not sync with a remote DB.

### Examples

```js
var db = new DeltaDB('mydb', 'https://example.com');
```