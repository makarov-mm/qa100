# Python — Junior

## Question 001

### Question
Why would a function use a tuple for a coordinate pair?

### Answer
A tuple groups values in a fixed sequence and prevents reassignment of its elements. Unpacking it as x and y makes the expected shape clear.

## Question 002

### Question
What is the difference between a list and a tuple?

### Answer
A list is mutable: you can append, remove, and replace elements. A tuple is immutable after creation, can be used as a dictionary key when its elements are hashable, and signals a fixed structure such as a coordinate or a record. Both preserve order.

## Question 003

### Question
How does Python's dynamic typing work?

### Answer
Variables are names bound to objects, and the type belongs to the object, not the name. `x = 1` then `x = "a"` is allowed. Python is still strongly typed: `1 + "a"` raises `TypeError` instead of converting silently.

## Question 004

### Question
What is the difference between `is` and `==`?

### Answer
`==` compares values using `__eq__`. `is` checks whether two names refer to the same object. Use `is` only for singletons such as `None`: `if value is None`.

## Question 005

### Question
What are Python's main built-in collections?

### Answer
`list` for ordered mutable sequences, `tuple` for fixed sequences, `dict` for key-value mappings (insertion-ordered since 3.7), and `set` for unique unordered elements with fast membership tests.

## Question 006

### Question
How do you iterate with an index?

### Answer
Use `for i, item in enumerate(items):` instead of `range(len(items))`. To iterate two sequences together, use `zip(a, b)`, and in Python 3.10+ `zip(a, b, strict=True)` raises an error if lengths differ.

## Question 007

### Question
What is a list comprehension?

### Answer
A concise way to build a list from an iterable with optional filtering: `[x * x for x in values if x > 0]`. Dict and set comprehensions use similar syntax. Keep them short; complex logic reads better as a loop.

## Question 008

### Question
How do you handle exceptions?

### Answer
Use `try`/`except` with specific exception types, `else` for code that runs when no exception occurred, and `finally` for cleanup. Avoid bare `except:`, which also catches `KeyboardInterrupt` and `SystemExit`.

## Question 009

### Question
What does the `with` statement do?

### Answer
It uses a context manager to set up and tear down resources reliably, for example `with open("data.csv") as f:` closes the file even if an exception occurs. Locks, database transactions, and temporary directories use the same pattern.

## Question 010

### Question
How do you read a text file correctly?

### Answer
`with open(path, encoding="utf-8") as f: for line in f: ...`. Specify the encoding explicitly, because the default depends on the platform. Iterating the file reads lines lazily instead of loading everything into memory.

## Question 011

### Question
What are `*args` and `**kwargs`?

### Answer
`*args` collects extra positional arguments into a tuple and `**kwargs` collects extra keyword arguments into a dict. They are also used to unpack sequences and mappings when calling functions: `f(*point)` or `f(**options)`.

## Question 012

### Question
What are f-strings?

### Answer
String literals prefixed with `f` that evaluate expressions inside braces: `f"{name} has {count:,} items"`. Format specifiers like `{value:.3f}` control precision. `f"{x=}"` prints the expression and its value for debugging.

## Question 013

### Question
What is a virtual environment, and why use one?

### Answer
An isolated Python environment with its own installed packages, created with `python -m venv .venv`. It prevents projects from interfering with each other or with system packages. Tools like uv and Poetry manage environments and lock files.

## Question 014

### Question
How do you install and pin dependencies?

### Answer
Install with `pip install package` or a project tool, and record exact versions in a lock file or `requirements.txt` with pinned versions. Declare project dependencies in `pyproject.toml`. Pinning makes builds reproducible.

## Question 015

### Question
What is `if __name__ == "__main__":` for?

### Answer
Code in that block runs only when the file is executed as a script, not when it is imported as a module. It lets a module provide reusable functions and a command-line entry point.

## Question 016

### Question
What are type hints?

### Answer
Optional annotations such as `def area(width: float, height: float) -> float:` that document expected types. Python does not enforce them at runtime; tools like mypy or Pyright check them statically.

## Question 017

### Question
How do you define a simple class for data?

### Answer
Use `@dataclass`, which generates `__init__`, `__repr__`, and `__eq__` from annotated fields, such as a `Point` class with `x: float` and `y: float`. Use `frozen=True` for immutable instances.

## Question 018

### Question
What is the difference between a module and a package?

### Answer
A module is a single `.py` file. A package is a directory of modules, usually with an `__init__.py`, imported with dotted names like `solver.mesh`. Packages organize larger codebases.

## Question 019

### Question
Why does `0.1 + 0.2 == 0.3` evaluate to `False`?

### Answer
Python floats are IEEE 754 doubles that cannot represent most decimal fractions exactly. Compare with `math.isclose(a, b, rel_tol=1e-9)` and use `decimal.Decimal` or integer cents for money.

## Question 020

### Question
How do integers differ from floats in Python?

### Answer
`int` has arbitrary precision and never overflows. `float` is a 64-bit double. `/` always returns a float, while `//` performs floor division, so `-7 // 2` is `-4`.

## Question 021

### Question
How do you copy a list, and what is a shallow copy?

### Answer
`items.copy()`, `list(items)`, or `items[:]` create a new list containing the same element objects. Nested lists are still shared. Use `copy.deepcopy` when nested mutable objects must be independent.

## Question 022

### Question
What do `dict.get` and `setdefault` do?

### Answer
`d.get(key, default)` returns a default instead of raising `KeyError`. `d.setdefault(key, [])` inserts and returns a default if the key is missing. `collections.defaultdict(list)` is cleaner for grouping.

## Question 023

### Question
How do you write a unit test with pytest?

### Answer
Create a file `test_area.py` with functions starting with `test_` that use plain `assert` statements, then run `pytest`. Fixtures provide reusable setup, and `pytest.approx` compares floating-point results with tolerance.

## Question 024

### Question
What does `None` represent, and how should functions use it?

### Answer
`None` is the single value of `NoneType`, meaning "no value". Functions without a `return` return `None`. Use it for optional results and annotate as `float | None`.

## Question 025

### Question
What is PEP 8?

### Answer
Python's style guide: four-space indentation, `snake_case` for functions and variables, `PascalCase` for classes, line length limits, and import ordering. Formatters such as Black or Ruff format apply it automatically.
