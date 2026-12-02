# Rust Middle Interview Questions

Question-answer interview preparation file for Rust at Middle level.

## Question 001

### Question
What is the `Sized` trait, and what does `?Sized` mean?

### Answer
`Sized` is an auto trait implemented by every type whose size is known at compile time. Generic parameters have an implicit `T: Sized` bound because values must be stored on the stack, passed by value, and laid out in structs, which requires a fixed size. `?Sized` removes that default bound, allowing dynamically sized types such as `str`, `[T]`, and `dyn Trait`. You use it when a generic only handles `T` behind a pointer: `fn print<T: ?Sized + Display>(t: &T)` accepts `&str` and `&dyn Display` as well as sized types. `Box<T>`, `Rc<T>`, and `Arc<T>` are declared with `T: ?Sized`, which is why `Box<dyn Error>` works. A common mistake is writing a generic wrapper that forgets `?Sized` and therefore rejects `str` or trait objects.

## Question 002

### Question
What are dynamically sized types (DSTs), and how are they represented?

### Answer
DSTs are types whose size is not known statically: slices `[T]`, string slices `str`, and trait objects `dyn Trait`. They cannot exist directly as local variables or by-value parameters; they always live behind a pointer like `&[T]`, `Box<str>`, or `Arc<dyn Trait>`. Such pointers are fat pointers, twice the size of a normal pointer: slices carry a data pointer plus a length, and trait objects carry a data pointer plus a vtable pointer, which also stores the concrete type's size and alignment. A struct may contain one DST as its last field, which makes the struct itself a DST. Understanding this explains why `size_of::<&str>()` is 16 on 64-bit platforms and why `Box<str>` is a compact alternative to `String` for immutable text.

## Question 003

### Question
What makes a trait dyn-compatible (object safe)?

### Answer
A trait can be used as `dyn Trait` only if every method can be called through a vtable without knowing the concrete type. Main rules: methods must not be generic over type parameters, because a vtable cannot hold infinitely many instantiations; methods must take `self` via a reference or smart pointer (`&self`, `&mut self`, `Box<Self>`) rather than returning or taking `Self` by value; and the trait must not require `Self: Sized`. Associated constants also break dyn compatibility. Individual methods can be excluded by adding `where Self: Sized`, keeping the rest of the trait dyn-compatible — this is how `Iterator` keeps its generic adapters like `map`. `Clone` is not dyn-compatible because `clone()` returns `Self`; the `dyn-clone` crate works around that.

## Question 004

### Question
What are supertraits?

### Answer
A supertrait is a trait that another trait requires: `trait Shape: Debug + Clone { ... }` means any type implementing `Shape` must also implement `Debug` and `Clone`. Inside the trait's default methods and in generic code bounded by `Shape`, you can then use the supertrait methods without additional bounds. This is not inheritance of implementation; each trait is still implemented separately. Supertraits express conceptual requirements, such as `Ord: Eq + PartialOrd` or `Error: Debug + Display`. A common use is to require `Send + Sync + 'static` on a plugin trait so all trait objects can cross threads. Since Rust 1.86, trait upcasting lets you convert `&dyn Shape` into `&dyn Debug` directly, which previously required a helper method such as `as_debug(&self)`.

## Question 005

### Question
What are associated constants?

### Answer
Traits and `impl` blocks can declare constants associated with a type: `trait Shape { const SIDES: u32; }` with `impl Shape for Triangle { const SIDES: u32 = 3; }`, accessed as `T::SIDES` or `Triangle::SIDES`. Unlike instance fields, they are per-type, evaluated at compile time, and usable in constant contexts such as array sizes in generic code. Traits may provide default values that implementors override. Typical uses are numeric limits (`u32::MAX` is an inherent associated constant), protocol identifiers, buffer sizes per backend, and type-level configuration of generic algorithms. One limitation is that a trait with associated constants is not dyn-compatible, since the constant cannot be retrieved through a vtable. For runtime-polymorphic values, use a method returning the value instead.

## Question 006

### Question
What are generic associated types (GATs)?

### Answer
GATs, stabilized in Rust 1.65, allow associated types to have their own generic parameters, most often lifetimes: `trait LendingIterator { type Item<'a> where Self: 'a; fn next<'a>(&'a mut self) -> Option<Self::Item<'a>>; }`. This expresses a "lending iterator" whose items borrow from the iterator itself — for instance yielding overlapping mutable windows into an internal buffer — which the standard `Iterator` cannot express because its `Item` is fixed for the iterator's whole life. GATs also enable abstracting over container families (`type Pointer<T>` for `Rc` versus `Arc`) and async trait designs. They are powerful but complicate signatures and error messages; typical application code rarely needs them, while library authors use them to avoid unnecessary cloning or allocation.

## Question 007

### Question
What is `PhantomData` and why is it needed?

### Answer
`PhantomData<T>` is a zero-sized marker that tells the compiler a type logically contains or relates to `T` even though no field of type `T` exists. Rust rejects unused generic parameters, so a typed ID like `struct Id<T> { raw: u64, _marker: PhantomData<T> }` needs it to distinguish `Id<User>` from `Id<Order>` at compile time. In unsafe code, it communicates ownership and variance: a custom collection holding `*const T` should include `PhantomData<T>` so the drop checker knows it owns `T` values, while `PhantomData<&'a T>` ties a struct to a lifetime it borrows from through raw pointers. Variants like `PhantomData<fn() -> T>` adjust variance and auto traits — for instance making a type `Send` regardless of `T`.

## Question 008

### Question
What are auto traits and marker traits?

### Answer
Marker traits have no methods and only convey properties: `Copy`, `Send`, `Sync`, `Sized`, `Unpin`, and `Eq`. Auto traits are a special subset — `Send`, `Sync`, `Unpin`, `UnwindSafe`, `RefUnwindSafe` — that the compiler implements automatically for a type when all its fields implement them. That is why a struct containing an `Rc` silently loses `Send`, and why errors like "future cannot be sent between threads safely" point to some captured field deep inside. You can opt out by including a field that lacks the trait, such as `PhantomData<*const ()>`, or opt in with `unsafe impl Send for MyType {}` when you have manually guaranteed safety. Changes to auto-trait implementations are semver-relevant: adding an `Rc` field to a public type is a breaking change.

## Question 009

### Question
What are higher-ranked trait bounds (`for<'a>`)?

### Answer
A higher-ranked trait bound states that a bound holds for every possible lifetime, not one chosen by the caller: `where F: for<'a> Fn(&'a str) -> &'a str`. It is needed when a closure will be called with references created inside the function, whose lifetimes the caller cannot name. For example, a function that creates a local `String` and passes `&s` to `f` requires `F` to accept any lifetime. Usually you do not write `for<'a>` explicitly, because elision in `Fn(&str) -> &str` desugars to it automatically. You meet it explicitly in trait bounds like `for<'de> Deserialize<'de>` (serde's `DeserializeOwned`) and in complex callback APIs. Error messages mentioning "implementation is not general enough" usually indicate a higher-ranked bound problem.

## Question 010

### Question
What does the lifetime bound `'a: 'b` mean?

### Answer
`'a: 'b` reads "`'a` outlives `'b`": every point where `'b` is valid, `'a` is valid too. It lets you express relationships between multiple lifetimes, such as a struct holding a `&'a mut Vec<&'b str>` where you need the inner references to live at least as long as the outer borrow, or a function returning data with the shorter of two lifetimes. Similarly, `T: 'a` means all references inside `T` outlive `'a`, required, for example, when storing `&'a T` in a struct. Since Rust 2018, many such bounds on structs are inferred automatically. In practice, needing explicit outlives bounds is a hint the API is complicated; sometimes using a single lifetime or owned data produces a simpler design that the compiler accepts easily.

## Question 011

### Question
What is variance and why does it matter in Rust?

### Answer
Variance describes when a type with a longer lifetime can be used where a shorter one is expected. `&'a T` is covariant in `'a`: a `&'static str` can be passed where `&'a str` is needed. `&'a mut T` is covariant in `'a` but invariant in `T`: you cannot treat `&mut &'static str` as `&mut &'a str`, because the callee could then write a short-lived reference into a slot that the caller believes is `'static`, creating a dangling reference. `Cell<T>` and `UnsafeCell<T>` are invariant in `T` for the same reason, and `fn(T)` is contravariant in `T`. Variance is inferred from fields, so it matters mainly in unsafe code using raw pointers, where `PhantomData` must restore the correct variance; wrong variance can make unsound code compile.

## Question 012

### Question
In what order are values dropped?

### Answer
Local variables are dropped in reverse order of declaration when their scope ends, so later values that may borrow earlier ones are destroyed first. Struct fields, by contrast, are dropped in declaration order, after the struct's own `Drop::drop` runs, and tuple and array elements are dropped front to back. Temporaries are usually dropped at the end of the enclosing statement, but temporaries in a `match` scrutinee or `if let` condition historically lived until the end of the whole block — a source of deadlocks when a `MutexGuard` temporary stayed locked; the 2024 edition shortened `if let` temporary scopes. Moved-out values are not dropped at the original location. Knowing drop order matters for guards, file flushing, and FFI handles where one resource must be released before another.

## Question 013

### Question
What do `mem::forget` and `ManuallyDrop` do, and why is leaking memory safe?

### Answer
`mem::forget(x)` takes ownership and never runs `x`'s destructor; `ManuallyDrop<T>` is a wrapper that disables automatic dropping, letting you call `ManuallyDrop::drop` explicitly in unsafe code, for example to control drop order or to transfer ownership into FFI. `Box::leak` intentionally leaks a box to obtain a `&'static mut T`, useful for global configuration initialized at startup. These are safe because Rust's safety guarantees do not include "destructors always run": `Rc` cycles can also leak. Therefore unsafe code must never rely on `Drop` for soundness; this lesson shaped APIs like scoped threads after the original `thread::scoped` was found unsound in 2015. Leaks still waste resources, so use forgetting only deliberately.

## Question 014

### Question
What is `Any`, and how does downcasting work?

### Answer
`std::any::Any` is implemented for all `'static` types and provides runtime type identification through `TypeId`. A `&dyn Any` or `Box<dyn Any>` can be downcast to a concrete type with `downcast_ref::<T>()`, which returns `Option<&T>`, or `Box::downcast::<T>()`, which returns a `Result`. This is used for heterogeneous storage such as type maps in ECS frameworks and HTTP extensions, for inspecting panic payloads from `catch_unwind` or `join`, and for error downcasting via `Error::downcast_ref`. Limitations: it works only for `'static` types, you must know the exact concrete type to downcast, and it bypasses static typing, so overuse turns compile-time errors into runtime `None`. Prefer enums or traits when the set of types is known.

## Question 015

### Question
What are `OnceLock`, `LazyLock`, and `OnceCell` used for?

### Answer
They provide lazily initialized values that are set exactly once. `std::sync::OnceLock<T>` (stable since 1.70) is thread-safe: `CONFIG.get_or_init(|| load())` runs the initializer once, even under concurrent access, and returns `&T`. `LazyLock<T>` (stable since 1.80) wraps the initializer itself, so a `static RE: LazyLock<Regex> = LazyLock::new(|| Regex::new("...").unwrap());` behaves like a global initialized on first use; it replaced most uses of the `lazy_static` and `once_cell` crates. `std::cell::OnceCell` and `LazyCell` are single-threaded equivalents for struct fields that cache an expensive computation. They avoid `static mut` and are the standard way to implement global caches and singletons safely, though overusing global state still hurts testability.

## Question 016

### Question
What is `thread_local!` and when would you use it?

### Answer
`thread_local!` declares a static variable with a separate instance per thread: `thread_local! { static BUF: RefCell<Vec<u8>> = RefCell::new(Vec::new()); }`. Access goes through `BUF.with(|b| ...)` or newer helpers such as `with_borrow_mut`, because the value's lifetime is tied to the thread and cannot be exposed as `'static`. Since each thread has its own copy, no synchronization is needed, so `Cell` and `RefCell` suffice. Typical uses are per-thread scratch buffers, random number generators, caches, and context such as a current request ID in synchronous code. Caveats: async tasks can migrate between worker threads at `.await` points, so thread-locals are unreliable as task context (use task-local storage instead), and destructors of thread-locals may not run on some platforms or at process exit.

## Question 017

### Question
How does `#[repr(...)]` affect memory layout?

### Answer
By default (`repr(Rust)`), the compiler may reorder struct fields to minimize padding and gives no layout guarantee, so the layout may even change between compiler versions. `#[repr(C)]` uses C's rules — fields in declaration order with C-compatible alignment — required for FFI and for reinterpreting memory with known offsets. `#[repr(transparent)]` guarantees a single-field wrapper has exactly the same layout and ABI as its field, useful for newtypes passed across FFI. `#[repr(u8)]` and similar fix an enum's discriminant size, and `#[repr(packed)]` removes padding, but creating references to unaligned fields is undefined behavior, so access is by copy only. `#[repr(align(64))]` raises alignment, for instance to put data on separate cache lines to avoid false sharing.

## Question 018

### Question
What is niche optimization?

### Answer
Niche optimization lets the compiler store an enum's discriminant inside invalid bit patterns of its payload instead of adding an extra tag. References and `Box` can never be null, so `Option<&T>` and `Option<Box<T>>` use the null value to represent `None` and have the same size as a plain pointer; `size_of::<Option<Box<u8>>>() == 8`. The same applies to `NonZeroU32` (zero is the niche), `bool` (values 2 to 255), `char`, and enums with unused discriminant values. This makes `Option` a zero-cost replacement for nullable pointers and is guaranteed for FFI in specific cases such as `Option<&T>` and `Option<extern "C" fn>`. You can use `NonZero` types in your own structs to make their `Option` wrappers free.

## Question 019

### Question
What are zero-sized types (ZSTs)?

### Answer
ZSTs are types that occupy no memory: unit `()`, unit structs like `struct Marker;`, empty arrays, and `PhantomData<T>`. A `Vec<()>` stores only a length, and `HashMap<K, ()>` is how `HashSet` avoids storing values. ZSTs are heavily used in type-level programming: typestate markers, strategy types selected through generics, and capability tokens that prove something happened without runtime cost. Closures that capture nothing and named function items are ZSTs too, which is why passing them generically has zero overhead. In unsafe code, ZSTs require care: allocators must not be asked for zero bytes, and pointer arithmetic over ZST slices does not advance, so collections like `Vec` special-case them. In safe code they simply behave like values that cost nothing.

## Question 020

### Question
What does `async`/`await` do in Rust, and why are futures lazy?

### Answer
An `async fn` returns a value implementing `Future` instead of running its body; the compiler transforms the body into a state machine whose states are the `.await` points. Nothing happens until the future is polled by an executor, so calling `fetch()` without `.await` or spawning does no work — Clippy and the compiler warn about unused futures. Laziness is a deliberate design choice: futures carry no runtime, no allocation, and no background thread, allowing zero-cost composition and cancellation by simply dropping the future. `.await` suspends the current state machine until the inner future is ready, yielding control to the executor so other tasks can run on the same thread. Rust ships no runtime in the standard library; you pick one such as Tokio or smol.

## Question 021

### Question
How does the `Future` trait work (`poll`, `Waker`)?

### Answer
`Future` has one method: `fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>`. The executor calls `poll`; the future either returns `Poll::Ready(value)` or `Poll::Pending`. Before returning `Pending`, the future must arrange for `cx.waker()` to be called when progress becomes possible — for instance registering it with the I/O reactor for a socket, or with a timer. When `wake()` is invoked, the executor re-schedules the task and polls it again. This readiness-based model avoids busy waiting and lets one thread multiplex thousands of tasks. Writing manual futures is rare, but understanding it explains why returning `Pending` without registering a waker hangs forever, and why `poll` takes `Pin<&mut Self>`.

## Question 022

### Question
What are `Pin` and `Unpin`, and why does async need them?

### Answer
Async state machines can be self-referential: a local variable and a reference to it may both be stored across an `.await`, so moving the future in memory would invalidate that internal pointer. `Pin<P>` wraps a pointer and guarantees that the pointee will not be moved again until it is dropped, making such references safe. Most types do not care about being moved and implement the auto trait `Unpin`, for which `Pin` imposes no restrictions. Compiler-generated futures are generally `!Unpin`. In practice you pin futures with `Box::pin(fut)` for heap pinning or the `std::pin::pin!` macro for stack pinning when you need to poll them by reference, for example in `tokio::select!` loops. Implementing pin projection manually is unsafe; the `pin-project` crate makes it safe.

## Question 023

### Question
What is an async runtime, and what does Tokio provide?

### Answer
A runtime supplies what the language leaves out: an executor that polls tasks, a reactor that waits on OS events (epoll, kqueue, IOCP) and wakes the right tasks, timers, and async versions of I/O primitives. Tokio is the most widely used runtime. It offers a multi-threaded work-stealing scheduler (or a current-thread scheduler), `tokio::spawn` for independent tasks, async TCP/UDP/files, timers like `sleep` and `timeout`, synchronization primitives (`Mutex`, `RwLock`, `Semaphore`, `Notify`), channels (`mpsc`, `oneshot`, `broadcast`, `watch`), and `spawn_blocking`. `#[tokio::main]` sets up the runtime around `main`. Libraries tied to one runtime may not work in another, which is a known fragmentation issue in the async ecosystem.

## Question 024

### Question
What is the difference between `tokio::spawn`, `join!`, and `select!`?

### Answer
`tokio::spawn(fut)` submits a future as an independent task that the scheduler may run on any worker thread in parallel; it returns a `JoinHandle`, requires the future to be `Send + 'static`, and keeps running even if the handle is dropped. `join!(a, b)` runs several futures concurrently within the current task and waits for all to complete; there is no extra parallelism and no `'static` requirement, so the futures can borrow local data. `try_join!` stops at the first error. `select!` waits on several futures and proceeds with the first to complete, dropping (cancelling) the others, which is useful for timeouts, shutdown signals, and multiplexing channels. Choosing incorrectly leads to either needless `Arc` cloning or lost parallelism.

## Question 025

### Question
Why might a future not be `Send`, and why does it matter?

### Answer
A future's state machine includes every local variable that is alive across an `.await`. If any of them is not `Send` — an `Rc`, a `RefCell` borrow guard, or a `std::sync::MutexGuard` — the whole future becomes `!Send`. Multi-threaded executors such as `tokio::spawn` require `Send` because a task may resume on another thread after an `.await`. The resulting error, "future cannot be sent between threads safely", points to the offending variable. Fixes: limit the variable's scope so it is dropped before the `.await` (an explicit block or `drop()`), replace `Rc` with `Arc`, use `tokio::sync::Mutex` if the lock truly must be held across awaits, or run the future on a `LocalSet` or current-thread runtime when thread-local data is intentional.

## Question 026

### Question
What is cancellation safety in async Rust?

### Answer
In Rust, cancelling a future means dropping it, which can happen at any `.await` point — for example when another branch of `select!` wins or a `timeout` expires. A future is cancellation safe if dropping it after partial progress loses no data or invariants. `mpsc::Receiver::recv` is cancellation safe: if dropped, no message is consumed. `AsyncReadExt::read_exact` is not: bytes already read into the buffer are lost when it is cancelled. Inside `select!` loops, using a non-cancellation-safe future means intermittent data loss that is hard to reproduce. Mitigations include keeping state outside the future (a persistent buffer or `BufReader`), pinning a long-running future once and polling it by reference across loop iterations, or spawning the operation as a separate task. Tokio documents cancellation safety for each method.

## Question 027

### Question
What happens if you block inside async code, and how do you avoid it?

### Answer
An async executor runs many tasks on a few worker threads, relying on tasks yielding at `.await` points. A blocking call — `std::thread::sleep`, synchronous file or network I/O, a heavy CPU loop, or a blocking database driver — occupies the worker thread, stalling every other task scheduled there. Symptoms are latency spikes, timeouts, and even deadlocks when the blocked task waits for a task that cannot run. Solutions: use async equivalents (`tokio::time::sleep`, `tokio::fs`), move blocking work to `tokio::task::spawn_blocking`, which runs it on a dedicated thread pool, and offload heavy CPU computation to `rayon` or dedicated threads, communicating results through a `oneshot` channel. A rough rule is that code should not run more than about 10–100 microseconds between `.await` points.

## Question 028

### Question
When should you use `tokio::sync::Mutex` instead of `std::sync::Mutex`?

### Answer
`std::sync::Mutex` blocks the OS thread while waiting, which is acceptable in async code as long as the critical section is short and the guard is never held across an `.await`; it is also faster. Tokio's own documentation recommends the standard mutex for protecting plain data in most cases. `tokio::sync::Mutex` makes `lock()` itself an async operation that yields while waiting, and its guard is `Send`, so it can be held across `.await` points — necessary when the protected resource is used asynchronously, such as a shared connection that sends a request and awaits the response. It is slower and can hide design problems. Often the better solution is an actor: a dedicated task owning the resource and receiving commands through a channel, which avoids locks entirely.

## Question 029

### Question
What are async traits and async closures in modern Rust?

### Answer
Since Rust 1.75, traits can declare `async fn` directly, and `-> impl Trait` is allowed in trait methods (RPITIT), so the `async-trait` crate, which boxed every returned future, is no longer necessary for static dispatch. Two limitations remain. Callers cannot require the returned future to be `Send` without extra syntax — the `trait-variant` crate or explicit `-> impl Future<Output = T> + Send` signatures solve this. And such traits are not dyn-compatible, so `async-trait` is still used for `dyn Trait`. Async closures (`async || { ... }`) and the `AsyncFn`, `AsyncFnMut`, and `AsyncFnOnce` traits were stabilized in Rust 1.85, letting closures return futures that borrow from captured state, which the old `Fn() -> Fut` pattern could not express.

## Question 030

### Question
What are streams in async Rust?

### Answer
A stream is the asynchronous counterpart of an iterator: it yields multiple values over time, each possibly requiring waiting. The core trait (`futures::Stream` or Tokio's re-export) has `poll_next` returning `Poll<Option<Item>>`. Extension traits like `StreamExt` provide `next().await`, `map`, `filter`, `buffer_unordered(n)` for bounded concurrency, `throttle`, and `collect`. Examples include incoming connections, lines read from a socket, WebSocket messages, and paginated API results. Streams are not yet in the standard library, so the ecosystem relies on `futures` and `tokio-stream`; the `async-stream` crate offers generator-like syntax for writing them. A common pattern is `stream::iter(urls).map(fetch).buffer_unordered(10)` to run up to ten requests concurrently while consuming results as they complete.

## Question 031

### Question
What is Rayon and when should you use it?

### Answer
Rayon is a data-parallelism library that turns sequential iterator code into parallel code by replacing `iter()` with `par_iter()`: `v.par_iter().map(expensive).sum()`. It uses a global work-stealing thread pool sized to the CPU count and splits work recursively, balancing load automatically. Data-race freedom is still guaranteed by the type system: closures must be `Send + Sync`, so captured shared state needs atomics or locks. It also provides `par_sort`, `par_chunks_mut`, and `rayon::join` for divide-and-conquer algorithms. Use Rayon for CPU-bound work on collections — image processing, simulations, parsing many files — but not for I/O-bound tasks, which belong in async code. Parallelism has overhead, so very small or cheap workloads may run slower; measure, and tune granularity with `with_min_len`.

## Question 032

### Question
What are `Condvar`, `Barrier`, and `Once`?

### Answer
`Condvar` lets threads sleep until a condition on mutex-protected data becomes true. A thread locks the mutex, checks the condition, and calls `wait(guard)`, which atomically releases the lock and sleeps; another thread changes the data and calls `notify_one` or `notify_all`. Because spurious wakeups are possible, always wait in a loop or use `wait_while`. `Barrier` blocks a fixed number of threads until all reach the same point, useful for phased simulations where every thread must finish step N before step N+1. `Once` runs initialization code exactly once across threads, though `OnceLock` is now usually more convenient. These are lower-level primitives; channels, scoped threads, and Rayon often express the same coordination more safely.

## Question 033

### Question
How do you avoid deadlocks in Rust?

### Answer
Rust prevents data races at compile time but not deadlocks, which are logic errors. Typical causes are acquiring two locks in inconsistent orders in different threads, locking the same non-reentrant `Mutex` twice in one thread (for instance, calling a helper that locks while already holding the guard), holding a lock while waiting on a channel that the other side can only fill after acquiring that lock, and temporaries keeping guards alive longer than expected in `match` or `if let` scrutinees. Prevention strategies: define a global lock order, keep critical sections short and avoid calling unknown code under a lock, prefer message passing or a single-owner actor, use `try_lock` or timeouts where appropriate, and use tools like `parking_lot`'s deadlock detection in debug builds.

## Question 034

### Question
What do the `Acquire` and `Release` memory orderings mean?

### Answer
Atomic operations take a memory `Ordering` that controls how surrounding non-atomic memory accesses become visible across threads. `Relaxed` guarantees only atomicity of that single variable, enough for statistics counters. A `Release` store makes all writes performed before it visible to any thread that performs an `Acquire` load of the same atomic and observes that stored value. This pair implements publication: a producer writes data, then stores `ready = true` with `Release`; a consumer loads `ready` with `Acquire`, and if it sees `true`, it is guaranteed to see the data. `AcqRel` combines both for read-modify-write operations, and `SeqCst` adds a single global order of all such operations. Using `Relaxed` for synchronization flags is a classic subtle bug.

## Question 035

### Question
What is false sharing and how do you avoid it?

### Answer
CPUs transfer memory between cores in cache lines, typically 64 bytes, or 128 on some processors. If two threads frequently write to different variables that happen to share a cache line — such as adjacent per-thread counters in an array — each write invalidates the line in the other core's cache, causing heavy coherence traffic even though there is no logical sharing. Performance can drop severalfold, and the cause is invisible in the code. The fix is to separate hot, independently written data onto different cache lines: pad with `#[repr(align(64))]` or use `crossbeam_utils::CachePadded<T>`, which picks the right alignment per architecture. Alternatively, accumulate locally in each thread and combine results at the end, which is usually both simpler and faster.

## Question 036

### Question
How do declarative macros (`macro_rules!`) work?

### Answer
`macro_rules!` defines a macro by pattern matching on token trees: each rule has a matcher and a transcriber. A matcher uses fragment specifiers to capture input — `$e:expr`, `$i:ident`, `$t:ty`, `$p:pat`, `$b:block`, `$l:literal`, `$tt:tt` — and repetitions like `$($x:expr),*` or `$( ... );+`, which are expanded in the transcriber with the same `$(...)*` syntax. Rules are tried in order, and the first match wins. Expansion happens after parsing, so the output must be valid Rust syntax in the context where the macro is used. Use `#[macro_export]` to export a macro from a crate, and refer to items with `$crate::path` so the expansion works in other crates. Typical uses are reducing repetitive impls, DSLs like `vec!`, and variadic functions.

## Question 037

### Question
What is macro hygiene?

### Answer
Hygiene means identifiers introduced inside a macro do not accidentally collide with identifiers at the call site. In `macro_rules!`, local variables declared by the macro live in a separate syntax context: if a macro defines `let x = 1;` and the caller also has a variable `x`, they remain distinct, and the caller's `x` cannot be referenced by the macro's body unless passed in as an argument. Rust's hygiene is partial ("mixed-site"): it applies to local variables and labels, but item names such as functions, types, and modules resolve at the call site. That is why exported macros must use fully qualified paths such as `$crate::helper` or `::std::vec::Vec` — otherwise a user's own `Vec` or a missing import breaks the expansion.

## Question 038

### Question
What are procedural macros, and what kinds exist?

### Answer
Procedural macros are Rust functions that run at compile time and transform a `TokenStream` into another `TokenStream`. They must live in a separate crate with `proc-macro = true`. There are three kinds. Derive macros (`#[derive(Serialize)]`) generate additional items, such as trait impls, from a struct or enum definition without modifying it. Attribute macros (`#[tokio::main]`, `#[get("/")]`) receive the annotated item and can rewrite it completely. Function-like macros (`sql!(...)`, `html! { ... }`) are invoked like `macro_rules!` macros but run arbitrary code. Nearly all implementations use `syn` to parse tokens into an AST and `quote!` to generate output. Proc macros greatly increase compile times and can obscure errors, so emit errors with spans via `syn::Error`.

## Question 039

### Question
When should you prefer macros over generics or functions?

### Answer
Prefer functions, generics, and traits whenever they can express the abstraction, because they are type-checked at definition, produce clear errors, integrate with IDE tooling, and are easier to read. Macros are justified when the language cannot express something otherwise: variadic arguments (`println!`, `vec!`), generating many similar trait implementations — for instance for all integer types or tuples up to 12 elements — deriving code from type definitions (`serde`), compile-time checks such as validating SQL or format strings, and embedded DSLs. Downsides include harder debugging (use `cargo expand` to see output), weaker IDE support, increased compile times for proc macros, and surprising behavior for readers. A good rule is to write the expanded code by hand first and only then factor it into a macro.

## Question 040

### Question
What does `unsafe` allow you to do?

### Answer
`unsafe` does not turn off the borrow checker or type system; it unlocks five specific operations whose safety the compiler cannot verify: dereferencing raw pointers, calling `unsafe` functions (including FFI functions), accessing or modifying mutable statics, implementing `unsafe` traits such as `Send` and `Sync`, and accessing fields of `union`s. By writing `unsafe`, the programmer takes responsibility for upholding the invariants that prevent undefined behavior. An `unsafe fn` declares preconditions that callers must satisfy; since the 2024 edition, the `unsafe_op_in_unsafe_fn` lint warns by default unless operations inside an `unsafe fn` body are wrapped in an explicit `unsafe {}` block, making each dangerous operation visible. The goal is to keep unsafe code small, isolated, and audited, wrapped in safe APIs that cannot be misused from safe code.

## Question 041

### Question
What are raw pointers and how do they differ from references?

### Answer
Raw pointers `*const T` and `*mut T` carry none of the guarantees of references: they may be null, dangling, unaligned, or aliased, and they have no lifetime tracking. Creating them is safe — `&x as *const T`, or `&raw const x` since Rust 1.82, which avoids creating an intermediate reference — but dereferencing requires `unsafe`. They are needed for FFI, for implementing data structures such as intrusive linked lists, and for performance-critical code where reference rules are too strict. `NonNull<T>` is a non-null, covariant raw pointer often preferred in data structures because it enables niche optimization. The key danger is that creating a reference from a raw pointer asserts all reference invariants, including uniqueness for `&mut`, so mixing raw pointers and references carelessly causes undefined behavior.

## Question 042

### Question
What are common examples of undefined behavior in Rust?

### Answer
Undefined behavior (UB) means the compiler may assume it never happens, so programs containing it can behave arbitrarily, especially after optimization. Common sources in unsafe code: dereferencing null, dangling, or unaligned pointers; data races; creating two live `&mut` to the same data, or mutating through a `&` without `UnsafeCell`; producing invalid values, such as a `bool` that is not 0 or 1, an invalid enum discriminant, a non-UTF-8 `str`, or a null reference; reading uninitialized memory as an integer; calling a function with the wrong ABI; and violating the safety contract of an `unsafe fn`, such as passing an out-of-bounds index to `get_unchecked`. Safe Rust cannot cause UB unless some unsafe code it depends on is unsound.

## Question 043

### Question
How do you build a safe abstraction around unsafe code?

### Answer
The principle is soundness: no sequence of safe calls on your API may cause undefined behavior, regardless of what the caller does. Keep `unsafe` blocks minimal and encapsulate them in a module whose private fields hold the invariants, such as `len <= capacity` in a vector, so safe code outside cannot break them. Document each block with a `// SAFETY:` comment explaining why the preconditions hold, and each `unsafe fn` with a `# Safety` section listing caller obligations; Clippy's `undocumented_unsafe_blocks` lint enforces this. Consider panics in the middle of an operation, which can leave state half-updated, and auto traits, which may be inferred incorrectly. Test with Miri and sanitizers, and prefer well-audited crates over writing unsafe code yourself.

## Question 044

### Question
What is `MaybeUninit<T>`?

### Answer
`MaybeUninit<T>` represents memory that may not yet hold a valid `T`. It is the correct way to work with uninitialized memory, replacing the deprecated `mem::uninitialized`, which was instant undefined behavior for many types. You create it with `MaybeUninit::uninit()`, initialize it through a raw pointer or `write()`, and finally call the unsafe `assume_init()` once you can guarantee the value is fully initialized. Typical uses are filling large arrays element by element without paying for initialization twice, receiving output parameters from C functions, and implementing collections that keep unused capacity. A `MaybeUninit<T>` is never dropped automatically, so you are responsible for dropping initialized contents. Reading it before initialization, even just to copy an integer, is UB.

## Question 045

### Question
How do you call C code from Rust (FFI)?

### Answer
You declare foreign functions in an `unsafe extern "C" { fn strlen(s: *const c_char) -> usize; }` block — the `unsafe` keyword on `extern` blocks is required in the 2024 edition — and link the library through `#[link(name = "...")]` or a build script. Calls are `unsafe` because the compiler cannot verify the C side. Types must have C-compatible layout: primitives from `std::ffi` (`c_int`, `c_char`), `#[repr(C)]` structs, raw pointers, and `Option<extern "C" fn>` for nullable callbacks. Strings require conversion: `CString` creates an owned, null-terminated string to pass to C, and `CStr` borrows one received from C. The usual pattern is a thin `-sys` crate with raw bindings, often generated by `bindgen`, plus a safe wrapper crate.

## Question 046

### Question
How do you expose Rust code to C or other languages?

### Answer
Mark functions with `#[unsafe(no_mangle)]` (the 2024-edition spelling of `#[no_mangle]`) and `extern "C"` so they have a stable symbol name and the C calling convention: `#[unsafe(no_mangle)] pub extern "C" fn add(a: i32, b: i32) -> i32`. Set `crate-type = ["cdylib"]` or `["staticlib"]` in `Cargo.toml`. Use only FFI-safe types, and expose complex Rust objects as opaque pointers with explicit `create`/`destroy` functions — for example `Box::into_raw` to hand ownership to C and `Box::from_raw` to reclaim and drop it. Panics must not unwind across the FFI boundary; catch them with `catch_unwind` or use `extern "C-unwind"` deliberately. `cbindgen` generates C headers automatically, and crates like `pyo3`, `napi-rs`, and `uniffi` provide higher-level bindings for Python, Node.js, and mobile platforms.

## Question 047

### Question
What is Miri and why is it useful?

### Answer
Miri is an interpreter for Rust's mid-level intermediate representation that executes programs while checking for undefined behavior at runtime. Run with `cargo +nightly miri test`, it detects out-of-bounds accesses, use-after-free, invalid values, unaligned accesses, memory leaks, data races, and violations of Rust's aliasing model (Stacked Borrows or Tree Borrows) — bugs that often pass ordinary tests because optimized machine code happens to work. It is the standard tool for validating crates that contain unsafe code, and many popular libraries run it in CI. Limitations: it is slow (orders of magnitude slower than native), it only checks paths actually executed by tests, and it supports limited FFI and system calls. It complements sanitizers like AddressSanitizer and fuzzing rather than replacing them.

## Question 048

### Question
How should error handling differ between a library and an application?

### Answer
A library should expose structured, matchable errors because its callers decide how to react: an enum per module or operation, implementing `std::error::Error` with meaningful `source()` chains, often marked `#[non_exhaustive]` so new variants can be added without breaking changes. It should not print, log-and-swallow, or panic on recoverable conditions, and it should avoid exposing dependency error types directly unless intended. An application mainly needs to report errors well: an opaque `anyhow::Error` or `eyre::Report` with rich context ("while loading config from /etc/app.toml"), backtraces, and a single place near `main` or the request handler that formats errors for users or logs. Mixing these — a library returning `anyhow::Error`, or an application with hundreds of hand-written variants — is a common design smell.

## Question 049

### Question
When should a library panic rather than return an error?

### Answer
A panic signals a bug — a violated precondition or broken internal invariant — rather than an expected failure. Libraries may panic when a caller violates a documented contract that cannot be expressed in types, such as `slice[i]` with an out-of-range index or `Vec::with_capacity` with an overflowing size, ideally also offering a non-panicking alternative like `get` or `try_reserve`. Document such cases in a `# Panics` doc section. For any condition caused by input, I/O, or environment, return `Result`. Applications may configure `panic = "abort"` to shrink binaries, so libraries must not rely on unwinding for correctness. `catch_unwind` exists to isolate panics at boundaries — thread pools, FFI, plugin hosts — not for normal error handling.

## Question 050

### Question
What is the purpose of `#[non_exhaustive]`?

### Answer
`#[non_exhaustive]` on a public enum tells downstream crates that new variants may be added in the future, so their `match` expressions must include a wildcard arm. On a struct, it prevents external code from constructing it with literal syntax or destructuring it exhaustively, so new fields can be added later. This lets library authors evolve error enums and configuration structs without making semver-breaking releases. Within the defining crate, the attribute has no effect. The trade-off is that users lose exhaustiveness checking: when a new variant appears, their code still compiles and silently falls into the wildcard arm, which may hide behavior they would want to handle. Apply it to error kinds and options that are likely to grow, not to closed sets like `Ordering`.

## Question 051

### Question
What is the sealed trait pattern?

### Answer
A sealed trait is public, so users can name it in bounds and call its methods, but cannot be implemented outside the defining crate. The usual technique is a private supertrait: `mod private { pub trait Sealed {} }` and `pub trait Format: private::Sealed { ... }`, then implementing `Sealed` only for the crate's own types. Because external crates cannot name `private::Sealed`, they cannot satisfy the supertrait. Sealing lets library authors add new methods to the trait later without a breaking change, since no external implementations exist that would lack the new method, and lets internal code rely on a closed set of implementors. It is common for traits that represent internal type-level markers. Document the sealing so users are not confused by the error.

## Question 052

### Question
What are extension traits?

### Answer
An extension trait adds methods to types you do not own, since Rust lacks extension methods and the orphan rule forbids inherent impls on foreign types. You define a trait with the new methods and implement it for the foreign type, often via a blanket impl: `pub trait StrExt { fn is_blank(&self) -> bool; } impl StrExt for str { ... }`. Users must import the trait to call the methods, which keeps namespaces explicit. Well-known examples are `itertools::Itertools`, `futures::StreamExt`, `tokio::io::AsyncReadExt`, and `anyhow::Context`. The `Ext` suffix is the naming convention. Risks: method names can conflict with future inherent methods added upstream (inherent methods win, silently changing behavior if signatures match), and too many extension traits make code discovery harder.

## Question 053

### Question
What is the typestate pattern?

### Answer
Typestate encodes an object's state in its type, so invalid operations fail at compile time rather than at runtime. For example, `Connection<Disconnected>` has `connect(self) -> Connection<Connected>`, and only `Connection<Connected>` has `send()`. States are usually zero-sized marker types used as generic parameters with `PhantomData`, so there is no runtime cost. Consuming `self` on transitions ensures the old state cannot be reused. The pattern is used in builders that require mandatory fields before `build()` is available, in protocol implementations, and in embedded HAL crates where a GPIO pin configured as input cannot be written to. Drawbacks: more complex types, harder storage in collections when the state is only known at runtime, and potential code bloat from monomorphization.

## Question 054

### Question
What API design guidelines are commonly followed in Rust?

### Answer
The Rust API Guidelines summarize community conventions. Accept the most general input: `&str` instead of `&String`, `&[T]` instead of `&Vec<T>`, `impl AsRef<Path>` or `impl Into<String>` for flexibility. Return owned or concrete types, and avoid making callers clone unnecessarily. Follow naming conventions: `as_` for cheap borrowed views, `to_` for expensive conversions, `into_` for consuming conversions, `iter`/`iter_mut`/`into_iter` for iteration, and `try_` for fallible variants. Implement common traits eagerly — `Debug`, `Clone`, `PartialEq`, `Default`, `Send`/`Sync` where possible, and `serde` behind a feature flag. Make invalid states unrepresentable through types, keep fields private, use builders for complex construction, and document errors, panics, and safety requirements in standard doc sections.

## Question 055

### Question
What are `DoubleEndedIterator` and `ExactSizeIterator`?

### Answer
They are optional iterator traits that add capabilities. `DoubleEndedIterator` provides `next_back`, allowing iteration from the end; it enables `rev()`, `rfind`, `rposition`, and efficient `last` access. Slices, `Vec`, ranges, `chars()`, and most adapters over double-ended iterators implement it, while iterators like `filter` over a stream or an unbounded generator cannot. `ExactSizeIterator` promises that `len()` returns the exact remaining count, enabling precise preallocation and APIs that require known lengths. `TrustedLen` (unstable) and `FusedIterator` are related markers used for optimization and guarantees after `None`. When implementing your own iterators, implementing these traits where valid makes them work with more adapters and can noticeably improve performance of `collect` and `zip`.

## Question 056

### Question
Are iterator chains as fast as hand-written loops?

### Answer
Usually yes, and sometimes faster. Iterator adapters are generic structs with small methods; after monomorphization and inlining, LLVM typically reduces a chain like `v.iter().filter(...).map(...).sum()` to the same machine code as a manual loop. Iterating with `iter()` often eliminates bounds checks that indexed loops (`v[i]`) require, and the compiler can auto-vectorize simple reductions. Exceptions exist: `chain` and `flat_map` can hinder optimization because each `next` must check which part is active — `for_each` or `fold`, which use internal iteration, often help there — and debug builds are much slower due to missing inlining. Very long chains increase compile times. The practical rule is to write clear iterator code and inspect assembly or benchmark only in hot paths.

## Question 057

### Question
How do you reduce heap allocations in Rust code?

### Answer
Common techniques: preallocate with `Vec::with_capacity` and `String::with_capacity` when sizes are known; reuse buffers across iterations with `clear()`, which keeps capacity, instead of creating new collections; pass `&str` and `&[T]` instead of owned values; return `Cow` when modification is rare; and avoid `clone()` and `to_string()` in hot loops. For small collections that usually fit a fixed size, `smallvec::SmallVec` or `arrayvec` store elements inline on the stack. Use `Box<str>` or `Arc<str>` for immutable strings to save capacity overhead, and intern repeated strings. Arena allocators (`bumpalo`) make many short-lived allocations cheap. Always profile first — tools like `dhat` or heaptrack show where allocations actually happen, and many are not on the critical path.

## Question 058

### Question
How do you profile and benchmark Rust code?

### Answer
For microbenchmarks, `criterion` (or the newer `divan`) runs code many times, applies statistical analysis, detects regressions between runs, and uses `std::hint::black_box` to prevent the optimizer from removing the measured work. Always benchmark release builds and minimize system noise. For whole-program profiling, sampling profilers show where time is spent: `perf` on Linux, Instruments on macOS, Visual Studio Profiler or VTune on Windows; `cargo flamegraph` generates flame graphs conveniently. Enable `debug = true` in the release profile to get symbols. Memory profiling uses `dhat-rs`, heaptrack, or Valgrind's massif. For async applications, `tokio-console` reveals tasks that block or never yield. The general workflow: measure, form a hypothesis, change one thing, and measure again.

## Question 059

### Question
What does the `#[inline]` attribute do?

### Answer
`#[inline]` is a hint suggesting the compiler inline a function at call sites, and importantly, it makes the function's body available for inlining across crate boundaries. Without it, non-generic functions are compiled once in their own crate and typically cannot be inlined into other crates unless link-time optimization is enabled. Generic functions are always inlinable because they are instantiated in the calling crate. `#[inline(always)]` and `#[inline(never)]` are stronger requests, the latter useful for keeping cold paths such as error formatting out of hot code, often paired with `#[cold]`. Overusing `#[inline(always)]` can bloat code, hurt instruction cache, and increase compile times. Apply it to small, hot, non-generic functions in libraries, and verify with benchmarks.

## Question 060

### Question
What are LTO, `codegen-units`, and PGO?

### Answer
These are build-level optimizations. Link-time optimization (`lto = "fat"` or `"thin"` in a Cargo profile) lets LLVM optimize across crate boundaries, enabling inlining and dead-code elimination between your crate and its dependencies; it typically gives several percent speedup and smaller binaries at the cost of longer link times. `codegen-units` controls how many parallel pieces each crate is split into; the release default of 16 compiles faster, while `codegen-units = 1` allows better optimization. Profile-guided optimization (PGO) builds an instrumented binary, runs it on representative workloads to collect profiles, then rebuilds using that data to optimize branch layout and inlining; it can yield 10–20% improvements for large applications. The Rust compiler itself is built with PGO.

## Question 061

### Question
How can you use SIMD in Rust?

### Answer
There are several levels. Auto-vectorization: LLVM vectorizes simple loops automatically, especially with iterators, slices of known length, and `chunks_exact`; enabling target features such as `-C target-cpu=native` or `target-feature=+avx2` lets it use wider instructions, at the cost of portability. Explicit intrinsics: `std::arch::x86_64` and `std::arch::aarch64` expose platform-specific functions like `_mm256_add_ps`, which are `unsafe` and should be guarded by `#[target_feature(enable = "avx2")]` plus runtime detection via `is_x86_feature_detected!`. Portable SIMD: `std::simd` provides architecture-independent vector types but is still unstable, so crates like `wide` and `pulp` are used on stable. Always benchmark, since memory bandwidth often limits the gains.

## Question 062

### Question
What is data-oriented design, and how do Array-of-Structs and Struct-of-Arrays differ?

### Answer
Data-oriented design organizes data around how it is accessed to maximize cache efficiency. Array-of-Structs (`Vec<Particle>` where `Particle { pos, vel, mass, color }`) stores each object contiguously; it is convenient when you usually process all fields of one object. Struct-of-Arrays (`struct Particles { pos: Vec<Vec3>, vel: Vec<Vec3>, mass: Vec<f32> }`) stores each field contiguously; when a loop touches only positions and velocities, the CPU loads no unused data, prefetching works well, and SIMD vectorization becomes straightforward. Physics simulations, ECS game engines like Bevy, and columnar databases use SoA for this reason. The downside is less ergonomic code, since objects are spread across arrays; crates like `soa_derive` generate the boilerplate. Choose based on measured access patterns.

## Question 063

### Question
How do you implement graphs and other cyclic structures in Rust?

### Answer
Pointer-based graphs with mutual references fight the ownership model; `Rc<RefCell<Node>>` with `Weak` back-edges works but is verbose, slow, and prone to runtime borrow panics. The idiomatic alternative is an arena with indices: store all nodes in a `Vec<Node>` and represent edges as `usize` indices or newtype IDs, so `Node { edges: Vec<NodeId> }`. The vector owns everything, the borrow checker is satisfied, memory is contiguous and cache-friendly, and serialization is trivial. The trade-off is that dangling indices are possible after deletion; generational indices from crates like `slotmap` or `generational-arena` detect stale IDs. Libraries such as `petgraph` implement this approach with graph algorithms included. This pattern also underlies ECS designs and compiler ASTs.

## Question 064

### Question
Why are self-referential structs hard in Rust?

### Answer
A self-referential struct holds a reference to its own data, such as `struct Parsed { text: String, words: Vec<&str> }` where `words` points into `text`. Safe Rust cannot express its lifetime, because there is no name for "the lifetime of a field of this same struct", and moving the struct would invalidate the internal references if the data were stored inline. Practical solutions: store indices or ranges (`Vec<Range<usize>>`) instead of references; separate owner and borrower into two values with the borrower created later; use `Arc` and owned slices like `bytes::Bytes`; or use crates like `ouroboros` or `self_cell` that encapsulate the necessary unsafe code. Async futures are self-referential too, which is the reason `Pin` exists.

## Question 065

### Question
What is property-based testing, and how is it done in Rust?

### Answer
Property-based testing checks that a general property holds for many randomly generated inputs instead of a few hand-picked examples. With `proptest` or `quickcheck`, you write `proptest! { #[test] fn roundtrip(s in ".*") { assert_eq!(decode(&encode(&s)), s); } }`, and the framework generates hundreds of inputs. When a failure occurs, it shrinks the input to a minimal failing case, which makes bugs much easier to understand, and `proptest` stores failing seeds in a regression file so they are replayed later. Good properties include round-trips (serialize and deserialize), invariants (sorted output is sorted and has the same elements), and comparison with a simple reference implementation. It excels at finding edge cases such as empty strings, Unicode, and boundary integers.

## Question 066

### Question
How do you mock dependencies in Rust tests?

### Answer
Rust has no runtime reflection, so mocking relies on abstractions designed into the code. The usual approach is to define a trait for the dependency — `trait Clock { fn now(&self) -> Instant; }` or `trait UserRepo` — and make the code under test generic over it or accept `&dyn Trait`. Tests then supply a hand-written fake with predetermined behavior, which is often the simplest and most readable option. The `mockall` crate generates mocks with `#[automock]`, supporting expectations, call counts, and argument matching. For HTTP, tools like `wiremock` or `httpmock` start a local server; for databases, test containers or in-memory SQLite are common. Over-mocking couples tests to implementation, so prefer fakes and integration tests at service boundaries.

## Question 067

### Question
What is fuzzing and how is it done in Rust?

### Answer
Fuzzing feeds a program automatically generated inputs, guided by code coverage, to find crashes, panics, hangs, and undefined behavior. `cargo fuzz` uses libFuzzer: you write a target like `fuzz_target!(|data: &[u8]| { let _ = my_parser::parse(data); });`, and the fuzzer mutates inputs to explore new code paths, saving any crashing input as a reproducible test case. The `arbitrary` crate converts raw bytes into structured inputs such as enums or configuration objects. Combined with sanitizers or debug assertions, fuzzing is excellent for parsers, decoders, protocol implementations, and any code handling untrusted data. In Rust, typical findings are panics on unexpected input, integer overflows, and infinite loops. OSS-Fuzz runs continuous fuzzing for many open-source Rust crates.

## Question 068

### Question
What is snapshot testing?

### Answer
Snapshot testing compares output against a stored reference file instead of a hand-written expected value. With the `insta` crate, `assert_snapshot!(render(page))` or `assert_debug_snapshot!(ast)` saves the output on the first run; later runs fail if it changes, and `cargo insta review` shows diffs and lets you accept or reject changes interactively. It works well for complex outputs that are tedious to write by hand: compiler diagnostics, parsed ASTs, serialized JSON, generated code, and CLI output. Redactions handle non-deterministic fields like timestamps or IDs. The risk is that developers accept changes without inspecting them, turning tests into rubber stamps, so snapshots should be small, readable, and reviewed in code review like any other change.

## Question 069

### Question
What is a build script (`build.rs`)?

### Answer
A build script is a Rust program at the package root, named `build.rs`, that Cargo compiles and runs before building the crate. It is used to compile bundled C or C++ code with the `cc` crate, locate system libraries via `pkg-config`, generate Rust code — for instance bindings with `bindgen`, protobuf types with `prost-build`, or lookup tables — and embed build metadata such as the git hash. It communicates with Cargo by printing directives like `cargo::rustc-link-lib=ssl`, `cargo::rerun-if-changed=src/schema.proto`, and `cargo::rustc-env=VAR=value`; generated files go into `OUT_DIR` and are pulled in with `include!`. Without `rerun-if-changed`, the script may re-run on any file change, slowing builds. Build scripts execute arbitrary code, which matters for supply-chain security.

## Question 070

### Question
How does conditional compilation work?

### Answer
The `#[cfg(...)]` attribute includes an item only when a condition holds, and the `cfg!(...)` macro evaluates the condition to a boolean at compile time, keeping both branches type-checked. Conditions include target properties — `target_os = "windows"`, `target_arch = "x86_64"`, `target_pointer_width = "64"`, `unix` — as well as `test`, `debug_assertions`, `feature = "json"`, and custom flags set via `RUSTFLAGS` or build scripts. They combine with `all()`, `any()`, and `not()`. `#[cfg_attr(cond, attr)]` applies an attribute conditionally, such as `#[cfg_attr(feature = "serde", derive(Serialize))]`. Since Rust 1.80, Cargo checks `cfg` names against declared ones, catching typos like `feature = "jsno"`. A downside is that code behind inactive `cfg`s is not compiled, so CI should test all relevant combinations.

## Question 071

### Question
How does cross-compilation work in Rust?

### Answer
`rustc` is a cross-compiler by design: install a target's standard library with `rustup target add aarch64-unknown-linux-gnu` and build with `cargo build --target aarch64-unknown-linux-gnu`. Pure-Rust crates usually just work. The difficulties come from linking and native dependencies: you need a linker for the target and possibly cross-compiled C libraries, configured in `.cargo/config.toml` under `[target.<triple>] linker = "..."`. Tools simplify this: `cross` runs builds in Docker containers with preconfigured toolchains, `cargo-zigbuild` uses Zig as a portable C toolchain and linker, and musl targets (`x86_64-unknown-linux-musl`) produce fully static Linux binaries. Embedded targets like `thumbv7em-none-eabihf` use `no_std`. Platform tiers describe how well each target is tested and supported.

## Question 072

### Question
How do you manage supply-chain risks in Rust dependencies?

### Answer
Crates from crates.io can execute arbitrary code at build time via build scripts and procedural macros, and they can contain vulnerabilities, so dependency hygiene matters. `cargo audit` checks `Cargo.lock` against the RustSec advisory database. `cargo deny` enforces policies in CI: banned or duplicate crates, allowed licenses, permitted registries and git sources, plus advisories. `cargo vet` and `cargo crev` record human audits so teams can share trust decisions. Minimizing dependencies, disabling unused default features, and preferring widely used, maintained crates reduce exposure. Commit `Cargo.lock` for reproducible builds, review updates — Dependabot or Renovate help — and watch for typosquatting. `cargo tree` and `cargo tree -i crate` show why a dependency is included.

## Question 073

### Question
How does `serde` work, and what are common attributes?

### Answer
`serde` separates data structures from data formats. Types derive `Serialize` and `Deserialize`, which generate code describing the data in serde's data model; format crates like `serde_json`, `toml`, `bincode`, or `rmp-serde` implement `Serializer` and `Deserializer` for that model, so any type works with any format and no runtime reflection is used. Common attributes: `#[serde(rename = "userId")]` and `rename_all = "camelCase"` for naming, `default` to fill missing fields, `skip_serializing_if = "Option::is_none"`, `flatten` to merge nested structs, `deny_unknown_fields` for strict input, and enum representations such as `tag = "type"` or `untagged`. `with = "module"` customizes field handling, for example for timestamps. Errors in deserialization include the path to the problematic field.

## Question 074

### Question
What is zero-copy deserialization with `serde`?

### Answer
Zero-copy deserialization borrows data directly from the input buffer instead of allocating new strings. A struct like `struct Record<'a> { #[serde(borrow)] name: &'a str, tags: Vec<&'a str> }` deserialized from a `&'a str` of JSON points into the original text, avoiding many allocations when parsing large inputs. The `'de` lifetime in `Deserialize<'de>` exists for this purpose. It only works when the input outlives the result and the data needs no transformation: a JSON string containing escape sequences cannot be borrowed and requires `Cow<'a, str>` with `#[serde(borrow)]`, falling back to allocation when necessary. Types that must not borrow use `DeserializeOwned`, required, for example, when reading from a stream. Formats like `rkyv` take zero-copy further, accessing archived data without deserialization.

## Question 075

### Question
What is the difference between `log` and `tracing`?

### Answer
`log` is a lightweight logging facade: libraries call `info!`, `warn!`, and similar macros, and the application chooses an implementation like `env_logger`. Each record is a flat message with a level and target. `tracing`, from the Tokio project, adds structured, contextual instrumentation: fields are key-value pairs (`info!(user_id, "login")`), and spans represent periods of work such as a request, with their own fields, nested hierarchically. Events inside a span automatically carry the span's context, which is essential in async code where many requests interleave on the same threads. `#[instrument]` creates spans for functions automatically. Subscribers format output as text or JSON or export to OpenTelemetry for distributed tracing. `tracing` can consume `log` records, so both can coexist.

## Question 076

### Question
How do you build an HTTP service in Rust, for example with Axum?

### Answer
Axum, built on Tokio, Hyper, and the Tower middleware ecosystem, is a popular choice. You define a `Router` mapping routes to async handler functions: `Router::new().route("/users/{id}", get(get_user)).with_state(app_state)`. Handlers declare what they need through extractor arguments — `Path<u64>`, `Query<Params>`, `Json<CreateUser>`, `State<AppState>`, headers — and return anything implementing `IntoResponse`, such as `Json<T>`, a status code tuple, or a custom error type, which centralizes error-to-HTTP mapping. Shared state like a database pool is usually wrapped in `Arc` or is itself cheaply cloneable. Cross-cutting concerns — tracing, timeouts, CORS, compression, request limits — come from `tower-http` layers. Alternatives include Actix Web, known for performance, and Rocket, focused on ergonomics.

## Question 077

### Question
How does `sqlx` provide compile-time checked SQL queries?

### Answer
`sqlx` is an async SQL toolkit for PostgreSQL, MySQL, and SQLite that lets you write raw SQL rather than using an ORM DSL. Its `query!` and `query_as!` macros connect to a development database at compile time (via `DATABASE_URL`), ask the database to prepare the statement, and verify that the SQL is valid, the parameter types match, and the result columns map onto Rust types including nullability, so typos and schema drift become compile errors. For CI or offline builds, `cargo sqlx prepare` stores query metadata in a `.sqlx` directory. It also provides connection pools, transactions, and migrations. The trade-offs are the need for a database during development and slower compilation. Diesel, a fully typed query builder, and SeaORM are alternatives.

## Question 078

### Question
How do you call a method when several traits define the same name?

### Answer
If a type implements two traits with a method of the same name, or a trait method shares a name with an inherent method, `x.name()` resolves to the inherent method first; otherwise the call is ambiguous. Disambiguate with `Trait::name(&x)` or fully qualified syntax `<Type as Trait>::name(&x)`. The fully qualified form is required for associated functions without `self`, like `<Dog as Animal>::baby_name()`, because the compiler has no receiver to infer the type from. It also appears in generic code to name associated types precisely: `<T as Iterator>::Item`, or `<T as IntoIterator>::IntoIter` when bounds involve several traits that each define `Item`. Macros and generated code use fully qualified paths everywhere to avoid ambiguity with user-defined traits in scope.

## Question 079

### Question
What are default generic type parameters?

### Answer
A generic parameter can declare a default type, used when the user does not specify one: `trait Add<Rhs = Self> { type Output; fn add(self, rhs: Rhs) -> Self::Output; }`. Most users write `impl Add for Point`, meaning `Add<Point>`, while `impl Add<Meters> for Millimeters` overrides the default for mixed-type operations. Defaults are also used on structs: `HashMap<K, V, S = RandomState>` lets most code ignore the hasher while advanced users plug in a faster one such as `ahash` or `FxHasher`. They are mainly a tool for extending existing APIs without breaking users — adding a defaulted generic parameter to a type is generally backward compatible. Note that defaults do not affect type inference in function calls.

## Question 080

### Question
What changed in closure capture with the 2021 edition?

### Answer
Before Rust 2021, a closure that used `s.field` captured the entire variable `s`. Since the 2021 edition, closures capture disjoint fields, meaning only the precise paths they use: a closure reading `self.name` captures `&self.name`, so other code can mutably borrow `self.items` at the same time. This removed many borrow-checker errors, particularly in methods using closures on `self`, and reduced the need to copy fields into local variables beforehand. With `move`, only the used fields are moved, leaving the rest of the struct usable. One subtle consequence: drop timing can change, since a field may be dropped at a different point than the whole struct; `cargo fix --edition` inserts `let _ = &s;` where this might matter.

## Question 081

### Question
What do `transpose`, `flatten`, and `?` on `Option` do?

### Answer
`transpose` swaps nesting between `Option` and `Result`: `Option<Result<T, E>>` becomes `Result<Option<T>, E>` and vice versa. A typical case is an optional field that must be parsed: `let port = env_value.map(|s| s.parse::<u16>()).transpose()?;` yields `Option<u16>` while propagating parse errors. `Option::flatten` converts `Option<Option<T>>` to `Option<T>`, and `Result::flatten` is available in newer versions. The `?` operator works on `Option` in functions returning `Option`, returning `None` early, but it does not mix `Option` and `Result` automatically; convert with `ok_or`, `ok()`, or `ok_or_else`. Combinators like `zip`, `xor`, `filter`, `is_some_and`, and `is_none_or` help express conditions without nested matches.

## Question 082

### Question
What do bounds like `Box<dyn Trait + Send + Sync + 'static>` mean?

### Answer
A trait object type can include auto-trait bounds and a lifetime. `+ Send` means the concrete type behind the pointer can be moved to another thread, `+ Sync` means it can be shared between threads by reference, and `+ 'static` means it contains no borrowed data with shorter lifetimes. These are needed when trait objects cross thread or task boundaries, which is why error types commonly appear as `Box<dyn Error + Send + Sync + 'static>`. Each trait object has a default lifetime bound: `Box<dyn Trait>` means `Box<dyn Trait + 'static>`, while `&'a dyn Trait` means `&'a (dyn Trait + 'a)`. When storing a trait object that borrows data, you must write `Box<dyn Trait + 'a>` explicitly. Only auto traits may be added as extra bounds.

## Question 083

### Question
When should you use an enum instead of a trait object for polymorphism?

### Answer
Use an enum when the set of variants is closed and known to you: `enum Shape { Circle(Circle), Rect(Rect) }` with a `match` in each method. Enums are stored inline without boxing, dispatch through a cheap branch that the compiler can inline, support pattern matching and exhaustiveness checks, and work with `serde` easily. Adding a new operation is easy, but adding a variant requires updating every `match`. Use trait objects when the set is open — plugins or user-provided types — or when variants are defined in other crates; adding a type is easy, but you pay for indirect calls and usually heap allocation. The `enum_dispatch` crate generates enum-based dispatch from a trait, often making it noticeably faster than `dyn`.

## Question 084

### Question
How do you make a custom collection work with `for` loops?

### Answer
Implement `IntoIterator` three times: for the collection by value (yielding `T`), for `&Collection` (yielding `&T`), and for `&mut Collection` (yielding `&mut T`). For example: `impl<'a, T> IntoIterator for &'a MyList<T> { type Item = &'a T; type IntoIter = Iter<'a, T>; fn into_iter(self) -> Self::IntoIter { self.iter() } }`. Then `for x in &list`, `for x in &mut list`, and `for x in list` all work, matching the conventions of standard collections. Also provide inherent `iter()` and `iter_mut()` methods. If the collection wraps a `Vec` or slice, you can often return `std::slice::Iter<'a, T>` directly rather than writing a custom iterator. Implementing `FromIterator` and `Extend` lets the collection be used with `collect()` and `extend()` as well.

## Question 085

### Question
How do generics affect compile time and binary size, and how can you mitigate it?

### Answer
Each distinct instantiation of a generic function is compiled separately (monomorphization). A function generic over `impl AsRef<Path>`, called with `&str`, `String`, and `PathBuf`, produces three copies of the entire body. Large generic functions used with many types inflate binaries and slow builds. The standard mitigation is the inner-function pattern: keep a thin generic wrapper that converts the argument, then calls a non-generic inner function containing the real logic: `fn open<P: AsRef<Path>>(p: P) -> io::Result<File> { fn inner(p: &Path) -> io::Result<File> { ... } inner(p.as_ref()) }`. The standard library uses this widely. Other options include `dyn Trait` for rarely called code, splitting crates, and inspecting bloat with `cargo bloat` or `cargo llvm-lines`.

## Question 086

### Question
How do you implement graceful shutdown in a Tokio service?

### Answer
Graceful shutdown means stopping accepting new work, letting in-flight work finish within a deadline, and releasing resources cleanly. Typically you wait for a signal with `tokio::signal::ctrl_c()` or a Unix `SIGTERM` stream, then broadcast cancellation to tasks via `tokio_util::sync::CancellationToken` or a `watch` channel. Each task uses `select!` to react to cancellation at safe points. Web frameworks support it directly: Axum's `serve(...).with_graceful_shutdown(signal)` stops accepting connections and waits for active requests. Track spawned tasks with a `JoinSet` or `TaskTracker` so the main task can wait for all of them, applying a timeout to avoid hanging forever. Finally, flush buffered logs and telemetry and close database pools. In Kubernetes, this cooperates with termination grace periods.

## Question 087

### Question
What is backpressure, and how do you implement it in async Rust?

### Answer
Backpressure means slowing producers when consumers cannot keep up, instead of buffering unboundedly until memory is exhausted. In async Rust, the primary tool is the bounded channel: `tokio::sync::mpsc::channel(100)`, where `send().await` waits when the buffer is full, naturally pausing the producer. Unbounded channels remove that protection and should be used only when the producer is inherently limited. For concurrent work, `Semaphore` limits in-flight operations, `buffer_unordered(n)` bounds concurrency in streams, and Tower's `ConcurrencyLimit` and `LoadShed` layers protect services, rejecting requests quickly when overloaded. TCP itself provides backpressure if you stop reading. A common bug is spawning a task per incoming item without limits, which turns a load spike into an out-of-memory crash.

## Question 088

### Question
How do you limit concurrency with a semaphore?

### Answer
A semaphore holds a fixed number of permits; a task must acquire one before proceeding and returns it when done. With `tokio::sync::Semaphore`, wrap it in an `Arc`, and in each task call `let _permit = sem.acquire().await?;` — or `acquire_owned()` to move the permit into a spawned task. The permit is released automatically when dropped (RAII). This limits concurrent outgoing HTTP requests to respect a rate limit, caps simultaneous database queries below the pool size, or bounds parallel file operations to avoid exhausting file descriptors. Unlike a mutex, which allows one holder, a semaphore allows N. Be careful not to hold permits during unrelated slow work, and remember that `acquire` returns an error if the semaphore has been closed.

## Question 089

### Question
What is the actor pattern in Rust?

### Answer
An actor is a task that exclusively owns some state and processes messages from a channel one at a time, so no locks are needed. Clients hold a cloneable handle containing an `mpsc::Sender<Command>`; each command enum variant may include a `oneshot::Sender` for the reply: `Command::Get { key, resp: oneshot::Sender<Option<Value>> }`. The actor loop is `while let Some(cmd) = rx.recv().await { match cmd { ... } }`. This pattern fits Rust's ownership model well, avoids holding locks across `.await`, serializes access to resources like connections or caches, and gives natural backpressure with bounded channels. Trade-offs include message-passing overhead, a single actor becoming a bottleneck, and needing explicit handling when the actor stops and senders receive errors. Frameworks like `actix` and `ractor` exist, but plain Tokio usually suffices.

## Question 090

### Question
How do you test async code?

### Answer
Annotate tests with `#[tokio::test]`, which creates a runtime for each test, using a current-thread runtime by default; specify `flavor = "multi_thread"` to test behavior that requires parallelism. Inside, you can `.await` normally and return `Result` for `?`. For time-dependent logic such as timeouts, retries, and rate limiters, `tokio::time::pause()` (with the `test-util` feature) freezes the clock and advances it automatically when all tasks are idle, so a test of a 30-second timeout runs instantly and deterministically. `tokio::time::advance` moves time manually. For concurrency bugs, the `loom` crate explores possible thread interleavings systematically, and `turmoil` simulates networks and failures. Avoid real sleeps in tests, because they make suites slow and flaky.

## Question 091

### Question
What is `UnsafeCell`, and why is it fundamental?

### Answer
`UnsafeCell<T>` is the only legal way in Rust to obtain mutable access to data through a shared reference. The compiler assumes that data behind `&T` never changes, enabling optimizations such as caching values in registers. `UnsafeCell` opts out of that assumption: its `get()` method returns `*mut T` from `&self`, and the programmer must ensure that accesses do not race or alias incorrectly. Every interior mutability type is built on it: `Cell`, `RefCell`, `Mutex`, `RwLock`, `OnceLock`, and the atomics. Casting a `&T` to `*mut T` and writing through it without `UnsafeCell` is always undefined behavior, even if it appears to work. `UnsafeCell<T>` is `!Sync`, so wrappers must implement `Sync` explicitly after providing synchronization.

## Question 092

### Question
What does `no_std` mean, and where is it used?

### Answer
`#![no_std]` tells the compiler not to link the standard library, using only `core`, which contains language primitives, `Option`, `Result`, iterators, slices, formatting traits, and atomics, but nothing requiring an operating system such as files, threads, or networking. Adding the `alloc` crate brings heap-based types like `Vec`, `String`, and `Box` when a global allocator is provided. `no_std` is used for microcontrollers, bootloaders, OS kernels, hypervisors, and some WebAssembly targets. Such binaries must define a `#[panic_handler]` and usually an entry point via crates like `cortex-m-rt`. The embedded ecosystem builds on `embedded-hal` traits, PAC/HAL crates, and async frameworks like Embassy. Libraries often support both via an `std` feature, increasing their reach.

## Question 093

### Question
How is Rust used with WebAssembly?

### Answer
Rust compiles to WebAssembly through targets such as `wasm32-unknown-unknown` for browsers and `wasm32-wasip1`/`wasm32-wasip2` for WASI runtimes like Wasmtime. For browsers, `wasm-bindgen` generates glue so Rust functions can be called from JavaScript and Rust can call browser APIs via `web-sys` and `js-sys`; `wasm-pack` or Trunk build and package the result. Rust is popular here because it has no garbage collector or heavy runtime, producing small, fast modules. Typical uses are compute-heavy parts of web apps such as image processing, simulations, and parsers, plus full UI frameworks like Leptos, Yew, and Dioxus. Server-side, WASI and the component model enable sandboxed plugins. Costs include JS-boundary overhead and binary size, which `wasm-opt` helps reduce.

## Question 094

### Question
What are good documentation practices in Rust?

### Answer
Public items get `///` doc comments; modules and crates get `//!` comments describing their purpose. The first line is a short summary shown in listings. Standard sections are `# Examples` with runnable doc tests, `# Errors` describing when `Err` is returned, `# Panics`, and `# Safety` for unsafe functions. Intra-doc links like ``[`Vec::push`]`` are checked by rustdoc and resolve automatically, preventing broken links. `#![warn(missing_docs)]` enforces documentation coverage, and `cargo doc --open` previews output. Feature-gated items can be annotated with `#[doc(cfg(...))]`, and docs.rs metadata in `Cargo.toml` controls which features are enabled when building published documentation. Including a README via `#![doc = include_str!("../README.md")]` keeps the crate front page and README in sync.

## Question 095

### Question
What changes count as breaking in a Rust library?

### Answer
SemVer in Rust is subtle because many changes affect users indirectly. Clearly breaking: removing or renaming public items, changing function signatures, adding a required method to a non-sealed trait, adding a field to a public struct with all-public fields, adding a variant to an exhaustive enum, and removing `const` from a function that was previously `const`. Less obvious: adding a private field that removes an auto trait like `Send`; adding a trait implementation that creates method or inference ambiguity; tightening generic bounds; raising the minimum supported Rust version, which many projects treat as minor; and changing re-exported dependency major versions. `cargo-semver-checks` detects many of these automatically, and `#[non_exhaustive]` plus sealed traits reduce the surface that can break.

## Question 096

### Question
How do you design a type intended to be shared across threads?

### Answer
Decide whether the type is a cheap handle or a heavy resource. A common design makes the public type a cheaply cloneable handle around `Arc<Inner>`, so users can clone it into tasks freely; `reqwest::Client` and `sqlx::Pool` work this way. Methods take `&self`, and mutable state inside uses the right synchronization: atomics for counters, `Mutex` or `RwLock` for small critical sections, or channels to an internal actor for complex state. Ensure the type is `Send + Sync`, and add a static assertion test, for example a function that requires `T: Send + Sync` and is called with your type, so a future change introducing `Rc` fails CI. Avoid exposing lock guards in the API, since that leaks locking details and invites deadlocks.

## Question 097

### Question
How do you handle configuration in a Rust application?

### Answer
A common approach is a strongly typed `Config` struct deriving `Deserialize`, loaded once at startup from layered sources: defaults, a TOML or YAML file, environment variables, and command-line flags, with later sources overriding earlier ones. Crates like `config`, `figment`, and `clap` (with its `env` feature) implement layering. Validate eagerly at startup — invalid ports, missing secrets, unreachable paths — and fail fast with a clear error, instead of discovering problems on the first request. Use newtypes and enums to make invalid values unrepresentable, and `secrecy::SecretString` to avoid accidentally logging secrets. Pass the configuration explicitly, often inside an `Arc`, rather than relying on global mutable state, which keeps code testable. `dotenvy` loads `.env` files for local development.

## Question 098

### Question
How do you choose between threads, async, and Rayon?

### Answer
The choice depends on the workload. For many concurrent I/O-bound operations — network servers, clients making thousands of requests — async with Tokio is ideal: tasks are cheap, a few threads can handle tens of thousands of connections, and timeouts and cancellation compose well. For CPU-bound data processing — transforming large collections, simulations, image processing — Rayon or scoped threads give parallelism with minimal code. For a small number of long-running independent activities, such as a background worker or a dedicated device-polling loop, plain OS threads are simplest and avoid async complexity. Mixed systems combine them: an async server delegating heavy computation to Rayon through `spawn_blocking` or a channel. Using async for CPU-heavy code or threads for massive I/O concurrency are common mistakes.

## Question 099

### Question
What common mistakes do Middle-level Rust developers make?

### Answer
Typical mistakes include holding `std::sync::MutexGuard` or `RefCell` borrows across `.await`, calling blocking code inside async tasks, and using unbounded channels or unlimited `tokio::spawn` without backpressure. In API design, developers often expose dependency types unintentionally, forget `#[non_exhaustive]` on growing enums, or use `anyhow` in libraries. Overusing generics bloats compile times, while overusing `dyn` and `Arc<Mutex<...>>` reflects unclear ownership. In unsafe code, common errors are missing `SAFETY` comments, creating aliasing `&mut` references from raw pointers, and relying on `Drop` for soundness. Others include benchmarking without `black_box`, ignoring cancellation safety in `select!` loops, and writing macros where a function would do. Clippy, Miri, and code review catch many of these.

## Question 100

### Question
What should a Middle Rust developer be comfortable with?

### Answer
A Middle developer should understand the type system deeply enough to use `?Sized`, associated types, GATs, higher-ranked bounds, `PhantomData`, and dyn-compatibility rules when designing APIs. They should write production async code with Tokio: spawning versus joining, `select!` with cancellation safety, avoiding blocking, backpressure, graceful shutdown, and testing with paused time. They should apply concurrency primitives correctly, including atomics with appropriate orderings, and parallelize CPU work with Rayon. They should write declarative macros and understand procedural macros, use unsafe code and FFI responsibly with Miri, and design errors differently for libraries and applications. Finally, they should profile and optimize with evidence, manage builds, features, and dependencies, and follow API guidelines and semver rules.
