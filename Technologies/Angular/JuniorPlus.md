# Angular JuniorPlus Interview Questions

Manage state with signals and RxJS, structure features, and handle forms, routing, and HTTP concerns properly.

## Question 001

### Question
How does Angular change detection work?

### Answer
Historically, Zone.js patched async APIs and triggered a check of the component tree after events, timers, and HTTP responses. Signals let Angular know exactly which views depend on changed values. Zoneless change detection, stable in recent versions, relies on signals and explicit notifications.

## Question 002

### Question
What does `ChangeDetectionStrategy.OnPush` do?

### Answer
An OnPush component is checked only when an input reference changes, an event originates inside it, an async pipe emits, or a signal it reads changes. It avoids checking unchanged subtrees and encourages immutable data. It is a good default.

## Question 003

### Question
How do signals interoperate with RxJS?

### Answer
`toSignal(observable$)` converts an observable into a signal, managing the subscription automatically. `toObservable(signal)` does the reverse. Use signals for synchronous UI state and RxJS for event streams and complex async coordination.

## Question 004

### Question
What do `switchMap`, `mergeMap`, `concatMap`, and `exhaustMap` do?

### Answer
They map values to inner observables. `switchMap` cancels the previous inner observable, ideal for search; `mergeMap` runs them in parallel; `concatMap` queues them in order; `exhaustMap` ignores new values while one is active, useful for preventing double form submission.

## Question 005

### Question
How do you avoid memory leaks with subscriptions?

### Answer
Prefer the `async` pipe or `toSignal`, which unsubscribe automatically. For manual subscriptions, use `takeUntilDestroyed()` from `@angular/core/rxjs-interop`. HTTP observables complete after one response, but long-lived streams like router events or intervals must be cleaned up.

## Question 006

### Question
What are HTTP interceptors used for?

### Answer
They process every request or response, for example adding authentication headers, handling errors globally, logging, or showing loading indicators. Functional interceptors are registered with `provideHttpClient(withInterceptors([authInterceptor]))`.

## Question 007

### Question
What are route guards?

### Answer
Functions that control navigation, such as `canActivate` to check authentication, `canDeactivate` to warn about unsaved changes, and `canMatch` to decide whether a route applies. They return a boolean, a `UrlTree` for redirection, or an observable or promise of those.

## Question 008

### Question
What are resolvers, and what are the alternatives?

### Answer
Resolvers fetch data before activating a route, delaying navigation until data is ready. Many apps now navigate immediately and load data in the component with loading states, which feels faster. Choose based on UX needs.

## Question 009

### Question
How does lazy loading work in Angular routing?

### Answer
Use `loadComponent: () => import('./admin/admin').then(m => m.Admin)` or `loadChildren` for route groups. The code is split into separate chunks downloaded only when the route is visited, reducing initial bundle size.

## Question 010

### Question
What are deferrable views?

### Answer
The `@defer` template block lazily loads components and their dependencies based on triggers such as `on viewport`, `on idle`, or `on interaction`, with `@placeholder` and `@loading` blocks. It reduces initial JavaScript for heavy, non-critical parts of a page.

## Question 011

### Question
How do you structure a medium-sized Angular application?

### Answer
Organize by feature folders containing components, services, and routes, keep shared UI components and utilities separate, use core services for app-wide concerns like authentication, and lazy-load feature routes. Avoid a single giant shared module or folder.

## Question 012

### Question
How do you create typed reactive forms?

### Answer
Angular infers types from initial values: `new FormGroup({ email: new FormControl('', { nonNullable: true }) })` gives `form.value.email` as `string`. `FormBuilder.nonNullable` simplifies building non-nullable controls. Typed forms catch mistakes at compile time.

## Question 013

### Question
How do you write a custom validator?

### Answer
A function taking an `AbstractControl` and returning `null` if valid or an errors object, such as `{ passwordMismatch: true }`. Cross-field validators are applied to a `FormGroup`. Async validators return observables, for example to check username availability.

## Question 014

### Question
What is `ControlValueAccessor`?

### Answer
An interface that lets a custom component work with Angular forms like a native input, implementing `writeValue`, `registerOnChange`, `registerOnTouched`, and optionally `setDisabledState`. It is registered with the `NG_VALUE_ACCESSOR` provider.

## Question 015

### Question
What are injection tokens?

### Answer
`InjectionToken<T>` objects used to provide non-class dependencies like configuration objects or feature flags: `const API_URL = new InjectionToken<string>('API_URL');` provided with `{ provide: API_URL, useValue: '/api' }`.

## Question 016

### Question
What are the provider types in Angular DI?

### Answer
`useClass` provides a class instance, `useValue` a fixed value, `useFactory` a value created by a function with dependencies, and `useExisting` an alias to another token. `multi: true` collects several providers into an array, as used for interceptors.

## Question 017

### Question
What is the difference between providing a service in root and in a component?

### Answer
`providedIn: 'root'` creates one application-wide instance and is tree-shakable. Providing in a component's `providers` creates a new instance for that component and its children, useful for state scoped to a feature instance like a wizard.

## Question 018

### Question
How do you handle errors from HTTP calls?

### Answer
Use `catchError` in services to map errors to user-friendly results or rethrow, a global interceptor for cross-cutting handling like 401 redirects, and show error states in components. Use `retry` with a backoff only for transient failures.

## Question 019

### Question
How do you manage application state without a library?

### Answer
Use services holding signals for shared state, exposing read-only signals and methods for updates. `computed` signals derive views of the data. This covers many applications without NgRx's ceremony.

## Question 020

### Question
When would you use NgRx?

### Answer
For large applications with complex shared state, many interactions, and a need for strict unidirectional data flow, devtools, and effects for side effects. NgRx SignalStore offers a lighter signal-based alternative. For simpler apps, services with signals suffice.

## Question 021

### Question
What is `ViewChild` used for?

### Answer
Accessing a child component, directive, or DOM element from the component class. The signal-based `viewChild()` query returns a signal that updates automatically. Element access should be rare; prefer data binding.

## Question 022

### Question
How do you mock dependencies in Angular tests?

### Answer
Provide test doubles in `TestBed.configureTestingModule({ providers: [{ provide: UserService, useValue: fakeService }] })`. For HTTP, use `provideHttpClientTesting()` and `HttpTestingController` to expect requests and flush responses.

## Question 023

### Question
What is the purpose of `trackBy` or `track` expressions?

### Answer
They tell Angular how to identify list items, so after data changes, existing DOM elements are reused instead of being recreated. Without stable tracking, refreshing a list from the server re-renders every row, losing focus and state.

## Question 024

### Question
How do you configure environments in Angular?

### Answer
Use environment files replaced at build time through `fileReplacements` in `angular.json`, or load runtime configuration from a JSON file at startup with `provideAppInitializer`. Runtime configuration allows deploying one build to multiple environments.

## Question 025

### Question
How do you secure an Angular application?

### Answer
Rely on Angular's automatic template sanitization, avoid `bypassSecurityTrust*` unless content is truly safe, use `HttpClient`'s XSRF support with server cooperation, keep tokens out of local storage when possible, and enforce authorization on the server since guards only affect the UI.
