# Erlang — Senior

## Question 001

### Question
What evidence would justify changing process granularity in a BEAM simulation?

### Answer
Compare mailbox growth, scheduler utilization, frame latency, and message volume under the same entity count. Grouping entities can reduce messages while changing isolation and load distribution.

## Question 002

### Question
When is Erlang a strong choice for a new system?

### Answer
For systems with massive concurrency, long-lived connections, soft real-time requirements, and high availability needs, such as messaging, telecom, IoT backends, and real-time coordination. It is less suited for heavy numeric computation without native code.

## Question 003

### Question
How do you design a supervision tree for a complex system?

### Answer
Group processes by failure domain and dependency, put stable infrastructure higher and volatile workers lower, choose restart strategies matching dependencies, and set restart intensities that escalate persistent failures instead of looping.

## Question 004

### Question
How do you handle network partitions in a distributed Erlang cluster?

### Answer
Decide per component whether to favor consistency or availability, use consensus libraries like Ra for strongly consistent state, detect partitions with node monitors, and design reconciliation after healing. Avoid relying on `global` for critical consistency.

## Question 005

### Question
How do you scale an Erlang system beyond one cluster?

### Answer
Use partitioned clusters with routing by key, external message brokers or databases for cross-cluster coordination, and avoid full-mesh distribution across many nodes. Design services to communicate through well-defined protocols.

## Question 006

### Question
How do you evaluate latency in a soft real-time BEAM system?

### Answer
Measure end-to-end latency percentiles under load, scheduler utilization, run queue lengths, reductions per process, and GC activity. Identify long NIFs, large messages, or bottleneck processes causing tail latency.

## Question 007

### Question
How do you approach changing process architecture in a running product?

### Answer
Prototype and benchmark alternatives with production-like load, compare mailbox sizes, latency, and throughput, roll out behind flags or in canary nodes, and keep message protocols compatible during the transition.

## Question 008

### Question
How do you ensure message protocol compatibility across versions?

### Answer
Version messages with tags, make receivers tolerant of unknown fields in maps, support both old and new formats during rolling upgrades, and remove old formats only after all nodes are upgraded.

## Question 009

### Question
How do you manage operational knowledge for BEAM systems?

### Answer
Provide runbooks for remote shell diagnostics with recon, dashboards for VM metrics, alerting on mailbox growth and memory, and training on safe production inspection to avoid running expensive commands on live nodes.

## Question 010

### Question
How do you integrate Erlang services into a polyglot architecture?

### Answer
Expose APIs over HTTP, gRPC, or message brokers, use standard observability formats, containerize releases, and avoid Erlang distribution across language boundaries. Clear contracts let other teams integrate easily.

## Question 011

### Question
How do you handle persistence for high-throughput Erlang systems?

### Answer
Batch writes, use asynchronous writers with backpressure, choose databases suited to write patterns, keep hot state in ETS with periodic snapshots, and ensure crash recovery semantics are documented.

## Question 012

### Question
How do you approach security in Erlang deployments?

### Answer
Secure distribution with TLS or avoid it across untrusted networks, never create atoms or evaluate code from external input, validate binary protocol parsing, keep OTP updated, and restrict remote shell access.

## Question 013

### Question
What lessons does Erlang's design offer to other ecosystems?

### Answer
Isolate failures, prefer immutable data and message passing, supervise and restart instead of complex error recovery, and design for observability. Actor frameworks in other languages adopt these ideas.

## Question 014

### Question
How do you decide between Erlang and Elixir for a team?

### Answer
Both run on the BEAM and interoperate fully. Elixir offers modern syntax, macros, and tooling like Mix and Phoenix that attract developers. Erlang has a long track record and a mature core. Team preference and ecosystem needs drive the choice.

## Question 015

### Question
How do you approach performance optimization on the BEAM?

### Answer
Profile with `eprof`, `fprof`, or `tprof`, reduce message copying by sending smaller data, use ETS and `persistent_term` for shared reads, avoid bottleneck processes, and use the JIT available since OTP 24. Move CPU-heavy work to NIFs carefully.

## Question 016

### Question
How do you test fault tolerance?

### Answer
Inject faults by killing processes, disconnecting nodes, and simulating slow dependencies in staging, verify that supervisors restart correctly and the system recovers within targets, and run chaos experiments regularly.

## Question 017

### Question
How do you choose between hot code upgrades and rolling restarts?

### Answer
Hot upgrades preserve in-memory state and connections but require careful appups and testing. Rolling restarts are simpler and safer when clients reconnect and state is persistent. Most modern deployments choose rolling restarts.

## Question 018

### Question
How do you build a numerical simulation that combines BEAM orchestration with native code?

### Answer
Use Erlang processes for coordination, distribution, and fault tolerance, and delegate heavy computation to native libraries through dirty NIFs or ports. Define clear data exchange formats and test numerical results independently.

## Question 019

### Question
How do you plan capacity for an Erlang system?

### Answer
Measure memory per process and per connection, CPU per request, message rates, and scheduler utilization under load, then extrapolate with headroom. Test the limits of process counts, ports, and file descriptors.

## Question 020

### Question
How do you onboard developers to Erlang?

### Answer
Teach pattern matching, processes and messages, OTP behaviours, and supervision with small exercises, review designs for process structure, and use code review to reinforce idioms such as tagged returns and let-it-crash.

## Question 021

### Question
How do you handle overload gracefully?

### Answer
Detect overload through queue lengths and latency, shed or reject requests early with clear responses, prioritize critical traffic, and use circuit breakers for dependencies. Libraries like `jobs` or `safety_valve` provide load regulation.

## Question 022

### Question
How do you approach long-term maintenance of OTP versions?

### Answer
Upgrade OTP regularly to receive performance improvements and security fixes, test with new releases in CI early, and follow deprecations. Staying many versions behind complicates dependency updates.

## Question 023

### Question
How do you document a supervision and process architecture?

### Answer
Maintain diagrams of supervision trees, describe each process's responsibilities, message protocols, and failure behavior, and keep them updated with code changes. This is essential for debugging incidents.

## Question 024

### Question
How do you balance consistency and availability for shared state on the BEAM?

### Answer
Use local process state for single-owner data, CRDTs or eventually consistent replication for highly available state, and consensus-based stores for critical consistency. Make the choice explicit per data type.

## Question 025

### Question
What does a healthy Erlang codebase look like to you?

### Answer
Clear OTP structure, well-designed supervision trees, typed specs checked by Dialyzer, property and integration tests, observable metrics, documented protocols, current OTP version, and releases built reproducibly.
