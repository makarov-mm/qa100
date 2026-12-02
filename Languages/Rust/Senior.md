# Rust Senior Interview Questions

Question-answer interview preparation file for Rust at Senior level.

## Question 001

### Question
What are Stacked Borrows and Tree Borrows?

### Answer
They are candidate formal aliasing models defining exactly which combinations of references and raw pointers are allowed in unsafe code; violating them is undefined behavior. Stacked Borrows, the earlier model, tracks a per-location stack of permissions: creating a reference pushes a tag, and using an older pointer pops everything above it, invalidating newer references. It proved too strict for some reasonable patterns, such as code that creates a `&mut` and then accesses memory beyond the referenced range through derived raw pointers. Tree Borrows organizes permissions as a tree and permits more real-world code while preserving the optimizations that matter. Neither is officially final, but Miri implements both. Senior engineers writing unsafe code should test under Miri and design code that is valid under both models.

## Question 002

### Question
What is pointer provenance, and what are the strict provenance APIs?

### Answer
Provenance is the idea that a pointer is not just an address: it also carries information about which allocation and which memory range it may access. Two pointers with the same numeric address can differ in what they are allowed to touch, and compilers rely on this for alias analysis. Casting pointers to integers and back loses provenance in ways that are hard to specify, which caused real miscompilations in C and LLVM. Rust's strict provenance APIs, stabilized in Rust 1.84, make this explicit: `ptr.addr()` gets the address without exposing provenance, `ptr.with_addr(a)` and `ptr.map_addr(f)` create a pointer with a new address but the original provenance — ideal for pointer tagging — and `ptr::without_provenance` creates dangling sentinel pointers. Following these APIs keeps unsafe code verifiable by Miri.

## Question 003

### Question
Why does `&mut T` enable optimizations that C cannot easily perform?

### Answer
A `&mut T` guarantees exclusive access for its lifetime: no other reference can read or write the same memory. Rust passes this to LLVM as `noalias` metadata, equivalent to C's `restrict`, applied pervasively and automatically. With it, the compiler can keep values in registers across writes through other pointers, reorder loads and stores, and vectorize loops without runtime overlap checks. In C, any two pointers of compatible types may alias, so compilers must be conservative unless programmers manually annotate `restrict`, which is rarely done and easy to get wrong. Rust's `noalias` usage exposed several LLVM bugs and was disabled and re-enabled multiple times before stabilizing. The flip side: unsafe code that creates aliased `&mut` references violates these assumptions and gets miscompiled.

## Question 004

### Question
What is the difference between safety and soundness?

### Answer
Safe code is code that does not use `unsafe`. Soundness is a property of an API containing unsafe code: it is sound if no possible use from safe code, however strange, can trigger undefined behavior. An unsound API is a bug even if every current caller uses it correctly, because safe Rust promises that UB cannot arise from safe code. Examples of unsoundness: a function that returns `&'static mut T` from a global without synchronization, a `Send` implementation for a type wrapping a non-thread-safe C handle, or a collection whose `Drop` reads elements that a panicking user `Clone` left uninitialized. Even the compiler has known soundness holes tracked in issues. Senior engineers review unsafe code by asking how adversarial but safe callers could break invariants.

## Question 005

### Question
What is the drop check, and what does `#[may_dangle]` do?

### Answer
The drop checker ensures that when a value is dropped, any data its destructor might access is still alive. If a type has a `Drop` impl and is generic over `T` or `'a`, the compiler conservatively assumes the destructor may use `T` values, so borrowed data inside must strictly outlive the container. This would reject reasonable code like a `Vec<&'a str>` dropped at the same time as the strings it references. The standard library uses the unstable, unsafe `#[may_dangle]` attribute on `unsafe impl<#[may_dangle] T> Drop for Vec<T>` to promise the destructor only drops `T` values and does not otherwise access them, relaxing the check. Custom collections that own `T` must pair this with `PhantomData<T>` so the drop checker still knows they drop `T` values.

## Question 006

### Question
What must you get right when implementing a `Vec`-like collection with unsafe code?

### Answer
Key aspects: use `NonNull<T>` for the buffer pointer to get covariance and niche optimization, plus `PhantomData<T>` to express ownership for drop check. Allocate via `std::alloc` with `Layout::array::<T>(cap)` and check for overflow; never allocate zero bytes, and handle zero-sized types separately with a dangling pointer and effectively infinite capacity. Maintain invariants: `len <= cap` and exactly the first `len` slots initialized. Use `ptr::write` and `ptr::read` rather than assignment, which would drop uninitialized garbage. Make operations panic-safe: if a user `Clone` or `Drop` panics mid-operation, the collection must remain valid, often by updating `len` incrementally or using a guard struct that fixes state in its destructor. Implement `Send`/`Sync` only conditionally on `T`.

## Question 007

### Question
How do custom allocators work in Rust?

### Answer
On stable Rust, you can replace the global allocator by implementing the `GlobalAlloc` trait and marking a static with `#[global_allocator]`; crates like `mimalloc`, `tikv-jemallocator`, and `snmalloc` do this in one line, often improving throughput and reducing fragmentation in multi-threaded services. You can also wrap the system allocator to count allocations for profiling or tests that assert no allocation happens on a hot path. Per-collection allocators — `Vec<T, A: Allocator>` — exist only on nightly via the unstable `allocator_api`; the `allocator-api2` crate provides a stable polyfill used by `hashbrown` and `bumpalo`. Arena allocators such as `bumpalo` allocate by bumping a pointer and free everything at once, ideal for per-request or per-frame data. `GlobalAlloc` implementations must never panic or unwind.

## Question 008

### Question
What is panic safety (exception safety) in unsafe code?

### Answer
Any call into user code — `Clone`, `Drop`, `Ord`, a closure, an iterator's `next` — may panic and unwind. Unsafe code must ensure that unwinding from any such point leaves every data structure in a state where its destructor and later safe use cannot trigger undefined behavior. Leaking memory is acceptable; double-drops, reads of uninitialized memory, or broken length invariants are not. Classic example: `Vec::extend_from_slice` clones elements one by one, and must update `len` after each successful clone — or use a guard that sets `len` on drop — so a panic midway does not cause uninitialized slots to be dropped. Techniques include guard structs with `Drop` impls, temporarily setting `len = 0` during operations (leak amplification), and `catch_unwind` only at FFI boundaries.

## Question 009

### Question
How do you reason about manual `Send` and `Sync` implementations?

### Answer
Implementing `unsafe impl Send for T {}` asserts that ownership of `T` can move to another thread safely; `unsafe impl Sync` asserts that `&T` can be used from several threads concurrently. Reason about every operation reachable through those permissions. For a wrapper around a C library handle, ask whether the library is thread-safe, thread-compatible (usable from any thread but not concurrently, so `Send` but not `Sync`), or thread-affine (only the creating thread, so neither). For data structures with raw pointers, the impls should usually be conditional: `unsafe impl<T: Send> Send for MyVec<T>`, mirroring what the type logically owns. A missing bound — say implementing `Sync` for a type that hands out `&T` without requiring `T: Sync` — is a soundness bug letting `Cell` leak across threads.

## Question 010

### Question
What is the difference between `compare_exchange` and `compare_exchange_weak`, and what is the ABA problem?

### Answer
`compare_exchange(current, new, success_order, failure_order)` atomically replaces the value only if it equals `current`, returning `Ok(previous)` or `Err(actual)`. The `_weak` variant may fail spuriously even when the values match, because on LL/SC architectures such as ARM it maps directly to load-linked/store-conditional instructions; inside a retry loop it is cheaper, while a single attempt should use the strong version. The ABA problem arises in lock-free structures: a thread reads pointer A, another thread pops A, pops B, and pushes A again, possibly reusing the same memory address, so the first thread's CAS succeeds although the structure changed underneath, corrupting it. Solutions include tagged pointers with version counters, double-word CAS, and safe memory reclamation such as epochs or hazard pointers.

## Question 011

### Question
How do lock-free data structures handle memory reclamation in Rust?

### Answer
In lock-free structures, a thread may remove a node while other threads still hold raw pointers to it, so freeing it immediately causes use-after-free. Garbage-collected languages avoid this; Rust needs explicit schemes. Epoch-based reclamation (`crossbeam-epoch`) has threads "pin" the current epoch while accessing shared data; removed nodes are deferred and freed only when all threads have advanced past the epoch in which they were retired. It is fast but a stalled thread can delay reclamation indefinitely. Hazard pointers (the `haphazard` crate) have each thread publish the pointers it is using; retired nodes are freed when no hazard pointer references them, bounding memory at the cost of more overhead per access. Reference counting with `Arc` via `arc-swap` is simpler for read-mostly data.

## Question 012

### Question
When are atomic fences needed, and what are common pitfalls with `SeqCst`?

### Answer
A fence (`std::sync::atomic::fence`) imposes ordering without being tied to a specific atomic location. A `Release` fence followed by a `Relaxed` store, paired with a `Relaxed` load followed by an `Acquire` fence, establishes the same happens-before relation as release/acquire operations; this is useful when ordering should apply only conditionally, as in `Arc`'s drop, which uses a `Relaxed` decrement plus an `Acquire` fence only when the count reaches zero. Pitfalls: `SeqCst` is often used as a "safe default", but it only guarantees a single total order among `SeqCst` operations themselves, and mixing it with weaker operations does not fix incorrect algorithms. It also has real costs on ARM. Correct lock-free code needs reasoning in terms of happens-before, verified with `loom`.

## Question 013

### Question
How does inline assembly work in Rust?

### Answer
The `asm!` macro, stable since Rust 1.59 for x86, ARM, AArch64, RISC-V, and several other architectures, embeds assembly inside an `unsafe` block. Operands are declared with direction and register class — `in(reg) x`, `out("rax") y`, `inout(reg) z`, `lateout`, `const`, and `sym` — and the compiler allocates registers and substitutes them into the template string. Options like `pure`, `nomem`, `readonly`, `nostack`, and `preserves_flags` tell the optimizer what the assembly does not do, allowing better code around it; incorrect options cause miscompilation. `global_asm!` emits top-level assembly such as boot code, and `naked` functions (stabilized in Rust 1.88) contain only assembly with no prologue or epilogue. Use inline assembly for operations without intrinsics: special CPU instructions, context switching, or precise timing.

## Question 014

### Question
What guarantees does `Pin` provide in unsafe code, including the drop guarantee?

### Answer
Pinning promises that once a `!Unpin` value is pinned, its memory will not be moved or invalidated until its destructor runs. This "drop guarantee" means memory of pinned data cannot be reused without `drop` being called first, which allows intrusive data structures — such as a pinned future registering a pointer to itself in a waiter list and unregistering in `Drop`. Unsafe code that hands out `Pin<&mut T>` must uphold this: pin projection must be structural only for fields that are themselves pinned, the type must not implement `Unpin` if it relies on pinning, `Drop` must treat `self` as pinned, and the type must not offer moves out of pinned fields. `mem::forget` on a `Pin<Box<T>>` is allowed because the memory is leaked, never reused.

## Question 015

### Question
How is an `async fn` compiled, and why can futures become very large?

### Answer
The compiler transforms each `async fn` into an anonymous enum-like state machine: one variant per suspension point, holding the local variables live across that `.await` and the sub-future being awaited. Calling the function constructs this value; polling advances it. Because sub-futures are stored inline, a future's size includes the sizes of nested futures, and the layout optimizer may not overlap variants perfectly. Deep async call chains or large local buffers can therefore create futures of tens or hundreds of kilobytes, which are copied when moved and can overflow stacks when spawned or nested. Mitigations: `Box::pin` large or recursive sub-futures (recursion requires boxing anyway), move big buffers to the heap, and check sizes with `size_of_val(&fut)` or Clippy's `large_futures` lint.

## Question 016

### Question
How would you write a minimal async executor?

### Answer
A minimal single-threaded executor needs a task queue, task wrappers, and a waker. Each task holds a `Pin<Box<dyn Future<Output = ()>>>`. The waker, created through `std::task::Wake` on an `Arc<Task>` (simplest) or a manual `RawWakerVTable`, pushes the task back into a queue, such as a channel sender, when `wake()` is called. The run loop pops a task, constructs a `Context` from its waker, and calls `poll`; if the result is `Pending`, the task is set aside until woken. For `block_on`, a waker can unpark the current thread, and the loop parks while waiting. Real runtimes add an I/O reactor, timers, work-stealing across threads, task budgets, and careful lifecycle management, but this core shows why futures do nothing without polling.

## Question 017

### Question
What is the waker contract, and what bugs arise from violating it?

### Answer
When a future returns `Poll::Pending`, it must ensure that the most recent waker passed in the `Context` will be woken when progress is possible; otherwise the task sleeps forever, which is a lost wakeup. Each poll may provide a different waker, because the task may have moved to another executor or another `select!` branch, so implementations must store the latest one, typically via `waker.will_wake(&old)` checks and replacement. Executors may also poll spuriously, so futures must tolerate being polled when not ready. Common bugs: registering the waker only on the first poll, races where the event fires between checking readiness and registering the waker (fixed by registering first, then re-checking), and calling `wake` while holding a lock that the woken task needs immediately, causing contention.

## Question 018

### Question
How does Tokio schedule tasks, and what is cooperative budgeting?

### Answer
Tokio's multi-threaded runtime uses work stealing: each worker thread has a local run queue, and idle workers steal tasks from busy ones, balancing load while keeping cache locality. A LIFO slot optimizes message-passing patterns by running a newly woken task immediately on the same thread. Because scheduling is cooperative, a task that is always ready, such as one looping over a channel that never empties, could starve others. Tokio counters this with a cooperative budget: each task gets a budget of operations per poll, 128 by default, and Tokio resources start returning `Pending` once it is exhausted, forcing a yield. Code doing CPU work without touching Tokio resources is not covered and must yield explicitly with `tokio::task::yield_now()` or move work off the runtime.

## Question 019

### Question
What is structured concurrency, and how is it achieved in async Rust?

### Answer
Structured concurrency means child tasks cannot outlive the scope that created them, so errors propagate upward and cancellation propagates downward, much like function calls. `tokio::spawn` is unstructured: spawned tasks are detached and keep running if the handle is dropped, which can leak work and lose errors. Approaches: prefer `join!`, `try_join!`, and `FuturesUnordered` for in-task concurrency, which are naturally scoped; use `JoinSet`, which aborts all its tasks when dropped and lets you collect results; propagate cancellation with `CancellationToken` child tokens; and wrap `JoinHandle`s in abort-on-drop guards. Fully scoped spawning with borrowed data is hard in async Rust because futures can be leaked with `mem::forget`, making it unsound to rely on drop for joining.

## Question 020

### Question
Why does async Rust lack async drop, and how do you handle async cleanup?

### Answer
`Drop::drop` is synchronous, so a destructor cannot `.await` — for example to send a protocol-level close message, flush a buffer over the network, or commit or roll back a transaction. Async drop is being designed but remains unstable because of hard questions: what happens when a future is dropped outside an async context, how cancellation and panics interact, and how to guarantee it runs. Current patterns: provide explicit `async fn close(self)` or `shutdown()` methods and document that they must be called; in `Drop`, fall back to best-effort cleanup such as spawning a cleanup task if a runtime handle is available, or logging a warning; use RAII for purely synchronous resources; and design protocols to tolerate abrupt disconnects, since processes can always crash.

## Question 021

### Question
How does completion-based I/O such as `io_uring` differ from readiness-based I/O?

### Answer
Readiness-based I/O (epoll, kqueue) tells the program when a socket is ready, then the program performs a non-blocking syscall with its own buffer; Rust's `AsyncRead` with `&mut [u8]` buffers fits this model, and cancellation is trivial because the kernel never holds the buffer. Completion-based I/O (`io_uring`, Windows IOCP) submits operations with a buffer, and the kernel completes them asynchronously, reducing syscalls and enabling true async file I/O. The problem for Rust is ownership: if the future is dropped, the kernel may still write into the buffer, so APIs must take ownership of buffers and return them on completion, as `tokio-uring`, `monoio`, and `glommio` do. This makes completion-based runtimes incompatible with standard `AsyncRead` traits.

## Question 022

### Question
What is the Tower `Service` trait, and why does it have `poll_ready`?

### Answer
Tower models any request-response operation as `trait Service<Request> { type Response; type Error; type Future; fn poll_ready(&mut self, cx: &mut Context<'_>) -> Poll<Result<(), Self::Error>>; fn call(&mut self, req: Request) -> Self::Future; }`. Clients, servers, and middleware are all services, and `Layer`s wrap services to add timeouts, retries, rate limiting, load balancing, and tracing, composing generically across Hyper, Axum, and Tonic. `poll_ready` provides backpressure: a caller must wait until the service declares readiness before calling, allowing concurrency limiters or connection pools to signal capacity rather than buffer unboundedly. Subtleties: readiness is reserved by the service instance, so clones must each call `poll_ready`; and `call` without prior readiness may panic. Its complexity is why Axum hides it behind simpler handler functions.

## Question 023

### Question
How do you design a library that works with multiple async runtimes?

### Answer
Runtime coupling usually comes from spawning tasks, timers, and I/O types. To stay runtime-agnostic, write core logic against generic traits and futures: accept `AsyncRead`/`AsyncWrite` implementations (Tokio's or `futures`' traits, bridged with `tokio-util::compat`), avoid spawning internally, and return futures or streams for callers to drive. Timers can be abstracted behind a trait or passed in by callers. Alternatively, follow the sans-I/O pattern: implement the protocol as a pure state machine that consumes bytes and produces events, with thin adapters for each runtime, as `quinn-proto` and `h2`-style designs do, which also makes testing deterministic. Feature flags selecting runtime backends are a fallback but multiply the testing matrix and risk feature unification conflicts.

## Question 024

### Question
How do panics and cancellation propagate in async tasks?

### Answer
When a task spawned with `tokio::spawn` panics, the runtime catches the panic, so other tasks continue running, and the `JoinHandle` resolves to `Err(JoinError)` with `is_panic() == true`; the payload can be re-raised with `resume_unwind`. If nobody awaits the handle, the panic is effectively silent except for the default panic hook output, which is why production services should monitor and await handles, or configure the runtime's `unhandled_panic` behavior to shut down. `JoinHandle::abort()` cancels a task at its next `.await`, yielding `JoinError` with `is_cancelled()`. Panics inside `join!` or `select!` propagate to the containing task normally. Mutex poisoning does not apply to Tokio's mutex, so shared state may be left inconsistent by a panicking task.

## Question 025

### Question
What is the status of specialization in Rust, and how do you work around its absence?

### Answer
Specialization would allow a more specific trait impl to override a blanket impl — for example a faster `ToString` for `str` than the generic `Display`-based one. The full `specialization` feature is unstable and known to be unsound in combination with lifetimes, because trait selection would depend on lifetimes that are erased before code generation. The standard library uses a restricted, internal `min_specialization` for optimizations such as `Vec::extend` from slices of `Copy` types. On stable, workarounds include autoref-based specialization in macros (method resolution prefers `&self` impls over `&&self`), designing traits with provided methods that implementations override, explicit separate traits or methods for fast paths, and `TypeId` checks with `Any` for `'static` types, which LLVM usually optimizes away.

## Question 026

### Question
What changed about lifetime capture in `impl Trait` return types, and what is `use<..>`?

### Answer
A return-position `impl Trait` is an opaque type, and it matters which generic parameters and lifetimes the hidden type may depend on. Historically, in edition 2021 and earlier, opaque types in free functions captured all type parameters but only the lifetimes explicitly mentioned in bounds, which led to the `+ '_` and "Captures" trick workarounds. In the 2024 edition, return-position `impl Trait` captures all in-scope generic parameters, including lifetimes, by default, matching async functions and making the common case just work. Precise capturing syntax, `impl Trait + use<'a, T>` (stable since Rust 1.82), lets you list exactly what is captured, so you can opt out of capturing a lifetime and allow callers to keep using the borrowed argument while holding the returned value.

## Question 027

### Question
What are implied bounds and associated type bounds?

### Answer
Implied bounds are constraints the compiler infers from types appearing in a signature, so you do not have to write them. If a function takes `&'a T`, the compiler knows `T: 'a`, because a reference cannot outlive its referent; a struct `Ref<'a, T>(&'a T)` likewise implies `T: 'a` wherever it appears. However, explicit bounds declared on a struct's generic parameters, such as `struct Wrapper<T: Clone>`, are not implied: they must be repeated on every `impl` and function using the type, which is a known ergonomic gap and a reason to avoid bounds on struct definitions. Associated type bounds, stabilized in Rust 1.79, allow writing `T: Iterator<Item: Display>` instead of introducing an extra parameter or `where T::Item: Display`. They shorten complex signatures, notably in `impl Trait` positions such as `impl Iterator<Item: AsRef<str>>`.

## Question 028

### Question
How do you use trait objects for traits with generic methods?

### Answer
Generic methods make a trait dyn-incompatible because a vtable cannot hold every instantiation. Common techniques: exclude generic convenience methods from the vtable with `where Self: Sized`, offering a dyn-compatible core plus generic helpers. Use type erasure by converting generic parameters to trait objects at the boundary, for example a core method `fn visit(&mut self, v: &mut dyn Visitor)` wrapped by a generic `fn visit_with<V: Visitor>`. Provide an "erased" twin trait with a blanket impl from the generic one, which is what `erased-serde` does for `Serializer` and `Deserializer`. Or redesign the API to use enums or concrete types. Choosing the split between static and dynamic parts deliberately is a key part of designing extensible libraries.

## Question 029

### Question
What type erasure techniques exist in Rust?

### Answer
Type erasure hides concrete types behind a uniform interface. The primary tool is the trait object (`Box<dyn Trait>`, `Arc<dyn Trait>`, `&dyn Trait`), whose vtable stores methods, size, alignment, and destructor. `dyn Any` adds runtime type identification and downcasting. For dyn-incompatible traits, erased twin traits with blanket impls bridge generic and dynamic worlds. Lower-level erasure uses raw pointers plus manually built function-pointer tables, as in `RawWakerVTable`, or custom vtables for thin pointers, as in `anyhow::Error`, which stores the vtable inside the allocation to keep the handle one pointer wide. Closures stored as `Box<dyn FnMut>` erase callback types. Erasure trades compile-time knowledge and inlining for flexibility, smaller binaries, and stable ABIs.

## Question 030

### Question
How do you design large-scale error handling in a Rust system?

### Answer
At scale, error handling must serve three audiences: code that reacts to errors, operators reading logs, and end users. Define errors per layer: domain errors as rich enums at module boundaries, and infrastructure errors wrapped with context rather than leaked upward. Keep the causal chain through `source()` so reports show the full path, but avoid duplicating cause text in `Display`. Assign stable error codes or kinds for APIs and metrics, decoupled from internal messages, and map them to HTTP or gRPC statuses in one place. Capture backtraces or `tracing` span context where errors originate. Distinguish transient from permanent errors so retry layers can decide. Install a panic hook that logs structured data. Avoid stringly-typed errors and giant global enums that couple every module.

## Question 031

### Question
How do you control enum and struct sizes for performance?

### Answer
An enum is as large as its largest variant plus any tag, so one big variant bloats every value, including in vectors and futures. Clippy's `large_enum_variant` lint flags this; the fix is boxing the large payload (`Variant(Box<Big>)`), trading an allocation for compactness on the common path. Error types matter especially, since `Result<T, E>` is carried everywhere: boxing the error keeps the success path small, which is part of why `anyhow::Error` is one pointer wide. Field ordering is handled by the compiler for `repr(Rust)`, but choosing smaller integer types, `NonZero` types for niches, `Box<str>` instead of `String`, and bit packing reduces footprint further. Use `std::mem::size_of` assertions in tests to prevent regressions in hot types.

## Question 032

### Question
How do you choose a global allocator, and what effects can it have?

### Answer
The system allocator varies by platform: glibc malloc on Linux, which can fragment badly and scale poorly in heavily multi-threaded services; musl's allocator, which is notoriously slow; and the Windows heap. Replacing it with `mimalloc` or `jemalloc` via `#[global_allocator]` often brings 10–30% throughput improvements for allocation-heavy servers and more stable memory usage over long uptimes, because these allocators use thread-local caches and better size-class management. jemalloc also offers heap profiling and statistics. The trade-offs are larger binaries, different memory return behavior to the OS, and build complexity on some platforms. The decision should be benchmarked under realistic load and long runs, since fragmentation issues may appear only after days. Reducing allocations often helps more than switching allocators.

## Question 033

### Question
How do you eliminate bounds checks without resorting to unsafe code?

### Answer
Bounds checks are cheap individually but can block vectorization in hot loops. Prefer iterators and `zip`, which avoid indexing entirely. When indexing is necessary, give the optimizer proof: re-slice up front (`let a = &a[..n]; let b = &b[..n];`) so all later indices below `n` are known valid, or assert lengths once (`assert!(i < v.len())`) before a loop. Use `chunks_exact` or fixed-size arrays (`&[f32; 4]` via `try_into()`), whose lengths are known statically. Patterns like `for i in 0..v.len()` usually optimize well, while computed indices often do not. Check generated assembly with `cargo asm` or Compiler Explorer. Only after that should you consider `get_unchecked`, with a `SAFETY` comment and benchmarks proving the gain.

## Question 034

### Question
How do you verify what the compiler actually generates?

### Answer
Reasoning about performance requires looking at the output. Compiler Explorer (godbolt.org) shows assembly for small snippets with selectable compiler flags and versions. For real projects, `cargo-show-asm` (`cargo asm crate::path::function`) prints assembly, LLVM IR, or MIR for a specific function, though aggressive inlining may make small functions disappear, so mark them `#[inline(never)]` temporarily. Look for vectorized instructions (`vaddps`, `vfmadd`), remaining bounds-check branches to panic functions, unexpected calls to `memcpy` from large moves, and allocation calls in loops. `cargo llvm-lines` reveals which generic functions generate the most code. Pair inspection with benchmarks, since shorter assembly is not always faster and micro-architectural effects matter.

## Question 035

### Question
How do you reduce lock contention in highly concurrent Rust services?

### Answer
First measure — contention shows up as threads blocked in lock functions in profiles or as poor scaling with core count. Techniques: shorten critical sections by computing outside the lock and only swapping results in; shard state into N independently locked partitions selected by key hash, which `dashmap` implements for maps; use read-copy-update for read-mostly data, publishing immutable snapshots through `arc-swap` so readers never block; replace counters with atomics or per-thread accumulators merged periodically; and switch to faster lock implementations — `parking_lot` historically, though `std` locks became futex-based and competitive in Rust 1.62. At a design level, partition ownership so each core or actor owns its data, as thread-per-core architectures do, eliminating sharing instead of optimizing it.

## Question 036

### Question
How do you optimize async services for throughput and latency?

### Answer
Common levers: reduce per-request allocations — reuse buffers, use `Bytes` for shared payloads, avoid cloning large structures — and keep futures small so spawning and moving are cheap. Avoid spawning a task for trivial work; use `join!` or `FuturesUnordered` within a task when it suffices. Keep blocking and CPU-heavy work off executor threads, and batch operations such as database writes or network flushes. Tune the runtime: worker count, `event_interval`, and, for some workloads, a thread-per-core design with current-thread runtimes to improve cache locality. Use connection pooling and HTTP keep-alive, and set timeouts everywhere to bound tail latency. Measure with `tokio-console`, latency histograms (p99, p999), and flame graphs under realistic load rather than single-request microbenchmarks.

## Question 037

### Question
What is the `bytes` crate, and how does it enable zero-copy networking?

### Answer
`bytes::Bytes` is a cheaply cloneable, sliceable, immutable byte buffer: cloning increments a reference count, and slicing creates a new view into the same allocation without copying. `BytesMut` is its mutable, growable counterpart that can be frozen into `Bytes` or split into independent parts. A network stack can read data into a single `BytesMut`, split off each complete frame as `Bytes`, and pass those frames to different tasks or parsers without copying, while the underlying memory is freed when all views are dropped. Tokio, Hyper, Tonic, and Axum use it pervasively. The `Buf` and `BufMut` traits abstract over sequential reading and writing, including non-contiguous chains. Caveat: a small slice keeps the entire original allocation alive, which can cause memory retention.

## Question 038

### Question
How do you improve compile times in a large Rust codebase?

### Answer
Measure first with `cargo build --timings`, which shows per-crate durations and parallelism, and with `-Z self-profile` or `cargo llvm-lines` for hot spots. Structural fixes: split monolithic crates into a wider, shallower dependency graph to increase parallelism and incremental reuse; keep frequently changed code out of crates that many others depend on; reduce monomorphization with non-generic inner functions; and limit heavy proc macros and their dependencies. Toolchain options: use a faster linker such as `mold` or `lld` (now default on x86_64 Linux in recent versions), enable the Cranelift backend for debug builds, lower debug info (`debug = "line-tables-only"`), and use `sccache` for shared CI caching. Audit dependencies with `cargo tree` and disable unused default features.

## Question 039

### Question
How do you prevent performance regressions in CI?

### Answer
Performance should be tested like correctness, but noise makes it harder. Run benchmarks with `criterion` or `divan` on dedicated or at least consistent hardware, since shared CI runners can vary by 10% or more. Alternatively, measure instruction counts and cache misses with `iai-callgrind`, which runs under Valgrind and gives deterministic results suitable for strict CI gates, although instruction counts do not capture everything. Services like Bencher or CodSpeed track history, detect statistically significant changes, and comment on pull requests. Also track binary size, compile times, and memory usage. Keep benchmarks representative of real workloads and maintain them with code changes. For critical systems, add load tests with latency percentiles before releases, because microbenchmarks miss contention and I/O effects.

## Question 040

### Question
Why does `HashMap` use SipHash by default, and when should you change the hasher?

### Answer
`std::collections::HashMap` defaults to SipHash-1-3 with random keys per map, which resists HashDoS attacks: an attacker who can choose keys — for instance HTTP header names or JSON object keys — cannot craft inputs that all collide and degrade the map to O(n) per operation. The cost is that SipHash is relatively slow for small keys such as integers. When keys are not attacker-controlled — compiler internals, numeric IDs, internal caches — faster hashers like `FxHash` (`rustc-hash`), `ahash`, or `foldhash` can significantly speed up map-heavy code. Swap them via the hasher generic parameter, for example `HashMap<K, V, FxBuildHasher>`. Never use a weak, deterministic hasher on untrusted input in a network service, and be aware that iteration order also changes with the hasher.

## Question 041

### Question
How do you structure a large Rust workspace?

### Answer
Good structure balances compile times, architectural boundaries, and ergonomics. Typical layout: a `crates/` directory with focused crates — domain models with minimal dependencies, application services, infrastructure adapters such as database and HTTP clients, API or server crates, and thin binaries that wire everything together. Dependency direction should point inward toward the domain, enforced naturally by crate boundaries since cycles are impossible. Centralize versions in `[workspace.dependencies]` and shared settings in `[workspace.package]` and `[workspace.lints]`. Use `pub(crate)` aggressively so each crate exposes a deliberate API. Avoid too many tiny crates, which add overhead, and avoid "utils" crates that everything depends on, since they become compile-time bottlenecks. `cargo-hakari` can manage feature unification for faster builds.

## Question 042

### Question
How do you implement hexagonal architecture in Rust?

### Answer
Hexagonal (ports and adapters) architecture isolates domain logic from infrastructure. In Rust, ports are traits defined in the domain or application crate — `trait OrderRepository { async fn save(&self, o: &Order) -> Result<(), RepoError>; }` — and adapters implement them in separate crates for PostgreSQL, HTTP clients, or message brokers. The domain crate does not depend on `sqlx` or `axum`, which keeps it fast to compile and easy to test with in-memory fakes. Services take ports as generics (`OrderService<R: OrderRepository>`), giving static dispatch, or as `Arc<dyn OrderRepository>`, giving simpler types and faster compiles. Map infrastructure errors to domain errors at the adapter boundary. Avoid over-abstracting every dependency; ports belong where substitution or isolation is genuinely needed.

## Question 043

### Question
How is dependency injection done in Rust?

### Answer
Rust has no reflection-based DI container tradition; dependencies are passed explicitly, which is usually clearer. Constructor injection is standard: a service struct holds its dependencies, either as generic parameters bound by traits or as `Arc<dyn Trait>` fields, and a composition root — typically `main` or a `build_app` function — constructs everything once and passes it down. Web frameworks provide shared application state: Axum's `State<AppState>` with `FromRef` lets handlers extract only the sub-dependencies they need. Generics give zero-cost dispatch but can lead to type parameter explosion across layers; trait objects keep signatures simple at the cost of dynamic dispatch, which is negligible relative to I/O. Crates like `shaku` exist, but most teams find explicit wiring sufficient.

## Question 044

### Question
How do you build a plugin system in Rust?

### Answer
Rust has no stable ABI: trait objects, generics, and standard types may change layout between compiler versions, so loading `.so` or `.dll` plugins compiled separately with `libloading` is fragile unless both sides use the exact same compiler and dependency versions. Options: expose a C ABI with `#[repr(C)]` types and `extern "C"` function tables, which is stable but low-level; use `abi_stable` or `stabby`, which provide FFI-safe equivalents of `Vec`, `String`, and trait objects with load-time layout checking; use WebAssembly with Wasmtime and the component model, giving sandboxing, language independence, and versioned interfaces at some performance cost; embed a scripting language such as Lua (`mlua`) or Rhai; or run plugins as separate processes communicating over IPC or gRPC for maximum isolation.

## Question 045

### Question
How do you integrate Rust with C++?

### Answer
For plain C interfaces, `bindgen` and `cbindgen` suffice, but C++ templates, classes, exceptions, and overloading cannot cross a C ABI directly. The `cxx` crate provides a safe bridge: you declare shared types and functions in a `#[cxx::bridge]` module, and it generates matching Rust and C++ glue that is checked on both sides, supporting `std::string`, `std::vector`, `std::unique_ptr`, `Box`, `Vec`, slices, and opaque types. It is used in Chromium and large mixed codebases. `autocxx` generates bindings to existing C++ headers automatically, building on `bindgen`. Exceptions must not cross the boundary; `cxx` converts them to `Result`. Ownership must be explicit: decide which side frees each object, and prefer opaque handles over sharing complex layouts.

## Question 046

### Question
How would you migrate a C or C++ codebase to Rust incrementally?

### Answer
Rewriting everything at once is risky; incremental migration keeps the system shippable. Start by identifying components with high value and clean boundaries: parsers of untrusted input, security-sensitive code, or modules with a history of memory-safety bugs. Introduce Rust as a library linked into the existing build (CMake and Cargo integration via `corrosion` or custom build steps), exposing a C ABI or using `cxx`. Write characterization tests against the old implementation first, and run old and new side by side with differential testing or fuzzing to compare outputs. Replace modules one at a time, moving the boundary gradually. Invest early in build, CI, and team training, and accept temporary FFI overhead. Projects like Firefox, Android, and the Linux kernel follow this approach.

## Question 047

### Question
What is the Entity Component System (ECS) architecture, and why is it popular in Rust?

### Answer
ECS separates identity, data, and behavior: entities are plain IDs, components are data structs attached to entities, and systems are functions that query entities with specific component sets and operate on them. Components are stored in archetype tables or sparse sets, typically in a struct-of-arrays layout, giving cache-efficient iteration and natural parallelism, since a scheduler can run systems concurrently when their component access does not conflict. ECS fits Rust especially well because it avoids object graphs with shared mutable references; borrow conflicts become explicit system parameters that the scheduler checks. Bevy is the most prominent Rust ECS engine, and `hecs` and `specs` are standalone libraries. Beyond games, ECS ideas apply to simulations and data processing pipelines.

## Question 048

### Question
What GUI approaches exist in Rust, and how do they handle state?

### Answer
Rust GUI architectures avoid shared mutable widget trees, which clash with ownership. Immediate-mode toolkits such as `egui` rebuild the UI each frame from application state, so state lives in plain structs and rendering is a function of that state — simple and great for tools, though layout control is limited. Elm-style frameworks like `iced` use a model, messages, and an update function, so state changes are centralized and testable. Declarative retained-mode frameworks — Slint with its DSL, Dioxus, and Xilem — use reactive signals or diffing. Tauri builds desktop apps with a web frontend and Rust backend commands. GPU-rendered UIs typically sit on `wgpu`. Choosing among them involves maturity, accessibility, native look, and binary size.

## Question 049

### Question
How do you design a database access layer in Rust?

### Answer
Decide first between raw SQL with compile-time checking (`sqlx`), a typed query builder (Diesel, SeaQuery), or an ORM (SeaORM); many Rust teams prefer explicit SQL for transparency. Encapsulate queries behind repository traits or modules aligned with aggregates, returning domain types rather than row structs. Transactions are the main design challenge: pass `&mut Transaction` or a generic executor (`impl Executor`) into repository methods so callers control boundaries, or use a unit-of-work object. Use a connection pool sized against database limits, set statement timeouts, and handle retries for serialization failures explicitly. Run migrations through versioned tooling. For testing, use real databases in containers rather than mocks, ideally with per-test transactions rolled back or isolated schemas for parallelism.

## Question 050

### Question
How do you build observability into a Rust service?

### Answer
Observability rests on three signals. Traces: instrument with `tracing` spans — `#[instrument]` on handlers and important functions, with fields such as request ID and user ID — and export via `tracing-opentelemetry` to Jaeger, Tempo, or a vendor, propagating context across services through HTTP headers. Logs: emit structured JSON through `tracing-subscriber`, correlated automatically with span IDs, and control verbosity per module with `EnvFilter`. Metrics: use the `metrics` crate or OpenTelemetry metrics for counters, gauges, and latency histograms, exported to Prometheus. Add health and readiness endpoints, and `tokio-console` or runtime metrics for diagnosing scheduler issues. Watch cardinality, since high-cardinality labels such as user IDs in metrics explode storage, and sample traces in high-traffic environments.

## Question 051

### Question
How do you implement resilience patterns such as timeouts, retries, and circuit breakers in Rust?

### Answer
Every network call needs a timeout: wrap futures with `tokio::time::timeout`, or apply Tower's `TimeoutLayer` to whole clients, and set connect and read timeouts on HTTP clients. Retries should only target transient, idempotent operations, use exponential backoff with jitter to avoid synchronized retry storms, and be bounded by a total deadline; crates like `backoff`, `tokio-retry`, and Tower's `retry` with a custom `Policy` implement this, and retry budgets cap retries as a fraction of normal traffic. Circuit breakers stop calling a failing dependency for a cool-down period and fail fast instead, protecting both sides. Bulkheads isolate resources per dependency with separate semaphores or pools. Combine these with load shedding and propagated deadlines so a slow dependency cannot exhaust the whole service.

## Question 052

### Question
What are the limits of Rust's memory-safety guarantees?

### Answer
Safe Rust prevents memory corruption and data races, but many bug classes remain. Logic errors, integer overflow in release builds (which wraps), deadlocks, resource leaks, and denial of service through unbounded allocation or algorithmic complexity are all possible. Panics can crash services. Unsafe code anywhere in the dependency tree — including the standard library and FFI into C libraries — can introduce undefined behavior that affects safe code. Supply-chain attacks via build scripts and proc macros run arbitrary code at build time. Injection vulnerabilities such as SQL or command injection, path traversal, and timing side channels are not addressed by the type system. Rust removes roughly the 70% of security issues that large vendors attribute to memory safety, but threat modeling, review, and testing remain necessary.

## Question 053

### Question
How do you govern unsafe code in a team or organization?

### Answer
Treat unsafe code as a reviewed, budgeted resource. Set policies: forbid it by default with `#![forbid(unsafe_code)]` in crates that do not need it, and enable lints like `unsafe_op_in_unsafe_fn`, Clippy's `undocumented_unsafe_blocks`, and `multiple_unsafe_ops_per_block`. Require `SAFETY` comments justifying each block and `# Safety` docs on each unsafe function. Concentrate unsafe code in small, well-tested modules with designated reviewers who understand the aliasing model. Run Miri, sanitizers, and fuzzing in CI for those modules. Audit dependencies with `cargo-geiger` to measure unsafe usage and `cargo vet` to record reviews. Prefer established crates over hand-written unsafe code, and periodically revisit whether unsafe optimizations still pay off as the compiler improves.

## Question 054

### Question
What should you consider when writing cryptographic or security-sensitive code in Rust?

### Answer
Never implement cryptographic primitives yourself; use audited libraries — `rustls` for TLS, `ring` or `aws-lc-rs` for primitives, RustCrypto crates for specific algorithms, and `argon2` for password hashing. Comparisons of secrets must be constant-time to avoid timing side channels, using `subtle::ConstantTimeEq` rather than `==`, which may short-circuit. Clear secrets from memory with `zeroize`, though copies created by moves or reallocations make this best-effort, and use `secrecy::SecretBox` to prevent accidental logging through `Debug`. Use the operating system's CSPRNG via `getrandom` or `rand::rngs::OsRng`. Validate all untrusted input with size limits. Be aware that the optimizer may undermine constant-time code, so prefer libraries designed with that in mind, and keep dependencies updated against advisories.

## Question 055

### Question
How do you safely process untrusted input in Rust services?

### Answer
Memory safety prevents exploits like buffer overflows, but denial of service remains the main threat. Enforce limits at every layer: maximum request body size (Tower's `RequestBodyLimitLayer`), maximum header count and size, maximum JSON nesting depth and string length, decompression ratio limits to prevent zip bombs, and maximum collection sizes when deserializing — never preallocate based on a length field from the input. Avoid recursion on attacker-controlled depth, or bound it, since stack overflow aborts the process. Use timeouts for slow-loris attacks. Use hashers resistant to HashDoS for maps keyed by input. Prefer parsers that reject rather than repair ambiguous input. Fuzz parsers continuously, and run untrusted processing — image decoding, document conversion — in separate processes or sandboxes when possible.

## Question 056

### Question
How do you manage MSRV and reproducible builds?

### Answer
The minimum supported Rust version (MSRV) is the oldest compiler a crate promises to support. Declare it with `rust-version` in `Cargo.toml`; since Rust 1.84, Cargo's resolver can respect it and pick dependency versions compatible with that compiler. Test MSRV in CI with a pinned toolchain. Libraries often support versions from 6 to 12 months back, while applications can use the latest stable. Policies differ on whether raising MSRV is a breaking change; document yours. For reproducibility, pin the toolchain with `rust-toolchain.toml`, commit `Cargo.lock`, use `--locked` in CI, and vendor dependencies (`cargo vendor`) for air-gapped or long-term builds. Bit-for-bit reproducible binaries additionally require remapping absolute paths with `--remap-path-prefix` and controlling embedded timestamps.

## Question 057

### Question
How do you design Cargo features for a large library?

### Answer
Because features are unified across the dependency graph, they must be strictly additive: enabling a feature may add APIs or dependencies but must never remove items or change existing behavior, or two dependents may break each other. Avoid mutually exclusive features such as `backend-a` versus `backend-b`; use runtime configuration or separate crates instead. Keep the default feature set small, documenting each feature and gating optional dependencies with the `dep:` syntax so implicit features are not created. Use `#[cfg_attr(docsrs, doc(cfg(feature = "...")))]` so docs show requirements. Test feature combinations with `cargo hack --each-feature` or `--feature-powerset`, since untested combinations often fail to compile. Removing or renaming a feature is a breaking change, so plan names carefully.

## Question 058

### Question
How do you test concurrent code systematically?

### Answer
Ordinary tests rarely expose concurrency bugs because problematic interleavings are rare. `loom` replaces `std::sync` and atomic types with instrumented versions in tests and exhaustively explores possible thread interleavings and weak-memory behaviors within bounds, finding data races, deadlocks, and ordering bugs deterministically; Tokio uses it heavily. `shuttle` performs randomized schedule exploration, scaling to larger tests. For distributed or async systems, deterministic simulation testing runs the entire system on a simulated clock, network, and disk with a seeded random scheduler — `turmoil` for Tokio networking or custom harnesses like FoundationDB-style simulators — making rare failures reproducible from a seed. ThreadSanitizer and Miri detect data races in unsafe code. Stress tests on many-core machines complement these tools.

## Question 059

### Question
What formal verification tools exist for Rust?

### Answer
Rust's strong type system makes it a good target for verification. Kani, developed by AWS, is a bounded model checker: you write proof harnesses with symbolic inputs (`kani::any()`) and assertions, and it exhaustively proves the absence of panics, overflow, and undefined behavior in unsafe code up to given bounds; it is used to verify parts of the standard library and Firecracker. Prusti and Creusot are deductive verifiers where you annotate functions with pre- and postconditions and loop invariants, proving functional correctness. Verus targets systems code with a verification-friendly dialect. Flux adds refinement types. These tools require effort and expertise, so they are applied selectively to critical components such as parsers, cryptography, and unsafe data structures, complementing testing.

## Question 060

### Question
How do you use sanitizers with Rust?

### Answer
Sanitizers instrument compiled code to detect errors at runtime with much lower overhead than Miri and with support for FFI. On nightly, `RUSTFLAGS="-Zsanitizer=address"` enables AddressSanitizer for use-after-free, buffer overflows, and leaks; `thread` enables ThreadSanitizer for data races; `memory` enables MemorySanitizer for uninitialized reads; and others include leak, hardware-assisted, and control-flow integrity. Use `-Zbuild-std` to also instrument the standard library, which avoids false positives, particularly for ThreadSanitizer and MemorySanitizer. Sanitizers are most valuable for crates with unsafe code or C dependencies and pair naturally with fuzzing, since `cargo fuzz` enables AddressSanitizer by default. Mixing Rust and C code compiled with the same sanitizer catches bugs at the language boundary.

## Question 061

### Question
How do you choose a panic strategy for production?

### Answer
With `panic = "unwind"` (default), a panic unwinds the stack, running destructors, and can be caught at boundaries: Tokio isolates panics per task, thread pools survive worker panics, and web frameworks can convert handler panics into 500 responses via `CatchPanicLayer`. The risk is continuing with corrupted shared state; standard mutexes are poisoned for that reason. With `panic = "abort"`, the process terminates immediately, producing smaller and slightly faster binaries and guaranteeing no inconsistent state survives, relying on supervisors such as systemd or Kubernetes to restart. Many services choose abort plus fast restarts for simplicity; others choose unwind to keep serving other requests. Either way, install a panic hook that logs structured details, and ensure libraries do not depend on unwinding.

## Question 062

### Question
How do you diagnose memory growth in a long-running Rust service?

### Answer
Memory growth does not always mean a leak. Possible causes: true leaks from `Rc` or `Arc` cycles, `mem::forget`, or leaked tasks holding state; unbounded caches, queues, or channels; collections that grew once and kept their capacity; `Bytes` slices retaining large buffers; and allocator fragmentation or the allocator not returning memory to the OS, common with glibc malloc in multi-threaded programs. Diagnose by tracking RSS alongside application metrics such as queue lengths, cache sizes, and task counts, and by profiling the heap with jemalloc's profiling, `heaptrack`, `bytehound`, or `dhat` to see allocation sites of live memory. Switching to jemalloc or mimalloc often resolves fragmentation. Bound every cache and queue, add TTLs, and call `shrink_to_fit` after spikes.

## Question 063

### Question
How do you make generic libraries produce good compile errors?

### Answer
Trait-heavy APIs can generate impenetrable errors. The `#[diagnostic::on_unimplemented(message = "...", label = "...", note = "...")]` attribute, stable since Rust 1.78, customizes the error when a user's type does not implement your trait — Axum uses this approach to explain handler requirements, and Bevy for system parameters. Keep bounds close to where they are needed instead of deep in internal layers, so errors point at user code. Provide `debug_handler`-style proc macros that check signatures and emit targeted errors. Use sealed traits with clear documentation, prefer concrete types in public signatures when generics add little, and add `compile_fail` doc tests that confirm misuse produces errors. In proc macros, return `syn::Error` with precise spans rather than panicking.

## Question 064

### Question
What are best practices for writing procedural macros?

### Answer
Keep the macro thin: parse with `syn`, delegate validation and generation to plain functions, and generate code that calls into a regular runtime crate, so most logic is ordinary, testable Rust. Report errors with `syn::Error::new_spanned` pointing to the offending tokens, combining multiple errors instead of stopping at the first, and never panic. Generate fully qualified paths (`::core::option::Option`, `::my_crate::__private::...`) to be robust against user imports, and re-export dependencies the generated code needs from your runtime crate. Preserve user spans so IDE navigation works. Minimize `syn` features, since proc macros affect compile times of every dependent. Test with `trybuild` for expected compile errors and with snapshot tests of `cargo expand` output.

## Question 065

### Question
When should code generation use macros, `const` evaluation, or build scripts?

### Answer
Each mechanism fits different needs. `const fn` and const generics compute values at compile time within the type system — lookup tables, CRC tables, configuration constants — with full type checking and no extra tooling, but they are limited to what const evaluation supports. Declarative macros generate repetitive Rust code from patterns, such as trait impls for many types, and are lightweight. Procedural macros transform syntax with arbitrary logic, ideal for derives and attribute-based DSLs, but they cost compile time and complexity. Build scripts handle generation from external inputs — protobuf schemas, C headers, SQL schemas, assets — and can invoke external tools, at the cost of rebuild-tracking complexity. Prefer the least powerful mechanism that solves the problem; checked-in generated code is also legitimate when inputs change rarely.

## Question 066

### Question
How do Rust embedded frameworks handle concurrency and interrupts?

### Answer
On microcontrollers, concurrency comes from interrupts, and data shared between interrupt handlers and main code must be protected. The basic tool is a critical section (`critical_section::with`), which disables interrupts briefly and provides a token proving exclusive access, used with `Mutex<RefCell<T>>` from `critical-section` or `embassy-sync`. RTIC (Real-Time Interrupt-driven Concurrency) uses the hardware interrupt controller as a scheduler: tasks are interrupt handlers with static priorities, and shared resources are locked using the stack resource policy, which is deadlock-free and statically analyzable. Embassy provides an async executor for embedded systems, where hardware events wake futures, enabling sequential-looking code with low power usage. The `embedded-hal` traits make drivers portable across chips.

## Question 067

### Question
How do you write Rust code with real-time latency constraints?

### Answer
Real-time code, such as audio callbacks, control loops, or robotics, must complete within bounded time, so avoid operations with unbounded or unpredictable latency on the hot path. That means no heap allocation or deallocation (preallocate buffers and use fixed-capacity containers like `heapless` or `arrayvec`), no locks that might block — use lock-free single-producer single-consumer ring buffers such as `rtrb` to communicate with non-real-time threads — no system calls, and no I/O or logging directly. Watch hidden allocations from `format!`, `Vec` growth, or dropping a `Box` in the callback; tools like `assert_no_alloc` detect them in testing. Set thread priorities and CPU affinity, avoid denormal floats, and measure worst-case latency rather than averages.

## Question 068

### Question
How is GPU programming done from Rust?

### Answer
`wgpu` is the main portable graphics and compute API, implementing the WebGPU standard over Vulkan, Metal, DirectX 12, and OpenGL, with shaders written in WGSL or converted via `naga`; it powers Bevy and many tools and also runs in browsers. Lower-level bindings exist: `ash` for Vulkan, `metal` and `objc2-metal` for Apple platforms, and `windows` crate bindings for DirectX 12. For compute, `cudarc` wraps the CUDA driver API, and projects like Rust-CUDA and `rust-gpu` compile Rust itself to PTX or SPIR-V. Typical challenges are ownership of GPU resources across frames, synchronization between CPU and GPU, and buffer layout matching shader expectations, handled with `#[repr(C)]` and `bytemuck` for safe casting of plain data to bytes.

## Question 069

### Question
What should you know about numerical and scientific computing in Rust?

### Answer
The ecosystem includes `ndarray` for n-dimensional arrays with slicing and BLAS integration, `nalgebra` and `glam` for linear algebra (glam targets graphics with SIMD-friendly fixed-size types), `faer` for high-performance dense linear algebra, `polars` for dataframes, and `num-traits` for generic numeric code. Generic numeric functions require trait bounds like `T: Float`, which are more verbose than C++ templates. Floating-point determinism across platforms is not guaranteed if code relies on fused multiply-add, different math library implementations of `sin` or `exp`, or parallel reductions whose order varies; for reproducible simulations, fix operation order, avoid non-deterministic parallel sums, and consider `libm` for consistent functions. Rust does not reassociate floating-point operations automatically, which preserves predictability but can limit vectorization of reductions.

## Question 070

### Question
How do you compare Rust and C++ when choosing a language for a new system?

### Answer
Both offer zero-cost abstractions, manual control of memory layout, and comparable performance. Rust's advantages: memory and thread safety enforced by the compiler, which removes entire bug classes and makes refactoring and concurrency safer; Cargo and a uniform ecosystem; and modern error handling and pattern matching. C++ advantages: decades of mature libraries and frameworks (game engines, Qt, CUDA tooling, scientific libraries), more flexible metaprogramming, existing team expertise, broader platform and certification support in some domains, and seamless interop with existing C++ code. Practical decision factors are the existing codebase and interop needs, availability of critical libraries, team skills and hiring, safety and security requirements, and certification constraints. Many organizations adopt Rust for new components while keeping C++ for existing systems.

## Question 071

### Question
When is Rust not a good choice?

### Answer
Rust is less suitable when development speed matters more than runtime performance or safety: quick scripts, prototypes with rapidly changing requirements, and data exploration fit Python or similar languages better. Domains whose key libraries live elsewhere — mature ML training stacks in Python, enterprise frameworks in Java or .NET, mobile UI tied to Swift or Kotlin — may impose heavy interop costs. Teams with no Rust experience face a real learning curve, and compile times can slow iteration on large projects. GUI development is still maturing, and some certified safety-critical environments require qualified toolchains (although Ferrocene now provides one). Highly dynamic, graph-heavy object models can be awkward. Choosing Rust should be justified by concrete benefits: performance, reliability, security, or resource efficiency.

## Question 072

### Question
How would you introduce Rust into an existing team?

### Answer
Start with a well-scoped project where Rust's strengths are clearly valuable — a performance-critical service, a CLI tool, or a parser handling untrusted input — rather than rewriting a core system first. Ensure some experienced Rust engineers can review code and mentor; pair programming accelerates learning of ownership and lifetimes far more than solo struggle. Set conventions early: `rustfmt`, Clippy settings, error handling strategy (`thiserror` and `anyhow`), async runtime choice, and a policy on unsafe code. Invest in CI with caching to manage compile times. Expect an initial productivity dip of a few weeks to months. Share wins with data — fewer production incidents, lower resource usage — and integrate with existing systems through FFI or service boundaries rather than requiring a big-bang migration.

## Question 073

### Question
How do you design data-heavy applications without a garbage collector?

### Answer
Without a GC, the key is making ownership explicit and mostly tree-shaped. Prefer values and clear owners: a request owns its data, a cache owns entries, and a session owns its state. Use indices or IDs into arenas or maps instead of pointer graphs, so relationships are data rather than references. Share immutable data through `Arc` snapshots and update through copy-on-write or message passing. Use borrowed views (`&str`, `&[T]`) within processing pipelines and convert to owned data only at boundaries such as storage or network output. For many short-lived allocations, use arenas freed in bulk per request or per frame. When designs require pervasive `Rc<RefCell<...>>`, revisit them; this usually signals unclear ownership rather than a limitation of Rust.

## Question 074

### Question
How do arenas with lifetimes work, and what are the trade-offs?

### Answer
An arena allocator, such as `bumpalo` or `typed-arena`, hands out references tied to the arena's lifetime: `fn alloc<'a>(&'a self, v: T) -> &'a mut T`. Because all objects live until the arena is dropped, they can freely reference each other with plain `&'a T` references, enabling cyclic and graph structures without `Rc`, indices, or unsafe code in user code. Allocation is extremely fast, and deallocation is a single bulk free. The Rust compiler uses this pattern extensively, interning types in arenas with the `'tcx` lifetime. Trade-offs: individual objects cannot be freed early, so memory grows until the arena is dropped; destructors may not run unless the arena supports it; and the arena lifetime propagates through all types that hold references, complicating APIs.

## Question 075

### Question
What are coroutines and generators in Rust, and what is their status?

### Answer
Internally, the compiler implements async functions using coroutines: functions that can suspend and resume, preserving state across yields. General-purpose coroutines and generators are not stable yet. The 2024 edition reserved the `gen` keyword for planned `gen` blocks, which would let you write iterators imperatively with `yield` — `gen { for x in data { if pred(x) { yield x; } } }` — instead of hand-coding state machines in `next`. Async generators for streams (`async gen`) are also being explored. Until stabilization, crates like `genawaiter` or `async-stream` emulate generators using async machinery or macros, and complex iterators are written as explicit structs or with `std::iter::from_fn` and `successors`. Knowing this explains why writing complex iterators by hand is still verbose in stable Rust.

## Question 076

### Question
How does Rust evolve, and how should a team relate to nightly features?

### Answer
Language and library changes go through the RFC process: a public design document discussed by the community and accepted by the relevant team. Implementations land behind feature gates on nightly, are tested, and are stabilized after a final comment period; stable releases ship every six weeks, and editions bundle the rare backward-incompatible changes every three years. Stability is a strong promise: code that compiles on stable should keep compiling. For production, rely on stable Rust; nightly features can change or be removed, and using them pins your toolchain and blocks upgrades. Acceptable nightly uses include tooling (Miri, sanitizers, `-Z` timing flags) and isolated experiments. Senior engineers follow the project roadmap and Rust blog posts to anticipate features like async drop or `gen` blocks.

## Question 077

### Question
How do you propagate tracing context across spawned tasks and threads?

### Answer
`tracing` stores the current span in thread-local state, entered while a future is polled when the future is instrumented. A task created with `tokio::spawn` starts without the parent's span, so its logs lose request context unless you attach it explicitly: `tokio::spawn(fut.instrument(tracing::Span::current()))` or `.in_current_span()`. Never hold a span's `enter()` guard across `.await`, because the task may suspend and other tasks would run inside the wrong span; use `Instrument` instead. For threads and Rayon jobs, capture `Span::current()` and enter it inside the closure. Across services, OpenTelemetry propagators inject trace context into HTTP headers or message metadata and extract it on the receiving side, linking spans into a distributed trace. Without this discipline, async logs become uncorrelated noise.

## Question 078

### Question
How would you implement a custom future combinator such as a timeout?

### Answer
A timeout combinator is a struct holding the inner future and a sleep future: `struct Timeout<F> { inner: F, delay: Sleep }`. Implementing `Future` requires pinned access to both fields, so you use `pin-project` (`#[pin_project] struct Timeout<F> { #[pin] inner: F, #[pin] delay: Sleep }`) to obtain `Pin<&mut F>` safely. In `poll`, first poll the inner future; if it is ready, return its output as `Ok`. Otherwise, poll the delay; if it is ready, return `Err(Elapsed)`; else return `Pending`. Both polls register the same waker, so whichever event happens first wakes the task. Polling the inner future first guarantees that a completed operation is not reported as a timeout. Writing such combinators clarifies how `select!`, `timeout`, and Tower middleware work internally.

## Question 079

### Question
How do you build gRPC services in Rust, and how do you handle schema evolution?

### Answer
`tonic` is the standard gRPC framework, built on Hyper and Tower. Protobuf definitions are compiled into Rust types and service traits by `tonic-build` (using `prost`) in a build script; you implement the generated async trait for the server and use generated clients elsewhere, with streaming supported in both directions. Interceptors and Tower layers add authentication, tracing, and timeouts. Schema evolution follows protobuf rules: never reuse or renumber field tags, add new fields as optional with sensible defaults, mark removed fields as `reserved`, and avoid changing field types. Since `prost` generates plain structs, unknown fields are dropped by default, which matters for proxies. Use `buf` for linting and detecting breaking changes in CI, and version packages (`v1`, `v2`) for incompatible redesigns.

## Question 080

### Question
What are the safety concerns with memory-mapped files in Rust?

### Answer
Memory-mapping a file (`memmap2::Mmap`) lets you access its contents as a `&[u8]` slice without reading it into a buffer, which is excellent for large read-mostly data such as indexes and databases. The problem is that Rust's `&[u8]` promises the bytes will not change while borrowed, but another process — or your own process through another handle — can modify or truncate the file, changing the memory underneath. Modification is undefined behavior from Rust's perspective, and truncation can cause `SIGBUS` crashes. That is why `Mmap::map` is an `unsafe` function. Mitigations: use mmap only for files your application controls, lock files advisorily, treat mapped data as untrusted and validate it, and prefer `read` or `pread` when sharing assumptions cannot be guaranteed.

## Question 081

### Question
How do you handle OS signals and child processes robustly?

### Answer
Signal handlers run asynchronously and may only perform async-signal-safe operations, so doing real work inside them — allocating, locking, logging — is undefined or deadlock-prone. Rust crates avoid this: `signal-hook` and `tokio::signal` register minimal handlers that set a flag or write to a self-pipe, and expose signals as iterators or async streams processed in normal code. Handle `SIGTERM` and `SIGINT` for graceful shutdown, and `SIGHUP` for reload if appropriate; on Windows, use console control events via `ctrl_c` or `windows` APIs. For child processes, `std::process::Command` or `tokio::process::Command` provide spawning, piping, and waiting; always reap children to avoid zombies, set `kill_on_drop` where appropriate, and enforce timeouts. Be careful with `fork` in multi-threaded programs.

## Question 082

### Question
What cross-platform issues should Rust developers handle carefully?

### Answer
Paths and OS strings differ by platform: Unix paths are arbitrary bytes, while Windows paths are potentially ill-formed UTF-16. `OsString` and `PathBuf` represent them losslessly; converting to `String` may fail, so avoid `to_str().unwrap()` on user paths. Windows has additional constraints: reserved names like `CON`, case-insensitive file systems, `\\?\` long-path prefixes, files that cannot be deleted while open, and different line endings. Process behavior differs too: signals versus console events, `fork` semantics, and executable lookup. Use `std::path` APIs rather than string concatenation, `dirs` or `directories` for standard locations, and `cfg(windows)`/`cfg(unix)` modules with shared interfaces. Run CI on all target platforms, because many issues appear only at runtime.

## Question 083

### Question
How do you handle time correctly in Rust?

### Answer
`std::time::Instant` is a monotonic clock for measuring durations and deadlines; it never goes backward but is meaningless across processes or restarts. `SystemTime` is wall-clock time, which can jump due to NTP adjustments or manual changes, so it must not be used for timeouts; `duration_since` can return an error if time went backward. For calendar dates, time zones, and formatting, use `chrono`, `time`, or the newer `jiff`, which implements robust time-zone-aware arithmetic. Store timestamps in UTC and convert to local zones only for display; daylight saving time transitions create nonexistent and ambiguous local times that APIs must handle explicitly. Inject clocks behind traits or use Tokio's paused time in tests to make time-dependent logic deterministic.

## Question 084

### Question
How do you version persisted data and messages with serde?

### Answer
Persisted data outlives code, so formats must evolve compatibly. Backward compatibility (new code reads old data) is achieved by making new fields optional with `#[serde(default)]` and never repurposing existing field names. Forward compatibility (old code reads new data) requires tolerating unknown fields, so avoid `deny_unknown_fields` on persisted types. For larger changes, include an explicit version tag and model versions as an internally tagged enum (`#[serde(tag = "version")]`) with variants `V1`, `V2`, converting to the current in-memory type via `From` impls; crates like `obake` automate versioned structs. Rename fields with `#[serde(alias = "old_name")]` to accept both. Choose formats deliberately: JSON for interoperability, bincode or postcard for compactness without schema evolution guarantees, and Protobuf or Avro for strict schemas.

## Question 085

### Question
How do you process messages from a broker like Kafka reliably in Rust?

### Answer
`rdkafka`, which wraps librdkafka, is the common client, with async consumers and producers. Reliability depends on commit semantics: for at-least-once processing, disable auto-commit or use store-offset mode, process each message, and commit offsets only after side effects succeed; consumers must then be idempotent, because redelivery happens after crashes or rebalances. Implement idempotency with deduplication keys, upserts, or a transactional outbox. Process partitions concurrently while preserving per-partition order, for example with one task per assigned partition, and apply backpressure by pausing partitions when downstream work lags. Handle poison messages with retries and dead-letter topics instead of blocking the partition forever. For exactly-once pipelines within Kafka, transactional producers are available but add complexity and latency.

## Question 086

### Question
How do you implement caching in a Rust service?

### Answer
For in-process caches, `moka` provides a concurrent cache with size limits, TTL and TTI expiration, and an eviction policy (TinyLFU) that gives good hit rates; it has both sync and async APIs. Its `get_with` and `try_get_with` coalesce concurrent misses so only one request computes a value, preventing cache stampedes. `quick_cache` is a lighter alternative. Always bound caches by entries or weighted size; an unbounded `HashMap` behind a mutex is a memory leak waiting to happen. For distributed caching, use Redis through `redis` or `fred`. Key design questions: invalidation strategy (TTL, explicit invalidation on writes, or versioned keys), negative caching for missing entries, consistency guarantees acceptable to the business, and metrics for hit ratio and latency.

## Question 087

### Question
How do you implement rate limiting in Rust?

### Answer
Common algorithms are token bucket, which allows bursts up to capacity and refills at a fixed rate; leaky bucket, which smooths output; sliding window counters; and GCRA (Generic Cell Rate Algorithm), an efficient token-bucket variant that stores only one timestamp per key. The `governor` crate implements GCRA with lock-free atomics and supports keyed limiters, such as per IP or per API key, with jitter-friendly async waiting; `tower_governor` integrates it into Axum and Tonic as a layer. For outgoing calls, a limiter or semaphore prevents overwhelming downstream services. In multi-instance deployments, local limits are only approximate, so global limits require a shared store such as Redis with atomic Lua scripts, or a dedicated gateway. Respond with `429` and `Retry-After` headers.

## Question 088

### Question
How would you design a high-throughput ingestion service in Rust?

### Answer
Start with requirements: message rates, payload sizes, latency targets, durability, and ordering. A typical design uses Tokio with Axum or Tonic for ingress, enforcing request size limits, authentication, and rate limiting at the edge. Requests are validated and deserialized with zero-copy techniques where possible, then pushed into bounded channels to decouple ingestion from processing, so overload produces backpressure or fast rejection rather than memory growth. Worker tasks batch records by size or time and write to the durable store — Kafka, a database, or object storage — with retries and idempotency keys. CPU-heavy transformation runs in Rayon or dedicated threads. Observability covers queue depth, batch latency, and error rates. Horizontal scaling relies on stateless instances partitioned by key, plus load tests to validate capacity.

## Question 089

### Question
What is a thread-per-core architecture, and when is it beneficial?

### Answer
In a thread-per-core design, each CPU core runs one thread with its own single-threaded async executor, and data is partitioned so each core owns a shard exclusively. Tasks never migrate between threads, so futures need not be `Send`, `Rc` and `RefCell` replace `Arc` and `Mutex`, and cache locality and NUMA behavior improve. Cross-core communication happens via explicit message passing. Runtimes such as `glommio`, `monoio`, and `compio` follow this model, often combined with `io_uring`; ScyllaDB's Seastar popularized it in C++. It suits workloads that partition naturally, such as databases, proxies, and caches keyed by hash. Drawbacks include load imbalance when shards are uneven — there is no work stealing — and a smaller ecosystem than Tokio.

## Question 090

### Question
What do you look for when reviewing Rust pull requests as a senior engineer?

### Answer
Beyond correctness and tests, focus on ownership and API design: are borrows used where possible, or are there unnecessary `clone()`, `Arc<Mutex<...>>`, or `'static` bounds signaling unclear ownership? Check error handling: no `unwrap` on fallible external input, appropriate error types and context, and no swallowed errors. In async code, verify no blocking calls, no locks held across `.await`, bounded concurrency and channels, timeouts, and cancellation safety in `select!`. Public API changes deserve semver scrutiny. Every unsafe block needs a convincing `SAFETY` argument and tests under Miri. Look at dependencies added and their features, performance in hot paths, and observability for new operations. Also keep reviews educational: explain the reasoning behind requested changes so the team levels up.

## Question 091

### Question
What forms of technical debt are typical in Rust codebases, and how do you address them?

### Answer
Common debt patterns: clones and `to_string()` added to appease the borrow checker; `Rc<RefCell<...>>` or `Arc<Mutex<...>>` webs reflecting unclear ownership; `unwrap` and `expect` scattered through production paths; stringly-typed errors and configuration; giant crates with long compile times; overly generic code with many type parameters that nobody understands; outdated dependencies, including several major versions of the same crate; and unsafe code without documentation. Address them incrementally with measurable goals: enable stricter Clippy lints gradually with `#[expect]` markers, split crates guided by `cargo build --timings`, introduce domain newtypes and error enums at module boundaries, refactor shared mutable state toward actors or clear owners, and schedule regular dependency updates with `cargo outdated` and `cargo deny`.

## Question 092

### Question
How do you help other developers understand the borrow checker?

### Answer
Frame the borrow checker as enforcing one rule — aliasing XOR mutability: at any time, data can have many readers or one writer, never both — and connect it to bugs developers already know: iterator invalidation, use-after-free, and data races. Encourage reading error messages fully, since they often suggest the fix. Teach ownership-first design: decide who owns each piece of data before writing code, prefer passing borrowed slices into functions and returning owned values, and model graphs with IDs instead of references. Show common refactorings: splitting borrows, `mem::take`, restructuring loops with `retain` or two passes, and scoping borrows. Discourage reflexive cloning but allow it in non-hot code as a pragmatic step. Pairing on real errors works better than abstract lectures.

## Question 093

### Question
How do you evaluate third-party crates before adopting them?

### Answer
Assess several dimensions. Maintenance: recent releases, responsiveness to issues and pull requests, number of maintainers, and the bus factor. Adoption: downloads and reverse dependencies on crates.io or lib.rs, and use by well-known projects. Quality: documentation, tests, CI, semver discipline, MSRV policy, and changelogs. Safety: amount and quality of unsafe code (`cargo-geiger`), Miri or fuzzing usage, and RustSec advisories. Cost: transitive dependency count, compile-time impact, binary size, and optional features. License compatibility, checked with `cargo deny`. API fit and stability: is it 1.0, or is the API still churning? For critical paths, read the source of key modules. Sometimes writing 200 lines yourself is preferable to adding a large dependency tree.

## Question 094

### Question
What practices matter when maintaining a published Rust crate?

### Answer
Maintain a clear public API surface with `pub` items chosen deliberately, documented with examples, and protected by `#[non_exhaustive]` and sealed traits where evolution is expected. Follow semver strictly, verified by `cargo-semver-checks` in CI. Test across a matrix: stable, beta, MSRV, all supported platforms, and feature combinations via `cargo hack`. Keep a `CHANGELOG.md` and automate releases with `cargo-release` or `release-plz`, which bumps versions, tags, and publishes. Configure docs.rs metadata to document all features. Respond to security reports through a documented policy and publish RustSec advisories when needed. Keep dependencies lean and updated, and avoid exposing dependency types in your API unless you re-export them and accept coupling to their major versions.

## Question 095

### Question
Why can a `Vec` beat a `HashMap` or `BTreeMap` for small collections?

### Answer
Asymptotic complexity hides constant factors. For a few dozen elements, a linear scan over a contiguous `Vec<(K, V)>` touches one or two cache lines, has predictable branches, and can be vectorized, while a `HashMap` must hash the key (SipHash is relatively expensive), probe buckets, and compare, and a `BTreeMap` traverses nodes. As a result, linear search or a sorted `Vec` with `binary_search` often wins up to tens or even hundreds of elements, depending on key size and comparison cost. Crates like `smallvec`, `tinyvec`, and `vec_map` variants exploit this, and many compilers and parsers use small-vector maps for attributes. The lesson for design is to benchmark realistic sizes rather than default to the theoretically optimal structure.

## Question 096

### Question
What are intrusive data structures, and why are they used in async primitives?

### Answer
In an intrusive data structure, link pointers are embedded inside the elements themselves rather than in separately allocated nodes. For example, each waiting task's future contains a list node, and the mutex or semaphore keeps a linked list of these nodes. Benefits: no allocation per waiter, constant-time removal when a waiter is cancelled, and precise wakeup order. Tokio's synchronization primitives and timers use this approach. It relies on pinning: a node must not move while linked, and it must unlink itself in `Drop` before its memory is freed, which is exactly the guarantee `Pin` provides. Implementing such structures requires substantial unsafe code and careful reasoning about concurrent unlinking, so it is typically confined to runtime and low-level library code.

## Question 097

### Question
How do you safely wrap C callbacks that call back into Rust?

### Answer
C APIs usually accept a function pointer plus a `void*` user-data pointer. The pattern is a generic `extern "C"` trampoline function: you box the Rust closure, pass `Box::into_raw` as user data, and the trampoline casts the pointer back to `&mut F` and calls it. Key concerns: lifetime — the boxed closure must live as long as C may invoke the callback and must be reclaimed with `Box::from_raw` when unregistered; thread safety — if C calls from other threads, require `F: Send`, and `Sync` if called concurrently; panics — unwinding across a non-`C-unwind` boundary aborts the process, so wrap the call in `catch_unwind` and convert panics to error codes; and reentrancy — the callback might be invoked during registration or recursively, which affects borrowing.

## Question 098

### Question
How do you bridge callback-based or blocking C libraries into async Rust?

### Answer
For blocking libraries, the simplest bridge is `tokio::task::spawn_blocking`, running each call on the blocking pool; for long-lived handles that are not thread-safe, a dedicated OS thread owning the handle and receiving commands through a channel is cleaner. For callback-based asynchronous libraries, create a `tokio::sync::oneshot` channel per operation, pass the sender as boxed user data to the C call, and in the trampoline send the result; the async side simply awaits the receiver. For repeated events, use an `mpsc` channel and expose a stream. Ensure the C side does not call back after the Rust side has dropped resources — implement cancellation by unregistering callbacks — and remember that callbacks run on C-owned threads, which affects thread-local state and `Send` requirements.

## Question 099

### Question
What mistakes do experienced engineers make with Rust at scale?

### Answer
Common senior-level mistakes include over-engineering the type system: deep generic hierarchies, typestate everywhere, or GAT-heavy APIs that slow compilation and confuse teams without proportional safety gains. Others premature optimize with unsafe code that the compiler would generate anyway, or introduce unsound abstractions without Miri validation. In architecture, they let crates grow into monoliths with long build times, expose internal dependency types in public APIs, or design mutually exclusive features. In async systems, they ignore cancellation, structured concurrency, and backpressure until production incidents occur, or choose exotic runtimes without ecosystem support. Socially, they enforce idioms dogmatically instead of pragmatically, and underestimate the onboarding cost for developers new to Rust.

## Question 100

### Question
What should a Senior Rust developer be comfortable with?

### Answer
A Senior Rust developer should reason precisely about unsafe code: aliasing models, provenance, variance, drop check, panic safety, and sound `Send`/`Sync` implementations, validated with Miri, sanitizers, loom, and fuzzing. They should understand async internals — state machines, wakers, pinning, scheduling, cancellation, and structured concurrency — and design runtime-agnostic or high-performance systems accordingly. They should architect large workspaces with clear crate boundaries, stable APIs, semver discipline, and fast builds, and integrate Rust with C, C++, other languages, and existing systems incrementally. They should optimize with evidence — profiling, assembly inspection, allocator and data-layout choices — and build secure, observable, resilient services. Finally, they should make technology trade-offs explicit, review code effectively, and mentor teams adopting Rust.
