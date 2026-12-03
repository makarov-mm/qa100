# SQL Middle Interview Questions

Question-answer interview preparation file for SQL at Middle level.

## Question 001

### Question
How does a cost-based optimizer choose an execution plan?

### Answer
The optimizer compares candidate access paths, join orders, and physical operators using estimated rows, data distribution, and resource costs. It chooses a low estimated-cost plan within its search budget. A wrong estimate early in the tree can make later choices expensive, so compare estimates with actual rows. The search space grows explosively with the number of joined tables, so optimizers use heuristics, dynamic programming, and timeouts rather than exhaustively evaluating every plan; a query joining fifteen tables may receive a "good enough" plan. Costs are abstract units combining CPU and I/O models, not milliseconds. Practical consequences: keep statistics fresh, write predicates the optimizer can reason about, and avoid hiding logic in opaque functions or multi-statement table-valued functions whose row counts cannot be estimated.

## Question 002

### Question
What determines the physical algorithm for a join?

### Answer
The optimizer considers the join condition, sizes of both inputs after filtering, useful indexes or existing order, and available memory. Two queries using `INNER JOIN` can legitimately use different algorithms when one probes a single customer and the other joins the entire customer table. The logical join type only defines which rows qualify; the physical operator — nested loops, hash join, or merge join — defines how they are found. Hash and merge joins require equality conditions, so inequality or range joins usually fall back to nested loops. Some engines, such as SQL Server with batch mode, use adaptive joins that choose between hash and nested loops at runtime based on the actual row count, mitigating misestimates.

## Question 003

### Question
How does a nested loop join work?

### Answer
For each outer row, the engine looks for matching inner rows. An index can turn each inner lookup into a short probe. Without a useful access path, repeatedly scanning a large inner input can dominate the query. Its cost is roughly the outer row count multiplied by the cost of one inner lookup, so it is excellent when the outer input is small and the inner side is indexed, and disastrous when the outer input is unexpectedly large — the typical failure mode when the optimizer underestimates rows. Nested loops need no memory grant and can return the first rows immediately, which suits queries with row limits. They are also the only algorithm that supports arbitrary join conditions such as ranges.

## Question 004

### Question
How does a hash join work?

### Answer
For an equality join the engine builds a hash table on one input, often the smaller filtered one, then probes it with the other input and checks candidate matches. If the build data exceeds available memory, partitioning and spills can add disk I/O. Each input is read only once, so the cost grows roughly linearly with input sizes, which makes hash joins the workhorse for large, unsorted inputs in reporting queries. The build phase must complete before any output is produced, so they are blocking and less suitable when only the first few rows are needed. Memory grants are based on estimated build size; underestimates cause spills to `tempdb` or work files, visible as warnings in plans, while overestimates waste memory needed by concurrent queries.

## Question 005

### Question
How does a merge join work?

### Answer
A merge join walks two inputs ordered by the join keys, advancing through each to locate matches. Repeated keys can require buffering or revisiting a group to produce all matching pairs. Producing the input order can be the main cost if sorts are necessary. When both inputs already come sorted — for example, from clustered indexes on the join keys — merge join is very efficient, reads each input once, needs little memory, and streams output. One-to-many merges are simple, while many-to-many merges require rewinding over duplicate key groups, which SQL Server implements with a worktable and which can become expensive. Merge joins also require equality conditions, and the resulting order can benefit subsequent operators such as `GROUP BY` or `ORDER BY` on the same keys.

## Question 006

### Question
When are nested loops a good choice?

### Answer
Fetching the lines for three orders is a good fit when `order_lines(order_id)` is indexed. Only three probes are needed. Check actual outer rows and inner execution count because a plan chosen for three orders may also be reused for thousands. Nested loops also fit OLTP lookups returning few rows, queries with `TOP` or `LIMIT` where the engine can stop early, and correlated lookups such as `EXISTS` with an indexed foreign key. Warning signs in actual plans include an inner operator executing hundreds of thousands of times, a missing index on the inner side causing repeated scans, and large discrepancies between estimated and actual outer rows. In these cases, fixing the estimate or index usually helps more than forcing a different join type.

## Question 007

### Question
When is a hash join a good choice?

### Answer
Joining large unsorted inputs on equality is a common fit, especially if one filtered input fits in memory. Look at build-side size, memory use, spill indicators, and output cardinality when the same join slows down as data grows. Hash joins dominate data warehouse and reporting queries where most rows of both tables participate and indexes would require many random reads. They parallelize well and work with batch-mode execution in columnstore scenarios. They are less suitable for small OLTP lookups, where building a hash table over a large input costs more than a few index probes. If a hash join appears in a query expected to touch few rows, check whether a missing index or an inaccurate estimate led the optimizer there.

## Question 008

### Question
When is a merge join a good choice?

### Answer
It can be efficient when large inputs already arrive in compatible join-key order from indexes or earlier operators. Compare the cost of any required sorts with a hash join and check whether downstream grouping can also use the resulting order. Typical cases are joining two large tables clustered on the same key, such as orders and order lines both keyed by order ID, or joining results already sorted by a previous merge or index scan. Merge joins use little memory and avoid the blocking build phase of hash joins. When the plan inserts explicit `Sort` operators before a merge join on large inputs, the sorts may dominate the cost, and memory grants for sorts can spill just like hash joins.

## Question 009

### Question
What is index intersection?

### Answer
The engine combines row locators from multiple indexes to satisfy conditions joined by `AND`, for example using separate indexes on region and status. Combining them has a cost. A composite index may be better for a frequent combination of predicates. PostgreSQL implements this with bitmap index scans combined by `BitmapAnd` or `BitmapOr`, which is efficient for ad hoc combinations of filters on large tables. SQL Server can intersect nonclustered indexes by joining their row locators. Intersection is attractive for flexible search screens where users filter on arbitrary combinations of columns and creating composite indexes for every combination is impossible. For known, frequent queries, a single composite index in the right column order almost always performs better.

## Question 010

### Question
What is a key or RID lookup in a SQL Server rowstore plan?

### Answer
A nonclustered index finds matching entries, but some required columns live only in the base row. A Key Lookup retrieves them through the clustered index. A RID Lookup uses a heap row locator. The operation commonly runs once per matching outer row, appearing in plans as a nested loops join between the index seek and the lookup operator. Each lookup is a separate random access into the base table, typically costing several logical reads as it navigates the clustered index tree. PostgreSQL's equivalent is the table access performed by a plain index scan or bitmap heap scan. Lookups are a key reason why the optimizer may abandon an index in favor of a full scan when many rows qualify.

## Question 011

### Question
When can key lookups become a bottleneck?

### Answer
A small number of base-row lookups can be cheap, while thousands can cause repeated random reads. Inspect the lookup execution count and logical reads. Depending on the rows returned, a covering index, narrower projection, or table scan can reduce total work. Lookups become especially problematic with parameter-sensitive plans: a plan compiled for a selective value performs well, but the same plan executed for a common value can perform millions of lookups. Lookups to retrieve just one or two extra columns are often eliminated cheaply with `INCLUDE`. Before adding columns to indexes, check whether the application actually needs them, since removing `SELECT *` or unused ORM properties can make an existing index covering.

## Question 012

### Question
How do you design a covering index?

### Answer
Use frequent filter, join, and ordering expressions to choose key columns. Add output-only columns as included payload where supported. For a customer's recent orders, `(customer_id, created_at)` can serve filtering and order while an included `total` supplies the display value. Order key columns with equality predicates first, then range or sort columns, because a B-tree supports only one range scan efficiently after the equality prefix. Check that the plan shows an index seek without lookups or sorts. Consider the write and storage cost against the read frequency: covering a query executed thousands of times per second is valuable, while covering a nightly report may not be. Review overlapping indexes regularly, since several partially covering indexes can often be consolidated.

## Question 013

### Question
When is a filtered or partial index useful?

### Answer
Index a small, frequently queried subset such as jobs `WHERE completed_at IS NULL`. The query predicate must imply the index predicate in a way the optimizer can prove. Measure benefit across both queue reads and updates that move rows out of the index. Other use cases include enforcing uniqueness among active rows, indexing rare statuses in skewed data, and excluding nulls from a sparse column. The index is smaller, cheaper to maintain, and has more accurate statistics for its subset. Pitfalls: in SQL Server, parameterized queries may not match a filtered index because the optimizer cannot prove the parameter satisfies the filter for all values, which may require literal values or `OPTION (RECOMPILE)`.

## Question 014

### Question
What does each additional index cost on writes?

### Answer
An insert usually adds an entry, a delete removes one, and changing indexed values may move or rewrite entries. Those operations consume CPU, cache, storage, and transaction log capacity. Measure the effect on write throughput as well as read latency. Indexes also increase lock footprint, because modifications must lock entries in each index, which can raise deadlock risk. In PostgreSQL, any update that cannot use a heap-only tuple (HOT) update must insert new entries into every index, so even indexes on unchanged columns add cost; avoiding indexes on frequently updated columns preserves HOT updates. Backups, restores, and replication also grow with index size. Unused index statistics (`sys.dm_db_index_usage_stats`, `pg_stat_user_indexes`) identify candidates for removal.

## Question 015

### Question
What do fragmentation and page density mean for a rowstore index?

### Answer
Logical fragmentation describes leaf pages whose physical sequence differs from key order. Low page density means fewer rows per page, increasing the pages a scan or cache must hold. Check actual scan cost and page density before scheduling a rebuild. On modern SSD storage, logical fragmentation matters much less than it did on spinning disks, because random and sequential reads cost nearly the same, while low page density still wastes memory and I/O. Many organizations ran nightly rebuilds based on fragmentation thresholds, consuming resources and log volume with little measurable benefit. Reorganizing or rebuilding is justified when page density is low and scans of the index are frequent, or after large deletions; statistics updates often explain the perceived improvement.

## Question 016

### Question
What is fill factor for a SQL Server rowstore index?

### Answer
At creation or rebuild, fill factor controls how full leaf pages are initially. Leaving space can absorb future inserts within existing key ranges, while increasing the pages needed for reads. The engine does not preserve that percentage after every insert. A fill factor of 100 (or 0, equivalent) packs pages completely, which suits indexes on ever-increasing keys like identity columns, where new rows always go to the end. Lower values, such as 80 or 90, can reduce page splits for indexes with random inserts, like GUID keys or indexes on last names. Setting a low fill factor server-wide is a common anti-pattern, because it makes all indexes larger and every scan slower without targeted benefit.

## Question 017

### Question
What happens during a B-tree page split?

### Answer
When a target page lacks room for a new entry, the engine may allocate another page and redistribute entries. This adds writes and possibly parent updates. Repeated splits during random inserts can increase log traffic and reduce average page density. A "good" split at the end of an index on increasing keys simply adds a new page, while a mid-page split moves about half the rows, leaving two half-full pages and generating far more log records. Splits also hold latches briefly, which can contend under high concurrency. Monitoring page split counts, together with page density, helps identify indexes whose key design or fill factor should change, such as switching random GUID keys to sequential ones.

## Question 018

### Question
How does a B-tree index support equality and range searches?

### Answer
Upper levels use separator keys to direct a lookup toward a leaf. Ordered leaf entries let the engine locate a starting key and then traverse adjacent entries for a range. Composite keys follow the declared column order. B-trees are balanced, so every lookup needs the same number of levels, typically three or four even for millions of rows, which explains their consistent performance. For a composite index `(a, b, c)`, efficient seeks require equality on a leading prefix followed by at most one range: `a = 1 AND b BETWEEN 5 AND 9` works well, while a filter on `b` alone cannot seek. Some engines support skip scans that iterate distinct values of a leading column when it has few values.

## Question 019

### Question
What is a heap table in SQL Server?

### Answer
A SQL Server rowstore heap has no clustered index. Rows have no guaranteed retrieval order and nonclustered indexes can locate them by row identifier. A heap can still have primary or unique constraints backed by nonclustered indexes. Inserts simply place rows wherever free space exists, which can be fast. However, updates that make a row larger than its page can hold create forwarded records, where the original location points to the row's new location, adding extra reads to scans and lookups. Space from deleted rows may not be reclaimed efficiently without rebuilding the table. Most OLTP tables in SQL Server should have a clustered index. Note that PostgreSQL tables are always heaps, with different maintenance through `VACUUM`.

## Question 020

### Question
When might you keep a table as a heap in SQL Server?

### Answer
A load-and-truncate staging table can benefit from simple bulk loading when reads scan the whole table. In a frequently updated heap, growing variable-length rows can create forwarded records and extra reads. Benchmark the actual loading and reading pattern. Heaps also allow minimally logged bulk inserts with `TABLOCK` under the right recovery model, which is useful for ETL staging. Other candidates include write-once logging tables that are read rarely and always in full, and temporary work tables. Even for staging, a heap without any indexes makes lookups during transformation slow, so the choice should consider every operation on the table, not only the load phase. Monitor `forwarded_fetch_count` for heaps that receive updates.

## Question 021

### Question
How does clustered-key width affect a SQL Server rowstore index?

### Answer
Wider keys fit fewer entries on internal pages. A larger tree can need more cache and reads. Compare the join and range benefits of a natural composite key with the storage cost across all indexes before choosing it. For example, a 4-byte integer clustered key allows hundreds of entries per non-leaf page, while a 100-byte composite of text columns allows far fewer, potentially adding a tree level. Wide keys also enlarge foreign keys referencing them. A good clustered key is narrow, unique, static, and ever-increasing. Natural composite keys can still be the right choice when most queries filter on their leading columns and benefit from physically grouped data, for example `(tenant_id, order_id)` in multi-tenant systems.

## Question 022

### Question
Why can wide clustered keys hurt nonclustered indexes?

### Answer
In SQL Server a nonclustered index on a clustered rowstore table uses the clustered key as its row locator. Wide locator columns repeated across millions of entries and several indexes increase size and maintenance cost. Existing overlapping key columns need not be stored twice. For example, with a 16-byte GUID clustered key and ten nonclustered indexes on a table of 100 million rows, the locators alone consume about 16 GB. If the clustered key is not unique, SQL Server adds a hidden 4-byte uniquifier to duplicate values, further increasing size. Changing a clustered key value also requires updating every nonclustered index entry. These effects are why narrow surrogate clustered keys are a common SQL Server recommendation.

## Question 023

### Question
What is cardinality estimation?

### Answer
The optimizer predicts how many rows each operation will produce. That estimate influences join order, algorithm, and memory allocations. Compare estimated and actual rows at the first large divergence, accounting for repeated operator executions: in SQL Server plans, estimated rows for the inner side of a nested loop are per execution, while actual rows are totals. Estimates combine statistics, histograms, density information, and assumptions such as independence between predicates and containment for joins. SQL Server's cardinality estimator changed significantly in 2014 and is tied to database compatibility level, so upgrades can change plans. Errors compound through joins: an estimate off by a factor of ten at each of three joins can be off by a thousand at the top.

## Question 024

### Question
Which conditions make row-count estimates unreliable?

### Answer
Stale statistics, skew, correlations between columns, and expressions without useful statistics can all mislead the estimator. For example, country and postal code are related, so independently multiplying their filter selectivities can greatly underestimate matches. Other causes include table variables and multi-statement functions with fixed guesses, local variables whose values are unknown at compile time, implicit conversions, `LIKE` patterns with leading wildcards, complex `OR` conditions, and values newer than the histogram's last step. Remedies include multi-column or extended statistics (`CREATE STATISTICS` in PostgreSQL with dependencies or MCV lists), filtered statistics, rewriting predicates, temporary tables with statistics instead of table variables, and recompilation with actual parameter values.

## Question 025

### Question
What is data skew, and why does it matter for a query plan?

### Answer
A small set of values occurs much more frequently than the rest. An index seek with lookups may work for a tenant with 50 rows and perform poorly for one with half the table. Include both tenants when testing a shared plan. Skew is common in real data: a few large customers, most orders in "completed" status, popular products, or a default value used by most rows. Average density statistics hide it, while histograms capture only a limited number of distinct values. Skew drives parameter sensitivity and also affects parallel execution, where one thread can receive most of the work. Strategies include separate code paths, filtered statistics or indexes for dominant values, and recompilation.

## Question 026

### Question
What does a statistics histogram tell the optimizer?

### Answer
A histogram summarizes value frequencies or ranges for a column. It helps distinguish common values from rare ones and estimate range predicates. Bucketing, sampling, and recently inserted values can reduce its accuracy. SQL Server histograms have at most 200 steps, each recording a range's upper bound, the number of rows equal to it, and rows and distinct values within the range. PostgreSQL stores a list of most common values with frequencies plus an equal-height histogram of the rest, controlled by `default_statistics_target`. Only the leading column of a multi-column statistics object gets a histogram. Inspecting histograms (`DBCC SHOW_STATISTICS`, `pg_stats`) explains surprising estimates for specific values.

## Question 027

### Question
When is a plan parameter-sensitive?

### Answer
The best access path changes substantially with parameter values. For example, filters on a rare and a dominant status can favor a seek and a scan respectively. Compare plans and resource use for both before choosing a variant or recompilation strategy. Parameter sensitivity also arises with optional filters (`@status IS NULL OR status = @status`), date ranges of very different widths, and `IN` lists of varying length. Options include recompiling per execution, which costs CPU but gives tailored plans; optimizing for a representative or unknown value; maintaining several statement variants chosen by application logic; dynamic SQL that includes only relevant predicates; and engine features such as SQL Server 2022's Parameter Sensitive Plan optimization.

## Question 028

### Question
How do you recognize a plan regression?

### Answer
The same logical query becomes more expensive after a plan change. Compare old and new plan shapes, rows read, and duration for similar parameters and load. A slower execution with the same plan may instead be blocked or handling more data. Common triggers include statistics updates, index changes, database upgrades or compatibility level changes, plan cache eviction followed by compilation with atypical parameters, and growth crossing a cost threshold. Tools such as Query Store in SQL Server, `pg_stat_statements` with `auto_explain` in PostgreSQL, and APM traces help correlate the onset of slowness with plan changes. Keeping historical plans makes it possible to confirm a regression instead of guessing.

## Question 029

### Question
What does SQL Server Query Store retain?

### Answer
It records query text, plan history, and runtime statistics aggregated by time interval, subject to capture and retention settings. Use it to compare plans before and after a slowdown. Aggregated statistics cannot reconstruct every individual request. Runtime statistics include duration, CPU, logical and physical reads, memory, and wait categories per plan. Query Store is enabled by default for new databases since SQL Server 2022 and in Azure SQL Database. Built-in reports show regressed queries, top resource consumers, and queries with multiple plans. Capture modes and size limits control overhead; when the store fills up, it switches to read-only, so monitoring its state is important. Automatic plan correction can force the last good plan automatically.

## Question 030

### Question
What is plan forcing, and when would you use it?

### Answer
In SQL Server, Query Store can ask the optimizer to reuse a known plan for a query. It can stabilize a confirmed regression while its cause is investigated. Monitor forcing failures and review the decision as indexes, data, and parameter distributions change. Forcing can fail, for example if an index used by the plan is dropped, in which case normal optimization takes over and the failure is recorded. Query Store hints (SQL Server 2022) offer a lighter alternative, applying options like `RECOMPILE` or `MAXDOP` to a query without changing application code. Other engines have similar tools: plan baselines in Oracle and the `pg_hint_plan` extension for PostgreSQL. Forcing should be a temporary mitigation, not a substitute for fixing estimates or indexes.

## Question 031

### Question
What is blocking between database sessions?

### Answer
A session must wait when another session holds an incompatible lock on a resource it needs. An uncommitted update can block a second writer of the same row. The first transaction can still finish and release the lock. Blocking is normal and short-lived in healthy systems, but long blocking chains cause timeouts and pool exhaustion: one slow transaction holding a lock can stall dozens of sessions, and their waiting requests can then hold other locks. Typical causes are long transactions, missing indexes that make updates lock many rows, lock escalation, and applications that open a transaction and then wait for user input or external calls. Row versioning removes reader-writer blocking but not writer-writer conflicts.

## Question 032

### Question
What would you inspect during a lock wait?

### Answer
Identify the waiter, requested resource and lock mode, owner, and age of the blocking transaction. Follow the chain to its head, which may be an idle session with an open transaction. A wait alone does not establish a deadlock. In SQL Server, `sys.dm_exec_requests` with `blocking_session_id`, `sys.dm_tran_locks`, and tools like `sp_WhoIsActive` show chains; in PostgreSQL, `pg_stat_activity` with `pg_blocking_pids()` and `pg_locks`. An "idle in transaction" session at the head of a chain usually points to application code that forgot to commit or a connection leaked from a pool with an open transaction. Capture the blocker's last statement and application name before killing it.

## Question 033

### Question
What does a deadlock graph show?

### Answer
It records the participants, resources they hold, and resources they request in a circular dependency, usually identifying the victim. It captures the cycle at detection time. Earlier statements in those transactions may explain how the locks were acquired. In SQL Server, the graph includes each process's current statement, isolation level, lock modes, and resources such as keys, pages, or objects identified by index; it is collected by the `system_health` Extended Events session. PostgreSQL logs deadlocks with the statements and lock types involved. Interpreting the graph requires mapping resource identifiers back to tables and indexes and understanding lock modes, such as `U` (update) versus `X` (exclusive) locks.

## Question 034

### Question
How do you analyze a deadlock?

### Answer
Trace one complete cycle from each waiting statement to the lock owner. Reconstruct the transactions' access order and use their plans to see which keys or ranges were touched. Test a consistent acquisition order or narrower access path with concurrent requests. Common patterns: two code paths updating the same tables in opposite orders; a read followed by an update on the same row under a level that holds shared locks (conversion deadlocks), solved by acquiring update locks upfront; a lookup through a nonclustered index conflicting with an update through the clustered index; and foreign key checks scanning unindexed child tables. Reproducing the scenario with two sessions in a test environment confirms the fix.

## Question 035

### Question
How should a transaction's scope be chosen?

### Answer
Put the smallest complete business change that must succeed atomically inside one transaction. Reserve stock and record the reservation together. Keep user input, remote calls, and unrelated reads outside the transaction to shorten lock and connection holding times. Too small a scope breaks atomicity: separate transactions for debit and credit can leave money missing after a crash. Too large a scope — such as one transaction per HTTP request including external API calls — increases blocking, deadlocks, and the impact of failures. When an operation spans multiple services or databases, a single database transaction cannot cover it; patterns like the outbox, sagas with compensating actions, or idempotent retries are used instead.

## Question 036

### Question
How do long transactions hurt systems?

### Answer
Long transactions can retain locks, old row versions, or log records, delaying other writes, cleanup, and log reuse, depending on the engine. Look for an old open transaction even if its session is idle. Split bulk work only when intermediate commits preserve the required semantics. In PostgreSQL, an old transaction prevents `VACUUM` from removing dead rows across the whole database, causing table and index bloat and, in extreme cases, transaction ID wraparound risks. In SQL Server, it prevents log truncation, so the transaction log grows until the disk fills, and it keeps version store data in `tempdb`. Replication and backups may also be affected. Monitoring the age of the oldest transaction is a key operational metric.

## Question 037

### Question
What is write skew?

### Answer
Two transactions read the same invariant, update different rows, and both commit a combination that breaks the rule. For example, two on-call doctors can each observe that the other is available and both go off duty. Separate row-version checks do not capture this conflict. Write skew is possible under snapshot isolation and PostgreSQL's `REPEATABLE READ`, because each transaction sees a consistent snapshot and their writes touch different rows, so no write-write conflict is detected. Other examples are double-booking meeting rooms, exceeding credit limits across several accounts, and creating duplicate usernames without a unique constraint. Prevention options include `SERIALIZABLE` isolation, locking the rows that represent the invariant with `SELECT ... FOR UPDATE`, or materializing the conflict in a single row or constraint.

## Question 038

### Question
How does optimistic concurrency control detect a stale edit?

### Answer
Read the record's version with its value, then bind that version when saving the edit.

```sql
UPDATE items
SET value = :new_value, version = version + 1
WHERE id = :id AND version = :seen_version;
```

If two editors both read version 3, the first successful update advances it to 4. A later update using version 3 changes zero rows. The caller must handle a conflict or missing row. Every writer must participate in advancing the token. Typical handling options are showing the user the current values and asking them to merge, retrying automatically when the change is commutative, or failing with an HTTP 409 or 412 response. HTTP APIs often expose the version as an `ETag` with `If-Match` headers.

## Question 039

### Question
How does pessimistic concurrency control protect a read-modify-write operation?

### Answer
Acquire a conflicting lock before making the decision and hold it through the update and commit. PostgreSQL's `SELECT ... FOR UPDATE` can protect an existing row this way. Protecting a missing row or a whole range may require a constraint or stronger isolation. SQL Server achieves the same with `WITH (UPDLOCK, HOLDLOCK)` hints, and advisory locks (`pg_advisory_xact_lock`, `sp_getapplock`) protect logical resources that do not map to a single row. Pessimistic locking suits high-contention scenarios where conflicts are frequent and retries would be wasteful, such as allocating sequential numbers or processing a shared balance. It must be combined with short transactions and consistent locking order, and `NOWAIT` or lock timeouts prevent indefinite waiting.

## Question 040

### Question
Which anomaly can survive snapshot isolation?

### Answer
A stable snapshot can hide concurrent decisions about different rows. If two reservations each observe enough capacity and insert different rows, both can commit beyond the limit. Serialize access to a shared capacity row, use an appropriate constraint, or run the decision at serializable isolation with retries. This anomaly is write skew. A related one is the read-only transaction anomaly, where a read-only transaction can observe a state that is inconsistent with any serial order. Snapshot isolation is still widely used because it prevents dirty reads, non-repeatable reads, and most phantoms, and readers never block writers. Developers should identify invariants spanning multiple rows and protect them explicitly rather than assuming snapshot isolation is serializable.

## Question 041

### Question
What can serializable isolation cost under contention?

### Answer
A locking implementation may block overlapping key ranges. A version-based implementation may track dependencies and abort transactions whose combined execution could be unsafe. Compare tail latency and retry rates under representative contention when sizing the cost. In SQL Server, key-range locks can block inserts into ranges that another transaction merely read, and without suitable indexes ranges can cover entire tables, which also raises deadlock frequency. PostgreSQL's Serializable Snapshot Isolation rarely blocks, but under contention, aborts with serialization failures increase, and work repeated by retries consumes resources. Applications must retry the entire transaction, including the reads, and must avoid non-idempotent side effects before commit.

## Question 042

### Question
What is replication?

### Answer
Replication transmits data changes to other copies for availability, read scaling, or integration. Synchronous acknowledgment and asynchronous replay offer different latency and loss guarantees. A mistaken delete can propagate too, so independent recovery history is still necessary. Physical replication ships low-level storage changes, such as PostgreSQL streaming replication or SQL Server Always On availability groups, producing an identical copy of the whole instance or database. Logical replication ships row-level changes and allows selective or cross-version replication. Synchronous replication waits for replicas before acknowledging commits, avoiding data loss on failover at the cost of latency; asynchronous replication is faster but may lose recent transactions. Replication lag must be monitored.

## Question 043

### Question
What is a read replica?

### Answer
A read replica maintains a copy of the writer's data and serves queries. It can offload reports and read-heavy endpoints. Its replay position determines which committed changes are visible at the time of a query. Replicas are typically read-only, receive changes asynchronously, and can also serve as failover candidates. Long-running queries on replicas can conflict with replay: PostgreSQL may cancel them or, with `hot_standby_feedback`, delay cleanup on the primary, causing bloat. Applications need routing logic to send queries to the right node, and connection strings or proxies can direct read-intent traffic. Replicas do not increase write capacity, since every write must still be applied on each copy.

## Question 044

### Question
What consistency risks arise when reading from replicas?

### Answer
A just-created order may be missing, and successive reads from different replicas can move backward in observed time. Route read-after-write requests to the writer or to a replica known to have replayed the relevant commit position. Typical symptoms include a user saving a profile and seeing old data after a redirect, or a background job processing an event before the referenced row appears on the replica. Mitigations include sticky routing to the primary for a short period after writes, waiting until a replica reaches a log sequence number or GTID recorded at commit, using synchronous replication for critical reads, and designing UIs to tolerate brief staleness. Monitoring and alerting on lag help.

## Question 045

### Question
How does primary-secondary replication work?

### Answer
One designated primary accepts writes and sends changes to secondaries. A failover procedure chooses a new writer and fences the old one. If replication is asynchronous, committed changes absent from the promoted node may be lost. The primary writes changes to its log, and secondaries receive and replay that log continuously. Fencing is critical: if the old primary keeps accepting writes after a new one is promoted — a split-brain situation — data diverges and becomes very hard to reconcile. Orchestration tools such as Patroni for PostgreSQL, SQL Server availability groups with a cluster manager, and managed cloud services handle health checks, promotion, and fencing, while clients reconnect through a virtual IP, DNS, or listener.

## Question 046

### Question
What is logical replication?

### Answer
It sends logical changes such as inserts, updates, and deletes identified by table and row key. This permits selective replication and some differences between source and destination. Check engine-specific handling of schema changes, sequences, and conflicting writes. PostgreSQL's built-in logical replication uses publications and subscriptions; it does not replicate DDL or sequence values, so schema changes must be applied to subscribers separately, and tables need a replica identity, usually a primary key, to identify rows for updates and deletes. Use cases include zero-downtime major version upgrades, consolidating data from several databases, replicating a subset of tables to a reporting system, and feeding change streams to other systems.

## Question 047

### Question
What is change data capture (CDC)?

### Answer
CDC exposes committed data changes for downstream consumers, often from the transaction log. A consumer typically pairs an initial snapshot with a durable stream position. It must handle repeats and recover if it falls behind the retention window. Examples include SQL Server's built-in CDC, which writes changes into change tables, and log-based tools like Debezium, which read PostgreSQL logical decoding or MySQL binlogs and publish events to Kafka. CDC enables cache invalidation, search index updates, data warehouse loading, and event-driven integration without modifying application code or adding triggers. Consumers must handle schema changes, ordering per key, and deletes. Unconsumed CDC data can make the source retain log files and fill disks.

## Question 048

### Question
How does SQL Server Change Tracking differ from CDC?

### Answer
Change Tracking identifies keys that changed since a synchronization version, with operation metadata. A consumer can fetch current values for surviving rows. CDC can retain a sequence of captured row changes for its retention period when intermediate changes matter. Change Tracking is lightweight: it records changes synchronously as part of each transaction, without storing old or new values, which suits synchronization scenarios such as mobile offline sync or incremental cache refresh where only the latest state matters. CDC reads the transaction log asynchronously via SQL Agent jobs and stores full before-and-after images, suitable for auditing and ETL that needs history. Both require periodic cleanup, and consumers must handle falling behind the retention period.

## Question 049

### Question
How does event sourcing change the database design?

### Answer
The durable record is an append-only sequence of domain events per entity or stream. Use a unique stream/version pair to detect concurrent appends. Snapshots can shorten replay, and query projections need checkpoints and a rebuild strategy. Current state is derived by replaying events rather than stored directly, so queries usually go to separate read models updated from the event stream. Benefits include a complete audit history, the ability to rebuild projections and answer new questions from past data, and natural integration through events. Costs include complexity, eventual consistency of read models, versioning of event schemas over time, and difficulties with data deletion requirements. It suits domains where history is inherently important, not every CRUD application.

## Question 050

### Question
What problem does an outbox table solve?

### Answer
Write a business change and an event record in one local transaction. A separate relay publishes committed outbox rows and records progress. A crash after publish but before acknowledgment can cause redelivery, so consumers need a stable event ID. Without the outbox, an application that commits to the database and then publishes to a message broker can crash in between, losing the event, or publish an event for a transaction that later rolls back — the dual-write problem. The relay can poll the outbox table or read it through CDC tools such as Debezium. Processed rows are deleted or archived to keep the table small. Event ordering per aggregate should be preserved where consumers depend on it.

## Question 051

### Question
What problem does an inbox table solve?

### Answer
A consumer stores a message ID under a unique constraint in the same transaction as the local business effect. On redelivery, the committed ID lets it skip the effect and acknowledge again. Scope IDs by consumer when several consumers process each event. Message brokers typically guarantee at-least-once delivery, so duplicates arise from retries, consumer crashes before acknowledgment, and broker failovers; without deduplication, a payment could be applied twice. The inbox pattern makes processing effectively exactly-once with respect to the database state. Old inbox entries can be purged after a window longer than the maximum redelivery period. Where possible, naturally idempotent operations, such as upserts with deterministic keys, reduce the need for an explicit inbox.

## Question 052

### Question
How do you design idempotent database writes?

### Answer
Give one logical operation a stable key and enforce uniqueness in its intended scope. Commit the key, request fingerprint, effect, and result together. A retried matching request can receive the stored result, while reuse of the key for a different request should be rejected. Payment APIs commonly use an `Idempotency-Key` header supplied by the client. Concurrent duplicate requests need handling too: the unique constraint makes the second one fail or wait, and it can then return the first result. Some operations are naturally idempotent — setting a status to a value, or upserting by a business key — while increments and inserts with generated IDs are not. Define how long keys are retained and what happens after expiry.

## Question 053

### Question
What is sharding?

### Answer
Sharding distributes subsets of rows across independently managed database nodes using a routing key. For example, route by tenant ID to keep a tenant's orders together. Global joins, key uniqueness, and moving tenants become explicit design problems. Routing strategies include hash-based distribution, which spreads load evenly but complicates range queries; range-based distribution, which keeps ranges together but risks hot spots; and directory-based lookup tables, which allow flexible placement. Cross-shard transactions require distributed protocols or application-level sagas. Resharding when nodes are added is operationally demanding. Systems such as Citus, Vitess, and distributed SQL databases like CockroachDB or YugabyteDB automate parts of this. Sharding should come after vertical scaling, read replicas, and query optimization are exhausted.

## Question 054

### Question
What is partitioning?

### Answer
Partitioning divides a logical table or index into pieces according to a rule, often by date range or a hash. Operations can scan or maintain individual pieces. Partitions can all reside on one server, so partitioning alone need not increase write capacity. In horizontal partitioning, the usual form, rows with the same columns are assigned to different partitions, for example orders divided by month. Benefits include partition pruning for queries that filter on the partition key, fast archival by detaching or switching out whole partitions instead of deleting millions of rows, and maintenance such as index rebuilds per partition. Drawbacks: queries without the partition key may scan every partition, unique constraints must usually include the partition key, and too many partitions add planning overhead.

## Question 055

### Question
What is vertical partitioning?

### Answer
Split columns for the same entity across tables linked by a common key. Keeping a large, rarely used profile document separate from a frequently scanned customer table reduces hot-row width. Reading a complete profile then requires a join. More rows fit on each page of the hot table, so scans and cache usage improve. Vertical partitioning is also used to isolate sensitive columns with stricter permissions, separate frequently updated columns from stable ones to reduce row versioning or locking overhead, and stay within row size limits. Engines already store large values out of row automatically in some cases — PostgreSQL TOAST, SQL Server LOB storage — so measure before splitting. Columnar storage takes this idea to its extreme.

## Question 056

### Question
When can the optimizer prune partitions?

### Answer
It can skip a partition when its bounds cannot contain a matching row. For a table partitioned by month, a half-open date range can identify just one partition. Verify the partitions actually accessed, especially with parameters or functions on the key. Pruning can happen at planning time for literal values and, in engines that support it, at execution time for parameters and join results; PostgreSQL shows "Subplans Removed" in `EXPLAIN ANALYZE` output, and SQL Server plans list actual partitions accessed. Wrapping the partition key in a function, comparing it with a different data type, or filtering only on other columns defeats pruning. Queries that frequently miss the partition key indicate that the partitioning scheme does not match access patterns.

## Question 057

### Question
What is a hot partition?

### Answer
One partition receives a disproportionate share of reads or writes. For example, partitioning by date can direct all new events to the latest partition. Check per-partition load and choose bucketing or a different key if a single partition limits throughput. In a single-node database, a hot latest partition is often fine, since only storage organization is affected, but contention on its last index pages can still limit insert throughput. In sharded or distributed systems, a hot shard caps scalability, because one node handles most of the traffic, for example when a single huge tenant or celebrity account dominates. Mitigations include hashing a key with a bucket number, splitting large tenants, and caching hot reads.

## Question 058

### Question
What choices define a multi-tenant database design?

### Answer
Decide which data, compute, credentials, backups, and schema versions tenants share. Shared tables reduce fleet overhead but require reliable tenant scoping. Dedicated databases can improve isolation and restore flexibility at a higher operational cost. The main models are shared tables with a tenant ID column, a schema per tenant, and a database per tenant, and hybrids are common: small tenants share infrastructure while large or regulated tenants get dedicated databases. Selection criteria include the number of tenants, size variation, isolation and compliance requirements such as data residency, noisy-neighbor risks, per-tenant customization, and the need to restore or delete a single tenant. Changing the model later is expensive, so decide early.

## Question 059

### Question
How do tenants share tables safely?

### Answer
Include a tenant ID in each tenant-owned row. Where IDs are tenant-local, use composite keys and foreign keys such as `(tenant_id, order_id)` so a child cannot reference another tenant's order. Scope queries and test isolation with at least two tenants. Relying on every developer to add `WHERE tenant_id = ...` is fragile; enforce scoping centrally through ORM global query filters, repository layers, or database row-level security, such as PostgreSQL RLS policies or SQL Server security policies based on a session context value. Indexes should usually lead with `tenant_id`. Background jobs, reports, and caches are common leak points, because they may run without a tenant context, so cover them in isolation tests.

## Question 060

### Question
How does schema-per-tenant isolation work?

### Answer
Each tenant has a separate namespace and set of tables in one database. Separate grants can limit access, but tenants still share database resources. Migrations must run across every schema and connection reuse must preserve the correct tenant context. In PostgreSQL, the application typically sets `search_path` per request; forgetting to reset it on a pooled connection can expose another tenant's data. The model allows per-tenant customization and easier per-tenant export or deletion than shared tables. It scales poorly to very large numbers of tenants: thousands of schemas multiply catalog size, migration duration, and monitoring complexity, and some tools struggle with huge numbers of tables. Failed migrations can leave schemas at different versions.

## Question 061

### Question
What are the trade-offs of database-per-tenant isolation?

### Answer
A dedicated database can give a tenant independent backups, restore, permissions, and migration scheduling. Provisioning, connection pools, and schema rollout multiply with tenant count. Shared underlying compute can still create contention. Strong isolation simplifies compliance, data residency, per-tenant encryption keys, and offboarding, where deleting a tenant means dropping a database. It also limits the blast radius of bugs and noisy neighbors when databases run on separate resources. Costs include more connections — each pool per database — catalog and monitoring overhead, cross-tenant reporting requiring data aggregation, and orchestration for migrations across hundreds of databases. Elastic pools in Azure SQL or similar offerings reduce cost by sharing resources among many small databases.

## Question 062

### Question
What is a recovery point objective (RPO)?

### Answer
RPO expresses tolerable data loss as an interval. With a five-minute RPO, recovery should reach a point no more than five minutes before the incident. Backup or log shipping gaps can violate it even when the last scheduled job succeeded. RPO is a business objective agreed with stakeholders, together with RTO, and it drives technical design: an RPO of hours may be met with nightly full backups and periodic log backups, while near-zero RPO requires synchronous replication. Verify both objectives by restoring representative volumes and exercising the application; backup job success alone measures neither. Monitoring should alert when the newest restorable point is older than the RPO, not merely when a job fails.

## Question 063

### Question
What is a recovery time objective (RTO)?

### Answer
RTO is the target elapsed time to resume the agreed service after a disruption. Include detection, promotion or restore, log replay, reconnecting clients, and validation according to the agreed incident boundary. Restore time grows with database size: restoring a multi-terabyte database from backup storage can take many hours, so short RTOs usually require standby replicas or snapshots rather than restores from backups. Human factors matter too — who is on call, whether runbooks are current, and whether credentials and encryption keys are accessible during an incident. RTO should be measured in regular drills, because untested estimates are typically optimistic, and different services or tenants may have different objectives.

## Question 064

### Question
What is point-in-time recovery?

### Answer
Restore a suitable base backup and replay a continuous sequence of logs up to a chosen recovery target. This can recover to immediately before an accidental delete. A missing required log segment can make later recovery targets unreachable. In SQL Server, this requires the full recovery model and log backups restored with `STOPAT`; in PostgreSQL, a base backup plus archived WAL with `recovery_target_time`. Managed cloud databases provide point-in-time restore within a retention window. Recovery is often performed into a separate instance, so the lost data can be extracted and merged back without rolling back legitimate changes made after the incident. Identifying the exact target time requires logs or audit trails of the harmful operation.

## Question 065

### Question
What does high availability mean for a database service?

### Answer
The design keeps downtime within a defined availability target during expected component failures or maintenance. Replicas, failure detection, fencing, and client reconnection all matter. Test the service from the application side during failover. Availability targets are often expressed as percentages: 99.9% allows about 8.8 hours of downtime per year, 99.99% about 53 minutes. HA typically combines redundant nodes across availability zones, automatic failover, and maintenance procedures such as rolling upgrades. HA is not disaster recovery: replicas protect against node failure but replicate logical errors such as accidental deletes, and a region-wide outage may take all nodes down. Applications must retry transient errors after failover.

## Question 066

### Question
What happens during database failover?

### Answer
A standby becomes the serving primary, traffic moves to it, and the previous writer is fenced to prevent conflicting writes. Clients must reconnect and resolve in-flight transactions. Data loss depends on the promoted copy's durability and replication position. Typical failover takes from seconds to a few minutes, including failure detection timeouts, which must balance speed against false positives that cause unnecessary failovers. Connection pools may hold broken connections, so drivers should validate connections and retry with backoff. Transactions in flight at the time of failure have unknown outcomes from the client's perspective, so idempotency matters. After failover, the old primary must be resynchronized or rebuilt before it can rejoin.

## Question 067

### Question
What belongs in a database disaster recovery plan?

### Answer
Specify which failures it covers, recovery objectives, backup locations, keys, dependencies, and who can declare recovery. Include a rehearsed restore or promotion sequence, application checks, and a way to return to normal operation. Scenarios typically include region or data center loss, ransomware or malicious deletion, storage corruption, and operator error. Backups should be stored in a separate region or account with immutability, so an attacker or mistake cannot delete them together with production. The plan should list dependencies such as DNS, secrets, encryption keys, and application configuration, which are often forgotten. Regular drills reveal gaps, and the plan should be versioned and reviewed after infrastructure changes.

## Question 068

### Question
How can a schema migration avoid user-visible downtime?

### Answer
Keep deployed readers and writers compatible during a rolling release. Introduce the new shape, move data in bounded batches, verify it, and switch clients before removing the old shape. Check actual lock and rewrite behavior for the target engine and table size. Some operations rewrite whole tables or take exclusive locks, such as changing a column type, adding a column with a volatile default in older versions, or adding a non-concurrent index. Engine-specific online options help: `CREATE INDEX CONCURRENTLY` in PostgreSQL, `ONLINE = ON` in SQL Server Enterprise, and tools like `gh-ost` or `pt-online-schema-change` for MySQL. Setting `lock_timeout` ensures a migration fails fast instead of queuing behind long queries and blocking everyone.

## Question 069

### Question
How does an expand-and-contract migration work?

### Answer
First add the replacement column or table while the old one remains usable. Keep both representations consistent during the transition and backfill old rows. Switch reads after reconciliation, wait for old writers to drain, and then remove the obsolete representation. For example, renaming `customer_name` to `full_name`: add `full_name`, deploy code that writes both columns, backfill existing rows in batches, deploy code that reads `full_name`, stop writing `customer_name`, and finally drop it in a later release. Synchronization during the transition can use application dual writes or temporary triggers. The pattern takes several deployments but allows rollback at each step and keeps the system available throughout.

## Question 070

### Question
What makes a schema change backward-compatible?

### Answer
The old application can still read and write correctly after the change. Adding a nullable column is often compatible with explicit column lists. Renaming a required column breaks old SQL immediately. Exercise both application versions against the expanded schema. Other compatible changes include adding tables, indexes, and optional constraints that existing data satisfies; incompatible ones include dropping or renaming columns, adding `NOT NULL` columns without defaults, tightening types or constraints, and changing semantics of existing values. Compatibility also matters for consumers beyond the main application: reports, ETL jobs, replicas, and CDC streams. In rolling deployments and with rollback options, old and new versions run simultaneously, so every migration must be compatible with both.

## Question 071

### Question
What does an online index rebuild guarantee in SQL Server?

### Answer
An eligible rebuild permits concurrent access during much of the operation but can still require short lock windows, especially around switching structures. It also consumes extra space, log, CPU, and I/O. Verify feature support and blocking behavior before scheduling it. Online operations require Enterprise Edition or Azure SQL. A short schema modification lock at the end must wait for active queries, and meanwhile blocks new queries; the `WAIT_AT_LOW_PRIORITY` option controls this behavior. Resumable index operations, available in newer versions, allow pausing and resuming long rebuilds. Rebuilds also generate large amounts of log, which affects availability group replicas and log backups, so schedule them with replication bandwidth in mind.

## Question 072

### Question
When should operational data be archived?

### Answer
Move cold data when keeping it in the active set drives up storage or query cost and historical access can tolerate a different path. Check references, reconcile counts or totals, and test retrieval before purging the source copy. Typical candidates are completed orders older than a few years, processed events, and logs. Archival destinations include separate archive tables or databases, cheaper storage tiers, and data lakes in formats like Parquet. Partitioning by date makes archival efficient by detaching whole partitions. Define who can access archived data, how quickly, and how legal retention and deletion rules apply to it. Deleting in small batches avoids long locks and log growth.

## Question 073

### Question
What must a data retention policy specify?

### Answer
Define a purpose, retention clock, period, owner, and disposal action for each data category and copy. Account for legal holds, backups, derived datasets, and evidence that scheduled purges completed. Retention periods come from legal requirements — such as tax records kept for ten years in Germany — and privacy principles like GDPR storage limitation, which require deleting personal data when no longer needed. The retention clock defines when the period starts, for example at contract end rather than record creation. Disposal actions can be deletion, anonymization, or archival. Automating enforcement with scheduled jobs and monitoring is more reliable than manual cleanup, and the policy should be reviewed with legal and privacy teams.

## Question 074

### Question
Why is a GDPR erasure request more than a DELETE statement?

### Answer
A person's data may exist in related tables, exports, search indexes, and backups. Determine with the responsible privacy team which data is covered and which exceptions apply, track deletion across copies, and ensure restored data does not silently reappear. [European Commission guidance](https://commission.europa.eu/law/law-topic/data-protection/information-individuals_en) Exceptions include data that must be retained for legal obligations, such as invoices. Practical approaches include a data inventory mapping where personal data lives, deleting or anonymizing rows while preserving referential integrity, propagating deletions to caches, analytics, and third-party processors, and recording completed erasures. Since modifying backups is usually impractical, maintain a deletion log that is reapplied after any restore.

## Question 075

### Question
What makes a dataset anonymized?

### Answer
Individuals can no longer be identified by means reasonably likely to be used, including linkage to other available records. Removing names may leave rare combinations of age, location, and occupation identifying. Assess the released data in its actual context. Research has shown that zip code, birth date, and gender together uniquely identify most people in some populations. Techniques include generalization, such as age ranges instead of birth dates; suppression of rare values; aggregation with minimum group sizes; adding noise; and formal approaches like k-anonymity and differential privacy. Truly anonymized data falls outside GDPR, but the bar is high, and anonymization must be reassessed as other datasets become available.

## Question 076

### Question
What is pseudonymization?

### Answer
Replace direct identifiers with tokens and protect the information needed to reconnect them to people. For example, an analysis table can use random subject IDs with a separately controlled lookup. Re-identifiable records remain personal data. [European Commission guidance](https://commission.europa.eu/law/law-topic/data-protection/information-business-and-organisations/application-gdpr_en) Pseudonymization reduces risk and is recognized as a security measure, enabling analytics and testing with less exposure. Techniques include random tokens with mapping tables, keyed hashing such as HMAC with a secret key, and format-preserving encryption. Plain unsalted hashes of emails or phone numbers are weak, because attackers can hash candidate values and compare. Keep the re-identification key separate, with strict access control and auditing.

## Question 077

### Question
What does encryption at rest protect?

### Answer
It protects stored files, volumes, or backups against access without the decryption key. A live database authorized to decrypt a volume still serves data to authorized queries. Cover backup copies and verify key recovery in a restore drill. Implementations include Transparent Data Encryption in SQL Server and Oracle, storage-level encryption in cloud providers, and file system or disk encryption. It addresses threats such as stolen disks, leaked backup files, or improperly decommissioned hardware, and is often required for compliance. It does not protect against SQL injection, compromised application credentials, or malicious administrators with database access. Key management matters most: keys stored in a key vault or HSM with rotation, and lost keys make backups unrecoverable.

## Question 078

### Question
How do you protect database traffic in transit?

### Answer
Use TLS and configure clients to validate the server certificate and expected identity. Cover replication and administrative connections as well as application traffic. A connection encrypted to the wrong endpoint can still disclose credentials and data. Many drivers historically defaulted to encryption without certificate validation — for example, `TrustServerCertificate=True` in SQL Server connection strings or `sslmode=require` in PostgreSQL — which protects against passive eavesdropping but not man-in-the-middle attacks; use `verify-full` or proper certificate validation. Enforce TLS on the server side so unencrypted connections are rejected. Certificate rotation must be planned so expiry does not cause outages, and network-level controls such as private endpoints complement encryption.

## Question 079

### Question
When would you use column-level encryption?

### Answer
Encrypt selected sensitive fields when their plaintext should be visible to a narrower set of actors. Decide where keys and decryption live. Randomized ciphertext complicates equality searches, while deterministic encryption can reveal repeated values. Examples include national ID numbers, health data, and payment information. Client-side encryption, such as SQL Server Always Encrypted, keeps keys outside the database so even database administrators cannot read plaintext; server-side functions like `pgcrypto` are simpler but expose data to anyone who can call them with the key. Encrypted columns cannot be efficiently range-searched, sorted, or used in most indexes, and key rotation requires re-encrypting data. Searching often uses a separate keyed hash column for exact matches.

## Question 080

### Question
What protection does SQL Server dynamic data masking provide?

### Answer
It changes how selected values are displayed to users lacking unmasking privileges. The underlying data stays intact and users with broad query access may infer values. Use permissions, scoped views, or stronger controls for actual confidentiality boundaries. For example, an email can be shown as `aXXX@XXXX.com` and a credit card as the last four digits. However, a user with ad hoc query access can run predicates like `WHERE salary > 50000` and narrow down values through repeated queries, because filtering works on unmasked data. Masking is useful for reducing accidental exposure in support tools and reports, but it is a convenience feature rather than a security boundary.

## Question 081

### Question
How does least privilege apply to database accounts?

### Answer
Give each identity only the operations and objects it needs. A reporting account may need read access to a few views, while a migration identity temporarily needs DDL privileges. Separate these accounts and verify denied operations as well as allowed ones. Application accounts should not own the schema, be members of `db_owner` or superuser roles, or have permissions to drop tables, so that a SQL injection or compromised service cannot destroy data or escalate. Use managed identities or short-lived credentials where possible instead of long-lived passwords in configuration. Review privileges periodically and remove accounts of decommissioned services. Administrative access should be audited and ideally granted just in time.

## Question 082

### Question
What is a database role?

### Answer
A role groups permissions that can be granted to users or service identities. For example, grant the reporting role access to reporting views, then manage membership centrally. Review inherited privileges when assessing effective access. SQL Server has fixed roles such as `db_datareader` and `db_datawriter` plus user-defined roles; PostgreSQL roles can act as users, groups, or both, and can inherit from other roles. Granting permissions to roles rather than individual users makes access manageable and auditable as people and services change. Default privileges (PostgreSQL `ALTER DEFAULT PRIVILEGES`) ensure new tables receive the right grants. Overly broad built-in roles should be avoided in favor of specific grants.

## Question 083

### Question
How can a stored procedure act as a permission boundary?

### Answer
Grant callers execute access to a narrowly scoped routine while restricting direct access to underlying tables. Effective privileges depend on engine rules such as ownership chaining or definer rights. Review dynamic SQL and verify behavior using the caller's actual role. In SQL Server, ownership chaining lets a procedure access tables owned by the same owner without the caller having table permissions, but dynamic SQL inside the procedure breaks the chain and runs with caller permissions unless `EXECUTE AS` or module signing is used. PostgreSQL functions declared `SECURITY DEFINER` run with the owner's privileges and must set a safe `search_path` to avoid hijacking. This approach constrains operations to vetted logic.

## Question 084

### Question
How do you review an ORM-generated query?

### Answer
Capture the SQL and safely representative parameter values from a real code path. Check round trips, projection, join multiplicity, and the execution plan. Compare returned rows and total latency with what the application actually consumes. Tools include EF Core's logging with `LogTo` or `ToQueryString()`, Hibernate's SQL logging, MiniProfiler, and APM traces that show queries per request. Look for N+1 patterns, cartesian explosion from multiple includes, client-side evaluation, `SELECT *` equivalents, missing pagination, and implicit conversions caused by mismatched parameter types such as `nvarchar` versus `varchar`. Write integration tests that assert on query counts for critical endpoints to catch regressions when models change.

## Question 085

### Question
When would you use split queries in EF Core?

### Answer
Including two sibling collections can multiply joined rows for each parent. A split query loads collections through separate SQL commands, reducing repeated data but adding round trips and potentially observing changes between commands. Use suitable transaction isolation when a consistent view is required. [EF Core documentation](https://learn.microsoft.com/en-us/ef/core/querying/single-split-queries) For example, loading 100 blogs with 50 posts and 20 tags each in a single query returns 100,000 rows with repeated blog data, while split queries return 100 + 5,000 + 2,000 rows. Enable them per query with `AsSplitQuery()` or globally through configuration. Split queries require stable ordering to fix up relationships correctly, and with pagination, each command must apply the same ordering and limits.

## Question 086

### Question
What overhead does entity tracking add in EF Core?

### Answer
The context tracks entity identity and change information for later saves. This costs memory and CPU but can reuse an existing tracked instance. For read-only endpoints, compare DTO projections or `AsNoTracking()` and check how duplicate entities are handled. Tracking stores snapshots of original values, and `SaveChanges` and `DetectChanges` compare every tracked entity, which becomes slow when a long-lived context accumulates thousands of entities. `AsNoTrackingWithIdentityResolution()` avoids tracking while still deduplicating instances within one query. Projections with `Select` into DTOs avoid materializing full entities altogether. Contexts should be short-lived, typically one per request or unit of work, to keep tracking costs bounded and avoid stale data.

## Question 087

### Question
What trade-off do you make when using Dapper?

### Answer
Dapper executes developer-supplied SQL and maps result rows to .NET objects. You control projection and joins directly, while owning SQL maintenance, relationship assembly, and write behavior. Bind parameters through Dapper's API. [Dapper project](https://github.com/DapperLib/Dapper) It adds very little overhead over raw ADO.NET, making it popular for performance-critical reads and complex reporting queries. There is no change tracking, migration system, or LINQ translation, so refactoring column names requires updating SQL strings, ideally caught by integration tests. Multi-mapping and `QueryMultiple` assemble related objects from joins or multiple result sets. Many teams combine EF Core for writes and simple CRUD with Dapper for optimized read paths.

## Question 088

### Question
How should database query timeouts be chosen?

### Answer
Fit the command timeout within the request's end-to-end budget and distinguish it from connection acquisition time. Propagate cancellation, clean up the transaction and connection, and investigate slow plans or blocking. A timeout alone does not establish whether a write committed. Defaults are often unsuitable: ADO.NET's 30-second command timeout exceeds many API latency budgets, while long reports may need more. Client-side timeouts cancel the request, but the server may continue work briefly; server-side limits such as PostgreSQL's `statement_timeout` protect the database from runaway queries. Retrying timed-out writes without idempotency can duplicate effects. Track timeout rates per query, because increases usually signal plan regressions, blocking, or saturation.

## Question 089

### Question
What is connection pool exhaustion?

### Answer
All available pooled connections are checked out and new requests queue or time out waiting for one. Check checkout duration, slow transactions, leaks, and demand relative to the database's connection budget before raising the pool limit. Symptoms include errors like "Timeout expired... obtaining a connection from the pool" in ADO.NET, even though the database itself may be idle. Raising pool size can make things worse if the real problem is slow queries or blocking, because more concurrent sessions overload the server further. Little's law helps estimate need: connections in use equal request rate times average hold time. With many application instances, the sum of pool sizes must stay within the database's connection limit.

## Question 090

### Question
How do connection leaks arise?

### Answer
An error, early return, or unconsumed streaming result can leave a borrowed connection checked out. Use scoped disposal or a finally block on every path. Compare checkout and return counts and trace long-held connections to their callers. Other causes include data readers not disposed, connections stored in static fields or long-lived objects, async code that forgets to `await` disposal, and transactions left open by exceptions, which keep the connection busy. Leaks often appear only under load or after rare error paths, so they surface as gradual degradation until the pool is exhausted. Pool metrics, driver event counters, and periodic logging of long-held connections with stack traces help locate them.

## Question 091

### Question
What does database observability help you determine?

### Answer
It connects visible symptoms such as checkout latency to database behavior such as lock waits, slow plans, or connection queues. Correlate timestamps, query fingerprints, and application traces while keeping sensitive parameter values out of broad logs. Good observability combines database-side data — query statistics (`pg_stat_statements`, Query Store), wait events, locks, replication lag, and resource usage — with application-side traces that show which endpoint issued which query, for example through OpenTelemetry database spans. This makes it possible to answer whether a slowdown is caused by more traffic, a specific new query, a plan change, blocking, or infrastructure. Dashboards and alerts should focus on user-facing latency and errors.

## Question 092

### Question
Which metrics distinguish demand from database saturation?

### Answer
Compare request rate, latency percentiles, and errors with CPU, I/O latency, lock waits, active sessions, and pool queue time. Break down by query or endpoint, since a global average can hide one slow tenant or a newly expensive report. If latency rises proportionally with request rate while resource usage stays moderate, the system is handling more demand; if latency rises sharply while CPU, I/O queues, or active sessions are near limits, the database is saturated. Rising lock waits with low resource usage point to contention rather than capacity. The USE method — utilization, saturation, errors — applied to each resource, together with per-query statistics, distinguishes these cases.

## Question 093

### Question
What is a slow query log useful for?

### Answer
It records statements or fingerprints meeting a duration threshold. Group them by frequency and total time as well as worst duration. A frequently repeated query just below the threshold may dominate load, so also review aggregate query statistics. MySQL's slow query log, PostgreSQL's `log_min_duration_statement` with `auto_explain` for plans, and SQL Server Extended Events serve this purpose; tools like `pt-query-digest` or pgBadger aggregate entries. The threshold should be low enough to catch problems without logging excessively. Logs may contain sensitive literal values, so control access and retention. Combining slow logs with execution plans and parameter values makes the findings actionable.

## Question 094

### Question
How do you interpret database wait statistics?

### Answer
Take differences across the incident interval to see where sessions spent time, such as locks, log flushes, or storage reads. Exclude routine background waits and correlate dominant waits with the affected queries and host metrics. In SQL Server, `sys.dm_os_wait_stats` accumulates waits since restart, so snapshots before and after are needed; common types include `PAGEIOLATCH` (data file reads), `WRITELOG` (log flushes), `LCK_M_*` (lock waits), `CXPACKET`/`CXCONSUMER` (parallelism), and `RESOURCE_SEMAPHORE` (memory grants). PostgreSQL exposes `wait_event` in `pg_stat_activity`, which can be sampled. Wait analysis tells you what the database is waiting on, guiding whether to tune queries, storage, or locking.

## Question 095

### Question
How do you plan database capacity?

### Answer
Forecast peak request rate, row and index growth, retention, and the working set, then replay representative load to identify the first limiting resource. Include headroom for failover, backup, maintenance, and the time needed to add capacity. The working set — data frequently accessed — should fit in memory for predictable OLTP latency. Growth trends come from historical metrics and business plans such as marketing campaigns or new markets. Load tests should use realistic data volumes and query mixes, because small test databases hide index and plan problems. Plan for the slowest scaling path: upgrading hardware, adding replicas, or sharding takes weeks or months to prepare.

## Question 096

### Question
How would you model an order's price when catalog prices can change?

### Answer
Keep the current offer on the product and record the agreed unit price on each order line at purchase. The two values describe different facts. Joining old orders to today's catalog price would change historical totals after a price update. The same principle applies to tax rates, discounts, currency exchange rates, product names, and addresses: anything that defined the transaction at the time should be captured on the transaction record. This is not harmful denormalization but correct modeling of historical facts. Store enough detail to reproduce the invoice exactly, including quantities, unit prices, discounts, tax rates, and rounding. If price history itself is needed, keep a separate table with validity periods.

## Question 097

### Question
When does deliberate denormalization improve performance?

### Answer
After measuring an expensive repeated join or aggregation, store a derived result such as daily sales per store. Define its source of truth, freshness target, update strategy, and reconciliation. Measure both the faster read and the cost of keeping it correct. Update strategies include synchronous maintenance in the same transaction, triggers, materialized or indexed views, and asynchronous updates through events or batch jobs. Synchronous updates keep data consistent but add write latency and contention on hot summary rows, while asynchronous updates are cheaper but stale. A periodic reconciliation job comparing derived data with the source detects drift. Without these definitions, denormalized data gradually becomes untrustworthy.

## Question 098

### Question
What is a read model?

### Answer
A schema or projection shaped for a particular query, such as an order-summary table keyed by customer. It may be rebuilt from authoritative writes. If updated asynchronously, consumers need a known freshness expectation. Read models are central to CQRS (Command Query Responsibility Segregation), where writes go through a normalized model enforcing invariants and reads come from denormalized structures optimized for screens or APIs. They can live in the same database, in a different engine such as a search index or document store, or in a cache. Because they are derived, they can be discarded and rebuilt when requirements change, which requires replayable sources such as event streams or full recomputation.

## Question 099

### Question
What is a write model?

### Answer
It represents the data and operations needed to validate changes atomically. An order write model might keep order lines and stock reservations under explicit constraints. A separate read projection is optional and should justify its maintenance cost. The write model focuses on consistency: normalized tables, constraints, transactions, and aggregate boundaries that define what must change together. Queries against it are typically by key, to load the state needed for a decision. In many applications, one model serves both reads and writes adequately; splitting adds complexity, eventual consistency, and synchronization logic. Introduce separate read models when read and write requirements diverge substantially in shape, scale, or performance.

## Question 100

### Question
What should a mid-level developer own when shipping a database-backed feature?

### Answer
For an order search endpoint, own the schema and migration, query correctness, pagination, and indexes. Validate on representative data, inspect plans and round trips, and monitor latency and errors after rollout. Know how to revert the application or repair a partial migration. This also includes concurrency behavior — what happens with simultaneous requests — transaction scope, idempotency of writes, and error handling for constraint violations and timeouts. Consider security aspects such as tenant scoping, permissions, and personal data retention. Document the design decisions and operational considerations for others. Owning a feature means being able to explain its database behavior under load and diagnose it in production, not just making tests pass.
