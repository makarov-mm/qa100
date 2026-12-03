# JavaScript JuniorPlus Interview Questions

Understand the event loop, prototypes, and asynchronous patterns, and avoid common runtime pitfalls.

## Question 001

### Question
How does the JavaScript event loop work?

### Answer
JavaScript runs on one main thread with a call stack. When the stack empties, the event loop runs all queued microtasks, such as promise callbacks, then takes the next macrotask, such as a timer or I/O callback. Long synchronous code blocks everything, including rendering in browsers.

## Question 002

### Question
In what order does this code log: `setTimeout(() => log(1)); Promise.resolve().then(() => log(2)); log(3);`?

### Answer
`3`, `2`, `1`. Synchronous code runs first, then the microtask queue with the promise callback, and finally the timer macrotask, even with a delay of 0.

## Question 003

### Question
How does prototypal inheritance work?

### Answer
Each object has an internal link to a prototype object. Property lookups walk this chain until found or reaching `null`. Classes are syntax over this mechanism: methods defined in a class live on `ClassName.prototype` and are shared by instances.

## Question 004

### Question
What do JavaScript classes add, and what are private fields?

### Answer
Classes provide clearer syntax for constructors, methods, inheritance with `extends` and `super`, static members, getters and setters. Private fields with `#name` are truly inaccessible outside the class body, unlike the older underscore convention.

## Question 005

### Question
How do `Promise.all`, `allSettled`, `race`, and `any` differ?

### Answer
`all` resolves when all succeed and rejects on the first failure. `allSettled` waits for all and reports each outcome. `race` settles with the first settled promise. `any` resolves with the first success and rejects only if all fail.

## Question 006

### Question
How do you run asynchronous operations in parallel with `await`?

### Answer
Start them first and then await together: `const [a, b] = await Promise.all([getA(), getB()]);`. Awaiting each call sequentially makes the total time the sum of both durations.

## Question 007

### Question
What happens to an unhandled promise rejection?

### Answer
Browsers report it in the console and fire an `unhandledrejection` event. Node.js terminates the process by default since version 15. Always return or await promises and attach error handling, especially in fire-and-forget code.

## Question 008

### Question
What is the difference between shallow and deep copies?

### Answer
A shallow copy, made with spread or `Object.assign`, copies top-level properties but shares nested objects. `structuredClone(obj)` creates a deep copy, handling dates, maps, and cycles, but not functions or DOM nodes. `JSON.parse(JSON.stringify(x))` loses many types.

## Question 009

### Question
What are `Map` and `Set`, and when are they better than objects and arrays?

### Answer
`Map` allows keys of any type, preserves insertion order, and has a `size`. Objects have string or symbol keys and inherited prototype properties. `Set` stores unique values with fast `has` checks, better than `array.includes` for large collections.

## Question 010

### Question
What are `WeakMap` and `WeakRef` used for?

### Answer
`WeakMap` keys are held weakly, so entries disappear when the key object is garbage collected; this suits attaching metadata to objects without leaks. `WeakRef` holds a weak reference to an object. Their behavior depends on GC timing, so avoid relying on exact cleanup.

## Question 011

### Question
What are debouncing and throttling?

### Answer
Debouncing delays a function until events stop for a period, such as search after the user stops typing. Throttling limits execution to at most once per interval, such as handling scroll events. Both reduce expensive work from high-frequency events.

## Question 012

### Question
What is strict mode?

### Answer
Enabled with `"use strict"` or automatically in modules and classes, it turns silent errors into exceptions, such as assigning to undeclared variables, sets `this` to `undefined` in plain function calls, and forbids some confusing syntax.

## Question 013

### Question
How do generators work?

### Answer
A `function*` returns an iterator; each `yield` pauses execution and produces a value until `next()` is called again. Generators create lazy sequences and custom iterables. Async generators with `for await...of` consume streams of asynchronous data.

## Question 014

### Question
What makes an object iterable?

### Answer
It implements `[Symbol.iterator]()` returning an iterator with a `next()` method that returns `{ value, done }`. Arrays, strings, maps, and sets are iterable, so they work with `for...of`, spread, and destructuring.

## Question 015

### Question
What is the difference between `for...in` and `for...of`?

### Answer
`for...in` iterates enumerable property keys, including inherited ones, and is meant for objects. `for...of` iterates values of iterables like arrays, strings, and maps. Using `for...in` on arrays gives string indexes and can include unexpected properties.

## Question 016

### Question
How do you handle errors in asynchronous code?

### Answer
Use `try`/`catch` around `await`, or `.catch()` on promise chains. Errors thrown inside callbacks of APIs like `setTimeout` are not caught by an outer `try`. Create custom error classes extending `Error` and use the `cause` option to keep the original error.

## Question 017

### Question
What is CORS from a front-end developer's point of view?

### Answer
Browsers block reading responses from another origin unless the server sends headers like `Access-Control-Allow-Origin`. It is configured on the server, not fixed in front-end code. Preflight `OPTIONS` requests precede requests with custom headers or methods.

## Question 018

### Question
How do `localStorage`, `sessionStorage`, and cookies differ?

### Answer
`localStorage` persists per origin until cleared, `sessionStorage` lasts for a tab session, and both are synchronous and readable by any script on the page. Cookies are sent with requests and can be `HttpOnly` so scripts cannot read them, which is safer for session tokens.

## Question 019

### Question
What is XSS in front-end code, and how do you prevent it?

### Answer
Cross-site scripting happens when untrusted data is inserted as HTML, letting attackers run scripts. Use `textContent` instead of `innerHTML`, rely on framework escaping, sanitize HTML with libraries like DOMPurify when it is truly needed, and add a Content Security Policy.

## Question 020

### Question
What are web workers?

### Answer
Background threads in the browser that run scripts without blocking the UI thread. They communicate with the main thread through `postMessage`, cannot access the DOM, and suit CPU-heavy tasks like parsing or image processing.

## Question 021

### Question
What is the difference between CommonJS and ES modules in Node.js?

### Answer
CommonJS uses `require` and `module.exports`, loads synchronously, and is Node's historical format. ES modules use `import`/`export`, support top-level `await`, and allow static analysis for tree-shaking. Interop has rules: CommonJS cannot synchronously `require` ESM in older Node versions.

## Question 022

### Question
What are bundlers and build tools for?

### Answer
Tools like Vite, webpack, esbuild, and Rollup combine modules into optimized files, transpile modern syntax, process CSS and assets, and enable tree-shaking and code splitting. In development they provide fast reloads with hot module replacement.

## Question 023

### Question
How do you avoid memory leaks in browser applications?

### Answer
Remove event listeners and timers when components unmount, avoid keeping references to detached DOM nodes, bound caches, and close subscriptions and WebSockets. Find leaks with the browser's memory profiler by comparing heap snapshots.

## Question 024

### Question
What is TypeScript, and why do teams adopt it?

### Answer
A typed superset of JavaScript that compiles to JavaScript. Static types catch errors early, improve editor autocompletion and refactoring, and document APIs. Types are erased at runtime, so validating external data still requires runtime checks.

## Question 025

### Question
How do you write tests for JavaScript code?

### Answer
Use a test runner such as Vitest or Jest for unit tests, Testing Library for components, and Playwright or Cypress for end-to-end tests. Mock network calls with tools like MSW, and use fake timers to test time-dependent code.
