# C Middle Interview Questions

Reason about undefined behavior, the memory and object model, concurrency, and portable systems programming.

## Question 001

### Question
What is the strict aliasing rule?

### Answer
An object may be accessed only through an lvalue of a compatible type, a character type, or a few other allowed types. Reading a `float` through an `int *` violates it, and optimizers may reorder or remove accesses as a result. Use `memcpy` for type punning; compilers optimize it to a register move.

## Question 002

### Question
Is type punning through a union allowed in C?

### Answer
C permits reading a different union member than the one last written; the bytes are reinterpreted, and the result may be a trap representation for some types. This differs from C++, where it is undefined behavior. `memcpy` remains the most portable approach.

## Question 003

### Question
How can an optimizer exploit undefined behavior in surprising ways?

### Answer
It assumes UB never happens. If code dereferences a pointer and later checks it for `NULL`, the compiler can delete the check. A loop with a signed counter may be assumed never to overflow. Bugs therefore appear only at higher optimization levels; UBSan helps find them.

## Question 004

### Question
What is sequencing, and why is `i = i++ + 1;` a problem?

### Answer
The standard defines which evaluations are sequenced before others. Modifying the same scalar twice, or reading and modifying it, without sequencing is undefined behavior. Split such expressions into separate statements.

## Question 005

### Question
What are storage durations in C?

### Answer
Automatic (local variables, until the block ends), static (globals and `static` locals, for the whole program), allocated (`malloc` until `free`), and thread (`_Thread_local` or C23 `thread_local`, per thread). Lifetime errors such as returning addresses of automatic objects are common bugs.

## Question 006

### Question
What are linkage types in C?

### Answer
External linkage makes a name visible across translation units, internal linkage (`static` at file scope) limits it to one file, and no linkage applies to locals. Giving helper functions internal linkage avoids name clashes and lets the compiler optimize or inline them.

## Question 007

### Question
What do C11 atomics provide?

### Answer
`<stdatomic.h>` provides atomic types and operations such as `atomic_fetch_add` and `atomic_compare_exchange_strong` with memory orders. They allow lock-free data sharing between threads without data races. `volatile` is not a substitute.

## Question 008

### Question
How do you create threads in portable C?

### Answer
C11 introduced optional `<threads.h>` with `thrd_create`, `mtx_t`, and `cnd_t`, but support varies; MSVC added it relatively recently. Most code uses POSIX threads (`pthread_create`) on Unix-like systems and the Windows API or a portability layer on Windows.

## Question 009

### Question
What is a flexible array member?

### Answer
A final struct member declared as an array without size, such as `struct buf { size_t len; char data[]; };`. You allocate `sizeof(struct buf) + n` bytes to hold `n` elements in one block. It improves locality compared with a separate allocation.

## Question 010

### Question
What are designated initializers and compound literals?

### Answer
Designated initializers name members or indices, as in `struct point p = { .y = 2, .x = 1 };` or `int a[10] = { [3] = 7 };`, with unnamed members set to zero. Compound literals create unnamed objects inline, like `draw((struct point){ 1, 2 });`.

## Question 011

### Question
What are variable-length arrays, and why are they discouraged?

### Answer
VLAs have a size determined at runtime, such as `int a[n];`, allocated on the stack. Large or attacker-controlled `n` can overflow the stack without any error check. They became optional in C11; prefer heap allocation for unknown sizes.

## Question 012

### Question
How does endianness affect C programs?

### Answer
Multi-byte values are stored with the least significant byte first (little-endian, x86 and most ARM) or most significant first (big-endian, network byte order). Serialize values byte by byte with shifts, or use `htonl`/`ntohl`, instead of writing raw structs.

## Question 013

### Question
How do you write a portable binary file format in C?

### Answer
Define field sizes with fixed-width types, a fixed byte order, and explicit offsets. Write each field with shifts into a byte buffer and read it back the same way. Include a magic number and version field, and validate lengths when reading untrusted files.

## Question 014

### Question
What is an opaque pointer, and why use it?

### Answer
The header declares `typedef struct parser parser;` without defining the struct, and functions take `parser *`. Callers cannot access internals, so the implementation can change without breaking them. It is the C way to encapsulate state, as in `FILE`.

## Question 015

### Question
How do you design error handling in a C library?

### Answer
Return status codes (often an enum) and pass outputs through pointer parameters, document ownership of returned memory, and provide a function to convert codes to messages. Use the `goto cleanup` pattern to release resources on all error paths in one place.

## Question 016

### Question
Why is the `goto cleanup` pattern accepted in C?

### Answer
Without destructors, functions acquiring several resources need to release them in reverse order on every failure path. A single cleanup section with labels avoids duplicated cleanup code and leaks. The Linux kernel uses this pattern widely.

## Question 017

### Question
What is the difference between `inline` semantics in C and C++?

### Answer
In C99 and later, an `inline` function definition in a header without `static` or `extern` is an inline definition that does not provide an external definition; one translation unit must provide it with `extern inline`. Most code uses `static inline` in headers to avoid link errors.

## Question 018

### Question
What does `_Generic` do?

### Answer
It selects an expression at compile time based on the type of a controlling expression, enabling type-generic macros such as `#define abs_any(x) _Generic((x), int: abs, long: labs, double: fabs)(x)`. `<tgmath.h>` is implemented this way.

## Question 019

### Question
What is the problem with signal handlers calling `printf` or `malloc`?

### Answer
Signals can interrupt a function in the middle of updating shared state; calling a non-async-signal-safe function can deadlock or corrupt it. Handlers should only set a `volatile sig_atomic_t` flag or call async-signal-safe functions like `write`.

## Question 020

### Question
How do you avoid buffer overflows systematically?

### Answer
Always pass buffer sizes alongside pointers, use bounded functions like `snprintf`, check every length calculation for overflow, validate untrusted input, and test with sanitizers and fuzzers. Compiler hardening such as `-D_FORTIFY_SOURCE=2` and stack protectors adds runtime checks.

## Question 021

### Question
What is fuzzing, and why is it effective for C code?

### Answer
Fuzzers such as libFuzzer and AFL++ generate mutated inputs guided by code coverage and run them against a target function. Combined with AddressSanitizer, they find memory errors in parsers and decoders that tests miss. Many CVEs in C libraries were found this way.

## Question 022

### Question
How do static and shared libraries differ?

### Answer
A static library (`.a`, `.lib`) is copied into the executable at link time. A shared library (`.so`, `.dll`, `.dylib`) is loaded at runtime and can be updated separately but requires a stable ABI. Symbol visibility controls which functions a shared library exports.

## Question 023

### Question
What is ABI compatibility, and how can a C library break it?

### Answer
The binary interface includes function signatures, calling conventions, struct layouts, and enum values. Adding a field to a public struct, reordering members, or changing a parameter type breaks compiled clients even if source code still compiles. Opaque types and versioned symbols help keep ABI stable.

## Question 024

### Question
What notable features did C23 add?

### Answer
`nullptr`, `constexpr` objects, `typeof`, `bool`/`true`/`false` as keywords, `[[attributes]]` like `[[nodiscard]]`, `#embed` for including binary data, binary literals and digit separators, checked integer arithmetic in `<stdckdint.h>`, and removal of K&R function definitions.

## Question 025

### Question
How does `const` correctness help in C APIs?

### Answer
Marking pointer parameters `const` documents that the function will not modify the data and lets callers pass read-only data, including string literals. The compiler then reports accidental writes. Casting away `const` to modify an object originally defined as `const` is undefined behavior.
