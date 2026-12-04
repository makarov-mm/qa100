# Less — Senior

## Question 001

### Question
How would you verify a migration away from a legacy Less theme?

### Answer
Compile representative themes before and after the change, compare important selectors and computed styles, and inspect components across interaction states.

## Question 002

### Question
When should a project move away from Less?

### Answer
When native CSS covers needed features such as custom properties, nesting, and color functions, when the team prefers Sass or PostCSS, or when Less tooling slows builds. Migration should be justified by maintenance cost, not trend.

## Question 003

### Question
How would you plan a migration from Less to native CSS or Sass?

### Answer
Inventory variables, mixins, and generated rules, map tokens to custom properties, rewrite components incrementally, keep the compiled output comparable, and use visual regression tests to verify each step.

## Question 004

### Question
How do you verify a migration produces equivalent styling?

### Answer
Compare normalized compiled CSS where possible, run visual regression tests on a component gallery and key pages across breakpoints and themes, and review computed styles for critical components.

## Question 005

### Question
How do you manage a legacy theme used by many applications?

### Answer
Version it, freeze breaking changes, provide a deprecation path for variables and classes, test consuming applications in CI, and document migration guides.

## Question 006

### Question
How do you reduce risk when changing shared mixins?

### Answer
Search all usages, add snapshot tests of compiled output for representative cases, roll out changes in a new mixin version when behavior changes, and deprecate the old one.

## Question 007

### Question
How do you decide between generating CSS at build time and runtime theming?

### Answer
Build-time generation creates smaller, static CSS per theme but requires rebuilding for changes. Runtime custom properties allow switching themes without rebuilds at a small cost. White-label products usually need runtime theming.

## Question 008

### Question
How do you set CSS architecture standards across teams using Less?

### Answer
Define naming conventions, nesting limits, token usage, file organization, and linting rules, provide templates and shared libraries, and review compliance in code reviews.

## Question 009

### Question
How do you measure CSS quality in a Less codebase?

### Answer
Track compiled CSS size, number of unique colors and font sizes, maximum specificity, unused rules, and visual regression failures over time.

## Question 010

### Question
How do you coordinate design tokens between designers and Less code?

### Answer
Export tokens from design tools into a neutral format and generate Less variables and CSS custom properties from it, so both sides use the same source of truth.

## Question 011

### Question
How do you handle performance budgets for CSS?

### Answer
Set limits on CSS size per page and critical CSS size, fail builds when exceeded, and analyze growth from new components or mixins.

## Question 012

### Question
How do you manage accessibility in a Less theme?

### Answer
Ensure token pairs meet contrast requirements, provide visible focus styles, support reduced motion and forced colors in output CSS, and test themes with accessibility tools.

## Question 013

### Question
How do you handle multi-brand theming in Less?

### Answer
Keep brand-specific token files, compile per brand or output brand custom properties, and ensure components reference only semantic tokens so brands differ only in values.

## Question 014

### Question
How do you prevent regressions when upgrading the Less compiler?

### Answer
Compile with both versions, diff outputs, investigate differences in math, imports, and functions, and run visual tests before switching.

## Question 015

### Question
How do you decide which legacy mixins to keep?

### Answer
Remove mixins that duplicate native CSS features like vendor prefixes or simple calculations, keep those encoding design decisions, and replace complex generators with simpler utilities.

## Question 016

### Question
How do you plan CSS for performance-sensitive applications?

### Answer
Keep selectors simple, avoid large global stylesheets, deliver critical CSS first, lazy-load component styles, and avoid expensive effects in frequently repainted areas.

## Question 017

### Question
How do you onboard developers to a Less codebase?

### Answer
Explain token structure, mixin library, naming conventions, and build setup, show compiled output for common patterns, and provide a component gallery as reference.

## Question 018

### Question
How do you approach governance for a shared stylesheet library?

### Answer
Define owners, contribution guidelines, review processes for visual changes, release schedules, and support policies for consuming teams.

## Question 019

### Question
How do you deal with conflicting styles from multiple Less libraries?

### Answer
Scope library styles under prefixes or containers, load order deliberately, use cascade layers in output CSS where possible, and avoid global element selectors in libraries.

## Question 020

### Question
How do you document deprecations in a stylesheet library?

### Answer
Mark deprecated variables and mixins with comments and changelog entries, emit warnings through custom functions or lint rules, and provide replacements and removal timelines.

## Question 021

### Question
How do you balance preprocessor features with CSS standards?

### Answer
Prefer native CSS where support allows, use preprocessors for build-time conveniences that CSS lacks, and avoid patterns that make future migration harder.

## Question 022

### Question
How do you test themes across browsers?

### Answer
Run visual tests on supported browsers, check feature support for custom properties and new CSS functions, and provide fallbacks where needed.

## Question 023

### Question
What risks come with generated CSS frameworks in legacy themes?

### Answer
Large unused output, high specificity, and hidden coupling between generated classes and markup. Audit usage and remove generated sets that are not used.

## Question 024

### Question
How do you make CSS changes reviewable?

### Answer
Include compiled CSS diffs or screenshot comparisons in pull requests, keep changes small, and document visual intent so reviewers can verify outcomes.

## Question 025

### Question
What does a healthy Less codebase look like to you?

### Answer
Clear token structure, shallow nesting, small focused mixins, linting in CI, compiled output size under control, visual regression tests, custom properties for runtime theming, and a migration plan aligned with native CSS.
