# Object Pascal (Delphi) — Junior

## Question 001

### Question
What is the difference between a unit's interface and implementation sections?

### Answer
The interface declares what other units can use. The implementation supplies the code and can contain declarations private to that unit.

## Question 002

### Question
What is Object Pascal, and where is it used?

### Answer
An object-oriented extension of Pascal used mainly in Delphi (Embarcadero) and Free Pascal/Lazarus. It builds native Windows, macOS, Linux, iOS, and Android applications and is common in long-lived business and engineering desktop software.

## Question 003

### Question
What is the structure of a Delphi unit?

### Answer
`unit Name;`, an `interface` section with public declarations and a `uses` clause, an `implementation` section with code and private declarations, and optional `initialization` and `finalization` sections that run when the unit is loaded and unloaded.

## Question 004

### Question
What is the difference between a procedure and a function?

### Answer
A procedure performs an action and returns no value. A function returns a value through `Result` or its name. Both can take parameters passed by value, `var`, `const`, or `out`.

## Question 005

### Question
What do `var`, `const`, and `out` parameters mean?

### Answer
`var` passes by reference so the routine can modify the caller's variable. `const` prevents modification and lets the compiler pass large values efficiently. `out` is for output only; the initial value should not be read.

## Question 006

### Question
What are the basic string types in Delphi?

### Answer
Since Delphi 2009, `string` is `UnicodeString`, a reference-counted UTF-16 string with copy-on-write. `AnsiString`, `RawByteString`, and `ShortString` exist for legacy and byte-oriented code. Strings are 1-based by default on desktop compilers.

## Question 007

### Question
How do you declare a class?

### Answer
`type TPoint = class private FX: Double; public constructor Create(AX: Double); property X: Double read FX write FX; end;` Fields are typically prefixed with `F`, types with `T`, and parameters with `A`.

## Question 008

### Question
How do you create and free objects?

### Answer
Call the constructor on the class, `Obj := TStringList.Create;`, and release with `Obj.Free;`, which is safe if the reference is `nil`. Use `FreeAndNil` when the variable remains in scope. Objects are not garbage collected on desktop platforms.

## Question 009

### Question
What is a property?

### Answer
A class member that looks like a field but maps reads and writes to fields or methods: `property Name: string read FName write SetName;`. Setters can validate input or trigger updates. Published properties appear in the Object Inspector.

## Question 010

### Question
What are visibility levels in Delphi classes?

### Answer
`strict private`, `private`, `strict protected`, `protected`, `public`, and `published`. Plain `private` is visible to the whole unit; `strict private` only to the class itself. `published` adds RTTI for the form designer and streaming.

## Question 011

### Question
What is the difference between a record and a class?

### Answer
Records are value types allocated inline or on the stack and copied on assignment; they can have methods and operators but no inheritance. Classes are reference types on the heap with inheritance and virtual methods.

## Question 012

### Question
How does exception handling work?

### Answer
Use `try ... except on E: EConvertError do ... end;` to handle errors and `raise` to throw exception objects. `try ... finally` guarantees cleanup. Exceptions are classes derived from `Exception`.

## Question 013

### Question
What is a form in the VCL?

### Answer
A `TForm` descendant representing a window, designed visually with components. Its layout is stored in a `.dfm` file and its code in a `.pas` unit. Event handlers respond to user actions such as `OnClick`.

## Question 014

### Question
What are VCL and FireMonkey?

### Answer
The VCL is Delphi's Windows UI framework wrapping native controls. FireMonkey (FMX) is a cross-platform GPU-accelerated framework for Windows, macOS, iOS, Android, and Linux. Legacy desktop apps mostly use VCL.

## Question 015

### Question
What is the `with` statement, and why is it discouraged?

### Answer
`with Obj do` lets you omit the object name inside a block. It makes code ambiguous when names exist in multiple scopes, breaks debugging tooltips, and can silently bind to the wrong member after changes. Use local variables instead.

## Question 016

### Question
What are dynamic arrays?

### Answer
Arrays declared `array of Integer` whose length is set with `SetLength`. They are reference counted and zero-based. `Length`, `High`, and `Low` return bounds. Assigning shares the array until it is modified with certain operations, so use `Copy` for an independent copy.

## Question 017

### Question
How do you convert between strings and numbers?

### Answer
`IntToStr`, `StrToInt`, `FloatToStr`, `StrToFloat`, and safe variants like `TryStrToInt` or `TryStrToFloat` that return `False` on invalid input. Pass `TFormatSettings` for culture-independent float formatting in files.

## Question 018

### Question
What are sets in Pascal?

### Answer
Collections of ordinal values like `TFontStyles = set of TFontStyle`, supporting `in`, union `+`, difference `-`, and intersection `*`. They are efficient bit sets limited to 256 elements.

## Question 019

### Question
What are enumerated types?

### Answer
Ordinal types with named values: `type TStatus = (stNew, stActive, stClosed);`. They work with `case` statements, sets, and `Ord`. Scoped enums can be enabled with `{$SCOPEDENUMS ON}`.

## Question 020

### Question
How does inheritance and `inherited` work?

### Answer
A class derives from another with `class(TBase)`. Overriding methods call the base implementation with `inherited`. Constructors usually call `inherited Create` first, and destructors call `inherited` last.

## Question 021

### Question
What do `virtual`, `override`, and `abstract` mean?

### Answer
`virtual` declares a method that descendants can override; `override` replaces it in a descendant; `abstract` declares a virtual method without implementation. Forgetting `override` hides the method instead and produces a compiler warning.

## Question 022

### Question
What is `TStringList` used for?

### Answer
A versatile list of strings with optional associated objects, sorting, duplicate handling, name-value pairs, and file loading with `LoadFromFile`. It is one of the most commonly used classes in Delphi code.

## Question 023

### Question
What is the difference between `Free` and `Destroy`?

### Answer
`Destroy` is the virtual destructor. `Free` checks for `nil` and then calls `Destroy`. Always call `Free` rather than `Destroy` directly, and override `Destroy` in your classes.

## Question 024

### Question
What does the `uses` clause do?

### Answer
It lists units whose interface declarations the current unit needs. Units in the interface `uses` clause are visible to dependents; putting them in the implementation `uses` reduces coupling and helps avoid circular references.

## Question 025

### Question
How do you debug a Delphi application?

### Answer
Use IDE breakpoints, watches, the call stack, and evaluate expressions. Enable debug DCUs to step into the RTL, use `OutputDebugString` or logging for production diagnostics, and tools like madExcept or EurekaLog to capture exceptions with stack traces.
