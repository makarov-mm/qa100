# Multithreading JuniorPlus Interview Questions

Use synchronization primitives correctly, write safe async code, and avoid the common deadlocks of real applications.

## Question 001

### Question
How does `async`/`await` cause deadlocks in UI or legacy ASP.NET code?

### Answer
Calling `.Result` or `.Wait()` on a task blocks the UI thread, while the task's continuation needs that same thread through the synchronization context. Neither can proceed. Use `await` all the way up, or `ConfigureAwait(false)` in library code that does not need the context.

## Question 002

### Question
What does `ConfigureAwait(false)` do?

### Answer
It tells the awaiter not to resume on the captured synchronization context, so the continuation can run on a thread pool thread. Library code should usually use it. Application code that updates UI after an await must not use it. ASP.NET Core has no synchronization context, so it mostly matters for libraries and UI apps.

## Question 003

### Question
What is the difference between `Task.WhenAll` and awaiting tasks one by one?

### Answer
Starting several tasks and awaiting `Task.WhenAll` lets them run concurrently, so total time is roughly the longest one. Awaiting each immediately after starting it runs them sequentially. `WhenAll` exposes all exceptions through the task's `Exception` property, but `await` rethrows only the first.

## Question 004

### Question
When would you use `ValueTask` instead of `Task`?

### Answer
When a method often completes synchronously, such as returning a cached value, `ValueTask` avoids allocating a `Task`. It must not be awaited twice or awaited concurrently. For most APIs `Task` is simpler and safer.

## Question 005

### Question
What is `SemaphoreSlim` used for in async code?

### Answer
It limits concurrency and acts as an async-compatible lock with `await semaphore.WaitAsync()`. A `lock` statement cannot contain `await`. Release it in a `finally` block to avoid leaking permits on exceptions.

## Question 006

### Question
What is a reader-writer lock?

### Answer
It allows many concurrent readers or one exclusive writer. `ReaderWriterLockSlim` suits data read far more often than written. With short critical sections, a plain lock may be faster because reader-writer locks have higher overhead.

## Question 007

### Question
What is a monitor's wait and pulse mechanism?

### Answer
Inside a lock, `Monitor.Wait` releases the lock and waits for a signal; `Monitor.Pulse` or `PulseAll` wakes waiters, which reacquire the lock. Always wait in a loop checking the condition, because wakeups can be spurious or the condition may change before reacquiring the lock.

## Question 008

### Question
What are `ManualResetEvent` and `AutoResetEvent`?

### Answer
Signaling primitives. An auto-reset event releases one waiting thread and resets automatically; a manual-reset event releases all waiters and stays signaled until reset. The slim variants spin briefly before blocking. For async code, use `TaskCompletionSource` instead.

## Question 009

### Question
What is `TaskCompletionSource` used for?

### Answer
It creates a task whose completion you control manually with `SetResult`, `SetException`, or `SetCanceled`. It adapts callback- or event-based APIs to tasks. Create it with `TaskCreationOptions.RunContinuationsAsynchronously` to avoid running continuations inline on the completing thread.

## Question 010

### Question
What is the producer-consumer problem, and how do you solve it in .NET?

### Answer
Producers generate items and consumers process them at different rates. Use `Channel<T>` for async code or `BlockingCollection<T>` for synchronous threads. A bounded channel applies backpressure by making producers wait when full.

## Question 011

### Question
What is the difference between CPU-bound and I/O-bound work in concurrency design?

### Answer
CPU-bound work needs cores, so parallelize with roughly as many workers as cores, using `Parallel.For` or `Task.Run`. I/O-bound work waits on devices or network, so use async I/O, which needs no threads while waiting. Wrapping I/O in `Task.Run` just wastes a thread.

## Question 012

### Question
What does `Parallel.ForEach` do, and when is it inappropriate?

### Answer
It partitions a collection and processes items on multiple thread pool threads for CPU-bound work. It is inappropriate for async I/O operations, where `Parallel.ForEachAsync` or bounded `Task.WhenAll` fits. Shared state inside the loop body needs synchronization or thread-local aggregation.

## Question 013

### Question
What is thread-local storage?

### Answer
Storage with a separate value per thread, via `ThreadLocal<T>` or `[ThreadStatic]`. It avoids synchronization for per-thread data like random number generators. It does not flow across `await` boundaries; use `AsyncLocal<T>` for values that follow an async flow.

## Question 014

### Question
What does `volatile` guarantee in C#?

### Answer
Reads have acquire semantics and writes have release semantics, preventing certain reorderings and ensuring the value is not cached. It does not make compound operations such as `x++` atomic. It suits simple flags; most other cases need locks or `Interlocked`.

## Question 015

### Question
What is a memory barrier?

### Answer
An instruction that constrains the reordering of memory operations around it by the compiler and CPU. Locks, `Interlocked` operations, and `volatile` accesses include appropriate barriers. Explicit `Thread.MemoryBarrier` is rarely needed in application code.

## Question 016

### Question
What is lock contention, and how can you reduce it?

### Answer
Threads spend time waiting for a lock held by others. Reduce it by shortening critical sections, splitting one lock into several for independent data, using concurrent collections, or avoiding shared mutable state with per-thread aggregation merged at the end.

## Question 017

### Question
How can a `ConcurrentDictionary.GetOrAdd` factory surprise you?

### Answer
The value factory can run more than once for the same key when threads race, although only one value is stored. If the factory is expensive or has side effects, store `Lazy<T>` values so only one factory call executes.

## Question 018

### Question
What is thread pool starvation?

### Answer
All thread pool threads are blocked, for example by synchronous waits on async operations, so queued work cannot run. The pool injects new threads slowly, causing huge latency spikes. Avoid blocking calls like `.Result` in async paths.

## Question 019

### Question
Why is `lock` not allowed to contain `await`?

### Answer
Monitor locks are thread-affine: the thread that acquired the lock must release it. After `await`, the method may resume on a different thread. Use `SemaphoreSlim.WaitAsync` or an async lock library instead.

## Question 020

### Question
What is a race condition in a check-then-act sequence?

### Answer
Checking a condition and acting on it in separate steps, such as `if (!dict.ContainsKey(k)) dict.Add(k, v);`, lets another thread change the state in between. Make the sequence atomic with a lock or an atomic API such as `TryAdd`. File system checks have the same problem.

## Question 021

### Question
What is the difference between `Task.Run` and `Task.Factory.StartNew`?

### Answer
`Task.Run` is a simpler wrapper with safe defaults for thread pool work and unwraps async delegates. `StartNew` offers options like `LongRunning` and custom schedulers but returns `Task<Task>` for async lambdas unless unwrapped. Prefer `Task.Run` in most cases.

## Question 022

### Question
How do you implement a timeout for an async operation?

### Answer
Pass a `CancellationToken` from `CancellationTokenSource.CancelAfter`, or in .NET 6+ use `task.WaitAsync(TimeSpan)`. `WaitAsync` stops waiting but does not stop the underlying operation, so cancellation is still needed to free resources.

## Question 023

### Question
What is an immutable object, and why does it help with concurrency?

### Answer
Its state cannot change after construction, so multiple threads can read it without synchronization. To update, create a new instance and publish it atomically. C# records with `init` properties and `System.Collections.Immutable` support this style.

## Question 024

### Question
What is a barrier in parallel programming?

### Answer
A synchronization point where a group of threads waits until all participants arrive before continuing. Simulations use it between time steps. .NET provides `System.Threading.Barrier`; GPU kernels use workgroup barriers.

## Question 025

### Question
How do you debug a deadlock in a running .NET application?

### Answer
Capture a memory dump with `dotnet-dump` or Visual Studio, then inspect all thread stacks with `clrstack` or Parallel Stacks. Look for threads waiting on monitors held by others, or sync-over-async waits. Then fix lock ordering or remove blocking calls.
