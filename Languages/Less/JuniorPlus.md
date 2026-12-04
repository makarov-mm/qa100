# Less — JuniorPlus

## Question 001

### Question
When is a mixin preferable to repeating declarations?

### Answer
A mixin can express a repeated group of properties and accept parameters where needed. Check the emitted CSS when many selectors reuse it.

## Question 002

### Question
When is `:extend` better than a mixin?

### Answer
`:extend` adds selectors to an existing rule instead of copying declarations, reducing output size when many selectors share identical styles. Mixins copy declarations and accept parameters, offering more flexibility.

## Question 003

### Question
What are namespaces in Less?

### Answer
Grouping mixins inside a selector, like `#buttons { .primary() { ... } }`, and calling them as `#buttons.primary();`. They organize mixins and avoid name collisions.

## Question 004

### Question
How does lazy evaluation of variables affect behavior?

### Answer
Variables are resolved by scope at the point of use, and the last definition in a scope wins even if it appears after usage. This allows overriding defaults after importing a library but can surprise developers.

## Question 005

### Question
How do you create theme variants with Less?

### Answer
Compile separate CSS files with different variable files, or generate theme classes with mixins that output rules for each theme. For runtime switching, output CSS custom properties from Less variables.

## Question 006

### Question
How do you output CSS custom properties from Less?

### Answer
Write `:root { --primary: @primary; }` and use `var(--primary)` in rules. This combines compile-time organization with runtime theming.

## Question 007

### Question
What are recursive mixins used for?

### Answer
Loops in Less are implemented with recursive guarded mixins, such as generating `.mt-1` to `.mt-5` utility classes. Each call decrements a counter until a guard stops recursion.

## Question 008

### Question
What is the `!important` keyword after a mixin call?

### Answer
Calling `.mixin() !important;` marks all declarations from the mixin as important. Use it rarely because it makes overrides difficult.

## Question 009

### Question
How do you use detached rulesets?

### Answer
Assign a block of rules to a variable, `@detached: { background: red; };`, and call `@detached();` elsewhere, often passed into mixins to wrap content, like media query helpers.

## Question 010

### Question
How do you handle units in operations?

### Answer
Less keeps the unit of the first operand, so `2px + 5em` yields `7px` without conversion. Use `unit()` to change or remove units and avoid mixing incompatible units.

## Question 011

### Question
What is `@plugin` used for?

### Answer
It loads JavaScript plugins that add functions to Less. They extend capabilities but tie the build to plugin code and should be used sparingly.

## Question 012

### Question
How do you prevent output bloat from mixins?

### Answer
Avoid mixins that output large blocks in many places, use `:extend` for shared static rules, import libraries by reference, and review compiled CSS size.

## Question 013

### Question
How do you structure component styles in Less?

### Answer
Give each component its own file with a root class, use the parent selector for elements and modifiers, keep nesting shallow, and use variables from a shared tokens file.

## Question 014

### Question
How do you integrate Less into modern build tools?

### Answer
Vite supports Less natively when the `less` package is installed, and webpack uses `less-loader` with `css-loader`. Combine with PostCSS for autoprefixing and minification.

## Question 015

### Question
How do you use `e()` and `%()` functions?

### Answer
`e()` escapes strings and `%()` formats strings with placeholders. They are mainly needed in older code; modern Less often uses interpolation instead.

## Question 016

### Question
What are `@import` options like `(reference)`, `(once)`, and `(inline)`?

### Answer
`(reference)` uses a file for mixins and extends without outputting its rules, `(once)` prevents duplicate imports (the default), and `(inline)` includes a file without processing it.

## Question 017

### Question
How does Less 4 change division behavior?

### Answer
The default math mode `parens-division` requires parentheses around division, so `@a / 2` stays as written while `(@a / 2)` is calculated. This avoids breaking CSS shorthand like `font: 12px/1.5`.

## Question 018

### Question
How do you lint Less code?

### Answer
Use Stylelint with the `postcss-less` syntax and rules for nesting depth, selector complexity, and property order, run in CI and editors.

## Question 019

### Question
How do you write responsive mixins?

### Answer
Create mixins that accept a detached ruleset and wrap it in a media query: `.tablet-up(@rules) { @media (min-width: 768px) { @rules(); } }`.

## Question 020

### Question
How do you manage z-index and spacing scales?

### Answer
Define scales as variables or maps in one file, such as `@z-modal: 1000;` and spacing steps, and use them instead of hardcoded values to keep consistency.

## Question 021

### Question
How do you use maps in Less?

### Answer
Since Less 3.5, rulesets can act as maps: `@colors: { primary: #0a66c2; }` accessed with `@colors[primary]`. They organize tokens more clearly than many separate variables.

## Question 022

### Question
How do you test that Less changes do not break visuals?

### Answer
Compare compiled CSS diffs in pull requests and run visual regression tests on key pages or a component gallery.

## Question 023

### Question
How do you prevent specificity issues from `&` and nesting?

### Answer
Prefer single-class selectors, avoid nesting for structural relationships, and use naming conventions to express relationships instead of descendant selectors.

## Question 024

### Question
What are the risks of JavaScript evaluation in Less?

### Answer
Older Less allowed inline JavaScript with backticks, which is disabled by default since Less 3 because it runs code during compilation. Keep it disabled.

## Question 025

### Question
How do you migrate Bootstrap 3 Less customizations?

### Answer
Identify variable overrides and custom components, map variables to newer framework tokens or CSS custom properties, rewrite components, and compare visuals page by page.
