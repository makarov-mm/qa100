# JavaScript Junior Interview Questions

Explain JavaScript's types, scope, and functions, and write correct code for the browser and Node.js.

## Question 001

### Question
Where does JavaScript run?

### Answer
In browsers, where it manipulates pages through the DOM, and on servers and tools through runtimes like Node.js, Deno, and Bun. The language core is standardized as ECMAScript; environment APIs such as `document` or `fs` come from the host.

## Question 002

### Question
What is the difference between `var`, `let`, and `const`?

### Answer
`var` is function-scoped and hoisted with value `undefined`. `let` and `const` are block-scoped and in the temporal dead zone until their declaration runs. `const` prevents reassignment of the binding, but an object it refers to can still be mutated. Prefer `const`, then `let`.

## Question 003

### Question
What are JavaScript's primitive types?

### Answer
`string`, `number`, `bigint`, `boolean`, `undefined`, `null`, and `symbol`. Everything else, including arrays and functions, is an object. Primitives are immutable and compared by value.

## Question 004

### Question
What is the difference between `null` and `undefined`?

### Answer
`undefined` means a value was not assigned, such as a missing property or parameter. `null` is an intentional empty value set by the programmer. `typeof null` returns `"object"` due to a historical bug.

## Question 005

### Question
What is the difference between `==` and `===`?

### Answer
`===` compares without type conversion. `==` applies coercion rules, so `0 == ""` and `null == undefined` are true. Use `===` by default; `value == null` is sometimes used intentionally to check for both `null` and `undefined`.

## Question 006

### Question
What are truthy and falsy values?

### Answer
Falsy values are `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, and `NaN`; everything else is truthy, including `"0"`, `[]`, and `{}`. Checks like `if (count)` therefore treat 0 as missing, which may be a bug.

## Question 007

### Question
What do `??` and `?.` do?

### Answer
Nullish coalescing `a ?? b` returns `b` only when `a` is `null` or `undefined`, unlike `||`, which also replaces `0` and `""`. Optional chaining `user?.address?.city` returns `undefined` instead of throwing when part of the chain is nullish.

## Question 008

### Question
What is hoisting?

### Answer
Declarations are processed before code runs. Function declarations are hoisted with their bodies and can be called before they appear. `var` declarations are hoisted as `undefined`. `let`, `const`, and classes are hoisted but cannot be accessed before declaration.

## Question 009

### Question
What is a closure?

### Answer
A function that remembers variables from the scope where it was created, even after that scope finished. `function counter() { let n = 0; return () => ++n; }` returns a function that keeps its own `n`. Closures enable private state and callbacks.

## Question 010

### Question
How do arrow functions differ from regular functions?

### Answer
Arrow functions do not have their own `this`, `arguments`, or `prototype`, and cannot be used as constructors. They capture `this` from the surrounding scope, which suits callbacks. Use regular functions or methods when you need dynamic `this`.

## Question 011

### Question
How is `this` determined in JavaScript?

### Answer
For regular functions, by how they are called: `obj.method()` sets `this` to `obj`, a plain call sets it to `undefined` in strict mode, `new` sets it to the new object, and `call`, `apply`, or `bind` set it explicitly. Arrow functions use the enclosing `this`.

## Question 012

### Question
What are common array methods for transforming data?

### Answer
`map` transforms each element, `filter` keeps matching elements, `reduce` accumulates a value, `find` returns the first match, `some` and `every` test conditions, and `includes` checks membership. They return new arrays or values and do not mutate the original, unlike `sort`, `push`, and `splice`.

## Question 013

### Question
Why does `[10, 1, 2].sort()` return `[1, 10, 2]`?

### Answer
Without a comparator, `sort` converts elements to strings and compares them lexicographically. Use `arr.sort((a, b) => a - b)` for numbers. `toSorted` returns a sorted copy without mutating the original.

## Question 014

### Question
What are template literals?

### Answer
Strings delimited by backticks that support interpolation with `${expression}` and multiple lines. Tagged templates pass the parts to a function, used by libraries for safe HTML or SQL building.

## Question 015

### Question
What do destructuring and spread syntax do?

### Answer
Destructuring extracts values: `const { name, age = 0 } = user;` or `const [first, ...rest] = list;`. Spread copies elements or properties: `[...a, ...b]` or `{ ...defaults, ...options }`. Spread creates shallow copies only.

## Question 016

### Question
What is the DOM?

### Answer
The Document Object Model is the browser's object representation of an HTML page. JavaScript can query elements with `document.querySelector`, change content, attributes, and styles, and react to events. Frequent DOM changes are costly, so batch updates.

## Question 017

### Question
How do you handle events in the browser?

### Answer
Attach handlers with `element.addEventListener("click", handler)`. The handler receives an event object with details like `target`. Call `preventDefault()` to stop default behavior such as form submission, and remove listeners when no longer needed.

## Question 018

### Question
What is event delegation?

### Answer
Attaching one listener to a parent element and using `event.target` to handle events from its children, thanks to event bubbling. It works for dynamically added elements and reduces the number of listeners, for example on a long list.

## Question 019

### Question
What is a Promise?

### Answer
An object representing the eventual result of an asynchronous operation: pending, fulfilled, or rejected. Chain handlers with `then`, `catch`, and `finally`. Promises replaced deeply nested callbacks for asynchronous code.

## Question 020

### Question
What do `async` and `await` do?

### Answer
An `async` function always returns a promise. Inside it, `await` pauses the function until a promise settles, letting asynchronous code read sequentially. Handle errors with `try`/`catch`. `await` does not block the thread; other code runs meanwhile.

## Question 021

### Question
How do you fetch data from an API in the browser?

### Answer
Use `fetch(url)`, which returns a promise for a `Response`. Check `response.ok`, because HTTP errors like 404 do not reject the promise, then parse with `await response.json()`. Use `AbortController` to cancel requests.

## Question 022

### Question
What is JSON, and how do you convert to and from it?

### Answer
JavaScript Object Notation is a text format for data. `JSON.stringify(obj)` serializes and `JSON.parse(text)` deserializes. Functions, `undefined`, and symbols are dropped, `Date` becomes a string, and `BigInt` throws without custom handling.

## Question 023

### Question
What are ES modules?

### Answer
The standard module system using `export` and `import`. Modules have their own scope, run in strict mode, and are loaded once. In browsers, use `<script type="module">`; in Node.js, use `.mjs` files or `"type": "module"` in `package.json`.

## Question 024

### Question
What is npm?

### Answer
The package manager and registry for JavaScript. `package.json` lists dependencies and scripts, and the lock file pins exact versions for reproducible installs. Use `npm ci` in CI. Alternatives include pnpm and Yarn.

## Question 025

### Question
Why is `0.1 + 0.2 !== 0.3` in JavaScript?

### Answer
Numbers are IEEE 754 double-precision floats, which cannot represent 0.1 or 0.2 exactly, so the sum is `0.30000000000000004`. Compare with a tolerance like `Number.EPSILON` scaled to the values, and use integer cents or a decimal library for money.
