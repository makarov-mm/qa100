# Sass and SCSS — JuniorPlus

## Question 001

### Question
How does a Sass variable differ from a CSS custom property?

### Answer
Sass evaluates its variables during compilation. CSS custom properties remain in the output and can change through the runtime cascade.

## Question 002

### Question
What does `@forward` do?

### Answer
It re-exports members of another module so consumers can load a single entry point, like an `_index.scss` that forwards tokens, mixins, and functions. It can add prefixes and hide members.

## Question 003

### Question
How do you configure a library with `@use ... with`?

### Answer
`@use "library" with ($primary: #0a66c2);` sets `!default` variables in that module when it is first loaded. A module can only be configured once.

## Question 004

### Question
How do private members work in Sass modules?

### Answer
Members whose names start with `-` or `_` are private to the module and cannot be accessed by modules that load it, keeping internal helpers hidden.

## Question 005

### Question
How do you write a custom function?

### Answer
`@function rem($px, $base: 16px) { @return math.div($px, $base) * 1rem; }`. Functions should be pure and return values; validate inputs with `@error`.

## Question 006

### Question
How do you generate utility classes from maps?

### Answer
Loop over a spacing map with `@each $key, $value in $spacers` and output `.m-#{$key} { margin: $value; }`. Keep generated sets small to control CSS size.

## Question 007

### Question
How do you output tokens as CSS custom properties?

### Answer
Loop over a token map inside `:root` and output `--#{$name}: #{$value};`, then use `var(--name)` in components. Interpolation is needed so Sass outputs values correctly.

## Question 008

### Question
Why is interpolation needed for some custom property values?

### Answer
Sass treats custom property values as unparsed text, so `--color: $primary;` outputs the literal text. Use `--color: #{$primary};` to insert the variable's value.

## Question 009

### Question
What are the risks of `@extend`?

### Answer
It merges selectors across the stylesheet, can produce unexpectedly large selector lists, does not work across media queries, and couples components. Mixins or utility classes are often clearer.

## Question 010

### Question
How do you handle color manipulation in modern Sass?

### Answer
Use `color.adjust`, `color.scale`, and `color.mix` from `sass:color`. Global functions like `lighten` and `darken` are deprecated. For runtime adjustments, CSS `color-mix()` is an alternative.

## Question 011

### Question
How do you lint SCSS?

### Answer
Use Stylelint with `stylelint-config-standard-scss` to enforce nesting depth, naming, property order, and disallow deprecated features. Run it in CI and editors.

## Question 012

### Question
How do you write accessible focus styles with mixins?

### Answer
Create a focus mixin using `:focus-visible` with sufficient contrast and offset, and include it in interactive components so focus behavior is consistent.

## Question 013

### Question
How do you migrate from `@import` to `@use`?

### Answer
Use the official Sass migrator tool, which rewrites imports to `@use` and adds namespaces, then fix configuration and global variable dependencies manually and compare compiled output.

## Question 014

### Question
How do you use lists in Sass?

### Answer
Lists are comma- or space-separated values. Functions in `sass:list` like `list.nth`, `list.append`, and `list.length` manipulate them, and `@each` iterates them.

## Question 015

### Question
How do you scope component styles?

### Answer
Use a root class per component with BEM naming, CSS Modules for automatic scoping in component frameworks, or framework-scoped styles. Avoid global element selectors in component files.

## Question 016

### Question
How do you handle themes in Sass?

### Answer
Generate theme classes from theme maps, output custom properties for each theme, or compile separate stylesheets per theme. Runtime switching requires custom properties.

## Question 017

### Question
What output styles does Sass support?

### Answer
`expanded` for readable CSS and `compressed` for minified production CSS. Use compressed output with source maps or a separate minifier for production.

## Question 018

### Question
How do you prevent duplicated CSS from mixins?

### Answer
Keep mixins small, avoid including large mixins in many selectors, use placeholder extension or shared classes for identical blocks, and inspect compiled output size.

## Question 019

### Question
How do you test Sass functions and mixins?

### Answer
Use tools like True to write unit tests in Sass, or compile fixtures and compare output snapshots in JavaScript test runners.

## Question 020

### Question
How do you handle vendor prefixes in Sass projects?

### Answer
Use Autoprefixer in PostCSS after Sass compilation, configured with browserslist. Avoid writing prefix mixins manually.

## Question 021

### Question
What is the `sass:meta` module?

### Answer
It provides introspection functions such as `meta.type-of`, `meta.load-css` for loading modules dynamically as CSS, and checks for whether variables or functions exist.

## Question 022

### Question
How does `meta.load-css` differ from `@use`?

### Answer
`meta.load-css` includes a module's CSS output inside a rule, enabling scoping styles under a selector, while `@use` loads members and outputs CSS at the top level once.

## Question 023

### Question
How do you write maintainable media queries?

### Answer
Use a breakpoint map with mixins, write mobile-first rules, keep queries close to the component styles, and consider container queries for component-level responsiveness.

## Question 024

### Question
How do you deal with deprecation warnings during compilation?

### Answer
Read them, fix deprecated syntax such as slash division and global color functions, use `--quiet-deps` only for third-party code, and track remaining warnings before major Sass releases.

## Question 025

### Question
How do you integrate Sass with component frameworks?

### Answer
Use `<style lang="scss">` in Vue or Svelte, `.module.scss` files in React with CSS Modules, or component stylesheets in Angular, sharing tokens via `@use` of a common module.
