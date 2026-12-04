# Erlang — Middle

## Question 001

### Question
How can a simulation avoid mixing positions from different time steps?

### Answer
Tag messages with a tick number and assign ownership of each entity's current state. Advance the shared simulation step only when its required inputs are available.

## Question 002

### Question
How do BEAM schedulers work?

### Answer
By default the VM runs one scheduler thread per CPU core, each with its own run queue, preempting processes after a budget of reductions. Load balancing migrates processes between queues. Dirty schedulers run long native code without blocking normal schedulers.

## Question 003

### Question
Why must NIFs be short or use dirty schedulers?

### Answer
A native implemented function runs on a scheduler thread and cannot be preempted. Long NIFs block other processes and hurt latency. Keep them under about a millisecond, yield, or run them on dirty CPU or I/O schedulers.

## Question 004

### Question
How do you choose process granularity in a design?

### Answer
Model processes around units of concurrency and failure isolation, not every object. One process per connection or per entity is common; too many fine-grained processes add messaging overhead, too few create bottlenecks.

## Question 005

### Question
How do you prevent a `gen_server` from becoming a bottleneck?

### Answer
Keep callbacks fast, move heavy work to other processes, read shared data from ETS instead of calling the server, partition state across several servers by key, and measure message queue lengths.

## Question 006

### Question
How do you apply backpressure in Erlang systems?

### Answer
Use synchronous calls to slow producers, bounded queues or worker pools, demand-driven protocols, and load regulation libraries. Fire-and-forget casts provide no backpressure and can flood mailboxes.

## Question 007

### Question
How do you design a worker pool?

### Answer
Libraries like poolboy manage a fixed set of workers with checkout and checkin, limiting concurrent access to resources such as database connections. Monitor callers so workers are returned if callers crash.

## Question 008

### Question
How do you handle a long-running computation without blocking a `gen_server`?

### Answer
Spawn a task or worker process to do the work and reply later with `gen_server:reply/2` using the saved `From`, returning `{noreply, State}` from `handle_call`. This keeps the server responsive.

## Question 009

### Question
How do you structure a simulation with many entities on the BEAM?

### Answer
Partition entities into processes by region or group, define a tick protocol with explicit step numbers, collect inputs before advancing, and keep shared read-only data in ETS. Measure message volume and scheduler utilization to tune grouping.

## Question 010

### Question
How do you handle time and ordering in distributed messages?

### Answer
Message order is preserved only between a pair of processes. Across different senders there is no global order, so include logical timestamps or sequence numbers and design handlers to tolerate reordering or delay.

## Question 011

### Question
What are the risks of Erlang distribution at scale?

### Answer
Full-mesh connections grow quadratically, large messages block the distribution channel, network partitions cause split-brain issues, and `global` registration can be slow. Use partial meshes, `pg` for groups, and careful partition handling.

## Question 012

### Question
How do you secure distributed Erlang?

### Answer
Run distribution over TLS, restrict network access to the distribution ports, use strong cookies, and avoid exposing nodes to untrusted networks, since any connected node can execute code on others.

## Question 013

### Question
How do you diagnose memory problems in production?

### Answer
Use `recon` to find processes with largest memory or message queues, check binary memory with `recon:bin_leak/1`, inspect ETS table sizes, and monitor `erlang:memory/0` over time.

## Question 014

### Question
How do you build releases?

### Answer
`rebar3 release` uses relx to bundle the application, dependencies, and optionally the runtime into a self-contained package with start scripts, `sys.config`, and `vm.args`. Releases are deployed as immutable artifacts.

## Question 015

### Question
How do you tune the VM?

### Answer
Adjust flags in `vm.args`, such as scheduler counts, `+P` for process limits, async threads, and memory allocator settings, based on measurement. Defaults are good for most workloads.

## Question 016

### Question
How do you use `persistent_term`?

### Answer
It stores rarely updated global data that can be read extremely fast without copying. Updating or deleting a term triggers a global garbage collection scan, so use it only for data like configuration that seldom changes.

## Question 017

### Question
How do you implement rate limiting?

### Answer
Use token buckets stored in ETS with atomic counters (`ets:update_counter`) or the `counters` module, or per-key processes. Libraries provide distributed rate limiting with shared state when needed.

## Question 018

### Question
How do you test concurrent code in Erlang?

### Answer
Use Common Test for integration scenarios, PropEr statem tests to model stateful systems with random command sequences, and Concuerror to systematically explore interleavings for small concurrent programs.

## Question 019

### Question
How do you handle state in a process that must survive restarts?

### Answer
Persist critical state to ETS owned by a stable process, Mnesia, or an external database, and reload it in `init/1`. Decide which state is reconstructible and which must be durable.

## Question 020

### Question
What is Mnesia, and what are its trade-offs?

### Answer
A distributed database built into Erlang/OTP storing Erlang terms with transactions and replication. It integrates tightly but has limitations with large data, network partitions, and operational tooling compared with external databases.

## Question 021

### Question
How do you interoperate with other languages?

### Answer
Use ports to communicate with external programs over stdin and stdout safely, NIFs for fast in-process native code with crash risk, C nodes for distribution protocol integration, or network protocols like HTTP and gRPC.

## Question 022

### Question
Why are ports safer than NIFs?

### Answer
A port runs native code in a separate OS process, so crashes do not take down the VM. Communication overhead is higher, but isolation is preserved. NIFs crashing can crash the whole node.

## Question 023

### Question
How do you handle configuration changes at runtime?

### Answer
Reload configuration with `application:set_env/3` and notify relevant processes, or restart affected subtrees. Make processes read configuration through a controlled mechanism so changes take effect predictably.

## Question 024

### Question
How do you instrument Erlang applications?

### Answer
Use `telemetry` events for metrics, OpenTelemetry for traces, `logger` metadata for correlation, and export VM metrics such as run queue lengths, process counts, and memory to monitoring systems.

## Question 025

### Question
How do you upgrade a running system?

### Answer
Use relups and appups for hot upgrades when downtime is unacceptable, though they are complex to prepare and test. Most systems use rolling restarts of nodes behind a load balancer with backward-compatible messages.
