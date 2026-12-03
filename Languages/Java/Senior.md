# Java Senior Interview Questions

Make architecture and runtime decisions for Java systems, lead upgrades and performance work, and keep large codebases healthy.

## Question 001

### Question
How do you plan a major Java version upgrade for a large system?

### Answer
Inventory dependencies and their supported Java versions, upgrade build tools and frameworks first, run tests on the new JDK in CI in parallel, address removed APIs and stronger encapsulation, then roll out service by service with monitoring of GC and performance. Target LTS releases.

## Question 002

### Question
How do you decide between Spring Boot, Quarkus, and Micronaut?

### Answer
Spring Boot has the largest ecosystem and team familiarity. Quarkus and Micronaut do more work at build time, giving faster startup and lower memory, and support GraalVM native images well. Choose based on deployment model, such as serverless or many small containers, team skills, and library needs.

## Question 003

### Question
What are GraalVM native images, and what are their trade-offs?

### Answer
Ahead-of-time compiled executables with fast startup and low memory use. They require closed-world assumptions, so reflection, dynamic proxies, and resources must be configured. Peak throughput can be lower than a warmed-up JIT, and builds are slow. Project Leyden and CRaC offer alternative startup improvements.

## Question 004

### Question
How do you approach tuning GC for a latency-sensitive service?

### Answer
Define latency targets, enable GC logging, measure allocation rate and pause distribution, then try a low-pause collector like ZGC (generational since Java 21). Often the best fix is reducing allocation in hot paths rather than flag tuning. Change one parameter at a time under realistic load.

## Question 005

### Question
How do you design a modular architecture in a large Java monolith?

### Answer
Split by business capability into modules with explicit APIs, enforce boundaries with JPMS, Gradle/Maven module dependencies, or ArchUnit tests, and avoid shared database tables across modules. Spring Modulith provides tooling for this. It keeps the option of extracting services later.

## Question 006

### Question
How do you migrate a service to virtual threads safely?

### Answer
Upgrade to Java 21+ (24+ avoids most pinning), enable virtual threads in the framework, and review code for `ThreadLocal`-heavy patterns, long synchronized sections around I/O, and connection pool sizes that now become the bottleneck. Load test, watching pinning events in JFR and downstream resource limits.

## Question 007

### Question
What are common causes of latency spikes in Java services?

### Answer
GC pauses, safepoint pauses, JIT deoptimization, lock contention, connection pool exhaustion, slow downstream calls without timeouts, DNS resolution, and CPU throttling in containers. Correlate spikes with GC logs, JFR events, and distributed traces.

## Question 008

### Question
How do you handle backward compatibility of a public Java library API?

### Answer
Follow semantic versioning, avoid exposing internal types, prefer interfaces and factory methods, deprecate with clear replacements before removal, and check binary compatibility with tools like japicmp or Revapi in CI. Use JPMS or package naming conventions to hide internals.

## Question 009

### Question
How do you manage dependency conflicts in large Java projects?

### Answer
Use BOMs to align versions, dependency locking for reproducibility, and enforcer rules to ban duplicate classes and convergence problems. Shade or relocate conflicting dependencies in libraries when necessary. Regularly update dependencies to avoid painful jumps.

## Question 010

### Question
How would you design observability for Java microservices?

### Answer
Use OpenTelemetry for traces, metrics via Micrometer exported to Prometheus or OTLP, structured logs with trace IDs, and JVM metrics such as heap, GC, and thread pools. Enable JFR continuous recording for on-demand diagnostics. Define SLOs on user-facing endpoints.

## Question 011

### Question
How do you approach Java security in enterprise applications?

### Answer
Keep the JDK and dependencies patched, scan dependencies with OWASP Dependency-Check or Snyk, avoid unsafe deserialization of untrusted data, use parameterized queries, configure Spring Security properly, manage secrets externally, and enable TLS everywhere. The Log4Shell incident showed how one library can expose many systems.

## Question 012

### Question
What lessons did Log4Shell teach about Java dependency management?

### Answer
A widely used logging library had a feature that performed JNDI lookups from logged strings, enabling remote code execution. Organizations needed an inventory of transitive dependencies, fast patching, and defense in depth such as egress restrictions. SBOMs and automated updates became priorities.

## Question 013

### Question
How do you design for high throughput in a Java data pipeline?

### Answer
Batch I/O, minimize allocations and object churn, use primitive-specialized collections where needed, keep data in compact formats, parallelize by partition, apply backpressure, and profile both CPU and allocation. Kafka consumers should commit offsets after processing and handle rebalances.

## Question 014

### Question
When is reactive programming worth its complexity in Java?

### Answer
When you need streaming with backpressure, composition of many asynchronous sources, or must run on non-blocking stacks like Netty with few threads. For request-response services calling blocking APIs, virtual threads offer similar scalability with simpler code and better debuggability.

## Question 015

### Question
How do you ensure transactional consistency between a Java service's database and messaging?

### Answer
Use the transactional outbox pattern with a relay or CDC tool like Debezium, rather than distributed XA transactions. Make consumers idempotent. Spring's `@TransactionalEventListener` can trigger after commit, but it does not guarantee delivery if the process crashes.

## Question 016

### Question
How do you approach a performance regression found in production?

### Answer
Compare metrics and profiles between versions, capture JFR recordings or flame graphs from both, look at GC and allocation changes, and bisect changes if needed. Add a performance test or benchmark that would have caught it.

## Question 017

### Question
How do you set up coding standards and quality gates for Java teams?

### Answer
Automate formatting with Spotless or google-java-format, static analysis with Error Prone, SpotBugs, or SonarQube, architecture rules with ArchUnit, and tests with coverage reports. Focus gates on serious issues to avoid alert fatigue, and review rule effectiveness periodically.

## Question 018

### Question
What JVM flags or settings should every production service review?

### Answer
Heap sizing relative to container limits, GC choice and logging (`-Xlog:gc*`), heap dump on OOM, exit on OOM so the orchestrator restarts the pod, JFR settings, and the active processor count in containers. Keep flags minimal and documented.

## Question 019

### Question
How do you design a Java service for graceful shutdown?

### Answer
Stop accepting new requests, fail readiness checks, finish in-flight requests with a timeout, drain message consumers and commit offsets, close connection pools, and flush telemetry. Spring Boot supports `server.shutdown=graceful` with a configurable timeout.

## Question 020

### Question
How do you approach caching in Java services?

### Answer
Use Caffeine for local caches with size limits and expiry, and Redis or similar for shared caches. Define invalidation rules, avoid caching mutable objects without copies, protect against stampedes with refresh-ahead or single-flight loading, and monitor hit ratios.

## Question 021

### Question
How do you evaluate Kotlin adoption in a Java codebase?

### Answer
Kotlin interoperates with Java, adds null safety, data classes, and coroutines, and many teams adopt it incrementally. Costs include build time, tooling, mixed-language complexity, and training. Modern Java has closed part of the gap with records and pattern matching.

## Question 022

### Question
How would you mentor a team transitioning from Java 8 style code?

### Answer
Introduce modern features gradually with examples in code reviews: records for DTOs, `var` for readability, switch expressions, pattern matching, streams where clearer, and virtual threads for concurrency. Update style guides and static analysis rules so new code follows modern idioms.

## Question 023

### Question
How do you design a multi-tenant Spring application?

### Answer
Resolve tenant context from authentication early, propagate it through the request, apply tenant filters in data access via Hibernate filters or row-level security, separate caches per tenant, and include tenant ID in logs and metrics. Test cross-tenant access explicitly.

## Question 024

### Question
What is CRaC, and when is it useful?

### Answer
Coordinated Restore at Checkpoint snapshots a warmed-up JVM and restores it later, giving startup in milliseconds while keeping JIT-optimized code. It suits serverless and scale-to-zero services. Applications must close and reopen resources like sockets around checkpoints.

## Question 025

### Question
What does a healthy long-lived Java codebase look like to you?

### Answer
Up-to-date JDK and dependencies, clear module boundaries, fast reliable tests, consistent style enforced by tools, good observability, documented architecture decisions, and little dead code. Teams can make changes quickly without fear of breaking unrelated features.
