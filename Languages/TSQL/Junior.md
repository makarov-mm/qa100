# Transact-SQL (T-SQL) — Junior

## Question 001

### Question
What does a variable beginning with @ represent in a T-SQL batch?

### Answer
A local variable stores a typed value within its scope. Declare it before use and assign it explicitly when the initial null value is unsuitable.

## Question 002

### Question
What is T-SQL?

### Answer
Transact-SQL is Microsoft's SQL dialect for SQL Server and Azure SQL, extending standard SQL with variables, control flow, error handling, stored procedures, and system functions.

## Question 003

### Question
What is a batch, and what does `GO` mean?

### Answer
A batch is a group of statements sent to the server together and compiled as a unit. `GO` is not T-SQL; it is a separator recognized by tools like SSMS and sqlcmd. Variables do not survive across batches.

## Question 004

### Question
How do you declare and assign variables?

### Answer
`DECLARE @count int = 0;` then `SET @count = @count + 1;` or `SELECT @count = COUNT(*) FROM Orders;`. `SET` assigns one value and errors if a subquery returns multiple rows; `SELECT` assignment silently takes one of the rows.

## Question 005

### Question
What are common SQL Server data types?

### Answer
`int`, `bigint`, `decimal(p,s)`, `nvarchar(n)` for Unicode text, `varchar(n)` for single-byte or UTF-8 collations, `datetime2`, `date`, `bit`, `uniqueidentifier`, and `varbinary(max)`.

## Question 006

### Question
Why prefer `datetime2` over `datetime`?

### Answer
`datetime2` has a larger range, configurable precision to 100 nanoseconds, and no rounding to 1/300 of a second. Use `datetimeoffset` when time zone offsets must be stored.

## Question 007

### Question
What is the difference between `nvarchar` and `varchar`?

### Answer
`nvarchar` stores UTF-16 Unicode text and supports all languages. `varchar` stores text in the column's code page, or UTF-8 with `_UTF8` collations in SQL Server 2019+. Mixing them in comparisons can cause implicit conversions that prevent index use.

## Question 008

### Question
How does `TOP` work?

### Answer
`SELECT TOP (10) ...` limits the number of rows. Without `ORDER BY`, which rows you get is not defined. `TOP (10) WITH TIES` includes rows tied with the last row on the ordering columns.

## Question 009

### Question
How do you paginate results in T-SQL?

### Answer
Use `ORDER BY ... OFFSET @skip ROWS FETCH NEXT @take ROWS ONLY`. For deep pages, keyset pagination with `WHERE (Date, Id) > (...)` logic performs better.

## Question 010

### Question
What is `IDENTITY`?

### Answer
A column property that generates sequential numbers on insert, such as `Id int IDENTITY(1,1)`. Retrieve the generated value with `SCOPE_IDENTITY()` or the `OUTPUT` clause. Gaps can occur after rollbacks or restarts.

## Question 011

### Question
What does the `OUTPUT` clause do?

### Answer
It returns rows affected by `INSERT`, `UPDATE`, `DELETE`, or `MERGE`, using `inserted` and `deleted` pseudo-tables, for example returning generated IDs from a multi-row insert.

## Question 012

### Question
How do you handle errors with `TRY...CATCH`?

### Answer
Wrap statements in `BEGIN TRY ... END TRY BEGIN CATCH ... END CATCH` and use `ERROR_NUMBER()`, `ERROR_MESSAGE()`, and `ERROR_LINE()` inside the catch block. Rethrow with `THROW;`.

## Question 013

### Question
What is a stored procedure?

### Answer
A named, compiled set of T-SQL statements with parameters, executed with `EXEC`. Procedures encapsulate logic, reduce network round trips, and allow granting execute permission without table access.

## Question 014

### Question
How do you call a stored procedure with parameters?

### Answer
`EXEC dbo.GetOrders @CustomerId = 42, @From = '2026-01-01';`. Named parameters are clearer than positional ones. Output parameters use the `OUTPUT` keyword on both declaration and call.

## Question 015

### Question
Why should you schema-qualify object names?

### Answer
`dbo.Orders` avoids ambiguity, prevents resolution against the user's default schema, and helps plan caching. Unqualified names can lead to different objects for different users.

## Question 016

### Question
What is `SET NOCOUNT ON` used for?

### Answer
It suppresses "rows affected" messages, reducing network traffic and preventing some client libraries from misinterpreting extra result messages. It is commonly placed at the start of procedures.

## Question 017

### Question
What does `ISNULL` versus `COALESCE` do?

### Answer
Both return the first non-null value. `ISNULL` takes two arguments and uses the first argument's type. `COALESCE` is standard SQL, accepts many arguments, and determines the type by precedence.

## Question 018

### Question
How do temporary tables differ from table variables?

### Answer
`#temp` tables live in tempdb, have statistics and can be indexed, and suit larger intermediate results. Table variables `@t` have limited statistics and suit small sets. Both disappear at the end of their scope.

## Question 019

### Question
What is a common table expression in T-SQL?

### Answer
A named result defined with `WITH name AS (...)` used in the next statement. It improves readability and supports recursion for hierarchies. The preceding statement must end with a semicolon.

## Question 020

### Question
How do you write a `CASE` expression?

### Answer
`CASE WHEN Total > 1000 THEN 'Large' WHEN Total > 100 THEN 'Medium' ELSE 'Small' END`. It returns a value and can be used in `SELECT`, `ORDER BY`, and `WHERE`.

## Question 021

### Question
How do you begin and commit a transaction?

### Answer
`BEGIN TRANSACTION;` followed by statements, then `COMMIT TRANSACTION;` or `ROLLBACK TRANSACTION;` on error. Keep transactions short to reduce locking.

## Question 022

### Question
What does `SET XACT_ABORT ON` do?

### Answer
It makes most runtime errors roll back the entire transaction and abort the batch, which prevents partially applied changes. It is recommended in procedures that use explicit transactions.

## Question 023

### Question
How do you prevent SQL injection in T-SQL?

### Answer
Use parameters from client code, and inside dynamic SQL use `sp_executesql` with parameters. Never concatenate user input into SQL strings; use `QUOTENAME` for identifiers.

## Question 024

### Question
What are views and when do you use them?

### Answer
Stored queries that act as virtual tables, used to simplify complex joins, restrict columns, or provide stable interfaces. They do not store data unless indexed.

## Question 025

### Question
How do you inspect a query's execution plan in SSMS?

### Answer
Enable "Include Actual Execution Plan" or press Ctrl+M, run the query, and review operators, estimated versus actual rows, and warnings like implicit conversions or spills.
