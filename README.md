# Fast introduction to MongoDB
MongoDB is a document-based database that allows storing data in BSON (a JSON format with additional types such as ISODate, ObjectId, etc.). Due to its structure, we can use nested maps ({"field": 1}) and arrays ([1, 2, "a"], [{"field": "1"}...]).

Usually, MongoDB databases have the following hierarchy: db => collection => document. For enterprise applications, MongoDB has the following hierarchy: server => mongos (router) => shard (database instance) => db => collection => document.

## How to install
There are several ways to use:
- Installation on defined [platform](https://www.mongodb.com/docs/manual/installation/)
- Use in the cloude via [Atlas](https://www.mongodb.com/products/platform/atlas-database)
- Use with docker:
```bash
docker pull mongo
docker run --name mongodb -p 27018:27017 -d mongo # external 27018, internal 27017
# docker run --name mongodb -p 27017:27017 -d mongo
```
- Use with [docker-compose](https://www.mongodb.com/resources/products/compatibilities/docker)

## Differences between MongoDB and SQL-like databases
Basic CRUD operations are similar in MS SQL (and other relational databases) and MongoDB, but there are differences in data structure, data relationships, and the way database schemas are built.

### Database sturcture 
In modern RDBMS (Relational Database Management Systems), we can use JSON data as a column type and, with some limitations, apply this schema. If it were only about storing JSON data, MongoDB would not be necessary, but MongoDB provides a new approach to data storage.

In SQL-like structures, our purpose is to separate different types of data (users and orders, products and addresses, members and chats, etc.) without duplicating it (normalization). If we use nested types, it breaks normalization rules and complicates queries.

MongoDB, on the other hand, was created to effectively work with such data. The main rule is to __merge data that should be together__, even if it leads to duplicated information. It also provides a large number of tools and operators that make it possible to fully manage this data.

Due to MongoDB's structure, one document may have a size of up to 16 MB, while in MS SQL one row may have up to 8060 bytes (larger data types are stored out of row with a 16-byte pointer to the root).

### Database CRUD requests
Basic CRUD requests look like: 
1. find, findOne / select:
    - T-SQL: `SELECT column1, coulmn2 FROM Table1 WHERE column1='value';`
    - MongoDB (find): `db.collection1.find({column1: "value"}, {column1: 1, column2: 1})`
    - MongoDB (findOne): `db.collection1.findOne({column1: "value"}, {column1: 1, column2: 1})`
1.1 select all columns:
    - T-SQL: `SELECT * FROM Table1 WHERE column1='value';`
    - MongoDB: `db.collection1.find({column1: "value"})`
1.2 select all:
    - T-SQL: `SELECT * FROM Table1;`
    - MongoDB: `db.collection1.find({})`

2. insert:
    - T-SQL: `INSERT INTO Table1(column1, column2) VALUES ("value1", "value2"), ("value3", "value4");`
    - MongoDB (insertMany): `db.collection1.insertMany([{"column1": "value1", "column2": "value2"}, {"column1": "value3", "column2": "value4"}])`
    - MongoDB (insertOne): `db.collection1.insertOne({"column1": "value1", "column2": "value2"})`
2.1 insert and return;
    - T-SQL: `INSERT INTO Table1(column1, column2) OUTPUT Inserted.ID VALUES ("value1", "value2"), ("value3", "value4");`
    - MongoDB: result consists inserted_id

3. update:
    - T-SQL: `UPDATE Table1 SET column1='value3' WHERE column1='value4';`
    - MongoDB (updateOne): `db.collection1.updateOne({'column1': "value3"}, {$set: {"column1": "value4"}})` 
    - MongoDB (updateMany): `db.collection1.updateMany({'column1': "value3"}, {$set: {"column1": "value4"}})`
3.1 update and return
    - T-SQL: `UPDATE Table1 SET column1='value3' OUTPUT Updated.* WHERE column1='value4';`
    - MongoDB: `db.collection1.findOneAndUpdate({"column1": "value4"}, {"$set": {"column1": "value3"}})`
 
4. delete:
    - T-SQL: `DELETE Table1 WHERE column1='value1';`
    - MongoDB (deleteMany): `db.collection1.deleteMany({column1: "value1"})`
    - MongoDB (deleteOne): `db.collection1.deleteOne({column1: "value1"})`

4. delete abd return:
    - T-SQL: `DELETE Table1 OUTPUT Deleted.* WHERE column1='value1';`
    - MongoDB: `db.collection1.findOneAndDelete({column1: "value1"})`

### Relations
SQL-like databases have built-in strong relationships between tables and support features like CASCADE DELETE/UPDATE/SET NULL. Due to the philosophy of MongoDB, a weak-relation mechanism is provided, mainly for read operations.

To use it, we can write a query with `aggregate`:
```js
db.collection1.aggregate([
    {
        $lookup: {
            from: "collection2",
            localField: "column2",
            foreignField: "column1"
        }
    },
    {
        $project: {
            column1: 1,
            column2: 1,
            column3: "$collection2.column2"
        }
    }
])
```

Other operations are the developer’s responsibility and depend on how they are implemented. You can see more examples in the main.ipynb or req-examples.md file.

## When to use
In short, we should use MongoDB when: 
- we need to work with semi-structured data;
- data is often used together in most operations;
- there are few update operations on nested data;
- there are no strong relationships between different entities.

We can use MongoDB for the next tasks:
- simple web app (mini shop, healthcare, scheduling);
- IoT (log handling, signal storage, task managment);
- data processing (user request storage to optimize model, loading order information from different sources)

## "Real-world" exmples
There are some "real-world" problems and different ways to solve them using SQL-like databases and MongoDB.

### Signal storage
Sometimes, specific equipment can produce several different signals over a given period of time. In a SQL-like database, you would need to split such signals by type and source, normalize them, and define all possible fields that may appear in tables. For example, for a wind turbine hub, you would store pitch angle and wind speed, while for a wind turbine generator, you would store rotation speed and power over time.

You also need to handle cases where equipment information is already stored in the database, optimize read/write operations, manage outdated data, and sometimes deal with race conditions (e.g., when trying to mark a status as completed after storing the last signal received at a given time).

MongoDB provides a flexible schema that allows storing different types of equipment with different parameters. You can store all signals from a specific piece of equipment for a given time in a single array, without the need to separate them. It also makes filtering and querying more straightforward.

### Online shop
Since most applications work with relational data (e.g., shop-users-orders or patients-hospitals-diagnoses), it can be challenging to implement MongoDB in such systems. However, when designing a relational database for a simple online shop, you often encounter a large number of helper tables for many-to-many relationships.

![simple online shop sql schema](files/dropshop-sql1.png "simple online shop sql schema")

As the application grows and new features are added (such as loyalty programs, discounts, delivery chains, multiple suppliers, etc.), you need to create additional tables, optimize queries, and sometimes rewrite existing code. This can introduce errors in already working functionality or require extending existing CRUD operations with more complex logic.

![online shop become larger, sql schema](files/dropshop-sql2.png "online shop become larger, sql schema")

With MongoDB’s flexible schema and document-oriented structure, you can avoid creating many additional tables by embedding related data directly into documents where it belongs. This reduces the need for multiple joins and can significantly improve read performance.

![simple online shop mongo schema](files/dropshop-mongo1.png "simple online shop mongo schema")

![online shop become larger, mongo schema](files/dropshop-mongo2.png "online shop become larger, mongo schema")

However, this approach also has drawbacks. Updating data in such documents can be more complex (e.g., retrieving data from a source collection, inserting it into a target document, handling cases where the parent document was deleted, etc.).

## Pros
There are several benefits in using MongoDB:
- semi-structured schema (we can storage data without fixed fields in one collection or use nested arrays/maps, but schema can still be predefined);
- scalability (MongoDB is designed for horizontal scaling);
- low entry threshold (basic knowledge of JSON is enough to start);
- fast read-write opperations.

## Cons
- semi-structured schema (beginners may create poorly structured databases);
- weak relations (no automatic updates across related nested data);
- bad SQL habits (using joins in RDBMS is efficient, while heavy use of aggregate and $ operators may increase latency; excessive normalization can reduce MongoDB performance).

## Example
The main.ipynb file contains examples of basic queries that you can experiment with. To start using them, you need to install Python 3 and set up a local environment, or use Google Colab with MongoDB Atlas.

Steps to set up locally:
1. Install Python3 on your [computer](https://www.python.org/downloads/)
2. Navigate to the desired directory, open CMD, PowerShell or Bash and write `python3 -m venv .` to create virtual environment
3. [Activate it](https://docs.python.org/3/library/venv.html#how-venvs-work)
4. Install required packages using `pip3 install -r requirements.txt`
5. Install Jupyter extension on VS Code, OR run `jupyter notebook main.ipynb` in the CLI, select kernel (virtual enviroment) if it is not choosen automatically
6. You can start testing!

Since this example does not include working with Colab and Atlas, here is a guide on how to use them: [click](https://tedspence.com/data-analysis-in-google-colab-with-mongodb-aa1039979397)

In main.ipynb are examples in JS (you can run it in CompasDB or mongosh) and python (you can run it in notebook).

## Usefull links
1. [MongoDB Documentation](https://www.mongodb.com/docs/) (example and references)
2. [MongoDB University](https://learn.mongodb.com/) (free courses, how to use MongoDB)