# SQL Junior Interview Questions

Question-answer interview preparation file for SQL at Junior level.

## Question 001

### Question
What is SQL?

### Answer
SQL stands for Structured Query Language. It is a declarative language: with a query such as `SELECT name FROM customers WHERE active = 1`, you describe the result you want, and the database's optimizer chooses how to find it — which indexes to use, in what order to join tables, and how to sort. SQL also defines tables and constraints (DDL: `CREATE`, `ALTER`, `DROP`), changes data (DML: `INSERT`, `UPDATE`, `DELETE`), and controls access (`GRANT`, `REVOKE`). The language is standardized by ISO, but every engine — PostgreSQL, SQL Server, MySQL, Oracle, SQLite — has its own dialect and extensions, so details like row limiting, date functions, and identity columns differ. A common beginner mistake is thinking procedurally, row by row, instead of in terms of sets.

## Question 002

### Question
What is a relational database?

### Answer
A relational database stores data in tables with rows and columns, based on the relational model proposed by E. F. Codd. Tables can be related through keys, usually primary keys that identify rows and foreign keys that reference them, so data about customers and their orders lives in separate tables connected by `customer_id`. The database enforces structure through data types and constraints, supports transactions with ACID guarantees, and lets you combine data with joins at query time instead of duplicating it. Examples are PostgreSQL, SQL Server, MySQL, Oracle, and SQLite. Relational databases are a strong default for business data where consistency matters; alternatives such as document, key-value, or graph stores trade some of these guarantees for other strengths like flexible schemas or horizontal scaling.

## Question 003

### Question
What is a table?

### Answer
A table is a structured collection of rows with a defined set of columns. Each row represents one record — one customer, one order, one payment — and each column holds one attribute with a declared data type. The table definition also carries constraints such as a primary key, foreign keys, `NOT NULL`, `UNIQUE`, and `CHECK`, which the database enforces on every write. In relational theory rows have no inherent order, so a query must use `ORDER BY` when order matters; the physical storage order is an implementation detail. A well-designed table describes one kind of thing: mixing unrelated facts, such as customer data and product data in one table, leads to duplication and update anomalies that normalization aims to prevent.

## Question 004

### Question
What is a row?

### Answer
A row is one record in a table: a set of values, one for each column, that together describe a single instance of what the table models. In an order-lines table, one row can represent one product on an order, so an order with three different products can span three rows. Rows are identified by the primary key rather than by position, because the database does not guarantee any physical order. Rows are created with `INSERT`, modified with `UPDATE`, and removed with `DELETE`, and every change must satisfy the table's constraints. Thinking about what exactly one row represents — the "grain" of the table — is one of the most useful design habits, because it determines keys, aggregation behavior, and how joins multiply rows.

## Question 005

### Question
What is a column?

### Answer
A column defines one attribute of a table and has a data type, such as `INTEGER`, `VARCHAR(100)`, `DECIMAL(10,2)`, `DATE`, or `BOOLEAN`. The type restricts which values can be stored and determines how comparisons, sorting, and arithmetic behave — for example, dates compare chronologically while text compares by collation. A column can also have constraints and defaults: `NOT NULL` makes a value mandatory, `DEFAULT` supplies a value when an insert omits it, and `CHECK` restricts allowed values. Column names should be clear and consistent, such as `created_at` or `customer_id`. Common mistakes include storing several values in one column, like a comma-separated list of tags, or storing numbers and dates as text, which makes validation, indexing, and correct comparisons harder.

## Question 006

### Question
What is a primary key?

### Answer
A primary key is one column or a combination of columns that uniquely identifies each row. Under standard SQL each component must be non-null, and a table can have only one primary key. For example, `PRIMARY KEY (order_id, line_no)` allows line 1 on many orders but only once within a particular order. The database enforces uniqueness, usually through an automatically created unique index, which also makes lookups by key fast. Foreign keys in other tables typically reference the primary key. A good primary key is stable — it should never need to change — because changing it requires updating every reference. That is why many designs use a surrogate key, such as an identity column, even when a natural candidate like an email address exists.

## Question 007

### Question
What is a foreign key?

### Answer
A foreign key requires a referencing value to match a referenced primary or eligible unique key, enforcing referential integrity: an order cannot point to a customer that does not exist. For example, `employees.manager_id` can reference `employees.id` in the same table. A nullable single-column foreign key allows a row with no relationship, such as a manager with no manager of their own. The constraint is checked on inserts and updates of the child and on deletes and key updates of the parent, where actions such as `RESTRICT`, `CASCADE`, or `SET NULL` define what happens. Many engines do not index foreign key columns automatically, so adding an index on the referencing column is usually important for joins and for fast parent deletes.

## Question 008

### Question
What is SELECT?

### Answer
`SELECT` produces a result from columns and expressions. For example, `SELECT id, quantity * unit_price AS subtotal FROM order_lines` returns one calculated subtotal per order line. A full query can combine several clauses — `FROM`, `JOIN`, `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`, and a row limit — and it is useful to know their logical processing order: `FROM` and joins first, then `WHERE`, `GROUP BY`, `HAVING`, `SELECT`, and finally `ORDER BY`. This explains why a column alias defined in `SELECT` usually cannot be used in `WHERE` of the same query. `SELECT` only reads data; it does not modify tables. Listing the columns you need instead of `*` keeps results small and makes the query's contract explicit.

## Question 009

### Question
What is WHERE?

### Answer
`WHERE` keeps rows for which its condition is true. SQL uses three-valued logic: a condition can be true, false, or unknown, and comparisons with `NULL` produce unknown. Both false and unknown are filtered out, so `WHERE paid_at IS NULL` is the appropriate test for orders with no payment time, while `WHERE paid_at = NULL` matches nothing. Conditions combine with `AND`, `OR`, and `NOT`; parentheses matter, because `AND` binds more tightly than `OR`, and a missing pair of parentheses is a classic bug that returns too many rows. `WHERE` is applied before grouping, so it cannot reference aggregates such as `COUNT(*)`; that is what `HAVING` is for. Filters on indexed columns can let the engine avoid reading the whole table.

## Question 010

### Question
What is ORDER BY?

### Answer
`ORDER BY` sorts the result by columns or expressions, ascending by default or descending with `DESC`. Without it, row order is unspecified: a query may return rows in insertion order today and in a different order after an index change, a version upgrade, or a parallel plan. If two orders have the same timestamp, `ORDER BY created_at, id` also sorts those ties by their unique ID, which makes the order deterministic — essential for pagination and reproducible reports. Where nulls appear in the sort depends on the engine; PostgreSQL and Oracle support `NULLS FIRST` and `NULLS LAST`. Text sorting follows the column's collation, so case and accents may sort differently than expected. Sorting large results costs memory and time unless an index already supplies the order.

## Question 011

### Question
What is GROUP BY?

### Answer
`GROUP BY` makes one group for each distinct combination of grouping values, and aggregate functions then compute one result per group. `SELECT customer_id, COUNT(*) FROM orders GROUP BY customer_id` returns one row per customer who has orders. Every selected column must either be part of the grouping or be aggregated; selecting `order_date` without grouping by it is an error in most engines, because each group may contain many different dates. Older MySQL modes allowed this and returned an arbitrary value, a well-known source of bugs. Nulls in a grouping column form a single group. Customers with no orders do not appear at all, because there are no rows to group; producing zero counts for them requires a `LEFT JOIN` from customers.

## Question 012

### Question
What is HAVING?

### Answer
`HAVING` keeps groups that meet a condition, and it is evaluated after `GROUP BY` and aggregation. For example, adding `HAVING COUNT(*) >= 2` to a query grouped by customer keeps customers with at least two qualifying rows. Because it works on groups, `HAVING` can reference aggregates such as `COUNT`, `SUM`, or `AVG`, which `WHERE` cannot. It can also reference grouping columns, but conditions on plain columns belong in `WHERE`: filtering rows before grouping reduces the amount of work and states the intent more clearly. A query can use `HAVING` without `GROUP BY`, in which case the whole result is treated as one group. Common uses include finding duplicates, customers above a spending threshold, or products with few sales.

## Question 013

### Question
What is the difference between WHERE and HAVING?

### Answer
`WHERE` controls which rows enter the calculation. `HAVING` tests the result for each group. To find customers with at least two paid orders, apply both conditions at their respective levels.

```sql
SELECT customer_id, COUNT(*) AS paid_orders
FROM orders
WHERE status = 'paid'
GROUP BY customer_id
HAVING COUNT(*) >= 2;
```

A customer with one paid order and one pending order has a count of one and drops out. If the status filter were moved into `HAVING`, it would not even be valid as written, and counting all orders first would answer a different question. The rule of thumb: row conditions go in `WHERE`, conditions on aggregates go in `HAVING`.

## Question 014

### Question
What is INSERT?

### Answer
`INSERT` adds new rows to a table. The basic form lists target columns and values: `INSERT INTO customers (name, email) VALUES ('Anna', 'anna@example.com');`. Listing columns explicitly is important, because relying on table column order breaks when the schema changes. Omitted columns receive their default value or null. Many engines allow several rows in one statement, and `INSERT INTO ... SELECT ...` copies data from a query result. Each inserted row must satisfy all constraints — a duplicate primary key or a missing referenced customer makes the statement fail. To get generated keys back, engines provide `RETURNING` (PostgreSQL), `OUTPUT` (SQL Server), or functions like `LAST_INSERT_ID()` (MySQL). Values from users must always be passed as parameters, never concatenated into SQL text.

## Question 015

### Question
What is UPDATE?

### Answer
`UPDATE` changes values in existing rows. `UPDATE orders SET status = 'paid' WHERE id = 42` targets a single order if `id` is unique. Omitting `WHERE` targets every row — one of the most common and expensive mistakes in production, which is why many teams run updates inside a transaction and check the affected row count before committing. Several columns can be set at once, and new values can be computed from current ones: `SET stock = stock - 1`. Updates must still satisfy constraints, and changing a key referenced by foreign keys may be rejected or cascade. Updating many rows in one statement can hold locks for a long time and grow the transaction log, so large data fixes are often done in batches.

## Question 016

### Question
What is DELETE?

### Answer
`DELETE` removes rows matching its condition. `DELETE FROM cart_items WHERE cart_id = 42` empties one cart. Omitting the condition targets all rows while leaving the table definition in place, so the table can still be used afterwards. Deletes are subject to foreign keys: removing a customer who still has orders fails under `RESTRICT` or `NO ACTION`, or removes the orders too under `ON DELETE CASCADE`. Inside a transaction, a delete can be rolled back until it is committed. Deleting large numbers of rows creates locks and log volume, so big cleanups are often done in batches. Many applications prefer soft deletes — marking rows with `deleted_at` — when history or recovery matters, at the cost of having to filter those rows in every query.

## Question 017

### Question
What is NULL?

### Answer
`NULL` marks the absence of a known value. For example, a null dispatch time can mean an order has yet to ship. Zero and false are known values, so they are not the same as null. Most engines also distinguish an empty string from null, although Oracle treats an empty character string as null. Null propagates through expressions: `NULL + 1` is null, and comparisons with null yield unknown rather than true or false. Aggregates such as `SUM` and `AVG` ignore nulls, while `COUNT(*)` counts rows regardless. Functions like `COALESCE(discount, 0)` replace nulls with a default for calculations. Because nulls complicate logic, columns should be `NOT NULL` unless "unknown" or "not applicable" is a real state in the domain.

## Question 018

### Question
How do you test whether a value is NULL?

### Answer
Use `IS NULL` or `IS NOT NULL`. In ordinary SQL comparisons, even `NULL = NULL` evaluates to unknown, so `WHERE shipped_at = NULL` returns no matching rows; likewise `<> NULL` never matches. The same logic causes a subtle trap with `NOT IN`: if the subquery returns a null, `x NOT IN (subquery)` returns no rows at all, which is why `NOT EXISTS` is often safer. Some engines offer null-safe comparison operators, such as `IS DISTINCT FROM` in standard SQL and PostgreSQL or `<=>` in MySQL, which treat two nulls as equal. When combining nullable columns in conditions, think through what should happen when a value is unknown, because unknown results are silently filtered out by `WHERE`.

## Question 019

### Question
What is INNER JOIN?

### Answer
An `INNER JOIN` returns one result per pair of rows for which the join condition is true. Joining customers to orders on customer ID produces three rows for a customer with three orders and none for a customer with no orders. This row multiplication is important: joining a second one-to-many table, such as payments, multiplies rows again, and sums computed afterwards can be inflated — a frequent reporting bug. The condition goes in `ON`: `FROM customers c JOIN orders o ON o.customer_id = c.id`. Rows with null join keys never match, because null comparisons are unknown. `JOIN` without a qualifier means `INNER JOIN`. Writing the join condition explicitly in `ON`, rather than in old-style comma joins with conditions in `WHERE`, makes queries clearer and avoids accidental cross joins.

## Question 020

### Question
What is LEFT JOIN?

### Answer
A `LEFT JOIN` preserves each left row, adding nulls for the right columns when there is no match. To keep every customer and count only paid orders, make payment status part of the match.

```sql
SELECT c.id, COUNT(o.id) AS paid_orders
FROM customers AS c
LEFT JOIN orders AS o
  ON o.customer_id = c.id AND o.status = 'paid'
GROUP BY c.id
ORDER BY c.id;
```

If order IDs are non-null, a customer with only pending orders gets a count of zero. Moving the status condition to `WHERE` removes that customer from the result, because the null-extended row fails the filter and the left join effectively becomes an inner join. `LEFT JOIN ... WHERE o.id IS NULL` is a common pattern for finding rows without matches.

## Question 021

### Question
What is RIGHT JOIN?

### Answer
`RIGHT JOIN` returns all rows from the right table and matching rows from the left table, filling the left side with nulls where there is no match. It is the mirror image of `LEFT JOIN`, and it can usually be rewritten as a `LEFT JOIN` by switching table order: `A RIGHT JOIN B ON ...` is equivalent to `B LEFT JOIN A ON ...`. Most teams standardize on `LEFT JOIN` because queries read more naturally when the preserved table comes first, and mixing left and right joins in one query makes it hard to see which rows are kept. The same filtering trap applies: a condition on the left table's columns in `WHERE` removes the null-extended rows. SQLite added `RIGHT JOIN` support only in version 3.39.

## Question 022

### Question
What is FULL OUTER JOIN?

### Answer
A `FULL OUTER JOIN` returns matching pairs and a null-extended row for every unmatched row on either side. Joining last month's accounts to this month's on account ID can reveal both newly added and removed accounts: rows where the left side is null are new, and rows where the right side is null were removed. It is useful for reconciliation between two data sources, comparing snapshots, and merging lists. `COALESCE(a.id, b.id)` produces a single key column for output. Not all engines support it — MySQL does not — where it can be emulated by a `LEFT JOIN` combined with `UNION ALL` of the unmatched rows from a reversed join. As with other outer joins, filters in `WHERE` can unintentionally remove the unmatched rows.

## Question 023

### Question
What is CROSS JOIN?

### Answer
A `CROSS JOIN` pairs every left row with every right row, producing a Cartesian product. Four sizes crossed with three colors produce twelve combinations, even if some combinations have never been sold. This is useful for generating complete grids — every product for every day in a report, every store with every month — which are then left-joined to actual data so missing combinations appear with zero values. The result size is the product of the input sizes, so crossing two tables of 10,000 rows yields 100 million rows. An accidental cross join, often caused by forgetting a join condition in old comma-style syntax (`FROM a, b`), is a classic cause of enormous, slow queries and inflated totals.

## Question 024

### Question
What is an aggregate function?

### Answer
An aggregate function calculates a single result from multiple rows. Examples are `COUNT`, `SUM`, `AVG`, `MIN`, and `MAX`; engines add others such as `STRING_AGG` or `GROUP_CONCAT` for concatenating text. Without `GROUP BY`, an aggregate summarizes the whole input; with it, one result per group is produced. Aggregates other than `COUNT(*)` ignore nulls, so `AVG(rating)` averages only rated rows, and `SUM` over no rows returns null rather than zero — use `COALESCE(SUM(amount), 0)` when zero is required. `DISTINCT` inside an aggregate, as in `COUNT(DISTINCT customer_id)`, removes duplicates first. Integer division can affect `AVG` in some engines, so casting to a decimal type may be needed for precise averages.

## Question 025

### Question
What does COUNT(*) do?

### Answer
`COUNT(*)` counts every input row, regardless of the values in its columns. A group with three orders has a count of three even if all three payment dates are null. On an empty input, an aggregate query without grouping returns one row with a count of zero, whereas a grouped query returns no rows at all for groups that do not exist. `COUNT(*)` does not read column values, so it is not slower than `COUNT(1)`; the two are equivalent in modern engines, despite a persistent myth. Counting all rows in a very large table can still be expensive, because many engines must scan a table or index to get an exact count; dashboards sometimes use approximate statistics instead.

## Question 026

### Question
What does COUNT(column) do?

### Answer
`COUNT(column)` counts rows with a non-null value for that expression. After a left join from customers to orders, `COUNT(o.id)` is zero for a customer with no orders if order IDs are non-null. `COUNT(*)` counts the preserved customer row and returns one — a common bug in reports that claim every customer has at least one order. The same distinction matters for nullable columns in a single table: `COUNT(email)` tells you how many customers have an email, while `COUNT(*)` tells you how many customers exist. `COUNT(DISTINCT column)` counts distinct non-null values, such as the number of different customers who placed orders. Choosing the right form depends on whether you count rows or known values.

## Question 027

### Question
What is DISTINCT?

### Answer
`SELECT DISTINCT` removes duplicates across the entire selected column list. `SELECT DISTINCT city, country FROM addresses` returns each city-country pair once, even if many addresses share it. It is not applied to the first column only: adding another column, such as `street`, changes which rows count as duplicates. Nulls are treated as equal for this purpose. `DISTINCT` usually requires sorting or hashing, which costs time and memory on large results. A frequent anti-pattern is adding `DISTINCT` to hide duplicate rows produced by an incorrect join; the right fix is to understand why the join multiplies rows, for example by aggregating the child table first or using `EXISTS`. `COUNT(DISTINCT x)` applies the same idea inside an aggregate.

## Question 028

### Question
What is LIKE?

### Answer
`LIKE` matches text against a pattern. `%` matches zero or more characters and `_` matches one, so `name LIKE 'Ann%'` matches both Ann and Anna. Case behavior depends on the engine and collation: SQL Server and MySQL comparisons are often case-insensitive by default, while PostgreSQL's `LIKE` is case-sensitive and offers `ILIKE` for case-insensitive matching. To search for literal `%` or `_` characters, use an escape character with `ESCAPE`. Performance depends on the pattern: a prefix pattern such as `'Ann%'` can use a suitable index, but a leading wildcard such as `'%son'` usually forces a scan. For searching words inside large text, full-text search features or trigram indexes are better tools than `LIKE '%word%'`.

## Question 029

### Question
What is IN?

### Answer
`IN` checks whether a value matches one value from a list or subquery: `WHERE status IN ('paid', 'shipped')` is shorter and clearer than several `OR` conditions, and `WHERE customer_id IN (SELECT id FROM customers WHERE country = 'DE')` filters by a subquery result. Duplicates in the list do not matter. Nulls do: `x IN (1, NULL)` is true when `x` is 1 but unknown otherwise, and `x NOT IN (subquery)` returns no rows at all if the subquery produces a null, which is a classic bug — `NOT EXISTS` avoids it. Very long literal lists generated by applications can hit parameter limits and hurt plan caching; passing values through a table-valued parameter, an array parameter, or a temporary table is often better.

## Question 030

### Question
What is BETWEEN?

### Answer
`BETWEEN` includes both endpoints: `price BETWEEN 10 AND 20` is equivalent to `price >= 10 AND price <= 20`. The lower bound must come first; `BETWEEN 20 AND 10` matches nothing. For timestamps, inclusive upper bounds are risky: `created_at BETWEEN '2026-01-01' AND '2026-01-31'` misses most of January 31 because the upper bound means midnight at its start. A half-open range such as `created_at >= :day_start AND created_at < :next_day_start` handles the entire day without guessing the last representable time, and it works the same for any precision. Avoid wrapping the column in functions, like `CAST(created_at AS DATE) = ...`, in filters on large tables, because that can prevent efficient index use.

## Question 031

### Question
What is a subquery?

### Answer
A subquery is a query nested inside another query. It can appear in several places: in `WHERE` with `IN`, `EXISTS`, or comparison operators (`WHERE total > (SELECT AVG(total) FROM orders)`); in `SELECT` as a scalar subquery returning one value per row; and in `FROM` as a derived table that the outer query treats like a table. A correlated subquery references columns of the outer query, such as `WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id)`, and is logically evaluated per outer row, although optimizers often transform it into a join. A scalar subquery that returns more than one row raises an error. CTEs and joins can often express the same logic more readably.

## Question 032

### Question
What is a view?

### Answer
An ordinary view is a named query that can be used in `FROM` like a table. It can expose selected columns or hide a repeated join, so applications and reports share one definition of, say, "active customers with their latest order". The database stores its definition and evaluates the query against the underlying data each time, so a view always shows current data and does not store rows itself; materialized views, by contrast, store results and need refreshing. Views also support security, granting access to a view instead of the underlying tables. Some simple views are updatable. Pitfalls: stacking views on views can produce complex, slow queries that are hard to optimize, and `SELECT *` in a view definition may not pick up later column changes as expected.

## Question 033

### Question
What is an index?

### Answer
An index is an additional structure the engine can use to find rows or satisfy ordering efficiently, similar to an index in a book. A B-tree on customer ID can help fetch one customer's orders without reading the whole table, and it can also return rows already sorted by that key. The engine may still choose a scan when a query needs a large fraction of the table, because following an index for many rows can be slower than reading sequentially. The index consumes storage and adds maintenance work to writes: every insert, update of an indexed column, and delete must also update the index. Primary keys and unique constraints create indexes automatically in most engines, while foreign key columns often need indexes added explicitly.

## Question 034

### Question
Why not index every column?

### Answer
Indexes consume storage, slow down inserts and updates, and must be maintained by the database. Too many indexes can hurt performance: a table with ten indexes requires up to ten extra structure updates for every inserted row, increases locking and log volume, and takes more memory in the buffer cache, pushing out useful data. Many single-column indexes also often go unused, because queries filter on combinations of columns, which a well-chosen composite index serves better, and low-selectivity columns, such as a boolean flag, rarely benefit from an index on their own. The better approach is to index based on actual query patterns, verify usage with execution plans and index usage statistics, and remove unused or duplicate indexes periodically.

## Question 035

### Question
What is a unique constraint?

### Answer
A `UNIQUE` constraint prevents repeated key values across rows. `UNIQUE (tenant_id, username)` permits the same username in different tenants but not twice within one tenant. Unlike a primary key, a table can have several unique constraints, and they can include nullable columns. How nulls participate depends on the database engine: PostgreSQL and most others allow multiple nulls because nulls are not equal to each other (PostgreSQL 15 added `NULLS NOT DISTINCT` to change this), while SQL Server allows only one null in a unique constraint. The constraint is enforced through a unique index, which also speeds up lookups. Enforcing uniqueness in the database is essential: checking for duplicates in application code is unreliable under concurrent inserts.

## Question 036

### Question
What is a check constraint?

### Answer
A `CHECK` constraint rejects rows for which its condition is false. `CHECK (quantity > 0)` rejects zero and negatives, but a null quantity makes the expression unknown and passes this check. Add `NOT NULL` if a quantity is required. Check constraints can reference several columns of the same row, such as `CHECK (end_date >= start_date)`, and they protect data no matter which application or script writes it, unlike validation in one service's code. They generally cannot reference other rows or tables; such rules need foreign keys, triggers, or application logic. Older MySQL versions parsed but ignored `CHECK` constraints until 8.0.16, a reminder to verify that constraints are actually enforced in your engine.

## Question 037

### Question
What is a column default?

### Answer
A `DEFAULT` supplies a value when an insert omits the column or explicitly requests the default where supported, for example `created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP` or `status VARCHAR(20) NOT NULL DEFAULT 'new'`. For a nullable column, explicitly inserting `NULL` generally stores null even if the column has a default, which surprises developers whose ORMs send every column explicitly. Defaults keep inserts simple and make adding a new `NOT NULL` column to an existing table possible, since existing rows receive the default. A default is applied only at insert time; changing it later does not modify existing rows. Defaults based on functions, such as the current time or a generated UUID, are evaluated per row.

## Question 038

### Question
What is normalization?

### Answer
Normalization organizes facts according to their dependencies, so each fact is stored once. Storing a customer's current address in a customer table means an address change requires one update, rather than many updates across every order row that copied it. The normal forms formalize this: first normal form requires atomic values without repeating groups, second removes dependencies on part of a composite key, and third removes dependencies between non-key columns, such as storing a city's country in every address. Normalized designs avoid update, insertion, and deletion anomalies. An order can still record a separate shipping address when it represents a historical fact: the address at the time of shipping is a different fact from the customer's current address.

## Question 039

### Question
What is denormalization?

### Answer
Denormalization intentionally duplicates or precomputes data to improve read performance or simplify queries. Examples include storing an order's total instead of summing order lines every time, keeping a customer's name on an invoice table for reporting, maintaining counters such as `comment_count` on a post, and building wide tables for analytics. The price is that every copy must be kept consistent: updates become more complex, and bugs can leave values out of sync. Denormalization should be a deliberate decision driven by measured performance needs, not a starting point. Techniques that reduce risk include triggers, materialized views, indexed views, and recomputation jobs that verify or rebuild the derived data. Data warehouses use denormalized star schemas by design.

## Question 040

### Question
What is a transaction?

### Answer
A transaction is a unit of work that commits or rolls back as a whole. For an account transfer, put the debit and credit in the same transaction so a failure between them cannot leave only one side recorded. Transactions start explicitly with `BEGIN` or `START TRANSACTION`, or implicitly in autocommit mode, where each statement is its own transaction. While a transaction is open, it may hold locks or keep old row versions alive, so transactions should be short: never wait for user input or slow external calls inside one. The isolation level determines what concurrent transactions can see of each other's changes. Application frameworks usually manage transactions per request or per unit of work.

## Question 041

### Question
What does ACID mean?

### Answer
Atomicity makes a transaction all-or-nothing: either every change is applied or none is. Consistency means a correct transaction preserves the required rules, including database constraints, so the data moves from one valid state to another. Isolation controls the effects of concurrent work; at the strictest level, concurrent transactions behave as if they ran one after another, while weaker levels allow certain anomalies for better performance. Durability means a successfully committed change survives the failures covered by the database's durability settings, typically through a write-ahead log flushed to disk before the commit is acknowledged. Relational databases are known for ACID guarantees, while some distributed and NoSQL systems relax them in favor of availability and scalability.

## Question 042

### Question
What is COMMIT?

### Answer
`COMMIT` finishes the current transaction and accepts its changes as a unit. After a successful commit, the changes become visible to other transactions according to their isolation levels, locks held by the transaction are released, and the changes are durable. A later `ROLLBACK` cannot undo those changes. Correcting a committed order requires a new transaction, such as a compensating update or a reversing entry, which is also how accounting systems record corrections. If the connection drops before the commit is acknowledged, the application may not know whether it succeeded, so critical operations should be idempotent or verifiable. In autocommit mode, each statement commits automatically, which is convenient but unsafe for multi-step changes that belong together.

## Question 043

### Question
What is ROLLBACK?

### Answer
`ROLLBACK` abandons a transaction's uncommitted database changes, restoring the data to its state before the transaction began and releasing its locks. A rollback to a savepoint can undo just the later work where supported, for example `SAVEPOINT before_items;` followed by `ROLLBACK TO SAVEPOINT before_items;` while keeping earlier changes. Engines also roll back automatically when a session disconnects with an open transaction, and some errors abort the whole transaction. An email already sent by application code lies outside the database transaction, so external side effects should happen after commit or be designed to tolerate rollback, for example through an outbox table processed after commit. Note that some DDL statements commit implicitly in MySQL and Oracle and cannot be rolled back.

## Question 044

### Question
What is a stored procedure?

### Answer
A stored procedure is a saved database routine that can contain SQL statements and procedural logic, such as variables, conditions, loops, and error handling, written in dialects like T-SQL, PL/pgSQL, or PL/SQL. It is invoked with `EXEC` or `CALL` and can accept parameters and return results. Benefits include fewer network round trips for multi-step operations, centralized data logic shared by several applications, and security by granting execute permission instead of direct table access. Drawbacks include business logic split between application and database, harder version control, testing, and debugging, vendor lock-in, and scaling limits because the database server does the work. Many teams use procedures selectively for data-intensive operations while keeping most business rules in application code.

## Question 045

### Question
What is a parameterized query?

### Answer
A parameterized query sends SQL text and its data values separately through the driver. For example, bind the value in `WHERE email = :email` using the driver's placeholder syntax — `@email` in ADO.NET, `?` in JDBC, `$1` in PostgreSQL's protocol. A bound value is always interpreted as data, never as SQL syntax, so a value like `' OR 1=1 --` is simply compared as a string, which prevents SQL injection. Parameterization also helps performance: the engine can reuse the execution plan for the same statement text with different values. It handles quoting, escaping, and type conversion correctly, avoiding bugs with apostrophes in names or date formats. Building SQL by concatenating user input is never acceptable, even for "trusted" or numeric values.

## Question 046

### Question
What is SQL injection?

### Answer
SQL injection is a vulnerability where untrusted input changes the structure of a SQL command. It can expose, modify, or delete data. For example, an application building `"SELECT * FROM users WHERE name = '" + input + "'"` can be attacked with input like `' OR '1'='1`, which returns every user, or with input that appends additional statements or uses `UNION` to read other tables. Attackers can bypass logins, extract password hashes, or, with sufficient privileges, execute operating system commands. SQL injection has been among the most exploited web vulnerabilities for decades and appears in the OWASP Top 10. It can also occur in stored procedures that build dynamic SQL from parameters, and in ORMs when raw query strings are concatenated.

## Question 047

### Question
How do you prevent SQL injection?

### Answer
Bind untrusted values through the driver's parameter API, for every query, including those built dynamically. For a dynamic column name or sort direction, map the user's choice to a fixed set of SQL fragments because identifiers generally cannot be bound as values: for example, translate `"date"` to `created_at` through an allowlist and reject everything else. In stored procedures that build dynamic SQL, use `sp_executesql` with parameters or `EXECUTE ... USING`, and quote identifiers with functions such as `QUOTENAME` or `quote_ident`. Limit the application's database privileges to its required operations, so a successful attack does less damage. ORMs help when used through their query APIs, but raw SQL methods still need parameters. Input validation and escaping are useful extra layers, not substitutes.

## Question 048

### Question
What is a data type in SQL?

### Answer
A data type defines the values a column can hold and the operations available on them. Store a shipment date as a date so comparisons and date arithmetic follow calendar rules. Store a postal code as text if leading zeros matter, since `01067` would become `1067` as a number. Main categories are integers (`SMALLINT`, `INT`, `BIGINT`), exact decimals (`DECIMAL`), approximate floating point (`REAL`, `DOUBLE PRECISION`), text (`CHAR`, `VARCHAR`, `TEXT`), dates and times, booleans, and binary data, plus engine-specific types like JSON, UUID, or arrays. Choosing the right type enables validation, correct sorting, compact storage, and efficient indexes. Implicit conversions between mismatched types, such as comparing a text column to a number, can produce wrong results or prevent index use.

## Question 049

### Question
What is VARCHAR?

### Answer
`VARCHAR` holds variable-length text up to a declared maximum, such as `VARCHAR(100)`, storing only the characters actually used plus a small length prefix, unlike fixed-length `CHAR`, which pads values with spaces. Its encoding and length rules depend on the database and collation. For example, in PostgreSQL a `varchar` column in a UTF-8 database can store multilingual text, and the limit counts characters; in MySQL with `utf8mb4`, each character may take up to four bytes, which affects index key length limits. PostgreSQL treats `varchar` without a limit and `text` almost identically. Choose limits that reflect real business rules, not arbitrary small values that later truncate names or addresses, and remember that exceeding the limit raises an error or truncates depending on settings.

## Question 050

### Question
What is NVARCHAR in SQL Server?

### Answer
`nvarchar` stores variable-length Unicode character data, traditionally encoded as UTF-16. In `nvarchar(n)`, `n` counts two-byte units, so some characters consume two units — for example, emoji and some rare scripts are stored as surrogate pairs. `nvarchar(max)` stores up to 2 GB. SQL Server can also store Unicode in `varchar` with a UTF-8 collation (available since SQL Server 2019), which can save space for mostly Latin text. String literals for `nvarchar` columns should use the `N` prefix, as in `N'Müller'`; without it, characters outside the database code page may be lost. Passing `nvarchar` parameters to filter an indexed `varchar` column forces an implicit conversion of the column, which can prevent efficient index seeks — a common performance issue with ORMs that send all strings as Unicode.

## Question 051

### Question
What is DECIMAL?

### Answer
`DECIMAL(p,s)` stores exact decimals with a specified precision and scale: `p` is the total number of digits and `s` the number of digits after the decimal point. For example, `DECIMAL(8,2)` can store 123456.78 exactly. Values with more fractional digits may still need rounding, so choose a scale suited to the calculation — currency amounts often use two decimals, while exchange rates or unit prices may need more. Unlike `FLOAT` and `DOUBLE`, which store binary approximations so that 0.1 + 0.2 is not exactly 0.3, `DECIMAL` gives exact results for addition and subtraction, which is why it is the standard choice for money. Arithmetic on decimals is slower than on floats, and division or multiplication can change scale, so explicit rounding rules should be defined.

## Question 052

### Question
What does DATETIME store, and does it preserve a time zone?

### Answer
In SQL Server and MySQL, `DATETIME` stores date and clock-time fields without a time-zone identifier or offset. Precision and range vary: SQL Server's legacy `datetime` rounds to about 3 milliseconds, while `datetime2` offers up to 100 nanoseconds and a wider range. When recording an event instant, define how writers encode time and readers interpret it — the usual convention is to store UTC and convert for display. Types that keep the offset or represent an absolute instant exist: SQL Server's `datetimeoffset`, PostgreSQL's `timestamptz` (which normalizes to UTC internally), and MySQL's `TIMESTAMP` (converted using the session time zone). Ambiguity appears with local times around daylight saving changes, when some clock times occur twice or not at all.

## Question 053

### Question
What is a schema?

### Answer
In systems such as PostgreSQL and SQL Server, a schema is a namespace for objects such as tables, views, functions, and procedures within a database. For example, `sales.orders` names the `orders` table in the `sales` schema. Schemas help organize large databases by domain, separate application objects from staging or audit data, and manage permissions at the schema level. PostgreSQL resolves unqualified names through the `search_path`, and SQL Server uses a default schema per user, commonly `dbo`, so qualifying names explicitly avoids surprises. In MySQL, `SCHEMA` is a synonym for `DATABASE`. The word "schema" is also used more broadly to mean the overall structure of a database — its tables, columns, and constraints.

## Question 054

### Question
What is a database migration?

### Answer
A migration is a controlled change to database schema or data, usually versioned with application code. Each migration is a script or code file — such as adding a column, creating an index, or backfilling data — applied in order and recorded in a history table, so every environment can be brought to the same version reproducibly. Tools include Flyway, Liquibase, Entity Framework Core migrations, Alembic, and Rails migrations. Good practices: never edit migrations that have already run elsewhere; make changes backward compatible so old and new application versions can run during deployment, for example add a nullable column first, then backfill, then add constraints; test migrations against realistic data volumes; and be careful with operations that lock large tables.

## Question 055

### Question
What is referential integrity?

### Answer
Referential integrity keeps references valid: every foreign key value must match an existing row in the referenced table, or be null when nulls are allowed. If `orders.customer_id` is a non-null foreign key, each order must refer to an existing customer. The foreign key's delete action determines what happens when someone removes that customer: `RESTRICT` or `NO ACTION` rejects the delete, `CASCADE` deletes the dependent orders, and `SET NULL` or `SET DEFAULT` clears the reference. Without database-enforced foreign keys, bugs and concurrent operations inevitably produce orphaned rows, such as order lines pointing to deleted orders, which break joins and reports. Some high-scale systems omit foreign keys for performance, accepting the risk and running consistency checks instead.

## Question 056

### Question
What is cascading delete?

### Answer
Cascading delete automatically deletes related child rows when a parent row is deleted. It is declared on the foreign key: `FOREIGN KEY (order_id) REFERENCES orders(id) ON DELETE CASCADE` means deleting an order also deletes its order lines. It is convenient for true composition relationships, where children have no meaning without their parent — order lines, invoice items, or a user's session tokens — and it guarantees no orphaned rows remain. The cascade can continue through several levels of relationships. Similar options exist for updates (`ON UPDATE CASCADE`) when a referenced key changes, though stable keys make that rarely necessary. Engines differ in limitations; for instance, SQL Server rejects cascade paths that could reach the same table through multiple routes.

## Question 057

### Question
Why can cascading delete be dangerous?

### Answer
It may delete more data than expected if relationships are not carefully designed. One accidental `DELETE` on a parent, such as a customer or a tenant, can silently remove orders, invoices, payments, and audit records through several levels of cascades, with no warning and only a single row reported as deleted by the parent statement in some tools. Large cascades also hold many locks and generate heavy log activity, causing performance problems. Cascades hide behavior from people reading the application code, and they can remove data needed for legal or financial retention. Safer alternatives include `RESTRICT` for important relationships, soft deletes, or explicit deletion logic in the application. Use cascades only for parts that truly belong to their parent.

## Question 058

### Question
What is an alias in SQL?

### Answer
An alias gives a temporary name to a table or column in a query. Column aliases rename output columns or name computed expressions: `SELECT quantity * unit_price AS subtotal`. Table aliases shorten queries and are required when the same table appears twice, as in a self join: `FROM employees AS e JOIN employees AS m ON e.manager_id = m.id`. Aliases exist only for the duration of the query. Because of the logical processing order, a column alias defined in `SELECT` usually cannot be referenced in `WHERE` or `GROUP BY` of the same query, although `ORDER BY` can use it; some engines, such as MySQL and PostgreSQL, allow it in `GROUP BY` as an extension. Meaningful aliases improve readability more than single letters.

## Question 059

### Question
When can SELECT * cause problems?

### Answer
`SELECT *` returns all available columns. Adding a large column can increase network traffic or change the output shape for a client that reads columns by position. It also reads columns the query does not need, which prevents covering indexes from satisfying the query and can force extra lookups into the table. In joins, `*` returns duplicate column names such as two `id` columns, which some clients map incorrectly. Views defined with `SELECT *` may behave unexpectedly after the base table changes. Naming the required columns makes the interface explicit, documents what the code depends on, and makes schema changes safer. `SELECT *` is fine for ad-hoc exploration and in `EXISTS` subqueries, where the selected columns do not matter.

## Question 060

### Question
What is a many-to-many relationship?

### Answer
A many-to-many relationship means many rows in one table can relate to many rows in another: a student takes many courses, and a course has many students; a product has many tags, and a tag applies to many products. Relational tables cannot represent this directly with a single foreign key, so it is usually modeled with a junction table containing foreign keys to both sides. Querying it requires two joins, for example from students through enrollments to courses. Storing lists of IDs in a text column instead is a common anti-pattern: it prevents foreign keys, indexing, and simple joins. The junction table can also store attributes of the relationship itself, such as enrollment date or grade.

## Question 061

### Question
What is a junction table?

### Answer
A junction table records associations between two entities, implementing a many-to-many relationship. For example, `enrollments(student_id, course_id)` can use two foreign keys and a composite primary key so the same enrollment appears only once. It is also called a bridge, link, or associative table. The composite primary key's column order determines which lookups its index supports directly; queries from the other direction, such as finding all students of a course, typically need an additional index on `(course_id, student_id)`. A junction table often carries data about the relationship — enrollment date, role, quantity — at which point it effectively becomes an entity of its own, and some designs then give it a surrogate key while keeping a unique constraint on the pair.

## Question 062

### Question
What is a one-to-many relationship?

### Answer
One parent can have many children, while each child belongs to at most one parent. For example, many order rows may share the same `customer_id` foreign key. The foreign key always lives on the "many" side; placing a list of order IDs on the customer row would be wrong. Use `NOT NULL` on that key when every order must have a customer, and leave it nullable if the relationship is optional. Indexing the foreign key column makes it efficient to find a parent's children and to check references when deleting parents. This is the most common relationship in relational design: customers and orders, orders and lines, departments and employees. Joining parent to children multiplies parent rows, which matters for aggregation.

## Question 063

### Question
What is a one-to-one relationship?

### Answer
Each row on either side can be associated with at most one row on the other side. For an optional customer profile, make `profiles.customer_id` both its primary key and a foreign key to customers: the primary key guarantees at most one profile per customer, and the foreign key guarantees the customer exists. Alternatively, a separate unique foreign key column achieves the same. One-to-one tables are used to separate optional or rarely used data, isolate sensitive columns with stricter permissions, split very wide tables, or model subtypes such as specific details for business versus private customers. If both sides are always present together, a single table is usually simpler. Enforcing that a profile exists for every customer requires additional logic.

## Question 064

### Question
What is a natural key?

### Answer
A natural key identifies a row using a value meaningful to the domain, such as an ISBN for books, an ISO country code, or a combination of business attributes. A country code can serve as the key in a reference table if its uniqueness and change policy suit the application. An email address can change, so using it as a key has consequences for references: every foreign key pointing to it would need updating. Natural keys can also be longer than integers, making indexes and joins more expensive, and real-world identifiers sometimes turn out not to be unique or to be missing. Even when using a surrogate key, enforce the natural key's uniqueness with a `UNIQUE` constraint so duplicates cannot appear.

## Question 065

### Question
What is a surrogate key?

### Answer
A surrogate key is an artificial identifier, often an auto-incrementing integer or GUID, with no business meaning. Its advantages are stability — it never needs to change when business data changes — compactness for indexes and joins, uniformity across tables, and independence from changing business rules. Surrogate keys are the default in many ORMs and schemas. However, they do not prevent duplicate business records by themselves: two rows for the same customer with different IDs are still duplicates, so the real-world identity should be protected with unique constraints on natural attributes. Sequential integer keys exposed in URLs can reveal business volume and allow enumeration, which is one reason some systems expose GUIDs or separate public identifiers instead.

## Question 066

### Question
What is an identity column?

### Answer
An identity column generates numeric values for inserted rows automatically: `id INT GENERATED ALWAYS AS IDENTITY` in standard SQL and PostgreSQL, `IDENTITY(1,1)` in SQL Server, or `AUTO_INCREMENT` in MySQL. The application does not supply the value and reads it back after the insert through `RETURNING`, `OUTPUT`, `SCOPE_IDENTITY()`, or `LAST_INSERT_ID()`. Gaps can occur, for example after a rollback, a failed insert, a server restart with cached values, or deleted rows, so identity values should never be used as a gap-free sequence such as invoice numbers that must be consecutive. Identity alone does not guarantee uniqueness in every engine, because values can be inserted explicitly or reseeded. Use a primary key or unique constraint when uniqueness is required.

## Question 067

### Question
What is a GUID?

### Answer
A GUID (globally unique identifier), also called UUID, is a 128-bit value that is practically unique without coordination. It is useful for distributed ID generation: clients, services, or offline devices can create IDs before inserting rows, and data from different databases can be merged without conflicts. It also avoids exposing sequential, guessable IDs. However, it can affect index fragmentation depending on usage: random version 4 UUIDs inserted into a clustered or B-tree index land at random positions, causing page splits, poor cache locality, and slower inserts at scale. Time-ordered variants such as UUIDv7 or SQL Server's `NEWSEQUENTIALID()` reduce this problem. GUIDs also take 16 bytes, four times an `INT`, increasing index and foreign key size; store them in native UUID types rather than strings.

## Question 068

### Question
What is pagination?

### Answer
Pagination returns a bounded page of an ordered result instead of the entire result set, for example 20 orders at a time in a list view or an API response. It limits memory use, network traffic, and response time. Define a deterministic order, including a unique tie-breaker, so the boundary is unambiguous when multiple rows share a sort value; otherwise rows with equal values can appear on two pages or on none. Syntax varies by engine: `LIMIT ... OFFSET` in PostgreSQL, MySQL, and SQLite, `OFFSET ... FETCH NEXT ... ROWS ONLY` in standard SQL, SQL Server, and Oracle, and `TOP` in SQL Server. Because data can change between page requests, users may see shifted results with offset-based paging.

## Question 069

### Question
How can pagination be implemented?

### Answer
Offset pagination skips a number of ordered rows and then takes a page, for example `ORDER BY id LIMIT 20 OFFSET 40`. It is simple and allows jumping to arbitrary page numbers, but the database still reads and discards all skipped rows, so deep pages become slow, and inserts or deletes between requests shift rows across pages. Keyset pagination resumes after the last row's sort values. For ascending unique IDs, the next page can use `WHERE id > :last_id ORDER BY id` with the engine's row-limit syntax. With an index on the sort key, every page is equally fast and stable under concurrent changes. For multi-column orders, compare tuples, such as `(created_at, id) > (:last_created_at, :last_id)`, supported by a matching composite index.

## Question 070

### Question
What is a duplicate row?

### Answer
A duplicate row has the same relevant values as another row. Whether it is a real duplicate depends on business rules: two orders with the same customer, product, and amount may be legitimate repeat purchases, while two customer rows with the same email may represent one person registered twice. Exact duplicates across all columns are only possible in tables without a primary key, which is one reason every table should have one. Duplicates usually appear because uniqueness was enforced only in application code, through retried requests without idempotency, through imports run twice, or through joins that multiply rows in queries. The best defense is a unique constraint on the columns that define identity, combined with idempotent write operations.

## Question 071

### Question
How do you find and safely remove stored duplicates?

### Answer
Define what makes two rows duplicates. Use `GROUP BY` on those columns with `HAVING COUNT(*) > 1` to find duplicate keys. Choose a survivor deterministically, check references before deleting the others, and add a unique constraint if repeats must be prevented. A common technique numbers rows within each duplicate group: `ROW_NUMBER() OVER (PARTITION BY email ORDER BY created_at, id)`, keeping row number 1. Before deleting, repoint foreign keys from the duplicates to the survivor and merge any data that only exists on the duplicates. Run the cleanup inside a transaction, preview the rows with `SELECT` first, and take a backup for large operations. Without the unique constraint, new duplicates will reappear.

## Question 072

### Question
What is a temporary table?

### Answer
A temporary table stores intermediate data for a session or transaction, depending on the database. In SQL Server, `#temp` tables are visible to the creating session and dropped automatically when it ends, while `##global` temporary tables are shared; in PostgreSQL and MySQL, `CREATE TEMPORARY TABLE` creates session-scoped tables, with options in PostgreSQL to drop rows on commit. Temporary tables help break complex processing into steps, store intermediate results that are reused several times, stage imported data for validation, and pass sets of values between statements. Unlike CTEs, they can be indexed and have statistics. Drawbacks include extra I/O, contention on SQL Server's `tempdb` under heavy use, and complications with connection pooling when sessions are reused.

## Question 073

### Question
What is a CTE?

### Answer
A common table expression (CTE) names a query result for a single statement using `WITH`. You can refer to it in the main query, and later CTEs in the same `WITH` clause can refer to earlier ones: `WITH paid AS (SELECT customer_id, SUM(total) AS spent FROM orders WHERE status = 'paid' GROUP BY customer_id) SELECT c.name, p.spent FROM customers c JOIN paid p ON p.customer_id = c.id;`. Whether the optimizer stores or inlines the result depends on the engine and query: PostgreSQL before version 12 always materialized CTEs, which could block optimizations, while newer versions inline them unless `MATERIALIZED` is specified; SQL Server inlines them and may evaluate a referenced CTE multiple times. A CTE exists only for the statement that defines it.

## Question 074

### Question
Why use a CTE?

### Answer
A CTE can improve query readability, structure recursive queries, or separate complex logic into named parts. Instead of deeply nested subqueries that must be read inside out, CTEs present the logic top-down as named steps, like "paid orders", then "totals per customer", then "top customers". They also allow reusing the same intermediate result several times within one statement. Recursive CTEs (`WITH RECURSIVE` in most engines) traverse hierarchical data such as organization charts, category trees, or bills of materials, and generate series of numbers or dates. CTEs are not automatically faster than subqueries, and in some engines a CTE referenced several times may be computed several times, so performance-critical queries should still be checked with execution plans.

## Question 075

### Question
What is UNION?

### Answer
`UNION` combines rows from queries with the same number of columns and compatible types in corresponding positions. It removes duplicates across the combined result, which requires sorting or hashing the whole result. Column names in the output come from the first query. For example, combining customer emails and newsletter subscriber emails with `UNION` returns each address once. Use a final `ORDER BY` when the output needs a defined order; it applies to the combined result and must appear after the last query. Columns are matched by position, not by name, so swapping two columns in one query silently produces wrong results if their types are compatible. If duplicates are impossible or acceptable, `UNION ALL` is cheaper.

## Question 076

### Question
What is UNION ALL?

### Answer
`UNION ALL` combines result sets without removing duplicates and is usually faster than `UNION`, because it simply appends rows instead of sorting or hashing the combined result to eliminate duplicates. It is the right choice when the inputs cannot overlap — for example, combining this year's orders with an archive table — or when duplicates are meaningful, such as counting events from several sources. The same rules apply as for `UNION`: equal column counts, compatible types by position, and output names from the first query. A common mistake is using `UNION` by habit, which hides genuine duplicates and adds unnecessary cost on large data. Using `UNION ALL` deliberately also makes intent clearer to readers of the query.

## Question 077

### Question
What is a database backup?

### Answer
A backup is a copy of database data used for recovery after failure, corruption, or accidental deletion. Types include full backups of the entire database, differential backups of changes since the last full backup, and transaction log or write-ahead log backups, which allow point-in-time recovery — restoring to the moment just before someone ran a bad `DELETE`. Backups can be physical, copying data files, or logical, exporting SQL statements or data with tools such as `pg_dump` or `mysqldump`. A sound strategy defines how much data loss is acceptable (recovery point objective) and how fast recovery must be (recovery time objective), stores copies off-site and protected from ransomware, encrypts sensitive data, and is verified regularly. Replication is not a backup, since mistakes replicate too.

## Question 078

### Question
What does it mean to restore a database?

### Answer
Restoring reconstructs database state from a backup, potentially followed by log replay to bring it forward to a specific point in time. A typical point-in-time restore applies the last full backup, then the latest differential, then transaction log backups up to the chosen moment. Restores are often done into a separate database or server first, so correct data can be extracted and compared without overwriting production. A test restore checks that the backup, required logs, credentials, and procedure actually work together; many organizations discover broken backups only during an emergency. Measuring restore duration on realistic data volumes shows whether recovery time objectives can be met. Documented, practiced runbooks make restores reliable under pressure.

## Question 079

### Question
What is an execution plan?

### Answer
An execution plan describes how the database engine intends to execute a query: which tables and indexes it reads, the access methods (scans or seeks), the join algorithms (nested loops, hash join, merge join), the order of joins, sorting, aggregation, and estimated row counts and costs at each step. The query optimizer chooses the plan using statistics about data distribution. You can view it with `EXPLAIN` in PostgreSQL and MySQL, `EXPLAIN ANALYZE` to execute and show actual row counts and timings, or graphical and `SET STATISTICS` options in SQL Server. Engines often cache plans for reuse, which saves compilation time but can cause problems when a plan good for one parameter value is bad for another.

## Question 080

### Question
Why should developers understand execution plans?

### Answer
A plan shows how the engine reads, filters, and joins rows, which explains why a query is fast or slow far better than guessing. Compare estimated and actual rows where available. A large mismatch can explain a poor join strategy, often caused by stale statistics, functions applied to columns, or correlated predicates, while reading most of a table may make a scan a sensible choice. Plans reveal missing indexes, implicit type conversions that prevent index use, expensive sorts spilling to disk, and N+1 patterns hidden in loops. Developers who read plans write better queries and indexes, and they can verify that an optimization actually helps. The goal is not to avoid every scan, but to understand the work being done.

## Question 081

### Question
What is a table scan?

### Answer
A table scan traverses table data to find qualifying rows, reading every row and evaluating the filter on each. It can be a good choice even for a large table when a query needs most of it, because sequential reads are efficient and following an index for many individual rows causes many random lookups. It is a problem when a selective query — such as finding one customer's orders — scans millions of rows because no suitable index exists or the filter prevents its use, for instance `WHERE YEAR(created_at) = 2026` or a leading wildcard `LIKE`. Check the number of rows and pages read before concluding that an index would help, and remember that small tables are often scanned faster than they are seeked.

## Question 082

### Question
What is an index seek?

### Answer
An index seek navigates to a key or the start of a key range in a B-tree index, descending from the root to the relevant leaf pages instead of reading the whole index. It is used for equality and range conditions on the index's leading columns, such as `WHERE customer_id = 42` with an index on `customer_id`. The engine may then read many entries and fetch extra columns from the table, a key lookup or bookmark lookup for each matching row, which becomes expensive if many rows match. A seek on a range can read most of the index. The word "seek" alone does not establish that the operation was cheap; the number of rows read and lookups performed tells the real story.

## Question 083

### Question
What is an index scan?

### Answer
An index scan traverses index entries, reading all of them or a large range in order, rather than navigating to a specific key. It can be efficient when a small covering index contains everything the query needs or supplies a useful order: reading a narrow index with two columns is much cheaper than reading a wide table, and an index that already matches `ORDER BY` avoids a separate sort. It often appears when the filter does not match the index's leading column or when most entries qualify. PostgreSQL distinguishes plain index scans, which visit the table for each row, from index-only scans and bitmap scans. Whether a scan is a problem depends on how many rows are read compared to how many are needed.

## Question 084

### Question
What is a composite index?

### Answer
A composite index uses more than one key column. A B-tree on `(customer_id, created_at)` groups each customer's orders by time, which fits a query filtering one customer and a date range, and can also return those orders sorted by date without an extra sort. Column order matters: the index is ordered by the first column, then by the second within each value of the first, like a phone book sorted by last name, then first name. Therefore it helps queries filtering on `customer_id` alone, or on both columns, but generally not queries filtering only on `created_at`. A common guideline is to put equality-filtered columns first and range or sort columns after them, based on real query patterns.

## Question 085

### Question
What is a database connection?

### Answer
A connection gives a client a session for issuing commands and receiving results. In a client-server database it also carries session state, such as an open transaction, temporary tables, session variables, the current schema or search path, and prepared statements. Establishing a connection is relatively expensive: it involves a network handshake, often TLS encryption, authentication, and allocating server resources — in PostgreSQL, a separate server process per connection. Databases limit the number of concurrent connections, and each consumes memory, so opening thousands can exhaust the server. Connection strings specify the host, database, credentials, timeouts, and options like encryption, and should be kept out of source code, using secret stores or environment configuration instead.

## Question 086

### Question
What is connection pooling?

### Answer
Connection pooling reuses database connections to reduce the overhead of opening new connections. The pool keeps a set of open connections; when the application requests one, it gets an idle connection from the pool, and when it closes it, the connection returns to the pool instead of being physically closed. Most drivers include pooling, such as ADO.NET, HikariCP for Java, and Npgsql, and external poolers like PgBouncer sit between many application instances and PostgreSQL. Pool size must be tuned: too small causes requests to wait, too large overloads the database. Because connections are reused, session state such as temporary tables, uncommitted transactions, or changed settings can leak between users if not reset, which pools usually handle on return.

## Question 087

### Question
Why should applications release database connections promptly?

### Answer
Pooled connections are a limited, shared resource. If code holds connections longer than necessary — during slow computations, external HTTP calls, or user interaction — or leaks them on error paths, the pool runs out, and new requests wait or fail with timeouts, often appearing as an outage under load. With pooling enabled, closing or disposing a connection normally returns it to the pool. Without pooling it releases the underlying connection. Use a scoped resource handler so exceptions also release it: `using` in C#, `try-with-resources` in Java, `with` in Python, or dependency injection scopes. Open the connection as late as possible and close it as early as possible. Long-open transactions also hold locks, blocking other work.

## Question 088

### Question
What is an ORM?

### Answer
An object-relational mapper translates between application objects and relational data. For example, it can materialize order rows as objects and generate SQL for changes to them. Popular ORMs include Entity Framework Core for .NET, Hibernate for Java, Django ORM and SQLAlchemy for Python, and ActiveRecord for Ruby. They provide query APIs like LINQ, change tracking, relationship navigation, migrations, and protection from SQL injection through parameterization. Lightweight "micro-ORMs" like Dapper map query results to objects while leaving the SQL to the developer. ORMs speed up development for typical CRUD operations, but developers still need SQL knowledge to understand the generated queries, design indexes, and handle complex reporting or bulk operations efficiently.

## Question 089

### Question
What are common ORM risks?

### Answer
ORMs can hide inefficient queries, cause N+1 problems, load too much data, or make database behavior less explicit. Lazy loading triggers queries silently when navigating properties, often inside loops. Loading whole entities when only two columns are needed wastes memory and bandwidth. Complex LINQ or criteria expressions may translate into inefficient SQL or be evaluated partly in memory. Change tracking on large result sets consumes memory and CPU. Bulk updates done entity by entity produce thousands of statements. Concurrency issues arise when developers do not understand the transaction scope. Mitigations include logging generated SQL, using projections to select only needed columns, explicit eager loading, no-tracking queries for read-only work, and raw SQL for complex cases.

## Question 090

### Question
What is the N+1 query problem?

### Answer
One query loads a list and a further query per item loads related data. Loading 50 orders and then fetching each customer's details separately can produce 51 round trips. Each query may be fast individually, but the total latency adds up, especially across a network, and load grows linearly with list size — a page that worked in development with ten rows becomes slow in production with thousands. It commonly occurs with ORM lazy loading, where accessing `order.Customer.Name` in a loop silently triggers a query per iteration, and in GraphQL resolvers or templates. It is detected by logging SQL statements, counting queries per request, or using profiling tools that flag repeated similar queries.

## Question 091

### Question
How do you avoid N+1?

### Answer
Use joins, eager loading, projections, batching, or carefully designed queries. A join retrieves orders together with customer data in one query. ORMs provide eager loading, such as `Include` in Entity Framework or `JOIN FETCH` in Hibernate, to load related entities up front. Projections select exactly the needed fields from several tables into a result object. Batching loads related rows for all items at once — `WHERE customer_id IN (...)` — and matches them in memory, which is what data loaders in GraphQL do. Eager loading can overshoot, though: including several collections in one query multiplies rows, so ORMs offer split queries. Monitoring the number of queries per request in tests or logs catches regressions early.

## Question 092

### Question
What can a query parameter represent?

### Answer
It supplies a data value, such as the customer ID in a filter, a value to insert, or a limit for the number of rows in some engines. The driver binds its value and type separately from the statement text, so the database never parses it as SQL. A parameter generally cannot stand for a table name, a column name, or a SQL keyword, such as a sort direction or an operator, because those are part of the statement's structure, which must be known when the statement is parsed and planned. When such parts must vary, choose them from an allowlist of fixed SQL fragments in code. Lists of values for `IN` need one parameter per value or engine-specific array or table-valued parameters.

## Question 093

### Question
How would you check an UPDATE before running it on production data?

### Answer
Identify the rows with a `SELECT` using the same filter. Check the expected count and constraints, then run the scoped update in a transaction where supported. Verify affected rows before committing and account for concurrent changes between the preview and the update. In practice: write the `SELECT` first, review a sample of the rows, and save the current values of the affected rows, for example into a backup table, so the change can be reverted. Test the statement on a copy of production data if possible. For large updates, process in batches to limit locking and log growth. Have a second person review risky changes, and ensure a recent backup exists before running them.

## Question 094

### Question
What is the CASE expression?

### Answer
`CASE` adds conditional logic to SQL expressions. The searched form evaluates conditions in order and returns the first matching result: `CASE WHEN total >= 1000 THEN 'large' WHEN total >= 100 THEN 'medium' ELSE 'small' END`. The simple form compares one expression against values: `CASE status WHEN 'p' THEN 'paid' WHEN 's' THEN 'shipped' END`. Without `ELSE`, unmatched rows return null. `CASE` works anywhere an expression is allowed: in `SELECT` to derive columns, in `ORDER BY` for custom sort orders, in `UPDATE` to set different values per row, and inside aggregates for conditional counting, such as `SUM(CASE WHEN status = 'paid' THEN 1 ELSE 0 END)`, a common pivoting technique. All branches should return compatible types.

## Question 095

### Question
What do COALESCE and NULLIF do?

### Answer
`COALESCE(a, b, c)` returns the first non-null argument, or null if all are null. It replaces nulls with defaults in output or calculations: `COALESCE(discount, 0)` treats a missing discount as zero, and `COALESCE(nickname, first_name)` falls back to another column. It is standard SQL and accepts any number of arguments, whereas engine-specific functions like `ISNULL` (SQL Server) and `IFNULL` (MySQL) take two and may differ in result type rules. `NULLIF(a, b)` returns null if the two values are equal and `a` otherwise; it is commonly used to avoid division by zero: `total / NULLIF(count, 0)` returns null instead of an error. Using `COALESCE` on indexed columns in `WHERE` can prevent efficient index use.

## Question 096

### Question
What is the difference between DELETE, TRUNCATE, and DROP?

### Answer
`DELETE` removes rows matching an optional condition, row by row, firing triggers, checking foreign keys, and logging each change, so it can be slow for large tables but is fully transactional. `TRUNCATE` removes all rows at once by deallocating data pages, which is much faster and uses minimal logging; it usually resets identity counters, does not fire row-level delete triggers, cannot have a `WHERE` clause, and is blocked if other tables reference the table through foreign keys in some engines. It is transactional in PostgreSQL and SQL Server but commits implicitly in MySQL and Oracle. `DROP TABLE` removes the table definition itself, along with its data, indexes, and permissions. Each requires different permissions and caution.

## Question 097

### Question
What is a self join?

### Answer
A self join joins a table to itself, using two aliases to treat it as two separate inputs. It is needed when rows of the same table relate to each other, as with hierarchical or comparative data. For example, listing employees with their manager's name: `SELECT e.name, m.name AS manager FROM employees AS e LEFT JOIN employees AS m ON m.id = e.manager_id;` — the `LEFT JOIN` keeps employees without a manager. Other uses include finding pairs of rows with matching attributes, such as customers sharing an address (with a condition like `a.id < b.id` to avoid listing each pair twice), and comparing consecutive records, although window functions like `LAG` are often simpler for that. For multi-level hierarchies, recursive CTEs are needed.

## Question 098

### Question
What do EXISTS and NOT EXISTS do?

### Answer
`EXISTS (subquery)` is true if the subquery returns at least one row; the selected columns do not matter, so `SELECT 1` is conventional. It is typically correlated with the outer query: `SELECT * FROM customers c WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id)` returns customers with at least one order, each customer once, without the row multiplication a join would cause. The engine can stop at the first match. `NOT EXISTS` returns rows without matches, such as customers who never ordered, and handles nulls correctly, unlike `NOT IN`, which returns no rows if the subquery yields a null. Optimizers typically implement them as semi-joins and anti-joins, which are efficient with an index on the correlated column.

## Question 099

### Question
How do you limit the number of rows returned?

### Answer
Row limiting syntax differs between engines. PostgreSQL, MySQL, and SQLite use `LIMIT n` with optional `OFFSET m`. SQL Server uses `SELECT TOP (n) ...`, or `OFFSET m ROWS FETCH NEXT n ROWS ONLY` after `ORDER BY`. The SQL standard form `FETCH FIRST n ROWS ONLY` is supported by PostgreSQL, Oracle 12c and later, and Db2. Older Oracle code uses the `ROWNUM` pseudo-column, which has tricky semantics with ordering. Always combine row limits with `ORDER BY` and a deterministic tie-breaker: without it, "the first 10 rows" can differ between executions. `FETCH FIRST n ROWS WITH TIES` returns additional rows that tie with the last one. Limiting rows also helps protect applications from unexpectedly large results.

## Question 100

### Question
What should a Junior SQL developer be comfortable with?

### Answer
A Junior SQL developer should write correct `SELECT` queries with filtering, sorting, grouping, `HAVING`, and the common joins, understanding how joins multiply rows and how outer joins preserve unmatched rows. They should handle `NULL` correctly with three-valued logic, `IS NULL`, `COALESCE`, and the `NOT IN` pitfall, and use aggregates, `DISTINCT`, `CASE`, subqueries, `EXISTS`, CTEs, and `UNION`. They should modify data safely with `INSERT`, `UPDATE`, and `DELETE` inside transactions, always checking filters first. They should understand table design basics: data types, primary and foreign keys, unique and check constraints, normalization, and relationship types. Finally, they should know what indexes do, read simple execution plans, prevent SQL injection with parameters, and be aware of ORM pitfalls like N+1.
