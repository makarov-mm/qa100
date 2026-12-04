# Elixir — JuniorPlus

## Question 001

### Question
When would you use Enum.map instead of Enum.each?

### Answer
Use map when the transformed values are the result. Each is appropriate when visiting elements for effects and discarding the per-element results.

## Question 002

### Question
What is a GenServer?

### Answer
A behaviour for processes holding state and handling requests. Implement `init/1`, `handle_call/3` for synchronous requests, `handle_cast/2` for asynchronous ones, and `handle_info/2` for other messages. Client functions wrap `GenServer.call` and `cast`.

## Question 003

### Question
What is a Supervisor?

### Answer
A process that starts and monitors children and restarts them according to a strategy such as `:one_for_one`. Applications define a supervision tree in `application.ex` with child specs.

## Question 004

### Question
What is an Agent?

### Answer
A simple wrapper around state in a process with `Agent.get` and `Agent.update`. It suits trivial shared state; for logic around state, use a GenServer.

## Question 005

### Question
When would you use `Stream` instead of `Enum`?

### Answer
For large or infinite data, or long pipelines where intermediate lists would waste memory. Streams compose lazily and only compute when consumed, for example reading a large file line by line.

## Question 006

### Question
What are protocols?

### Answer
Polymorphism based on data type: a protocol defines functions, and implementations are provided per type with `defimpl`. `Enumerable`, `String.Chars`, and `Jason.Encoder` are examples.

## Question 007

### Question
What are behaviours?

### Answer
Contracts specifying callbacks a module must implement, declared with `@callback`. They allow swapping implementations, such as different storage adapters, and enable test doubles with libraries like Mox.

## Question 008

### Question
What is Ecto?

### Answer
The database library for Elixir with schemas, changesets for validation and casting, a composable query DSL, migrations, and repositories. It separates data from behavior and avoids hidden lazy loading.

## Question 009

### Question
What is a changeset?

### Answer
A data structure describing changes to a struct with casting, validation, and constraint handling. `cast/3` selects allowed fields from params and `validate_*` functions add errors, preventing mass assignment of unexpected fields.

## Question 010

### Question
How do you avoid N+1 queries in Ecto?

### Answer
Use `Repo.preload` or `preload` in queries to load associations in batches. Ecto does not lazy-load associations, so accessing an unloaded association returns a marker instead of querying silently.

## Question 011

### Question
What are typespecs?

### Answer
Annotations such as `@spec area(number, number) :: number` and `@type` definitions documenting types. Dialyzer checks them for inconsistencies. Elixir is also gradually adding a built-in set-theoretic type checker.

## Question 012

### Question
How do you write documentation?

### Answer
Use `@moduledoc` and `@doc` with Markdown, include examples as doctests that ExUnit can run, and generate HTML with ExDoc. Documentation is a first-class part of Elixir libraries.

## Question 013

### Question
What are doctests?

### Answer
Examples in documentation written like IEx sessions that ExUnit executes with `doctest MyModule`, ensuring examples stay correct.

## Question 014

### Question
How does `Task.async_stream` help with concurrency?

### Answer
It processes an enumerable concurrently with `max_concurrency` and timeouts, returning results in order by default. It is a simple way to parallelize I/O-bound work like HTTP calls.

## Question 015

### Question
How do you handle timeouts with `GenServer.call`?

### Answer
Calls time out after 5 seconds by default, raising an exit in the caller. Pass a custom timeout when needed, and design servers to reply quickly or delegate long work.

## Question 016

### Question
What is the Registry module?

### Answer
A local key-value process registry for naming processes dynamically, such as one process per user ID, and for pub-sub dispatch. Processes are registered with `via` tuples.

## Question 017

### Question
What is a DynamicSupervisor?

### Answer
A supervisor for children started on demand at runtime, like one process per session or game. Children are added with `DynamicSupervisor.start_child/2`.

## Question 018

### Question
What are Phoenix contexts?

### Answer
Modules that group related functionality and expose a public API for a domain, such as `Accounts` or `Catalog`, hiding schemas and queries. They keep controllers and LiveViews thin.

## Question 019

### Question
What is LiveView?

### Answer
Phoenix LiveView renders HTML on the server and updates the browser over a WebSocket by sending diffs when state changes. It enables interactive UIs with little JavaScript.

## Question 020

### Question
How do you manage configuration in Elixir apps?

### Answer
Compile-time config goes in `config/config.exs` and environment files, while runtime values like secrets go in `config/runtime.exs`, read from environment variables when the release starts.

## Question 021

### Question
How do you mock dependencies in tests?

### Answer
Define behaviours for external services, use Mox to create mocks implementing them, and inject implementations via configuration or function arguments. Mox verifies expectations and supports concurrent tests.

## Question 022

### Question
What is the difference between `raise` and `throw`?

### Answer
`raise` raises exceptions for errors, rescued with `rescue`. `throw` is for non-local returns caught with `catch` and is rarely used. Exits signal process termination.

## Question 023

### Question
How do you format and lint Elixir code?

### Answer
`mix format` formats code according to `.formatter.exs`, and Credo checks style and design issues. Run both in CI along with `mix compile --warnings-as-errors`.

## Question 024

### Question
What are binaries and bitstrings used for?

### Answer
Binaries store bytes and strings; bit syntax like `<<len::16, payload::binary-size(len)>>` constructs and matches binary protocols concisely.

## Question 025

### Question
How do you transform nested data structures?

### Answer
Use `put_in`, `update_in`, and `get_in` with key paths or Access functions, for example `update_in(state, [:players, id, :score], &(&1 + 1))`.
