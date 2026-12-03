# Angular Junior Interview Questions

Build Angular components, bind data to templates, and use services and routing.

## Question 001

### Question
What is Angular?

### Answer
A TypeScript-based framework from Google for building single-page applications. It includes components, templates, dependency injection, routing, forms, an HTTP client, and a CLI. It is opinionated and suits large applications that benefit from consistent structure.

## Question 002

### Question
What is a component in Angular?

### Answer
A class decorated with `@Component` that controls a part of the UI through a template and styles. Its metadata defines the `selector` used in templates, the `template` or `templateUrl`, and `imports` of other components it uses.

## Question 003

### Question
What are standalone components?

### Answer
Components that declare their own dependencies in `imports` without belonging to an `NgModule`. Since Angular 19, components are standalone by default. Applications bootstrap with `bootstrapApplication` and providers instead of a root module.

## Question 004

### Question
What kinds of data binding does Angular support?

### Answer
Interpolation `{{ title }}`, property binding `[disabled]="isBusy"`, event binding `(click)="save()"`, and two-way binding `[(ngModel)]="name"` or with signal-based `model()` inputs. Bindings keep the view in sync with component state.

## Question 005

### Question
How do you pass data into and out of a component?

### Answer
Use inputs and outputs: `name = input<string>()` (or the `@Input()` decorator) receives data from the parent, and `saved = output<User>()` (or `@Output()` with `EventEmitter`) emits events that the parent handles with `(saved)="onSaved($event)"`.

## Question 006

### Question
What is Angular's built-in control flow syntax?

### Answer
Template blocks `@if`, `@else`, `@for`, and `@switch` replace the older `*ngIf`, `*ngFor`, and `*ngSwitch` directives. `@for` requires a `track` expression, such as `@for (item of items; track item.id)`, which helps Angular reuse DOM elements efficiently.

## Question 007

### Question
What is a directive?

### Answer
A class that adds behavior to elements. Components are directives with templates. Attribute directives change appearance or behavior, such as `[ngClass]` or a custom `appHighlight`. Structural directives change DOM structure, like the legacy `*ngIf`.

## Question 008

### Question
What is a service in Angular?

### Answer
A class, usually decorated with `@Injectable({ providedIn: 'root' })`, holding logic or data shared across components, such as API calls or state. Services keep components focused on presentation and are injected where needed.

## Question 009

### Question
How does dependency injection work in Angular?

### Answer
Angular creates and provides instances of dependencies registered with providers. Components and services request them through constructor parameters or the `inject()` function. `providedIn: 'root'` creates a singleton for the application.

## Question 010

### Question
What are lifecycle hooks?

### Answer
Methods Angular calls at specific moments: `ngOnInit` after inputs are first set, `ngOnChanges` when inputs change, `ngAfterViewInit` after the view renders, and `ngOnDestroy` before removal. Use `ngOnDestroy` or `DestroyRef` to clean up subscriptions and timers.

## Question 011

### Question
What is the Angular CLI?

### Answer
A command-line tool for creating projects (`ng new`), generating components and services (`ng generate`), serving with live reload (`ng serve`), building (`ng build`), testing, and updating versions (`ng update`). It applies consistent project structure and build configuration.

## Question 012

### Question
How does routing work in Angular?

### Answer
Define routes mapping paths to components, such as `{ path: 'users/:id', component: UserDetail }`, provide them with `provideRouter(routes)`, and place `<router-outlet>` where routed components render. Navigate with `routerLink` or the `Router` service.

## Question 013

### Question
How do you read route parameters?

### Answer
Inject `ActivatedRoute` and read `paramMap` as an observable or snapshot, or enable `withComponentInputBinding()` so route parameters bind directly to component inputs with matching names.

## Question 014

### Question
What are pipes?

### Answer
Functions used in templates to transform display values, such as `{{ price | currency:'EUR' }}`, `date`, `uppercase`, and `async`. Custom pipes implement `PipeTransform`. Pure pipes recompute only when inputs change, making them efficient.

## Question 015

### Question
How do you make HTTP requests in Angular?

### Answer
Provide `provideHttpClient()` and inject `HttpClient`. Methods like `get<User[]>(url)` return observables that execute when subscribed. Use the `async` pipe or convert to signals with `toSignal` to display results.

## Question 016

### Question
What is RxJS, and why does Angular use it?

### Answer
A library for reactive programming with observables, which represent streams of values over time. Angular uses it for HTTP, router events, and forms. Operators like `map`, `filter`, `switchMap`, and `debounceTime` compose asynchronous logic.

## Question 017

### Question
What does the `async` pipe do?

### Answer
It subscribes to an observable or promise in the template, displays the latest value, and unsubscribes automatically when the component is destroyed, preventing memory leaks from manual subscriptions.

## Question 018

### Question
What are signals in Angular?

### Answer
Reactive values created with `signal()`, read by calling them like `count()`, and updated with `set` or `update`. `computed()` derives values, and `effect()` runs side effects. Signals let Angular update only the affected parts of the view.

## Question 019

### Question
What are the two approaches to forms in Angular?

### Answer
Template-driven forms use `ngModel` in templates and suit simple forms. Reactive forms build `FormGroup` and `FormControl` objects in the component, giving explicit control, typed values, and easier testing. Reactive forms are preferred for complex forms.

## Question 020

### Question
How do you add validation to a reactive form?

### Answer
Pass validators when creating controls, such as `new FormControl('', [Validators.required, Validators.email])`. Check `control.invalid` and `control.errors` in templates to show messages, and display errors after the field is touched or the form is submitted.

## Question 021

### Question
How is component styling scoped in Angular?

### Answer
By default, view encapsulation emulates shadow DOM by adding unique attributes to elements and styles, so component styles do not leak out. Global styles go in `styles.css`. `:host` styles the component's host element.

## Question 022

### Question
How do you display a list efficiently in a template?

### Answer
Use `@for (user of users(); track user.id) { ... }` with a stable unique key so Angular reuses existing DOM nodes when the list changes. `@empty` displays content when the list is empty.

## Question 023

### Question
What is content projection?

### Answer
Passing markup from a parent into a child component's template using `<ng-content>`. Named slots use `<ng-content select="[header]">`. It allows building reusable wrappers like cards and dialogs.

## Question 024

### Question
How do you test an Angular component?

### Answer
Use `TestBed` to configure a testing module, create the component with `TestBed.createComponent`, set inputs, trigger change detection, and query the DOM. Angular now supports Vitest and Jest runners in addition to the classic Karma and Jasmine setup.

## Question 025

### Question
How do you keep an Angular application up to date?

### Answer
Run `ng update @angular/core @angular/cli` one major version at a time, following the Angular update guide. The CLI applies automated migrations. Angular releases a major version roughly every six months.
