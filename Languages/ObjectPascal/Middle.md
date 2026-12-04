# Object Pascal (Delphi) — Middle

## Question 001

### Question
Why move numerical logic out of a form event handler?

### Answer
A function operating on explicit inputs can run without a window or message loop. Both the form and an automated reference test can then call it.

## Question 002

### Question
How do you refactor a large legacy Delphi form with thousands of lines?

### Answer
Add characterization tests around extractable logic, move calculations and data access into separate units with explicit inputs and outputs, introduce interfaces for services, and keep the form as a thin adapter. Refactor incrementally as features are touched.

## Question 003

### Question
How do you apply MVP or MVVM in Delphi?

### Answer
Define a view interface implemented by the form, put presentation logic in a presenter that depends on the interface, or use LiveBindings or frameworks for MVVM-style binding. Presenters can be unit tested with fake views.

## Question 004

### Question
How do you use dependency injection in Delphi?

### Answer
Pass dependencies through constructors as interfaces, compose them at application startup, or use a container such as Spring4D. Interface reference counting simplifies lifetime management when used consistently.

## Question 005

### Question
What pitfalls arise when mixing object and interface references?

### Answer
If an object implementing a reference-counted interface is also held by an object variable, the interface count may reach zero and free the object while the object variable still points to it. Either use interfaces consistently or disable reference counting for that class.

## Question 006

### Question
How do you migrate a legacy ANSI Delphi application to Unicode?

### Answer
Review string handling where code assumes one byte per character, `PChar` arithmetic, binary file formats, Windows API calls, and database encodings. Use `AnsiString` or `RawByteString` explicitly for byte data and test with non-ASCII input.

## Question 007

### Question
How do you migrate from 32-bit to 64-bit Delphi?

### Answer
Replace `Integer` casts of pointers with `NativeInt` or `IntPtr`, update third-party components and DLLs to 64-bit, review inline assembler, check `Extended` precision changes, and test Windows API calls with pointer-sized parameters.

## Question 008

### Question
How does multithreading work with `TThread` and the Parallel Programming Library?

### Answer
`TThread` provides explicit thread classes with `Execute`. The PPL offers `TTask`, `TParallel.For`, and futures on a thread pool. Shared data needs protection with `TCriticalSection`, `TMonitor`, or `TInterlocked`.

## Question 009

### Question
How do you make a VCL application high-DPI aware?

### Answer
Enable per-monitor v2 DPI awareness in project options, use VCL styles and scaled images through `TVirtualImageList` and `TImageCollection`, avoid hardcoded pixel sizes, and test on mixed-DPI monitors. Older third-party components may not scale correctly.

## Question 010

### Question
How do you call DLL functions written in C from Delphi?

### Answer
Declare external functions with the correct calling convention (`stdcall` or `cdecl`), matching parameter types and alignment, using `PAnsiChar` or `PWideChar` for strings. Free memory using the allocator of the module that allocated it.

## Question 011

### Question
How do you expose Delphi code to .NET or other languages?

### Answer
Build a DLL exporting functions with `stdcall` or `cdecl` and simple types, or implement COM interfaces. Avoid passing Delphi strings, objects, or exceptions across the boundary; use pointers, lengths, and error codes.

## Question 012

### Question
How would you call a Delphi DLL from C#?

### Answer
Declare `[DllImport("solver.dll", CallingConvention = CallingConvention.StdCall)]` functions with blittable types, pass arrays as pointers with lengths, and define memory ownership. Test marshalling carefully with known inputs.

## Question 013

### Question
How do you extract numerical code for verification?

### Answer
Move calculations into pure functions or classes that take input records and return results, free of UI and global state. Then write DUnitX tests with analytic cases and export test vectors for comparison with ports.

## Question 014

### Question
How do you handle floating-point differences between Delphi and .NET?

### Answer
Win32 Delphi may use x87 instructions with 80-bit intermediates, while .NET and Win64 Delphi use SSE with 64-bit doubles, so results can differ in the last bits. Compare with tolerances and avoid depending on exact bit equality.

## Question 015

### Question
How do you manage third-party component dependencies in legacy projects?

### Answer
Inventory components and versions, check vendor support for current Delphi versions, isolate component usage behind wrappers where possible, store sources or packages in version control, and replace abandoned components before upgrades.

## Question 016

### Question
How do you set up continuous integration for Delphi?

### Answer
Use MSBuild with the Delphi command-line compiler on a build agent with the IDE license installed, run DUnitX tests with console runners producing JUnit XML, and archive artifacts. Keep library paths in the project files rather than IDE settings.

## Question 017

### Question
How do you approach database access refactoring from BDE to FireDAC?

### Answer
BDE is obsolete. Replace BDE components with FireDAC equivalents, which have similar dataset interfaces, test SQL dialect differences, update connection management and transactions, and use migration tools such as reFind to automate replacements.

## Question 018

### Question
What are the risks of `Application.ProcessMessages`?

### Answer
It processes pending messages during long operations, allowing users to click buttons again, close the form, or trigger re-entrant code while the original handler is running. Use background threads and disable UI instead.

## Question 019

### Question
How do you implement logging in Delphi applications?

### Answer
Use a logging library or a simple logger interface writing to files with rotation, include timestamps, thread IDs, and severity, and log unhandled exceptions with stack traces via madExcept or EurekaLog. Avoid logging sensitive data.

## Question 020

### Question
How do you serialize objects in Delphi?

### Answer
Use RTTI-based JSON serializers like `TJson.ObjectToJsonString`, `TJsonSerializer`, or libraries like Neon. Control field names with attributes and avoid serializing internal state. For DFM-like persistence, components use streaming of published properties.

## Question 021

### Question
How do you write maintainable SQL in Delphi applications?

### Answer
Keep SQL in dedicated data access units or resources, use parameters, avoid building queries with string concatenation, wrap transactions explicitly, and test queries against a real database in integration tests.

## Question 022

### Question
How do you handle exceptions in background threads?

### Answer
Unhandled exceptions in `TThread.Execute` are stored in `FatalException`, and exceptions in tasks surface when waiting on them. Catch them in the thread, log them, and report to the main thread through `Queue` or task results.

## Question 023

### Question
What are operator overloads for records?

### Answer
Records can define `class operator Add`, `Multiply`, `Equal`, and implicit conversions, making numeric types like vectors or complex numbers natural to use. They do not apply to classes on desktop compilers.

## Question 024

### Question
How do custom managed records help resource management?

### Answer
Since Delphi 10.4, records can define `Initialize`, `Finalize`, and `Assign` operators that run automatically, enabling RAII-style guards for locks or temporary resources.

## Question 025

### Question
How do you modernize the look of a VCL application without a rewrite?

### Answer
Apply VCL styles, replace bitmaps with scalable image collections, adopt modern controls, improve layouts for DPI scaling, and update dialogs. These changes improve user perception at low risk.
