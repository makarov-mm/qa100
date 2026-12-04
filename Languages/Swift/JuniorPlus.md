# Swift — JuniorPlus

## Question 001

### Question
When does a struct behave differently from a class on assignment?

### Answer
Assigning a struct copies its value semantics. Assigning a class reference makes both variables refer to the same instance, so later mutations may be visible through either reference.

## Question 002

### Question
What is copy-on-write?

### Answer
Standard collections share storage between copies until one copy is mutated, at which point the storage is duplicated. This gives value semantics with cheap copies. Custom types can implement it using `isKnownUniquelyReferenced`.

## Question 003

### Question
When should you use a class instead of a struct?

### Answer
When you need identity, shared mutable state, inheritance, or interoperability with Objective-C APIs, or when the object manages a resource with a lifecycle. Otherwise prefer structs for simpler reasoning.

## Question 004

### Question
What does `mutating` mean?

### Answer
Methods on structs and enums that modify `self` must be marked `mutating`, and they can only be called on variables, not constants. It makes value mutation explicit.

## Question 005

### Question
What are protocol extensions and default implementations?

### Answer
Extensions can add method implementations to protocols, so all conforming types get them. Methods declared in the protocol are dynamically dispatched, while those only in extensions are statically dispatched, which can surprise you with overrides.

## Question 006

### Question
What are associated types in protocols?

### Answer
Placeholders for types used by a protocol, like `Element` in `Sequence`. Conforming types specify them. Protocols with associated types are used as generic constraints or with `some` and `any`.

## Question 007

### Question
What is the difference between `some` and `any`?

### Answer
`some Protocol` is an opaque type: one specific concrete type hidden from the caller, enabling static dispatch and optimization. `any Protocol` is an existential box that can hold different conforming types at runtime, with dynamic dispatch overhead.

## Question 008

### Question
What is `async`/`await` in Swift?

### Answer
Async functions can suspend at `await` without blocking threads. They are called from other async contexts or from a `Task`. This replaces nested completion handlers with sequential-looking code.

## Question 009

### Question
What are `Task` and structured concurrency?

### Answer
`Task { }` starts asynchronous work. `async let` and task groups create child tasks whose lifetime is bound to the parent scope, so cancellation and errors propagate automatically.

## Question 010

### Question
What is an actor?

### Answer
A reference type that protects its mutable state by allowing only one task at a time to access it. Calls from outside are asynchronous with `await`. Actors prevent data races on their state.

## Question 011

### Question
What does `Sendable` mean?

### Answer
A type is `Sendable` if values can be safely passed across concurrency domains. Value types with sendable members are usually sendable; classes must be immutable or internally synchronized. The compiler checks this in Swift 6 language mode.

## Question 012

### Question
How do you handle cancellation in Swift concurrency?

### Answer
Cancellation is cooperative: check `Task.isCancelled` or call `try Task.checkCancellation()` in long-running work. Many system APIs throw `CancellationError` when cancelled.

## Question 013

### Question
What are result builders?

### Answer
A feature that transforms a sequence of statements into a combined value, used by SwiftUI's `@ViewBuilder` to build views from declarative blocks. You can create custom builders for DSLs.

## Question 014

### Question
What are property wrappers?

### Answer
Types annotated with `@propertyWrapper` that encapsulate storage and behavior for properties, such as `@State`, `@AppStorage`, or a custom `@Clamped`. They reduce repetitive getter and setter logic.

## Question 015

### Question
How does the Observation framework work in SwiftUI?

### Answer
The `@Observable` macro makes a class's properties observable, and SwiftUI tracks which properties a view reads, updating only affected views. It replaces most uses of `ObservableObject` and `@Published`.

## Question 016

### Question
What are higher-order functions on collections?

### Answer
`map`, `filter`, `reduce`, `compactMap`, `flatMap`, `sorted(by:)`, and `contains(where:)` transform collections declaratively. Lazy sequences with `.lazy` avoid intermediate arrays for chained operations.

## Question 017

### Question
How do you decode JSON with custom rules?

### Answer
Use `CodingKeys` to rename fields, `JSONDecoder` strategies like `keyDecodingStrategy = .convertFromSnakeCase` and `dateDecodingStrategy`, and implement `init(from:)` for complex transformations or defaults.

## Question 018

### Question
What is `Result`?

### Answer
An enum with `success(Success)` and `failure(Failure)` cases representing an operation outcome. It is useful with callbacks and for storing results, while `throws` is preferred for direct calls.

## Question 019

### Question
What are key paths?

### Answer
References to properties, written `\User.name`, that can be passed around and used to read or write values, sort collections, or bind UI. They are type-safe.

## Question 020

### Question
How do you write unit tests with Swift Testing?

### Answer
Annotate functions with `@Test`, assert with `#expect(value == 3)` and `#require` for preconditions, parameterize tests with `arguments:`, and group with `@Suite`. It integrates with Xcode and Swift Package Manager.

## Question 021

### Question
How do you manage dependencies with Swift Package Manager?

### Answer
Declare packages in `Package.swift` with version requirements, and SwiftPM resolves them into `Package.resolved`. Xcode projects add packages through the UI, and the resolved file should be committed for applications.

## Question 022

### Question
What are memory leaks typical in iOS apps, and how do you find them?

### Answer
Retain cycles between view controllers and closures, delegates declared as strong, and timers retaining targets. Use Instruments' Leaks and Allocations tools and Xcode's memory graph debugger.

## Question 023

### Question
How do Swift strings handle Unicode?

### Answer
A `String` is a collection of `Character`s, each an extended grapheme cluster. Indexing is not integer-based because characters vary in size; use `String.Index`. `count` returns user-perceived characters, not bytes.

## Question 024

### Question
What is `defer`?

### Answer
A block that runs when the current scope exits, regardless of how, often used to release resources or unlock locks. Multiple `defer` blocks run in reverse order.

## Question 025

### Question
What are macros in Swift?

### Answer
Compile-time code generation introduced in Swift 5.9, such as `@Observable`, `#Preview`, and `#expect`. Macros expand into source code that the compiler type-checks, reducing boilerplate.
