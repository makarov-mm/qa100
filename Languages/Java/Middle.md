# Java Middle Interview Questions

Understand the JVM, memory model, and concurrency utilities, and diagnose performance problems in production services.

## Question 001

### Question
How is JVM memory organized?

### Answer
The heap holds objects and is divided by most collectors into young and old generations or regions. Each thread has a stack with frames for method calls. Metaspace holds class metadata in native memory. Code cache stores JIT-compiled code, and direct buffers live off-heap.

## Question 002

### Question
How does generational garbage collection work?

### Answer
Most objects die young, so new objects are allocated in a young generation that is collected frequently and cheaply by copying survivors. Objects surviving several collections are promoted to the old generation, which is collected less often. G1, the default collector, manages the heap as regions.

## Question 003

### Question
How do you choose a garbage collector?

### Answer
G1 balances throughput and pause times for most server applications. ZGC and Shenandoah keep pauses around a millisecond on large heaps, at some throughput cost. Parallel GC maximizes throughput for batch jobs. Base the choice on latency requirements and measured behavior.

## Question 004

### Question
What is the Java Memory Model's happens-before relation?

### Answer
It defines when writes by one thread are guaranteed visible to reads in another. Examples: unlocking a monitor happens-before later locking it, a volatile write happens-before subsequent reads of that variable, and `Thread.start` happens-before actions in the started thread. Without it, threads may see stale values.

## Question 005

### Question
What are virtual threads?

### Answer
Lightweight threads introduced in Java 21 and scheduled by the JVM onto a small pool of carrier threads. Blocking I/O unmounts the virtual thread, so millions can exist. They let you write simple blocking code for high-concurrency servers. Synchronized blocks around blocking calls could pin carriers before Java 24 fixed most cases.

## Question 006

### Question
How does `ConcurrentHashMap` achieve thread safety?

### Answer
It uses CAS operations to insert into empty bins and synchronizes on the first node of a bin for other updates, so threads working on different bins do not block each other. Reads are mostly lock-free. Methods like `compute` and `merge` perform atomic updates per key.

## Question 007

### Question
What synchronizers does `java.util.concurrent` provide?

### Answer
`CountDownLatch` waits for a set of events, `CyclicBarrier` makes threads wait for each other, `Semaphore` limits concurrent access, `Phaser` supports dynamic parties, and `ReentrantLock` and `ReadWriteLock` offer more flexible locking than `synchronized`, including timeouts and fairness.

## Question 008

### Question
What is a memory leak in Java, and how do you find one?

### Answer
Objects that are no longer needed remain reachable, for example through caches without eviction, static collections, listeners, or `ThreadLocal`s in thread pools. Find them by taking heap dumps with `jcmd` or on `OutOfMemoryError`, then analyzing retained sizes in Eclipse MAT or VisualVM.

## Question 009

### Question
How do you diagnose high CPU usage in a Java service?

### Answer
Identify hot threads with `top -H` and thread dumps (`jstack` or `jcmd Thread.print`), or profile with async-profiler or Java Flight Recorder to get flame graphs. Check GC activity too, since frequent collections consume CPU.

## Question 010

### Question
What is Java Flight Recorder?

### Answer
A low-overhead profiling and event recording framework built into the JVM. It captures CPU samples, allocations, locks, GC, and I/O events and is suitable for production use. Analyze recordings with JDK Mission Control.

## Question 011

### Question
How does the JIT compiler optimize code?

### Answer
HotSpot profiles running code and compiles hot methods with C1 then C2 (tiered compilation), applying inlining, escape analysis, loop optimizations, and speculative optimizations based on observed types. If assumptions break, it deoptimizes. Benchmarks must warm up to measure compiled code; use JMH.

## Question 012

### Question
What is escape analysis?

### Answer
The JIT determines whether an object escapes the method or thread. Non-escaping objects can be scalar-replaced so they are never allocated on the heap, and locks on them can be removed. This reduces GC pressure for short-lived temporary objects.

## Question 013

### Question
How does class loading work?

### Answer
Class loaders load classes on demand, delegating to their parent first: bootstrap, platform, then application class loader. Classes are linked and initialized before first use. Custom class loaders enable plugins and hot reload but can cause leaks if they stay referenced.

## Question 014

### Question
What is reflection, and what are its costs?

### Answer
Reflection inspects and invokes classes, methods, and fields at runtime, enabling frameworks like Spring and Hibernate. It is slower than direct calls, bypasses compile-time checks, and is restricted by the module system. Method handles and code generation are faster alternatives.

## Question 015

### Question
How do annotations work in frameworks?

### Answer
Annotations are metadata retained in class files. Frameworks read runtime-retained annotations via reflection, as with `@Transactional`, or process them at compile time with annotation processors, as with Lombok or MapStruct. Compile-time processing avoids runtime overhead.

## Question 016

### Question
How does Spring's `@Transactional` work, and what are its pitfalls?

### Answer
Spring wraps beans in proxies that start and commit transactions around annotated public methods. Calling an annotated method from inside the same class bypasses the proxy, so no transaction starts. By default, only unchecked exceptions trigger rollback.

## Question 017

### Question
What is the N+1 problem in JPA or Hibernate, and how do you fix it?

### Answer
Loading entities and then lazily loading a relation for each one executes one extra query per entity. Fix it with `JOIN FETCH` queries, entity graphs, or batch fetching. Enable SQL logging in development to catch it.

## Question 018

### Question
What is the difference between `Future.get()` blocking and reactive programming?

### Answer
`get()` blocks a thread until the result is ready. Reactive libraries such as Project Reactor compose non-blocking pipelines with backpressure, using few threads. With virtual threads, simple blocking code achieves similar scalability with less complexity for many services.

## Question 019

### Question
How do you handle exceptions in `CompletableFuture` chains?

### Answer
Exceptions propagate along the chain wrapped in `CompletionException`. Handle them with `exceptionally`, `handle`, or `whenComplete`. Always attach handling or join the future, otherwise failures in fire-and-forget chains are silently lost.

## Question 020

### Question
What causes `OutOfMemoryError: Metaspace`?

### Answer
Too many classes loaded, typically from class loader leaks in application servers on redeployment, or heavy dynamic proxy and bytecode generation. Find the leaking class loaders in a heap dump and cap Metaspace with `-XX:MaxMetaspaceSize` to fail fast.

## Question 021

### Question
How do you configure JVM memory in containers?

### Answer
Modern JVMs read container memory limits. Set `-XX:MaxRAMPercentage` instead of fixed `-Xmx` to size the heap relative to the limit, leaving room for metaspace, thread stacks, code cache, and direct memory. Too large a heap causes the container to be OOM-killed.

## Question 022

### Question
What is the purpose of `ThreadLocal`, and what is the risk in thread pools?

### Answer
It stores per-thread values such as request context. In thread pools, threads are reused, so values leak into later tasks and hold memory unless removed in a `finally` block. Scoped values, final since Java 25, offer a safer alternative for virtual threads.

## Question 023

### Question
How do you implement equality for entities in JPA?

### Answer
Entity IDs are often assigned on persist, so `equals` based on a generated ID changes after saving and breaks hash-based collections. Use a business key or a client-assigned UUID, or base equality on the ID with a constant `hashCode`.

## Question 024

### Question
How do you benchmark Java code correctly?

### Answer
Use JMH, which handles warm-up, dead code elimination, constant folding, and forking. Naive `System.nanoTime()` loops measure interpreted code or optimized-away work. Benchmark realistic data sizes and report variance.

## Question 025

### Question
What changed between Java 8 and Java 21 that matters most for developers?

### Answer
Modules, `var`, records, sealed classes, pattern matching for `instanceof` and `switch`, text blocks, the new HTTP client, improved collectors like ZGC, virtual threads, and sequenced collections. LTS releases 11, 17, and 21 are common upgrade targets.
