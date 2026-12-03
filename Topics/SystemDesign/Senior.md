# System Design Senior Interview Questions

Lead the design of large systems: frame trade-offs, plan evolution and migration, and design for operations, cost, and organizational reality.

## Question 001

### Question
How do you structure a system design discussion when requirements are vague?

### Answer
Ask about users, critical use cases, scale, latency and availability targets, consistency needs, compliance, budget, and timeline. State assumptions explicitly, design for the critical path first, and identify which decisions are reversible. Revisit assumptions when they drive expensive choices.

## Question 002

### Question
How would you design a globally distributed system with users on several continents?

### Answer
Serve reads from the nearest region using CDNs and regional replicas, keep writes in a home region per user or tenant to avoid global coordination, and use asynchronous replication for global views. Where global strong consistency is required, accept cross-region latency or use databases like Spanner. Plan data residency rules.

## Question 003

### Question
How do you decide between active-active and active-passive multi-region designs?

### Answer
Active-passive is simpler: one region serves traffic and another stands by, but failover takes time and the passive region may not work when needed. Active-active serves traffic everywhere and tests itself continuously, but requires conflict handling or partitioned ownership of writes. Choose based on RTO, RPO, and data model.

## Question 004

### Question
How would you design a payment system?

### Answer
Use a ledger with immutable double-entry records as the source of truth, idempotency keys on every external operation, a state machine for payment status, and asynchronous reconciliation with payment providers. Handle unknown outcomes from timeouts by querying the provider rather than retrying blindly. Audit everything.

## Question 005

### Question
How do you design for failure in a large system?

### Answer
Assume every dependency fails or slows down. Use timeouts, retries with budgets, circuit breakers, bulkheads, and graceful degradation; eliminate single points of failure; limit blast radius with cells and staged rollouts; and run game days and chaos experiments to verify behavior.

## Question 006

### Question
What is cell-based architecture, and when is it worth it?

### Answer
The system is divided into independent cells, each serving a subset of customers with its own full stack. A failure or bad deployment affects one cell. It is worth it at large scale with strict availability needs, despite the cost of routing, cell assignment, and operating many copies.

## Question 007

### Question
How do you plan a migration from a monolith to services?

### Answer
Identify bounded contexts with clear ownership and independent change rates, start with a low-risk, high-value extraction, use a strangler facade for routing, and separate data ownership with replication during transition. Measure outcomes such as deployment frequency, and stop extracting when the benefits flatten.

## Question 008

### Question
How do you design data ownership across many services?

### Answer
Each piece of data has one owning service that is the source of truth; others receive copies through events or query APIs. Avoid shared databases between services. Define contracts for events, accept eventual consistency in copies, and provide reconciliation for drift.

## Question 009

### Question
How do you reason about cost in system design?

### Answer
Model cost drivers: compute, storage tiers, data transfer between zones and regions, managed service pricing, and operations staff. Cross-region traffic and over-provisioned databases often dominate. Present designs with cost estimates and know where cost scales linearly or superlinearly with users.

## Question 010

### Question
How would you design a large-scale event streaming platform?

### Answer
Use a partitioned, replicated log like Kafka, with topics partitioned by keys needing ordering, retention tuned per use case, schema registry for contracts, and consumer groups for scaling. Plan partition counts for future throughput, monitor consumer lag, and provide tiered storage for long retention.

## Question 011

### Question
How do you handle schema and API evolution across many clients?

### Answer
Make changes backward compatible by default: add optional fields, never change meanings, and deprecate with timelines. Version APIs when breaking changes are unavoidable, run old and new versions side by side, and use telemetry to know when clients have migrated.

## Question 012

### Question
How would you design a system to process billions of events per day for analytics?

### Answer
Ingest through a durable log, process with stream processing for real-time aggregates and batch jobs for complete recomputation, store raw data in a data lake with columnar formats, and serve queries from an OLAP engine. Define event schemas, late-arrival handling, and deduplication.

## Question 013

### Question
What is the difference between Lambda and Kappa architectures?

### Answer
Lambda runs a batch layer for accurate recomputation and a speed layer for low latency, merging results, but maintains two code paths. Kappa uses a single streaming pipeline and reprocesses by replaying the log. Modern stream processors with exactly-once state make Kappa practical for many cases.

## Question 014

### Question
How do you design for disaster recovery?

### Answer
Define RPO and RTO per system, replicate data to another region with backups in separate accounts protected from deletion, automate infrastructure recreation from code, and document and rehearse failover. Recovery that has never been tested should be assumed not to work.

## Question 015

### Question
How do you protect a system against a bad deployment?

### Answer
Use progressive delivery: canary releases to a small percentage, automated analysis of error rates and latency, feature flags to disable code paths, and quick rollback. Separate deployment from release, and keep database changes backward compatible so rollback remains possible.

## Question 016

### Question
How do you choose consistency models for different parts of one product?

### Answer
Classify data by the cost of anomalies. Money, inventory, and permissions need strong consistency; feeds, counters, and recommendations tolerate eventual consistency. Use different stores or modes per part, and make the user experience explicit where data may lag.

## Question 017

### Question
How do you design a search system for a large catalog with personalization?

### Answer
Retrieve candidates with an inverted index and filters, optionally combined with vector similarity, then rank with a learned model using features like popularity and user behavior. Keep indexing pipelines incremental with full rebuild capability, and evaluate with offline metrics and A/B tests.

## Question 018

### Question
How would you approach designing an internal developer platform?

### Answer
Identify the most common developer pain points, provide paved roads such as templates, CI/CD, observability, and self-service infrastructure, and treat the platform as a product with users and feedback. Keep escape hatches for special needs, and measure adoption and lead time improvements.

## Question 019

### Question
How does Conway's law influence system design?

### Answer
Systems tend to mirror the communication structure of the organizations that build them. Service boundaries that cut across team boundaries cause coordination overhead. Align architecture and team ownership deliberately, sometimes reorganizing teams to get the desired architecture.

## Question 020

### Question
How do you evaluate build versus buy for a system component?

### Answer
Compare total cost of ownership, time to value, differentiation, required control, vendor lock-in, compliance, and team expertise. Buy commodity capabilities like email delivery or authentication; build what differentiates the product. Design an abstraction boundary that keeps exit possible.

## Question 021

### Question
How do you design for observability from the start?

### Answer
Define SLOs for user journeys, propagate trace context through all services and queues, use structured logs with consistent fields, emit business metrics alongside technical ones, and build runbooks linked to alerts. Make it cheap to answer new questions about production without redeploying.

## Question 022

### Question
How would you design a system with strict data residency requirements?

### Answer
Partition users and data by jurisdiction, keep processing and storage in permitted regions, control replication and backups accordingly, and restrict global services like logging and analytics to anonymized or aggregated data. Encode residency in tenant metadata and enforce it in routing and data access.

## Question 023

### Question
How do you handle the long tail of latency in a fan-out architecture?

### Answer
When a request fans out to many backends, the slowest one determines latency; with 100 backends, even a 1% slow rate affects most requests. Use hedged requests, tight per-call timeouts with partial results, reduced fan-out, and work to cut backend tail latency.

## Question 024

### Question
What would you include in a design document for a major system?

### Answer
Context and goals, non-goals, requirements with numbers, the proposed design with diagrams, alternatives considered and why rejected, data model, APIs, scaling and failure analysis, security and privacy, observability, rollout and migration plan, cost, and open questions.

## Question 025

### Question
How do you know when a system needs re-architecture rather than incremental improvement?

### Answer
When fundamental assumptions no longer hold, such as scale beyond the data model's limits, repeated incidents from the same structural cause, or delivery slowing because every change touches everything. Quantify the pain, propose an incremental path to the new architecture, and avoid big-bang rewrites.
