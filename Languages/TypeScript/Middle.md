# TypeScript — Middle

## Question 001

### Question
Why validate JSON even if a TypeScript interface describes the response?

### Answer
Interfaces disappear at runtime. Parse the response as unknown and validate required fields before using it as a typed domain object.

## Question 002

### Question
What are conditional types?

### Answer
Types that choose a result based on a condition: `T extends string ? "text" : "other"`. Distributed over unions, they transform each member. Built-ins like `Exclude`, `Extract`, and `NonNullable` are conditional types.

## Question 003

### Question
What does `infer` do in conditional types?

### Answer
It captures part of a type during matching, as in `type ElementType<T> = T extends (infer U)[] ? U : never`. `ReturnType` and `Parameters` are implemented this way.

## Question 004

### Question
What is variance, and how does TypeScript handle function parameter types?

### Answer
Variance describes how subtyping of components affects subtyping of composite types. With `strictFunctionTypes`, function type parameters are checked contravariantly, but method syntax is checked bivariantly for compatibility. Variance annotations `in` and `out` can be declared on generic parameters.

## Question 005

### Question
How do you validate external data and derive types from it?

### Answer
Define schemas with Zod, Valibot, or ArkType and infer TypeScript types with `z.infer<typeof Schema>`. Parsing returns typed data or errors, so the schema is the single source of truth for both runtime validation and static types.

## Question 006

### Question
How do project references help large codebases?

### Answer
They split a codebase into TypeScript projects with explicit dependencies, enabling incremental builds with `tsc --build`, faster editor performance, and enforced boundaries between packages.

## Question 007

### Question
How should a library publish types?

### Answer
Ship `.d.ts` files generated from source, set `types` and `exports` conditions in `package.json` for ESM and CommonJS, avoid exposing internal types, and test types against supported TypeScript versions.

## Question 008

### Question
How do you type higher-order functions and decorators?

### Answer
Use generics over parameter and return types: `function withRetry<A extends unknown[], R>(fn: (...args: A) => Promise<R>): (...args: A) => Promise<R>`. Variadic tuple types preserve argument lists exactly.

## Question 009

### Question
What are variadic tuple types?

### Answer
Tuples with generic spreads like `[...T, number]`, enabling precise typing of functions that prepend or append arguments, such as `bind` or pipeline utilities.

## Question 010

### Question
How do you avoid type-level complexity becoming unmaintainable?

### Answer
Prefer simple, explicit types over clever generic gymnastics, document advanced types, test them, and stop when types become harder to read than the runtime code. Overly complex types slow the compiler and confuse colleagues.

## Question 011

### Question
How does TypeScript treat `enum` at runtime, and why does it matter for bundling?

### Answer
Regular enums compile to objects, often with reverse mappings for numeric enums, and may not tree-shake well. `const enum` inlines values but breaks with isolated module compilation used by many tools. The `erasableSyntaxOnly` option flags such non-erasable constructs.

## Question 012

### Question
What does `isolatedModules` require?

### Answer
Each file must be compilable on its own, as required by tools like esbuild and Babel. Type-only re-exports must use `export type`, and features needing cross-file type information, like `const enum` across files, are disallowed.

## Question 013

### Question
What is `verbatimModuleSyntax`?

### Answer
An option requiring `import type` for type-only imports and preserving other imports as written. It makes emitted JavaScript predictable for ESM and avoids accidental runtime imports of type-only modules.

## Question 014

### Question
How do you model state machines with types?

### Answer
Represent each state as a union member with its own data, and write transition functions accepting specific states and returning the allowed next states. Invalid transitions become compile errors, and UI code can narrow on the state.

## Question 015

### Question
How do you type a generic repository or API client?

### Answer
Parameterize by entity type and key type, map endpoint names to request and response types in a type map, and derive method signatures from it. Generated clients from OpenAPI often provide this automatically.

## Question 016

### Question
How do you handle errors in typed async code?

### Answer
Catch blocks receive `unknown`, so narrow with `instanceof Error` or custom guards. For expected failures, use result types. Ensure promise rejections are handled and wrap third-party errors into domain errors.

## Question 017

### Question
How do you use TypeScript with Node.js effectively?

### Answer
Configure `module: nodenext`, use ESM with explicit extensions, run with a type-stripping runtime or a build step, type environment variables through validated configuration, and use `@types/node` matching your Node version.

## Question 018

### Question
What is the difference between `unknown[]` and `any[]` in function parameters?

### Answer
`unknown[]` accepts any array but requires narrowing before using elements, preserving safety. `any[]` allows unsafe operations on elements. Generic parameters such as `T[]` are often better because they keep element types.

## Question 019

### Question
How do you type deeply readonly data?

### Answer
Write a recursive mapped type such as `DeepReadonly<T>` or use library helpers, and pair it with `as const` for literal data. Remember that readonly is compile-time only; use `Object.freeze` for runtime immutability.

## Question 020

### Question
How do you keep frontend and backend types consistent during API evolution?

### Answer
Generate client types from the API schema in CI, fail builds when the schema changes incompatibly, version APIs, and validate responses at runtime. Shared type packages need versioning like any other dependency.

## Question 021

### Question
How do you improve editor performance in large TypeScript projects?

### Answer
Split projects with references, exclude build outputs and large generated files, avoid huge barrel files that re-export everything, simplify heavy types, and keep dependencies' declaration files lean.

## Question 022

### Question
Why are barrel files sometimes harmful?

### Answer
Index files re-exporting many modules make imports convenient but can create circular dependencies, slow type checking and bundling, and defeat tree-shaking in some setups. Import from specific modules in large codebases.

## Question 023

### Question
How do you type environment-specific globals and third-party augmentation?

### Answer
Use `declare global` in a `.d.ts` file to add global variables, and module augmentation with `declare module "library"` to extend library types. Keep augmentations in one place and include them in `tsconfig`.

## Question 024

### Question
What are assertion functions?

### Answer
Functions with return type `asserts value is T` or `asserts condition` that throw if a check fails and narrow types afterwards, such as `assertIsDefined(user)`. They combine runtime checks with static narrowing.

## Question 025

### Question
How do you test complex types?

### Answer
Use type-level assertions such as `expectTypeOf<Result>().toEqualTypeOf<Expected>()` in Vitest, or `@ts-expect-error` comments to assert that invalid usage fails to compile. Run these tests in CI with type checking enabled.
