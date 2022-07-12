Welcome to the TeachingForSQL wiki!

# SQL: Course Notes

### Data Definition Language (DDL)

##### SQL’s syntax
- comprises several types of statements that allow you to perform various commands and operations
- a set of statements that allow the user to define or modify data structures and objects, such as tables.

##### CREATE statement
used for creating entire databases and database objects as tables
```
CREATE object_type object_name;
CREATE TABLE object_name (column_name data_type);
# e.g.,
CREATE TABLE sales (purchase_number INT);
CREATE DATABASE shop;
```
##### ALTER statement
used when altering existing objects
- ADD
- REMOVE
- RENAME

##### DROP statement
used for deleting a database object
```
DROP object_type object_name;
```

##### RENAME statement
allows you to rename an object
```
RENAME object_type object_name TO new_object_name;
```
##### TRUNCATE statement
instead of deleting an entire table through DROP, we can also remove its
data and continue to have the table as an object in the database
```
TRUNCATE object_type object_name;
```

### Data Manipulation Language (DML)
-  statements allow us to manipulate the data in the tables of a database

##### SELECT statement
used to retrieve data from database objects, like tables

```
SELECT * FROM sales;
```