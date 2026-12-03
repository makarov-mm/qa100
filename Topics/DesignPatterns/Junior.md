# Design Patterns Junior Interview Questions

Recognize common patterns, explain the problem each solves, and sketch it in code.

## Question 001

### Question
What is a design pattern?

### Answer
A reusable, named solution to a recurring design problem in a given context. It is a template for structuring classes and objects, not finished code. Shared names such as "Factory" or "Observer" let developers communicate designs quickly.

## Question 002

### Question
What are the three groups of classic Gang of Four patterns?

### Answer
Creational patterns deal with object creation (Singleton, Factory Method, Abstract Factory, Builder, Prototype). Structural patterns compose objects into larger structures (Adapter, Decorator, Facade, Composite, Proxy, Bridge, Flyweight). Behavioral patterns organize communication and responsibility (Observer, Strategy, Command, State, Iterator, and others).

## Question 003

### Question
What is the Singleton pattern?

### Answer
It ensures a class has only one instance and provides a global access point. Typical uses are configuration or a logger. It introduces hidden global state and makes testing harder, so modern code usually registers a single instance in a dependency injection container instead.

## Question 004

### Question
How do you implement a thread-safe Singleton in C#?

### Answer
The simplest way is a static readonly field or `Lazy<T>`:

```csharp
public sealed class Settings
{
    private static readonly Lazy<Settings> instance = new(() => new Settings());
    public static Settings Instance => instance.Value;
    private Settings() { }
}
```

`Lazy<T>` is thread-safe by default and creates the instance on first access.

## Question 005

### Question
What is the Factory Method pattern?

### Answer
A method creates objects, and subclasses or configuration decide which concrete type is created. Callers depend on an abstraction like `IDocument` instead of `new PdfDocument()`. It helps when the exact type depends on runtime conditions or should be replaceable.

## Question 006

### Question
How does a simple factory differ from the Factory Method pattern?

### Answer
A simple factory is one method, often with a `switch`, that returns different types. Factory Method defines creation as an overridable method in a class hierarchy so subclasses choose the product. Simple factories are common and fine; the full pattern adds flexibility at the cost of more classes.

## Question 007

### Question
What is the Builder pattern?

### Answer
It constructs a complex object step by step, separating construction from representation. It avoids constructors with many optional parameters. `StringBuilder`, `HttpRequestMessage` builders, and fluent configuration APIs such as `WebApplication.CreateBuilder()` follow this idea.

## Question 008

### Question
What is the Adapter pattern?

### Answer
It converts the interface of one class into the interface clients expect. If your code expects `ILogger` and a library offers `ThirdPartyLog.Write`, an adapter implements `ILogger` and forwards calls. It lets incompatible components work together without changing either.

## Question 009

### Question
What is the Decorator pattern?

### Answer
A decorator wraps an object implementing the same interface and adds behavior before or after delegating. A `CachingRepository` can wrap `IRepository` to add caching. Decorators stack and avoid subclass explosion; .NET streams such as `GZipStream` over `FileStream` are an example.

## Question 010

### Question
What is the Facade pattern?

### Answer
It provides one simple interface to a complex subsystem. An `OrderService.PlaceOrder()` method might coordinate inventory, payment, and shipping classes. Clients depend on the facade instead of many classes, but the facade should not become a god object.

## Question 011

### Question
What is the Observer pattern?

### Answer
Subjects maintain a list of observers and notify them when state changes. Event handlers in C#, `INotifyPropertyChanged`, and DOM events are examples. Observers must unsubscribe when no longer needed, otherwise the subject keeps them alive and causes memory leaks.

## Question 012

### Question
What is the Strategy pattern?

### Answer
It defines a family of interchangeable algorithms behind one interface and lets the client choose one at runtime. A checkout can accept `IShippingCostStrategy` with standard and express implementations. It replaces large `if` or `switch` blocks and makes each algorithm testable.

## Question 013

### Question
What is the Command pattern?

### Answer
It encapsulates a request as an object with an `Execute` method, and often `Undo`. Commands can be queued, logged, retried, or undone. WPF `ICommand`, undo stacks in editors, and job queues use it.

## Question 014

### Question
What is the Iterator pattern?

### Answer
It provides a way to traverse a collection without exposing its internal structure. In C#, `IEnumerable<T>` and `IEnumerator<T>` implement it, and `yield return` generates iterators. In C++, iterators connect containers and algorithms.

## Question 015

### Question
What is the Template Method pattern?

### Answer
A base class defines the skeleton of an algorithm and lets subclasses override certain steps. A report generator might define `Generate()` calling abstract `LoadData()` and `Format()`. It relies on inheritance, so composition with Strategy is often more flexible.

## Question 016

### Question
What is the Composite pattern?

### Answer
It treats individual objects and groups uniformly through a common interface. A file system has `File` and `Folder`, both implementing `GetSize()`, where a folder sums its children. UI element trees and organization charts use it.

## Question 017

### Question
What is the Proxy pattern?

### Answer
A proxy has the same interface as the real object and controls access to it. Uses include lazy loading, access control, caching, and remote calls. ORM lazy-loading proxies and generated client classes for remote services are examples.

## Question 018

### Question
What does "favor composition over inheritance" mean?

### Answer
Build behavior by combining objects that hold references to other objects rather than through deep class hierarchies. Composition can change behavior at runtime and avoids fragile base class problems. Inheritance still fits genuine "is-a" relationships with stable base classes.

## Question 019

### Question
What does "program to an interface, not an implementation" mean?

### Answer
Depend on abstractions such as `IEmailSender` instead of concrete classes like `SmtpEmailSender`. This lets you swap implementations, use test doubles, and reduce coupling. Abstractions should be designed for real variation, not for every class.

## Question 020

### Question
What is dependency injection?

### Answer
Objects receive their dependencies from outside, usually through constructor parameters, instead of creating them. A container such as the one in ASP.NET Core wires dependencies and manages lifetimes. It improves testability and makes dependencies explicit.

## Question 021

### Question
What are the SOLID principles?

### Answer
Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, and Dependency Inversion. They guide object-oriented design toward classes that are focused, extensible, substitutable, use small interfaces, and depend on abstractions. Apply them with judgment rather than mechanically.

## Question 022

### Question
What is an anti-pattern?

### Answer
A common response to a problem that looks reasonable but has bad consequences. Examples include the God Object, spaghetti code, copy-paste programming, and magic numbers. Recognizing anti-patterns helps you spot design debt in code reviews.

## Question 023

### Question
What is the Prototype pattern?

### Answer
New objects are created by copying an existing instance instead of constructing from scratch. It helps when construction is expensive or the exact type is known only at runtime. You must decide between shallow and deep copies, because shared references can cause surprising changes.

## Question 024

### Question
What is the State pattern?

### Answer
An object delegates behavior to a state object and changes behavior when its state changes. An order might have `Pending`, `Paid`, and `Shipped` state classes, each handling `Cancel()` differently. It replaces large state `switch` statements spread across methods.

## Question 025

### Question
Can using too many patterns be a problem?

### Answer
Yes. Patterns add indirection and classes; applied without a real need, they make code harder to read. Start with the simplest design and introduce a pattern when the problem it solves actually appears, for example a second implementation or a recurring change.
