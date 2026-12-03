# C# Middle Interview Questions

Question-answer interview preparation file for C# at Middle level.

## Question 001

### Question
How does the CLR execute a .NET application?

### Answer
When an application starts, the host (`dotnet` or an apphost executable) locates the runtime using the `runtimeconfig.json` file, loads CoreCLR, and resolves dependencies listed in `deps.json`. The runtime loads the entry assembly, reads its metadata, and calls `Main`. Methods are compiled from IL to native code by the JIT on first invocation — or loaded precompiled from ReadyToRun images — and the stub pointing to the method is patched so later calls go directly to native code. Types are loaded lazily, static constructors run before first use, and the garbage collector manages heap allocations. Exceptions are handled through runtime unwinding. Tiered compilation recompiles hot methods with optimizations later, so steady-state performance differs from startup behavior.

## Question 002

### Question
What is metadata in a .NET assembly?

### Answer
Metadata is a set of tables stored in every assembly describing its contents: type definitions, methods with signatures, fields, properties, events, generic parameters, attributes, and references to types and members in other assemblies, plus the assembly's identity and version. The CLR uses metadata to load types, lay out objects, verify IL, resolve calls, and perform JIT compilation. Reflection reads it at runtime, compilers and IDEs use it for IntelliSense and type checking without source code, and tools like ILSpy decompile assemblies from it. Metadata is why .NET components interoperate across languages and why assemblies are self-describing, unlike native DLLs that need separate header files. It also makes decompilation easy, which matters for protecting intellectual property.

## Question 003

### Question
What is JIT tiered compilation?

### Answer
Tiered compilation, enabled by default since .NET Core 3.0, compiles methods in stages. At first call, a method is compiled quickly at tier 0 with minimal optimizations, or loaded from ReadyToRun code, giving fast startup. The runtime counts calls, and methods called often (30 times by default) are recompiled at tier 1 with full optimizations in the background. Methods with loops can switch from tier 0 to optimized code while running, through On-Stack Replacement. Since .NET 8, Dynamic Profile-Guided Optimization is enabled by default: an instrumented tier collects runtime information, such as which types are actually used at virtual call sites, enabling guarded devirtualization and better inlining in the final code. As a result, benchmarks require warm-up iterations.

## Question 004

### Question
What is ReadyToRun?

### Answer
ReadyToRun (R2R) is a form of ahead-of-time compilation where assemblies contain both IL and precompiled native code for a target platform, enabled with `<PublishReadyToRun>true</PublishReadyToRun>` and a runtime identifier. At startup, the runtime uses the precompiled code instead of JIT compiling, which significantly reduces startup time and JIT CPU usage — valuable for large desktop applications, serverless functions, and containers that scale frequently. The framework libraries themselves ship as R2R. Unlike Native AOT, R2R keeps full runtime compatibility: the JIT remains available for generics not precompiled, for reflection-heavy code, and for tiered compilation, which later replaces hot R2R code with better-optimized JIT code. Downsides are larger files and platform-specific builds.

## Question 005

### Question
What is Native AOT and what are its trade-offs?

### Answer
Native AOT compiles an application entirely to native code at publish time, producing a self-contained executable without the JIT or IL. Benefits include very fast startup, lower memory usage, smaller deployments with trimming, no dependency on an installed runtime, and the ability to create native libraries callable from C or other languages. Trade-offs: no runtime code generation, so `Reflection.Emit` and dynamic assembly loading are unavailable; reflection works only for statically discoverable members; libraries must be trimming- and AOT-compatible, often requiring source generators for JSON serialization, DI, and configuration binding; builds are platform-specific and slower; and peak throughput may be slightly lower without Dynamic PGO. It suits CLIs, microservices, serverless functions, and containers.

## Question 006

### Question
How does garbage collection find live objects?

### Answer
The .NET GC uses tracing, specifically a mark-and-compact approach. During a collection, the runtime suspends managed threads at safe points, then marks every object reachable from GC roots by following references transitively through the object graph. Objects not marked are garbage. In the compact phase, surviving objects are moved together to eliminate fragmentation, and all references to them are updated, which is why pinned objects and interior pointers need special handling. For generational collections, the GC only marks objects in the collected generations, using a card table to track references from older generations into younger ones, so it need not scan the whole heap. Background GC performs gen 2 marking concurrently with application threads to reduce pauses.

## Question 007

### Question
What are GC roots?

### Answer
GC roots are starting points for determining reachability. They include local variables and parameters currently in use on thread stacks and in CPU registers, as tracked by JIT-generated GC information; static fields of loaded types; GC handles, created by `GCHandle.Alloc` for interop, pinning, or by the runtime for things like timers; objects in the finalization queue; and references held by the runtime itself. Anything reachable from a root stays alive. Memory leaks in managed code are therefore almost always unintended roots: static collections that grow forever, event subscriptions to static or long-lived publishers, timers that are never disposed, and caches without eviction. Memory profilers show the root path retaining an object, which is the key tool for diagnosing leaks.

## Question 008

### Question
What is generational GC?

### Answer
Generational garbage collection divides objects by age, based on the weak generational hypothesis: most objects die young, and old objects tend to live long. .NET uses three generations: gen 0 for newly allocated objects, gen 1 as a buffer, and gen 2 for long-lived objects, plus the Large Object Heap and Pinned Object Heap treated as part of gen 2. Collecting gen 0 is cheap because it is small and mostly garbage; surviving objects are promoted. Collecting a generation also collects all younger ones, so a gen 2 collection is a full, expensive collection. Performance tuning aims to let temporary objects die in gen 0 and avoid objects that live just long enough to be promoted before dying, which causes costly gen 2 work.

## Question 009

### Question
What is server GC versus workstation GC?

### Answer
Workstation GC uses a single heap and is designed for client applications, minimizing memory usage and, with concurrent background collection, reducing pauses that would freeze UIs. Server GC creates one heap and one dedicated GC thread per logical CPU, collecting in parallel, which provides much higher throughput for multi-core servers but uses significantly more memory. ASP.NET Core applications use server GC by default; console and desktop apps use workstation GC. It is configured with `<ServerGarbageCollector>` or `DOTNET_gcServer`. In containers with limited CPU or memory, server GC's heap count and memory appetite can be problematic; .NET 8 introduced DATAS (Dynamic Adaptation To Application Sizes), enabled by default in .NET 9, which adjusts the number of heaps dynamically.

## Question 010

### Question
What is LOH compaction?

### Answer
The Large Object Heap holds objects of 85,000 bytes or more. To avoid the cost of copying large objects, the GC does not compact the LOH by default; it reuses free gaps through a free list. Over time, allocating and freeing large objects of varying sizes can fragment it, so the process holds much more memory than live data requires, and allocations may fail despite free space. You can request a one-time compaction with `GCSettings.LargeObjectHeapCompactionMode = GCLargeObjectHeapCompactionMode.CompactOnce;` followed by a full collection, and the GC may compact automatically under memory pressure, including container limits. Better solutions avoid the problem: pool large buffers with `ArrayPool<T>`, stream data, and use `RecyclableMemoryStream` instead of large `MemoryStream` buffers.

## Question 011

### Question
What is pinning and why can it hurt GC?

### Answer
Pinning prevents the garbage collector from moving an object, which is necessary when native code or hardware holds a pointer to managed memory, such as during P/Invoke calls passing arrays, asynchronous I/O buffers, or `fixed` statements. Since the compacting GC normally relocates objects, a pinned object in gen 0 or gen 1 becomes an immovable obstacle: the GC cannot compact around it efficiently, leading to fragmentation and wasted memory, and can force premature promotion. Short-lived pins during brief calls are cheap, but long-lived pins of objects scattered in young generations hurt. Mitigations include pinning only for short durations, allocating long-lived pinned buffers on the Pinned Object Heap with `GC.AllocateArray<T>(length, pinned: true)`, and using pooled native memory.

## Question 012

### Question
What is unsafe code in C#?

### Answer
Unsafe code, enabled with `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>` and written in `unsafe` blocks or members, allows pointer types, pointer arithmetic, address-of operators, `sizeof` for arbitrary types, and `fixed` buffers. It bypasses the CLR's type safety and bounds checking, so bugs can corrupt memory, cause access violations, or create security vulnerabilities, just as in C. Legitimate uses include interop with native APIs requiring pointers, high-performance parsing and image processing, and implementing low-level libraries. Modern C# reduces the need for it: `Span<T>`, `ref` returns, `MemoryMarshal`, `Unsafe` class helpers, and `ref struct` types provide most of the performance benefits with safety. Unsafe code should be isolated, reviewed carefully, and covered by tests.

## Question 013

### Question
What is fixed statement?

### Answer
The `fixed` statement pins a managed object for the duration of a block and obtains a pointer to it: `fixed (byte* p = buffer) { NativeMethod(p, buffer.Length); }`. While inside the block, the garbage collector cannot move the array, so the pointer remains valid; after the block, the object is unpinned. It works with arrays, strings (yielding `char*`), fields of movable objects, and types exposing `GetPinnableReference`, which includes `Span<T>`. The pin is implemented cheaply by marking a local variable, so short `fixed` blocks have little overhead. Keeping pinned blocks short matters, because long pins fragment the heap. `fixed` also declares fixed-size buffers inside structs, used for interop with native structures containing inline arrays; C# 12 inline arrays offer a safer alternative.

## Question 014

### Question
What are pointers in C# used for?

### Answer
Pointers in unsafe code are used mainly for interop and performance-critical, low-level operations. Examples include calling native APIs that take buffers or structures by pointer, processing image pixel data or binary protocols without bounds checks, manipulating memory obtained from `NativeMemory.Alloc` or memory-mapped files, implementing custom allocators or lock-free structures, and using SIMD intrinsics with memory addresses. Function pointers (`delegate* unmanaged<int, int>`), added in C# 9, enable fast calls into native code and callbacks without delegate allocations. In most modern code, safer abstractions — `Span<T>`, `ref` locals, `MemoryMarshal`, `Vector<T>` — achieve similar performance. Using raw pointers requires attention to alignment, lifetime, pinning, and platform differences such as 32- versus 64-bit sizes.

## Question 015

### Question
What is stackalloc?

### Answer
`stackalloc` allocates a block of memory on the stack: `Span<byte> buffer = stackalloc byte[256];`. The memory is released automatically when the method returns, with no garbage collection involvement, making it extremely fast for small temporary buffers in parsing, formatting, and cryptography. With `Span<T>`, it can be used without `unsafe` code. Stack space is limited, typically 1 MB per thread, so large or user-controlled sizes risk a `StackOverflowException`, which cannot be caught and terminates the process. A common pattern uses a threshold: `Span<char> buf = length <= 256 ? stackalloc char[256] : ArrayPool<char>.Shared.Rent(length);`, returning the rented array afterwards. Avoid `stackalloc` inside loops, because memory accumulates until the method exits.

## Question 016

### Question
What is ref struct?

### Answer
A `ref struct` is a struct type that can only live on the stack, never on the managed heap. `Span<T>`, `ReadOnlySpan<T>`, and `Utf8JsonReader` are examples. Restrictions follow from this: ref structs cannot be boxed, stored in fields of classes or regular structs, captured by lambdas, used as array elements, or — until C# 13 — used as generic type arguments or implement interfaces. C# 13 allowed ref structs to implement interfaces and introduced the `allows ref struct` anti-constraint for generic parameters, and permitted ref struct locals in async and iterator methods as long as they do not cross `await` or `yield`. These guarantees let ref structs safely hold references to stack memory or interior pointers, enabling zero-allocation, high-performance APIs.

## Question 017

### Question
What are ref returns?

### Answer
Ref returns let a method return a reference to a storage location instead of a copy of its value: `public ref int GetItem(int index) => ref _items[index];`. Callers can then read or modify the original element directly — `ref int item = ref list.GetItem(3); item++;` — avoiding copies of large structs and enabling in-place updates, which is how `Span<T>` indexers and `CollectionsMarshal.GetValueRefOrAddDefault` work. `ref readonly` returns provide read-only references. The compiler enforces safety rules: you cannot return references to local variables or anything that will not outlive the method. Ref locals and returns are mostly used in performance-sensitive libraries, game engines, and data structures; in typical business code they add complexity without benefit.

## Question 018

### Question
What are readonly structs?

### Answer
A `readonly struct` declaration requires all fields to be read-only and all auto-properties to be get-only or init-only, guaranteeing that instances are immutable after construction. Beyond documenting intent, this lets the compiler optimize: when a readonly struct is accessed through an `in` parameter, a `readonly` field, or a `ref readonly` reference, the compiler knows methods cannot modify it and skips defensive copies. Immutability also eliminates bugs with mutable structs, such as modifying a copy returned from a property or collection without affecting the original. Many framework types like `DateTime`, `TimeSpan`, and `ReadOnlySpan<T>` are readonly structs. For structs that must be partially mutable, individual members can be marked `readonly` to gain the same benefit selectively.

## Question 019

### Question
What is defensive copy with readonly structs?

### Answer
When a non-readonly struct is accessed through a read-only location — an `in` parameter, a `readonly` field, or a `ref readonly` return — and you call a method or property on it, the compiler cannot know whether the member mutates the struct. To preserve the read-only guarantee, it silently creates a copy and calls the member on the copy. For large structs called in hot loops, these hidden copies cost performance, and with mutable structs they cause confusing behavior where changes appear to be lost. Declaring the struct `readonly`, or marking individual members `readonly`, tells the compiler no mutation occurs, eliminating the copies. This is why `in` parameters should only be used with readonly structs; with mutable ones, they can be slower than passing by value.

## Question 020

### Question
What is interface dispatch?

### Answer
Interface dispatch is how the runtime finds the correct implementation when calling a method through an interface reference. Because a class can implement many interfaces, and interface methods can map to different slots in different classes, the CLR cannot use a simple fixed vtable offset. CoreCLR uses virtual stub dispatch: call sites start with a lookup stub and adapt, caching the target for the observed type (monomorphic dispatch is fast) and falling back to hash-table lookups when many types appear (megamorphic sites). Interface calls are therefore slightly more expensive than virtual calls and much more than direct calls, and they typically prevent inlining. Dynamic PGO and guarded devirtualization in modern .NET often eliminate this cost for the most common type.

## Question 021

### Question
What is virtual dispatch?

### Answer
Virtual dispatch selects a method implementation at runtime based on the object's actual type. Each type has a method table containing pointers to its virtual method implementations; a call to a virtual method loads the object's method table pointer, reads the slot for that method, and makes an indirect call. Derived classes overriding a method replace the corresponding slot. The cost is small — a couple of memory loads and an indirect branch — but virtual calls usually cannot be inlined, which blocks further optimizations such as constant propagation and loop optimizations in the caller. Marking classes or methods `sealed` when inheritance is not intended allows the JIT to call methods directly, and analyzers suggest sealing internal classes for this reason.

## Question 022

### Question
What is devirtualization?

### Answer
Devirtualization is a JIT optimization that replaces a virtual or interface call with a direct call, which can then be inlined. It happens when the JIT can prove the exact type: the receiver is a `sealed` class or struct, the object was just created with `new` in the same method, or the method is `sealed`. Guarded devirtualization goes further using profile data from Dynamic PGO: if a call site almost always sees `List<int>`, the JIT emits a fast type check and a direct, inlined call for that type, with a fallback to normal dispatch otherwise. This narrows the performance gap between abstractions and concrete code. Developers help by sealing classes, avoiding unnecessary interfaces in hot paths, and using generics with struct type arguments.

## Question 023

### Question
What is generic constraint?

### Answer
Generic constraints restrict which types can be used as type arguments, using `where` clauses, and in return allow the generic code to use members guaranteed by the constraint. Common constraints include `where T : class` (reference type), `where T : struct` (non-nullable value type), `where T : BaseClass`, `where T : IComparable<T>` (interface), `where T : new()` (parameterless constructor), `where T : notnull`, `where T : unmanaged`, `where T : Enum`, `where T : Delegate`, and `where T : allows ref struct` (C# 13). Multiple constraints combine. Static abstract interface members (C# 11) enable constraints like `where T : INumber<T>`, allowing generic math over numeric types. Constraints are checked at compile time, producing clear errors instead of runtime failures, and constrained calls on value types avoid boxing.

## Question 024

### Question
What is unmanaged constraint?

### Answer
The `unmanaged` constraint, introduced in C# 7.3, restricts a type parameter to unmanaged types: primitive numeric types, `bool`, `char`, enums, pointers, and structs containing only unmanaged fields, recursively, with no references to managed objects. Such types have a fixed binary layout and can be safely manipulated as raw memory, so generic code can use pointers to `T`, `sizeof(T)`, `stackalloc T[n]`, and `MemoryMarshal.Cast` or `MemoryMarshal.AsBytes` to reinterpret spans as bytes. This is useful for binary serialization, interop buffers, hashing, memory-mapped data structures, and GPU or SIMD processing. The constraint also implies `struct`. `RuntimeHelpers.IsReferenceOrContainsReferences<T>()` performs a related runtime check in generic code without the constraint.

## Question 025

### Question
What is notnull constraint?

### Answer
The `notnull` constraint, introduced in C# 8 with nullable reference types, requires a type argument to be a non-nullable value type or a non-nullable reference type. Unlike `class` or `struct`, it accepts both kinds, and violations produce nullable warnings rather than errors, since nullability of reference types is a compile-time annotation. It is used, for example, by `Dictionary<TKey, TValue> where TKey : notnull`, because keys cannot be null. Generic APIs dealing with nullability also use `T?` with constraints: with `where T : class`, `T?` is a nullable reference; with `where T : struct`, it is `Nullable<T>`; and for unconstrained `T`, attributes like `[MaybeNull]` or `[return: NotNullIfNotNull]` express intent precisely.

## Question 026

### Question
What is new() constraint?

### Answer
The `new()` constraint requires a type argument to have a public parameterless constructor, allowing generic code to create instances with `new T()`. It is used in factories, generic repositories that create entities, object pools, and test builders. When combined with other constraints, `new()` must come last. Under the hood, `new T()` historically compiled to `Activator.CreateInstance<T>()`, which was slower than a direct constructor call, although modern runtimes optimize it well. The constraint cannot require constructors with parameters; for that, pass a factory delegate (`Func<T>` or `Func<TArg, T>`) or use static abstract interface members, such as a `static abstract T Create(string value)` defined in an interface and constrained with `where T : IFactory<T>`.

## Question 027

### Question
What is default interface method?

### Answer
Since C# 8, interfaces can provide default implementations for members: `interface ILogger { void Log(string message); void LogError(string message) => Log("ERROR: " + message); }`. The primary motivation is API evolution: library authors can add new members to published interfaces without breaking existing implementations, which previously required new interfaces like `IFoo2`. Default implementations are only accessible through the interface type, not through the implementing class's reference, which surprises developers. Implementations can override them. Interfaces can also contain static members, private helper methods, and, since C# 11, static abstract members for generic math. Default methods require runtime support, so they are unavailable on .NET Framework. Overusing them blurs the line between interfaces and abstract classes.

## Question 028

### Question
What is explicit interface implementation?

### Answer
Explicit interface implementation implements an interface member with its qualified name, `void IDisposable.Dispose() { ... }`, so the member is accessible only through a reference of the interface type, not through the class itself. Uses include resolving conflicts when two interfaces declare members with the same signature but different meanings; hiding members that are rarely relevant to the class's main API, like `ICollection<T>.IsReadOnly` on some collections; providing a strongly typed public method alongside a weakly typed interface method, as with non-generic `IEnumerable.GetEnumerator`; and requiring interface usage deliberately. Calling an explicitly implemented member on a struct requires casting to the interface, which boxes the struct; generic constraints avoid this boxing.

## Question 029

### Question
What is dependency inversion in C# architecture?

### Answer
The Dependency Inversion Principle states that high-level policy should not depend on low-level details; both should depend on abstractions, and abstractions should be owned by the high-level layer. In C# architecture, the application or domain layer defines interfaces such as `IOrderRepository` or `IPaymentGateway`, and infrastructure projects implement them with EF Core or a payment provider SDK, while the composition root registers implementations in the DI container. Project references then point inward: infrastructure references the application layer, not the reverse. This keeps business logic independent of frameworks and testable with fakes. Dependency inversion is not the same as dependency injection: injection is a technique for supplying dependencies, while inversion concerns the direction of source code dependencies.

## Question 030

### Question
What is hexagonal architecture?

### Answer
Hexagonal architecture, also called ports and adapters, places the application core — domain logic and use cases — at the center, isolated from external concerns. The core defines ports: interfaces for driving the application, such as use case services called by an API, and for driven dependencies, such as repositories, message publishers, and external services. Adapters implement or call these ports: ASP.NET Core controllers, gRPC services, and CLI commands drive the core, while EF Core repositories, HTTP clients, and message bus publishers implement outbound ports. The core can be tested with fake adapters and run without infrastructure. In .NET solutions, this usually maps to separate projects with references pointing inward. The cost is more abstractions and mapping code.

## Question 031

### Question
What is clean architecture?

### Answer
Clean Architecture, described by Robert C. Martin, organizes code in concentric layers with dependencies pointing inward: Domain (entities, value objects, domain logic) at the center, Application (use cases, interfaces for infrastructure, DTOs), then Infrastructure (EF Core, external services, file systems) and Presentation (ASP.NET Core APIs, UI) on the outside. Inner layers know nothing about outer ones. Popular .NET templates implement it with four projects. Benefits include testable business logic, framework independence, and clear boundaries. Criticisms include ceremony for simple CRUD applications, excessive mapping between layers, interfaces with single implementations, and code for one feature scattered across many projects. It works best for complex domains with long lifespans, while simpler services may prefer vertical slices.

## Question 032

### Question
What is vertical slice architecture?

### Answer
Vertical slice architecture organizes code by feature rather than by technical layer. Each slice contains everything for one use case — request and response types, validation, handler logic, data access, and the endpoint — often in a single folder or file, such as `Features/Orders/CreateOrder.cs`. Changes to a feature touch one place, slices can use different implementation styles depending on their complexity, and coupling between features is minimized. Shared domain logic is extracted only when duplication becomes problematic. It pairs well with minimal APIs, MediatR or simple handler classes, and direct use of `DbContext` without repositories. Risks include duplicated logic across slices and inconsistent patterns, so teams need conventions and refactoring discipline.

## Question 033

### Question
What is CQRS?

### Answer
Command Query Responsibility Segregation separates operations that change state (commands) from operations that read state (queries). In its simplest form within one application, commands go through a domain model with validation and business rules, while queries use optimized read paths, such as projections with `AsNoTracking`, Dapper, or database views, returning DTOs shaped for the UI. Advanced forms use separate read and write data stores, synchronized asynchronously through events, which introduces eventual consistency. Benefits include simpler, optimized queries, independent scaling of reads and writes, and clear intent in code. CQRS adds complexity, so it suits domains where read and write requirements differ significantly; for simple CRUD, it can be overkill.

## Question 034

### Question
What is mediator pattern?

### Answer
The mediator pattern decouples components by having them communicate through a central mediator instead of referencing each other directly. In .NET applications, it is commonly applied to request handling: a controller sends a `CreateOrderCommand` to a mediator, which locates the corresponding handler, so the controller does not depend on concrete services. MediatR was the most popular implementation; in 2025 it moved to a commercial license for newer versions, which led many teams to consider alternatives such as Wolverine, source-generated mediators, or simple hand-written handler interfaces resolved from DI. Pipeline behaviors provide cross-cutting concerns like validation, logging, transactions, and caching around all handlers. The pattern structures CQRS-style code but adds indirection.

## Question 035

### Question
What are the risks of overusing MediatR?

### Answer
Overusing MediatR or similar mediators introduces indirection that makes code harder to navigate: "Go to definition" on `_mediator.Send(command)` does not lead to the handler, so understanding the flow requires searching by request type. Using it for every internal call, including handlers sending other requests, creates hidden dependency chains and makes it unclear what a handler actually depends on. Pipeline behaviors applied globally can hide expensive or surprising logic. There is a small runtime overhead from reflection-based resolution, and debugging stack traces become deeper. Some teams use the mediator just to avoid injecting services, effectively creating a service locator. Use it at application boundaries for use cases, or replace it with explicit handler interfaces.

## Question 036

### Question
What is domain model?

### Answer
A domain model is an object model of the business domain that combines data and behavior, expressing business concepts, rules, and language in code. In a rich domain model, entities like `Order` encapsulate their invariants: methods such as `order.AddLine(product, quantity)` or `order.Submit()` validate rules — no submission without lines, no quantity changes after shipping — and state changes happen only through these methods, with private setters. Value objects represent concepts like `Money` or `Address`, and domain services handle logic spanning multiple entities. The model uses the ubiquitous language shared with domain experts. A rich domain model shines in complex business domains with many rules, while simple CRUD applications rarely need it.

## Question 037

### Question
What is anemic domain model?

### Answer
An anemic domain model has entities that are mere data containers with public getters and setters and no behavior, while all business logic lives in service classes that manipulate them. Martin Fowler described it as an anti-pattern for complex domains: invariants are not enforced by the objects themselves, so any code can put an entity into an invalid state, rules get duplicated across services, and the model fails to express business concepts. On the other hand, for CRUD-heavy applications, data-centric services, or simple domains, an anemic model with transaction scripts is perfectly reasonable and simpler. The decision depends on the complexity of business rules: when logic grows, moving behavior into entities improves cohesion.

## Question 038

### Question
What is aggregate in DDD?

### Answer
In Domain-Driven Design, an aggregate is a cluster of domain objects treated as a single unit for data changes, with one entity acting as the aggregate root. External code may only reference and modify the aggregate through the root, which enforces invariants across the whole cluster. For example, an `Order` aggregate contains `OrderLine` entities, and only `Order` methods can add or change lines, ensuring rules like maximum order value. Each transaction should modify only one aggregate, and aggregates reference each other by identity rather than object references. Aggregates should be small, because large ones cause concurrency conflicts and loading overhead. In EF Core, an aggregate typically maps to a root entity with owned or child entities.

## Question 039

### Question
What is value object?

### Answer
A value object is a domain object defined entirely by its attributes, without identity: two `Money(100, "EUR")` instances are interchangeable. Value objects should be immutable and validate their invariants at creation — a `Money` cannot have a negative amount if the domain forbids it, an `EmailAddress` must be well-formed. They encapsulate related behavior, such as adding money in the same currency, and replace primitive obsession, where raw strings and decimals carry domain meaning without type safety. In C#, records and `readonly record struct` make value objects concise with built-in value equality. EF Core maps them using owned types, complex types (EF Core 8+), or value converters for single-value objects such as strongly typed IDs.

## Question 040

### Question
What is domain event?

### Answer
A domain event represents something significant that happened in the domain, named in the past tense, such as `OrderPlaced` or `PaymentReceived`. Aggregates raise events when their state changes, typically by adding them to an internal list; after the aggregate is saved, the events are dispatched to handlers, which perform side effects like sending emails, updating other aggregates, or publishing integration events to a message broker. This decouples the core action from its consequences and makes business processes explicit. Dispatching can happen within the same transaction, or after commit via an outbox to guarantee reliability. Domain events, used within a bounded context, should be distinguished from integration events, which are public contracts between services.

## Question 041

### Question
What is repository pattern?

### Answer
The repository pattern provides a collection-like interface for accessing aggregates, such as `IOrderRepository` with `GetByIdAsync`, `Add`, and `Remove`, hiding persistence details from the domain and application layers. In DDD, repositories exist per aggregate root, not per table. Benefits include a clear boundary for testing with fakes, centralized query logic, and the ability to change persistence technology. Generic repositories with methods like `GetAll` and `Find(Expression)` add little value and often leak query concerns or encourage loading too much data. Repositories that return `IQueryable` blur the boundary they were meant to create. Well-designed repositories expose intention-revealing methods, such as `GetOpenOrdersForCustomerAsync`, rather than generic data access primitives.

## Question 042

### Question
When is repository over EF Core unnecessary?

### Answer
EF Core's `DbContext` already implements the unit of work pattern and `DbSet<T>` behaves like a repository, so wrapping them in another layer can be redundant. In CRUD-style applications, vertical slice architectures, or query-heavy code, using `DbContext` directly in handlers keeps code simpler and gives full access to EF features like projections, `Include`, `AsNoTracking`, and `ExecuteUpdateAsync`, which generic repositories often hide. Testing can use real databases in containers or SQLite instead of mocked repositories, which also catches query translation issues. Repositories remain useful for rich domain models where aggregates must be loaded consistently, when multiple data sources are involved, or when isolating the domain from EF Core is a deliberate architectural goal.

## Question 043

### Question
What is unit of work?

### Answer
The unit of work pattern tracks changes made to objects during a business transaction and commits them together, ensuring atomicity: either all changes are saved or none are. In EF Core, `DbContext` is a unit of work: the change tracker records added, modified, and deleted entities, and `SaveChangesAsync` writes them in a single database transaction. Explicit unit of work abstractions, such as an `IUnitOfWork` with `CommitAsync`, coordinate multiple repositories sharing the same context, and pipeline behaviors or middleware often call commit at the end of a request or command. Pitfalls include calling `SaveChanges` multiple times in one use case, breaking atomicity, and long-lived contexts accumulating changes across unrelated operations.

## Question 044

### Question
What is transaction boundary?

### Answer
A transaction boundary defines which operations must succeed or fail together. In a typical application, each command or use case runs in one transaction that covers the state changes needed to keep invariants consistent, often a single aggregate. EF Core wraps each `SaveChangesAsync` call in a transaction automatically; explicit transactions with `BeginTransactionAsync` or `TransactionScope` are needed when multiple save calls or raw SQL must be atomic. Boundaries should be as small as correctness allows: long transactions hold locks and reduce concurrency. External side effects such as HTTP calls or emails cannot participate in database transactions, so they are performed after commit or through an outbox. Choosing boundaries is a domain design decision.

## Question 045

### Question
What is optimistic concurrency?

### Answer
Optimistic concurrency assumes conflicts are rare and detects them at write time instead of locking data in advance. Each row has a version, such as a SQL Server `rowversion` column mapped with `[Timestamp]` or a property configured with `IsConcurrencyToken()`. When saving, EF Core includes the original version in the `WHERE` clause of the update; if another transaction changed the row, no rows are affected and EF throws `DbUpdateConcurrencyException`. The application then decides how to resolve the conflict: retry with fresh data, merge changes, or report the conflict to the user. This approach scales well for web applications because no locks are held between reading and writing, which may be minutes for a user editing a form.

## Question 046

### Question
What is pessimistic concurrency?

### Answer
Pessimistic concurrency prevents conflicts by locking data before modifying it, so other transactions must wait. In SQL databases, this means `SELECT ... FOR UPDATE` in PostgreSQL or `WITH (UPDLOCK, ROWLOCK)` hints in SQL Server, executed inside a transaction; EF Core does not provide a built-in API, so raw SQL or `FromSql` is used. Application-level locks, such as distributed locks in Redis or `sp_getapplock`, protect logical resources. Pessimistic locking suits high-contention scenarios where conflicts are frequent and retrying is expensive, like allocating limited inventory or sequential invoice numbers. Downsides include reduced concurrency, blocking, deadlock risk, and the requirement that transactions stay short — never hold such locks while waiting for user input.

## Question 047

### Question
What is isolation level?

### Answer
An isolation level determines how much a transaction is affected by concurrent transactions. Standard levels from weakest to strongest are Read Uncommitted (dirty reads possible), Read Committed (default in SQL Server and PostgreSQL; prevents dirty reads), Repeatable Read (rows read cannot change), and Serializable (transactions behave as if executed sequentially). SQL Server also offers Snapshot isolation and Read Committed Snapshot, which use row versioning so readers do not block writers. In .NET, set it with `BeginTransactionAsync(IsolationLevel.Serializable)` or `TransactionScope` options; note that `TransactionScope` defaults to Serializable, which often causes unexpected blocking and deadlocks. Higher levels prevent anomalies like lost updates and phantoms but increase locking and contention.

## Question 048

### Question
What is outbox pattern?

### Answer
The outbox pattern solves the dual-write problem: saving data to a database and publishing a message to a broker cannot be done atomically, so a crash between the two either loses the event or publishes it for a rolled-back change. With an outbox, the application writes the business data and the outgoing message into an `OutboxMessages` table in the same database transaction. A background process — a hosted service, or CDC tooling — reads unpublished messages, publishes them to the broker, and marks them as sent. Delivery becomes at-least-once, so consumers must be idempotent. Libraries such as MassTransit, NServiceBus, Wolverine, and CAP provide outbox implementations integrated with EF Core.

## Question 049

### Question
What is idempotency?

### Answer
An operation is idempotent if performing it multiple times has the same effect as performing it once. Idempotency matters because networks, retries, and message brokers cause duplicates: a client retrying a timed-out payment request must not charge twice. HTTP methods GET, PUT, and DELETE are defined as idempotent, while POST is not by default. Techniques include idempotency keys sent by clients and stored with the result under a unique constraint, so repeated requests return the stored response; natural idempotency through upserts or setting absolute states rather than increments; and deduplication tables recording processed message IDs in message consumers. Idempotency is essential for safe retry policies and for at-least-once messaging.

## Question 050

### Question
What is retry policy?

### Answer
A retry policy automatically repeats an operation that failed due to a transient fault, such as a network timeout, HTTP 503, or a database deadlock. Good policies retry only transient errors, limit the number of attempts, and use exponential backoff with jitter to avoid synchronized retry storms that overload recovering services. Polly is the standard .NET library, and `Microsoft.Extensions.Http.Resilience` provides standard resilience pipelines for `HttpClient` combining retries, timeouts, and circuit breakers. EF Core offers execution strategies like `EnableRetryOnFailure` for SQL Server. Retries are only safe for idempotent operations, and nested retries across layers multiply attempts. Retries increase latency, so the total retry budget must fit within the caller's timeout.

## Question 051

### Question
What is circuit breaker?

### Answer
A circuit breaker stops calling a dependency that is failing repeatedly, giving it time to recover and preventing callers from wasting resources on requests that will fail. It has three states: Closed, where calls pass through and failures are counted; Open, entered when failures exceed a threshold, where calls fail immediately with an exception such as `BrokenCircuitException` without contacting the dependency; and Half-Open, after a break duration, where a limited number of trial calls test whether the dependency has recovered. Polly and `Microsoft.Extensions.Http.Resilience` implement circuit breakers with configurable failure ratios, sampling windows, and break durations. Combined with fallbacks, such as cached data, circuit breakers prevent cascading failures and thread exhaustion during outages of downstream services.

## Question 052

### Question
What is timeout policy?

### Answer
A timeout policy limits how long an operation may take before it is abandoned, preventing slow dependencies from tying up threads, connections, and request capacity. Without timeouts, a hanging downstream service causes requests to pile up until the caller itself fails. In .NET, timeouts are implemented with `CancellationTokenSource.CancelAfter`, `HttpClient.Timeout` (default 100 seconds, often too long), Polly timeout strategies, and database command timeouts. Effective design uses timeout budgets: each layer's timeout should be shorter than its caller's, and per-attempt timeouts combined with an overall timeout bound retries. Cancellation must be propagated so abandoned work actually stops. Timed-out writes have unknown outcomes, so idempotency is needed before retrying them.

## Question 053

### Question
What is bulkhead isolation?

### Answer
Bulkhead isolation, named after watertight compartments in ships, partitions resources so a failure or overload in one area cannot exhaust resources needed by others. For example, if calls to a slow reporting service use the same connection pool and thread capacity as checkout calls, the slow service can starve checkout. Bulkheads limit concurrency per dependency or workload: separate `HttpClient` instances with connection limits, `SemaphoreSlim` or Polly concurrency limiters capping parallel calls, separate queues and workers for different message types, or even separate deployments for critical and non-critical features. When a bulkhead is full, extra requests are rejected or queued with limits, failing fast instead of degrading the whole system. Bulkheads complement circuit breakers and timeouts.

## Question 054

### Question
What is backpressure?

### Answer
Backpressure is a mechanism by which a slower consumer signals a faster producer to slow down, preventing unbounded buffering that leads to memory exhaustion and growing latency. Without it, a producer reading messages faster than they can be processed accumulates them in memory until the application crashes. In .NET, bounded `Channel<T>` instances provide backpressure naturally: `WriteAsync` waits when the channel is full, or the `BoundedChannelFullMode` drops items. TPL Dataflow blocks support `BoundedCapacity`, and `IAsyncEnumerable` pull-based streams process items only as fast as they are consumed. At the system level, rate limiting, HTTP 429 or 503 responses, and broker prefetch limits apply backpressure to clients.

## Question 055

### Question
What is async stream IAsyncEnumerable<T>?

### Answer
`IAsyncEnumerable<T>`, introduced in C# 8, represents a sequence whose elements arrive asynchronously. Producers write async iterator methods combining `await` and `yield return`, for example reading pages from a paginated API or rows from a database, and consumers iterate with `await foreach`, processing each item as soon as it is available without loading everything into memory. Cancellation is supported through `[EnumeratorCancellation]` and `WithCancellation(token)`. EF Core exposes queries as async streams with `AsAsyncEnumerable()`, and ASP.NET Core can stream them as JSON responses. `System.Linq.Async` and, since .NET 10, built-in `System.Linq.AsyncEnumerable` provide LINQ operators. Async streams are pull-based, so consumers naturally control the pace, providing backpressure.

## Question 056

### Question
What is Channel<T>?

### Answer
`System.Threading.Channels` provides high-performance, thread-safe producer-consumer queues with asynchronous APIs. `Channel.CreateBounded<T>(capacity)` creates a channel with a maximum size, supporting backpressure, while `CreateUnbounded<T>()` has no limit. Producers write with `await writer.WriteAsync(item)` and signal completion with `writer.Complete()`; consumers read with `await foreach (var item in reader.ReadAllAsync(token))`. Options such as `SingleReader` and `SingleWriter` enable optimizations. Channels are ideal for decoupling request handling from background processing in ASP.NET Core — for example, a controller enqueues work and a `BackgroundService` processes it — and for pipelines between stages. Since they are in-memory, queued items are lost on process crash; durable work needs a message broker.

## Question 057

### Question
What is TPL Dataflow?

### Answer
TPL Dataflow (`System.Threading.Tasks.Dataflow`) is a library for building in-process data pipelines from blocks connected by links. Blocks include `BufferBlock<T>` for queuing, `TransformBlock<TIn, TOut>` for asynchronous transformation, `TransformManyBlock` for one-to-many, `BatchBlock<T>` for grouping, `BroadcastBlock<T>`, and `ActionBlock<T>` as a terminal consumer. Each block can configure `MaxDegreeOfParallelism`, `BoundedCapacity` for backpressure, and ordering. Completion and errors propagate through links with `PropagateCompletion`. It suits ETL-like processing, such as downloading, parsing, transforming, and saving data with different parallelism per stage. It is more powerful but more complex than channels; simple producer-consumer scenarios are often easier with `Channel<T>`.

## Question 058

### Question
What is Parallel.ForEachAsync?

### Answer
`Parallel.ForEachAsync`, introduced in .NET 6, processes a collection or async stream concurrently with asynchronous bodies, limiting concurrency through `ParallelOptions.MaxDegreeOfParallelism`: `await Parallel.ForEachAsync(urls, new ParallelOptions { MaxDegreeOfParallelism = 8 }, async (url, ct) => await DownloadAsync(url, ct));`. It fills the gap between `Parallel.ForEach`, which does not support async bodies properly — passing an async lambda creates `async void` delegates — and `Task.WhenAll` over all items, which starts everything at once without throttling. It supports cancellation and stops scheduling new items when a body throws. It suits I/O-bound batch work like calling APIs for many items while respecting rate limits. Results must be collected in thread-safe structures.

## Question 059

### Question
What is ConfigureAwait in library code?

### Answer
In general-purpose library code, the traditional guideline is to use `ConfigureAwait(false)` on every `await`, because the library cannot know whether callers have a synchronization context, such as a WinForms, WPF, or legacy ASP.NET context. Not capturing the context avoids unnecessary marshaling back to the UI thread, improving performance, and prevents deadlocks if a caller blocks on the library's task with `.Result`. Library code also must not depend on context-specific state like `HttpContext.Current`. In ASP.NET Core and console application code, it has no effect because there is no synchronization context, so application-level code often omits it. Analyzers such as CA2007 can enforce the rule in library projects, and `ConfigureAwait.Fody` automates it.

## Question 060

### Question
What is ExecutionContext?

### Answer
`ExecutionContext` is a container for ambient data that flows automatically across asynchronous boundaries — awaits, `Task.Run`, thread pool work items, and timers — so logical operations keep their context even when executing on different threads. It carries `AsyncLocal<T>` values, which underlie features such as `Activity.Current` for distributed tracing, logging scopes, culture settings, and security principals in some scenarios. Unlike `SynchronizationContext`, which determines where code runs, `ExecutionContext` determines what ambient data the code sees. Flow can be suppressed with `ExecutionContext.SuppressFlow()`, for example when starting long-lived background work that should not inherit request-specific data. Capturing and restoring it has a small cost, so frameworks optimize the default empty case.

## Question 061

### Question
What is AsyncLocal<T>?

### Answer
`AsyncLocal<T>` stores ambient data that flows with the logical asynchronous control flow rather than with a specific thread, unlike `ThreadLocal<T>` or `[ThreadStatic]`, which break when an `await` resumes on another thread. Setting a value makes it visible to the current method and all asynchronous operations it starts; changes made inside a child async method do not flow back to the caller, because the execution context is copied on write. It powers `Activity.Current`, `IHttpContextAccessor`, logging scopes, and tenant or correlation context in libraries. Pitfalls include hidden coupling, values unexpectedly leaking into background work started during a request, and memory retention when large objects are stored, so use it sparingly and prefer explicit parameters.

## Question 062

### Question
What are common async memory leaks?

### Answer
Asynchronous code can retain memory in several ways. Tasks that never complete, such as waiting on a `TaskCompletionSource` that is never set, keep their continuations, captured variables, and state machines alive indefinitely. Fire-and-forget tasks stored in collections and never removed accumulate. `CancellationTokenSource` instances created with timeouts or linked tokens and not disposed keep timers and registrations alive, and registrations on long-lived tokens (`token.Register`) without disposal accumulate callbacks. Async event handlers and timers referencing objects keep them reachable. Large objects captured in async lambdas live as long as the operation. `AsyncLocal` values can retain request data in background tasks. Memory profilers showing state machine objects and `TaskCompletionSource` instances help locate such leaks.

## Question 063

### Question
What is ThreadPool starvation?

### Answer
Thread pool starvation occurs when all thread pool threads are blocked and queued work items, including async continuations, cannot run. The pool injects new threads slowly — roughly one or two per second after reaching the minimum — so under load, requests wait for seconds, latency spikes, and health checks may fail even though CPU usage is low. The usual cause is sync-over-async: calling `.Result`, `.Wait()`, or `GetAwaiter().GetResult()` on tasks in request paths, or performing blocking I/O on pool threads. Diagnosis uses `dotnet-counters` (thread pool queue length and thread count growing), `dotnet-trace`, or dumps showing many threads blocked on `Task.Wait`. The fix is going async all the way; raising `ThreadPool.SetMinThreads` is only a temporary mitigation.

## Question 064

### Question
What is lock contention?

### Answer
Lock contention occurs when multiple threads frequently compete for the same lock, so they spend time waiting instead of working. Symptoms include high latency under load with relatively low CPU usage, poor scaling with more cores, and many threads blocked in `Monitor.Enter` in dumps; `dotnet-counters` reports a monitor lock contention count. Common causes are coarse-grained locks around large sections, locks protecting shared caches or counters in hot paths, and performing I/O while holding a lock. Remedies include reducing lock scope, using finer-grained locks or lock striping, replacing locks with `Interlocked` operations or concurrent collections, using immutable snapshots swapped atomically for read-mostly data, and partitioning state per thread or per request to avoid sharing altogether.

## Question 065

### Question
What is false sharing?

### Answer
False sharing is a performance problem in multithreaded code where threads modify different variables that happen to reside on the same CPU cache line, typically 64 bytes. Each write invalidates the cache line in other cores' caches, forcing expensive synchronization between cores even though the threads never touch the same data logically. A classic example is an array of per-thread counters updated in a tight loop: adjacent `long` elements share a cache line, so parallel counting can be slower than single-threaded. Solutions include padding data so each hot variable occupies its own cache line, for example with `[StructLayout(LayoutKind.Explicit, Size = 64)]` structs, accumulating locally in each thread and combining at the end, or using thread-local storage.

## Question 066

### Question
What is BenchmarkDotNet?

### Answer
BenchmarkDotNet is the standard library for microbenchmarking .NET code. You mark methods with `[Benchmark]` in a class and run them with `BenchmarkRunner.Run<T>()` in Release mode. It handles pitfalls that make naive `Stopwatch` measurements unreliable: process isolation, JIT warm-up and tiered compilation, multiple iterations with statistical analysis (mean, error, standard deviation), outlier detection, and preventing dead-code elimination by consuming return values. `[MemoryDiagnoser]` reports allocations per operation and GC counts, `[Params]` tests multiple inputs, and jobs compare runtimes such as .NET 8 versus .NET 10. The .NET runtime team uses it extensively. Microbenchmarks show local performance; validate real improvements with application-level profiling and load tests.

## Question 067

### Question
What is profiling allocation?

### Answer
Allocation profiling identifies which code allocates memory, how much, and which types, helping reduce garbage collection pressure. Tools include Visual Studio's .NET Object Allocation Tracking, JetBrains dotMemory and dotTrace, PerfView with GC allocation events, and `dotnet-trace` with the `gc-verbose` profile, as well as BenchmarkDotNet's `[MemoryDiagnoser]` for isolated code. Results show allocation call stacks, revealing hidden allocations from boxing, closures, LINQ, string formatting, async state machines, and `params` arrays. A related analysis, heap snapshot comparison, finds retained objects and leaks rather than allocation rate. Focus on hot paths where allocation rate correlates with GC time and latency; reducing allocations in rarely executed code yields little benefit.

## Question 068

### Question
What is dotnet-counters?

### Answer
`dotnet-counters` is a command-line tool for monitoring performance counters of a running .NET process in real time with low overhead, installed via `dotnet tool install -g dotnet-counters`. Running `dotnet-counters monitor -p <pid>` shows metrics from the `System.Runtime` provider: CPU usage, working set, GC heap size, gen 0/1/2 collection counts, time in GC, allocation rate, thread pool thread count and queue length, lock contention count, and exception count. It can also display ASP.NET Core request rates, Kestrel connection metrics, and custom metrics from `System.Diagnostics.Metrics`. It is ideal as a first diagnostic step to classify a problem — GC pressure, thread pool starvation, or exceptions — and can export data for analysis.

## Question 069

### Question
What is dotnet-trace?

### Answer
`dotnet-trace` collects detailed EventPipe traces from a running .NET process without a debugger, working cross-platform including Linux containers. Profiles include `cpu-sampling` for CPU usage with call stacks, `gc-verbose` for allocations and garbage collection events, and custom providers for specific runtime or library events. Traces are saved in `.nettrace` format and can be converted to Speedscope or Chromium formats, or opened in PerfView and Visual Studio, to analyze hot methods, wait times, and allocation sources. It complements `dotnet-counters`, which shows what is wrong, by revealing where in the code the problem originates. Related tools include `dotnet-dump` for memory dumps and `dotnet-gcdump` for heap snapshots.

## Question 070

### Question
What is flame graph?

### Answer
A flame graph visualizes sampled call stacks from a profiler: each rectangle represents a function, its width proportional to the time (or allocations) spent in it and its callees, and the vertical axis shows call depth, with callers below callees. Wide plateaus at the top indicate functions consuming most of the resource directly. It quickly shows where time goes in complex applications, much more intuitively than flat lists of methods. In .NET, flame graphs are produced from `dotnet-trace` output with Speedscope, from PerfView, Visual Studio's profiler, or continuous profilers like Pyroscope and Datadog. Icicle graphs invert the orientation, and differential flame graphs compare two profiles to highlight regressions.

## Question 071

### Question
What is logging correlation ID?

### Answer
A correlation ID is a unique identifier attached to all log entries related to one logical operation, such as an HTTP request, allowing you to filter logs across components and services to reconstruct what happened. It is typically generated at the system entry point or taken from an incoming header like `X-Correlation-ID` or W3C `traceparent`, added to logging scopes so every log message in the request includes it, and propagated to downstream HTTP calls and messages. In modern .NET, `Activity` trace IDs from distributed tracing serve this purpose automatically: ASP.NET Core and `HttpClient` propagate W3C trace context, and logging providers can include `TraceId` and `SpanId` in each entry. Returning the ID in error responses helps support teams.

## Question 072

### Question
What is distributed tracing?

### Answer
Distributed tracing follows a single request across multiple services, recording each operation as a span with timing, attributes, and parent-child relationships, forming a trace. It shows where time is spent and where errors occur in a microservices architecture — for example, revealing that a slow checkout is caused by a downstream inventory database query. Context is propagated between services using standard headers, such as W3C `traceparent`. In .NET, `System.Diagnostics.Activity` represents spans, and ASP.NET Core, `HttpClient`, EF Core, gRPC, and many libraries create activities automatically. Traces are exported to backends like Jaeger, Zipkin, Grafana Tempo, Application Insights, or Datadog, usually through OpenTelemetry. Sampling controls overhead and storage in high-traffic systems.

## Question 073

### Question
What is OpenTelemetry?

### Answer
OpenTelemetry is a vendor-neutral, CNCF open standard and set of SDKs for collecting telemetry — traces, metrics, and logs — and exporting it to any compatible backend. In .NET, it builds on native APIs: `ActivitySource` and `Activity` for tracing, `Meter` and instruments from `System.Diagnostics.Metrics` for metrics, and `ILogger` for logs. Configuration with `builder.Services.AddOpenTelemetry().WithTracing(...).WithMetrics(...)` adds instrumentation for ASP.NET Core, `HttpClient`, EF Core, and others, and exporters such as OTLP send data to collectors, Prometheus, Jaeger, or commercial platforms. Semantic conventions standardize attribute names. Using OpenTelemetry avoids vendor lock-in, and .NET Aspire uses it by default for its developer dashboard.

## Question 074

### Question
What is metrics versus logs versus traces?

### Answer
These are the three pillars of observability. Metrics are numeric measurements aggregated over time — request rate, error rate, latency percentiles, CPU, queue length — cheap to store and ideal for dashboards, alerts, and trends, but they lack detail about individual events. Logs are timestamped records of discrete events with context, useful for understanding what happened in a specific case, but voluminous and expensive at scale. Traces record the path and timing of individual requests across services, showing where latency and errors originate. They complement each other: an alert on a metric reveals a problem, traces locate the slow component, and logs explain the details. Correlating them through trace IDs makes investigations much faster.

## Question 075

### Question
What is API contract compatibility?

### Answer
API contract compatibility means changes to an API do not break existing clients. For HTTP APIs, backward-compatible changes include adding optional request fields, adding response fields — provided clients ignore unknown fields — and adding endpoints. Breaking changes include removing or renaming fields, changing types or formats, making optional fields required, changing status codes or error formats, and altering semantics. Backward compatibility, where new server versions work with old clients, is essential because clients like mobile apps update slowly. Strategies include versioning through URL segments, headers, or media types (for example with Asp.Versioning), deprecation periods with `Sunset` headers, contract tests such as Pact, and OpenAPI diff tools in CI to detect breaking changes automatically.

## Question 076

### Question
What is feature flag?

### Answer
A feature flag is a runtime switch that enables or disables functionality without deploying new code. It decouples deployment from release: incomplete features can be merged and deployed behind disabled flags, supporting trunk-based development, and features can be enabled gradually for internal users, a percentage of traffic, or specific tenants, then turned off instantly if problems appear. In .NET, `Microsoft.FeatureManagement` integrates flags with configuration, filters for targeting and time windows, and `[FeatureGate]` attributes; services like Azure App Configuration, LaunchDarkly, and Unleash provide central management. Flags accumulate technical debt if not removed after rollout, and combinations of many flags multiply test scenarios, so each flag needs an owner and an expiry plan.

## Question 077

### Question
What is blue-green deployment?

### Answer
Blue-green deployment runs two identical production environments. The current version serves traffic in "blue" while the new version is deployed and verified in "green"; then traffic is switched to green at the load balancer, DNS, or slot level, for example with Azure App Service deployment slots. If problems arise, switching back to blue gives a near-instant rollback. Benefits include zero-downtime releases and testing the new version in a production-identical environment before exposure. Challenges include doubled infrastructure cost during deployments and shared state: both versions usually share the database, so schema changes must be backward compatible with the old version, using expand-and-contract migrations. Long-lived connections and in-flight requests need graceful draining.

## Question 078

### Question
What is rolling deployment?

### Answer
A rolling deployment updates application instances gradually: a few instances are taken out of the load balancer, updated, health-checked, and returned to service, then the next batch follows, until all run the new version. Kubernetes Deployments do this by default with `maxSurge` and `maxUnavailable` settings. It needs no duplicate environment and keeps capacity mostly available. During the rollout, old and new versions serve traffic simultaneously, so API contracts, message formats, caches, and database schemas must be compatible across both versions. Rollback means rolling forward to the previous version, which takes time. Readiness probes and graceful shutdown handling — finishing in-flight requests when receiving SIGTERM — are essential to avoid errors during instance replacement.

## Question 079

### Question
What is database migration risk?

### Answer
Database migrations are risky because they are often irreversible and affect shared state. Common risks include long-running operations that lock large tables, such as adding indexes without online options or altering column types, which block production traffic; data loss from dropping or renaming columns — EF Core may generate a drop and re-create for a rename; incompatibility with the currently running application version during rolling or blue-green deployments; failures midway leaving the schema partially migrated; and slow data backfills. Mitigations include reviewing generated SQL, testing migrations against production-sized data, using expand-and-contract changes across multiple releases, running migrations as a separate, controlled deployment step rather than at application startup, having backups, and setting lock timeouts.

## Question 080

### Question
What is eventual consistency?

### Answer
Eventual consistency means that after updates stop, all copies of data converge to the same value, but reads in the meantime may return stale data. It appears whenever data is replicated or propagated asynchronously: read replicas, caches, search indexes, read models in CQRS, and services exchanging events in microservice architectures. For example, after placing an order, the order history page might briefly not show it if it reads from a projection updated by events. Systems must be designed for this: user interfaces showing pending states, read-your-own-writes by reading from the primary or using returned data, idempotent and order-tolerant event handlers, and reconciliation processes. It trades immediate consistency for availability, scalability, and decoupling.

## Question 081

### Question
What is message broker?

### Answer
A message broker is middleware that receives messages from producers and delivers them to consumers, decoupling services in time and space: producers do not need to know consumers or wait for them, and consumers can be offline temporarily. Common brokers include RabbitMQ (queues and exchanges with flexible routing), Azure Service Bus (enterprise features like sessions, dead-lettering, and scheduled messages), Apache Kafka (a distributed log for high-throughput event streaming with replay), and Amazon SQS/SNS. Patterns include point-to-point queues for commands and publish-subscribe topics for events. In .NET, libraries like MassTransit, NServiceBus, Wolverine, and Rebus provide abstractions, retries, outbox, and sagas. Brokers add operational complexity and asynchronous failure modes.

## Question 082

### Question
What is at-least-once delivery?

### Answer
At-least-once delivery guarantees that a message will be delivered one or more times: brokers redeliver messages that were not acknowledged, for example because a consumer crashed after processing but before acknowledging, or the acknowledgment was lost. It is the default guarantee of most messaging systems, because it ensures no messages are lost while remaining practical. The consequence is that consumers will occasionally receive duplicates and must be idempotent: deduplicate by message ID in an inbox table, use upserts, or design operations so repeating them has no additional effect. At-most-once delivery, acknowledging before processing, avoids duplicates but can lose messages, which is acceptable only for non-critical data like telemetry.

## Question 083

### Question
What is exactly-once delivery problem?

### Answer
Exactly-once delivery — guaranteeing each message is delivered and processed precisely once — is impossible to achieve in general across unreliable networks, because a sender cannot distinguish between a lost message and a lost acknowledgment, so it must either retry and risk duplicates or not retry and risk loss. What systems actually provide is "effectively once" processing: at-least-once delivery combined with idempotent processing or deduplication, so duplicates have no additional effect. Kafka offers exactly-once semantics within its own ecosystem through idempotent producers and transactions, but side effects outside Kafka, such as database writes or emails, still need idempotency. Claims of exactly-once delivery should be examined for their precise scope.

## Question 084

### Question
What is poison message?

### Answer
A poison message is a message that consistently fails processing, for example because it is malformed, references data that does not exist, or triggers a bug in the consumer. Without handling, it is redelivered endlessly, wasting resources and, in ordered queues or partitions, blocking all subsequent messages. Brokers and libraries handle this by limiting delivery attempts and moving failing messages to a dead-letter queue — Azure Service Bus has `MaxDeliveryCount`, RabbitMQ uses dead-letter exchanges, and MassTransit moves faults to `_error` queues. Dead-letter queues must be monitored and alerted on, with tooling to inspect, fix, and replay messages after deploying a fix. Distinguishing transient from permanent errors avoids wasting retries on unrecoverable messages.

## Question 085

### Question
What is saga pattern?

### Answer
A saga manages a long-running business process spanning multiple services or transactions without distributed transactions. It consists of a sequence of local transactions, each publishing an event or command that triggers the next step; if a step fails, compensating actions undo the effects of completed steps — for example, refunding a payment and releasing reserved inventory if shipping fails. Sagas can be choreographed, with services reacting to each other's events, or orchestrated by a central coordinator that tracks state and decides the next step, which is easier to understand and monitor for complex flows. MassTransit state machines, NServiceBus sagas, and Temporal workflows implement them. Sagas require idempotent steps, timeouts, and handling intermediate states visible to users.

## Question 086

### Question
What is REST maturity?

### Answer
The Richardson Maturity Model describes levels of RESTfulness. Level 0 uses HTTP as a transport for remote procedure calls, typically a single endpoint receiving all requests via POST. Level 1 introduces resources with separate URIs, such as `/orders/42`. Level 2 uses HTTP verbs properly — GET for reads, POST for creation, PUT and PATCH for updates, DELETE for removal — with meaningful status codes like 201 Created, 404 Not Found, and 409 Conflict, plus caching and idempotency semantics. Level 3 adds hypermedia controls (HATEOAS), where responses contain links describing available actions. Most practical APIs target level 2, since hypermedia adds complexity that few clients exploit. Consistent conventions and standards like RFC 9457 Problem Details matter more than maturity levels.

## Question 087

### Question
What is gRPC?

### Answer
gRPC is a high-performance remote procedure call framework using HTTP/2 and Protocol Buffers. Services and messages are defined in `.proto` files, from which tooling generates strongly typed client and server code. Benefits include compact binary serialization, multiplexed connections, low latency, built-in deadlines and cancellation, and four communication styles: unary, server streaming, client streaming, and bidirectional streaming. Contract-first design with explicit schema evolution rules, such as never reusing field numbers, supports compatibility. ASP.NET Core hosts gRPC services natively, and `Grpc.Net.Client` with client factory integration consumes them. It is ideal for internal service-to-service communication. Browser support requires gRPC-Web, and binary payloads are harder to debug than JSON.

## Question 088

### Question
What is SignalR?

### Answer
ASP.NET Core SignalR is a library for real-time, bidirectional communication between servers and clients, such as chat, live dashboards, notifications, and collaborative editing. It abstracts transports, automatically choosing WebSockets when available and falling back to Server-Sent Events or long polling. Developers define hubs with methods clients can call, and the server can invoke client methods on specific connections, users, or groups. Clients exist for JavaScript, .NET, and Java. Scaling out across multiple servers requires a backplane, such as Redis, or Azure SignalR Service, so messages reach clients connected to other instances, and sticky sessions are needed unless WebSockets are used exclusively. Authentication integrates with ASP.NET Core, including tokens in query strings for WebSockets.

## Question 089

### Question
What is WebSocket?

### Answer
WebSocket is a protocol providing full-duplex communication over a single long-lived TCP connection, standardized in RFC 6455. It begins as an HTTP request with an `Upgrade` header and then switches to a lightweight framing protocol, allowing both client and server to send messages at any time with minimal overhead, unlike HTTP's request-response model. It powers real-time applications like chat, gaming, trading screens, and live updates. ASP.NET Core supports raw WebSockets through `app.UseWebSockets()` and `HttpContext.WebSockets.AcceptWebSocketAsync()`, but higher-level libraries like SignalR handle reconnection, message framing, serialization, and scaling. Challenges include proxies and load balancers that must support long-lived connections, connection limits per server, and implementing heartbeats.

## Question 090

### Question
What is serialization versioning?

### Answer
Serialization versioning ensures data serialized by one version of an application can be read by another, which matters for APIs, messages, caches, and persisted documents. Additive changes are typically safe: new optional properties are ignored by old readers if they tolerate unknown fields, and missing properties get defaults in new readers. Renaming properties, changing types, changing enum representations, or removing required fields break compatibility. Strategies include `[JsonPropertyName]` to keep wire names stable during refactoring, explicit version fields or envelopes with type discriminators, tolerant readers, converters handling old formats, and schema-based formats like Protobuf or Avro with defined evolution rules. Never serialize internal domain types directly as public contracts; use dedicated DTOs.

## Question 091

### Question
What is System.Text.Json source generation?

### Answer
System.Text.Json source generation creates serialization code at compile time instead of using reflection at runtime. You declare a partial class deriving from `JsonSerializerContext` annotated with `[JsonSerializable(typeof(Order))]`, and the generator produces type metadata and optimized serialization logic. Benefits include faster startup, since no runtime reflection or code generation is needed, lower memory usage, better throughput in "fast path" mode, and compatibility with trimming and Native AOT, where reflection-based serialization is limited. It is used by passing the context to serializer calls (`JsonSerializer.Serialize(order, AppJsonContext.Default.Order)`) or configuring ASP.NET Core with `TypeInfoResolverChain`. Some features, such as certain polymorphic scenarios or custom converters, need extra configuration.

## Question 092

### Question
What is memory pooling?

### Answer
Memory pooling reuses previously allocated buffers instead of allocating new ones for each operation, reducing garbage collection pressure, Large Object Heap fragmentation, and allocation costs in high-throughput code such as network servers, serializers, and stream processing. .NET provides `ArrayPool<T>` for arrays, `MemoryPool<T>` for `Memory<T>`-based buffers, `RecyclableMemoryStream` for pooled streams, and `ObjectPool<T>` for reusable objects; Kestrel and `System.IO.Pipelines` pool buffers internally. The trade-offs are complexity and correctness risks: buffers must be returned exactly once, not used after return, and may contain stale data from previous use. Pooling should be applied where profiling shows significant allocation pressure, usually in infrastructure code rather than business logic.

## Question 093

### Question
What is ArrayPool<T>?

### Answer
`ArrayPool<T>` provides reusable arrays: `var buffer = ArrayPool<byte>.Shared.Rent(minimumLength);` returns an array of at least the requested length — possibly larger, so use the requested length rather than `buffer.Length` — and `ArrayPool<byte>.Shared.Return(buffer)` gives it back, typically in a `finally` block. The shared pool is thread-safe and uses per-core caches for efficiency. Rented arrays are not cleared by default, so they may contain data from previous users; pass `clearArray: true` when returning buffers that held sensitive data. Bugs to avoid include returning the same array twice, using it after returning, and forgetting to return it, which merely loses pooling benefits. `ArrayPool<T>.Create` builds custom pools with different size limits.

## Question 094

### Question
What is object pooling?

### Answer
Object pooling reuses instances of expensive objects instead of creating and garbage collecting them repeatedly. `Microsoft.Extensions.ObjectPool` provides `ObjectPool<T>` with policies defining how objects are created and reset, commonly used for `StringBuilder` instances. Pooling can also be harmful: it adds complexity and bug risk — objects used after return, state leaking between users because reset was incomplete, and concurrency issues; pooled objects live long and get promoted to gen 2, which can make garbage collection more expensive than short-lived allocations that die in gen 0; and pools can grow and retain memory unnecessarily. Modern GCs handle small, short-lived objects very efficiently, so pooling only pays off for genuinely expensive objects, measured with profilers.

## Question 095

### Question
What is cache invalidation?

### Answer
Cache invalidation is the process of removing or updating cached data when the underlying source changes, famously one of the hard problems in computer science. Strategies include time-based expiration (absolute or sliding), which accepts staleness up to the expiration time; explicit invalidation when data changes, by removing keys after writes or publishing change events to other instances; and versioned keys, where changing data produces a new cache key. Challenges include race conditions — a stale value written to the cache after invalidation — distributed instances with separate local caches, dependent data spread across many keys, and cache stampedes when many requests rebuild an expired entry simultaneously. .NET 9's `HybridCache` provides stampede protection and tag-based invalidation.

## Question 096

### Question
What is distributed cache?

### Answer
A distributed cache stores data in an external service shared by all application instances, such as Redis, Memcached, or SQL Server, rather than in each process's memory. In .NET, `IDistributedCache` abstracts it with byte-array or string values, implemented by `StackExchangeRedisCache` and others. It keeps cached data consistent across instances, survives application restarts, and supports scenarios like shared session state. Compared with in-memory caching, it adds network latency, serialization costs, and a dependency that can fail, so applications should handle cache outages gracefully. `HybridCache`, introduced in .NET 9, combines a fast local in-memory layer with a distributed layer, offering serialization handling, stampede protection, and tag-based invalidation in a single API.

## Question 097

### Question
What is EF Core compiled query?

### Answer
A compiled query caches the translation of a LINQ query into SQL so it is not repeated on each execution. EF Core already caches translations based on the query's expression tree shape, but computing the cache key still requires traversing the expression, which costs CPU in very hot paths. `EF.CompileAsyncQuery((AppDbContext db, int id) => db.Orders.Include(o => o.Lines).FirstOrDefault(o => o.Id == id))` produces a delegate that skips this work. Benefits are measurable only for queries executed thousands of times per second with small result sets; for typical queries, database latency dominates. Compiled queries have limitations: parameters must be passed explicitly. EF Core 9 introduced experimental precompiled queries for Native AOT.

## Question 098

### Question
What is EF Core split query?

### Answer
When loading an entity with multiple collection navigations via `Include`, a single SQL query with joins returns a row for every combination of related items — a cartesian explosion. For example, a blog with 100 posts and 50 tags yields 5,000 rows, duplicating blog data in each. A split query, enabled per query with `.AsSplitQuery()` or globally with `UseQuerySplittingBehavior`, loads each collection in a separate SQL statement, transferring much less data. Trade-offs include additional database round trips and potential inconsistency if data changes between the queries, unless a serializable or snapshot transaction is used. EF Core warns when it detects multiple collection includes without explicitly configured splitting. Pagination requires consistent ordering for split queries.

## Question 099

### Question
What is query projection?

### Answer
Query projection selects only the data needed into a custom shape, typically DTOs, using `Select`: `db.Orders.Where(o => o.CustomerId == id).Select(o => new OrderSummary(o.Id, o.Date, o.Lines.Sum(l => l.Amount)))`. EF Core translates the projection into SQL that retrieves only the required columns and can compute aggregates in the database. Benefits include less data transferred, reduced memory usage, no change tracking overhead, avoiding N+1 problems since related data is fetched in the same query, and decoupling API contracts from entity structure. Projections are the preferred approach for read-only queries and API responses. Mapping libraries like AutoMapper's `ProjectTo` or Mapperly can generate projections, but complex mappings may not translate to SQL.

## Question 100

### Question
What should a middle C# developer own in production?

### Answer
A middle developer should own features end to end in production: design and implement them with appropriate architecture, write automated tests, and ensure observability through structured logs, metrics, and traces so problems are diagnosable. They should handle performance basics — efficient EF Core queries, projections, avoiding N+1 and blocking calls — and resilience, with timeouts, retries, idempotency, and graceful degradation for dependencies. They own safe deployments: backward-compatible API and schema changes, feature flags, and migration plans. When incidents occur, they investigate using dashboards, `dotnet-counters`, traces, and dumps, communicate status clearly, fix root causes, and contribute to postmortems. They also review colleagues' code and mentor juniors on these practices.
