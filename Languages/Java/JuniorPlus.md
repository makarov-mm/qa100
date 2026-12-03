# Java JuniorPlus Interview Questions

Use streams, lambdas, and modern language features idiomatically, and handle common concurrency and design issues.

## Question 001

### Question
What is a functional interface?

### Answer
An interface with exactly one abstract method, such as `Runnable`, `Comparator<T>`, `Function<T,R>`, `Predicate<T>`, or `Supplier<T>`. Lambdas and method references can implement it. `@FunctionalInterface` makes the compiler enforce the single-method rule.

## Question 002

### Question
What are method references?

### Answer
Shorthand for lambdas that call an existing method: `String::length`, `System.out::println`, `ArrayList::new`. They improve readability when the lambda only forwards its arguments.

## Question 003

### Question
How do Java streams work?

### Answer
A stream pipeline has a source, zero or more intermediate operations like `filter` and `map`, and a terminal operation like `collect` or `sum`. Intermediate operations are lazy and run only when the terminal operation executes. A stream can be consumed only once.

## Question 004

### Question
What is the difference between `map` and `flatMap` in streams?

### Answer
`map` transforms each element into exactly one element. `flatMap` transforms each element into a stream and flattens the results, for example turning a list of orders into a stream of all their order lines.

## Question 005

### Question
How do you group elements with streams?

### Answer
Use `Collectors.groupingBy`, for example `orders.stream().collect(groupingBy(Order::customerId, counting()))` returns a `Map<Long, Long>` of order counts per customer. Downstream collectors such as `summingInt` and `mapping` compute per-group values.

## Question 006

### Question
When should you not use parallel streams?

### Answer
For small data, I/O-bound work, operations with shared mutable state, or order-sensitive pipelines. Parallel streams use the common `ForkJoinPool`, so blocking tasks starve other parallel work. Measure before using them.

## Question 007

### Question
What is `Optional`, and how should it be used?

### Answer
A container that may or may not hold a value, intended for method return types where absence is normal. Use `map`, `orElse`, `orElseGet`, and `orElseThrow` rather than `get()` without checks. Do not use it for fields, parameters, or collections.

## Question 008

### Question
What is the difference between `Comparable` and `Comparator`?

### Answer
`Comparable` defines a class's natural order through `compareTo`. `Comparator` defines external orderings, built conveniently with `Comparator.comparing(Person::lastName).thenComparing(Person::firstName)`. Use comparators for multiple sort orders.

## Question 009

### Question
What is the `ConcurrentModificationException`?

### Answer
Thrown by fail-fast iterators when a collection is structurally modified during iteration other than through the iterator. Removing items inside a for-each loop triggers it. Use `Iterator.remove()`, `removeIf`, or collect changes and apply them afterwards.

## Question 010

### Question
How do you make a class immutable?

### Answer
Make the class final, fields private and final, set all fields in the constructor, provide no setters, and make defensive copies of mutable inputs and outputs such as lists. Records and `List.copyOf` simplify this.

## Question 011

### Question
What does `synchronized` do?

### Answer
It makes a block or method acquire an object's intrinsic lock, so only one thread executes it at a time for that lock. It also guarantees memory visibility: changes made before releasing the lock are visible to the next thread acquiring it.

## Question 012

### Question
What does `volatile` guarantee in Java?

### Answer
Reads and writes of a volatile variable go to main memory and establish happens-before relationships, so other threads see the latest value. It does not make compound operations like `count++` atomic. Use `AtomicInteger` or locks for those.

## Question 013

### Question
What is the `ExecutorService`?

### Answer
An abstraction for running tasks on thread pools instead of creating threads manually. Submit `Runnable` or `Callable` tasks and get `Future` results. Always shut it down, or use try-with-resources since Java 19 where `ExecutorService` implements `AutoCloseable`.

## Question 014

### Question
What is `CompletableFuture`?

### Answer
A future that can be completed manually and composed asynchronously with methods like `thenApply`, `thenCompose`, `thenCombine`, and `exceptionally`. By default, async stages run on the common pool, so pass a dedicated executor for blocking work.

## Question 015

### Question
What are switch expressions and pattern matching for `switch`?

### Answer
Switch expressions return values with arrow syntax and no fall-through: `int days = switch (month) { case FEB -> 28; default -> 30; };`. Pattern matching (Java 21) switches on types with deconstruction, such as `case Circle c -> ...`, and works with sealed types for exhaustiveness.

## Question 016

### Question
What are sealed classes?

### Answer
Classes or interfaces that restrict which classes may extend them using `permits`. The compiler knows all subtypes, so `switch` expressions over them can be checked for exhaustiveness without a default branch. They model closed hierarchies like expression trees or result types.

## Question 017

### Question
What are text blocks?

### Answer
Multi-line string literals delimited by `"""`, introduced in Java 15. They preserve formatting, strip common indentation, and avoid escaping quotes, which is convenient for JSON, SQL, and HTML snippets.

## Question 018

### Question
What is the difference between `String`, `StringBuilder`, and `StringBuffer`?

### Answer
`String` is immutable. `StringBuilder` is a mutable, non-synchronized buffer for building strings efficiently. `StringBuffer` is the older synchronized version and is rarely needed because builders are usually confined to one thread.

## Question 019

### Question
What are inner, static nested, and anonymous classes?

### Answer
A static nested class is like a top-level class scoped inside another. An inner (non-static) class holds an implicit reference to an outer instance, which can cause memory leaks. Anonymous classes define one-off implementations inline; lambdas replace most of them.

## Question 020

### Question
What is type erasure, and what limitations does it cause?

### Answer
Generic type arguments are removed at compile time and replaced with bounds or `Object`. You cannot create `new T()`, use `instanceof List<String>`, or overload methods differing only by generic parameters. Pass `Class<T>` tokens when runtime type information is needed.

## Question 021

### Question
What do `? extends T` and `? super T` mean?

### Answer
Bounded wildcards. `List<? extends Number>` lets you read `Number`s but not add elements; `List<? super Integer>` lets you add `Integer`s. The PECS rule: producer `extends`, consumer `super`, as in `Collections.copy(List<? super T> dest, List<? extends T> src)`.

## Question 022

### Question
How should you log in Java applications?

### Answer
Use a logging facade like SLF4J with a backend such as Logback or Log4j 2, use parameterized messages (`log.info("User {} logged in", id)`) to avoid unnecessary string building, include context through MDC, and never log secrets.

## Question 023

### Question
What is dependency injection in Spring at a basic level?

### Answer
Spring creates and wires beans, injecting dependencies through constructors, which makes classes easier to test. Components are discovered with annotations like `@Service` and `@Repository`, and configuration lives in `@Configuration` classes. Prefer constructor injection over field injection.

## Question 024

### Question
How do you write unit tests in Java?

### Answer
Use JUnit 5 with `@Test`, assertions from JUnit or AssertJ, and Mockito for test doubles. Parameterized tests use `@ParameterizedTest`. For Spring Boot, slice tests like `@WebMvcTest` and Testcontainers for real databases are common.

## Question 025

### Question
What is the Java module system?

### Answer
Introduced in Java 9, modules declare dependencies and exported packages in `module-info.java`, giving strong encapsulation and reliable configuration. The JDK itself is modularized. Many applications still run on the classpath, but libraries benefit from explicit exports.
