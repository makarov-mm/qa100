# Testing Middle Interview Questions

Build test strategies for services and distributed systems, keep suites fast and trustworthy, and test what unit tests cannot reach.

## Question 001

### Question
How do you design a test strategy for a new service?

### Answer
Identify the riskiest behavior: business rules, integrations, data migrations, and performance limits. Cover rules with fast unit tests, integration points with in-process API tests against real databases in containers, contracts with consumer-driven tests, and only critical journeys end to end. Define what runs on each commit versus nightly.

## Question 002

### Question
How do you keep a large test suite fast?

### Answer
Parallelize tests, share expensive fixtures such as containers across classes, avoid sleeps by using controllable time and polling with timeouts, split slow suites into separate pipeline stages, and run only affected tests on pull requests where tooling supports it. Track suite duration as a metric.

## Question 003

### Question
How do you systematically eliminate flaky tests?

### Answer
Track flakiness automatically by rerunning failures and recording results, quarantine flaky tests with owners and deadlines, and fix root causes: shared state, time dependencies, order dependence, uncontrolled concurrency, or external services. Never simply add retries to hide them.

## Question 004

### Question
How do you test eventual consistency in integration tests?

### Answer
Poll for the expected state with a timeout instead of fixed sleeps, or subscribe to completion events. Make timeouts generous but bounded, and log intermediate states on failure. Better still, test the components separately and verify the asynchronous wiring with a few targeted tests.

## Question 005

### Question
How do you test message-driven systems?

### Answer
Unit test handlers by calling them directly with messages. Integration test with a real broker in a container to verify serialization, routing, retries, and dead-lettering. Test idempotency by delivering the same message twice, and test ordering assumptions by reordering messages.

## Question 006

### Question
How do you test database migrations?

### Answer
Run migrations from an empty database and from a copy of the previous production schema in CI, verify data transformations with seeded data, test rollback or the forward-fix path, and measure duration on production-sized data to detect long locks.

## Question 007

### Question
What is chaos engineering?

### Answer
Running controlled experiments that inject failures, such as killing instances, adding latency, or breaking dependencies, to verify the system behaves as expected. Start with a hypothesis about steady state, limit the blast radius, and run in production only after building confidence in lower environments.

## Question 008

### Question
How do you test resilience policies like retries and circuit breakers?

### Answer
Inject faults with test servers or handlers that return errors, delays, or timeouts in controlled sequences. Assert the number of attempts, backoff timing using a fake clock, circuit state transitions, and fallback behavior. Configuration mistakes in these policies are common and dangerous.

## Question 009

### Question
How do you test performance regressions in CI?

### Answer
Use microbenchmarks with BenchmarkDotNet for hot paths and compare against a baseline with tolerance thresholds, and run periodic load tests in a stable environment. Shared CI runners are noisy, so detect large regressions automatically and investigate trends rather than single runs.

## Question 010

### Question
How do you test security in the development pipeline?

### Answer
Include SAST, dependency scanning, and secret scanning in CI, write automated tests for authorization rules such as accessing another user's resource, run DAST against test environments, and add regression tests for every security fix.

## Question 011

### Question
How do you test authorization thoroughly?

### Answer
Build a matrix of roles, resources, and actions, and generate tests asserting allowed and denied outcomes, including cross-tenant access. Test at the API level with real authentication tokens, because authorization bugs often come from missing attributes or filters rather than policy logic.

## Question 012

### Question
What is testing in production, and how is it done safely?

### Answer
Validating behavior with real traffic and infrastructure using canary releases, feature flags, synthetic monitoring, shadow traffic, and A/B tests. Safety comes from limited exposure, automated rollback on metrics, and isolating test data. It complements, not replaces, pre-production testing.

## Question 013

### Question
What is shadow traffic testing?

### Answer
Copying production requests to a new version without returning its responses to users, then comparing results and performance with the current version. It validates rewrites with real inputs. Side effects such as writes or emails must be disabled or isolated in the shadow.

## Question 014

### Question
How do you test code with heavy floating-point math?

### Answer
Compare against reference values with tolerances relative to magnitude, test invariants such as conservation of energy or symmetry, test edge cases like zero, infinity, NaN, and denormals, and use property-based tests for algebraic properties. Results can differ across CPUs and compilers.

## Question 015

### Question
How do you test concurrency-related code?

### Answer
Unit test logic with deterministic schedulers or injected synchronization points, run stress tests with many threads and iterations, use tools like ThreadSanitizer or Coyote that explore interleavings, and keep concurrency logic small and isolated to make it testable.

## Question 016

### Question
What is the role of exploratory testing in an automated team?

### Answer
Skilled testers explore features without scripts, guided by charters and risks, finding usability problems and unexpected interactions automation cannot anticipate. Findings become new automated tests. It is especially valuable for new features and complex workflows.

## Question 017

### Question
How do you manage test data for end-to-end tests?

### Answer
Create data through APIs at test start with unique identifiers, avoid depending on pre-existing shared data, clean up afterwards or use disposable environments, and never use real personal data. Seed reference data with versioned scripts.

## Question 018

### Question
How do ephemeral test environments help?

### Answer
Each pull request gets a full environment created from infrastructure as code, tested, and destroyed. They avoid conflicts over shared staging environments and test infrastructure changes too. Cost and startup time must be managed, for example with shared databases per branch.

## Question 019

### Question
How do you test backward compatibility of an API?

### Answer
Keep contract tests from existing consumers, compare OpenAPI specifications between versions with diff tools that flag breaking changes, and run old client test suites against new servers. Test serialization of old payloads, including unknown fields.

## Question 020

### Question
What is accessibility testing, and how do you automate part of it?

### Answer
Verifying that people with disabilities can use the application, for example with screen readers or keyboards. Automated tools such as axe find issues like missing labels and low contrast in CI. Manual testing with assistive technologies is still needed for real usability.

## Question 021

### Question
How do you test feature flags?

### Answer
Test both enabled and disabled paths for critical flags, test default behavior when the flag service is unavailable, and remove flags and their tests after rollout. Combinatorial explosion means you cannot test every combination, so limit simultaneous long-lived flags.

## Question 022

### Question
How do you measure test suite effectiveness?

### Answer
Look at escaped defects found in production and why tests missed them, mutation scores for critical modules, flakiness rates, suite runtime, and time to diagnose failures. Coverage alone is a weak signal.

## Question 023

### Question
How do you test observability itself?

### Answer
Assert that critical operations emit expected metrics, traces, and structured logs in integration tests, verify alert rules with synthetic data or test environments, and run game days to confirm that dashboards and alerts actually reveal injected problems.

## Question 024

### Question
What is a golden master test for rendering or simulation output?

### Answer
The output of a trusted version, such as an image or simulation state, is stored and compared with new outputs within tolerances. Image comparisons use perceptual or per-pixel thresholds. It catches unintended changes in complex output where exact assertions are impractical.

## Question 025

### Question
How do you handle tests for code that is hard to test?

### Answer
Introduce seams: extract interfaces around static or global dependencies, pass dependencies through constructors, and separate pure logic from I/O. Start with characterization tests at a higher level, then refactor toward smaller testable units.
