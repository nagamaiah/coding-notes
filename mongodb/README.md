# MongoDB

Document modeling, queries, indexes, and MongoDB operations.

## Quick reference
- Model around access patterns; embed or reference intentionally.
- Index measured query patterns and inspect plans with `explain()`.
- Use least-privilege users and TLS for remote connections.

## Notes

MongoDB stores BSON documents in collections within databases. Embed bounded data read together; reference independently changing or unbounded relationships.

```javascript
db.users.find({ active: true }).limit(20)
db.users.createIndex({ email: 1 }, { unique: true })
db.users.updateOne({ _id: id }, { $set: { active: false } })
```

Do not expose a database port publicly without network and identity controls.

## Documentation
- [https://www.mongodb.com/docs/](https://www.mongodb.com/docs/)

> Check the linked documentation for the version used by your project; framework commands and behavior may change between releases.

## Original notes (retained)

> Consolidated from the original note. Existing details and examples are retained; some older commands may be version-specific. Credential values have been replaced with dummy placeholders.

### MongoDB terminology (DATABASE -> COLLECTION -> DOCUMENTS -> FIELDS)
| MySQL       | MongoDB                |
| ----------- | ---------------------- |
| Database    | Database               |
| Table       | Collection             |
| Row         | Document               |
| Column      | Field                  |
| SQL         | MongoDB Query Language |
| Primary Key | `_id`                  |

1. Collection
    A collection is  a group of documents.
    Collection don't enforce a fixed schema, allowing documents to have different fields.
2. Documents
    A document is a basic unit of data in MongoDB, stored in a JSON-like format(BSON)
    Documents contain key-value pairs, where each key is a field and value is data.
    JSON is a text document. BSON is a structured binary file.
    BSON is the binary-encoded format MongoDB used to store data.
    BSON preserves or understands exact data type information.
    BSON supports:
        ObjectId
        Date
        Binary
        Decimal128
        Int32
        Int64
        Regular Expression
        Timestamp
        MinKey
        MaxKey
3. MongoDB's data types (String, Int32, Int64, Double, Decimal128, ObjectId, Date, Array, Embedded Document)

----------------------------------------------------------------------------------------------
### Mongoose gives you:
Schema
Models
Validation
Type casting
Middleware/hooks
Query helpers
Relationships/population
Easier CRUD operations

-----------------------------------------------------------------------------------------------
### intall mongodb in ubuntu
    1. Import the GPG Key
    curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc | sudo gpg --dearmor -o /usr/share/keyrings/mongodb-server-8.0.gpg

    2. Add the Repository
    echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg ] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list

    3. Install MongoDB Packages
    sudo apt update
    sudo apt install -y mongodb-org

    4. Manage the MongoDB Service
    sudo systemctl start mongod => to start
    sudo systemctl enable mongod => to enable
    sudo systemctl status mongod => to check status

    sudo systemctl disable mongod => to disble
    sudo systemctl stop mongod => to stop

### Connect to the Database using shell or terminal
    mongosh (run in the terminal)
    show dbs; (to show all databases)
    use testdb; (database automatically created and switched)
    show collections; (to show all tables)
    db.createCollection("users")
    db.projects.insertOne({ title: "test title" })  -- Insert a document to save the database
    db.dropDatabase() -- To drop current database
    db.users.drop(); -- To drop users collections
    mongosh "mongodb://localhost:27017/mydb" --eval "db.projects.drop()"  (Directly from terminal. Delete a collection mydb database)
    mongosh "mongodb://localhost:27017" --eval "show dbs;"

-----------------------------------------------------------------------------------------------
### MongoDB Compass - mongodb client (GUI)
### 1. Download the official .deb package from website
    MongoDB Compass Download (GUI)
    https://www.mongodb.com/try/download/compass

### 2. Install the package
    sudo dpkg -i mongodb-compass_1.49.15_amd64.deb

### 3. Launch it from your terminal or desktop applications menu
    mongodb-compass

### Connect to a Cloud Database (MongoDB Atlas)
    mongodb+srv://<username>:<password>@cluster0.abcde.mongodb.net/
    mongosh "mongodb+srv://clustersep2026.hvnx3oh.mongodb.net/" --apiVersion 1 --username nagamaiah63_db_user

-----------------------------------------------------------------------------------------------
### MongoDB Shell commands
    1. create and switch to your database using
        use my_database

    2. Create (Insert Documents) -- https://www.mongodb.com/docs/manual/reference/method/db.collection.insertOne
        db.users.insertOne({ name: "Alice", age: 25, role: "admin" })
        db.users.insertMany([
        { name: "Bob", age: 30, role: "user" },
        { name: "Charlie", age: 35, role: "user" }
        ])

    3. Read (Query Documents) -- https://www.mongodb.com/docs/manual/reference/method/db.collection.find
        find() Selects documents in a collection or view and returns a cursor to the selected documents.
        Although similar to the find() method, findOne() returns a document rather than a cursor.
        db.collection.find(query, projection, options)
        db.collection.findOne(query, projection, options)
        db.users.find()
        db.users.find({ role: "user" })
        db.users.find({ age: { $gt: 28 } })
        db.users.find().pretty()
        projection : Specifies the fields to return in the documents that match the query filter
        The _id field is included in the returned documents by default unless you explicitly specify _id: 0 in the projection to suppress the field.

        db.collection.findOneAndUpdate( filter, update, options ) -- changes selected fields.
        db.collection.findOneAndReplace( filter, replacement, options ) -- replaces the entire document with the new document.
        db.collection.findOneAndDelete( filter, options )

    4. Update (Modify Documents) -- https://www.mongodb.com/docs/manual/reference/method/db.collection.update
        db.users.updateOne({ name: "Alice" }, { $set: { age: 26 } })
        db.users.updateMany({ role: "user" }, { $set: { status: "active" } })

    5. Delete (Remove Documents)
        db.users.deleteOne({ name: "Alice" })
        db.users.deleteMany({ role: "user" })
        db.users.deleteMany({}) -- Wipe all documents in a collection

    6. To get documents count in a collection
        db.users.countDocuments() -- count all documents
        db.users.countDocuments({ age: 25 }) -- count documents with filter

    7. Indexes on collections
        db.collection.createIndex(keys, options, commitQuorum) -- Creates indexes on collections.
        db.collection.createIndexes( [ keyPatterns ], options, commitQuorum ) -- Creates one or more indexes on a collection.
        db.collection.getIndexes()
        db.collection.dropIndexes() -- Drops the specified index or indexes (except the index on the _id field and the last remaining shard key index) from a collection.

    8. To get distinct document
        db.collection.distinct(field, query, options) -- https://www.mongodb.com/docs/drivers/node/current/crud/query/distinct/
                                                         https://www.mongodb.com/docs/manual/reference/method/db.collection.distinct


-----------------------------------------------------------------------------------------------
### MongoDB Nodejs connect using Mongodb driver(MongoClient)

Install MongoDB's Node.js driver:
npm install mongodb

import { MongoClient } from "mongodb";

const uri = "mongodb://localhost:27017";

const client = new MongoClient(uri);

async function main() {
    await client.connect();

    console.log("MongoDB connected!");

    const db = client.db("myapp");

    const users = db.collection("users");

    await users.insertOne({
        name: "Nagamaiah",
        age: 30
    });

    const data = await users.find().toArray();

    console.log(data);

    await client.close();
}

main();


-----------------------------------------------------------------------------------------------
### MongoDB Nodejs connect using mongoose driver(mongoose.connect())

Install mongoose module
npm install mongoose

Connect db
import mongoose from "mongoose";
await mongoose.connect("mongodb://localhost:27017/myapp");
console.log("MongoDB connected!");


------------------------------------------------------------------------------------------------
### Nodejs Mongoose Schema

A Schema defines the structure of your MongoDB documents from your application's point of view.
