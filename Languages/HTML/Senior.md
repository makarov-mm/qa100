# HTML Senior Interview Questions

Set standards for markup across products, lead accessibility and performance programs, and make platform-level decisions.

## Question 001

### Question
How do you establish HTML and accessibility standards across many teams?

### Answer
Define guidelines tied to WCAG 2.2 AA, build them into shared accessible components and templates, add automated checks in CI, provide training, and include accessibility acceptance criteria in definitions of done. Audit regularly and track issues like other defects.

## Question 002

### Question
How do you approach legal accessibility requirements such as the European Accessibility Act?

### Answer
Determine which products are in scope, audit against EN 301 549 and WCAG, prioritize fixes in core user journeys, publish an accessibility statement, set up feedback channels, and make accessibility part of procurement for third-party components.

## Question 003

### Question
How do you make a design system accessible by default?

### Answer
Build components on native elements, include keyboard behavior, focus management, and ARIA in the components themselves, document correct usage and pitfalls, test each component with assistive technologies, and prevent teams from re-implementing complex widgets.

## Question 004

### Question
How do you balance rich interactivity and HTML-first principles?

### Answer
Start with server-rendered semantic HTML for content and navigation, add interactivity where it delivers clear value, and measure the JavaScript cost. Islands architecture or server components help keep most of the page static while interactive parts hydrate.

## Question 005

### Question
How do you choose a rendering strategy for a large content site?

### Answer
Static generation for stable content, incremental regeneration or edge caching for frequently updated pages, server rendering for personalized pages, and client rendering only for app-like sections. Base the choice on freshness requirements, traffic, and SEO needs.

## Question 006

### Question
How do you plan improvements to Core Web Vitals across a large site?

### Answer
Use field data from CrUX or RUM to find the worst templates, identify the LCP element and causes of INP and CLS per template, fix shared components and loading strategies first, and track results per page type. Add budgets to prevent regressions.

## Question 007

### Question
How do you govern third-party tags on a corporate website?

### Answer
Require approval with an owner and business justification, load tags through a controlled tag manager with consent integration, audit performance and data sharing, remove unused tags, and restrict them with CSP. Tags are a common source of performance and privacy problems.

## Question 008

### Question
How do you decide whether to adopt web components for a shared component library?

### Answer
They work across frameworks and survive framework migrations. Costs include server rendering complexity, form integration, styling across shadow boundaries, and framework wrapper maintenance. If all consumers use one framework, a framework-native library is often simpler.

## Question 009

### Question
How do you ensure HTML output is secure in a templating architecture?

### Answer
Use templating engines with contextual auto-escaping, forbid raw HTML insertion except through reviewed sanitization, deploy a strict CSP with nonces and Trusted Types, and add security tests for injection points. Centralizing rendering reduces the number of risky places.

## Question 010

### Question
What are Trusted Types?

### Answer
A browser API, enforced via CSP, that blocks assigning plain strings to dangerous DOM sinks such as `innerHTML`. Code must pass values created by registered policies, which concentrates sanitization in reviewed places and prevents DOM-based XSS.

## Question 011

### Question
How do you handle SEO for a JavaScript-heavy application?

### Answer
Serve meaningful HTML from the server for indexable pages, ensure each route has unique titles, descriptions, canonicals, and structured data, use real links for navigation, provide sitemaps, and verify rendering with search engine tools rather than assuming crawlers execute all scripts.

## Question 012

### Question
How do you approach multi-language and multi-region sites in HTML?

### Answer
Use `hreflang` annotations linking language versions, consistent URL structures per locale, correct `lang` and `dir`, localized metadata, and avoid automatic redirects based only on IP that prevent crawling or user choice.

## Question 013

### Question
How do you measure accessibility progress in an organization?

### Answer
Track issues found by automated scans and audits per product, time to fix, coverage of components with accessibility tests, results of user testing with people with disabilities, and complaints. Combine metrics with qualitative audits of key journeys.

## Question 014

### Question
How do you build an HTML email platform at scale?

### Answer
Use a component-based email framework such as MJML to generate client-compatible tables and inline styles, test across clients automatically, include plain-text alternatives, ensure accessibility with semantic roles and alt text, and manage templates in version control with localization.

## Question 015

### Question
How do you plan migration from a legacy server-rendered site to a modern stack without losing SEO?

### Answer
Preserve URLs or set up 301 redirects, keep metadata and structured data, migrate templates incrementally behind the same domain, monitor indexing and traffic in search consoles, and compare rendered HTML before and after each step.

## Question 016

### Question
What role does HTML play in performance for low-end devices and networks?

### Answer
HTML is streamed and rendered progressively without needing JavaScript execution, which is expensive on low-end CPUs. Sending complete, lightweight HTML and minimal JavaScript benefits users on slow networks and devices far more than client-side rendering.

## Question 017

### Question
How do you review markup in code reviews effectively?

### Answer
Check semantics and heading structure, labels and accessible names, keyboard interaction, image alternatives and dimensions, use of native elements over custom ones, loading attributes, and security of any dynamic HTML. Automated linting covers basics; reviews focus on intent.

## Question 018

### Question
How do you handle content authored by non-developers in a CMS?

### Answer
Constrain rich text editors to semantic elements, require alt text and heading structure in the editor UI, sanitize stored HTML, provide components instead of raw HTML embeds, and preview content in real templates. Train editors on accessibility basics.

## Question 019

### Question
How do you approach privacy-related markup and consent?

### Answer
Load tracking scripts and embeds only after consent, use privacy-preserving facades for videos and maps, avoid leaking data in URLs and referrers with appropriate `referrerpolicy`, and document data flows for compliance with GDPR and ePrivacy rules.

## Question 020

### Question
What new HTML platform features have changed how you build interfaces?

### Answer
Native `<dialog>`, `popover`, `inert`, exclusive `<details>` accordions, declarative shadow DOM, the speculation rules API, view transitions, and customizable select elements reduce the need for JavaScript libraries and improve accessibility by default.

## Question 021

### Question
How do you evaluate a component library's HTML quality before adoption?

### Answer
Inspect rendered markup for semantics, test components with keyboard and screen readers, check documentation for accessibility notes, review bundle size and server rendering support, and look at maintenance activity and responsiveness to accessibility issues.

## Question 022

### Question
How do view transitions work, and what should you consider?

### Answer
The View Transitions API animates between DOM states or, for cross-document transitions, between pages by snapshotting old and new views. It improves perceived continuity. Respect `prefers-reduced-motion`, keep transitions short, and ensure content remains accessible during animation.

## Question 023

### Question
How do you prevent accessibility regressions in continuous delivery?

### Answer
Run axe or similar checks in component and end-to-end tests, include keyboard navigation tests for critical flows, review design changes for contrast and focus, and gather user feedback. Treat new violations as build failures in shared components.

## Question 024

### Question
How do you justify investment in semantic HTML and accessibility to stakeholders?

### Answer
It expands the audience, reduces legal risk, improves SEO and performance, lowers maintenance costs through native elements, and often improves usability for everyone. Show concrete data such as audit findings, user impact, and regulatory deadlines.

## Question 025

### Question
What would you include in an HTML and front-end quality checklist for launches?

### Answer
Valid markup, WCAG AA checks on key flows, metadata and structured data, Core Web Vitals within targets, responsive images, security headers and CSP, consent handling, error pages, analytics verification, and monitoring in place.
