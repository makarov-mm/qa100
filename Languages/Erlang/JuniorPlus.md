# Erlang — JuniorPlus

## Question 001

### Question
What happens to an unmatched message in a selective receive?

### Answer
It stays in the mailbox while the receive searches for a matching message. Persistent unmatched traffic can grow the mailbox and increase search cost.

## Question 002

### Question
What is a `gen_server`?

### Answer
An OTP behaviour for server processes holding state. You implement callbacks `init/1`, `handle_call/3` for synchronous requests, `handle_cast/2` for asynchronous ones, and `handle_info/2` for other messages. OTP handles the loop, timeouts, and system messages.

## Question 003

### Question
When should you use `call` versus `cast`?

### Answer
Use `gen_server:call` when the caller needs a reply or backpressure; it blocks with a default 5-second timeout. Use `cast` for fire-and-forget messages, accepting that the caller cannot tell whether the request succeeded.

## Question 004

### Question
What is a supervisor?

### Answer
An OTP process that starts, monitors, and restarts child processes according to a strategy. Child specs define how to start children and whether they are `permanent`, `transient`, or `temporary`.

## Question 005

### Question
What are the supervisor restart strategies?

### Answer
`one_for_one` restarts only the failed child, `one_for_all` restarts all children, and `rest_for_one` restarts the failed child and those started after it. Restart intensity limits prevent infinite restart loops.

## Question 006

### Question
What is a supervision tree?

### Answer
A hierarchy of supervisors and workers where failures are contained in subtrees. Designing it decides which components fail together and which remain isolated.

## Question 007

### Question
What is an OTP application?

### Answer
A component with a defined start and stop, a top supervisor, configuration, and an `.app` file listing modules and dependencies. Releases bundle applications with the runtime for deployment.

## Question 008

### Question
What is process registration?

### Answer
Associating a name with a pid using `register(Name, Pid)` or `{local, Name}` when starting a `gen_server`, so other processes can send messages without knowing the pid. For dynamic names, use `global`, `pg`, or registries.

## Question 009

### Question
How do you implement timeouts in `receive`?

### Answer
Add an `after Milliseconds -> ...` clause. `after 0` checks the mailbox without waiting. Timeouts prevent processes from waiting forever for replies that never come.

## Question 010

### Question
How does garbage collection work per process?

### Answer
Each process has its own heap and is garbage collected independently, so pauses are short and do not stop the whole system. Large binaries over 64 bytes are reference counted in a shared heap.

## Question 011

### Question
What causes binary memory leaks?

### Answer
A process holding a small sub-binary keeps the whole large reference-counted binary alive. Long-lived processes that touch many binaries but rarely garbage collect can accumulate memory. Copy small parts with `binary:copy/1` or hibernate processes.

## Question 012

### Question
What is ETS?

### Answer
Erlang Term Storage: in-memory tables owned by a process, readable concurrently by other processes with configurable access. They suit caches and lookup tables. Data is copied when read, and the table disappears when its owner dies.

## Question 013

### Question
What is the difference between ETS table types?

### Answer
`set` has unique keys, `ordered_set` keeps keys sorted, `bag` allows duplicate keys with different values, and `duplicate_bag` allows identical duplicates. Options like `read_concurrency` and `write_concurrency` tune performance.

## Question 014

### Question
How do you trap exits?

### Answer
`process_flag(trap_exit, true)` converts exit signals from linked processes into `{'EXIT', Pid, Reason}` messages. Supervisors trap exits to handle children's failures without dying.

## Question 015

### Question
What are normal and abnormal exit reasons?

### Answer
A process exiting with reason `normal` does not kill linked processes. Other reasons propagate to links. `kill` is untrappable and forces termination.

## Question 016

### Question
How do you use `logger` in modern Erlang?

### Answer
Call `logger:info/2` and related functions with format strings or maps, configure handlers and levels in `sys.config`, and use metadata for context like request IDs. It replaced the older `error_logger`.

## Question 017

### Question
What is hot code loading?

### Answer
The BEAM can keep two versions of a module; processes switch to the new version on their next fully qualified call. OTP supports state transformation with `code_change/3`. In practice, many teams deploy by restarting nodes instead.

## Question 018

### Question
How do Erlang nodes communicate in a cluster?

### Answer
Nodes connect with a shared cookie and send messages to remote pids transparently. Distribution is convenient for trusted networks but not secure by default over untrusted networks without TLS.

## Question 019

### Question
What are behaviours?

### Answer
Contracts defining callbacks that a module must implement, like `gen_server` or `supervisor`. You can define your own with `-callback` attributes to formalize plugin modules.

## Question 020

### Question
How do you use Dialyzer?

### Answer
Dialyzer analyzes code for type discrepancies using success typing and `-spec` annotations, catching unreachable code and wrong calls. Run it in CI with persistent lookup tables to keep it fast.

## Question 021

### Question
What is a property-based test in Erlang?

### Answer
With PropEr, you define generators and properties, such as "decoding an encoded message returns the original", and the tool tests many generated cases and shrinks failures.

## Question 022

### Question
How do you inspect a running system?

### Answer
Use the shell connected to a node with `remsh`, `observer` for a graphical view of processes and memory, `recon` for production-safe diagnostics, and `sys:get_state/1` to inspect `gen_server` state.

## Question 023

### Question
What is a `gen_statem`?

### Answer
An OTP behaviour for state machines with explicit states and transitions, supporting state timeouts and postponing events. It suits protocols and devices with well-defined states.

## Question 024

### Question
What is the danger of long mailboxes?

### Answer
Selective receive scans the mailbox, so many unmatched messages slow every receive, and memory grows. Monitor `message_queue_len`, apply backpressure, and avoid patterns that leave messages unconsumed.

## Question 025

### Question
How do you configure an application?

### Answer
Define defaults in the `.app.src` `env` section, override them in `sys.config` for releases, read them with `application:get_env/3`, and use runtime configuration for environment-specific values.
