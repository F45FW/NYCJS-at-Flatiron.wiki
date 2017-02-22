## Installing MongoDB

We are going to "cheat" a little bit.

- Install vagrant
- Install virtualbox
- Install ScotchBox

## SSH into Vagrant Box

```
vagrant ssh
```

Once your in vagrant, we will setup a new project and install the mongodb driver.

Create a new `mongoapp` directory (`/var/www/mongoapp`) this is where our project will live:
```
cd /var/www
mkdir mongoapp
cd mongoapp

# quickly check we are in the right directory
pwd
# should return /var/www/mongoapp
```

Initialize a new npm project and add the `mongodb` dependency:
```
# Initialize a new project inside /var/www/mongoapp
# step through all setps (no need to change the defaults)
npm init

# Edit package.json to add mongodb
vim package.json
```

### package.json
```javascript
{
  "name": "mongoapp",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "dependencies" : {
    "mongodb": "~2.2"
  },
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "ISC"
}
```

Install all the npm modules:
```
npm install
```

If all goes well, you should be all set up.

## Check 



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

  var collection = 'flatiron';
  insertDocuments(db, collection, function() {
    db.close();
  });
});

var insertDocuments = function(db, collection, callback) {
  var collection = db.collection(collection);

  // Insert some documents 
  collection.insertMany([
    {
      "name" : "NoSQL Meetup",
      "date" : new Date('2017-02-22 18:30'),
      "presentations" : ['Redis', 'MongoDB', 'Neo4j Talk'],
      "attendees" : 77
    },
    {
      "artist" : "Calvin Harris",
      "album" : "Motion",
      "song" : "Summer",
      "year" : 2014,
      "length" : {
        "friendly" : "3:43",
        "seconds" : 223
      }
    }
  ], function(err, result) {
    assert.equal(err, null);
    assert.equal(2, result.result.n);
    assert.equal(2, result.ops.length);
    console.log("Inserted 2 documents into the document collection");
    callback(result);
  });
}
```