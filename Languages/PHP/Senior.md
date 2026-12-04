# PHP — Senior

## Question 001

### Question
How would you test a generator that emits PHP applications?

### Answer
Generate a small representative application, lint it, and exercise a real request and database round trip. Test regeneration with customized files to expose accidental overwrites.

## Question 002

### Question
When is PHP a good choice for a new product today?

### Answer
For web applications, content platforms, e-commerce, and APIs where fast development, mature frameworks like Laravel and Symfony, and easy hosting matter. It is less suited to CPU-heavy computation or long-lived stateful connections without specialized runtimes.

## Question 003

### Question
How do you plan an upgrade from an old PHP version to PHP 8.x?

### Answer
Inventory extensions and dependencies, run static analysis and compatibility checks with PHPCompatibility and Rector, upgrade one minor version at a time, fix deprecations, test thoroughly, and roll out with monitoring.

## Question 004

### Question
How do you architect a large PHP application?

### Answer
Use modular boundaries by domain, hexagonal or layered architecture separating domain from framework code, enforce dependencies with tools like Deptrac, and use asynchronous messaging for slow or cross-module workflows.

## Question 005

### Question
How do you approach splitting a PHP monolith?

### Answer
First modularize internally with clear boundaries and separate data ownership, then extract modules with independent scaling or release needs into services. Use the strangler pattern with routing at the web server or gateway.

## Question 006

### Question
How do you design a code generator product for long-term maintainability?

### Answer
Version the input model and templates, generate deterministic and formatted code, test generated applications end to end, provide upgrade paths for regenerated projects, and keep extension points stable so customizations survive generator updates.

## Question 007

### Question
How do you ensure security across many generated or customer applications?

### Answer
Generate secure defaults such as prepared statements, escaping, CSRF protection, and secure session settings, keep generated dependencies updated, provide security patches through regeneration or update tooling, and scan outputs with static analysis.

## Question 008

### Question
How do you scale PHP applications horizontally?

### Answer
Keep application servers stateless, store sessions in Redis or databases, use shared or object storage for files, cache with Redis, offload work to queues, and scale databases with replicas and caching.

## Question 009

### Question
How do you make PHP applications observable at scale?

### Answer
Use APM with distributed tracing via OpenTelemetry, structured logs with request IDs, metrics for PHP-FPM, queues, and caches, and dashboards tied to SLOs. Profile production periodically with low-overhead tools.

## Question 010

### Question
How do you manage quality in a large PHP team?

### Answer
Enforce coding standards, static analysis at high levels, automated tests, architecture rules, and code reviews. Use Rector to automate upgrades and keep a consistent framework and library baseline across projects.

## Question 011

### Question
How do you handle backward compatibility for public PHP packages?

### Answer
Follow semantic versioning, avoid breaking public APIs in minor versions, deprecate with `@deprecated` and runtime notices, support documented PHP versions, and test against multiple PHP versions in CI.

## Question 012

### Question
How do you secure supply chain dependencies in PHP?

### Answer
Commit `composer.lock`, run `composer audit` in CI, prefer well-maintained packages, restrict plugin execution with `allow-plugins`, and mirror packages through private repositories when needed.

## Question 013

### Question
How do you choose between Laravel and Symfony for a project?

### Answer
Laravel favors rapid development with conventions and a rich ecosystem. Symfony favors explicit configuration, reusable components, and long-term support releases, suiting complex enterprise systems. Team experience often decides.

## Question 014

### Question
How do you approach performance for high-traffic PHP sites?

### Answer
Cache full pages or fragments at the CDN and application level, optimize database access, use persistent runtimes when bootstrap dominates, enable OPcache and JIT where helpful, and profile real traffic.

## Question 015

### Question
How do you handle data privacy requirements in PHP applications?

### Answer
Map personal data flows, minimize storage, encrypt sensitive fields, implement export and deletion features, control access with audit logs, and ensure backups and logs follow retention rules.

## Question 016

### Question
How do you test a framework or generator across many configurations?

### Answer
Use matrix builds over PHP versions, databases, and options, generate sample applications per configuration, run their test suites, and include upgrade tests from previous generator versions.

## Question 017

### Question
How do you lead the migration of a legacy PHP codebase to a framework?

### Answer
Introduce the framework alongside legacy code with a front controller that routes new endpoints to the framework and legacy URLs to old scripts, share sessions and authentication, and migrate features incrementally.

## Question 018

### Question
How do you design APIs consumed by mobile and third-party clients?

### Answer
Version APIs, use consistent error formats, authenticate with OAuth 2.0, document with OpenAPI, apply rate limits, and keep backward compatibility because external clients update slowly.

## Question 019

### Question
How do you handle asynchronous and real-time features in PHP ecosystems?

### Answer
Use queues for background processing, WebSocket servers like Laravel Reverb or Mercure for real-time updates, or persistent runtimes with async support. Keep traditional request handling for most endpoints.

## Question 020

### Question
How do you prevent configuration drift across many PHP deployments?

### Answer
Use containers or infrastructure as code with identical PHP versions, extensions, and `php.ini` settings across environments, and check configuration at startup with health checks.

## Question 021

### Question
How do you evaluate and remove technical debt in PHP projects?

### Answer
Measure hotspots by change frequency and defects, track static analysis baselines, use Rector for mechanical fixes, schedule refactoring with feature work, and prevent new debt through CI gates.

## Question 022

### Question
How do you handle errors centrally in a large application?

### Answer
Use framework exception handlers to map exceptions to responses, report unexpected errors to monitoring, distinguish domain errors from technical failures, and include correlation IDs for support.

## Question 023

### Question
How do you mentor developers moving from legacy PHP to modern PHP?

### Answer
Teach types and strict mode, Composer and autoloading, dependency injection, testing, static analysis, and framework conventions through refactoring exercises on real code, and review for modern practices.

## Question 024

### Question
What are the risks of code generators in large organizations?

### Answer
Generated code can become forked and drift, users may edit generated files directly, upgrades may become impossible, and template bugs spread widely. Clear ownership boundaries and update tooling reduce these risks.

## Question 025

### Question
What does a healthy PHP codebase look like to you?

### Answer
A supported PHP 8 version, strict types, Composer-managed dependencies, high static analysis level, automated tests, thin controllers with domain services, documented APIs, secure defaults, and monitored production.
