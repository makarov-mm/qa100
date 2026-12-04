# TypeScript — Junior

## Question 001

### Question
What does an optional property mean when reading an object?

### Answer
The property can be absent, so with strict null checks a read may produce undefined. Check the value before calling methods on it.

## Question 002

### Question
What is TypeScript?

### Answer
A typed superset of JavaScript that adds static types checked at compile time. The compiler emits plain JavaScript with types removed. It catches errors early, improves editor tooling, and documents intent.

## Question 003

### Question
What does `strict` mode enable in `tsconfig.json`?

### Answer
A group of checks including `strictNullChecks`, `noImplicitAny`, `strictFunctionTypes`, and others. With strict null checks, `null` and `undefined` must be handled explicitly. New projects should enable `strict`.

## Question 004

### Question
What is the difference between `interface` and `type`?

### Answer
Both describe object shapes. Interfaces can be extended and merged through declaration merging. Type aliases can also represent unions, intersections, tuples, and mapped types. Many teams use interfaces for object contracts and types for everything else.

## Question 005

### Question
What are union types?

### Answer
A value that may be one of several types, such as `string | number` or `"asc" | "desc"`. You narrow the type with checks like `typeof`, `in`, or equality before using type-specific members.

## Question 006

### Question
What is type narrowing?

### Answer
The compiler refines a type within a branch based on checks. After `if (typeof value === "string")`, `value` is `string` inside the block. Truthiness checks, `instanceof`, and discriminant fields also narrow types.

## Question 007

### Question
What is the difference between `any` and `unknown`?

### Answer
`any` disables type checking for the value and spreads unsafety. `unknown` accepts any value but forces you to narrow it before use. Use `unknown` for untrusted data such as parsed JSON.

## Question 008

### Question
What is type inference?

### Answer
TypeScript deduces types from initializers and return values, so `const count = 0` is `number`. Annotate function parameters and public return types; let inference handle local variables.

## Question 009

### Question
What are literal types?

### Answer
Types representing exact values, like `"loading"` or `42`. Combined with unions they model fixed sets of options, such as `type Theme = "light" | "dark"`, which is often preferable to enums.

## Question 010

### Question
How do you type function parameters and return values?

### Answer
`function area(width: number, height: number): number { ... }`. Optional parameters use `?`, default values infer their type, and rest parameters use `...values: number[]`.

## Question 011

### Question
What does `readonly` do?

### Answer
It prevents reassignment of a property or array elements at compile time, as in `readonly id: string` or `readonly string[]`. It does not freeze objects at runtime.

## Question 012

### Question
What are generics?

### Answer
Type parameters that make functions and types reusable while preserving specific types: `function first<T>(items: T[]): T | undefined`. Calling with `string[]` returns `string | undefined`.

## Question 013

### Question
What are optional chaining and nullish coalescing in TypeScript?

### Answer
`user?.address?.city` stops at `null` or `undefined`, and `value ?? defaultValue` falls back only for nullish values. TypeScript understands both and narrows types accordingly.

## Question 014

### Question
What is the non-null assertion operator, and why be careful with it?

### Answer
`value!` tells the compiler a value is not null or undefined without checking. If you are wrong, the code fails at runtime. Prefer explicit checks or better types.

## Question 015

### Question
What are enums, and what are alternatives?

### Answer
Enums create named constants and generate runtime objects. Union types of string literals or `as const` objects are often preferred because they are simpler and erase completely. `const enum` has pitfalls with some build tools.

## Question 016

### Question
How do you type arrays and tuples?

### Answer
Arrays use `number[]` or `Array<number>`. Tuples have fixed positions and types, like `[number, number]` for a coordinate. Named tuple elements such as `[x: number, y: number]` improve readability.

## Question 017

### Question
What is a type assertion?

### Answer
`value as Type` tells the compiler to treat a value as a type without runtime checks. Use it sparingly, for example with DOM elements, because incorrect assertions hide bugs.

## Question 018

### Question
How do you describe objects with dynamic keys?

### Answer
Use index signatures like `{ [key: string]: number }` or `Record<string, number>`. Enable `noUncheckedIndexedAccess` so lookups include `undefined` and force checks for missing keys.

## Question 019

### Question
What are utility types?

### Answer
Built-in generic helpers such as `Partial<T>`, `Required<T>`, `Pick<T, K>`, `Omit<T, K>`, `Record<K, V>`, `ReturnType<F>`, and `Awaited<T>`. They derive related types without duplication.

## Question 020

### Question
How are classes typed in TypeScript?

### Answer
Classes declare typed properties and methods, access modifiers `public`, `private`, and `protected`, and can implement interfaces. JavaScript `#private` fields are enforced at runtime, while `private` is only a compile-time check.

## Question 021

### Question
How do you compile TypeScript?

### Answer
Run `tsc` using settings in `tsconfig.json`, or use bundlers and runtimes that strip types, such as Vite, esbuild, or Node.js type stripping. Often `tsc --noEmit` runs only for type checking while another tool produces JavaScript.

## Question 022

### Question
What is a declaration file?

### Answer
A `.d.ts` file describing types of JavaScript code without implementations. Libraries ship them, and DefinitelyTyped provides `@types/*` packages for untyped libraries.

## Question 023

### Question
How do you type asynchronous functions?

### Answer
An `async` function returns `Promise<T>`, such as `async function load(): Promise<User[]>`. Use `Awaited<T>` to extract resolved types. Errors in promises are untyped, so catch clauses receive `unknown` with strict settings.

## Question 024

### Question
What is the `never` type?

### Answer
A type with no values, returned by functions that always throw and produced by exhausted narrowing. Assigning a value to `never` in a `default` branch makes the compiler report unhandled union members.

## Question 025

### Question
What does `as const` do?

### Answer
It infers the narrowest literal types and makes properties readonly: `const directions = ["up", "down"] as const` has type `readonly ["up", "down"]`. Combined with `typeof` it derives unions from data.
