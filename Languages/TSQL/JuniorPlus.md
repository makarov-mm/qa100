# Transact-SQL (T-SQL) — JuniorPlus

## Question 001

### Question
Why does TOP need ORDER BY for a reproducible top-ten report?

### Answer
TOP limits the row count. An explicit sort defines the ranking, and a unique tie-breaker makes selection at the boundary deterministic.

## Question 002

### Question
How do window functions work in T-SQL?

### Answer
Functions like `ROW_NUMBER()`, `RANK()`, `SUM() OVER (...)`, `LAG`, and `LEAD` compute values over partitions without collapsing rows, such as numbering orders per customer by date.

## Question 003

### Question
How do you get the latest row per group?

### Answer
Use `ROW_NUMBER() OVER (PARTITION BY CustomerId ORDER BY OrderDate DESC)` in a CTE and filter on `rn = 1`, or `CROSS APPLY` with `TOP (1)` and an index supporting the order.

## Question 004

### Question
What is `CROSS APPLY` versus `OUTER APPLY`?

### Answer
`APPLY` evaluates a table expression for each row of the left side, like a correlated join. `CROSS APPLY` keeps only rows with results, and `OUTER APPLY` keeps all left rows with nulls when no results exist.

## Question 005

### Question
How does `MERGE` work, and what are its risks?

### Answer
`MERGE` inserts, updates, or deletes target rows based on a source in one statement. It has had concurrency issues and bugs; use `HOLDLOCK` for upserts or separate `UPDATE` and `INSERT` statements with proper locking.

## Question 006

### Question
How do you write a safe upsert?

### Answer
In a transaction, `UPDATE ... WITH (UPDLOCK, SERIALIZABLE) WHERE key = @key;` then `IF @@ROWCOUNT = 0 INSERT ...`. The locks prevent two sessions from inserting the same key, backed by a unique constraint.

## Question 007

### Question
What are table-valued parameters?

### Answer
User-defined table types passed as read-only parameters to procedures, allowing a client to send many rows in one call instead of many round trips or string parsing.

## Question 008

### Question
What is the difference between inline and multi-statement table-valued functions?

### Answer
Inline TVFs consist of one `SELECT` and are expanded into the calling query like views, so the optimizer can use statistics. Multi-statement TVFs fill a table variable and historically had poor estimates; prefer inline TVFs.

## Question 009

### Question
Why can scalar user-defined functions be slow?

### Answer
Historically they ran row by row and prevented parallelism. SQL Server 2019 can inline many scalar UDFs automatically, but complex ones still execute per row. Rewrite them as inline expressions or TVFs when slow.

## Question 010

### Question
What is `sp_executesql`, and why prefer it over `EXEC(@sql)`?

### Answer
It executes dynamic SQL with typed parameters, preventing injection and allowing plan reuse. `EXEC(@sql)` with concatenated values produces a new plan for each value and invites injection.

## Question 011

### Question
How do you return multiple values from a procedure?

### Answer
Use output parameters for scalars, result sets for rows, or return codes for status. Return codes are limited to integers and conventionally indicate success or failure.

## Question 012

### Question
What are isolation levels in SQL Server?

### Answer
`READ UNCOMMITTED`, `READ COMMITTED` (default, optionally with row versioning via RCSI), `REPEATABLE READ`, `SNAPSHOT`, and `SERIALIZABLE`. They trade consistency for concurrency.

## Question 013

### Question
What is Read Committed Snapshot Isolation?

### Answer
A database option that makes `READ COMMITTED` use row versions from tempdb, so readers do not block writers and vice versa. It reduces blocking but adds version store overhead. Azure SQL Database enables it by default.

## Question 014

### Question
Why is `NOLOCK` dangerous?

### Answer
It reads uncommitted data and can return rows twice, miss rows, or read inconsistent data during page splits. Use RCSI or snapshot isolation instead of `NOLOCK` hints for non-blocking reads.

## Question 015

### Question
What is `@@ROWCOUNT`, and how do you use it correctly?

### Answer
It returns the number of rows affected by the previous statement. Capture it immediately into a variable, because almost any following statement resets it.

## Question 016

### Question
How do you raise custom errors?

### Answer
Use `THROW 50001, 'Order not found', 1;` for new code. `RAISERROR` supports formatting and severity levels but `THROW` is simpler and respects `XACT_ABORT`.

## Question 017

### Question
What is `XACT_STATE()`?

### Answer
It returns 1 if a committable transaction is active, -1 if the transaction is doomed and must be rolled back, and 0 if no transaction exists. Check it in `CATCH` blocks before committing or rolling back.

## Question 018

### Question
What is a sargable predicate in T-SQL?

### Answer
A predicate that can use an index seek, such as `WHERE OrderDate >= @start`. Wrapping columns in functions like `CONVERT(date, OrderDate) = @d` historically prevented seeks, although some conversions are optimized.

## Question 019

### Question
What are implicit conversions, and why do they matter?

### Answer
When types differ, SQL Server converts one side. Comparing an `nvarchar` parameter with a `varchar` column can convert the column and prevent index seeks. Match parameter types to column types.

## Question 020

### Question
How do you use `STRING_AGG` and `STRING_SPLIT`?

### Answer
`STRING_AGG(Name, ', ') WITHIN GROUP (ORDER BY Name)` concatenates values per group. `STRING_SPLIT(@list, ',')` splits strings into rows; use `enable_ordinal` in newer versions when order matters. Prefer table-valued parameters over delimited lists.

## Question 021

### Question
How do you work with JSON in T-SQL?

### Answer
Use `OPENJSON` with a `WITH` clause to parse JSON into rows, `JSON_VALUE` and `JSON_QUERY` to extract values, and `FOR JSON PATH` to produce JSON. SQL Server 2025 and Azure SQL add a native `json` type.

## Question 022

### Question
What are computed columns?

### Answer
Columns whose values are calculated from other columns, optionally `PERSISTED`. Persisted deterministic computed columns can be indexed, enabling efficient searches on derived values.

## Question 023

### Question
What are temporal tables?

### Answer
System-versioned tables that automatically keep history in a history table with validity periods, queried with `FOR SYSTEM_TIME AS OF`. They support auditing and point-in-time analysis.

## Question 024

### Question
How do you write set-based code instead of cursors?

### Answer
Express operations as single `UPDATE`, `INSERT`, or `MERGE` statements over sets with joins and window functions. Cursors process rows one at a time and are usually much slower.

## Question 025

### Question
When is a cursor acceptable?

### Answer
For administrative tasks iterating over databases or objects, or truly sequential logic that cannot be expressed set-based. Use `LOCAL FAST_FORWARD` options for efficiency.
