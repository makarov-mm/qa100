# WPF Senior Interview Questions

Lead architecture, performance, and modernization of large WPF products, and set standards for desktop teams.

## Question 001

### Question
How do you architect a large WPF application maintained by multiple teams?

### Answer
Split it into feature modules with clear contracts, use a shell for navigation and layout, dependency injection, an event aggregator for cross-module events, shared control libraries and themes, and enforce dependency rules between projects. Each team owns modules and their tests.

## Question 002

### Question
How do you ensure consistent performance in a large WPF product?

### Answer
Set targets for startup time, screen load times, and frame rates, profile regularly with production-like data, enforce virtualization and template simplicity in reviews, track performance regressions in automated tests, and collect telemetry from real users.

## Question 003

### Question
How do you improve startup time of a WPF application?

### Answer
Measure with ETW traces, defer module loading and heavy initialization, show the main window quickly with progressive loading, use ReadyToRun, reduce assembly count and reflection-based scanning, and avoid loading large resource dictionaries upfront.

## Question 004

### Question
How do you design a theming system for a product with multiple brands?

### Answer
Define semantic resource keys for colors, brushes, and typography, implement themes as resource dictionaries with the same keys, reference them with `DynamicResource`, and build controls that consume only semantic keys. Provide high contrast themes and test accessibility.

## Question 005

### Question
How do you manage a shared WPF control library across products?

### Answer
Version it, document styling and usage, provide a gallery application for visual testing, maintain backward compatibility of resource keys and properties, include accessibility and DPI tests, and coordinate releases with consuming teams.

## Question 006

### Question
When would you move from WPF to another UI technology?

### Answer
When requirements include cross-platform support (Avalonia, MAUI, or web), modern Windows integration (WinUI 3), or web delivery. WPF remains supported and productive for Windows desktop. Migration should be incremental and justified by user or business needs.

## Question 007

### Question
How would you migrate a WPF application to Avalonia for cross-platform support?

### Answer
Assess third-party control and Windows-specific API dependencies, share view models and business logic unchanged, port views incrementally since Avalonia's XAML is similar but not identical, abstract platform services, and test rendering and behavior on each OS.

## Question 008

### Question
How do you approach accessibility for enterprise WPF applications?

### Answer
Use standard controls, provide automation names and help text, implement automation peers for custom controls, ensure keyboard navigation and focus visuals, support high contrast and text scaling, and verify with Accessibility Insights and screen readers.

## Question 009

### Question
How do you test a large WPF application effectively?

### Answer
Unit test view models and services extensively, test custom controls in isolation, run a limited set of UI automation tests with FlaUI or Appium for critical flows, and use visual regression screenshots for themes. Make tests independent of machine DPI and fonts.

## Question 010

### Question
How do you handle memory growth in long-running WPF applications?

### Answer
Profile with memory snapshots after repeated navigation, look for views retained by events, static references, or caches, use weak events and explicit cleanup on view unload, limit cached data, and monitor working set in telemetry.

## Question 011

### Question
How do you design for real-time data updates in a WPF dashboard?

### Answer
Aggregate incoming updates and apply them in batches at a fixed rate on the dispatcher, use immutable snapshots for display, avoid property change storms, and render dense visualizations with `DrawingVisual` or GPU-based charting libraries.

## Question 012

### Question
How do you deal with legacy code-behind-heavy WPF applications?

### Answer
Introduce view models gradually per screen, move logic from event handlers to testable classes, add characterization tests, and establish MVVM guidelines for new code. Avoid rewriting everything at once.

## Question 013

### Question
How do you choose an MVVM framework?

### Answer
CommunityToolkit.Mvvm is lightweight with source generators for properties and commands. Prism adds modularity, regions, and navigation for large apps. ReactiveUI suits reactive programming styles. Consider team familiarity, maintenance activity, and how much infrastructure you want.

## Question 014

### Question
How do you implement plugin extensibility in WPF?

### Answer
Define contracts in a shared assembly, load plugins with `AssemblyLoadContext`, let them contribute views through data templates or region registrations and resources through merged dictionaries, and isolate failures. Version contracts carefully to avoid breaking plugins.

## Question 015

### Question
How do you secure a WPF client in an enterprise environment?

### Answer
Authenticate with Windows authentication or OIDC through WAM or the system browser, store tokens securely, validate all data server-side, sign binaries and updates, restrict plugin loading, and keep dependencies patched. Treat the client as untrusted.

## Question 016

### Question
How do you handle deployment and updates at scale?

### Answer
Use MSIX or MSI deployable through enterprise management tools, automatic update channels with staged rollouts, version compatibility checks with backend APIs, and rollback plans. Collect crash data to detect bad releases quickly.

## Question 017

### Question
How do you approach performance of complex XAML templates?

### Answer
Measure visual tree size per item, flatten nested panels, prefer lightweight elements, reuse frozen resources, avoid triggers and bindings that evaluate frequently, and consider custom-drawn controls for very dense data.

## Question 018

### Question
How do you establish coding standards for WPF teams?

### Answer
Define MVVM rules (no UI types in view models), naming and folder structure, resource organization, binding conventions, async patterns, and accessibility requirements. Enforce with analyzers, XAML styling tools like XamlStyler, and code reviews.

## Question 019

### Question
How do you integrate WPF with modern Windows features?

### Answer
Use Windows App SDK APIs where supported, such as notifications and windowing, through package references and interop, add Mica or Fluent styling via .NET 9 themes, and integrate with Windows Hello or WAM for authentication.

## Question 020

### Question
How do you plan a .NET Framework to .NET migration across a large WPF solution?

### Answer
Upgrade shared libraries first, multi-target during transition, update or replace unsupported dependencies like WCF clients or third-party controls, run both versions side by side for validation, measure performance, and switch production deployments gradually.

## Question 021

### Question
How do you handle WCF dependencies when migrating WPF apps?

### Answer
WCF client libraries are available for modern .NET, but server-side WCF is not part of .NET. Use CoreWCF for server compatibility, or migrate services to gRPC or REST, updating clients accordingly.

## Question 022

### Question
How do you approach offline-first desktop applications in WPF?

### Answer
Store data locally in SQLite with a sync layer, track changes with timestamps or versions, resolve conflicts with clear user flows, and design services to work with eventual consistency. Show sync status clearly.

## Question 023

### Question
How do you mentor developers new to WPF?

### Answer
Teach layout, data binding, dependency properties, templates, and MVVM through small exercises, explain the visual tree and dispatcher, share debugging techniques for bindings and performance, and review XAML for common pitfalls.

## Question 024

### Question
What are the biggest risks in long-lived WPF products?

### Answer
Outdated third-party controls, code-behind-heavy screens, poor performance with growing data, accumulated memory leaks, lack of automated tests, and aging deployment processes. Regular investment in modernization keeps them manageable.

## Question 025

### Question
What does a high-quality WPF codebase look like to you?

### Answer
Runs on current .NET, clean MVVM with testable view models, reusable themed controls with accessibility support, virtualized and responsive screens, dependency injection, automated tests and builds, and signed deployments with telemetry.
