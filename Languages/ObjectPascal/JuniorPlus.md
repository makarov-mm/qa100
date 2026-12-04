# Object Pascal (Delphi) — JuniorPlus

## Question 001

### Question
How can a Delphi procedure release an owned object if an exception occurs?

### Answer
After successful construction, wrap use in a try/finally block and call Free in finally. Establish who owns the object before adding manual cleanup.

## Question 002

### Question
What is component ownership in the VCL?

### Answer
Components created with an owner, `TButton.Create(Self)`, are freed automatically when the owner is destroyed. This differs from parent, which controls visual containment. Objects without an owner must be freed manually.

## Question 003

### Question
What is the difference between `Owner` and `Parent`?

### Answer
`Owner` is responsible for freeing the component. `Parent` is the windowed control that displays it and determines its position. A dynamically created control usually needs both set.

## Question 004

### Question
How do interfaces work in Delphi, and how are they reference counted?

### Answer
Interfaces declare methods, and classes implement them, often inheriting from `TInterfacedObject`. Interface references are reference counted and free the object automatically when the count reaches zero. Mixing object references and interface references to the same instance can cause premature destruction.

## Question 005

### Question
What are generics in Delphi?

### Answer
Parameterized types like `TList<T>`, `TDictionary<TKey, TValue>`, and `TObjectList<T>` in `System.Generics.Collections`. `TObjectList<T>` can own its objects and free them automatically. Generics provide type safety without casts.

## Question 006

### Question
What are anonymous methods?

### Answer
Inline routine values declared with `reference to procedure` types, capturing variables from their context. They are used for callbacks, `TTask.Run`, and sorting comparers. Captured variables live as long as the anonymous method reference.

## Question 007

### Question
How do you sort a list with a custom comparison?

### Answer
Use `TList<T>.Sort(TComparer<T>.Construct(function(const L, R: T): Integer begin Result := CompareValue(L.Value, R.Value); end))`. Return negative, zero, or positive, and avoid subtraction for comparisons that can overflow.

## Question 008

### Question
How do you keep a VCL application responsive during long work?

### Answer
Run the work in a background thread with `TTask.Run` or `TThread`, and update the UI through `TThread.Synchronize` or `TThread.Queue`. Avoid `Application.ProcessMessages`, which causes re-entrancy problems.

## Question 009

### Question
What is the difference between `TThread.Synchronize` and `TThread.Queue`?

### Answer
`Synchronize` runs code on the main thread and waits for completion. `Queue` posts it and continues immediately. `Queue` avoids blocking background threads but captured data must remain valid.

## Question 010

### Question
What are class methods and class variables?

### Answer
Class methods, declared `class function`, operate on the class itself rather than instances, like factory methods. Class variables (`class var`) are shared by all instances. Class constructors and destructors initialize class-level state.

## Question 011

### Question
What is RTTI in Delphi?

### Answer
Run-Time Type Information describes types at runtime. The `System.Rtti` unit allows inspecting and invoking properties, methods, and attributes, used by serialization libraries and dependency injection frameworks.

## Question 012

### Question
What are attributes in Delphi?

### Answer
Custom metadata classes derived from `TCustomAttribute`, applied in square brackets like `[Required]`, and read through RTTI. Frameworks use them for validation, mapping, and serialization rules.

## Question 013

### Question
How do you read and write JSON?

### Answer
Use `System.JSON` classes like `TJSONObject` for manual parsing, or `REST.Json` and `System.JSON.Serializers` for object mapping. Free created JSON objects carefully, since ownership rules apply to nested values.

## Question 014

### Question
How do you access databases in Delphi?

### Answer
FireDAC is the standard data access library, supporting many databases with `TFDConnection`, `TFDQuery`, parameters, and transactions. Use parameterized queries to prevent SQL injection and keep data access out of forms.

## Question 015

### Question
What are data-aware controls, and what are their drawbacks?

### Answer
Controls like `TDBGrid` and `TDBEdit` bind directly to datasets, enabling rapid development. They couple UI to database structure and make business logic hard to test. Many modern Delphi apps use LiveBindings or MVVM-style separation instead.

## Question 016

### Question
What is a frame in VCL?

### Answer
A `TFrame` is a reusable container of components designed like a form, which can be embedded in multiple forms. It promotes reuse of UI sections, though inherited properties and events can be confusing.

## Question 017

### Question
How do you handle Unicode and encodings when reading files?

### Answer
Use `TStreamReader` or `TFile.ReadAllText` with an explicit `TEncoding` such as `TEncoding.UTF8`, and specify encoding when saving `TStringList` content. Legacy ANSI files need the correct code page to avoid corrupted characters.

## Question 018

### Question
What are compiler directives?

### Answer
Instructions in braces like `{$IFDEF DEBUG}`, `{$R+}` for range checking, `{$Q+}` for overflow checking, and `{$WARN}` settings. Enabling range and overflow checks in debug builds catches many bugs.

## Question 019

### Question
What causes "Access violation" errors in Delphi?

### Answer
Accessing freed objects, nil references, out-of-range memory, or calling methods on uninitialized object variables. Enable FastMM full debug mode, range checking, and tools like madExcept to find the cause.

## Question 020

### Question
How do you detect memory leaks?

### Answer
Set `ReportMemoryLeaksOnShutdown := True` with the default FastMM memory manager to get a leak report at exit, or use FastMM's full debug mode for allocation stack traces.

## Question 021

### Question
What are helper classes and record helpers?

### Answer
Helpers extend existing types with new methods without inheritance, like `TStringHelper` providing `'abc'.ToUpper`. Only one helper per type is active in a scope, which limits their use for application code.

## Question 022

### Question
How do you structure code to avoid logic in event handlers?

### Answer
Event handlers should collect input and call methods on separate classes or units containing business logic. This allows reuse and unit testing without forms, a key step in maintaining legacy applications.

## Question 023

### Question
How do you write unit tests in Delphi?

### Answer
Use DUnitX or DUnit to create test fixtures with setup and teardown, assertions, and test cases. Run tests in CI with console runners. Logic extracted from forms is much easier to test.

## Question 024

### Question
What are inline variables?

### Answer
Since Delphi 10.3, variables can be declared inside blocks with type inference: `var Count := 0;`. They limit scope and improve readability, but older compilers and some tools do not support them.

## Question 025

### Question
How do you handle floating-point precision in Delphi?

### Answer
Know the difference between `Single`, `Double`, and `Extended` (which is 80-bit on Win32 but 64-bit on Win64). Use `Double` consistently, compare with tolerances using `SameValue`, and use `Currency` or decimal types for money.
