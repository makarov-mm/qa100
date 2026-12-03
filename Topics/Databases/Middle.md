# Databases Middle Interview Questions

Diagnose performance and concurrency problems and choose replication, partitioning, and schema strategies.

## Question 001

### Question
How does MVCC work?

### Answer
Multi-version concurrency control keeps several versions of a row. Each transaction reads a snapshot showing versions committed before it started (or before each statement under Read Committed), so readers do not block writers. Old versions are cleaned up later by vacuum in PostgreSQL or by version store cleanup in SQL Server.

## Question 002

### Question
What anomaly does snapshot isolation still allow?

### Answer
Write skew. Two transactions read overlapping data, make decisions, and update different rows, each valid alone but violating a rule together. Example: two on-call doctors each check that another doctor is on call and both go off duty. Serializable isolation, explicit locks, or materialized constraints prevent it.

## Question 003

### Question
What is parameter sniffing?

### Answer
The optimizer compiles a cached plan using the parameter values of the first execution. If those values are atypical, the plan can be poor for later calls, such as a nested loop plan reused for a customer with millions of rows. Fixes include recompiling, optimizing for typical values, or separate queries for skewed cases.

## Question 004

### Question
How would you investigate a query that suddenly became slow?

### Answer
Compare the current plan with a previous good one, using Query Store or `pg_stat_statements` history. Check for changed data volume, stale statistics, parameter sensitivity, blocking, and resource pressure. Fix the root cause, such as an index or statistics update, rather than only forcing a plan.

## Question 005

### Question
What is lock escalation?

### Answer
Converting many fine-grained row or page locks into a single table lock to save memory. SQL Server attempts it at about 5,000 locks per statement on one object. It can suddenly block other sessions; batching large updates keeps lock counts below the threshold.

## Question 006

### Question
What causes table bloat in PostgreSQL, and how is it managed?

### Answer
Updates and deletes leave dead tuples that `VACUUM` reclaims for reuse. If autovacuum falls behind, or a long-running transaction keeps old snapshots alive, tables and indexes grow. Tune autovacuum per table, avoid idle-in-transaction sessions, and use `pg_repack` for heavily bloated tables.

## Question 007

### Question
What is the difference between synchronous and asynchronous replication?

### Answer
Synchronous replication waits for a replica to confirm a write before committing, so failover loses no committed data but writes have higher latency. Asynchronous replication commits locally and ships changes later, so failover can lose recent transactions. Semi-synchronous modes trade between them.

## Question 008

### Question
What is replication lag, and how do you handle read-your-writes consistency?

### Answer
The delay between a commit on the primary and its visibility on a replica. A user who saves a profile and immediately reads from a lagging replica sees old data. Route the user's reads to the primary for a short time after writes, or wait until the replica reaches the commit's log position.

## Question 009

### Question
What is table partitioning, and what does it help with?

### Answer
Splitting a table into partitions by range, list, or hash of a key, such as one partition per month. Queries filtering on the key skip irrelevant partitions, and old data can be dropped instantly by detaching a partition. Queries that do not filter on the partition key may become slower.

## Question 010

### Question
How does sharding differ from partitioning?

### Answer
Partitioning splits a table within one database server; sharding distributes data across multiple servers. Sharding scales writes and storage but complicates cross-shard queries, transactions, and rebalancing. Choose a shard key with high cardinality that matches the dominant access pattern.

## Question 011

### Question
What makes a good shard key?

### Answer
It spreads data and load evenly, keeps related data on the same shard, and appears in most queries. Tenant ID suits multi-tenant SaaS until one tenant becomes huge. Monotonic keys like timestamps create a hot shard for new writes unless hashed.

## Question 012

### Question
What is an execution plan regression after an upgrade, and how do you guard against it?

### Answer
A new optimizer version or compatibility level picks a worse plan for some queries. Capture baseline plans and performance before upgrading, test critical queries on a copy of production data, and use features like Query Store plan forcing or staged compatibility level changes.

## Question 013

### Question
How do you implement soft delete, and what are its pitfalls?

### Answer
Add a flag or `DeletedAt` column and filter it in queries. Pitfalls include forgetting the filter, unique constraints that block re-creating a deleted record, and growing tables. Use filtered unique indexes, global query filters in the ORM, and archival jobs.

## Question 014

### Question
What is an index-only scan, and what prevents it in PostgreSQL?

### Answer
The query is answered from the index without fetching heap pages. PostgreSQL must still verify visibility, and it can skip the heap only for pages marked all-visible in the visibility map. Recently modified tables therefore get fewer benefits until vacuum runs.

## Question 015

### Question
How do you choose between a JSON column and normalized tables?

### Answer
JSON suits sparse, variable attributes read as a whole, such as user settings or external payloads. Normalized columns suit data you filter, join, aggregate, or constrain. You can index JSON paths with GIN or computed columns, but type safety and constraints are weaker.

## Question 016

### Question
What is a materialized view, and how do you keep it fresh?

### Answer
It stores query results physically for fast reads. Refresh it fully on a schedule, concurrently to avoid blocking readers, or incrementally where supported, such as SQL Server indexed views maintained on every write. Choose based on how stale readers can tolerate data being.

## Question 017

### Question
What is the outbox pattern in database terms?

### Answer
Write the business change and an event row into an outbox table in the same transaction. A separate process reads the outbox and publishes events to a message broker, marking them sent. This avoids losing events or publishing events for rolled-back changes.

## Question 018

### Question
What is change data capture?

### Answer
Reading committed changes from the database log, such as PostgreSQL logical decoding or SQL Server CDC, and streaming them to other systems. Tools like Debezium publish them to Kafka. It avoids dual writes but exposes the table schema as an integration contract.

## Question 019

### Question
How do you perform a zero-downtime schema migration?

### Answer
Use expand and contract: add new columns or tables compatible with old code, deploy code writing both forms, backfill data, switch reads, and finally remove old structures. Each step must be backward compatible with the running application version. Avoid long table locks by using online operations.

## Question 020

### Question
How do you handle hot rows such as a global counter?

### Answer
Many transactions updating one row serialize on its lock. Split the counter into several rows and sum them on read, aggregate updates in memory and flush periodically, or use a dedicated counter service. Sequences and identity columns avoid this for ID generation.

## Question 021

### Question
What is the difference between OLTP and OLAP databases?

### Answer
OLTP systems handle many short transactions touching few rows, with row-oriented storage and normalized schemas. OLAP systems scan and aggregate large volumes with columnar storage and star schemas. Running heavy analytics on the OLTP primary harms transactional latency.

## Question 022

### Question
What is a star schema?

### Answer
A fact table of measurable events, such as sales, with foreign keys to dimension tables like date, product, and store. It simplifies analytical queries and suits columnar engines. Slowly changing dimensions track history, for example with type 2 rows that have validity periods.

## Question 023

### Question
How do you diagnose blocking in production?

### Answer
Query the database's lock and session views, such as `sys.dm_exec_requests` with `blocking_session_id` or `pg_locks` joined with `pg_stat_activity`. Find the head blocker and what it is waiting on, often an open transaction from an application or a long migration. Then shorten transactions or fix indexing.

## Question 024

### Question
What is point-in-time recovery?

### Answer
Restoring a full backup and replaying the transaction log up to a specific moment, such as just before an accidental `DELETE`. It requires continuous log archiving. Recovery point objective depends on how often logs are archived; recovery time depends on backup size and replay speed.

## Question 025

### Question
When would you choose a document database over a relational one?

### Answer
When data is naturally hierarchical and read as aggregates, the schema varies by record, and access patterns are known, such as product catalogs or content management. If you need complex ad hoc queries, many-to-many relationships, or multi-entity transactions, a relational database is usually simpler.
