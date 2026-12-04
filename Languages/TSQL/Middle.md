# Transact-SQL (T-SQL) — Middle

## Question 001

### Question
How can a T-SQL procedure inspect transaction state after an error?

### Answer
Use TRY/CATCH and inspect XACT_STATE() inside the handler. A value of -1 indicates an active transaction that cannot be committed and requires rollback.

## Question 002

### Question
How do you design error handling in a transactional procedure?

### Answer
Use `SET XACT_ABORT ON`, begin the transaction inside `TRY`, commit at the end, and in `CATCH` roll back if `@@TRANCOUNT > 0` or `XACT_STATE() <> 0`, then rethrow with `THROW` so callers see the error.

## Question 003

### Question
How do nested transactions behave in SQL Server?

### Answer
Inner `BEGIN TRAN` only increments `@@TRANCOUNT`; inner `COMMIT` decrements it, and only the outermost commit makes changes durable. Any `ROLLBACK` without a savepoint rolls back everything. Use savepoints with `SAVE TRANSACTION` for partial rollback.

## Question 004

### Question
What is parameter sniffing in procedures, and how do you address it?

### Answer
The plan is compiled for the first parameter values and reused. For skewed data, use `OPTION (RECOMPILE)` for infrequent queries, `OPTIMIZE FOR`, Query Store hints or plan forcing, or SQL Server 2022's Parameter Sensitive Plan optimization.

## Question 005

### Question
How does Query Store help diagnose regressions?

### Answer
It captures query plans and runtime statistics over time, showing regressed queries, plan changes, and wait statistics. You can force a previous good plan while investigating the root cause.

## Question 006

### Question
How do you find the most expensive queries on a server?

### Answer
Use Query Store reports or DMVs like `sys.dm_exec_query_stats` joined with `sys.dm_exec_sql_text` and `sys.dm_exec_query_plan`, sorted by total CPU, duration, or logical reads.

## Question 007

### Question
How do you diagnose blocking?

### Answer
Query `sys.dm_exec_requests` and `sys.dm_tran_locks` for blocking session IDs, find the head blocker with its SQL text and open transaction, and use the blocked process report or Extended Events for intermittent issues.

## Question 008

### Question
How do you capture deadlock information?

### Answer
The `system_health` Extended Events session records deadlock graphs by default. Analyze which resources and statements were involved and fix access order, indexing, or transaction length.

## Question 009

### Question
What are Extended Events?

### Answer
A lightweight tracing framework replacing SQL Profiler, capturing events like query completion, waits, errors, and deadlocks with filters and targets such as event files.

## Question 010

### Question
How do you analyze wait statistics?

### Answer
Query `sys.dm_os_wait_stats` or Query Store waits to see where time is spent, such as `PAGEIOLATCH` for disk reads, `LCK_` for locking, `CXPACKET` for parallelism, and `WRITELOG` for log writes. Waits guide where to investigate.

## Question 011

### Question
How do you design indexes for a frequent query?

### Answer
Put equality predicates first in the key, then range or sort columns, include remaining selected columns with `INCLUDE`, and check the actual plan for seeks without key lookups. Consider write overhead.

## Question 012

### Question
What are filtered indexes and their pitfalls?

### Answer
Indexes with a `WHERE` clause covering a subset of rows. Parameterized queries may not use them unless the predicate matches literally, and certain `SET` options are required for modifications.

## Question 013

### Question
When are columnstore indexes useful?

### Answer
For analytical queries scanning and aggregating many rows, as they compress data by column and use batch mode processing. Nonclustered columnstore on OLTP tables enables real-time analytics.

## Question 014

### Question
How do you write performant dynamic search procedures?

### Answer
Avoid catch-all predicates like `(@p IS NULL OR Col = @p)` with a cached plan; build dynamic SQL with only needed predicates via `sp_executesql`, or use `OPTION (RECOMPILE)`.

## Question 015

### Question
How does tempdb affect performance?

### Answer
Temp tables, sorts, hash spills, version store, and table variables use tempdb. Contention or spills slow queries. Configure multiple data files, monitor spills in plans, and avoid unnecessary temp objects.

## Question 016

### Question
What causes sort and hash spills, and how do you fix them?

### Answer
Underestimated row counts lead to insufficient memory grants, spilling to tempdb. Fix statistics, simplify predicates, add indexes for order, or rely on memory grant feedback in newer versions.

## Question 017

### Question
How do you implement optimistic concurrency in T-SQL?

### Answer
Add a `rowversion` column, read it with data, and update with `WHERE Id = @id AND RowVer = @rowver`. If `@@ROWCOUNT = 0`, another session modified the row.

## Question 018

### Question
How do you batch large updates or deletes?

### Answer
Loop with `DELETE TOP (5000) ... WHERE ...` until no rows remain, committing each batch to limit log growth, lock escalation, and blocking. Add delays if replication or log backups need time.

## Question 019

### Question
How do you handle multi-tenant data in T-SQL?

### Answer
Add tenant ID columns with indexes leading by tenant, use row-level security policies to enforce filtering, and watch for skewed tenants affecting plan choices.

## Question 020

### Question
What is row-level security?

### Answer
Security predicates defined with inline functions and security policies that filter rows per user or session context automatically, enforcing tenant or region isolation at the database layer.

## Question 021

### Question
How do you write maintainable stored procedures?

### Answer
Keep them focused, schema-qualify objects, use consistent error handling, avoid business logic sprawl, document parameters, and version them in source control with migration tooling.

## Question 022

### Question
How do you test T-SQL code?

### Answer
Use tSQLt for unit tests with fake tables and spies, run integration tests against databases built from source control, and include performance checks for critical queries.

## Question 023

### Question
How do you deploy schema changes reliably?

### Answer
Use migration tools such as SQL Server Data Tools projects with DACPACs, or migration-based tools like Flyway or DbUp, run them in CI/CD, and review generated scripts for data loss risks.

## Question 024

### Question
What are the risks of triggers?

### Answer
Hidden side effects, performance impact on every write, recursive or cascading triggers, and complex debugging. Handle multi-row operations correctly, and prefer explicit application or procedure logic when possible.

## Question 025

### Question
How do you diagnose a query that is fast in SSMS but slow from the application?

### Answer
Different `SET` options such as `ARITHABORT` produce different cached plans, so the application may use a plan sniffed with unrepresentative parameters. Compare plans from the plan cache or Query Store for the application's session settings.
