# SQL JuniorPlus Interview Questions

Question-answer interview preparation file for SQL at JuniorPlus level.

## Question 001

### Question
In what logical order are the clauses of a SELECT query processed?

### Answer
In a typical query block, `FROM` and joins form rows, `WHERE` filters them, `GROUP BY` forms groups, and `HAVING` filters groups. Window calculations and the select list produce output values, then `DISTINCT`, final `ORDER BY`, and the row limit apply where specified. The optimizer can choose any physical plan that preserves these semantics. Knowing this order explains many rules and errors: aggregates cannot appear in `WHERE` because groups do not exist yet; window functions cannot be filtered in `WHERE` because they are computed later, so you wrap the query and filter outside; and `DISTINCT` operates on the final projected columns. It also explains why a row limit without `ORDER BY` returns arbitrary rows: limiting happens last, on whatever order the plan produced.

## Question 002

### Question
How does logical query order affect the use of column aliases?

### Answer
Although `SELECT` is written first, a select-list alias is generally available to the final `ORDER BY` and unavailable to `WHERE` in the same query block. To filter on a calculated alias portably, put the calculation in a derived table and filter in the outer query. For example, `SELECT * FROM (SELECT id, quantity * unit_price AS subtotal FROM order_lines) t WHERE subtotal > 100` works everywhere, as does a CTE. Alternatives are repeating the expression in `WHERE`, or engine-specific features such as `CROSS APPLY (SELECT ... AS subtotal)` in SQL Server or `LATERAL` in PostgreSQL. Some engines, such as MySQL and PostgreSQL, accept aliases in `GROUP BY` or `HAVING` as an extension, but relying on that makes queries less portable and can confuse readers when an alias shadows a column name.

## Question 003

### Question
Why is a group aggregate unavailable in WHERE at the same query level?

### Answer
A row must pass `WHERE` before it contributes to a group. To keep customers with at least two orders, use `GROUP BY customer_id HAVING COUNT(*) >= 2`. A separate subquery in `WHERE` can calculate its own aggregate. For example, `WHERE total > (SELECT AVG(total) FROM orders)` compares each row with an aggregate computed independently, which is valid because the subquery is a separate query block. Window functions offer another approach: compute `COUNT(*) OVER (PARTITION BY customer_id)` in a derived table and filter on it outside, which keeps individual rows instead of collapsing them into groups. Mixing up row-level and group-level conditions is one of the most common sources of wrong report numbers, so it helps to state for each condition whether it applies to rows or groups.

## Question 004

### Question
What is a correlated subquery?

### Answer
A correlated subquery references a column supplied by an enclosing query. In `SELECT c.id FROM customers c WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id)`, the inner condition uses the current customer's ID. Logically, the subquery is evaluated once per outer row, which is a useful mental model but not a performance prediction: optimizers usually transform correlated `EXISTS` and `IN` into semi-joins, and correlated scalar subqueries into joins with aggregation. Correlated subqueries are natural for questions like "the latest order per customer" or "employees earning more than their department average". When the optimizer cannot decorrelate them, execution can degrade to nested loops over large inputs, so check the plan and make sure the correlated column is indexed.

## Question 005

### Question
What is the difference between correlated and non-correlated subqueries?

### Answer
An independent subquery can be understood on its own, such as the average salary across all employees. A correlated subquery can compute the average for the outer employee's department. Correlation describes a dependency in the SQL text. The optimizer may implement either form using a join. A non-correlated subquery can often be evaluated once and its result reused, for example a list of IDs for `IN` or a single scalar value. A correlated one depends on each outer row, so the engine must either repeat it, cache results for repeated outer values, or rewrite it. Readability is often the deciding factor: correlated forms express "for each row" questions directly, while joins or window functions may express the same logic more efficiently for large sets.

## Question 006

### Question
When would you use EXISTS instead of IN?

### Answer
Use `IN` for membership in a list or single-column result. Use `EXISTS` when the question is whether any related row meets one or more conditions, such as an unpaid order for this customer. Equivalent forms can have the same plan, so compare plans before making a speed claim. `EXISTS` handles multi-column conditions naturally, such as matching on both customer and date range, whereas `IN` needs row-value constructors that some engines lack. For negation, the difference is substantial: `NOT IN` returns no rows if the subquery produces a null, while `NOT EXISTS` behaves as intended. Many older performance tips claiming `EXISTS` is always faster date from optimizers that did not convert both into semi-joins; modern engines usually treat them alike.

## Question 007

### Question
How does NULL affect IN and NOT IN?

### Answer
`2 IN (1, NULL)` is unknown because there is no definite match and one comparison is unknown. Its negation is also unknown, so neither predicate keeps the row in `WHERE`. A definite match still wins. To express absence of a related row, use `NOT EXISTS` with an explicit matching condition. The practical trap: `SELECT * FROM customers WHERE id NOT IN (SELECT customer_id FROM orders)` returns nothing at all if any order has a null `customer_id`, even though many customers have no orders. The bug can appear suddenly in production when the first null is inserted. If you must use `NOT IN`, filter nulls inside the subquery with `WHERE customer_id IS NOT NULL`, or make the column `NOT NULL` so the issue cannot arise.

## Question 008

### Question
What is NOT EXISTS used for?

### Answer
`NOT EXISTS` is true when the subquery returns zero rows. For example, `SELECT c.id FROM customers c WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id)` finds customers who have never placed an order. Typical uses include finding orphaned records, products never sold, users without a required profile, and rows in a staging table that are not yet in the target table. It is null-safe, unlike `NOT IN`, and states the intent directly. Optimizers usually execute it as an anti-join, which is efficient when the correlated column in the subquery is indexed. Additional conditions inside the subquery refine the question, for instance "customers with no paid orders in the last year", without affecting the outer rows.

## Question 009

### Question
What is an anti-join?

### Answer
An anti-join returns each left input row for which no right row satisfies the join condition. A correlated `NOT EXISTS` expresses it directly. With `LEFT JOIN ... WHERE right_id IS NULL`, test a right-hand column guaranteed non-null on a match, such as its primary key; testing a nullable column would wrongly include rows that matched a right row whose value happened to be null. A third form, `EXCEPT`, compares whole projected rows rather than join conditions. The `LEFT JOIN` form can produce duplicates before filtering and is sometimes less clear, but optimizers commonly recognize it as an anti-join too. In plans, look for operators such as "Anti Semi Join" in SQL Server or "Hash Anti Join" in PostgreSQL.

## Question 010

### Question
What is a semi-join?

### Answer
A semi-join retains each left input row with at least one match on the right. With `EXISTS`, a customer with five orders still appears once if there was one customer row in the input. An ordinary inner join would produce five matching pairs. This difference is why adding `DISTINCT` after a join is often a symptom of a query that should have been a semi-join: the join multiplies rows, then `DISTINCT` spends extra work removing them, and it may also wrongly merge rows that were legitimately identical. Semi-joins can stop searching after the first match, which makes them efficient. `IN (subquery)` and `EXISTS` both express semi-joins, and plans show them as semi-join operators.

## Question 011

### Question
What is a window function?

### Answer
A window function calculates a value using related rows while preserving each input row. For example, `AVG(salary) OVER (PARTITION BY department_id)` displays the department average beside every employee's salary. Unlike `GROUP BY`, which collapses rows into one per group, window functions keep detail and add computed columns. Categories include ranking functions (`ROW_NUMBER`, `RANK`, `DENSE_RANK`, `NTILE`), offset functions (`LAG`, `LEAD`, `FIRST_VALUE`, `LAST_VALUE`), and aggregates used with `OVER` (`SUM`, `COUNT`, `AVG`). They are evaluated after `WHERE`, `GROUP BY`, and `HAVING`, so filtering on their results requires an outer query or a `QUALIFY` clause in engines that support it, such as Snowflake, BigQuery, and DuckDB. They replace many self-joins and correlated subqueries.

## Question 012

### Question
What does ROW_NUMBER() do?

### Answer
`ROW_NUMBER()` assigns consecutive integers starting at 1 within each partition. For reproducible numbering, order by columns that distinguish every row, such as `ORDER BY score DESC, player_id` when each player appears once. Without a unique ordering, rows with equal values can receive different numbers on different executions, which causes flaky results in deduplication and pagination. Typical uses are "top N per group" queries, for example the latest order per customer with `ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY created_at DESC, id DESC)` and an outer filter `rn = 1`; selecting one survivor among duplicates; and numbering rows for display. Unlike `RANK`, it never produces ties, so exactly one row gets each number.

## Question 013

### Question
What does RANK() do?

### Answer
`RANK()` gives tied ordering values the same position and leaves gaps afterward. With scores 90, 90, 80 and descending score order, the ranks are 1, 1, 3. Use it for competition standings, where two athletes sharing first place means nobody is second. The gap equals the number of tied rows minus one. Filtering by `RANK() <= 3` can return more than three rows when ties exist, which is often the desired behavior for "top three scores including ties". Like other ranking functions, it requires `ORDER BY` inside `OVER` and restarts within each partition. Choosing between `ROW_NUMBER`, `RANK`, and `DENSE_RANK` depends on how ties should be reported, so clarify that requirement before writing the query.

## Question 014

### Question
What does DENSE_RANK() do?

### Answer
`DENSE_RANK()` counts distinct ordering values encountered in a partition. Scores 90, 90, 80 rank 1, 1, 2 in descending order. Filtering to dense rank 2 returns all rows with the second distinct score. This makes it the right tool for questions like "the second-highest salary" or "products in the top three price levels", where ties should share a level and no levels should be skipped. With `RANK`, the second distinct value might have rank 3, so the filter `= 2` would return nothing. The maximum dense rank in a partition equals the number of distinct ordering values in it. As with other ranking functions, results depend on the ordering columns, so nulls and their sort position should be considered.

## Question 015

### Question
What is PARTITION BY in window functions?

### Answer
`PARTITION BY` restarts the calculation for each group of partition-key values. For example, adding `PARTITION BY customer_id` to a row number lets every customer's first order receive the number 1. Without `PARTITION BY`, the whole result set is one partition. Unlike `GROUP BY`, partitioning does not reduce the number of rows: each row keeps its detail and receives the value computed over its partition. Several window functions in one query can use different partitions, for example a customer's order count and the region's total revenue side by side. Partitioning by many distinct values on large data requires sorting or hashing, so an index whose leading columns match the partition and order keys can help the engine avoid a sort.

## Question 016

### Question
What does ORDER BY inside OVER() control?

### Answer
It defines the sequence and ties for the window calculation. An aggregate window may also use that order to define its frame. Specify a separate outer `ORDER BY` if the displayed rows must appear in a particular order. The window's ordering is independent of the result order: rows may be numbered by date but returned in any order unless the outer query sorts them. A subtle point concerns aggregates: `SUM(amount) OVER (ORDER BY day)` uses the default frame `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`, which includes all rows with the same `day` as the current row, so tied rows show the same running total. Specifying `ROWS` and a unique tie-breaker gives a strictly row-by-row result.

## Question 017

### Question
How do you calculate a running total?

### Answer
A running total adds each entry to the total of the preceding entries for the same account.

```sql
SELECT account_id, entry_id, amount,
       SUM(amount) OVER (
           PARTITION BY account_id
           ORDER BY posted_at, entry_id
           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS balance
FROM ledger
ORDER BY account_id, posted_at, entry_id;
```

The unique entry ID settles ties in posting time. For successive amounts of 10, 5, and −3 in one account, the balances are 10, 15, and 12. A new account starts its own total. The explicit `ROWS` frame avoids the default `RANGE` frame, which would give tied rows the same total and is often slower. Older techniques — self-joins or correlated subqueries summing all earlier rows — scale quadratically and should be replaced by window functions.

## Question 018

### Question
How do you find duplicates with ROW_NUMBER()?

### Answer
First decide which rows represent the same entity and which one to keep. This query treats a known email as the duplicate key and keeps its lowest user ID.

```sql
WITH ranked AS (
    SELECT id, ROW_NUMBER() OVER (PARTITION BY email ORDER BY id) AS rn
    FROM users
    WHERE email IS NOT NULL
)
SELECT id FROM ranked WHERE rn > 1;
```

If IDs 4, 7, and 9 share an email, the query returns 7 and 9. Missing emails are excluded because they give no evidence that the users are the same person. Before deleting the returned rows, repoint or merge their dependent data, such as orders, to the survivor, and consider normalizing values first — trimming and lowercasing emails — so near-duplicates are detected. Then add a unique constraint to stop new duplicates.

## Question 019

### Question
What is keyset pagination?

### Answer
Keyset pagination uses the last row's ordering values as a cursor. For ascending unique IDs, the next page uses `WHERE id > :last_id ORDER BY id LIMIT 20` in PostgreSQL, with the value bound by the client. A matching index lets the next read start near the cursor. For sorting by a non-unique column, include a tie-breaker in both the order and the cursor: `WHERE (created_at, id) > (:last_created_at, :last_id) ORDER BY created_at, id`, supported by an index on `(created_at, id)`; engines without row-value comparison need the expanded form `created_at > :c OR (created_at = :c AND id > :i)`. Keyset pagination is stable under inserts and deletes and fast at any depth, but it does not support jumping to an arbitrary page number, which suits infinite scrolling and APIs.

## Question 020

### Question
Why can OFFSET pagination become slow?

### Answer
With `OFFSET 100000 LIMIT 20`, the engine generally must produce or traverse 100,020 ordered rows to return 20. Inserts or deletes between requests can also shift page boundaries. A cursor on a stable ordering key avoids scanning a growing prefix. The cost grows linearly with page depth, so the first pages are fast in testing while deep pages, often requested by crawlers or export scripts, become expensive and consume server resources. A typical user-visible symptom of shifting boundaries is the same item appearing on two consecutive pages, or an item being skipped. Mitigations when offset pagination must stay include limiting maximum page depth, using covering indexes to make skipping cheaper, and the "deferred join" technique of paging over IDs first and then joining for details.

## Question 021

### Question
What makes a predicate sargable?

### Answer
A sargable predicate can be used as a search bound for an access method such as a B-tree index. `created_at >= :start AND created_at < :end` gives the engine two bounds on the indexed value. The optimizer can still choose a scan if most rows qualify. "Sargable" comes from "Search ARGument ABLE". Typical non-sargable patterns wrap the column in a function or expression, such as `YEAR(created_at) = 2026`, `amount * 1.19 > 100`, or `ISNULL(status, 'x') = 'x'`; use leading wildcards like `LIKE '%abc'`; or compare against values of a different type, causing implicit conversion of the column. Rewriting the predicate to leave the indexed column alone on one side, for example `amount > 100 / 1.19`, usually restores index use.

## Question 022

### Question
Why can functions on indexed columns hurt performance?

### Answer
An ordinary index on `email` orders the stored values. A predicate on `LOWER(email)` may require evaluating each value unless the engine can transform the predicate or has an index on that expression. Verify the access condition in the plan. The same applies to date functions, string manipulation, and arithmetic on the column. Solutions include rewriting the condition as a range on the raw column, creating an expression index (`CREATE INDEX ON users (LOWER(email))` in PostgreSQL), indexing a computed or generated column (SQL Server and MySQL), or storing the value already normalized. Case-insensitive collations can also remove the need for `LOWER`. Functions can also hurt row estimates, because statistics describe raw column values rather than function results.

## Question 023

### Question
When does an index cover a query?

### Answer
An index covers a query when it contains every column needed for output and evaluation. An index on `(customer_id, status)` can cover `SELECT status FROM orders WHERE customer_id = :id`. Some engines still need base-table visibility checks: PostgreSQL's index-only scans must consult the visibility map, and they visit the table for pages not marked all-visible, which depends on recent vacuuming. Covering avoids the expensive lookups from each index entry back to the table row, which matter most when many rows match. The trade-off is wider indexes that cost more storage and slower writes. Adding columns to cover every query is not sustainable, so focus on frequent, performance-critical queries and verify with plans showing no lookups.

## Question 024

### Question
What is an included column in an index?

### Answer
In engines supporting `INCLUDE`, a non-key column is stored as leaf-level payload. For example, an index keyed on customer ID can include the order total for output. The included total adds storage and write cost and supplies no ordering by total. SQL Server and PostgreSQL (since version 11) support `INCLUDE`. Included columns do not count toward key size limits, can have types that are not allowed as keys, and do not affect uniqueness, so a unique index on `email` can include `name` without making the pair the unique key. They make an index covering for specific queries without changing its ordering. Using them requires the same discipline as adding key columns: each included column increases index size and update cost.

## Question 025

### Question
How does a clustered rowstore index organize data in SQL Server?

### Answer
The leaf level contains the table rows in clustered-key order. There is one such organization per table. Pages can occupy different locations on disk, and queries require an explicit `ORDER BY` for a guaranteed result order. By default, the primary key becomes the clustered index, but they can differ. A good clustered key is narrow, unique, stable, and ideally ever-increasing, such as an identity column, because every nonclustered index stores it as the row locator, and random keys cause page splits. Range queries on the clustered key are efficient, since matching rows are stored together. A table without a clustered index is a heap. PostgreSQL has no equivalent maintained structure; its `CLUSTER` command reorders a table once.

## Question 026

### Question
How does a nonclustered rowstore index work in SQL Server?

### Answer
It stores a separate tree of index keys, optional payload, and a locator for the base row. A lookup uses the clustered key for a clustered table or a row identifier for a heap. A covering index can supply the requested columns directly. When the index does not cover the query, each matching row requires a key lookup into the clustered index, which appears as "Key Lookup" in plans; for a handful of rows this is cheap, but for thousands it becomes expensive, and the optimizer may choose a full scan instead. A table can have many nonclustered indexes, each adding write overhead. Filtered nonclustered indexes, which include only rows matching a predicate, are useful for skewed data like "only active orders".

## Question 027

### Question
How does predicate selectivity affect index use?

### Answer
Selectivity is the fraction of input rows expected to pass a predicate. If a customer ID matches 5 of a million orders, an index can skip almost the entire table. For a common status matching most orders, reading the table sequentially may cost less. The tipping point depends on whether the index covers the query, the cost of random versus sequential I/O, caching, and table width, so it can be anywhere from well under 1% to more than 30% of rows. Skewed data complicates this: the same predicate column can be highly selective for one value and not for another, which leads to different optimal plans for different parameters. Partial or filtered indexes target only the selective subset.

## Question 028

### Question
What is cardinality?

### Answer
In a plan, cardinality means the number of rows flowing through an operator. In descriptions of column data, it often means the number of distinct values. A million orders can therefore have a million input rows but only four distinct status values. A column with many distinct values relative to row count is called high-cardinality, such as email or order ID, and is usually a good candidate for selective index lookups; low-cardinality columns, such as booleans or status, rarely benefit from an index on their own. Cardinality estimation, the optimizer's prediction of row counts at each step, is the single biggest factor in plan quality: underestimates lead to nested loops over huge inputs, while overestimates lead to excessive memory grants and scans.

## Question 029

### Question
What statistics does a query optimizer use?

### Answer
Statistics summarize properties such as table size, distinct values, null frequency, and the distribution of column values. The optimizer uses them to estimate how many rows a filter or join will produce and to compare possible plans. Distributions are typically stored as histograms over a sample of rows, plus lists of most common values in PostgreSQL. Multi-column statistics capture correlations between columns, for example that `city` and `postal_code` are not independent; without them, the optimizer multiplies selectivities and underestimates. Statistics are created automatically on indexed and filtered columns in most engines and refreshed by auto-update or autovacuum thresholds, or manually with `ANALYZE` or `UPDATE STATISTICS`. Sampling means estimates can be wrong for rare values.

## Question 030

### Question
Why do stale statistics cause bad query plans?

### Answer
After a large load, an old histogram might predict ten matching orders when there are now a million. Repeated index lookups chosen for ten rows could then dominate execution time. Compare actual and estimated rows and check when the relevant statistics were collected. Automatic updates are triggered by thresholds — such as a percentage of modified rows — that large tables reach slowly, and newly inserted values beyond the histogram's highest bound, such as today's dates, are particularly prone to underestimation ("ascending key problem"). Typical fixes are updating statistics after bulk loads, increasing sample sizes for skewed columns, and scheduling regular maintenance. Updating statistics usually invalidates cached plans, so the next execution compiles with fresh estimates.

## Question 031

### Question
What is parameter sniffing in SQL Server?

### Answer
At compilation, SQL Server can use the current parameter value to estimate cardinality and choose a plan. Reusing the plan saves compilation work and often works well when later values match similar numbers of rows. This behavior applies to stored procedures, parameterized queries from applications, and `sp_executesql`. It is generally beneficial: estimates based on an actual value are more accurate than generic averages. Problems arise only with skewed data, where the first value compiled is unrepresentative. Other engines have similar mechanisms, such as PostgreSQL's choice between custom and generic plans for prepared statements and Oracle's bind variable peeking with adaptive cursor sharing. SQL Server 2022 adds Parameter Sensitive Plan optimization, which caches multiple plans for different value ranges.

## Question 032

### Question
How can parameter sniffing cause performance problems?

### Answer
A lookup plan compiled for a customer with two orders can do thousands of expensive lookups for a large customer. Compare actual plans, parameter values, and logical reads for both cases before changing indexes or compilation behavior. The symptom is often a query that is "sometimes slow" or suddenly slow after a restart or plan eviction, depending on which value happened to compile first. Remedies include better indexes that make one plan good for all values, `OPTION (RECOMPILE)` for infrequent queries with variable selectivity, `OPTIMIZE FOR` a representative value, splitting code paths for small and large cases, or Query Store plan forcing. Using local variables to hide parameter values, a traditional trick, gives generic estimates that may be mediocre for everyone.

## Question 033

### Question
What is a query plan cache?

### Answer
A plan cache keeps compiled execution plans for reuse. Eligible executions can avoid repeated optimization work. Reuse depends on the engine, statement and session context, and plans can be evicted or invalidated. In SQL Server, matching requires identical statement text and compatible session settings, so queries built with concatenated literal values create a separate plan for each value, bloating the cache and wasting CPU on compilation; parameterization solves this. Plans are invalidated by schema changes, statistics updates, and memory pressure. PostgreSQL caches plans per session for prepared statements rather than globally. Inspecting the cache — for example through `sys.dm_exec_query_stats` or Query Store — reveals the most expensive queries in a system.

## Question 034

### Question
What does it mean to recompile a query?

### Answer
The engine optimizes the statement again, potentially using updated statistics or current parameter values. Targeted recompilation can help an infrequent, highly variable query. Recompiling a frequently executed cheap query can spend more CPU on planning than execution. Recompilation happens automatically when schema or statistics change, and it can be requested with `OPTION (RECOMPILE)` for a statement, `WITH RECOMPILE` for a procedure, or `sp_recompile` to invalidate cached plans. A benefit of statement-level recompilation is that the optimizer can embed actual parameter values and simplify predicates such as optional filters (`@status IS NULL OR status = @status`). Monitoring compilation rates helps detect excessive recompilation caused by temporary table changes or unstable settings.

## Question 035

### Question
What is a transaction isolation level?

### Answer
An isolation level defines which effects of concurrent transactions a transaction may observe. Choose it from the rule the application must preserve, then account for the locks, row versions, or retries the engine uses to provide that guarantee. The SQL standard defines four levels — `READ UNCOMMITTED`, `READ COMMITTED`, `REPEATABLE READ`, and `SERIALIZABLE` — by the anomalies they prevent: dirty reads, non-repeatable reads, and phantoms. Engines implement them differently, and some add levels such as SQL Server's `SNAPSHOT`. Defaults also differ: `READ COMMITTED` in PostgreSQL, SQL Server, and Oracle, and `REPEATABLE READ` in MySQL InnoDB. Higher levels prevent more anomalies but increase blocking or the likelihood of serialization failures, so applications must handle retries.

## Question 036

### Question
What is READ COMMITTED?

### Answer
`READ COMMITTED` prevents dirty reads. Two statements in one transaction can still observe different committed values. PostgreSQL gives each ordinary `SELECT` a fresh statement snapshot. SQL Server can implement this level using locks or row versions depending on configuration: by default, readers take short shared locks and can be blocked by writers, while with `READ_COMMITTED_SNAPSHOT` enabled — the default in Azure SQL Database — readers see the last committed version and are not blocked. Because values can change between statements, read-then-write logic, such as checking a balance and then debiting it in separate statements, is vulnerable to lost updates at this level unless protected by atomic updates, row locks like `SELECT ... FOR UPDATE`, or optimistic version checks.

## Question 037

### Question
What is REPEATABLE READ?

### Answer
`REPEATABLE READ` prevents another transaction's committed update from changing a value when the same row is reread. The standard permits phantom rows at this level. PostgreSQL uses a transaction snapshot and also prevents phantoms, though serialization anomalies remain possible; concurrent updates to the same row cause one transaction to fail with a serialization error that must be retried. SQL Server implements it with shared locks held until the transaction ends, which can block writers significantly. MySQL InnoDB uses it as the default, with consistent snapshot reads for plain `SELECT` and next-key locks for locking reads, which prevent many phantoms. Because implementations differ so much, behavior should be verified on the actual engine rather than assumed from the standard.

## Question 038

### Question
What is SERIALIZABLE?

### Answer
Committed transactions running at `SERIALIZABLE` have an outcome consistent with some one-at-a-time execution. Depending on the engine, conflicting transactions may wait or one may abort. After a serialization failure, retry the whole transaction against fresh data. SQL Server implements it with range locks, which block concurrent inserts into ranges that were read and can cause deadlocks; PostgreSQL uses Serializable Snapshot Isolation, which tracks read-write dependencies and aborts transactions that would create an anomaly, with little blocking. Serializable isolation simplifies reasoning about invariants spanning several rows, such as "at least one doctor on call", but applications must implement retry logic, and throughput can drop under high contention.

## Question 039

### Question
What is SNAPSHOT isolation?

### Answer
Under snapshot isolation, ordinary reads see a consistent transaction snapshot plus the transaction's own writes. Conflicting writes to the same row can cause an abort. Transactions updating different rows can still jointly violate a rule checked against the snapshot. This anomaly is called write skew: two doctors each see that another doctor is on call and both go off call, leaving nobody. Snapshot isolation avoids reader-writer blocking, making it attractive for mixed workloads with reports and updates. In SQL Server, it must be enabled per database (`ALLOW_SNAPSHOT_ISOLATION`) and uses row versions stored in `tempdb`. PostgreSQL's `REPEATABLE READ` is effectively snapshot isolation. Preventing write skew requires `SERIALIZABLE`, explicit locks, or constraints that materialize the rule.

## Question 040

### Question
What is a dirty read?

### Answer
A transaction observes a change that another transaction has yet to commit. If the writer rolls back, the reader may already have acted on a value that never became committed. Dirty reads are possible only under `READ UNCOMMITTED`, which in SQL Server is also triggered by the `NOLOCK` table hint. `NOLOCK` is sometimes used to avoid blocking in reports, but it can return uncommitted data, skip rows, or read the same row twice during page splits, producing wrong totals. PostgreSQL never performs dirty reads; its `READ UNCOMMITTED` behaves like `READ COMMITTED`. Instead of `NOLOCK`, row versioning such as `READ_COMMITTED_SNAPSHOT` gives non-blocking reads that only see committed data.

## Question 041

### Question
What is a non-repeatable read?

### Answer
A transaction reads a row twice and sees a different value because another transaction committed an update between the reads. For example, a second read of order 7 sees its status change from pending to paid. This is allowed under `READ COMMITTED` and prevented under `REPEATABLE READ` and stronger levels. It matters when a transaction makes decisions based on an earlier read: a price checked at the start of checkout may have changed by the time the order is written. Solutions include reading and writing in a single atomic statement, locking the row with `SELECT ... FOR UPDATE` or `UPDLOCK`, raising the isolation level, or using optimistic concurrency that detects the change when writing.

## Question 042

### Question
What is a phantom read?

### Answer
A transaction repeats a predicate query and finds a different set of matching rows after a concurrent commit. For example, a second count of open orders sees a newly inserted open order. Phantoms differ from non-repeatable reads because the change is in which rows match, not in the values of rows already read. They threaten logic such as "allow the booking if fewer than ten reservations exist": two transactions can each count nine and both insert. The standard prevents phantoms only at `SERIALIZABLE`, implemented through range or predicate locks in SQL Server, while snapshot-based engines avoid seeing them within the transaction but may still allow conflicting inserts unless serializable checks or constraints are used.

## Question 043

### Question
What is a database deadlock?

### Answer
A cycle of waits prevents transactions from making progress. For example, one holds a lock on A and waits for B while the other holds B and waits for A. Engines typically abort a victim so the other transaction can finish. The victim receives an error — SQL Server error 1205, or PostgreSQL's "deadlock detected" — and its work is rolled back. Deadlocks are not just two-table problems: they also arise from different index access paths to the same rows, foreign key checks, lock escalation, and range locks under serializable isolation. Occasional deadlocks are normal in busy systems and should be handled by retrying, but frequent ones indicate design problems worth investigating with deadlock graphs or logs.

## Question 044

### Question
How can deadlocks be reduced?

### Answer
Access shared resources in a consistent order, keep transactions short, and index search conditions to reduce rows touched. Use the actual deadlock graph to identify the cycle. Retry the victim's whole transaction with bounded backoff when replay is safe. Further techniques: avoid user interaction or external calls inside transactions; acquire the strongest lock you will need first, for example `SELECT ... FOR UPDATE` before updating, rather than upgrading shared locks later; use row versioning to remove reader-writer conflicts; batch large updates into smaller transactions; and avoid unnecessary serializable isolation. In SQL Server, the `system_health` extended event session captures deadlock graphs automatically; PostgreSQL logs details when `log_lock_waits` and deadlock logging are configured.

## Question 045

### Question
What is lock escalation in SQL Server?

### Answer
SQL Server can replace many fine-grained locks with a coarser one, often a table lock, to limit lock-management overhead. This may block unrelated work on that table. Smaller committed batches can reduce the lock footprint if the operation permits them. Escalation is attempted when a single statement acquires roughly 5,000 locks on one object, or under lock memory pressure. A large update or delete can therefore suddenly block every other user of the table. Options include batching, so each transaction stays under the threshold, changing the table's `LOCK_ESCALATION` setting (for example to `AUTO` for partition-level escalation on partitioned tables), and ensuring indexes support the statement so it touches fewer rows. PostgreSQL does not escalate row locks.

## Question 046

### Question
What is a row lock?

### Answer
A row-level lock protects an individual row or its index key against incompatible access. Two writers modifying the same row normally conflict. Access to unrelated rows can proceed, subject to other locks and isolation rules. Row locks provide high concurrency for OLTP workloads where many sessions modify different rows. They are taken automatically by updates and deletes and explicitly by locking reads such as `SELECT ... FOR UPDATE` in PostgreSQL and MySQL, or `WITH (UPDLOCK, ROWLOCK)` hints in SQL Server. PostgreSQL stores row lock information in the row itself, so it can lock any number of rows without escalation. Options like `NOWAIT` and `SKIP LOCKED` control behavior when a row is already locked, useful for job queues.

## Question 047

### Question
What is a table lock?

### Answer
It covers a whole table. The lock mode determines which other operations can proceed. For example, an exclusive table lock blocks other writers even if they target different rows. Table-level locks are also taken implicitly by DDL operations: `ALTER TABLE` often needs an exclusive lock, which can wait behind long-running queries and then block every new query behind it, causing an outage even though the change itself is quick — a classic migration problem. Engines use intent locks at table level to signal row-level locking. Explicit table locks (`LOCK TABLE` in PostgreSQL, `TABLOCKX` hints in SQL Server) are occasionally used for bulk operations, but they reduce concurrency, so use lock timeouts for DDL.

## Question 048

### Question
What is optimistic concurrency?

### Answer
Optimistic concurrency lets a reader remember a version and checks it at write time. Include the old version in the update predicate and advance it atomically. If no row matches, reload and resolve the conflict or report that the row was deleted. A typical statement is `UPDATE products SET price = :price, version = version + 1 WHERE id = :id AND version = :old_version`, followed by checking the affected row count. No locks are held between reading and writing, which suits web applications where users edit data for minutes. It works well when conflicts are rare; under heavy contention, retries become expensive. ORMs support it through concurrency tokens, such as `[Timestamp]`/`rowversion` in Entity Framework or `@Version` in JPA.

## Question 049

### Question
What does row versioning mean in an MVCC engine?

### Answer
The engine retains multiple versions of rows so a reader can see the version visible to its snapshot while another transaction writes. Long-lived snapshots can delay cleanup and increase storage use. This is multi-version concurrency control (MVCC), used by PostgreSQL, Oracle, MySQL InnoDB, and SQL Server when snapshot-based isolation is enabled. Readers do not block writers, and writers do not block readers. PostgreSQL stores old versions in the table itself and removes them with `VACUUM`, while Oracle and InnoDB use undo logs, and SQL Server uses a version store in `tempdb`. A forgotten open transaction or long report can keep old versions alive, causing table bloat in PostgreSQL or a growing version store in SQL Server.

## Question 050

### Question
What does SQL Server rowversion represent?

### Answer
A `rowversion` column receives an automatically generated eight-byte database counter on insert or update, even for an update that assigns the same values. Use the previously read token to detect a stale edit. Its deprecated synonym `timestamp` has no calendar-time meaning. The value is unique within the database and increases monotonically, so it is also useful for change tracking: an incremental sync can select rows with `rowversion` greater than the last value processed. A table can have only one such column, and its value cannot be set manually. Entity Framework maps it as a concurrency token, adding the version to update predicates automatically. Other engines use explicit integer version columns or, in PostgreSQL, the system column `xmin` for similar purposes.

## Question 051

### Question
What is a lost update?

### Answer
Two sessions read a stock count of 10, each subtracts one locally, and both write 9. One sale disappears from the count. An atomic `UPDATE stock SET qty = qty - 1 WHERE id = :id AND qty > 0` handles the decrement and availability check together. Check the affected row count: zero means the item was out of stock or missing. Lost updates happen with read-modify-write patterns at `READ COMMITTED`, which is the default in most engines, and are especially common in ORM code that loads an entity, changes a property, and saves it. Other remedies are pessimistic locking with `SELECT ... FOR UPDATE`, optimistic concurrency with version columns, or higher isolation levels that detect the conflict and require a retry.

## Question 052

### Question
What is an upsert?

### Answer
An upsert inserts a new row or updates the existing row for a conflicting key. In PostgreSQL, `INSERT ... ON CONFLICT (key) DO UPDATE` can use a unique index to arbitrate concurrent inserts. Decide which columns an incoming record is allowed to replace, for example updating a product's price but never its creation date, and refer to incoming values through `EXCLUDED`. MySQL offers `INSERT ... ON DUPLICATE KEY UPDATE`, SQLite supports `ON CONFLICT`, and SQL Server typically uses `MERGE` or an update-then-insert pattern with appropriate locking hints. A naive "check if exists, then insert or update" in application code is racy: two concurrent requests can both see no row and both insert, so the database-level unique constraint is essential.

## Question 053

### Question
What should you verify before using MERGE?

### Answer
Verify that each target key matches at most one source row, that a unique constraint enforces the intended identity, and that concurrent attempts have a defined outcome. Syntax, locking, and error behavior vary by engine. Test duplicates and simultaneous inserts on the deployed version. In SQL Server, `MERGE` has a history of documented bugs and, without a `HOLDLOCK` or serializable hint, two sessions can both decide to insert the same key, so one fails with a duplicate key error. If the source contains duplicate keys, the statement fails because a target row would be modified twice. Also check trigger behavior, the `OUTPUT` clause, and whether `WHEN NOT MATCHED BY SOURCE THEN DELETE` might remove more rows than intended.

## Question 054

### Question
What makes stored data consistent?

### Answer
Data is consistent with a rule when every accepted state satisfies it. A foreign key can ensure each order belongs to an existing customer. A transaction can keep a debit and its corresponding credit together as one change. Consistency rules come in layers: data types and `NOT NULL` for individual values, `CHECK` constraints for rows, unique and foreign key constraints across rows and tables, and transactional logic or triggers for rules that span many rows, such as "account balance equals the sum of ledger entries". Rules enforced only in one application can be broken by other writers, scripts, or concurrency, so the most important invariants belong in the database. Derived data needs a defined way to stay in sync.

## Question 055

### Question
What is eventual consistency?

### Answer
Eventual consistency means that, once updates cease and propagation succeeds, copies converge under the system's conflict-resolution rules. Immediately after checkout, the primary may contain the order while a search index still shows no result. There is no inherent maximum delay. It appears with asynchronous read replicas, caches, search indexes, data warehouses fed by ETL, and microservices exchanging events. Applications must be designed for it: reading your own writes from the primary after a change, showing "processing" states, using idempotent consumers, and reconciling periodically. Replication lag monitoring tells you how stale replicas are. Eventual consistency enables availability and scale, but it is a deliberate trade-off that should be visible in requirements, not a surprise discovered in production.

## Question 056

### Question
How do database constraints and application validation complement each other?

### Answer
The application can reject a malformed order early and explain the issue to the user. A database constraint enforces a rule for every writer, including imports and concurrent requests. For email uniqueness, validate in the UI and handle a unique-constraint violation on save. Application validation gives good user experience, can express complex rules involving external services, and avoids unnecessary database round trips. Database constraints are the last line of defense: they are atomic with writes, unaffected by race conditions, and cannot be bypassed by a forgotten code path. Treat constraint violations as expected outcomes, mapping specific errors — such as the unique constraint's name — to user-friendly messages instead of generic server errors.

## Question 057

### Question
Why should important invariants exist in the database?

### Answer
Two requests can both check that a username is available before either inserts it. A unique constraint arbitrates the race at write time. Put rules shared by all writers in constraints where expressible, and return meaningful errors to callers. Databases often outlive the applications that write to them, and data is modified by migrations, admin scripts, ETL jobs, and new services written by different teams. Each of these could skip application-level checks. Once invalid data exists — duplicate accounts, orphaned orders, negative stock — fixing it is expensive and may require business decisions. Constraints also document the model for anyone reading the schema, and the optimizer can use them, for example to eliminate unnecessary joins.

## Question 058

### Question
What is a filtered unique index?

### Answer
It enforces uniqueness only among rows satisfying its predicate. For example, `CREATE UNIQUE INDEX ux_active_email ON users(email) WHERE deleted_at IS NULL` allows archived rows to retain an email while active rows with a non-null email must be distinct. PostgreSQL calls this a partial index. SQL Server supports filtered indexes with some restrictions — simple predicates only, and certain session settings must be correct for writes to succeed — while MySQL lacks them and requires workarounds such as generated columns. Filtered indexes are also smaller and faster to maintain than full indexes, so they are useful for non-unique purposes, such as indexing only unprocessed jobs. Queries must include a compatible predicate for the optimizer to use them.

## Question 059

### Question
How does UNIQUE treat NULL across database engines?

### Answer
For a single nullable unique column, PostgreSQL permits multiple nulls by default. SQL Server's ordinary unique constraint permits one. Make the column `NOT NULL` when every row needs a value, or select an engine-specific index or constraint matching the required null policy. In PostgreSQL 15 and later, `UNIQUE NULLS NOT DISTINCT` treats nulls as equal; in SQL Server, a filtered unique index with `WHERE col IS NOT NULL` allows multiple nulls. MySQL and Oracle allow multiple nulls, though Oracle treats composite keys where all columns are null specially. Composite unique constraints add complexity: in PostgreSQL, `(tenant_id, external_id)` with a null `external_id` never conflicts, which may let duplicates through. Test the intended semantics explicitly.

## Question 060

### Question
What is a composite primary key?

### Answer
A composite primary key identifies a row by the combination of two or more non-null columns. In `PRIMARY KEY (student_id, course_id)`, either value may repeat separately, but a student can enroll only once in a given course. Composite keys are natural for junction tables and child entities identified relative to a parent, such as order lines identified by order ID and line number. The column order defines the underlying index, so queries filtering by the first column benefit directly, while queries by the second column may need another index. Foreign keys referencing a composite key must include all its columns, which widens child tables. Some ORMs handle composite keys less conveniently, which influences design choices.

## Question 061

### Question
When would you replace a composite primary key with a surrogate key?

### Answer
A wide key repeated by many child tables increases index and join size. A mutable business key also makes references harder to maintain. A compact surrogate can simplify references. Keep a unique constraint on the business-key combination if it still identifies a fact. Other reasons include an entity that later gets its own children or relationships, APIs and URLs that need a single identifier, and ORM conventions that favor single-column keys. The surrogate should not replace the business rule: without the unique constraint, nothing prevents the same student from enrolling twice under two different surrogate IDs. For simple junction tables that are never referenced, a composite key remains the leaner and clearer choice.

## Question 062

### Question
What trade-off does a surrogate key introduce?

### Answer
A generated ID is stable and often compact, which makes foreign keys convenient. It does not say whether two records represent the same business entity. For example, enforce uniqueness on a supplier's external product code separately from the internal product ID. Other trade-offs: surrogate keys require an extra lookup to translate business identifiers in imports and integrations; joins are needed to show meaningful values, whereas a natural key like a country code is readable on its own; and sequential IDs can leak information such as order volumes. On the benefit side, business identifiers can change, be reformatted, or be reused without breaking references. Most designs use surrogate primary keys plus unique constraints on natural keys.

## Question 063

### Question
How can random GUID keys affect a B-tree index?

### Answer
Random inserts land throughout the tree. When a target page is full, splitting it can increase I/O and leave pages partly empty. The effect depends on key order, cache size, fill factor, and workload. Measure page density and insert cost before changing the key. With a small table that fits in memory, the impact is minor; when the index far exceeds memory, each insert may need a random disk read to fetch the target page, and throughput can collapse. In SQL Server, a random GUID as the clustered key also widens every nonclustered index. Options include time-ordered identifiers (UUIDv7, `NEWSEQUENTIALID()`), a sequential clustered key with the GUID as a separate unique column, or a lower fill factor to delay splits.

## Question 064

### Question
What is a sequential GUID?

### Answer
A sequential GUID generator produces identifiers ordered approximately by generation in its intended index representation. This can improve insert locality, though heavy concurrency can concentrate writes on the newest page. Ordering and restart behavior depend on the generator and engine. SQL Server's `NEWSEQUENTIALID()` produces values that sort sequentially under SQL Server's GUID comparison rules, but may restart at a lower range after a server reboot. UUIDv7, standardized in RFC 9562 (2024), places a Unix millisecond timestamp in the leading bits, giving time-ordered IDs that can be generated anywhere, including in application code. Note that byte order matters: a UUID that is sequential as a string may not be sequential under a database's binary GUID comparison.

## Question 065

### Question
What are precision and scale in DECIMAL(p, s)?

### Answer
For a conventional fixed-scale declaration, precision is the total number of decimal digits and scale is the number after the decimal point. `DECIMAL(7,2)` stores up to five integer digits and two fractional digits, so 12345.67 fits and 123456.78 does not. Inserting a value with too many integer digits raises an overflow error, while extra fractional digits are typically rounded, sometimes silently. Arithmetic changes precision and scale according to engine-specific rules: multiplying two `DECIMAL(18,4)` values in SQL Server produces a result type with a larger precision, and when the maximum precision of 38 is exceeded, scale is reduced, which can lose fractional digits in division. Use explicit `CAST` and rounding at defined points in financial calculations.

## Question 066

### Question
Why is binary floating point a poor default for monetary amounts?

### Answer
Common decimal fractions such as 0.1 have no exact finite binary representation, so calculations can leave small residuals. Use an exact decimal type or integer minor units with an explicit currency and rounding policy, especially for division and tax allocation. With `FLOAT`, summing many amounts can produce totals like 1000.0000000001, equality comparisons fail, and different summation orders give different results, so reports may not reconcile with ledgers. Integer minor units, such as cents, are fast and exact, but require care with currencies that have different numbers of decimal places. When splitting amounts, such as dividing 100.00 among three parties, define how the remaining cent is allocated so totals stay exact.

## Question 067

### Question
Why can a local date and time be ambiguous?

### Answer
When clocks move back, the same local time can refer to two different instants. During a forward change, a local time can be skipped entirely. Capturing a zone identifier and a rule for ambiguous or missing times matters for scheduled appointments. In Germany, for example, the last Sunday in October has two occurrences of 02:30, and the last Sunday in March has none. Storing only a local timestamp without zone makes it impossible to tell which instant was meant, or to compute durations correctly across the change. Time zone rules themselves change through legislation, which is why systems rely on the IANA time zone database and should keep it updated in both the database and application runtimes.

## Question 068

### Question
When should timestamps be stored in UTC?

### Answer
Store an event instant on a UTC timeline and convert it for display using the intended zone. For a recurring 09:00 appointment in Berlin, retain the local schedule and named time zone as well. A fixed UTC offset cannot describe future daylight-saving changes. Event instants — orders placed, logins, payments — should be stored as UTC or in types representing absolute instants such as PostgreSQL's `timestamptz` or SQL Server's `datetimeoffset`, so they compare and sort correctly across regions. Future local events, such as meetings or store opening hours, are defined by local wall time, and converting them to UTC early breaks when rules change. Database server time zone settings should not silently influence stored values.

## Question 069

### Question
What is a soft delete?

### Answer
A soft delete marks a row as removed, often by setting `deleted_at`, while keeping its data in the table. Ordinary reads must select active rows, and authorized recovery can clear the marker if the business rules allow restoration. Soft deletes preserve history for audits and support "undo" features, and they avoid cascading physical deletes through related data. Implementations often use ORM global query filters, such as Entity Framework's `HasQueryFilter`, or views exposing only active rows, so developers do not have to remember the condition everywhere. Partial indexes on active rows keep lookups efficient. Using a timestamp rather than a boolean records when deletion happened, which helps with retention policies and purging.

## Question 070

### Question
What problems can soft deletes introduce?

### Answer
A missing active-row predicate can expose deleted records. Old rows can still reserve unique values, accumulate in indexes, and retain personal data. Define active-row uniqueness, child-row visibility, and when physical purging is required. Further complications: foreign keys still consider soft-deleted parents valid, so children may point to "deleted" customers; aggregates and reports may silently include deleted data; table and index sizes grow continuously, slowing queries; and privacy laws such as GDPR's right to erasure may require real deletion or anonymization. Partial unique indexes on active rows, consistent query filters, scheduled purge or archive jobs, and explicit rules for cascading the soft delete to children address these issues.

## Question 071

### Question
What is an audit table?

### Answer
It records changes or actions with enough context to explain an event, such as the entity ID, actor, time, and fields changed. If every committed update needs an audit entry, write both in one transaction and restrict modification of audit records. Implementations range from application code writing audit rows, to triggers capturing old and new values, to built-in features like SQL Server Change Data Capture, temporal tables, or database audit logs. Store before-and-after values or a JSON diff, plus a correlation or request ID linking related changes. Audit tables grow quickly, so plan partitioning and retention. Sensitive data in audit records needs the same protection as in the source tables.

## Question 072

### Question
What is a system-versioned temporal table in SQL Server?

### Answer
The engine maintains validity periods and preserves earlier row versions when current rows are updated or deleted. `FOR SYSTEM_TIME AS OF` can reconstruct the recorded state at a chosen system time. Business dates such as a contract's effective date may need separate columns. A temporal table consists of the current table and a history table, with two `datetime2` period columns maintained automatically in UTC. Other query options include `BETWEEN`, `FROM ... TO`, `CONTAINED IN`, and `ALL`. It is useful for auditing, recovering from accidental changes, and point-in-time reporting. History grows over time, so retention policies are important. MariaDB and Db2 support system versioning as well, while PostgreSQL requires extensions or triggers.

## Question 073

### Question
What is a database trigger?

### Answer
A trigger is code the database invokes on a specified event, such as an insert or update. Timing and granularity vary. A SQL Server DML trigger must handle all rows affected by a statement, including a multi-row update, through the `inserted` and `deleted` pseudo-tables. PostgreSQL supports both row-level triggers, executed once per row, and statement-level triggers with transition tables, as well as `BEFORE` triggers that can modify incoming values. Common uses include auditing, maintaining derived data, enforcing complex rules that constraints cannot express, and synchronizing legacy structures. There are also DDL triggers and logon triggers. Because triggers run within the same transaction, an error inside one rolls back the original statement.

## Question 074

### Question
Which trigger behaviors are easy for callers to overlook?

### Answer
A simple update can invoke other writes, take more locks, or fail because a trigger raises an error. Row-by-row assumptions can corrupt summaries on bulk updates. Keep the affected objects documented and test multi-row operations and rollbacks. Other surprises: triggers can fire other triggers (nesting and recursion), making behavior hard to trace; they add latency to every write and can become bottlenecks; bulk load operations may skip them depending on options; and in SQL Server, triggers can change the row counts reported to applications unless `SET NOCOUNT ON` is used, confusing ORMs that check affected rows. Because their logic is invisible in application code, triggers should be few, simple, and well documented.

## Question 075

### Question
What is a materialized view?

### Answer
A materialized view stores a query result for later reads. A precomputed sales summary can avoid regrouping years of transactions on every request. Its freshness and maintenance cost depend on whether the engine refreshes it on demand, periodically, or during writes. In PostgreSQL, `REFRESH MATERIALIZED VIEW` recomputes the whole result, and the `CONCURRENTLY` option allows reads during refresh if a unique index exists. Oracle supports incremental "fast refresh" using materialized view logs, and SQL Server's equivalent is the indexed view, maintained synchronously. Materialized views can be indexed like tables. They suit expensive aggregations queried often where slightly stale data is acceptable, such as dashboards refreshed every few minutes.

## Question 076

### Question
What is an indexed view in SQL Server?

### Answer
A qualifying schema-bound view with a unique clustered index has its result stored and maintained as base tables change. This can accelerate repeated joins or aggregates but adds work to writes and imposes restrictions on the view definition. Requirements include `WITH SCHEMABINDING`, two-part object names, deterministic expressions, `COUNT_BIG(*)` when using `GROUP BY`, and no outer joins, subqueries, or certain aggregates like `AVG` and `MIN`. Updates to base tables maintain the view synchronously, which can introduce contention on frequently updated aggregate rows. Enterprise Edition can match queries to indexed views automatically; other editions require querying the view with the `NOEXPAND` hint. They are powerful for read-heavy aggregates but should be introduced carefully.

## Question 077

### Question
What is a recursive CTE?

### Answer
It combines an anchor query with a recursive member that refers to the CTE. For a reporting tree, start with the manager and repeatedly select employees reporting to the previous level. Define a stopping condition and handle cycles if the data can contain them.

```sql
WITH RECURSIVE reports AS (
    SELECT id, manager_id, 1 AS depth FROM employees WHERE id = :manager_id
    UNION ALL
    SELECT e.id, e.manager_id, r.depth + 1
    FROM employees e JOIN reports r ON e.manager_id = r.id
)
SELECT * FROM reports;
```

SQL Server omits the `RECURSIVE` keyword and limits recursion to 100 levels by default, adjustable with `OPTION (MAXRECURSION n)`. PostgreSQL 14 added `CYCLE` and `SEARCH` clauses for cycle detection and ordering.

## Question 078

### Question
How can a hierarchy be represented in a relational database?

### Answer
Rows can store parent IDs, ancestor-descendant pairs, paths, or traversal bounds. For an org chart that changes frequently, parent IDs make moves simple. If the main operation is reading whole subtrees, compare the cost of recursive reads with maintaining precomputed relationships. The main models are the adjacency list (parent ID), closure table (all ancestor-descendant pairs), materialized path (a string like `/1/4/9/` or PostgreSQL's `ltree` type), and nested sets (left and right bounds). SQL Server also provides the `hierarchyid` type. Each model trades write complexity against read speed and query simplicity. Criteria include tree depth, frequency of moves, need for ordering among siblings, and whether queries ask for ancestors, descendants, or both.

## Question 079

### Question
What is the adjacency list model?

### Answer
Each node stores a reference to its immediate parent, such as `employees.manager_id` referencing `employees.id`. Finding direct reports needs one condition. Finding all descendants usually needs recursion. A foreign key alone does not prevent cycles, such as an employee becoming their own indirect manager, so cycle checks must be enforced by application logic, triggers, or validation before moves. The model is simple, normalized, and makes moving a subtree a single-row update. With recursive CTEs available in all major engines, it is the default choice for most hierarchies. Index the parent column for efficient traversal, and be aware that very deep or very large trees make recursive queries expensive.

## Question 080

### Question
What is a closure table?

### Answer
A separate table stores each ancestor-descendant pair, often with distance and a zero-distance self row. An indexed lookup can list an entire subtree. Moving a branch requires updating relationships for its descendants and their old and new ancestors. For example, `tree_paths(ancestor_id, descendant_id, depth)` lets you query all descendants of node 5 with `WHERE ancestor_id = 5`, and all ancestors of a node with `WHERE descendant_id = :id`, both without recursion. Inserting a node requires adding one row per ancestor. Storage grows with depth: a tree with n nodes and depth d needs roughly n × d rows. Closure tables suit read-heavy hierarchies with frequent subtree and ancestor queries, such as category trees and permissions.

## Question 081

### Question
What is the nested set model?

### Answer
Assign left and right traversal bounds to each node so every descendant's bounds lie inside its ancestor's interval. Subtree reads become range queries. Inserting or moving a node can require changing bounds on many rows. For example, a root with bounds (1, 10) contains a child (2, 5), whose own children lie between 2 and 5; finding all descendants of a node is `WHERE lft > :lft AND rgt < :rgt`. The number of descendants is `(rgt - lft - 1) / 2`. Because inserts shift bounds for potentially half the table, nested sets suit mostly static hierarchies, such as rarely changing catalogs, where fast reads matter most. Concurrent modifications require careful locking to keep bounds consistent.

## Question 082

### Question
What is full-text search?

### Answer
Full-text search indexes tokens from documents and supports operations such as word matching, linguistic normalization, or relevance ranking depending on configuration. Searching for the word “cat” has different semantics from looking for those three characters anywhere within a string. Linguistic processing includes stemming (matching "running" and "run"), stop words, and language-specific dictionaries. PostgreSQL provides `tsvector`, `tsquery`, and GIN indexes; SQL Server has full-text catalogs with `CONTAINS` and `FREETEXT`; MySQL offers `FULLTEXT` indexes with `MATCH ... AGAINST`. For advanced needs — typo tolerance, faceting, complex relevance tuning, large scale — dedicated search engines like Elasticsearch, OpenSearch, or Meilisearch are common, kept in sync with the database.

## Question 083

### Question
Why is LIKE '%term%' often slow?

### Answer
A leading wildcard leaves a normal B-tree without a fixed starting prefix, so the engine may examine most entries. For arbitrary substring matching, consider a specialized substring index, such as a PostgreSQL trigram index. Word-oriented full-text search answers a different question. On a table with millions of rows, such a query reads every row and evaluates the pattern on each, and the cost grows linearly with data size. A `pg_trgm` GIN or GiST index breaks text into three-character sequences and can quickly narrow candidates for patterns of sufficient length. Other options are reversing strings for suffix searches, restricting the search scope with additional selective filters, or using an external search engine.

## Question 084

### Question
What is projection in a SQL query?

### Answer
Projection selects the columns and expressions a query returns. `SELECT id, quantity * unit_price AS subtotal FROM order_lines` returns two values per input row. To remove duplicate projected rows, add `DISTINCT`. The term comes from relational algebra, where projection reduces the attributes of a relation, alongside selection, which filters rows. In application code and ORMs, "projections" means mapping query results directly into lightweight DTOs, such as LINQ's `Select(o => new { o.Id, o.Total })`, instead of loading complete entities. Narrow projections reduce I/O, memory, and network traffic, enable covering indexes, and avoid accidentally exposing sensitive columns through APIs.

## Question 085

### Question
Why should applications avoid loading unused columns?

### Answer
Requesting unused columns increases transfer and decoding work, especially for large text or binary values. A narrow projection can also let a covering index satisfy the read. Return the fields needed by the screen or API contract. Large values such as documents, images, or JSON blobs may be stored out of line — PostgreSQL TOAST, SQL Server LOB pages — and fetching them requires extra reads even when the application ignores them. Loading full ORM entities for a list view also consumes memory for change tracking. Over time, tables gain columns, so code using `SELECT *` or full entities gets slower without any code change. Explicit projections make performance predictable.

## Question 086

### Question
What does batching database work accomplish?

### Answer
Batching groups multiple operations into fewer requests, reducing network round trips. Transaction boundaries are a separate choice. For a large backfill, committing bounded batches can limit lock duration and make resumption easier. Examples include multi-row `INSERT ... VALUES` statements, sending several statements in one request, ORM batch saves, and processing 1,000 rows per transaction in a loop keyed by ID. Network latency dominates many workloads: 10,000 single-row inserts at 1 ms round-trip each take at least 10 seconds, while a few batched statements may take milliseconds. Batch sizes should be tuned, since very large batches hold locks longer, grow transaction logs, and hit parameter limits — SQL Server allows roughly 2,100 parameters per request.

## Question 087

### Question
What is a bulk insert?

### Answer
A bulk facility loads many rows through a specialized path, such as PostgreSQL `COPY` or SQL Server `BULK INSERT`. Validate format, rejected-row handling, and constraint behavior for the chosen mode. A staging table can isolate malformed input before merging. Client APIs provide the same capability, such as `SqlBulkCopy` in .NET and `COPY FROM STDIN` through drivers like Npgsql. Bulk paths can be orders of magnitude faster than row-by-row inserts, partly due to minimal logging and reduced per-statement overhead. Options may disable trigger execution or constraint checking for speed, leaving constraints marked as untrusted in SQL Server until rechecked. For large loads, temporarily dropping and recreating nonclustered indexes can also speed things up.

## Question 088

### Question
What is ETL?

### Answer
ETL stands for extract, transform, load. For example, extract order records from two systems, normalize currencies and product IDs, then load a reporting table. A restartable load records its input position and handles repeated records safely. ETL pipelines feed data warehouses, data lakes, and reporting databases. ELT is a modern variant: raw data is loaded first and transformed inside a powerful analytical engine, using tools like dbt. Important concerns include incremental loading based on timestamps, change data capture, or `rowversion`; idempotency through upserts or partition replacement; data quality checks; schema evolution in sources; and monitoring for failures and delays. Tools include SSIS, Azure Data Factory, Airflow, and Spark.

## Question 089

### Question
What is OLTP?

### Answer
Online transaction processing serves short, concurrent business operations such as placing orders. Designs emphasize integrity, predictable request latency, and efficient reads or writes for a small set of rows. Typical characteristics are normalized schemas, many concurrent users, transactions touching a few rows by key, row-oriented storage, and indexes tuned for point lookups and small ranges. Examples include banking systems, e-commerce checkouts, booking systems, and ERP applications. Running heavy analytical queries on the same database can hurt OLTP latency through resource contention and locking, which is why analytics often move to replicas, warehouses, or specialized engines. Performance is measured in transactions per second and latency percentiles.

## Question 090

### Question
What is OLAP?

### Answer
Online analytical processing answers questions over many records, such as sales by region over five years. Large scans and grouped aggregates dominate. Columnar storage, partitioning, or precomputed summaries can help for these access patterns. Columnar engines — Snowflake, BigQuery, ClickHouse, Amazon Redshift, DuckDB, and SQL Server columnstore indexes — read only the needed columns and compress data heavily, making scans over billions of rows feasible. OLAP schemas are usually denormalized into star or snowflake schemas. Queries are fewer but heavier, often run by analysts and BI tools, and data typically arrives in batches or streams from OLTP systems. Concurrency and latency requirements differ from OLTP, so the two workloads are usually separated.

## Question 091

### Question
What is a star schema?

### Answer
A central fact table links to dimensions used to filter and group measurements. For example, sales lines link to date, product, and store dimensions. Define exactly what one fact row represents before designing its measures. The design, popularized by Ralph Kimball, makes analytical queries simple and fast: join the fact table to a few dimensions, filter on dimension attributes, and aggregate measures. Dimensions are denormalized, so a product dimension contains brand and category directly; normalizing them into sub-tables yields a snowflake schema. Query engines optimize star joins specifically, and BI tools such as Power BI model data this way. Surrogate keys in dimensions support history tracking and decouple the warehouse from source system keys.

## Question 092

### Question
What is a fact table?

### Answer
A fact table records observations at a defined grain. If one row represents one order line, quantity and extended price belong at that grain. Repeating an entire order's shipping cost on each line would overcount it when summed. Fact tables contain foreign keys to dimensions plus numeric measures. Measures are additive (sum across all dimensions, like revenue), semi-additive (sum across some dimensions only, like account balances, which should not be summed over time), or non-additive (ratios like margin percentage, which must be recomputed from components). Types include transaction facts, periodic snapshots, and accumulating snapshots for processes with milestones. Fact tables are usually the largest tables, often partitioned by date.

## Question 093

### Question
What is a dimension table?

### Answer
A dimension describes the entities that give facts context. A product dimension might contain brand and category so sales can be grouped by either. Historical reporting may require distinct versions when those attributes change. This is handled by slowly changing dimension techniques: Type 1 overwrites the attribute, losing history; Type 2 adds a new row with validity dates and a new surrogate key, so old facts keep pointing to the old version; and Type 3 keeps a previous-value column. A date dimension with attributes such as weekday, fiscal period, and holiday flags is nearly universal. Dimensions are typically much smaller than facts and contain descriptive text for filtering and labeling reports.

## Question 094

### Question
What is a collation?

### Answer
A collation defines rules for comparing and sorting character data, including locale-specific ordering and sensitivity to case or accents. It can affect equality predicates, grouping, and unique indexes as well as display order. For example, German collations treat "ä" differently from Swedish ones, and binary collations compare raw code points, so "Z" sorts before "a". Collations can be set at server, database, column, and expression level. SQL Server names indicate behavior, such as `Latin1_General_CI_AS` (case-insensitive, accent-sensitive); PostgreSQL uses ICU or libc collations. Joining or comparing columns with different collations can cause errors or prevent index use. Upgrading the operating system's libc can change PostgreSQL sort order and corrupt indexes, which requires reindexing.

## Question 095

### Question
How can collation affect comparisons?

### Answer
Under a case-insensitive collation, `'Ada'` and `'ada'` may compare equal, group together, and conflict in a unique text key. With a case-sensitive collation, they can be separate values. Check the collation used by the actual column or expression. Accent sensitivity similarly decides whether "resume" equals "résumé". Some collations also ignore trailing spaces or treat certain characters specially. Applications and databases may disagree: C# string comparison may be case-sensitive while the SQL Server column is not, causing duplicates in a dictionary built from query results, or failed lookups. Overriding collation in a query (`COLLATE`) can solve one comparison but usually prevents using the column's index.

## Question 096

### Question
How does case sensitivity differ for data and SQL identifiers?

### Answer
For stored text, equality and sort behavior depend on type and collation. Identifier handling follows engine-specific naming and quoting rules. For example, PostgreSQL folds unquoted identifiers to lowercase and preserves the spelling of double-quoted identifiers. So a table created as `"Orders"` must always be referenced with quotes and exact case, a frequent pain point when tools generate quoted mixed-case names. SQL Server's identifier case sensitivity follows the database collation, MySQL table names depend on the file system and `lower_case_table_names` setting, and Oracle folds unquoted names to uppercase. To avoid portability problems, use lowercase names with underscores, such as `order_lines`, and avoid quoted identifiers.

## Question 097

### Question
What is a migration rollback?

### Answer
A rollback restores an earlier compatible state after a failed change. An inverse migration can remove an added index. Dropping a column and later recreating it cannot recreate lost values. Plan recovery or a forward repair before destructive changes. Many teams prefer "roll forward" strategies — fixing problems with a new migration — because down migrations are rarely tested and may not be safe once new data exists. Expand-and-contract patterns make rollback safer: add new structures first, migrate data, switch the application, and only remove old structures after the new version is stable. Some engines support transactional DDL, PostgreSQL in particular, so a failed migration can roll back atomically, while MySQL commits DDL implicitly.

## Question 098

### Question
What is seed data?

### Answer
Seed data initializes records an environment needs, such as supported currencies with stable codes. Make the load safe to rerun and distinguish required reference data from optional demo users and test orders. Idempotent seeding uses upserts or "insert where not exists" so running it repeatedly does not create duplicates or fail. Reference data with stable identifiers — status codes, roles, country lists — is often managed in versioned migrations so all environments agree, and code can rely on known IDs. Demo and test data should never be deployed to production by accident, so it belongs in separate scripts or environment-specific configuration. Seed data containing secrets, such as default admin passwords, is a security risk.

## Question 099

### Question
What is schema drift?

### Answer
Drift occurs when the deployed schema differs from the intended version, for example after a manual production index change or a missed migration. Compare actual definitions with the versioned schema and reconcile through a reviewed change. Drift causes migrations to fail unexpectedly, performance to differ between environments, and bugs that only appear in production. Detection tools include schema comparison features in SQL Server Data Tools, Redgate, Liquibase's `diff`, and Flyway's validation and drift reports, often run in CI or before deployments. Preventing drift requires restricting direct DDL privileges in production, applying hotfixes through the normal migration pipeline, and periodically verifying all environments against the source of truth.

## Question 100

### Question
A customer list is slow and shows duplicates. What would you check first?

### Answer
Capture the SQL and count rows before and after each join. If duplicates come from a one-to-many join used only to test existence, try `EXISTS`. Inspect the plan for the costly step, check its row estimates and indexes, and compare results and reads after the change. Often both symptoms share one cause: a join to orders or addresses multiplies each customer, and a `DISTINCT` or the application then hides the duplicates while the database still does the extra work. Also check whether the ORM generated the query, for example eager loading several collections at once, whether pagination is applied after the multiplication, and whether the filter columns have suitable indexes. Verify that the corrected query returns exactly one row per customer.
