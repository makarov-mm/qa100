# Python — JuniorPlus

## Question 001

### Question
Why can a default argument of an empty list leak data between calls?

### Answer
Python evaluates the default once when defining the function. Use None as a sentinel and create a fresh list inside when each call needs its own collection.

## Question 002

### Question
How do generators work, and why use them?

### Answer
A function with `yield` returns a generator that produces values lazily, one at a time, keeping its state between calls. Generator expressions like `(x * x for x in data)` do the same inline. They process large or infinite streams with constant memory.

## Question 003

### Question
What is the difference between an iterable and an iterator?

### Answer
An iterable can produce an iterator through `iter()`, like a list. An iterator returns elements with `next()` and is exhausted afterwards. Iterating a generator twice yields nothing the second time.

## Question 004

### Question
How do decorators work?

### Answer
A decorator is a callable that takes a function and returns a replacement, applied with `@decorator` syntax. Common uses are logging, caching, timing, and access checks. Use `functools.wraps` to preserve the original name and docstring.

## Question 005

### Question
What does `functools.lru_cache` or `cache` do?

### Answer
It memoizes function results keyed by arguments, so repeated calls with the same hashable arguments return cached values. It speeds up pure functions such as expensive lookups. Unbounded caches can grow memory, so set `maxsize` where needed.

## Question 006

### Question
How does Python's scope resolution work?

### Answer
Names are resolved in the order local, enclosing function, global, and built-in (LEGB). Assigning to a name inside a function makes it local unless declared `global` or `nonlocal`.

## Question 007

### Question
What is a closure in Python, and what is the late-binding pitfall?

### Answer
An inner function captures variables from an enclosing scope. Lambdas created in a loop capture the variable, not its current value, so `[lambda: i for i in range(3)]` all return 2. Bind the value with a default argument: `lambda i=i: i`.

## Question 008

### Question
How do you make a class comparable and hashable?

### Answer
Implement `__eq__` and `__hash__` consistently, or use `@dataclass(frozen=True)`, which generates both. Mutable objects used as dict keys must not change fields that affect the hash.

## Question 009

### Question
What are properties?

### Answer
`@property` turns a method into a computed attribute, and a setter can validate assignments. They let you start with plain attributes and add logic later without changing the public interface.

## Question 010

### Question
What is the difference between `@staticmethod` and `@classmethod`?

### Answer
A static method receives no implicit argument and behaves like a function in the class namespace. A class method receives the class as `cls` and is often used for alternative constructors like `Vector.from_polar(r, theta)`.

## Question 011

### Question
How do you structure command-line scripts?

### Answer
Use `argparse` or a library like Typer for arguments, put logic in functions, call `main()` under `if __name__ == "__main__":`, return exit codes, and log to stderr. This makes scripts testable and reusable.

## Question 012

### Question
How do you use the `logging` module properly?

### Answer
Create module loggers with `logging.getLogger(__name__)`, configure handlers and levels once at application startup, and use lazy formatting: `log.info("Solved %d cells", n)`. Avoid `print` for diagnostics in services.

## Question 013

### Question
What does `pathlib` offer over `os.path`?

### Answer
Object-oriented paths with operators like `base / "results" / "run1.csv"`, methods such as `read_text`, `glob`, `exists`, and `mkdir(parents=True)`, and cross-platform handling of separators.

## Question 014

### Question
How do you work with JSON and CSV data?

### Answer
Use `json.load` and `json.dump` for JSON, and the `csv` module with `DictReader` and `DictWriter` for CSV, opening files with `newline=""`. For tabular analysis, pandas or Polars are more convenient.

## Question 015

### Question
What is NumPy, and why is it faster than plain Python loops?

### Answer
NumPy stores homogeneous numeric arrays in contiguous memory and executes vectorized operations in compiled code. `a * b` on million-element arrays avoids interpreter overhead per element and can be orders of magnitude faster than loops.

## Question 016

### Question
What is broadcasting in NumPy?

### Answer
Rules that let operations combine arrays of different shapes by virtually expanding dimensions of size 1, such as adding a row vector to each row of a matrix. Unintended broadcasting is a common source of silent shape bugs, so check shapes.

## Question 017

### Question
How do you avoid mutating input arrays accidentally in NumPy?

### Answer
Slicing returns views that share memory, so modifying a slice changes the original. Use `.copy()` when you need independent data, and check `np.shares_memory` when debugging.

## Question 018

### Question
What are the main differences between pytest fixtures and setup methods?

### Answer
Fixtures are functions injected by parameter name, can have scopes from function to session, compose with each other, and clean up with `yield`. They are more flexible than class-based setup and teardown methods.

## Question 019

### Question
How do you parametrize tests?

### Answer
`@pytest.mark.parametrize("value, expected", [(0, 1), (1, 2)])` runs the test for each case and reports them separately. It suits tables of reference values and edge cases.

## Question 020

### Question
What is the GIL?

### Answer
The Global Interpreter Lock in CPython lets only one thread execute Python bytecode at a time. Threads help for I/O-bound work, while CPU-bound work uses multiprocessing or native extensions like NumPy that release the GIL. Python 3.13+ offers an optional free-threaded build.

## Question 021

### Question
When do you use `threading`, `multiprocessing`, or `asyncio`?

### Answer
`asyncio` for many concurrent I/O operations with async libraries, threads for blocking I/O with existing libraries, and multiprocessing or `concurrent.futures.ProcessPoolExecutor` for CPU-bound parallel work.

## Question 022

### Question
How do `enumerate`, `sorted`, and `key` functions help write clean code?

### Answer
`sorted(items, key=lambda r: (r.status, -r.score))` sorts by multiple criteria without custom comparators, and `enumerate` avoids manual counters. `operator.attrgetter` and `itemgetter` are faster than lambdas for simple keys.

## Question 023

### Question
What is `__repr__` versus `__str__`?

### Answer
`__repr__` should give an unambiguous developer-oriented representation, ideally valid code to recreate the object. `__str__` gives a readable form for users. Containers display elements with `__repr__`.

## Question 024

### Question
How do you handle configuration in Python applications?

### Answer
Read settings from environment variables or configuration files, validate them at startup with libraries like pydantic-settings, keep secrets out of source control, and pass configuration objects explicitly instead of reading globals everywhere.

## Question 025

### Question
What are common causes of `ImportError` and circular imports?

### Answer
Missing packages in the active environment, running scripts from the wrong directory, or two modules importing each other at module level. Fix circular imports by moving shared code to a third module or importing inside functions.
