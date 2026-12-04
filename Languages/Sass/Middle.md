# Sass and SCSS — Middle

## Question 001

### Question
Why might a stylesheet library expose a small set of configurable tokens?

### Answer
Stable tokens let themes vary supported choices while components keep implementation details private. Compile multiple themes to test the supported combinations.

## Question 002

### Question
How do you design a Sass module structure for a design system?

### Answer
Create a tokens module, a functions and mixins module, and component modules, forward public APIs through an index file, keep private helpers private, and allow configuration through `!default` variables with `@use ... with`.

## Question 003

### Question
How do you generate both compile-time and runtime tokens?

### Answer
Keep source tokens in Sass maps, generate CSS custom properties for runtime use, and provide Sass functions that return `var(--token)` references for component styles, so themes can change at runtime.

## Question 004

### Question
How do you keep compiled CSS small?

### Answer
Limit generated utilities, avoid large mixins included repeatedly, prefer custom properties for variants, remove unused components from the entry file, and analyze output with size tools.

## Question 005

### Question
How do you handle breaking changes in Dart Sass releases?

### Answer
Follow deprecation warnings, use the `--fatal-deprecation` option in CI to catch issues early, run the migrator for syntax changes, and test compiled output after upgrades.

## Question 006

### Question
How do you combine Sass with PostCSS?

### Answer
Compile Sass to CSS, then use PostCSS for autoprefixing, minification, and polyfills. Configure the bundler to chain loaders in the correct order and preserve source maps.

## Question 007

### Question
How do you make component styles configurable without global variables?

### Answer
Expose module configuration through `@use ... with`, or define component-level custom properties with defaults that consumers override in CSS. Custom properties avoid recompilation.

## Question 008

### Question
How do you implement dark mode with Sass?

### Answer
Define light and dark token maps, output them as custom properties under `:root` and a `[data-theme="dark"]` selector or `prefers-color-scheme` media query, and use only semantic tokens in components.

## Question 009

### Question
How do you avoid specificity problems in a Sass codebase?

### Answer
Use flat class selectors with BEM, avoid nesting for structure, avoid `@extend` across components, keep utilities last in the cascade or in a later cascade layer, and lint selector complexity.

## Question 010

### Question
How do you introduce cascade layers in a Sass project?

### Answer
Wrap output in `@layer reset, base, components, utilities;` and place each part in its layer. Sass passes `@layer` through to CSS, and layers order the cascade without specificity tricks.

## Question 011

### Question
How do you structure responsive typography?

### Answer
Use a type scale map, generate `clamp()` values with Sass functions for fluid sizes, and output them as custom properties so components reference consistent tokens.

## Question 012

### Question
How do you test visual output of Sass changes?

### Answer
Diff compiled CSS in pull requests, run visual regression tests on a component gallery across breakpoints and themes, and unit test complex functions with True.

## Question 013

### Question
How do you share Sass between multiple applications?

### Answer
Publish a package with forwarded entry points, document configuration options and tokens, version semantically, and avoid exposing internal partials that consumers could depend on.

## Question 014

### Question
How do you handle RTL with Sass?

### Answer
Prefer logical properties in source styles, use mixins only where logical properties are insufficient, or generate RTL builds with tools like RTLCSS.

## Question 015

### Question
How do you migrate from Node Sass or LibSass to Dart Sass?

### Answer
Replace the dependency, fix syntax and behavior differences such as division and deprecated functions, update build tool configuration, and compare compiled output.

## Question 016

### Question
How do you speed up Sass compilation in large projects?

### Answer
Use the modern Dart Sass compiler API or embedded Sass with persistent compilation, reduce unnecessary loading of large modules, avoid heavy loops, and cache builds in development.

## Question 017

### Question
How do you document a Sass library?

### Answer
Use SassDoc comments for functions, mixins, and variables, generate documentation, and provide a living style guide showing components and tokens.

## Question 018

### Question
How do you validate mixin arguments?

### Answer
Check types with `meta.type-of`, ranges with conditions, and raise `@error` with descriptive messages, so misuse fails at compile time rather than producing broken CSS.

## Question 019

### Question
How do you handle legacy code that relies on global `@import` behavior?

### Answer
Migrate incrementally: convert leaf partials to modules, introduce index files that forward members, update consumers to `@use`, and temporarily allow globals only in a compatibility layer.

## Question 020

### Question
How do you choose between Sass mixins and utility classes?

### Answer
Mixins keep markup semantic and allow parameters but duplicate CSS. Utility classes reduce CSS size but put styling in markup. Many systems use components built with mixins plus a limited set of utilities.

## Question 021

### Question
How do you prevent unused tokens from accumulating?

### Answer
Track token usage with search or tooling, remove unused ones in planned releases, and require token changes to go through design system reviews.

## Question 022

### Question
How do you implement container queries in Sass projects?

### Answer
Write native `@container` rules, possibly with mixins for named breakpoints, and set `container-type` on component wrappers. Sass passes them through unchanged.

## Question 023

### Question
How do you ensure accessibility through shared Sass?

### Answer
Encode contrast-compliant color pairs as tokens, provide focus-visible and reduced-motion mixins, support forced colors media queries, and test themes with accessibility tools.

## Question 024

### Question
How do you handle source maps in production?

### Answer
Generate source maps for debugging, upload them to error-monitoring tools or serve them only to authorized users if styles are proprietary, and ensure they match deployed files.

## Question 025

### Question
How do you prevent styling regressions in a monorepo with shared Sass?

### Answer
Run visual tests for affected applications when shared styles change, version shared packages or use change detection, and review compiled CSS diffs.
