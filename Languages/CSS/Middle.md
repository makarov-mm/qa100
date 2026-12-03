# CSS Middle Interview Questions

Understand rendering performance, architecture for large stylesheets, and advanced layout and theming techniques.

## Question 001

### Question
How do layout, paint, and composite stages relate to CSS performance?

### Answer
Changing geometry properties like `width` or `top` triggers layout, then paint and composite. Changing `color` or `background` triggers paint and composite. Changing `transform` or `opacity` can be handled only by the compositor. Animate the cheapest properties to keep 60 frames per second.

## Question 002

### Question
What is layout thrashing?

### Answer
Alternating DOM writes and layout reads like `offsetHeight` in a loop forces the browser to recalculate layout repeatedly. Batch reads before writes, or use `requestAnimationFrame`. In CSS terms, avoid animating layout properties.

## Question 003

### Question
What does `will-change` do, and why use it sparingly?

### Answer
It hints that a property will change, so the browser may promote the element to its own layer ahead of time. Overuse consumes GPU memory and can slow rendering. Apply it shortly before an animation and remove it afterwards, or rely on browser heuristics.

## Question 004

### Question
What does the `contain` property do?

### Answer
It declares that an element's layout, paint, style, or size is independent of the rest of the page, letting the browser limit recalculation to that subtree. `contain: layout paint` helps for widgets that change frequently.

## Question 005

### Question
What is `content-visibility`?

### Answer
`content-visibility: auto` skips rendering work for offscreen elements until they approach the viewport, greatly speeding up long pages. Pair it with `contain-intrinsic-size` to reserve estimated space and avoid scrollbar jumps.

## Question 006

### Question
How do you load web fonts efficiently?

### Answer
Self-host modern formats like WOFF2, subset to needed characters, preload the most important font files, use `font-display: swap` or `optional`, and adjust fallback font metrics with `size-adjust` and `ascent-override` to reduce layout shift. Variable fonts can replace several weights.

## Question 007

### Question
What is critical CSS?

### Answer
The minimal CSS needed to render above-the-fold content, inlined in the HTML head so the first paint does not wait for full stylesheets. The rest loads asynchronously. It improves first contentful paint but requires tooling to extract and keep in sync.

## Question 008

### Question
How do you architect CSS for a large application?

### Answer
Use design tokens as custom properties, scope component styles with CSS Modules or a naming convention, organize with cascade layers for reset, base, components, and utilities, keep specificity low, and remove dead styles with tooling. Document conventions in the design system.

## Question 009

### Question
What are design tokens?

### Answer
Named values for colors, spacing, typography, radii, and motion stored in a platform-neutral format, then transformed into CSS custom properties, native app resources, and design tool variables. They keep products visually consistent and make theming changes centralized.

## Question 010

### Question
How do you implement theming with multiple brands?

### Answer
Define semantic tokens like `--color-surface` and `--color-text-primary` mapped to brand palettes per theme class or data attribute on the root. Components use only semantic tokens. Switching the root attribute rethemes everything at runtime without rebuilding CSS.

## Question 011

### Question
What is subgrid?

### Answer
`grid-template-columns: subgrid` lets a nested grid adopt its parent's tracks, so items inside different cards align on the same lines, such as titles and buttons across a row of cards. It is now supported in all major browsers.

## Question 012

### Question
What are scroll-driven animations?

### Answer
Animations linked to scroll position using `animation-timeline: scroll()` or `view()`, enabling progress bars and reveal effects without JavaScript scroll listeners. They run off the main thread where possible. Provide fallbacks and respect reduced motion preferences.

## Question 013

### Question
What is anchor positioning?

### Answer
A CSS feature that positions an element relative to another element, the anchor, using `anchor-name` and `position-anchor` with functions like `anchor()`, plus fallbacks when space runs out. It simplifies tooltips and popovers that previously needed JavaScript positioning libraries.

## Question 014

### Question
How do modern color functions help design systems?

### Answer
`oklch()` provides perceptually uniform colors, making consistent palettes and contrast easier. `color-mix()` blends colors, such as hover states derived from a base token. Relative color syntax creates variants like `oklch(from var(--brand) calc(l + 0.1) c h)`.

## Question 015

### Question
How do you ensure sufficient color contrast?

### Answer
WCAG AA requires 4.5:1 for normal text and 3:1 for large text and UI components. Check token combinations in the design system, test in both themes, and avoid conveying information by color alone. High contrast and forced-colors modes must remain usable.

## Question 016

### Question
What is the forced colors mode?

### Answer
Windows High Contrast and similar modes replace author colors with a user palette. Use system color keywords and the `@media (forced-colors: active)` query to fix issues, such as icons drawn with background colors disappearing or custom focus indicators vanishing.

## Question 017

### Question
How do you handle stacking context problems in complex UIs?

### Answer
Define a z-index scale as tokens for layers like dropdowns, modals, and toasts, avoid arbitrary large values, and render overlays in a top-level container or use the native top layer via `<dialog>` and `popover`, which sit above all stacking contexts.

## Question 018

### Question
What are the trade-offs of utility-first CSS at scale?

### Answer
It avoids specificity wars and dead CSS and speeds up building UIs consistent with tokens. Costs include long class lists, harder semantic reading of markup, and the need for component abstraction to avoid duplication. It works best combined with a component framework.

## Question 019

### Question
How do you prevent CSS regressions?

### Answer
Use visual regression testing with tools like Playwright screenshots or Chromatic on component stories, lint with Stylelint, keep component styles isolated, and review UI changes in previews. Automated accessibility checks catch contrast and focus issues.

## Question 020

### Question
How does `@scope` work?

### Answer
`@scope (.card) to (.card-content) { ... }` limits selectors to a subtree, optionally with a lower boundary, without increasing specificity. It also adds scoping proximity to the cascade, so the closer scope root wins between otherwise equal rules.

## Question 021

### Question
How do you build an accessible custom checkbox or toggle with CSS?

### Answer
Keep the native input in the DOM for semantics and keyboard support, visually hide or restyle it with `appearance: none`, draw the visual state with pseudo-elements, and preserve focus-visible and checked styles. Avoid replacing it with a styled `div`.

## Question 022

### Question
How do you handle right-to-left layouts?

### Answer
Set `dir="rtl"` in HTML, use logical properties and flex or grid ordering, mirror directional icons with transforms only when meaningful, and test with real RTL content. Physical properties like `margin-left` break in RTL contexts.

## Question 023

### Question
How can CSS cause performance issues on low-end devices?

### Answer
Large stylesheets increase parse and style recalculation time, complex selectors on huge DOMs slow matching, expensive effects like large blurs and shadows slow paint, and animating layout properties causes jank. Measure with performance profiling on real devices.

## Question 024

### Question
How do you approach print stylesheets?

### Answer
Use `@media print` to hide navigation and interactive elements, use readable fonts and black text, show link URLs with `a::after { content: " (" attr(href) ")"; }`, control page breaks with `break-inside: avoid`, and set page margins with `@page`.

## Question 025

### Question
What do `revert` and `revert-layer` do?

### Answer
`revert` rolls a property back to the browser's or user's default style for that element. `revert-layer` rolls back to the value from the previous cascade layer. They help undo styles cleanly, for example inside third-party embeds.
