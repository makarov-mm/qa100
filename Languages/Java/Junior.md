# Java Junior Interview Questions

Explain how Java code is compiled and run, and use classes, collections, and exceptions correctly.

## Question 001

### Question
How is Java code compiled and executed?

### Answer
`javac` compiles source files into platform-independent bytecode in `.class` files. The Java Virtual Machine loads the bytecode, interprets it, and the JIT compiler turns hot methods into native code at runtime. This is why the same JAR runs on any OS with a compatible JVM.

## Question 002

### Question
What is the difference between the JDK, JRE, and JVM?

### Answer
The JVM executes bytecode. The JRE was the JVM plus standard libraries needed to run programs. The JDK adds development tools such as `javac`, `jar`, and `jdb`. Since Java 11, vendors ship the JDK, and `jlink` can build a custom minimal runtime.

## Question 003

### Question
What are primitive types in Java?

### Answer
`byte`, `short`, `int`, `long`, `float`, `double`, `char`, and `boolean`. They hold values directly and have fixed sizes on every platform, for example `int` is always 32 bits. Every other type is a reference type.

## Question 004

### Question
What is autoboxing, and what can go wrong?

### Answer
Automatic conversion between primitives and wrapper classes like `int` and `Integer`. Unboxing a `null` `Integer` throws `NullPointerException`. Comparing two `Integer` objects with `==` compares references and only appears to work for cached values from -128 to 127.

## Question 005

### Question
What is the difference between `==` and `equals()`?

### Answer
For references, `==` checks whether two variables point to the same object. `equals()` checks logical equality as defined by the class. Compare strings with `"text".equals(value)` or `Objects.equals(a, b)`.

## Question 006

### Question
Why must `hashCode()` be overridden when `equals()` is?

### Answer
Hash-based collections like `HashMap` first find the bucket using `hashCode()`, then compare with `equals()`. Equal objects must have equal hash codes, otherwise lookups fail. Records generate both methods consistently.

## Question 007

### Question
Why are `String` objects immutable?

### Answer
Strings cannot change after creation, which makes them safe to share, cache in the string pool, use as map keys, and pass between threads. Operations like `concat` or `replace` return new strings. Use `StringBuilder` to build strings in loops.

## Question 008

### Question
What are the four principles of object-oriented programming?

### Answer
Encapsulation hides state behind methods, inheritance lets a class reuse and extend another, polymorphism lets code work with a supertype while calling subtype behavior, and abstraction exposes essential behavior through interfaces or abstract classes.

## Question 009

### Question
What is the difference between an interface and an abstract class?

### Answer
An interface defines a contract and can have default, static, and private methods but no instance state. An abstract class can have fields, constructors, and partial implementation. A class can implement many interfaces but extend only one class.

## Question 010

### Question
What do the access modifiers mean?

### Answer
`public` is visible everywhere, `protected` to subclasses and the same package, no modifier (package-private) to the same package, and `private` only within the class. Default to the most restrictive level that works.

## Question 011

### Question
What does `static` mean in Java?

### Answer
A static field or method belongs to the class rather than an instance. All instances share one static field. Static methods cannot access instance members directly. Overusing mutable static state makes code hard to test and thread-unsafe.

## Question 012

### Question
What does `final` mean on a variable, method, and class?

### Answer
A `final` variable can be assigned only once, a `final` method cannot be overridden, and a `final` class cannot be extended. A `final` reference to a mutable object still allows changing the object's contents.

## Question 013

### Question
What are checked and unchecked exceptions?

### Answer
Checked exceptions extend `Exception` but not `RuntimeException`, and the compiler forces callers to catch or declare them, like `IOException`. Unchecked exceptions extend `RuntimeException`, like `IllegalArgumentException`, and usually indicate programming errors. `Error` represents serious JVM problems.

## Question 014

### Question
What is try-with-resources?

### Answer
A `try` statement that declares resources implementing `AutoCloseable`, such as streams or connections, and closes them automatically in reverse order even if exceptions occur. It replaces error-prone `finally` blocks.

## Question 015

### Question
What are the main collection interfaces?

### Answer
`List` is an ordered sequence allowing duplicates, `Set` contains unique elements, `Queue` and `Deque` support FIFO and LIFO operations, and `Map` associates keys with values. `Map` is part of the collections framework but does not extend `Collection`.

## Question 016

### Question
When would you use `ArrayList` versus `LinkedList`?

### Answer
`ArrayList` offers fast indexed access and appends with good cache locality and is almost always the better choice. `LinkedList` has `O(1)` insertion at known nodes but slow indexed access and high memory overhead. For queues, `ArrayDeque` is usually faster than `LinkedList`.

## Question 017

### Question
How does `HashMap` work at a high level?

### Answer
It computes the key's hash to pick a bucket in an array. Colliding entries are stored in a linked list per bucket, converted to a balanced tree when a bucket grows large. When the size exceeds capacity times load factor (default 0.75), the table doubles and entries are redistributed.

## Question 018

### Question
What are generics, and why are they useful?

### Answer
Generics parameterize classes and methods with types, such as `List<String>`, giving compile-time type checking and removing casts. Java implements them with type erasure, so `List<String>` and `List<Integer>` are the same class at runtime.

## Question 019

### Question
What is the difference between method overloading and overriding?

### Answer
Overloading defines methods with the same name but different parameters in the same class, chosen at compile time. Overriding redefines an inherited method with the same signature in a subclass, chosen at runtime based on the object's type. Use `@Override` to catch mistakes.

## Question 020

### Question
What is a constructor, and what happens if you do not write one?

### Answer
A special method that initializes new objects; it has the class name and no return type. If no constructor is declared, the compiler adds a public no-argument constructor. Declaring any constructor removes that default.

## Question 021

### Question
How is memory managed in Java?

### Answer
Objects are allocated on the heap and reclaimed automatically by the garbage collector when unreachable. You cannot free memory explicitly. Memory leaks still occur when references are kept unintentionally, for example in static collections or listeners.

## Question 022

### Question
What is a `NullPointerException`, and how do you avoid it?

### Answer
It occurs when calling a method or accessing a field on a `null` reference. Validate inputs with `Objects.requireNonNull`, return empty collections instead of `null`, use `Optional` for optional return values, and use annotations with static analysis. Modern JVMs give helpful messages naming the null variable.

## Question 023

### Question
What is a Java record?

### Answer
A concise class for immutable data, declared like `record Point(int x, int y) {}`. The compiler generates the constructor, accessors, `equals`, `hashCode`, and `toString`. Records are final and their fields cannot be reassigned.

## Question 024

### Question
What does `var` do in Java?

### Answer
Since Java 10, `var` lets the compiler infer the type of a local variable from its initializer, as in `var list = new ArrayList<String>();`. The variable is still statically typed. Use it when the type is obvious from the right side.

## Question 025

### Question
What are Maven and Gradle?

### Answer
Build tools that compile code, manage dependencies from repositories like Maven Central, run tests, and package artifacts. Maven uses declarative XML (`pom.xml`) and a fixed lifecycle; Gradle uses Groovy or Kotlin scripts and is more flexible and often faster with incremental builds.
