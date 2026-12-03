# Testing Junior Interview Questions

Write useful automated tests, name test types correctly, and understand what a test proves.

## Question 001

### Question
Why do we write automated tests?

### Answer
To catch regressions quickly, document expected behavior, and allow refactoring with confidence. Automated tests run on every change, which is far faster and more reliable than manual checks. They do not prove absence of bugs, only that tested scenarios behave as expected.

## Question 002

### Question
What is a unit test?

### Answer
A test that verifies a small unit of behavior, such as a function or class, in isolation from external systems like databases and networks. Unit tests run in milliseconds, so you can have thousands of them. "Unit" means a unit of behavior, not necessarily one class.

## Question 003

### Question
What is an integration test?

### Answer
A test that verifies several components working together, often including real infrastructure such as a database, file system, or HTTP pipeline. It catches problems unit tests miss, like wrong SQL or configuration, but is slower and harder to set up.

## Question 004

### Question
What is an end-to-end test?

### Answer
A test that exercises the whole system from the user's perspective, for example a browser automation script that logs in and places an order. It gives high confidence but is slow, brittle, and hard to debug, so keep only a small number for critical flows.

## Question 005

### Question
What is the test pyramid?

### Answer
A guideline to have many fast unit tests, fewer integration tests, and very few end-to-end tests. Lower levels are cheaper and more precise; higher levels give broader confidence. Some teams prefer a "testing trophy" with more integration tests, depending on the architecture.

## Question 006

### Question
What is the Arrange-Act-Assert pattern?

### Answer
A structure for tests: arrange the inputs and dependencies, act by calling the code under test, and assert the expected outcome. It keeps tests readable. Given-When-Then expresses the same idea in behavior-driven style.

## Question 007

### Question
What makes a good unit test?

### Answer
It is fast, deterministic, independent of other tests, tests one behavior, has a descriptive name, and fails with a clear message. It verifies observable behavior rather than implementation details, so refactoring does not break it.

## Question 008

### Question
How should tests be named?

### Answer
The name should state the scenario and expected result, such as `Withdraw_WithInsufficientFunds_ThrowsException` or `withdrawing more than the balance is rejected`. A failing test's name should tell the reader what is broken without opening the code.

## Question 009

### Question
What is a test double?

### Answer
An object that replaces a real dependency in a test. Types include dummies (passed but unused), stubs (return canned answers), fakes (working lightweight implementations like an in-memory repository), mocks (verify interactions), and spies (record calls).

## Question 010

### Question
What is the difference between a mock and a stub?

### Answer
A stub provides input to the code under test by returning predefined values; you assert on the result. A mock verifies output interactions, such as that an email sender was called once. Overusing mocks couples tests to implementation details.

## Question 011

### Question
What is code coverage?

### Answer
The percentage of code executed by tests, measured by lines, branches, or conditions. Low coverage reveals untested code. High coverage does not mean good tests, because code can run without its results being asserted.

## Question 012

### Question
What is a regression test?

### Answer
A test that confirms previously working behavior still works after changes. When you fix a bug, first write a test reproducing it, then fix the code so the test passes. This prevents the bug from returning.

## Question 013

### Question
What is test-driven development?

### Answer
Write a failing test first, write the minimal code to pass it, then refactor, repeating in small cycles (red, green, refactor). TDD encourages testable design and clear requirements. It works best when the expected behavior is well understood.

## Question 014

### Question
What is a flaky test?

### Answer
A test that sometimes passes and sometimes fails without code changes, often due to timing, shared state, test order, network calls, or random data. Flaky tests destroy trust in the test suite, so fix or quarantine them promptly.

## Question 015

### Question
Why should tests be independent of each other?

### Answer
If tests share state, one test's leftovers can make another pass or fail depending on execution order. Independent tests can run in parallel and in any order. Create fresh data in each test and clean up external resources.

## Question 016

### Question
What are boundary values, and why test them?

### Answer
Values at the edges of valid ranges, such as 0, 1, maximum, and maximum plus one. Off-by-one bugs cluster there. For an age field accepting 18 to 65, test 17, 18, 65, and 66.

## Question 017

### Question
What is equivalence partitioning?

### Answer
Dividing inputs into groups expected to behave the same, and testing one representative from each. For a discount rule, partitions might be orders below 100, from 100 to 500, and above 500. Combined with boundary values, it reduces test count while keeping coverage of behaviors.

## Question 018

### Question
What should you test for in error handling?

### Answer
Invalid input, missing data, dependency failures, timeouts, and exceptions. Assert that the correct exception type or error response is produced, resources are released, and no partial changes remain. Error paths are often less tested than happy paths and contain many bugs.

## Question 019

### Question
How do you test code that depends on the current time?

### Answer
Inject a clock abstraction instead of calling `DateTime.Now` directly. In .NET 8+, use `TimeProvider` and `FakeTimeProvider` in tests. Then tests control time precisely, for example to test expiry logic without waiting.

## Question 020

### Question
What is manual testing still good for?

### Answer
Exploratory testing, usability evaluation, visual checks, and investigating unusual scenarios that are hard to automate. Testers discover unexpected behavior by thinking like users. Repetitive regression checks should be automated instead.

## Question 021

### Question
What is the difference between verification and validation?

### Answer
Verification asks "are we building the product right?", checking it meets the specification. Validation asks "are we building the right product?", checking it meets users' actual needs. Tests mostly verify; user feedback and acceptance testing validate.

## Question 022

### Question
What is acceptance testing?

### Answer
Testing whether the system meets business requirements and is acceptable to stakeholders, often based on user stories with acceptance criteria. Automated acceptance tests can be written in Gherkin with tools like SpecFlow or Reqnroll, or as API-level tests.

## Question 023

### Question
What popular testing frameworks are used in .NET?

### Answer
xUnit, NUnit, and MSTest for test structure; FluentAssertions or Shouldly for readable assertions; Moq or NSubstitute for test doubles; `WebApplicationFactory` for ASP.NET Core integration tests; Testcontainers for real databases; and Playwright for browser tests.

## Question 024

### Question
What is smoke testing?

### Answer
A quick set of tests checking that the most important functions work after a build or deployment, such as the application starting and the login page loading. If smoke tests fail, deeper testing is pointless until the basic problem is fixed.

## Question 025

### Question
Why should tests run in continuous integration?

### Answer
Running tests automatically on every commit or pull request catches problems before merging, regardless of whether developers ran tests locally. CI provides a consistent environment and blocks broken changes from reaching the main branch.
