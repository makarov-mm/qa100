# Testing Senior Interview Questions

Define quality strategy across teams, balance speed and confidence in delivery, and make testing decisions based on risk and evidence.

## Question 001

### Question
How do you define a quality strategy for an engineering organization?

### Answer
Start from business risks and reliability goals, then define which practices address them: test levels, review, static analysis, observability, progressive delivery, and incident learning. Set shared standards for critical areas, give teams autonomy elsewhere, and measure outcomes such as escaped defects and change failure rate.

## Question 002

### Question
How do you balance delivery speed and test coverage?

### Answer
Invest heavily in fast, reliable automated tests and safe release mechanisms, so speed and quality reinforce each other. Apply deeper testing where failure is costly, such as payments or data migrations, and lighter testing for low-risk, easily reversible changes. DORA research shows top performers achieve both.

## Question 003

### Question
What DORA metrics relate to testing, and how do you use them?

### Answer
Deployment frequency, lead time for changes, change failure rate, and time to restore service. Testing affects all four: slow suites increase lead time, weak tests increase change failure rate. Use them to find bottlenecks, not to rank teams.

## Question 004

### Question
How do you reduce reliance on slow end-to-end test suites?

### Answer
Analyze what failures the E2E suite actually catches and push those checks down to faster levels: contract tests for integration mismatches, in-process API tests for wiring, and unit tests for logic. Keep a small set of E2E smoke tests for critical journeys and add production monitoring.

## Question 005

### Question
How would you introduce testing into a legacy system with no tests?

### Answer
Start with characterization and high-level API or UI tests around the most changed and most critical areas, add tests whenever code is touched, and refactor to create seams gradually. Prioritize by change frequency and business impact rather than trying to reach coverage targets.

## Question 006

### Question
How do you make quality a shared responsibility rather than a QA department's job?

### Answer
Developers write and maintain automated tests for their changes, testers act as coaches and exploratory specialists, quality criteria are part of the definition of done, and incidents feed back into tests. Avoid separate test phases that hand off responsibility.

## Question 007

### Question
How do you decide whether a bug found in production needs a new test?

### Answer
Usually yes: reproduce it with a test at the lowest level that captures it. Also ask why existing tests missed it and whether the gap is systemic, such as missing integration coverage for a class of dependencies. Fixing the class of problem matters more than one test.

## Question 008

### Question
How do you test distributed systems for correctness?

### Answer
Combine deterministic simulation testing where possible, such as running the system with a simulated network and clock, fault injection in integration environments, model-based testing, and formal methods like TLA+ for critical protocols. Jepsen-style testing reveals consistency violations under partitions.

## Question 009

### Question
When is formal verification worth it?

### Answer
For core algorithms and protocols where bugs are catastrophic and hard to find by testing, such as consensus, replication, or concurrency primitives. Specifying in TLA+ often reveals design flaws before code exists. It requires expertise, so apply it narrowly.

## Question 010

### Question
What is deterministic simulation testing?

### Answer
Running the whole system in a single process with simulated time, network, and disk controlled by a seeded scheduler that injects faults. Any failure reproduces exactly from the seed. FoundationDB and TigerBeetle use this approach to find rare distributed bugs.

## Question 011

### Question
How do you approach testing machine learning or LLM-based features?

### Answer
Separate deterministic code from model behavior. Evaluate models with curated datasets and metrics, test robustness with adversarial and edge cases, check regressions when prompts or models change, and monitor quality in production with sampling and human review. Exact-output assertions rarely fit.

## Question 012

### Question
How do you set quality gates in a delivery pipeline?

### Answer
Gates should be fast, objective, and tied to real risk: compilation, unit tests, static analysis for critical rules, security scans with severity thresholds, and integration tests. Avoid gates that block on noisy metrics or require manual approval for low-risk changes. Review gate effectiveness periodically.

## Question 013

### Question
How do you prevent test infrastructure from becoming a bottleneck?

### Answer
Treat it as a product: dedicated ownership, reliable runners, cached dependencies, parallelization, ephemeral environments, and observability of test runs. Track queue times and flaky failure rates, because unreliable CI wastes more developer time than most code issues.

## Question 014

### Question
How do you test large-scale data pipelines?

### Answer
Unit test transformations with small datasets, validate schemas and data contracts at boundaries, run data quality checks such as null rates, uniqueness, and volume anomalies in production, and compare outputs of new versions against old ones on sampled real data before switching.

## Question 015

### Question
How do you validate a major migration, such as a database or platform change?

### Answer
Run old and new systems in parallel with dual writes or shadow reads, compare results automatically, measure performance under production load, and switch gradually with rollback ability. Define success criteria and reconciliation reports before starting.

## Question 016

### Question
How do you test for resilience at organizational scale?

### Answer
Run regular game days with realistic failure scenarios, including dependency outages and region loss, involve on-call engineers, and track action items to completion. Automate recurring chaos experiments for known risks.

## Question 017

### Question
How should testing differ for a library or SDK versus an application?

### Answer
Libraries need strong backward compatibility tests, tests across supported runtimes and platforms, API surface checks to catch accidental breaking changes, and examples that compile. Applications focus more on end-user flows and integration with their environment.

## Question 018

### Question
How do you evaluate a test automation tool or framework for a team?

### Answer
Assess fit with the tech stack, debugging experience, speed, stability, community and maintenance, CI integration, and learning curve. Run a pilot on real scenarios, measuring flakiness and maintenance effort, before standardizing.

## Question 019

### Question
How do you handle a team that writes tests only to meet coverage targets?

### Answer
Explain that coverage measures execution, not verification, and show examples of tests without meaningful assertions. Use mutation testing on critical code, review tests in code reviews, and shift metrics toward escaped defects. Remove the target if it drives harmful behavior.

## Question 020

### Question
How do you test compliance-related requirements?

### Answer
Translate regulations into specific, testable controls such as data retention, access logging, and encryption, automate checks where possible with policy-as-code, keep evidence from CI runs for auditors, and include compliance scenarios in acceptance criteria.

## Question 021

### Question
What is risk-based testing?

### Answer
Allocating testing effort according to the likelihood and impact of failure. Critical, complex, and frequently changed areas get deeper and more varied testing; stable, low-impact areas get less. Revisit risk assessments as the product and its usage change.

## Question 022

### Question
How do you test a system's capacity limits before a major event?

### Answer
Model expected peak traffic from business forecasts, load test the full stack in a production-like environment with realistic data and traffic mix, find the first bottleneck, and verify autoscaling and degradation behavior. Run the test early enough to fix issues.

## Question 023

### Question
How do you ensure reproducible test environments?

### Answer
Define infrastructure and configuration as code, pin dependency and image versions, seed data with versioned scripts, and avoid manual changes to shared environments. Differences between test and production environments should be known and minimized.

## Question 024

### Question
How do you learn from incidents to improve testing?

### Answer
In blameless postmortems, ask which test, review, or monitoring would have caught the problem earlier and why it did not exist. Track systemic gaps across incidents and prioritize investments that prevent recurring classes of failures.

## Question 025

### Question
What would you look for when reviewing a team's test suite?

### Answer
Whether tests catch real regressions, run fast and reliably, express behavior clearly, avoid excessive mocking, cover risky areas and failure paths, and are maintained alongside code. Check flaky test history and whether failures are easy to diagnose.
