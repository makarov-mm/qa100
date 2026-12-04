# Elixir — Junior

## Question 001

### Question
What does rebinding a variable do to its previously referenced list?

### Answer
Rebinding changes which value the name refers to. Other references still see the original immutable list.

## Question 002

### Question
What is Elixir?

### Answer
A functional, dynamically typed language running on the BEAM virtual machine. It inherits Erlang's concurrency, fault tolerance, and OTP, adding modern syntax, macros, and tooling such as Mix, Hex, and ExUnit.

## Question 003

### Question
What are Elixir's basic data types?

### Answer
Integers, floats, atoms like `:ok`, strings (UTF-8 binaries), lists, tuples, maps, keyword lists, and functions. Data is immutable: operations return new values.

## Question 004

### Question
What is the difference between lists and tuples?

### Answer
Lists are linked lists: prepending is fast, but indexing and length are linear. Tuples are stored contiguously with fast index access, but updating copies the tuple. Tuples suit fixed-size results like `{:ok, value}`.

## Question 005

### Question
What is a keyword list?

### Answer
A list of two-element tuples with atom keys, like `[timeout: 5000, retry: true]`. It keeps order and allows duplicate keys, which suits function options. Maps are better for lookups.

## Question 006

### Question
How does pattern matching work in Elixir?

### Answer
`=` is the match operator: `{:ok, result} = File.read("a.txt")` binds `result` or raises `MatchError`. Function heads, `case`, and `with` use pattern matching to choose code paths.

## Question 007

### Question
What does the pin operator `^` do?

### Answer
It matches against an existing variable's value instead of rebinding it: `^expected = actual` fails if the values differ.

## Question 008

### Question
What is the pipe operator?

### Answer
`|>` passes the result of one expression as the first argument of the next function: `input |> String.trim() |> String.upcase()`. It makes data transformations readable from top to bottom.

## Question 009

### Question
How do you define a module and functions?

### Answer
`defmodule Geometry do def area(w, h), do: w * h end`. Public functions use `def`, private ones `defp`. Functions are identified by name and arity, like `area/2`.

## Question 010

### Question
What are multi-clause functions and guards?

### Answer
A function can have several clauses matched in order, with guards like `when is_number(x) and x > 0`. This replaces many conditionals and makes edge cases explicit.

## Question 011

### Question
How do `case`, `cond`, and `if` differ?

### Answer
`case` matches a value against patterns, `cond` evaluates conditions until one is truthy, and `if` handles a single boolean condition. Only `nil` and `false` are falsy.

## Question 012

### Question
What is the `with` construct?

### Answer
It chains pattern matches, continuing while each matches and returning the first non-matching value or handling it in `else`. It simplifies sequences of operations returning `{:ok, _}` or `{:error, _}`.

## Question 013

### Question
What is the `Enum` module?

### Answer
Functions for working with enumerables: `map`, `filter`, `reduce`, `group_by`, `sort_by`, and more. They are eager and build intermediate lists. The `Stream` module provides lazy versions.

## Question 014

### Question
How do anonymous functions work?

### Answer
`fn x -> x * 2 end` or the capture shorthand `&(&1 * 2)`. Call them with a dot: `double.(4)`. Named functions can be captured with `&String.upcase/1`.

## Question 015

### Question
What are structs?

### Answer
Maps with a fixed set of fields and a module name, defined with `defstruct`. They provide compile-time field checks and default values, and can implement protocols.

## Question 016

### Question
How do you handle errors in Elixir?

### Answer
Return `{:ok, value}` or `{:error, reason}` for expected failures, and use functions with `!` like `File.read!` that raise when failure is unexpected. `try/rescue` exists but is rarely needed.

## Question 017

### Question
What is Mix?

### Answer
Elixir's build tool for creating projects, compiling, managing dependencies from Hex, running tests, and building releases: `mix new`, `mix deps.get`, `mix test`, and `mix release`.

## Question 018

### Question
How do you write tests with ExUnit?

### Answer
Create test modules using `ExUnit.Case`, write `test "description" do ... end` blocks with `assert` and `refute`, and run `mix test`. Tests can run concurrently with `async: true` when they share no global state.

## Question 019

### Question
What is IEx?

### Answer
Elixir's interactive shell, started with `iex -S mix` to load the project. It supports helpers like `h` for documentation, `i` for value information, and recompiling with `recompile`.

## Question 020

### Question
How do processes work in Elixir?

### Answer
`spawn` starts lightweight BEAM processes that communicate with `send` and `receive`. Each process has isolated state and mailbox. Most code uses higher-level abstractions like `Task` and `GenServer`.

## Question 021

### Question
What is a `Task`?

### Answer
An abstraction for running a computation concurrently: `task = Task.async(fn -> work() end)` and `Task.await(task)`. `Task.async_stream` processes collections concurrently with limits.

## Question 022

### Question
What are sigils?

### Answer
Shortcuts for literals, such as `~r/regex/`, `~w(a b c)` for word lists, `~D[2026-01-01]` for dates, and `~s` for strings. Custom sigils can be defined.

## Question 023

### Question
How are strings represented?

### Answer
Double-quoted strings are UTF-8 binaries. `String.length/1` counts graphemes, while `byte_size/1` counts bytes. Single-quoted literals are charlists, mainly for Erlang interop.

## Question 024

### Question
What is string interpolation?

### Answer
`"Hello #{name}"` inserts expressions into strings. The value must implement the `String.Chars` protocol; use `inspect/1` for complex terms.

## Question 025

### Question
What is Phoenix?

### Answer
The main web framework for Elixir, providing routing, controllers, Ecto integration, channels for real-time communication, and LiveView for server-rendered interactive UIs over WebSockets.
