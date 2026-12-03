# C++ Middle Interview Questions

Question-answer interview preparation file for C++ at Middle level.

## Question 001

### Question
What is the C++ memory model, and what does "happens-before" mean?

### Answer
The C++11 memory model defines how threads interact through memory: which values a read may observe and which reorderings are allowed. Compilers and CPUs reorder memory operations aggressively for performance, so without synchronization, one thread may see another thread's writes late, partially, or in a different order. The central concept is happens-before: if operation A happens-before B, then B is guaranteed to see the effects of A. Within a thread, program order provides it; across threads, it is established by synchronization, such as unlocking a mutex that another thread later locks, a release store read by an acquire load, thread creation and join, or condition variable notifications. A program in which conflicting accesses are not ordered by happens-before contains a data race and has undefined behavior.

## Question 002

### Question
What do the memory orders `relaxed`, `acquire`, `release`, and `seq_cst` mean?

### Answer
Atomic operations take a `std::memory_order`. `relaxed` guarantees atomicity and a consistent modification order for that one variable, but no ordering of other memory; it suits statistics counters and reference count increments. A `release` store guarantees that all writes before it in that thread become visible to any thread that performs an `acquire` load reading the stored value; this pair implements message passing: write data, then `ready.store(true, release)`; the reader does `ready.load(acquire)` and then safely reads the data. `acq_rel` combines both for read-modify-write operations. `seq_cst`, the default, adds a single total order over all sequentially consistent operations, which is easiest to reason about but can be slower, especially on ARM and POWER. Weaker orders should only be used with clear reasoning and testing.

## Question 003

### Question
How do `compare_exchange_weak` and `compare_exchange_strong` differ, and how is a CAS loop written?

### Answer
`compare_exchange` atomically compares the current value with an expected value and, if equal, replaces it with a desired value; if not, it writes the current value into the `expected` argument and returns `false`. The `weak` version may fail spuriously even when values match, because on LL/SC architectures like ARM, it maps directly to load-linked/store-conditional instructions that can fail due to unrelated cache activity. In loops, `weak` is preferred for performance: `auto old = x.load(); while (!x.compare_exchange_weak(old, f(old))) {}` — note that `old` is refreshed automatically on failure. Use `strong` when a single attempt decides an action and spurious failure would be wrong or expensive. CAS loops implement lock-free updates such as atomic maximum, stack push, and reference counting with conditions.

## Question 004

### Question
What is false sharing, and how do you prevent it?

### Answer
CPUs keep caches coherent at the granularity of cache lines, usually 64 bytes (128 on some ARM and Apple chips). When two threads frequently write different variables located on the same cache line, every write invalidates the line in the other core's cache, forcing expensive transfers even though the threads never share data logically. This false sharing can make multi-threaded code slower than single-threaded code; typical victims are per-thread counters in an array, or adjacent atomics in a struct. Prevention: align independently written data to separate cache lines with `alignas(64)` or `alignas(std::hardware_destructive_interference_size)` (C++17, though compiler support and ABI caveats exist), accumulate into thread-local variables and merge at the end, and group data by which thread writes it. Profilers like `perf c2c` and VTune detect false sharing.

## Question 005

### Question
How would you design a lock-free single-producer single-consumer queue?

### Answer
An SPSC queue is the simplest useful lock-free structure: a fixed-size ring buffer with a `head` index written only by the consumer and a `tail` index written only by the producer, both `std::atomic<size_t>`. The producer writes the element into `buffer[tail]`, then publishes it with `tail.store(next, std::memory_order_release)`; the consumer reads `tail` with `acquire`, so the element's contents are guaranteed visible, consumes it, then advances `head` with `release`. The producer checks fullness by loading `head` with `acquire`. Optimizations include placing `head` and `tail` on separate cache lines to avoid false sharing, caching the other side's index locally to reduce cross-core traffic, and using a power-of-two capacity for cheap masking. SPSC queues are common in audio processing, logging, and game engines between threads.

## Question 006

### Question
How do you design a thread pool?

### Answer
A basic thread pool has a fixed set of worker threads, typically sized to `std::thread::hardware_concurrency()`, and a task queue protected by a mutex and condition variable. Workers wait for tasks, pop and execute them, and exit when a shutdown flag is set. Submitting a task returns a `std::future` via `std::packaged_task` so callers get results and exceptions. Important design decisions: bounded versus unbounded queues (bounded provides backpressure), how shutdown handles pending tasks, exception handling inside tasks, avoiding deadlock when tasks wait for other tasks in the same pool, and contention on a single shared queue. High-performance pools use per-worker queues with work stealing, as Intel TBB and many game engines do. Separate pools for CPU-bound and blocking I/O tasks prevent starvation.

## Question 007

### Question
How do you prevent deadlocks in C++ code?

### Answer
A deadlock occurs when threads wait for each other's locks in a cycle. Strategies: acquire multiple mutexes atomically with `std::scoped_lock(m1, m2)`, which uses a deadlock-avoidance algorithm; define a global lock ordering or lock hierarchy and acquire locks only in that order, which can be checked at runtime in debug builds; never call unknown code — callbacks, virtual functions, signals — while holding a lock, since it may try to acquire other locks; keep critical sections short; and avoid nested locking where possible by copying data out of the critical section. Recursive mutexes hide design problems rather than solving them. Use `try_lock_for` with timeouts to detect potential deadlocks. ThreadSanitizer detects lock-order inversions, and Clang's thread safety annotations (`GUARDED_BY`, `REQUIRES`) catch many locking mistakes at compile time.

## Question 008

### Question
What synchronization primitives did C++20 add?

### Answer
C++20 added several primitives beyond mutexes and condition variables. `std::counting_semaphore<N>` and `std::binary_semaphore` limit concurrent access to a resource or signal between threads, with `acquire()` and `release()`; they are lighter than mutex-plus-condition-variable combinations. `std::latch` is a single-use countdown: threads call `count_down()`, and `wait()` blocks until the counter reaches zero, useful for waiting until several workers finish initialization. `std::barrier` is reusable: a fixed number of threads repeatedly synchronize at a phase boundary, with an optional completion function, useful in iterative parallel simulations. Atomics gained `wait()`, `notify_one()`, and `notify_all()`, enabling efficient blocking on an atomic value without busy waiting. `std::atomic_ref` allows atomic operations on non-atomic objects, and `std::atomic<std::shared_ptr<T>>` provides thread-safe pointer swaps.

## Question 009

### Question
How do C++20 coroutines work?

### Answer
A coroutine is a function that can suspend and resume execution; any function using `co_await`, `co_yield`, or `co_return` is a coroutine. The compiler transforms it into a state machine whose local variables and state live in a coroutine frame, usually heap-allocated. The return type determines behavior through its nested `promise_type`, which defines what happens at the start (`initial_suspend`), at the end (`final_suspend`), on `co_return`, on `co_yield`, and on exceptions. `co_await expr` uses an awaiter with `await_ready`, `await_suspend` (receiving a `std::coroutine_handle` to resume later), and `await_resume`. C++20 provides only these low-level mechanisms, not ready-made task types, so libraries like cppcoro, Asio, folly, or C++23's `std::generator` supply them. Coroutines enable asynchronous code that reads sequentially, without callback chains.

## Question 010

### Question
What lifetime pitfalls exist with coroutines?

### Answer
Because coroutines suspend and resume later, possibly on another thread, lifetimes become tricky. Reference parameters are stored as references in the coroutine frame: `task<void> process(const std::string& s)` called with a temporary leaves `s` dangling after the first suspension. Take parameters by value in coroutines that suspend. Lambdas that are coroutines store captures in the lambda object, not the frame, so if the lambda is destroyed while the coroutine is suspended, captures dangle — a well-known trap with `[&]` or even `[=]` capturing lambdas. Similarly, `this` must outlive member coroutines. The coroutine frame itself must be destroyed exactly once via `handle.destroy()` or by running to completion with appropriate `final_suspend`; leaking or double-destroying frames is common in hand-written task types. Static analyzers and Clang's `[[clang::coro_lifetimebound]]` help.

## Question 011

### Question
What are `std::generator` and task types?

### Answer
`std::generator<T>` (C++23) is a synchronous coroutine type that lazily produces a sequence of values with `co_yield` and models a range, so it works with range-based `for` and views: `std::generator<int> fib() { int a = 0, b = 1; while (true) { co_yield a; std::tie(a, b) = std::pair(b, a + b); } }`. It replaces hand-written iterator classes for complex traversals, such as tree walking or parsing streams. Task types represent asynchronous computations: `task<T>` started lazily and awaited by another coroutine, typically resumed by an executor or I/O event loop. The standard does not yet include a general task type; libraries like Asio (`awaitable<T>`), cppcoro, folly, and libunifex provide them, and C++26's `std::execution` (senders and receivers) defines a standard model for asynchronous composition.

## Question 012

### Question
What are parallel algorithms and execution policies?

### Answer
C++17 allowed most standard algorithms to take an execution policy as the first argument: `std::sort(std::execution::par, v.begin(), v.end());`. `seq` runs sequentially, `par` allows parallel execution on multiple threads, `par_unseq` allows parallelism and vectorization within threads, and C++20 adds `unseq` for vectorization only. With `par`, element access functions must not cause data races, and with `par_unseq`, they must not use locks, since operations may interleave within a single thread. Exceptions thrown inside call `std::terminate`. Implementation quality varies: MSVC supports them natively, while GCC's libstdc++ relies on Intel TBB, and libc++ support arrived later. They give easy speedups for large, CPU-bound workloads, but small inputs may get slower due to threading overhead, so measure. Alternatives include OpenMP, TBB, and HPX.

## Question 013

### Question
How do you make code vectorizable, and when do you use SIMD intrinsics?

### Answer
Modern compilers auto-vectorize loops at `-O2`/`-O3`, processing several elements per instruction with SSE, AVX, or NEON, but only when they can prove it is safe. Helpful practices: simple counted loops over contiguous arrays, no function calls that cannot be inlined, no aliasing between input and output pointers (use `__restrict` or separate local copies), structure-of-arrays data layouts, avoiding data-dependent branches, and enabling target features (`-mavx2`, `-march=native`, `/arch:AVX2`). Floating-point reductions vectorize only with relaxed math flags or explicit reassociation, because vectorization changes summation order. Check compiler reports (`-fopt-info-vec`, `-Rpass=loop-vectorize`, `/Qvec-report`). When the compiler fails, use intrinsics (`<immintrin.h>`) or libraries such as xsimd, Highway, or Eigen; `std::experimental::simd` and C++26's `std::simd` provide portable vector types.

## Question 014

### Question
How do you design cache-friendly data structures?

### Answer
Memory access is often the main bottleneck: a cache miss to RAM costs hundreds of cycles, while computation costs a few. Cache-friendly design keeps frequently accessed data contiguous and compact. Prefer `std::vector` and flat arrays over node-based containers like `std::list` and `std::map`; use open-addressing hash maps; store objects by value rather than by pointer; and separate hot fields from cold ones. Structure-of-arrays (SoA) layouts store each field in its own array, so loops touching only positions and velocities load nothing else and vectorize well, whereas array-of-structures (AoS) is better when all fields of an object are used together. Access memory sequentially to benefit from hardware prefetching, and process data in blocks that fit in L1 or L2 cache, as in tiled matrix multiplication.

## Question 015

### Question
What are polymorphic memory resources (`std::pmr`)?

### Answer
Classic allocators are template parameters, so `std::vector<int, MyAlloc>` is a different type from `std::vector<int>`, which makes custom allocation viral and inconvenient. C++17's `std::pmr` uses runtime polymorphism instead: containers like `std::pmr::vector<T>` hold a pointer to a `std::pmr::memory_resource`, so containers with different allocation strategies share the same type. Standard resources include `monotonic_buffer_resource`, which allocates by bumping a pointer, possibly from a stack buffer, and frees everything at once — ideal for per-request or per-frame temporary data — plus `unsynchronized_pool_resource` and `synchronized_pool_resource` for pooling fixed-size blocks, and `null_memory_resource` to detect unexpected allocations. Allocators propagate to nested containers automatically. The cost is a virtual call per allocation, which is usually negligible compared to the savings.

## Question 016

### Question
What is the small buffer optimization?

### Answer
The small buffer optimization stores small objects directly inside a wrapper object's own storage instead of allocating on the heap, switching to heap allocation only when the content exceeds the buffer. `std::string` uses it (short string optimization), typically storing 15 to 22 characters inline. Implementations of `std::function` and `std::any` store small callables or values inline. Libraries provide small vectors, such as `boost::container::small_vector<T, N>`, `absl::InlinedVector`, and LLVM's `SmallVector`, which keep up to N elements inline. Benefits are fewer allocations and better cache locality for common small cases. Costs: larger object size even when empty, more expensive moves since inline elements must be moved individually rather than swapping pointers, and iterators and pointers invalidated on moves. Choose N based on measured typical sizes.

## Question 017

### Question
What is placement new, and how do object lifetimes work with raw storage?

### Answer
Placement new constructs an object in already allocated memory: `new (buffer) Widget(args)`, where `buffer` is suitably sized and aligned storage. It separates allocation from construction, which containers, memory pools, `std::optional`, and `std::variant` rely on. You must explicitly destroy such objects with `ptr->~Widget()` or `std::destroy_at(ptr)` before reusing or freeing the memory, and never call `delete` on them. C++20 offers `std::construct_at`, which is also usable in constant expressions. Using a pointer to the old object after constructing a new one in the same storage can be undefined if the type has const or reference members; `std::launder` obtains a valid pointer in such cases. Storage should be `alignas(T) std::byte buf[sizeof(T)]`, rather than the deprecated `std::aligned_storage`.

## Question 018

### Question
What are implicit-lifetime types and `std::start_lifetime_as`?

### Answer
Formally, an object exists only after being created by a definition, `new`, or certain operations. Code that receives raw bytes — from `malloc`, a network buffer, or a memory-mapped file — and casts them to `Header*` technically accesses an object that was never created, which was undefined behavior, even though such code is ubiquitous. C++20 introduced implicit-lifetime types (scalars, aggregates of them, and classes with trivial constructors and destructors) and rules that operations such as `malloc`, `memcpy`, and `operator new` implicitly create such objects if doing so makes the program valid. C++23 added `std::start_lifetime_as<T>(ptr)` to explicitly begin the lifetime of an object of implicit-lifetime type in existing storage, preserving its bytes, which is the correct way to reinterpret received data without copying. Alignment requirements still apply.

## Question 019

### Question
How do you safely reinterpret bytes as another type?

### Answer
Casting pointers between unrelated types (`*reinterpret_cast<uint32_t*>(&floatValue)`) violates strict aliasing and possibly alignment, causing undefined behavior that optimizers exploit. Safe approaches: `std::memcpy(&dest, &src, sizeof(dest))`, which compilers optimize into a single register move, works with any trivially copyable types; `std::bit_cast<To>(from)` (C++20) does the same for types of equal size, returns by value, and is `constexpr`. Accessing bytes through `char*`, `unsigned char*`, or `std::byte*` is always allowed, so serialization code can read object representations. For parsing binary formats, read fields via `memcpy` from the buffer at the right offsets, which also handles misaligned data, and convert endianness explicitly. Unions for type punning are undefined behavior in C++ despite being common in C and supported by GCC as an extension.

## Question 020

### Question
What do "trivially copyable" and "standard layout" mean?

### Answer
A trivially copyable type has trivial or deleted copy and move operations and a trivial, non-deleted destructor: copying it is equivalent to copying its bytes, so `memcpy` is valid and the standard library uses `memmove` for bulk copies of such types. Examples are scalars, plain structs of them, and arrays. Types with virtual functions, user-defined copy constructors, or members like `std::string` are not. Standard layout types have a predictable memory layout compatible with C structs: all non-static data members with the same access control, no virtual functions or virtual bases, and restrictions on base classes. This allows `offsetof` and interoperability with C. Both properties are checked with `std::is_trivially_copyable_v` and `std::is_standard_layout_v`, and are important for serialization, GPU buffers, shared memory, and interop.

## Question 021

### Question
What state is a moved-from object in, and how should self-move be handled?

### Answer
The standard library guarantees that moved-from library objects are in a "valid but unspecified state": all invariants hold, so you can destroy them, assign new values, or call functions without preconditions, such as `clear()` or `size()`, but you cannot rely on their contents. In practice, a moved-from `std::string` or `std::vector` is usually empty, but this is not guaranteed for strings using small buffer optimization. Your own types should follow the same rule: after a move, the object must be destructible and assignable, and ideally in a documented, simple state like empty. Self-move assignment (`x = std::move(x)`) can happen in generic code, such as algorithms swapping an element with itself; the standard requires library types to leave the object valid in that case, so implementations should not destroy the resource before taking it.

## Question 022

### Question
What are regular types and value semantics?

### Answer
A regular type behaves like `int`: it can be default-constructed, copied, assigned, and compared for equality, and a copy is equal to and independent of the original — modifying one does not affect the other. C++20 formalizes this as the `std::regular` concept. Value semantics means objects are manipulated as values rather than through shared references: containers own their elements, function parameters receive copies or moves, and there is no hidden aliasing. Value-semantic designs are easier to reason about, naturally thread-safe when not shared, and avoid lifetime bugs, while move semantics makes them efficient. Reference semantics, through pointers and `shared_ptr`, is needed for identity, shared mutable state, and polymorphism, but it should be explicit. Sean Parent's talks popularized value semantics combined with type erasure as an alternative to inheritance hierarchies.

## Question 023

### Question
How is type erasure implemented in C++?

### Answer
Type erasure lets a single concrete type hold objects of many different types that satisfy an interface, without requiring them to share a base class — `std::function`, `std::any`, and `std::shared_ptr` deleters work this way. The classic implementation has three parts: an internal abstract `Concept` class declaring the operations as virtual functions; a class template `Model<T> : Concept` that stores a `T` and forwards calls to it; and the public wrapper holding `std::unique_ptr<Concept>`, with a templated constructor that creates `Model<T>` from any suitable `T`. Copying is supported through a virtual `clone()`. Users get value semantics and non-intrusive polymorphism — types need not inherit anything — at the cost of a heap allocation, often avoided with small buffer optimization, and virtual dispatch. Hand-rolled vtables of function pointers can reduce overhead further.

## Question 024

### Question
How do you choose between virtual functions, templates, `std::variant`, and type erasure for polymorphism?

### Answer
Virtual functions (inheritance) suit open sets of types known only at runtime, with stable interfaces, such as plugins and GUI widgets; costs are indirect calls, heap allocation for heterogeneous storage, and intrusive base classes. Templates and concepts provide static polymorphism with full inlining and no runtime overhead, but types must be known at compile time, heterogeneous containers are impossible, and code size and compile times grow. `std::variant` with `std::visit` handles closed sets of types: values are stored inline without allocation, the compiler checks that all alternatives are handled, and adding operations is easy, but adding types requires changing the variant everywhere. Type erasure combines value semantics with runtime polymorphism for non-intrusive, open sets. In practice, choose by whether the set of types is open or closed and whether the hot path needs inlining.

## Question 025

### Question
What is "deducing this" in C++23?

### Answer
C++23 allows member functions to declare an explicit object parameter: `template <typename Self> auto&& value(this Self&& self) { return std::forward<Self>(self).value_; }`. The type and value category of the object the function is called on are deduced, so one function template replaces four overloads for `&`, `const&`, `&&`, and `const&&`, eliminating duplication in accessors of types like `std::optional`. It also simplifies CRTP: a base class method with `this auto&& self` receives the derived type directly, without making the base a template. Lambdas can use it for recursion: `auto fact = [](this auto self, int n) -> int { return n <= 1 ? 1 : n * self(n - 1); };`. Inside such functions there is no implicit `this`; members are accessed through `self`. It is a significant simplification for library authors.

## Question 026

### Question
How has template metaprogramming evolved, and when is `constexpr` better?

### Answer
Classic template metaprogramming (TMP) uses templates as a compile-time functional language: recursive instantiation for loops, specialization for conditionals, and types like `std::integral_constant` to carry values. It is powerful — type lists, compile-time computation, and generating code from types — but slow to compile and hard to read. Since C++14 and especially C++20, `constexpr` functions handle value computation with ordinary syntax: loops, branches, local variables, `std::vector` and `std::string` within the evaluation, and even virtual calls. Thus computing tables, parsing format strings, or validating inputs at compile time should use `constexpr` or `consteval` code. Type-level manipulation — transforming type lists, selecting types — still needs templates, made easier by `if constexpr`, fold expressions, concepts, and libraries like Boost.Mp11. C++26's static reflection will further reduce the need for TMP tricks.

## Question 027

### Question
How do concepts interact with overload resolution, and what is subsumption?

### Answer
When multiple constrained overloads match, the compiler prefers the more constrained one, determined by subsumption: constraint A subsumes B if A logically implies B based on their normalized forms of conjunctions and disjunctions of atomic constraints. For example, given overloads for `std::forward_iterator` and `std::random_access_iterator`, a vector iterator selects the random access overload because that concept is defined in terms of the forward one. Subsumption only works when constraints are expressed through the same named concepts: two separately written but logically equivalent `requires` expressions are treated as unrelated, causing ambiguity. Therefore, build concept hierarchies by composing named concepts (`concept Derived = Base<T> && ...`). `requires` clauses can be placed after the template parameter list or the function declarator, and abbreviated templates (`void f(std::integral auto x)`) offer concise syntax.

## Question 028

### Question
What is the detection idiom, and how do concepts replace it?

### Answer
Before C++20, checking whether a type supports an operation — such as having a `serialize()` method — used SFINAE-based detection: `template <typename T, typename = void> struct has_serialize : std::false_type {};` plus a partial specialization using `std::void_t<decltype(std::declval<T>().serialize())>` that yields `std::true_type`. The library fundamentals TS generalized it as `std::experimental::is_detected`. These techniques work but are verbose and produce poor diagnostics. With C++20, a `requires` expression expresses the same check directly: `template <typename T> concept Serializable = requires(const T& t) { { t.serialize() } -> std::convertible_to<std::string>; };`, usable in `if constexpr (Serializable<T>)`, as template constraints, or in `static_assert`. Migrating to concepts simplifies code, improves error messages, and enables overload ordering through subsumption.

## Question 029

### Question
What is class template argument deduction (CTAD), and what are deduction guides?

### Answer
C++17 CTAD deduces class template arguments from constructor arguments: `std::pair p{1, 2.0};` becomes `std::pair<int, double>`, `std::vector v{1, 2, 3};` becomes `std::vector<int>`, and `std::lock_guard lock(mtx);` deduces the mutex type. The compiler uses implicitly generated guides derived from constructors, plus user-written deduction guides for cases that constructors cannot express, such as `template <typename It> Container(It, It) -> Container<typename std::iterator_traits<It>::value_type>;`. C++20 extended CTAD to aggregates and alias templates. Pitfalls: `std::vector v{someVector};` deduces a copy rather than a vector of vectors, and string literals deduce `const char*` rather than `std::string`. CTAD can be suppressed for particular constructor parameters with `std::type_identity_t`. Use it for readability where the deduced type is obvious.

## Question 030

### Question
What are tag dispatch and policy-based design?

### Answer
Tag dispatch selects an implementation at compile time by overloading on empty tag types: `std::advance` calls internal overloads taking `std::random_access_iterator_tag` or `std::bidirectional_iterator_tag`, so random access iterators jump in O(1) while others step. Standard tags include iterator categories, `std::in_place_t`, and `std::nothrow_t`. Concepts and `if constexpr` now replace many tag dispatch uses. Policy-based design, popularized by Andrei Alexandrescu, composes a class from template parameters that each provide one aspect of behavior: `template <typename T, typename Allocator, typename ThreadingPolicy, typename CheckingPolicy> class SmartPtr;`. Standard examples are allocators, comparators, hashers, and `std::unique_ptr` deleters. Policies give zero-overhead customization with static dispatch, but they multiply template instantiations and make types and error messages verbose; use them where flexibility clearly pays off.

## Question 031

### Question
What are expression templates?

### Answer
Expression templates are a technique for eliminating temporaries in operator-heavy code, used by linear algebra libraries like Eigen and Blaze. Naively, `Vector r = a + b + c;` creates a temporary vector for `a + b`, then another for adding `c`, traversing memory several times. With expression templates, `operator+` returns a lightweight object representing the unevaluated expression, such as `Sum<Sum<Vector, Vector>, Vector>`, holding references to operands. The assignment to `r` then evaluates everything in a single fused loop: `r[i] = a[i] + b[i] + c[i]`, which is cache-friendly and vectorizable. Pitfalls: storing an expression with `auto x = a + b;` captures references to operands, which may dangle when temporaries are involved — Eigen explicitly warns about `auto` — and compile times and error messages get worse.

## Question 032

### Question
What is two-phase name lookup, and why are `typename` and `template` keywords sometimes required?

### Answer
Templates are compiled in two phases. At definition, the compiler checks non-dependent names — names that do not depend on template parameters — and binds them immediately. At instantiation, dependent names, which depend on `T`, are resolved with the actual types. Because the compiler cannot know what `T::value_type` is during the first phase, it assumes dependent names are values unless told otherwise: you must write `typename T::value_type x;` to indicate a type, and `obj.template get<int>()` to indicate a member template, so `<` is not parsed as less-than. Another consequence: inside a class template deriving from a dependent base, names from the base are not found by unqualified lookup; you must write `this->member` or `Base<T>::member`. MSVC historically did not implement two-phase lookup correctly, but its conformance mode (`/permissive-`) now does.

## Question 033

### Question
How do ODR violations occur across libraries, and why are they dangerous?

### Answer
The One Definition Rule requires that inline functions, templates, and classes defined in multiple translation units be identical. Violations easily occur in real systems: two libraries embed different versions of the same header-only library; translation units are compiled with different macro settings that change class layouts (such as `_ITERATOR_DEBUG_LEVEL` on MSVC or `_GLIBCXX_DEBUG`); or two unrelated classes in the global namespace share a name. The linker silently picks one definition of each inline function, so code compiled against one layout may call functions compiled for another, causing memory corruption that appears far from the cause. Defenses include namespaces for all code, consistent compile flags across the build, avoiding exporting templates across shared library boundaries, linker options like `-Wodr` with LTO in GCC, and AddressSanitizer's ODR violation detection.

## Question 034

### Question
What is ABI stability, and what changes break it?

### Answer
The application binary interface defines how compiled code interacts: object layout, calling conventions, name mangling, vtable layout, exception handling, and the layout of standard library types. ABI matters when binaries compiled separately are linked together, especially shared libraries distributed independently. ABI-breaking changes include adding, removing, or reordering data members; changing base classes; adding or reordering virtual functions; changing function signatures or inline function bodies; and changing template default arguments. Compiler and standard library versions also matter: GCC 5 changed `std::string` layout to remove copy-on-write, requiring a dual ABI, and MSVC kept its ABI stable since 2015. The C++ committee's reluctance to break ABI blocks some improvements, such as faster `std::unordered_map` or `std::regex`. Library authors preserve ABI with pimpl, C interfaces, and inline namespaces for versioning.

## Question 035

### Question
What are C++20 modules, and what problems do they solve?

### Answer
Modules replace textual header inclusion with compiled interfaces. A module interface unit declares `export module geometry;` and marks exported entities with `export`; consumers write `import geometry;`. The compiler builds a binary module interface once and reuses it, rather than reparsing headers in every translation unit, which can greatly improve build times. Modules also provide isolation: macros do not leak in or out, the include order no longer matters, and non-exported names remain truly private. C++23 added `import std;` for the entire standard library. Adoption has been slow: build systems must understand dependencies between module units, requiring CMake 3.28 or later with Ninja, compiler support has matured unevenly across MSVC, Clang, and GCC, and mixing modules with legacy headers needs care. Header units help migrate gradually.

## Question 036

### Question
How do you reduce build times in large C++ projects?

### Answer
Measure first with tools like Clang's `-ftime-trace` with ClangBuildAnalyzer, or MSVC's Build Insights, to find expensive headers and templates. Techniques: reduce header dependencies with forward declarations, pimpl, and include-what-you-use; avoid heavy headers in widely included files; use precompiled headers for stable, expensive headers like the standard library and Windows SDK; unity (jumbo) builds that combine several `.cpp` files to reduce redundant parsing, supported by CMake's `UNITY_BUILD`; caching with `ccache` or `sccache`; distributed builds with distcc, Incredibuild, or remote execution in Bazel; Ninja instead of Make; faster linkers such as `lld` or `mold`; explicit template instantiation with `extern template`; and splitting large targets so incremental builds recompile less. Modules offer further improvements where tooling supports them.

## Question 037

### Question
What are link-time optimization and profile-guided optimization?

### Answer
Normally, each translation unit is optimized separately, so the compiler cannot inline a function defined in another `.cpp` file. Link-time optimization (`-flto`, `/GL` with `/LTCG`) stores intermediate representation in object files and performs optimization across the whole program at link time, enabling cross-module inlining, dead code elimination, and devirtualization; ThinLTO in Clang makes this scalable and parallel. Typical gains are 5–15% and smaller binaries, at the cost of longer link times. Profile-guided optimization builds an instrumented binary, runs it on representative workloads to collect execution profiles, then recompiles using that data to optimize branch layout, inlining decisions, function ordering, and hot/cold code splitting. PGO often yields 10–30% improvements in branchy code such as compilers, browsers, and databases. Sampling-based variants like AutoFDO and BOLT use production profiles.

## Question 038

### Question
What does the "zero-cost" exception model mean, and when are exceptions disabled?

### Answer
Modern C++ implementations use table-based exception handling: when no exception is thrown, the normal path executes with essentially no runtime overhead, because unwinding information is stored in separate tables consulted only when throwing. That is why it is called zero-cost. Throwing, however, is expensive — often microseconds — because it involves allocating the exception, searching tables, and unwinding stack frames, so exceptions should be reserved for rare errors. There are also indirect costs: larger binaries due to unwind tables and landing pads, and some optimization constraints. Many game engines, embedded systems, and companies like Google historically disable exceptions (`-fno-exceptions`), citing binary size, unpredictable latency, and the difficulty of exception-safe legacy code. Such codebases use error codes, `std::expected`, or abort on fatal errors, and must avoid throwing library APIs.

## Question 039

### Question
How should error handling be designed in a large C++ codebase?

### Answer
Consistency matters more than any particular mechanism. Decide per layer: exceptions for truly exceptional failures where propagation through many layers is natural; `std::expected` or result types for expected failures that callers should handle locally, such as parsing or validation; `std::optional` for simple absence; and assertions or contracts for programming errors and violated invariants, which should terminate rather than be handled. Never let exceptions cross module boundaries that do not support them — C APIs, callbacks from C libraries, threads, or shared libraries built with different settings — and translate at the boundary. Errors should carry context, such as which file, which operation, and the underlying OS error. Mark result-returning functions `[[nodiscard]]`. Document error behavior in APIs, and make sure logging happens once, at the level where the error is handled.

## Question 040

### Question
What are strong types, and how do they prevent bugs?

### Answer
Strong types wrap primitive values in distinct types so the compiler can catch mix-ups: `struct UserId { int value; };` and `struct OrderId { int value; };` cannot be confused, and `void transfer(AccountId from, AccountId to, Money amount)` is harder to call incorrectly than with three integers. Named parameter mistakes, like swapping width and height, become compile errors. Wrappers are zero-cost after optimization. Libraries like `NamedType` or Boost's `strong_typedef` reduce boilerplate by generating operators selectively. Units-of-measure libraries — `mp-units` and Boost.Units — extend this to physical quantities: multiplying meters by seconds yields a different type than meters per second, and adding meters to seconds fails to compile, preventing errors like the Mars Climate Orbiter unit confusion. The trade-off is extra boilerplate and conversions at boundaries.

## Question 041

### Question
How do compilers exploit undefined behavior in optimizations?

### Answer
Since a valid program never executes UB, compilers may assume it does not happen and optimize accordingly. Examples: after `int x = *p;`, a later `if (p == nullptr)` check can be removed because `p` was already dereferenced; `for (int i = 0; i <= n; ++i)` can be assumed to terminate since signed overflow cannot happen, enabling vectorization; `x + 1 > x` becomes `true` for signed `int`; side-effect-free infinite loops may be removed; and reads of uninitialized variables can yield inconsistent values in different places. Strict aliasing lets the compiler cache values across stores through pointers of unrelated types. These optimizations make code faster, but they turn bugs into hard-to-explain behavior that appears only in optimized builds. Sanitizers, warnings, and flags like `-fwrapv` or `-fno-strict-aliasing` help diagnose or mitigate.

## Question 042

### Question
How should Unicode text be handled in C++?

### Answer
C++ has weak Unicode support. The recommended approach is "UTF-8 everywhere": store and process text as UTF-8 in `std::string`, converting at boundaries — for example to UTF-16 `std::wstring` for Windows APIs, where `wchar_t` is 16 bits, unlike Linux where it is 32 bits. C++20's `char8_t` and `std::u8string` distinguish UTF-8 explicitly, but they interoperate poorly with existing `char`-based APIs, so many projects avoid them. `std::codecvt` conversion facets are deprecated. Remember that `size()` counts bytes, not characters; slicing or indexing can split multi-byte sequences; and user-perceived characters (grapheme clusters) may span multiple code points. Case conversion, normalization, collation, and segmentation require libraries such as ICU, utfcpp, or Boost.Locale. On MSVC, compile with `/utf-8` so source and execution character sets are UTF-8.

## Question 043

### Question
What problems can locales cause?

### Answer
Many standard functions depend on the global C locale or the stream's locale: `std::stod`, `printf("%f")`, `std::isdigit`, `std::toupper`, and stream formatting. If a library or application calls `setlocale` or `std::locale::global` with a user locale such as `de_DE`, the decimal separator becomes a comma, so `"3.14"` parses as 3 and output like `3,14` breaks file formats, JSON, and network protocols. Locale-dependent functions can also be slow and are problematic in multi-threaded programs when the global locale changes. Passing negative `char` values to `<cctype>` functions such as `isalpha` is undefined behavior, a common bug with UTF-8 text. For machine-readable formats, use locale-independent functions: `std::from_chars` and `std::to_chars`, `std::format` without the `L` specifier, and imbue streams with `std::locale::classic()`.

## Question 044

### Question
What affects floating-point reproducibility and performance?

### Answer
IEEE 754 results depend on operation order, since floating-point addition is not associative, and on hardware details. Sources of non-determinism across builds and platforms include fused multiply-add contraction (`a * b + c` computed with a single rounding), which compilers apply depending on flags (`-ffp-contract`); x87 extended precision on old 32-bit x86; different implementations of `sin`, `exp`, and `pow` in math libraries; vectorized and parallel reductions that change summation order; and `-ffast-math` (`/fp:fast`), which allows reassociation, assumes no NaN or infinity, and may flush denormals to zero — faster, but it can break NaN checks and change results. For deterministic simulations or lockstep networking, fix compiler flags, avoid fast-math, control evaluation order, and possibly use fixed-point arithmetic. Denormal numbers can also cause severe slowdowns.

## Question 045

### Question
How do you keep numerical computations stable?

### Answer
Floating-point errors accumulate and can be amplified by unstable formulations. Summing many values naively loses precision when small values are added to a large total; Kahan or Neumaier compensated summation, or pairwise summation, reduces the error dramatically. Subtracting nearly equal numbers causes catastrophic cancellation: computing `1 - cos(x)` for small `x` loses all precision, whereas `2 * sin(x / 2) * sin(x / 2)` does not; similarly, use `std::log1p`, `std::expm1`, and `std::hypot` for well-known cases. Solving quadratic equations with the textbook formula loses accuracy when `b` is large; a rearranged formula avoids it. Prefer `double` over `float` for accumulation, normalize or scale values, compare with tolerances, and choose numerically stable algorithms, such as QR decomposition instead of normal equations in least squares. Testing against analytical solutions verifies accuracy.

## Question 046

### Question
How do open-addressing hash tables differ from `std::unordered_map`?

### Answer
`std::unordered_map` is required by the standard to provide stable references to elements and a bucket interface, which effectively forces separate chaining: each element is a separately allocated node in a linked list per bucket. This causes many allocations and pointer chasing with poor cache locality. Open-addressing tables store elements directly in a flat array and resolve collisions by probing other slots — linear or quadratic probing, or Robin Hood hashing. Modern designs such as Abseil's Swiss tables (`absl::flat_hash_map`), `boost::unordered_flat_map`, and `ankerl::unordered_dense` use metadata bytes scanned with SIMD to find candidate slots quickly, making them several times faster for lookups and insertions. Trade-offs: references are invalidated on rehash, deletion needs tombstones or backward shifting, and performance degrades with poor hash functions, so good hash mixing is essential.

## Question 047

### Question
What are `std::flat_map` and `std::flat_set`?

### Answer
C++23 introduced `std::flat_map` and `std::flat_set`, container adaptors that store sorted elements in contiguous sequence containers instead of a tree: `flat_map` keeps keys and values in two separate vectors by default. Lookups use binary search, with O(log n) comparisons, but thanks to contiguity and no per-node allocation, they are often much faster than `std::map` for small and medium sizes, and iteration is very cache-friendly. Insertions and deletions are O(n), because elements must shift, so they suit read-mostly data: configuration tables, symbol tables built once, and small maps. They also use less memory. Bulk construction from unsorted data followed by sorting, or the `sorted_unique` constructor tag for already sorted input, avoids quadratic insertion costs. Boost.Container offered `flat_map` long before standardization.

## Question 048

### Question
What is `std::mdspan`?

### Answer
`std::mdspan` (C++23) is a non-owning, multidimensional view over contiguous data, generalizing `std::span` to matrices and tensors. It is parameterized by element type, extents, which may be static or dynamic per dimension, a layout policy, and an accessor policy: `std::mdspan<float, std::dextents<size_t, 2>> m(data.data(), rows, cols); m[i, j] = 1.0f;` uses the C++23 multidimensional subscript operator. Layouts include `layout_right` (row-major, C-style), `layout_left` (column-major, Fortran-style), and `layout_stride` for arbitrary strides, such as submatrices or transposed views without copying. Custom accessors can add atomic access or represent compressed or GPU memory. It provides a common vocabulary type for numerical libraries, image processing, and scientific computing, and C++26's `std::submdspan` and linear algebra library build on it.

## Question 049

### Question
How do views avoid dangling, and what are borrowed ranges?

### Answer
Range algorithms returning iterators into a temporary range would produce dangling iterators: `auto it = std::ranges::find(getVector(), 42);` refers into a vector destroyed at the end of the statement. To prevent this, range algorithms return `std::ranges::dangling` instead of an iterator when given an rvalue range that is not a borrowed range, so using the result fails to compile. A borrowed range is one whose iterators remain valid independently of the range object's lifetime: lvalue references to containers, `std::string_view`, `std::span`, and views that merely refer to other data, which opt in through `std::ranges::enable_borrowed_range`. Views also capture lvalue ranges by reference and rvalue ranges by moving them into `owning_view`, so pipelines on temporaries own their data. However, views holding references can still dangle if stored beyond the underlying container's lifetime.

## Question 050

### Question
How do you write a custom iterator in modern C++?

### Answer
A custom iterator needs member types such as `value_type`, `difference_type`, and `iterator_concept` or `iterator_category`, and operations appropriate to its category: dereference, pre- and post-increment, and equality for forward iterators; decrement for bidirectional; and arithmetic, comparisons, and subscripting for random access. C++20 iterator concepts, like `std::forward_iterator`, can verify correctness with `static_assert(std::forward_iterator<MyIter>);`, catching missing operations early. C++20 also allows sentinels: `end()` may return a different type, such as a sentinel recognizing a null terminator, avoiding computing the end position. To make a container work with range-based `for` and the ranges library, provide `begin()` and `end()`, and ideally const versions. Iterators should be cheap to copy, and `std::iterator` base class inheritance is deprecated; use generators or `views` when a hand-written iterator is overkill.

## Question 051

### Question
What must you consider when writing your own container?

### Answer
A production-quality container must manage raw storage separately from object lifetimes: allocate uninitialized memory, construct elements with placement new or `std::allocator_traits<A>::construct`, and destroy exactly the constructed ones. It should provide exception safety guarantees — typically strong for single-element insertions and basic for bulk operations — which requires careful ordering and rollback when element constructors throw. Use `std::move_if_noexcept` when relocating elements, so throwing moves fall back to copies. Being allocator-aware means storing the allocator, using `allocator_traits`, and respecting propagation traits on copy, move, and swap. Provide the standard interface — iterators, `begin`/`end`, `size`, `empty`, `value_type`, and so on — so it works with algorithms and ranges, and document iterator invalidation rules. Handle self-assignment and aliasing, such as `v.push_back(v[0])`, where the argument refers into the container being reallocated.

## Question 052

### Question
What are the performance and edge cases of `std::optional` and `std::variant`?

### Answer
`std::optional<T>` stores `T` inline plus a flag, so its size is usually `sizeof(T)` plus padding; `optional<double>` occupies 16 bytes. Arrays of optionals can waste memory, and sentinel values or separate bitmasks are sometimes better in hot data. `std::variant` occupies the size of its largest alternative plus a discriminator, and `std::visit` is typically implemented with a jump table that compilers optimize well, though some implementations historically generated slow code. An edge case: if an exception is thrown while a variant is switching alternatives — the old value is destroyed and constructing the new one throws — the variant can become `valueless_by_exception()`, and visiting it throws `std::bad_variant_access`. Implementations avoid this when alternatives are nothrow-constructible. Both types support `constexpr` use and are trivially copyable when their contents are.

## Question 053

### Question
Is `std::shared_ptr` thread-safe?

### Answer
Partially. The reference count updates are atomic, so different threads may safely copy, assign, and destroy different `shared_ptr` instances that share the same object. However, the same `shared_ptr` instance may not be modified by one thread while another reads or modifies it: assigning a new value to a global `shared_ptr` while another thread copies it is a data race. Also, the pointed-to object is not protected at all; concurrent access to it needs its own synchronization. For shared, atomically replaceable pointers, such as configuration snapshots updated by one thread and read by many, C++20 provides `std::atomic<std::shared_ptr<T>>`, replacing the deprecated `std::atomic_load` free functions. Implementations of the atomic variant may use internal locks, so measure in hot paths; alternatives include RCU-like schemes and hazard pointers.

## Question 054

### Question
How do you implement the observer pattern safely with respect to lifetimes?

### Answer
The classic observer pattern stores raw pointers to observers, which dangle when an observer is destroyed without unsubscribing, causing crashes when notifications fire. Safer approaches: subscriptions return an RAII connection object that unsubscribes in its destructor, as Boost.Signals2 and many event libraries do; observers are held as `std::weak_ptr`, and the subject locks each pointer before notifying, skipping and removing expired ones; or callbacks capture a `weak_ptr` to their owner and check it. Further pitfalls: observers unsubscribing or subscribing during notification invalidates iteration, which is handled by iterating over a copy or deferring changes; notification while holding the subject's lock can deadlock if observers call back into the subject; and multi-threaded notification requires clear rules about which thread runs callbacks. Message queues or event buses avoid many of these issues.

## Question 055

### Question
How are classic design patterns expressed in modern C++?

### Answer
Many Gang of Four patterns become simpler with modern features. Strategy often becomes a `std::function` member, a template parameter, or a lambda passed to an algorithm, instead of a class hierarchy. Command becomes a callable object or `std::move_only_function`. Visitor, traditionally implemented with double dispatch through `accept` methods, can become `std::variant` plus `std::visit` with overloaded lambdas for closed hierarchies. Factory functions return `std::unique_ptr<Base>`, and registries map strings to factory lambdas. Observer uses RAII connections or signal libraries. RAII itself replaces many uses of Template Method for setup and teardown, and the Prototype pattern maps to virtual `clone()`. Singleton is generally discouraged in favor of explicit dependency passing. Templates and concepts enable static versions of patterns without virtual overhead, as in CRTP mixins.

## Question 056

### Question
How do you make C++ code testable, and how is mocking done?

### Answer
Testability comes from controlling dependencies. Code that directly creates database connections, reads the clock, or calls global singletons cannot be tested in isolation. Inject dependencies instead: pass interfaces (abstract base classes) into constructors, or make classes templates over their dependencies, then substitute fakes in tests. GoogleMock generates mock classes from interfaces with `MOCK_METHOD`, supports expectations (`EXPECT_CALL(db, query(_)).WillOnce(Return(rows))`), argument matchers, call counts, and sequences. Template-based injection avoids virtual call overhead in production but complicates code. Link-time substitution, which links test versions of functions, is common in embedded and legacy code. Prefer simple hand-written fakes for stateful dependencies and real implementations where practical, since over-mocking ties tests to implementation details and makes refactoring painful.

## Question 057

### Question
What is fuzzing, and how is it applied to C++ code?

### Answer
Fuzzing automatically generates large numbers of inputs to find crashes and undefined behavior. Coverage-guided fuzzers like libFuzzer (built into Clang), AFL++, and honggfuzz instrument the program, track which code paths each input covers, and mutate inputs that reach new paths, efficiently exploring deep logic. You write a fuzz target — `extern "C" int LLVMFuzzerTestOneInput(const uint8_t* data, size_t size)` — that feeds data into a parser or decoder, and compile with `-fsanitize=fuzzer,address,undefined` so memory errors are detected immediately. Fuzzing is extremely effective for code processing untrusted input: file formats, network protocols, compression, image decoders, and serialization. Google's OSS-Fuzz has found tens of thousands of bugs in open-source projects. Seed corpora of valid inputs and dictionaries of keywords help fuzzers reach interesting code faster, and crashes become regression tests.

## Question 058

### Question
How do you test multithreaded C++ code?

### Answer
Concurrency bugs depend on timing, so ordinary tests rarely catch them. Effective strategies: run tests under ThreadSanitizer, which detects data races and lock-order inversions even when they do not manifest as failures; write stress tests running operations from many threads for many iterations, on machines with many cores, and with randomized delays or `std::this_thread::yield` injected to perturb scheduling; use deterministic designs where possible, such as message passing and single-threaded event loops, which reduce what must be tested; isolate synchronization in small, well-tested components like queues and pools; and use model checkers like CDSChecker or Relacy for lock-free algorithms. Clang thread safety annotations catch locking discipline violations at compile time. Avoid `sleep` in tests to wait for results; use futures, latches, or condition variables with timeouts.

## Question 059

### Question
What tools exist for logging and diagnostics in modern C++?

### Answer
Popular logging libraries include spdlog, which is fast, header-only or compiled, uses `fmt` formatting, and supports asynchronous logging, multiple sinks, and rotation; glog; Boost.Log; and Quill for very low latency. Good practices: structured fields, log levels configurable at runtime, timestamps and thread IDs, avoiding expensive formatting when a level is disabled, and asynchronous logging in latency-sensitive code. `std::source_location` (C++20) captures file, line, and function at the call site without macros, useful for logging and assertion helpers. `std::stacktrace` (C++23) captures and prints call stacks, valuable in crash handlers and error reports, although support varies by platform. For production crashes, use crash reporters such as Crashpad or Breakpad, which create minidumps that can be symbolized later with debug symbols kept for each release.

## Question 060

### Question
How do you serialize data in C++?

### Answer
C++ has no built-in reflection, so serialization relies on libraries or code generation. Schema-based formats generate code from definition files: Protocol Buffers for compact binary messages with schema evolution, FlatBuffers and Cap'n Proto for zero-copy access to serialized data without parsing, which is popular in games and low-latency systems. For JSON, nlohmann/json offers convenience, while simdjson and RapidJSON offer speed. Cereal and Boost.Serialization serialize C++ types via user-written functions. When writing binary formats manually, never `memcpy` whole structs to disk or network: padding, alignment, endianness, and type sizes differ across compilers and platforms, and pointers are meaningless outside the process. Serialize fields explicitly with fixed-width types and defined byte order, and include version numbers so formats can evolve. C++26 reflection will enable automatic serialization.

## Question 061

### Question
How does asynchronous networking work with Asio?

### Answer
Asio, available as standalone Asio or Boost.Asio, is the de facto C++ networking library. Its core is the `io_context`, an event loop that dispatches completions of asynchronous operations such as `async_read`, `async_write`, `async_accept`, and timers. Completion handlers can be callbacks, futures, or C++20 coroutines (`co_await socket.async_read_some(buffer, asio::use_awaitable)`), the latter giving sequential-looking code. Multiple threads can run the same `io_context` for scalability, and strands serialize handlers for a given connection without explicit locks. Key pitfalls are lifetimes: buffers and connection objects must stay alive until operations complete, commonly ensured by capturing `shared_from_this()` in handlers, and cancellation and timeouts must be handled explicitly. Asio uses epoll, kqueue, or IOCP under the hood, and recent versions support io_uring.

## Question 062

### Question
How do processes communicate in C++?

### Answer
Common inter-process communication mechanisms include pipes and FIFOs for byte streams between related processes, Unix domain sockets or named pipes on Windows for local client-server communication, TCP sockets for network-transparent communication, message queues, and shared memory for the highest throughput. Shared memory (`shm_open` plus `mmap` on POSIX, `CreateFileMapping` on Windows, or Boost.Interprocess portably) lets processes access the same memory region; synchronization requires process-shared mutexes, semaphores, or lock-free structures with atomics. Data placed in shared memory must not contain pointers, since mappings may have different addresses in each process; use offsets instead, and use trivially copyable, standard-layout types. Higher-level options include gRPC, ZeroMQ, and D-Bus. Choose based on latency requirements, data volume, portability, and fault isolation needs.

## Question 063

### Question
What are memory-mapped files, and when are they useful?

### Answer
Memory mapping (`mmap` on POSIX, `CreateFileMapping`/`MapViewOfFile` on Windows, or portable wrappers like Boost.Interprocess and mio) maps a file into the process's address space so its contents can be accessed like an array; the OS loads pages lazily on access and writes modified pages back. Benefits: no explicit read calls or buffer copies, efficient random access to large files, sharing pages between processes, and leveraging the OS page cache. Databases, search indexes, game asset loaders, and large scientific datasets use it. Pitfalls: I/O errors appear as signals (`SIGBUS`) or structured exceptions rather than error codes; files modified or truncated by other processes change memory under your feet; page faults cause unpredictable latency; 32-bit address spaces limit mapping sizes; and casting mapped bytes to structs requires care with alignment and object lifetime rules.

## Question 064

### Question
How do you design a plugin system in C++?

### Answer
Plugins are shared libraries loaded at runtime with `dlopen`/`dlsym` or `LoadLibrary`/`GetProcAddress`. The main challenge is ABI: C++ classes, exceptions, and standard library types crossing the boundary require the host and plugins to be built with the same compiler, standard library, and settings. Robust designs expose a C-compatible entry point (`extern "C" PluginApi* create_plugin();`) returning a table of function pointers or an abstract interface with only virtual functions and simple types, so vtable layout is the only dependency. Memory must be freed by the module that allocated it, so provide `destroy` functions. Version the interface and check compatibility at load time. Unloading is risky if any code, objects, or callbacks from the plugin remain in use. Alternatives for stronger isolation include separate processes with IPC, scripting languages like Lua, and WebAssembly runtimes.

## Question 065

### Question
How can C++ code be used from .NET?

### Answer
The main options are P/Invoke, C++/CLI, and COM. P/Invoke calls exported C functions from a native DLL using `[DllImport]` or `[LibraryImport]` (with source-generated marshalling in .NET 7+); the C++ side exposes an `extern "C"` API with simple types, opaque handles for objects, and explicit create and destroy functions. It is cross-platform and the most common approach. C++/CLI is a Microsoft language extension that mixes native and managed code in one assembly, convenient for wrapping complex C++ libraries with .NET classes, but it is Windows-only and adds build complexity. COM provides interface-based interop with reference counting, mostly in legacy Windows code. Key concerns: marshalling strings and arrays, ownership of memory across the boundary, pinning managed buffers, calling conventions, exceptions that must not cross the boundary, and threading rules for callbacks.

## Question 066

### Question
How do you expose C++ code to Python?

### Answer
pybind11 and its successor nanobind are the most popular tools: you write a module definition in C++ — `PYBIND11_MODULE(geom, m) { py::class_<Vec3>(m, "Vec3").def(py::init<double, double, double>()).def("length", &Vec3::length); }` — and they generate Python bindings with automatic conversions for standard types such as `std::vector`, `std::map`, and `std::optional`, plus NumPy array support for zero-copy numeric data. Alternatives include Cython, SWIG for multiple languages, and the plain C API. Key concerns: the Global Interpreter Lock must be released during long C++ computations (`py::gil_scoped_release`) to allow Python threads to run; ownership and lifetime of objects shared between languages need return value policies; exceptions are translated automatically; and building wheels for multiple platforms is handled by scikit-build-core and cibuildwheel. This is the standard route for accelerating Python libraries.

## Question 067

### Question
How do you manage GPU and graphics API resources in C++?

### Answer
Graphics APIs like OpenGL, Vulkan, DirectX, and Metal expose resources — buffers, textures, shaders, pipelines — through handles that must be created and destroyed explicitly, often through a context or device. Wrapping each handle type in a move-only RAII class (or `std::unique_ptr` with a custom deleter) prevents leaks and double frees, with copy disabled because copying a handle would not duplicate the GPU resource. Complications: destruction may require the context to be current on the calling thread (OpenGL) or the GPU to have finished using the resource (Vulkan, DirectX 12), so destruction is often deferred to a queue processed after frame fences signal; and object lifetimes must respect the device lifetime. Data uploaded to GPU buffers must be trivially copyable with explicitly controlled layout matching shader expectations, including alignment rules like std140 and std430.

## Question 068

### Question
What constraints apply to real-time code such as game loops or audio callbacks?

### Answer
Real-time code must complete within strict time budgets, such as 16.6 ms per frame at 60 FPS or a few milliseconds for an audio buffer, so worst-case latency matters more than average throughput. Avoid operations with unbounded or unpredictable cost on the hot path: heap allocation and deallocation (use preallocated buffers, pools, arenas, and frame allocators), locks that might block (use lock-free queues to communicate with other threads), system calls and file or network I/O, logging with formatting, exceptions, and unpredictable algorithms like sorting very large data each frame. Hidden allocations in `std::function`, `std::string` concatenation, or `vector` growth are common culprits. Profile frame times with tools like Tracy, track percentiles and spikes, set thread priorities and affinities, and amortize expensive work across frames or move it to background threads.

## Question 069

### Question
How do you analyze cache misses and other hardware performance counters?

### Answer
CPUs expose hardware performance counters for events such as cycles, instructions retired, cache misses at each level, branch mispredictions, and TLB misses. On Linux, `perf stat -e cache-misses,branch-misses ./app` summarizes them, and `perf record` with specific events attributes them to code lines. Intel VTune and AMD uProf provide guided analyses like top-down microarchitecture analysis, which classifies bottlenecks into front-end bound, back-end bound (memory or core), bad speculation, or retiring. Key metrics include instructions per cycle (IPC): low IPC often indicates memory stalls. Valgrind's Cachegrind simulates caches deterministically. Interpreting counters guides optimization: high cache misses suggest improving data layout, prefetching, or blocking; high branch mispredictions suggest sorting data or branchless code. Measuring before optimizing avoids wasted effort on code that is not the bottleneck.

## Question 070

### Question
What is branch prediction, and when does branchless code help?

### Answer
Modern CPUs speculatively execute instructions past conditional branches, predicting the outcome from history. Correct predictions cost almost nothing, but a misprediction flushes the pipeline, costing 15–20 cycles. Branches on random data — for example, filtering unsorted values above a threshold — mispredict about half the time, which is the reason behind the famous observation that processing a sorted array is much faster than an unsorted one. Branchless techniques replace conditional jumps with arithmetic or conditional moves: `sum += (x > t) * x;`, `std::min`/`std::max`, lookup tables, or SIMD masks. Compilers often generate conditional moves automatically, and you can check the assembly. Branchless code is not always faster: when branches are predictable, it does unnecessary work. `[[likely]]` and `[[unlikely]]` affect code layout but not the hardware predictor. Measure with branch-miss counters.

## Question 071

### Question
How can you control inlining and code layout?

### Answer
Compilers decide inlining based on heuristics: function size, call frequency, and optimization level. You can influence it with `inline` (mainly an ODR mechanism), compiler-specific attributes like `[[gnu::always_inline]]` or `__forceinline` to force inlining of tiny hot functions, and `[[gnu::noinline]]` or `__declspec(noinline)` to keep cold code such as error handling out of hot paths. `[[gnu::cold]]` and `[[gnu::hot]]` mark functions for placement in separate sections, improving instruction cache usage, and `[[likely]]`/`[[unlikely]]` guide basic block ordering. Over-inlining bloats code and can hurt instruction cache performance, especially in large binaries. Profile-guided optimization usually makes better decisions than manual annotations by using real execution counts. Keep error paths in separate non-inlined functions so the common path stays compact.

## Question 072

### Question
How do you inspect what the compiler generates?

### Answer
Compiler Explorer (godbolt.org) shows assembly for code snippets across compilers, versions, and flags, with color-coded mapping between source and assembly, and is invaluable for checking whether abstractions are truly zero-cost, loops are vectorized, or virtual calls are devirtualized. Locally, `-S` or `/FA` emits assembly, and `objdump -d` or `llvm-objdump` disassembles binaries. Optimization reports explain decisions: Clang's `-Rpass=inline` and `-Rpass-missed=loop-vectorize`, GCC's `-fopt-info-vec-missed`, and MSVC's `/Qvec-report:2` tell you which loops were vectorized and why others were not. Look for unexpected function calls, such as `memcpy` or allocation, bounds-check branches, and spills to the stack. Remember that microbenchmark-sized snippets may optimize differently than in context, so confirm conclusions with profiling of the real program.

## Question 073

### Question
What is devirtualization?

### Answer
Devirtualization is a compiler optimization that replaces a virtual call with a direct call — which can then be inlined — when the dynamic type can be determined at compile time. This happens when the object's exact type is visible (a local `Derived d; d.f();`), when the class or function is marked `final`, when the class has internal linkage and whole-program analysis proves there are no further overrides (with LTO and `-fwhole-program-vtables` or `-fstrict-vtable-pointers`), or speculatively: the compiler checks whether the vtable entry matches the most likely target and calls it directly, falling back to the indirect call otherwise, often informed by PGO data. Marking leaf classes `final` and keeping class hierarchies internal where possible helps. Devirtualization narrows the performance gap between dynamic and static polymorphism.

## Question 074

### Question
What lifetime pitfalls exist when APIs return views such as `string_view` and `span`?

### Answer
Views are non-owning, so a function returning `std::string_view` or `std::span` is safe only if the viewed data outlives every use of the result. Common bugs: returning a view of a local or temporary string (`std::string_view name() { return std::string("x"); }`); a member function returning a view into a member, called on a temporary object (`getUser().nameView()`); storing views in long-lived structures while the source container is modified or reallocated; and implicit conversion of a temporary `std::string` to `string_view` in assignments like `std::string_view sv = a + b;`. Mitigations: return owning types (`std::string`) unless performance requires views; document lifetime requirements; use `[[clang::lifetimebound]]` or MSVC's `[[msvc::lifetimebound]]` annotations on parameters and `this`, which let compilers warn about dangling results; and run AddressSanitizer with `detect_stack_use_after_return`.

## Question 075

### Question
Should getters return by value or by const reference?

### Answer
Returning `const T&` avoids copying large members and is efficient, but it exposes internal storage and creates lifetime coupling: the reference dangles if the object is destroyed or the member is reassigned while the caller holds it, and calling the getter on a temporary returns a dangling reference immediately. It also prevents changing the internal representation later, for example computing the value lazily. Returning by value is safer and more flexible; for small types — integers, enums, `std::string_view`, small structs — it is also as fast or faster. A common compromise: return cheap types by value, large stable members by const reference with documented lifetime, and consider ref-qualified overloads (`const T& get() const&; T get() &&;`) so calls on temporaries move out the value instead of dangling. Returning non-const references breaks encapsulation and should be rare.

## Question 076

### Question
What is the Non-Virtual Interface (NVI) idiom?

### Answer
In the NVI idiom, public member functions are non-virtual, and they call private or protected virtual functions that derived classes override: `class Shape { public: void draw() const { validate(); doDraw(); log(); } private: virtual void doDraw() const = 0; };`. This separates the public interface, which defines the contract for callers, from the customization points for implementers. The base class can enforce pre- and postconditions, add logging, locking, or instrumentation around every call, and evolve the interface without breaking derived classes. Derived classes can override private virtual functions — access control does not prevent overriding. Herb Sutter recommended it in his "Virtuality" guidelines, and the standard library uses it in `std::streambuf` (`sputc` calls virtual `overflow`). The cost is some extra boilerplate; for simple interfaces with no shared logic, plain public pure virtual functions are fine.

## Question 077

### Question
What is the visitor pattern, and how does `std::variant` change it?

### Answer
The classic visitor pattern solves double dispatch: selecting behavior based on the dynamic types of two objects, typically a node in a hierarchy and an operation. Each node class implements `accept(Visitor& v) { v.visit(*this); }`, and each visitor provides `visit` overloads for all node types, so new operations can be added without modifying the node classes. Drawbacks: adding a new node type requires changing every visitor, the boilerplate is heavy, and cyclic dependencies arise between visitor and node headers. With a closed set of types, `std::variant<Literal, BinaryOp, Call>` combined with `std::visit` and overloaded lambdas achieves the same with less code, value semantics, no heap allocation, and compile-time exhaustiveness checking. Recursive structures need indirection, such as `std::unique_ptr` or `std::vector` inside alternatives. Visiting two variants at once gives multiple dispatch directly.

## Question 078

### Question
Why are singletons problematic, and what are the alternatives?

### Answer
A singleton ensures one instance of a class with global access, typically via a function-local static. Problems: it is a global variable in disguise, creating hidden dependencies that make code hard to reason about; tests cannot substitute implementations or reset state between test cases; initialization and destruction order issues arise when singletons depend on each other, especially at shutdown; concurrent access requires synchronization; and it hard-codes the assumption that there will always be exactly one instance, which often turns out to be false, as with multiple configurations, tenants, or windows. Alternatives: create the object once at the application's composition root and pass it explicitly through constructors (dependency injection); use context objects passed down call chains; or, where global access is unavoidable, use a service locator that tests can configure. Logging is a commonly accepted exception.

## Question 079

### Question
What must you consider when writing cross-platform C++?

### Answer
Platform differences include type sizes (`long` is 32-bit on Windows and 64-bit on Linux), `wchar_t` width (16 versus 32 bits), path separators and encodings (Windows paths are UTF-16), line endings, case-sensitive file systems, and endianness on rare platforms. Compilers differ in extensions, warnings, standard library implementations, and default flags; for instance, MSVC needs `/permissive-` and `/Zc:__cplusplus` for conformance. Dynamic library symbol visibility differs (`__declspec(dllexport)` versus `__attribute__((visibility))`), as do threading and process APIs. Practices: use fixed-width integer types, `std::filesystem`, and portable libraries; isolate platform-specific code behind small interfaces in separate files rather than scattering `#ifdef`s; use CMake to manage toolchains; and run CI on all target platforms and compilers, including sanitizers, since many issues only appear on one platform.

## Question 080

### Question
How do you handle endianness when reading and writing binary data?

### Answer
Endianness is the byte order of multi-byte values in memory: x86 and most ARM configurations are little-endian, while network protocols traditionally use big-endian ("network byte order"). Reading binary data by casting buffers to structs assumes the file's endianness matches the host and also ignores padding and alignment, so it breaks on other platforms. Portable code reads bytes and assembles values explicitly: `uint32_t v = b[0] | (b[1] << 8) | (b[2] << 16) | (uint32_t(b[3]) << 24);` for little-endian data, which compilers optimize into a single load when possible. C++20 provides `std::endian::native` to detect host byte order at compile time, and C++23 adds `std::byteswap`. Network code often uses `htonl` and `ntohl`. Define byte order explicitly in every file format and protocol specification.

## Question 081

### Question
What does the `<bit>` header provide?

### Answer
C++20's `<bit>` offers portable, efficient bit manipulation that previously required compiler intrinsics. `std::popcount(x)` counts set bits; `std::countl_zero` and `std::countr_zero` count leading and trailing zero bits, useful for finding the highest or lowest set bit; `std::has_single_bit(x)` checks for powers of two; `std::bit_ceil` and `std::bit_floor` round to powers of two, common in allocators and hash tables; `std::bit_width` gives the number of bits needed to represent a value; `std::rotl` and `std::rotr` rotate bits, used in hashing and cryptography; `std::bit_cast` reinterprets object representations safely; and `std::endian` identifies byte order. These functions work only on unsigned integer types, avoiding implementation-defined behavior with signed values, are `constexpr`, and compile to single instructions like `popcnt`, `lzcnt`, and `tzcnt` where available.

## Question 082

### Question
What is `std::byte`, and how should raw memory buffers be represented?

### Answer
`std::byte` (C++17) represents raw memory as bytes, distinct from characters and numbers. Unlike `char` or `unsigned char`, it supports only bitwise operations, not arithmetic, and does not implicitly convert to integers, so code manipulating buffers cannot accidentally treat data as text or numbers. Use `std::to_integer<int>(b)` for explicit conversion. Like `char`, `std::byte` may alias any object, so viewing an object's representation via `std::byte*` is allowed, and `std::as_bytes(span)` and `std::as_writable_bytes(span)` convert spans of objects to spans of bytes. For APIs handling binary data — network packets, file contents, serialization, cryptography — `std::span<std::byte>` or `std::span<const std::byte>` clearly communicates "raw bytes", whereas `std::vector<std::byte>` owns buffers. Many existing APIs still use `unsigned char` or `uint8_t`, so conversions at boundaries are common.

## Question 083

### Question
How do you perform overflow-safe integer arithmetic?

### Answer
Signed overflow is undefined behavior, and unsigned overflow silently wraps, so arithmetic on untrusted or large values needs explicit checks. Approaches: check before the operation using limits (`if (a > INT_MAX - b) error();`), which is correct but verbose; use compiler builtins such as GCC and Clang's `__builtin_add_overflow(a, b, &result)` and `__builtin_mul_overflow`, which compile to efficient instructions checking the CPU overflow flag; on MSVC, use intrinsics like `_addcarry_u64` or SafeInt; C++26 adds saturating arithmetic functions (`std::add_sat`, `std::mul_sat`) clamping to the type's range, and C23's `ckd_add` family offers checked arithmetic. Libraries like Boost.SafeNumerics wrap integers in types that detect overflow automatically. Using wider intermediate types (`int64_t` for `int32_t` multiplication) also helps. Allocation size computations, such as `count * sizeof(T)`, are a classic security-relevant case.

## Question 084

### Question
How do you choose containers for performance in practice?

### Answer
Big-O complexity is only part of the story; constant factors and memory behavior often dominate. `std::vector` wins in most scenarios — even for insertions in the middle of moderate-sized sequences, as Bjarne Stroustrup's benchmarks famously showed against `std::list` — because contiguous memory is prefetched and cached efficiently, while linked lists incur a cache miss per node. For lookups, sorted vectors with binary search or `std::flat_map` often beat `std::map` for small to medium sizes and read-heavy workloads; open-addressing hash maps beat `std::unordered_map`. Node-based containers make sense when you need stable references or iterators, splicing, or very large elements that are expensive to move. Consider small-size optimizations, such as small vectors, when most collections are tiny. Always benchmark with realistic data sizes and access patterns before deciding.

## Question 085

### Question
Why did `std::string` abandon copy-on-write?

### Answer
Copy-on-write (COW) strings share a buffer between copies and copy it only when one copy is modified, making copies cheap. GCC's libstdc++ used COW before C++11. However, COW conflicts with C++11 requirements: non-const operations such as `operator[]` and `begin()` must not invalidate references obtained earlier, yet with COW they must "unshare" the buffer, invalidating references in other copies; and concurrent access requires atomic reference counting on every copy and potential unsharing, which is slow on multicore systems and error-prone. C++11 effectively prohibited COW for `std::string`, so libstdc++ switched to small string optimization, introducing a dual ABI (`_GLIBCXX_USE_CXX11_ABI`) that caused years of linking issues between old and new binaries. Today, cheap sharing is done explicitly with `std::string_view`, `std::shared_ptr<const std::string>`, or immutable string types.

## Question 086

### Question
When should you use object pools and arena allocators?

### Answer
General-purpose allocators are optimized for flexibility, not for any particular pattern, and frequent allocation of small objects causes overhead, fragmentation, and lock contention in multi-threaded programs. Object pools preallocate storage for many objects of the same type and recycle freed slots via a free list, giving O(1) allocation without system calls — common for particles, network connections, game entities, and messages. Arena (bump, monotonic) allocators allocate by incrementing a pointer within a large block and free everything at once when the arena is reset, ideal for data with a shared lifetime, such as per-frame data in games, per-request data in servers, or AST nodes in compilers. `std::pmr::monotonic_buffer_resource` and `unsynchronized_pool_resource` provide standard versions. Downsides: wasted memory if sizes vary, and objects in arenas must not outlive the arena.

## Question 087

### Question
What are lighter-weight alternatives to `std::function`?

### Answer
`std::function` is copyable, owning, and type-erased, which costs a possible heap allocation, an indirect call, and requires copyable callables. Alternatives depend on the need. Template parameters (`template <std::invocable<int> F> void forEach(F&& f)`) give zero overhead and inlining when the callable does not need to be stored. `std::move_only_function` (C++23) stores move-only callables, such as lambdas capturing `std::unique_ptr`, and supports `const` and `noexcept` qualifiers in its signature. `std::function_ref` (C++26), and library equivalents like `llvm::function_ref`, are non-owning references to callables — just two pointers, with no allocation — ideal for callback parameters invoked during the call but not stored. `std::copyable_function` (C++26) fixes const-correctness issues of `std::function`. Choose based on ownership and storage requirements.

## Question 088

### Question
How do you propagate exceptions across threads?

### Answer
An exception thrown in a thread cannot be caught by another thread directly; if it escapes the thread function, `std::terminate` is called. `std::exception_ptr` solves this: inside the worker, `catch (...) { eptr = std::current_exception(); }` captures the in-flight exception into a copyable, shareable pointer, and the receiving thread rethrows it with `std::rethrow_exception(eptr)`, preserving the original exception type. `std::promise::set_exception` and `std::future::get` use this mechanism, so exceptions from `std::async` tasks reappear when calling `get()`. Thread pools and task schedulers use it to deliver errors to whoever awaits the result. `std::make_exception_ptr(e)` creates one without throwing. Exceptions with `std::nested_exception` (`std::throw_with_nested`) attach context while preserving the cause. Ensure that someone observes captured exceptions, or failures will be silently lost.

## Question 089

### Question
What are the limitations of `std::future`, and what does `std::execution` propose?

### Answer
`std::future` supports only blocking retrieval via `get()` or `wait()`; there are no continuations like `then`, no composition primitives like `when_all` or `when_any`, no cancellation, and each future allocates a shared state with synchronization. This makes it unsuitable for scalable asynchronous programming, which is why libraries such as Folly futures, Boost.Asio, and `concurrencpp` provide richer models. C++26 adopts `std::execution` (senders and receivers, P2300): asynchronous work is described as composable senders using algorithms like `then`, `let_value`, `when_all`, and `bulk`, connected to receivers that handle values, errors, and cancellation (stopped signals), and executed on schedulers representing execution resources such as thread pools or GPUs. The model is lazy, allocation-free where possible, supports structured concurrency, and integrates with coroutines. NVIDIA's `stdexec` is the reference implementation.

## Question 090

### Question
How do you choose between threads, callbacks, and coroutines for concurrency?

### Answer
Threads are the simplest model for parallel CPU work and for a modest number of blocking operations, but each OS thread costs memory and scheduling overhead, so thousands of threads blocking on I/O scale poorly. Callback-based asynchronous I/O, such as classic Asio handlers, scales to many concurrent operations on few threads but fragments logic across functions, complicates error handling, and makes lifetimes hard to manage ("callback hell"). Coroutines keep the scalability of asynchronous I/O while writing code sequentially with `co_await`, with errors propagating through normal exceptions or return values; they require a task library and careful attention to lifetimes of references across suspension points. Typical modern servers combine coroutine-based I/O on a small pool of event-loop threads with a separate thread pool for CPU-heavy or blocking work.

## Question 091

### Question
How do you diagnose memory growth or leaks in a long-running C++ service?

### Answer
First distinguish true leaks from growth: unbounded caches or queues, fragmentation, and allocators not returning freed memory to the OS also increase resident memory. Monitor RSS alongside application metrics. In testing, LeakSanitizer (part of AddressSanitizer) reports unreachable allocations at exit, and Valgrind's Memcheck does so slowly. For production-like environments, heap profilers attribute live memory to allocation call stacks: heaptrack, jemalloc and tcmalloc built-in profiling (with sampling, cheap enough for production), Massif, and Windows tools like UMDH or Visual Studio's memory snapshots. Comparing snapshots over time reveals growing call sites. Fragmentation can be addressed by switching allocators (jemalloc, mimalloc, tcmalloc), pooling, or reducing allocation churn. Smart pointer cycles, missing virtual destructors, and forgotten callbacks are common leak causes.

## Question 092

### Question
How do you analyze crashes in C++ applications?

### Answer
Crashes in production must be reproducible after the fact. On Linux, enable core dumps (`ulimit -c unlimited`, or systemd-coredump) and analyze them with GDB using matching binaries and debug symbols; on Windows, collect minidumps via Windows Error Reporting, or create them with `MiniDumpWriteDump` and analyze them in Visual Studio or WinDbg. Crash reporting frameworks like Crashpad, Breakpad, or Sentry capture minidumps, upload them, and symbolize stack traces centrally. Essential practices: build release binaries with debug information stored separately (`.pdb`, split DWARF, or `objcopy --only-keep-debug`), archive symbols for every released build, and keep build IDs. The crash location is often only where corruption is detected, not where it happened, so reproduce under AddressSanitizer or with memory debugging tools to find the root cause.

## Question 093

### Question
What does a good CI pipeline for C++ include?

### Answer
A solid pipeline builds on all supported compilers and platforms — for example GCC, Clang, and MSVC on Linux, macOS, and Windows — in both debug and release configurations, with warnings treated as errors. It runs unit and integration tests through CTest, plus separate jobs with AddressSanitizer and UndefinedBehaviorSanitizer, ThreadSanitizer for concurrent code, and possibly MemorySanitizer. Static analysis (clang-tidy, cppcheck) and formatting checks (clang-format) keep quality consistent. Fuzzing runs continuously for parsers. Code coverage (gcov/llvm-cov) identifies untested code. Caching with ccache or sccache and dependency caching for vcpkg or Conan keeps builds fast. Additional checks include ABI compatibility checks for libraries, benchmarks to detect performance regressions, and packaging and installation tests. Fast feedback on pull requests with heavier jobs nightly keeps the pipeline practical.

## Question 094

### Question
How do you modernize a legacy C++ codebase?

### Answer
Modernize incrementally, keeping the system working at each step. Start with safety nets: build with modern compilers and a current standard, enable warnings, add tests around the areas you will change (characterization tests if behavior is undocumented), and run sanitizers. Automated tools help: clang-tidy's `modernize-*` checks convert `NULL` to `nullptr`, add `override`, use `auto`, and replace loops with range-based `for`, applied in large reviewed batches. Then address design issues: replace manual memory management with RAII and smart pointers, raw arrays with `std::vector` and `std::span`, macros with `constexpr` and templates, and error codes with consistent strategies. Reduce header dependencies to speed builds. Prioritize hot spots by bug frequency and change rate rather than modernizing everything. Avoid big-bang rewrites, which are risky and costly.

## Question 095

### Question
How do templates contribute to code bloat and compile times, and how can you mitigate this?

### Answer
Each distinct instantiation of a template generates separate code: `std::vector<int>`, `std::vector<float>`, and `std::vector<Widget>` each produce their own member functions, and deeply nested templates multiply instantiations. This increases binary size, instruction cache pressure, and compile and link times; templates in headers are also reparsed in every translation unit. Mitigations: factor type-independent code into non-template base classes or functions (the "thin template" technique, used by Qt and many container implementations); use type erasure for code that does not need full static typing; use explicit instantiation (`extern template`) for common instantiations; prefer `if constexpr` and concepts over deep recursive metaprogramming; reduce variadic template recursion with fold expressions; and analyze bloat with tools like Bloaty or `-ftime-trace`. Linkers can merge identical functions (`/OPT:ICF`, `--icf=all`).

## Question 096

### Question
How should assertions and contracts be used in C++?

### Answer
Assertions document and check assumptions: preconditions on inputs, postconditions on results, and invariants of data structures. Use them for programming errors, not for expected runtime failures like invalid user input, which require proper error handling. Standard `assert` is disabled when `NDEBUG` is defined, so many projects define their own macros with configurable behavior, such as always-on checks for critical invariants, debug-only checks for expensive ones, and custom handlers that log context before aborting. Expressions must not have side effects. C++26 introduces contracts: `pre(x > 0)`, `post(r: r >= 0)`, and `contract_assert(cond)` with evaluation semantics configurable at build time (ignore, observe, enforce, quick-enforce). Contracts make expectations visible in function declarations, enabling tools and static analyzers to use them. Hardened standard library modes similarly check preconditions like bounds in production.

## Question 097

### Question
What does `const` mean for thread safety in the standard library?

### Answer
Since C++11, the standard library guarantees that concurrent calls to `const` member functions on the same object are safe, while any concurrent non-const call requires external synchronization. Herb Sutter summarized it as "`const` means thread-safe" — or more precisely, "bitwise const or internally synchronized". User types used with standard containers and algorithms are expected to follow the same convention. The practical consequence: if a `const` member function modifies `mutable` state — caches, lazy initialization, statistics — that state must be protected by a mutex or atomics, because callers may legitimately invoke the function from multiple threads without locking. For example, a lazily computed `mutable std::optional<Hash>` in a `const` getter needs `std::call_once`, a mutex, or an atomic. Violating this convention introduces data races that appear only under concurrency.

## Question 098

### Question
How do inline namespaces help with versioning?

### Answer
An inline namespace's members are treated as members of the enclosing namespace: with `namespace lib { inline namespace v2 { class Parser; } }`, users write `lib::Parser`, but the mangled name contains `v2`. This enables versioning: when a breaking ABI change is introduced, the library moves the code to `inline namespace v3`, so old binaries compiled against `v2` fail to link with the new library instead of silently using an incompatible layout, and both versions can even coexist. Users can still explicitly request an older version with `lib::v2::Parser` if the library keeps it. libc++ uses `std::__1`, and libstdc++ uses `std::__cxx11` for its new string ABI. Inline namespaces also allow specializing templates for the outer namespace and are used for user-defined literals, such as `std::literals::chrono_literals`.

## Question 099

### Question
What common mistakes do Middle-level C++ developers make?

### Answer
Typical mistakes include using weak memory orders without rigorous reasoning, or atomics where a mutex would be simpler and correct; holding locks while calling callbacks; detaching threads that outlive the data they use; and ignoring false sharing. With coroutines, many pass references or capture locals by reference across suspension points. Performance work often goes wrong through optimizing without profiling, benchmarking debug builds, choosing node-based containers by habit, or overusing `std::shared_ptr` and `std::function` in hot paths. Template-heavy designs can explode compile times and error messages, and ODR or ABI inconsistencies creep in through mismatched build flags across libraries. Other frequent issues are returning views that dangle, type punning via `reinterpret_cast`, relying on implicit locale settings, and serializing structs with `memcpy`. Sanitizers, profilers, and design reviews catch most of these.

## Question 100

### Question
What should a Middle C++ developer be comfortable with?

### Answer
A Middle C++ developer should understand the memory model and use mutexes, atomics with appropriate orderings, condition variables, C++20 synchronization primitives, and thread pools correctly, and know where coroutines and parallel algorithms fit. They should write cache-friendly, allocation-aware code using custom allocators, PMR, pools, and small buffer optimization, and verify performance with profilers, hardware counters, and compiler output. They should apply advanced generic programming — concepts, CTAD, type erasure, policy design, and deducing `this` — while controlling compile times and code bloat. They should understand object lifetime rules, aliasing, ABI and ODR issues, modules, and build optimization. Finally, they should design testable, observable components, integrate C++ with other languages and platforms, handle errors consistently, and modernize legacy code safely.
