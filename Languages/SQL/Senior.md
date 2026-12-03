# SQL Senior Interview Questions

Question-answer interview preparation file for SQL at Senior level.

## Question 001

### Question
How would you design a database schema for a high-growth product?

### Answer
Start from concrete workflows and invariants. For checkout, define the identity of an order, its lines, and the stock reservation that must commit with it. Estimate peak writes, data growth, and common access paths, then test a constrained relational model against those estimates. Keep a measurable threshold for introducing partitions or separate read models. Choose keys that will not need to change, such as surrogate IDs plus unique business keys, and include a tenant or partition key early if the product is multi-tenant, since retrofitting it later touches every table and query. Avoid premature sharding or exotic stores: a well-indexed relational database on modern hardware handles far more load than most products reach. Design migrations and observability from day one, because growth turns every schema change into a large-table problem.

## Question 002

### Question
How do you choose between normalized and denormalized design?

### Answer
Keep each authoritative fact in one place when multiple writers must update it consistently. If a measured query repeatedly groups millions of lines by store and day, a derived daily summary may earn its write cost. Specify who maintains it, how stale it may be, and how to rebuild it from the lines. A practical default is a normalized write model with targeted denormalized read structures, rather than denormalizing the core tables themselves. Historical facts, such as prices on order lines, are not denormalization at all and should be stored at transaction time. Evaluate each denormalization by its read benefit, write and storage cost, consistency risk, and operational burden, and revisit it when access patterns change.

## Question 003

### Question
Which records should form a transactional aggregate?

### Answer
Group records around a rule that must hold at commit. An order and its lines may need one atomic transition to submitted, while a customer's other orders rarely do. Use foreign keys for relationships and choose the transaction boundary separately, accounting for contention on shared records. This mirrors aggregates in domain-driven design: the aggregate root, such as the order, protects invariants over its children, and writes lock or version the root to serialize changes. Aggregates should be as small as the invariants allow, because large ones increase contention and transaction duration. Rules spanning aggregates, like "a customer's total open orders must not exceed a credit limit", either require a shared lock point or eventual consistency with compensation.

## Question 004

### Question
How do you design for long-term schema evolution?

### Answer
Version schema changes and consider the old and new application versions that will coexist during rollout. Add a new representation, keep it current while migrating data, and track which clients still use the old shape. Remove it only after the rollback window and dependency checks allow that step. Long-term evolvability also depends on decisions made early: clear naming conventions, stable surrogate keys, avoiding overloaded columns whose meaning changes by context, and keeping business logic out of hard-to-change places like complex triggers. Expose stable contracts — views, APIs, or events — to external consumers instead of raw tables, so internal structures can change. Tools that detect drift and test migrations against production-like data keep evolution safe.

## Question 005

### Question
How can services share a database server without coupling releases through tables?

### Answer
Assign a write owner to each table or schema and grant other services access through a versioned API, event, or supported read view. Track direct dependencies before changing schema. A checkout release should still work when the reporting service deploys a day later. Separate schemas and database users per service make ownership enforceable rather than conventional, and database permissions prevent other services from writing to tables they do not own. Shared servers remain coupled at the resource level: one service's heavy query can slow others, so monitor per-service load and consider resource governance. Direct cross-service joins are the most common source of hidden coupling and should be replaced with published contracts.

## Question 006

### Question
How do you design ownership of data across services?

### Answer
Assign ownership per business fact. Billing owns invoice status, for example, while support can consume a read-only projection identified by invoice ID. Document how consumers learn about corrections, deletions, and schema changes, and use grants to prevent accidental cross-service writes. The owner is responsible for the fact's validity, its history, and its lifecycle, including retention and erasure. Consumers keep copies only of what they need and accept that those copies are eventually consistent, with the owner's identifier as the join key. Ambiguous ownership — two services both updating customer addresses, for instance — leads to conflicting values and race conditions, so resolving ownership is often an organizational decision as much as a technical one.

## Question 007

### Question
How do you handle reporting without damaging OLTP performance?

### Answer
Agree on report freshness, then choose the lightest isolation that meets it. A bounded indexed query may fit on the primary. Long scans may need a replica or warehouse fed by change capture. Load-test reporting alongside checkout and monitor both checkout latency and replication delay. Additional tools include row versioning so reports do not block writers, resource governance such as SQL Server Resource Governor or query timeouts for reporting users, pre-aggregated summary tables, and scheduling heavy jobs outside peak hours. Ad hoc access by analysts to the production primary is a frequent cause of incidents and should be redirected to replicas or warehouses with suitable data models and permissions.

## Question 008

### Question
How do you design read models for complex queries?

### Answer
Start with a specific screen or API, its sort order, filters, and freshness target. A customer-order timeline might use one row per order and an index on customer, time, and ID. Checkpoint projection updates, handle replays, and compare the result with a recomputation from authoritative tables. Projections should be idempotent, so replaying events or change records after a crash does not double-count, and ordered per entity where updates depend on sequence. Version the projection schema so it can be rebuilt in parallel and swapped atomically when requirements change. Monitor lag between the source commit and projection update, and expose staleness to consumers where it matters, for example by including an "as of" timestamp in API responses.

## Question 009

### Question
How do you design an audit system at scale?

### Answer
Record the action, target, actor, time, and correlation ID at the same commit boundary as the business change when completeness is required. Export to restricted append-only storage, partition by retention period, and reconcile source events with exported counts. Test that operators can trace a specific change without broad access to sensitive payloads. At scale, audit volume often exceeds business data volume, so storage costs, query patterns for investigations, and retention-based deletion must be designed explicitly. Tamper evidence can be added with hash chains or write-once storage. Separate administrative access to audit data from access to production systems, so people being audited cannot alter their own trail, and audit access to the audit logs themselves.

## Question 010

### Question
How do you design soft delete and retention policies?

### Answer
Define what a soft-deleted record means for reads, children, uniqueness, restoration, and new writes. Store deletion time and apply a clear purge clock with support for holds. Test the case where a username is reassigned before someone tries to restore its former account. Policies must decide whether children are deleted, hidden, or remain visible, whether unique values are released, and who may restore records and for how long. Enforcement should be centralized — partial indexes, views, row-level security, or ORM filters — rather than relying on each query. Purge jobs must run reliably, be monitored, and handle legal holds that suspend deletion for specific records during litigation or investigations.

## Question 011

### Question
How do you design multi-tenant isolation?

### Answer
Identify the required isolation of data access, compute, backups, and recovery. In shared tables, include the tenant in keys, joins, and authorization checks, with row-level policies where suitable. Test cross-tenant references and pooled connections. Dedicated databases may be justified by independent restore or workload requirements. Isolation failures are among the most severe incidents in SaaS products, so defense in depth matters: tenant context set once per request and verified, row-level security as a backstop, composite foreign keys including tenant ID, and automated tests that attempt cross-tenant access. Noisy neighbors also need controls, such as per-tenant rate limits and query budgets, and the ability to move a large tenant to dedicated resources.

## Question 012

### Question
How do you handle tenant-specific custom fields?

### Answer
Use typed columns for shared, frequently filtered attributes. Sparse tenant-defined metadata can live in validated JSON or a typed attribute table, depending on query and indexing needs. Keep field definitions per tenant, validate on write, and promote popular fields to indexed columns through a compatible migration. The classic entity-attribute-value (EAV) model is flexible but makes queries complex, loses type safety, and performs poorly for filtering across many attributes. JSON columns with GIN indexes in PostgreSQL, or computed columns over JSON in SQL Server, offer a practical middle ground. Limit the number and size of custom fields per tenant, and consider how they appear in exports, search, reporting, and data deletion.

## Question 013

### Question
How would you migrate a table too large to rewrite during a deployment?

### Answer
Measure the engine's lock and rewrite behavior on a representative copy. Add an initially compatible structure, migrate stable key ranges in small commits, and track backlog, log growth, and replica lag. Keep concurrent writes synchronized and define the evidence required before switching reads. Common approaches include a shadow table populated by backfill plus dual writes or triggers, followed by an atomic rename, which is how tools such as `gh-ost` and `pg_repack` work, or adding new columns and backfilling in place. Plan for the migration to run for hours or days, with pause and resume capability, throttling based on production load, and monitoring visible to the on-call team.

## Question 014

### Question
How do you deploy schema changes without downtime?

### Answer
Use a release sequence in which both versions can operate on the expanded schema. Deploy compatible writers, verify backfill and read parity, and then switch readers. Set a short lock-wait budget for DDL and reschedule it if an old transaction would block production traffic. Even "instant" DDL, like adding a nullable column, needs a brief exclusive lock, and if it waits behind a long query, every subsequent query queues behind it, turning a millisecond change into an outage. Separate destructive steps, such as dropping columns, into later releases after verifying nothing uses them. Automate these patterns in migration tooling and code review checklists, so every engineer follows them by default.

## Question 015

### Question
How do you backfill data safely in production?

### Answer
Work in stable key ranges with durable progress markers. Make each batch safe to repeat and avoid overwriting newer writes, for example by populating only rows still awaiting conversion. Throttle using observed latency, log growth, and lag. Reconcile again after reaching the final range. Batches iterating over the primary key avoid expensive offset scans and allow resuming after failure. Each batch should commit separately to keep locks short, and batch size should be tuned so individual transactions finish within tens or hundreds of milliseconds. Run backfills as controlled jobs with kill switches rather than ad hoc scripts in a terminal, and coordinate with other maintenance such as backups and index rebuilds.

## Question 016

### Question
How do you verify data migration correctness?

### Answer
Compare both representations at the same logical cutoff so concurrent writes do not create false discrepancies. Check missing and duplicate keys, transformed field values, and business totals by partition. Equal overall counts can hide one missing row and one extra row. Reconcile changes after the cutoff before switching. Techniques include anti-joins in both directions to find missing keys, checksums or hashes over row contents per key range to locate differences efficiently, and sampling for detailed field comparisons when full comparison is too expensive. Shadow reads, where the application reads from both structures and logs discrepancies without affecting users, validate behavior under real traffic before switching completely.

## Question 017

### Question
How do you plan recovery if a schema migration goes wrong?

### Answer
Identify the last point when the old application can safely write, where authoritative values will live, and how new writes can be reconciled. A read switch can often be reversed while both shapes remain current. For a destructive conversion, rehearse a forward repair or restore-and-reconcile path before rollout. Take a backup or snapshot immediately before irreversible steps, and know how long a restore would take for that table. Define decision criteria in advance — error rates, data mismatches, latency — and who can call a rollback, so the team does not improvise under pressure. Feature flags controlling read and write paths make reversal a configuration change instead of a redeployment.

## Question 018

### Question
How do you handle incompatible schema changes?

### Answer
Version the incompatible contract and provide an overlap period. To split one address field into several, add the new fields, define conversion and round-trip limitations, and migrate producers and consumers independently. Retire the old contract after its usage reaches zero and rollback is safe. Measuring usage is essential: database statistics on column access are limited, so instrument application queries, review code dependencies, and check external consumers such as reports, ETL jobs, and partners. Some conversions are lossy — parsing free-text addresses into structured fields will fail for some rows — so decide how to handle exceptions, for example by keeping the original text, before starting the migration.

## Question 019

### Question
How do you design cross-service consistency?

### Answer
State which conditions must hold immediately and which may converge. Keep a hard invariant with one transactional owner where feasible. Across services, use durable events, idempotent handlers, and explicit intermediate states such as payment pending. Monitor stuck workflows and provide a recovery or compensation path. Saga patterns coordinate multi-step processes either through orchestration, with a central coordinator tracking state, or choreography, where services react to each other's events. Orchestration is easier to monitor and reason about for complex workflows. Every step needs timeouts and defined behavior on failure, and users should see accurate intermediate states rather than optimistic confirmations that may later be reversed.

## Question 020

### Question
When can a workflow use local transactions instead of a distributed transaction?

### Answer
An order service can commit a pending order and an outbox event locally. A stock service reserves inventory idempotently and reports success or failure, allowing the order to confirm or cancel. This works only if pending states and compensation meet the business requirements. Distributed transactions using two-phase commit across services and databases are rarely used in modern systems because they couple availability — any participant can block the others — require coordinator recovery, and are poorly supported by many brokers and cloud databases. Local transactions with reliable messaging scale better and fail more gracefully, at the cost of temporary inconsistency that the business process must tolerate.

## Question 021

### Question
How do you operate a transactional outbox reliably?

### Answer
Commit each event with the originating change, including a stable ID and any required per-entity sequence. A relay claims pending rows, publishes, and marks success only after acknowledgment. Handle a crash in between through consumer deduplication, and monitor the age of the oldest unpublished event. Multiple relay instances need coordination, for example claiming rows with `FOR UPDATE SKIP LOCKED`, while preserving per-entity ordering where required. Clean up published rows regularly so the table stays small and its indexes efficient. Alternatively, CDC tools can read the outbox from the transaction log, reducing polling load. Poison events that repeatedly fail publication need alerting and a manual resolution path.

## Question 022

### Question
How do you design idempotency at the database level?

### Answer
Give a logical request a stable, scoped idempotency key and enforce it with a unique constraint. Commit the key, request fingerprint, result, and business effect together. Concurrent duplicates either wait for the outcome or follow a defined retry path. Reject a reused key with a different payload. Define the key's scope, such as per customer or per API client, and its retention period, after which a repeated key may be treated as new. Store the response status and body so retries return exactly the original outcome, including errors that should not be retried. This pattern protects against client retries after timeouts, double-clicks, and at-least-once message delivery.

## Question 023

### Question
How do you handle duplicate message processing?

### Answer
Insert the consumer and message ID into an inbox with a unique key in the same transaction as the business effect. Acknowledge only after commit. If the effect is external, record a durable outgoing action and pass an idempotency key to the external provider so a crash cannot silently duplicate it. Duplicates are a normal consequence of at-least-once delivery, consumer restarts, rebalancing, and producer retries. Where possible, design handlers to be naturally idempotent, such as setting a state rather than incrementing a counter, or using versioned upserts that ignore older updates. Monitor duplicate rates, since a sudden increase can signal consumer crashes or misconfigured acknowledgment timeouts.

## Question 024

### Question
How do you design event versioning with relational storage?

### Answer
Persist an immutable event type, schema version, stream ID, and sequence alongside the payload. Prefer compatible additions with defined defaults. For a breaking change, retain a reader or converter for old versions. Test replay of mixed-version history and older consumers during rollout. Upcasting converts old event versions to the current shape when read, keeping business logic simple. Never modify stored events in place, except for legally required erasure, which can be handled by encrypting personal data with per-subject keys and deleting the keys ("crypto-shredding"). A schema registry or contract tests help coordinate versions between producers and consumers across teams.

## Question 025

### Question
How do you model temporal business data?

### Answer
Separate business validity from recording history. A price may be effective July 1 but first entered July 3. Use effective intervals for “which price applied?” and record a second time dimension if users also ask “what did we believe on July 2?” Enforce the allowed overlap policy per item. Having both axes — valid time and transaction time — is called bitemporal modeling, which is important in insurance, finance, and regulatory reporting where corrections must not erase what was previously reported. Use half-open intervals `[valid_from, valid_to)` consistently. PostgreSQL exclusion constraints with range types can enforce non-overlapping periods, while other engines need triggers or careful application logic.

## Question 026

### Question
How do you design point-in-time queries?

### Answer
Define the time axis first. For business-effective prices stored as half-open intervals, use the same instant for both bounds.

```sql
SELECT amount
FROM product_prices
WHERE product_id = :id AND valid_from <= :as_of
  AND (valid_to > :as_of OR valid_to IS NULL);
```

At the instant a new price starts, the previous interval has already ended. Enforce non-overlapping intervals per product if at most one price may apply. To ask what the database had recorded at that time, query system history instead. An index on `(product_id, valid_from)` supports this lookup; for joins against many facts, lateral joins or window functions can be faster than correlated subqueries. Some designs use a far-future sentinel instead of null to simplify predicates.

## Question 027

### Question
How do you handle slowly changing dimensions?

### Answer
Choose a history policy per attribute. Type 1 overwrites a corrected spelling. Type 2 adds a version with a new surrogate key and validity interval for a changed region. Resolve each fact to the dimension version effective at its event time, including late-arriving facts and corrections. Type 2 dimensions usually carry a current-row flag and validity dates, and loading them requires detecting changes, closing the previous version, and inserting the new one atomically. Mixed policies within one dimension are common. Late-arriving dimension data may require inferred placeholder members. Excessive Type 2 tracking of rapidly changing attributes can explode dimension size, which mini-dimensions address.

## Question 028

### Question
How do you design for analytical workloads?

### Answer
Define the reporting grain and aggregation rules first. A sales-line fact table can join to product and date dimensions and support partition pruning by date. Test representative scans, joins, and simultaneous dashboards, then decide whether columnar storage or pre-aggregates are needed. Columnstore indexes in SQL Server, columnar engines like ClickHouse or DuckDB, and cloud warehouses provide compression and vectorized execution that speed scans by orders of magnitude. Define semantic consistency: metrics like "revenue" should be computed in one place, through views or a semantic layer, so dashboards agree. Plan for late-arriving and corrected data, which affect previously reported figures.

## Question 029

### Question
How do you separate OLTP and OLAP concerns?

### Answer
Keep order-entry transactions and constraints in the operational store. Move committed changes into an analytical model through a checkpointed feed and reconcile totals at a shared cutoff. Give reporting a separate resource budget and publish its data freshness so yesterday's figures are interpreted correctly. Separation allows each side to be optimized independently: OLTP with normalized schemas, row storage, and short transactions; OLAP with denormalized models, columnar storage, and heavy scans. Hybrid approaches (HTAP) such as columnstore indexes on operational tables or engines like SingleStore exist, but they still require careful resource isolation. Analytical schemas should not depend on operational schema details, which change frequently.

## Question 030

### Question
How do you decide when to introduce a data warehouse?

### Answer
Look for recurring scans that undermine operational latency, reporting across multiple sources, or a need for long-term history independent of application schemas. Estimate the cost and freshness of a warehouse feed against an indexed read model or replica. Pilot one representative report and reconcile its numbers. A warehouse introduces new responsibilities: ingestion pipelines, data modeling, data quality checks, access control for sensitive data, and an owner for the analytical platform. Modern cloud warehouses reduce infrastructure work but can create significant usage costs. Start with the highest-value questions the business cannot answer today, rather than copying every table into the warehouse.

## Question 031

### Question
How do you choose indexes for an unknown workload?

### Answer
Start with keys and constraints plus indexes justified by known workflows, such as a customer-order lookup. Capture query fingerprints, volume, plans, and write rate as usage grows. Add candidates for observed expensive access paths and test them on representative data before broad rollout. Index foreign keys used in joins and deletes, and columns used for frequent filtering and sorting in main screens. Avoid speculative indexes on every column, which slow writes for no proven benefit. Tools such as `pg_stat_statements`, Query Store, missing index DMVs, and automatic tuning recommendations suggest candidates, but their suggestions must be consolidated and validated rather than applied blindly.

## Question 032

### Question
How do you review indexing strategy in a mature system?

### Answer
Inventory index definitions, constraint dependencies, usage over a complete business cycle, space, and write maintenance. Map high-cost queries to their actual access paths. Test proposed changes against peak reads, writes, and rare critical jobs. Review before-and-after plans and retain a way to restore a removed index. Mature systems typically accumulate duplicate, overlapping, and unused indexes created by different developers over years. Disable or make indexes invisible before dropping where supported (`ALTER INDEX ... DISABLE`, MySQL invisible indexes), so they can be re-enabled quickly. Usage statistics reset on restart in some engines, so collect them over long periods before concluding an index is unused.

## Question 033

### Question
How do you decide whether two indexes are genuinely redundant?

### Answer
Compare key order, sort direction, uniqueness, predicate, included columns, and constraints. An index on `(a, b)` may serve lookups on `a`, but a narrow `a` index may still be cheaper to scan. Check representative plans and workload history, including jobs that run only monthly. A unique index cannot be dropped in favor of a wider non-unique one without losing the constraint, and an index backing a foreign key or primary key may be required by the engine. Indexes with different included columns may each cover different queries. After consolidation, monitor for plan changes and regressions, since the optimizer's choices may shift in unexpected ways.

## Question 034

### Question
How do you balance read performance and write throughput?

### Answer
Price each candidate index or summary in reads saved per second and writes, log bytes, and cache space added. A covering index may dramatically help a dashboard but slow an ingestion path. Benchmark mixed peak traffic and compare both read latency and sustained write throughput against their targets. Alternatives that move read work away from the write path include replicas with additional indexes not present on the primary (possible with logical replication), asynchronously maintained read models, caching, and batching writes. Write amplification also affects replicas and backups. The right balance depends on business priorities, which should be made explicit rather than decided implicitly by whoever adds the last index.

## Question 035

### Question
How do you design pagination for massive tables?

### Answer
Use keyset pagination for sequential navigation. For an order feed sorted newest first, the cursor must include both the timestamp and a unique tie-breaker. This example uses PostgreSQL's row-limit syntax and client-bound values.

```sql
SELECT id, created_at
FROM orders
WHERE customer_id = :customer_id
  AND (created_at < :last_time
       OR (created_at = :last_time AND id < :last_id))
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

Assume non-null ordering columns and an index on `(customer_id, created_at, id)`. If two orders share a timestamp, the ID comparison keeps the second one reachable. Bind the cursor to its original filters and enforce access on each request. An export that must reflect one instant also needs a snapshot or equivalent consistency mechanism. Encode cursors opaquely, for example as signed tokens, so clients cannot tamper with them.

## Question 036

### Question
How do you select a SQL search strategy?

### Answer
First distinguish exact match, prefix, substring, and language-aware text search. Select indexes that support the required semantics and test relevance and latency with representative queries. Include tenant permissions in retrieval and define how quickly edits and deletions must appear. Exact and prefix matches work with B-tree indexes and suitable collations; substring search benefits from trigram indexes; language-aware search uses full-text features with stemming and ranking. Fuzzy matching for names may need similarity functions or phonetic algorithms. Combining search with complex filters and sorting is where database search often becomes difficult, so test realistic combined queries rather than single features in isolation.

## Question 037

### Question
When is a dedicated search engine worth operating?

### Answer
Use a relevance test set to show where database search falls short on features such as typo tolerance, language analysis, or facets, or on independent scaling. Budget for indexing lag, reindexing, access filtering, and deletion propagation. Keep authoritative writes in the owning database and make the index rebuildable. A search engine such as Elasticsearch or OpenSearch is another distributed system with its own cluster management, upgrades, capacity planning, and security. Synchronization is commonly done through CDC or outbox events, and must handle out-of-order updates, for example using version numbers. Document-level security for multi-tenant data must be enforced in every search query to prevent leaks.

## Question 038

### Question
How do you diagnose unpredictable query performance?

### Answer
Group slow and fast executions by query fingerprint, parameters, tenant, time, and plan. For the same plan, inspect actual rows, blocking, cache state, spills, and concurrent load. A plan change at steady input suggests a different investigation from unchanged SQL waiting behind a long transaction. Common causes include parameter sensitivity, cold caches after restarts or failovers, memory grant waits, checkpoint or vacuum activity, noisy neighbors on shared storage, and statistics updates that trigger recompilation. Collecting execution-level telemetry, such as Query Store runtime stats with wait categories or `auto_explain` samples, before incidents happen makes this investigation possible instead of speculative.

## Question 039

### Question
How would you handle parameter-sensitive plans in SQL Server production workloads?

### Answer
Confirm that rare and common parameters need different access paths using plan history and actual reads. Check statistics and index coverage, then test eligible parameter-sensitive plan variants, separate query shapes, or targeted recompilation. Compare both tail latency and compilation CPU. [SQL Server documentation](https://learn.microsoft.com/en-us/sql/relational-databases/performance/parameter-sensitive-plan-optimization) Often a better index makes a single plan acceptable for all values, eliminating the problem at its root. Query Store hints allow applying `RECOMPILE` or `OPTIMIZE FOR` without code changes, and plan forcing can stabilize a critical query temporarily. Document any such intervention, because future data distribution changes can turn a good fix into a new problem.

## Question 040

### Question
How do you define a measurable database performance SLO?

### Answer
Specify an operation, population, load conditions, percentile or success fraction, and measurement window. For example, 99% of checkout writes should finish within 150 ms over the agreed window, including queue time in the service measurement. Track failures and classify short interactive requests separately from bulk jobs. SLOs should be derived from user-facing needs and measured from the client's perspective, because database-side timings miss pool waits and network latency. Error budgets quantify how much unreliability is acceptable, guiding when to prioritize reliability work over features. Database SLOs also inform capacity planning and the risk assessment of maintenance operations such as migrations and upgrades.

## Question 041

### Question
How do you monitor database health?

### Answer
Monitor successful application reads and writes alongside latency, errors, saturation, lock waits, lag, and free capacity. A server answering pings can still be unable to commit. Use a representative probe and page on symptoms that threaten the service objective, with diagnostics available for the on-call engineer. Leading indicators deserve attention too: disk space runway, log growth, transaction ID age in PostgreSQL, oldest open transaction, backup freshness, replication slot retention, and certificate expiry. Alerts should be actionable and linked to runbooks, while detailed metrics remain available on dashboards for investigation, avoiding alert fatigue from paging on every resource fluctuation.

## Question 042

### Question
How do you plan database capacity?

### Answer
Project growth in rows, index size, log volume, and peak concurrency from actual demand. Stress-test the expected workload mix with a replica unavailable or maintenance in progress. Estimate when each resource reaches its limit, including the lead time to resize or change data placement. Consider non-obvious limits: connection counts, IOPS quotas in cloud storage, network bandwidth for replication and backups, maximum database sizes of managed tiers, and restore duration growing with data size. Capacity reviews should be scheduled regularly and tied to business forecasts, such as seasonal peaks or launches in new markets. Vertical scaling has a ceiling, so know which architectural change comes next.

## Question 043

### Question
How do you design archiving for large operational tables?

### Answer
Choose the archive boundary from business access and retention needs. For time partitions that align with that boundary, detach or move eligible partitions where the engine supports it. Otherwise copy and purge verified key ranges. Reconcile counts and totals, test retrieval, and handle later corrections and dependent rows. Archives can live in separate databases, cheaper storage, or open formats such as Parquet in object storage, queryable through external tables. The application may need a unified view that transparently includes archived data for rare historical queries. Archiving reduces backup size, index maintenance, and restore time for the operational database, which directly improves recovery objectives.

## Question 044

### Question
How do you handle hot rows and hot partitions?

### Answer
First locate the exact key, page, or partition causing waits. Stripe a high-volume approximate counter if reads can sum buckets, or distribute time-series writes across buckets. For a strict inventory limit, preserve one authoritative reservation rule and test it under concurrency before distributing writes. Other techniques include batching increments in memory or queues and applying them periodically, using append-only event rows instead of updating a single summary row, and reducing transaction duration on the hot row. In SQL Server, last-page insert contention on sequential keys can be mitigated with `OPTIMIZE_FOR_SEQUENTIAL_KEY`. Understanding whether the business needs exact real-time values often unlocks simpler solutions.

## Question 045

### Question
How do you approach sharding?

### Answer
Quantify the limit a single writer cannot meet after query and schema tuning. Model shard keys against request locality, skew, growth, and cross-shard operations. Pilot routing, resharding, backup, and recovery on one subset. Include the operational cost of every additional shard. Sharding affects nearly everything: transactions, unique constraints, migrations that must run on every shard, monitoring, backups with consistent points across shards, and development and test environments. Alternatives include functional partitioning — moving specific domains to separate databases — and distributed SQL databases that handle sharding internally. Because sharding is hard to undo, it should be justified by data, not anticipated scale.

## Question 046

### Question
How do you choose a shard key?

### Answer
A good key spreads both data and traffic while keeping frequent transactions local. Tenant ID can colocate orders and lines, but one dominant tenant may still overwhelm a shard. Simulate the largest tenants and future splits, and quantify fan-out for common queries missing the key. The shard key should be present in nearly every query and immutable, because changing it means moving data between shards. Monotonically increasing keys like timestamps send all new writes to one shard when range-partitioned. Hashing provides even distribution but loses range locality, while composite strategies — hash of tenant plus time-based subpartitions — can balance both concerns.

## Question 047

### Question
How can a shard be split while writes continue?

### Answer
Copy a consistent key range, replay changes from the copy's starting position, and reconcile while the original shard owns writes. At cutover fence old writers, drain or replay the final changes, and publish the new routing version. Handle stale routes explicitly and define rollback ownership. Clients or routers caching old routing information may still send writes to the old shard, which must reject them with a redirect error rather than accept them silently. The brief write pause at cutover should be measured and kept within SLOs. Systems like Vitess and Citus automate this process, but understanding the mechanics helps diagnose problems when automation fails.

## Question 048

### Question
How do you handle global uniqueness in sharded databases?

### Answer
Generated UUIDs can give extremely low collision probability for technical IDs, or disjoint ranges can provide coordinated guarantees. Business uniqueness is separate. To enforce a globally unique username, route claims on its normalized value to a single authoritative uniqueness check and define recovery for abandoned claims. Snowflake-style IDs combine a timestamp, node ID, and sequence for compact, ordered, globally unique identifiers without coordination per insert. For business keys like usernames or emails, a dedicated uniqueness table sharded by the key itself works, but creating a user then involves two shards, requiring a reservation-then-confirm workflow with cleanup of claims that never complete.

## Question 049

### Question
How do you handle cross-shard queries?

### Answer
Route by shard key where possible. For an occasional global top-N, fetch ordered candidates per shard and merge with a deterministic tie-breaker, accounting for unavailable shards. For repeated reports or joins, a consolidated read model often has more predictable latency. Define snapshot and freshness expectations. Scatter-gather queries have latency determined by the slowest shard and load proportional to the number of shards, so they become more expensive as the system grows. Aggregations like averages must be computed from partial sums and counts, not by averaging averages. Pagination across shards is particularly tricky and usually requires keyset cursors per shard or a central index.

## Question 050

### Question
How do you design high availability for relational databases?

### Answer
Choose the tolerated failure domains, data loss, and downtime, then place replicas and quorum or fencing mechanisms accordingly. Define when commits are acknowledged, how the old writer is excluded, and how clients discover the new one. Exercise network partition and failover under write load and check acknowledged transactions. Typical designs place synchronous replicas across availability zones within a region and asynchronous replicas in another region for disaster recovery. Quorum-based systems need an odd number of voters to avoid split-brain. Managed services simplify operations but have their own failover behaviors and durations, which should be tested, not assumed from documentation.

## Question 051

### Question
How do you design disaster recovery tests?

### Answer
Rehearse a realistic failure, such as loss of the primary region or a logical deletion replicated to every standby. Recover in isolation using only the documented credentials, keys, and backups. Compare the recovered commit point and time to usable service with the agreed objectives, then retest any missed step. Tests should be scheduled regularly — quarterly is common — and vary scenarios: ransomware encrypting primary storage, accidental table drop, corrupted backups, and loss of the team member who usually performs recovery. Involve application teams to validate the restored service end to end. Record findings as action items with owners, and update runbooks so the next test and any real incident benefit.

## Question 052

### Question
How do recovery objectives determine a backup strategy?

### Answer
Work backward from the oldest point users may need, tolerable data loss, and time to restore. Combine suitable full or base backups with incrementals or continuous logs, keep copies in an independent failure and access domain, and retain the keys and metadata needed to restore them. Measure restore duration at current size. A short RPO requires continuous log archiving or replication; a short RTO with large databases requires snapshots, standby instances, or restore-in-place capabilities rather than full restores from object storage. Long retention needs for compliance may use a separate, cheaper tier. Immutable or air-gapped copies protect against attackers who gain administrative access and try to delete backups first.

## Question 053

### Question
How do you prove a backup is restorable?

### Answer
Restore a selected backup and its required logs into a clean environment with the recovery identity. Run consistency checks, start the application, and verify known records and business totals at the target time. Record elapsed recovery time and the newest recovered change. Repeat with older backups to exercise key retention. Automating regular restore tests, for example a nightly job restoring the latest backup and running `DBCC CHECKDB` or `pg_amcheck` plus sanity queries, turns backup verification from an occasional exercise into a continuous control. Backups that are never restored are assumptions, and common failures include missing log segments, expired encryption keys, incompatible versions, and insufficient restore permissions.

## Question 054

### Question
How should an application handle database failover?

### Answer
Use a supported writer endpoint or discovery mechanism and reconnect stale pooled sessions with bounded backoff. A disconnect during commit leaves the outcome ambiguous. Query the operation's durable ID or retry idempotently before telling a customer whether to place the order again. Drivers and frameworks offer connection resiliency features, such as EF Core execution strategies or retry policies with Polly, but blind retries of non-idempotent writes risk duplicates. DNS-based endpoints require respecting short TTLs and avoiding long-lived caches. Failover tests should measure the application's recovery time, not only the database's, since pool behavior and retry policies often dominate the total disruption.

## Question 055

### Question
How do you design read replica routing?

### Answer
Classify reads by tolerance for staleness. Route browsing or analytics to healthy replicas and immediate order confirmation to the writer or a sufficiently caught-up replica. Include lag and capacity in routing decisions and bound fallback traffic so replica loss cannot overload the primary. Routing can be implemented in the application through separate connection strings or read-only intent, in drivers, or in proxies such as ProxySQL, PgBouncer with routing layers, or cloud reader endpoints. Mark transactions as read-only explicitly so accidental writes fail fast against replicas. Routing logic should be observable, showing which percentage of reads goes where and how often fallbacks occur.

## Question 056

### Question
How do you handle replica lag?

### Answer
Measure replay position and elapsed delay, then distinguish a transport backlog from replay slowed by I/O, long reads, or a write burst. Temporarily remove an over-lagged replica from freshness-sensitive routes. Track whether it is catching up and reserve capacity for recovery as well as normal reads. Common causes include large transactions such as bulk updates or index builds that replicas must replay, single-threaded replay in some engines, undersized replica hardware, network limits between regions, and replay conflicts with long queries on the replica. Breaking large operations into batches and sizing replicas like the primary help. Alerts should consider both absolute lag and its trend.

## Question 057

### Question
How do you design consistency-sensitive reads?

### Answer
Define the exact guarantee. After checkout, carry the commit position and read from a replica only after it has replayed that position, with a bounded wait or writer fallback. For a decision such as spending a balance, enforce the check with the authoritative write in one transaction. Guarantees to choose from include read-your-writes, monotonic reads (never seeing older data after newer data), and strong consistency for decisions. Session tokens carrying the last commit position, such as PostgreSQL LSNs or MySQL GTIDs, enable read-your-writes across replicas. Caches introduce another staleness layer, so invalidation or versioning must be part of the same design.

## Question 058

### Question
How would you review database security for a new service?

### Answer
Trace sensitive fields from ingestion to storage, logs, exports, and backups. Inspect actual service roles, tenant boundaries, parameter binding, and encryption/key access along that path. Test authorized and denied operations with the runtime identity and assign owners to confirmed gaps. Also check network exposure (private endpoints, firewall rules), TLS configuration with certificate validation, secret management, auditing of privileged operations, and whether development and test environments contain production data. Threat modeling the data flows helps prioritize: SQL injection, credential leakage, excessive privileges, and insecure backups are common real-world causes of breaches, more often than exotic attacks.

## Question 059

### Question
How do you design a least-privilege access model?

### Answer
List the operations each service, operator, and migration tool needs and map them to distinct roles. For example, the checkout runtime may insert orders without being able to alter tables. Test effective grants including inherited roles, review unused access, and record time-limited exceptions. Human access deserves particular attention: engineers usually need read access to non-sensitive data for debugging, while write access to production should go through audited, time-limited elevation. Break-glass accounts for emergencies must be monitored. Infrastructure-as-code for permissions makes changes reviewable and reproducible across environments. Least privilege limits the blast radius of compromised credentials and of mistakes.

## Question 060

### Question
How do you manage secrets and connection strings?

### Answer
Prefer workload identity or short-lived credentials where supported. Otherwise inject secrets from a controlled store, redact them from diagnostics, and validate TLS connections. Rotate using an overlap window that accommodates pooled connections, then verify the old credential has lost access and the new one can connect. Examples include Azure managed identities with Entra ID authentication, AWS IAM database authentication, and dynamic credentials from HashiCorp Vault. Never commit connection strings with passwords to source control; scanners should detect accidental commits. Logs, exception messages, and crash dumps frequently leak connection strings, so test redaction explicitly. Separate credentials per environment and per service.

## Question 061

### Question
How do you handle database access from microservices?

### Answer
Give each service an owned data boundary and runtime identity, even when services share infrastructure. Use APIs for commands and replicated projections for cross-service reads where appropriate. Bound connection pools in aggregate across instances so autoscaling one service cannot consume the database's entire session budget. With many service instances each holding a pool, total connections can exceed database limits quickly; connection proxies like PgBouncer or RDS Proxy multiplex them. Shared databases are sometimes pragmatic during migrations from monoliths, but direct table access by multiple services should be time-limited. Monitor per-service query load to attribute costs and incidents correctly.

## Question 062

### Question
How do you prevent ad-hoc production database changes?

### Answer
Use version-controlled migrations with a reviewed deployment identity and remove routine schema-write privileges from application and human accounts. Provide a logged, time-limited emergency path. Compare deployed definitions against migration history afterward and capture any emergency repair in the repository. Data fixes deserve the same rigor as schema changes: reviewed scripts, executed through tooling that records who ran what and when, with previews of affected rows. Drift detection in CI or scheduled jobs alerts when production diverges from the expected schema. Cultural practices matter as much as tooling: make the safe path the easy path, so engineers do not bypass it under pressure.

## Question 063

### Question
How do teams share responsibility for schema changes?

### Answer
Name an owner for each schema and publish supported tables, views, or events that other teams consume. Require dependency checks and compatibility windows for those contracts. Give cross-team changes a named rollout owner who can verify old consumers have retired. Code ownership rules in repositories can require reviews from owning teams for migrations touching their schemas. A data catalog documenting tables, owners, and consumers helps discover dependencies. Deprecation notices with timelines, communicated through agreed channels, give consumers time to adapt. Without clear ownership, schemas tend to become shared liabilities that nobody dares to change, slowing all teams.

## Question 064

### Question
How do you review SQL written by application developers?

### Answer
Start by asking what one result row represents. Check join multiplicity, null handling, parameter binding, constraints, and concurrent write behavior against that contract. Then inspect real plans, rows read, and round trips for common and extreme inputs. A fast query returning inflated totals still fails review. Other review points include deterministic ordering for pagination, time zone handling, implicit conversions, transaction scope and isolation, error handling for constraint violations, and whether the query will scale with data growth. Reviews should teach as well as gate: explaining why a `LEFT JOIN` with a `WHERE` filter becomes an inner join improves future queries more than silently fixing it.

## Question 065

### Question
How do you teach developers to read execution plans?

### Answer
Use a real query with a known result and ask the developer to predict how many rows should leave each join. Walk from scans and seeks toward the final result, comparing estimates, actual rows, loops, and reads. Change one predicate or index and have the developer verify why the cost changed. Focus on a few key concepts first: access methods, join algorithms, estimated versus actual rows, and where time or I/O is spent, rather than every operator. Tools like Plan Explorer, explain.depesz.com, or pgMustard make plans easier to read. Encourage developers to check plans routinely during development, not only when production is slow.

## Question 066

### Question
How do you decide between stored procedures and application-side SQL?

### Answer
Use a stored routine when a short set-based operation needs one permission or transaction boundary shared by several clients. Application-side SQL can be easier to version and test with one service. Compare deploy coupling, round trips, observability, and ownership using the actual operation. Stored procedures historically offered plan caching and security benefits that parameterized application queries now largely match. Procedures can reduce network chatter for multi-step data operations and allow DBAs to tune SQL without application redeployment. On the other hand, they split logic across codebases, complicate unit testing, and tie the application to one database vendor. Many teams use them selectively.

## Question 067

### Question
Which business rules belong in the database, and which belong in the application?

### Answer
Enforce facts common to every writer, such as uniqueness, references, and a positive quantity, with database constraints where possible. Keep workflow orchestration and user-facing decisions with their owning service. When a rule depends on concurrent state, give its check and write one reliable transaction boundary. Rules involving external systems, complex calculations, or frequently changing policies — discount logic, approval workflows — fit application code better, where they can be tested, versioned, and deployed easily. Duplicating important rules in both layers is acceptable: application validation for user feedback, database constraints as a safety net. The key failure to avoid is relying solely on application checks for invariants under concurrency.

## Question 068

### Question
How do you avoid trigger-based hidden behavior?

### Answer
Use a constraint for simple invariants and an explicit command path when callers must understand or control the effect. Where a trigger is necessary, document the affected objects, keep its work bounded, and test bulk writes, recursion, errors, and rollback. Observe its time as part of the invoking statement. Alternatives to triggers include explicit stored procedures, application services with outbox events, CDC for downstream propagation, and computed or generated columns for derived values. When inheriting a system with many triggers, inventory them and their side effects first, since they often explain mysterious behavior such as unexpected locks, slow bulk updates, or data appearing in other tables.

## Question 069

### Question
How would you change a heavily used legacy stored procedure?

### Answer
Map callers, result shapes, error conventions, permissions, and transaction behavior. Capture representative inputs and expected effects before refactoring. Release compatible changes or a versioned routine, compare plans and results for important callers, and preserve a route back during the overlap. Legacy procedures often have undocumented behaviors that callers depend on, such as returning multiple result sets, specific column orders, or side effects like updating timestamps. Plan cache and parameter sniffing behavior may change with the rewrite, so compare performance across parameter ranges. Monitor execution statistics after deployment and keep the previous version available for quick rollback.

## Question 070

### Question
How do you modernize a database-heavy legacy application?

### Answer
Pick one bounded workflow with measurable pain and map its callers and database side effects. Add characterization tests and telemetry, introduce a compatible interface, then migrate one caller at a time. Compare outputs and operational behavior before retiring the legacy path. Avoid moving shared writes until ownership is clear. The strangler fig pattern applies to databases too: new components gradually take over responsibilities while the legacy system continues to run. CDC or views can keep old and new schemas synchronized during the transition. Big-bang rewrites of systems with decades of embedded business logic in SQL rarely succeed on schedule, because hidden rules surface late.

## Question 071

### Question
How do you evaluate ORM usage in enterprise systems?

### Answer
Evaluate the ORM on representative workflows, including a complex read and a concurrent write. Inspect generated SQL, round trips, payload size, tracking overhead, and conflict handling. Keep it where measured cost and maintainability are acceptable and allow reviewed SQL for exceptional paths. ORMs bring productivity, type safety, migrations, and protection against SQL injection, which benefit most CRUD-heavy enterprise code. Problems typically appear in reporting, bulk operations, complex queries, and high-throughput paths. Establish team guidelines, such as when to use projections, how to load related data, and when raw SQL is preferred, rather than debating ORM usage case by case.

## Question 072

### Question
How do you prevent ORM abstraction leaks from hurting production?

### Answer
Make generated SQL and query counts visible in integration tests and traces. For a list endpoint, seed multiple related rows per parent to expose lazy-load loops or multiplied joins. Test pagination and transaction behavior against the real provider and allow a targeted SQL projection when translation is inefficient. In-memory providers hide real behavior, such as case sensitivity, transaction semantics, and translation failures, so integration tests should use the actual engine, for example with Testcontainers. Disable lazy loading by default in performance-sensitive applications. Performance budgets per endpoint — maximum queries and duration — enforced in tests catch regressions when entity models evolve.

## Question 073

### Question
How do you design transaction boundaries in domain services?

### Answer
Write down the invariant each command must preserve and put its check and mutation into one local transaction with suitable isolation. A reservation can atomically reduce available stock and record the reservation. Publish any downstream event through an outbox and avoid holding the transaction open during a remote call. A common structure is one transaction per command or use case, managed by a unit-of-work abstraction at the application service layer rather than scattered across repositories. Read-only queries generally do not need explicit transactions unless consistency across several reads matters. Domain events raised inside the transaction should be persisted with it, and handlers with external side effects run after commit.

## Question 074

### Question
How do you handle concurrency conflicts from user workflows?

### Answer
Include the version a user edited in the write condition. If it is stale, show the current values and preserve the user's proposed changes so they can reload, merge, or explicitly overwrite according to policy. Automatically replay only operations whose intent remains valid on the new state. Field-level merging can resolve conflicts when users edited different attributes, but it requires tracking which fields changed. For collaborative scenarios with frequent concurrent edits, consider finer-grained resources, locking indicators in the UI ("Anna is editing"), or specialized approaches like operational transformation. Measuring conflict frequency tells you whether a simple "reload and retry" message is acceptable.

## Question 075

### Question
How would you enforce consistency in a double-entry ledger?

### Answer
Post an immutable journal entry with all its lines in one transaction and require debits and credits to balance per currency under the ledger's rules. Enforce that cross-row rule at a controlled posting boundary. Use exact amounts, a unique posting key for retries, reversal entries for corrections, and reconciliation against external statements. Balances can be derived by summing entries or maintained in balance tables updated in the same transaction, with periodic verification that both agree. Concurrency on hot accounts needs care: serializing postings per account with row locks or sequence numbers prevents overdrafts and keeps ordering deterministic. Never update or delete posted entries; corrections are new entries with audit trails.

## Question 076

### Question
How do you prevent lost updates in web applications?

### Answer
Return a version token with the resource and send it back on update, for example through an HTTP conditional request. Match both ID and old version in the SQL update, advance the version, and check the row count. A stale submission must not silently overwrite a newer edit, even when requests reach different application instances. HTTP provides standard mechanisms: `ETag` response headers and `If-Match` request headers, with `412 Precondition Failed` responses for stale writes, and some APIs require conditional updates with `428 Precondition Required`. For simple counters or state transitions, atomic SQL updates with conditions are often better than version tokens, because they avoid conflicts entirely.

## Question 077

### Question
How do you design auditability for regulated systems?

### Answer
Work with the control owner to define which actions require evidence and who may read or retain it. Capture actor, action, object, outcome, and correlation ID, and make privileged changes auditable through a separately protected path. Rehearse reconstructing a sample incident and detect gaps or tampering without retaining unnecessary sensitive payloads. Regulations such as SOX, PCI DSS, HIPAA, or banking supervision rules define specific requirements for retention, integrity, and access reviews. Database-native auditing (SQL Server Audit, pgAudit) complements application audit logs by capturing direct database access. Clock synchronization matters for reconstructing sequences across systems. Auditors value demonstrated, tested processes over theoretical designs.

## Question 078

### Question
How do you implement data anonymization safely?

### Answer
Define the release audience and which other datasets they could reasonably link. Remove direct identifiers, then assess rare combinations and longitudinal patterns. Generalize, aggregate, or suppress risky records and test residual identification risk alongside data utility. A reversible token is pseudonymization and still requires personal-data controls. Free-text fields often contain hidden identifiers like names in comments, and timestamps or locations can reveal individuals through patterns. Differential privacy offers mathematical guarantees for aggregate statistics at the cost of added noise. Document the anonymization method and risk assessment, involve privacy experts, and re-evaluate when releasing additional data that could be combined.

## Question 079

### Question
How would you implement a GDPR erasure workflow?

### Answer
Verify the requester's identity and have the responsible team establish its scope and any retention exceptions. Track an idempotent job across primary records, exports, search, and processors. Document how backup copies age out and reapply outstanding erasures before restored data returns to service. Keep minimal evidence of completion. [European Commission guidance](https://commission.europa.eu/law/law-topic/data-protection/information-individuals_en) A data map listing every system and table containing personal data per subject is a prerequisite. The workflow must meet the regulation's response deadline, typically one month. Anonymizing rows instead of deleting them can preserve referential integrity and aggregate statistics where legally acceptable.

## Question 080

### Question
How do you handle encryption key rotation?

### Answer
Version encryption keys and record which key protects each ciphertext or data key. Start new writes under the new key while reads support both, then rewrap data keys or re-encrypt values as appropriate. Verify coverage, including replicas and recovery copies, before retiring any key needed for restore. Envelope encryption — data encrypted with data keys, which are themselves encrypted by a master key in a key management service — makes rotation of the master key cheap, since only data keys need rewrapping. Rotation schedules may be mandated by policy or triggered by suspected compromise. Test the procedure in non-production first, because a mistake can render data permanently unreadable.

## Question 081

### Question
How do you design database observability dashboards?

### Answer
Start with service outcomes by workload, such as checkout latency, timeouts, and commit rate. Link them to pool acquisition, top query fingerprints, waits, CPU, I/O, replication lag, and storage runway. Show change markers and time windows so an operator can trace a spike to a deployment or query. Structure dashboards hierarchically: an overview for on-call engineers answering "is the database healthy and is it the cause?", with drill-downs for detailed diagnosis. Consistent time ranges and correlation with application metrics are essential. Avoid dashboards with dozens of unrelated graphs that nobody understands; each panel should answer a specific question.

## Question 082

### Question
How do you investigate a production deadlock storm?

### Answer
Capture several deadlock graphs and group them by the resources, statements, and access order in each cycle. Look for a new plan or transaction path that visits shared keys in reverse order. Bound retries to contain amplification, fix the access order or lock footprint, and reproduce concurrent traffic to verify the change. Storms often begin after a deployment changing statement order, a new index altering access paths, a plan change from nested loops to scans, or a traffic spike increasing overlap. Immediate mitigations include reverting the change, reducing concurrency for the affected operation, or adding jitter to retries. Correlating the storm's onset with change markers usually shortens the investigation considerably.

## Question 083

### Question
How do you investigate sudden connection pool exhaustion?

### Answer
Separate connection acquisition time from command duration and compare active, idle, and queued borrowers by application instance. Trace the longest-held connections to blocked queries, long transactions, or unclosed readers. A sudden replica outage may also redirect traffic. Verify database headroom before changing pool size. Other triggers include slow downstream calls made while holding connections, a deployment introducing a leak, retry storms multiplying load, and autoscaling adding instances whose pools exceed database limits. Database-side views, such as sessions grouped by application name and state, complement client-side metrics. Raising limits without understanding the cause often converts a pool problem into a database overload.

## Question 084

### Question
How do you investigate database CPU saturation?

### Answer
Compare CPU per execution and execution count by query fingerprint across healthy and saturated intervals. Determine whether demand grew, a plan started reading or sorting more rows, or recompilation spiked. Validate the leading cause with actual plans and wait data, then measure CPU and request latency after mitigation. Frequent culprits are missing indexes after data growth, plan regressions, N+1 query patterns introduced by new features, excessive parallelism, implicit conversions causing scans, and spinlock or latch contention at high concurrency. Short-term mitigations include killing runaway queries, forcing a known good plan, or throttling batch jobs, while long-term fixes address the root cause.

## Question 085

### Question
How do you investigate a storage I/O bottleneck?

### Answer
Separate data reads, data writes, log flushes, and temporary spills. Correlate latency and queue depth with database waits and plans over the same interval. A scan regression, a sort spilling to disk, and a slow log device require different fixes even if the storage dashboard looks similar. Insufficient memory increases physical reads because the working set no longer fits in the buffer cache, which may be the actual root cause. Cloud volumes have IOPS and throughput limits, and burst credits can run out, causing sudden latency increases. Checkpoints, backups, and maintenance jobs compete for I/O, so scheduling them away from peak traffic matters.

## Question 086

### Question
How do you investigate lock contention?

### Answer
Build the blocking chain and identify the head transaction, its age, statements, and locked resource. Check whether an idle session, a broad update, or missing access path is extending the lock footprint. Shorten the transaction or narrow the work, then verify reduced blocked time under the same concurrency. Historical analysis requires collected data: SQL Server blocked process reports, Extended Events, or PostgreSQL `log_lock_waits`, because blocking chains disappear once resolved. Recurring patterns point to design issues such as hot rows, lock escalation, or long-running maintenance jobs. Row versioning can eliminate reader-writer blocking, but writer-writer contention needs application or schema changes.

## Question 087

### Question
How do you evaluate cloud database vendor lock-in?

### Answer
Inventory proprietary SQL, data types, identity, replication, backup formats, and operational APIs on which the service depends. Price their day-to-day value against the effort to replace them. A trial export and restore of a representative dataset reveals portability, transfer time, and operational gaps. Lock-in is a spectrum: managed PostgreSQL or MySQL services keep compatible engines with relatively low switching costs, while proprietary distributed databases like DynamoDB, Spanner, or Cosmos DB require application redesign to leave. Egress costs for large datasets can be significant. Accepting lock-in can be rational when the service saves substantial engineering effort, but it should be a conscious, documented decision.

## Question 088

### Question
How would you choose between a managed and a self-hosted database?

### Answer
Compare explicit requirements for extensions, privileged access, failover, backup, residency, and upgrade control. Price staffed on-call coverage and recovery drills alongside infrastructure. Validate the leading option with a failover and restore exercise under the team's actual access permissions. Managed services handle patching, backups, high availability, and monitoring, freeing teams to focus on schema and queries, but they restrict configuration, extensions, and superuser access, and they may have maintenance windows or failover behavior you cannot control. Self-hosting offers control and can be cheaper at large scale, but requires expertise that small teams often lack, especially during incidents at night.

## Question 089

### Question
How do you plan cost optimization for database workloads?

### Answer
Attribute spend to compute, storage, I/O, replicas, backups, and transfer, then map major costs to workloads. A single over-frequent report can be cheaper to fix than resizing the writer. Compare unit cost per operation before and after each change while keeping recovery and latency objectives in view. Common savings include right-sizing over-provisioned instances, reserved capacity or savings plans for steady workloads, archiving cold data to cheaper tiers, removing unused indexes and replicas, compressing data, and scheduling non-production environments to stop outside working hours. Query optimization often yields the largest savings, because inefficient queries drive compute and I/O requirements.

## Question 090

### Question
How do you handle database version upgrades?

### Answer
Rehearse the upgrade with production-like data, extensions, clients, and representative query plans. Check compatibility, downtime, and whether downgrade is supported after new writes. Prepare a tested fallback or reconciliation path, roll out in stages where supported, and monitor errors, plans, and replication afterward. Major version upgrades can change optimizer behavior, default settings, reserved words, and deprecated features. Techniques to minimize downtime include logical replication to a new version cluster followed by a switchover, and in SQL Server, keeping the old compatibility level initially and raising it after validating plans with Query Store. Staying on supported versions avoids rushed upgrades when support ends.

## Question 091

### Question
How do you test database changes in CI/CD?

### Answer
Create a database from scratch and upgrade another from a supported earlier schema using the actual engine and migration tool. Test old and new application versions during the overlap, constraints, and concurrent writes. For large changes, rehearse separately at representative scale to measure locks, rewrite time, and recovery. Containers make real engines cheap to run in pipelines, and tests should apply migrations exactly as production will. Linting tools such as Squawk for PostgreSQL detect dangerous operations like non-concurrent index creation or table rewrites before review. Database unit tests for procedures and constraints, plus integration tests for application queries, catch regressions early.

## Question 092

### Question
How do you design realistic test data?

### Answer
Match the properties that determine behavior, including row counts, skewed tenant sizes, correlated columns, null rates, and child fan-out. Add boundary cases such as duplicate timestamps at a page boundary. Use reproducible synthetic generators and compare distributions and query plans with permitted aggregate production measurements. Unrealistic data hides performance problems — uniform distributions produce different plans than skewed ones — and correctness bugs around nulls, Unicode, time zones, and extreme values. Seeded generators make failures reproducible. Data volume matters: a table with 1,000 rows fits in cache and makes every plan look fast, while production behavior emerges only at realistic scale.

## Question 093

### Question
How do you handle sensitive data in lower environments?

### Answer
Use synthetic records by default. When production-derived data is necessary, minimize fields, transform identifiers and indirect identifying attributes, and restrict access and retention. Keep credentials and outbound integrations separate so test actions cannot contact actual customers. Verify the transformed data before granting access. Masking must preserve referential integrity and realistic distributions so tests remain meaningful, which tools like Tonic or custom pipelines support. Lower environments typically have weaker security controls, more users, and less monitoring, making them attractive targets. Accidentally emailing real customers from a test system is a common and embarrassing incident that separate integration credentials prevent.

## Question 094

### Question
How do you communicate database risks to non-technical stakeholders?

### Answer
Describe the affected workflow, likelihood or uncertainty, impact, and recovery time in product terms. For example, a rewrite may queue checkout writes during a release. Present a measured alternative such as a staged backfill, its delivery cost, the decision deadline, and the signal for stopping rollout. Translate technical terms into business consequences: "if the primary region fails, we could lose up to 15 minutes of orders and be offline for 4 hours" is clearer than RPO and RTO acronyms. Offer options with trade-offs rather than a single recommendation, and record decisions, so accepted risks are owned explicitly rather than discovered after an incident.

## Question 095

### Question
How do you prioritize database technical debt?

### Answer
Rank debt by observed customer impact, integrity or recovery risk, growth trend, and cost of delay. A missing restore test can outrank a slow internal report. Give each candidate a measurable outcome, such as restoring within the service target, and reassess after incidents or growth. Examples of database debt include missing constraints allowing invalid data, unindexed foreign keys, outdated engine versions, manual operational procedures, schema drift, and undocumented triggers. Debt tied to growth curves, such as tables approaching size limits or restore times approaching RTO, has deadlines that should be estimated. Combining debt work with feature work in the same area reduces overhead.

## Question 096

### Question
How do you evaluate a senior backend developer's SQL knowledge?

### Answer
Use a realistic order-management exercise. Ask the developer to model a uniqueness rule, write a query that handles missing children, explain its plan, and adapt a write for concurrent retries. Evaluate the correctness of their reasoning, how they test assumptions, and the production failure modes they identify. Good candidates ask clarifying questions about grain, nulls, and concurrency before writing SQL, discuss trade-offs between approaches, and know where their knowledge ends. Avoid trivia about vendor-specific syntax, which says little about real skill. Discussing a past production incident they handled reveals practical experience with diagnosis, communication, and prevention better than puzzle questions.

## Question 097

### Question
How would you assess query-writing and data-modeling skills separately?

### Answer
Give the candidate an existing schema and ask for a correct, efficient report with ties and missing rows. Then give only the business rules and ask them to choose grain, keys, constraints, and history. Score query semantics and access paths separately from the model's ability to prevent inconsistent facts. Strong query writers may still design models that allow invalid states, while strong modelers may write inefficient queries, and roles may need different balances. Scoring rubrics defined in advance make evaluations consistent across interviewers. Including a change request — "now prices change over time" — shows how candidates evolve a design rather than only create one.

## Question 098

### Question
When would you choose another primary data store over a relational database?

### Answer
Start with the dominant operation and required guarantees. Large immutable video objects often belong in object storage while a relational database owns their metadata. For another store to own the primary data, verify its access patterns, durability, consistency, and operating cost against the actual workload. Examples include key-value stores for extremely high-throughput simple lookups, time-series databases for metrics with retention and downsampling, graph databases for deep traversals, document stores for highly variable schemas, and wide-column stores for massive write volumes across regions. Modern relational engines support JSON, full-text search, and extensions, so the bar for a separate primary store should be clear evidence.

## Question 099

### Question
What are the main architectural risks of relational databases at scale?

### Answer
Watch for a saturated writer, skewed keys, large shared failure domains, and growing restore or migration time. A design that fits peak throughput today can still fail its recovery objective after data doubles. Track headroom per bottleneck and test the next failure or maintenance scenario. Other risks include schema changes becoming increasingly disruptive, connection limits with many service instances, vacuum and maintenance falling behind in PostgreSQL, single-region dependency, and organizational coupling when many teams share one database. Each risk has mitigation paths — partitioning, archiving, read scaling, functional splits, sharding — that take months to implement, so they must be started before limits are reached.

## Question 100

### Question
How do you build a long-term database roadmap for a product?

### Answer
Tie the roadmap to measurable product needs such as order volume, retention, tenant isolation, and recovery time. For each stage specify an owner, trigger, and reversible first step. For example, prepare an archive path before retention growth pushes restore time past its target, and revisit forecasts after capacity tests. A roadmap typically covers capacity scaling, availability and disaster recovery maturity, security and compliance requirements, data platform evolution such as analytics and search, engine upgrades, and reduction of operational toil. Align it with product strategy, such as entering markets with data residency requirements. Review it regularly, because product direction and technology change faster than multi-year plans assume.
