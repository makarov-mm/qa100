# Angular Middle Interview Questions

Optimize performance, design reusable libraries and state, and use server rendering and advanced DI in real projects.

## Question 001

### Question
How does zoneless change detection change application design?

### Answer
Without Zone.js, Angular no longer checks after every async event, so state that affects the view must be in signals, async pipes, or trigger explicit notifications. Benefits include smaller bundles, better performance, and clearer debugging. Third-party code relying on zones may need adjustments.

## Question 002

### Question
How do you diagnose performance problems in an Angular app?

### Answer
Use Angular DevTools' profiler to see change detection cycles and component render times, Chrome performance traces for long tasks, and bundle analysis with `source-map-explorer` or esbuild metafiles. Look for components checked too often, heavy template expressions, and large initial bundles.

## Question 003

### Question
Why should templates avoid calling methods?

### Answer
In default change detection, methods in templates run on every check, which may be very frequent. Expensive calculations should be computed signals or pure pipes, which recompute only when their inputs change.

## Question 004

### Question
What is `linkedSignal`, and when is it useful?

### Answer
A writable signal whose value resets based on a source computation, such as a selected item that resets when the list changes but can still be set by the user. It covers state derived from other state that also needs local overrides.

## Question 005

### Question
What is the `resource` API?

### Answer
`resource()` and `httpResource()` connect asynchronous data loading to signals: when request parameters in signals change, the data reloads, exposing `value`, `status`, `isLoading`, and `error` signals. Previous requests are cancelled automatically. It simplifies signal-based data fetching.

## Question 006

### Question
How does Angular SSR work?

### Answer
`@angular/ssr` renders pages on the server for faster first content and SEO, then the client hydrates. Incremental hydration combined with `@defer` hydrates parts of the page on triggers, reducing JavaScript work. Route-level render modes allow server, client, or prerendered routes.

## Question 007

### Question
What issues arise with server-side rendering in Angular?

### Answer
Code accessing `window`, `document`, or `localStorage` breaks on the server; use `afterNextRender` or injection tokens like `DOCUMENT` and platform checks. Avoid duplicate HTTP calls by using HTTP transfer cache, and ensure the server and client render identical markup for hydration.

## Question 008

### Question
How do you build a reusable Angular library?

### Answer
Generate it with `ng generate library`, expose a clear public API in `public-api.ts`, build with ng-packagr, keep dependencies as peer dependencies, provide standalone components and `provideX()` functions for configuration, and version it semantically.

## Question 009

### Question
How do you design configurable providers for a library?

### Answer
Export a function like `provideAnalytics(config)` returning `EnvironmentProviders` with `makeEnvironmentProviders`, registering injection tokens and services. Consumers add it to `bootstrapApplication` or route providers. This replaces the older `forRoot` module pattern.

## Question 010

### Question
What are environment injectors and route-level providers?

### Answer
Providers declared in a route's `providers` array create an environment injector for that route and its children, so services are instantiated lazily with the route. This scopes feature services and reduces initial work.

## Question 011

### Question
What does `inject()` allow that constructor injection does not?

### Answer
It can be called in field initializers, factory functions, guards, interceptors, and other functional APIs within an injection context. It simplifies inheritance because subclasses do not need to pass dependencies to `super`. It throws outside an injection context.

## Question 012

### Question
How do you implement a robust search box with RxJS?

### Answer
Pipe input values through `debounceTime(300)`, `distinctUntilChanged()`, filter short queries, then `switchMap` to the HTTP call so outdated requests are cancelled, with `catchError` inside the inner observable so one failure does not end the stream.

## Question 013

### Question
What are common RxJS mistakes in Angular code?

### Answer
Nested subscriptions instead of flattening operators, forgetting to unsubscribe from long-lived streams, catching errors at the outer level which completes the stream, using `subscribe` to copy values into fields instead of the async pipe or signals, and overusing subjects as state containers.

## Question 014

### Question
How do you handle authentication tokens in Angular?

### Answer
Prefer a BFF with HttpOnly cookies so tokens never reach JavaScript. If the SPA must hold tokens, use an OIDC library with authorization code flow and PKCE, keep tokens in memory, refresh them before expiry, and attach them with an interceptor only for your API's origin.

## Question 015

### Question
How do you design a large Angular application with multiple teams?

### Answer
Use an Nx monorepo or separate libraries per domain with enforced boundaries via lint rules, share a design system library, define public APIs per library, and lazy-load domain routes. Module federation or native federation enables independent deployment if needed.

## Question 016

### Question
What are host directives?

### Answer
The `hostDirectives` property applies directives to a component's host element automatically, composing behavior like tooltips or focus handling without inheritance. Inputs and outputs of the host directives can be exposed selectively.

## Question 017

### Question
How do you optimize large lists in Angular?

### Answer
Use stable `track` expressions, OnPush components, virtual scrolling with the CDK's `cdk-virtual-scroll-viewport`, pagination or infinite loading, and avoid heavy computations per row. Measure rendering with DevTools.

## Question 018

### Question
How do you build accessible components in Angular?

### Answer
Use native elements, the Angular CDK's a11y tools such as `FocusTrap`, `LiveAnnouncer`, and `ListKeyManager`, and Angular Material or the Angular Aria primitives that implement ARIA patterns. Test with keyboard and screen readers.

## Question 019

### Question
How do you handle internationalization in Angular?

### Answer
Angular's built-in i18n marks text with `i18n` attributes and `$localize`, extracting messages and building one bundle per locale for best performance. Runtime libraries like Transloco switch languages without reloads. Choose based on whether locale switching at runtime is needed.

## Question 020

### Question
How do you test components that use signals and async data?

### Answer
Set inputs with `fixture.componentRef.setInput`, update signals directly or through services, call `fixture.detectChanges()` or `await fixture.whenStable()`, and assert on the DOM. Test harnesses from the CDK provide stable APIs for interacting with Material components.

## Question 021

### Question
What is the Angular CDK?

### Answer
The Component Dev Kit provides behavior primitives without styling: overlays, drag and drop, virtual scrolling, accessibility utilities, layout observers, and portals. It is the foundation of Angular Material and useful for custom design systems.

## Question 022

### Question
How do you handle global error reporting?

### Answer
Provide a custom `ErrorHandler` that logs uncaught errors to a monitoring service with context, combine it with HTTP interceptors for API errors, and upload source maps so stack traces are readable. Avoid swallowing errors silently.

## Question 023

### Question
How do you migrate an application from NgModules to standalone?

### Answer
Run the official schematic `ng generate @angular/core:standalone`, which converts components, removes unnecessary modules, and switches to standalone bootstrapping in steps. Then replace `forRoot` modules with `provide*` functions and lazy-load components directly.

## Question 024

### Question
How do you control bundle size in Angular?

### Answer
Lazy-load routes and use `@defer`, avoid importing large libraries in shared code, use tree-shakable providers, set budgets in `angular.json` that fail builds when exceeded, and analyze bundles after dependency changes.

## Question 025

### Question
What are the trade-offs of Angular Material versus a custom design system?

### Answer
Material provides accessible, well-tested components quickly, with theming via design tokens. Customizing it heavily to match a different brand can be harder than building on CDK primitives. Large organizations with strong brands often build on the CDK or headless libraries.
