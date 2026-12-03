# Testing JuniorPlus Interview Questions

Design maintainable test suites, test against real infrastructure, and choose test doubles deliberately.

## Question 001

### Question
How do you decide what to mock?

### Answer
Mock dependencies that are slow, nondeterministic, or outside your control, such as third-party APIs, email, and clocks. Prefer real implementations or fakes for your own domain classes. Mocking everything couples tests to internal calls and lets real integration bugs slip through.

## Question 002

### Question
What is the difference between the London and Chicago (classical) schools of unit testing?

### Answer
The London school isolates each class by mocking all collaborators and focuses on interactions. The classical school tests units of behavior using real collaborators and mocks only shared or external dependencies. Classical tests are usually more resistant to refactoring.

## Question 003

### Question
How do you test an ASP.NET Core API end to end in-process?

### Answer
Use `WebApplicationFactory<Program>` to host the application in memory and send real HTTP requests with its `HttpClient`. Override services such as the database or external clients in `ConfigureWebHost`. This tests routing, model binding, filters, serialization, and DI configuration.

## Question 004

### Question
Why use Testcontainers instead of in-memory databases?

### Answer
In-memory providers like EF Core InMemory do not enforce constraints, transactions, or SQL semantics, so tests pass while production fails. Testcontainers starts real databases in Docker, giving realistic behavior with isolated, disposable instances. Startup cost can be shared across tests in a fixture.

## Question 005

### Question
How do you keep database integration tests isolated?

### Answer
Options include wrapping each test in a transaction rolled back at the end, resetting the database with a tool like Respawn between tests, or using unique data per test. Avoid depending on data created by other tests. Parallel tests need separate databases or careful data partitioning.

## Question 006

### Question
What is a test fixture?

### Answer
Shared setup and teardown for a group of tests, such as starting a database container once per test class. In xUnit, class fixtures and collection fixtures share expensive resources. Keep fixtures free of mutable state that tests could leak to each other.

## Question 007

### Question
What are parameterized tests?

### Answer
One test method run with multiple input sets, such as `[Theory]` with `[InlineData]` in xUnit or `[TestCase]` in NUnit. They reduce duplication for tables of cases. Keep each case meaningful and give readable data so failures are clear.

## Question 008

### Question
What is property-based testing?

### Answer
Instead of fixed examples, you state properties that must hold for all inputs, and the framework generates many random inputs, shrinking failures to a minimal example. For sorting: the output is ordered and is a permutation of the input. FsCheck and Hypothesis are examples.

## Question 009

### Question
What is mutation testing?

### Answer
A tool introduces small changes (mutants) into code, such as flipping `>` to `>=`, and runs tests. If tests still pass, the mutant survived, revealing weak assertions. Stryker.NET implements it. It measures test effectiveness better than coverage but is slow.

## Question 010

### Question
How do you test asynchronous code?

### Answer
Make test methods `async Task` and await the code under test; never use `async void` or block with `.Result`. Assert exceptions with `await Assert.ThrowsAsync<T>()`. For timing-dependent logic, inject `TimeProvider` or use controllable fakes instead of real delays.

## Question 011

### Question
How do you avoid brittle tests?

### Answer
Test public behavior instead of private methods, avoid asserting on incidental details like exact log messages or call counts unless they matter, use builders for test data, and keep one reason to fail per test. Brittle tests make refactoring expensive and get ignored.

## Question 012

### Question
What is the Test Data Builder pattern?

### Answer
A builder creates valid test objects with sensible defaults and lets tests override only relevant fields, such as `new OrderBuilder().WithStatus(Paid).Build()`. Tests become shorter and resistant to new required fields. Libraries like AutoFixture or Bogus can generate data.

## Question 013

### Question
What is contract testing?

### Answer
Verifying that a consumer and provider agree on an API contract without running both together. With consumer-driven contracts in tools like Pact, consumers record expectations and providers verify them in CI. It catches breaking API changes earlier than end-to-end tests.

## Question 014

### Question
How do you test code that calls an external HTTP API?

### Answer
In unit tests, stub the client abstraction or `HttpMessageHandler`. In integration tests, use a stub server like WireMock.Net to return realistic responses, including errors and timeouts. Keep a few contract or sandbox tests against the real API.

## Question 015

### Question
What is snapshot or approval testing?

### Answer
The test serializes output, such as JSON or rendered HTML, and compares it with an approved file. Changes appear as diffs to review. Tools like Verify make this easy. It suits complex outputs but can become rubber-stamped if reviewers approve diffs without reading them.

## Question 016

### Question
How do you test a class with many dependencies?

### Answer
Many dependencies often signal too many responsibilities, so consider splitting the class. Meanwhile, use auto-mocking containers or a builder for the system under test. Tests that need complex setup are a design smell worth addressing.

## Question 017

### Question
What is the difference between functional and non-functional testing?

### Answer
Functional testing checks what the system does against requirements. Non-functional testing checks qualities such as performance, load capacity, security, usability, accessibility, and reliability. Both need explicit acceptance criteria to be meaningful.

## Question 018

### Question
What is load testing versus stress testing?

### Answer
Load testing checks behavior at expected peak load, verifying latency and error targets. Stress testing pushes beyond limits to find breaking points and see whether the system degrades gracefully and recovers. Tools include k6, JMeter, Gatling, and NBomber.

## Question 019

### Question
How should you handle randomness in tests?

### Answer
Inject the random source and use a fixed seed in tests, or assert properties that hold for any random value. If tests use generated data, log the seed so failures can be reproduced.

## Question 020

### Question
What is a characterization test?

### Answer
A test that captures the current behavior of legacy code, whatever it is, before you change it. It protects against unintended changes during refactoring. Snapshot tests are a common way to write them quickly.

## Question 021

### Question
How do you test UI components?

### Answer
Test logic in view models or components separately from rendering. For web components, use tools like Testing Library to interact through user-visible elements. Use Playwright or Selenium for a few end-to-end flows, with stable selectors such as test IDs or accessible roles.

## Question 022

### Question
What is code coverage useful for, and what are its pitfalls as a target?

### Answer
It highlights untested code, especially branches in critical logic. As a hard target, it encourages tests that execute code without meaningful assertions. Use coverage trends and uncovered critical paths in review rather than a fixed percentage gate alone.

## Question 023

### Question
How do you test logging and telemetry?

### Answer
Use in-memory logger providers or fakes such as `FakeLogger` in .NET 8+ to assert that important events are logged with correct levels and structured fields. Test only logs that are operationally important, like audit events, to avoid brittle tests.

## Question 024

### Question
What is the difference between a fake and a mock, with an example?

### Answer
A fake is a working simplified implementation, such as an in-memory `IOrderRepository` storing orders in a dictionary; tests assert on resulting state. A mock records calls and verifies interactions, such as `emailSender.Verify(x => x.Send(...), Times.Once)`. Fakes usually make tests more robust.

## Question 025

### Question
How do you organize tests in a solution?

### Answer
Mirror production projects with separate test projects per type, such as `Orders.UnitTests` and `Orders.IntegrationTests`, so fast tests run separately from slow ones. Group tests by feature or behavior, and share helpers through a small test utilities project.
