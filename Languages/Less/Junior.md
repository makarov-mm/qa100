# Less — Junior

## Question 001

### Question
What does a Less compiler produce?

### Answer
It evaluates Less source into CSS that the browser can apply. Inspect the generated CSS when diagnosing a browser-side cascade issue.

## Question 002

### Question
What is Less?

### Answer
A CSS preprocessor that adds variables, nesting, mixins, operations, and functions to CSS. Less files compile to plain CSS with the `lessc` compiler or build tool plugins. Bootstrap 3 popularized it.

## Question 003

### Question
How do you declare and use variables in Less?

### Answer
Declare with `@primary: #0a66c2;` and use as `color: @primary;`. Variables are resolved at compile time and are lazily evaluated, so the last definition in a scope wins.

## Question 004

### Question
How does nesting work?

### Answer
Child selectors can be written inside parent rules: `.nav { a { color: @link; } }` compiles to `.nav a`. It groups related styles but can create long, specific selectors if overused.

## Question 005

### Question
What does the `&` operator do?

### Answer
It refers to the parent selector, enabling `&:hover`, `&.active`, or BEM-like `&__title` to generate `.button:hover` or `.card__title`.

## Question 006

### Question
What is a mixin in Less?

### Answer
A rule set reused by including it in other rules, such as `.rounded()` with `border-radius`. Mixins with parentheses are not output to CSS themselves.

## Question 007

### Question
How do parameterized mixins work?

### Answer
Mixins accept arguments with defaults: `.button(@bg: @primary; @fg: #fff) { background: @bg; color: @fg; }`. Use semicolons as separators when values contain commas.

## Question 008

### Question
What operations does Less support?

### Answer
Arithmetic on numbers, colors, and units, such as `@gutter * 2` or `@width - 10px`. Since Less 4, division requires parentheses by default to avoid ambiguity with CSS shorthand.

## Question 009

### Question
What color functions are available?

### Answer
`lighten`, `darken`, `fade`, `mix`, `saturate`, `spin`, and others generate color variants at compile time, like `darken(@primary, 10%)` for hover states.

## Question 010

### Question
How do you split Less into multiple files?

### Answer
Use `@import "variables.less";`. Imports are combined at compile time into one CSS output. Options like `(reference)` import a file without outputting its rules unless used.

## Question 011

### Question
What are Less comments?

### Answer
Block comments `/* */` are kept in the CSS output, while single-line comments `//` are removed during compilation.

## Question 012

### Question
How do you compile Less?

### Answer
Install the `less` npm package and run `lessc styles.less styles.css`, or use plugins for webpack, Vite, or Gulp. Minify and generate source maps for production and debugging.

## Question 013

### Question
What are source maps, and why use them?

### Answer
They map compiled CSS back to the original Less files and lines, letting browser developer tools show where a rule was written.

## Question 014

### Question
What is string interpolation in Less?

### Answer
`@{var}` inserts variable values into selectors, property names, URLs, or strings, such as `.icon-@{name}` or `url("@{base}/logo.svg")`.

## Question 015

### Question
What are escaping and `~"..."` used for?

### Answer
`~"calc(100% - 10px)"` outputs the string as-is without Less evaluating it, useful for values Less would otherwise try to process. Modern Less handles `calc` better, but escaping is still used for special syntax.

## Question 016

### Question
How do media queries work with nesting?

### Answer
Media queries can be nested inside rules, and Less bubbles them up into proper `@media` blocks, keeping responsive styles next to the component.

## Question 017

### Question
What is the difference between Less variables and CSS custom properties?

### Answer
Less variables exist only at compile time and are replaced with values. CSS custom properties exist at runtime, cascade, and can change with JavaScript or media queries.

## Question 018

### Question
What are guards in Less?

### Answer
Conditions on mixins, like `.mixin(@a) when (lightness(@a) > 50%) { color: black; }`, that choose output based on values, acting like if statements.

## Question 019

### Question
How do you extend another rule?

### Answer
`&:extend(.button);` adds the current selector to the `.button` rule's selector list, sharing styles without duplicating declarations. It can create unexpected selector combinations if overused.

## Question 020

### Question
Why keep nesting shallow?

### Answer
Deep nesting produces long, specific selectors that are hard to override and tied to HTML structure. Keeping nesting to two or three levels keeps CSS maintainable.

## Question 021

### Question
How do you organize a Less codebase?

### Answer
Separate variables, mixins, base styles, components, and utilities into files, import them from a main file in a defined order, and use naming conventions like BEM.

## Question 022

### Question
How do you use Less with a framework like Bootstrap 3?

### Answer
Import Bootstrap's Less sources, override variables before compiling, and import only needed components to reduce output size.

## Question 023

### Question
What does the compiled output look like for nested pseudo-classes?

### Answer
`.link { &:hover { color: red; } }` becomes `.link:hover { color: red; }`. Checking compiled output helps understand specificity and size.

## Question 024

### Question
Is Less still widely used?

### Answer
It remains in legacy projects and some frameworks and themes, but many new projects use Sass, PostCSS, or native CSS features like custom properties and nesting. Knowing Less helps maintain older codebases.

## Question 025

### Question
How do you debug Less compilation errors?

### Answer
Read the compiler's file and line information, check for missing semicolons, undefined variables, wrong division syntax under Less 4, and incorrect import paths.
