# WinForms Senior Interview Questions

Lead modernization and architecture of long-lived WinForms products and decide their future platform direction.

## Question 001

### Question
How do you decide whether to keep, modernize, or replace a WinForms application?

### Answer
Assess business value, user needs, defect rates, team skills, dependency health, and platform requirements like cross-platform or web access. Migrating to modern .NET while keeping WinForms is often the cheapest valuable step. Replacement is justified when requirements fundamentally exceed what WinForms offers.

## Question 002

### Question
What is your strategy for migrating a large WinForms product to modern .NET?

### Answer
Inventory projects and dependencies, migrate class libraries to .NET Standard or multi-target first, then convert UI projects, replacing incompatible components. Keep both builds running in CI during transition, test with real users, and roll out gradually.

## Question 003

### Question
How do you gradually move a WinForms application toward a different UI technology?

### Answer
Separate business logic from forms first, then host new UI in existing forms using `ElementHost` for WPF or WebView2 for web UI, migrating screen by screen. A shared view model layer reduces duplication. Avoid a big-bang rewrite.

## Question 004

### Question
When would you choose WebView2-based hybrid UI over WPF or WinUI for new screens?

### Answer
When the team has web skills, UI should be shared with a web product, or rapid iteration with web frameworks matters. Costs include runtime dependency, memory usage, and bridging complexity. Blazor Hybrid is an option for .NET-centric teams.

## Question 005

### Question
How do you introduce automated testing into a legacy WinForms codebase?

### Answer
Extract logic from event handlers into testable classes behind interfaces, add characterization tests around business rules, and use a few UI automation tests for critical flows. Refactor incrementally whenever code is touched.

## Question 006

### Question
How do you manage technical debt in large WinForms applications?

### Answer
Identify hotspots by change frequency and bug counts, set architectural guidelines for new code, refactor high-change forms into MVP or MVVM, remove dead code and unused controls, and reserve capacity each release for debt reduction.

## Question 007

### Question
How do you handle performance problems in data-heavy WinForms screens?

### Answer
Profile to find whether time is spent in data access, binding, or rendering. Use asynchronous paging, virtual mode grids, suspend layout during updates, reduce change notifications in bulk operations, and cache reference data.

## Question 008

### Question
How do you design a plugin architecture for a WinForms product?

### Answer
Define plugin contracts in a separate assembly, load plugins with `AssemblyLoadContext` for isolation and potential unloading, provide extension points for menus and panels, and version the contract. Validate and sign plugins to prevent loading untrusted code.

## Question 009

### Question
How do you secure a desktop client that talks to backend services?

### Answer
Assume the client can be inspected and tampered with. Keep authorization and validation on the server, use modern authentication with token storage protected by DPAPI or WAM, enforce TLS, sign binaries, and avoid shipping connection strings to databases.

## Question 010

### Question
What are the risks of clients connecting directly to a database?

### Answer
Credentials can be extracted, users may bypass business rules, schema changes break deployed clients, and scaling connections is hard. Introducing an API layer centralizes rules and security, though it requires migrating data access gradually.

## Question 011

### Question
How do you approach deployment for enterprise desktop clients?

### Answer
Use MSIX or MSI packages deployable via Intune or Configuration Manager, support silent installs, sign packages, handle per-machine versus per-user installs, and plan automatic updates and rollback. Coordinate client versions with backend API compatibility.

## Question 012

### Question
How do you maintain backward compatibility between desktop clients and server APIs?

### Answer
Version APIs, keep old versions running until clients upgrade, have clients report their version, and enforce a minimum supported version with a friendly upgrade prompt. Design APIs to tolerate unknown fields.

## Question 013

### Question
How do you collect telemetry from desktop applications responsibly?

### Answer
Obtain consent according to privacy laws, collect only necessary data such as crashes, performance, and feature usage, anonymize or pseudonymize identifiers, and allow opting out. Use the data to prioritize fixes and modernization.

## Question 014

### Question
How do you standardize UI across many forms built by different developers?

### Answer
Provide base forms and user controls with consistent layouts, a theme manager for colors and fonts, shared validation patterns, and guidelines. Review new screens against the standards and refactor old screens as they are touched.

## Question 015

### Question
How do you plan high DPI remediation in an old WinForms application?

### Answer
Switch to `PerMonitorV2`, fix forms with absolute positioning by moving to layout panels, replace bitmap icons with scalable or multi-resolution assets, update custom-drawn controls to use DPI-aware measurements, and test across common scaling factors.

## Question 016

### Question
How do you handle long-running background processing in desktop apps?

### Answer
Run work through a job queue or background service within the app, persist progress so it survives restarts, show status unobtrusively, and avoid blocking the UI. For heavy work, consider moving processing to a server or a separate worker process.

## Question 017

### Question
How do you evaluate the use of third-party UI component suites?

### Answer
Consider licensing cost, support quality, modern .NET and designer support, accessibility, performance with large data, theming, and lock-in. Wrap heavily used components behind your own abstractions where practical to ease future replacement.

## Question 018

### Question
How do you make architectural decisions visible in a desktop team?

### Answer
Record them in architecture decision records, document module boundaries and dependency rules, enforce rules with analyzers or architecture tests, and discuss trade-offs in design reviews. This helps new developers avoid reintroducing old patterns.

## Question 019

### Question
How do you handle offline scenarios in a WinForms client?

### Answer
Cache required data locally in SQLite or similar, queue changes made offline, synchronize when online with conflict detection, and show clear connectivity status. Define which features require online access.

## Question 020

### Question
How do you approach accessibility compliance for enterprise customers?

### Answer
Audit with Accessibility Insights against WCAG-derived requirements like EN 301 549 or Section 508, fix custom controls by implementing UI Automation support, document conformance in an accessibility conformance report, and include accessibility in definitions of done.

## Question 021

### Question
How do you mentor developers maintaining WinForms code?

### Answer
Teach separation of concerns, async patterns, resource disposal, and DPI-aware layout, review event handler code for business logic leakage, and share examples of refactored screens. Encourage incremental improvements rather than rewrites.

## Question 022

### Question
What metrics indicate that a desktop application's architecture needs attention?

### Answer
Rising crash rates, slow startup, frequent regressions in unrelated screens, long onboarding time for developers, difficulty upgrading dependencies, and growing time to deliver features. Use them to justify modernization investment.

## Question 023

### Question
How do you handle multiple monitors and window management in complex desktop apps?

### Answer
Support detachable or floating panels, persist window positions per monitor configuration, handle monitors being disconnected, and use docking libraries for flexible layouts. Test with mixed DPI and orientation setups.

## Question 024

### Question
How would you build a business case for modernizing a WinForms product?

### Answer
Quantify costs of current issues such as support tickets, slow delivery, security risks from outdated dependencies, and lost deals due to missing capabilities. Compare modernization options with estimates and risks, and propose phased milestones with measurable outcomes.

## Question 025

### Question
What does a well-maintained WinForms codebase look like in your experience?

### Answer
Runs on current .NET, has thin forms with logic in testable classes, consistent layout and theming, async data access, proper disposal, DPI awareness, automated builds and tests, and signed, easily updated deployments.
