# .NET MAUI Middle Interview Questions

Architect production MAUI apps: performance, offline data, platform integration, CI/CD, and migration from Xamarin.

## Question 001

### Question
How do you migrate a Xamarin.Forms app to .NET MAUI?

### Answer
Use the .NET Upgrade Assistant or manual migration to a single SDK-style project, update namespaces, replace custom renderers with handlers or use the compatibility layer temporarily, update NuGet packages to MAUI-compatible versions, and retest every platform. Third-party control availability is often the critical path.

## Question 002

### Question
How do you structure a large MAUI solution?

### Answer
Separate the MAUI app project from class libraries for view models, domain logic, and data access that target plain .NET. Organize features into folders or modules, use DI throughout, and abstract platform services behind interfaces implemented in the app project.

## Question 003

### Question
How do you reduce app size and improve startup?

### Answer
Enable full trimming and AOT on iOS (required) and consider Native AOT where supported, use Android ReadyToRun or profiled AOT, remove unused assets, use compiled bindings and source generators instead of reflection, and defer non-essential initialization. Measure with `dotnet-trace` and startup profiling.

## Question 004

### Question
What are the trade-offs of Native AOT for MAUI?

### Answer
It improves startup time and reduces size, especially on iOS and Mac Catalyst, but requires trim-compatible code and libraries, prohibits dynamic code generation, and can complicate debugging. Analyze warnings carefully before enabling it in production.

## Question 005

### Question
How do you design offline-first data synchronization?

### Answer
Store data locally in SQLite, record changes in an outbox table, sync when connectivity returns using delta APIs with timestamps or versions, resolve conflicts with server rules or user choice, and make sync idempotent. Show sync status in the UI.

## Question 006

### Question
How do you handle background work on mobile platforms?

### Answer
Platforms restrict background execution. Use Android WorkManager and foreground services where justified, and iOS background tasks such as `BGTaskScheduler` and background fetch through platform code. Design for interruptions and keep tasks short.

## Question 007

### Question
How do you diagnose memory leaks in MAUI apps?

### Answer
Navigate repeatedly between pages and inspect memory with dotnet-gcdump and platform profilers. Common causes are event subscriptions from singletons to pages, pages kept alive by services, undisposed native resources, and circular references across managed and native objects on iOS.

## Question 008

### Question
Why are memory leaks more common on iOS with MAUI?

### Answer
Cycles between managed objects and native Objective-C objects can prevent both garbage collectors from reclaiming them. MAUI has fixed many handler leaks, but custom controls and event handlers that capture native views can still cause cycles. Use weak references and disconnect handlers.

## Question 009

### Question
How do you set up CI/CD for MAUI apps?

### Answer
Build Android on Linux or Windows agents and iOS on macOS agents, manage signing certificates and provisioning profiles as secure secrets, run unit tests, produce signed AAB and IPA artifacts, and upload to stores or test tracks with Fastlane or store APIs. Version numbers should increment automatically.

## Question 010

### Question
How do you distribute test builds to testers?

### Answer
Use TestFlight for iOS, Google Play internal testing tracks or Firebase App Distribution for Android, and MSIX sideloading or a store flight for Windows. Collect crash reports and feedback through these channels.

## Question 011

### Question
How do you implement deep links and app links?

### Answer
Configure Android intent filters with verified app links and iOS universal links with associated domains, handle incoming URIs in platform lifecycle events, and route them to Shell navigation. Validate parameters because deep links are external input.

## Question 012

### Question
How do you build accessible MAUI apps?

### Answer
Set `SemanticProperties.Description`, `Hint`, and `HeadingLevel`, ensure logical focus order, support dynamic font sizes, provide sufficient contrast, and test with TalkBack, VoiceOver, and Narrator. Custom controls need native accessibility support via handlers.

## Question 013

### Question
How do you handle platform differences in UI behavior?

### Answer
Use `OnPlatform` and `OnIdiom` for values, platform-specific APIs in `Microsoft.Maui.Controls.PlatformConfiguration`, handler customizations, and conditional code. Document intentional differences and test each platform for consistency in key flows.

## Question 014

### Question
How do you use Blazor Hybrid in MAUI, and when is it useful?

### Answer
`BlazorWebView` renders Blazor components in a native app shell with full access to .NET and device APIs. It suits teams sharing UI with a Blazor web app or with web skills. Trade-offs include WebView performance, memory use, and less native look and feel.

## Question 015

### Question
How do you secure a MAUI app?

### Answer
Store tokens in `SecureStorage`, enforce TLS and consider certificate pinning for high-risk apps, avoid secrets in the binary, obfuscate if necessary but never rely on it, validate deep link input, and keep authorization on the server. Protect local databases containing sensitive data with encryption.

## Question 016

### Question
How do you implement analytics and crash reporting?

### Answer
Use services such as Sentry or Firebase Crashlytics with MAUI integration to capture crashes, breadcrumbs, and performance traces, and log key user events with consent. Upload symbols for native crash symbolication on iOS and Android.

## Question 017

### Question
How do you handle app updates and API compatibility?

### Answer
Users update slowly, so APIs must support older app versions. Version APIs, have the app send its version, enforce minimum versions with an update prompt when necessary, and use feature flags to control new features remotely.

## Question 018

### Question
How do you implement complex animations?

### Answer
Use `ViewExtensions` animations like `TranslateTo`, `FadeTo`, and `ScaleTo`, the `Animation` class for custom compositions, or Lottie via libraries for designer-made animations. Keep animations on transform and opacity, and respect platform reduced-motion settings.

## Question 019

### Question
How do you use the MVVM Toolkit messenger?

### Answer
`WeakReferenceMessenger` lets view models communicate without direct references by sending and receiving messages. Weak references avoid leaks, but unregister when appropriate and keep messages for cross-cutting events rather than core flows.

## Question 020

### Question
How do you test MAUI apps beyond unit tests?

### Answer
Use Appium-based UI tests run against emulators, simulators, and device farms for critical flows, add `AutomationId` to controls for stable selectors, and test release builds with trimming enabled. Snapshot tests can verify visual layouts.

## Question 021

### Question
How do you support tablets and desktop form factors?

### Answer
Use adaptive layouts responding to window size with visual state triggers, split views for master-detail on large screens, support keyboard and mouse input on desktop, handle window resizing on Windows and Mac, and adjust navigation patterns per idiom.

## Question 022

### Question
How do you manage images efficiently?

### Answer
Resize images server-side or in the build pipeline, cache downloaded images with libraries that support memory and disk caching, use appropriate formats, and avoid loading full-resolution images into lists. Use `MauiImage` for app assets to generate platform densities.

## Question 023

### Question
How do you handle multi-window support?

### Answer
MAUI supports multiple windows on iPadOS, macOS, and Windows through `Application.OpenWindow`. Each window has its own page hierarchy, so services holding per-window state must be scoped accordingly.

## Question 024

### Question
How do you approach dependency injection scopes in MAUI?

### Answer
Singletons live for the app's lifetime, transients are created on each request, and scoped services are created per window in MAUI rather than per page. Many apps create their own scopes for features. Avoid injecting transient pages into singletons.

## Question 025

### Question
What are common causes of crashes specific to mobile platforms?

### Answer
Accessing UI from background threads, missing permissions, trimming removing needed types, native exceptions from platform APIs, out-of-memory with large images, and unhandled exceptions in async void handlers. Collect crash reports and reproduce on release builds.
