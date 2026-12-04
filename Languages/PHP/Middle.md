# PHP — Middle

## Question 001

### Question
Why escape a stored value when rendering it into HTML?

### Answer
Storage does not establish that text is safe markup. Encode it for its output context so a person's name containing an ampersand or angle bracket displays as text.

## Question 002

### Question
How do you profile a slow PHP application?

### Answer
Use profilers like Xdebug profiler, Blackfire, or Tideways to find slow functions and database queries, measure in production-like environments, and check OPcache configuration, autoloader optimization, and N+1 queries.

## Question 003

### Question
How do you optimize Composer autoloading for production?

### Answer
Run `composer install --no-dev --optimize-autoloader` or use the authoritative classmap so classes are found without filesystem lookups. Combine with OPcache and preloading.

## Question 004

### Question
What is the PHP JIT, and when does it help?

### Answer
PHP 8 added a JIT compiler on top of OPcache that compiles hot code to machine code. It helps CPU-intensive workloads such as numeric computation, but typical I/O-bound web requests see little benefit.

## Question 005

### Question
What are long-running PHP runtimes such as FrankenPHP, RoadRunner, or Swoole?

### Answer
They keep the application booted in memory between requests, avoiding framework bootstrap costs and enabling higher throughput. Code must avoid leaking state between requests and manage memory carefully.

## Question 006

### Question
What changes when PHP code runs in a persistent worker?

### Answer
Static properties, singletons, and caches persist across requests, so user-specific data can leak between users. Reset services between requests, avoid global state, and watch memory growth.

## Question 007

### Question
How do you design a secure authentication system in PHP?

### Answer
Use framework authentication components, hash passwords with `password_hash`, rate limit login attempts, regenerate sessions, support MFA, and use established OAuth or OIDC libraries for external identity providers.

## Question 008

### Question
How do you prevent SQL injection with dynamic sorting or filtering?

### Answer
Bind values with prepared statements, and map user-selected column names and sort directions through an allowlist, because identifiers cannot be bound as parameters.

## Question 009

### Question
How do you manage database transactions in PHP frameworks?

### Answer
Wrap related changes in `DB::transaction` or Doctrine's transactional methods, keep transactions short, handle deadlocks with retries, and dispatch events or jobs after commit to avoid acting on rolled-back changes.

## Question 010

### Question
How do you implement caching?

### Answer
Use PSR-6 or PSR-16 caches backed by Redis or Memcached, cache expensive queries and computed data with TTLs and tags, invalidate on changes, and protect against stampedes with locks.

## Question 011

### Question
How do you design an event-driven architecture in a PHP application?

### Answer
Dispatch domain events through framework event dispatchers, handle side effects in listeners, move slow listeners to queues, and use the outbox pattern when events must be published reliably to other services.

## Question 012

### Question
How do you handle large data exports or imports?

### Answer
Stream data with generators and database cursors, process in chunks, write output incrementally, run long jobs in queue workers instead of web requests, and report progress.

## Question 013

### Question
How do you version and document APIs?

### Answer
Use OpenAPI specifications, generated or maintained alongside code with tools like API Platform or Scribe, version endpoints or media types, and provide deprecation notices.

## Question 014

### Question
How do you test HTTP endpoints?

### Answer
Use framework feature tests that send requests through the application kernel, assert status codes, JSON structure, and database state, and fake external services and queues.

## Question 015

### Question
How do you handle internationalization?

### Answer
Store translations in framework language files, use ICU message formatting through the intl extension for plurals and genders, format dates and numbers by locale, and keep text out of code.

## Question 016

### Question
What are PHP attributes?

### Answer
Structured metadata declared with `#[Attribute]` syntax, read through reflection. Frameworks use them for routing, validation, ORM mapping, and dependency injection configuration.

## Question 017

### Question
How do you build a code generator that produces PHP applications?

### Answer
Generate from a structured model through templates, produce PSR-compliant code formatted by a code style tool, separate generated files from user-customizable files, and test generated output with linters, static analysis, and real requests.

## Question 018

### Question
How do you preserve user customizations when regenerating code?

### Answer
Keep generated code in separate base classes or directories, use extension points such as subclasses or partial includes for customizations, mark generated files clearly, and never overwrite user-owned files.

## Question 019

### Question
How do you deploy PHP applications reliably?

### Answer
Build artifacts in CI with dependencies installed, run tests and static analysis, deploy atomically by switching symlinks or container images, run migrations, warm caches, and reload PHP-FPM gracefully.

## Question 020

### Question
How do you secure PHP configuration in production?

### Answer
Disable `display_errors`, enable logging, restrict `open_basedir` where appropriate, disable dangerous functions you do not need, keep PHP updated, and limit file permissions so the web server cannot modify code.

## Question 021

### Question
How do you deal with legacy PHP code without tests?

### Answer
Add characterization tests at the HTTP level, introduce static analysis at a low level, refactor into classes with dependency injection gradually, and upgrade PHP versions step by step using Rector for automated refactoring.

## Question 022

### Question
What is Rector?

### Answer
A tool that applies automated refactorings and upgrades, such as migrating syntax to newer PHP versions or framework versions, using configurable rule sets. It speeds up large migrations.

## Question 023

### Question
How do you handle concurrency issues such as double submissions?

### Answer
Use database unique constraints, idempotency keys, row locks with `SELECT ... FOR UPDATE`, or atomic cache locks. Do not rely on checking and then inserting without a constraint.

## Question 024

### Question
How do you approach multi-tenancy in Laravel or Symfony?

### Answer
Identify the tenant early in the request, scope queries with global scopes or filters, separate caches and queues by tenant, and test isolation. Packages support schema or database per tenant.

## Question 025

### Question
How do you monitor PHP applications?

### Answer
Collect errors with Sentry or similar, APM traces for slow requests and queries, PHP-FPM pool metrics, queue metrics, and logs. Alert on error rates and latency rather than individual errors.
