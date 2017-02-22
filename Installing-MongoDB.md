## Installing MongoDB

We are going to "cheat" a little bit.

- Install vagrant
- Install virtualbox
- Install ScotchBox



## Setup a New Node Project

- SSH into vagrant
- Create a new directory `/var/www/mongoapp`
- Initialize a new npm project `npm init`
- Add `mongodb` as a dependency in package.json
- Install modules via `npm install`

```
vagrant ssh

# Once inside vagrant:
cd /var/www
mkdir mongoapp
cd mongoapp

# quick check: are we in the right directory?
# run `pwd` and make sure it returns /var/www/mongoapp
pwd

# Initialize a new project
# step through all steps (no need to change the defaults)
npm init

# edit package.json and add the mongodb dependency:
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

Finally install all the npm modules
```
npm install
```

## Create Simple App to Insert Documents

We will create a simple app to insert a few mongo documents.

Inside `/var/www/mongoapp` create a new file `app.js`:

```
vim app.js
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

## Running our App

```
node app.js
```

If everything was installed successfully, we should see a simple response:
```
vagrant@scotchbox:/var/www/mongoapp$ node app.js

Connected correctly to server
Inserted 2 documents into the document collection
```

## View Mongo Documents via Console

We successfully 