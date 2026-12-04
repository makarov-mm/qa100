# Python — Senior

## Question 001

### Question
How do you keep a Python reference implementation independent from a production solver?

### Answer
Derive it from a separate formulation or analytic case, use small inspectable inputs, and test known limits. Translating the production code line by line can preserve the same error.

## Question 002

### Question
When is Python the right choice for a production backend, and when is it not?

### Answer
It fits API services, data pipelines, orchestration, and teams that value development speed and the scientific ecosystem. It is weaker for CPU-bound low-latency services and very high-throughput workloads without native extensions. Profile realistic loads and isolate hot paths in compiled code.

## Question 003

### Question
How do you scale a Python web service?

### Answer
Run multiple worker processes per host with an ASGI or WSGI server, scale horizontally behind a load balancer, use async I/O for high concurrency, offload CPU work to job queues, cache aggressively, and keep services stateless.

## Question 004

### Question
How do you introduce static typing into a large untyped Python codebase?

### Answer
Add type checking in CI with lenient settings, type public interfaces and new code first, use stubs for untyped dependencies, tighten strictness module by module, and track progress. Types improve refactoring safety substantially in large codebases.

## Question 005

### Question
How do you manage dependencies and supply-chain risk in Python?

### Answer
Use lock files with hashes, private indexes or proxies, dependency scanning with pip-audit, pinned versions in CI, review new dependencies, and trusted publishing for internal packages. Typosquatting and malicious packages on PyPI are real threats.

## Question 006

### Question
How do you design a numerical verification framework for a simulation product?

### Answer
Maintain a suite of analytic and manufactured-solution cases, convergence studies, conservation checks, and regression baselines with tolerances per quantity, run nightly against the production solver, and track results over time to catch drift.

## Question 007

### Question
What is the method of manufactured solutions?

### Answer
Choose an analytic solution, substitute it into the governing equations to derive source terms, run the solver with those sources, and compare to the chosen solution. It verifies the implementation and convergence order even when no physical analytic solution exists.

## Question 008

### Question
How do you prevent a reference implementation from sharing the production solver's bugs?

### Answer
Develop it independently from equations rather than from production code, use different algorithms or discretizations where possible, review it separately, and validate both against analytic cases. Shared code or copied formulas reintroduce correlated errors.

## Question 009

### Question
How do you decide between pure Python, NumPy, Numba, Cython, and Rust or C++ extensions?

### Answer
Start with clear Python and NumPy, measure, then use Numba for numeric kernels, Cython for mixed Python and C code, and Rust (PyO3) or C++ (pybind11) for complex high-performance components or when you need strong safety guarantees. Consider build complexity and team skills.

## Question 010

### Question
How do you make Python services observable?

### Answer
Use structured logging, OpenTelemetry instrumentation for traces and metrics, health and readiness endpoints, and profiling in production with low-overhead samplers. Track latency percentiles, error rates, worker saturation, and GC behavior.

## Question 011

### Question
How do you handle long-running background jobs?

### Answer
Use a task queue such as Celery, RQ, or Dramatiq with a reliable broker, make tasks idempotent, set timeouts and retries with backoff, persist job state, and monitor queue length and failures. For workflows, consider Temporal or Airflow.

## Question 012

### Question
How do you approach migration to new Python versions?

### Answer
Test against new versions early in CI, check dependency compatibility, address deprecations flagged by warnings, and roll out environment by environment. New versions often bring significant performance gains, so staying current pays off.

## Question 013

### Question
What are the trade-offs of the free-threaded Python build?

### Answer
It removes the GIL so threads can run Python code in parallel on multiple cores. Single-threaded performance may be somewhat lower, and C extensions must be thread-safe and explicitly support it. Evaluate with your dependencies before adopting.

## Question 014

### Question
How do you build reproducible environments across teams and CI?

### Answer
Use one project tool such as uv or Poetry with committed lock files, pin the Python version, build container images from lock files, and avoid installing unpinned packages in CI. Reproducible environments make numerical results comparable.

## Question 015

### Question
How do you organize a monorepo with many Python packages?

### Answer
Use workspace support in uv or similar tools, define package boundaries and dependency direction, share tooling configuration, run affected tests, and publish internal packages with versioning only when consumed outside the repository.

## Question 016

### Question
How do you secure Python web applications?

### Answer
Validate input with schemas, use parameterized queries, enable framework protections against CSRF and XSS, manage secrets externally, avoid unsafe deserialization like pickle or `yaml.load`, keep dependencies patched, and run security linters such as Bandit.

## Question 017

### Question
How do you manage data quality in Python data pipelines?

### Answer
Validate schemas and value constraints at ingestion with tools like pandera or Great Expectations, quarantine bad records, track lineage, make transformations idempotent and testable, and monitor volumes and distributions for anomalies.

## Question 018

### Question
How would you design a Python SDK for external users?

### Answer
Provide a small, well-typed public API, stable versioning, clear errors, sync and async clients if needed, retries and timeouts with sensible defaults, documentation with examples, and backward compatibility policies. Hide internals behind private modules.

## Question 019

### Question
How do you evaluate Python performance regressions?

### Answer
Maintain benchmarks with pytest-benchmark or asv on representative workloads, run them on stable hardware, compare against baselines per commit, and investigate significant changes with profilers.

## Question 020

### Question
How do you approach scientific code quality in research-heavy teams?

### Answer
Introduce lightweight practices: version control, tests for core functions, notebooks converted to modules for reusable logic, reproducible environments, code review, and documentation of assumptions and units. Adopt them gradually to keep researchers productive.

## Question 021

### Question
How do you handle units in physics calculations?

### Answer
Use a units library such as Pint for interfaces and validation, convert to consistent internal units at boundaries, and document units in names or types. Unit mismatches are a classic source of silent errors.

## Question 022

### Question
What are the risks of Jupyter notebooks in production workflows?

### Answer
Hidden state from out-of-order execution, poor version control diffs, lack of tests, and copy-pasted code. Move reusable logic into modules, use notebooks for exploration and reporting, and run them headlessly with tools like papermill only when necessary.

## Question 023

### Question
How do you design APIs that serve both Python and compiled clients?

### Answer
Use language-neutral contracts like OpenAPI or gRPC with protobuf, generate clients, version the schema, and avoid Python-specific serialization. This lets .NET or C++ components consume the same service.

## Question 024

### Question
How do you mentor engineers writing Python in a polyglot team?

### Answer
Share idiomatic Python practices, enforce formatting and typing through tooling, review for clarity and testability, explain performance characteristics, and encourage clear boundaries with other languages through well-defined interfaces.

## Question 025

### Question
What does a healthy Python codebase look like to you?

### Answer
Current Python version, locked dependencies, typed public interfaces, formatted and linted code, fast reliable tests including numerical verification, clear package structure, observability in services, and documented assumptions about units and tolerances.
