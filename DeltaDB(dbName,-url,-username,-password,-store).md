### Usage

```js
DeltaDB(dbName [, url ] [, username, password ] [, store])
```
If url is omitted then the DB will be local-only and not sync with a remote DB.

### Examples

```js
var db = new DeltaDB('mydb', 'https://example.com');
```

```js
var db = new DeltaDB('mydb', 'https://example.com', 'myusername', 'mypassword');
```