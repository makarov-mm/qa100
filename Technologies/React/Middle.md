# React Middle Interview Questions

Reason about rendering performance, concurrent features, server components, and architecture of medium to large React apps.

## Question 001

### Question
How does React reconciliation decide what to update?

### Answer
React compares element trees by type and position. Different element types at the same position destroy and recreate the subtree; the same type updates props. Keys identify children in lists. Defining components inside other components creates new types every render and resets their state.

## Question 002

### Question
What is the Fiber architecture?

### Answer
React's internal reconciler represents work as units called fibers that can be paused, prioritized, and resumed. This enables concurrent rendering, where urgent updates like typing interrupt less urgent rendering work.

## Question 003

### Question
What are transitions?

### Answer
`startTransition` or `useTransition` marks state updates as non-urgent, so React keeps the UI responsive to urgent input while rendering the transition in the background, and can show the old UI until the new one is ready. Useful for filtering large lists or route changes.

## Question 004

### Question
What does `useDeferredValue` do?

### Answer
It returns a version of a value that may lag behind during heavy rendering, letting urgent updates like an input field render first and expensive results catch up. It is useful when you do not control the state update itself.

## Question 005

### Question
How do you find and fix unnecessary re-renders?

### Answer
Use the React DevTools Profiler to see which components render and why. Fix by moving state down closer to where it is used, lifting content up as children, splitting contexts, stabilizing props, or memoizing expensive subtrees. Only optimize measured problems.

## Question 006

### Question
What are React Server Components?

### Answer
Components that run only on the server, can access databases and files directly, and send a serialized result to the client without their JavaScript. Client components are marked with `"use client"` and handle interactivity. Server components reduce bundle size and data fetching waterfalls.

## Question 007

### Question
What are the rules for passing data between server and client components?

### Answer
Server components can render client components and pass serializable props such as plain objects, arrays, and promises. Functions cannot be passed unless they are server functions marked with `"use server"`. Client components cannot import server components but can receive them as children.

## Question 008

### Question
What are server functions (server actions)?

### Answer
Async functions marked with `"use server"` that client code can call like normal functions, with the framework handling the network request. They are used for mutations with forms. Treat them as public API endpoints: validate input and check authorization inside.

## Question 009

### Question
How does streaming server rendering work?

### Answer
The server sends HTML progressively; parts wrapped in Suspense boundaries stream in as their data resolves, while the shell renders immediately. Selective hydration makes interactive parts available early and prioritizes regions the user interacts with.

## Question 010

### Question
What causes hydration mismatches?

### Answer
Server and client render different output, for example because of `Date.now()`, random values, `window` checks during render, locale differences, or invalid HTML nesting. Render such content after mount, use consistent data, and fix invalid markup.

## Question 011

### Question
What does the `use` hook do?

### Answer
In React 19, `use(promise)` reads a promise's result inside render, suspending until it resolves, and `use(context)` reads context and can be called conditionally. Promises must be cached or created by a framework, not recreated each render.

## Question 012

### Question
What are optimistic updates, and how does `useOptimistic` help?

### Answer
Showing the expected result immediately before the server confirms, such as a liked post or sent message, and reverting on failure. `useOptimistic` holds a temporary state during an async action and automatically falls back to the real state afterwards.

## Question 013

### Question
How do you structure a medium-sized React application?

### Answer
Organize by feature with components, hooks, and API code colocated, keep shared UI components in a design system folder or package, separate server state handling from UI, and define clear boundaries between features. Avoid deep folder hierarchies organized only by file type.

## Question 014

### Question
How do you design reusable components with flexible APIs?

### Answer
Use composition with `children` and slot props, compound components sharing state via context (like `<Tabs>`, `<Tabs.List>`, `<Tabs.Panel>`), support both controlled and uncontrolled modes, forward native props, and keep styling customizable through tokens or class names.

## Question 015

### Question
What are headless component libraries?

### Answer
Libraries like Radix UI, React Aria, and Headless UI provide behavior, state, and accessibility for components such as menus and dialogs without styles. Teams apply their own design system styling while getting robust keyboard and screen reader support.

## Question 016

### Question
How do you handle large lists efficiently?

### Answer
Virtualize them with libraries like TanStack Virtual so only visible rows render, keep row components memoized with stable keys, paginate or load incrementally, and avoid heavy computation per row during render.

## Question 017

### Question
How does TanStack Query manage server state?

### Answer
It caches responses by query key, deduplicates requests, refetches stale data on focus or reconnect, supports pagination and infinite queries, and handles mutations with cache invalidation or optimistic updates. Components just declare which data they need.

## Question 018

### Question
How do you choose between Next.js and a client-only React app?

### Answer
Next.js or similar frameworks fit when you need SEO, fast first loads, server rendering, or server-side logic close to the UI. Client-only apps with Vite suit internal tools and apps behind authentication where SEO is irrelevant and hosting static files is simpler.

## Question 019

### Question
How do you handle authentication in React applications?

### Answer
With frameworks, keep sessions in HttpOnly cookies and check authentication on the server in middleware, loaders, or server components. In SPAs, use an OIDC library with PKCE or a BFF. Protect routes in the UI, but always enforce authorization on the server.

## Question 020

### Question
How do you manage global UI state such as modals and notifications?

### Answer
Use a lightweight store like Zustand or a context with a reducer exposing actions like `showToast`. Render modals and toasts through portals in a root container. Keep the state minimal and avoid putting server data in the same store.

## Question 021

### Question
How do you test hooks and complex components?

### Answer
Test custom hooks through components that use them or with `renderHook`, use React Testing Library for components, mock network at the boundary with MSW, and use Playwright for integration flows. Avoid testing implementation details such as internal state values.

## Question 022

### Question
What are common causes of memory leaks in React apps?

### Answer
Subscriptions, intervals, or event listeners not cleaned up in effects, caches growing without limits, and references to unmounted components in closures. Strict Mode's double effect run helps detect missing cleanups.

## Question 023

### Question
How do you handle internationalization in React?

### Answer
Use libraries like react-intl (FormatJS) or i18next for message catalogs, plural rules, and formatting of dates, numbers, and currencies with ICU message syntax. Load locale data lazily and integrate with framework routing for locale-specific URLs.

## Question 024

### Question
How do you implement code splitting at the route level?

### Answer
Framework routers split code by route automatically. In custom setups, wrap route components with `React.lazy` and Suspense, and prefetch likely next routes on hover or idle to hide loading delays.

## Question 025

### Question
What are the trade-offs of CSS-in-JS in React today?

### Answer
Runtime CSS-in-JS libraries like styled-components generate styles during render, adding cost and complicating server components. Zero-runtime options like vanilla-extract or Panda CSS, CSS Modules, and Tailwind avoid this. New projects usually prefer them.
