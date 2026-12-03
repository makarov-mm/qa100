# CSS Senior Interview Questions

Lead styling architecture and design systems across products, balancing consistency, performance, accessibility, and team autonomy.

## Question 001

### Question
How do you choose a styling approach for a large organization?

### Answer
Evaluate team skills, framework, server rendering needs, performance, and design system maturity. Options include CSS Modules with tokens, utility-first frameworks, zero-runtime CSS-in-JS, or plain CSS with layers and scoping. Consistency across teams matters more than the specific choice.

## Question 002

### Question
How do you design a token architecture for multiple platforms?

### Answer
Separate primitive tokens like color palettes from semantic tokens like `surface` or `danger`, and component tokens where needed. Store them in a neutral format, generate CSS, iOS, and Android outputs with tools like Style Dictionary, and version them so products upgrade deliberately.

## Question 003

### Question
How do you migrate a legacy stylesheet with high specificity and `!important` everywhere?

### Answer
Inventory and measure usage, wrap legacy CSS in a low-priority cascade layer so new component styles win without escalation, introduce tokens, migrate components incrementally, and delete legacy rules as pages move. Visual regression tests protect against breakage.

## Question 004

### Question
How do you make a design system usable by many teams without forks?

### Answer
Provide well-documented, accessible, composable components with escape hatches through tokens and slots, respond quickly to contributions and requests, version releases with clear changelogs and codemods, and measure adoption. Forks happen when the system blocks teams.

## Question 005

### Question
How do you balance design consistency with product team autonomy?

### Answer
Standardize foundations such as tokens, typography, and core components, and allow product-specific components that follow the guidelines. Governance through design reviews and contribution processes works better than strict prohibitions.

## Question 006

### Question
How do you set CSS performance budgets?

### Answer
Limit total CSS transferred and render-blocking CSS, track unused CSS ratios, and monitor style recalculation and layout times in performance profiles of key pages. Enforce budgets in CI and review heavy visual effects for low-end devices.

## Question 007

### Question
How do you approach accessibility at the CSS level across products?

### Answer
Bake contrast-compliant token pairs, focus indicators, reduced-motion handling, forced-colors support, text resizing up to 200% without loss, and minimum target sizes into the design system. Audit products for overrides that break these defaults.

## Question 008

### Question
How do you handle CSS for micro-frontends?

### Answer
Prevent style leakage with scoping via shadow DOM, CSS Modules, or prefixed class names, share tokens through custom properties at the root, avoid global resets in individual micro-frontends, and coordinate shared component library versions to avoid duplicated styles.

## Question 009

### Question
How do you evaluate new CSS features for production use?

### Answer
Check browser support against your audience data, Baseline status, and progressive enhancement options with `@supports`. Use features that degrade gracefully early, and wait for broad support or polyfills for features that break layouts when missing.

## Question 010

### Question
What is Baseline, and how does it help decisions?

### Answer
A label from the web platform community indicating features supported across major browsers: newly available or widely available after 30 months. It gives teams a shared, simple standard for deciding when features are safe to use without fallbacks.

## Question 011

### Question
How do you test visual quality across browsers and devices at scale?

### Answer
Combine component-level visual regression tests, cross-browser end-to-end screenshots on key pages, real device testing for touch and performance, and monitoring of user-reported issues. Prioritize the browsers and viewports in your analytics.

## Question 012

### Question
How do you handle theming for white-label products?

### Answer
Expose a constrained set of semantic tokens customers can change, validate contrast automatically when themes are configured, generate theme CSS at build or request time, and keep layout and component structure fixed to preserve usability.

## Question 013

### Question
How do you manage CSS in server-rendered and streaming architectures?

### Answer
Ensure styles for streamed components arrive before or with their markup to avoid flashes of unstyled content, deduplicate styles across chunks, and extract critical CSS per route. Zero-runtime solutions simplify this compared with runtime CSS-in-JS.

## Question 014

### Question
Why have many teams moved away from runtime CSS-in-JS?

### Answer
Runtime libraries generate and inject styles during rendering, adding JavaScript cost, slowing hydration, and complicating server components and streaming. Zero-runtime tools and CSS Modules provide scoping without that runtime overhead.

## Question 015

### Question
How do you ensure motion design is accessible and performant?

### Answer
Define motion tokens for durations and easing, animate only transform and opacity where possible, provide reduced-motion alternatives, avoid parallax and large movement triggers for vestibular disorders, and test animations on low-end devices.

## Question 016

### Question
How do you review CSS in code reviews?

### Answer
Check token usage instead of hard-coded values, specificity and scoping, responsiveness with container or media queries, accessibility of focus and contrast, unnecessary overrides, and performance of animations. Encourage deleting CSS as much as adding it.

## Question 017

### Question
How do you clean up unused CSS safely?

### Answer
Use coverage tools in DevTools and build-time analysis, but beware dynamically generated class names. Track class usage across templates, remove in small batches with visual regression tests, and scope styles per component so deleting a component deletes its CSS.

## Question 018

### Question
How would you plan a redesign rollout across a large application?

### Answer
Implement new tokens and components behind a theme switch, migrate shared layout and components first, roll out per section with feature flags, gather feedback, and keep old and new themes coexisting temporarily through token mapping rather than duplicate stylesheets.

## Question 019

### Question
What CSS knowledge should every front-end engineer have, in your view?

### Answer
The cascade, specificity, and layers; the box model; flexbox and grid; responsive techniques including container queries; custom properties; accessibility basics like focus and contrast; and rendering performance. Framework-specific tooling builds on these fundamentals.

## Question 020

### Question
How do you handle typography at scale?

### Answer
Define a type scale as tokens using fluid sizes with `clamp()`, set line lengths and line heights for readability, limit font families and weights, load fonts efficiently, and support localization including scripts with different metrics.

## Question 021

### Question
How do you approach CSS for data-dense enterprise applications?

### Answer
Prioritize compact but readable density modes, consistent alignment with grid and subgrid, sticky headers and columns for tables, virtualization for large lists, and keyboard focus visibility. Density tokens allow users to choose comfortable or compact layouts.

## Question 022

### Question
How do you decide between CSS animations and JavaScript animation libraries?

### Answer
Use CSS transitions and keyframes for simple state changes, the Web Animations API for dynamic control, and libraries for complex sequenced or physics-based animations. Keep performance and reduced-motion handling consistent regardless of the tool.

## Question 023

### Question
How do you measure the success of a design system's CSS layer?

### Answer
Adoption across products, reduction in custom CSS per product, visual consistency audits, accessibility defect rates, bundle size trends, and time to build new screens. Survey teams about pain points regularly.

## Question 024

### Question
How do you handle browser bugs and inconsistencies in shared components?

### Answer
Isolate workarounds inside components with comments linking to bug reports, use `@supports` for feature-specific fixes, test across target browsers in CI, and remove workarounds when support policies allow.

## Question 025

### Question
What future CSS features are you watching, and why?

### Answer
Features such as customizable `select`, broader anchor positioning support, CSS mixins and functions, masonry or grid-lanes layout, and style queries reduce the need for JavaScript and preprocessors. Tracking them helps plan design system simplifications.
