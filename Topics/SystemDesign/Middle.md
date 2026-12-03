# System Design Middle Interview Questions

Design larger systems with clear consistency, scaling, and failure-handling decisions, and explain bottlenecks with numbers.

## Question 001

### Question
How would you design a URL shortener for 100 million new links per month?

### Answer
That is about 40 writes per second and, at a 100:1 read ratio, about 4,000 redirects per second on average. Generate 7-character Base62 codes from a distributed counter or random values with collision checks, store mappings in a key-value store partitioned by code, and cache popular codes. Use 302 redirects if you need click analytics.

## Question 002

### Question
How do you design a distributed cache cluster?

### Answer
Partition keys with consistent hashing across nodes, replicate for availability if loss is costly, and use client libraries or proxies that route keys. Plan memory with headroom, choose eviction policies, and monitor hit ratio, latency, and evictions. Treat the cache as disposable: the system must survive its loss.

## Question 003

### Question
How would you design a notification system for email, SMS, and push?

### Answer
An API accepts notification requests, checks user preferences and rate limits, and enqueues messages per channel. Channel workers call external providers with retries, backoff, and idempotency keys, and record delivery status. Templates, scheduling, and deduplication sit in front of the queues.

## Question 004

### Question
How would you design a web crawler?

### Answer
A URL frontier prioritizes and schedules URLs per host to respect politeness and `robots.txt`. Fetchers download pages, a parser extracts links, and a deduplication layer with a Bloom filter or URL store avoids revisits. Content hashes detect duplicates. Distribute the frontier by host hash.

## Question 005

### Question
How do you design a system that must handle a sudden 10x traffic spike?

### Answer
Absorb bursts with queues, autoscale stateless tiers with pre-warmed capacity, cache aggressively at the edge, protect dependencies with rate limits and load shedding, and degrade non-critical features. Capacity-test the database and other non-elastic components because they usually break first.

## Question 006

### Question
What is the CAP theorem's practical meaning in a design interview?

### Answer
When a network partition occurs, you choose between rejecting some requests to stay consistent and serving possibly stale or conflicting data to stay available. State which operations need which behavior: inventory reservation might choose consistency, while product views choose availability.

## Question 007

### Question
How do you implement distributed transactions across services?

### Answer
Avoid them where possible by keeping invariants within one service. Otherwise use a saga: a sequence of local transactions with compensating actions, coordinated by an orchestrator or by events. Use the outbox pattern to publish events reliably and make every step idempotent.

## Question 008

### Question
How would you design a distributed job scheduler?

### Answer
Store jobs with next run times in a durable database, let worker nodes claim due jobs using atomic updates or leases, and execute them with heartbeats so stuck jobs are reclaimed. Ensure at-least-once execution with idempotent jobs, and partition the job table for scale.

## Question 009

### Question
What is the difference between leader-follower and leaderless replication?

### Answer
Leader-follower sends all writes through one leader, giving simple ordering but a failover dependency. Leaderless systems like Cassandra accept writes on any replica and use quorums (`W + R > N`) to read recent data, with read repair and anti-entropy to converge. Leaderless designs tolerate node failures without failover.

## Question 010

### Question
How would you design a real-time leaderboard?

### Answer
Use an in-memory sorted structure such as a Redis sorted set keyed by game or period, updating scores with `ZINCRBY` and reading the top `k` and a user's rank in `O(log n)`. Persist scores durably elsewhere and shard large leaderboards by region, merging top results when needed.

## Question 011

### Question
How do you design an API gateway layer?

### Answer
The gateway handles routing, authentication, rate limiting, request validation, and observability, while services keep business logic. Run it redundantly and stateless, keep configuration in version control, and avoid making it a single team's bottleneck for every change.

## Question 012

### Question
How would you design a distributed logging pipeline?

### Answer
Agents on hosts collect logs and ship them to a buffer like Kafka, which feeds processors that parse, enrich, and index logs into storage such as Elasticsearch or ClickHouse, with cheap object storage for archives. Sample or drop noisy logs and apply retention by tier.

## Question 013

### Question
How do you handle data consistency between a database and a cache under concurrency?

### Answer
Races occur when a slow reader repopulates the cache with an old value after a writer's invalidation. Mitigate with short TTLs, versioned values compared before writing, delayed second invalidation, or CDC-driven invalidation from the database log.

## Question 014

### Question
How would you design a ride-sharing matching service at a high level?

### Answer
Drivers send location updates every few seconds to a location service storing positions in a geospatial index such as geohash or H3 cells in memory. A matching service queries nearby available drivers for a request, ranks them by ETA, and offers the ride with timeouts. Partition by city.

## Question 015

### Question
How do you decide between microservices and a monolith?

### Answer
A modular monolith is simpler to develop, test, and deploy for small teams and unclear domains. Microservices help when many teams need independent deployment, parts have very different scaling needs, or fault isolation matters. They add network failure modes, distributed data, and operational overhead.

## Question 016

### Question
How would you design a video streaming platform's upload and playback path?

### Answer
Uploads go to object storage, then a transcoding pipeline produces multiple bitrates and segments for adaptive streaming with HLS or DASH. A CDN serves segments to players that switch bitrates based on bandwidth. Metadata, search, and recommendations are separate services.

## Question 017

### Question
What are quorum reads and writes?

### Answer
With `N` replicas, a write succeeds after `W` acknowledgments and a read queries `R` replicas. If `W + R > N`, every read set overlaps the latest write set. Lower values improve latency and availability at the cost of consistency.

## Question 018

### Question
How do you design for multi-tenancy in a SaaS system?

### Answer
Decide on isolation level per resource: shared tables with tenant IDs, separate schemas, or separate databases. Include tenant context in authentication, data access, caching, and rate limits. Plan for noisy neighbors and tenant-level backup, export, and deletion.

## Question 019

### Question
How would you design a distributed counter for likes at large scale?

### Answer
Avoid updating one row per like synchronously. Record like events, aggregate them in memory or stream processing, and periodically write totals; or shard counters into several rows and sum them. Show approximate counts to users and keep exact per-user like records for deduplication.

## Question 020

### Question
How do you handle time and ordering of events in distributed systems?

### Answer
Physical clocks drift, so timestamps from different machines cannot reliably order events. Use logical clocks such as Lamport timestamps or vector clocks, sequence numbers from a single partition leader, or hybrid logical clocks. Design operations to tolerate reordering where possible.

## Question 021

### Question
What is backpressure in a streaming system design?

### Answer
When consumers cannot keep up, upstream stages must slow down instead of buffering indefinitely. Mechanisms include bounded queues, consumer-driven pulling as in Kafka, credit-based flow control, and load shedding. Without backpressure, memory grows until crashes cascade.

## Question 022

### Question
How would you design an e-commerce inventory reservation system?

### Answer
Reserve stock atomically per SKU with conditional updates or row locks when an order starts, with reservations expiring if payment does not complete. Partition by SKU or warehouse. For flash sales, pre-split hot inventory into buckets or use a queue to serialize requests.

## Question 023

### Question
How do you approach observability for a distributed system design?

### Answer
Instrument with metrics for SLOs, structured logs with correlation IDs, and distributed tracing across service calls using OpenTelemetry. Define service-level objectives and alert on error budget burn. Design dashboards for request flows, not only individual hosts.

## Question 024

### Question
What is an SLO, and how does it influence design?

### Answer
A service-level objective is a target for a service-level indicator, such as 99.9% of requests succeeding under 300 ms over 30 days. It sets how much redundancy, caching, and testing you need. The error budget, the allowed failure, balances reliability work with feature velocity.

## Question 025

### Question
How would you design a key-value store like Dynamo?

### Answer
Partition keys with consistent hashing and virtual nodes, replicate each key to `N` nodes, use configurable quorums, handle temporary failures with sloppy quorums and hinted handoff, resolve conflicts with vector clocks or last-write-wins, and repair divergence with Merkle tree anti-entropy.
