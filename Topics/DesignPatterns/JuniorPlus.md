# Design Patterns JuniorPlus Interview Questions

Compare similar patterns, apply SOLID in code, and choose between alternatives for a concrete design problem.

## Question 001

### Question
How do Decorator and Proxy differ when both wrap an object with the same interface?

### Answer
Their intent differs. A decorator adds responsibilities and is usually composed by the client, often in stacks. A proxy controls access to the real subject, for example lazy creation, authorization, or remote calls, and typically manages that subject's lifecycle itself.

## Question 002

### Question
How do Adapter and Facade differ?

### Answer
An adapter makes one existing interface match another expected interface, usually wrapping a single class. A facade defines a new, simpler interface over a whole subsystem. Adapter is about compatibility; Facade is about simplification.

## Question 003

### Question
How do Strategy and State differ if their code looks the same?

### Answer
Both delegate to an interchangeable object. In Strategy, the client chooses the algorithm and strategies are independent of each other. In State, the context's state objects typically trigger transitions to other states, and the behavior changes as the object's lifecycle progresses.

## Question 004

### Question
What is the Abstract Factory pattern?

### Answer
An interface for creating families of related objects without specifying concrete classes. A UI toolkit factory might create matching `Button` and `Checkbox` for Windows or macOS. Adding a new product type requires changing every factory, which is its main drawback.

## Question 005

### Question
What is the Single Responsibility Principle in practice?

### Answer
A class should have one reason to change, meaning it serves one actor or concern. An `Invoice` class that calculates totals, renders PDF, and sends email changes for three different reasons. Splitting it isolates changes in finance rules, layout, and delivery.

## Question 006

### Question
What is the Open/Closed Principle?

### Answer
Modules should be open for extension but closed for modification. Adding a new discount type should mean adding a class implementing `IDiscount`, not editing a growing `switch` in existing code. Use it where variation is expected; premature abstraction adds cost.

## Question 007

### Question
What is the Liskov Substitution Principle, with an example violation?

### Answer
Subtypes must be usable wherever the base type is expected without breaking correctness. A `Square` inheriting from `Rectangle` breaks code that sets width and height independently and expects area to be their product. Violations often show up as type checks or `NotSupportedException` in overrides.

## Question 008

### Question
What is the Interface Segregation Principle?

### Answer
Clients should not depend on methods they do not use. A large `IRepository` with reporting and bulk-import methods forces simple consumers and test doubles to implement everything. Split it into focused interfaces such as `IOrderReader` and `IOrderWriter`.

## Question 009

### Question
What is the Dependency Inversion Principle?

### Answer
High-level policy should not depend on low-level details; both depend on abstractions owned by the high-level side. A `BillingService` defines `IPaymentGateway`, and the Stripe adapter implements it. This lets business logic be tested and reused without infrastructure.

## Question 010

### Question
How does dependency injection relate to the Service Locator pattern?

### Answer
Both decouple creation from use, but a service locator lets classes pull dependencies from a global registry, hiding them. Constructor injection makes dependencies explicit in the signature and is easier to test. Service Locator is generally considered an anti-pattern in application code.

## Question 011

### Question
What are transient, scoped, and singleton lifetimes in DI containers?

### Answer
Transient creates a new instance per resolution, scoped creates one per scope such as an HTTP request, and singleton creates one for the application lifetime. Injecting a scoped service into a singleton captures it beyond its scope, a captive dependency bug; ASP.NET Core can detect this with scope validation.

## Question 012

### Question
What is the Chain of Responsibility pattern?

### Answer
A request passes along a chain of handlers until one handles it, or each handler processes and forwards it. ASP.NET Core middleware and logging filters use this idea. It decouples senders from receivers and makes the pipeline configurable.

## Question 013

### Question
What is the Mediator pattern?

### Answer
Objects communicate through a mediator instead of referencing each other directly, reducing many-to-many dependencies. Dialog controls coordinated by a form, or request handlers dispatched through a library such as MediatR, are examples. The mediator can grow into a complex hub if not kept focused.

## Question 014

### Question
What is the Repository pattern?

### Answer
It provides a collection-like interface for accessing domain objects, hiding data access details. Domain code calls `orders.GetById(id)` without knowing about SQL. With ORMs that already implement unit of work and repositories, a thin generic repository often adds little value.

## Question 015

### Question
What is the Unit of Work pattern?

### Answer
It tracks changes made during a business operation and commits them together in one transaction. Entity Framework's `DbContext` is a unit of work: changes are saved together with `SaveChanges()`. It keeps related updates consistent.

## Question 016

### Question
What is the Null Object pattern?

### Answer
Instead of returning `null`, return an object with neutral do-nothing behavior, such as `NullLogger`. Callers avoid repetitive null checks. It suits optional collaborators; it is inappropriate when absence is an error that should be noticed.

## Question 017

### Question
What is the Flyweight pattern?

### Answer
Share common intrinsic state among many fine-grained objects to save memory, passing extrinsic state as parameters. A text editor shares glyph objects per character and font, storing positions separately. String interning is a related idea.

## Question 018

### Question
What is the Bridge pattern?

### Answer
It separates an abstraction from its implementation so both can vary independently. A `Shape` hierarchy can use an `IRenderer` with OpenGL and Direct3D implementations, avoiding classes like `OpenGLCircle` and `D3DCircle`. It replaces a combinatorial inheritance tree with composition.

## Question 019

### Question
What is the Memento pattern?

### Answer
It captures an object's internal state so it can be restored later without exposing implementation details. Editors save mementos for undo. Storing full snapshots can be memory-heavy, so large documents often store diffs or commands instead.

## Question 020

### Question
What is the Visitor pattern, and what trade-off does it make?

### Answer
It adds operations to an object structure without changing its classes, using double dispatch through `Accept(visitor)`. Compilers use visitors over syntax trees. Adding operations is easy, but adding a new element type requires updating every visitor.

## Question 021

### Question
How do events in C# implement the Observer pattern, and what are the pitfalls?

### Answer
A publisher exposes `event EventHandler<T>`, and subscribers attach handlers with `+=`. The publisher holds strong references to subscribers, so forgetting `-=` keeps them alive. Exceptions in one handler stop later handlers in a synchronous invocation, and handlers run on the raising thread.

## Question 022

### Question
When should you replace inheritance with the Strategy pattern?

### Answer
When subclasses exist only to vary one behavior, or when combinations of behaviors would require many subclasses. Moving the variation into a strategy lets you combine behaviors at runtime and test them separately. Keep inheritance when the subclass is genuinely a specialized type.

## Question 023

### Question
What is the Options pattern in .NET?

### Answer
Configuration sections are bound to strongly typed classes and injected as `IOptions<T>`, `IOptionsSnapshot<T>`, or `IOptionsMonitor<T>`. It avoids reading configuration strings throughout the code. Validation with data annotations or `ValidateOnStart` catches invalid configuration at startup.

## Question 024

### Question
What is the difference between a pattern and an idiom?

### Answer
A pattern is a language-independent design solution; an idiom is a language-specific way to express something. RAII in C++ and `using` statements in C# are idioms for resource management. Some patterns become idioms when a language builds them in, like iterators or events.

## Question 025

### Question
How would you refactor a large `switch` on a type code?

### Answer
If each branch represents behavior of a type, replace it with polymorphism: an interface with one implementation per case, chosen by a factory or dictionary. If branches select algorithms, use Strategy. If the `switch` appears in one place and rarely changes, keeping it may be simpler.
