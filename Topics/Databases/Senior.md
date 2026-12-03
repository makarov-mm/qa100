# Databases Senior Interview Questions

Design data platforms for scale and reliability, plan migrations and recovery, and lead database decisions.

## Question 001

### Question
How do you choose a database for a new system?

### Answer
Start from data shape, access patterns, consistency needs, scale projections, latency targets, and team expertise. A relational database is the default for transactional business data. Add specialized stores, such as search, cache, or time-series, only when a measured requirement justifies the operational cost.

## Question 002

### Question
What does the CAP theorem actually say, and how is it misused?

### Answer
During a network partition, a replicated system must choose between consistency (linearizability) and availability for every request. It says nothing about behavior without partitions. PACELC adds that even without partitions there is a latency versus consistency trade-off. Labeling whole products "CP" or "AP" oversimplifies configurable systems.

## Question 003

### Question
How do distributed databases achieve strong consistency?

### Answer
They replicate each data range with a consensus protocol such as Raft or Paxos, committing writes once a majority acknowledges. Spanner adds synchronized clocks with bounded uncertainty for external consistency; CockroachDB uses hybrid logical clocks. Cross-region writes pay at least one round trip to a majority.

## Question 004

### Question
How do you plan capacity for a database?

### Answer
Measure current CPU, memory, I/O, storage growth, and connection usage, and model them against business growth. Identify the first resource to saturate and its headroom, and include peaks and maintenance windows. Load test with production-like data before major launches.

## Question 005

### Question
How do you define RPO and RTO, and how do they drive architecture?

### Answer
Recovery point objective is acceptable data loss; recovery time objective is acceptable downtime. An RPO of zero requires synchronous replication; an RTO of minutes requires automated failover and tested runbooks. Tighter targets increase cost, so agree on them per system with the business.

## Question 006

### Question
How would you migrate a large database to a new platform with minimal downtime?

### Answer
Take an initial bulk copy, then stream ongoing changes with CDC or logical replication until the target catches up. Validate with row counts and checksums, run shadow reads to compare results, and cut over during a short write freeze. Keep reverse replication or a rollback plan until confidence is established.

## Question 007

### Question
How do you handle multi-tenant data isolation?

### Answer
Options are a shared schema with a tenant ID column, a schema per tenant, or a database per tenant. Shared tables are cheapest but need row-level security or rigorous filtering; separate databases isolate noisy neighbors and simplify per-tenant restore but cost more to operate. Many systems mix tiers by customer size.

## Question 008

### Question
How do you prevent one tenant or query from degrading the whole database?

### Answer
Use resource governance such as SQL Server Resource Governor or per-role limits, statement timeouts, connection limits per service, and query review. Route reporting workloads to replicas or a warehouse. Monitor top queries by total resource use, not just by duration.

## Question 009

### Question
What are the risks of distributed transactions across services?

### Answer
Two-phase commit blocks if the coordinator fails at the wrong moment, adds latency, and couples service availability. Most service architectures prefer sagas with compensating actions, idempotent operations, and the outbox pattern, accepting eventual consistency with explicit business handling.

## Question 010

### Question
How do you make database failover safe?

### Answer
Use a single authority to decide the primary, such as a consensus-based cluster manager, and fence the old primary to prevent split brain. Clients must reconnect to the new primary through DNS, a proxy, or a cluster-aware driver. Test failovers regularly and measure the data loss and downtime they actually cause.

## Question 011

### Question
How do you approach indexing strategy for a large, evolving schema?

### Answer
Base indexes on observed query workloads, not guesses. Periodically review unused and duplicate indexes, which cost writes and memory, and missing-index suggestions, which need human judgment. Treat index changes like code: review, test on production-sized data, and roll out online.

## Question 012

### Question
How do you design data retention and deletion to satisfy regulations such as GDPR?

### Answer
Classify personal data, define retention per category, and implement deletion that reaches all copies: replicas, caches, search indexes, analytics stores, and backups through expiry or crypto-shredding. Log deletions for audit. Designing for deletion early is much cheaper than retrofitting it.

## Question 013

### Question
What is crypto-shredding?

### Answer
Encrypt each subject's data with its own key and delete the key to make the data unreadable everywhere, including in immutable backups. It requires reliable key management and careful handling of derived or denormalized copies that were not encrypted with that key.

## Question 014

### Question
How do you secure a production database?

### Answer
Apply least-privilege roles per service, avoid shared administrator accounts, enforce TLS and encryption at rest, and keep the database off public networks. Audit privileged access, rotate credentials through a secrets manager, patch regularly, and restrict who can read backups.

## Question 015

### Question
How do you detect and handle data corruption?

### Answer
Enable page checksums, run integrity checks such as `DBCC CHECKDB` or `pg_amcheck` regularly, and monitor storage errors. On corruption, identify scope, fail over to a healthy replica if it is unaffected, or restore from backup and replay logs. Investigate hardware or software root causes before resuming.

## Question 016

### Question
When would you introduce a cache in front of the database, and what problems does it bring?

### Answer
When reads are repetitive and the database is the bottleneck after query tuning. Caches add staleness, invalidation complexity, cold-start load spikes, and stampedes when popular keys expire. Use TTLs with jitter, request coalescing, and clear rules for which data may be stale.

## Question 017

### Question
How do event sourcing and a traditional state table compare as a source of truth?

### Answer
Event sourcing stores immutable events and derives state by replaying them, giving full history and audit, and enabling new projections. It complicates schema evolution, querying, and deleting personal data. A state table with an audit log is simpler when history is a secondary need.

## Question 018

### Question
How do you evolve a schema shared by multiple teams?

### Answer
Treat the schema as a contract. Prefer additive changes, deprecate before removing, and communicate timelines. Better still, give each service its own data and expose it through APIs or published events so internal schemas can change independently.

## Question 019

### Question
How do you think about consistency between a database and a search index?

### Answer
The search index is a derived, eventually consistent view. Feed it from CDC or an outbox, make indexing idempotent and versioned so out-of-order updates do not regress documents, and provide a full rebuild path. Show users data from the database when they need the latest state.

## Question 020

### Question
What metrics would you put on a database dashboard?

### Answer
Throughput and latency percentiles per query class, CPU, memory, I/O latency, buffer cache hit ratio, connections and pool waits, lock waits and deadlocks, replication lag, storage growth, and long-running transactions. Alert on symptoms that affect users and on leading indicators like replication lag.

## Question 021

### Question
How do you test database disaster recovery?

### Answer
Schedule regular restore drills from backups into isolated environments, measuring time to restore and verifying data integrity. Practice region failover and documented runbooks. Untested recovery plans usually fail because of missing permissions, credentials, or undocumented steps.

## Question 022

### Question
What are the trade-offs of using an ORM in a large system?

### Answer
ORMs speed up development and reduce boilerplate, but they can hide expensive queries, N+1 patterns, and implicit transactions. Keep the generated SQL visible, use raw SQL for complex or performance-critical queries, and review query logs. The database remains the system you must understand.

## Question 023

### Question
How would you design storage for time-series metrics at high ingest rates?

### Answer
Use append-optimized storage partitioned by time, columnar compression, and retention policies that drop whole partitions. Precompute downsampled rollups for long ranges. Specialized databases such as TimescaleDB, InfluxDB, or ClickHouse are worth it when ingest exceeds what a general OLTP database handles cheaply.

## Question 024

### Question
How do you reduce lock contention in a high-throughput OLTP system?

### Answer
Keep transactions short and avoid user think time inside them, access rows in consistent order, index foreign keys and filter columns, use optimistic concurrency for low-conflict updates, and redesign hot spots such as global counters or sequential key insert points.

## Question 025

### Question
How would you lead the decision to move from a single database to a distributed one?

### Answer
Quantify the limits first: vertical scaling headroom, read replicas, partitioning, caching, and query tuning. If a distributed database is still needed, compare candidates on consistency, latency, operational maturity, and migration cost with a proof of concept on real workloads. Present the decision with trade-offs and a reversible migration plan.
