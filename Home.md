# Databases and SQL for Data Science

## week 1
### Intro to DB
- A database is a repository or logically coherent collection of data with some inherent meaning
- Typically comes with functionality for adding, modifying and querying data
- SQL(Structured Query Language) is commonly used for accessing data in relational database
- A relational database stores data in a tabular format - i.e. in rows and columns. But not all types of databases use the tabular format
- RDBMS : Relational Database Management System
- 5 basic SQL queries : CREATE, INSERT, SELECT, UPDATE, DELETE

### DB instance on Cloud
- The advantages of using cloud DB : Ease of Use and Management, Scalability, Disaster Recovery
- DB services are logical abstractions for managing workloads in a DB
- An instance of the cloud DB operates as a service that handles all application requests to work with the data in any of the DBs managed by that instance
- The DB service instance is the target of the connection requests from applications

### Basic SQL
- DDL (Data Definition Languge ; Define, change, drop) vs DML (Data Manipulation Language; Read, modify) 
- Create a Table: With Entity name and attributes ; primary key(unique), foreign key(reference to primary key of other table)
- Create TABLE Statement : DDL statement
>```
> drop table COUNTRY;
> create table COUNTRY (
>     ID integer PRIMARY KEY NOT NULL,
>     CCODE char(2),
>     NAME varchar(60)
>     PRIMARY KEY(ID)
>     );

- SELECT Statement : DML query, its output is called the Result Set

> `select COLUMN1, COLUMN2, ... from TABLE1 ;`

> `select ID, NAME from COUNTRY ;`

> `select * from COUNTRY ;`

> `select * from COUNTRY where ID < 5 ;`

> `select * from COUNTRY where CCODE = 'CA'; `
