# CSS JuniorPlus Interview Questions

Build robust responsive layouts, organize styles for maintainability, and use modern CSS features.

## Question 001

### Question
How do `auto-fill` and `auto-fit` differ in grid?

### Answer
Both create as many tracks as fit, as in `repeat(auto-fit, minmax(200px, 1fr))`. With `auto-fill`, empty tracks remain and take space. With `auto-fit`, empty tracks collapse, so existing items stretch to fill the row. This creates responsive card grids without media queries.

## Question 002

### Question
What does `minmax()` do in grid?

### Answer
It defines a size range for a track, such as `minmax(200px, 1fr)`, meaning at least 200 pixels and at most one fraction of free space. `minmax(0, 1fr)` prevents long content from forcing a column wider than its share.

## Question 003

### Question
What are grid template areas?

### Answer
Named regions defined with `grid-template-areas` strings, such as `"header header" "sidebar main"`, and assigned with `grid-area: main`. They make page layouts readable and easy to rearrange in media queries.

## Question 004

### Question
How do `flex-grow`, `flex-shrink`, and `flex-basis` interact?

### Answer
`flex-basis` is the initial size, `flex-grow` distributes extra space proportionally, and `flex-shrink` reduces items when space is short. `flex: 1` means grow 1, shrink 1, basis 0. Items also have `min-width: auto`, which can prevent shrinking below content size; set `min-width: 0` to allow it.

## Question 005

### Question
When would you choose Flexbox over Grid, or vice versa?

### Answer
Flexbox fits one-dimensional, content-driven layouts like navigation bars and button groups. Grid fits two-dimensional, layout-driven structures like page shells and galleries where rows and columns align. They are often combined.

## Question 006

### Question
What are container queries?

### Answer
Styles based on the size of a parent container instead of the viewport. Declare `container-type: inline-size` on the parent and use `@container (min-width: 400px) { ... }`. Components can then adapt wherever they are placed.

## Question 007

### Question
What does `clamp()` do?

### Answer
`clamp(min, preferred, max)` returns the preferred value limited between bounds, such as `font-size: clamp(1rem, 2.5vw, 2rem)` for fluid typography that never becomes too small or too large. `min()` and `max()` are related functions.

## Question 008

### Question
What is BEM?

### Answer
Block Element Modifier is a naming convention: `.card`, `.card__title`, `.card--featured`. It keeps specificity flat with single-class selectors and makes relationships clear. It is verbose but predictable in large codebases.

## Question 009

### Question
What are cascade layers?

### Answer
`@layer` groups styles into ordered layers, such as `@layer reset, base, components, utilities;`. Later layers win regardless of specificity, so a utility class overrides component styles without `!important`. Unlayered styles beat layered ones.

## Question 010

### Question
What do `:is()`, `:where()`, and `:has()` do?

### Answer
`:is()` and `:where()` match any selector in a list; `:is()` takes the highest specificity of its arguments, while `:where()` has zero specificity, useful for overridable defaults. `:has()` selects elements based on their descendants or following siblings, such as `.card:has(img)`.

## Question 011

### Question
How do you implement dark mode?

### Answer
Define colors as custom properties and switch them with `@media (prefers-color-scheme: dark)` or a theme class on the root. Set `color-scheme: light dark` so form controls and scrollbars adapt. The `light-dark()` function picks values based on the color scheme.

## Question 012

### Question
What is CSS nesting?

### Answer
Native nesting lets you write rules inside rules, such as `.card { & h2 { margin: 0; } &:hover { ... } }`, now supported in modern browsers. Avoid deep nesting, which increases specificity and couples styles to structure.

## Question 013

### Question
How do CSS keyframe animations work?

### Answer
Define steps with `@keyframes spin { to { transform: rotate(360deg); } }` and apply with `animation: spin 1s linear infinite;`. Control direction, delay, fill mode, and play state. Disable or reduce animations under `prefers-reduced-motion: reduce`.

## Question 014

### Question
What are CSS transforms, and why are they efficient?

### Answer
`transform` translates, rotates, scales, or skews elements visually without affecting layout. Browsers can composite transform and opacity changes on the GPU, avoiding layout and paint, so they are the best properties to animate.

## Question 015

### Question
What are logical properties?

### Answer
Properties tied to writing direction rather than physical sides, such as `margin-inline-start`, `padding-block`, and `inset-inline-end`. They make layouts work automatically for right-to-left languages and vertical writing modes.

## Question 016

### Question
How do you make images and videos responsive in CSS?

### Answer
Use `max-width: 100%; height: auto;` for images, `aspect-ratio` to reserve space, and `object-fit: cover` to fill containers without distortion. For embedded videos, `aspect-ratio: 16 / 9` replaces old padding hacks.

## Question 017

### Question
What is the difference between `em` and `rem` for spacing?

### Answer
`em` is relative to the current element's font size, so nested elements compound sizes and padding scales with component text. `rem` is relative to the root font size and stays consistent. Use `rem` for global spacing and `em` when spacing should scale with a component's font.

## Question 018

### Question
What is a CSS preprocessor, and is it still needed?

### Answer
Sass or Less add variables, nesting, mixins, and functions compiled to CSS. Native custom properties, nesting, and color functions now cover many needs. Preprocessors remain useful for loops, mixins, and large existing codebases.

## Question 019

### Question
What is utility-first CSS?

### Answer
An approach, popularized by Tailwind CSS, using many small single-purpose classes like `flex`, `p-4`, and `text-lg` directly in markup. It avoids naming and dead CSS and keeps bundles small, at the cost of verbose markup. Design tokens keep values consistent.

## Question 020

### Question
What are CSS Modules and CSS-in-JS?

### Answer
CSS Modules scope class names locally per file at build time, preventing collisions. CSS-in-JS libraries generate styles from JavaScript, enabling dynamic styling but sometimes adding runtime cost. Zero-runtime solutions extract static CSS at build time.

## Question 021

### Question
How do you style form controls consistently?

### Answer
Reset fonts with `font: inherit`, use `appearance: none` carefully for custom styling, keep visible focus styles, use `accent-color` to theme checkboxes and radios simply, and ensure sufficient contrast and touch target sizes of at least 24 by 24 CSS pixels.

## Question 022

### Question
What is `object-fit`?

### Answer
It controls how replaced content like images and videos fits its box: `cover` fills and crops, `contain` fits entirely with letterboxing, `fill` stretches. `object-position` sets the focal point.

## Question 023

### Question
How does `position: sticky` work, and why does it sometimes fail?

### Answer
A sticky element behaves as relative until scrolling reaches a threshold like `top: 0`, then sticks within its containing block. It fails when an ancestor has `overflow` other than visible, when the parent is not tall enough, or when no offset is set.

## Question 024

### Question
How do you hide content visually but keep it accessible?

### Answer
Use a visually-hidden utility class that positions the element off-screen with a 1-pixel clip, such as combining `position: absolute; width: 1px; height: 1px; overflow: hidden; clip-path: inset(50%); white-space: nowrap;`. Do not use `display: none` for this purpose.

## Question 025

### Question
How do you debug CSS layout issues?

### Answer
Use browser DevTools: inspect computed styles to see which rules win, use the box model view, enable flexbox and grid overlays, toggle properties live, and check for overflow with temporary outlines. The layout panel shows container query and grid line information.
