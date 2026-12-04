# Sass and SCSS — Senior

## Question 001

### Question
How would you detect a Sass refactor that changes generated CSS behavior?

### Answer
Compare generated selectors, rule order, and resulting computed styles on representative components. Equal design-token values alone do not guarantee the same cascade.

## Question 002

### Question
How do you decide whether a project still needs Sass?

### Answer
Native CSS now provides custom properties, nesting, color functions, and cascade layers. Sass remains useful for modules, loops, functions, and compile-time token generation. Keep Sass if those features add clear value; otherwise simplify toward native CSS.

## Question 003

### Question
How do you plan a Sass architecture for a multi-product design system?

### Answer
Separate tokens, foundations, components, and utilities into modules with clear public APIs, generate runtime custom properties for theming, publish versioned packages, and document configuration and migration paths.

## Question 004

### Question
How do you manage breaking changes in a shared Sass library?

### Answer
Use semantic versioning, deprecate members with `@warn` before removing them, provide migration guides and automated codemods where possible, and test consuming applications before release.

## Question 005

### Question
How do you verify that a refactor did not change generated CSS behavior?

### Answer
Compile before and after with the same settings, normalize and diff output, investigate any differences, and run visual regression tests for components and pages. Semantic changes like selector order can matter even when declarations match.

## Question 006

### Question
How do you enforce Sass standards across teams?

### Answer
Provide shared Stylelint configurations, templates, and documentation, run linting and compilation with deprecation checks in CI, and review style architecture in design system governance.

## Question 007

### Question
How do you approach multi-brand theming at scale?

### Answer
Keep brand token sets in data files, generate Sass maps and CSS custom properties per brand, and ensure components use only semantic tokens. Validate contrast and completeness of each brand set automatically.

## Question 008

### Question
How do you synchronize design tokens with design tools?

### Answer
Store tokens in a neutral format such as the Design Tokens Community Group format, generate Sass and platform outputs with Style Dictionary or similar tools, and update design tools from the same source.

## Question 009

### Question
How do you measure the health of a Sass codebase?

### Answer
Track compiled CSS size, deprecation warnings, number of unique values outside tokens, selector specificity, lint violations, and visual regression stability.

## Question 010

### Question
How do you reduce CSS delivered to users in large applications?

### Answer
Split styles by route or component, avoid shipping full libraries when only parts are used, generate critical CSS, and remove unused styles with careful safelists.

## Question 011

### Question
How do you plan the removal of `@import` before it is dropped?

### Answer
Inventory remaining imports, run the module migrator, refactor libraries to expose forwarded APIs, update consumers, and enforce `@use` with lint rules and fatal deprecations in CI.

## Question 012

### Question
How do you handle CSS architecture for micro-frontends using Sass?

### Answer
Share tokens through custom properties rather than compile-time globals, scope component styles, avoid global resets per micro-frontend, and align versions of the shared Sass package.

## Question 013

### Question
How do you approach accessibility compliance in a Sass-based design system?

### Answer
Encode accessibility in tokens and mixins, test components for contrast, focus visibility, and motion preferences, support forced colors, and include accessibility checks in release criteria.

## Question 014

### Question
How do you balance customization flexibility with consistency?

### Answer
Expose a limited set of configuration tokens, keep component internals private, and provide documented extension points. Too much configurability leads to inconsistent products and fragile upgrades.

## Question 015

### Question
How do you review Sass changes effectively?

### Answer
Check module boundaries, token usage, generated output size, specificity, accessibility mixin usage, and deprecation warnings, and include screenshots or visual test results.

## Question 016

### Question
How do you migrate a design system from Sass variables to CSS custom properties?

### Answer
Output existing tokens as custom properties, update components to reference `var()` with Sass helper functions, keep Sass values as defaults, and test themes and fallbacks in supported browsers.

## Question 017

### Question
How do you handle browser support decisions for CSS output?

### Answer
Base decisions on analytics and browserslist, use `@supports` for progressive enhancement, and avoid generating fallbacks for browsers you no longer support.

## Question 018

### Question
How do you onboard developers to a large Sass system?

### Answer
Explain module structure, tokens, configuration, and naming conventions, provide examples of building a new component, and review early contributions closely.

## Question 019

### Question
How do you prevent design system styles from being overridden inconsistently?

### Answer
Provide supported customization APIs through tokens and modifiers, place design system styles in a defined cascade layer, discourage deep selector overrides, and audit products for overrides.

## Question 020

### Question
How do you test Sass libraries in CI?

### Answer
Compile all entry points with fatal deprecations, run unit tests for functions and mixins, compare compiled snapshots, build a component gallery, and run visual and accessibility tests.

## Question 021

### Question
How do you deal with long compile times in a monorepo?

### Answer
Use the modern compiler API with caching, compile only affected packages, avoid loading large modules unnecessarily, and split entry points.

## Question 022

### Question
What risks come from heavy use of Sass loops and generated utilities?

### Answer
Large CSS output, many unused classes, and markup tightly coupled to generated names. Generate only what products need and measure usage.

## Question 023

### Question
How do you plan for future CSS features in a Sass codebase?

### Answer
Write standard CSS where possible, let Sass pass through new syntax, avoid Sass features that conflict with CSS syntax, and keep up with Dart Sass releases that align with CSS evolution.

## Question 024

### Question
How do you mentor developers on CSS architecture with Sass?

### Answer
Teach module systems, tokens, specificity management, and when to use mixins versus utilities, review code for deep nesting and global leaks, and share compiled output examples.

## Question 025

### Question
What does a healthy Sass codebase look like to you?

### Answer
Module-based structure with `@use` and `@forward`, semantic tokens exposed as custom properties, shallow nesting, no deprecation warnings, linting and visual tests in CI, documented APIs, and controlled CSS size.
