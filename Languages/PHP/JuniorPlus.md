# PHP — JuniorPlus

## Question 001

### Question
How should a handler pass user-supplied values to a SQL statement?

### Answer
Use a prepared statement and bind data values through the database driver. Treat any selectable column or sort direction as a separate allowlisted choice.

## Question 002

### Question
How do you validate request input properly?

### Answer
Validate type, presence, length, format, and allowed values for each field using framework validators or libraries, reject unexpected fields, and convert to typed objects or DTOs before passing data into business logic.

## Question 003

### Question
How do you protect forms against CSRF?

### Answer
Include a random token in forms tied to the session and verify it on submission; frameworks do this automatically. Set `SameSite` cookies as an additional layer.

## Question 004

### Question
How do you handle file uploads securely?

### Answer
Check `$_FILES` errors and size limits, validate the real content type, generate server-side names, store files outside the web root or in object storage, and never execute uploaded files.

## Question 005

### Question
What is dependency injection in PHP frameworks?

### Answer
A container creates services and injects dependencies through constructors, configured by autowiring in Symfony or Laravel. It makes classes testable and replaces global state and static helpers.

## Question 006

### Question
What are interfaces and abstract classes used for?

### Answer
Interfaces define contracts such as `PaymentGateway`, allowing different implementations; abstract classes share partial implementation. Depend on interfaces in services to swap implementations in tests.

## Question 007

### Question
What are traits?

### Answer
Reusable sets of methods included into classes with `use`, a form of horizontal code reuse. They are convenient but can hide dependencies; prefer composition for complex behavior.

## Question 008

### Question
What are readonly classes and properties?

### Answer
Readonly properties can be initialized once and never modified; PHP 8.2 readonly classes make all properties readonly. They suit value objects and DTOs.

## Question 009

### Question
How do you work with dates correctly?

### Answer
Use `DateTimeImmutable` with explicit time zones, store times in UTC, format with `format()`, and use libraries like Carbon for convenience. Mutable `DateTime` causes surprising side effects when shared.

## Question 010

### Question
How do ORMs like Eloquent and Doctrine differ?

### Answer
Eloquent uses the Active Record pattern where models know how to save themselves. Doctrine uses Data Mapper with an entity manager and unit of work, separating domain objects from persistence.

## Question 011

### Question
How do you avoid N+1 queries in Laravel?

### Answer
Use eager loading with `with('relation')`, enable `Model::preventLazyLoading()` in development to detect lazy loads, and inspect queries with debugging tools.

## Question 012

### Question
How do you handle configuration and secrets?

### Answer
Use environment variables loaded from `.env` files in development, keep `.env` out of version control, cache configuration in production, and use a secrets manager for sensitive values.

## Question 013

### Question
What is OPcache?

### Answer
A bytecode cache that stores compiled PHP scripts in shared memory, avoiding recompilation on every request. It should be enabled in production. Preloading can load framework classes at startup.

## Question 014

### Question
How do you queue background work in PHP?

### Answer
Use framework queues like Laravel Queues or Symfony Messenger with Redis, a database, or message brokers, run workers with a supervisor process, and make jobs idempotent with retry limits.

## Question 015

### Question
What are closures and arrow functions in PHP?

### Answer
Anonymous functions capture variables with `use ($var)`; arrow functions `fn($x) => $x * $factor` capture outer variables automatically by value. They are used with array functions and callbacks.

## Question 016

### Question
How do you write a REST API endpoint?

### Answer
Define a route, validate input, call a service, and return a JSON response with correct status codes using framework responses. Use resources or serializers to control output fields and consistent error formats.

## Question 017

### Question
How do you structure business logic outside controllers?

### Answer
Keep controllers thin, move logic into service classes, actions, or domain objects, and use form requests or DTOs for validated input. This makes logic reusable from commands and jobs.

## Question 018

### Question
What is static analysis in PHP?

### Answer
Tools such as PHPStan and Psalm analyze code for type errors, undefined methods, and dead code without running it. Increasing analysis levels gradually catches many bugs in dynamic code.

## Question 019

### Question
How do you format code consistently?

### Answer
Use PHP-CS-Fixer or PHP_CodeSniffer with a shared ruleset like PER Coding Style, run it in CI, and integrate it with editors. Laravel Pint wraps PHP-CS-Fixer with Laravel defaults.

## Question 020

### Question
How do you handle money values?

### Answer
Avoid floats; store amounts as integers in minor units or use decimal libraries such as brick/money or moneyphp, which handle currencies and rounding explicitly.

## Question 021

### Question
What are generators in PHP?

### Answer
Functions using `yield` that produce values lazily, useful for processing large files or database cursors without loading everything into memory.

## Question 022

### Question
How do you log in PHP applications?

### Answer
Use a PSR-3 logger like Monolog, configure handlers per environment, include context arrays, and avoid logging sensitive data. Send logs to centralized systems in production.

## Question 023

### Question
What is the difference between `self` and `static`?

### Answer
`self` refers to the class where the code is written, while `static` uses late static binding and refers to the class called at runtime. Factory methods returning `static` work correctly in subclasses.

## Question 024

### Question
How do you write database migrations?

### Answer
Use framework migrations to version schema changes in code, run them in deployment pipelines, write reversible changes, and avoid long-locking operations on large tables in production.

## Question 025

### Question
How do you test code that uses the database?

### Answer
Use a test database with migrations, wrap tests in transactions or refresh the database between tests, use factories for test data, and keep pure logic tested without the database.
