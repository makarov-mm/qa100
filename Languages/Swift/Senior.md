# Swift — Senior

## Question 001

### Question
What should you verify before sharing a Swift data layout with a GPU shader?

### Answer
Compare field offsets, alignment, array stride, and scalar widths on both sides. A small buffer with deliberately distinct field values can reveal padding mistakes.

## Question 002

### Question
How do you plan migration of a large codebase to Swift 6 language mode?

### Answer
Enable strict concurrency warnings module by module, fix isolation and sendability issues starting from leaf modules, annotate legacy APIs with `@preconcurrency` temporarily, and switch modules to Swift 6 mode once clean. Track remaining warnings as a migration metric.

## Question 003

### Question
How do you design concurrency architecture in a complex app?

### Answer
Isolate UI to the main actor, put shared mutable state in actors or isolated services, pass immutable sendable values between layers, use structured concurrency for operations tied to screens, and define clear cancellation behavior on navigation.

## Question 004

### Question
How do you approach interoperability with large Objective-C or C++ codebases?

### Answer
Expose clean, annotated interfaces with nullability and generics for Objective-C, use direct C++ interop or C wrappers for C++, migrate incrementally from the edges, and add tests at boundaries. Avoid rewriting stable low-level code without reason.

## Question 005

### Question
How do you design a Swift package for external consumers?

### Answer
Keep the public API small and documented, use semantic versioning, avoid exposing implementation types, support multiple platforms with availability annotations, enable library evolution only when binary distribution requires it, and provide DocC documentation.

## Question 006

### Question
What is library evolution, and when do you need it?

### Answer
Building with library evolution enables binary compatibility across versions, required for frameworks distributed as binaries. It has performance costs because layouts are resilient. Source-distributed packages usually do not need it.

## Question 007

### Question
How do you ensure performance in GPU-heavy Swift applications?

### Answer
Keep CPU and GPU work pipelined, minimize allocations in render loops, use compute shaders for parallel work, precompute pipeline states, and measure frame time with Metal System Trace. Validate data layouts with automated tests.

## Question 008

### Question
How do you choose between SwiftUI and UIKit or AppKit for a product?

### Answer
SwiftUI is productive for most new screens across Apple platforms. UIKit and AppKit remain necessary for advanced customization, mature components, and some performance-critical views. Mix them with hosting controllers and representables, choosing per screen.

## Question 009

### Question
How do you structure navigation in large SwiftUI apps?

### Answer
Use data-driven navigation with `NavigationStack` paths owned by coordinators or router objects, decouple features through route enums, and support deep links by mapping URLs to paths. Keep navigation state serializable for restoration.

## Question 010

### Question
How do you secure data in Apple platform apps?

### Answer
Store secrets in the Keychain with appropriate accessibility, use data protection classes for files, enforce App Transport Security, avoid logging sensitive data, use CryptoKit for cryptography, and keep authorization on the server.

## Question 011

### Question
How do you approach testing strategy for a large Swift app?

### Answer
Unit test models and services with Swift Testing, test view models without UI, snapshot test key views, run a small number of UI tests for critical flows, and run tests in parallel on CI with stable simulators.

## Question 012

### Question
How do you manage build times and CI for large Xcode projects?

### Answer
Modularize with packages, use explicit modules and build caching, avoid large monolithic targets, parallelize tests, cache dependencies, and monitor build time metrics. Consider generating projects with tools like Tuist for consistency.

## Question 013

### Question
How do you handle backward compatibility with older OS versions?

### Answer
Set deployment targets based on user data, use `#available` and `@available` to adopt new APIs conditionally, provide fallbacks, and test on the oldest supported version. Raising targets periodically reduces complexity.

## Question 014

### Question
How do you approach server-side Swift?

### Answer
Frameworks like Vapor and Hummingbird build on SwiftNIO for non-blocking I/O. Swift offers performance and safety with shared models between client and server. Evaluate ecosystem maturity, deployment on Linux, and team skills.

## Question 015

### Question
How do you ensure accessibility in Swift apps?

### Answer
Use semantic SwiftUI controls, provide accessibility labels, values, and hints, support Dynamic Type and VoiceOver rotors, test with Accessibility Inspector and VoiceOver, and include accessibility in design reviews.

## Question 016

### Question
How do you manage state across a large SwiftUI application?

### Answer
Keep state close to where it is used, share observable models through the environment for app-wide concerns, separate persisted, server, and UI state, and avoid single global stores that cause broad updates.

## Question 017

### Question
How do you diagnose crashes in production?

### Answer
Collect crash reports through Xcode Organizer or services like Crashlytics or Sentry, symbolicate with dSYMs, group by signature, and reproduce with the same OS and device class. Track crash-free sessions per release.

## Question 018

### Question
How do you handle large data processing on device?

### Answer
Stream data instead of loading everything, use Accelerate and SIMD for numeric work, offload heavy computation to background tasks with structured concurrency, and use Metal compute for massively parallel workloads. Respect thermal and battery constraints.

## Question 019

### Question
What are the trade-offs of using Swift macros in a codebase?

### Answer
Macros reduce boilerplate and enable compile-time checks, but add build time, depend on swift-syntax, and can make code harder to debug. Use well-maintained macros and keep custom macros simple.

## Question 020

### Question
How do you review Swift code effectively?

### Answer
Check isolation and sendability, retain cycles in closures, error handling, value versus reference semantics, API naming against Swift guidelines, and performance implications of existentials and copies. Ensure tests cover async behavior.

## Question 021

### Question
How do you plan release management for Apple apps?

### Answer
Use TestFlight for beta testing, phased releases on the App Store, feature flags for risky changes, crash monitoring during rollout, and expedited review only for critical fixes. Keep backend compatibility with older app versions.

## Question 022

### Question
How do you approach cross-platform code sharing with Swift?

### Answer
Share models and business logic in Swift packages across iOS, macOS, watchOS, and server targets, keep platform UI separate, and use conditional compilation sparingly. For Android, evaluate Swift's evolving Android support or keep shared logic in other languages.

## Question 023

### Question
How do you balance safety and performance in Swift?

### Answer
Use safe abstractions by default, measure hot paths, and apply targeted optimizations like `@inlinable`, avoiding existentials, and unsafe buffers only where profiling shows benefit. Encapsulate unsafe code behind safe APIs with tests.

## Question 024

### Question
How do you mentor developers moving to modern Swift?

### Answer
Teach value semantics, protocols with generics, structured concurrency and actors, and SwiftUI's data flow, using real refactors as examples. Review code for concurrency correctness and encourage small, composable types.

## Question 025

### Question
What does a healthy Swift codebase look like to you?

### Answer
Swift 6 language mode with clean concurrency checking, modular packages, value types for models, clear isolation, comprehensive tests, fast builds, accessibility support, crash monitoring, and documented public APIs.
