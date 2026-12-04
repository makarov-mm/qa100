# Elixir — Senior

## Question 001

### Question
When might one GenServer become a bottleneck for a numerical simulation?

### Answer
A single process handles its callbacks sequentially. Measure queue growth and step latency, then partition independent work while keeping the tick boundary explicit.

## Question 002

### Question
When is Elixir a good choice for a product?

### Answer
For real-time web applications, high-concurrency APIs, messaging, IoT backends, and systems needing fault tolerance with a small team. Phoenix and LiveView give high productivity. For CPU-heavy numerics, plan native or Nx-based components.

## Question 003

### Question
How do you structure a large Elixir codebase?

### Answer
Organize by domain contexts with clear public APIs, use umbrella projects or separate applications only when boundaries need enforcement, keep processes in infrastructure layers, and use Boundary or similar tools to check dependencies.

## Question 004

### Question
How do you design a supervision strategy for a real-time simulation service?

### Answer
Supervise per-simulation processes under a DynamicSupervisor, keep a registry of running simulations, persist snapshots for recovery, isolate client connections from simulation processes, and define what happens to clients when a simulation restarts.

## Question 005

### Question
How do you scale simulation workloads across nodes?

### Answer
Assign simulations to nodes by consistent hashing or a placement process, keep each simulation's tick loop on one node, use distributed PubSub for updates, and handle rebalancing and node failure with snapshots.

## Question 006

### Question
How do you guarantee consistent tick boundaries in a distributed simulation?

### Answer
Make one process authoritative for each simulation's tick, include tick numbers in messages, collect inputs for a tick before advancing, and define how late inputs are handled. Avoid sharing mutable state across processes.

## Question 007

### Question
How do you evaluate whether to use LiveView or a JavaScript front end?

### Answer
LiveView suits server-driven interactive UIs with low latency to the server and small teams. Highly interactive client-side experiences, offline support, or heavy client rendering such as WebGL suit JavaScript front ends, possibly combined with LiveView hooks.

## Question 008

### Question
How do you approach performance tuning in Phoenix applications?

### Answer
Measure with telemetry and load tests, optimize database queries and preloads, cache with ETS, reduce LiveView assign sizes and use streams for large lists, and check BEAM metrics for scheduler and memory pressure.

## Question 009

### Question
How do you handle multi-tenancy in Elixir applications?

### Answer
Use tenant scoping in Ecto queries via composable query functions or prefixes for schema-per-tenant designs, include tenant context in processes and PubSub topics, and test isolation explicitly.

## Question 010

### Question
How do you manage data consistency across processes and the database?

### Answer
Treat the database as the source of truth for durable state, use transactions for multi-step updates, keep process state as a cache or coordinator, and design recovery to reload from storage after crashes.

## Question 011

### Question
How do you plan for zero-downtime deployments?

### Answer
Use rolling deploys of releases with backward-compatible migrations and message formats, drain connections gracefully, and let LiveView and channels reconnect automatically. Hot code upgrades are possible but rarely worth the complexity.

## Question 012

### Question
How do you secure Phoenix applications?

### Answer
Use built-in CSRF protection, secure session cookies, parameterized Ecto queries, changesets to restrict fields, authorization checks in contexts, Content Security Policy, and tools like Sobelow for security scanning.

## Question 013

### Question
How do you approach observability for BEAM-based production systems?

### Answer
Combine telemetry metrics, OpenTelemetry traces, structured logs with request IDs, and VM metrics like run queues and memory. Provide runbooks for remote console diagnostics and alert on mailbox growth.

## Question 014

### Question
How do you integrate Elixir services with other languages?

### Answer
Expose HTTP or gRPC APIs, use message brokers via Broadway, or run native code through ports or NIFs. Keep contracts language-neutral and versioned.

## Question 015

### Question
What is the role of types in Elixir's future, and how do you prepare?

### Answer
Elixir is introducing a gradual set-theoretic type system that infers and checks types progressively. Keep typespecs accurate, write clear pattern-matched function heads, and fix new compiler warnings as type checking expands.

## Question 016

### Question
How do you handle long-running background jobs?

### Answer
Use Oban, which stores jobs in PostgreSQL with retries, scheduling, uniqueness, and observability, or Broadway for stream processing. Make jobs idempotent and monitor queues.

## Question 017

### Question
How do you test large Elixir systems effectively?

### Answer
Run unit tests concurrently with the Ecto SQL sandbox, use Mox for external services, property-based tests for core logic, integration tests for supervision and recovery, and LiveView tests for UI flows.

## Question 018

### Question
How do you handle failure of external dependencies?

### Answer
Use timeouts, circuit breakers like Fuse, retries with backoff in supervised processes, and fallbacks. Isolate dependency clients under separate supervisors so their failures do not cascade.

## Question 019

### Question
How do you onboard developers new to functional programming and OTP?

### Answer
Start with pattern matching, immutable data transformations, and pipelines, then introduce processes, GenServer, and supervision with exercises. Review code for pure versus stateful separation and idiomatic error handling.

## Question 020

### Question
How do you approach capacity planning for Phoenix real-time features?

### Answer
Measure memory and CPU per connection and per message under realistic load, test with tools like Tsung or k6 WebSocket scenarios, and include headroom for reconnect storms after deployments.

## Question 021

### Question
How do you manage dependencies in the Hex ecosystem?

### Answer
Lock versions in `mix.lock`, audit with `mix hex.audit` and `mix deps.audit`, prefer maintained libraries, and update regularly. Keep the number of dependencies with native code small.

## Question 022

### Question
How do you combine Nx with BEAM concurrency for simulations?

### Answer
Use Nx with compiled backends for numeric kernels, run them in dedicated processes or serving pools, batch requests to maximize GPU use, and keep orchestration and fault tolerance in OTP processes.

## Question 023

### Question
How do you document architecture in an Elixir system?

### Answer
Maintain diagrams of supervision trees and process interactions, document context boundaries and message protocols, keep ADRs for key decisions, and use ExDoc for module-level documentation.

## Question 024

### Question
What are the main risks when adopting Elixir in an organization?

### Answer
Smaller hiring pool, unfamiliar paradigms for many developers, fewer libraries in some niches, and operational knowledge of the BEAM. Mitigate with training, mentoring, and choosing it for workloads where its strengths matter.

## Question 025

### Question
What does a healthy Elixir codebase look like to you?

### Answer
Clear contexts, pure functional core with thin process layers, well-designed supervision, comprehensive concurrent tests, telemetry-based observability, formatted and Credo-clean code, current Elixir and OTP versions, and documented APIs.
