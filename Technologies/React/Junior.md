# React Junior Interview Questions

Build React components with props, state, and effects, and understand how rendering works.

## Question 001

### Question
What is React?

### Answer
A JavaScript library for building user interfaces from components. You describe what the UI should look like for a given state, and React updates the DOM when state changes. It focuses on the view layer; routing and data fetching come from frameworks or libraries.

## Question 002

### Question
What is JSX?

### Answer
A syntax extension that lets you write HTML-like markup in JavaScript, such as `<h1 className="title">{name}</h1>`. It compiles to function calls that create React elements. Expressions go in curly braces, and `class` becomes `className`.

## Question 003

### Question
What is a component?

### Answer
A function that returns JSX describing part of the UI. Component names start with a capital letter, as in `function Avatar({ user }) { ... }`. Class components still work but function components with hooks are the modern standard.

## Question 004

### Question
What are props?

### Answer
Inputs passed from a parent to a child component, like function arguments: `<Avatar user={user} size={48} />`. Props are read-only inside the child. `children` is a special prop containing nested elements.

## Question 005

### Question
What is state, and how do you use `useState`?

### Answer
State is data owned by a component that changes over time. `const [count, setCount] = useState(0);` returns the current value and a setter. Calling the setter schedules a re-render with the new value.

## Question 006

### Question
Why must you not mutate state directly?

### Answer
React detects changes by comparing references. Mutating an array with `push` keeps the same reference, so React may not re-render and other code may see inconsistent data. Create new objects or arrays: `setItems([...items, newItem])`.

## Question 007

### Question
What is the functional update form of a state setter?

### Answer
`setCount(c => c + 1)` computes the new state from the latest value. It is needed when updates depend on previous state, especially when several updates happen in one event, because the `count` variable is a snapshot from the current render.

## Question 008

### Question
How do you handle events in React?

### Answer
Pass a function to event props like `onClick={handleClick}` or `onChange={e => setName(e.target.value)}`. Do not call the function in JSX, as `onClick={handleClick()}` would run it during render.

## Question 009

### Question
How do you render lists, and why are keys needed?

### Answer
Map arrays to elements: `items.map(item => <li key={item.id}>{item.name}</li>)`. Keys must be stable and unique among siblings so React can match elements between renders. Using array indexes as keys breaks state when items are reordered or removed.

## Question 010

### Question
How do you render content conditionally?

### Answer
Use `if` statements before returning, the ternary operator `{isLoggedIn ? <Profile /> : <Login />}`, or `&&` for optional content. Beware `{count && <Badge />}`, which renders `0` when count is zero; use `count > 0 &&`.

## Question 011

### Question
What are controlled inputs?

### Answer
Form inputs whose value is driven by React state, with `value={name}` and `onChange` updating the state. React is the single source of truth, which enables validation and formatting as the user types. Uncontrolled inputs keep their value in the DOM and are read with refs or form data.

## Question 012

### Question
What does `useEffect` do?

### Answer
It runs side effects after rendering, such as subscribing to events, timers, or synchronizing with external systems. The dependency array controls when it re-runs, and the returned function cleans up before the next run or unmount.

## Question 013

### Question
What do the different dependency arrays in `useEffect` mean?

### Answer
No array runs the effect after every render. An empty array runs it once after mount (twice in development Strict Mode to surface missing cleanup). An array with values runs it when any of them change. Include every reactive value the effect uses.

## Question 014

### Question
When do you not need an effect?

### Answer
To compute values from props or state, calculate them during render. To respond to user events, use event handlers. Effects are for synchronizing with external systems; using them to copy state into other state causes extra renders and bugs.

## Question 015

### Question
What is lifting state up?

### Answer
Moving shared state to the closest common parent of components that need it, passing it down as props along with functions to update it. This keeps a single source of truth instead of duplicating state.

## Question 016

### Question
What is a React fragment?

### Answer
`<>...</>` or `<Fragment>` groups multiple elements without adding a DOM node. Use the explicit `<Fragment key={id}>` form when rendering fragments in lists.

## Question 017

### Question
What is the virtual DOM?

### Answer
React keeps a lightweight representation of the UI and compares the new tree with the previous one after state changes, a process called reconciliation, then applies the minimal DOM updates. It makes declarative updates practical, though it is not free.

## Question 018

### Question
When does a component re-render?

### Answer
When its state changes, its parent re-renders, or a context it consumes changes. Re-rendering calls the component function again; React then updates the DOM only where output differs.

## Question 019

### Question
What is `useRef` used for?

### Answer
It holds a mutable value that persists across renders without causing re-renders, such as a timer ID, and gives access to DOM elements through `ref={inputRef}` for focusing or measuring. Do not read or write refs during rendering for display data.

## Question 020

### Question
What is Context?

### Answer
A way to pass values through the component tree without props at every level, created with `createContext` and provided with a provider component. Components read it with `useContext` or `use`. It suits themes, current user, and locale, not frequently changing global state.

## Question 021

### Question
How do you fetch data in a React component?

### Answer
In frameworks, prefer their data loading features or server components. In client-only apps, use libraries like TanStack Query or SWR, which handle caching, loading, errors, and race conditions. A raw `useEffect` fetch must handle cleanup and ignore outdated responses.

## Question 022

### Question
How do you style React components?

### Answer
Options include plain CSS or CSS Modules with `className`, utility frameworks like Tailwind CSS, inline `style` objects for dynamic values, and CSS-in-JS libraries. Choose one consistent approach for the project.

## Question 023

### Question
What tools do you use to start a React project?

### Answer
React recommends using a framework such as Next.js or React Router (framework mode) for full applications. For client-only apps, Vite provides fast development builds. Create React App is deprecated.

## Question 024

### Question
What is Strict Mode?

### Answer
`<StrictMode>` enables development-only checks: it renders components twice and runs effects twice to expose impure rendering and missing cleanup, and warns about deprecated APIs. It has no effect in production builds.

## Question 025

### Question
How do you test React components?

### Answer
Use Vitest or Jest with React Testing Library, rendering components and interacting with them as users would, querying by role or label text, and asserting visible results. Mock network requests with MSW rather than mocking component internals.
