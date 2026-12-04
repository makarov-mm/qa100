# Python — Middle

## Question 001

### Question
How can a reference script compare two floating-point solver results?

### Answer
Choose absolute and relative tolerances based on the units and expected error. Record both inputs and the largest discrepancy so a failure can be reproduced.

## Question 002

### Question
How does memory management work in CPython?

### Answer
Objects are reference counted and freed when the count reaches zero, and a cyclic garbage collector reclaims reference cycles. Small objects use a specialized allocator. Large temporary structures in long-running services can cause high memory even after release, because memory is not always returned to the OS.

## Question 003

### Question
How do you profile a slow Python program?

### Answer
Use `cProfile` with `snakeviz` or `pstats` for function-level time, sampling profilers like py-spy or Scalene for low overhead on running processes, and `line_profiler` for hot functions. Measure before optimizing.

## Question 004

### Question
How do you speed up numerical Python code?

### Answer
Vectorize with NumPy, avoid Python loops over elements, use appropriate dtypes, and move remaining hot loops to Numba, Cython, or a compiled extension. For parallelism, use processes or libraries that release the GIL.

## Question 005

### Question
What does Numba do?

### Answer
It JIT-compiles Python functions using a subset of Python and NumPy to machine code with `@njit`, often reaching C-like speed for numeric loops, with optional parallel loops and CUDA support. It works best on simple array-based code.

## Question 006

### Question
How does `asyncio` work?

### Answer
An event loop runs coroutines cooperatively; `await` yields control while waiting for I/O. Tasks run concurrently on one thread. Blocking calls stall the whole loop, so use async libraries or `asyncio.to_thread` for blocking functions.

## Question 007

### Question
What are common `asyncio` mistakes?

### Answer
Calling blocking functions inside coroutines, forgetting to await coroutines, creating tasks without keeping references or handling exceptions, and unbounded concurrency. Use `TaskGroup` (3.11+) for structured concurrency and semaphores to limit parallel requests.

## Question 008

### Question
How do you build a backend service with FastAPI?

### Answer
Define endpoints with type-annotated parameters and pydantic models for validation and OpenAPI generation, use dependency injection for database sessions and auth, run with an ASGI server like Uvicorn, and keep business logic in separate modules for testing.

## Question 009

### Question
How do pydantic models help at service boundaries?

### Answer
They parse and validate untrusted input into typed objects, coerce or reject invalid data with clear errors, and serialize output. Validating at the boundary means internal code can rely on well-formed data.

## Question 010

### Question
What are protocols and structural typing in Python?

### Answer
`typing.Protocol` defines an interface by required methods and attributes; any class with matching members satisfies it without inheritance. Static type checkers verify compatibility, which suits duck-typed code and dependency injection.

## Question 011

### Question
How do you use generics in type hints?

### Answer
Python 3.12 syntax `def first[T](items: list[T]) -> T:` or `class Stack[T]:` declares type parameters; older versions use `TypeVar`. Generics keep container and utility functions type-safe without losing specific types.

## Question 012

### Question
How do you structure a larger Python project?

### Answer
Use a `src/` layout with a package, `pyproject.toml` for metadata and tools, separate modules for domain, adapters, and entry points, tests mirroring the package, and tooling for formatting, linting (Ruff), type checking, and tests in CI.

## Question 013

### Question
How do context managers work internally?

### Answer
An object implements `__enter__` and `__exit__`; `__exit__` receives exception details and can suppress them by returning true. `contextlib.contextmanager` builds one from a generator, and `ExitStack` manages a dynamic number of resources.

## Question 014

### Question
What are descriptors?

### Answer
Objects defining `__get__`, `__set__`, or `__delete__` that control attribute access on classes. Properties, methods, and `functools.cached_property` are implemented with descriptors. They power ORM fields and validation frameworks.

## Question 015

### Question
How do you make a reference calculation reproducible?

### Answer
Pin package versions, fix random seeds, record inputs, parameters, and versions with the outputs, avoid relying on dictionary or set iteration order for results, and store reference outputs with tolerances. Container images help freeze the environment.

## Question 016

### Question
How do you test numerical code against analytic solutions?

### Answer
Choose cases with known closed-form results, check convergence order by refining step sizes and verifying error decreases at the expected rate, and test conservation laws and symmetries. Use `np.testing.assert_allclose` with justified tolerances.

## Question 017

### Question
What is property-based testing in Python?

### Answer
Hypothesis generates many inputs from strategies and checks properties, such as a round-trip parse or invariant, then shrinks failures to minimal examples. It finds edge cases like empty arrays, NaNs, and extreme values.

## Question 018

### Question
How do you handle NaN and infinity in numeric pipelines?

### Answer
Check inputs with `np.isfinite`, configure NumPy error handling with `np.seterr` or `np.errstate` to raise on invalid operations during testing, and decide explicitly how missing values propagate. NaN comparisons are always false, which can silently skip conditions.

## Question 019

### Question
How do you package and distribute a Python library?

### Answer
Define metadata in `pyproject.toml` with a build backend, build wheels and an sdist with `python -m build` or uv, include compiled extensions via cibuildwheel for multiple platforms, and publish to PyPI or a private index with trusted publishing.

## Question 020

### Question
How do you call C or C++ code from Python?

### Answer
Options include `ctypes` and `cffi` for existing shared libraries, pybind11 or nanobind for C++ bindings, Cython for mixed code, and the C API directly. Release the GIL in long-running native code to allow parallelism.

## Question 021

### Question
How do you manage database access in Python services?

### Answer
Use SQLAlchemy 2.0 or an async driver, manage sessions per request, use migrations with Alembic, parameterize queries, and avoid N+1 queries with eager loading. Keep transactions short.

## Question 022

### Question
What are the risks of `pickle`?

### Answer
Unpickling can execute arbitrary code, so never load pickles from untrusted sources. Pickles are also fragile across code versions. Use JSON, Parquet, or HDF5 for data exchange and persistent storage.

## Question 023

### Question
How do you handle large datasets that do not fit in memory?

### Answer
Stream and process in chunks, use memory-mapped NumPy arrays, columnar formats like Parquet with predicate pushdown, lazy engines like Polars or DuckDB, or distributed frameworks such as Dask when one machine is insufficient.

## Question 024

### Question
How do you make CPU-bound work parallel?

### Answer
Use `ProcessPoolExecutor` or `multiprocessing` with chunked tasks to amortize serialization costs, keep data transfer small or use shared memory, and prefer libraries with internal parallelism. Free-threaded Python builds may change this in the future.

## Question 025

### Question
How do you verify a Python reference against results from a compiled solver?

### Answer
Run both on identical inputs exported in a neutral format, compare fields with absolute and relative tolerances suited to each quantity, report maximum and location of discrepancies, and check derived invariants such as energy or mass balance.
