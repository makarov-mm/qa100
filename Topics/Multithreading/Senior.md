# Multithreading Senior Interview Questions

Design concurrency architectures, diagnose production issues, and make trade-offs between throughput, latency, and correctness.

## Question 001

### Question
How do you choose a concurrency model for a new service?

### Answer
Start from the workload: I/O-bound request handling suits async I/O or virtual threads; CPU-bound pipelines suit data parallelism with bounded worker pools; stateful entities with many independent instances suit actors. Prefer models that minimize shared mutable state and that the team can debug in production.

## Question 002

### Question
How would you diagnose high latency caused by thread pool starvation in production?

### Answer
Look for rising thread counts, queue length metrics, and long times between request arrival and handler start. Capture stack dumps to find threads blocked on synchronous waits, locks, or I/O. Fix the blocking calls; raising the minimum thread count only buys time.

## Question 003

### Question
How do you reason about the correctness of a lock-free algorithm?

### Answer
Identify linearization points where each operation appears to take effect atomically, state invariants preserved by every CAS, and handle memory reclamation and ABA. Validate with model checking or exhaustive interleaving tools, and prefer proven library implementations over custom ones.

## Question 004

### Question
What concurrency issues arise with NUMA systems?

### Answer
Memory access to a remote NUMA node is slower than local access, and threads migrating between nodes lose locality. Pin threads and allocate memory on the same node for latency-sensitive workloads, and partition data by node. Shared global locks or counters suffer more cross-node traffic.

## Question 005

### Question
How do you design a high-throughput, low-latency processing pipeline?

### Answer
Use stages connected by bounded queues, one thread per core with pinned affinity where needed, batching to amortize overhead, and preallocated buffers to avoid GC or allocator pauses. The LMAX Disruptor's ring buffer is an example. Measure tail latency, not just throughput.

## Question 006

### Question
How do garbage collectors interact with multithreaded performance?

### Answer
Allocation-heavy threads trigger collections that pause or slow all threads. Server GC uses per-core heaps for throughput, while concurrent and background modes reduce pauses. Reduce allocations in hot paths with pooling and value types, and monitor GC pause percentiles.

## Question 007

### Question
How would you handle shared state in a horizontally scaled service?

### Answer
In-process locks no longer protect anything across instances. Move shared state to a database with transactions or optimistic concurrency, use distributed locks with leases and fencing tokens only when necessary, or partition ownership so each key has one owner. Design operations to be idempotent.

## Question 008

### Question
Why are distributed locks hard to get right?

### Answer
A lock holder can pause because of GC, swapping, or network delay past its lease expiry while still believing it holds the lock. Clocks drift and messages arrive late. Use fencing tokens that downstream storage checks so stale holders are rejected, or avoid locks through partitioned ownership.

## Question 009

### Question
How do you prevent cascading latency from slow dependencies in concurrent services?

### Answer
Set timeouts propagated from the request deadline, limit concurrency per dependency with bulkheads, shed load when queues grow, and use circuit breakers. Otherwise threads and connections pile up waiting on the slow dependency until the whole service stalls.

## Question 010

### Question
What is head-of-line blocking in concurrent systems?

### Answer
A slow item at the front of a queue or connection delays everything behind it. A single-threaded consumer processing a slow message blocks others. Partition queues, process independent keys in parallel, set per-item timeouts, and move poison items to a dead-letter queue.

## Question 011

### Question
How do you guarantee ordering while processing messages in parallel?

### Answer
Partition by a key that needs ordering, such as account ID, and process each partition sequentially while partitions run in parallel. Kafka partitions and actor-per-entity designs follow this approach. Global ordering prevents parallelism, so confirm what ordering the business actually needs.

## Question 012

### Question
How would you review code for concurrency risks?

### Answer
Identify all shared mutable state and its owners, check that every access is protected consistently, look for lock ordering, blocking calls in async paths, unbounded queues, missing cancellation, and fire-and-forget tasks without error handling. Ask how the code behaves under contention and failure.

## Question 013

### Question
When does adding parallelism make things slower?

### Answer
When work units are too small and scheduling overhead dominates, when threads contend on locks or shared cache lines, when memory bandwidth is already saturated, or when parallel tasks overload a shared downstream resource such as a database. Measure scaling curves from one to many cores.

## Question 014

### Question
How do you choose between optimistic and pessimistic concurrency at scale?

### Answer
Optimistic concurrency avoids locks and suits low-conflict updates, but retries grow sharply as conflicts rise. Pessimistic locking serializes access and suits hot entities with frequent conflicts, at the cost of throughput and deadlock risk. Measure the conflict rate and redesign hot spots if both perform badly.

## Question 015

### Question
How do structured concurrency models improve reliability?

### Answer
Child tasks are scoped to a parent block, which waits for all children and propagates cancellation and errors. Kotlin coroutines scopes, Swift task groups, and Java's structured concurrency follow this approach. It prevents leaked background tasks and orphaned work after failures.

## Question 016

### Question
What is a good strategy for cancellation across a large system?

### Answer
Pass a cancellation token or context through every async boundary, including database and HTTP calls, and tie it to the request lifetime and deadline. Make long loops check it. Cancellation must release resources and leave state consistent, so define what partial work means for each operation.

## Question 017

### Question
How do you handle CPU-intensive work inside an event-loop-based server?

### Answer
Never run it on the event loop, because it blocks every connection. Offload to worker threads or a separate service, limit concurrency of offloaded work, and stream results back. Measure event-loop lag as a health metric.

## Question 018

### Question
How would you implement rate limiting that is safe across many threads?

### Answer
Use atomic operations for token bucket state, such as a CAS loop updating tokens and last-refill time packed in one value, or a striped limiter that distributes tokens across shards. .NET's `System.Threading.RateLimiting` provides thread-safe limiters. For multiple instances, coordinate through a shared store or allocate quotas per instance.

## Question 019

### Question
How do you approach data parallelism on GPUs versus CPUs for simulations?

### Answer
GPUs excel at uniform work over large arrays with regular memory access; CPUs handle irregular, branchy, or small workloads better. Minimize host-device transfers, structure data as SoA, and use atomics sparingly. Validate results against a CPU reference because floating-point summation order differs.

## Question 020

### Question
What production metrics indicate concurrency problems?

### Answer
Thread pool queue length and thread count, lock contention counts, CPU utilization versus throughput, GC pause times, request queue latency, and tail latency percentiles. A drop in throughput while CPU stays high often means contention or spinning; low CPU with high latency suggests blocking.

## Question 021

### Question
How do you make an in-memory component safe to reload configuration at runtime?

### Answer
Build a new immutable configuration object and publish it atomically by swapping a reference. Readers take a snapshot reference at the start of an operation. This avoids locks on reads and guarantees each operation sees a consistent configuration.

## Question 022

### Question
How do you approach migrating synchronous legacy code to async?

### Answer
Start from the lowest I/O calls and move upward, converting call chains end to end. Avoid sync-over-async bridges, or isolate them where unavoidable. Track thread pool metrics during rollout, and update tests to cover cancellation and exception propagation.

## Question 023

### Question
What are the risks of using thread affinity or thread-static state in modern code?

### Answer
Async code may resume on different threads, so thread-static data appears lost or leaks between requests reusing the same thread. Use explicit context objects or `AsyncLocal<T>` with care. Thread affinity is legitimate for UI frameworks and some native APIs, which should be isolated behind a dispatcher.

## Question 024

### Question
How do you explain a concurrency design to a team?

### Answer
Document ownership of each piece of state, which thread or actor may mutate it, synchronization mechanisms, ordering guarantees, and cancellation behavior. Diagrams of task lifecycles help. A design that cannot be explained simply usually needs to be simplified.

## Question 025

### Question
What would make you reject a proposal to write a custom lock-free data structure?

### Answer
No profiling evidence that existing synchronized or library concurrent structures are the bottleneck, no plan for memory reclamation and testing, and no one able to maintain it. The performance gain must outweigh the long-term correctness risk.
