## Installing MongoDB

We are going to "cheat" a little bit.

- Install vagrant
- Install virtualbox
- Install ScotchBox

## Setup MongoDB

Ssh into vagrant
```
vagrant ssh
```

### app.js

```javascript
var MongoClient = require('mongodb').MongoClient
  , assert = require('assert');

// Connection URL 
var db = 'meetup';
var url = 'mongodb://localhost:27017/' + db;

// Use connect method to connect to the Server 
MongoClient.connect(url, function(err, db) {
  assert.equal(null, err);
  console.log("Connected correctly to server");
 
  insertDocuments(db, 'flatiron', function() {
    db.close();
  });
});

var insertDocuments = function(db, collection, callback) {
  var collection = db.collection(collection);

  // Insert some documents 
  collection.insertMany([
    {a : 1},
    {a : 2},
    {a : 3}
  ], function(err, result) {
    assert.equal(err, null);
    assert.equal(3, result.result.n);
    assert.equal(3, result.ops.length);
    console.log("Inserted 3 documents into the document collection");
    callback(result);
  });
}
```