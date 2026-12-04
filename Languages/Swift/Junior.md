# Swift — Junior

## Question 001

### Question
What does an optional represent?

### Answer
It holds a value or nil. Optional binding lets the program use a non-optional value only in the branch where one exists.

## Question 002

### Question
What is the difference between `let` and `var`?

### Answer
`let` declares a constant whose value cannot be reassigned; `var` declares a mutable variable. For structs, `let` also prevents mutating properties. Prefer `let` unless the value must change.

## Question 003

### Question
How do you unwrap an optional safely?

### Answer
Use `if let value { ... }`, `guard let value else { return }`, optional chaining `user?.name`, or the nil-coalescing operator `name ?? "Unknown"`. Force unwrapping with `!` crashes if the value is nil.

## Question 004

### Question
What is `guard`, and why is it useful?

### Answer
`guard condition else { return }` exits early when a condition fails, keeping the main path unindented. Variables bound with `guard let` remain available after the statement.

## Question 005

### Question
What are Swift's basic collection types?

### Answer
`Array` for ordered elements, `Dictionary` for key-value pairs, and `Set` for unique unordered elements. They are value types with copy-on-write, so copies are cheap until mutated.

## Question 006

### Question
What is type inference in Swift?

### Answer
The compiler deduces types from initial values, so `let count = 0` is `Int`. Annotations are needed when the type cannot be inferred or a different type is intended, like `let ratio: Double = 1`.

## Question 007

### Question
How do functions and argument labels work?

### Answer
Parameters have argument labels used at call sites and parameter names used inside: `func move(from start: Point, to end: Point)` is called as `move(from: a, to: b)`. Use `_` to omit a label.

## Question 008

### Question
What are closures?

### Answer
Self-contained blocks of code that can capture values from their context, written like `{ x in x * 2 }`. Trailing closure syntax allows `numbers.map { $0 * 2 }`. Closures are reference types.

## Question 009

### Question
What are enums with associated values?

### Answer
Enum cases can carry data, such as `case success(Data)` and `case failure(Error)`. `switch` statements extract the values and must be exhaustive, making states explicit.

## Question 010

### Question
How does `switch` differ from other languages?

### Answer
It must be exhaustive, does not fall through by default, and supports pattern matching on ranges, tuples, enum cases with associated values, and `where` clauses.

## Question 011

### Question
What is the difference between a struct and a class?

### Answer
Structs are value types copied on assignment, have memberwise initializers, and do not support inheritance. Classes are reference types with inheritance, deinitializers, and identity. Swift favors structs by default.

## Question 012

### Question
What are protocols?

### Answer
Protocols define requirements for methods and properties that types adopt. They enable polymorphism without inheritance, and extensions can provide default implementations.

## Question 013

### Question
What are extensions?

### Answer
They add methods, computed properties, initializers, and protocol conformances to existing types, including types you do not own, such as adding a `formatted` property to `Double`.

## Question 014

### Question
How does error handling work in Swift?

### Answer
Functions marked `throws` can throw values conforming to `Error`. Callers use `try` inside `do`/`catch`, or `try?` to convert errors to nil, or `try!` to crash on error. Typed throws (`throws(MyError)`) specify the error type.

## Question 015

### Question
What are computed properties and property observers?

### Answer
Computed properties calculate values with `get` (and optional `set`). Property observers `willSet` and `didSet` run code when stored properties change, for example to update the UI.

## Question 016

### Question
What is ARC?

### Answer
Automatic Reference Counting tracks strong references to class instances and frees them when the count reaches zero. It is deterministic, unlike garbage collection, but cannot free reference cycles automatically.

## Question 017

### Question
What is a strong reference cycle, and how do you break it?

### Answer
Two objects referencing each other strongly, or a closure capturing `self` stored by `self`, never reach zero references. Use `weak` or `unowned` references, or capture lists like `[weak self]` in closures.

## Question 018

### Question
What is the difference between `weak` and `unowned`?

### Answer
A `weak` reference is optional and becomes nil when the object is deallocated. An `unowned` reference is non-optional and crashes if accessed after deallocation, so use it only when the referenced object always outlives the reference holder.

## Question 019

### Question
What are access control levels in Swift?

### Answer
`open`, `public`, `package`, `internal` (default), `fileprivate`, and `private`. `open` allows subclassing outside the module, while `public` exposes a type without allowing external subclassing.

## Question 020

### Question
How do you format strings?

### Answer
Use string interpolation `"Value: \(value)"` and the `formatted()` APIs for numbers and dates, such as `value.formatted(.number.precision(.fractionLength(2)))`, which respect the user's locale.

## Question 021

### Question
What is SwiftUI?

### Answer
Apple's declarative UI framework where views are structs describing the UI for the current state. When state changes, SwiftUI recomputes and updates the views. It runs on all Apple platforms.

## Question 022

### Question
What do `@State` and `@Binding` do in SwiftUI?

### Answer
`@State` stores local mutable view state owned by a view. `@Binding` gives a child view read-write access to state owned by a parent. Changing either triggers a view update.

## Question 023

### Question
What is `Codable`?

### Answer
A type alias for `Encodable & Decodable`. Conforming structs can be converted to and from JSON with `JSONEncoder` and `JSONDecoder`, with `CodingKeys` for custom key names.

## Question 024

### Question
How do generics work in Swift?

### Answer
Functions and types take type parameters, like `func largest<T: Comparable>(_ items: [T]) -> T?`. Constraints require protocol conformance, and the compiler specializes generic code for performance.

## Question 025

### Question
What tools do you use to build and test Swift code?

### Answer
Xcode for Apple apps, Swift Package Manager for packages and dependencies, and XCTest or the newer Swift Testing framework with `@Test` and `#expect`. Swift also runs on Linux and Windows for server and tooling code.
