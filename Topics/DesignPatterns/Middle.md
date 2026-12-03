# Design Patterns Middle Interview Questions

Apply patterns in real codebases: concurrency, persistence, resilience, and refactoring of existing designs.

## Question 001

### Question
How do you recognize when a pattern is making code worse?

### Answer
Signs include abstractions with a single implementation and no planned variation, call chains that pass through several layers doing nothing, and new team members unable to follow control flow. Remove the indirection or inline it. Patterns should reduce the cost of real changes, not anticipate imaginary ones.

## Question 002

### Question
What is the Specification pattern?

### Answer
It encapsulates a business rule as an object with `IsSatisfiedBy(candidate)` that can be combined with `And`, `Or`, and `Not`. Specifications can also produce expression trees for ORM queries, so the same rule filters in memory and in the database. Keep them focused to avoid an opaque rule engine.

## Question 003

### Question
What is the Pipeline or middleware pattern?

### Answer
A request passes through an ordered sequence of components, each able to act before and after calling the next. ASP.NET Core middleware, MediatR behaviors, and HTTP message handlers use it for logging, validation, and retries. Order matters, for example authentication before authorization.

## Question 004

### Question
How would you implement cross-cutting concerns such as logging and retry without polluting business code?

### Answer
Use decorators around interfaces, pipeline behaviors, middleware, or interceptors in the DI container. For example, register `RetryingPaymentGateway` wrapping the real gateway. Aspect-oriented frameworks can weave code automatically, but explicit decorators are easier to debug.

## Question 005

### Question
What is the Circuit Breaker pattern?

### Answer
It wraps calls to a remote dependency and stops calling it after repeated failures, returning errors immediately while open. After a timeout, it allows a few trial calls in a half-open state and closes again if they succeed. It prevents cascading failures and resource exhaustion; Polly implements it in .NET.

## Question 006

### Question
What is the Retry pattern, and what must accompany it?

### Answer
Retrying transient failures with exponential backoff and jitter. The operation must be idempotent or protected by idempotency keys, and total time must respect the caller's deadline. Retrying at several layers multiplies attempts and can overload a recovering service.

## Question 007

### Question
What is the Bulkhead pattern?

### Answer
Isolate resources such as thread pools, connection pools, or concurrency limits per dependency or tenant, so one failing component cannot consume everything. A slow reporting service should not exhaust the connections the checkout path needs.

## Question 008

### Question
What is the CQRS pattern?

### Answer
Command Query Responsibility Segregation separates models for writes (commands) and reads (queries). The write side enforces invariants; the read side is optimized for display, possibly in different storage. It adds complexity and eventual consistency, so use it where read and write needs genuinely diverge.

## Question 009

### Question
What is the Domain Event pattern?

### Answer
An aggregate records events such as `OrderPlaced` when its state changes, and handlers react after or within the transaction. This decouples side effects like sending emails from the core logic. Decide whether handlers run in the same transaction and how integration events are published reliably.

## Question 010

### Question
What is the Producer-Consumer pattern?

### Answer
Producers put work into a bounded queue and consumers take it, decoupling their rates. In .NET, `System.Threading.Channels` supports async producers and consumers. Bounded capacity provides backpressure so producers slow down instead of exhausting memory.

## Question 011

### Question
What is the Active Object pattern?

### Answer
Method calls on an object are turned into messages queued for execution on the object's own thread, returning futures. It serializes access without locks in callers. Actor frameworks such as Akka and Orleans generalize this idea.

## Question 012

### Question
What is the Double-Checked Locking pattern, and why is it risky?

### Answer
Check a condition without a lock, then lock and check again before initializing. Without correct memory barriers, another thread can see a partially constructed object. In .NET use `Lazy<T>` or `LazyInitializer`; in Java the field must be `volatile`.

## Question 013

### Question
What is the Object Pool pattern, and when is it worth it?

### Answer
Reuse expensive objects instead of creating and destroying them. Database connections, threads, and large buffers via `ArrayPool<T>` are good candidates. Pooling cheap objects adds complexity and can hurt GC performance; objects must be reset correctly before reuse.

## Question 014

### Question
How does the Hexagonal (Ports and Adapters) architecture use patterns?

### Answer
The domain defines ports, which are interfaces for what it needs and offers, and adapters implement them for databases, HTTP, or messaging. It applies Dependency Inversion and Adapter at the architecture level. The domain can be tested without infrastructure, and adapters can be replaced.

## Question 015

### Question
What is the Anti-Corruption Layer pattern?

### Answer
A translation layer between your model and an external or legacy system with a different model. It uses adapters and facades to convert concepts so foreign terminology and constraints do not leak into your domain. It is essential when integrating legacy systems during migration.

## Question 016

### Question
What is the Strangler Fig pattern?

### Answer
Gradually replace a legacy system by routing specific features to a new implementation behind a facade or proxy, until the old system can be retired. It avoids risky big-bang rewrites. Each step needs clear routing rules and data synchronization between old and new parts.

## Question 017

### Question
How do you test code that uses the Singleton pattern?

### Answer
Static singletons are hard to replace. Refactor to an interface registered as a singleton in the DI container and inject it. If you cannot refactor, add a seam such as an internal setter for tests, but recognize it as a temporary measure.

## Question 018

### Question
How do you implement the Observer pattern without memory leaks in long-lived publishers?

### Answer
Unsubscribe deterministically using `IDisposable` subscriptions, use weak event patterns where supported, or use an event aggregator with explicit lifetimes. Reactive Extensions return `IDisposable` from `Subscribe` for this reason. Profile memory to confirm subscribers are collected.

## Question 019

### Question
What is the Saga pattern?

### Answer
A long-running business transaction spanning services is split into local transactions, each with a compensating action. Orchestration uses a coordinator that sends commands; choreography lets services react to each other's events. Compensations must be idempotent and the business must accept intermediate states.

## Question 020

### Question
What is the Outbox pattern, and which problem does it solve?

### Answer
It avoids the dual-write problem of updating a database and publishing a message separately. The change and the message are stored in the same transaction, and a relay publishes stored messages afterward. Consumers must handle duplicates because delivery is at least once.

## Question 021

### Question
What is the Idempotent Receiver pattern?

### Answer
A message consumer records processed message IDs or uses natural idempotency so that duplicate deliveries have no additional effect. With at-least-once delivery this is required. Store the deduplication record in the same transaction as the side effect.

## Question 022

### Question
When would you use the Interpreter pattern?

### Answer
For a small domain-specific language with a simple grammar, such as filter expressions or rule definitions, represented as a tree of expression objects with an `Interpret` method. For complex grammars, use a parser generator and compile to more efficient forms.

## Question 023

### Question
What is the Event Aggregator pattern?

### Answer
A central hub where publishers post events and subscribers register by event type, without knowing about each other. It is common in desktop MVVM applications such as Prism. Overuse makes control flow hard to trace, so keep event types well documented.

## Question 024

### Question
How do generic constraints and functional features replace some classic patterns?

### Answer
Delegates and lambdas replace many single-method Strategy and Command classes, generics reduce duplicate factories, and pattern matching can replace simple visitors. Choose the language feature when it expresses the intent more directly; keep a class when the behavior needs state, naming, or multiple methods.

## Question 025

### Question
How would you refactor a God class toward better patterns?

### Answer
Identify cohesive groups of fields and methods, add characterization tests, then extract classes one responsibility at a time, introducing interfaces where dependencies need to vary. A facade can preserve the old API for callers during the transition. Commit in small steps with passing tests.
