> <br /> **Table of Contents** :
>
> *[1. Introduction to MongoDB](#introduction)* <br />
> *[2. Fundamentals of MongoDB](#fundamentals)* <br />
> *[3. CRUD Operations](#crud_operations)* <br />
> *[4. Introduction to Mongoose](#introduction_to_mongoose)* <br />
> *[5. Schema and Models in Mongoose](#schema_and_models)* <br />
> *[6. Create and Insert Documents using Mongoose](#mongoose_create)* <br />
> *[7. Reading Documents using Mongoose](#mongoose_read)* <br />
> *[8. Reading Documents: Comparison Query Operators](#comparison_operators)* <br />
> *[9. Reading Documents: Logical Query Operators](#logical_operators)* <br />
> *[10. Reading Documents: Sorting and Count Query Methods](#sorting_and_count)* <br />
> *[11. Update Documents using Mongoose](#mongoose_update)* <br />
> *[12. Delete Documents using Mongoose](#mongoose_delete)* <br />
> *[13. Mongoose Built-in Validation](#builtin_validation)* <br />
> *[14. Mongoose Custom Validation](#custom_validation)* <br />
> *[15. Mongoose Custom Validation: validator npm](#validator_npm)* <br />
> <br />

<br />
<br />

# 1. Introduction to MongoDB <a id="introduction"></a>

## SQL vs NoSQL

| Sr. No. | SQL (e.g. MySQL) | NoSQL (e.g. MongoDB) |
| --- | --- | --- |
| 1 | RDBMS is a relational database management system and works on a relational database. | It is a non-relational, document-oriented database management system and works on a document-based database. |
| 2 | It stores data in the form of entities as tables. | MongoDB stores data in the form of documents. |
| 3 | It uses SQL to query the database. | It uses the MongoDB Query Language (MQL), where queries are written as JSON-like documents. |
| 4 | It stores data in tables which have columns and rows. | It stores data in collections which have documents and fields. |

<br />

![Collections, documents and fields](./images/mongodb_img_0.png "Collections, documents and fields")

**Note** : The image above is only for illustration. It has missing closing quotes after the `ObjectId` value and `symp`, and a real `ObjectId` is a 24-character hexadecimal string.

<br />

## Issues of JSON for MongoDB

There are several issues that make JSON less than ideal for usage inside of a database:

- JSON is a **text-based format**, and text parsing is very slow.
- JSON only supports a **limited number of basic data types**.

In order to make MongoDB JSON-first, but still high-performance and general-purpose, **BSON** was invented to bridge the gap: a binary representation to store data in JSON format, optimized for speed, space, and flexibility.

<br />

## What is BSON?

**BSON** simply stands for **"Binary JSON"**, and that's exactly what it was invented to be. BSON's binary structure encodes type and length information, which allows it to be parsed much more quickly.

<br />

## Does MongoDB use BSON or JSON?

MongoDB stores data in **BSON** format both internally and over the network.

**Ref** : [*JSON and BSON*](https://www.mongodb.com/json-and-bson)

<br />

## JSON vs BSON

| Sr. No. | Point | JSON | BSON |
| --- | --- | --- | --- |
| 1 | **Type** | Standard file format. | Binary format. |
| 2 | **Speed** | Comparatively less fast. | Faster. |
| 3 | **Space** | Consumes comparatively less space. | More space is consumed. |
| 4 | **Usage** | Transmission of data. | Storage of data. |
| 5 | **Encoding and decoding technique** | Encoded as plain text (UTF-8). | Encoded as binary, which is faster to encode and decode. |
| 6 | **Characteristic** | Key-value pairs only, used for transmission of data. | Lightweight, fast and traversable. |
| 7 | **Parse** | Human-readable, but the text must be parsed before a program can use it, which is slower. | Not human-readable, but it is easy and fast for machines to parse and generate. |

**Ref** : [*JSON vs BSON*](https://www.educba.com/json-vs-bson/)

<br />
<br />

# 2. Fundamentals of MongoDB <a id="fundamentals"></a>

## Show databases

The below command shows the available Mongo databases in our system which have at least one collection.

```javascript
> show dbs
admin   0.000GB
config  0.000GB
local   0.000GB
```

<br />

## Switching to your database

The below command is used to switch to a specific database. If it is not present, MongoDB still switches to it, but the database is only **created when you first store data** in it.

```javascript
> use thapatechnical
switched to db thapatechnical
```

<br />

## Check active database

The below command shows the current active database. If no database has been selected, it simply shows `test` in the console.

```javascript
> db
thapatechnical
```

or

```javascript
> db
test
```

<br />

## Check collections in active database

The below command shows the list of collections in the current active database.

```javascript
> show collections
thapadata
```

<br />
<br />

# 3. CRUD Operations <a id="crud_operations"></a>

## Create Operations

### Creating a collection and inserting a single document

The below command will create a collection in the current database and insert only one document with an automatically generated unique ID.

```javascript
> db.thapadata.insertOne({name:"ReactJS", type:"Front End", videos:80, active:true})
{
        "acknowledged" : true,
        "insertedId" : ObjectId("60afd86c868d48e8b4e7e3eb")
}
```

### Creating a collection and inserting multiple documents

The below command will create a collection in the current database and insert multiple documents with automatically generated unique IDs.

```javascript
> db.thapadata.insertMany([{name:"MongoDB", type:"Database", videos:5, active:true}, {name:"NodeJS", type:"Back End", videos:40, active:true}])
{
        "acknowledged" : true,
        "insertedIds" : [
                ObjectId("60afe2095f2f7704e6dbdf6d"),
                ObjectId("60afe2095f2f7704e6dbdf6e")
        ]
}
```

<br />

## Read Operations

**Syntax** : `db.collection.find(query, projection)`

### Show documents present in a collection

The below command will show the list of documents present in a collection of the active database.

```javascript
> db.thapadata.find()
{ "_id" : ObjectId("60afe2095f2f7704e6dbdf6d"), "name" : "MongoDB", "type" : "Database", "videos" : 5, "active" : true }
{ "_id" : ObjectId("60afe2095f2f7704e6dbdf6e"), "name" : "NodeJS", "type" : "Back End", "videos" : 40, "active" : true }
{ "_id" : ObjectId("60afe6945f2f7704e6dbdf6f"), "name" : "ReactJS", "type" : "Front End", "videos" : 80, "active" : true }
```

### Show documents in pretty format

The below command will show the list of documents present in a collection in pretty format.

```javascript
> db.thapadata.find().pretty()
{
        "_id" : ObjectId("60afe2095f2f7704e6dbdf6d"),
        "name" : "MongoDB",
        "type" : "Database",
        "videos" : 5,
        "active" : true
}
{
        "_id" : ObjectId("60afe2095f2f7704e6dbdf6e"),
        "name" : "NodeJS",
        "type" : "Back End",
        "videos" : 40,
        "active" : true
}
{
        "_id" : ObjectId("60afe6945f2f7704e6dbdf6f"),
        "name" : "ReactJS",
        "type" : "Front End",
        "videos" : 80,
        "active" : true
}
```

### Search documents by a specific value, e.g. "MongoDB"

The below command will show the documents that match the query, else blank/null.

```javascript
> db.thapadata.find({name:"MongoDB"})
{ "_id" : ObjectId("60afe2095f2f7704e6dbdf6d"), "name" : "MongoDB", "type" : "Database", "videos" : 5, "active" : true }
```

### Return only a specific field, e.g. `name`

The below command will show only the specified field of the documents that match the query, else blank/null.

```javascript
> db.thapadata.find({name:"MongoDB"}, {name:1})
{ "_id" : ObjectId("60afe2095f2f7704e6dbdf6d"), "name" : "MongoDB" }
```

### Return only a specific field, without the `_id` field

The below command will show only the specified field, without the `_id` field, if the query matched, else blank/null.

```javascript
> db.thapadata.find({name:"MongoDB"}, {_id:0, name:1})
{ "name" : "MongoDB" }
```

### Search only the first matching document, e.g. `active:true`

The below command will show only the first document that matches the query, else blank/null.

```javascript
> db.thapadata.find({active:true}).limit(1)
{ "_id" : ObjectId("60afe2095f2f7704e6dbdf6d"), "name" : "MongoDB", "type" : "Database", "videos" : 5, "active" : true }
```

If you pass `0` to `limit()`, it means no limit, so it will show all the matching documents present inside the collection.

**Or** there is another method :

```javascript
> db.thapadata.findOne({active:true})
{
        "_id" : ObjectId("60afe2095f2f7704e6dbdf6d"),
        "name" : "MongoDB",
        "type" : "Database",
        "videos" : 5,
        "active" : true
}
```

### Search documents by skipping 1 result

The below command will show the documents by skipping the first result.

```javascript
> db.thapadata.find({active:true}).limit(1).skip(1)
{ "_id" : ObjectId("60afe2095f2f7704e6dbdf6e"), "name" : "NodeJS", "type" : "Back End", "videos" : 40, "active" : true }
```

<br />

## Update Operations

**Syntax** :

- **To update one** : `db.collection_name.updateOne(<filter>, <update>)`
- **To update many** : `db.collection_name.updateMany(<filter>, <update>)`

### Update only one document

The below command will update fields of a single document in the present collection. The `$set` operator replaces the value of a field with the specified value.

```javascript
> db.thapadata.updateOne({name:"JavaScript"}, {$set: {type:"Full Stack"}})
{ "acknowledged" : true, "matchedCount" : 1, "modifiedCount" : 1 }
```

### Update multiple documents

The below command will update fields of multiple documents in the present collection.

```javascript
> db.thapadata.updateMany({type:"Front End"}, {$set: {active:false}})
{ "acknowledged" : true, "matchedCount" : 2, "modifiedCount" : 2 }
```

<br />

## Delete Operations

**Syntax** : `db.collection_name.deleteMany(deletion_criteria)`

### Delete matching documents

The below command will delete the documents that match the criteria from the present collection.

```javascript
> db.thapadata.deleteMany({type:"Full Stack"})
{ "acknowledged" : true, "deletedCount" : 1 }
```

### Delete all documents

**Remember** : if we pass empty deletion criteria, it will delete each and every document from the present collection.

```javascript
> db.thapadata.deleteMany({})
{ "acknowledged" : true, "deletedCount" : 3 }
```

<br />
<br />

# 4. Introduction to Mongoose <a id="introduction_to_mongoose"></a>

## What is Mongoose?

**Mongoose** is an **Object Data Modelling (ODM)** library for MongoDB and Node.js. It manages relationships between data, provides schema validation, and is used to translate between objects in code and the representation of those objects in MongoDB.

<br />

![Object mapping between Node and MongoDB via Mongoose](./images/mongodb_img_1.png "Object mapping between Node and MongoDB via Mongoose")

<br />

Mongoose provides an abstraction layer on top of MongoDB that eliminates the need to use named collections.

**Ref** : [*Introduction to Mongoose for MongoDB*](https://medium.com/free-code-camp/introduction-to-mongoose-for-mongodb-d2a7aa593c57)

<br />

## Install Mongoose

The following command is used to install the `mongoose` npm package in your node application.

```bash
npm i mongoose
```

<br />

## Create a connection to your MongoDB

The following code is used to make a connection from your node application to your MongoDB server.

```javascript
const mongoose = require("mongoose");

mongoose.connect("mongodb://localhost:27017/thapatech", {useNewUrlParser:true, useUnifiedTopology:true})
.then(() => console.log("Connection successful..."))
.catch((err) => console.log(err));
```

**Note** : The code in these notes was written for **Mongoose 5**. From Mongoose 6 onwards, `useNewUrlParser` and `useUnifiedTopology` are no longer needed.

<br />
<br />

# 5. Schema and Models in Mongoose <a id="schema_and_models"></a>

## Defining a Schema

A Mongoose **schema** defines the structure of the document, i.e. default values, validators, etc. The following code shows how we can define the structure of our document for Mongoose.

```javascript
const playlistSchema = new mongoose.Schema({
    name: {
        type: String,
        required: true
    },
    ctype: String,
    videos: Number,
    author: String,
    active: Boolean,
    date: {
        type: Date,
        default: Date.now
    }
})
```

<br />

## Mongoose Model

A Mongoose **model** is a wrapper on the Mongoose schema. A Mongoose schema defines the structure of the document, default values, validators, etc., whereas a Mongoose model provides an interface to the database for creating, querying, updating, deleting records, etc.

```javascript
const Playlist = mongoose.model("Playlist", playlistSchema);
```

**Note** : The name that we have passed to the `mongoose.model` function, i.e. `Playlist`, will automatically be converted into `playlists` (lowercase and plural) as the collection name in the MongoDB database.

<br />
<br />

# 6. Create and Insert Documents using Mongoose <a id="mongoose_create"></a>

## Create and insert a single document

The following code will create a new document inside MongoDB.

```javascript
const nodePlaylist = new Playlist({
    name: "Node JS",
    ctype: "Back End",
    videos: 50,
    author: "Thapa Technical",
    active: true
})

const result = await nodePlaylist.save();
```

<br />

## Create and insert multiple documents

The following code will create new documents inside MongoDB. Here `jsPlaylist` and `mongoPlaylist` are created in the same way as the two documents shown.

```javascript
const mongoosePlaylist = new Playlist({
    name: "Mongoose JS",
    ctype: "Database",
    videos: 4,
    author: "Thapa Technical",
    active: true
})

const expressPlaylist = new Playlist({
    name: "Express JS",
    ctype: "Back End",
    videos: 20,
    author: "Thapa Technical",
    active: true
})

const result = await Playlist.insertMany([jsPlaylist, mongoPlaylist, mongoosePlaylist, expressPlaylist]);
console.log(result);
```

<br />
<br />

# 7. Reading Documents using Mongoose <a id="mongoose_read"></a>

The following code will read the documents inside MongoDB.

```javascript
const result = await Playlist.find({name:"React JS"}).select({name:1});
console.log(result);
```

<br />
<br />

# 8. Reading Documents: Comparison Query Operators <a id="comparison_operators"></a>

For comparison of different BSON type values, see the specified BSON comparison order.

| Name | Description |
| --- | --- |
| `$eq` | Matches values that are equal to a specified value. |
| `$gt` | Matches values that are greater than a specified value. |
| `$gte` | Matches values that are greater than or equal to a specified value. |
| `$in` | Matches any of the values specified in an array. |
| `$lt` | Matches values that are less than a specified value. |
| `$lte` | Matches values that are less than or equal to a specified value. |
| `$ne` | Matches all values that are not equal to a specified value. |
| `$nin` | Matches none of the values specified in an array. |

<br />

## $gt

**Syntax** : `{ field: { $gt: value } }`

```javascript
const result = await Playlist.find({videos: {$gt:50}});
console.log(result);
```

<br />

## $in

**Syntax** : `{ field: { $in: [<value1>, <value2>, ... <valueN>] } }`

```javascript
const result = await Playlist.find({ctype: {$in:["Back End", "Front End"]}});
console.log(result);
```

<br />
<br />

# 9. Reading Documents: Logical Query Operators <a id="logical_operators"></a>

| Name | Description |
| --- | --- |
| [`$and`](https://docs.mongodb.com/manual/reference/operator/query/and/) | Joins query clauses with a logical `AND`, returns all documents that match the conditions of both clauses. |
| [`$not`](https://docs.mongodb.com/manual/reference/operator/query/not/) | Inverts the effect of a query expression and returns documents that do not match the query expression. |
| [`$nor`](https://docs.mongodb.com/manual/reference/operator/query/nor/) | Joins query clauses with a logical `NOR`, returns all documents that fail to match both clauses. |
| [`$or`](https://docs.mongodb.com/manual/reference/operator/query/or/) | Joins query clauses with a logical `OR`, returns all documents that match the conditions of either clause. |

<br />

## $or

The `$or` operator performs a logical `OR` operation on an array of two or more expressions and selects the documents that satisfy **at least one** of the expressions.

**Syntax** : `{ $or: [ { <expression1> }, { <expression2> }, ... , { <expressionN> } ] }`

```javascript
const result = await Playlist.find(
    {$or:[{ctype:"Back End"}, {active:true}]}
);
console.log(result);
```

<br />

## $and

The `$and` operator performs a logical `AND` operation on an array of one or more expressions and selects the documents that satisfy **all** the expressions in the array.

**Syntax** : `{ $and: [ { <expression1> }, { <expression2> }, ... , { <expressionN> } ] }`

```javascript
const result = await Playlist.find(
    {$and:[{ctype:"Back End"}, {author:"Thapa Technical"}]}
);
console.log(result);
```

<br />

## $nor

The `$nor` operator performs a logical `NOR` operation on an array of one or more query expressions and selects the documents that **fail all** the query expressions in the array.

```javascript
const result = await Playlist.find(
    {$nor:[{ctype:"Back End"}, {ctype:"Front End"}]}
);
console.log(result);
```

<br />

## $not

The `$not` operator performs a logical `NOT` operation on the specified operator expression and selects the documents that **do not match** it. This includes documents that do not contain the field.

```javascript
const result = await Playlist.find(
    {videos: {$not: {$gte:20}}}
);
console.log(result);
```

<br />
<br />

# 10. Reading Documents: Sorting and Count Query Methods <a id="sorting_and_count"></a>

## Count number of documents

The following code is used to count the number of matching documents present in the current collection.

```javascript
const result = await Playlist.find(
    {videos: {$not: {$gte:20}}}
)
.countDocuments();
console.log(result);
```

<br />

## Sort

[`$sort`](https://docs.mongodb.com/manual/reference/operator/aggregation/sort/) takes a document that specifies the field(s) to sort by and the respective sort order. The sort order can have one of the following values:

| Value | Description |
| --- | --- |
| `1` | Sort ascending. |
| `-1` | Sort descending. |
| `{ $meta: "textScore" }` | Sort by the computed `textScore` metadata in descending order. |

```javascript
const result = await Playlist
    .find({author:"Thapa Technical"})
    .select({name:1})
    .sort({name:-1})
console.log(result);
```

<br />
<br />

# 11. Update Documents using Mongoose <a id="mongoose_update"></a>

## updateOne(filter, update, options)

The below code will update fields of a single document in the present collection. The `$set` operator replaces the value of a field with the specified value.

```javascript
const result = await Playlist.updateOne({_id:"60b3bab16f4ec81ff8718a7d"}, {
    $set : {name: "Javascript"}
});
console.log(result);
```

**Output** :

```javascript
{ n: 1, nModified: 0, ok: 1 }
```

Here `n` is the number of matched documents. `nModified: 0` means the document already had that value, so nothing was changed. From Mongoose 6 onwards these are named `matchedCount` and `modifiedCount`.

<br />

## findByIdAndUpdate(id, update, options)

The below code will find a document by its id and update the fields of that document in the present collection. In the options parameter :

- `useFindAndModify: false` avoids a deprecation warning in Mongoose 5. From Mongoose 6 onwards this option is removed and not needed.
- `new: true` is used to return the modified document rather than the original one in the output.

```javascript
const result = await Playlist.findByIdAndUpdate(
    {_id:"60b3bab16f4ec81ff8718a7d"},
    {$set : {name: "Javascript Thapa"}},
    {useFindAndModify: false, new: true}
);
console.log(result);
```

**Output** :

```javascript
{
  _id: 60b3bab16f4ec81ff8718a7d,
  name: 'Javascript Thapa',
  ctype: 'Front End',
  videos: 150,
  author: 'Thapa Technical',
  active: true,
  date: 2021-05-30T16:17:53.306Z,
  __v: 0
}
```

<br />
<br />

# 12. Delete Documents using Mongoose <a id="mongoose_delete"></a>

## deleteOne()

The below code will delete the document in the present collection.

```javascript
const result = await Playlist.deleteOne(
    {_id: "60b3bab16f4ec81ff8718a7d"}
);
console.log(result);
```

**Output** :

```javascript
{ n: 1, ok: 1, deletedCount: 1 }
```

<br />

## findByIdAndDelete()

The below code will first find the document by its id and then delete it from the present collection. The deleted document is returned in the output.

```javascript
const result = await Playlist.findByIdAndDelete(
    {_id: "60b3b59e28bc633ae4f77d6d"}
);
console.log(result);
```

**Output** :

```javascript
{
  _id: 60b3b59e28bc633ae4f77d6d,
  name: 'Node JS',
  ctype: 'Back End',
  videos: 50,
  author: 'Thapa Technical',
  active: true,
  date: 2021-05-30T15:56:14.979Z,
  __v: 0
}
```

<br />
<br />

# 13. Mongoose Built-in Validation <a id="builtin_validation"></a>

## unique

The `unique` option is **not a validator**, it's a convenient helper for building MongoDB unique indexes.

```javascript
const playlistSchema = new mongoose.Schema({
    name: {
        type: String,
        required: true,
        unique: true
    }
})
```

<br />

## lowercase

The `lowercase` option only works for strings, and converts the value of the field to lowercase.

```javascript
const playlistSchema = new mongoose.Schema({
    name: {
        type: String,
        required: true,
        unique: true,
        lowercase: true
    }
})
```

<br />

## trim

The `trim` option only works for strings, and removes the leading and trailing spaces from the string.

```javascript
const playlistSchema = new mongoose.Schema({
    name: {
        type: String,
        required: true,
        unique: true,
        lowercase: true,
        trim: true
    }
})
```

<br />

## minlength

The `minlength` option sets the minimum required length for the input value of your field. The second element in the array provides a custom error message.

```javascript
const playlistSchema = new mongoose.Schema({
    name: {
        type: String,
        required: true,
        unique: true,
        lowercase: true,
        trim: true,
        minlength: [2, "minimum 2 letters allowed"]
    }
})
```

<br />

## enum

The `enum` option takes an array, and only allows input values that are present in that array.

```javascript
ctype: {
    type: String,
    required: true,
    enum: ["frontend", "backend", "database"]
}
```

<br />
<br />

# 14. Mongoose Custom Validation <a id="custom_validation"></a>

The `validate()` function is used to add custom validation for the values of the document's fields.

```javascript
videos: {
    type: Number,
    validate(value){
        if(value < 0){
            throw new Error("Video(s) count should not be negative");
        }
    }
}
```

<br />
<br />

# 15. Mongoose Custom Validation: validator npm <a id="validator_npm"></a>

The `validator` library validates and sanitizes **strings only**. It can be installed using :

```bash
npm i validator
```

```javascript
const validator = require("validator");

const playlistSchema = new mongoose.Schema({
    email: {
        type: String,
        required: true,
        unique: true,
        validate(value){
            if(!validator.isEmail(value)){
                throw new Error("Email is invalid");
            }
        }
    }
})
```

<br />

**Ref** : [*JSON and BSON*](https://www.mongodb.com/json-and-bson) | [*BSON Spec*](http://bsonspec.org/) | [*JSON vs BSON*](https://www.educba.com/json-vs-bson/) | [*Introduction to Mongoose*](https://medium.com/free-code-camp/introduction-to-mongoose-for-mongodb-d2a7aa593c57)

---
