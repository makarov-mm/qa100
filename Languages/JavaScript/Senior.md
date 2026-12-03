# JavaScript Senior Interview Questions

Lead architecture of large JavaScript and TypeScript systems, manage performance and security at scale, and make platform decisions.

## Question 001

### Question
How do you structure a large JavaScript or TypeScript codebase?

### Answer
Organize by feature or domain rather than technical layers, define clear module boundaries with public entry points, enforce them with lint rules or monorepo tooling, use TypeScript strict mode, and share code through versioned internal packages. Keep dependencies between features directional.

## Question 002

### Question
When would you choose a monorepo, and which tools support it?

### Answer
When many packages share code and release together and teams benefit from atomic cross-package changes. Tools like pnpm workspaces, Nx, and Turborepo provide dependency graphs, task caching, and affected-only builds. Costs include tooling complexity and CI scale.

## Question 003

### Question
How do you choose a front-end framework for a new product?

### Answer
Consider team expertise, ecosystem maturity, rendering needs such as SSR or static generation, performance requirements, hiring, and long-term maintenance. React with Next.js, Angular, Vue with Nuxt, and Svelte are viable; the cost of switching later is usually higher than marginal technical differences.

## Question 004

### Question
How do you approach micro-frontends?

### Answer
They let independent teams deploy parts of a UI separately, using module federation, web components, or server-side composition. Costs include duplicated dependencies, inconsistent UX, and integration complexity. Use them when organizational scale demands independent deployment, not for small teams.

## Question 005

### Question
How do you set and enforce a performance budget?

### Answer
Define limits for JavaScript size, Core Web Vitals, and key interaction timings, measure them in CI with Lighthouse CI or bundle analyzers, fail builds that exceed budgets, and track real user metrics in production. Make performance part of feature reviews.

## Question 006

### Question
How do you reduce JavaScript shipped to users?

### Answer
Audit bundles, remove unused dependencies, replace heavy libraries, code-split routes, use server components or islands to avoid hydrating static content, serve modern syntax without legacy polyfills to modern browsers, and lazy-load below-the-fold features.

## Question 007

### Question
How would you design a robust Node.js backend architecture?

### Answer
Use a typed framework such as NestJS or Fastify with schema validation, layer domain logic separately from transport, handle configuration and secrets centrally, add structured logging and OpenTelemetry tracing, graceful shutdown, health checks, and run multiple stateless instances behind a load balancer.

## Question 008

### Question
When is Node.js a poor fit for a backend service?

### Answer
For heavy CPU-bound computation, very high-throughput numeric processing, or workloads that need predictable low latency under heavy GC pressure. Languages with true multithreading or ahead-of-time compilation may fit better. Node.js excels at I/O-heavy APIs, BFFs, and real-time services.

## Question 009

### Question
How do you approach migrating a large JavaScript codebase to TypeScript?

### Answer
Enable `allowJs` and migrate incrementally, starting with shared utilities and boundaries, then tighten compiler options like `strict` step by step. Add types for external data with runtime validation using Zod or similar. Track progress and avoid blanket `any`.

## Question 010

### Question
How do you validate data at runtime in a TypeScript system?

### Answer
Types are erased at runtime, so validate external input such as API requests, responses from other services, and environment variables with schema libraries like Zod or Valibot, deriving TypeScript types from the schemas to keep them in sync.

## Question 011

### Question
How do you manage state in a large single-page application?

### Answer
Separate server state, handled by caching libraries like TanStack Query, from client UI state, kept local where possible, and use a global store only for truly shared state. Normalize entities, avoid duplicating server data, and keep state transitions predictable and testable.

## Question 012

### Question
How do you secure a large web application's front end?

### Answer
Enforce a strict Content Security Policy with nonces, use framework escaping and avoid raw HTML injection, keep tokens out of JavaScript-accessible storage via a BFF, enable Subresource Integrity for third-party scripts, audit dependencies, and review third-party scripts as security risks.

## Question 013

### Question
How do you handle third-party scripts like analytics and ads?

### Answer
They affect performance, privacy, and security. Load them asynchronously or after interaction, isolate them in iframes or workers with tools like Partytown, restrict them via CSP, respect consent requirements, and audit their size and behavior regularly.

## Question 014

### Question
How do you plan an upgrade of a major framework version across many applications?

### Answer
Inventory usage and breaking changes, use codemods and migration guides, upgrade shared libraries first, run tests and visual regression checks, and roll out gradually. Keep dependencies current to avoid accumulating multiple major-version jumps.

## Question 015

### Question
How do you design an observability strategy for front-end applications?

### Answer
Collect real user monitoring for Web Vitals, JavaScript errors with source maps via tools like Sentry, traces linked to back-end spans, and business events. Sample appropriately, protect privacy, and set alerts for error spikes after deployments.

## Question 016

### Question
How do you test a large front-end application effectively?

### Answer
Unit test logic, test components through user-visible behavior with Testing Library, cover critical journeys with Playwright, use visual regression tests for design systems, mock APIs consistently with MSW, and keep the end-to-end suite small and stable.

## Question 017

### Question
What is a design system, and how do you build one in JavaScript?

### Answer
A shared set of components, tokens, and guidelines ensuring consistent UI. Build accessible components in a framework or as web components, document them in Storybook, version them as a package, test visually, and govern contributions so teams adopt rather than fork it.

## Question 018

### Question
How do you ensure accessibility in a JavaScript-heavy application?

### Answer
Use semantic HTML first, manage focus on route changes and dialogs, provide keyboard support, use ARIA only when native elements are insufficient, test with axe in CI and with screen readers manually, and include accessibility in design reviews.

## Question 019

### Question
How do you approach real-time features at scale in JavaScript systems?

### Answer
Use WebSockets or server-sent events with a gateway tier that holds connections and a pub-sub backbone like Redis or Kafka to fan out messages. Handle reconnection with backoff and resume tokens, and scale horizontally with sticky routing or shared subscription state.

## Question 020

### Question
How do you evaluate Deno or Bun versus Node.js for production?

### Answer
Compare compatibility with npm packages and Node APIs, performance for your workload, tooling, security model, operational maturity, and team familiarity. Both offer speed and built-in tooling, but Node.js has the broadest ecosystem and support. Pilot on a non-critical service.

## Question 021

### Question
How do you handle edge computing for JavaScript workloads?

### Answer
Edge runtimes such as Cloudflare Workers run lightweight JavaScript close to users with fast cold starts but limited APIs, CPU time, and Node compatibility. Use them for routing, personalization, authentication checks, and caching logic, keeping data-heavy work near databases.

## Question 022

### Question
How do you keep a JavaScript dependency tree healthy?

### Answer
Automate updates with Renovate or Dependabot, group and test them in CI, remove unused packages, prefer well-maintained libraries with few transitive dependencies, monitor vulnerabilities, and periodically review bundle impact.

## Question 023

### Question
How do you manage feature flags in front-end applications?

### Answer
Evaluate flags server-side or at startup to avoid flicker, cache flag values, keep flag logic out of deep components, remove flags after rollout, and include flag state in error reports to debug issues tied to specific variants.

## Question 024

### Question
What are server components, and what problems do they solve?

### Answer
In frameworks like Next.js, React Server Components render on the server and send serialized UI without their code to the client. They reduce bundle size and allow direct data access, while client components handle interactivity. They add mental-model complexity around boundaries and caching.

## Question 025

### Question
How do you mentor a team toward high-quality JavaScript?

### Answer
Establish linting and formatting with ESLint and Prettier, TypeScript strictness, clear architecture guidelines, thorough code reviews focused on behavior and maintainability, shared knowledge sessions on async patterns and performance, and documented decisions for frameworks and libraries.
