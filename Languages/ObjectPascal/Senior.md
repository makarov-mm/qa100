# Object Pascal (Delphi) — Senior

## Question 001

### Question
How would you verify a Delphi-to-.NET solver port?

### Answer
Record test cases with units, boundary conditions, and expected tolerances. Compare intermediate values and preserved physical quantities to localize differences between implementations.

## Question 002

### Question
How do you decide between maintaining, modernizing, or porting a Delphi application?

### Answer
Weigh business value, code quality, team skills, platform needs, licensing costs, and component dependencies. Modernizing within Delphi is often cheapest if the team is skilled. Porting is justified when hiring, platform, or integration needs make Delphi a bottleneck.

## Question 003

### Question
What strategy would you use to port a Delphi application to .NET?

### Answer
Extract and test business logic first, define verified test vectors, port in slices behind interfaces, run both versions in parallel for comparison, and migrate UI last or incrementally through interop. Avoid line-by-line translation of UI-coupled code.

## Question 004

### Question
How do you run Delphi and .NET components side by side during migration?

### Answer
Expose Delphi logic through DLLs or COM to .NET, or host .NET components from Delphi through COM interop or a local service. Separate processes communicating via named pipes or HTTP reduce coupling and crash risk.

## Question 005

### Question
How do you verify behavioral equivalence after porting a solver?

### Answer
Build a corpus of inputs covering normal, edge, and failure cases, record Delphi outputs, compare ported results with documented tolerances, inspect intermediate quantities to localize differences, and check conservation properties. Investigate every unexplained discrepancy.

## Question 006

### Question
How do you manage knowledge locked in legacy Delphi code?

### Answer
Document domain rules discovered during refactoring, write characterization tests as executable documentation, interview long-time users and developers, and record decisions. Undocumented behavior is often relied on by customers.

## Question 007

### Question
How do you plan a Delphi version upgrade for a large product?

### Answer
Inventory components and their availability for the target version, set up a separate branch and build, fix compilation and behavioral changes, run full regression tests, and switch once stable. Skipping many versions increases the effort sharply.

## Question 008

### Question
How do you approach architecture of a large Delphi codebase?

### Answer
Organize into layered packages or unit groups for UI, application logic, domain, and infrastructure, enforce dependency direction, use interfaces at boundaries, and avoid global state in data modules. Tools can visualize unit dependencies to find cycles.

## Question 009

### Question
How do you handle global variables and singletons in legacy code?

### Answer
Wrap them behind interfaces, inject them where code is touched, and gradually reduce direct access. Global state complicates testing and threading, so prioritize removing it from frequently changed areas.

## Question 010

### Question
How do you improve the reliability of a long-running Delphi service?

### Answer
Use a robust service framework, catch and log all exceptions, monitor memory with FastMM reports, avoid leaks with interfaces and ownership rules, restart workers safely, and provide health checks and metrics.

## Question 011

### Question
How do you secure Delphi client-server applications?

### Answer
Move from direct database connections in clients to a service layer with authentication, use TLS, avoid storing credentials in INI files, sign executables, and keep third-party libraries updated. Validate all input on the server.

## Question 012

### Question
How do you handle cross-platform needs in a Delphi product?

### Answer
FireMonkey supports multiple platforms but differs from VCL, so porting UI is significant work. Share business logic units between VCL and FMX projects, and consider web or native front ends for new platforms with Delphi back-end services.

## Question 013

### Question
How do you build a team around a Delphi product today?

### Answer
Combine experienced Delphi developers with engineers from other ecosystems, document conventions, invest in automated tests and CI to reduce reliance on individual knowledge, and plan for gradual modernization so new hires see a future.

## Question 014

### Question
How do you evaluate third-party components for long-term risk?

### Answer
Check vendor activity, source code availability, support for recent compilers and 64-bit, high-DPI behavior, and licensing. Prefer components with source access so you can fix issues if the vendor disappears.

## Question 015

### Question
How do you introduce automated testing into a legacy Delphi product?

### Answer
Start with tests around extracted calculation units and data transformations, add database integration tests, use GUI automation sparingly for critical flows, and require tests for bug fixes. Coverage grows where the code changes most.

## Question 016

### Question
How do you approach performance optimization in Delphi?

### Answer
Profile with tools like AQTime or sampling profilers, optimize algorithms and data structures first, reduce string concatenation and reallocations, avoid unnecessary interface reference counting in hot loops, and consider parallelism with the PPL.

## Question 017

### Question
What risks exist when moving numerical code between compilers or platforms?

### Answer
Different floating-point precision, instruction sets, compiler optimizations, and math library implementations change results. Define tolerances, compare against references, and avoid relying on exact equality or undocumented rounding behavior.

## Question 018

### Question
How do you handle data migration when replacing a Delphi system?

### Answer
Map legacy file formats and database schemas carefully, write migration tools with validation and reconciliation reports, run trial migrations on production copies, and keep the legacy system available for verification until sign-off.

## Question 019

### Question
How do you document a Delphi system for successors?

### Answer
Describe architecture and unit responsibilities, build and deployment procedures including component installation, domain rules, known quirks, and test procedures. Keep documentation in version control near the code.

## Question 020

### Question
How do you handle licensing and toolchain risk for Delphi?

### Answer
Track license types and renewal dates, keep installers and component packages archived, document build environment setup, and consider virtual machines or containers for reproducible builds of older versions.

## Question 021

### Question
How do you approach replacing Delphi UI while keeping a Delphi core?

### Answer
Expose the core through a service API or DLL, build the new UI in a technology like WPF, web, or MAUI, migrate screens incrementally, and keep behavior verified through shared test cases against the core.

## Question 022

### Question
How do you prioritize modernization work against feature requests?

### Answer
Quantify maintenance costs, defect rates, and delivery slowdowns caused by legacy issues, align modernization with features in the same areas, and agree on a regular capacity allocation with stakeholders.

## Question 023

### Question
How do you mentor developers new to Delphi?

### Answer
Teach ownership and memory management, the unit and form model, exception handling with `try/finally`, VCL event model, and debugging tools. Pair on refactorings that extract logic from forms to show good practices.

## Question 024

### Question
What lessons from long-lived Delphi projects apply to other technologies?

### Answer
Keep business logic independent from UI frameworks, avoid vendor-specific components in core code, invest in tests and documentation early, and modernize continuously. These practices determine how expensive future migrations become.

## Question 025

### Question
What does a healthy Delphi codebase look like to you?

### Answer
Current compiler version, 64-bit and Unicode clean, logic separated from forms, interfaces at boundaries, no memory leaks, automated builds and DUnitX tests, documented components and setup, and a clear modernization roadmap.
