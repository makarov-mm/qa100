# .NET MAUI Senior Interview Questions

Make platform strategy decisions for cross-platform .NET apps, lead architecture and delivery, and manage long-term risks.

## Question 001

### Question
How do you decide whether .NET MAUI is the right choice for a product?

### Answer
MAUI fits teams with strong .NET skills building business apps across mobile and desktop with shared logic. Consider required native features, UI fidelity, performance needs, available third-party controls, and hiring. Compare with Flutter, React Native, native development, and Avalonia, and prototype risky features first.

## Question 002

### Question
What risks do you consider when committing to MAUI long term?

### Answer
Framework bugs and platform-specific issues, dependency on Microsoft's investment and release cadence, third-party control ecosystem maturity, and keeping pace with iOS and Android SDK updates. Mitigate with abstraction of platform services, active upgrades, and contingency plans for critical controls.

## Question 003

### Question
How do you share code between MAUI, web, and backend projects?

### Answer
Put domain models, validation, and API clients in .NET class libraries shared across projects, generate API clients from OpenAPI, and share UI with Blazor components if using Blazor Hybrid. Keep platform-specific code isolated in the app project.

## Question 004

### Question
How do you architect a large MAUI app for multiple teams?

### Answer
Split features into modules with their own view models, services, and navigation routes registered at startup, enforce dependency rules, share a design system library, and coordinate releases through a single app shell with feature flags.

## Question 005

### Question
How do you plan upgrades of MAUI and .NET versions?

### Answer
.NET releases yearly, and MAUI support follows .NET support lifetimes, with frequent service releases. Plan annual upgrades, test early with previews in CI, track breaking changes, update third-party packages, and verify store requirements for new platform SDK versions.

## Question 006

### Question
How do you keep up with app store and platform requirements?

### Answer
Track target SDK requirements from Google Play and Xcode version requirements from Apple, privacy manifest and data disclosure rules, and permission changes in new OS versions. Build these updates into the roadmap, since missing them blocks releases.

## Question 007

### Question
How do you design an enterprise mobile app's security model?

### Answer
Use OIDC with PKCE and an enterprise identity provider, integrate with mobile device management and app protection policies such as Intune MAM where required, protect local data with encryption and secure storage, enforce TLS, implement jailbreak or root detection if risk justifies it, and keep authorization server-side.

## Question 008

### Question
How do you handle data privacy regulations in mobile apps?

### Answer
Minimize collected data, obtain consent for analytics and tracking, declare data usage in store privacy labels and Apple privacy manifests, support data export and deletion, and audit third-party SDKs for data collection.

## Question 009

### Question
How do you approach performance engineering for MAUI apps?

### Answer
Define targets for startup, navigation, and scrolling, measure on low-end Android devices, profile with platform tools and `dotnet-trace`, optimize layouts and bindings, use AOT and trimming, and add performance tests to CI where possible.

## Question 010

### Question
How do you manage a release process for apps on several stores?

### Answer
Automate builds and signing, use staged rollouts on Google Play and phased releases on the App Store, monitor crash rates before expanding rollout, keep hotfix branches, and coordinate server changes with app versions.

## Question 011

### Question
How do you handle feature flags and remote configuration in mobile apps?

### Answer
Fetch configuration at startup with caching and safe defaults, avoid flags that change UI during a session, keep flag evaluation consistent with the backend, and remove flags after rollout. Flags let you disable faulty features without waiting for store review.

## Question 012

### Question
How do you design APIs for mobile clients?

### Answer
Minimize round trips with aggregated endpoints or a BFF, support pagination and delta sync, keep payloads small, version endpoints to support older app versions, and design for unreliable networks with idempotent operations and retries.

## Question 013

### Question
How do you evaluate third-party UI component vendors for MAUI?

### Answer
Check platform coverage, performance on real devices, accessibility, trimming and AOT compatibility, release cadence with .NET versions, support responsiveness, and licensing. Pilot critical controls like data grids or charts before committing.

## Question 014

### Question
How do you approach testing strategy across devices?

### Answer
Unit test shared logic extensively, run UI tests on a representative matrix of OS versions and devices using device farms, focus on critical journeys, test release builds, and use beta programs to catch device-specific issues.

## Question 015

### Question
How do you migrate an existing native iOS and Android app pair to MAUI?

### Answer
Evaluate whether shared code justifies migration, start with new features or a new module, keep native screens where they provide value, and migrate incrementally if possible. Compare the cost with maintaining two native apps, including team skills and UX expectations.

## Question 016

### Question
When would you use native platform UI inside a MAUI app?

### Answer
For platform-specific experiences like maps, camera interfaces, or complex native SDK components, wrap native views in custom handlers. This keeps the shared app while delivering native quality where it matters.

## Question 017

### Question
How do you handle accessibility compliance for mobile apps?

### Answer
Follow WCAG and platform guidelines, include accessibility in design reviews, use semantic properties, test with screen readers and font scaling on each platform, document conformance, and fix issues found by users quickly.

## Question 018

### Question
How do you plan observability for a mobile fleet?

### Answer
Collect crash reports, app performance metrics, network error rates, and key user journeys segmented by app version, OS, and device. Correlate with backend traces using correlation IDs and alert on crash-free user rate drops after releases.

## Question 019

### Question
How do you control technical debt in a cross-platform codebase?

### Answer
Track platform-specific workarounds with links to framework issues and remove them after fixes, keep dependencies current, refactor shared code with tests, and allocate time each release cycle to maintenance.

## Question 020

### Question
How do you decide between Blazor Hybrid and XAML UI for a new MAUI app?

### Answer
Choose Blazor Hybrid when sharing UI with a web app or when the team is web-focused, accepting WebView overhead. Choose XAML for native controls, better scrolling and gesture performance, and platform look and feel. A mix is possible but adds complexity.

## Question 021

### Question
How do you scale a mobile development team effectively?

### Answer
Establish shared architecture and coding guidelines, a design system, automated pipelines, clear ownership of features, platform specialists for iOS and Android issues, and knowledge sharing about platform changes.

## Question 022

### Question
How do you handle app performance on low-end Android devices?

### Answer
Test regularly on low-end hardware, reduce layout complexity and overdraw, minimize startup work, use smaller images, limit concurrent background work, and consider lighter UI for constrained devices based on detected capabilities.

## Question 023

### Question
How do you approach localization at scale in mobile apps?

### Answer
Use translation management systems integrated with resource files, support right-to-left layouts, test pseudo-localization for truncation, localize store listings, and allow updating some content remotely to avoid releases for text fixes.

## Question 024

### Question
What lessons have teams learned from Xamarin's end of support?

### Answer
Framework lifecycles end, so plan migrations early, avoid deep coupling to framework internals, keep dependencies up to date, and isolate platform-specific code. Teams that delayed migration faced store compliance pressure.

## Question 025

### Question
What does a healthy MAUI codebase look like to you?

### Answer
Current .NET and MAUI versions, clean MVVM with testable shared libraries, minimal platform-specific code behind interfaces, compiled bindings, trimming-compatible dependencies, automated builds and signing, crash monitoring, and good performance on low-end devices.
