# C Senior Interview Questions

Design maintainable and secure C systems, make portability and performance decisions, and lead C codebases.

## Question 001

### Question
When would you still choose C for a new project?

### Answer
For embedded systems with limited toolchains, operating system kernels and drivers, libraries that must expose a stable ABI to many languages, and environments requiring minimal runtime. For most applications, memory-safe languages or C++ with RAII reduce defect rates. Interop through a C ABI remains a common reason.

## Question 002

### Question
How do you design a C library API that stays stable for years?

### Answer
Use opaque handles, explicit create and destroy functions, versioned structs with a size field for options, status codes for errors, and clear ownership rules. Prefix all symbols, hide internal symbols, and add new functions instead of changing existing ones. Document thread-safety for each function.

## Question 003

### Question
How do you manage memory ownership conventions across a large C codebase?

### Answer
Define and document who allocates and frees each object, keep allocation and deallocation in the same module, provide destructor functions for every type, and use arena or pool allocators for objects with shared lifetimes. Consistent naming like `create`/`destroy` makes ownership visible in review.

## Question 004

### Question
What is an arena allocator, and when is it useful?

### Answer
An allocator that carves memory from large blocks with pointer bumping and frees everything at once. It suits request processing, compilers, and parsers where many objects share a lifetime. It eliminates per-object `free` calls and leaks within the arena but cannot release individual objects.

## Question 005

### Question
How do you make C code safe for multithreaded use?

### Answer
Avoid global mutable state, pass context objects explicitly, protect shared data with mutexes or atomics, and document which functions are reentrant. Avoid non-reentrant library functions like `strtok` and `localtime`, using `strtok_r` and `localtime_r` or the C23 equivalents.

## Question 006

### Question
How do you reduce security risk in an existing C codebase?

### Answer
Enable compiler warnings and hardening flags, run sanitizers in CI, fuzz all parsers of untrusted input, use static analysis, replace unsafe string functions, add bounds-checked helpers, and isolate risky components with sandboxing or least privilege. Consider rewriting the highest-risk parsers in a memory-safe language.

## Question 007

### Question
How would you approach incrementally introducing Rust or C++ into a C project?

### Answer
Expose new components through a C ABI with `extern "C"` functions and opaque handles, so the rest of the code remains unchanged. Start with isolated, high-risk modules like parsers. Integrate the build systems and keep clear ownership rules across the boundary.

## Question 008

### Question
How do you profile and optimize C code?

### Answer
Measure first with profilers such as `perf`, VTune, or Instruments, and analyze cache misses and branch mispredictions. Typical gains come from better data layout, fewer allocations, algorithmic changes, and enabling vectorization. Verify that optimizations preserve behavior with tests and compare generated assembly when needed.

## Question 009

### Question
What compiler optimizations should a senior C developer understand?

### Answer
Inlining, constant propagation, loop unrolling, vectorization, link-time optimization, and profile-guided optimization. Understanding aliasing and UB-based assumptions explains why code changes behavior at `-O2`. `restrict`, `const`, and clear data dependencies help the optimizer.

## Question 010

### Question
How do you write portable C across compilers and platforms?

### Answer
Stick to standard C and isolate platform-specific code behind small abstraction layers. Use fixed-width types, avoid assumptions about type sizes, alignment, and endianness, test on all target platforms in CI, and use feature detection in the build system instead of compiler version checks.

## Question 011

### Question
What build systems and tooling would you recommend for a C project today?

### Answer
CMake or Meson for builds, a package manager such as vcpkg or Conan for dependencies, clang-format for style, clang-tidy and cppcheck for static analysis, sanitizers in CI, and reproducible builds with pinned toolchains. Generate `compile_commands.json` for editor tooling.

## Question 012

### Question
How do you test C code effectively?

### Answer
Use unit test frameworks such as Unity, CMocka, or Check, design code with dependency seams like function pointers for I/O, run tests under sanitizers and Valgrind, add fuzz targets, and measure coverage with gcov or llvm-cov. Integration tests should exercise the public API exactly as clients use it.

## Question 013

### Question
What are the trade-offs of using macros for generic data structures in C?

### Answer
Macro-based containers such as stb-style or kernel `list.h` patterns give type-specific code without runtime overhead but are hard to debug and produce poor error messages. `void *`-based containers are simpler but lose type safety and add indirection. Code generation or `_Generic` wrappers are alternatives.

## Question 014

### Question
How do you handle errors in resource-constrained embedded C?

### Answer
Avoid dynamic allocation after initialization, use static pools, return error codes, and design for safe states on failure, often with watchdog timers. Follow coding standards such as MISRA C to restrict risky constructs, and verify worst-case stack usage and timing.

## Question 015

### Question
What is MISRA C, and what are its trade-offs?

### Answer
A set of guidelines for C in safety-critical systems, restricting features like dynamic memory, recursion, and implicit conversions. It improves predictability and analyzability. Strict compliance can make code verbose, so deviations must be documented and justified.

## Question 016

### Question
How do you design a plugin system in C?

### Answer
Define a versioned interface struct of function pointers, load plugins with `dlopen`/`LoadLibrary`, and resolve one well-known entry function that returns the interface. Check the interface version before use, and define memory ownership so allocations cross the boundary safely, ideally using the same allocator.

## Question 017

### Question
Why must memory allocated in one DLL often be freed in the same DLL on Windows?

### Answer
Different modules may link different C runtime versions, each with its own heap. Freeing memory with another module's `free` corrupts the heap. Libraries should provide their own destroy functions or accept allocator callbacks.

## Question 018

### Question
How do you approach reviewing C code from other developers?

### Answer
Focus on ownership and lifetime of every allocation, bounds of every buffer access, integer overflow in size calculations, error paths and cleanup, thread safety, and handling of untrusted input. Require tests with sanitizers for risky changes, and keep functions small enough to reason about.

## Question 019

### Question
What is the security significance of integer overflow in size calculations?

### Answer
`malloc(count * size)` can overflow to a small value, allocating a tiny buffer that later writes overflow. This pattern has caused many vulnerabilities. Use `calloc`, checked multiplication with `ckd_mul` or builtins, or explicit `count > SIZE_MAX / size` checks.

## Question 020

### Question
How do you approach performance-critical code that also needs to be safe?

### Answer
Separate validation from hot loops: check bounds and sizes once at the API boundary, then run tight loops over validated data. Use data-oriented layouts, avoid allocations in hot paths, and benchmark. Keep safety checks in debug builds and fuzz the boundaries.

## Question 021

### Question
How do you document a C codebase for long-term maintainability?

### Answer
Document invariants, ownership, thread-safety, and error behavior in headers next to declarations, generate API docs with Doxygen, keep architecture notes on module responsibilities, and record design decisions. Examples and tests serve as executable documentation.

## Question 022

### Question
What would you consider when maintaining binary compatibility in a widely used shared library?

### Answer
Version symbols with linker scripts or symbol versioning, never change existing struct layouts or function signatures, add new functions for new behavior, keep `soname` stable unless breaking, and run ABI checkers such as abi-compliance-checker or libabigail in CI.

## Question 023

### Question
How do you handle time and dates correctly in C?

### Answer
Use `time_t` with UTC internally and convert to local time only for display. Beware that `time_t` was 32-bit on some systems, causing the year 2038 problem. Use thread-safe conversion functions and monotonic clocks like `clock_gettime(CLOCK_MONOTONIC)` for measuring intervals.

## Question 024

### Question
How do you decide between rewriting and incrementally improving a legacy C system?

### Answer
Assess defect rates, security exposure, test coverage, and how much knowledge is embedded in the code. Incremental improvement with tests, sanitizers, and isolated rewrites of risky modules is usually safer. Full rewrites need strong justification and a migration plan that runs old and new side by side.

## Question 025

### Question
What C-specific knowledge do you expect a senior engineer to pass on to a team?

### Answer
Ownership discipline, defensive bounds and overflow checking, awareness of undefined behavior, consistent error handling patterns, use of tooling like sanitizers and fuzzers, and the habit of measuring before optimizing. These matter more than clever tricks.
