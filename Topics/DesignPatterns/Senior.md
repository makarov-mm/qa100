# Design Patterns Senior Interview Questions

Use patterns as design vocabulary across teams and systems, judge their cost, and guide architecture-level decisions.

## Question 001

### Question
How do you decide whether to introduce a pattern into a shared codebase?

### Answer
Name the change it makes cheaper, the evidence that this change happens, and the cost in indirection and onboarding. Prototype on one module, review it with the team, and document the convention. A pattern that only one person understands is a liability.

## Question 002

### Question
How do patterns differ at the code, application, and system levels?

### Answer
Code-level patterns such as Strategy organize classes. Application patterns such as Repository, Unit of Work, and MVVM structure a single application. System patterns such as Saga, CQRS, Circuit Breaker, and Sidecar coordinate distributed components. The same intent, such as decoupling, appears at each level with different costs.

## Question 003

### Question
What patterns help make a distributed system resilient, and how do they interact?

### Answer
Timeouts, retries with backoff, circuit breakers, bulkheads, fallbacks, and load shedding. They must be tuned together: retries inside a circuit breaker should not multiply load, and timeouts must be shorter than callers' deadlines. Test them with fault injection rather than assuming they work.

## Question 004

### Question
What is the Sidecar pattern?

### Answer
A helper process deployed alongside an application instance, sharing its lifecycle and network namespace, providing capabilities such as proxying, TLS, or log shipping. Service meshes use sidecar proxies like Envoy. It adds resource overhead and latency per hop, so newer meshes also offer node-level or sidecarless modes.

## Question 005

### Question
What is the Backends for Frontends pattern?

### Answer
Each client type, such as web or mobile, gets its own backend API tailored to its needs, aggregating downstream services. It avoids one general API full of client-specific compromises. Owning teams must avoid duplicating business logic across BFFs.

## Question 006

### Question
What is the API Gateway pattern, and what should not live in it?

### Answer
A single entry point handling routing, authentication, rate limiting, and TLS termination for many services. Business logic and orchestration of domain workflows should not live there, because the gateway becomes a bottleneck and a coupling point for all teams.

## Question 007

### Question
How do you evaluate event sourcing for a domain?

### Answer
Consider whether the history of changes is a business requirement, for example auditing, temporal queries, or rebuilding projections. Weigh this against event schema evolution, snapshotting, eventual consistency, and team experience. Apply it to the bounded contexts that need it, not the whole system.

## Question 008

### Question
How do you handle versioning of events and messages?

### Answer
Prefer additive, backward-compatible changes and tolerant readers that ignore unknown fields. For breaking changes, publish a new event type or version and support both until consumers migrate; upcasters can transform old stored events. Schema registries enforce compatibility rules.

## Question 009

### Question
What is the Competing Consumers pattern, and what are its pitfalls?

### Answer
Multiple consumers read from one queue to scale processing. Message order is no longer guaranteed across consumers, so ordering-sensitive work needs partitioning by key. Poison messages need dead-letter handling so they do not block or repeatedly crash consumers.

## Question 010

### Question
How do you choose between orchestration and choreography for workflows?

### Answer
Orchestration centralizes the workflow logic in one coordinator, which makes it visible, testable, and easier to change, but creates a dependency hub. Choreography distributes logic through events, reducing coupling but making end-to-end flow harder to see. Many systems orchestrate within a domain and choreograph across domains.

## Question 011

### Question
What patterns help evolve a monolith toward modules or services?

### Answer
Modular monolith boundaries first, then Strangler Fig routing, Anti-Corruption Layers, Branch by Abstraction, and database-per-module separation. Extract services only where independent deployment or scaling pays off. Measure coupling, such as cross-module calls and shared tables, to choose extraction order.

## Question 012

### Question
What is Branch by Abstraction?

### Answer
Introduce an abstraction over the component to be replaced, migrate callers to it, build the new implementation behind it, switch over gradually with toggles, and remove the old implementation. It allows large changes on the main branch without long-lived feature branches.

## Question 013

### Question
How do feature toggles relate to design patterns, and what are their risks?

### Answer
Toggles often select a Strategy implementation at runtime. They enable trunk-based development, canary releases, and kill switches. Risks include combinatorial testing, forgotten toggles accumulating as debt, and configuration errors in production. Give each toggle an owner and expiry date.

## Question 014

### Question
How do you prevent pattern cargo-culting in a team?

### Answer
Explain the problem behind each pattern in design reviews, keep architecture decision records with context and consequences, and remove patterns that no longer pay off. Encourage simple solutions and require a concrete scenario before adding abstraction layers.

## Question 015

### Question
What is the Cell-based architecture pattern?

### Answer
The system is divided into independent cells, each a complete copy of the stack serving a subset of customers, with a thin routing layer. Failures and bad deployments are contained to one cell. Costs include duplicated infrastructure and the complexity of cell assignment and migration.

## Question 016

### Question
What is the Leader Election pattern, and when is it necessary?

### Answer
One instance among replicas is chosen to perform singleton work such as scheduling, using a lease in a consensus store like etcd, ZooKeeper, or a database lock. Leases must expire, and the leader must stop work if it cannot renew, otherwise two leaders may act. Fencing tokens protect downstream resources.

## Question 017

### Question
How do the Throttling and Load Shedding patterns differ?

### Answer
Throttling limits clients to agreed rates, usually returning HTTP 429 with retry hints. Load shedding drops or degrades work when the system itself is overloaded, prioritizing critical requests. Both protect availability; shedding should reject early, before expensive work is done.

## Question 018

### Question
What is the Cache-Aside pattern, and what consistency issues does it have?

### Answer
The application reads from the cache, falls back to the database on a miss, and populates the cache. On writes it updates the database and invalidates the cache. Races between a stale read repopulating and an invalidation can leave old data, so use short TTLs, versioned keys, or delayed double deletes.

## Question 019

### Question
How does the Reactor pattern underpin high-performance servers?

### Answer
A single event loop waits for I/O readiness using `epoll`, `kqueue`, or IOCP completions and dispatches handlers without blocking threads. Node.js, Netty, and Nginx use it. Handlers must not block; CPU-heavy work goes to worker pools. Proactor is the completion-based variant.

## Question 020

### Question
What design patterns are common in game and simulation engines?

### Answer
Game loop with fixed time steps, entity-component-system for data-oriented composition, object pools, spatial partitioning, double buffering, command queues for rendering, and observer or event systems. ECS favors cache-friendly iteration over component arrays instead of deep class hierarchies.

## Question 021

### Question
How do you document architectural patterns used in a system?

### Answer
Use architecture decision records describing context, options, decision, and consequences, and diagrams at the right level, such as the C4 model. Link the decisions to code conventions and examples. Revisit records when assumptions change rather than letting them silently rot.

## Question 022

### Question
When would you replace an object-oriented pattern with a functional approach?

### Answer
When behavior is stateless and composition of functions expresses it more directly, for example validation pipelines, data transformations, and immutable state reducers. Functional designs simplify reasoning and concurrency, but heavy use in teams unfamiliar with them can reduce readability.

## Question 023

### Question
What patterns help with multi-tenancy in application code?

### Answer
A tenant context resolved early in the pipeline, tenant-aware repositories or global query filters, per-tenant configuration via the Options pattern, and strategy selection for tenant-specific behavior. Enforce isolation at the lowest feasible layer, such as row-level security, so a forgotten filter cannot leak data.

## Question 024

### Question
How do you balance consistency of patterns across many teams with team autonomy?

### Answer
Standardize interfaces that cross team boundaries, such as API style, event formats, observability, and security, and let teams choose internal patterns. Provide paved-road templates and libraries that make the recommended way the easiest one. Review exceptions instead of forbidding them.

## Question 025

### Question
What would you look for when reviewing a design proposal full of patterns?

### Answer
Whether each pattern maps to a stated requirement or risk, whether simpler alternatives were considered, how the design handles failure, how it will be tested and operated, and what it costs to change later. Ask the author to walk through a concrete change scenario using the design.
