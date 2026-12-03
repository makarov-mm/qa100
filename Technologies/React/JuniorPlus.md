# React JuniorPlus Interview Questions

Write custom hooks, manage complex state and forms, and avoid common rendering and effect bugs.

## Question 001

### Question
What are the rules of hooks?

### Answer
Call hooks only at the top level of components or custom hooks, never inside conditions, loops, or nested functions, and only from React functions. React relies on call order to associate hook state with components. The ESLint plugin enforces these rules.

## Question 002

### Question
What is a custom hook?

### Answer
A function starting with `use` that calls other hooks to encapsulate reusable stateful logic, such as `useDebounce(value, delay)` or `useOnlineStatus()`. Each component using it gets its own state; hooks share logic, not state.

## Question 003

### Question
When would you use `useReducer` instead of `useState`?

### Answer
When state has several related fields or transitions depend on the previous state in complex ways. A reducer `(state, action) => newState` centralizes update logic, makes it testable, and works well with context for passing `dispatch` down.

## Question 004

### Question
What do `useMemo` and `useCallback` do?

### Answer
`useMemo` caches a computed value and `useCallback` caches a function between renders until dependencies change. They help when passing values to memoized children or avoiding expensive recalculations. With the React Compiler, much manual memoization becomes unnecessary.

## Question 005

### Question
What does `React.memo` do?

### Answer
It wraps a component so it skips re-rendering when its props are shallowly equal to the previous props. It is effective only if parents pass stable props; new object or function props on every render defeat it.

## Question 006

### Question
What is the React Compiler?

### Answer
A build-time tool that automatically memoizes components and values based on analysis of your code, reducing the need for `useMemo`, `useCallback`, and `memo`. It requires code that follows the rules of React, such as pure rendering.

## Question 007

### Question
What is a stale closure in React?

### Answer
A function such as an effect callback or interval handler captures state from the render in which it was created and keeps seeing old values. Fix it by listing dependencies correctly, using functional state updates, or storing the latest value in a ref.

## Question 008

### Question
How do you avoid race conditions when fetching data in an effect?

### Answer
Use a cleanup flag or `AbortController`: set `ignore = true` in cleanup and skip setting state for outdated responses, or abort the request. Libraries like TanStack Query handle this automatically.

## Question 009

### Question
Why might an effect run in an infinite loop?

### Answer
The effect updates state that is also in its dependency array, or depends on an object or function recreated every render. Derive values during render, move objects inside the effect, or memoize them.

## Question 010

### Question
What is prop drilling, and how do you avoid it?

### Answer
Passing props through many intermediate components that do not use them. Avoid it with component composition (passing elements as `children`), context for widely needed values, or a state management library for complex shared state.

## Question 011

### Question
How does React handle forms in recent versions?

### Answer
React 19 supports passing functions to `<form action>`, with `useActionState` for result and pending state and `useFormStatus` to read the parent form's submission status. These work with server functions in frameworks and simplify pending and error handling.

## Question 012

### Question
When would you use a form library?

### Answer
For forms with many fields, complex validation, dynamic field arrays, or performance concerns. React Hook Form with schema validators like Zod minimizes re-renders and integrates validation. Simple forms do not need a library.

## Question 013

### Question
What are error boundaries?

### Answer
Components that catch rendering errors in their subtree and show fallback UI instead of crashing the whole app. They are class components or created with libraries like react-error-boundary. They do not catch errors in event handlers or async code.

## Question 014

### Question
What is Suspense?

### Answer
`<Suspense fallback={<Spinner />}>` shows a fallback while children wait for something, such as lazily loaded code with `React.lazy` or data from Suspense-enabled sources like `use(promise)` with cached promises or framework loaders.

## Question 015

### Question
How do you lazy-load components?

### Answer
`const Settings = lazy(() => import('./Settings'));` and render it inside `<Suspense>`. The component's code is split into a separate chunk and downloaded on first render. Lazy-load routes and heavy, rarely used components.

## Question 016

### Question
How does client-side routing work in React?

### Answer
Libraries like React Router map URLs to components, update the URL with the History API without full page reloads, and provide hooks like `useParams` and `useNavigate`. Framework routers add data loading and code splitting per route.

## Question 017

### Question
What is the difference between server state and client state?

### Answer
Server state is data owned by a backend, needing caching, refetching, and synchronization; libraries like TanStack Query manage it. Client state is UI state such as open dialogs or form inputs, handled with local state, context, or stores like Zustand.

## Question 018

### Question
What are portals?

### Answer
`createPortal(children, domNode)` renders children into a different DOM node, such as `document.body`, while keeping them in the React tree for context and events. Modals, tooltips, and toasts use portals to escape overflow and stacking issues.

## Question 019

### Question
What is `forwardRef`, and how has it changed?

### Answer
It allowed parent components to pass refs to DOM nodes inside function components. Since React 19, function components accept `ref` as a regular prop, so `forwardRef` is no longer needed for new code.

## Question 020

### Question
How do you share state between distant components without context performance issues?

### Answer
Split contexts by concern so consumers re-render only for relevant changes, memoize provider values, or use a store library like Zustand or Redux Toolkit where components subscribe to selected slices.

## Question 021

### Question
What is Redux Toolkit, and when is it appropriate?

### Answer
The official, simplified way to use Redux with slices, Immer for immutable updates, and RTK Query for data fetching. It suits large apps with complex shared state and a need for devtools and predictable updates. Smaller apps rarely need it.

## Question 022

### Question
How do keys affect component state?

### Answer
React preserves a component's state as long as it stays at the same position with the same key. Changing the key forces React to recreate the component, which is a simple way to reset state, for example `<ProfileForm key={userId} />`.

## Question 023

### Question
How do you handle side effects that should run only in response to user actions?

### Answer
Put them in event handlers, not effects. For example, send an analytics event or POST request in the click handler. Effects are for synchronization caused by rendering, not for responding to specific interactions.

## Question 024

### Question
How do you improve accessibility in React apps?

### Answer
Use semantic HTML elements, label inputs, manage focus in modals and on route changes, use headless accessible libraries like React Aria or Radix for complex widgets, and test with axe and keyboard navigation.

## Question 025

### Question
How do you type React components with TypeScript?

### Answer
Type props with interfaces or types, as in `function Button({ variant, children }: ButtonProps)`, use `React.ComponentProps<'button'>` to extend native element props, type state where inference is insufficient, and type event handlers with types like `React.ChangeEvent<HTMLInputElement>`.
