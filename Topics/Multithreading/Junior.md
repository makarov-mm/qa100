# Multithreading Junior Interview Questions

Explain threads, shared state, and basic synchronization, and recognize common concurrency bugs.

## Question 001

### Question
What is the difference between a process and a thread?

### Answer
A process has its own address space and operating system resources. Threads run within a process and share its memory, handles, and code, but each has its own stack and registers. Creating and switching threads is cheaper than processes, but shared memory requires synchronization.

## Question 002

### Question
What is the difference between concurrency and parallelism?

### Answer
Concurrency means several tasks make progress during overlapping time periods, possibly by interleaving on one core. Parallelism means tasks literally execute at the same time on multiple cores. An async web server handling many requests on one thread is concurrent but not parallel.

## Question 003

### Question
Why use multiple threads?

### Answer
To keep a UI responsive while work runs in the background, to use several CPU cores for computation, and to overlap waiting on I/O. Threads add complexity, so for I/O-bound work asynchronous programming is often a better fit than extra threads.

## Question 004

### Question
What is a race condition?

### Answer
The result depends on the unpredictable timing of threads. Two threads incrementing a shared counter can both read 5 and both write 6, losing one increment, because `count++` is a read-modify-write sequence. Race conditions are intermittent and hard to reproduce.

## Question 005

### Question
What is a critical section?

### Answer
A piece of code that accesses shared state and must not be executed by more than one thread at a time. You protect it with a lock or another synchronization mechanism. Keep critical sections short to reduce waiting.

## Question 006

### Question
What is a mutex or lock?

### Answer
A synchronization primitive that allows only one thread at a time to hold it. Other threads trying to acquire it wait. In C#, `lock (obj) { ... }` acquires a monitor and releases it even if an exception occurs.

## Question 007

### Question
Which object should you lock on in C#?

### Answer
A private, dedicated object such as `private readonly object sync = new();`. Locking on `this`, a `Type`, or a string allows unrelated code to take the same lock and cause deadlocks. .NET 9 also provides a dedicated `System.Threading.Lock` type.

## Question 008

### Question
What is a deadlock?

### Answer
Two or more threads wait forever for resources held by each other. Thread A holds lock 1 and waits for lock 2, while thread B holds lock 2 and waits for lock 1. Acquiring locks in a consistent global order prevents this common case.

## Question 009

### Question
What are the four conditions for a deadlock?

### Answer
Mutual exclusion, hold and wait, no preemption, and circular wait. All four must hold simultaneously. Breaking any one, most commonly circular wait through lock ordering, or hold and wait through acquiring all locks at once with timeouts, prevents deadlock.

## Question 010

### Question
What is a thread pool?

### Answer
A set of reusable worker threads that execute queued work items. It avoids the cost of creating a thread per task and limits the total number of threads. In .NET, `Task.Run` and most async continuations use the thread pool.

## Question 011

### Question
What is the difference between a thread and a task in .NET?

### Answer
A `Thread` is an OS thread you manage directly. A `Task` represents an asynchronous operation that may run on a thread pool thread or involve no thread at all while awaiting I/O. Tasks support results, continuations, cancellation, and exception propagation, so prefer them.

## Question 012

### Question
What does `async`/`await` do?

### Answer
`await` pauses the method until the awaited task completes without blocking the thread, and the rest of the method runs as a continuation. While waiting for I/O, the thread can serve other work. `async` does not create a new thread by itself.

## Question 013

### Question
Why should you avoid `async void`?

### Answer
Callers cannot await it or observe its completion, and exceptions are raised on the synchronization context, often crashing the process. Use `async Task` instead. The exception is event handlers, whose signatures require `void`.

## Question 014

### Question
What is thread safety?

### Answer
A class is thread-safe if it behaves correctly when used by multiple threads simultaneously without extra synchronization by callers. Immutable objects are thread-safe by nature. Most collections such as `List<T>` are not, so concurrent writes require locks or concurrent collections.

## Question 015

### Question
What are concurrent collections?

### Answer
Collections designed for safe access from multiple threads, such as `ConcurrentDictionary`, `ConcurrentQueue`, and `BlockingCollection` in .NET. They use fine-grained locks or lock-free techniques. Compound operations still need care: use `GetOrAdd` instead of separate `ContainsKey` and `Add` calls.

## Question 016

### Question
What does the `Interlocked` class provide?

### Answer
Atomic operations on shared variables, such as `Interlocked.Increment`, `Add`, `Exchange`, and `CompareExchange`. They are faster than a lock for a single variable. They do not make multiple related updates atomic together.

## Question 017

### Question
What is a semaphore?

### Answer
A synchronization primitive with a counter that allows up to `N` threads to enter at once. It limits concurrency, for example to five simultaneous downloads. `SemaphoreSlim` in .NET supports `WaitAsync` for use with async code.

## Question 018

### Question
Why must UI updates happen on the UI thread?

### Answer
Frameworks such as WPF, WinForms, and most mobile toolkits are single-threaded: controls may only be accessed by the thread that created them. Background code must marshal updates with `Dispatcher.Invoke`, `Control.Invoke`, or by awaiting so the continuation returns to the UI context.

## Question 019

### Question
What is starvation?

### Answer
A thread never gets the resources it needs because others keep taking them, such as a low-priority thread or a writer constantly blocked by readers. Fair locks, aging priorities, or bounded queues reduce starvation.

## Question 020

### Question
What is a livelock?

### Answer
Threads keep changing state in response to each other but make no progress, like two people repeatedly stepping aside in a corridor. Unlike deadlock, threads are active. Randomized backoff usually breaks the symmetry.

## Question 021

### Question
What is the difference between `Thread.Sleep` and `await Task.Delay`?

### Answer
`Thread.Sleep` blocks the current thread, wasting it for the duration. `await Task.Delay` releases the thread and resumes later using a timer. In async code and UI threads, use `Task.Delay`.

## Question 022

### Question
How do you cancel work cooperatively in .NET?

### Answer
Pass a `CancellationToken` to the operation, and have it check `token.ThrowIfCancellationRequested()` or pass the token to APIs that support it. The caller signals cancellation with `CancellationTokenSource.Cancel()`. Threads should never be aborted forcibly.

## Question 023

### Question
What happens to an exception thrown inside a task?

### Answer
It is stored in the task, which completes in the Faulted state. Awaiting the task rethrows the first exception; `Task.Wait` or `.Result` wraps it in `AggregateException`. Unobserved exceptions in fire-and-forget tasks are easy to miss, so always await or log them.

## Question 024

### Question
What is a context switch?

### Answer
The operating system saves the state of a running thread and restores another one on the same core. It costs microseconds and pollutes caches. Having far more runnable threads than cores increases context switches and reduces throughput.

## Question 025

### Question
Why is reading a shared variable without synchronization risky even if only one thread writes?

### Answer
Compilers and CPUs can reorder or cache reads, so the reader may never see the update or may see writes in an unexpected order. Use `volatile`, `Volatile.Read`, locks, or atomic types to guarantee visibility. Larger values may also be read torn on some platforms.
