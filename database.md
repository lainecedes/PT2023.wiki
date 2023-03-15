# Database Structure
A database is a organised structured set of data and information held locally in a system, whether on a pc, or in the cloud, where you can access it in different ways. You can use a database for multiple reasons, like storing user information or deleting it. It’s important to secure databases, to prevent data leaks and sensitive information becoming public.


## SQL and NoSQL

SQL (Structured Query Language) is a programming language for relational databases to access and manipulate data. This database is better for table-based data

NoSQL (Not Only SQL) is a database type that store data differently than SQL databases. They have a variety of data model types, is easy to use and provide more flexibility than SQL databases and is better for unstructured data types like documents or JSON.

## Modelling my database structure with MongoDB

I use MongoDB as my database. This is a NoSQL database which is convienient because I use JSON (Javascript Object Notation) as a data type. MongoDB was recommended for this project because it’s easy to use, and very easy to store your data in documents in collections.

I’ve named my database after my app Radiance, and made a collection named user. 
I’m filtering through people with 3 different filters as a form of accessing data in the database, using `db.collection.find()` and making a new user profile, using `db.collection.insertOne()` to add new data in the database.

<img width="600" alt="Screenshot 2023-03-15 at 20 32 42" src="https://user-images.githubusercontent.com/65594330/225422803-21662507-6ce6-4df1-86b7-ed10fbe855d8.png">

## Users

Each existing person has:
* name
* age
* gender
* skin type
* (favorite) skincare,
* profile image

And each new added profile has:
* name
* age 
* gender
* skin type
* (favorite) skincare

<img width="432" alt="Screenshot 2023-03-15 at 20 33 05" src="https://user-images.githubusercontent.com/65594330/225422788-6de71e90-3726-4d06-98a3-1db1aa9687ee.png">

## Showing data with express-handlebars


