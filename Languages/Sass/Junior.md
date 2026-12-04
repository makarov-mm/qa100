# Sass and SCSS — Junior

## Question 001

### Question
How do SCSS and the indented Sass syntax relate?

### Answer
They are two syntaxes for the Sass stylesheet language. SCSS uses braces and semicolons, while the indented syntax uses indentation.

## Question 002

### Question
What is Sass?

### Answer
A CSS preprocessor that adds variables, nesting, mixins, functions, modules, and control flow, compiled to CSS. Dart Sass is the primary implementation; LibSass and Ruby Sass are deprecated.

## Question 003

### Question
How do you declare and use variables?

### Answer
`$primary: #0a66c2;` and `color: $primary;`. Variables are block scoped. `!default` assigns a value only if the variable is not already set, enabling configuration of libraries.

## Question 004

### Question
How does nesting work in SCSS?

### Answer
Nested rules generate descendant selectors, and `&` refers to the parent selector for pseudo-classes, modifiers, and BEM suffixes like `&__title`. Keep nesting shallow.

## Question 005

### Question
What is a partial?

### Answer
A file whose name starts with an underscore, like `_variables.scss`, that is not compiled on its own but loaded by other files with `@use` or `@forward`.

## Question 006

### Question
What does `@use` do?

### Answer
It loads another Sass file as a module with a namespace, like `@use "tokens";` and `tokens.$primary`. Each module is loaded once, and members are not leaked globally. It replaces `@import`.

## Question 007

### Question
Why is `@import` deprecated?

### Answer
It makes all variables, mixins, and functions global, can include files multiple times, and makes it unclear where names come from. Dart Sass deprecated it in favor of `@use` and `@forward`, with removal planned.

## Question 008

### Question
What is a mixin?

### Answer
A reusable block of declarations defined with `@mixin` and included with `@include`, optionally with arguments and default values, like `@mixin focus-ring($color: $primary)`.

## Question 009

### Question
What is the difference between a mixin and a function?

### Answer
A function returns a value with `@return` and is used in expressions, like `rem(16px)`. A mixin outputs declarations or rules. Use functions for calculations and mixins for style blocks.

## Question 010

### Question
What does `@extend` do?

### Answer
It makes one selector inherit the styles of another by adding it to the other selector's rules. Placeholder selectors like `%button-base` exist only for extending. Overuse can create large, confusing selector groups.

## Question 011

### Question
What are placeholder selectors?

### Answer
Selectors starting with `%` that produce no output unless extended. They let you define shared styles without generating unused classes.

## Question 012

### Question
How do you compile Sass?

### Answer
Use the `sass` npm package or Dart Sass CLI, such as `sass src/main.scss dist/main.css --style=compressed`, or build tool integrations in Vite and webpack.

## Question 013

### Question
What are maps in Sass?

### Answer
Key-value collections like `$breakpoints: (sm: 576px, md: 768px);` accessed with `map.get($breakpoints, md)` from the `sass:map` module. They organize tokens and scales.

## Question 014

### Question
What are built-in modules?

### Answer
Modules like `sass:math`, `sass:color`, `sass:map`, `sass:list`, and `sass:string` provide namespaced functions, such as `math.div` for division and `color.adjust` for color manipulation.

## Question 015

### Question
Why must division use `math.div`?

### Answer
The slash is ambiguous in CSS, for example in `font: 12px/1.5` or `grid-area`. Dart Sass deprecated slash as division; use `math.div($a, $b)` or CSS `calc()`.

## Question 016

### Question
How do you write a loop in Sass?

### Answer
Use `@each $name, $value in $map`, `@for $i from 1 through 5`, or `@while`. Loops generate repetitive rules like utility classes.

## Question 017

### Question
How do conditionals work?

### Answer
`@if`, `@else if`, and `@else` choose output based on expressions, often inside mixins and functions to handle variants.

## Question 018

### Question
How do you interpolate values into selectors and properties?

### Answer
Use `#{}`: `.icon-#{$name}` or `margin-#{$side}: 0`. Interpolation also works in media queries and strings.

## Question 019

### Question
What comments does Sass support?

### Answer
`//` comments are removed from output, and `/* */` comments are kept unless compressed output style is used. `/*! */` comments survive compression.

## Question 020

### Question
How do you write responsive breakpoint mixins?

### Answer
Define a breakpoints map and a mixin using `@media (min-width: map.get($breakpoints, $name)) { @content; }`. `@content` inserts the block passed when including the mixin.

## Question 021

### Question
What is `@content`?

### Answer
A placeholder in a mixin where the caller's block of styles is inserted, enabling wrappers like media queries or state selectors around custom rules.

## Question 022

### Question
How do Sass variables differ from CSS custom properties?

### Answer
Sass variables are compile-time values that disappear in output. CSS custom properties exist at runtime, inherit through the DOM, and can change with JavaScript or media queries.

## Question 023

### Question
How do you organize a Sass project?

### Answer
Use partials for tokens, functions, mixins, base styles, components, and utilities, with an entry file that loads them with `@use` in a clear order. The 7-1 pattern is one common structure.

## Question 024

### Question
How do you debug Sass?

### Answer
Use source maps in browser developer tools, `@debug` to print values during compilation, `@warn` for warnings, and `@error` to stop compilation with a message.

## Question 025

### Question
How do frameworks like Bootstrap use Sass?

### Answer
Bootstrap 5 ships Sass sources with `!default` variables and maps that you override before loading its modules, allowing custom themes and including only needed components.
