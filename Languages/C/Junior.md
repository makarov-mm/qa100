# C Junior Interview Questions

Write small, correct C programs and explain how values, pointers, and memory behave.

## Question 001

### Question
How does C differ from C++ at a high level?

### Answer
C is a procedural language with no classes, templates, exceptions, references, or RAII. Resource cleanup is explicit, and the standard library is small. Most C code compiles as C++, but not all: for example, C allows implicit conversion from `void *` to other object pointer types, while C++ does not.

## Question 002

### Question
What are the stages of building a C program?

### Answer
The preprocessor expands `#include` and macros, the compiler translates each source file into an object file, and the linker combines object files and libraries into an executable. Errors such as an undefined reference to a function come from the linker, not the compiler.

## Question 003

### Question
What is the difference between a declaration and a definition?

### Answer
A declaration introduces a name and its type, such as `int add(int a, int b);` or `extern int count;`. A definition also creates the object or provides the function body. A name can be declared many times but defined only once across the program.

## Question 004

### Question
What does a header file usually contain?

### Answer
Declarations shared between source files: function prototypes, type definitions, macros, and `extern` variable declarations. Definitions of non-inline functions and variables belong in `.c` files, otherwise including the header in two files causes duplicate definitions. Include guards or `#pragma once` prevent double inclusion.

## Question 005

### Question
What are the basic integer types, and are their sizes fixed?

### Answer
`char`, `short`, `int`, `long`, and `long long`, each with signed and unsigned forms. The standard sets only minimum ranges, so `int` is at least 16 bits and `long` is 32 bits on 64-bit Windows but 64 bits on 64-bit Linux. Use `<stdint.h>` types like `int32_t` when exact width matters.

## Question 006

### Question
What is a pointer?

### Answer
A variable that stores the address of an object or function. `int *p = &x;` makes `p` point to `x`, and `*p` accesses `x`. Pointers enable passing objects by reference, dynamic memory, and arrays, but invalid pointers cause crashes or undefined behavior.

## Question 007

### Question
How do you pass a value to a function so the function can modify it?

### Answer
C passes arguments by value, so pass a pointer: `void inc(int *p) { (*p)++; }` and call `inc(&x);`. Modifying the parameter itself only changes the local copy.

## Question 008

### Question
What is `NULL`, and why check for it?

### Answer
A null pointer constant that points to no object. Functions like `malloc` and `fopen` return it on failure. Dereferencing a null pointer is undefined behavior and usually crashes. C23 also introduces `nullptr` with its own type `nullptr_t`.

## Question 009

### Question
How are arrays and pointers related?

### Answer
In most expressions an array name converts to a pointer to its first element, so `a[i]` means `*(a + i)`. An array is not a pointer: `sizeof a` gives the size of the whole array, and you cannot assign to an array. When passed to a function, the size information is lost.

## Question 010

### Question
Why does `sizeof` on an array parameter give the wrong size?

### Answer
A parameter declared `int a[]` is actually `int *a`, so `sizeof a` returns the pointer size, typically 8 bytes. Pass the length as a separate argument, for example `void sum(const int *a, size_t n)`.

## Question 011

### Question
How are strings represented in C?

### Answer
As arrays of `char` terminated by a null character `'\0'`. `"hi"` occupies three bytes. Functions like `strlen` scan until the terminator, so a missing terminator causes reads beyond the buffer.

## Question 012

### Question
Why is modifying a string literal a bug?

### Answer
String literals may be stored in read-only memory and may be shared. `char *s = "abc"; s[0] = 'x';` is undefined behavior. Use `const char *` for literals, or copy into an array with `char s[] = "abc";`, which is modifiable.

## Question 013

### Question
What do `malloc` and `free` do?

### Answer
`malloc(n)` allocates `n` bytes on the heap and returns a pointer, or `NULL` on failure. The memory is uninitialized. `free(p)` releases it. Every successful allocation must be freed exactly once, and the pointer must not be used afterwards.

## Question 014

### Question
What is the difference between `malloc` and `calloc`?

### Answer
`calloc(count, size)` allocates memory for `count` elements and sets all bytes to zero; `malloc` leaves memory uninitialized. `calloc` also checks the multiplication `count * size` for overflow in good implementations, which manual `malloc(count * size)` does not.

## Question 015

### Question
What is a memory leak?

### Answer
Allocated memory that is no longer reachable and was never freed. Long-running programs grow until they run out of memory. Tools such as Valgrind and AddressSanitizer's LeakSanitizer find leaks.

## Question 016

### Question
What is the difference between stack and heap memory?

### Answer
Local variables with automatic storage usually live on the stack and disappear when the function returns; allocation is fast but space is limited. Heap memory from `malloc` lives until `free`, is larger, and must be managed manually. Returning a pointer to a local variable is a bug.

## Question 017

### Question
What is a `struct`?

### Answer
A user-defined type grouping named members of different types, such as `struct point { int x; int y; };`. Access members with `.` on objects and `->` through pointers. Members may have padding between them for alignment.

## Question 018

### Question
What does `typedef` do?

### Answer
It creates an alias for a type, such as `typedef struct point Point;` or `typedef unsigned long ulong;`. It does not create a new distinct type, so the alias and the original are interchangeable.

## Question 019

### Question
What does `const` mean in `const int *p` versus `int *const p`?

### Answer
`const int *p` is a pointer to a constant int: you cannot change `*p` through it but can repoint `p`. `int *const p` is a constant pointer to an int: you can change `*p` but not `p`. Read declarations from right to left.

## Question 020

### Question
What is the difference between `=` and `==`, and why is it a common bug?

### Answer
`=` assigns and `==` compares. `if (x = 5)` assigns 5 and is always true, which compiles silently in C. Enable warnings such as `-Wall`, which flag assignments used as conditions.

## Question 021

### Question
How do `printf` and `scanf` format specifiers work?

### Answer
Specifiers like `%d`, `%u`, `%ld`, `%zu`, `%f`, `%s`, and `%p` must match argument types exactly; mismatches are undefined behavior. `scanf` needs addresses, as in `scanf("%d", &x)`, and its return value tells how many items were read.

## Question 022

### Question
What does `static` mean on a local variable and on a global one?

### Answer
On a local variable, `static` gives it static storage duration, so it keeps its value between calls. On a file-scope variable or function, it gives internal linkage, making it invisible to other source files.

## Question 023

### Question
What is undefined behavior?

### Answer
Behavior for which the standard imposes no requirements, such as out-of-bounds access, signed integer overflow, using uninitialized variables, or dereferencing invalid pointers. The program may appear to work, crash, or be optimized in surprising ways.

## Question 024

### Question
What is the purpose of `main`'s return value?

### Answer
It is the program's exit status returned to the operating system. `0` or `EXIT_SUCCESS` means success; `EXIT_FAILURE` signals an error. Scripts and build tools use it to detect failures.

## Question 025

### Question
How do you read a text file line by line safely?

### Answer
Open it with `fopen` and check for `NULL`, then loop with `fgets(buf, sizeof buf, f)`, which never writes beyond the buffer. Close the file with `fclose`. Lines longer than the buffer are split across several calls, so check for a trailing newline.
