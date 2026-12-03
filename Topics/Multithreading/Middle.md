# Multithreading Middle Interview Questions

Reason about memory models, hardware effects, lock-free techniques, and concurrency across languages.

## Question 001

### Question
What is a memory model in a programming language?

### Answer
It defines which values a read may observe when threads access shared memory, and which reorderings the compiler and hardware may perform. C++ and Java define happens-before relations; programs without data races behave as if sequentially consistent. Data races in C++ are undefined behavior.

## Question 002

### Question
What do acquire and release semantics mean?

### Answer
A release store prevents earlier memory operations from moving after it; an acquire load prevents later operations from moving before it. When an acquire load reads a value written by a release store, all writes before the release become visible. Mutex unlock is a release and lock is an acquire.

## Question 003

### Question
How do C++ memory orders differ?

### Answer
`memory_order_relaxed` guarantees atomicity only. `acquire`, `release`, and `acq_rel` establish synchronization between threads. `seq_cst`, the default, adds a single total order of all sequentially consistent operations. Weaker orders can be faster on ARM, while x86 already provides strong ordering for most operations.

## Question 004

### Question
What is compare-and-swap, and how is it used?

### Answer
An atomic instruction that writes a new value only if the current value equals an expected one, returning success or the actual value. Lock-free algorithms loop: read, compute, CAS, retry on failure. Under heavy contention, retries waste CPU and can perform worse than a lock.

## Question 005

### Question
What is the difference between lock-free and wait-free?

### Answer
Lock-free guarantees that some thread makes progress in a finite number of steps, though individual threads may starve. Wait-free guarantees every thread completes in a bounded number of steps. Obstruction-free guarantees progress only when a thread runs in isolation.

## Question 006

### Question
What is false sharing?

### Answer
Threads write different variables that share one cache line, so the line bounces between cores even though there is no logical sharing. Throughput can drop several times. Pad hot per-thread data to separate cache lines, for example with `alignas(64)` or `[StructLayout]` padding.

## Question 007

### Question
What is priority inversion?

### Answer
A high-priority thread waits for a lock held by a low-priority thread, which is preempted by medium-priority threads, so the high-priority thread is effectively blocked by unrelated work. Priority inheritance temporarily raises the lock holder's priority; the Mars Pathfinder incident is a known example.

## Question 008

### Question
What is a spinlock, and when is it appropriate?

### Answer
A lock where waiting threads busy-loop instead of sleeping. It avoids context switch costs when critical sections are extremely short and threads run on different cores. On oversubscribed systems or with long sections it wastes CPU; most mutexes spin briefly before blocking.

## Question 009

### Question
What is a condition variable, and why is it used with a mutex?

### Answer
It lets a thread sleep until another thread signals that a condition may have changed. The waiting thread atomically releases the mutex and sleeps, then reacquires it on wakeup. Always check the predicate in a loop because of spurious wakeups and competing threads.

## Question 010

### Question
How does work stealing improve parallel scheduling?

### Answer
Each worker has its own deque; it pushes and pops tasks at one end, and idle workers steal from the other end of others' deques. This keeps most operations local and balances load dynamically. The .NET thread pool, Java's ForkJoinPool, and Tokio use work stealing.

## Question 011

### Question
What are green threads, virtual threads, and goroutines?

### Answer
User-space threads scheduled by a runtime onto a smaller number of OS threads. Java 21 virtual threads and Go goroutines make blocking-style code scale to many thousands of concurrent tasks. Pinned or CPU-heavy tasks can still block carrier threads.

## Question 012

### Question
How does async/await compare with virtual threads?

### Answer
Async/await transforms methods into state machines and requires async APIs throughout, coloring functions. Virtual threads keep synchronous code and let the runtime unmount threads at blocking calls. Both provide cheap concurrency for I/O; async gives explicit suspension points.

## Question 013

### Question
What is the actor model?

### Answer
Actors are isolated units of state that communicate only by asynchronous messages and process one message at a time. There are no shared-memory locks. Erlang, Akka, and Orleans use it. Challenges include message ordering, mailbox growth, and request-response patterns across actors.

## Question 014

### Question
What is Amdahl's law?

### Answer
If a fraction `s` of the work is serial, speedup on `n` processors is at most `1 / (s + (1 - s)/n)`. With 5% serial work, speedup cannot exceed 20 regardless of cores. Gustafson's law notes that larger problems often increase the parallel portion.

## Question 015

### Question
How do you choose the number of threads for a workload?

### Answer
For CPU-bound work, about the number of cores, since more threads only add context switching. For blocking I/O, more threads are needed in proportion to wait time over compute time. Async I/O avoids this calculation. Validate with load tests, watching CPU and queue latency.

## Question 016

### Question
What is backpressure, and why does it matter?

### Answer
A mechanism for slow consumers to make producers slow down. Without it, unbounded queues grow until memory runs out and latency explodes. Bounded channels, rate limits, and reactive streams' demand signaling implement backpressure.

## Question 017

### Question
What is the difference between `std::mutex`, `std::shared_mutex`, and `std::recursive_mutex`?

### Answer
`mutex` provides exclusive ownership; `shared_mutex` allows multiple shared readers or one exclusive writer; `recursive_mutex` allows the same thread to lock repeatedly. Recursive locking often hides design problems, so prefer restructuring code. Use `scoped_lock` to lock several mutexes deadlock-free.

## Question 018

### Question
How does Rust prevent data races at compile time?

### Answer
The ownership and borrowing rules allow either many shared references or one mutable reference. Types crossing threads must be `Send`, and shared references across threads require `Sync`. Shared mutable state needs types like `Arc<Mutex<T>>`. Deadlocks and logical races remain possible.

## Question 019

### Question
What is the double-checked locking problem in C++?

### Answer
Without proper atomics, another thread may see a non-null pointer before the object's construction is visible. Use `std::call_once` or a function-local static, which C++11 guarantees is initialized thread-safely. If writing it manually, use `std::atomic` with acquire and release.

## Question 020

### Question
How do you test concurrent code?

### Answer
Combine stress tests with many iterations and randomized scheduling, tools such as ThreadSanitizer for data races, model checkers like Coyote for .NET or Loom for Rust, and code review against invariants. Passing tests do not prove absence of races, so keep concurrency designs simple.

## Question 021

### Question
What is a seqlock?

### Answer
Readers read a sequence counter, read the data, and reread the counter; if it changed or was odd, they retry. Writers increment the counter before and after writing. Readers never block writers, which suits small, frequently read data such as timestamps.

## Question 022

### Question
What is RCU (read-copy-update)?

### Answer
Readers access data without locks while writers create a modified copy and publish it with a pointer swap. Old versions are freed after all pre-existing readers finish a grace period. It is used heavily in the Linux kernel for read-mostly data.

## Question 023

### Question
What are the risks of `Task.Run` in ASP.NET Core request handlers?

### Answer
The request already runs on a thread pool thread, so `Task.Run` adds overhead without freeing anything and can reduce throughput. Fire-and-forget work may outlive the request scope and lose its services. Use background services or queues for work that must outlive a request.

## Question 024

### Question
How does the GPU programming model differ from CPU multithreading?

### Answer
GPUs run thousands of lightweight threads in groups (warps or wavefronts) executing the same instruction. Divergent branches within a group serialize. Threads synchronize only within a workgroup using barriers and shared memory; global synchronization usually requires separate kernel launches.

## Question 025

### Question
How do you make a cache safe for concurrent initialization of expensive values?

### Answer
Use a concurrent dictionary of `Lazy<Task<T>>` so concurrent callers share one in-flight computation. Remove failed entries so errors are not cached forever. Libraries like `IMemoryCache` do not provide this single-flight behavior by default.
