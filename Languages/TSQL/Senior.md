# Transact-SQL (T-SQL) — Senior

## Question 001

### Question
How would you diagnose one stored procedure that is fast for most tenants and slow for one?

### Answer
Compare input sizes, actual plans, estimates, and logical reads for representative tenant IDs. Test a targeted change across both common and extreme cases.

## Question 002

### Question
How do you approach performance tuning on a busy SQL Server instance?

### Answer
Start with waits and Query Store to find the top resource consumers, examine their plans, fix indexing and query design, check configuration like MAXDOP and cost threshold for parallelism, and verify improvements with measurements.

## Question 003

### Question
How do you handle a procedure that is slow for one tenant only?

### Answer
Compare actual plans for that tenant and others, check data skew and statistics, test with the tenant's parameters, and apply solutions such as filtered statistics, query hints via Query Store, separate code paths for large tenants, or Parameter Sensitive Plan optimization.

## Question 004

### Question
How do you design a T-SQL codebase for maintainability at scale?

### Answer
Organize by schema per domain, use consistent naming and error handling templates, keep procedures small, keep code in source control with automated deployment and tests, and document data contracts.

## Question 005

### Question
How do you plan an upgrade of SQL Server versions?

### Answer
Test workloads with the new version and current compatibility level, capture Query Store baselines, raise compatibility level gradually while monitoring regressions, and use plan forcing for regressions.

## Question 006

### Question
What are Intelligent Query Processing features, and how do they affect tuning?

### Answer
Features like adaptive joins, memory grant feedback, batch mode on rowstore, scalar UDF inlining, and Parameter Sensitive Plan optimization adjust execution automatically. They reduce manual tuning but can change plans after upgrades.

## Question 007

### Question
How do you approach high availability for SQL Server databases?

### Answer
Use Always On availability groups with synchronous replicas for automatic failover and asynchronous replicas for disaster recovery, or managed services with built-in HA. Test failovers and client reconnection behavior.

## Question 008

### Question
How do readable secondaries affect application design?

### Answer
They can offload reporting queries using `ApplicationIntent=ReadOnly`, but data may lag and queries run under snapshot isolation. Applications must tolerate staleness and route only suitable queries.

## Question 009

### Question
How do you secure SQL Server data access?

### Answer
Use least-privilege roles, grant execute on procedures instead of table access where appropriate, enable TDE for at-rest encryption, Always Encrypted for sensitive columns, auditing, and TLS for connections.

## Question 010

### Question
What is Always Encrypted?

### Answer
Encryption of selected columns on the client side, so SQL Server never sees plaintext values or keys. It protects against administrators reading data but limits query operations on encrypted columns.

## Question 011

### Question
How do you plan capacity for SQL Server?

### Answer
Measure CPU, memory, I/O latency, log throughput, and tempdb usage under peak workloads, project growth, and test with representative loads. Consider licensing costs per core when sizing.

## Question 012

### Question
How do you manage index maintenance?

### Answer
Update statistics regularly, rebuild or reorganize indexes based on fragmentation only where it impacts performance, and focus on missing and unused indexes. On SSDs, fragmentation matters less than statistics.

## Question 013

### Question
How do you migrate from on-premises SQL Server to Azure?

### Answer
Assess compatibility with Azure SQL Database or Managed Instance using Azure Migrate or DMA, choose the target based on features like SQL Agent and cross-database queries, migrate with minimal downtime methods, and validate performance.

## Question 014

### Question
How do you approach archiving and partitioning large tables?

### Answer
Partition by date with aligned indexes to switch out old partitions quickly, archive to cheaper storage, and design queries to use partition elimination. Plan partition maintenance and sliding windows.

## Question 015

### Question
How do you evaluate putting business logic in stored procedures?

### Answer
Procedures reduce round trips and centralize data rules, but logic becomes harder to test and version alongside application code. Keep data-intensive set operations in SQL and complex business rules in application layers.

## Question 016

### Question
How do you design auditing for compliance?

### Answer
Use SQL Server Audit for access events, temporal tables or change tracking for data history, protect audit logs from tampering, and define retention policies aligned with regulations.

## Question 017

### Question
How do you handle change data capture for integrations?

### Answer
Enable CDC on tables to capture changes from the transaction log, consume them with tools like Debezium or Azure services, and manage retention and schema changes carefully.

## Question 018

### Question
How do you mentor developers writing T-SQL?

### Answer
Teach set-based thinking, reading execution plans, indexing basics, transactions and isolation, and error handling patterns, and review queries for sargability and implicit conversions.

## Question 019

### Question
How do you lead a database incident investigation?

### Answer
Collect waits, blocking chains, Query Store data, error logs, and recent changes, stabilize with targeted actions such as killing a head blocker or forcing a plan, then perform root cause analysis and preventive fixes.

## Question 020

### Question
How do you balance normalization and performance in SQL Server?

### Answer
Normalize for integrity, then denormalize selectively with indexed views, computed columns, or summary tables where measured performance requires it, keeping consistency rules explicit.

## Question 021

### Question
When would you use In-Memory OLTP?

### Answer
For extremely high-throughput, latch-contended workloads like session state or queues, using memory-optimized tables and natively compiled procedures. It has feature limitations and memory requirements, so test carefully.

## Question 022

### Question
How do you set standards for database deployments across teams?

### Answer
Require source-controlled schemas, automated migrations, peer review of database changes, pre-deployment checks for blocking operations, and rollback or forward-fix plans.

## Question 023

### Question
How do you evaluate a vendor's or ORM's generated SQL?

### Answer
Capture queries with Extended Events or Query Store, check plans and parameterization, identify N+1 patterns and implicit conversions, and work with developers to optimize mappings or replace hot queries.

## Question 024

### Question
How do you protect against runaway queries?

### Answer
Use Resource Governor where available, query timeouts in applications, Query Store hints, monitoring alerts for long-running queries, and review of ad hoc reporting access.

## Question 025

### Question
What does a well-managed SQL Server environment look like to you?

### Answer
Source-controlled schema and code, Query Store enabled with baselines, tested backups and HA, least-privilege access, monitored waits and blocking, documented maintenance, and regular performance reviews.
