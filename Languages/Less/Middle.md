# Less — Middle

## Question 001

### Question
How can nested rules unexpectedly increase selector specificity?

### Answer
Nesting can emit longer selectors containing multiple ancestor classes. Inspect the compiled selector and compare its specificity with the competing rule.

## Question 002

### Question
How do you design a token system in Less for a large theme?

### Answer
Separate primitive tokens like palette colors from semantic tokens like `@color-surface`, reference only semantic tokens in components, and output them as CSS custom properties for runtime overrides.

## Question 003

### Question
How do you keep a Less codebase performant to compile?

### Answer
Avoid deeply recursive mixins generating huge outputs, import libraries by reference, split builds per entry point, and cache builds in development. Compilation time grows with output size and recursion depth.

## Question 004

### Question
How do you analyze the compiled CSS for problems?

### Answer
Inspect output size, duplicate declarations, selector specificity, and unused rules with tools like CSS Stats or PurgeCSS reports. Problems often come from mixins and nesting patterns.

## Question 005

### Question
How do you combine Less with PostCSS?

### Answer
Compile Less first, then run PostCSS for autoprefixing, minification, and future CSS features. Keep each tool responsible for its part to avoid duplicated transformations.

## Question 006

### Question
How do you handle vendor prefixes?

### Answer
Use Autoprefixer with a browserslist configuration instead of prefix mixins in Less. Remove legacy prefix mixins during maintenance to simplify code.

## Question 007

### Question
How do you manage overrides of a third-party Less library?

### Answer
Override variables after importing the library defaults, place component overrides in separate files loaded after the library, avoid editing vendor files, and document overrides for future upgrades.

## Question 008

### Question
How do you implement right-to-left support in Less?

### Answer
Use logical CSS properties where possible, or generate RTL builds with tools like RTLCSS on compiled CSS. Avoid hardcoded left and right values in mixins.

## Question 009

### Question
How do you refactor deeply nested Less?

### Answer
Flatten selectors to single classes with naming conventions, move structural relationships into class names, check compiled specificity, and run visual regression tests after each step.

## Question 010

### Question
How do you generate utility classes in Less?

### Answer
Use recursive guarded mixins or maps with `each()` (Less 3.7+) to iterate over scales and output classes like `.p-1` to `.p-5`. Keep generated sets small to control CSS size.

## Question 011

### Question
How does `each()` work?

### Answer
`each(@list, { .m-@{key} { margin: @value; } })` iterates over lists or maps, with `@key`, `@value`, and `@index` available in the ruleset. It replaces many recursive mixin patterns.

## Question 012

### Question
What are common causes of specificity wars in Less projects?

### Answer
Nested selectors, id selectors, overuse of `!important`, and extend combining selectors unexpectedly. Establish low-specificity conventions and cascade layers in output CSS where supported.

## Question 013

### Question
How do you introduce CSS custom properties into an existing Less theme?

### Answer
Output semantic variables as custom properties at the root, replace direct Less variable usage in components with `var()`, keep Less variables as sources of default values, and test theme switching.

## Question 014

### Question
How do you version and distribute a Less-based theme?

### Answer
Publish compiled CSS and optionally Less sources as an npm package, document variables consumers may override, follow semantic versioning, and include changelogs for visual changes.

## Question 015

### Question
How do you test mixins?

### Answer
Compile small fixture files that use mixins with different arguments and compare the generated CSS against expected snapshots in automated tests.

## Question 016

### Question
How do you handle images and fonts referenced from Less?

### Answer
Use relative URLs with build tools that rewrite and fingerprint assets, keep paths configurable through variables, and verify that compiled CSS resolves URLs relative to the output location.

## Question 017

### Question
How do you deal with the lack of type checking in Less?

### Answer
Use linting, naming conventions for units and token types, guards for validating mixin inputs, and snapshot tests of compiled output to catch accidental changes.

## Question 018

### Question
How do you optimize CSS delivery for Less-built sites?

### Answer
Split CSS per page or component bundle, extract critical CSS, minify, remove unused rules with PurgeCSS where safe, and cache with content hashes.

## Question 019

### Question
How do you migrate from Less 2 to Less 4?

### Answer
Address math mode changes for division, removal of inline JavaScript by default, stricter imports, and plugin compatibility. Compare compiled CSS before and after to find unintended changes.

## Question 020

### Question
How do you combine Less with component frameworks?

### Answer
Use per-component Less files with CSS Modules or scoped styles where the framework supports them, sharing tokens through imports or custom properties.

## Question 021

### Question
How do you document a Less theme for other developers?

### Answer
List tokens and their purpose, mixins with parameters and examples, component class conventions, and a living style guide showing rendered components.

## Question 022

### Question
How do you prevent unused CSS from accumulating?

### Answer
Track component usage, remove styles together with deleted components, run coverage tools on representative pages, and require cleanup in code reviews.

## Question 023

### Question
What are the trade-offs between Less mixins and CSS utility classes?

### Answer
Mixins keep markup clean but duplicate CSS in output. Utility classes keep CSS small but move styling into markup. Many teams combine semantic components with a small utility set.

## Question 024

### Question
How do you handle dark mode in a Less theme?

### Answer
Generate dark values for semantic tokens, output them as custom properties under a theme selector or `prefers-color-scheme` media query, and ensure components use only semantic tokens.

## Question 025

### Question
How do you diagnose why a compiled rule differs from expectations?

### Answer
Use source maps to locate the origin, check variable scope and lazy evaluation, inspect mixin guards and imports order, and compile isolated snippets to reproduce.
