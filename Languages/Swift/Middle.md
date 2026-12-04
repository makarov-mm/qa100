# Swift — Middle

## Question 001

### Question
Why isolate UI updates to the main actor?

### Answer
UI state typically has a single required execution context. Main-actor isolation expresses that requirement while expensive computation can happen elsewhere and return a result.

## Question 002

### Question
What does Swift 6 strict concurrency checking change?

### Answer
The compiler reports potential data races as errors: non-sendable values crossing actor boundaries, unsynchronized global mutable state, and missing isolation. Migration involves marking types `Sendable`, isolating state to actors, and annotating APIs with `@MainActor`.

## Question 003

### Question
What is actor reentrancy?

### Answer
When an actor method awaits, other calls can run on the actor before it resumes, so state may change across an `await`. Re-check assumptions after suspension points and avoid splitting invariant updates around awaits.

## Question 004

### Question
What are global actors?

### Answer
Actors applied through attributes, such as `@MainActor`, isolating functions and types to a shared executor. Custom global actors can isolate subsystems like a database layer.

## Question 005

### Question
How do you bridge callback-based APIs to async/await?

### Answer
Wrap them with `withCheckedThrowingContinuation`, resuming the continuation exactly once with a result or error. Resuming twice crashes, and never resuming leaks the task. Use `AsyncStream` for callbacks delivering multiple values.

## Question 006

### Question
What are `AsyncSequence` and `AsyncStream`?

### Answer
`AsyncSequence` produces values over time, consumed with `for try await`. `AsyncStream` creates one from callbacks or delegates, with buffering policies to handle backpressure.

## Question 007

### Question
How does method dispatch work in Swift?

### Answer
Value type methods and final class methods use static dispatch; class methods use vtable dispatch; protocol requirements use witness tables; `@objc dynamic` uses Objective-C message sending. Static dispatch enables inlining, so `final` and value types can improve performance.

## Question 008

### Question
How do you diagnose performance problems in Swift code?

### Answer
Use Instruments' Time Profiler, Allocations, and SwiftUI templates, check for excessive retain and release traffic, unnecessary existential boxing, copies of large values, and main-thread work. Build with optimization to measure realistic performance.

## Question 009

### Question
How do generics and existentials affect performance?

### Answer
Generics can be specialized by the compiler into concrete code with static dispatch. Existentials (`any P`) require boxing and dynamic dispatch, and may allocate for large values. Prefer generics or `some` in hot paths.

## Question 010

### Question
How do you control memory layout of a Swift struct?

### Answer
Swift does not guarantee field order or layout for Swift structs. Use `MemoryLayout<T>.size`, `.stride`, and `.alignment` to inspect, and define shared layouts in C headers imported into Swift when exact layout matters.

## Question 011

### Question
How do you share data structures between Swift and Metal shaders safely?

### Answer
Declare structs in a C header included by both Swift (through a bridging header or module) and the Metal shader, use SIMD types with matching alignment, and verify `MemoryLayout` stride against the shader's expectations with test buffers.

## Question 012

### Question
How does Swift interoperate with C and C++?

### Answer
Swift imports C headers through module maps or bridging headers, calling C functions directly. Since Swift 5.9, direct C++ interoperability imports many C++ types and functions without wrappers, though not all features are supported.

## Question 013

### Question
What are unsafe pointer types used for?

### Answer
`UnsafePointer`, `UnsafeMutableRawPointer`, and buffer pointers access memory directly for interop and performance. Use `withUnsafeBufferPointer` to scope access safely and avoid escaping pointers beyond their lifetime.

## Question 014

### Question
How do you architect a SwiftUI app?

### Answer
Separate views from state and logic using observable models, keep views small and composable, inject dependencies through the environment or initializers, isolate side effects in services, and drive navigation with state such as `NavigationStack` paths.

## Question 015

### Question
What causes unnecessary SwiftUI view updates?

### Answer
Large observable objects read broadly by many views, unstable identities in `ForEach`, recreating models in view initializers, and heavy computation in `body`. Use `@Observable` for fine-grained tracking, stable IDs, and move work out of `body`.

## Question 016

### Question
How does SwiftUI identity work?

### Answer
Views have structural identity from their position in the hierarchy and explicit identity from `id` values. Changing identity resets state and animations. Conditional branches create different identities, which can cause unexpected state loss.

## Question 017

### Question
How do you persist data in modern Apple apps?

### Answer
Use SwiftData with `@Model` classes for object persistence built on Core Data, Core Data directly for complex needs, SQLite libraries such as GRDB, or files for documents. Choose based on data model complexity and sync requirements.

## Question 018

### Question
How do you implement networking with modern Swift?

### Answer
Use `URLSession` async APIs like `data(for:)`, decode with `Codable`, handle HTTP status codes explicitly, support cancellation through tasks, and abstract the client behind a protocol for testing.

## Question 019

### Question
How do you handle errors across layers?

### Answer
Define domain error types with clear cases, map lower-level errors at boundaries, use typed throws where callers handle specific errors, and present user-facing messages separately from technical details.

## Question 020

### Question
How do you modularize a large Swift codebase?

### Answer
Split features into Swift packages with clear public APIs and `package` access level for internal sharing, keep dependency direction one-way, and build features in isolation with demo apps. This improves build times and ownership.

## Question 021

### Question
How do you reduce Swift compile times?

### Answer
Add explicit type annotations to complex expressions, split large files and modules, avoid heavy type inference in long literal or chained expressions, and measure with `-warn-long-expression-type-checking`. Incremental builds benefit from module boundaries.

## Question 022

### Question
How do you test asynchronous code?

### Answer
Make tests `async` and `await` the code, inject clocks or schedulers to control time, use confirmations for callbacks in Swift Testing, and test actors through their async APIs.

## Question 023

### Question
How does `Sendable` checking affect closures?

### Answer
Closures passed across concurrency boundaries must be `@Sendable` and capture only sendable values. Capturing mutable local variables or non-sendable classes produces errors, encouraging immutable captures.

## Question 024

### Question
When would you use Combine today?

### Answer
For existing reactive pipelines and APIs that publish values, such as `NotificationCenter` publishers. New code often uses async sequences and the Observation framework, which integrate better with structured concurrency.

## Question 025

### Question
How do you implement efficient rendering with Metal from Swift?

### Answer
Create pipelines and buffers once, reuse command queues, triple-buffer dynamic data with semaphores to avoid CPU-GPU stalls, minimize state changes, and use argument buffers for many resources. Profile with Xcode's GPU tools.
