# TypeScript — JuniorPlus

## Question 001

### Question
How does a discriminated union help represent a loading screen?

### Answer
Give each variant a literal status such as loading, ready, or failed. Checking that field narrows which data or error properties are available.

## Question 002

### Question
How do you get exhaustive checks on a union?

### Answer
Switch on the discriminant and add a default branch assigning the value to a `never` variable or calling an `assertNever(value: never)` function. Adding a new variant then produces a compile error wherever it is not handled.

## Question 003

### Question
What are generic constraints?

### Answer
`extends` limits what types a generic accepts, such as `function byId<T extends { id: string }>(items: T[], id: string)`. Inside the function, you can use members guaranteed by the constraint.

## Question 004

### Question
What does `keyof` do?

### Answer
It produces a union of property names of a type: `keyof User` might be `"id" | "name"`. Combined with generics, `function get<T, K extends keyof T>(obj: T, key: K): T[K]` gives type-safe property access.

## Question 005

### Question
What are indexed access types?

### Answer
`T[K]` gets the type of a property: `User["address"]` or `Order["items"][number]` for an array element type. They keep derived types in sync with source definitions.

## Question 006

### Question
What are type guards?

### Answer
Functions returning a type predicate like `value is User`, which narrow types when they return true. They encapsulate runtime checks, for example validating that an object has required fields.

## Question 007

### Question
How do mapped types work?

### Answer
They create new types by transforming each property: `{ [K in keyof T]?: T[K] }` is how `Partial` works. Modifiers like `readonly` and `-?` add or remove qualifiers, and `as` clauses rename keys.

## Question 008

### Question
What is the difference between structural and nominal typing?

### Answer
TypeScript is structural: types are compatible if their shapes match, regardless of names. Two types `UserId` and `OrderId` defined as `string` are interchangeable. Branded types simulate nominal typing when needed.

## Question 009

### Question
What are branded types?

### Answer
Types like `type UserId = string & { readonly __brand: "UserId" }` that prevent mixing values with the same underlying type. Values are created through validating functions, so an `OrderId` cannot be passed where a `UserId` is expected.

## Question 010

### Question
How does `satisfies` differ from a type annotation?

### Answer
`const config = { port: 8080 } satisfies Config` checks the value against `Config` while preserving the narrower inferred type. An annotation would widen the variable to `Config` and lose literal information.

## Question 011

### Question
How do you type React or Angular component inputs safely?

### Answer
Define props or input types explicitly, use union literal types for variants, avoid `any` for callback parameters, and derive types from shared API models. For events, use the framework's typed event objects.

## Question 012

### Question
How do you model API responses with types?

### Answer
Define types for transport DTOs, validate responses at runtime, and map them to domain types if they differ. Generate types from OpenAPI specifications to keep clients in sync with the backend.

## Question 013

### Question
What is a discriminated union for errors versus exceptions?

### Answer
A result type like `{ ok: true; value: T } | { ok: false; error: E }` makes failures explicit in return types, forcing callers to handle them. Exceptions are untyped in TypeScript, so explicit results improve safety for expected failures.

## Question 014

### Question
How do overloads work?

### Answer
You declare multiple call signatures above a single implementation signature. Callers see only the overloads. Often union types or generics express the same behavior more simply.

## Question 015

### Question
What are the module resolution settings, and why do they matter?

### Answer
`module` and `moduleResolution` determine how imports are interpreted. `nodenext` follows Node.js ESM and CommonJS rules, including file extensions; `bundler` matches bundler behavior. Wrong settings cause type checks to pass while runtime imports fail.

## Question 016

### Question
How do you configure path aliases safely?

### Answer
`paths` in `tsconfig.json` lets you import `@app/utils`, but the runtime or bundler must use the same mapping. Keep aliases consistent across TypeScript, the bundler, and test runner configuration.

## Question 017

### Question
What does `noUncheckedIndexedAccess` change?

### Answer
Array and index signature accesses include `undefined` in their type, so `items[0]` is `Item | undefined`. It prevents a common class of runtime errors at the cost of more checks.

## Question 018

### Question
How do you type event emitters or callbacks generically?

### Answer
Use a map type of event names to payloads and generic methods: `on<K extends keyof Events>(name: K, handler: (payload: Events[K]) => void)`. This keeps event names and payloads consistent.

## Question 019

### Question
What are template literal types?

### Answer
Types built from string templates, such as `` `on${Capitalize<EventName>}` `` producing `"onClick" | "onHover"`. They model naming conventions and string formats precisely.

## Question 020

### Question
How do you handle `this` types in TypeScript?

### Answer
Arrow functions capture `this` lexically. Methods can declare `this` parameters to enforce context, and returning `this` enables fluent subclass-aware APIs.

## Question 021

### Question
How do you test TypeScript code?

### Answer
Use Vitest or Jest with TypeScript support for runtime tests, and type-level tests with tools like `expectTypeOf` or `tsd` for library types. Run `tsc --noEmit` in CI because many test runners skip type checking.

## Question 022

### Question
What are common causes of slow type checking?

### Answer
Huge union types, deeply recursive conditional types, large generated declaration files, and many files in one project. Use project references, simplify complex types, and check with `--extendedDiagnostics`.

## Question 023

### Question
How do you share types between frontend and backend?

### Answer
Put shared types in a package in a monorepo, generate them from schemas like OpenAPI or Zod, or use end-to-end typed RPC such as tRPC. Still validate at runtime at the network boundary.

## Question 024

### Question
What is declaration merging?

### Answer
Multiple declarations with the same name combine, for example interfaces with the same name merge their members. It is used to augment library types, such as adding properties to `Window` or Express's `Request`.

## Question 025

### Question
How do you migrate JavaScript files to TypeScript gradually?

### Answer
Enable `allowJs` and `checkJs` optionally, rename files one by one starting with leaves, add types to boundaries first, and increase strictness over time. JSDoc annotations can add types before renaming files.
