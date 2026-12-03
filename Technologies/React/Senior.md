# React Senior Interview Questions

Lead architecture of large React platforms, choose frameworks and rendering strategies, and keep performance and quality high across teams.

## Question 001

### Question
How do you choose a React framework and rendering architecture for a new product?

### Answer
Consider SEO, personalization, data freshness, team skills, hosting, and vendor lock-in. Next.js offers server components and broad features; React Router framework mode and TanStack Start offer alternatives; client-only Vite apps fit internal tools. Prototype critical flows and evaluate operational complexity.

## Question 002

### Question
How do you approach adopting React Server Components in an existing app?

### Answer
Start with new routes or leaf data-heavy pages, keep interactive parts as client components, move data fetching to the server, and define caching and revalidation rules explicitly. Educate the team on the server-client boundary and serialization rules, and monitor bundle size and server load.

## Question 003

### Question
What caching layers exist in a server-rendered React framework, and how do you reason about them?

### Answer
Typical layers include request deduplication, data caches for fetch results, full-route caches for rendered output, CDN caching, and client router caches. Each has different invalidation rules. Document what is cached where and use explicit revalidation by tag or path after mutations.

## Question 004

### Question
How do you structure a large React codebase for many teams?

### Answer
Use a monorepo with packages per domain and a shared design system, enforce boundaries with lint rules, keep public APIs per package, define ownership with CODEOWNERS, and use build caching. Shared conventions for data fetching, state, and testing reduce friction.

## Question 005

### Question
How do you build and govern a React design system?

### Answer
Build accessible components on headless primitives, document them in Storybook with usage guidelines, test visually and for accessibility, publish versioned packages with codemods for breaking changes, and run a contribution process. Measure adoption and collect feedback from product teams.

## Question 006

### Question
How do you ensure performance across a large React application?

### Answer
Set budgets for bundle size and Web Vitals, measure real user data, adopt the React Compiler, use server rendering and streaming where appropriate, virtualize long lists, lazy-load features, and review performance in critical paths. Profile on low-end devices.

## Question 007

### Question
How do you plan a migration from a legacy client-side React app to a framework?

### Answer
Move routing first, keeping existing components as client components, then gradually move data fetching to server loaders or server components, introduce server rendering for public pages, and remove the old build. Run both side by side behind a proxy if needed.

## Question 008

### Question
How do you approach state management decisions at scale?

### Answer
Classify state: server cache (TanStack Query or framework loaders), URL state (filters, pagination), form state, local UI state, and truly global client state. Most apps need little global state. Standardize tools per category to avoid a mix of overlapping solutions.

## Question 009

### Question
How do you keep URL state as the source of truth?

### Answer
Store filters, sorting, pagination, and selected tabs in query parameters so views are shareable and survive reloads. Parse and validate them with schemas, update with router navigation, and derive UI from them rather than duplicating in component state.

## Question 010

### Question
How do you secure a React application built with server components and server functions?

### Answer
Treat every server function as a public endpoint with input validation and authorization, avoid leaking secrets or sensitive fields to client components, use taint APIs or server-only modules, keep dependencies patched, and apply CSP. Review data passed across the boundary.

## Question 011

### Question
How do you manage micro-frontends in React, and when are they justified?

### Answer
Module federation or framework-level multi-zone setups allow independently deployed parts. They are justified when organizational scale requires independent releases. Share React as a singleton, keep a common design system, and define communication contracts. A modular monolith is often simpler.

## Question 012

### Question
How do you design an observability strategy for React apps?

### Answer
Capture errors with error boundaries and global handlers, upload source maps, measure Web Vitals and custom interactions, trace server rendering and server functions with OpenTelemetry, and correlate front-end and back-end traces. Alert on regressions after deployments.

## Question 013

### Question
How do you approach testing strategy for a large React platform?

### Answer
Unit test logic and hooks, test components with Testing Library, use visual regression for the design system, contract or integration tests for API boundaries, and a small Playwright suite for critical journeys. Optimize CI with affected tests and parallelization.

## Question 014

### Question
How do you evaluate whether to adopt a new React feature or library?

### Answer
Check stability, compatibility with the rendering model, community adoption, maintenance, bundle impact, and migration cost. Pilot in a contained area, measure benefits, document guidelines, and avoid adopting experimental APIs widely.

## Question 015

### Question
What are the risks of over-abstracting React components?

### Answer
Generic components with dozens of props become hard to understand and change, and every product team needs exceptions. Prefer composition and small primitives, accept some duplication, and abstract only after patterns stabilize.

## Question 016

### Question
How do you handle accessibility in a React organization?

### Answer
Build accessibility into the design system, make accessible components the default path, add axe checks in CI, require keyboard testing for new features, train developers, and audit critical flows with assistive technology users.

## Question 017

### Question
How do you handle real-time collaborative features in React?

### Answer
Use WebSockets or a managed service, model shared state with CRDT libraries like Yjs or Automerge for conflict-free merging, subscribe components to slices of shared state efficiently, and handle offline and reconnection. Presence and cursors need throttled updates.

## Question 018

### Question
How do you manage dependency upgrades across many React apps?

### Answer
Keep versions aligned in a monorepo or with shared configs, automate updates with Renovate, upgrade React and the framework together following official guides and codemods, and test with Strict Mode and visual regression. Schedule upgrades regularly.

## Question 019

### Question
How do you approach React Native alongside web React?

### Answer
Share business logic, types, and data-fetching code in packages, and keep UI separate or use cross-platform UI libraries carefully. Expo simplifies native development. Teams should understand platform differences in navigation, styling, and performance.

## Question 020

### Question
How do you prevent the server from becoming a bottleneck with SSR?

### Answer
Cache rendered pages and data aggressively at the CDN and framework level, stream responses, avoid sequential data fetches, monitor rendering time per route, scale horizontally, and move static pages to prerendering.

## Question 021

### Question
How do you handle feature flags in React at scale?

### Answer
Evaluate flags server-side where possible to avoid flicker and leaking unreleased features, pass results to client components, keep flag checks at feature boundaries, clean up flags after rollout, and include flag variants in analytics and error reports.

## Question 022

### Question
How do you mentor developers on modern React practices?

### Answer
Focus on thinking in React: pure rendering, deriving state instead of syncing it, effects only for external synchronization, and the server-client split. Use code reviews, internal guides with examples, and pair programming. Encourage reading the official React documentation.

## Question 023

### Question
How do you measure the success of front-end architecture decisions?

### Answer
Track delivery speed, defect rates, Web Vitals, bundle size, build times, and developer satisfaction surveys. Compare before and after major changes, and revisit decisions when metrics degrade.

## Question 024

### Question
What are common architectural mistakes in React projects?

### Answer
Putting all state in a global store, fetching data in effects without caching, deeply nested prop drilling instead of composition, giant components, inconsistent styling approaches, ignoring accessibility, and adopting a framework's advanced features without understanding caching behavior.

## Question 025

### Question
What does a healthy React codebase look like to you?

### Answer
Current React and framework versions, clear feature boundaries, consistent patterns for data and state, accessible design system components, fast reliable tests, monitored performance, and minimal dead code. New developers can contribute within days.
