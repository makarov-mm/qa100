# C# JuniorPlus Interview Questions

Question-answer interview preparation file for C# at JuniorPlus level.

## Question 001

### Question
Explain the difference between IEnumerable<T> and IQueryable<T>.

### Answer
`IEnumerable<T>` represents an in-memory sequence: LINQ operators on it take delegates (`Func<T, bool>`) and execute as compiled C# code in your process. `IQueryable<T>` represents a query against a provider, such as Entity Framework Core: its operators take expression trees (`Expression<Func<T, bool>>`), which the provider translates into another language, usually SQL, and executes in the database. The practical difference is where filtering happens. `db.Orders.Where(o => o.Total > 100)` sends a `WHERE` clause to the database, but if you first convert to `IEnumerable` — for example via `AsEnumerable()` or a method parameter typed `IEnumerable<Order>` — the subsequent `Where` loads all orders into memory and filters there. Exposing `IQueryable` from repositories gives flexibility but leaks persistence concerns into callers.

## Question 002

### Question
What problems can deferred LINQ execution cause?

### Answer
Because a LINQ query runs only when enumerated, several problems arise. Multiple enumeration repeats the work: calling `Count()` and then `foreach` on the same EF query hits the database twice, and an expensive in-memory pipeline is recomputed each time. Captured variables are read at enumeration time, so changing a filter variable after defining the query changes the results. Exceptions occur later than expected, possibly outside a `try` block or after a `DbContext` has been disposed, producing `ObjectDisposedException`. The source collection may change between definition and enumeration, or be modified during enumeration, which throws. Side effects in lambdas run at unpredictable times. Materializing with `ToList()` at clear boundaries, and analyzers that warn about multiple enumeration, prevent most of these issues.

## Question 003

### Question
How does async/await transform code conceptually?

### Answer
The compiler rewrites an `async` method into a state machine, a struct implementing `IAsyncStateMachine`, whose fields hold the method's local variables and the current position. Each `await` becomes a checkpoint: the code checks whether the awaited task is already complete; if so, it continues synchronously; if not, it stores the state, registers a continuation with the awaiter, and returns an incomplete `Task` to the caller. When the awaited operation completes, the continuation calls `MoveNext`, which jumps to the saved position and resumes execution, possibly on a different thread. Exceptions are captured into the returned task. This explains why async methods allocate when they actually suspend, why locals survive across awaits, and why `async` all the way up is necessary for code to remain non-blocking.

## Question 004

### Question
What is synchronization context?

### Answer
A `SynchronizationContext` represents where continuations should run. UI frameworks install their own: WinForms and WPF contexts post continuations back to the UI thread, which is why code after `await` in a button handler can update controls safely. Classic ASP.NET on .NET Framework had a request context that ensured only one thread processed a request at a time. ASP.NET Core and console applications have no synchronization context, so continuations run on thread pool threads. When `await` captures the current context — the default behavior — it resumes through it. Understanding this explains UI threading rules, the classic sync-over-async deadlock, and why library code uses `ConfigureAwait(false)`. `TaskScheduler` is a related, lower-level concept used when no synchronization context is present.

## Question 005

### Question
Why can .Result or .Wait() cause deadlocks?

### Answer
In environments with a single-threaded synchronization context, such as a WPF UI thread or legacy ASP.NET, calling `.Result` or `.Wait()` on a task blocks the context's thread until the task completes. If the awaited method inside that task tries to resume on the captured context after its `await` — which it does by default — the continuation needs the very thread that is blocked waiting for it. Neither can proceed, causing a deadlock. In ASP.NET Core there is no such context, so this exact deadlock does not occur, but blocking still wastes thread pool threads and can cause thread pool starvation under load, with similar symptoms of hanging requests. The fix is "async all the way": await tasks instead of blocking on them.

## Question 006

### Question
What is ConfigureAwait(false)?

### Answer
`await task.ConfigureAwait(false)` tells the awaiter not to capture the current synchronization context, so the continuation runs on a thread pool thread rather than being posted back to, for example, the UI thread. In general-purpose library code, this avoids unnecessary context switches and reduces the risk of sync-over-async deadlocks when callers block on the library's tasks. In application code that needs the context — such as UI code updating controls after an `await` — it must not be used, because the continuation would run on the wrong thread. In ASP.NET Core application code, it has no practical effect because there is no synchronization context, so many teams omit it there. .NET 8 added `ConfigureAwaitOptions` with further options, such as suppressing exceptions.

## Question 007

### Question
What is cancellation in .NET?

### Answer
Cancellation in .NET is cooperative and based on `CancellationTokenSource` and `CancellationToken`. The caller creates a source, passes its token to operations, and calls `Cancel()` or `CancelAfter(timeout)` to request cancellation. Operations observe the token — by passing it to asynchronous APIs, checking `IsCancellationRequested`, or calling `ThrowIfCancellationRequested()` — and stop, typically by throwing `OperationCanceledException`. Nothing is aborted forcibly; code that ignores the token keeps running. Typical uses include HTTP request cancellation in ASP.NET Core, where `HttpContext.RequestAborted` is triggered when the client disconnects, timeouts on outgoing calls, and graceful shutdown of background services. Linked token sources combine multiple cancellation reasons, such as a user cancellation and a timeout.

## Question 008

### Question
How should CancellationToken be propagated?

### Answer
Accept a `CancellationToken` as the last parameter of asynchronous methods, conventionally named `cancellationToken`, often with a default value in public APIs, and pass it to every cancellable call underneath: database queries, HTTP requests, `Task.Delay`, and stream operations. In ASP.NET Core, controller actions and minimal API handlers can accept a token bound to request abortion, which should flow down through services and repositories. Do not create new tokens without reason or pass `CancellationToken.None` in the middle of a chain, which breaks propagation. Catch `OperationCanceledException` only where you can handle it, typically at the top level, and do not log it as an error when cancellation was requested deliberately. Analyzers such as CA2016 flag missing forwarding.

## Question 009

### Question
What is the difference between throw and throw ex?

### Answer
Inside a `catch` block, `throw;` rethrows the current exception while preserving its original stack trace, so logs show where the error actually occurred. `throw ex;` throws the same exception object but resets the stack trace to the current location, hiding the method and line that originally failed, which makes debugging much harder. Analyzer CA2200 warns about this. If you need to add context, wrap the exception: `throw new OrderProcessingException("Failed to process order 42", ex);`, preserving the original as the inner exception. When rethrowing an exception captured earlier, for example from another thread, `ExceptionDispatchInfo.Capture(ex).Throw()` preserves the original stack trace. In most cases, the best option is not catching exceptions you cannot handle.

## Question 010

### Question
What is exception filtering?

### Answer
An exception filter adds a condition to a `catch` clause with `when`: `catch (HttpRequestException ex) when (ex.StatusCode == HttpStatusCode.NotFound)`. The block handles the exception only if the condition is true; otherwise, the runtime continues searching for another handler. Importantly, the filter is evaluated before the stack unwinds, so when the filter returns false, the original stack and local state remain intact for debuggers and crash dumps, unlike catching and rethrowing. Filters enable precise handling, such as retrying only transient database errors identified by error codes. A known trick uses a filter that logs and returns false — `catch (Exception ex) when (Log(ex))` — to record exceptions without catching them. Filters should be fast and must not throw.

## Question 011

### Question
What is a custom exception and when should it be used?

### Answer
A custom exception is a class derived from `Exception`, such as `InsufficientFundsException`, typically with constructors accepting a message and an inner exception, and optional properties carrying context like an account ID. It is useful when callers need to distinguish a specific failure and handle it differently — for example, mapping a domain exception to an HTTP 409 response in a global exception handler — or when the exception carries data that standard exceptions cannot express. Do not create custom exceptions for every error; standard types like `ArgumentException`, `InvalidOperationException`, and `KeyNotFoundException` cover most cases and are familiar to all developers. Name them with the `Exception` suffix, and avoid using exceptions for expected business outcomes that are better modeled as results.

## Question 012

### Question
What is pattern matching with property patterns?

### Answer
Property patterns match an object by the values of its properties, with optional nested patterns: `if (order is { Status: OrderStatus.Paid, Customer.IsVip: true, Total: > 1000 })`. They can be combined with type patterns (`shape is Circle { Radius: > 10 } c`), relational patterns, and logical operators, and C# 10 extended property patterns allow dotted access to nested members. A property pattern also implicitly checks for null, so `{ }` matches any non-null value. They shine in switch expressions for business rules, for example calculating shipping fees based on several properties, replacing nested `if` statements with a flat, readable table of cases. Overly complex patterns can hurt readability, so extracting named methods or variables sometimes remains clearer.

## Question 013

### Question
What is a nullable reference warning?

### Answer
With nullable reference types enabled, the compiler performs flow analysis and reports warnings when code may dereference null or assign null to a non-nullable reference. Typical warnings include CS8602 (dereference of a possibly null reference), CS8618 (non-nullable property not initialized when exiting the constructor), CS8600 and CS8625 (converting null to non-nullable type), and CS8603 (possible null reference return). The analysis tracks null checks, so after `if (name is null) return;` the compiler knows `name` is not null. Warnings are not errors by default, but treating them as errors with `<WarningsAsErrors>nullable</WarningsAsErrors>` makes the feature effective. Attributes like `[NotNullWhen(true)]`, `[MemberNotNull]`, and `[NotNull]` help the analysis understand helper methods.

## Question 014

### Question
What does the null-forgiving operator ! do?

### Answer
The postfix `!` operator, as in `user!.Name`, tells the compiler to suppress nullable warnings for an expression, asserting "I know this is not null". It has no runtime effect: if the value is actually null, a `NullReferenceException` still occurs. Legitimate uses include cases the flow analysis cannot understand, such as values guaranteed by framework initialization, test code setting up known state, or `default!` for properties assigned later by a framework like EF Core or a serializer. Overusing `!` defeats the purpose of nullable reference types, hiding real bugs behind silenced warnings. Better alternatives are restructuring code, using `required` members, adding guard clauses, or applying nullable attributes to helper methods so the analysis works correctly.

## Question 015

### Question
What is covariance in C# generics?

### Answer
Covariance allows using a more derived type argument where a less derived one is expected, preserving the direction of inheritance. Because `IEnumerable<out T>` is declared covariant with the `out` keyword, an `IEnumerable<string>` can be assigned to an `IEnumerable<object>`: code reading objects from the sequence will receive strings, which is safe. Covariance is allowed only when `T` appears in output positions, such as return values, never as method parameters. Other covariant interfaces include `IReadOnlyList<out T>` and `IEnumerable`-based LINQ results, and delegates like `Func<out TResult>`. Variance works only for interfaces and delegates, not classes, and only with reference types: `IEnumerable<int>` cannot be treated as `IEnumerable<object>`, because that would require boxing.

## Question 016

### Question
What is contravariance in C# generics?

### Answer
Contravariance allows using a less derived type argument where a more derived one is expected, reversing the direction of inheritance. It applies when `T` appears only in input positions, declared with `in`. For example, `IComparer<in T>` is contravariant: an `IComparer<object>` that can compare any objects can be used where an `IComparer<string>` is required, because anything it accepts includes strings. Similarly, an `Action<object>` can be assigned to an `Action<string>`. Other examples are `IEqualityComparer<in T>` and `Func<in T, out TResult>` for its parameter types. Contravariance is useful for reusing general handlers, comparers, or validators for more specific types. As with covariance, it works only for interfaces and delegates with reference type arguments.

## Question 017

### Question
What is invariance?

### Answer
A generic type parameter is invariant when neither covariance nor contravariance applies: the type arguments must match exactly. `List<T>` and `IList<T>` are invariant, so a `List<string>` cannot be assigned to a `List<object>`. This restriction prevents real bugs: if it were allowed, code could add an `int` to the `List<object>`, corrupting a list that actually stores strings. Interfaces where `T` appears in both input and output positions, such as `IList<T>` with its indexer getter and `Add` method, must be invariant. Arrays are a historical exception: C# arrays are covariant, so `object[] arr = new string[1]; arr[0] = 42;` compiles but throws `ArrayTypeMismatchException` at runtime, and the runtime checks every array store for this reason.

## Question 018

### Question
What is the difference between IEnumerable<out T> and IList<T>?

### Answer
`IEnumerable<out T>` only allows reading items sequentially, so it can be covariant: an `IEnumerable<Circle>` works where `IEnumerable<Shape>` is expected. `IList<T>` adds indexing, `Count`, and mutation methods like `Add`, `Insert`, and `Remove`, so `T` appears as both input and output, forcing invariance. Beyond variance, they communicate different contracts: a method parameter of type `IEnumerable<T>` says "I will only iterate, possibly once", while `IList<T>` implies random access and potentially modification. Returning `IEnumerable<T>` from a method hides whether data is materialized, which can lead to repeated expensive enumeration. For read-only materialized data, `IReadOnlyList<T>` and `IReadOnlyCollection<T>` are covariant and communicate count and indexing clearly.

## Question 019

### Question
What is an iterator method using yield return?

### Answer
An iterator method returns `IEnumerable<T>` or `IEnumerator<T>` and uses `yield return` to produce elements one at a time, with `yield break` to end early. The compiler generates a state machine class that implements the enumerator, preserving local variables between calls to `MoveNext`. Execution is lazy: nothing runs until enumeration starts, and each element is produced only when requested. This enables processing large or infinite sequences without materializing them, such as reading a huge file line by line, generating Fibonacci numbers, or composing pipeline stages. Since C# 8, async iterators return `IAsyncEnumerable<T>` and can use `await` and `yield return` together, consumed with `await foreach`, which is useful for streaming database results or paginated APIs.

## Question 020

### Question
What are the pitfalls of yield return?

### Answer
Because iterator bodies run lazily, argument validation inside them is deferred until enumeration, so passing null may not throw where callers expect; the fix is a non-iterator wrapper that validates and then calls a private iterator. Each enumeration re-executes the whole body, repeating expensive work or side effects. Resources opened inside the iterator, like files or database readers, are released only when enumeration completes or the enumerator is disposed, which `foreach` does automatically but manual enumeration may forget. Exceptions surface during enumeration, potentially far from the call site. `yield return` cannot appear inside a `try` block with a `catch` clause, and iterators cannot have `ref` or `out` parameters. Captured state can also keep large objects alive longer than expected.

## Question 021

### Question
What is Span<T>?

### Answer
`Span<T>` is a `ref struct` representing a contiguous region of memory — part of an array, a stack-allocated buffer created with `stackalloc`, or native memory — through a pointer and a length, with bounds checking. It lets you slice and process data without copying or allocating: `span.Slice(10, 5)` creates a view of five elements, not a new array. Many .NET APIs accept spans, such as `int.Parse(ReadOnlySpan<char>)`, `Stream.Read(Span<byte>)`, and `MemoryExtensions` methods, enabling high-performance parsing and serialization with zero allocations. Because it is a `ref struct`, it lives only on the stack and has usage restrictions. Spans are the foundation of the performance improvements in modern .NET libraries, Kestrel, and `System.Text.Json`.

## Question 022

### Question
What is ReadOnlySpan<T>?

### Answer
`ReadOnlySpan<T>` is the read-only counterpart of `Span<T>`: a view over contiguous memory that prevents modifying elements. It is especially important for text processing, because strings are immutable and implicitly convert to `ReadOnlySpan<char>`, so `text.AsSpan(0, 5)` creates a substring view without allocating a new string, unlike `Substring`. Parsing methods (`int.Parse`, `DateTime.Parse`), searching (`IndexOf`), trimming, and splitting with `MemoryExtensions.Split` work on spans. Constant byte data can be exposed as `ReadOnlySpan<byte>` properties pointing directly to data embedded in the assembly, with no allocation, and UTF-8 string literals (`"text"u8`) produce `ReadOnlySpan<byte>`. Using read-only spans in APIs signals that the method will not modify the input.

## Question 023

### Question
Why can Span<T> not be stored in a normal class field?

### Answer
`Span<T>` is a `ref struct`, meaning it must always live on the stack. It can point to stack memory allocated with `stackalloc` or contain an interior pointer into the middle of a managed array, which the garbage collector tracks only for stack-based references. If a span could be stored in a class field — which lives on the heap — it could outlive the stack frame it points into, creating dangling references, and it would complicate GC tracking of interior pointers. Therefore, the compiler forbids storing spans in class fields, boxing them, using them as generic type arguments in many contexts, capturing them in lambdas, and historically using them across `await` or `yield` boundaries. `Memory<T>` exists for cases needing heap storage.

## Question 024

### Question
What is Memory<T>?

### Answer
`Memory<T>` represents a contiguous region of memory like `Span<T>`, but it is a regular struct rather than a `ref struct`, so it can be stored in class fields, captured in lambdas, kept across `await` points, and used in asynchronous APIs. It can wrap arrays, strings (as `ReadOnlyMemory<char>`), or custom memory managers, such as pooled buffers from `MemoryPool<T>`. When you need to process the data, you obtain a span through its `.Span` property, ideally in a synchronous section. Asynchronous I/O APIs like `Stream.ReadAsync(Memory<byte>)` and `PipeReader` in `System.IO.Pipelines` use `Memory<T>`. Accessing `.Span` has a small cost, so cache the span within a synchronous loop rather than calling it repeatedly.

## Question 025

### Question
What is the difference between Span<T> and Memory<T>?

### Answer
`Span<T>` is a stack-only `ref struct` that can point to arrays, stack memory, or native memory, offering the fastest access but with restrictions: no heap storage, no lambdas, and limited use with async code. `Memory<T>` is a heap-storable struct that can live in fields and survive `await`, but it cannot wrap stack memory and needs a conversion to `Span<T>` for element access. A common guideline is to use `Span<T>` for synchronous, performance-critical processing methods and `Memory<T>` for asynchronous methods and when the buffer must be stored. APIs often offer both: a synchronous span-based overload and an async memory-based overload. Both avoid copying and allocations compared with arrays and substrings.

## Question 026

### Question
What is a record struct?

### Answer
A `record struct`, introduced in C# 10, combines record features — value-based equality, a readable `ToString`, deconstruction, and `with` expressions — with value-type semantics. A positional `record struct Point(int X, int Y);` generates mutable properties by default, unlike `record class`, whose positional properties are init-only; declaring `readonly record struct` makes it immutable, which is usually preferable. Record structs avoid heap allocations, making them suitable for small value objects such as coordinates, money amounts, or composite dictionary keys. Their generated equality compares fields efficiently without the reflection-based fallback of `ValueType.Equals`, which plain structs use unless overridden. As with any struct, they should stay small, because they are copied on assignment and when passed by value.

## Question 027

### Question
What are init-only properties?

### Answer
Init-only properties, declared with the `init` accessor (`public string Name { get; init; }`), can be set during object construction — in constructors and object initializers — but not afterwards. They combine the readability of object initializers, such as `new Person { Name = "Anna", Age = 30 }`, with immutability after creation, which previously required long constructors with many parameters. Records use them for their positional properties. `with` expressions also use init accessors to create modified copies. Note that init-only enforcement is compile-time only: reflection and some serializers can still set the values. Init-only properties do not guarantee that a value is provided; combine them with `required` when a property must always be initialized.

## Question 028

### Question
What is required member syntax?

### Answer
The `required` modifier, introduced in C# 11, marks properties or fields that callers must set during object initialization: `public required string Email { get; init; }`. Creating the object without setting it, as in `new User { Name = "Anna" }`, is a compile-time error. This solves a long-standing problem with object initializers, where forgetting a property silently left it null, and it works well with nullable reference types, since the compiler knows the property will be initialized. Constructors can be annotated with `[SetsRequiredMembers]` to indicate they set all required members. Serializers such as `System.Text.Json` respect `required` and fail deserialization when a required property is missing from the input, which helps validate external data.

## Question 029

### Question
What is object initializer syntax?

### Answer
Object initializers set accessible properties or fields immediately after construction in a single expression: `var order = new Order { Id = 1, Customer = "Anna", Lines = { line1, line2 } };`. The compiler translates this into a constructor call followed by property assignments on a temporary, assigned to the variable only after all assignments succeed. Nested initializers can configure sub-objects, and collection properties can be populated without replacing them. Combined with `init` and `required` properties, object initializers express immutable object creation clearly. Compared with constructors, they are more readable for many optional properties, but they cannot enforce cross-property invariants on their own; validation belongs in constructors, factory methods, or validation logic.

## Question 030

### Question
What is collection initializer syntax?

### Answer
Collection initializers populate a collection at creation: `var numbers = new List<int> { 1, 2, 3 };` calls `Add` for each element, and dictionaries support `new Dictionary<string, int> { ["a"] = 1, ["b"] = 2 }` using the indexer. They work with any type that implements `IEnumerable` and has an `Add` method. C# 12 introduced collection expressions, a unified syntax for many collection types: `List<int> list = [1, 2, 3];`, `int[] array = [..first, ..second];` with the spread operator, and `Span<int> span = [1, 2, 3];`. Collection expressions let the compiler choose efficient construction strategies, such as preallocating exact capacity or using inline storage. They are now the recommended way to create collections in modern C#.

## Question 031

### Question
What is expression-bodied member syntax?

### Answer
Expression-bodied members use `=>` to define members whose body is a single expression: methods (`public int Square(int x) => x * x;`), read-only properties (`public string FullName => $"{First} {Last}";`), constructors, finalizers, indexers, and property accessors. They reduce boilerplate for simple members and make data-like classes more concise. A frequent confusion is between an expression-bodied property `public DateTime Now => DateTime.UtcNow;`, which is evaluated on every access, and a property initializer `public DateTime Created { get; } = DateTime.UtcNow;`, which is evaluated once at construction. Expression bodies should stay short; long expressions with nested ternaries are less readable than a block body with intermediate variables.

## Question 032

### Question
What is local function?

### Answer
A local function is a method declared inside another method: `int Fib(int n) => n < 2 ? n : Fib(n - 1) + Fib(n - 2);` can be defined within the method that uses it. Local functions keep helper logic close to its only caller without polluting the class with private methods. Unlike lambdas, they support recursion naturally, generic parameters, `ref` and `out` parameters, `yield return`, and they do not require a delegate allocation when called directly. They can capture local variables; marking them `static` prevents accidental captures. A common pattern combines eager argument validation with a lazy iterator or async implementation: the outer method validates arguments immediately, then returns the result of an inner local iterator function.

## Question 033

### Question
What is closure?

### Answer
A closure is a function together with the variables it captures from its surrounding scope. When a lambda or local function uses an outer variable, as in `int threshold = 10; var filter = (int x) => x > threshold;`, the compiler moves `threshold` into a compiler-generated class instance shared by the method and the lambda. The lambda captures the variable itself, not its value at creation, so later changes to `threshold` are visible inside the lambda. This explains classic bugs: in C# 4 and earlier, `foreach` loop variables were shared across iterations, so lambdas created in the loop all saw the last value; C# 5 changed `foreach` semantics, but `for` loop variables are still shared, which still surprises developers capturing loop counters in asynchronous code.

## Question 034

### Question
What allocation risks can closures introduce?

### Answer
Capturing variables forces the compiler to allocate a closure object on the heap, and creating the delegate allocates another object. In hot paths, such as a LINQ query inside a frequently called method, these allocations add garbage collection pressure. Captures can also extend lifetimes: a lambda stored in a long-lived event handler or cache keeps all captured variables — potentially large objects or `this` — alive, causing memory leaks. A subtle issue is that all lambdas in a method share the same closure object, so one long-lived lambda can keep variables captured by another alive. Mitigations include `static` lambdas, which prevent capturing, passing state through parameters (many APIs offer overloads with a state argument), and avoiding LINQ in performance-critical loops.

## Question 035

### Question
What is delegate multicast behavior?

### Answer
Delegates in .NET are multicast: a delegate instance can hold an invocation list of several methods, combined with `+` or `+=` and removed with `-` or `-=`. Invoking the delegate calls each method in the order added. For delegates with return values, such as `Func<int>`, only the last method's result is returned, and the others are discarded, which is rarely what you want. If one handler throws an exception, the remaining handlers are not called. Delegates are immutable: `+=` creates a new delegate instance, which makes it safe to invoke a copied delegate even if another thread modifies the original variable. To call handlers independently or collect results, iterate over `GetInvocationList()`. Events are built on multicast delegates.

## Question 036

### Question
What is event memory leak risk?

### Answer
When an object subscribes to an event, the publisher's delegate holds a strong reference to the subscriber. If the publisher lives longer than the subscriber — for example, a static event, a singleton service, or a long-lived application-level object — the subscriber cannot be garbage collected even after the rest of the application stops using it, as long as it remains subscribed. Typical cases include view models subscribing to global messenger events, UI windows subscribing to application-wide events, and services subscribing to static events like `SystemEvents`. Symptoms are gradually growing memory and handlers executing on "dead" objects, sometimes causing exceptions. Memory profilers such as dotMemory or Visual Studio's diagnostic tools reveal subscribers retained by event handler delegates.

## Question 037

### Question
How do you unsubscribe from events safely?

### Answer
Unsubscribe with `-=` using the same delegate instance that was subscribed. This is a common pitfall: subscribing with a lambda (`publisher.Changed += (s, e) => Update();`) and later trying to unsubscribe with an identical-looking lambda fails, because each lambda expression creates a different delegate. Store the delegate in a field or use a named method instead. Unsubscribe at the end of the subscriber's lifetime, typically in `Dispose`, which makes `IDisposable` a natural fit for subscribers. Patterns that make this safer include returning an `IDisposable` subscription token from subscribe methods, as Reactive Extensions do, so disposing the token removes the handler. Unsubscribing a delegate that was never subscribed is harmless.

## Question 038

### Question
What is weak event pattern conceptually?

### Answer
The weak event pattern allows a publisher to notify subscribers without keeping them alive. Instead of storing strong delegate references, the publisher or an intermediary manager holds `WeakReference` objects to subscribers; when a subscriber is no longer referenced elsewhere, the garbage collector can collect it, and the manager removes the dead entry the next time the event is raised. WPF provides `WeakEventManager` and uses this pattern for data binding to `INotifyPropertyChanged` and collection change notifications. MVVM toolkits, such as CommunityToolkit.Mvvm's `WeakReferenceMessenger`, use weak references for messaging. Costs include extra complexity, overhead for raising events, and nondeterministic cleanup, so explicit unsubscription remains preferable when lifetimes are clear.

## Question 039

### Question
What is equality implementation for custom types?

### Answer
To give a class value-based equality, override `Equals(object)` and `GetHashCode` together, implement `IEquatable<T>` for a strongly typed `Equals(T)`, and optionally overload `==` and `!=` consistently. `Equals` must be reflexive, symmetric, and transitive, return false for null, and equal objects must have equal hash codes; `HashCode.Combine` simplifies hash implementation. Equality should be based on immutable state, since changing values used in hashing breaks dictionaries and hash sets containing the object. For inheritance, check exact type equality (`GetType() == other.GetType()`) to keep symmetry between base and derived instances. Records generate all of this automatically, which is why they are usually preferable for value-like types instead of hand-written implementations.

## Question 040

### Question
What is IEquatable<T>?

### Answer
`IEquatable<T>` defines a strongly typed `bool Equals(T other)` method. Generic collections and LINQ use `EqualityComparer<T>.Default`, which calls `IEquatable<T>.Equals` when implemented, avoiding the overhead of `Equals(object)`: casting, type checks, and for value types, boxing on every comparison. This makes it particularly important for structs used as dictionary keys or in `Contains` and `Distinct` operations. When implementing it, also override `Equals(object)` to delegate to the typed version, and override `GetHashCode` consistently, so all equality paths agree. Records and record structs implement `IEquatable<T>` automatically. For equality that depends on context, such as case-insensitive comparisons, implement a separate `IEqualityComparer<T>` instead.

## Question 041

### Question
What is IComparable<T>?

### Answer
`IComparable<T>` defines `int CompareTo(T other)`, returning a negative number, zero, or a positive number when the current instance is less than, equal to, or greater than the other. It provides a type's natural ordering, used by `List<T>.Sort()`, `Array.Sort`, `SortedSet<T>`, `SortedDictionary<TKey, TValue>`, and LINQ's `Order()`. For example, a `Version` type compares major, minor, and patch numbers in order. The ordering should be consistent with equality: `CompareTo` returning zero should correspond to `Equals` returning true. By convention, any instance compares greater than null. For alternative orderings, such as sorting customers by name or by revenue, use `IComparer<T>` implementations or `OrderBy` with key selectors rather than changing the natural order.

## Question 042

### Question
What is the difference between shallow copy and deep copy?

### Answer
A shallow copy duplicates an object's fields, but for reference-type fields it copies only the references, so the original and the copy share nested objects: modifying a list inside the copy also changes the original's list. `MemberwiseClone()` and record `with` expressions perform shallow copies. A deep copy recursively duplicates nested objects, producing a fully independent graph. Deep copies must handle cycles and shared references, and decide what to do with non-copyable resources like streams. Approaches include hand-written copy constructors or clone methods, which are explicit and fast, or serializing and deserializing, which is simple but slow and limited to serializable types. Immutable objects reduce the need for copying, because sharing them is safe.

## Question 043

### Question
What is defensive copying?

### Answer
Defensive copying means copying data when receiving it from or returning it to callers, so external code cannot modify an object's internal state. For example, a class storing a list passed into its constructor should copy it (`_items = items.ToList();`) because the caller still holds a reference to the original, and a getter should return a read-only view or copy instead of the internal list. A separate, compiler-generated form occurs with structs: when calling a method on a `readonly` field or `in` parameter of a non-readonly struct, the compiler copies the struct to guarantee the method cannot mutate the original, silently costing performance. Declaring `readonly struct` or `readonly` members avoids these hidden copies.

## Question 044

### Question
What is immutability and why is it useful?

### Answer
An immutable object cannot change state after construction; operations that "modify" it return new instances, like `string` and `DateTime`. Immutability eliminates whole classes of bugs: objects can be shared freely between threads without locks, used safely as dictionary keys, cached, and passed to other code without defensive copying, and their invariants only need to be validated once at creation. Reasoning becomes easier because values do not change behind your back. C# supports immutability through `readonly` fields, `init` accessors, records with `with` expressions, `readonly struct`, and `System.Collections.Immutable` collections such as `ImmutableList<T>` and `FrozenDictionary<TKey, TValue>`. The cost is allocating new objects for changes, which is usually acceptable outside hot paths.

## Question 045

### Question
What is thread safety?

### Answer
Code is thread-safe if it behaves correctly when accessed by multiple threads concurrently, without data corruption, lost updates, or invalid states. Problems arise when threads share mutable state: `count++` is a read-modify-write sequence, so two threads incrementing simultaneously can lose an update. Strategies include avoiding shared state, using immutable objects, synchronizing access with locks, using atomic operations from `Interlocked`, and using thread-safe types like `ConcurrentDictionary`. Most .NET types are not thread-safe for concurrent writes; `List<T>` and `Dictionary<TKey, TValue>` can be corrupted by concurrent modification. Documentation usually states thread safety guarantees. In ASP.NET Core, singleton services are accessed by many requests concurrently and must be thread-safe.

## Question 046

### Question
What is lock statement?

### Answer
The `lock` statement ensures that only one thread at a time executes a block of code for a given lock object: `lock (_sync) { _balance += amount; }`. Other threads trying to enter wait until the lock is released, which happens automatically at the end of the block, even when exceptions occur. Traditionally it compiles to `Monitor.Enter` and `Monitor.Exit` in a `try/finally`; `Monitor` also offers `TryEnter` with timeouts and `Wait`/`Pulse` for signaling. Since .NET 9 and C# 13, locking on the dedicated `System.Threading.Lock` type is more efficient. Always lock on a private object, never on `this`, types, or strings, which external code could also lock. Keep locked sections short, and never `await` inside a `lock` — the compiler forbids it.

## Question 047

### Question
What is ReaderWriterLockSlim?

### Answer
`ReaderWriterLockSlim` allows multiple threads to hold a read lock simultaneously while giving exclusive access to a single writer. It suits data that is read frequently and modified rarely, such as an in-memory cache or configuration, where a plain `lock` would serialize all readers unnecessarily. It offers `EnterReadLock`, `EnterWriteLock`, and upgradeable read locks for a thread that may need to upgrade to writing. Usage requires `try/finally` to release locks reliably, and the type implements `IDisposable`. It is more expensive than `lock` for short critical sections, so it only pays off with significant read concurrency and longer read operations. It is thread-affine, so it cannot be used across `await`. Immutable snapshots or concurrent collections are often simpler alternatives.

## Question 048

### Question
What is concurrent collection?

### Answer
Concurrent collections in `System.Collections.Concurrent` are designed for safe use by multiple threads without external locking. They include `ConcurrentDictionary<TKey, TValue>`, `ConcurrentQueue<T>` and `ConcurrentStack<T>` (lock-free FIFO and LIFO structures), `ConcurrentBag<T>` (unordered, optimized for threads that both produce and consume), and `BlockingCollection<T>`, which wraps them with blocking and bounding for producer-consumer scenarios. They provide atomic compound operations such as `TryDequeue`, `TryAdd`, and `GetOrAdd`, which replace racy "check then act" sequences. Enumeration provides snapshot or moment-in-time semantics and does not throw on concurrent modification. For asynchronous producer-consumer pipelines, `System.Threading.Channels` is usually preferable to `BlockingCollection`.

## Question 049

### Question
What is ConcurrentDictionary?

### Answer
`ConcurrentDictionary<TKey, TValue>` is a thread-safe dictionary using fine-grained locking for writes and lock-free reads. It provides atomic methods: `TryAdd`, `TryRemove`, `TryUpdate`, `AddOrUpdate`, and `GetOrAdd`, which are essential because separate `ContainsKey` and `Add` calls would race. A key pitfall is that the value factory passed to `GetOrAdd` or `AddOrUpdate` can run more than once when threads race, although only one result is stored, so factories must be side-effect-free or cheap; wrapping values in `Lazy<T>` ensures single execution for expensive initialization. Operations like `Count` and enumeration may need to acquire all locks and are relatively expensive. For read-mostly data built once, `FrozenDictionary` is faster.

## Question 050

### Question
What is race condition?

### Answer
A race condition occurs when a program's correctness depends on the relative timing of threads or asynchronous operations. Classic examples are lost updates, where two threads read a counter, increment it, and write it back, so one increment disappears, and check-then-act sequences, such as checking whether a dictionary contains a key before adding it, or checking a file's existence before creating it, where another thread or process can act in between. Race conditions are notoriously hard to reproduce because they depend on scheduling, CPU load, and hardware. Solutions include atomic operations (`Interlocked.Increment`), locks around compound operations, concurrent collections with atomic methods, immutability, and designing ownership so only one thread mutates given data.

## Question 051

### Question
What is deadlock?

### Answer
A deadlock occurs when two or more threads wait for each other indefinitely, each holding a resource the other needs. The classic case: thread A locks `_accounts` and then tries to lock `_audit`, while thread B locks `_audit` and then tries to lock `_accounts`. Neither can proceed. In C#, deadlocks also arise from sync-over-async code, where blocking on a task with `.Result` waits for a continuation that needs the blocked thread, and from database transactions acquiring row locks in different orders. Prevention strategies include always acquiring locks in a consistent global order, keeping lock scopes small, never calling external code or raising events while holding a lock, using `Monitor.TryEnter` with timeouts, and avoiding blocking on asynchronous operations.

## Question 052

### Question
What is async locking problem?

### Answer
The `lock` statement cannot contain `await`: the compiler forbids it because `Monitor` locks are thread-affine, and the continuation after `await` may run on a different thread, which could not release a lock owned by the original thread. Yet asynchronous code often needs mutual exclusion, for example to ensure only one request refreshes an access token or writes to a file at a time. Blocking alternatives, such as calling synchronous waits inside async code, waste threads and risk deadlocks. The standard solution is `SemaphoreSlim` with `await semaphore.WaitAsync()` and a `try/finally` that calls `Release()`. Libraries like Nito.AsyncEx provide `AsyncLock` abstractions. Holding async locks across long I/O operations still limits throughput, so keep the protected section minimal.

## Question 053

### Question
What is SemaphoreSlim?

### Answer
`SemaphoreSlim` limits the number of threads or asynchronous operations that can access a resource concurrently. Created with `new SemaphoreSlim(1, 1)`, it acts as an async-compatible mutex; with a higher count, such as `new SemaphoreSlim(10)`, it throttles concurrency, for example limiting parallel HTTP requests to an external API. `WaitAsync()` waits without blocking a thread and accepts timeouts and cancellation tokens, and `Release()` frees a slot. Always release in `finally` to avoid permanently reducing capacity when exceptions occur. Unlike `lock`, it is not reentrant and not thread-affine: any thread can release it, and a method that acquires it and calls itself recursively will deadlock. It is lightweight and works within a single process only.

## Question 054

### Question
What is Task.WhenAll?

### Answer
`Task.WhenAll(tasks)` returns a task that completes when all provided tasks have completed, allowing independent asynchronous operations to run concurrently: `var (user, orders) = (GetUserAsync(id), GetOrdersAsync(id)); await Task.WhenAll(user, orders);` takes as long as the slowest call instead of the sum of both. For `Task<T>`, it returns an array of results in the original order. If any task fails, the returned task faults; awaiting it rethrows only the first exception, while all exceptions remain available through the task's `Exception.InnerExceptions`. All tasks run to completion even if one fails, unless cancelled. Starting thousands of operations at once can overwhelm downstream services, so combine it with throttling or use `Parallel.ForEachAsync` with a degree of parallelism.

## Question 055

### Question
What is Task.WhenAny?

### Answer
`Task.WhenAny(tasks)` returns a task that completes when any of the provided tasks completes, yielding that first completed task. Typical uses include implementing timeouts (`await Task.WhenAny(operation, Task.Delay(timeout))`), racing redundant requests to several servers and using the fastest response, and processing tasks in completion order by repeatedly calling `WhenAny` and removing finished tasks. Important caveats: `WhenAny` never throws for the completed task's failure — you must await the returned task to observe its result or exception — and the remaining tasks keep running, so they should be cancelled through a `CancellationToken` and their exceptions observed. For timeouts, .NET 6 added `task.WaitAsync(timeout, cancellationToken)`, which is simpler and less error-prone.

## Question 056

### Question
What is ValueTask?

### Answer
`ValueTask<T>` is a struct that can wrap either a result directly or a `Task<T>`, avoiding heap allocation when an asynchronous method usually completes synchronously, for example when data is often available in a cache or buffer. High-throughput APIs such as `Stream.ReadAsync(Memory<byte>)`, `Channel` readers, and `IAsyncEnumerator<T>.MoveNextAsync` return `ValueTask` because they are called extremely frequently and often complete immediately. It can also be backed by pooled `IValueTaskSource` objects, eliminating allocations even for asynchronous completion. For most application code, `Task` remains the default, because the allocation savings are negligible compared to I/O costs, and `ValueTask` has strict usage rules that make misuse easy.

## Question 057

### Question
When should ValueTask be avoided?

### Answer
A `ValueTask` must be consumed exactly once: awaiting it twice, awaiting it concurrently from multiple places, or calling `.Result` before completion are all invalid, because the underlying pooled object may already be reused for another operation, leading to corrupted results or exceptions. Therefore, avoid `ValueTask` when callers might store the task, await it multiple times, or combine it with `Task.WhenAll` — convert it with `.AsTask()` first in those cases. Also avoid it for methods that are almost always truly asynchronous, where it brings no benefit but larger struct copies, and in public APIs where simplicity matters more than micro-optimizations. Measure before choosing it, and enable analyzers such as CA2012 to catch misuse.

## Question 058

### Question
What is Task.Run used for?

### Answer
`Task.Run` queues work to the thread pool and returns a task representing it. Its main legitimate use is offloading CPU-bound work from a thread that must stay responsive, such as running a heavy calculation from a WPF or WinForms event handler so the UI does not freeze: `var result = await Task.Run(() => ComputeReport(data));`. In ASP.NET Core, wrapping synchronous work in `Task.Run` usually hurts: the request still waits, but now uses two thread pool threads instead of one, adding overhead without improving scalability. Wrapping blocking I/O in `Task.Run` to make it "async" hides the problem rather than solving it; use true asynchronous APIs instead. Library methods should not use `Task.Run` internally; let callers decide.

## Question 059

### Question
Why should CPU-bound and I/O-bound work be treated differently?

### Answer
I/O-bound work — database queries, HTTP calls, file access — spends most of its time waiting for external devices. With true asynchronous APIs and `await`, no thread is blocked during the wait, so a server can handle thousands of concurrent operations with few threads. CPU-bound work — image processing, calculations, compression — actively uses a CPU core; making it asynchronous does not reduce work, so it is parallelized with `Parallel.For`, PLINQ, or `Task.Run` across cores, limited by the number of processors. Mixing them up causes problems: blocking threads on I/O leads to thread pool starvation, while running heavy CPU work on request threads or UI threads hurts responsiveness. Identifying the bottleneck determines the right tool.

## Question 060

### Question
What is IDisposable pattern?

### Answer
The full dispose pattern is a standard implementation for classes that own resources and may be inherited. It consists of a public `Dispose()` method that calls a `protected virtual void Dispose(bool disposing)` and then `GC.SuppressFinalize(this)`, and optionally a finalizer that calls `Dispose(false)`. The `disposing` parameter distinguishes explicit disposal, where managed disposable fields should also be disposed, from finalization, where only unmanaged resources may be released because other managed objects may already be finalized. A `_disposed` flag makes repeated calls safe and lets methods throw `ObjectDisposedException`. Most classes only wrap other disposable objects and need just a simple `Dispose`; sealed classes do not need the virtual method. Unmanaged handles should be wrapped in `SafeHandle`.

## Question 061

### Question
What is IAsyncDisposable?

### Answer
`IAsyncDisposable` defines `ValueTask DisposeAsync()` for resources whose cleanup involves asynchronous work, such as flushing buffered data to a network stream, closing a database connection gracefully, or completing a channel. It is consumed with `await using`, for example `await using var connection = new SqlConnection(cs);`, which calls `DisposeAsync` at the end of the scope even when exceptions occur. Implementing it avoids blocking threads during disposal, which would otherwise happen if a synchronous `Dispose` had to wait for I/O. Classes often implement both interfaces so they can be used in synchronous and asynchronous contexts. ASP.NET Core's dependency injection container calls `DisposeAsync` on scoped services that implement it at the end of a request.

## Question 062

### Question
What is finalizer?

### Answer
A finalizer, declared with destructor syntax `~ResourceHolder()`, is a method the garbage collector calls before reclaiming an object, as a last chance to release unmanaged resources such as raw OS handles or native memory that would otherwise leak if `Dispose` was never called. Finalizers run on a dedicated finalizer thread at an unpredictable time, possibly long after the object became unreachable, or not at all if the process terminates abruptly. They must not access other finalizable managed objects, which may already be finalized, and must not throw. In modern .NET, you rarely write finalizers: wrapping handles in `SafeHandle` subclasses provides reliable finalization, and classes that only own managed objects should never declare one.

## Question 063

### Question
Why are finalizers expensive?

### Answer
Objects with finalizers are registered in a finalization queue at allocation, which costs time. When such an object becomes unreachable, the garbage collector cannot reclaim it immediately; it moves it to the f-reachable queue for the finalizer thread, which keeps the object — and everything it references — alive for at least one more collection, often promoting it to an older generation where collections are rarer and costlier. A single finalizer thread processes all finalizers, so slow or blocking finalizers delay others and can cause memory buildup. This is why `Dispose` calls `GC.SuppressFinalize(this)`: after deterministic cleanup, it removes the object from finalization, allowing normal fast collection.

## Question 064

### Question
What is GC generation?

### Answer
The .NET garbage collector divides the managed heap into generations based on the observation that most objects die young. New objects are allocated in generation 0, which is small and collected frequently and quickly. Objects surviving a gen 0 collection are promoted to generation 1, a buffer between short- and long-lived objects, and survivors of gen 1 move to generation 2, which holds long-lived objects such as caches, singletons, and static data and is collected least often. A gen 2 collection, a "full GC", examines the whole heap and is the most expensive. Healthy applications have many cheap gen 0 collections and few gen 2 collections; frequent gen 2 collections indicate objects living just long enough to be promoted, a pattern called mid-life crisis.

## Question 065

### Question
What is Large Object Heap?

### Answer
The Large Object Heap stores objects of 85,000 bytes or more, typically large arrays, buffers, and big strings. LOH objects are logically part of generation 2, so they are only collected during full garbage collections. Historically the LOH was not compacted, because copying large objects is expensive, which could cause fragmentation and out-of-memory errors despite free space; compaction can be requested with `GCSettings.LargeObjectHeapCompactionMode`. Frequently allocating temporary large buffers, such as reading files into byte arrays repeatedly, triggers expensive gen 2 collections. Mitigations include reusing buffers with `ArrayPool<T>.Shared`, streaming data instead of loading it entirely, and using `RecyclableMemoryStream`. .NET 5 also introduced the Pinned Object Heap for pinned buffers.

## Question 066

### Question
What is allocation pressure?

### Answer
Allocation pressure is the rate at which an application allocates memory on the managed heap. Every allocation brings the next garbage collection closer, and collections consume CPU and may pause application threads, so high allocation rates increase latency and reduce throughput even if each object is short-lived. Common sources include string concatenation and formatting in loops, LINQ and closures in hot paths, boxing, `params` arrays, temporary collections, and large buffers. Tools to measure it include BenchmarkDotNet's `[MemoryDiagnoser]`, `dotnet-counters` showing allocation rate and GC counts, and profilers like dotMemory and PerfView. Reduction techniques include `Span<T>`, `ArrayPool<T>`, `StringBuilder`, struct types, caching, and static lambdas. Optimize only measured hot paths.

## Question 067

### Question
What is boxing in generic code?

### Answer
Generics avoid boxing when type parameters are used directly, but boxing can still sneak in. Calling interface methods on a value type through an interface-typed variable boxes it, as does converting a generic `T` to `object` or a non-generic interface. Calling `Equals(object)` or `GetHashCode` on structs that do not override them boxes and uses slow reflection-based comparisons. `EqualityComparer<T>.Default` avoids boxing for types implementing `IEquatable<T>`. A constrained generic method, such as `void Process<T>(T item) where T : IComparable<T>`, calls interface methods on value types without boxing, because the JIT generates specialized code per value type. Detect boxing with allocation profilers or analyzers that flag hidden allocations.

## Question 068

### Question
How can LINQ cause hidden allocations?

### Answer
Each LINQ operator typically allocates an iterator object, lambdas that capture variables allocate closures and delegates, and enumerating through `IEnumerable<T>` interfaces may box struct enumerators of collections like `List<T>`. Operators such as `ToList`, `ToArray`, `OrderBy`, and `GroupBy` allocate buffers, and `Concat` or `SelectMany` chains add layers. In a method called millions of times, these allocations add up to significant GC pressure. .NET has optimized LINQ heavily in recent versions, adding fast paths for arrays and lists, but costs remain in hot loops. Alternatives include plain `for` and `foreach` loops, `Span<T>`-based processing, `static` lambdas, precomputed results, and avoiding repeated `ToList()` calls. For typical business code, LINQ's readability usually outweighs the cost.

## Question 069

### Question
What is reflection?

### Answer
Reflection lets code inspect and manipulate types at runtime through `System.Reflection`: obtaining a `Type` with `typeof(T)` or `obj.GetType()`, enumerating properties, methods, and attributes, reading and writing members dynamically, creating instances with `Activator.CreateInstance`, and invoking methods by name. It works because assemblies contain rich metadata about every type. Reflection is significantly slower than direct calls, bypasses compile-time checks so renaming a member can break code silently, and can access private members, which breaks encapsulation. It is also problematic for trimming and Native AOT, because the linker cannot know which members will be accessed dynamically. Caching `PropertyInfo` objects or compiling expression trees and delegates mitigates the performance cost.

## Question 070

### Question
When is reflection useful?

### Answer
Reflection powers many frameworks: dependency injection containers discover constructors, serializers map properties to JSON fields, ORMs like Entity Framework map classes to tables, test frameworks find methods marked `[Fact]`, ASP.NET Core discovers controllers and binds models, and plugin systems load types from assemblies at runtime. In application code, it is useful for generic tooling such as mapping, validation by attributes, or diagnostics. Because of its costs and fragility, modern .NET increasingly replaces reflection with source generators, which produce the same code at compile time — for example `System.Text.Json` source generation, logging source generators, and compile-time DI containers. Prefer compile-time approaches when performance, trimming, or AOT compatibility matter.

## Question 071

### Question
What are attributes?

### Answer
Attributes attach declarative metadata to code elements — assemblies, types, methods, properties, parameters — using square brackets, such as `[Obsolete("Use NewMethod")]`, `[Required]`, `[JsonPropertyName("id")]`, or `[HttpGet("{id}")]`. They are classes deriving from `System.Attribute` and are stored in assembly metadata. Attributes do nothing by themselves; they are read by the compiler (`[Obsolete]`, nullable attributes), by analyzers and source generators at compile time, or by frameworks via reflection at runtime, which then change behavior. Custom attributes are created by deriving from `Attribute` and specifying targets with `[AttributeUsage]`. They enable declarative programming, such as validation rules on models, but logic spread across attributes can be harder to discover and test than explicit code.

## Question 072

### Question
What is source generator?

### Answer
A source generator is a compiler extension that runs during compilation, inspects the code being compiled, and adds new C# source files to the compilation. Incremental generators, implementing `IIncrementalGenerator`, cache intermediate results so they run efficiently in the IDE as you type. Typical generators create serialization code (`System.Text.Json`), high-performance logging methods (`[LoggerMessage]`), regular expressions (`[GeneratedRegex]`), `INotifyPropertyChanged` implementations in MVVM toolkits, mapping code (Mapperly), and P/Invoke marshalling (`[LibraryImport]`). They replace runtime reflection with compile-time code, improving startup, performance, and Native AOT compatibility. Generators can only add code, not modify existing code, which is why generated features rely on `partial` types and members.

## Question 073

### Question
What is analyzer?

### Answer
A Roslyn analyzer is a compiler extension that inspects code during compilation and in the IDE, reporting diagnostics — warnings, errors, or suggestions — and often offering automatic code fixes. The .NET SDK includes code analysis rules (CA rules) for correctness, performance, security, and design, configurable via `AnalysisLevel` and `.editorconfig`. Third-party analyzers include StyleCop for style, xUnit analyzers for test correctness, and libraries that ship analyzers alongside their APIs to catch misuse. Analyzers enforce team conventions automatically and catch bugs like missing `ConfigureAwait`, disposable objects not disposed, or incorrect string comparisons. Rules' severity can be configured per project, and treating important warnings as errors in CI keeps the codebase consistent.

## Question 074

### Question
What is assembly binding?

### Answer
Assembly binding is the process by which the runtime locates and loads the assemblies an application references. In .NET Framework, binding used the application directory, the Global Assembly Cache, and configuration files, and version mismatches required binding redirects in `app.config` or `web.config` — a frequent source of `FileLoadException` errors. Modern .NET resolves dependencies using the `.deps.json` file generated at build time, the application directory, and shared framework directories, with `AssemblyLoadContext` allowing isolated loading, for example for plugins with conflicting dependency versions. Binding problems typically appear as `FileNotFoundException` or `FileLoadException` at runtime when a type from a missing or mismatched assembly is first used.

## Question 075

### Question
What is strong naming?

### Answer
Strong naming signs an assembly with a public/private key pair, giving it a unique identity consisting of name, version, culture, and public key token. In .NET Framework, strong names were required for installing assemblies into the Global Assembly Cache, and strongly named assemblies could only reference other strongly named assemblies, while the runtime enforced exact version binding. Strong naming is not a security feature: it does not prove the publisher's identity, which is the role of Authenticode code signing. In modern .NET, the runtime ignores strong-name signatures for binding, so they matter mainly for libraries that must support .NET Framework consumers. Many open-source libraries still strong-name for compatibility, often publishing the key.

## Question 076

### Question
What is versioning issue with public APIs?

### Answer
Once a library is published, consumers depend on its public surface, so changes can break them. Source-breaking changes require consumers to modify code to compile, such as renaming a method or adding a parameter. Binary-breaking changes cause failures in already compiled consumers without recompilation, such as changing a method's signature, adding a member to an interface (without a default implementation), changing a field to a property, changing `const` values, or modifying default parameter values, which are baked into callers. Behavioral changes break expectations without compile errors. Mitigations include minimizing public surface with `internal`, adding overloads instead of changing signatures, marking old APIs `[Obsolete]` before removal, semantic versioning, and API compatibility tools like package validation in the SDK.

## Question 077

### Question
What is NuGet transitive dependency?

### Answer
A transitive dependency is a package your project uses indirectly because one of your direct dependencies references it. For example, referencing a logging library may bring in `Microsoft.Extensions.Logging.Abstractions` automatically. NuGet resolves the dependency graph using the lowest applicable version rule: it picks the lowest version satisfying all constraints. Problems include version conflicts, where two libraries require incompatible versions; downgrade warnings (NU1605); and vulnerabilities in transitive packages you never added explicitly. Tools such as `dotnet list package --include-transitive` and `--vulnerable`, NuGet Audit, and Central Package Management with transitive pinning help manage them. Lock files (`packages.lock.json`) ensure reproducible restores across machines and CI.

## Question 078

### Question
What is semantic versioning?

### Answer
Semantic versioning (SemVer) uses version numbers in the form MAJOR.MINOR.PATCH, such as 3.2.1. Incrementing PATCH signals backward-compatible bug fixes, MINOR signals backward-compatible new functionality, and MAJOR signals breaking changes. Pre-release versions add suffixes like `4.0.0-beta.1`. Consumers can safely update patch and minor versions, while major updates may require code changes. NuGet supports SemVer 2.0 and version ranges in dependencies. The convention only works if maintainers classify changes honestly, including subtle binary breaks. In .NET, assembly version, file version, and package version can differ; many libraries keep `AssemblyVersion` stable within a major version to reduce binding issues for .NET Framework consumers.

## Question 079

### Question
What is logging level?

### Answer
Log levels classify messages by severity and verbosity. In Microsoft.Extensions.Logging, they are `Trace` (most detailed, possibly sensitive, disabled in production), `Debug` (diagnostic information for development), `Information` (normal application flow, such as a request processed or an order placed), `Warning` (unexpected situations that do not stop the application, like retries or slow responses), `Error` (failures of the current operation), `Critical` (failures requiring immediate attention, such as data loss or crashes), and `None`. Minimum levels are configured per category in `appsettings.json`, for example `"Microsoft.AspNetCore": "Warning"` to reduce framework noise. Choosing levels consistently matters: logging every request as `Warning` makes alerts useless, while hiding errors at `Debug` makes incidents invisible.

## Question 080

### Question
What is structured logging?

### Answer
Structured logging records log events as data with named properties rather than as flat text. With a message template such as `logger.LogInformation("Order {OrderId} shipped to {Country}", orderId, country);`, the values are stored as separate fields, so log systems like Seq, Elasticsearch, Application Insights, or Grafana Loki can filter and aggregate by `OrderId` or `Country` directly. Using string interpolation instead (`$"Order {orderId}..."`) destroys this structure, creates allocations even when the level is disabled, and prevents template-based grouping; analyzers warn about it. Scopes add contextual properties, such as a correlation ID, to all logs within an operation. Libraries like Serilog popularized the approach, and source-generated `[LoggerMessage]` methods make it fast.

## Question 081

### Question
What should not be logged?

### Answer
Never log secrets — passwords, API keys, access tokens, connection strings, private keys, or session cookies — because logs are widely accessible, copied to many systems, and retained long-term, turning them into a security breach source. Avoid logging personal data such as full names, email addresses, addresses, health information, or payment card data unless necessary and permitted, since GDPR and PCI DSS apply to logs too; mask or hash identifiers where possible. Avoid logging entire request or response bodies indiscriminately, which may contain both secrets and personal data. Also avoid excessive volume in hot paths, which costs money and performance. Use redaction features such as `Microsoft.Extensions.Compliance.Redaction` and review log output as part of code review.

## Question 082

### Question
What is options pattern in ASP.NET Core?

### Answer
The options pattern binds configuration sections to strongly typed classes. You define a class such as `SmtpOptions { public string Host { get; set; } public int Port { get; set; } }`, register it with `builder.Services.AddOptions<SmtpOptions>().BindConfiguration("Smtp").ValidateDataAnnotations().ValidateOnStart();`, and inject it into services. Three interfaces exist: `IOptions<T>` (singleton, read once), `IOptionsSnapshot<T>` (scoped, recomputed per request, reflecting configuration changes), and `IOptionsMonitor<T>` (singleton with change notifications, usable in singletons). Benefits include type safety, validation at startup so misconfiguration fails fast instead of at first use, separation of concerns, and easy testing with `Options.Create(new SmtpOptions { ... })`.

## Question 083

### Question
What is named options?

### Answer
Named options allow multiple configurations of the same options type, distinguished by name. For example, an application calling two payment providers can register `services.Configure<ApiClientOptions>("Stripe", config.GetSection("Stripe"))` and `services.Configure<ApiClientOptions>("PayPal", config.GetSection("PayPal"))`, then retrieve them with `IOptionsMonitor<ApiClientOptions>.Get("Stripe")` or `IOptionsSnapshot<T>.Get(name)`. `IOptions<T>` only supports the default, unnamed instance. ASP.NET Core uses named options internally, for example for authentication schemes, where each scheme's options are stored under its name, and for named `HttpClient` configurations. Named options avoid creating near-duplicate options classes and support configuring several instances of the same component.

## Question 084

### Question
What is hosted service?

### Answer
A hosted service implements `IHostedService`, with `StartAsync` and `StopAsync` methods called by the .NET Generic Host when the application starts and shuts down. It runs background work alongside a web application or as the core of a worker service, such as processing queue messages, running scheduled cleanups, or warming caches. Most implementations derive from `BackgroundService`, an abstract base class that implements `IHostedService` and requires overriding `ExecuteAsync(CancellationToken stoppingToken)`, which typically contains a loop that runs until the token signals shutdown. Hosted services are registered as singletons with `AddHostedService<T>()`, so they must create scopes to use scoped services like `DbContext`. Unhandled exceptions in `ExecuteAsync` stop the host by default since .NET 6.

## Question 085

### Question
What is health check?

### Answer
Health checks expose an endpoint that reports whether an application and its dependencies are working. ASP.NET Core provides `builder.Services.AddHealthChecks()` with checks for databases, caches, message brokers, and custom logic, mapped with `app.MapHealthChecks("/health")`. Results are Healthy, Degraded, or Unhealthy. Orchestrators like Kubernetes and load balancers use them to decide whether to route traffic or restart containers. Separating liveness checks (is the process alive and not deadlocked?) from readiness checks (can it serve traffic now, for example after warming up?) avoids restarting healthy instances when a shared dependency is down, which could cause cascading failures. Health endpoints should be fast, avoid exposing sensitive details publicly, and be monitored.

## Question 086

### Question
What is minimal API?

### Answer
Minimal APIs, introduced in .NET 6, define HTTP endpoints with lambdas or methods directly in `Program.cs` or extension methods, without controllers: `app.MapGet("/orders/{id}", async (int id, IOrderService service) => await service.GetAsync(id) is { } order ? Results.Ok(order) : Results.NotFound());`. Parameters are bound from routes, query strings, headers, the body, and dependency injection automatically. They have less ceremony and slightly better performance than controllers, and support route groups (`MapGroup`), endpoint filters for cross-cutting logic, typed results (`Results<Ok<Order>, NotFound>`) for accurate OpenAPI documentation, validation, and Native AOT through source-generated request delegates. For larger applications, endpoints are organized into separate files or modules to keep `Program.cs` manageable.

## Question 087

### Question
What is controller-based API?

### Answer
Controller-based APIs organize endpoints as action methods in classes deriving from `ControllerBase`, typically annotated with `[ApiController]` and routing attributes: `[Route("api/orders")] public class OrdersController : ControllerBase { [HttpGet("{id}")] public async Task<ActionResult<Order>> Get(int id) {...} }`. `[ApiController]` enables conventions such as automatic model validation responses (400 with problem details), binding source inference, and required attribute routing. Controllers support filters for authorization, exceptions, and actions, model binding, content negotiation, and API versioning libraries. They provide structure familiar to many teams and suit large APIs with many related endpoints. Minimal APIs and controllers can coexist in the same application, so teams can choose per area.

## Question 088

### Question
What is model binding?

### Answer
Model binding maps data from HTTP requests to action or handler parameters. Sources include route values (`{id}`), query strings, headers, form fields, and the request body, which is deserialized from JSON by default. Attributes such as `[FromRoute]`, `[FromQuery]`, `[FromBody]`, `[FromHeader]`, `[FromForm]`, and `[FromServices]` specify sources explicitly; `[ApiController]` and minimal APIs infer them by convention — complex types from the body, simple types from route or query. Binding failures, such as invalid numbers, are recorded in `ModelState`. A security concern is over-posting: binding directly to entity classes allows clients to set properties like `IsAdmin`; use dedicated request DTOs containing only allowed fields.

## Question 089

### Question
What is validation?

### Answer
Validation ensures incoming data meets requirements before processing. In ASP.NET Core, Data Annotations such as `[Required]`, `[StringLength(100)]`, `[Range(1, 100)]`, and `[EmailAddress]` on DTO properties are checked during model binding; with `[ApiController]`, invalid requests automatically return 400 responses with problem details. .NET 10 added built-in validation support for minimal APIs. FluentValidation is a popular library for complex rules with a fluent syntax, conditional logic, and better testability. Input validation protects business logic from invalid data but does not replace domain invariants enforced in entities or database constraints. Validation should happen at system boundaries, return clear error messages to clients, and never trust client-side validation alone.

## Question 090

### Question
What is middleware ordering?

### Answer
Middleware executes in the order it is added in `Program.cs` for requests, and in reverse order for responses. Order affects correctness and security. A typical sequence is: exception handling first, so it catches errors from everything after; HSTS and HTTPS redirection; static files, which can short-circuit before authentication for public assets; routing; CORS; authentication, which identifies the user; authorization, which checks permissions and therefore must come after authentication; rate limiting; and finally endpoints. Placing `UseAuthorization` before `UseAuthentication` means authorization runs without a user, and putting the exception handler late means earlier errors are not handled consistently. Endpoint-specific behavior can also be applied through endpoint metadata instead of global middleware.

## Question 091

### Question
What is authentication versus authorization?

### Answer
Authentication answers "who are you?": it verifies identity through credentials such as passwords, cookies, JWT bearer tokens, API keys, or external identity providers using OpenID Connect, and produces a `ClaimsPrincipal` containing the user's claims. Authorization answers "what are you allowed to do?": it checks whether the authenticated user may perform an action, using roles (`[Authorize(Roles = "Admin")]`), policies based on claims or custom requirements, or resource-based checks, such as whether a user owns the order they try to edit. Failing authentication typically returns HTTP 401 Unauthorized, while failing authorization returns 403 Forbidden. In ASP.NET Core, they are separate middleware and services, and authentication must run first.

## Question 092

### Question
What is JWT?

### Answer
A JSON Web Token is a compact, URL-safe token consisting of three Base64URL-encoded parts: a header specifying the signing algorithm, a payload with claims — subject, issuer, audience, expiration, roles — and a signature. Servers validate the signature with a secret or public key, so they can trust the claims without a database lookup, which suits stateless APIs and distributed systems. In ASP.NET Core, `AddAuthentication().AddJwtBearer()` validates tokens issued by identity providers like Entra ID, Auth0, or Keycloak. JWTs are signed but not encrypted, so the payload is readable by anyone and must not contain secrets. Tokens cannot easily be revoked before expiry, so access tokens should be short-lived and paired with refresh tokens.

## Question 093

### Question
What is CORS?

### Answer
Cross-Origin Resource Sharing is a browser security mechanism controlling whether JavaScript running on one origin, such as `https://app.example.com`, may call an API on another origin. Browsers enforce the same-origin policy by default; servers relax it by returning headers like `Access-Control-Allow-Origin`, and for non-simple requests, browsers first send a preflight `OPTIONS` request. In ASP.NET Core, policies are configured with `builder.Services.AddCors(...)` and `app.UseCors(...)`, specifying allowed origins, methods, and headers. CORS protects users' browsers, not the server: tools like curl ignore it, so it is not an authorization mechanism. Allowing any origin together with credentials is forbidden by browsers and dangerous; list specific trusted origins instead.

## Question 094

### Question
What is rate limiting?

### Answer
Rate limiting restricts how many requests a client can make within a time period, protecting services from abuse, brute-force attacks, and overload, and ensuring fair usage among clients. ASP.NET Core includes rate limiting middleware since .NET 7 with algorithms such as fixed window, sliding window, token bucket, and concurrency limiters, configured with `builder.Services.AddRateLimiter(...)` and applied globally or per endpoint with `RequireRateLimiting("policy")`. Limits can be partitioned by user, API key, or IP address. Rejected requests typically receive HTTP 429 Too Many Requests, ideally with a `Retry-After` header. In multi-instance deployments, in-memory limits apply per instance, so global limits require a distributed store or an API gateway.

## Question 095

### Question
What is Entity Framework Core?

### Answer
Entity Framework Core is Microsoft's object-relational mapper for .NET. It maps C# classes to database tables, translates LINQ queries into SQL, tracks changes to loaded entities, and saves them with `SaveChanges`. It supports SQL Server, PostgreSQL, SQLite, MySQL, Cosmos DB, and others through providers. Models are configured by conventions, data annotations, or the fluent API in `OnModelCreating`. Features include migrations, relationships with navigation properties, eager and explicit loading, owned types, value conversions, global query filters, interceptors, compiled queries, and bulk operations like `ExecuteUpdate` and `ExecuteDelete`. EF Core boosts productivity, but developers still need to understand the generated SQL, indexes, and transactions to avoid performance problems.

## Question 096

### Question
What is DbContext lifetime?

### Answer
A `DbContext` represents a unit of work and a session with the database. It is lightweight to create, not thread-safe, and accumulates tracked entities over time, so it should be short-lived. In ASP.NET Core, `AddDbContext` registers it as scoped, giving one instance per request shared by all services in that request. Using a `DbContext` from a singleton captures it for the application's lifetime, leading to concurrency exceptions, memory growth, and stale data. Running parallel queries on the same context throws "A second operation was started on this context". For background services, Blazor Server, or parallel work, use `IDbContextFactory<T>` to create contexts explicitly per unit of work, and dispose them. `AddDbContextPool` reuses instances for performance.

## Question 097

### Question
What is migration?

### Answer
An EF Core migration is a versioned code file describing schema changes derived from the model, created with `dotnet ef migrations add AddOrderStatus`. Each migration has `Up` and `Down` methods, and a model snapshot tracks the current schema state. Migrations are applied with `dotnet ef database update`, at application startup with `Database.Migrate()` (risky with multiple instances), or preferably by generating idempotent SQL scripts or migration bundles executed in deployment pipelines, which allows review and controlled execution. Generated migrations should be reviewed: renames may appear as drop-and-add, losing data, and operations on large tables may lock them. Migrations are committed to source control alongside the code that depends on the schema.

## Question 098

### Question
What is tracking versus no-tracking query?

### Answer
By default, EF Core tracks entities returned by queries: the change tracker stores a snapshot of each entity's original values and ensures identity resolution, so each database row maps to a single instance. On `SaveChanges`, it detects modifications and generates updates. Tracking costs memory and CPU, which is wasted for read-only scenarios such as API responses or reports. No-tracking queries, enabled with `.AsNoTracking()` per query or globally with `QueryTrackingBehavior.NoTracking`, skip this work and are faster. `AsNoTrackingWithIdentityResolution()` avoids tracking but still deduplicates instances within a query. Projections with `Select` into DTOs are not tracked either, and often perform best because they load only required columns.

## Question 099

### Question
What is N+1 query problem?

### Answer
The N+1 problem occurs when code executes one query to load a list of N entities and then one additional query per entity to load related data, for example iterating over 100 orders and accessing `order.Customer`, triggering 100 separate queries through lazy loading. Each query adds a database round trip, so latency grows linearly and the database is flooded with small queries. It often goes unnoticed in development with small datasets. Solutions in EF Core include eager loading with `Include`, projections with `Select` that fetch related fields in one query, split queries for multiple collections, and batch loading related data with `Contains`. Detect it by logging SQL, counting queries per request, or using profilers.

## Question 100

### Question
What should a Junior+ C# developer be able to debug independently?

### Answer
A Junior+ developer should independently diagnose common runtime exceptions — `NullReferenceException`, `InvalidOperationException` from modified collections, `ObjectDisposedException` from disposed contexts, and invalid casts — by reading stack traces and inner exceptions and reproducing issues with the debugger, using conditional breakpoints, watches, and the call stack. They should debug async code, recognizing deadlocks from blocking calls, unobserved task exceptions, and missing awaits. They should investigate failed API requests using logs, HTTP status codes, and model binding or validation errors, and analyze EF Core problems by inspecting generated SQL, tracking behavior, and N+1 patterns. They should handle configuration and dependency injection errors, such as lifetime mismatches, and know when to escalate.
