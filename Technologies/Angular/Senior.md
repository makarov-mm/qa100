# Angular Senior Interview Questions

Lead Angular architecture, migrations, and platform decisions for large, long-lived enterprise applications.

## Question 001

### Question
When is Angular a good choice for a new product?

### Answer
For large, long-lived applications built by many developers where consistent structure, built-in DI, forms, routing, and tooling reduce decisions and onboarding time. Enterprises value predictable releases and LTS. For small content sites or teams experienced in other ecosystems, lighter options may fit better.

## Question 002

### Question
How do you plan migration of a large AngularJS application?

### Answer
AngularJS is end-of-life, so migration is necessary. Options are a hybrid app with `ngUpgrade` migrating component by component, or a strangler approach routing sections to a new Angular app. Prioritize by business value and risk, and freeze new AngularJS features.

## Question 003

### Question
How do you plan upgrades across many Angular applications?

### Answer
Keep all apps within a narrow version range, automate `ng update` in CI branches, upgrade shared libraries first, maintain good test coverage, and schedule upgrades every release cycle. Falling behind several majors multiplies migration effort.

## Question 004

### Question
How would you adopt signals in an existing RxJS-heavy codebase?

### Answer
Introduce signals for component and local UI state first, keep RxJS for event streams and complex orchestration, bridge with `toSignal` and `toObservable`, and refactor services to expose signals gradually. Establish guidelines on which tool to use where.

## Question 005

### Question
How do you choose a state management approach for an enterprise Angular application?

### Answer
Base it on complexity: services with signals for most features, NgRx SignalStore for structured feature state, and classic NgRx Store when strict event sourcing-like flows and devtools are valuable. Avoid one global store for everything; keep server state caching separate.

## Question 006

### Question
How do you design module boundaries in an Nx Angular monorepo?

### Answer
Classify libraries by type (feature, UI, data-access, util) and scope (domain), tag them, and enforce dependency rules with lint so features cannot import each other directly. Expose minimal public APIs and use affected commands to keep CI fast.

## Question 007

### Question
When would you use micro-frontends with Angular?

### Answer
When independent teams need separate release cycles for parts of a large product. Native federation or module federation loads remote applications at runtime. Costs include version alignment of Angular and shared libraries, UX consistency, and complex debugging. A monorepo with good boundaries is often enough.

## Question 008

### Question
How do you ensure performance at scale in Angular apps?

### Answer
Adopt OnPush or zoneless with signals, lazy-load routes and defer heavy UI, enforce bundle budgets, use SSR with incremental hydration for public pages, monitor Web Vitals in production, and review performance in code reviews for list rendering and change detection patterns.

## Question 009

### Question
How do you approach testing strategy in a large Angular codebase?

### Answer
Unit test services and pure logic, test components through DOM behavior with Testing Library or harnesses, mock HTTP at the boundary, use Playwright for critical journeys, and run affected tests in CI. Migrating from Karma to Vitest or Jest speeds up suites.

## Question 010

### Question
How do you secure an enterprise Angular SPA end to end?

### Answer
Use OIDC with a BFF or code flow with PKCE, strict CSP compatible with Angular's build output, Trusted Types support, server-side authorization for every API, dependency scanning, and avoidance of sanitization bypasses. Review third-party libraries for DOM manipulation risks.

## Question 011

### Question
How do you establish coding standards for Angular teams?

### Answer
Follow the official style guide, enforce it with angular-eslint and Prettier, define conventions for signals versus RxJS, folder structure, and naming, use generators or Nx schematics that encode standards, and keep architecture decision records for key choices.

## Question 012

### Question
How do you handle shared component libraries across multiple Angular apps?

### Answer
Publish versioned libraries with semantic versioning, provide Storybook documentation and visual tests, support the Angular versions in use across apps, deliver migrations with schematics for breaking changes, and track adoption.

## Question 013

### Question
How do you design forms for complex enterprise workflows?

### Answer
Model forms with typed reactive forms or signal-based forms, split them into reusable subforms, centralize validation rules that may be shared with the backend, handle server-side validation errors consistently, and support autosave and draft recovery where users enter a lot of data.

## Question 014

### Question
How do you approach rendering strategy decisions in Angular?

### Answer
Prerender static marketing pages, server-render public dynamic pages for SEO and speed, and client-render authenticated app areas. Angular supports per-route render modes. Consider hosting costs, caching, and complexity of server environments.

## Question 015

### Question
How do you handle observability for Angular applications in production?

### Answer
Report errors with source maps, measure Web Vitals and custom timings like route transitions, propagate trace context to back-end requests, track feature usage, and set alerts after deployments. Correlate front-end issues with releases.

## Question 016

### Question
How do you mentor developers new to Angular coming from React?

### Answer
Explain DI, services, and the template syntax, compare signals with React state and hooks, emphasize Angular's opinions about structure, pair on first features, and point them to official tutorials. Avoid importing React patterns that fight the framework.

## Question 017

### Question
What risks do you watch for in long-lived Angular codebases?

### Answer
Outdated versions and dependencies, legacy NgModules mixed inconsistently with standalone code, unmanaged subscriptions, excessive shared modules, untyped forms, and growing bundles. Regular modernization work prevents costly rewrites.

## Question 018

### Question
How do you evaluate signal-based forms or other new Angular APIs for adoption?

### Answer
Check their stability status (developer preview or stable), migration tooling, community feedback, and fit with existing patterns. Pilot on a new feature, define guidelines, and adopt broadly only after stabilization to avoid churn.

## Question 019

### Question
How do you organize API communication in a large Angular app?

### Answer
Generate typed clients from OpenAPI, keep data-access services per domain, centralize cross-cutting concerns in interceptors, map API models to view models where they differ, and handle caching and retries consistently. Avoid calling `HttpClient` directly from components.

## Question 020

### Question
How do you approach accessibility compliance for an Angular product?

### Answer
Build on accessible primitives such as CDK and Material, include accessibility in component acceptance criteria, add automated axe checks in tests, perform manual audits for key flows, and train developers on Angular-specific patterns like focus management on route changes.

## Question 021

### Question
How do you reduce build times in large Angular projects?

### Answer
Use the esbuild-based application builder, Nx computation caching and remote caching, affected builds and tests, split large libraries, and keep TypeScript strict but efficient. Measure build phases to find bottlenecks.

## Question 022

### Question
How would you justify a rewrite versus incremental modernization of an Angular app?

### Answer
Incremental modernization is usually cheaper and safer because Angular provides migration schematics and backward compatibility. A rewrite is justified only if the architecture fundamentally blocks business needs. Present costs, risks, and a phased plan either way.

## Question 023

### Question
How do you handle multi-tenant theming and configuration in Angular?

### Answer
Load tenant configuration at startup with `provideAppInitializer`, expose it through injection tokens, apply themes via CSS custom properties, and lazy-load tenant-specific features. Keep tenant logic out of components through configuration-driven services.

## Question 024

### Question
How do you approach offline support in Angular applications?

### Answer
Use the Angular service worker or Workbox for caching assets and API responses, store data locally in IndexedDB, queue mutations for sync when online, and handle conflicts. Define clearly which features work offline.

## Question 025

### Question
What does a healthy Angular architecture look like to you?

### Answer
Up-to-date Angular version, standalone components, signals for state, lazy-loaded features with clear boundaries, typed APIs and forms, fast reliable tests, accessible shared components, and monitored performance. Teams can add features without touching unrelated code.
