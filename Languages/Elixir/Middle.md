# Elixir — Middle

## Question 001

### Question
How can a GenServer serialize updates to simulation settings?

### Answer
Give the process ownership of the settings and apply updates in its callbacks. Return immutable snapshots to readers and decide when the solver adopts a new configuration.

## Question 002

### Question
How do you design process architecture in an Elixir application?

### Answer
Use processes for concurrency, isolation, and state that must live over time, not for code organization. Keep pure logic in plain modules, wrap stateful parts in GenServers, and supervise them in a tree reflecting failure dependencies.

## Question 003

### Question
How do you avoid a single GenServer bottleneck?

### Answer
Partition state by key across many processes with a Registry or `PartitionSupervisor`, move read-heavy data to ETS, offload heavy work to tasks, and keep callbacks fast. Measure mailbox length and latency.

## Question 004

### Question
What is `PartitionSupervisor`?

### Answer
A supervisor that starts multiple instances of a child and routes requests by key, spreading load across partitions without writing custom sharding code.

## Question 005

### Question
How do you use ETS from Elixir?

### Answer
Create tables with `:ets.new`, owned by a long-lived process, insert tuples, and read concurrently from any process. Use `read_concurrency: true` for read-heavy caches and remember tables die with their owner.

## Question 006

### Question
What are GenStage and Broadway?

### Answer
GenStage implements demand-driven producer-consumer pipelines with backpressure. Broadway builds on it for data ingestion from queues like Kafka, SQS, or RabbitMQ, with batching, concurrency, and acknowledgements.

## Question 007

### Question
How do you handle backpressure in Elixir systems?

### Answer
Use demand-driven processing with GenStage or Broadway, bounded concurrency with `Task.async_stream`, synchronous calls instead of casts for flow control, and load shedding when queues grow.

## Question 008

### Question
How do you write numerical code efficiently in Elixir?

### Answer
Plain Elixir lists are slow for heavy numeric work. Use Nx for tensor computations with backends like EXLA or Torchx for CPU and GPU acceleration, or delegate to native code through NIFs written with Rustler.

## Question 009

### Question
What is Nx?

### Answer
Numerical Elixir provides multi-dimensional tensors and numerical definitions compiled with backends such as XLA for CPU and GPU execution. It powers machine learning libraries like Axon and Bumblebee.

## Question 010

### Question
How do you separate simulation logic from process state?

### Answer
Keep simulation steps as pure functions taking a state and inputs and returning a new state, tested without processes. The GenServer only orchestrates ticks, receives inputs, and publishes snapshots.

## Question 011

### Question
How do you publish simulation updates to many clients?

### Answer
Use Phoenix.PubSub to broadcast snapshots or diffs on topics, with clients subscribed through channels or LiveView. Throttle updates to a fixed frame rate and send only changes when possible.

## Question 012

### Question
How do you scale Phoenix channels and LiveView?

### Answer
Each connection is a process, so the BEAM handles many connections per node. Cluster nodes with libcluster, distribute PubSub across nodes, minimize per-connection state, and load test with realistic message rates.

## Question 013

### Question
How do you test GenServers?

### Answer
Test the pure logic separately, then start the server in tests with `start_supervised!` so it is cleaned up, call its client API, and assert results. Avoid testing internal state directly.

## Question 014

### Question
How do you test concurrent behavior reliably?

### Answer
Use synchronization through messages or monitors instead of sleeps, assert received messages with `assert_receive` and timeouts, and isolate global state. Property-based tests with StreamData help find edge cases.

## Question 015

### Question
How do Ecto multi and transactions work?

### Answer
`Ecto.Multi` composes multiple operations into one transaction, running them in order and returning which step failed. It keeps complex database changes atomic and readable.

## Question 016

### Question
How do you handle database migrations safely in production?

### Answer
Write reversible migrations, avoid long locks with concurrent index creation, split schema changes into backward-compatible steps for rolling deploys, and run migrations from release tasks.

## Question 017

### Question
How do you build and deploy releases?

### Answer
`mix release` builds a self-contained release with the BEAM runtime, configured through `runtime.exs` and environment variables. Deploy releases in containers or directly, and run migrations through release commands.

## Question 018

### Question
How do you cluster Elixir nodes?

### Answer
Use libcluster with strategies for DNS, Kubernetes, or gossip to connect nodes automatically, and use distributed tools like `:pg` or Phoenix.PubSub. Plan for network partitions and node restarts.

## Question 019

### Question
How do you instrument Elixir applications?

### Answer
Emit `:telemetry` events, which Phoenix and Ecto already do, attach metrics reporters like Prometheus exporters, use OpenTelemetry for tracing, and use LiveDashboard for runtime insight.

## Question 020

### Question
What are macros, and when should you write them?

### Answer
Macros transform code at compile time using quoted expressions, enabling DSLs such as Ecto queries and Phoenix routers. Write them only when functions cannot express the abstraction, because macros complicate debugging.

## Question 021

### Question
How do you handle errors in long-running processes?

### Answer
Let unexpected errors crash so supervisors restart a clean state, handle expected errors with tagged tuples, persist important state externally, and log failures with context. Avoid catching everything to keep a broken process alive.

## Question 022

### Question
How do you implement rate limiting or throttling?

### Answer
Use ETS counters with time windows, token buckets in processes, or libraries like Hammer with pluggable backends. For distributed limits, use a shared store like Redis or partitioned ownership of keys.

## Question 023

### Question
How do you profile Elixir code?

### Answer
Use `:eprof`, `:fprof`, or `mix profile.tprof`, Benchee for microbenchmarks, and observer or LiveDashboard for process-level insight. Check message queues and reductions to find hot processes.

## Question 024

### Question
How do you call Rust from Elixir safely?

### Answer
Use Rustler to write NIFs in Rust, which reduces crash risk through Rust's safety, and mark long computations to run on dirty schedulers. Keep data conversions small and well tested.

## Question 025

### Question
How do you design APIs between contexts in Phoenix?

### Answer
Expose functions with clear inputs and outputs, return domain structs or tagged tuples, hide Ecto queries inside contexts, and avoid one context calling another's repository directly.
