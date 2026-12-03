# JavaScript Middle Interview Questions

Reason about engine internals, performance, Node.js runtime behavior, and robust asynchronous architecture.

## Question 001

### Question
How do JavaScript engines like V8 optimize code?

### Answer
V8 parses code, runs it in the Ignition interpreter, collects type feedback, and compiles hot functions with optimizing compilers such as Maglev and TurboFan. Optimizations rely on stable object shapes and types; when assumptions break, code is deoptimized back to the interpreter.

## Question 002

### Question
What are hidden classes or shapes, and how do they affect performance?

### Answer
Engines assign objects with the same property layout a shared shape, enabling fast property access via inline caches. Adding properties in different orders or deleting properties creates different shapes and makes call sites polymorphic and slower. Initialize all properties in the constructor in a consistent order.

## Question 003

### Question
How does garbage collection work in V8?

### Answer
V8 uses a generational collector: a young generation collected frequently with a fast scavenger, and an old generation collected with incremental, concurrent mark-and-sweep and compaction. Many short-lived allocations are cheap, but retained objects increase major GC cost.

## Question 004

### Question
How does the Node.js event loop differ from the browser's?

### Answer
Node's loop, implemented by libuv, has phases: timers, pending callbacks, poll for I/O, check for `setImmediate`, and close callbacks. Microtasks and `process.nextTick` callbacks run between operations, with `nextTick` before promise microtasks. File system and some crypto work run on a libuv thread pool.

## Question 005

### Question
What is the difference between `setImmediate`, `setTimeout(fn, 0)`, and `process.nextTick`?

### Answer
`process.nextTick` runs before other microtasks, as soon as the current operation completes. `setImmediate` runs in the check phase after I/O polling. `setTimeout(fn, 0)` runs in the timers phase; relative order with `setImmediate` is not guaranteed outside an I/O callback. Recursive `nextTick` can starve I/O.

## Question 006

### Question
How do you handle CPU-intensive work in Node.js?

### Answer
Move it off the event loop with `worker_threads`, a separate process, or a native module, or break it into chunks that yield with `setImmediate`. Blocking the loop delays every request on that process. Monitor event loop lag.

## Question 007

### Question
What are streams in Node.js, and why use them?

### Answer
Streams process data incrementally: readable, writable, duplex, and transform. They keep memory usage constant for large files or responses and support backpressure. Use `stream.pipeline` to connect streams with proper error handling and cleanup.

## Question 008

### Question
What is backpressure in Node.js streams?

### Answer
When a writable stream's buffer exceeds its `highWaterMark`, `write()` returns `false`, and the producer should pause until the `drain` event. `pipe` and `pipeline` handle this automatically. Ignoring it buffers unbounded data in memory.

## Question 009

### Question
How do you cancel asynchronous operations in modern JavaScript?

### Answer
Pass an `AbortSignal` from an `AbortController` to APIs such as `fetch`, Node's `fs` and timers promises, and your own functions. Use `AbortSignal.timeout(ms)` for timeouts and `AbortSignal.any` to combine signals. Check `signal.aborted` and listen for the `abort` event in custom code.

## Question 010

### Question
How do you limit concurrency for many asynchronous tasks?

### Answer
Avoid launching thousands of promises at once with `Promise.all`. Use a pool that runs at most N tasks, via libraries like p-limit, or process items in batches. This protects downstream services and file descriptor limits.

## Question 011

### Question
What causes memory leaks in Node.js services?

### Answer
Unbounded caches, global arrays accumulating data, event listeners added per request and never removed, closures retaining large objects, and timers that are never cleared. Diagnose with heap snapshots via `--inspect` and Chrome DevTools, comparing snapshots over time.

## Question 012

### Question
How does tree-shaking work, and what prevents it?

### Answer
Bundlers use the static structure of ES module imports to remove unused exports. Side effects at module level, CommonJS modules, dynamic property access on namespaces, and missing `"sideEffects": false` hints prevent removal. It reduces bundle size significantly for large libraries.

## Question 013

### Question
What is code splitting?

### Answer
Splitting a bundle into chunks loaded on demand, typically using dynamic `import()` for routes or heavy components. The initial page loads faster, and users download code only for features they use. Prefetching likely next chunks hides the delay.

## Question 014

### Question
How do you measure and improve front-end performance?

### Answer
Measure Core Web Vitals: Largest Contentful Paint, Interaction to Next Paint, and Cumulative Layout Shift, using Lighthouse and real user monitoring. Improve by reducing JavaScript size, deferring non-critical scripts, optimizing images, avoiding long tasks, and caching assets.

## Question 015

### Question
What is a long task, and how do you break it up?

### Answer
A task blocking the main thread for more than 50 ms, delaying input handling and rendering. Split work into chunks and yield with `scheduler.yield()` where supported, `setTimeout`, or `requestIdleCallback`, or move it to a web worker.

## Question 016

### Question
What is the difference between `requestAnimationFrame` and timers for animation?

### Answer
`requestAnimationFrame` runs the callback right before the browser paints, synchronized with the display refresh rate, and pauses in background tabs. Timers are not aligned with frames, causing jank. Use CSS transitions or the Web Animations API when possible.

## Question 017

### Question
What are Proxy and Reflect used for?

### Answer
A `Proxy` intercepts operations on an object, such as property reads and writes, through traps. Frameworks like Vue use proxies for reactivity. `Reflect` provides default implementations of these operations, used inside traps to forward behavior correctly.

## Question 018

### Question
How do you design error handling for a Node.js API?

### Answer
Use centralized error middleware, distinguish operational errors such as validation failures from programmer errors, return consistent error responses without stack traces, log with context and request IDs, and let the process restart on unexpected errors rather than continuing in an unknown state.

## Question 019

### Question
How do you scale a Node.js application across CPU cores?

### Answer
Run multiple processes, using the `cluster` module or, more commonly, several container replicas behind a load balancer. Keep processes stateless and move shared state to Redis or a database. Worker threads help for CPU-bound tasks within a process.

## Question 020

### Question
How do you secure a Node.js application's dependencies?

### Answer
Use lock files, `npm ci`, `npm audit` or tools like Snyk, review new dependencies for maintenance and size, pin CI actions, and consider restricting install scripts. Supply-chain attacks through hijacked or typosquatted npm packages are common.

## Question 021

### Question
What is prototype pollution?

### Answer
An attack where input like `{"__proto__": {"isAdmin": true}}` merged into objects modifies `Object.prototype`, affecting all objects. It arises from unsafe deep merge or path-setting functions. Validate keys, use `Object.create(null)` or `Map` for dictionaries, and keep libraries updated.

## Question 022

### Question
What are the trade-offs of server-side rendering versus client-side rendering?

### Answer
SSR sends rendered HTML for faster first content and better SEO but adds server load and hydration cost. CSR ships a minimal page and renders in the browser, simplifying hosting but delaying content. Static generation and streaming SSR offer middle grounds.

## Question 023

### Question
What is hydration?

### Answer
After server-rendered HTML loads, client JavaScript attaches event listeners and state to the existing markup to make it interactive. Mismatches between server and client output cause warnings or re-rendering. Partial or island hydration reduces the JavaScript needed.

## Question 024

### Question
How do you implement reliable retries for HTTP calls in JavaScript?

### Answer
Retry only idempotent requests or those with idempotency keys, on transient errors like network failures, 429, and 503, using exponential backoff with jitter and a maximum attempt count. Respect `Retry-After`, and combine with timeouts via `AbortSignal`.

## Question 025

### Question
What are the newer language features worth knowing in recent ECMAScript versions?

### Answer
Array methods `toSorted`, `toReversed`, `with`, and `findLast`, `Object.groupBy`, `Promise.withResolvers`, `Array.fromAsync`, new `Set` methods like `union` and `intersection`, `Iterator` helpers, and the `using` declaration for explicit resource management in recent runtimes.
