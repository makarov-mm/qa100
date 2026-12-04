# TypeScript — Senior

## Question 001

### Question
How would you migrate a shared API type without breaking all frontend clients at once?

### Answer
Introduce a compatible representation, validate both versions at the boundary, and migrate callers before removing the old shape. Check runtime fixtures as well as compiler errors.

## Question 002

### Question
How do you set TypeScript standards for a large organization?

### Answer
Share a base `tsconfig` with `strict` and additional safety flags, a common ESLint configuration with typed rules, guidelines on `any`, assertions, and enums, and conventions for API types and validation. Review exceptions rather than allowing silent drift.

## Question 003

### Question
How do you handle a TypeScript compiler upgrade across many packages?

### Answer
Upgrade in a branch with all packages, review new errors which often reveal real bugs, fix or temporarily suppress with tracked comments, update tooling like ESLint and bundlers, and release together. Avoid lagging many versions behind.

## Question 004

### Question
What does the move to a native TypeScript compiler mean for teams?

### Answer
Microsoft is porting the compiler to Go for much faster type checking and editor responsiveness, with TypeScript 7 planned as the native version. Teams should keep configurations standard, remove deprecated options, and test early previews to ease migration.

## Question 005

### Question
How do you design type-safe boundaries in a distributed system?

### Answer
Define contracts in a schema language like OpenAPI, protobuf, or JSON Schema, generate types for every consumer, validate at runtime at each boundary, version contracts, and test compatibility in CI. Shared TypeScript types alone cannot protect against other languages or old clients.

## Question 006

### Question
How do you decide between end-to-end typed RPC and schema-first APIs?

### Answer
tRPC-style end-to-end typing is fast for TypeScript-only stacks with one team. Schema-first APIs serve multiple languages, external consumers, and independent deployment. Choose based on who consumes the API and how it evolves.

## Question 007

### Question
How do you prevent `any` from spreading in a codebase?

### Answer
Enable `noImplicitAny`, lint against explicit `any` and unsafe operations with typed ESLint rules, type third-party boundaries with `unknown` plus validation, and track remaining `any` usage as a metric.

## Question 008

### Question
How do you structure a TypeScript monorepo?

### Answer
Use workspaces with packages for domains and shared libraries, project references or a build tool like Nx or Turborepo, consistent `tsconfig` inheritance, enforced dependency boundaries, and internal packages consumed from source to avoid build steps where possible.

## Question 009

### Question
How do you publish a dual ESM and CommonJS library in TypeScript?

### Answer
Build both outputs or prefer ESM-only if consumers allow, configure `exports` with `import` and `require` conditions and separate type declarations, test both resolution modes with tools like arethetypeswrong, and avoid the dual package hazard of duplicated state.

## Question 010

### Question
How do you balance type safety with developer productivity?

### Answer
Make types precise at public interfaces and data boundaries where errors are costly, keep internal code simple, avoid excessive generic abstractions, and invest in generated types from schemas. Types should reduce bugs, not become a separate puzzle.

## Question 011

### Question
How do you migrate shared API types without breaking clients?

### Answer
Add new fields as optional, support both representations during a transition, version types and endpoints, use deprecation annotations with timelines, and verify both versions with runtime fixtures and contract tests before removing old shapes.

## Question 012

### Question
How do you approach runtime performance concerns specific to TypeScript projects?

### Answer
TypeScript itself has no runtime cost, but emitted code matters: target modern ECMAScript versions to avoid heavy downleveling, avoid enum and namespace patterns that hinder tree-shaking, and watch bundle size of validation libraries.

## Question 013

### Question
How do you enforce architectural boundaries in TypeScript?

### Answer
Use lint rules restricting imports between layers or packages, package `exports` to hide internals, project references, and tools like dependency-cruiser to detect cycles and forbidden dependencies in CI.

## Question 014

### Question
How do you type configuration and feature flags safely?

### Answer
Validate configuration at startup with schemas producing typed objects, fail fast on invalid values, define flag names and value types in one map, and avoid reading raw environment variables throughout the code.

## Question 015

### Question
How do you handle type safety with ORMs and databases?

### Answer
Use tools that generate types from the schema or define schema in TypeScript, such as Prisma, Drizzle, or Kysely. Keep migrations and generated types in sync in CI, and map database rows to domain types where they differ.

## Question 016

### Question
How do you review TypeScript code effectively?

### Answer
Check that types model the domain accurately, avoid unsafe assertions and `any`, ensure runtime validation at boundaries, prefer readable types, verify exhaustive handling of unions, and ensure tests cover runtime behavior that types cannot guarantee.

## Question 017

### Question
What are the limits of TypeScript's type system for correctness?

### Answer
It is intentionally unsound in places, such as array covariance, bivariant methods, and assertions. Types are erased at runtime, so external data, `JSON.parse`, and third-party JavaScript can violate them. Tests and validation remain necessary.

## Question 018

### Question
How do you introduce TypeScript into a team used to plain JavaScript?

### Answer
Start with JSDoc and `checkJs` or `allowJs`, migrate gradually, provide training on narrowing and generics, set strictness goals, and show concrete bugs caught by types to build buy-in.

## Question 019

### Question
How do you type a plugin or extension system?

### Answer
Define plugin interfaces with generic hooks, use type maps for extension points, allow declaration merging for plugins to register their types, and validate plugin configuration at runtime.

## Question 020

### Question
How do you manage generated code in TypeScript projects?

### Answer
Generate deterministically in CI or commit outputs with checks that they are up to date, keep generated files separate and excluded from linting, and version the generator. Regenerate when schemas change.

## Question 021

### Question
How do you approach error handling conventions across a TypeScript codebase?

### Answer
Define domain error classes or result types, decide which failures are thrown and which are returned, map errors at service boundaries to HTTP or UI messages, and ensure logging captures causes with `Error.cause`.

## Question 022

### Question
How do you keep TypeScript build and check times low in CI?

### Answer
Use incremental builds with cached `tsbuildinfo`, project references, affected-only checks in monorepos, separate type checking from bundling, and parallelize projects. Measure with `--extendedDiagnostics` and `--generateTrace`.

## Question 023

### Question
How do you handle breaking changes in shared type packages?

### Answer
Use semantic versioning, provide codemods for mechanical changes, deprecate first with clear messages, coordinate releases with consumers, and use type tests to detect unintended breaking changes before publishing.

## Question 024

### Question
How do you mentor developers on advanced TypeScript?

### Answer
Teach narrowing, generics, and discriminated unions first, then mapped and conditional types with real use cases, emphasize readability, and review code to replace clever types with simpler designs when possible.

## Question 025

### Question
What does a healthy TypeScript codebase look like to you?

### Answer
Strict settings, minimal `any`, runtime validation at boundaries, types generated from contracts, clear module boundaries, fast incremental builds, type and runtime tests in CI, and types that read like documentation of the domain.
