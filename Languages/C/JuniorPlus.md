# C JuniorPlus Interview Questions

Manage memory and strings safely, use the preprocessor carefully, and understand types and conversions.

## Question 001

### Question
Why is `strcpy` dangerous, and what should you use instead?

### Answer
`strcpy` copies until the null terminator without knowing the destination size, so long input overflows the buffer. Use `snprintf(dst, size, "%s", src)`, or check lengths before `memcpy`. `strncpy` does not guarantee null termination and pads with zeros, so it is not a safe drop-in replacement.

## Question 002

### Question
What does `realloc` do, and what is the common mistake?

### Answer
It resizes an allocation, possibly moving it and copying contents. Writing `p = realloc(p, n);` leaks the original block if `realloc` fails and returns `NULL`. Assign to a temporary pointer, check it, then update `p`.

## Question 003

### Question
What is a dangling pointer?

### Answer
A pointer to memory that has been freed or to an object whose lifetime ended, such as a local variable after return. Using it is undefined behavior and can corrupt memory. Setting pointers to `NULL` after `free` helps catch some cases.

## Question 004

### Question
What is a double free?

### Answer
Calling `free` twice on the same pointer. It corrupts allocator metadata and can be exploited by attackers. Clear ownership rules, setting freed pointers to `NULL`, and AddressSanitizer help prevent and detect it.

## Question 005

### Question
What are integer promotions?

### Answer
In expressions, values of types smaller than `int`, such as `char` and `short`, are converted to `int` (or `unsigned int` if `int` cannot represent all values). So `unsigned char a = 200, b = 100; a + b` is `300` as an `int`, not wrapped to 44.

## Question 006

### Question
What happens when you compare a signed and an unsigned integer?

### Answer
The usual arithmetic conversions often convert the signed value to unsigned. `-1 < 1u` is false because `-1` becomes `UINT_MAX`. Enable `-Wsign-compare` and keep comparisons between the same signedness.

## Question 007

### Question
Is unsigned integer overflow undefined?

### Answer
No. Unsigned arithmetic wraps modulo `2^N`. Signed overflow is undefined behavior, and compilers optimize assuming it never happens; for example, `x + 1 > x` may be folded to true for signed `x`. Use checked arithmetic such as C23 `ckd_add` or compiler builtins when overflow is possible.

## Question 008

### Question
What is a function pointer, and how is it used?

### Answer
A pointer that stores the address of a function, declared like `int (*op)(int, int) = add;` and called as `op(2, 3)`. It enables callbacks, such as the comparison function passed to `qsort`, and dispatch tables.

## Question 009

### Question
How does `qsort` work with a comparison function?

### Answer
You pass the array, element count, element size, and a function `int cmp(const void *a, const void *b)` returning negative, zero, or positive. Cast the pointers to the real type inside. Avoid `return x - y;` for integers because it can overflow; use `(x > y) - (x < y)`.

## Question 010

### Question
What are the pitfalls of function-like macros?

### Answer
Arguments are substituted textually, so `#define SQ(x) x * x` gives `SQ(a + 1)` as `a + 1 * a + 1`. Parenthesize parameters and the whole body, and remember arguments with side effects may be evaluated twice, as in `SQ(i++)`. Prefer `static inline` functions.

## Question 011

### Question
What is the `do { ... } while (0)` idiom in macros?

### Answer
It wraps a multi-statement macro so it behaves like a single statement, working correctly after an `if` without braces and requiring a trailing semicolon. Without it, `if (c) MACRO(); else ...` can fail to compile or run the wrong statements.

## Question 012

### Question
What is `volatile` for in C?

### Answer
It tells the compiler that a variable may change outside the program's control, so every read and write must actually happen. It is used for memory-mapped hardware registers and variables modified in signal handlers. It does not provide atomicity or thread synchronization.

## Question 013

### Question
What is the difference between `enum` constants and `#define` constants?

### Answer
Enum constants are integer constants with names visible to the debugger and scoped like identifiers, and switch statements can warn about missing cases. Macros are text substitution with no type or scope. Use enums for related integer values and `const` objects or `constexpr` (C23) for typed constants.

## Question 014

### Question
What is a union?

### Answer
A type whose members share the same storage, so its size is that of its largest member. Only the last written member holds a meaningful value in typical use. Tagged unions pair a union with an enum indicating which member is active.

## Question 015

### Question
What is structure padding, and how can you reduce it?

### Answer
Compilers insert padding so members meet alignment requirements. `struct { char a; int b; char c; }` is often 12 bytes. Ordering members from largest to smallest alignment reduces padding. Never assume a struct's layout matches a file or network format.

## Question 016

### Question
How do you implement a dynamic array in C?

### Answer
Keep a pointer, a length, and a capacity. When length reaches capacity, grow capacity geometrically, typically doubling, using `realloc` with a temporary pointer. This gives amortized constant-time appends. Check for overflow in `capacity * sizeof(element)`.

## Question 017

### Question
How do you implement a singly linked list node and free the whole list?

### Answer
Define `struct node { int value; struct node *next; };`. To free, walk the list saving `next` before freeing the current node: `while (n) { struct node *next = n->next; free(n); n = next; }`. Freeing first and then reading `n->next` is a use-after-free.

## Question 018

### Question
What does `errno` indicate, and how do you use it correctly?

### Answer
Many library functions set `errno` to an error code when they fail. Check the function's return value first, then read `errno` immediately, because later calls may change it. Use `strerror(errno)` or `perror` for a readable message.

## Question 019

### Question
What is the difference between text and binary mode in `fopen`?

### Answer
On Windows, text mode translates `\r\n` to `\n` on read and back on write, and may treat Ctrl+Z as end of file. Binary mode (`"rb"`, `"wb"`) does no translation. On POSIX systems they behave the same. Use binary mode for non-text data.

## Question 020

### Question
What are `fread` and `fwrite` used for?

### Answer
Reading and writing blocks of bytes, such as arrays of structs. Both return the number of elements processed, which may be less than requested on errors or end of file. Writing structs directly is not portable across compilers and architectures due to padding and endianness.

## Question 021

### Question
What is `size_t`, and when should you use it?

### Answer
An unsigned integer type returned by `sizeof` and able to represent the size of any object. Use it for sizes, lengths, and array indexes. Loops counting down with `size_t` need care, because `i >= 0` is always true for unsigned values.

## Question 022

### Question
What does the `restrict` qualifier mean?

### Answer
It promises the compiler that, for the pointer's lifetime, the object it points to is accessed only through that pointer. This allows better optimization, as in `memcpy`, whose arguments are declared `restrict`. Violating the promise is undefined behavior; `memmove` handles overlap.

## Question 023

### Question
What is the difference between `memcpy` and `memmove`?

### Answer
Both copy bytes. `memcpy` requires that source and destination do not overlap; `memmove` handles overlapping regions correctly, as if copying through a temporary buffer. Use `memmove` when shifting elements within the same array.

## Question 024

### Question
How do you write a function that accepts a variable number of arguments?

### Answer
Declare it with `...` and use `va_list`, `va_start`, `va_arg`, and `va_end` from `<stdarg.h>`. The function must know the number and types of arguments, for example from a format string or count. Wrong `va_arg` types are undefined behavior.

## Question 025

### Question
What compiler flags help catch bugs in C code?

### Answer
`-Wall -Wextra -Wpedantic` and `-Werror` in CI for warnings, `-fsanitize=address,undefined` for runtime checks during testing, and `-g` for debug info. MSVC equivalents include `/W4` and `/fsanitize=address`. Static analyzers like clang-tidy and cppcheck find more issues.
