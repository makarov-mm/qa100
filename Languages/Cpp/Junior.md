# C++ Junior Interview Questions

Question-answer interview preparation file for C++ at Junior level.

## Question 001

### Question
What is C++?

### Answer
C++ is a statically typed, compiled, general-purpose programming language created by Bjarne Stroustrup as an extension of C. It supports several paradigms: procedural programming inherited from C, object-oriented programming with classes and virtual functions, generic programming with templates, and increasingly functional styles with lambdas and ranges. Its core philosophy is zero-overhead abstraction: you do not pay for features you do not use, and abstractions should compile to code as efficient as hand-written low-level code. It gives direct control over memory and hardware, which is why it is used in game engines, browsers, databases, operating systems, embedded systems, trading platforms, and graphics. The language is standardized by ISO, with major versions C++11, 14, 17, 20, 23, and the upcoming C++26.

## Question 002

### Question
What are the stages of building a C++ program?

### Answer
Building happens in several stages. The preprocessor handles directives such as `#include`, `#define`, and `#ifdef`, textually pasting headers and expanding macros to produce a translation unit. The compiler then parses each translation unit independently, checks types, optimizes, and generates an object file (`.o` or `.obj`) containing machine code and a symbol table. Finally, the linker combines object files and libraries, resolving references between them — for example, a function declared in one file and defined in another — and produces an executable or library. Understanding these stages explains common errors: "undefined reference" or "unresolved external symbol" is a linker error meaning a definition is missing, whereas syntax and type errors come from the compiler. Each `.cpp` file is compiled separately, which is why headers exist.

## Question 003

### Question
What is the difference between a header file and a source file?

### Answer
Header files (`.h`, `.hpp`) usually contain declarations: class definitions, function prototypes, templates, constants, and inline functions that other files need to know about. Source files (`.cpp`) contain definitions — the actual function bodies — and are compiled into object files. When a source file includes a header, the preprocessor literally copies the header text into it, so every translation unit sees the same declarations. This separation lets you change an implementation without recompiling every file that uses it, as long as the header stays the same. A common mistake is putting non-inline function definitions or global variable definitions in a header included by several source files, which causes "multiple definition" linker errors. Templates are an exception: they are usually defined entirely in headers.

## Question 004

### Question
What are include guards and `#pragma once`?

### Answer
Include guards prevent a header's contents from being processed more than once in the same translation unit, which would otherwise cause redefinition errors when a header is included through several paths. The classic form wraps the header in `#ifndef MY_HEADER_H`, `#define MY_HEADER_H`, and `#endif`; the second inclusion finds the macro already defined and skips everything. `#pragma once` achieves the same with a single line and is supported by all major compilers, though it is technically non-standard and can misbehave with unusual file system setups such as the same file reachable through different paths or symlinks. Most modern codebases use `#pragma once` for simplicity. Note that guards only protect within one translation unit; they do not prevent multiple-definition errors across different `.cpp` files.

## Question 005

### Question
What is the One Definition Rule (ODR)?

### Answer
The One Definition Rule states that every non-inline function and variable must have exactly one definition in the entire program, while classes, templates, and inline functions may be defined in multiple translation units, provided all definitions are identical token for token. Violating the first part usually produces linker errors such as "multiple definition of `foo`". Violating the second part is more dangerous: if two `.cpp` files define a class `Config` differently, the program is ill-formed, but the compiler and linker often cannot detect it, leading to mysterious crashes or memory corruption at runtime. Common causes are conflicting macro settings across files or two libraries with identically named classes. Using namespaces and keeping definitions in shared headers helps avoid ODR violations.

## Question 006

### Question
What is a namespace?

### Answer
A namespace groups related names — functions, classes, variables — under a common prefix to avoid name collisions between libraries and modules. For example, the standard library lives in `std`, so its `vector` does not conflict with a `vector` defined in your code. You access names with the scope operator: `std::vector<int>`. Namespaces can be nested (`namespace app::network { }` since C++17) and reopened across files. Anonymous namespaces make names local to a translation unit, which is the modern replacement for `static` functions at file scope. `using namespace std;` imports everything and is acceptable in small `.cpp` files, but it should never appear in headers because it pollutes the namespace of every file that includes them and can cause ambiguous calls.

## Question 007

### Question
What are the fundamental data types in C++?

### Answer
C++ provides integer types (`char`, `short`, `int`, `long`, `long long`, each in signed and unsigned versions), floating-point types (`float`, `double`, `long double`), `bool`, character types (`char`, `wchar_t`, `char8_t`, `char16_t`, `char32_t`), and `void`. The standard only specifies minimum ranges, not exact sizes: `int` is at least 16 bits but usually 32, and `long` is 32 bits on Windows but 64 bits on 64-bit Linux, a frequent portability trap. When exact sizes matter — file formats, network protocols, hardware registers — use fixed-width types from `<cstdint>` such as `std::int32_t` and `std::uint64_t`. `std::size_t` is the unsigned type used for sizes and indices. Choosing `double` by default for floating point is usually preferred over `float` unless memory or SIMD throughput matters.

## Question 008

### Question
What happens on integer overflow in C++?

### Answer
Unsigned integer arithmetic is defined to wrap around modulo 2^N: `UINT_MAX + 1` becomes 0. Signed integer overflow, however, is undefined behavior: the compiler assumes it never happens and optimizes accordingly. For example, it may simplify `x + 1 > x` to `true` for a signed `int`, so overflow checks written after the fact can be silently removed. Mixing signed and unsigned values also causes surprises: comparing `-1 < 0u` yields `false`, because `-1` is converted to a huge unsigned value, and `vec.size() - 1` on an empty vector wraps to a huge number. To stay safe, check bounds before performing operations, use wider types for intermediate results, enable warnings like `-Wsign-compare`, and use sanitizers such as `-fsanitize=undefined` during testing.

## Question 009

### Question
What does `sizeof` do?

### Answer
`sizeof` is a compile-time operator that returns the size in bytes of a type or an expression's type, as a `std::size_t`. `sizeof(char)` is always 1 by definition; other sizes depend on the platform. For a struct, the result includes padding inserted for alignment, so `struct { char c; int i; }` is usually 8 bytes, not 5; ordering fields from largest to smallest can reduce padding. For a fixed-size array, `sizeof(arr)` gives the total size, and `sizeof(arr) / sizeof(arr[0])` gives the element count — but only where the array type is visible. A classic bug is using this inside a function that received the array as a parameter: the array has decayed to a pointer, so `sizeof` returns the pointer size. Prefer `std::size` or `std::array::size()`.

## Question 010

### Question
What is `auto` and when should you use it?

### Answer
`auto` tells the compiler to deduce a variable's type from its initializer: `auto it = map.find(key);` is far more readable than spelling out `std::map<std::string, int>::iterator`. It also prevents accidental conversions, since the variable has exactly the initializer's type, and guarantees initialization, because `auto x;` does not compile. Pitfalls: `auto` drops references and top-level `const`, so `auto x = vec[0];` copies the element; use `auto&` or `const auto&` to bind to it. With proxy types such as `std::vector<bool>::reference`, `auto` may capture a proxy instead of a value. Braced initialization with `auto x = {1, 2};` deduces `std::initializer_list<int>`. A sensible rule is to use `auto` when the type is obvious or unimportant, and explicit types when they document intent.

## Question 011

### Question
What does `const` mean in C++?

### Answer
`const` marks something as not modifiable through that name, and the compiler enforces it. A `const int x = 5;` cannot be changed. With pointers, position matters: `const int* p` (pointer to const) prevents modifying the pointed-to value, while `int* const p` (const pointer) prevents changing where the pointer points; reading right to left helps. `const` references (`const std::string& s`) let functions accept arguments without copying and promise not to modify them. A `const` member function (`int size() const;`) promises not to modify the object's observable state and can be called on const objects. Using `const` consistently, called const-correctness, documents intent, prevents accidental modification, and enables some optimizations. Retrofitting it into a large codebase later is painful, so apply it from the start.

## Question 012

### Question
What is `constexpr`?

### Answer
`constexpr` indicates that a value or function can be evaluated at compile time. A `constexpr` variable must be initialized with a constant expression and can be used where compile-time constants are required, such as array sizes or template arguments: `constexpr int kMaxUsers = 100;`. A `constexpr` function can run at compile time when called with constant arguments and also works as an ordinary function at runtime. This moves computation from runtime to compile time — lookup tables, unit conversions, hash values — with no runtime cost. Over successive standards, the rules have been relaxed considerably: loops, local variables, and even dynamic allocation that is freed within the same evaluation are allowed in C++20. `constexpr` should be preferred over `#define` for constants because it is typed and scoped.

## Question 013

### Question
What is a reference?

### Answer
A reference is an alias for an existing object, declared with `&`: `int& r = x;` makes `r` another name for `x`, and modifying `r` modifies `x`. A reference must be initialized when declared, cannot be null in valid code, and cannot be reseated to refer to a different object later. References are used mainly for function parameters, to avoid copying large objects (`const std::vector<int>& v`) or to allow the function to modify the caller's variable (`void increment(int& n)`), and for return values that refer to existing objects, such as `operator[]`. The main danger is a dangling reference: returning a reference to a local variable, or keeping a reference to a vector element after the vector reallocates, results in undefined behavior when the reference is used.

## Question 014

### Question
What is a pointer?

### Answer
A pointer is a variable that stores the memory address of another object. `int* p = &x;` stores the address of `x`, and `*p` dereferences the pointer to access the value. Pointers can be null, can be reassigned to point elsewhere, and support arithmetic for navigating arrays: `p + 1` points to the next element. They are used for dynamic memory, optional references, data structures such as linked lists and trees, and interfacing with C APIs. Dangers include dereferencing a null or uninitialized pointer, using a pointer after the memory it points to has been freed (dangling pointer), and out-of-bounds arithmetic — all undefined behavior. In modern C++, raw pointers should generally be non-owning observers, while ownership is expressed with smart pointers like `std::unique_ptr`.

## Question 015

### Question
What is the difference between a pointer and a reference?

### Answer
Both provide indirect access to an object, but with different properties. A pointer is an object in its own right: it can be null, can be reassigned, can be uninitialized, supports arithmetic, and requires explicit dereferencing with `*` or `->`. A reference is an alias: it must be bound at initialization, cannot be null in valid code, cannot be reseated, and is used with ordinary syntax. As a rule of thumb, use references for parameters and return values when an object must always be present, and pointers when "no object" is a valid state or when you need to change what you refer to. For optional parameters, modern code may also use `std::optional` or `std::optional<std::reference_wrapper<T>>`. Under the hood, both are typically implemented as addresses.

## Question 016

### Question
What is `nullptr`, and why is it preferred over `NULL` or `0`?

### Answer
`nullptr`, introduced in C++11, is a keyword representing the null pointer value, with its own type `std::nullptr_t` that converts to any pointer type but not to integers. `NULL` is a macro typically defined as `0` or `0L`, so it is actually an integer. This matters for overload resolution: given `void f(int)` and `void f(char*)`, calling `f(NULL)` may call the integer version, which is surprising, whereas `f(nullptr)` correctly calls the pointer version. `nullptr` also works correctly in templates, where `0` would be deduced as `int`. Modern C++ code should always use `nullptr` for null pointers. Compilers and tools such as clang-tidy's `modernize-use-nullptr` check can automatically replace old `NULL` usages in legacy codebases.

## Question 017

### Question
What are C-style arrays, and what are their problems?

### Answer
A C-style array, `int a[10];`, is a fixed-size sequence of elements stored contiguously, with the size known at compile time. It is efficient, but it has several problems. It decays to a pointer to its first element when passed to a function, losing its size information, so functions need a separate length parameter. It performs no bounds checking: `a[10]` is undefined behavior that may corrupt memory silently. Arrays cannot be copied or assigned with `=`, and cannot be returned from functions by value. These issues cause many bugs and security vulnerabilities such as buffer overflows. In modern C++, prefer `std::array<int, 10>` for fixed-size arrays, `std::vector` for dynamic ones, and `std::span` (C++20) to pass a view of contiguous data with its size.

## Question 018

### Question
What is `std::array`?

### Answer
`std::array<T, N>` is a fixed-size container that wraps a C-style array with no extra overhead, while behaving like a normal value type. It knows its size (`size()`), can be copied, assigned, compared with `==`, and returned from functions, and it does not decay to a pointer. It provides standard container interfaces — iterators, `begin()`/`end()`, range-based `for` — so it works with algorithms. Element access via `operator[]` is unchecked, while `at()` throws `std::out_of_range` on invalid indices. Because the size is part of the type, `std::array<int, 3>` and `std::array<int, 4>` are different types, and the size must be a compile-time constant. Use it when the number of elements is fixed and known, such as RGB components, matrix rows, or lookup tables.

## Question 019

### Question
What is `std::vector`?

### Answer
`std::vector<T>` is a dynamic array that stores elements contiguously on the heap and grows automatically. `push_back` and `emplace_back` add elements in amortized O(1) time; when capacity is exceeded, the vector allocates a larger buffer, typically 1.5 or 2 times larger, and moves the elements. Random access is O(1), and iteration is very cache-friendly, which makes `vector` the default container in C++ for most use cases. Inserting or erasing in the middle is O(n), because later elements shift. An important rule: reallocation invalidates all pointers, references, and iterators to elements, so keeping a reference to `v[0]` and then calling `push_back` is a classic bug. Use `reserve(n)` when the final size is known to avoid repeated reallocations.

## Question 020

### Question
What is the difference between `size()` and `capacity()` of a vector?

### Answer
`size()` is the number of elements currently stored in the vector; `capacity()` is the number of elements it can hold before it must reallocate memory. Capacity is always greater than or equal to size. When you `push_back` and size equals capacity, the vector allocates a larger block, moves elements there, and frees the old block, which is expensive and invalidates references and iterators. `reserve(n)` increases capacity without changing size, so adding up to `n` elements afterwards causes no reallocation; `resize(n)` changes the size itself, creating or destroying elements. `clear()` sets size to zero but usually keeps the capacity, which allows reuse of the buffer. To release memory, call `shrink_to_fit()`, which is a non-binding request, or swap with an empty vector.

## Question 021

### Question
What is `std::string`?

### Answer
`std::string` is the standard class for owning, mutable sequences of characters. It manages its own memory, grows as needed, and provides operations like concatenation (`+`, `+=`, `append`), searching (`find`, `rfind`), substrings (`substr`), comparison, and conversion with `std::to_string` and `std::stoi`. Unlike C strings, it knows its length, so `size()` is O(1), and it can contain embedded null characters. Most implementations use small string optimization, storing short strings — typically up to 15 or 22 characters — inside the object itself without heap allocation. `c_str()` returns a null-terminated `const char*` for C APIs. Note that `std::string` stores bytes, not Unicode characters: with UTF-8 text, `size()` counts bytes, and indexing can split multi-byte characters.

## Question 022

### Question
What is `std::string_view`?

### Answer
`std::string_view` (C++17) is a lightweight, non-owning view of a sequence of characters, consisting of a pointer and a length. It can be constructed from a `std::string`, a string literal, or a character buffer without copying, which makes it ideal for function parameters that only read text: `void log(std::string_view msg)` accepts all of these efficiently. It supports many read-only string operations, including `substr`, which is O(1) because it just creates another view. The major danger is lifetime: a view does not keep the data alive, so returning a `string_view` to a local string, or creating one from a temporary `std::string` and using it later, results in a dangling view. Also, a `string_view` is not necessarily null-terminated, so passing `data()` to C functions is unsafe.

## Question 023

### Question
What are C-style strings, and why should you be careful with them?

### Answer
A C-style string is an array of `char` terminated by a null character `'\0'`, usually handled through `char*` or `const char*`. String literals like `"hello"` are of type `const char[6]`. Functions from `<cstring>` such as `strlen`, `strcpy`, and `strcat` operate on them by scanning until the terminator. Problems: length computation is O(n); functions like `strcpy` and `sprintf` do not check buffer sizes, causing buffer overflows — a classic source of security vulnerabilities; forgetting the terminator leads to reading past the buffer; and comparing with `==` compares pointers, not contents. In modern C++, use `std::string` for owned text and `std::string_view` for read-only views, converting to C strings only at API boundaries with `c_str()`.

## Question 024

### Question
What is function overloading?

### Answer
Function overloading allows multiple functions with the same name but different parameter lists — different number or types of parameters — in the same scope: `void print(int)`, `void print(double)`, `void print(const std::string&)`. The compiler chooses the best match at compile time through overload resolution, ranking exact matches above promotions and conversions. Return types alone cannot distinguish overloads. Overloading makes APIs more natural, and it is the basis for operator overloading and constructors with different parameters. Pitfalls include ambiguous calls when two overloads match equally well, for instance `print(5L)` with overloads for `int` and `double`, and surprising choices involving implicit conversions, such as a `const char*` argument preferring a `bool` overload over a `std::string` one.

## Question 025

### Question
What are default arguments?

### Answer
Default arguments provide values for parameters that callers can omit: `void connect(const std::string& host, int port = 80);` allows both `connect("example.com")` and `connect("example.com", 8080)`. Defaults must be specified from right to left — once a parameter has a default, all following parameters must too — and should be written in the declaration, typically in the header, not repeated in the definition. Default values are evaluated at each call site, so changing a default in a library header requires recompiling callers. Pitfalls: default arguments on virtual functions are resolved by the static type of the expression, not the dynamic type, so a derived override's defaults may be ignored. Several boolean defaults make calls unreadable, as in `open(path, true, false)`; enums or option structs are clearer.

## Question 026

### Question
What are the ways to pass arguments to a function?

### Answer
By value (`void f(Widget w)`) the function receives its own copy; changes do not affect the caller, and copying large objects can be expensive. By reference (`void f(Widget& w)`) the function works on the caller's object and can modify it; this is an output or in-out parameter. By const reference (`void f(const Widget& w)`) the function reads the caller's object without copying — the standard choice for large read-only inputs like strings and vectors. By pointer (`void f(Widget* w)`) is similar to a reference but allows `nullptr` to mean "no object". Small, cheap types such as `int`, `double`, iterators, and `std::string_view` should be passed by value. Since C++11, passing by value and then moving is also an idiom for parameters that the function will store.

## Question 027

### Question
What is the difference between the stack and the heap?

### Answer
The stack stores local variables and function call frames. Allocation is extremely fast — just moving the stack pointer — and objects are destroyed automatically when they go out of scope, but the stack is small (typically 1–8 MB per thread), so large arrays or deep recursion can cause a stack overflow. The heap (free store) is a large pool of memory for objects whose size is determined at runtime or whose lifetime must extend beyond a scope. Heap allocation via `new`, `std::make_unique`, or containers like `std::vector` is slower, involves an allocator, and requires the memory to be released later. In modern C++, you rarely manage heap memory directly: containers and smart pointers handle it, combining heap flexibility with automatic, scope-based cleanup.

## Question 028

### Question
What do `new` and `delete` do?

### Answer
`new T(args)` allocates memory on the heap and constructs an object there, returning a pointer; `delete p` destroys the object by calling its destructor and frees the memory. For arrays, `new T[n]` must be paired with `delete[] p`; mixing them up (`delete` on an array) is undefined behavior. Manual `new`/`delete` is error-prone: forgetting `delete` leaks memory, deleting twice corrupts the heap, using the pointer after `delete` is use-after-free, and an exception thrown between `new` and `delete` causes a leak. For these reasons, modern C++ guidelines say to avoid naked `new` and `delete` in application code. Use `std::make_unique` or `std::make_shared` for single objects and `std::vector` or `std::string` for dynamic arrays, so that memory is released automatically.

## Question 029

### Question
What is a memory leak?

### Answer
A memory leak occurs when heap memory is allocated but never freed, typically because the last pointer to it is lost. For example, `int* p = new int[100]; p = nullptr;` leaves the array unreachable. Leaks also happen when a function returns early or throws an exception before reaching `delete`, or when objects referring to each other through `std::shared_ptr` form a cycle. In short-lived programs the operating system reclaims memory at exit, but in long-running services, games, and embedded systems, leaks accumulate until the process slows down or crashes. Leaks can also involve other resources such as file handles, sockets, and locks. Prevention relies on RAII and smart pointers; detection uses tools like AddressSanitizer with LeakSanitizer, Valgrind, and the Visual Studio diagnostic tools.

## Question 030

### Question
What is a dangling pointer?

### Answer
A dangling pointer points to memory that is no longer valid: the object it pointed to was deleted, went out of scope, or was moved. Typical cases include returning a pointer or reference to a local variable, keeping a pointer after calling `delete`, holding an iterator or pointer into a `std::vector` that later reallocated, and capturing a local variable by reference in a lambda that runs after the function returns. Dereferencing a dangling pointer is undefined behavior: it may appear to work, return garbage, crash, or create security vulnerabilities such as use-after-free exploits. Setting pointers to `nullptr` after `delete` helps only partially, because other copies may still exist. Clear ownership with smart pointers, avoiding long-lived raw pointers, and AddressSanitizer are the main defenses.

## Question 031

### Question
What is RAII?

### Answer
RAII (Resource Acquisition Is Initialization) is the central C++ idiom for resource management: a resource is acquired in an object's constructor and released in its destructor. Because destructors run automatically when objects go out of scope — including during exception unwinding and early returns — the resource is always released exactly once. Standard examples are `std::vector` and `std::string` for memory, `std::unique_ptr` for heap objects, `std::fstream` for files, and `std::lock_guard` for mutexes. For instance, `std::lock_guard lock(mtx);` locks a mutex and guarantees unlocking at the end of the scope, even if an exception is thrown. RAII eliminates whole classes of leaks and makes code exception-safe without `finally` blocks. When working with C APIs, wrap handles in small RAII classes or `unique_ptr` with custom deleters.

## Question 032

### Question
What is `std::unique_ptr`?

### Answer
`std::unique_ptr<T>` is a smart pointer that exclusively owns a heap object and deletes it automatically when the `unique_ptr` is destroyed. It cannot be copied, only moved, which transfers ownership: `auto p2 = std::move(p1);` leaves `p1` empty. It has essentially zero overhead compared to a raw pointer when using the default deleter. Create it with `std::make_unique<Widget>(args)` (C++14), which is concise and exception-safe. Use `get()` for a non-owning raw pointer, `release()` to give up ownership without deleting, and `reset()` to delete the current object. It supports arrays (`unique_ptr<T[]>`) and custom deleters, for example to call `fclose` on a `FILE*`. `unique_ptr` should be the default choice for owning dynamically allocated objects, including polymorphic objects stored by base pointer.

## Question 033

### Question
What is `std::shared_ptr`?

### Answer
`std::shared_ptr<T>` implements shared ownership through reference counting: several `shared_ptr` instances can point to the same object, and it is deleted when the last one is destroyed or reset. Copying increments the count, destruction decrements it, and these updates are atomic, so the count is thread-safe — although the pointed-to object itself is not automatically protected. Create it with `std::make_shared<T>(args)`, which allocates the object and its control block in a single allocation, improving performance. It is useful when ownership is genuinely shared and lifetimes cannot be determined statically, such as caches or graph nodes. Downsides: atomic counting overhead, larger size, and reference cycles that leak memory. Prefer `unique_ptr` by default and use `shared_ptr` only when shared ownership is really needed.

## Question 034

### Question
What is a class, and what is the difference between `class` and `struct`?

### Answer
A class is a user-defined type that bundles data members and member functions, providing encapsulation: the internal state can be hidden behind a public interface that maintains invariants. In C++, `class` and `struct` are almost identical; the only differences are defaults: members and base classes are `private` by default in a `class` and `public` by default in a `struct`. By convention, `struct` is used for simple aggregates of data with public fields and no invariants, such as `struct Point { double x, y; };`, while `class` is used for types with private state and behavior. Both can have constructors, methods, inheritance, and virtual functions. Following this convention makes code easier to read, since the keyword signals whether the type enforces invariants.

## Question 035

### Question
What are access specifiers?

### Answer
C++ has three access specifiers that control which code can use class members. `public` members are accessible from anywhere and form the class's interface. `private` members are accessible only inside the class's own member functions and its friends; data members are usually private to protect invariants, such as ensuring a balance never becomes negative. `protected` members are accessible inside the class and its derived classes, which is useful for extension points but couples derived classes to implementation details. Access control is enforced at compile time and operates per class, not per object, so a member function can access private members of another object of the same class. The `friend` keyword grants a specific function or class access to private members, which should be used sparingly.

## Question 036

### Question
What is a constructor?

### Answer
A constructor is a special member function with the same name as the class and no return type, called automatically when an object is created to initialize it and establish its invariants. A class can have several overloaded constructors, for example `Rect()`, `Rect(double w, double h)`, and a copy constructor. If you declare no constructors, the compiler generates a default constructor that default-initializes members, which leaves built-in types like `int` uninitialized — a common source of bugs; default member initializers such as `int count = 0;` avoid this. Constructors should fully initialize the object or throw an exception if that is impossible, so that no half-constructed object can be used. Single-argument constructors should usually be marked `explicit` to prevent unintended implicit conversions.

## Question 037

### Question
What is a member initializer list, and why should you use it?

### Answer
A member initializer list initializes data members before the constructor body runs: `Person(std::string name, int age) : name_(std::move(name)), age_(age) {}`. Without it, members are first default-constructed and then assigned in the body, which is less efficient for class types. For some members, the initializer list is mandatory: `const` members, references, and members or base classes without a default constructor cannot be assigned later. An important pitfall is initialization order: members are always initialized in the order they are declared in the class, not the order written in the list. If `b_` is initialized from `a_`, but `b_` is declared first, it will read an uninitialized value; compilers warn about this with `-Wreorder`. Combine initializer lists with default member initializers for clarity.

## Question 038

### Question
What is a destructor?

### Answer
A destructor, written `~ClassName()`, is called automatically when an object's lifetime ends: when a local object goes out of scope, when `delete` is called on a heap object, or when a containing object is destroyed. Its job is to release resources the object owns — memory, files, sockets, locks — which is the foundation of RAII. Members are destroyed automatically after the destructor body runs, in reverse order of declaration, and base class destructors run after derived ones. Destructors take no parameters, cannot be overloaded, and should not throw exceptions: since C++11 they are implicitly `noexcept`, and throwing from one during stack unwinding terminates the program. If a class is designed to be used polymorphically through base pointers, its destructor must be virtual.

## Question 039

### Question
What is the `this` pointer?

### Answer
Inside a non-static member function, `this` is a pointer to the object on which the function was called. Member access like `count_` is implicitly `this->count_`. You use `this` explicitly to disambiguate when a parameter has the same name as a member (`this->name = name;`), to return the current object for method chaining (`return *this;` from `operator=` or builder-style setters), to pass the current object to other functions, and to compare object identity, for example to guard against self-assignment with `if (this == &other)`. In a `const` member function, `this` has type `const T*`, which is why you cannot modify members there. Static member functions have no `this`. Lambdas inside member functions must capture `this` to access members, which can create dangling references if the lambda outlives the object.

## Question 040

### Question
What is a `const` member function?

### Answer
A member function declared with `const` after its parameter list, such as `int size() const;`, promises not to modify the object's observable state. Inside it, `this` points to a const object, so assigning to members or calling non-const member functions is a compile error. Only const member functions can be called on const objects or through const references, so if you forget to mark getters as `const`, users holding a `const Widget&` cannot call them — a common source of frustrating errors. You can overload by constness, providing `const T& operator[](size_t) const` and `T& operator[](size_t)`. The `mutable` keyword allows specific members, such as caches or mutexes, to be modified even in const functions, preserving logical constness while allowing internal bookkeeping.

## Question 041

### Question
What are static members of a class?

### Answer
Static data members belong to the class as a whole rather than to individual objects; there is exactly one copy shared by all instances, such as an instance counter or a shared configuration value. Since C++17, they can be defined directly in the class with `inline static int count = 0;`; before that, they needed a separate definition in one `.cpp` file. Static member functions do not have a `this` pointer, so they can access only static members; they are called with `ClassName::function()` and are often used as factory functions or utilities, such as `Color::fromHex("#fff")`. Be careful with static mutable state: it is effectively global, can introduce hidden dependencies and thread-safety problems, and its initialization order across translation units is not guaranteed.

## Question 042

### Question
What is a copy constructor?

### Answer
A copy constructor creates a new object as a copy of an existing one: `Widget(const Widget& other)`. It is called when an object is initialized from another of the same type (`Widget b = a;`), passed by value, or returned by value when copy elision does not apply. If you do not declare one, the compiler generates a memberwise copy, which is correct for members such as `int`, `std::string`, and `std::vector`. It is wrong, however, for classes owning raw resources: copying a class with a raw `char*` buffer produces two objects pointing to the same memory — a shallow copy — and both destructors will free it, causing a double free. Such classes need a custom copy constructor that performs a deep copy, or should disable copying with `= delete`.

## Question 043

### Question
What is the copy assignment operator?

### Answer
The copy assignment operator, `Widget& operator=(const Widget& other)`, replaces the contents of an existing object with a copy of another. It differs from the copy constructor in that the target already holds state, which may need to be released first. A correct implementation must handle self-assignment (`a = a`), avoid leaking the old resources, and remain safe if allocation throws. The copy-and-swap idiom solves these elegantly: take the parameter by value, which makes the copy, then swap its contents with `*this`; the old state is destroyed with the temporary. The operator returns `*this` by reference to allow chaining like `a = b = c`. As with the copy constructor, the compiler-generated version is fine when all members manage themselves correctly.

## Question 044

### Question
What is the Rule of Three?

### Answer
The Rule of Three states that if a class needs a user-defined destructor, copy constructor, or copy assignment operator, it almost certainly needs all three. The reason is that a custom destructor usually indicates the class manages a resource, such as a raw pointer or file handle, and then the compiler-generated copy operations perform shallow copies, leading to double frees or leaks. For example, a class that `delete[]`s a buffer in its destructor must also deep-copy the buffer in copy operations, or disable them. With C++11 move semantics, this became the Rule of Five, adding the move constructor and move assignment operator. The modern recommendation is the Rule of Zero: use members like `std::vector` and `std::unique_ptr` that manage themselves, so none of these functions are needed.

## Question 045

### Question
What is inheritance?

### Answer
Inheritance lets a class (derived class) build on another class (base class), reusing its members and forming an "is-a" relationship: `class Circle : public Shape { ... };`. With `public` inheritance, the base class's public interface remains public in the derived class, and a `Circle` can be used wherever a `Shape&` or `Shape*` is expected. Derived classes can add members and override virtual functions to customize behavior. Constructors are not inherited by default (C++11 allows `using Base::Base;`), and base constructors run before derived ones. `protected` and `private` inheritance express implementation reuse rather than "is-a" and are rarely used. Overusing inheritance for code reuse creates rigid, tightly coupled hierarchies, so prefer composition — holding an object as a member — unless polymorphic substitution is needed.

## Question 046

### Question
What is a virtual function?

### Answer
A virtual function is a member function declared with `virtual` in a base class that derived classes can override, with the call resolved at runtime based on the object's actual type: dynamic dispatch. If `Shape` declares `virtual double area() const;` and `Circle` overrides it, then `Shape& s = circle; s.area();` calls `Circle::area()`. Without `virtual`, the call would be resolved by the static type and call `Shape::area()`. Dynamic dispatch is typically implemented with a vtable: each polymorphic class has a table of function pointers, and each object stores a hidden pointer to it. The cost is a small indirection per call and an inability to inline in many cases. Virtual functions called from constructors and destructors do not dispatch to derived overrides, a classic surprise.

## Question 047

### Question
What do `override` and `final` do?

### Answer
`override`, written after a member function declaration, tells the compiler that the function is intended to override a virtual function from a base class. If it does not actually override anything — because of a typo in the name, a different parameter type, or a missing `const` — compilation fails instead of silently creating a new, unrelated function that never gets called polymorphically. This catches a very common class of bugs, so every override should be marked `override`; compilers can warn when it is missing. `final` prevents further overriding of a virtual function in derived classes, or, when applied to a class (`class Circle final`), prevents inheriting from it entirely. `final` documents design intent and can enable devirtualization optimizations, where the compiler calls the function directly instead of through the vtable.

## Question 048

### Question
What is an abstract class and a pure virtual function?

### Answer
A pure virtual function is declared with `= 0`: `virtual double area() const = 0;`. It specifies an interface that derived classes must implement. A class containing at least one pure virtual function is abstract: you cannot create instances of it directly, but you can use pointers and references to it. A derived class that does not override all pure virtual functions remains abstract. Abstract classes are C++'s way of defining interfaces, such as `class Logger { public: virtual ~Logger() = default; virtual void log(std::string_view) = 0; };`, allowing code to depend on the interface rather than concrete implementations — useful for testing with mock implementations and for plugin-style designs. A pure virtual function can still have a definition that derived classes call explicitly.

## Question 049

### Question
Why should a base class have a virtual destructor?

### Answer
If you delete a derived object through a pointer to its base class — `Base* p = new Derived; delete p;` — and the base destructor is not virtual, the behavior is undefined. In practice, only the `Base` destructor runs, so the derived part's resources, such as a `std::vector` member of `Derived`, are leaked, and the object may be partially destroyed. Declaring `virtual ~Base() = default;` ensures the correct derived destructor runs first, followed by the base destructor. The same applies when `std::unique_ptr<Base>` holds a derived object. The guideline: a base class destructor should be either public and virtual, if the class is meant to be used polymorphically, or protected and non-virtual, if deletion through base pointers should be prevented entirely.

## Question 050

### Question
What is polymorphism in C++?

### Answer
Polymorphism means using a single interface to work with objects of different types. C++ supports two main forms. Runtime (dynamic) polymorphism uses inheritance and virtual functions: a `std::vector<std::unique_ptr<Shape>>` can hold circles and rectangles, and calling `shape->draw()` invokes the right implementation for each, decided at runtime. Compile-time (static) polymorphism uses templates and function overloading: a function template `template <typename T> void drawAll(const std::vector<T>&)` works with any type that has a `draw()` method, resolved at compile time with no virtual call overhead. Runtime polymorphism is flexible when types are only known at runtime; compile-time polymorphism is faster and allows inlining but increases code size and compile times. Modern C++ also offers `std::variant` with `std::visit` as a closed-set alternative.

## Question 051

### Question
What is the difference between `enum` and `enum class`?

### Answer
A plain (unscoped) `enum Color { Red, Green };` injects its enumerator names into the surrounding scope, so `Red` can collide with other names, and enumerators implicitly convert to integers, allowing nonsense like `Color c = Red; int x = c + 5;` or comparing colors with unrelated enums. A scoped `enum class Color { Red, Green };` (C++11) keeps names inside the enum, requiring `Color::Red`, and does not implicitly convert to integers; you need `static_cast<int>(c)` or `std::to_underlying(c)` in C++23. Both allow specifying the underlying type, such as `enum class Flags : std::uint8_t`, which controls size and enables forward declaration. Modern code should prefer `enum class` for type safety. Plain enums are still used for legacy APIs and some bit-flag patterns, though scoped enums with overloaded operators work there too.

## Question 052

### Question
What is a range-based `for` loop?

### Answer
The range-based `for` loop (C++11) iterates over every element of a container or range: `for (const auto& item : items) { ... }`. It works with any type that provides `begin()` and `end()`, including standard containers, arrays, initializer lists, and strings. The choice of loop variable matters: `auto item` copies each element, `auto& item` allows modification, and `const auto& item` reads without copying, which is the usual default for non-trivial types. C++20 added an init statement: `for (auto v = getValues(); auto x : v)`. Pitfalls: modifying the container's size inside the loop, such as `push_back` into a vector, invalidates iterators and causes undefined behavior; and looping over a temporary's member, like `for (auto x : getObject().items())`, may dangle because the temporary dies before the loop runs (fixed in C++23).

## Question 053

### Question
How does `switch` work, and what is fallthrough?

### Answer
`switch` selects a branch based on an integral or enumeration value: `switch (cmd) { case Cmd::Start: start(); break; case Cmd::Stop: stop(); break; default: log(); }`. Case labels must be compile-time constants. Execution jumps to the matching label and continues until a `break`, `return`, or the end of the switch — so forgetting `break` causes fallthrough into the next case, a classic bug. When fallthrough is intentional, mark it with `[[fallthrough]];` (C++17) to document intent and silence warnings. Declaring variables inside a case requires braces to create a scope. Switching over an `enum class` without a `default` lets compilers warn about unhandled enumerators (`-Wswitch`), which helps when new values are added. `switch` cannot be used with strings directly; use `if` chains or maps instead.

## Question 054

### Question
What is `std::map`?

### Answer
`std::map<Key, Value>` is an ordered associative container that stores key-value pairs sorted by key, typically implemented as a red-black tree. Lookup, insertion, and removal are O(log n), and iteration yields keys in sorted order. Keys must be comparable with `<`, or you can supply a custom comparator. An important pitfall: `map[key]` inserts a default-constructed value if the key does not exist, so using it just to check presence silently grows the map, and it cannot be used on a const map. Use `find`, `contains` (C++20), or `at`, which throws if missing, for lookups. Use `insert`, `emplace`, or `try_emplace` to add elements without overwriting. Because each node is a separate heap allocation, `std::map` has poor cache locality compared to sorted vectors or hash maps.

## Question 055

### Question
What is `std::unordered_map`, and how does it differ from `std::map`?

### Answer
`std::unordered_map` is a hash table: keys are hashed into buckets, giving average O(1) lookup, insertion, and removal, compared to O(log n) for `std::map`. Elements are not ordered, and iteration order can change after rehashing. Keys require a hash function (`std::hash` specialization) and equality comparison; for custom key types you must provide both. Choose `unordered_map` for fast lookups when order is irrelevant, and `std::map` when you need sorted iteration, range queries with `lower_bound`, or stable performance without worst-case hash collisions. In practice, the standard `unordered_map` is node-based and not the fastest hash table available; libraries such as Abseil's `flat_hash_map` or `boost::unordered_flat_map` are significantly faster. Rehashing invalidates iterators, though not references to elements.

## Question 056

### Question
What is an iterator?

### Answer
An iterator is an object that points to an element in a container and can move through the sequence, generalizing pointers. Containers provide `begin()`, pointing to the first element, and `end()`, pointing one past the last; dereferencing (`*it`) accesses the element, and `++it` advances. Iterators decouple algorithms from containers: `std::sort`, `std::find`, and others work on any iterator range. They come in categories with different capabilities: input, forward, bidirectional (for `std::list`), random access (for `std::vector`), and contiguous. Iterators can be invalidated by container modifications: for example, `vector::push_back` may invalidate all iterators, and `erase` invalidates iterators to the erased element and after it. Using an invalidated iterator is undefined behavior, a common source of hard-to-find bugs.

## Question 057

### Question
What are some commonly used standard algorithms?

### Answer
The `<algorithm>` and `<numeric>` headers provide well-tested, optimized generic functions operating on iterator ranges. Common ones: `std::sort` and `std::stable_sort` for sorting; `std::find` and `std::find_if` for searching; `std::count_if`; `std::any_of`, `std::all_of`, `std::none_of`; `std::transform` to map elements; `std::accumulate` and `std::reduce` to fold values; `std::min_element` and `std::max_element`; `std::binary_search` and `std::lower_bound` on sorted ranges; `std::remove_if` with `erase`; `std::reverse`; and `std::unique`. C++20 added range versions like `std::ranges::sort(v)`, which accept containers directly. Using algorithms instead of hand-written loops makes intent clearer, reduces off-by-one errors, and often yields better performance. Most take lambdas to customize behavior.

## Question 058

### Question
What is a lambda expression?

### Answer
A lambda is an anonymous function object defined inline: `[capture](params) { body }`. For example, `std::sort(v.begin(), v.end(), [](const Person& a, const Person& b) { return a.age < b.age; });`. The capture list specifies which local variables the lambda can use: `[x]` copies `x`, `[&x]` references it, `[=]` copies everything used, `[&]` references everything used, and `[this]` captures the current object. The return type is usually deduced. Lambdas are commonly used with algorithms, callbacks, and threads. The main pitfall is capturing by reference when the lambda outlives the scope — for instance, stored as a callback or run in another thread — creating dangling references. By default, captured copies are const inside the lambda; `mutable` allows modifying them.

## Question 059

### Question
What is a function template?

### Answer
A function template defines a family of functions parameterized by types: `template <typename T> T maxOf(T a, T b) { return a > b ? a : b; }`. When you call `maxOf(3, 5)`, the compiler deduces `T = int` and generates a concrete function (instantiation); calling it with `double` generates another. Templates provide compile-time polymorphism with no runtime overhead. The template body is checked fully only when instantiated, which is why templates are usually defined in headers: the compiler needs the full definition at the point of use. Errors in template code historically produced very long error messages; C++20 concepts improve this by constraining which types are allowed, such as `template <std::integral T>`. Deduction requires consistent types: `maxOf(3, 5.0)` fails because `T` cannot be both `int` and `double`.

## Question 060

### Question
What is a class template?

### Answer
A class template defines a family of classes parameterized by types or values: `template <typename T> class Stack { std::vector<T> items_; public: void push(const T& v); T pop(); };`. Users instantiate it with specific types, `Stack<int>` or `Stack<std::string>`, and each instantiation is a distinct type. Standard containers like `std::vector<T>` and smart pointers like `std::unique_ptr<T>` are class templates. Templates can also take non-type parameters, as in `std::array<int, 10>`. Since C++17, class template argument deduction (CTAD) lets the compiler deduce arguments from constructor calls: `std::vector v{1, 2, 3};` becomes `std::vector<int>`. Member functions of class templates are usually defined in the header, and only the member functions actually used are instantiated, which keeps compilation manageable.

## Question 061

### Question
How do exceptions work in C++?

### Answer
Exceptions signal errors that cannot be handled locally. Code `throw`s an object, typically derived from `std::exception`, such as `throw std::runtime_error("file not found");`. The runtime unwinds the stack, destroying local objects (which is why RAII matters) until it finds a matching `catch` block in a `try`. Catch by const reference: `catch (const std::exception& e) { log(e.what()); }`, which avoids slicing and copying. Catch blocks are tested in order, so more specific types must come first. If no handler is found, `std::terminate` is called. Exceptions should be used for exceptional conditions, not normal control flow, since throwing is relatively expensive. Some domains, such as games and embedded systems, disable exceptions and use error codes or `std::expected` (C++23) instead.

## Question 062

### Question
What are the standard exception types?

### Answer
The standard library defines a hierarchy rooted at `std::exception`, whose virtual `what()` method returns a description. `std::logic_error` represents programming errors that could be detected before running, with subclasses `std::invalid_argument`, `std::out_of_range` (thrown by `vector::at`), `std::length_error`, and `std::domain_error`. `std::runtime_error` represents errors detectable only at runtime, with subclasses like `std::overflow_error`, `std::range_error`, and `std::system_error`, which carries an `std::error_code` from the operating system. Other notable exceptions are `std::bad_alloc` when `new` fails, `std::bad_cast` from a failed `dynamic_cast` on references, and `std::bad_optional_access`. Custom exceptions should usually derive from `std::runtime_error` or `std::logic_error` so callers can catch them generically.

## Question 063

### Question
What is `std::optional`?

### Answer
`std::optional<T>` (C++17) represents a value that may or may not be present, replacing sentinel values like `-1` or `nullptr` and output parameters. A function like `std::optional<User> findUser(int id)` returns either a `User` or `std::nullopt`. Check with `if (opt)` or `has_value()`, and access with `*opt`, `opt->member`, or `value()`, which throws `std::bad_optional_access` when empty. `value_or(default)` provides a fallback. The value is stored inside the optional itself, with no heap allocation. C++23 adds monadic operations `and_then`, `transform`, and `or_else` for chaining. Dereferencing an empty optional with `*` is undefined behavior, a common bug. Use `optional` for "no value" results that are normal, and exceptions or `std::expected` when you need to describe why something failed.

## Question 064

### Question
What is operator overloading?

### Answer
Operator overloading lets user-defined types work with operators like `+`, `==`, `<<`, and `[]`, making code natural for mathematical or container-like types: `Vector3 c = a + b;`. Operators are implemented as functions named `operator+` and so on, either as members or free functions. Symmetric binary operators like `+` and `==` are usually free functions (often `friend`s) so that conversions apply to both operands. `operator<<` for printing to `std::ostream` must be a free function. Since C++20, defining `operator==` lets the compiler generate `!=`, and `operator<=>` (three-way comparison) can generate all relational operators, often with `= default`. Overloads should follow intuitive semantics: `+` should not modify operands, and `==` should be consistent with copying. Surprising overloads make code harder to read.

## Question 065

### Question
What is uniform (brace) initialization, and what is narrowing?

### Answer
C++11 introduced brace initialization, `int x{5};`, `std::vector<int> v{1, 2, 3};`, `Point p{1.0, 2.0};`, as a uniform syntax usable in almost every context. A key benefit is that it prohibits narrowing conversions: `int x{3.7};` or `char c{1000};` is a compile error rather than a silent truncation. It also avoids the "most vexing parse", where `Widget w();` declares a function instead of an object. A notable pitfall involves `std::initializer_list` constructors: `std::vector<int> v{10, 5};` creates a vector with two elements, 10 and 5, whereas `std::vector<int> v(10, 5);` creates ten elements with value 5. Empty braces `T x{};` value-initialize, giving zero for built-in types, which is a simple way to avoid uninitialized variables.

## Question 066

### Question
What are the C++ cast operators?

### Answer
C++ provides four named casts that make intent explicit and are easy to search for. `static_cast` performs well-defined conversions checked at compile time: numeric conversions, converting `void*` to a typed pointer, and upcasts or unchecked downcasts within an inheritance hierarchy. `dynamic_cast` performs checked downcasts for polymorphic types at runtime, returning `nullptr` for pointers or throwing `std::bad_cast` for references on failure. `const_cast` adds or removes `const`; modifying an object that was originally declared const through it is undefined behavior. `reinterpret_cast` reinterprets bits between unrelated types, such as a pointer to an integer, and is highly unsafe. C-style casts `(int)x` try these in sequence and can silently perform dangerous conversions, so they should be avoided in C++ code.

## Question 067

### Question
What is the difference between `typedef` and `using`?

### Answer
Both create type aliases: `typedef std::vector<int> IntList;` and `using IntList = std::vector<int>;` are equivalent. The `using` syntax (C++11) is generally preferred because it reads left to right like an assignment and is much clearer for function pointer types: `using Callback = void(*)(int);` versus `typedef void (*Callback)(int);`. More importantly, `using` supports alias templates, which `typedef` cannot express: `template <typename T> using Map = std::map<std::string, T>;` lets you write `Map<int>`. Aliases do not create new types; `IntList` and `std::vector<int>` are completely interchangeable, so they do not provide type safety. To create a distinct type, for example to prevent mixing user IDs and order IDs, define a small wrapper struct instead.

## Question 068

### Question
What are `std::pair`, `std::tuple`, and structured bindings?

### Answer
`std::pair<A, B>` holds two values accessed via `first` and `second`; it is used by maps for key-value entries. `std::tuple<A, B, C...>` generalizes this to any number of values, accessed with `std::get<0>(t)` or by type. They are convenient for returning multiple values from a function, though a named struct is often clearer for public APIs because `first` and `std::get<2>` carry no meaning. Structured bindings (C++17) unpack them into named variables: `auto [name, age] = getPerson();`, or when iterating a map, `for (const auto& [key, value] : map)`. Structured bindings also work with arrays and structs with public members. `std::tie` can unpack into existing variables and is commonly used to implement lexicographic comparisons.

## Question 069

### Question
How do console input and output work with iostreams?

### Answer
The `<iostream>` header provides `std::cout` for standard output, `std::cerr` for unbuffered error output, `std::clog`, and `std::cin` for input. Output uses `<<` (`std::cout << "x = " << x << '\n';`), and input uses `>>`, which skips whitespace and parses values. After a failed parse, such as reading a letter into an `int`, the stream enters a fail state and further reads do nothing until `clear()` is called, a common beginner trap; `std::getline` reads whole lines. `std::endl` writes a newline and flushes the buffer, which is slow when called repeatedly, so prefer `'\n'` unless flushing is needed. For performance-critical I/O, `std::ios::sync_with_stdio(false)` speeds up streams. C++20's `std::format` and C++23's `std::print` provide safer, faster formatted output.

## Question 070

### Question
How do you read and write files in C++?

### Answer
The `<fstream>` header provides `std::ifstream` for reading, `std::ofstream` for writing, and `std::fstream` for both. They follow RAII: opening happens in the constructor, `std::ifstream in("data.txt");`, and the file is closed automatically by the destructor. Always check whether opening succeeded with `if (!in)` or `is_open()`, since failures, such as a missing file or no permission, do not throw by default. Read line by line with `while (std::getline(in, line))`, or token by token with `>>`. For binary data, open with `std::ios::binary` and use `read`/`write`. Writing with `std::ofstream` truncates existing files unless you specify `std::ios::app`. `std::filesystem` (C++17) complements streams with portable path handling, directory iteration, existence checks, and file sizes.

## Question 071

### Question
What is undefined behavior?

### Answer
Undefined behavior (UB) is any operation for which the C++ standard imposes no requirements: the program may crash, produce wrong results, appear to work correctly, or behave differently with another compiler or optimization level. Common sources: dereferencing null or dangling pointers, out-of-bounds array access, reading uninitialized variables, signed integer overflow, data races, using an object after it was destroyed, and violating type aliasing rules. The compiler assumes UB never happens and optimizes based on that assumption, which can produce surprising results, such as removing null checks that appear after a dereference. UB is dangerous because it may not show up in testing. Defenses include compiler warnings, sanitizers (`-fsanitize=address,undefined`), static analyzers, and preferring safe abstractions such as containers and smart pointers.

## Question 072

### Question
Why are uninitialized variables dangerous?

### Answer
Local variables of built-in types — `int`, `double`, pointers — that are declared without an initializer have indeterminate values: `int count; count++;` reads whatever bytes happen to be on the stack. Reading such a value is undefined behavior, and the resulting bugs are notoriously hard to reproduce because the value differs between runs, builds, and machines; debug builds may fill memory with patterns that hide or reveal the bug. Class members of built-in types are also left uninitialized by a default constructor unless initialized explicitly. Always initialize variables when declaring them: `int count = 0;`, `int count{};`, or default member initializers like `double ratio = 1.0;` in classes. Compiler warnings such as `-Wuninitialized`, static analyzers, and MemorySanitizer help detect remaining cases. C++26 makes such reads erroneous behavior rather than full UB.

## Question 073

### Question
What is the difference between scope and lifetime?

### Answer
Scope is a compile-time concept: the region of source code where a name is visible, such as inside a block `{ }`, a function, a class, or a namespace. Lifetime is a runtime concept: the period during which an object exists in memory. For local variables, the two coincide: the object is created when execution reaches its declaration and destroyed at the end of the enclosing block. But they can differ. A `static` local variable has block scope but lives until the program ends. A heap object created with `new` has no scope at all and lives until deleted, while the pointer to it may go out of scope, causing a leak. Temporaries normally die at the end of the full expression. Bugs arise when references outlive the objects they refer to.

## Question 074

### Question
What does the `inline` keyword mean in modern C++?

### Answer
Historically, `inline` suggested that the compiler substitute the function body at the call site to avoid call overhead. Modern compilers make inlining decisions themselves, largely ignoring the hint. Today, the main meaning of `inline` concerns the One Definition Rule: an inline function or variable may be defined in multiple translation units, as long as the definitions are identical, without causing "multiple definition" linker errors. This is why functions defined in headers must be `inline` unless they are templates or defined inside a class body (which are implicitly inline). C++17 extended this to variables: `inline constexpr int kMax = 100;` or `inline static` class members can be defined in headers. Compilers provide separate attributes, such as `__forceinline` or `[[gnu::always_inline]]`, to force inlining.

## Question 075

### Question
What is `std::move`, at a basic level?

### Answer
`std::move` does not move anything by itself; it casts its argument to an rvalue reference, signalling that the object may be "moved from" — its resources can be stolen rather than copied. When the result is passed to a move constructor or move assignment, the target takes over the source's internal buffer: for `std::string` or `std::vector`, this means copying a pointer and size instead of all the data, making transfers cheap. Example: `names.push_back(std::move(name));` avoids copying a long string. After a move, the source is in a valid but unspecified state; you can assign a new value to it or destroy it, but should not rely on its contents. Do not `std::move` a local variable in a `return` statement, since that can prevent copy elision.

## Question 076

### Question
What is `std::set`, and when would you use it?

### Answer
`std::set<T>` is an ordered container of unique elements, usually implemented as a balanced binary search tree, like `std::map` but without values. Insertion, search, and removal are O(log n), duplicates are silently ignored (`insert` returns a pair indicating whether insertion happened), and iteration yields elements in sorted order. Use it when you need to maintain a sorted collection of unique items, check membership, or find neighbors with `lower_bound` and `upper_bound`. `std::unordered_set` offers average O(1) membership tests without ordering. `std::multiset` allows duplicates. Elements in a set are immutable through iterators, because changing them would break the ordering; to modify one, erase it and insert the new value, or use `extract` (C++17) to change a node without reallocating.

## Question 077

### Question
When would you use `std::list` or `std::deque` instead of `std::vector`?

### Answer
`std::list` is a doubly linked list: insertion and removal anywhere are O(1) given an iterator, and iterators and references stay valid when other elements are added or removed. It also supports `splice` to move nodes between lists without copying. However, each element is a separate heap allocation with two extra pointers, and traversal is cache-unfriendly, so in practice `std::vector` is often faster even for middle insertions on moderate sizes. `std::deque` is a sequence of fixed-size blocks that supports O(1) insertion at both ends and random access; it never moves existing elements when growing at the ends, so references remain valid on `push_back`/`push_front`. Use `deque` for queues, and `list` only when stable iterators or splicing are genuinely required. Measure before choosing.

## Question 078

### Question
What is the erase-remove idiom?

### Answer
`std::remove` and `std::remove_if` do not actually remove elements from a container, because algorithms work on iterators and cannot change a container's size. Instead, they move the elements to keep toward the front and return an iterator to the new logical end; the remaining elements at the back have unspecified values. To really remove them, you combine the call with the container's `erase`: `v.erase(std::remove_if(v.begin(), v.end(), isNegative), v.end());`. Forgetting the `erase` call is a classic bug, since the vector's size stays unchanged. C++20 simplifies this with `std::erase(v, value)` and `std::erase_if(v, predicate)`, which work for all standard containers. For `std::list`, member functions `remove` and `remove_if` are more efficient because they relink nodes.

## Question 079

### Question
How long does a temporary bound to a `const` reference live?

### Answer
Normally, a temporary object is destroyed at the end of the full expression in which it is created. However, when a temporary is bound directly to a `const T&` (or `T&&`) local reference, its lifetime is extended to match the reference: `const std::string& s = makeString();` keeps the returned string alive while `s` is in scope. This is why passing temporaries to functions taking `const T&` parameters is safe. The extension does not apply transitively: binding a reference to a member of a temporary returned through a function call, or returning a reference to a temporary from a function, leaves you with a dangling reference. For example, `const auto& name = getUser().name();` dangles if `name()` returns a reference into the temporary user object. Storing the value instead avoids the issue.

## Question 080

### Question
What are the main C++ compilers?

### Answer
The three major compilers are GCC (GNU Compiler Collection), the standard on Linux; Clang, based on LLVM, known for clear diagnostics and tooling such as clang-tidy and clang-format, and the default on macOS through Apple Clang; and MSVC (Microsoft Visual C++), the standard on Windows with Visual Studio. Each supports C++ standards to a slightly different degree, so cppreference's compiler support tables are useful when adopting new features. They also differ in flags (`-O2` versus `/O2`), warnings, extensions, ABI, and standard library implementations: libstdc++ (GCC), libc++ (Clang/LLVM), and Microsoft's STL. Writing portable code means compiling with more than one compiler in CI, avoiding non-standard extensions, and using a build system such as CMake to abstract compiler differences.

## Question 081

### Question
Why are compiler warnings important, and which flags should you use?

### Answer
Many C++ bugs — uninitialized variables, signed/unsigned comparisons, implicit narrowing, missing `return` statements, unused results, shadowed variables, misleading indentation — are legal code that the compiler can only warn about. Enabling and acting on warnings is one of the cheapest ways to catch errors early. For GCC and Clang, common flags are `-Wall -Wextra -Wpedantic`, plus useful extras like `-Wshadow`, `-Wconversion`, and `-Wsign-conversion`; for MSVC, `/W4`. Treating warnings as errors (`-Werror`, `/WX`) in CI prevents warnings from accumulating, though it can cause friction when upgrading compilers. Third-party headers can be included as system headers to avoid noise. Combine warnings with static analysis tools like clang-tidy and cppcheck for deeper checks.

## Question 082

### Question
What is the difference between debug and release builds?

### Answer
Debug builds compile with optimizations disabled (`-O0`, `/Od`) and full debug information (`-g`, `/Zi`), so the debugger can map machine code to source lines and inspect variables reliably. Assertions are active, and standard library implementations may enable extra checks, such as MSVC's iterator debugging. Release builds enable optimizations (`-O2`, `-O3`, `/O2`), define `NDEBUG`, which disables `assert`, and often omit debug info. Release code can be many times faster, especially with heavy template and container usage. Some bugs, notably undefined behavior such as uninitialized variables or data races, appear only in release builds because optimization changes code layout and assumptions. Performance should always be measured on release builds, and a "release with debug info" configuration is useful for profiling.

## Question 083

### Question
What is CMake?

### Answer
CMake is the de facto standard build system generator for C++. Instead of building code itself, it reads `CMakeLists.txt` files and generates native build files for Make, Ninja, Visual Studio, or Xcode, making projects portable across platforms and compilers. A minimal project uses `cmake_minimum_required`, `project`, `add_executable` or `add_library`, and `target_link_libraries`. Modern CMake is target-based: properties such as include directories, compile definitions, and C++ standard (`target_compile_features(app PRIVATE cxx_std_20)`) are attached to targets with `PRIVATE`, `PUBLIC`, or `INTERFACE` visibility, instead of setting global variables. Dependencies are added with `find_package`, `FetchContent`, or package managers like vcpkg and Conan. A typical workflow is `cmake -B build -G Ninja` followed by `cmake --build build`.

## Question 084

### Question
How do you use a debugger to find bugs?

### Answer
A debugger — GDB, LLDB, or the Visual Studio debugger — lets you run a program under control, pause it, and inspect its state. Basic operations: set breakpoints on lines or functions, possibly conditional (`break file.cpp:42 if i == 10`); step over (`next`), step into (`step`), and step out (`finish`) of functions; inspect variables and expressions; view the call stack (`bt`) to see how execution arrived at a point; and set watchpoints that stop when a variable's value changes, which is useful for finding unexpected modifications. When a program crashes, running it in the debugger or loading a core dump shows the exact location and stack trace. Debug builds give the most reliable experience, because optimizations may reorder code or eliminate variables.

## Question 085

### Question
What are `assert` and `static_assert`?

### Answer
`assert(condition)` from `<cassert>` checks a condition at runtime; if false, it prints the expression, file, and line, then aborts the program. It documents and verifies assumptions such as preconditions and invariants: `assert(index < size_);`. Assertions are removed entirely when `NDEBUG` is defined, as in typical release builds, so they must never contain side effects like `assert(file.open())`, and they are not a substitute for handling expected errors like invalid user input. `static_assert(condition, "message")` checks conditions at compile time and produces a compile error when false, with no runtime cost. It is used to verify assumptions about types and platforms, such as `static_assert(sizeof(Header) == 16);` or checking template parameter properties.

## Question 086

### Question
Why should you avoid preprocessor macros in modern C++?

### Answer
Macros defined with `#define` perform textual substitution before compilation, ignoring scope, types, and namespaces. This causes many problems: `#define SQUARE(x) x * x` gives wrong results for `SQUARE(a + 1)`, which expands to `a + 1 * a + 1`, and evaluates arguments multiple times, so `SQUARE(i++)` increments twice. Macro names can clash with unrelated identifiers anywhere, as with the infamous `min` and `max` macros from `windows.h`. Macros are invisible to debuggers and produce confusing error messages. Modern alternatives cover most uses: `constexpr` variables for constants, `inline` or `constexpr` functions and templates for function-like macros, `enum class` for named values. Macros are still legitimately used for include guards, conditional compilation, and cases needing `__FILE__` and `__LINE__`, although `std::source_location` now covers the latter.

## Question 087

### Question
What are the problems with global variables?

### Answer
Global variables are accessible from anywhere, which creates hidden dependencies: any function may read or modify them, making code harder to understand, test, and reason about. Unit tests can interfere with each other through shared global state. In multi-threaded programs, unsynchronized access to mutable globals causes data races. C++ adds a specific problem, the static initialization order fiasco: the order in which globals in different translation units are initialized is unspecified, so a global constructor using another global defined in another file may see it uninitialized. Mitigations include passing dependencies explicitly as parameters or members, using `constexpr` or `const` globals for constants, which are safe, and using function-local statics (`static Config& instance() { static Config c; return c; }`), which are initialized on first use thread-safely.

## Question 088

### Question
What is recursion, and what is the risk of stack overflow?

### Answer
A recursive function calls itself to solve smaller instances of a problem until reaching a base case: factorial, tree traversal, quicksort, and parsing nested structures are natural examples. Each call pushes a new stack frame with local variables and return information. Since the stack is limited, typically 1 MB on Windows and 8 MB on Linux for the main thread and often less for other threads, deep recursion — for example, traversing a degenerate tree with a million nodes or a missing base case — overflows the stack and crashes the program. C++ does not guarantee tail-call optimization. To handle deep inputs safely, convert recursion to iteration with an explicit stack (`std::vector` or `std::stack`), limit depth, or increase thread stack size when creating threads.

## Question 089

### Question
How do you generate random numbers in modern C++?

### Answer
The `<random>` header separates random number engines from distributions. Engines such as `std::mt19937` (Mersenne Twister) generate raw pseudo-random bits; distributions such as `std::uniform_int_distribution<int>(1, 6)`, `std::uniform_real_distribution`, and `std::normal_distribution` shape them into values with the desired range and probability. Seed the engine once, for example with `std::random_device`, and reuse it: `std::mt19937 gen(std::random_device{}()); std::uniform_int_distribution<int> dice(1, 6); int roll = dice(gen);`. The old C function `rand()` has poor quality, a small range, hidden global state, and `rand() % n` introduces bias. Creating a new engine for every number is slow and can produce repeated values. None of these generators are suitable for cryptography; use an OS-provided secure source or a cryptographic library instead.

## Question 090

### Question
How do you measure time and durations in C++?

### Answer
The `<chrono>` library provides type-safe time handling. Clocks include `std::chrono::steady_clock`, which is monotonic and suitable for measuring elapsed time; `system_clock`, which is wall-clock time and can jump when the system time changes; and `high_resolution_clock`, often an alias for one of the others. To time code: `auto start = std::chrono::steady_clock::now(); work(); auto elapsed = std::chrono::steady_clock::now() - start;`, then convert with `std::chrono::duration_cast<std::chrono::milliseconds>(elapsed).count()`. Durations carry their units in the type, preventing mistakes like mixing seconds and milliseconds, and C++14 literals like `100ms` and `2s` improve readability. C++20 added calendar dates and time zones. Use `steady_clock` for timeouts and benchmarks, never `system_clock`.

## Question 091

### Question
What are the pitfalls of integer division and the modulo operator?

### Answer
Dividing two integers performs integer division, truncating toward zero: `7 / 2` is 3, and `-7 / 2` is -3. A frequent bug is computing averages or ratios with integers, like `double avg = sum / count;`, which divides as integers before conversion; cast one operand first: `static_cast<double>(sum) / count`. The modulo operator `%` takes the sign of the dividend, so `-7 % 3` is -1, not 2, which breaks code like circular buffer indexing with negative values; use `((a % n) + n) % n` for a non-negative result. Division or modulo by zero is undefined behavior for integers, and `INT_MIN / -1` overflows, also UB. Floating-point division by zero, on the other hand, produces infinity or NaN under IEEE 754.

## Question 092

### Question
How should you compare floating-point numbers?

### Answer
Floating-point numbers represent most decimal values approximately: `0.1 + 0.2 == 0.3` is false because the binary representations are rounded. Rounding errors also accumulate through computations, so exact equality comparisons are usually wrong for computed results. Instead, compare with a tolerance appropriate for the magnitude: an absolute epsilon for values near zero (`std::abs(a - b) < 1e-9`), and a relative tolerance for larger values (`std::abs(a - b) <= rel * std::max(std::abs(a), std::abs(b))`). `std::numeric_limits<double>::epsilon()` is the gap after 1.0, not a universal tolerance. Special values need care: NaN is not equal to anything, including itself, so use `std::isnan`. Never use floating point for money; use integer cents or decimal libraries.

## Question 093

### Question
How do you convert between strings and numbers safely?

### Answer
`std::to_string(42)` converts numbers to strings, although formatting control is limited; C++20's `std::format("{:.2f}", x)` gives full control. For parsing, `std::stoi`, `std::stol`, and `std::stod` throw `std::invalid_argument` on invalid input and `std::out_of_range` on overflow, and they accept partial input like `"42abc"` unless you check the position argument. C functions like `atoi` silently return 0 on errors, making them unsuitable for validation. The fastest and most precise option is `std::from_chars` (C++17), which does not throw, does not allocate, ignores locale, and returns an error code plus a pointer to the first unparsed character, letting you verify that the whole string was consumed. Locale-dependent functions may misinterpret decimal separators, a classic bug in German-locale environments.

## Question 094

### Question
What is `std::format`?

### Answer
`std::format` (C++20) provides type-safe, Python-like string formatting: `std::format("{} has {} items, total {:.2f}", name, count, total)`. Format specifications control width, alignment, fill, precision, and base, such as `{:>8}`, `{:08.3f}`, and `{:#x}`. Unlike `printf`, it is type-safe — mismatched arguments are compile-time errors — and it is extensible to user types by specializing `std::formatter`. Unlike iostreams, it keeps the format string readable and does not rely on stateful manipulators. The format string is checked at compile time when it is a literal. C++23 adds `std::print` and `std::println`, which write directly to output. Before C++20, the `fmt` library, on which `std::format` is based, provides the same functionality and remains popular for its additional features and performance.

## Question 095

### Question
What does it mean that the standard library containers own their elements?

### Answer
Standard containers like `std::vector`, `std::map`, and `std::string` own their elements: when an element is inserted, a copy is made (or the value is moved in), the container manages the memory, and destroying the container destroys all its elements. This value semantics makes containers safe and easy to reason about: copying a vector copies every element, and there is no shared state between copies. It also means that storing large objects by value may cost copies, which move semantics and `emplace_back` reduce. When you store raw pointers in a container, `std::vector<Widget*>`, the container owns only the pointers, not the objects, so you must manage those separately; prefer `std::vector<std::unique_ptr<Widget>>` for owning polymorphic objects, and store values directly whenever possible.

## Question 096

### Question
What is `emplace_back`, and how does it differ from `push_back`?

### Answer
`push_back(value)` adds an existing object to the end of a vector by copying or moving it. `emplace_back(args...)` constructs the new element directly in the vector's storage using the given constructor arguments, avoiding a temporary: `people.emplace_back("Anna", 30);` instead of `people.push_back(Person("Anna", 30));`. For types with expensive moves, or that are not movable, `emplace_back` can be more efficient. In many cases, however, the difference is negligible, because moving a temporary is cheap. Pitfalls: `emplace_back` can call `explicit` constructors, so `std::vector<std::unique_ptr<int>> v; v.emplace_back(rawPtr);` silently takes ownership, while `push_back` would refuse. Use `push_back` when you already have an object and `emplace_back` when constructing in place from arguments.

## Question 097

### Question
What is the difference between `vector::at()` and `operator[]`?

### Answer
Both access an element by index, but `operator[]` performs no bounds checking: accessing an index outside `[0, size())` is undefined behavior, which may read garbage, corrupt memory, or crash. It is the fastest option and appropriate when the index is known to be valid, such as inside a loop bounded by `size()`. `at(index)` checks the bounds and throws `std::out_of_range` if the index is invalid, providing safety at a small cost. Using `at()` is sensible when indices come from external input or when you want a defined error instead of silent corruption. Debug builds of some standard libraries add assertions to `operator[]`, and hardened library modes (C++26 standardizes hardening) enable checks in release builds as well. Note that `std::map::operator[]` behaves differently: it inserts missing keys.

## Question 098

### Question
What are header-only libraries, and what are their trade-offs?

### Answer
A header-only library is distributed entirely as header files, with all function definitions inline or templated, so users simply include the headers without building or linking a separate binary. Examples include much of Boost, `nlohmann/json`, Eigen, GLM, Catch2 (in older versions), and `fmt` in its header-only mode. Advantages are easy integration, no ABI concerns between library and application builds, and full visibility for inlining and optimization. Disadvantages: every translation unit that includes the headers recompiles the code, which can greatly increase build times in large projects; implementation details are exposed; and changes require recompiling all users. Precompiled headers, C++20 modules, and keeping heavy includes out of widely used headers help reduce the compile-time cost.

## Question 099

### Question
What are common mistakes made by junior C++ developers?

### Answer
Frequent mistakes include using raw `new` and `delete` instead of containers and smart pointers, leading to leaks and double frees; returning references or pointers to local variables; keeping references or iterators into a vector across `push_back`; forgetting to initialize variables; and using `==` on C strings. Others include missing virtual destructors in polymorphic base classes, forgetting `break` in `switch`, mixing signed and unsigned arithmetic, and using `std::endl` in tight loops. Passing large objects by value unnecessarily, or returning `std::move(local)`, is common too. Many juniors also ignore compiler warnings, put `using namespace std;` in headers, and misuse `map[key]` for lookups. Enabling warnings, sanitizers, and clang-tidy, and following the C++ Core Guidelines, catches most of these.

## Question 100

### Question
What should a Junior C++ developer be comfortable with?

### Answer
A Junior C++ developer should understand how a program is built — preprocessing, compilation, and linking — and be able to read and fix common compiler and linker errors. They should know fundamental types, `const`, references versus pointers, and the dangers of undefined behavior, uninitialized variables, and dangling references. They should use standard containers (`vector`, `string`, `map`, `unordered_map`), iterators, common algorithms, and lambdas fluently. They should write simple classes with constructors, destructors, access control, and `const` member functions, understand inheritance with virtual functions, `override`, and virtual destructors, and apply RAII with `std::unique_ptr` instead of manual memory management. Finally, they should handle errors with exceptions or `std::optional`, use a debugger, enable warnings, and build projects with CMake.
