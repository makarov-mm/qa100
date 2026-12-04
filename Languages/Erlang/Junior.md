# Erlang — Junior

## Question 001

### Question
How do two Erlang processes exchange data?

### Answer
One sends a message to the other's process identifier. The receiving process matches messages in its mailbox with receive clauses.

## Question 002

### Question
What is Erlang designed for?

### Answer
Building concurrent, distributed, fault-tolerant systems such as telecom switches and messaging platforms. It runs on the BEAM virtual machine with lightweight processes, message passing, and supervision for recovery from failures.

## Question 003

### Question
What is an Erlang process?

### Answer
A lightweight unit of execution managed by the BEAM, not an OS thread. Processes have isolated heaps, start in microseconds, and a node can run millions of them. They communicate only by messages.

## Question 004

### Question
How do you start a process?

### Answer
`Pid = spawn(Module, Function, Args)` or `spawn(fun() -> ... end)`. The returned process identifier is used to send messages. `spawn_link` also links the new process to the caller.

## Question 005

### Question
What are Erlang's basic data types?

### Answer
Integers (arbitrary precision), floats, atoms, binaries, tuples, lists, maps, pids, references, and funs. Strings are usually lists of characters or binaries; binaries are preferred for text in modern code.

## Question 006

### Question
What is an atom?

### Answer
A constant whose name is its value, such as `ok`, `error`, or `undefined`. Atoms are compared quickly and used as tags in tuples like `{ok, Value}`. They are not garbage collected, so never create atoms from untrusted input.

## Question 007

### Question
What does single assignment mean?

### Answer
A variable can be bound only once. `X = 1, X = 2` fails with a match error. Instead of mutation, you create new values and pass them along, typically through recursion.

## Question 008

### Question
What is pattern matching?

### Answer
`=` matches a pattern against a value and binds unbound variables, failing if the shapes differ. Function clauses, `case`, and `receive` select branches by matching, as in `{ok, Data} = file:read_file("a.txt")`.

## Question 009

### Question
How do functions with multiple clauses work?

### Answer
A function can have several clauses separated by semicolons, tried in order until one matches the arguments and guards. This replaces many `if` statements: `area({circle, R}) -> math:pi() * R * R; area({rect, W, H}) -> W * H.`

## Question 010

### Question
What are guards?

### Answer
Conditions after `when` in clauses, like `when is_integer(N), N > 0`. Only a limited set of side-effect-free expressions are allowed. A failing guard simply makes the clause not match.

## Question 011

### Question
How do you loop in Erlang?

### Answer
With recursion or library functions like `lists:map`, `lists:foldl`, and list comprehensions. Tail-recursive functions run in constant stack space, which is how long-running server loops are written.

## Question 012

### Question
What is a list comprehension?

### Answer
`[X * 2 || X <- List, X > 0]` builds a new list from generators and filters. Comprehensions also work over binaries and, in recent versions, maps.

## Question 013

### Question
What are maps?

### Answer
Key-value data structures: `#{name => "Ann", age => 30}`. Update existing keys with `M#{age := 31}` and add or update with `=>`. Maps replaced many uses of records and property lists.

## Question 014

### Question
What are records?

### Answer
Compile-time syntax for tuples with named fields, declared with `-record(user, {name, age})` and used as `#user{name = "Ann"}`. They are fast but only exist at compile time; at runtime they are tuples.

## Question 015

### Question
What is the difference between `!` and `receive`?

### Answer
`Pid ! Message` sends a message asynchronously and never blocks. `receive` blocks until a message matches one of its patterns, optionally with an `after` timeout.

## Question 016

### Question
What is the `{ok, Value} | {error, Reason}` convention?

### Answer
Functions that can fail return tagged tuples, so callers pattern match on the result. It makes expected errors explicit without exceptions. Unexpected errors are allowed to crash the process.

## Question 017

### Question
What does "let it crash" mean?

### Answer
Instead of defensive code for every unexpected situation, processes crash on errors and supervisors restart them in a known good state. Expected errors are still handled explicitly.

## Question 018

### Question
What is a link?

### Answer
A bidirectional connection between processes: if one exits abnormally, the other receives an exit signal and also dies unless it traps exits. Links tie related processes together for coordinated failure.

## Question 019

### Question
What is a monitor?

### Answer
A unidirectional watch created with `erlang:monitor(process, Pid)`. When the monitored process exits, the watcher receives a `'DOWN'` message instead of dying. Monitors suit clients watching servers.

## Question 020

### Question
What is a module in Erlang?

### Answer
A file containing functions, declared with `-module(name)` and exporting public functions with `-export([fun/arity])`. Functions are identified by name and arity, so `area/1` and `area/2` are different functions.

## Question 021

### Question
How do you compile and run Erlang code?

### Answer
Compile in the shell with `c(module)` or with `erlc`, and use `rebar3` for projects, dependencies, releases, and tests. The `erl` shell lets you call functions interactively.

## Question 022

### Question
What is a binary?

### Answer
A sequence of bytes written `<<"hello">>` or `<<1, 2, 3>>`. Bit syntax matches and constructs binary data precisely, such as `<<Len:16, Payload:Len/binary>>`, which makes protocol parsing concise.

## Question 023

### Question
How do you handle exceptions?

### Answer
Use `try ... catch Class:Reason:Stacktrace -> ... end` for errors, throws, and exits when you need to recover locally. In most code, let unexpected errors crash and rely on supervision.

## Question 024

### Question
What is OTP?

### Answer
Open Telecom Platform: a set of libraries, design principles, and behaviours such as `gen_server`, `supervisor`, and `application` for building robust systems. Most production Erlang code uses OTP rather than raw processes.

## Question 025

### Question
How do you write tests in Erlang?

### Answer
Use EUnit for unit tests with `?assertEqual` macros and Common Test for integration and system tests. `rebar3 eunit` and `rebar3 ct` run them. PropEr or QuickCheck add property-based testing.
