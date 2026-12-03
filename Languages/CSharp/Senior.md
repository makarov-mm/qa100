# C# Senior Interview Questions

Question-answer interview preparation file for C# at Senior level.

## Question 001

### Question
How would you design a large .NET system for long-term maintainability?

### Answer
Start with clear boundaries aligned to business capabilities, so each module or service has a cohesive purpose, owns its data, and exposes explicit contracts; most change should then stay local. Enforce dependency direction with project references and architecture tests, keeping domain logic free from infrastructure concerns. Standardize cross-cutting concerns — logging, telemetry, configuration, resilience, authentication — through shared building blocks rather than reinventing them per team. Invest in automated tests at the right levels, CI pipelines with analyzers and nullable warnings as errors, and documentation of decisions in Architecture Decision Records. Keep the technology stack small and current with .NET LTS upgrades. Maintainability is also organizational: team ownership must match system boundaries, as Conway's law predicts.

## Question 002

### Question
How do you decide between monolith, modular monolith, and microservices?

### Answer
The decision depends on team size and structure, domain understanding, scaling and deployment needs, and operational maturity. A monolith is simplest to build, test, deploy, and debug, and suits small teams and early products. A modular monolith keeps a single deployment but enforces internal boundaries, giving most organizational benefits of microservices without network calls, distributed transactions, or complex infrastructure; it is a strong default for many systems. Microservices make sense when independent teams need autonomous deployment, when components have very different scaling or availability requirements, or when technology diversity is necessary — and when the organization can operate distributed systems with observability, automation, and resilience. Starting modular and extracting services along proven boundaries reduces risk.

## Question 003

### Question
What is a modular monolith?

### Answer
A modular monolith is a single deployable application divided into well-defined modules, each representing a business capability with its own domain model, data, and public API, and with internals hidden from other modules. In .NET, modules are often separate projects with `internal` implementations and a small public contract assembly; communication happens through in-process interfaces or in-memory events, and each module uses its own database schema or `DbContext`, never querying other modules' tables directly. Architecture tests verify that modules do not reference each other's internals. Benefits include simple deployment, transactional consistency where needed, easy refactoring, and the option to extract modules into services later. Without enforced boundaries, it degrades into a classic big ball of mud.

## Question 004

### Question
What makes a boundary good in software architecture?

### Answer
A good boundary has high cohesion inside and low coupling across it: the things that change together live together, and changes rarely require coordinated modifications on both sides. It encapsulates a business capability with its own language, rules, and data, aligned with a bounded context, rather than a technical layer. Its contract is small, explicit, stable, and versioned, and it hides implementation details such as database schemas. Communication across it is minimal and not chatty, and it can be owned by a single team. A useful test is whether one side can be rewritten or redeployed without the other noticing. Poor boundaries are revealed by frequent cross-boundary changes, shared databases, and long synchronous call chains.

## Question 005

### Question
How do you identify bounded contexts?

### Answer
Bounded contexts are identified by analyzing the domain with business experts, looking for places where language and models diverge. The same term often means different things in different parts of the business: a "product" in the catalog has descriptions and images, in inventory it has stock levels, and in billing it has prices and tax rules. Techniques include Event Storming workshops, mapping business processes and domain events, analyzing organizational structure and team responsibilities, and observing where business rules and data lifecycles differ. Context mapping then defines relationships between contexts, such as customer-supplier, conformist, or anti-corruption layers. Boundaries evolve as understanding grows, so treat them as hypotheses refined over time.

## Question 006

### Question
How do you prevent distributed monolith architecture?

### Answer
A distributed monolith has the costs of microservices without their benefits: services must be deployed together, share databases, call each other synchronously in long chains, and break when any contract changes. Prevention starts with boundaries based on business capabilities rather than technical layers or entities, so that each service owns its data exclusively. Prefer asynchronous, event-based communication for workflows across services, keep synchronous calls few and shallow, and design contracts for backward compatibility so services can be deployed independently. Avoid shared libraries containing domain logic, which couple release cycles. Measure independence: if most changes require modifying several services, or deployments must be coordinated, boundaries are wrong and merging services may be the better fix.

## Question 007

### Question
How do you design public APIs for backward compatibility?

### Answer
Design APIs so they can evolve additively. For HTTP APIs, use DTOs separate from domain models, make new request fields optional with sensible defaults, add rather than modify response fields, require clients to ignore unknown fields, avoid exposing enums whose new values break strict clients, and use standard error formats like RFC 9457 Problem Details. For .NET libraries, minimize public surface, prefer sealed classes and interfaces carefully — adding interface members breaks implementers unless default implementations are used — avoid public fields and optional parameters whose defaults get baked into callers, and add overloads instead of changing signatures. Use package validation and API compatibility analyzers in CI, document deprecations with `[Obsolete]`, and communicate timelines before removal.

## Question 008

### Question
How do you handle versioning in APIs and contracts?

### Answer
First, avoid needing new versions by designing for compatibility; versioning is for unavoidable breaking changes. For HTTP APIs, common strategies are URL path versioning (`/v2/orders`), which is explicit and cache-friendly, query string parameters, and header or media-type versioning, which keep URLs stable. The Asp.Versioning libraries support all of these in ASP.NET Core, including reporting supported and deprecated versions in headers. Maintain old versions for a defined deprecation period, monitor their usage, and communicate removal dates with `Sunset` and `Deprecation` headers. For messages and events, include a version or type identifier in the payload and support consumers reading multiple versions. Internal APIs between owned services can use tighter coordination than public APIs.

## Question 009

### Question
How do you design observability from the beginning?

### Answer
Treat observability as a first-class requirement. Instrument with OpenTelemetry from the start: automatic instrumentation for ASP.NET Core, `HttpClient`, EF Core, and messaging, plus custom spans and metrics for business operations, such as orders placed or payment failures. Use structured logging with consistent field names and trace correlation. Define golden signals — latency, traffic, errors, saturation — and SLOs for key user journeys, with dashboards and alerts based on symptoms rather than causes. Propagate context through message headers in asynchronous flows. Add health checks and expose build and version information. Keep sensitive data out of telemetry, and control costs with sampling and cardinality limits. .NET Aspire provides a strong default for local observability during development.

## Question 010

### Question
How do you define service-level objectives?

### Answer
Service-level objectives are measurable targets for reliability from the user's perspective. Start by identifying critical user journeys, such as checkout or login, and define service-level indicators measuring them — typically the ratio of successful requests, or the proportion of requests faster than a latency threshold, for example "99% of checkout requests complete in under 500 ms over 28 days". Set targets based on business needs and historical performance, not on 100%, which is unachievable and blocks change. The gap between the target and perfection is the error budget: when it is healthy, teams ship features faster; when exhausted, they prioritize reliability work. Alert on fast error-budget burn rates rather than individual failures.

## Question 011

### Question
How do you handle incident response technically?

### Answer
Effective incident response starts before incidents: actionable alerts tied to SLOs, runbooks, dashboards, on-call rotations, and access to logs, traces, and production diagnostics. During an incident, assign roles such as incident commander and communicator, prioritize mitigation over root cause — roll back the latest deployment, disable a feature flag, scale out, fail over, or shed load — and communicate status regularly to stakeholders. For .NET services, diagnostic tools include `dotnet-counters`, `dotnet-trace`, and `dotnet-dump` for live analysis, plus APM traces. Capture evidence, such as memory dumps, before restarting if possible. Afterwards, conduct a blameless postmortem with a timeline, contributing factors, and tracked action items that improve detection, prevention, and recovery.

## Question 012

### Question
How do you design for graceful degradation?

### Answer
Graceful degradation keeps core functionality available when dependencies fail or load exceeds capacity. Identify which features are critical and which are optional: a product page can show cached prices and hide recommendations if the recommendation service is down. Techniques include timeouts and circuit breakers with fallbacks, such as cached or default values; feature flags or kill switches to disable expensive features under load; load shedding that rejects low-priority requests with HTTP 503 instead of failing everything; bulkheads isolating resources per dependency; asynchronous processing with queues to absorb spikes; and read-only modes during database issues. Degraded states should be visible in telemetry and communicated to users, and they must be tested regularly through chaos experiments.

## Question 013

### Question
How do you choose between synchronous and asynchronous communication?

### Answer
Synchronous communication (HTTP, gRPC) fits when the caller needs an immediate answer to proceed, such as querying data for a response or validating input, and it is simpler to implement, debug, and reason about. Its drawbacks are temporal coupling — both services must be available — and latency and failure propagation through call chains. Asynchronous messaging fits workflows where the caller does not need an immediate result, such as sending notifications, updating read models, or long-running processes; it decouples availability, smooths load spikes, and enables fan-out to multiple consumers, at the cost of eventual consistency, harder debugging, duplicate handling, and operational complexity. Many systems combine them: synchronous queries and commands at the edge, asynchronous events between services.

## Question 014

### Question
How do you design idempotent APIs?

### Answer
For operations that are not naturally idempotent, such as creating orders or payments, clients send a unique idempotency key in a header such as `Idempotency-Key`. The server stores the key together with a hash of the request and the resulting response, enforced by a unique constraint, within the same transaction as the business effect. When a retry arrives with the same key, the server returns the stored response instead of executing again; if the key is reused with a different payload, it returns an error. Concurrent duplicates must be handled, either by waiting for the first request to finish or returning a conflict status. Keys expire after a retention period. PUT and DELETE should be designed to be naturally idempotent.

## Question 015

### Question
How do you design a reliable background processing system?

### Answer
Reliable background processing requires durable work storage, so jobs survive restarts: a message broker or a database-backed queue rather than in-memory channels for important work. Tools include Hangfire and Quartz.NET for scheduled and persistent jobs, and MassTransit or NServiceBus with brokers. Jobs should be idempotent, because they may run more than once, and use retries with backoff for transient failures and dead-letter handling for permanent ones. Long jobs need checkpoints to resume and cancellation support for graceful shutdown in `BackgroundService` implementations. Concurrency must be controlled to protect downstream systems, and multiple instances must not process the same job, which requires distributed locks or broker semantics. Monitor queue depth, processing latency, and failures.

## Question 016

### Question
How do you handle poison messages in production?

### Answer
Configure maximum delivery attempts so failing messages move to a dead-letter queue instead of being retried forever and blocking processing. Distinguish transient failures, which deserve retries with backoff, from permanent ones — validation errors, deserialization failures, missing referenced data — which should go to the dead-letter queue immediately. Include diagnostic metadata with dead-lettered messages: exception details, attempt count, timestamps, and correlation IDs. Monitor dead-letter queue depth and alert on growth. Provide tooling to inspect, edit, and replay messages after deploying fixes, and design consumers to be idempotent so replays are safe. Analyze poison messages as signals of bugs in producers or consumers, or of contract mismatches between versions, and fix the root cause.

## Question 017

### Question
How do you choose between SQL and NoSQL?

### Answer
Choose based on data model, consistency needs, query patterns, and scale. Relational databases such as SQL Server and PostgreSQL excel at structured data with relationships, transactional integrity, complex ad hoc queries, and reporting; they are the right default for most business systems and scale further than often assumed. NoSQL stores fit specific needs: document databases like Cosmos DB or MongoDB for flexible, hierarchical aggregates read and written as a whole; key-value stores like Redis for caching and very fast lookups; wide-column stores like Cassandra for massive write throughput; and graph databases for highly connected data. Consider team expertise, operational costs, and that many systems use both — polyglot persistence — for different bounded contexts.

## Question 018

### Question
How do you design data ownership between services?

### Answer
Each piece of data should have exactly one owning service, the only one allowed to write it and the authoritative source for its rules. Other services access it through the owner's API or keep local, read-only copies updated through events, accepting eventual consistency. For example, the customer service owns customer profiles, while the order service stores the customer name it needs at order time. Ownership should follow bounded contexts and business capabilities. Avoid shared tables written by multiple services, which create hidden coupling and conflicting rules. Define how corrections, deletions, and GDPR erasure propagate to copies. When two services frequently need to modify the same data atomically, it often indicates a misplaced boundary.

## Question 019

### Question
How do you manage schema evolution?

### Answer
Manage schema changes as versioned migrations in source control — EF Core migrations, Flyway, or DbUp — applied through deployment pipelines rather than manually. Because old and new application versions run simultaneously during rolling or blue-green deployments, changes must be backward compatible, following the expand-and-contract pattern: add new structures, deploy code that writes to both, backfill data, switch reads, and remove old structures in a later release. Test migrations against production-like data volumes to detect locking and duration problems, and use online operations for indexes on large tables. Review generated SQL for destructive operations, and keep migrations idempotent or scripted for reliable execution. The same principles apply to message and event schemas.

## Question 020

### Question
How do you avoid shared database coupling?

### Answer
Shared database coupling occurs when multiple services or modules read and write the same tables, so schema changes require coordinating everyone, and business rules are bypassed. To avoid it, give each service or module its own database or schema with exclusive write access, enforced by database permissions; expose data through APIs or events instead of direct queries. For reporting needs, provide read models, replicas, or a data warehouse fed by events or CDC rather than letting consumers query operational tables. When migrating away from a shared database, start by assigning table ownership, replacing cross-service queries with API calls or replicated data, and introducing views as temporary stable contracts. Monitor cross-schema access to detect violations.

## Question 021

### Question
How do you design multi-tenant .NET applications?

### Answer
Start by choosing an isolation model per resource: shared database with a tenant ID column, schema per tenant, or database per tenant, often combined — small tenants share infrastructure while large or regulated tenants get dedicated resources. Resolve the tenant early in the request pipeline from the host name, a claim in the authentication token, or a header, and store it in a scoped tenant context service. Apply tenant filtering centrally, for example with EF Core global query filters, and configure per-tenant connection strings through a `DbContext` factory where needed. Consider tenant-specific configuration, feature flags, rate limits, encryption keys, and data residency. Background jobs, caches, and logs must carry tenant context as well.

## Question 022

### Question
How do you handle tenant isolation?

### Answer
Tenant isolation must be enforced in multiple layers, because a single leak is a severe security incident. In the application, derive the tenant from authenticated claims rather than client-supplied parameters, use EF Core global query filters on all tenant-owned entities, and include tenant IDs in cache keys, file storage paths, and message metadata. In the database, row-level security policies provide a backstop if application filters are bypassed, for example by raw SQL. Composite keys including tenant ID prevent cross-tenant references. Isolate noisy neighbors with per-tenant rate limits and resource quotas. Automated tests should attempt cross-tenant access for every endpoint, and security reviews should examine background jobs, admin tools, and reporting, which often run outside the normal request pipeline.

## Question 023

### Question
How do you design authorization in complex enterprise systems?

### Answer
Separate authentication from authorization, and centralize authorization logic instead of scattering role checks through code. ASP.NET Core's policy-based authorization with custom requirements and handlers supports complex rules, and resource-based authorization (`IAuthorizationService.AuthorizeAsync(user, document, "Edit")`) handles decisions depending on the data, such as ownership or department. Model permissions explicitly rather than relying solely on roles, which tend to explode in number; consider attribute-based access control for contextual rules. For large ecosystems, externalized authorization services or policy engines — Open Policy Agent, OpenFGA, or Zanzibar-style relationship-based systems — keep rules consistent across services. Apply authorization in queries to avoid loading unauthorized data, audit access decisions, and test authorization rules thoroughly.

## Question 024

### Question
How do you handle secrets and configuration?

### Answer
Separate configuration from code and secrets from configuration. Non-sensitive settings live in `appsettings.json` files per environment and environment variables, bound to strongly typed options validated at startup. Secrets — connection strings, API keys, certificates — belong in secret stores such as Azure Key Vault, AWS Secrets Manager, or HashiCorp Vault, loaded through configuration providers; during development, use user secrets, never committed files. Prefer managed identities or workload identity federation to eliminate stored credentials entirely. Rotate secrets regularly with support for overlapping validity, restrict access per service, and audit retrieval. Scan repositories and build logs for leaked secrets with tools like GitHub secret scanning. Configuration changes should be versioned, reviewed, and auditable like code.

## Question 025

### Question
How do you design for GDPR-sensitive data?

### Answer
Start with data minimization: collect and keep only personal data needed for defined purposes, and document where each category lives in a data inventory. Apply privacy by design: encrypt sensitive data in transit and at rest, use column-level encryption or tokenization for highly sensitive fields, restrict access by role, and keep personal data out of logs, telemetry, and non-production environments. Implement data subject rights technically: export for access requests and erasure or anonymization workflows that cover databases, caches, search indexes, backups, and third-party processors. Define retention periods with automated deletion. Record consent where it is the legal basis. Pseudonymize data for analytics. Involve the data protection officer early in designs that process personal data at scale.

## Question 026

### Question
How do you approach threat modeling?

### Answer
Threat modeling systematically identifies security risks in a design before they become vulnerabilities. Start with a data flow diagram showing components, data stores, external entities, and trust boundaries — for example, between the internet and the API, or between services and the database. Then analyze threats at each boundary using a framework such as STRIDE: spoofing, tampering, repudiation, information disclosure, denial of service, and elevation of privilege. For each threat, assess likelihood and impact, and define mitigations, such as authentication, input validation, encryption, rate limiting, and audit logging. Tools like Microsoft Threat Modeling Tool or OWASP Threat Dragon help. Revisit the model when architecture changes, and track mitigations as backlog items.

## Question 027

### Question
How do you review authentication flows?

### Answer
Review authentication flows against established standards rather than custom designs: OAuth 2.0 and OpenID Connect with authorization code flow plus PKCE for browser and mobile clients, client credentials for service-to-service calls, and no implicit flow or resource owner password grant. Check token validation thoroughly — issuer, audience, signature algorithms, expiry, and clock skew — and token storage, avoiding tokens in local storage when cookies with `HttpOnly`, `Secure`, and `SameSite` attributes or a backend-for-frontend pattern are feasible. Verify session lifetime, refresh token rotation and revocation, logout behavior, multi-factor authentication, account lockout and brute-force protection, password reset flows, and that error messages do not reveal whether accounts exist. Prefer proven identity providers over hand-built identity systems.

## Question 028

### Question
How do you design audit logging?

### Answer
Audit logging records who did what, when, to which resource, and with what outcome, for security investigations, compliance, and accountability. Audit records differ from diagnostic logs: they must be complete, tamper-resistant, retained according to regulations, and protected from modification, even by administrators. Capture authenticated user and tenant, action, target identifiers, before-and-after values where relevant, client IP, correlation ID, and timestamp. Write audit entries in the same transaction as the business change, or through an outbox, so they cannot be lost, and ship them to append-only storage with restricted access. EF Core interceptors or `SaveChanges` overrides can capture entity changes automatically. Avoid storing excessive personal data, and make audit logs searchable for investigations.

## Question 029

### Question
How do you balance performance and maintainability?

### Answer
Most code should optimize for readability and maintainability, because performance problems usually concentrate in a few hot paths. Write clear, idiomatic code first, define performance requirements explicitly — latency budgets, throughput targets — and measure against them with profiling and load tests. Optimize only where measurements show a bottleneck, and isolate optimized code behind clear interfaces with comments explaining why it is unusual, plus benchmarks guarding against regressions. Architectural decisions, such as data access patterns, caching, and avoiding chatty network calls, have much more impact than micro-optimizations and should be considered early. Modern .NET performance improvements mean that upgrading the runtime often delivers gains without code changes. Revisit optimizations when requirements change.

## Question 030

### Question
How do you decide when to optimize?

### Answer
Optimize when there is evidence of a problem that matters: an SLO or latency budget is violated, infrastructure costs are significant and attributable to inefficient code, users complain, or capacity planning shows upcoming limits. Before optimizing, profile to find the actual bottleneck instead of guessing, quantify the expected benefit, and weigh it against complexity and maintenance cost. Some decisions deserve early attention because they are expensive to change later: data models, query patterns, caching strategy, synchronous call chains, and allocation-heavy designs in core infrastructure. Micro-optimizations in code executed rarely provide no value. After optimizing, verify the improvement with benchmarks or production metrics, and keep tests to detect regressions.

## Question 031

### Question
How do you investigate high CPU in a .NET service?

### Answer
First correlate high CPU with traffic, deployments, and specific endpoints using metrics and traces. Use `dotnet-counters` to check whether CPU coincides with high GC time, exception rates, or lock contention. Then collect a CPU sampling trace with `dotnet-trace collect --profile cpu-sampling` or a profiler such as dotTrace, PerfView, or Visual Studio, and analyze hot paths with flame graphs. Common culprits include inefficient algorithms with quadratic behavior, excessive serialization, regular expressions with catastrophic backtracking, tight loops or busy-waiting, excessive logging, exceptions used for control flow, high allocation rates driving GC, and spin-waiting under lock contention. Reproduce under load in a test environment when possible, fix the hotspot, and verify with metrics.

## Question 032

### Question
How do you investigate memory leaks in .NET?

### Answer
Confirm a leak by observing managed heap size growing steadily over time with `dotnet-counters` — not just high but stable memory, which may be normal GC behavior. Capture heap snapshots with `dotnet-gcdump` or full dumps with `dotnet-dump` at different times, and compare them in Visual Studio, PerfView, or dotMemory to find types whose instance counts keep increasing. Examine GC root paths to see what keeps them alive. Common causes are static collections and caches without eviction, event handlers on long-lived publishers, captive dependencies in DI such as scoped services held by singletons, undisposed timers and `CancellationTokenSource` registrations, `HttpClient` misuse, and `AsyncLocal` retention. Unmanaged leaks require checking native memory and handle counts as well.

## Question 033

### Question
How do you investigate ThreadPool starvation?

### Answer
Symptoms include rising latency and timeouts under load while CPU usage stays low, with health checks failing intermittently. Use `dotnet-counters` to monitor the thread pool queue length, which grows, and thread count, which increases slowly as the pool injects threads. Capture a dump with `dotnet-dump` and run `clrstack -all` or analyze it in Visual Studio's Parallel Stacks view: many threads blocked in `Task.Wait`, `.Result`, `Monitor.Enter`, or synchronous I/O confirm the diagnosis. The root cause is usually sync-over-async code, blocking calls inside async paths, or long CPU-bound work on pool threads. Fix by making the call chain asynchronous; increasing minimum threads with `ThreadPool.SetMinThreads` only buys time. Analyzers can flag blocking calls.

## Question 034

### Question
How do you investigate database bottlenecks?

### Answer
Start from application telemetry: traces show which database calls dominate request latency, and metrics show connection pool usage and timeout rates. Examine slow queries using Query Store in SQL Server, `pg_stat_statements` in PostgreSQL, or EF Core logging, and analyze their execution plans for missing indexes, scans, key lookups, implicit conversions, and bad cardinality estimates. Look for N+1 patterns producing many small queries, chatty data access, and loading unnecessary data. Check database-side waits for blocking, deadlocks, I/O latency, and CPU saturation. Connection pool exhaustion often indicates long-held connections or slow queries rather than an undersized pool. Fixes range from indexes and query rewrites to caching, read replicas, and architectural changes.

## Question 035

### Question
How do you investigate tail latency?

### Answer
Tail latency — the slowest requests at p99 or p99.9 — often matters more than averages, because users with complex workflows make many requests and frequently hit slow ones. Investigate by examining distributed traces of slow requests specifically, comparing them with typical ones to find which span takes longer. Common causes include garbage collection pauses, especially gen 2, thread pool starvation, lock contention, cold caches and JIT compilation after deployment, retries with backoff, noisy neighbors on shared infrastructure, slow database queries for specific parameters, and queuing under load. Correlate tail latency spikes with GC events, deployments, and traffic patterns. Mitigations include reducing allocations, timeouts with hedged requests, pre-warming, and capacity headroom.

## Question 036

### Question
How do you design load testing strategy?

### Answer
Define goals first: expected and peak load derived from production data and business forecasts, SLOs to validate, and questions to answer, such as maximum throughput or behavior under failure. Model realistic scenarios with representative user journeys, data volumes, think times, and traffic mixes. Test types include load tests at expected volume, stress tests to find breaking points, spike tests for sudden surges, and soak tests running for hours to reveal leaks and degradation. Tools include k6, JMeter, NBomber for .NET, and Azure Load Testing. Run tests in production-like environments, monitor all components including databases and dependencies, and integrate smaller performance tests into CI to catch regressions early. Analyze percentiles rather than averages.

## Question 037

### Question
How do you design caching strategy?

### Answer
Decide what to cache based on read frequency, cost to compute, and tolerance for staleness; caching data that changes constantly or must be strongly consistent adds risk with little benefit. Choose layers: HTTP caching with `Cache-Control` and output caching in ASP.NET Core, in-memory caching with `IMemoryCache` for per-instance data, distributed caching with Redis for shared data, or `HybridCache` combining both. Define keys carefully, including tenant and versioning information, set expiration policies, and decide on invalidation through explicit removal, events, or versioned keys. Protect against stampedes and penetration of nonexistent keys. Monitor hit ratios, memory usage, and latency, and ensure the system works, perhaps degraded, when the cache is unavailable.

## Question 038

### Question
How do you prevent cache stampede?

### Answer
A cache stampede occurs when a popular entry expires and many concurrent requests miss simultaneously, all recomputing the value and overloading the database. Prevention techniques include request coalescing, where only one caller computes the value while others wait for its result — `HybridCache` in .NET 9 does this automatically, and per-key `SemaphoreSlim` or `Lazy<Task<T>>` patterns work for in-memory caches; adding random jitter to expiration times so entries do not expire together; early or probabilistic refresh, where entries are recomputed in the background before expiring; serving stale data while refreshing asynchronously; and distributed locks for recomputation across instances. Also protect against requests for nonexistent keys by caching negative results briefly.

## Question 039

### Question
How do you invalidate cache safely?

### Answer
Safe invalidation means users never see stale data longer than acceptable and caches never permanently store outdated values. Prefer invalidating — deleting entries — after the database transaction commits, rather than updating the cache with new values, which can race with concurrent writes and store older data. Use short expiration times as a safety net even with explicit invalidation. In multi-instance deployments, local in-memory caches need invalidation messages through a backplane, such as Redis pub/sub, or must rely on expiration. Versioned keys or tags simplify invalidating groups of entries; `HybridCache` supports tag-based invalidation. For critical consistency, read from the source of truth. Monitor and test invalidation paths, which often break silently during refactoring.

## Question 040

### Question
How do you use feature flags responsibly?

### Answer
Use feature flags for specific purposes: release toggles for gradual rollout, experiment flags for A/B tests, operational kill switches for disabling expensive features under load, and permission flags for tenant-specific features. Each flag needs an owner, a description, and an expected removal date, because stale flags accumulate as technical debt and multiply code paths that nobody tests. Keep flag checks at clear decision points rather than scattered deeply through code, test both states of each active flag, and avoid flags depending on other flags. Manage flags centrally with tools such as Azure App Configuration with `Microsoft.FeatureManagement`, LaunchDarkly, or OpenFeature-compatible providers, audit changes, and remove flags promptly after full rollout.

## Question 041

### Question
How do you design deployment pipelines?

### Answer
A good pipeline builds once and promotes the same immutable artifact — container image or package — through environments, avoiding "works in staging" differences from rebuilding. Stages typically include restore and build with warnings as errors, unit tests, static analysis and security scanning of code, dependencies, and containers, integration tests with real dependencies in containers, packaging and signing, deployment to test environments, automated smoke and end-to-end tests, and controlled production rollout with canary or progressive deployment, health checks, and automatic rollback on SLO violations. Database migrations run as explicit, reviewed steps. Pipelines are defined as code in GitHub Actions or Azure DevOps YAML, keep secrets in secure stores, and should be fast enough to encourage small, frequent changes.

## Question 042

### Question
How do you approach zero-downtime deployment?

### Answer
Zero-downtime deployment requires several ingredients. Use rolling, blue-green, or canary deployments so some instances always serve traffic. Implement readiness probes so new instances receive traffic only when ready, and graceful shutdown: on `SIGTERM`, stop accepting new requests, finish in-flight work within a timeout, and complete background jobs safely — ASP.NET Core's host supports this through `IHostApplicationLifetime` and shutdown timeouts. Ensure backward compatibility between versions running simultaneously: API contracts, message formats, cache entries, and database schemas, using expand-and-contract migrations. Session state must not depend on a specific instance. Warm-up steps, such as ReadyToRun, pre-populated caches, and initial requests, prevent latency spikes after deployment. Rehearse rollbacks regularly.

## Question 043

### Question
How do you design rollback strategy?

### Answer
A rollback strategy defines how to return to a known good state quickly when a deployment causes problems. For application code, keep previous artifacts available and make redeployment fast and automated; blue-green deployments and deployment slots allow near-instant traffic switching. Feature flags provide even faster rollback for individual features. The hard part is state: database migrations must remain compatible with the previous application version, so destructive changes are deferred to later releases, and messages or cached data written by the new version must be readable by the old one. Define rollback triggers, such as SLO violations or error rate thresholds, ideally automated during canary releases. Sometimes rolling forward with a fix is safer.

## Question 044

### Question
How do you handle breaking changes in shared libraries?

### Answer
Minimize breaking changes by keeping shared libraries small, focused on genuinely shared infrastructure rather than domain logic, and with a minimal public surface. When a break is necessary, follow semantic versioning with a major version bump, mark old APIs `[Obsolete]` with guidance in a previous minor release, and provide migration documentation or code fixes via analyzers. Support the previous major version with critical fixes for a defined period, so consuming teams can upgrade on their own schedule. Use API compatibility tooling such as `Microsoft.DotNet.ApiCompat` and package validation in CI to detect accidental breaks. In a monorepo, automated refactoring can update all consumers atomically. Communicate changes early to consuming teams.

## Question 045

### Question
How do you manage internal NuGet packages?

### Answer
Host internal packages in a private feed such as Azure Artifacts, GitHub Packages, or a self-hosted server, with upstream sources proxying nuget.org to control and cache external dependencies. Publish packages only from CI pipelines with automated versioning, using tools like MinVer or Nerdbank.GitVersioning based on git tags, along with symbols and Source Link for debugging. Apply semantic versioning and changelogs, and run API compatibility checks. Consumers use Central Package Management (`Directory.Packages.props`) to align versions across solutions, and package source mapping to prevent dependency confusion attacks where public packages impersonate internal names. Keep the number of internal packages reasonable, since excessive packaging creates versioning overhead; a monorepo with project references may be simpler.

## Question 046

### Question
How do you set coding standards for a C# team?

### Answer
Effective coding standards are automated, documented, and agreed upon by the team rather than imposed. Start with established conventions — Microsoft's C# coding conventions and framework design guidelines — and encode them in an `.editorconfig` file, enabling code style rules, .NET analyzers with an appropriate `AnalysisLevel`, nullable reference types, and warnings as errors in CI, so formatting debates disappear from code reviews. Enforce formatting with `dotnet format`. Document decisions that tools cannot enforce, such as architectural patterns, error handling, async conventions, logging practices, and test structure, with examples and rationale. Revisit standards periodically and adopt new language features deliberately. Consistency across the codebase matters more than any individual rule.

## Question 047

### Question
How do you review pull requests effectively?

### Answer
Effective reviews focus on what tools cannot check: correctness, design, readability, security, performance risks, and test quality, while formatting and style are left to analyzers. Encourage small pull requests with clear descriptions explaining intent and testing done. Review in order of importance: does the change solve the right problem, is the design sound and consistent with architecture, are edge cases, error handling, concurrency, and nullability handled, are there security concerns such as injection or authorization gaps, and do tests cover behavior. Distinguish blocking issues from suggestions, explain reasoning, and ask questions rather than dictating. Respond quickly to avoid blocking teammates. Reviews are also a mentoring and knowledge-sharing tool, so explain patterns.

## Question 048

### Question
How do you mentor developers without becoming a bottleneck?

### Answer
Avoid being the only person who can make decisions or review critical code. Share knowledge through documentation, architecture decision records, and recorded design discussions, so answers exist without asking. Delegate ownership of areas to developers with guidance, and accept solutions that differ from yours if they are sound. In code reviews, explain principles rather than just requesting changes, so developers internalize the reasoning, and rotate reviewers so others gain expertise. Pair programming and mob sessions on complex problems transfer skills efficiently. Use coaching questions — "what options did you consider?" — instead of providing answers. Build a team culture where developers help each other, and measure success by how well the team functions without you.

## Question 049

### Question
How do you introduce nullable reference types into legacy code?

### Answer
Enable nullable reference types gradually rather than for an entire large codebase at once, which produces thousands of warnings. Options include enabling per project, starting with leaf libraries and new projects, or using `#nullable enable` per file, prioritizing new and frequently changed code. Use `<Nullable>warnings</Nullable>` initially to get warnings without requiring annotations. Annotate public APIs first, since they define contracts for callers, and use attributes like `[NotNullWhen]` and `[MemberNotNull]` for helper methods. Fix real bugs revealed by warnings rather than suppressing them with `!`. Track progress with metrics on enabled files, and eventually treat nullable warnings as errors. Boundaries with serialization and ORMs need validation, because annotations do not enforce runtime nullability.

## Question 050

### Question
How do you modernize a .NET Framework application?

### Answer
Assess the application first: dependencies on technologies unavailable in modern .NET — WCF server, Web Forms, AppDomains, .NET Remoting, `System.Web` — third-party library compatibility, and platform-specific APIs. Tools such as the .NET Upgrade Assistant and API Portability analysis help. Then choose a strategy: an in-place upgrade for libraries and simpler applications, converting projects to SDK-style format and multi-targeting shared libraries with `netstandard2.0` or `net48` and modern .NET; or an incremental migration for large web applications using the strangler fig pattern, with YARP proxying routes from a new ASP.NET Core application to the old one and migrating endpoints gradually. Establish tests before changes, upgrade dependencies, and deliver value incrementally rather than in a big-bang rewrite.

## Question 051

### Question
How do you migrate from WebForms or WinForms to modern .NET?

### Answer
WinForms is supported on modern .NET (Windows only), so many WinForms applications can be ported relatively directly: convert to SDK-style projects, retarget to `net8.0-windows` or later, replace incompatible dependencies, and fix designer and API differences, gaining performance and long-term support. Web Forms has no modern .NET equivalent, so migration means rewriting the UI layer, typically to Razor Pages, MVC, or Blazor, whose component model is conceptually closest. The recommended approach is incremental: extract business logic from code-behind into testable services shared by old and new applications, then migrate pages one by one using YARP or System.Web adapters for incremental ASP.NET migration, sharing authentication and session state. Prioritize high-value or frequently changing screens first.

## Question 052

### Question
How do you migrate from WCF to modern alternatives?

### Answer
WCF server hosting is not part of modern .NET, so migration options depend on how services are used. CoreWCF, a community-supported port backed by Microsoft, allows hosting many existing WCF services on modern .NET with minimal code changes, preserving SOAP contracts for clients that cannot change — the lowest-risk path for external integrations. For internal service-to-service communication, gRPC is the closest modern equivalent to WCF's contract-first RPC, with high performance and streaming support. For broad interoperability and browser clients, REST APIs with ASP.NET Core are typical. Clients can use `System.ServiceModel` packages to call existing WCF services from modern .NET. Migration should keep contracts stable for consumers and proceed service by service.

## Question 053

### Question
How do you evaluate whether MAUI is appropriate?

### Answer
.NET MAUI builds native applications for Android, iOS, macOS (via Mac Catalyst), and Windows from a single C# codebase, evolving from Xamarin.Forms. It suits teams with strong C# skills that need mobile and desktop apps sharing business logic, especially line-of-business applications where a native look and reasonable performance matter more than pixel-perfect custom design. Evaluate maturity concerns: historically, MAUI has had stability issues, tooling problems, and platform-specific bugs, and some third-party libraries lag behind. Linux desktop is not supported officially. Alternatives include Blazor Hybrid (web UI in native shells), Avalonia or Uno Platform for broader platform support, and native or Flutter or React Native development. Build a prototype of the most demanding screens.

## Question 054

### Question
How do you decide between WPF and web UI?

### Answer
WPF remains a strong choice for Windows-only desktop applications needing rich, complex, data-intensive interfaces, high performance with large datasets, deep integration with local hardware, file systems, or Windows APIs, offline operation, and real-time graphics — typical in engineering, trading, medical, and industrial software. Web UIs win when users are on multiple platforms, centralized deployment and updates matter, access through browsers and mobile devices is required, and the team has web skills. Hybrid approaches exist: WebView2 embedding web content in WPF, Blazor Hybrid, or cross-platform XAML frameworks like Avalonia for desktop on Linux and macOS. Consider deployment model, security policies, existing codebases, team expertise, and the expected lifetime of the application.

## Question 055

### Question
How do you maintain legacy desktop applications?

### Answer
Maintaining legacy desktop applications combines risk management with incremental improvement. Establish a reliable build and deployment process first, often the biggest pain point, then add characterization tests around critical behavior before changes. Gradually separate business logic from UI code-behind into testable services and view models, introduce dependency injection through a composition root, and replace deprecated components. Upgrade from .NET Framework to modern .NET where dependencies allow, which brings performance and support benefits. Monitor crashes with telemetry and crash reporting. For applications with mixed technologies — such as Delphi or C++ modules — define clear interop boundaries. Rewrite only isolated modules incrementally, because full rewrites of complex desktop applications rarely succeed on time.

## Question 056

### Question
How do you introduce automated tests into legacy code?

### Answer
Legacy code is often untestable due to tight coupling, static dependencies, and large methods. Start with characterization tests, as described by Michael Feathers, which capture current behavior — even if buggy — at a high level, for example through API-level or integration tests with real databases in containers, or snapshot tests using Verify. These provide a safety net for refactoring. Then introduce seams: extract interfaces for dependencies, wrap static calls behind injectable services, and break large methods into smaller ones, using safe automated refactorings. Add unit tests for new code and for code being changed, following the "boy scout rule". Prioritize critical, frequently changed areas. Measure coverage trends, but focus on meaningful assertions rather than percentages.

## Question 057

### Question
How do you test code with heavy static dependencies?

### Answer
Static dependencies such as `DateTime.Now`, `File.ReadAllText`, static singletons, or static service locators cannot be replaced with test doubles directly. Common techniques include wrapping statics behind injectable abstractions — for time, .NET 8 introduced `TimeProvider`, with `FakeTimeProvider` for tests, and `System.IO.Abstractions` covers the file system — while keeping a default implementation for existing callers. The "extract and override" technique moves static calls into protected virtual methods overridden in test subclasses. Static facades can accept injectable implementations internally during a transition. Isolation frameworks like Microsoft Fakes, Typemock, or JustMock can shim statics without code changes, useful as a temporary measure in legacy code, but they couple tests to implementation details.

## Question 058

### Question
How do you break dependency cycles?

### Answer
Dependency cycles between projects, namespaces, or classes make code hard to understand, test, and change, and cyclic project references are impossible in .NET. Detect cycles with tools like NDepend or architecture tests with NetArchTest or ArchUnitNET. Techniques to break them include dependency inversion — extracting an interface into the module that needs it, implemented by the other module; moving shared types into a lower-level module that both depend on; merging modules that are genuinely one concept; replacing direct calls with events or messages, so the dependency becomes one-directional; and introducing a mediator or callback. The right choice depends on why the cycle exists: often it reveals misplaced responsibilities that should be redistributed.

## Question 059

### Question
How do you refactor without stopping feature work?

### Answer
Large refactorings rarely get dedicated time, so integrate them into regular work. Use the "boy scout rule" to improve code you touch for features, and the strangler fig pattern for bigger changes: build new implementations alongside old ones, route new or migrated functionality through the new path, and remove the old code when unused. Branch by abstraction introduces an interface over the code being replaced, so both implementations coexist on the main branch, switched with feature flags. Keep refactoring commits separate from behavior changes for easier review. Prioritize refactoring in areas with high change frequency and defect rates. Communicate the business value, such as faster delivery or fewer incidents, to justify allocating capacity.

## Question 060

### Question
How do you define architecture fitness functions?

### Answer
Architecture fitness functions are automated checks that verify a system keeps its intended architectural characteristics as it evolves, a concept from "Building Evolutionary Architectures". Examples include architecture tests with NetArchTest or ArchUnitNET asserting that domain projects do not reference infrastructure, that modules do not access each other's internals, and that controllers do not use `DbContext` directly; performance tests failing when latency exceeds budgets; dependency checks rejecting vulnerable or forbidden packages; API compatibility checks; code metrics thresholds; and security scans. They run in CI, making architectural rules executable instead of relying on documentation and reviews. Each fitness function should map to an explicit architectural goal, and failures should be actionable.

## Question 061

### Question
How do you prevent architecture erosion?

### Answer
Architecture erosion is the gradual divergence of the implemented system from its intended design, caused by shortcuts, time pressure, and knowledge loss. Prevention combines making the architecture explicit — documenting principles, boundaries, and decisions in ADRs and diagrams kept close to code — with enforcing it automatically through fitness functions, project reference rules, `internal` visibility, and analyzers. Code reviews should include architectural concerns, supported by architects or senior engineers available to teams. Regularly review metrics such as dependency graphs, coupling, and hotspots to detect drift early. Allow the architecture to evolve deliberately: when rules hinder legitimate needs, update the architecture through a decision process instead of tolerating silent violations.

## Question 062

### Question
How do you evaluate third-party libraries?

### Answer
Evaluate libraries on multiple dimensions before adopting them. Functionality and fit: does it solve the problem well without excessive features? Maintenance health: release frequency, open issues and response times, number of maintainers, and backing organization. Popularity and community: downloads, Stack Overflow presence, and documentation quality. Licensing: compatibility with your product, and awareness that licenses can change, as happened with several popular .NET libraries moving to commercial licenses. Security: known vulnerabilities, security policy, and supply-chain practices like signed packages. Technical aspects: performance, allocations, async support, trimming and AOT compatibility, target frameworks, and transitive dependencies. Also consider exit cost: wrapping the library behind your own abstraction may be wise for critical dependencies.

## Question 063

### Question
How do you deal with abandoned dependencies?

### Answer
First assess the impact: does the dependency have known vulnerabilities, block upgrades to newer .NET versions, or have bugs affecting you? Options include replacing it with a maintained alternative or with built-in .NET functionality — for example, `System.Text.Json` instead of older serializers; forking it and maintaining it internally, which transfers maintenance cost to you but keeps control; contributing to or taking over maintenance in the community; or isolating it behind an abstraction to limit its spread and ease later replacement. Track dependency health proactively with tools like Dependabot or Renovate, vulnerability scanning, and periodic reviews, so abandonment is detected early rather than during an emergency upgrade.

## Question 064

### Question
How do you handle supply-chain risk?

### Answer
Software supply-chain risk covers malicious or compromised dependencies, typosquatting, dependency confusion attacks, and vulnerable packages. Mitigations in .NET include enabling NuGet Audit to report known vulnerabilities during restore, using lock files and Central Package Management for reproducible builds, configuring package source mapping so internal package names cannot be resolved from public feeds, requiring signed packages where possible, and limiting dependencies to well-maintained libraries. Automate updates with Dependabot or Renovate, scan container images, generate Software Bills of Materials (SBOMs) with tools like the Microsoft SBOM tool, and sign build artifacts. Secure CI pipelines themselves with least-privilege permissions, pinned action versions, and protected secrets, because build systems are attractive attack targets.

## Question 065

### Question
How do you choose between EF Core and Dapper?

### Answer
EF Core offers high productivity: LINQ queries translated to SQL, change tracking, migrations, relationships, unit of work, and protection against SQL injection, making it ideal for domain-driven applications with complex write logic and standard CRUD. Dapper is a micro-ORM that executes hand-written SQL and maps results to objects with minimal overhead, giving full control over queries for performance-critical reads, complex reporting, and database-specific features. The choice need not be exclusive: many systems use EF Core for writes and simple queries and Dapper or raw SQL via EF Core's `SqlQuery` for optimized reads, following a CQRS split. Consider team SQL skills, query complexity, performance requirements, and maintainability of SQL strings.

## Question 066

### Question
How do you design transaction handling across boundaries?

### Answer
Within a single service and database, keep each business operation in one local transaction, managed by a unit of work at the application layer. Across service or database boundaries, distributed transactions are generally avoided because they couple availability and scale poorly; instead, design for eventual consistency. Use the outbox pattern to publish events atomically with local changes, idempotent consumers with inbox tables to handle duplicates, and sagas with compensating actions for multi-step business processes. Model intermediate states explicitly, such as "payment pending", and design user experiences around them. Where strong consistency across data is truly required, reconsider boundaries: data that must change atomically may belong in the same service.

## Question 067

### Question
How do you handle distributed transactions?

### Answer
Classic distributed transactions use two-phase commit coordinated by a transaction manager, such as MSDTC with `TransactionScope` spanning multiple resources. Modern .NET supports distributed transactions on Windows since .NET 7, but they remain problematic: they require all participants to support the protocol, block resources while waiting for the coordinator, reduce availability because any participant failure blocks the whole transaction, and are unsupported by most cloud databases and message brokers. Instead, modern systems use sagas with compensating actions, the outbox and inbox patterns for reliable messaging, idempotent operations, and reconciliation jobs that detect and fix inconsistencies. When a business process truly requires atomicity across resources, redesigning boundaries is usually better than distributed transactions.

## Question 068

### Question
How do you implement outbox/inbox patterns?

### Answer
For the outbox, the service writes business changes and outgoing messages to an `OutboxMessages` table in the same database transaction, typically by collecting domain events during the unit of work and serializing them in a `SaveChanges` interceptor. A background dispatcher polls unsent messages ordered by creation time, publishes them to the broker, and marks them as sent, using row locking such as `UPDLOCK, READPAST` or `FOR UPDATE SKIP LOCKED` to support multiple instances. For the inbox, consumers record processed message IDs in an `InboxMessages` table with a unique constraint within the same transaction as their business changes, skipping duplicates. MassTransit, NServiceBus, Wolverine, and CAP provide integrated implementations. Clean up old records and monitor dispatcher lag.

## Question 069

### Question
How do you design event schemas?

### Answer
Event schemas are public contracts between services and should be designed deliberately. Name events in the past tense after business facts, such as `OrderShipped`, rather than technical operations. Include metadata in an envelope: event ID for deduplication, event type and version, timestamp, correlation and causation IDs, and source. Decide between thin events, which carry identifiers and require consumers to fetch details, causing coupling and load, and fat events, which carry the state consumers need, increasing payload size and coupling to schema. Avoid leaking internal domain models; use dedicated contract types in a shared contracts package or schema registry. Standards like CloudEvents provide consistent envelopes. Document schemas with AsyncAPI.

## Question 070

### Question
How do you handle event versioning?

### Answer
Prefer backward-compatible evolution: add optional fields with defaults, never remove or rename fields that consumers rely on, and require consumers to ignore unknown fields, so producers and consumers can be deployed independently. For breaking changes, introduce a new event version or type, such as `OrderPlacedV2`, publish both versions during a transition period, and retire the old one when all consumers have migrated. Consumers can use upcasters that transform old versions into the current model, which is especially important in event-sourced systems where historical events must remain readable forever. Schema registries with compatibility checks, as used with Avro or Protobuf, and contract tests in CI prevent accidental breaking changes.

## Question 071

### Question
How do you prevent event-driven systems from becoming opaque?

### Answer
Event-driven systems can become hard to understand because flows are implicit: nobody can easily see which services react to which events or why a process stalled. Countermeasures include distributed tracing across asynchronous boundaries, propagating trace context in message headers so a single trace spans producer and consumers; an event catalog documenting events, producers, consumers, and schemas, for example with AsyncAPI or EventCatalog; orchestrated sagas for complex business processes, where process state is explicit and queryable; monitoring of queue depth, consumer lag, and dead-letter queues; and correlation IDs in logs. Keep choreography for simple reactions, and make business process status visible to support teams through dashboards or process tracking tables.

## Question 072

### Question
How do you design error handling strategy across services?

### Answer
A consistent strategy covers how errors are represented, propagated, and handled. Use a standard format for HTTP errors, such as RFC 9457 Problem Details, with stable machine-readable error codes in addition to human-readable messages, and map exceptions to status codes centrally with exception handling middleware or `IExceptionHandler`. Never leak stack traces or internal details to external clients. Distinguish client errors (4xx), which should not be retried, from server and transient errors (5xx, timeouts), which may be retried with resilience policies. Include correlation IDs in error responses for support. In messaging, define retry, dead-letter, and compensation behavior. Document error contracts in OpenAPI, and ensure errors are logged once at the appropriate level.

## Question 073

### Question
How do you classify exceptions?

### Answer
Classifying exceptions determines how they should be handled. Programming errors — `NullReferenceException`, `ArgumentException`, invalid state — indicate bugs: they should not be caught locally but surface through global handlers, be logged as errors, and be fixed. Expected domain or validation failures, such as insufficient funds or invalid input, are often better modeled as result types or specific domain exceptions mapped to 4xx responses. Transient infrastructure failures — timeouts, network errors, deadlocks, HTTP 503 — are candidates for retries. Permanent infrastructure failures, such as authentication errors or missing resources, should fail fast. Cancellation (`OperationCanceledException`) is normal flow, not an error. This classification drives logging levels, alerting, retries, and client responses.

## Question 074

### Question
How do you define retryable versus non-retryable failures?

### Answer
A failure is retryable when it is likely transient and the operation is safe to repeat. Typically retryable: network timeouts, connection resets, HTTP 408, 429 (respecting `Retry-After`), 502, 503, and 504, database deadlocks and transient connection errors, and broker throttling. Non-retryable: validation errors and other 4xx responses such as 400, 401, 403, 404, and 409, which will fail again, serialization errors, and business rule violations. HTTP 500 is ambiguous and should be retried only for idempotent operations, cautiously. Safety also matters: non-idempotent operations, such as creating payments without idempotency keys, must not be retried automatically after ambiguous failures like timeouts. Encode these rules in Polly predicates and `ShouldHandle` configurations.

## Question 075

### Question
How do you prevent retry storms?

### Answer
Retry storms occur when many clients retry simultaneously against a struggling service, multiplying load and preventing recovery; retries at multiple layers multiply attempts exponentially, for example three retries in each of three layers produce 27 calls. Prevention includes exponential backoff with jitter to spread retries over time, limiting retries to one layer, typically closest to the failing dependency, retry budgets that cap retries as a percentage of normal traffic, circuit breakers that stop calling failing dependencies, respecting `Retry-After` headers, and server-side load shedding with 429 or 503 responses so clients back off. Timeouts must be coordinated so retries fit within caller deadlines. Monitor retry rates as a key health indicator.

## Question 076

### Question
How do you design cancellation and timeout policies?

### Answer
Every operation that waits on I/O should be bounded by a timeout and cancellable. Define end-to-end deadlines per request based on SLOs, and derive shorter timeouts for downstream calls so the total, including retries, fits within the caller's budget. Propagate `CancellationToken` through all layers, from `HttpContext.RequestAborted` in ASP.NET Core down to database and HTTP calls, so work stops when clients disconnect or deadlines expire. Use linked token sources to combine request cancellation with operation-specific timeouts, and configure resilience pipelines with per-attempt and total timeouts. Avoid infinite defaults, such as `HttpClient`'s 100-second timeout for latency-sensitive paths. Handle cancellation as a normal outcome rather than an error, and ensure cleanup of partial work.

## Question 077

### Question
How do you design high-throughput APIs in ASP.NET Core?

### Answer
High-throughput APIs avoid blocking and minimize per-request work. Keep the entire request path asynchronous, with no sync-over-async calls, and use pooled connections, `IHttpClientFactory`, and `DbContext` pooling. Reduce allocations by streaming request and response bodies, using `System.Text.Json` source generation, `Span<T>`, and pooled buffers in hot paths, and avoid buffering large payloads in memory. Choose efficient data access with projections and no-tracking queries, plus caching with output caching or `HybridCache`. Consider minimal APIs and Native AOT for lower overhead and faster startup. Enable response compression where CPU allows, HTTP/2 or HTTP/3, and rate limiting to protect the service. Validate with load tests and profiling under realistic traffic, and scale horizontally with stateless instances.

## Question 078

### Question
How do you reduce allocations in hot paths?

### Answer
First identify hot paths and measure allocations with BenchmarkDotNet's memory diagnoser, profilers, or `dotnet-counters`. Common techniques include using `Span<T>` and `ReadOnlySpan<char>` for slicing and parsing instead of `Substring` and `Split`; `stackalloc` for small temporary buffers; `ArrayPool<T>` and `ObjectPool<T>` for reusable buffers and objects; avoiding LINQ, closures, and boxing in tight loops, using `static` lambdas and struct-based generic code; caching frequently used objects such as delegates, `JsonSerializerOptions`, and compiled regular expressions; using `StringBuilder` or interpolated string handlers; preferring structs for small, short-lived data; returning `ValueTask` for frequently synchronous async methods; and using source generators instead of reflection. Re-measure after each change.

## Question 079

### Question
How do you use Span<T> safely in public APIs?

### Answer
Use `ReadOnlySpan<T>` parameters for inputs the method only reads, which accept arrays, strings, stack memory, and slices without allocations, and `Span<T>` for output buffers the caller provides, following the `TryFormat(Span<char> destination, out int written)` pattern that reports success instead of allocating. Never return spans referencing memory whose lifetime the caller cannot control, such as pooled buffers that will be returned. Because spans cannot cross `await`, async APIs should accept `Memory<T>` or `ReadOnlyMemory<T>` instead. Offer convenient overloads taking arrays or strings for usability. Document whether the method keeps references, which spans cannot, but `Memory<T>` can. Use the `scoped` keyword to restrict lifetimes where needed, and test with various memory sources.

## Question 080

### Question
How do you decide whether unsafe code is justified?

### Answer
Unsafe code is justified only when measurable benefits outweigh its risks: memory corruption, security vulnerabilities, and harder maintenance. Valid cases include interop with native APIs that require pointers, performance-critical code where profiling proves that safe alternatives — `Span<T>`, `MemoryMarshal`, `Unsafe` helpers, SIMD through `Vector<T>` and hardware intrinsics — are insufficient, and low-level infrastructure libraries. Before using it, benchmark the safe version, because modern JIT optimizations often eliminate bounds checks and close the gap. If justified, isolate unsafe code in small, well-documented components with a safe public API, validate all inputs at the boundary, cover it with extensive tests including fuzzing and edge cases, and require expert review for every change.

## Question 081

### Question
How do you review unsafe code?

### Answer
Reviewing unsafe code requires examining memory safety assumptions explicitly. Check bounds: every pointer access and arithmetic operation must stay within allocated memory, with lengths validated at the boundary. Check lifetimes: pointers to managed memory must only be used while pinned, and pointers to stack memory must not escape. Check alignment and type layout, especially when reinterpreting memory with `Unsafe.As` or pointer casts, and verify `StructLayout` for interop structs. Look for integer overflow in size calculations, uninitialized memory exposure, especially with `SkipLocalsInit` and `ArrayPool` buffers, thread safety of shared native resources, and correct freeing of native memory exactly once. Require tests covering edge cases and run them under stress, and consider fuzzing for parsers.

## Question 082

### Question
How do you design interop with native libraries?

### Answer
Use P/Invoke with `[LibraryImport]` (since .NET 7), which generates marshalling code at compile time, improving performance and supporting Native AOT, instead of runtime-marshalled `[DllImport]`. Design a thin, safe wrapper: expose idiomatic .NET APIs while keeping raw native signatures internal. Wrap native handles in `SafeHandle` subclasses to guarantee release even on exceptions, prefer blittable types to avoid marshalling costs, pass buffers as `Span<T>`, and handle strings with explicit encodings. Consider calling conventions, 32- versus 64-bit differences, and platform-specific library names resolved with `NativeLibrary`. Native callbacks into managed code require keeping delegates alive or using `UnmanagedCallersOnly` function pointers. For C++ libraries, a C API layer simplifies interop considerably.

## Question 083

### Question
How do you handle COM interop in legacy systems?

### Answer
COM interop remains common in legacy Windows systems, such as Office automation, older line-of-business components, and hardware SDKs. In modern .NET on Windows, COM is supported through runtime callable wrappers generated from type libraries, or through the `ComWrappers` API and source-generated COM interop (`[GeneratedComInterface]`) introduced in .NET 8, which supports trimming and AOT. Key concerns include threading models — many COM components require STA threads, so calls from thread pool threads may fail or marshal unexpectedly — releasing COM objects deterministically with `Marshal.ReleaseComObject` or `FinalReleaseComObject` for components holding external resources like Excel processes, error handling through `HRESULT` translation, and registration and deployment of COM servers. Isolate COM usage behind adapters to limit its spread.

## Question 084

### Question
How do you handle UI threading in desktop applications?

### Answer
WPF and WinForms controls have thread affinity: they may only be accessed from the UI thread that created them, otherwise exceptions occur. Long-running work on the UI thread freezes the interface, so it must be moved off it: I/O-bound operations use `async`/`await`, which frees the UI thread during waits and resumes on it afterwards thanks to the synchronization context, while CPU-bound work runs via `Task.Run`. Updating UI from background threads requires `Dispatcher.InvokeAsync` in WPF or `Control.BeginInvoke` in WinForms, or reporting through `IProgress<T>`, which marshals automatically. Avoid blocking calls like `.Result` on the UI thread, which can deadlock. In MVVM, view models raise property changes that WPF marshals for simple properties.

## Question 085

### Question
How do you design MVVM applications at scale?

### Answer
At scale, MVVM applications need clear structure beyond views and view models. Use dependency injection with `Microsoft.Extensions.Hosting` to compose services and view models, navigation services abstracting window and page transitions, and messaging or event aggregators for loosely coupled communication between view models. CommunityToolkit.Mvvm reduces boilerplate with source-generated `[ObservableProperty]` and `[RelayCommand]`, and supports async commands with cancellation. Keep view models free of UI types to make them unit-testable, put business logic in services rather than view models, and organize code by feature modules. Manage view model lifetimes and subscriptions explicitly to avoid leaks. Performance considerations include UI virtualization for large lists and avoiding excessive property change notifications.

## Question 086

### Question
How do you prevent memory leaks in WPF?

### Answer
Common WPF leak sources include event handlers subscribed to long-lived objects — application-wide events, static events, or services — from views or view models that are never unsubscribed; data binding to objects that do not implement `INotifyPropertyChanged`, which can cause WPF to hold strong references through `PropertyDescriptor`; `DispatcherTimer` instances not stopped; static references to views; and commands or messengers holding strong references. Preventions include unsubscribing in `Unloaded` handlers or `Dispose` methods, using weak events (`WeakEventManager`) and weak messengers, implementing `INotifyPropertyChanged` on all bound objects, binding to `ObservableCollection` correctly, and explicitly cleaning up view models when navigating away. Memory profilers like dotMemory help identify retention paths.

## Question 087

### Question
How do you handle long-running operations in UI apps?

### Answer
Long-running operations must not block the UI thread. Run them asynchronously with `async`/`await` for I/O and `Task.Run` for CPU-bound work, keeping the UI responsive. Provide feedback: progress indicators with `IProgress<T>` reporting percentage or status, busy states that disable conflicting actions, and the ability to cancel through `CancellationTokenSource` tied to a Cancel button. Handle errors gracefully with user-friendly messages and logging. Prevent re-entrancy, such as double-clicking a button starting two operations, by disabling commands during execution; async relay commands in MVVM toolkits do this automatically. For very long tasks, consider background processing that survives navigation, notifications when complete, and persisting progress so work can resume after application restarts.

## Question 088

### Question
How do you design plugin systems in .NET?

### Answer
A plugin system defines a stable contract assembly containing interfaces and data types that both the host and plugins reference, versioned carefully because breaking it breaks all plugins. The host discovers plugins from a directory or manifest, loads their assemblies, finds implementations of the contract interfaces through reflection or explicit entry points, and registers them, often with dependency injection. Each plugin should be loaded in its own `AssemblyLoadContext` so it can bring its own dependency versions without conflicts, while sharing the contract assembly with the host. Consider security, since plugins run with full trust in-process, configuration, lifecycle events, error isolation, and unloading. Alternatives include out-of-process plugins over IPC, or scripting.

## Question 089

### Question
How do you handle dynamic loading of assemblies?

### Answer
In modern .NET, dynamic loading uses `AssemblyLoadContext`, replacing .NET Framework's AppDomains. Create a custom context per plugin with `AssemblyDependencyResolver`, which resolves the plugin's dependencies from its `.deps.json` file, and override `Load` so shared contract assemblies come from the default context, ensuring type identity — otherwise, the same interface loaded twice is treated as two different types and casts fail. Collectible contexts (`isCollectible: true`) allow unloading, but only when no references to types, instances, delegates, or threads from the context remain, which requires careful design and verification with weak references. Dynamic loading is incompatible with Native AOT and trimming, and loading untrusted assemblies is a security risk, since they run with the host's permissions.

## Question 090

### Question
How do you isolate plugins?

### Answer
Isolation levels vary in strength and cost. `AssemblyLoadContext` provides dependency isolation, letting plugins use different versions of libraries, but no security or fault isolation: a plugin can crash the process, leak memory, or access anything the host can, because .NET Core no longer supports Code Access Security or AppDomain sandboxing. For fault and security isolation, run plugins in separate processes, communicating over gRPC, named pipes, or other IPC, and apply operating system security — restricted user accounts, containers, or sandboxes; a crashing plugin then cannot bring down the host, and it can be restarted. WebAssembly runtimes offer another sandboxing option. Choose based on trust: first-party plugins may run in-process, third-party plugins out-of-process.

## Question 091

### Question
How do you approach cross-platform .NET development?

### Answer
Modern .NET runs on Windows, Linux, and macOS, but code must avoid platform assumptions. Use `Path.Combine` and `Path.DirectorySeparatorChar` instead of hard-coded backslashes, be aware of case-sensitive file systems on Linux, use `Environment.NewLine` and handle line endings, avoid Windows-specific APIs such as the registry, WMI, or `System.Drawing` on non-Windows platforms — the platform compatibility analyzer flags them — and guard platform-specific code with `OperatingSystem.IsWindows()`. Consider time zone IDs, which differ between Windows and IANA formats, though .NET now converts them, and culture data from ICU on Linux. Test in CI on all target platforms, typically including Linux containers, and use runtime identifiers for platform-specific native dependencies.

## Question 092

### Question
How do you evaluate cloud-native readiness?

### Answer
Cloud-native readiness assesses whether an application can run reliably and efficiently in elastic, containerized environments. Criteria include statelessness, with session and file data externalized so instances can scale and be replaced; configuration from environment variables and secret stores rather than local files; fast startup and graceful shutdown handling `SIGTERM`; health checks for liveness and readiness; structured logs to standard output and OpenTelemetry instrumentation; resilience to transient failures with retries, timeouts, and circuit breakers; containerization with small, secure images built through the .NET SDK container support; horizontal scalability without shared local state or singleton assumptions; and automated CI/CD with infrastructure as code. The twelve-factor app methodology provides a useful checklist.

## Question 093

### Question
How do you define technical debt?

### Answer
Technical debt is the accumulated cost of design and implementation choices that make future changes harder, slower, or riskier than necessary. Like financial debt, it can be taken on deliberately to ship faster, with a plan to repay, or accumulate inadvertently through lack of knowledge, changing requirements, or neglect. Examples include missing tests, outdated frameworks and dependencies, duplicated code, tangled dependencies, unclear boundaries, manual deployment steps, and workarounds that became permanent. The "interest" is paid in slower feature delivery, more bugs, and higher onboarding costs. Not all imperfect code is debt: code that rarely changes and works correctly may never need improvement. Debt should be made visible, quantified where possible, and managed intentionally.

## Question 094

### Question
How do you prioritize technical debt?

### Answer
Prioritize debt by its impact on business outcomes rather than by how much it offends engineers. Consider interest rate — how much it slows current work or causes incidents — measured through code churn, defect density, and lead time in affected areas; risk, such as security vulnerabilities, unsupported runtimes like .NET versions nearing end of support, or single points of knowledge; and alignment with upcoming work, since debt in areas about to change is cheapest to address alongside features. Hotspot analysis combining change frequency and complexity identifies high-value targets. Maintain a visible debt backlog, allocate a consistent share of capacity, and frame proposals in business terms: faster delivery, reduced outages, lower costs, or compliance.

## Question 095

### Question
How do you communicate architecture trade-offs to management?

### Answer
Translate technical options into business terms: cost, time to market, risk, scalability, and user impact. Present a small number of realistic options with their trade-offs rather than a single recommendation without alternatives, and be explicit about uncertainty and assumptions. Use concrete scenarios and numbers where possible, such as "option A ships in six weeks but limits us to roughly 10,000 tenants; option B takes three months but scales tenfold". Visualizations and short decision documents help, and ADRs record decisions and reasoning for future reference. Connect technical debt and investments to measurable outcomes like incident rates or delivery speed. Listen to business priorities, because the best technical solution may not be the right business choice.

## Question 096

### Question
How do you evaluate a Senior C# engineer in an interview?

### Answer
Evaluate depth, judgment, and communication rather than trivia. Use discussions of real systems the candidate built: ask about architecture decisions, trade-offs they made, what failed, and what they would change. System design exercises reveal how they handle requirements, boundaries, data, scalability, and failure modes. Technical deep dives probe understanding of async internals, memory and GC, concurrency, EF Core behavior, and performance diagnosis, including how they would investigate a production problem. Code review exercises show attention to correctness, security, and maintainability, and how they give feedback. Assess collaboration and mentoring through behavioral questions. Strong seniors explain reasoning clearly, acknowledge uncertainty, and consider operational and business consequences, not just code.

## Question 097

### Question
How do you distinguish deep .NET knowledge from framework familiarity?

### Answer
Framework familiarity means knowing how to use APIs — configuring ASP.NET Core, writing EF Core queries, applying attributes — which can be learned from documentation. Deep knowledge means understanding why things work and what happens underneath: how `async`/`await` compiles to state machines and interacts with synchronization contexts and the thread pool, how the GC's generations and LOH affect latency, why struct copies and boxing occur, how EF Core translates queries and tracks changes, what DI lifetimes imply for concurrency, and how JIT optimizations like devirtualization work. Probe with "why" and "what happens if" questions, debugging scenarios such as diagnosing deadlocks or memory growth, and performance trade-offs. Deep knowledge shows in diagnosing unfamiliar problems systematically.

## Question 098

### Question
Where should C# not be used?

### Answer
C# is versatile, but other tools fit some domains better. Hard real-time and very resource-constrained embedded systems, such as microcontrollers, favor C, C++, or Rust because of deterministic memory management and tiny footprints, although .NET nanoFramework and Meadow exist for some devices. Operating system kernels and drivers need native languages. Browser front-end development is dominated by JavaScript and TypeScript ecosystems, although Blazor offers a C# option. Data science and machine learning research center on Python, despite ML.NET. Small scripting and glue tasks may be simpler in shell or Python, though `dotnet run app.cs` in .NET 10 makes C# scripting more practical. Team expertise and ecosystem libraries often matter more than language capabilities.

## Question 099

### Question
What are the main risks of adopting the latest .NET features too early?

### Answer
Adopting new features immediately can bring risks. Preview features may change or be removed before release, and even released features can have bugs, performance regressions, or immature tooling and analyzer support. Third-party libraries, hosting platforms, and cloud services may not support new runtime versions yet. Standard-term support releases have shorter support windows — 24 months for odd-numbered versions since .NET 9 — forcing faster upgrades than LTS releases. Team members may be unfamiliar with new syntax, reducing readability, and overusing novel features can make code harder to maintain. Mitigate by evaluating features in prototypes, following the LTS cadence for production systems unless benefits justify otherwise, and adopting language features through agreed guidelines.

## Question 100

### Question
How do you build a long-term technical roadmap for a .NET product?

### Answer
Start from business strategy: expected growth, new markets, customer requirements, compliance obligations, and product direction, then assess the current state of architecture, technical debt, team skills, and operational maturity. Align runtime upgrades with the .NET release cadence, planning moves to each LTS version before support ends. Define themes such as scalability, security, observability, developer productivity, and modernization of legacy components, each with measurable goals and milestones, sequenced to deliver value incrementally rather than in large rewrites. Include capacity for research and experimentation with promising technologies. Communicate the roadmap to stakeholders in business terms, review it quarterly against results and changing priorities, and keep it flexible enough to absorb new information.
