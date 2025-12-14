               Report on Setting Up and Performing CRUD Operations Using SQLite
1. Objective

The objective of this task is to set up a simple SQL database on a local system, create a table, insert sample data, perform CRUD (Create, Read, Update, Delete) operations, and understand how CRUD works in a relational database using SQLite.

2. Database Selection

For this task, SQLite was chosen because:

It is lightweight and serverless

It does not require installation of a separate database server

It is ideal for learning and small-scale applications

The database file used is:
students.db

3. Database Setup

SQLite was accessed directly from the terminal using the following command:

sqlite3 students.db


This command creates the database file (if it does not exist) and opens the SQLite interactive shell.

4. Table Creation

A table named students was created with the following structure:

CREATE TABLE students (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT,
    age INTEGER,
    email TEXT
);

Explanation

id → Unique identifier for each student (auto-incremented)

name → Student name

age → Student age

email → Student email address

5. CRUD Operations
5.1 Create (Insert Data)

Sample data was inserted into the table using:

INSERT INTO students (name, age, email)
VALUES ('Anandhan', 22, 'anandhan@gmail.com');


This operation adds a new record to the database.

5.2 Read (Retrieve Data)

To view the stored data, the following query was executed:

SELECT * FROM students;


This command retrieves all records from the students table.

6. Screenshot Evidence

7. Explanation of CRUD in SQLite

Create: Inserts new records into a table using INSERT

Read: Retrieves data using SELECT

Update: Modifies existing records using UPDATE

Delete: Removes records using DELETE

CRUD operations form the foundation of all database-driven applications, enabling data storage, retrieval, modification, and removal in a structured manner.

8. Conclusion

In this task, a simple SQLite database was successfully created and managed locally. A table was designed, sample data was inserted, and data was retrieved using SQL queries. This exercise demonstrates the practical use of CRUD operations and highlights how SQLite can be efficiently used without additional configuration or server setup.

