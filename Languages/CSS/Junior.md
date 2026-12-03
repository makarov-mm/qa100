# CSS Junior Interview Questions

Style pages predictably: selectors, the cascade, the box model, and basic layout.

## Question 001

### Question
What is CSS, and how is it applied to HTML?

### Answer
Cascading Style Sheets describe how elements are presented. Styles can be linked from external files with `<link rel="stylesheet">`, placed in `<style>` blocks, or set inline with the `style` attribute. External stylesheets are preferred for caching and maintainability.

## Question 002

### Question
What is the structure of a CSS rule?

### Answer
A selector followed by a declaration block: `p { color: navy; margin: 0; }`. Each declaration is a property and value separated by a colon and ending with a semicolon.

## Question 003

### Question
What are the common selector types?

### Answer
Type (`p`), class (`.card`), id (`#header`), attribute (`[type="email"]`), descendant (`nav a`), child (`ul > li`), sibling (`h2 + p`, `h2 ~ p`), pseudo-classes (`:hover`, `:focus`), and pseudo-elements (`::before`, `::placeholder`).

## Question 004

### Question
What is the cascade?

### Answer
The algorithm that decides which declaration wins when several apply to an element. It considers origin and importance, cascade layers, specificity, and finally source order, where later rules override earlier ones of equal weight.

## Question 005

### Question
How is specificity calculated?

### Answer
Selectors are compared by counts of ids, then classes, attributes, and pseudo-classes, then types and pseudo-elements. `#nav .item` (1,1,0) beats `.nav .item a` (0,2,1). Inline styles override selectors, and `!important` overrides normal declarations.

## Question 006

### Question
Why should you avoid `!important`?

### Answer
It breaks the normal cascade and leads to escalation where more `!important` rules are needed to override earlier ones. Use it sparingly, for example in utility classes or to override third-party inline styles, and fix specificity problems instead.

## Question 007

### Question
What is the CSS box model?

### Answer
Every element is a box with content, padding, border, and margin. By default (`box-sizing: content-box`), `width` sets only the content width. With `box-sizing: border-box`, width includes padding and border, which is easier to reason about and commonly applied globally.

## Question 008

### Question
What is margin collapsing?

### Answer
Vertical margins between adjacent block elements combine into a single margin equal to the larger one, rather than adding together. It also happens between a parent and its first or last child in some cases. Flex and grid items do not collapse margins.

## Question 009

### Question
What are the main `display` values?

### Answer
`block`, `inline`, `inline-block`, `flex`, `grid`, `none`, and `contents`. `inline-block` flows inline but respects width, height, and vertical margins. `display: none` removes the element from layout and accessibility.

## Question 010

### Question
What is the difference between `display: none` and `visibility: hidden`?

### Answer
`display: none` removes the element from layout so it takes no space. `visibility: hidden` hides it but keeps its space. Both hide content from screen readers. `opacity: 0` keeps the element interactive and accessible.

## Question 011

### Question
What are the CSS position values?

### Answer
`static` is the default flow; `relative` offsets an element from its normal position; `absolute` positions relative to the nearest positioned ancestor and removes it from flow; `fixed` positions relative to the viewport; `sticky` behaves like relative until a scroll threshold, then sticks.

## Question 012

### Question
What is Flexbox used for?

### Answer
One-dimensional layout along a row or column. The container uses `display: flex`, `flex-direction`, `justify-content` for the main axis, `align-items` for the cross axis, and `gap`. Items grow and shrink with `flex: 1` or `flex: 0 0 200px`.

## Question 013

### Question
How do you center an element horizontally and vertically?

### Answer
On the parent, use `display: flex; justify-content: center; align-items: center;` or `display: grid; place-items: center;`. For a block with known width, `margin-inline: auto` centers horizontally.

## Question 014

### Question
What is CSS Grid used for?

### Answer
Two-dimensional layouts with rows and columns. Define tracks with `grid-template-columns: repeat(3, 1fr)`, place items with `grid-column` and `grid-row` or named areas, and space them with `gap`. Grid suits page layouts and card grids.

## Question 015

### Question
What units does CSS offer, and when do you use them?

### Answer
Absolute `px`; relative `em` (to the element's font size) and `rem` (to the root font size); percentages relative to the parent; viewport units `vw`, `vh`, and dynamic `dvh`; and `fr` in grid. Use `rem` for font sizes and spacing to respect user font settings.

## Question 016

### Question
What is responsive design?

### Answer
Designing layouts that adapt to different screen sizes using fluid widths, flexible images (`max-width: 100%`), flexible layout with flex and grid, and media queries like `@media (min-width: 768px)`. Mobile-first CSS starts with small screens and adds rules for larger ones.

## Question 017

### Question
What are pseudo-classes, with examples?

### Answer
Selectors for element states or positions: `:hover`, `:focus-visible`, `:active`, `:disabled`, `:checked`, `:first-child`, `:nth-child(2n)`, and `:not(.active)`. They let you style interaction and structure without extra classes.

## Question 018

### Question
What are `::before` and `::after`?

### Answer
Pseudo-elements that insert generated content before or after an element's content, requiring the `content` property. They are used for decorative icons, quotes, or clearfix tricks. Generated content may be read by screen readers, so avoid putting essential information there.

## Question 019

### Question
How do you style focus states correctly?

### Answer
Never remove outlines without a replacement. Use `:focus-visible` to show a clear focus indicator for keyboard users while avoiding it on mouse clicks. Ensure the indicator has sufficient contrast with the background.

## Question 020

### Question
What are CSS custom properties?

### Answer
Variables defined with `--name: value;` and used with `var(--name, fallback)`. They inherit through the DOM, can change at runtime or in media queries, and are ideal for theming, such as `--color-primary` switched for dark mode.

## Question 021

### Question
Which properties are inherited?

### Answer
Mostly text-related ones like `color`, `font-family`, `font-size`, `line-height`, and `visibility`. Box properties like `margin`, `padding`, `border`, and `width` are not inherited. Use `inherit`, `initial`, `unset`, or `revert` to control this explicitly.

## Question 022

### Question
How do `z-index` and stacking work?

### Answer
`z-index` orders positioned elements (and flex or grid items) along the z-axis within the same stacking context. A higher value inside a lower stacking context cannot appear above elements of a higher context. New contexts are created by properties like `opacity` below 1, `transform`, and `position` with `z-index`.

## Question 023

### Question
How do you handle text overflow?

### Answer
For one line, combine `white-space: nowrap; overflow: hidden; text-overflow: ellipsis;`. For multiple lines, use `line-clamp` (or `-webkit-line-clamp` with `display: -webkit-box`). Use `overflow-wrap: anywhere` to break long words or URLs.

## Question 024

### Question
What are CSS transitions?

### Answer
Smooth changes between property values over time, such as `transition: background-color 200ms ease;`. Prefer animating `transform` and `opacity`, which browsers can animate on the compositor without layout. Respect `prefers-reduced-motion` for users who disable motion.

## Question 025

### Question
What is a CSS reset or normalize stylesheet?

### Answer
A base stylesheet that removes or harmonizes inconsistent default browser styles, such as margins on headings and body. Modern resets also set `box-sizing: border-box`, responsive images, and sensible font inheritance for form controls.
