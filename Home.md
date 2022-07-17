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

##### INSERT statement
used to insert data into tables

##### UPDATE statement
allows you to renew existing data of your tables

##### DELETE statement
with DELETE, you can specify precisely what you would like to be removed

- functions similarly to the TRUNCATE statement
TRUNCATE vs. DELETE
TRUNCATE allows us to remove all the records contained in a table

### Data Control Language (DCL)
##### GRANT and REVOKE statements
allow us to manage the rights users have in a database
##### REVOKE clause
used to revoke permissions and privileges of database users

```
REVOKE type_of_permission ON database_name.table_name FROM ‘username’@’localhost’
```


#### Homework 
```
create table Addressbook
(regist_no integer not null,
 name varchar(128) not null,
 address varchar(256) not null,
 tel_no char(10),
 mail_address char(20),
 primary key (regist_no));
```

#### SELECT

[[https://github.com/guanqin-123/TeachingForSQL/blob/main/SELECT.png|width=800px]]

#### 2.1 HOMEWORK 
```
SELECT product_name, regist_date
 FROM product 
where regist_date > '2009-4-28'
```
#### 2.2 HOMEWORK 

- (1) 未有价格的 商品 
- (2) 有价格的 商品
- （3） 有名称的商品

#### 2.3 HOMEWORK
```
SELECT sale_price, purchase_price 
FROM product
WHERE (sale_price - purchase_price) >= 500

----

SELECT sale_price, purchase_price 
FROM product
WHERE NOT (sale_price - purchase_price) < 500

```
#### 2.4 HOMEWORK
```
SELECT product_name, product_type, (sale_price*0.9 - purchase_price) AS profit
FROM product
WHERE profit >100

```
#### 2.5 HOMEWORK
GROUP BY 在最后

#### 2.6 HOMEWORK

```
SELECT product_type, SUM(sale_price), SUM(purchase_price)
FROM product
WHERE SUM(sale_price) > SUM(purchase_price)*1.5

```

#### 2.7 HOMEWORK

ORDER BY register_date DESE

#### 3. VIEW points


[[https://github.com/guanqin-123/TeachingForSQL/blob/main/VIEW.png|width=800px]]


#### 3.3 HOMEWORK

```
SELECT product_id, product_name, product_type,sale_price, AVG(sale_price)
FROM product
ORDER BY product_id

```

#### 3.4 HOMEWORK
```
CREATE VIEW AvgPriceByType(product_id, product_name, product_type,sale_price, AVG(sale_price))
AS
SELECT product_id, product_name, product_type,sale_price, AVG(sale_price)
  FROM product,
  WHERE sale_price = (SELECT AVG(sale_price)
```
#### 3.5 HOMEWORK YES

#### 3.6 HOMEWORK 
- 购买价格不含有 500, 2800, 5000 的两列表格，含有NULL数据
- 购买价格不含有 500, 2800, 5000 的两列表格， 且均有价格

#### 3.7 HOMEWORK 

SELECT COUNT(CASE WHEN sale_price<=1000 THEN sale_price ELSE NULL end)AS low_price,
    COUNT(CASE WHEN sale_price >1000 THEN sale_price<=3000 ELSE sale_price else null end) AS mid_price,
    COUNT(CASE WHEN sale_price>3000 THEN sale_price ELSE null end) as high_price 
FROM product;



