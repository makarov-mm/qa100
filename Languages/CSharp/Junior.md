# C# Junior Interview Questions

Question-answer interview preparation file for C# at Junior level.

## Question 001

### Question
What is C#?

### Answer
C# is a modern, statically typed, object-oriented programming language developed by Microsoft. It runs primarily on the .NET platform and is used for backend services, desktop applications, games, mobile apps, cloud applications, and tooling. Beyond classic OOP, it supports generics, functional features such as lambdas and LINQ, pattern matching, records, and first-class asynchronous programming with `async`/`await`. The language evolves yearly together with .NET: C# 12 shipped with .NET 8, C# 13 with .NET 9, and C# 14 with .NET 10. Its static typing catches many errors at compile time, while the runtime provides memory safety through garbage collection. Popular uses include ASP.NET Core web APIs, Unity games, WPF and WinForms desktop applications, and Azure services.

## Question 002

### Question
What is .NET?

### Answer
.NET is a development platform that includes a runtime, base class libraries, SDK tools, language compilers, and application frameworks. C# is one of the main languages used with .NET, alongside F# and Visual Basic. Historically there were several implementations: the Windows-only .NET Framework (ending with 4.8.x), the cross-platform .NET Core, and Mono/Xamarin. Since .NET 5 they were unified into a single cross-platform ".NET" running on Windows, Linux, and macOS. Even-numbered versions, such as .NET 8 and .NET 10, are Long-Term Support releases with three years of support, while odd-numbered versions receive shorter Standard-Term Support. Legacy applications often still run on .NET Framework, so knowing the difference matters when maintaining older systems.

## Question 003

### Question
What is the CLR?

### Answer
The Common Language Runtime is the execution engine for .NET applications. It manages memory, loads assemblies, verifies code, performs JIT compilation, handles exceptions, and provides services such as garbage collection. When a C# program runs, the CLR loads the compiled Intermediate Language, compiles methods to native machine code on first use, and manages threads and type safety. Because all .NET languages compile to the same IL and run on the CLR, components written in different languages can interoperate. In modern .NET, the runtime is called CoreCLR. Features such as tiered compilation, which first compiles methods quickly and later re-optimizes frequently used ones, are runtime decisions that improve both startup time and steady-state performance.

## Question 004

### Question
What is managed code?

### Answer
Managed code is code executed under the control of the CLR. The runtime manages memory, type safety, exception handling, and other execution services. In practice, this means you allocate objects with `new` and never free them manually; the garbage collector reclaims them when they are no longer referenced. Array accesses are bounds-checked, and invalid casts throw exceptions instead of corrupting memory. Unmanaged code, such as native C or C++ libraries and operating system APIs, runs outside these guarantees. C# can call unmanaged code through P/Invoke and COM interop, and it allows `unsafe` blocks with pointers for performance-critical scenarios, but such code loses some safety guarantees and must be written carefully.

## Question 005

### Question
What is the difference between value types and reference types?

### Answer
Value types usually store their data directly and are commonly allocated inline or on the stack depending on context. Reference types store a reference to an object, usually on the managed heap. Structs, enums, and primitive numeric types are value types; classes, strings, arrays, and delegates are reference types. The key behavioral difference is copying: assigning a value type copies its contents, so changing the copy does not affect the original, while assigning a reference type copies only the reference, so both variables point to the same object. A common misconception is that value types always live on the stack; a value-type field inside a class lives on the heap as part of that object. Value types cannot be null unless declared as `Nullable<T>`.

## Question 006

### Question
What is a class?

### Answer
A class is a reference type that defines data and behavior through fields, properties, methods, constructors, events, and nested types. Instances of classes are objects, created with `new`. Classes support encapsulation through access modifiers, inheritance from a single base class, implementation of multiple interfaces, and polymorphism through virtual methods. Special forms include `abstract` classes, which cannot be instantiated and serve as base classes; `sealed` classes, which cannot be inherited; and `static` classes, which contain only static members and cannot be instantiated, such as `Math`. A well-designed class has a single clear responsibility, keeps its state private, and exposes a minimal public API that maintains its invariants.

## Question 007

### Question
What is an object?

### Answer
An object is an instance of a type, usually a class. It contains state and exposes behavior defined by its type. Creating an object with `new Customer("Anna")` allocates memory on the managed heap, runs the constructor, and returns a reference. Each object has identity: two objects with identical data are still different objects, so `ReferenceEquals` returns false unless both variables refer to the same instance. In .NET, every type ultimately derives from `System.Object`, which provides methods such as `ToString`, `Equals`, `GetHashCode`, and `GetType`. Objects live until no references to them remain, after which the garbage collector may reclaim their memory at an unspecified time.

## Question 008

### Question
What is a struct?

### Answer
A struct is a value type. It is useful for small, immutable data-like values, such as coordinates, colors, money amounts, or time spans; `DateTime`, `Guid`, and `int` are structs in the base library. Structs should generally be kept small because copying them copies their contents, and they are copied on assignment, when passed by value, and when returned from methods. Mutable structs are a classic source of bugs: modifying a copy, such as an element returned from a list indexer, silently leaves the original unchanged. Declaring `readonly struct` enforces immutability and helps the compiler avoid defensive copies. Structs avoid heap allocations, which can improve performance in hot paths, but boxing them to `object` or interfaces reintroduces allocations.

## Question 009

### Question
What is an enum?

### Answer
An enum defines a named set of integral constants. It improves readability when a variable can take one of a known set of values, such as `enum OrderStatus { Pending, Paid, Shipped }`. By default, the underlying type is `int` and values start at 0, but both can be specified explicitly. Enums are not type-safe ranges: any integer can be cast to an enum, so `(OrderStatus)42` is valid at runtime, and code should validate values from external input, for example with `Enum.IsDefined`. The `[Flags]` attribute marks enums whose values are combined with bitwise operators, such as file permissions. When persisting enums, consider storing names rather than numbers, or never reordering values, because renumbering silently corrupts stored data.

## Question 010

### Question
What is a namespace?

### Answer
A namespace organizes types and helps avoid name collisions. It is not the same as an assembly or a folder, although projects often align folders and namespaces: one assembly can contain many namespaces, and one namespace can span several assemblies. Types are referenced by their fully qualified name, such as `System.Collections.Generic.List<T>`, or imported with a `using` directive. Modern C# offers file-scoped namespaces (`namespace MyApp.Orders;`), which reduce indentation, and global usings (`global using System.Text;`), which apply to the whole project; SDK-style projects enable implicit global usings for common namespaces. When two imported namespaces contain types with the same name, you can resolve the ambiguity with an alias: `using Json = System.Text.Json;`.

## Question 011

### Question
What is a variable?

### Answer
A variable is a named storage location with a type. In C#, local variables must be definitely assigned before use: the compiler rejects code that reads a variable on any path where it might not have been assigned, which prevents a whole class of bugs common in C and C++. Fields, on the other hand, are automatically initialized to default values — `0`, `false`, or `null`. Variables have a scope, the block in which they are visible, and C# does not allow a local variable to shadow another local variable in an enclosing scope. Naming conventions use camelCase for locals and parameters. Choosing descriptive names and declaring variables close to where they are used makes code easier to read and refactor.

## Question 012

### Question
What is type inference with var?

### Answer
`var` tells the compiler to infer the static type from the initializer. It does not make the variable dynamic: `var count = 5;` declares an `int`, and assigning a string to it later is a compile-time error. `var` requires an initializer and cannot be used for fields. It reduces noise with long generic types, such as `var map = new Dictionary<string, List<Order>>();`, and it is required for anonymous types produced by LINQ projections. Team styles vary: some use `var` everywhere, others only when the type is obvious from the right-hand side. A reasonable rule is to prefer readability — `var user = GetUser();` hides the type, while `var stream = new MemoryStream();` does not. Target-typed `new()` offers a complementary shorthand: `List<int> numbers = new();`.

## Question 013

### Question
What is the difference between var and dynamic?

### Answer
`var` is resolved at compile time and keeps static typing. `dynamic` defers member binding to runtime and bypasses many compile-time checks: calling a method that does not exist on a `dynamic` object compiles fine but throws a `RuntimeBinderException` when executed. `dynamic` uses the Dynamic Language Runtime, which adds overhead for each operation, and it disables IntelliSense and refactoring support. Legitimate uses include COM interop with Office automation, interacting with dynamic languages, and working with loosely structured data where static types are impractical, though `JsonElement` or `JsonNode` are usually better for JSON. In everyday application code, `dynamic` should be rare, because it turns compile-time errors into production failures.

## Question 014

### Question
What is a method?

### Answer
A method is a function that belongs to a type. It can have parameters, a return type, access modifiers, and can be static or instance-based. Instance methods operate on a specific object's state through `this`, while static methods belong to the type and are called through the type name. Parameters can have default values, be passed by name, or use modifiers such as `ref`, `out`, `in`, and `params`. Expression-bodied members provide concise syntax for single-expression methods: `public int Area() => Width * Height;`. Local functions can be declared inside methods for helper logic. Good methods do one thing, have descriptive verb names in PascalCase, and avoid long parameter lists, which often indicate that a parameter object is needed.

## Question 015

### Question
What is a constructor?

### Answer
A constructor initializes a new instance of a type. It has the same name as the type and no return type. Its purpose is to put the object into a valid state, typically by assigning fields and validating arguments, for example throwing `ArgumentNullException` for missing required values. A class can have several overloaded constructors, which can chain to each other with `: this(...)` or call a base class constructor with `: base(...)`. If no constructor is declared, the compiler provides a parameterless one. Static constructors run once per type before first use. C# 12 introduced primary constructors for classes and structs, such as `public class Service(ILogger logger)`, which make parameters available throughout the class body. Constructors should avoid heavy work like I/O.

## Question 016

### Question
What is method overloading?

### Answer
Method overloading means defining multiple methods with the same name but different parameter lists. The compiler chooses the best overload at compile time based on the static types of the arguments, using rules that prefer exact matches over implicit conversions. Examples in the base library include `Console.WriteLine`, which has overloads for many types, and `string.Split`. The return type alone cannot distinguish overloads. Overloads should behave consistently, differing only in how inputs are provided. Ambiguities can arise, for example when passing `null` to overloads taking `string` and `object` arrays, or when combining overloads with optional parameters. Overloading is resolved statically, unlike overriding, which is resolved at runtime based on the object's actual type.

## Question 017

### Question
What is method overriding?

### Answer
Method overriding means replacing a virtual or abstract base class method implementation in a derived class using the `override` keyword. When the method is called through a base class reference, the runtime executes the derived implementation, which is the essence of runtime polymorphism. The base method must be marked `virtual` or `abstract`; non-virtual methods cannot be overridden. The overriding method can call the base implementation with `base.MethodName()`. Marking an override `sealed` prevents further overriding in subclasses. A related but different concept is method hiding with `new`, which declares an unrelated method with the same name; it is chosen based on the static type of the reference, which often surprises developers and should generally be avoided.

## Question 018

### Question
What is inheritance?

### Answer
Inheritance allows a class to derive from another class and reuse or extend its behavior. C# supports single class inheritance but multiple interface implementation: `class Manager : Employee, IReportable`. The derived class inherits the base class's members, can add new ones, and can override virtual members. Constructors are not inherited, but derived constructors call a base constructor. Inheritance models "is-a" relationships, such as a `SavingsAccount` being an `Account`. Overusing inheritance creates deep, rigid hierarchies where changes in base classes break subclasses, the "fragile base class" problem. The common guideline "favor composition over inheritance" suggests holding collaborators as fields instead, using inheritance mainly when polymorphic substitution is genuinely needed.

## Question 019

### Question
What is an interface?

### Answer
An interface defines a contract that implementing types must satisfy. It can define methods, properties, events, indexers, and in modern C#, default implementations. A class or struct can implement many interfaces, which makes interfaces the primary tool for abstraction and decoupling in C#: code depends on `IOrderRepository` rather than a concrete SQL implementation, so implementations can be swapped and mocked in tests. Interface names conventionally start with "I". Since C# 8, interfaces can contain default method implementations, static members, and private helpers, which allow adding members without breaking existing implementations. Explicit interface implementation lets a class implement a member that is only visible through the interface, useful when two interfaces declare members with the same name.

## Question 020

### Question
What is polymorphism?

### Answer
Polymorphism allows code to work with objects through a common base type or interface while executing the actual runtime implementation. For example, a method accepting `IEnumerable<Shape>` can call `shape.Area()` on circles, rectangles, and triangles, and each type computes its own area. This is subtype or runtime polymorphism, achieved through virtual methods and interfaces. C# also supports compile-time polymorphism through method overloading and generics, where `List<T>` works with any type. Polymorphism enables the Open/Closed Principle: new behavior is added by introducing new types rather than modifying existing code full of `if` or `switch` statements on type. Pattern matching offers an alternative for closed sets of types where adding operations is more common than adding types.

## Question 021

### Question
What is encapsulation?

### Answer
Encapsulation means hiding internal implementation details and exposing a controlled public API. A `BankAccount` class keeps its balance private and offers `Deposit` and `Withdraw` methods that validate amounts and prevent negative balances, instead of exposing a public settable field that any code could change arbitrarily. Encapsulation protects invariants, reduces coupling — callers depend on behavior, not internal structure — and allows changing the implementation without affecting users, for example switching from a list to a dictionary internally. In C#, it is implemented with access modifiers, properties with private setters or `init` accessors, and read-only collection interfaces like `IReadOnlyList<T>`. Returning internal mutable collections directly is a common encapsulation leak.

## Question 022

### Question
What are access modifiers?

### Answer
Access modifiers control visibility. Common modifiers are `public` (accessible everywhere), `private` (only within the containing type), `protected` (the type and its derived types), `internal` (anywhere within the same assembly), `protected internal` (same assembly or derived types), and `private protected` (derived types within the same assembly). C# 11 added `file` for types visible only within one source file, useful for source generators. Defaults are `private` for class members and `internal` for top-level types. The principle of least privilege applies: make members as restrictive as possible and widen access only when needed, because every public member becomes part of the API that others may depend on. `InternalsVisibleTo` can expose internal members to test assemblies.

## Question 023

### Question
What is a property?

### Answer
A property exposes data through get and set accessors. It looks like a field to callers but can contain logic, such as validation, lazy initialization, change notification, or computing a value from other data. For example, `public decimal Total => Lines.Sum(l => l.Amount);` is a computed read-only property. Accessors can have different access levels, as in `public string Name { get; private set; }`. The `init` accessor, introduced in C# 9, allows setting a property only during object initialization, which supports immutable objects with object initializer syntax. C# 11 added `required` properties that must be set during initialization. Property getters should be fast and free of side effects; expensive operations belong in methods.

## Question 024

### Question
What is an auto-property?

### Answer
An auto-property is a property where the compiler generates the backing field automatically, for example `public string Name { get; set; }`. It keeps the syntax concise while preserving the ability to add logic later without changing the public API, since callers already use property syntax. Variations include read-only auto-properties (`{ get; }`), assignable only in constructors or initializers; `init`-only properties; and property initializers such as `public List<string> Tags { get; set; } = new();`. C# 14 introduced the `field` keyword, which lets accessors reference the compiler-generated backing field, so simple validation no longer requires declaring a separate field manually. Auto-properties are the standard way to expose data in DTOs, entities, and view models.

## Question 025

### Question
What is a field?

### Answer
A field is a variable declared directly in a type. Fields are usually kept private and exposed through properties when needed, because public fields cannot add validation, change notification, or lazy behavior later without breaking binary compatibility, and many frameworks such as data binding and serializers work with properties rather than fields. By convention, private fields are named with an underscore prefix and camelCase, like `_logger`. Fields can be `readonly`, assignable only in declaration or constructor, `static`, shared across instances, or `const` for compile-time constants. Instance fields are initialized to default values before the constructor runs. In structs, fields define the value's data and should usually be `readonly` for immutability.

## Question 026

### Question
What is static?

### Answer
`static` means a member belongs to the type itself rather than to a specific instance. Static fields are shared by all instances, static methods are called through the type name (`Math.Max(a, b)`) and cannot access instance members directly, and static classes contain only static members and cannot be instantiated — utility classes and extension method containers are typical examples. Static constructors run once before the type is first used. Static state is effectively global, so it introduces hidden dependencies, makes unit testing harder because state persists between tests, and requires thread safety when accessed concurrently. Stateless static helper methods are fine; mutable static state should be rare, with dependency injection of singleton services as the usual alternative.

## Question 027

### Question
What is readonly?

### Answer
`readonly` means a field can be assigned only during declaration or in a constructor. It prevents reassignment after construction, which documents intent and helps keep objects immutable. A common pattern is injecting dependencies into `private readonly` fields. Note that `readonly` protects the field, not the object it references: a `readonly List<int>` cannot be replaced with another list, but items can still be added to it. For deep immutability, use immutable types or read-only collection interfaces. The keyword also applies to structs (`readonly struct`), which guarantees that all fields are read-only, and to struct members (`readonly` methods), which promise not to modify state, allowing the compiler to avoid defensive copies.

## Question 028

### Question
What is const?

### Answer
`const` defines a compile-time constant. Its value is embedded at compile time into consuming assemblies. Constants must be initialized with values known at compile time, so only primitive types, strings, enums, and `null` references are allowed; you cannot declare a `const DateTime` or `const List<int>`. Constants are implicitly static. The embedding behavior has a versioning consequence: if library A defines `public const int MaxItems = 10;` and library B uses it, changing the value to 20 in A has no effect on B until B is recompiled. Therefore, public constants should only be used for values that never change, such as mathematical constants, while configurable values belong in `static readonly` fields or configuration.

## Question 029

### Question
What is the difference between const and readonly?

### Answer
`const` is compile-time and implicitly static. `readonly` is runtime and can be assigned in a constructor. Use `readonly` when the value may be calculated or versioning matters. `static readonly` fields can hold any type, including objects created at startup, such as `static readonly TimeSpan Timeout = TimeSpan.FromSeconds(30);`, and their value is read at runtime, so consuming assemblies see changes without recompilation. Instance `readonly` fields can differ per object, for instance values injected through the constructor. `const` values can be used where compile-time constants are required, such as attribute arguments, `switch` case labels, and default parameter values. Performance differences are negligible in practice; choose based on semantics.

## Question 030

### Question
What is nullable reference type syntax?

### Answer
Nullable reference types allow annotations such as `string?` to express that a reference may be null. The compiler uses this information for warnings: dereferencing a `string?` without a null check produces a warning, and assigning `null` to a non-nullable `string` does too. The feature, introduced in C# 8 and enabled by default in new projects through `<Nullable>enable</Nullable>`, makes nullability part of the API contract. It is purely a compile-time analysis: at runtime, `string` and `string?` are the same type, and nothing prevents null from arriving through reflection, deserialization, or unannotated libraries. The null-forgiving operator `!` suppresses warnings but should be used sparingly. Attributes such as `[NotNullWhen(true)]` refine analysis.

## Question 031

### Question
What is null?

### Answer
`null` means a reference does not point to an object. Dereferencing null causes a `NullReferenceException`, historically one of the most common runtime errors in C# applications. Reference types can be null by default, while value types cannot unless declared as nullable value types, such as `int?`, which is shorthand for `Nullable<int>`. `null` is often used to represent "no value", but this can be ambiguous: a null customer might mean "not found", "not loaded yet", or a bug. Alternatives include empty collections, the Null Object pattern, or explicit result types. Operators such as `?.` (null-conditional), `??` (null-coalescing), and `??=` make handling nulls concise, and `is null` is the recommended null check.

## Question 032

### Question
How do you avoid NullReferenceException?

### Answer
Use proper initialization, nullable annotations, guard clauses, pattern matching, null-coalescing operators, and avoid returning null when an empty object or collection is clearer. Enabling nullable reference types and treating warnings seriously catches most issues at compile time. Validate constructor and public method arguments with `ArgumentNullException.ThrowIfNull(arg);`. Use `?.` to safely access members (`customer?.Address?.City`), `??` to supply defaults (`name ?? "Unknown"`), and `TryGet` patterns, such as `dictionary.TryGetValue`, instead of assuming presence. Initialize collection properties to empty collections. Methods like `FirstOrDefault` return null for reference types when nothing matches, so check results or use `First` when absence is a bug.

## Question 033

### Question
What is an array?

### Answer
An array is a fixed-size indexed collection of elements of the same type. It is created with a length that cannot change, such as `int[] numbers = new int[10];` or `int[] numbers = [1, 2, 3];` using C# 12 collection expressions. Elements are stored contiguously, so indexed access is fast and cache-friendly, and indices are zero-based and bounds-checked: accessing an invalid index throws `IndexOutOfRangeException`. Arrays are reference types even when their elements are value types. C# supports multidimensional arrays (`int[,]`) and jagged arrays (`int[][]`). Because the size is fixed, `List<T>` is usually preferable when the number of elements changes. Arrays are common in performance-sensitive code and interop.

## Question 034

### Question
What is List<T>?

### Answer
`List<T>` is a resizable generic collection backed by an array. It is commonly used when the number of items changes. Adding to the end is amortized O(1): when the internal array is full, the list allocates a larger one, typically double the size, and copies the elements. Inserting or removing in the middle is O(n), because elements must shift. Indexed access is O(1), while `Contains` and `IndexOf` are O(n) linear searches. `Count` returns the number of items, while `Capacity` is the size of the internal array; if the final size is known, passing it to the constructor avoids repeated reallocations. Modifying a list while iterating over it with `foreach` throws `InvalidOperationException`.

## Question 035

### Question
What is Dictionary<TKey,TValue>?

### Answer
`Dictionary<TKey,TValue>` stores key-value pairs and provides fast lookup by key on average, O(1), using a hash table based on `GetHashCode` and `Equals` of the keys. Keys must be unique and non-null. Accessing a missing key with the indexer throws `KeyNotFoundException`, so use `TryGetValue` when absence is possible; the indexer setter adds or replaces values, while `Add` throws if the key exists. Iteration order is not guaranteed. For string keys, pass a comparer such as `StringComparer.OrdinalIgnoreCase` when case-insensitive lookup is needed. Mutating an object used as a key in a way that changes its hash code makes it unfindable. `Dictionary` is not thread-safe for concurrent writes; use `ConcurrentDictionary` for that.

## Question 036

### Question
What is a generic type?

### Answer
A generic type uses type parameters, such as `List<T>`, so the same code can work with different concrete types while preserving type safety. Before generics, collections like `ArrayList` stored `object`, which required casts and boxed value types. With generics, `List<int>` stores integers directly, the compiler prevents adding strings, and no casting is needed. You can define generic classes, interfaces, methods, and delegates, and constrain type parameters with `where` clauses, such as `where T : class`, `where T : new()`, or `where T : IComparable<T>`, to use members of the constraint inside the generic code. The CLR shares compiled code for reference type arguments and generates specialized code for value types.

## Question 037

### Question
What is boxing?

### Answer
Boxing converts a value type to an object or interface reference by wrapping it in a heap object. For example, `object o = 42;` allocates a box containing a copy of the integer. Boxing happens implicitly when value types are passed to methods expecting `object`, stored in non-generic collections like `ArrayList`, used with string formatting in older APIs, or accessed through an interface they implement. Each boxing allocation creates garbage and costs performance, which matters in hot loops. Since the box contains a copy, modifying the boxed value does not affect the original. Generics largely eliminate boxing by working with value types directly, which is one reason generic collections replaced non-generic ones.

## Question 038

### Question
What is unboxing?

### Answer
Unboxing extracts the value type from a boxed object. It requires the correct target type and may throw an exception if the type is wrong: `object o = 42; long l = (long)o;` throws `InvalidCastException` because the box contains an `int`, not a `long`, even though an `int` can be converted to `long` normally. The correct approach is `(long)(int)o`. Unboxing a null reference into a non-nullable value type throws `NullReferenceException`. Pattern matching provides a safe alternative: `if (o is int value) { ... }` checks the type and extracts the value without risk of exceptions. Unboxing itself is cheap compared to boxing, since it only copies the value out, without allocation.

## Question 039

### Question
What is an exception?

### Answer
An exception represents an error or exceptional condition during execution. It can be thrown, caught, filtered, and finally handled. All exceptions derive from `System.Exception`, which carries a message, a stack trace, and an optional inner exception that preserves the original cause. Common built-in types include `ArgumentException`, `ArgumentNullException`, `InvalidOperationException`, `NullReferenceException`, `IOException`, and `TimeoutException`. Exceptions should be used for exceptional situations, not normal control flow, because throwing is relatively expensive and obscures logic. For expected outcomes such as validation failures or "not found", return values like `bool` with `TryParse`-style methods or result objects are often clearer. Custom exceptions should derive from `Exception` and have meaningful names.

## Question 040

### Question
What is try/catch/finally?

### Answer
`try` contains code that may fail, `catch` handles exceptions, and `finally` runs cleanup code whether an exception occurs or not. Multiple `catch` blocks can handle different types, ordered from most specific to most general. Exception filters (`catch (HttpRequestException ex) when (ex.StatusCode == HttpStatusCode.NotFound)`) handle exceptions only when a condition holds, without unwinding the stack otherwise. To rethrow, use `throw;` rather than `throw ex;`, which resets the stack trace and hides the original location. Catching `Exception` broadly and ignoring it is a common anti-pattern that hides bugs; catch only what you can handle meaningfully, and let other exceptions propagate to a central handler that logs them.

## Question 041

### Question
What is using statement?

### Answer
`using` ensures that an `IDisposable` object is disposed at the end of a scope, even when an exception occurs. The compiler translates it into a `try/finally` block that calls `Dispose`. The classic form is `using (var stream = File.OpenRead(path)) { ... }`; since C# 8, the using declaration `using var stream = File.OpenRead(path);` disposes the object at the end of the enclosing block, reducing nesting. `await using` handles `IAsyncDisposable` objects, such as asynchronous database connections, and calls `DisposeAsync`. Forgetting `using` leaves files locked, connections unreturned to pools, and memory or handles held until finalization. Note that the `using` directive for importing namespaces is a different language feature.

## Question 042

### Question
What is IDisposable?

### Answer
`IDisposable` defines a `Dispose` method for deterministic cleanup of resources such as files, streams, database connections, handles, or subscriptions. The garbage collector reclaims memory, but it does not know when to close a file or return a connection, and finalization timing is unpredictable, so such resources must be released explicitly. Types holding disposable fields should usually implement `IDisposable` themselves and dispose those fields. `Dispose` should be safe to call multiple times. The full dispose pattern with `Dispose(bool disposing)` and a finalizer is needed only for classes directly owning unmanaged resources, which is rare thanks to `SafeHandle`. In dependency injection, the container disposes services it creates, so do not dispose injected services yourself.

## Question 043

### Question
What is garbage collection?

### Answer
Garbage collection automatically reclaims memory used by managed objects that are no longer reachable. It does not replace deterministic cleanup for external resources. The .NET garbage collector is generational: new objects start in generation 0, which is collected frequently and cheaply, and objects that survive are promoted to generations 1 and 2, which are collected less often. Objects larger than about 85 KB go to the Large Object Heap. Collections pause or interfere with application threads, so allocation-heavy code can hurt latency. The GC is non-deterministic: you cannot predict exactly when an object's memory will be reclaimed. Calling `GC.Collect()` manually is almost always unnecessary and often harmful to performance.

## Question 044

### Question
What is string immutability?

### Answer
Strings in C# are immutable. Operations that appear to modify a string create a new string instead: `s.ToUpper()`, `s.Replace("a", "b")`, and `s + "x"` all return new strings and leave `s` unchanged, which is why `s.Trim();` without assigning the result has no effect, a common beginner bug. Immutability makes strings safe to share between threads, usable as dictionary keys, and cacheable — identical string literals are interned so they share one instance. The downside is that repeated modifications allocate many intermediate strings. Comparing strings correctly also matters: use `string.Equals(a, b, StringComparison.OrdinalIgnoreCase)` for case-insensitive comparisons rather than calling `ToLower()` on both, which allocates and can behave unexpectedly with cultures.

## Question 045

### Question
When should you use StringBuilder?

### Answer
Use `StringBuilder` when constructing a string through many modifications, especially in loops, to avoid excessive intermediate string allocations. Concatenating strings in a loop of 10,000 iterations with `+=` creates 10,000 temporary strings and copies all previous content each time, giving quadratic cost, while `StringBuilder` appends to an internal buffer that grows as needed and produces the final string with `ToString()`. For a few concatenations, plain `+` or string interpolation is clearer and the compiler optimizes it well, so `StringBuilder` is unnecessary. `string.Join` and `string.Concat` are good choices for combining collections. Setting an initial capacity helps when the approximate final length is known.

## Question 046

### Question
What is LINQ?

### Answer
LINQ is a set of language and library features for querying collections, databases, XML, and other data sources using a consistent syntax. It offers method syntax, such as `orders.Where(o => o.Total > 100).OrderBy(o => o.Date).Select(o => o.Id)`, and query syntax resembling SQL (`from o in orders where o.Total > 100 select o.Id`), which compile to the same calls. LINQ to Objects works on `IEnumerable<T>` in memory, while providers like Entity Framework translate `IQueryable<T>` expressions into SQL. Common operators include `Where`, `Select`, `OrderBy`, `GroupBy`, `Join`, `Any`, `All`, `Count`, `Sum`, `First`, and `ToList`. LINQ makes code declarative and concise, though hot paths may need hand-written loops for performance.

## Question 047

### Question
What is deferred execution?

### Answer
Deferred execution means a LINQ query is not evaluated until it is enumerated. This can affect performance and behavior if the source changes. Defining `var expensive = orders.Where(o => o.Total > 100);` does nothing yet; the filter runs when you iterate with `foreach`, or call `ToList()`, `Count()`, or `First()`. Enumerating the same query twice executes it twice, which for Entity Framework means two database queries, a common performance bug that analyzers flag as "possible multiple enumeration". If the source list changes between definition and enumeration, the results reflect the new contents. Materializing with `ToList()` or `ToArray()` captures results once. Operators like `Count` and `ToList` execute immediately.

## Question 048

### Question
What is IEnumerable<T>?

### Answer
`IEnumerable<T>` represents a sequence that can be enumerated. It is the basis for `foreach` and many LINQ operations. It exposes a single method, `GetEnumerator()`, and promises nothing about count, indexing, or whether enumeration can be repeated cheaply — the sequence might be a list, a lazily generated series, a file read line by line, or a database query. That makes it a flexible parameter type for methods that only iterate. Methods can produce sequences lazily with `yield return`, generating items on demand. When returning collections that callers will index or count, consider `IReadOnlyList<T>` or `IReadOnlyCollection<T>` to communicate that the data is materialized and avoid repeated expensive enumeration.

## Question 049

### Question
What is IEnumerator<T>?

### Answer
`IEnumerator<T>` performs the actual iteration over a sequence and exposes `Current` and `MoveNext()`. `MoveNext` advances to the next element and returns false when the sequence ends, and `Current` returns the element at the current position. It also implements `IDisposable`, which allows releasing resources such as file handles when iteration ends. The `foreach` loop calls `GetEnumerator`, repeatedly calls `MoveNext`, reads `Current`, and disposes the enumerator at the end. You rarely use enumerators directly; iterator methods with `yield return` generate them automatically through compiler-created state machines. Each call to `GetEnumerator` returns an independent enumerator, so separate loops over the same collection do not interfere.

## Question 050

### Question
What is async/await?

### Answer
`async` and `await` simplify asynchronous programming. An async method can suspend while waiting for an operation and resume later without blocking the thread. For example, `var html = await httpClient.GetStringAsync(url);` releases the thread while the network request is in progress, and the method continues when the response arrives. In web servers, this lets a small number of threads handle many concurrent requests; in UI applications, it keeps the interface responsive. The compiler transforms async methods into state machines. Async methods typically return `Task` or `Task<T>`. Asynchrony is not the same as parallelism: awaiting I/O does not use extra threads. Blocking on tasks with `.Result` or `.Wait()` defeats the purpose and can cause deadlocks.

## Question 051

### Question
What is Task?

### Answer
`Task` represents an asynchronous operation. `Task<T>` represents an operation that eventually produces a value of type `T`. A task has a status — running, completed successfully, faulted with an exception, or canceled — and can be awaited, which resumes the caller when it finishes and rethrows any exception. Tasks are returned by asynchronous I/O methods and can be created for CPU-bound work with `Task.Run`. Combinators such as `Task.WhenAll` wait for several tasks concurrently, and `Task.WhenAny` waits for the first to finish. `ValueTask<T>` is an alternative that avoids allocations when results are often available synchronously. A task that is started but never awaited can hide exceptions, so "fire and forget" needs deliberate error handling.

## Question 052

### Question
What is the difference between Task and Thread?

### Answer
A thread is an OS execution resource. A task is a higher-level abstraction for asynchronous work and may or may not occupy a dedicated thread. Creating threads is expensive — each has its own stack, typically 1 MB — and managing them manually is error-prone. Tasks run on the thread pool, which reuses a limited set of threads efficiently, and I/O-bound tasks such as network calls do not occupy any thread while waiting for completion. Tasks also provide composition (`WhenAll`), continuation with `await`, exception propagation, and cancellation through `CancellationToken`. Dedicated threads are still appropriate for long-running background loops with special requirements, such as thread priority, but in modern C# tasks and `async`/`await` are the default.

## Question 053

### Question
What is await doing?

### Answer
`await` waits asynchronously for an awaitable operation to complete. It does not block the calling thread in the same way as synchronous waiting. When the awaited task is not yet complete, the method registers a continuation and returns control to its caller; when the task completes, the rest of the method runs, possibly on another thread. If the task is already complete, execution simply continues synchronously. In UI applications, `await` by default resumes on the UI thread through the synchronization context, so code after it can update controls safely. In library code, `ConfigureAwait(false)` avoids capturing the context. `await` also unwraps results and rethrows exceptions from the task, so normal `try/catch` blocks work around it.

## Question 054

### Question
What is a delegate?

### Answer
A delegate is a type-safe reference to a method with a specific signature. Declaring `delegate int Operation(int a, int b);` defines a type that can hold any method taking two integers and returning one, including static methods, instance methods, and lambdas. Delegates are the foundation for callbacks, events, LINQ, and strategy-like flexibility, where behavior is passed as a parameter. They are multicast: several methods can be combined with `+=`, and invoking the delegate calls them in order, which is how events notify multiple subscribers. In modern code, custom delegate types are less common because the generic `Action` and `Func` types cover most signatures, though named delegates can improve readability in public APIs.

## Question 055

### Question
What is an event?

### Answer
An event is a controlled delegate-based notification mechanism. It allows subscribers to be notified while preventing external code from invoking the event directly. Outside the declaring class, code can only subscribe with `+=` and unsubscribe with `-=`, while the class itself raises the event. The standard pattern uses `EventHandler<TEventArgs>` with a sender and an event arguments object: `public event EventHandler<OrderPlacedEventArgs>? OrderPlaced;`, raised with `OrderPlaced?.Invoke(this, args);`. Events are common in UI frameworks like WinForms and WPF. A classic memory leak occurs when a long-lived publisher holds references to short-lived subscribers that never unsubscribe, keeping them alive. Exceptions in one handler stop subsequent handlers from running.

## Question 056

### Question
What is a lambda expression?

### Answer
A lambda expression is an inline anonymous function, for example `x => x * 2`. Lambdas can have multiple parameters (`(a, b) => a + b`), explicit types, and statement bodies with braces, and they convert to delegate types such as `Func<int, int>` or to expression trees, which LINQ providers analyze to generate SQL. Lambdas can capture variables from the enclosing scope, creating closures: the captured variable is shared, not copied, so changes after the lambda is created are visible inside it, which can surprise developers in loops or asynchronous code. Capturing also causes heap allocations; `static` lambdas, introduced in C# 9, prevent accidental capture. Since C# 10, lambdas can have natural types, attributes, and explicit return types.

## Question 057

### Question
What is Action?

### Answer
`Action` is a delegate type for methods that return void. Generic versions take up to sixteen parameters: `Action<string>` represents a method with one string parameter, `Action<int, int>` one with two integers. It is used for callbacks that perform work without producing a result, such as `list.ForEach(item => Console.WriteLine(item));`, configuration delegates in ASP.NET Core (`services.AddOptions<MyOptions>().Configure(o => o.Retries = 3)`), and event-like notifications. Using built-in `Action` types instead of declaring custom delegates keeps APIs consistent. For asynchronous callbacks, `Func<Task>` should be used instead of `Action`, because an async lambda assigned to an `Action` becomes `async void`, whose exceptions cannot be awaited or caught by the caller.

## Question 058

### Question
What is Func?

### Answer
`Func` is a delegate type for methods that return a value. The last type argument is the return type: `Func<int>` takes no parameters and returns an integer, while `Func<string, int, bool>` takes a string and an integer and returns a boolean. LINQ relies heavily on `Func`, for example `Where(Func<T, bool> predicate)` and `Select(Func<T, TResult> selector)`. Other uses include factories (`Func<IDbConnection>`), lazy computations, and strategies passed to methods. For asynchronous operations, `Func<Task>` or `Func<CancellationToken, Task<T>>` represents awaitable work. Note that `IQueryable` LINQ methods take `Expression<Func<...>>` rather than `Func`, so the provider can translate the logic into SQL instead of executing it in memory.

## Question 059

### Question
What is Predicate<T>?

### Answer
`Predicate<T>` is a delegate that takes a value of type `T` and returns a boolean. It predates `Func<T, bool>` and is used by older collection APIs such as `List<T>.Find`, `FindAll`, `RemoveAll`, `Exists`, and `Array.FindIndex`: `customers.RemoveAll(c => c.IsInactive);`. Functionally it is equivalent to `Func<T, bool>`, but the two types are not interchangeable without conversion, which occasionally causes confusion when passing a stored delegate to LINQ methods. Lambdas convert to either type automatically, so in practice this mostly matters when variables of one type are passed to methods expecting the other. New APIs generally use `Func<T, bool>` for consistency with LINQ.

## Question 060

### Question
What is pattern matching?

### Answer
Pattern matching checks whether a value has a certain shape, type, or property structure and can extract data from it. Patterns include type patterns (`if (shape is Circle c)`), constant patterns (`is null`), relational patterns (`is > 0 and < 100`), logical combinators (`and`, `or`, `not`), property patterns (`order is { Status: OrderStatus.Paid, Total: > 1000 }`), positional patterns for deconstructable types, and list patterns (`numbers is [1, .., > 5]`) since C# 11. Patterns work in `is` expressions, `switch` statements, and switch expressions. They replace verbose chains of type checks and casts, make intent explicit, and enable the compiler to warn about unhandled cases in switch expressions over enums and closed hierarchies.

## Question 061

### Question
What is switch expression?

### Answer
A switch expression is an expression-based form of switch that returns a value and works well with pattern matching: `var fee = order switch { { Total: > 1000 } => 0m, { IsExpress: true } => 9.99m, _ => 4.99m };`. Arms are evaluated in order, and the first matching pattern determines the result. Unlike the classic `switch` statement, there is no fallthrough or `break`, and the whole construct is an expression, so it can be returned or assigned directly. The discard pattern `_` handles remaining cases. If no arm matches at runtime, a `SwitchExpressionException` is thrown, and the compiler warns when it detects that not all inputs are covered, such as missing enum values. Switch expressions make mapping logic concise.

## Question 062

### Question
What is record?

### Answer
A record is a type designed for immutable data models with value-based equality by default. A positional record such as `public record Person(string Name, int Age);` generates init-only properties, a constructor, deconstruction, value-based `Equals` and `GetHashCode`, and a readable `ToString` showing property values. The `with` expression creates a modified copy: `var older = person with { Age = 31 };`. Records are reference types by default (`record class`), and `record struct` declares value-type records. They are well suited for DTOs, messages, events, and value objects. Records can still contain mutable properties or reference mutable collections, which weakens their value semantics, so keep them immutable where possible. Inheritance between records is supported.

## Question 063

### Question
What is the difference between class and record?

### Answer
Classes usually use reference equality by default. Records use value-based equality by default and provide convenient syntax for immutable data. Two class instances with identical data are not equal unless `Equals` is overridden, while two records with equal property values are equal, which simplifies comparisons in tests, deduplication, and use as dictionary keys. Records also generate `ToString`, deconstruction, and `with` expressions. Classes remain the better choice for entities with identity and lifecycle, such as an `Order` tracked by Entity Framework, where two orders with the same data are still distinct, and for types with significant behavior and mutable state. Records fit data that is defined entirely by its values: DTOs, configuration snapshots, and messages.

## Question 064

### Question
What is the difference between == and Equals?

### Answer
`==` is an operator that can be overloaded. `Equals` is a virtual method used for equality comparison. Their behavior depends on the type. For most reference types without overloads, `==` compares references, while `string` overloads `==` to compare contents, and records generate both to compare values. Because operators are resolved at compile time by static type, comparing two strings typed as `object` with `==` compares references and may return false for equal text, whereas `Equals` dispatches virtually to the runtime type. For value types, `==` must be defined explicitly by the type, while `Equals` works but may box. `Equals` on a null reference throws, so `Equals(a, b)` or `a == b` with proper overloads is safer.

## Question 065

### Question
What is GetHashCode?

### Answer
`GetHashCode` returns an integer hash used by hash-based collections. Equal objects must return the same hash code. Collections like `Dictionary` and `HashSet` use the hash to find a bucket quickly, then call `Equals` to confirm a match, so if `Equals` is overridden without a consistent `GetHashCode`, lookups fail silently. Different objects may share a hash code, but good distribution improves performance. `HashCode.Combine(Name, Age)` makes implementations easy. The hash should be based on immutable data: if a key's hash-relevant fields change while it is stored in a dictionary, the entry becomes unreachable. Hash codes are not stable across processes or runtime versions for strings, so never persist them.

## Question 066

### Question
What is extension method?

### Answer
An extension method lets you add method-like syntax to an existing type without modifying that type. It is a static method in a static class whose first parameter uses `this`: `public static bool IsBlank(this string? s) => string.IsNullOrWhiteSpace(s);` can be called as `name.IsBlank()`. LINQ is implemented as extension methods on `IEnumerable<T>`, and ASP.NET Core uses them extensively for configuration (`services.AddControllers()`). Extensions are only visible when their namespace is imported, and instance methods with the same signature take precedence. C# 14 adds extension members, allowing extension properties and static extension members through `extension` blocks. Overusing extensions on common types like `string` or `object` clutters IntelliSense and hides where behavior lives.

## Question 067

### Question
What is partial class?

### Answer
A partial class allows a type definition to be split across multiple files. It is often used by generated code and designers: WinForms and WPF designers put generated UI code in one file and leave developer code in another, so regenerating the designer file does not overwrite custom logic. Source generators, such as those for `System.Text.Json` or `[GeneratedRegex]`, rely on partial types and partial methods to add implementations at compile time. All parts must use the `partial` keyword and be in the same assembly and namespace, and they compile into a single type. Partial methods, and since C# 13 partial properties, let one part declare a member that another part implements. Splitting hand-written classes merely to manage size usually indicates the class has too many responsibilities.

## Question 068

### Question
What is async void?

### Answer
`async void` is an async method that cannot be awaited and propagates exceptions differently. It should generally be limited to event handlers, such as a button click handler in WinForms or WPF, where the signature requires `void`. Because callers cannot await it, they cannot know when it finishes, and exceptions thrown inside are raised directly on the synchronization context; in many applications, such an unhandled exception crashes the process, and `try/catch` around the call does not catch it. Unit tests calling `async void` methods may finish before the work does. A common accidental source is passing an async lambda to a parameter of type `Action`, such as `List<T>.ForEach`. Use `async Task` everywhere else.

## Question 069

### Question
What is a NuGet package?

### Answer
A NuGet package is a distributable unit of .NET code, metadata, and dependencies. It is a `.nupkg` file — a zip archive containing compiled assemblies for one or more target frameworks, a manifest with the package ID, version, and dependencies, and optionally content files, analyzers, or build logic. Packages are published to nuget.org or private feeds, such as Azure Artifacts, and referenced in project files with `<PackageReference Include="Serilog" Version="4.0.0" />`. NuGet resolves transitive dependencies automatically. Good practices include keeping packages updated for security fixes, auditing vulnerabilities with `dotnet list package --vulnerable` or NuGet Audit, using Central Package Management to align versions across solutions, and evaluating maintenance and licenses before adopting a package.

## Question 070

### Question
What is an assembly?

### Answer
An assembly is a compiled .NET unit, usually a DLL or EXE, containing IL code, metadata, and resources. Metadata describes every type, member, and referenced assembly, which enables reflection, IntelliSense, and cross-language interoperability. An assembly has an identity consisting of a name, version, culture, and optionally a public key token for strong naming. It is the unit of deployment, versioning, and the `internal` access boundary. Typically, each project in a solution produces one assembly. At runtime, the CLR loads assemblies on demand when their types are first used. Inspecting assemblies with tools like ILSpy or dotPeek shows their contents, which is useful for understanding libraries or debugging binding problems.

## Question 071

### Question
What is IL?

### Answer
Intermediate Language is the CPU-independent code emitted by .NET compilers and executed by the CLR after JIT compilation. Also called CIL or MSIL, it is a stack-based instruction set with operations such as `ldarg`, `call`, `newobj`, and `ret`. Because the C# compiler produces IL rather than machine code, the same assembly runs on x64, ARM64, Windows, Linux, or macOS, and languages like C#, F#, and VB.NET interoperate. IL also preserves rich type information, which allows verification and reflection. Viewing the IL of your code — with tools like SharpLab, ILSpy, or `ildasm` — is a useful way to understand what language features compile to, such as how `async` methods become state machines.

## Question 072

### Question
What is JIT compilation?

### Answer
JIT compilation converts IL into native machine code at runtime. Each method is compiled the first time it is called, and the result is cached for the lifetime of the process. Because the JIT knows the exact CPU it runs on, it can use specific instruction sets such as AVX2. Modern .NET uses tiered compilation: methods are first compiled quickly with fewer optimizations to improve startup, then frequently called methods are recompiled with full optimizations, using information gathered at runtime through Dynamic Profile-Guided Optimization, enabled by default since .NET 8. JIT compilation costs startup time, which is why ReadyToRun images and Native AOT exist for scenarios like serverless functions and command-line tools.

## Question 073

### Question
What is AOT compilation?

### Answer
Ahead-of-time compilation compiles code before runtime. In .NET, Native AOT can reduce startup overhead and remove the need for JIT in some scenarios. Native AOT, enabled with `<PublishAot>true</PublishAot>`, produces a self-contained native executable with fast startup, lower memory usage, and no dependency on an installed runtime, which suits containers, serverless functions, and command-line tools. Its limitations stem from the lack of runtime code generation: unrestricted reflection, dynamic assembly loading, and some libraries are not supported, and code must be trimming-compatible, often using source generators instead of reflection. ReadyToRun is a lighter form of precompilation that keeps the JIT available for flexibility while improving startup time.

## Question 074

### Question
What is a project file?

### Answer
A `.csproj` file describes a .NET project, including target frameworks, package references, build options, and included files. Modern SDK-style project files are short XML documents starting with `<Project Sdk="Microsoft.NET.Sdk">`, where the SDK supplies sensible defaults, so source files are included automatically by convention. Common properties include `<TargetFramework>`, `<Nullable>enable</Nullable>`, `<ImplicitUsings>`, `<LangVersion>`, and `<TreatWarningsAsErrors>`. Items include `<PackageReference>` for NuGet packages and `<ProjectReference>` for other projects. Different SDKs exist for web (`Microsoft.NET.Sdk.Web`) and other workloads. Shared settings for many projects can be centralized in `Directory.Build.props`, and package versions in `Directory.Packages.props`.

## Question 075

### Question
What is target framework?

### Answer
A target framework specifies the .NET platform version or API surface the project is built against, such as `net8.0`. It is expressed as a Target Framework Moniker (TFM); examples include `net10.0`, `net8.0-windows` for Windows-specific APIs like WPF, `netstandard2.0` for libraries shared with .NET Framework, and `net48` for .NET Framework 4.8. The target determines which APIs are available and which runtime is required. Libraries can multi-target with `<TargetFrameworks>net8.0;netstandard2.0</TargetFrameworks>` to support several platforms from one codebase, using conditional compilation where APIs differ. Choosing a target involves support lifecycles: applications typically target the current Long-Term Support version, and should be upgraded before support ends.

## Question 076

### Question
What is dependency injection?

### Answer
Dependency injection is a design technique where dependencies are provided from outside instead of being created directly inside a class. Instead of writing `var repo = new SqlOrderRepository();` inside `OrderService`, the service declares a constructor parameter `IOrderRepository repo`, and a container or caller supplies the implementation. ASP.NET Core includes a built-in container: services are registered in `Program.cs` with `builder.Services.AddScoped<IOrderRepository, SqlOrderRepository>();` and resolved automatically for controllers, middleware, and other services. Constructor injection is the preferred form because dependencies are explicit and required. The service locator pattern, where classes ask the container for dependencies directly, is considered an anti-pattern, since it hides dependencies and makes testing harder.

## Question 077

### Question
Why use dependency injection?

### Answer
It improves testability, separation of concerns, and configurability. It also reduces hard-coded coupling. In tests, you can pass a fake or mock repository instead of a real database, so business logic is tested quickly and in isolation. Implementations can be swapped through configuration — for example a local file storage in development and cloud storage in production — without changing consuming classes. The container manages lifetimes and disposal of objects consistently. DI also makes dependencies visible: a constructor with ten parameters signals a class with too many responsibilities. Overuse is possible, though: not every class needs an interface, and simple value objects or pure helper functions should not be injected.

## Question 078

### Question
What is unit testing?

### Answer
Unit testing verifies small units of code in isolation. In C#, common frameworks include xUnit, NUnit, and MSTest. A test typically follows the Arrange-Act-Assert structure: set up inputs and dependencies, call the method under test, and verify the result, for example `Assert.Equal(110m, calculator.AddTax(100m));`. Good unit tests are fast, deterministic, independent of each other and of external systems, and test behavior rather than implementation details, so refactoring does not break them unnecessarily. Parameterized tests, such as xUnit's `[Theory]` with `[InlineData]`, cover many inputs concisely. Tests run with `dotnet test` and in CI pipelines. They act as documentation and a safety net for changes.

## Question 079

### Question
What is mocking?

### Answer
Mocking replaces real dependencies with controlled test doubles to isolate the unit under test. Libraries such as Moq and NSubstitute create implementations of interfaces at runtime: `var repo = Substitute.For<IOrderRepository>(); repo.GetById(1).Returns(order);` makes the fake return a prepared order, and tests can verify interactions, such as whether `Save` was called. Test doubles come in several kinds: stubs return canned data, mocks verify calls, and fakes are simple working implementations, like an in-memory repository. Over-mocking couples tests to implementation details and makes refactoring painful, so mock external boundaries — databases, HTTP APIs, clocks — rather than every class, and verify outcomes more than calls.

## Question 080

### Question
What is serialization?

### Answer
Serialization converts an object to a transferable or storable format such as JSON. Deserialization converts it back. It is used for web API requests and responses, message queues, caching, configuration files, and persisting state. In modern .NET, `System.Text.Json` is the default JSON serializer: `JsonSerializer.Serialize(order)` and `JsonSerializer.Deserialize<Order>(json)`. Behavior is controlled with options and attributes, such as `[JsonPropertyName("order_id")]`, naming policies like camelCase, and `[JsonIgnore]`. Source-generated serialization contexts improve performance and support Native AOT. Security matters: never use `BinaryFormatter`, which is obsolete and dangerous because deserializing untrusted data can execute code, and validate deserialized input like any external data.

## Question 081

### Question
What is JSON?

### Answer
JSON is a text format commonly used for data exchange between services and clients. It represents objects as key-value pairs in braces, arrays in brackets, and primitive values — strings, numbers, booleans, and `null`: `{"id": 42, "tags": ["new", "sale"], "paid": true}`. JSON is language-independent, human-readable, and native to JavaScript, which made it the standard for REST APIs. It has no built-in date type, so dates are typically encoded as ISO 8601 strings, and numbers have no defined precision, which matters for large integers and decimals. In .NET, `System.Text.Json` provides serialization, `JsonDocument` for read-only parsing, and `JsonNode` for mutable DOM-style manipulation.

## Question 082

### Question
What is ASP.NET Core?

### Answer
ASP.NET Core is a cross-platform framework for building web applications, APIs, and services on .NET. It runs on the high-performance Kestrel web server, on Windows, Linux, and macOS, and in containers. It offers several programming models: controller-based Web APIs and MVC, Minimal APIs for lightweight endpoints (`app.MapGet("/orders/{id}", ...)`), Razor Pages, Blazor for interactive web UIs in C#, SignalR for real-time communication, and gRPC. Core building blocks include dependency injection, middleware, configuration, logging, routing, model binding, validation, authentication, and authorization. It is open source and one of the fastest mainstream web frameworks in independent benchmarks. It replaced the older Windows-only ASP.NET on .NET Framework.

## Question 083

### Question
What is middleware?

### Answer
Middleware is a component in the ASP.NET Core request pipeline that can inspect, modify, handle, or pass along HTTP requests and responses. Each middleware receives the `HttpContext` and a delegate to call the next component, so it can run logic before and after the rest of the pipeline, or short-circuit it, for example returning 401 without calling later components. Built-in middleware handles exception handling, HTTPS redirection, static files, routing, CORS, authentication, authorization, and response compression. Order matters: registration order in `Program.cs` defines execution order, so authentication must run before authorization, and exception handling should come first to catch errors from everything after it. Custom middleware implements cross-cutting concerns like request logging or correlation IDs.

## Question 084

### Question
What is dependency lifetime?

### Answer
Dependency lifetime controls how long a service instance lives. Common lifetimes are transient, scoped, and singleton. Choosing correctly affects correctness and performance: stateless services can be singletons, services holding per-request state such as an Entity Framework `DbContext` should be scoped, and lightweight services without shared state can be transient. A critical rule is that a service must not depend on a service with a shorter lifetime: injecting a scoped `DbContext` into a singleton creates a "captive dependency" that lives forever, is shared across requests and threads, and causes concurrency bugs and stale data. ASP.NET Core detects some of these problems at startup in development through scope validation.

## Question 085

### Question
What is a singleton service?

### Answer
A singleton service has one instance for the application's lifetime. It must be thread-safe if used concurrently, because in a web application, many requests use the same instance simultaneously. Singletons suit stateless services, caches, configuration objects, and expensive-to-create clients, such as `HttpClient` handlers managed by `IHttpClientFactory`. They are created on first request or eagerly if an instance is registered, and disposed when the application shuts down. Mutable state in singletons needs synchronization, for example with `ConcurrentDictionary` or locks. A singleton must not capture scoped services; if it needs one, it should create a scope through `IServiceScopeFactory` for each unit of work, as background services typically do.

## Question 086

### Question
What is a scoped service?

### Answer
A scoped service is created once per scope, commonly once per HTTP request in ASP.NET Core. All components resolving the service within the same request get the same instance, which is why Entity Framework's `DbContext` is registered as scoped: repositories and services in one request share a single unit of work and change tracker, and the context is disposed at the end of the request. Outside of web requests, for example in background services or console applications, there is no automatic scope, so you create one explicitly with `using var scope = scopeFactory.CreateScope();` and resolve services from `scope.ServiceProvider`. Resolving scoped services from the root provider effectively turns them into singletons, a common bug.

## Question 087

### Question
What is a transient service?

### Answer
A transient service is created each time it is requested. If a controller and two services each depend on the same transient type, three separate instances are created within one request. Transient lifetime suits lightweight, stateless services where sharing provides no benefit, and it is the safest choice for services that are not thread-safe when used briefly. Drawbacks include allocation overhead for frequently resolved or expensive services. Transient services implementing `IDisposable` that are resolved from the root container are tracked and only disposed when the container is disposed, which can cause memory growth in long-running applications. Consider whether the service really needs separate instances, or whether scoped or singleton would be simpler.

## Question 088

### Question
What is logging?

### Answer
Logging records diagnostic and operational information. Good logging helps debug and monitor applications without exposing sensitive data. In .NET, `ILogger<T>` from Microsoft.Extensions.Logging is the standard abstraction, injected into classes and backed by providers such as the console, Application Insights, or libraries like Serilog and NLog. Structured logging with message templates — `logger.LogInformation("Order {OrderId} placed by {CustomerId}", order.Id, customer.Id);` — stores values as fields that can be searched and filtered, unlike string interpolation, which flattens them into text. Log levels (Trace, Debug, Information, Warning, Error, Critical) control verbosity per category via configuration. Never log passwords, tokens, or personal data unnecessarily, and use source-generated logging for high-performance paths.

## Question 089

### Question
What is configuration?

### Answer
Configuration is external data controlling application behavior, such as appsettings files, environment variables, or command-line arguments. In .NET, `IConfiguration` merges multiple providers in order, with later sources overriding earlier ones: typically `appsettings.json`, then `appsettings.{Environment}.json`, user secrets in development, environment variables, and command-line arguments. Hierarchical keys use colons, such as `ConnectionStrings:Default`. The options pattern binds sections to strongly typed classes with `builder.Services.Configure<SmtpOptions>(config.GetSection("Smtp"))`, injected as `IOptions<SmtpOptions>`, with validation at startup through `ValidateOnStart`. Secrets such as passwords and API keys should come from secure stores like Azure Key Vault or user secrets, never from files committed to source control.

## Question 090

### Question
What is appsettings.json?

### Answer
`appsettings.json` is a common configuration file in .NET applications. It contains hierarchical JSON settings, such as connection strings, logging levels, feature flags, and service URLs, and is loaded automatically by the default host builder. Environment-specific files like `appsettings.Development.json` and `appsettings.Production.json` override values for the environment named in `ASPNETCORE_ENVIRONMENT` or `DOTNET_ENVIRONMENT`. Changes can be picked up at runtime with `reloadOnChange` and `IOptionsMonitor<T>`. The file is typically deployed with the application, so it should contain only non-sensitive defaults; secrets belong in environment variables, user secrets during development, or a secret manager. A common bug is forgetting to copy the file to the output directory in non-web projects.

## Question 091

### Question
What is environment variable configuration?

### Answer
Environment variables allow configuration values to be supplied by the operating system or hosting environment, useful for deployment-specific settings. The .NET configuration system reads them automatically, mapping double underscores to hierarchy separators: `ConnectionStrings__Default` sets `ConnectionStrings:Default`. They are the standard way to configure containers, Kubernetes deployments, and cloud services, following the twelve-factor app principle of separating configuration from code, so the same build artifact can run in development, staging, and production. Environment variables override JSON files by default. They are not ideal for very large or structured configuration and can leak through process listings or logs, so secrets are better supplied through dedicated secret stores where available.

## Question 092

### Question
What is SOLID?

### Answer
SOLID is a set of object-oriented design principles: Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, and Dependency Inversion. Single Responsibility says a class should have one reason to change. Open/Closed suggests extending behavior through new code, such as new implementations of an interface, rather than modifying existing code. Liskov Substitution requires that subclasses can be used wherever the base type is expected without breaking correctness. Interface Segregation favors small, focused interfaces over large ones that force implementers to provide unused members. Dependency Inversion says high-level modules should depend on abstractions rather than concrete implementations, which dependency injection supports. They are guidelines, not laws; applying them dogmatically can produce unnecessary abstraction.

## Question 093

### Question
What is clean code?

### Answer
Clean code is readable, maintainable, understandable code with clear names, small focused units, minimal duplication, and explicit intent. Practical aspects include descriptive names that reveal purpose (`CalculateShippingCost` rather than `Calc`), methods that do one thing at one level of abstraction, avoiding deep nesting with guard clauses, consistent formatting enforced by `.editorconfig` and `dotnet format`, meaningful comments that explain why rather than what, and tests that document behavior. Following .NET naming conventions — PascalCase for types and public members, camelCase for locals — makes code familiar to other developers. Clean code is a means, not a goal: the aim is code that teammates can change safely and quickly.

## Question 094

### Question
What is an abstract class?

### Answer
An abstract class is a class marked `abstract` that cannot be instantiated directly and is meant to serve as a base class. It can contain abstract members, which have no implementation and must be overridden by derived classes, as well as normal fields, constructors, and implemented methods shared by all subclasses. For example, `abstract class Shape { public abstract double Area(); public override string ToString() => $"Area: {Area()}"; }`. Compared with interfaces, abstract classes can hold state and constructors, but a class can inherit only one. A typical use is the Template Method pattern, where the base class defines an algorithm and derived classes fill in specific steps. Prefer interfaces for contracts and abstract classes for shared implementation.

## Question 095

### Question
What is the difference between ref, out, and in parameters?

### Answer
By default, arguments are passed by value: the method receives a copy of the value or of the reference. `ref` passes a variable by reference, so the method can read and reassign the caller's variable, which must be initialized before the call. `out` also passes by reference but signals that the method must assign the variable before returning, and the caller need not initialize it; this is used by the `TryParse` pattern, as in `int.TryParse(text, out var number)`. `in` passes by read-only reference, avoiding copies of large structs while preventing modification. Callers must write `ref` and `out` explicitly at the call site, making the side effect visible. Prefer return values or tuples for multiple results in new APIs.

## Question 096

### Question
What are nullable value types?

### Answer
Nullable value types allow value types such as `int`, `bool`, or `DateTime` to represent the absence of a value: `int? age = null;` is shorthand for `Nullable<int>`. They are commonly used for optional database columns, optional input fields, and APIs where "not specified" differs from zero or false. Properties `HasValue` and `Value` access the content; reading `Value` when there is none throws `InvalidOperationException`, so `GetValueOrDefault()`, the `??` operator, or pattern matching (`if (age is int a)`) are safer. Arithmetic on nullable values propagates null, so `null + 5` is `null`. Comparisons with null follow special rules: `age > 18` is false when `age` is null. Unlike nullable reference types, nullable value types are real runtime types.

## Question 097

### Question
What are tuples in C#?

### Answer
Tuples group several values into a lightweight structure without declaring a type. Modern C# uses value tuples with optional element names: `(string Name, int Age) person = ("Anna", 30);`, or a method returning `(int Min, int Max) GetRange()`. Elements are accessed by name or as `Item1`, `Item2`. Tuples support deconstruction (`var (min, max) = GetRange();`), equality comparison, and are value types, so they avoid heap allocations. They are convenient for returning multiple values from private methods, swapping values (`(a, b) = (b, a)`), and intermediate results in LINQ. For public APIs or data passed through many layers, records or classes are clearer, because tuple element names are not preserved at runtime and offer little documentation.

## Question 098

### Question
What is string interpolation?

### Answer
String interpolation embeds expressions directly into string literals prefixed with `$`: `$"Order {order.Id} costs {order.Total:C} on {order.Date:yyyy-MM-dd}"`. Format specifiers after a colon and alignment after a comma control formatting. It is more readable than `string.Format` or concatenation. Since C# 10, interpolated strings use efficient handlers that avoid unnecessary allocations and boxing, and specialized handlers let APIs like `StringBuilder.Append` or logging skip formatting when it is not needed. Raw string literals (`"""..."""`) combined with interpolation simplify multi-line text and JSON. Formatting uses the current culture by default, which affects decimals and dates, so use `FormattableString.Invariant` or `string.Create(CultureInfo.InvariantCulture, ...)` for machine-readable output.

## Question 099

### Question
What loop statements does C# provide, and when do you use each?

### Answer
C# offers `for`, `foreach`, `while`, and `do-while`. `for` suits counted loops with an index, such as iterating over an array while needing positions or stepping by two. `foreach` iterates over any `IEnumerable`, including lists, arrays, dictionaries, and LINQ queries, and is the most readable choice when you only need the elements; modifying the collection during `foreach` throws an exception. `while` repeats while a condition holds and may run zero times, while `do-while` always runs at least once, which fits retry or input loops. `break` exits a loop, and `continue` skips to the next iteration. `await foreach` iterates asynchronous streams (`IAsyncEnumerable<T>`). Infinite loops without exit conditions are a common bug in background workers.

## Question 100

### Question
What should a junior C# developer know before working on production code?

### Answer
A junior should understand syntax, types, null handling, collections, exceptions, async basics, debugging, source control, tests, and the basic structure of the project they are changing. In practice, this means knowing value versus reference types, classes, interfaces, records, and common collections; writing LINQ queries and understanding deferred execution; handling nulls with nullable reference types; using `async`/`await` correctly without blocking; disposing resources with `using`; and reading and writing unit tests. They should be comfortable with dependency injection, configuration, and logging in ASP.NET Core, use the debugger and Git confidently, follow the team's coding conventions, and know when to ask for help rather than guessing on unfamiliar production code.
