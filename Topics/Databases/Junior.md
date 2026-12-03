# Databases Junior Interview Questions

Understand how relational databases organize data, enforce rules, and answer basic queries.

## Question 001

### Question
What is a database management system?

### Answer
A DBMS is software that stores data and provides controlled access to it: querying, updating, concurrency control, recovery after crashes, and security. Examples include PostgreSQL, SQL Server, MySQL, SQLite, and MongoDB. Applications talk to it instead of managing files directly.

## Question 002

### Question
What is a relational database?

### Answer
It stores data in tables of rows and columns, where each table represents a relation. Relationships between tables are expressed by matching key values, and data is queried with SQL. The schema defines column types and constraints in advance.

## Question 003

### Question
What is a primary key?

### Answer
A column or set of columns that uniquely identifies each row and cannot be null. A table has at most one primary key. It can be a natural key such as an ISBN or a surrogate key such as an auto-incremented integer or UUID.

## Question 004

### Question
What is a foreign key?

### Answer
A column whose values must match a primary or unique key in another table, or be null if allowed. It enforces referential integrity: you cannot insert an order for a customer that does not exist. `ON DELETE CASCADE` or `RESTRICT` define what happens when the referenced row is deleted.

## Question 005

### Question
What are common constraint types?

### Answer
`PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`, `CHECK`, and `DEFAULT`. For example, `CHECK (price >= 0)` rejects negative prices. Constraints enforce rules in the database itself, so every application writing to it follows them.

## Question 006

### Question
What is a one-to-many relationship, and how is it modeled?

### Answer
One row in a parent table relates to many rows in a child table, such as one customer with many orders. The child table holds a foreign key to the parent. The foreign key goes on the "many" side.

## Question 007

### Question
How do you model a many-to-many relationship?

### Answer
Use a junction table holding foreign keys to both tables, such as `StudentCourse(StudentId, CourseId)`. The pair is usually the primary key. The junction table can also store relationship attributes like enrollment date or grade.

## Question 008

### Question
What is normalization?

### Answer
Organizing tables to reduce redundancy and update anomalies by placing each fact in one place. If a customer's address is copied into every order row, changing it requires updating many rows and risks inconsistency. Normalization splits such data into separate related tables.

## Question 009

### Question
What is first normal form?

### Answer
Each column holds atomic values and there are no repeating groups. Storing `"red,green,blue"` in one column or having `Phone1`, `Phone2`, `Phone3` columns violates 1NF. Use a separate table with one row per value instead.

## Question 010

### Question
What are second and third normal forms?

### Answer
2NF requires 1NF and that every non-key column depends on the whole primary key, not part of a composite key. 3NF additionally requires that non-key columns do not depend on other non-key columns. In `Orders(OrderId, CustomerId, CustomerCity)`, city depends on customer, so it belongs in `Customers`.

## Question 011

### Question
What is an index?

### Answer
A separate structure, usually a B-tree, that lets the database find rows by column values without scanning the whole table. It speeds up lookups, joins, and sorting on indexed columns. Each index costs storage and slows inserts, updates, and deletes because it must be maintained.

## Question 012

### Question
What is a transaction?

### Answer
A sequence of operations executed as one unit: either all changes are committed or none are. Transferring money debits one account and credits another in one transaction so a failure never leaves money missing. `BEGIN`, `COMMIT`, and `ROLLBACK` control it.

## Question 013

### Question
What does ACID stand for?

### Answer
Atomicity: all or nothing. Consistency: transactions move the database between states satisfying its constraints. Isolation: concurrent transactions do not see each other's intermediate states, to a degree set by the isolation level. Durability: committed data survives crashes.

## Question 014

### Question
What is the difference between `DELETE`, `TRUNCATE`, and `DROP`?

### Answer
`DELETE` removes selected rows, can use `WHERE`, fires row triggers, and is fully logged. `TRUNCATE` removes all rows quickly by deallocating storage and usually resets identity values. `DROP` removes the table itself with its structure. Transaction behavior of `TRUNCATE` differs between products.

## Question 015

### Question
What is `NULL` in SQL, and why is `NULL = NULL` not true?

### Answer
`NULL` represents an unknown or missing value. Comparisons with `NULL` yield `UNKNOWN`, not true or false, so `WHERE col = NULL` matches nothing. Use `IS NULL` or `IS NOT NULL`, and remember that `COUNT(col)` skips nulls while `COUNT(*)` counts rows.

## Question 016

### Question
What is the difference between `INNER JOIN` and `LEFT JOIN`?

### Answer
`INNER JOIN` returns only rows with matches in both tables. `LEFT JOIN` returns all rows from the left table and nulls for right-side columns when no match exists. To find customers without orders, use `LEFT JOIN Orders` and filter `WHERE Orders.Id IS NULL`.

## Question 017

### Question
What is the difference between `WHERE` and `HAVING`?

### Answer
`WHERE` filters rows before grouping; `HAVING` filters groups after aggregation. To find customers with more than five orders, group by customer and use `HAVING COUNT(*) > 5`. Put non-aggregate filters in `WHERE` so fewer rows are grouped.

## Question 018

### Question
What is SQL injection, and how do you prevent it?

### Answer
It happens when user input is concatenated into SQL text, letting an attacker change the query, for example with `' OR '1'='1`. Prevent it with parameterized queries or prepared statements so input is sent as data. Escaping by hand is error-prone; least-privilege accounts limit the damage.

## Question 019

### Question
What is the difference between SQL and NoSQL databases?

### Answer
Relational databases use fixed schemas, joins, and typically strong transactional guarantees. NoSQL is a broad group including document, key-value, wide-column, and graph databases that favor flexible schemas, specific access patterns, or horizontal scaling. Many NoSQL systems now support transactions, and many SQL systems store JSON.

## Question 020

### Question
What is a view?

### Answer
A named stored query that behaves like a virtual table. It simplifies complex queries, hides columns, or exposes a stable interface over changing tables. An ordinary view stores no data; a materialized view stores results and must be refreshed.

## Question 021

### Question
What is a stored procedure?

### Answer
A named program stored in the database, executed with parameters. It can encapsulate business operations, reduce round trips, and limit permissions to the procedure rather than tables. Logic in procedures is harder to version, test, and port between database products.

## Question 022

### Question
What is a surrogate key, and why might you use one?

### Answer
An artificial identifier with no business meaning, such as an identity integer or UUID. It stays stable when business attributes change, such as a customer's email, and keeps foreign keys small. Still add unique constraints on natural keys that must not repeat.

## Question 023

### Question
What is a backup, and why test restores?

### Answer
A copy of the database that can recreate it after data loss, corruption, or mistakes. A backup is useful only if it can be restored within the required time. Regularly restore to a test environment and verify the data, because unnoticed backup failures are common.

## Question 024

### Question
What does `GROUP BY` do?

### Answer
It groups rows with equal values in the specified columns so aggregates such as `COUNT`, `SUM`, and `AVG` are computed per group. Every selected non-aggregated column must be in the `GROUP BY` clause in standard SQL. `SELECT category, COUNT(*) FROM Products GROUP BY category` counts products per category.

## Question 025

### Question
What is a schema in a database?

### Answer
The structure of the database: tables, columns, types, constraints, indexes, and views. In some products, such as PostgreSQL and SQL Server, a schema is also a namespace grouping objects, like `sales.Orders`. Schema changes should be managed with versioned migration scripts.
