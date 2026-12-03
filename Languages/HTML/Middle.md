# HTML Middle Interview Questions

Understand how browsers parse and render HTML, and design markup for performance, accessibility compliance, and component architectures.

## Question 001

### Question
How does the browser turn HTML into pixels?

### Answer
It parses HTML into the DOM and CSS into the CSSOM, combines them into a render tree, computes layout, paints layers, and composites them on the GPU. Scripts can block parsing, and stylesheets block rendering, so loading order directly affects time to first paint.

## Question 002

### Question
What is the critical rendering path, and how do you shorten it?

### Answer
The sequence of steps needed to render the first screen. Shorten it by inlining or prioritizing critical CSS, deferring non-critical scripts, minimizing render-blocking resources, preloading key fonts and images, and reducing HTML size and server response time.

## Question 003

### Question
What does the preload scanner do?

### Answer
While the main parser is blocked by a script, a secondary scanner looks ahead in the HTML to discover resources like images and stylesheets and starts fetching them. Resources injected by JavaScript or referenced only in CSS are invisible to it, which delays loading.

## Question 004

### Question
How do HTML parsing errors get handled?

### Answer
The HTML specification defines exact error recovery, so all browsers build the same DOM from invalid markup. For example, a `<div>` inside `<p>` closes the paragraph automatically. Results can differ from what authors intended, especially with tables and nested forms.

## Question 005

### Question
How does the HTML structure affect Cumulative Layout Shift?

### Answer
Images, iframes, and ads without reserved dimensions, injected banners, and late-loading fonts shift content. Set `width` and `height` or `aspect-ratio`, reserve space for dynamic content, and use `font-display` strategies with fallback font metrics.

## Question 006

### Question
What are web components, and when are they a good fit?

### Answer
Custom elements, shadow DOM, and templates let you build reusable framework-independent components. They suit design systems shared across different frameworks or micro-frontends. Downsides include more manual work for state and rendering and complexity with forms and server rendering.

## Question 007

### Question
How do custom elements participate in forms?

### Answer
By setting `static formAssociated = true` and using `attachInternals()`, a custom element can set its form value, validity, and labels through `ElementInternals`. Without this, form submission and validation ignore the custom element.

## Question 008

### Question
What WCAG level do most organizations target, and what does it include?

### Answer
WCAG 2.1 or 2.2 Level AA, required by many laws like the European Accessibility Act. It covers text alternatives, keyboard access, sufficient contrast, visible focus, consistent navigation, error identification, and content that adapts to zoom and reflow.

## Question 009

### Question
How do you test HTML accessibility beyond automated tools?

### Answer
Automated tools catch only part of the issues. Navigate with the keyboard only, test with screen readers such as NVDA, JAWS, VoiceOver, and TalkBack, check zoom at 200% and 400%, verify reading order, and include users with disabilities in usability testing.

## Question 010

### Question
How should dynamic content changes be announced to screen readers?

### Answer
Use live regions: `aria-live="polite"` for non-urgent updates such as "Item added to cart" and `role="alert"` for important errors. The live region must exist in the DOM before content changes. Avoid announcing too much.

## Question 011

### Question
How do you manage focus in single-page applications?

### Answer
After route changes, move focus to the main heading or content and update the document title, because the browser does not reset focus as with full page loads. When dialogs close, return focus to the triggering element.

## Question 012

### Question
What is progressive enhancement?

### Answer
Building core functionality with semantic HTML that works without JavaScript, then enhancing with CSS and scripts. Forms that submit normally and links that navigate keep working when scripts fail or load slowly. Frameworks like Remix encourage this approach.

## Question 013

### Question
What security issues relate directly to HTML?

### Answer
Injection of untrusted data into markup (XSS), forms posting to attacker URLs, clickjacking through framing, mixed content loading over HTTP, and third-party scripts. Mitigate with output encoding, CSP, `frame-ancestors`, Subresource Integrity, and HTTPS everywhere.

## Question 014

### Question
What is Subresource Integrity?

### Answer
An `integrity` attribute on `<script>` or `<link>` with a cryptographic hash of the expected file. The browser refuses to execute the resource if it does not match, protecting against compromised CDNs. It requires `crossorigin` for cross-origin resources.

## Question 015

### Question
How do the popover API and `<dialog>` differ?

### Answer
The `popover` attribute creates lightweight, non-modal overlays like menus and tooltips with light-dismiss behavior and top-layer rendering, controlled with `popovertarget` buttons without JavaScript. `<dialog>` with `showModal()` is for modal interactions that block the rest of the page.

## Question 016

### Question
How do you structure HTML for internationalization?

### Answer
Set `lang` and `dir` attributes, use `dir="auto"` for user-generated text, avoid embedding text in images, allow layout to expand for longer translations, use logical CSS properties, and keep text separate from markup in templates for translation.

## Question 017

### Question
How does server-rendered HTML interact with client-side frameworks?

### Answer
The server sends complete markup for fast display, then the framework hydrates it by attaching event handlers and state. Markup must match exactly between server and client render. Streaming HTML sends parts as they become ready, improving time to first byte for slow data.

## Question 018

### Question
What is the difference between `<link rel="modulepreload">` and `preload`?

### Answer
`modulepreload` fetches an ES module and its parsing is prepared, optionally with dependencies, ready for `import`. Regular `preload` with `as="script"` fetches a classic script. Using the right one avoids double downloads due to credential or type mismatches.

## Question 019

### Question
How do you design accessible data tables with complex headers?

### Answer
Use `<th>` with `scope="col"` or `scope="row"` for simple tables. For multi-level headers, use `id` on header cells and `headers` attributes on data cells, or simplify the table. Provide a `<caption>` describing the table.

## Question 020

### Question
How should icons be implemented accessibly?

### Answer
Inline SVG icons that convey meaning need an accessible name, via `<title>` with `role="img"` or a text label on the parent control. Decorative icons get `aria-hidden="true"`. Icon fonts can be read as random characters by screen readers.

## Question 021

### Question
What is the speculation rules API?

### Answer
A JSON script type, `<script type="speculationrules">`, telling Chromium-based browsers which URLs to prefetch or prerender, making navigations nearly instant. Use conservative rules for likely next pages, because prerendering consumes resources and may run analytics.

## Question 022

### Question
What are HTML sanitizers, and when do you need one?

### Answer
When you must render user-supplied HTML, such as rich text comments, a sanitizer removes dangerous elements and attributes like scripts and event handlers. Use well-maintained libraries like DOMPurify or the browser Sanitizer API where available, configured with an allowlist.

## Question 023

### Question
How do you handle accessibility for single-page navigation menus?

### Answer
Use `<nav>` with a list of links, indicate the current page with `aria-current="page"`, make dropdown toggles real buttons with `aria-expanded`, and ensure menus close with Escape and are reachable by keyboard.

## Question 024

### Question
What should you consider when embedding third-party widgets in HTML?

### Answer
Their impact on performance, privacy, accessibility, and security. Load them lazily or behind a facade until interaction, sandbox iframes, restrict with CSP, and check their accessibility, because you remain responsible for the page.

## Question 025

### Question
How do you audit an existing site's HTML quality?

### Answer
Run validators, Lighthouse, and axe across key templates, review heading structure and landmarks, test keyboard flows, check metadata and structured data, measure Web Vitals, and prioritize fixes in shared templates and components for maximum impact.
