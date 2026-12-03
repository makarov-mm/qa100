# Databases JuniorPlus Interview Questions

Write efficient queries, read execution plans, and understand isolation levels and indexing choices.

## Question 001

### Question
What is the difference between a clustered and a nonclustered index?

### Answer
A clustered index defines the physical order of table rows, so a table has at most one; in SQL Server and MySQL InnoDB the leaf level holds the rows themselves. A nonclustered index stores keys plus a pointer or clustering key to find the row. PostgreSQL tables are heaps, and all indexes are secondary.

## Question 002

### Question
What is a composite index, and why does column order matter?

### Answer
An index on several columns, sorted by the first column, then the second, and so on. An index on `(CustomerId, OrderDate)` supports filters on `CustomerId` alone or on both, but not efficiently on `OrderDate` alone. Put equality-filtered columns before range-filtered ones.

## Question 003

### Question
What is a covering index?

### Answer
An index containing all columns a query needs, so the database answers from the index without reading the table. SQL Server adds non-key columns with `INCLUDE`, and PostgreSQL 11+ supports `INCLUDE` too. It removes lookups but makes the index larger.

## Question 004

### Question
What does it mean for a predicate to be sargable?

### Answer
The database can use an index seek for it. `WHERE OrderDate >= '2026-01-01'` is sargable; `WHERE YEAR(OrderDate) = 2026` usually is not because it applies a function to the column. Rewrite as a range, or create an expression index.

## Question 005

### Question
How do you read a basic execution plan?

### Answer
Look for scans versus seeks, estimated versus actual row counts, join types, sorts, and the most expensive operators. Large differences between estimated and actual rows suggest stale statistics or poor estimates. Use `EXPLAIN ANALYZE` in PostgreSQL or the actual plan in SQL Server.

## Question 006

### Question
What are nested loop, hash, and merge joins?

### Answer
Nested loop probes the inner input for each outer row and is good when the outer side is small and the inner side is indexed. Hash join builds a hash table on the smaller input and suits large unsorted inputs with equality conditions. Merge join walks two inputs sorted on the join key.

## Question 007

### Question
What are the standard isolation levels?

### Answer
Read Uncommitted allows dirty reads; Read Committed prevents them; Repeatable Read also prevents non-repeatable reads; Serializable prevents all anomalies, including phantoms, as if transactions ran one at a time. Implementations differ: PostgreSQL's Repeatable Read is snapshot isolation.

## Question 008

### Question
What are dirty reads, non-repeatable reads, and phantom reads?

### Answer
A dirty read sees uncommitted data from another transaction. A non-repeatable read gets a different value when rereading the same row because another transaction committed an update. A phantom read sees new or missing rows when rerunning a range query.

## Question 009

### Question
What is a deadlock in a database, and how is it resolved?

### Answer
Two transactions each hold a lock the other needs. The database detects the cycle and aborts one transaction as the victim, which should be retried. Reduce deadlocks by accessing tables in a consistent order, keeping transactions short, and using appropriate indexes.

## Question 010

### Question
What is optimistic versus pessimistic concurrency control?

### Answer
Pessimistic locking acquires locks before changing data, for example `SELECT ... FOR UPDATE`. Optimistic concurrency reads without locks and checks at write time that the row has not changed, using a version or timestamp column. Optimistic suits low contention; pessimistic suits hot rows.

## Question 011

### Question
What is a window function?

### Answer
A function computed over a set of rows related to the current row without collapsing them. `ROW_NUMBER() OVER (PARTITION BY CustomerId ORDER BY OrderDate DESC)` numbers each customer's orders. Running totals use `SUM(amount) OVER (ORDER BY date)`.

## Question 012

### Question
What is a common table expression?

### Answer
A named subquery defined with `WITH` that improves readability and can be referenced several times. Recursive CTEs traverse hierarchies such as organization charts. Whether a CTE is materialized or inlined depends on the database and version.

## Question 013

### Question
What is the N+1 query problem?

### Answer
Loading a list with one query and then running one more query per item for related data, causing `N + 1` round trips. ORMs with lazy loading often cause it. Fix it with joins, eager loading, or batch loading with `WHERE id IN (...)`.

## Question 014

### Question
What is denormalization, and when is it justified?

### Answer
Intentionally storing redundant data to speed up reads, such as keeping an order total or a customer name in the orders table. It is justified when reads dominate and joins are measurably costly. You must keep copies consistent with triggers, application logic, or materialized views.

## Question 015

### Question
What are database statistics, and why do they matter?

### Answer
Statistics describe data distributions such as row counts, distinct values, and histograms. The optimizer uses them to estimate row counts and choose plans. Stale statistics after large data changes can cause slow plans, so databases auto-update them and you can refresh them manually.

## Question 016

### Question
What is the difference between `UNION` and `UNION ALL`?

### Answer
`UNION` removes duplicates, which requires sorting or hashing. `UNION ALL` keeps all rows and is cheaper. Use `UNION ALL` when duplicates are impossible or acceptable.

## Question 017

### Question
How does pagination with `OFFSET` become slow, and what is the alternative?

### Answer
`OFFSET 100000` still reads and discards 100,000 rows. Keyset pagination filters by the last seen key, such as `WHERE (CreatedAt, Id) > (@lastDate, @lastId) ORDER BY CreatedAt, Id`, using an index. It is fast at any depth and stable under inserts, but does not jump to arbitrary pages.

## Question 018

### Question
What is a write-ahead log?

### Answer
Changes are written to a sequential log before data pages are modified. After a crash, the database replays the log to redo committed changes and undo uncommitted ones. The log also powers replication and point-in-time recovery.

## Question 019

### Question
What is connection pooling, and why is it needed?

### Answer
Opening a database connection involves network and authentication handshakes and server resources. A pool keeps connections open and lends them to requests. Too small a pool causes waiting; too large overwhelms the database, so size it according to database capacity.

## Question 020

### Question
What is the difference between a correlated and an uncorrelated subquery?

### Answer
An uncorrelated subquery runs independently of the outer query. A correlated subquery references outer columns and is logically evaluated per outer row, such as `WHERE salary > (SELECT AVG(salary) FROM Emp e2 WHERE e2.Dept = e1.Dept)`. Optimizers often rewrite them into joins.

## Question 021

### Question
What is an upsert?

### Answer
An operation that inserts a row or updates it if a key already exists, such as `INSERT ... ON CONFLICT DO UPDATE` in PostgreSQL or `MERGE` in SQL Server. A check-then-insert in application code has a race condition; rely on a unique constraint and an atomic statement.

## Question 022

### Question
What is a partial or filtered index?

### Answer
An index over only the rows matching a condition, such as `WHERE IsDeleted = 0` or `WHERE Status = 'Pending'`. It is smaller and cheaper to maintain. Queries must include a matching predicate for the optimizer to use it.

## Question 023

### Question
Why are UUID primary keys sometimes slow?

### Answer
Random UUIDv4 values insert at random positions in a clustered B-tree, causing page splits, fragmentation, and poor cache use. They are also 16 bytes compared with 4 or 8. Time-ordered identifiers such as UUIDv7 keep inserts mostly sequential.

## Question 024

### Question
What is a read replica?

### Answer
A copy of the database kept up to date through replication that serves read-only queries. It offloads reporting and read-heavy traffic from the primary. Replication is usually asynchronous, so replicas can return slightly stale data.

## Question 025

### Question
How do you add a column to a large production table safely?

### Answer
Check whether the database can add it as a metadata-only change, typically for nullable columns or constant defaults in recent PostgreSQL and SQL Server versions. Avoid rewriting the table during peak hours, backfill in batches, and add `NOT NULL` constraints after backfilling.
