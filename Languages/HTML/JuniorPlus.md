# HTML JuniorPlus Interview Questions

Build accessible interactive markup, optimize loading, and use modern HTML features correctly.

## Question 001

### Question
What is ARIA, and what is the first rule of using it?

### Answer
Accessible Rich Internet Applications attributes add roles, states, and properties for assistive technologies, such as `aria-expanded` or `role="tablist"`. The first rule: use a native HTML element with the needed semantics instead of adding ARIA to a generic element. Incorrect ARIA makes accessibility worse.

## Question 002

### Question
What is an accessible name, and how is it computed?

### Answer
The name assistive technologies announce for an element. It comes from `aria-labelledby`, `aria-label`, associated `<label>`, element content, or attributes like `alt` and `title`, in a defined priority order. Icon-only buttons need an accessible name, for example `aria-label="Close"`.

## Question 003

### Question
How do you make a custom interactive widget keyboard accessible?

### Answer
Prefer native elements. If a custom widget is necessary, make it focusable with `tabindex="0"`, handle Enter and Space or arrow keys as expected for its role, show a visible focus indicator, and expose state with ARIA. Follow the patterns in the ARIA Authoring Practices Guide.

## Question 004

### Question
What do `tabindex` values mean?

### Answer
`tabindex="0"` adds an element to the natural tab order, `tabindex="-1"` makes it focusable by script but not by Tab, and positive values force a custom order, which is discouraged because it breaks expected navigation.

## Question 005

### Question
What is the `<dialog>` element?

### Answer
A native dialog that can be opened with `showModal()` for modal behavior, including focus management, an inert background, Escape to close, and a `::backdrop` pseudo-element. It replaces many custom modal implementations.

## Question 006

### Question
What is the `inert` attribute?

### Answer
It makes an element and its subtree non-interactive and hidden from assistive technologies, preventing focus and clicks. It is useful for content behind off-canvas menus or custom modals.

## Question 007

### Question
What are `<details>` and `<summary>`?

### Answer
Native disclosure widgets: `<summary>` is the clickable heading and the rest of `<details>` is shown or hidden. They are keyboard accessible without JavaScript. The `name` attribute groups several into an exclusive accordion in modern browsers.

## Question 008

### Question
What are landmark elements, and why do they matter?

### Answer
`<header>`, `<nav>`, `<main>`, `<aside>`, `<footer>`, and labeled `<section>` or `<form>` map to landmark roles that screen reader users use to jump between page regions. Use one `<main>` per page and label multiple `<nav>` elements distinctly.

## Question 009

### Question
What is a skip link?

### Answer
A link at the top of the page, often visually hidden until focused, that jumps to the main content. It lets keyboard users bypass repeated navigation. Target `<main id="content">` with `href="#content"`.

## Question 010

### Question
What do `preload`, `preconnect`, and `prefetch` resource hints do?

### Answer
`preload` fetches a resource needed for the current page early, such as a hero image or font. `preconnect` opens connections to an origin in advance. `prefetch` downloads resources likely needed for the next navigation at low priority. Overusing hints wastes bandwidth.

## Question 011

### Question
How do `loading="lazy"` and `fetchpriority` affect performance?

### Answer
`loading="lazy"` defers offscreen images and iframes until they approach the viewport. `fetchpriority="high"` raises the priority of a critical resource such as the LCP image. Never lazy-load the main above-the-fold image.

## Question 012

### Question
How do you serve modern image formats with fallbacks?

### Answer
Use `<picture>` with `<source type="image/avif">` and `<source type="image/webp">` followed by an `<img>` fallback in JPEG or PNG. The browser chooses the first supported source. The `<img>` element still carries `alt`, dimensions, and loading attributes.

## Question 013

### Question
What are `<template>` and `<slot>`?

### Answer
`<template>` holds inert markup that is not rendered until cloned by JavaScript. `<slot>` marks insertion points inside a shadow DOM where a web component's light DOM children are displayed. Together they are building blocks for web components.

## Question 014

### Question
What is the shadow DOM?

### Answer
An encapsulated DOM subtree attached to an element, with scoped styles and markup hidden from the main document's CSS and queries. Web components use it to avoid style conflicts. Declarative shadow DOM allows defining it in HTML for server rendering.

## Question 015

### Question
What metadata should a page include for search engines and sharing?

### Answer
A unique `<title>`, `<meta name="description">`, canonical link `<link rel="canonical">`, `lang` attribute, Open Graph and Twitter card tags for previews, and structured data in JSON-LD where relevant. Semantic structure and fast loading also affect search ranking.

## Question 016

### Question
What is structured data?

### Answer
Machine-readable descriptions of content using the schema.org vocabulary, usually embedded as JSON-LD in a `<script type="application/ld+json">`. Search engines use it for rich results such as product ratings, recipes, or events.

## Question 017

### Question
How do you mark up a form with grouped options accessibly?

### Answer
Wrap related radio buttons or checkboxes in `<fieldset>` with a `<legend>` describing the group. Each input still needs its own label. Screen readers announce the legend when users enter the group.

## Question 018

### Question
How do you show form validation errors accessibly?

### Answer
Display error text next to the field, link it with `aria-describedby`, mark the field with `aria-invalid="true"`, move focus to the first invalid field or an error summary on submit, and do not rely on color alone.

## Question 019

### Question
What is the `autocomplete` attribute used for?

### Answer
It tells browsers and password managers what data a field expects, such as `email`, `current-password`, `new-password`, `one-time-code`, or `postal-code`. Correct values speed up form completion and improve accessibility.

## Question 020

### Question
How do iframes affect security, and how do you restrict them?

### Answer
Embedded iframes can run scripts and navigate the top page. Use the `sandbox` attribute to restrict capabilities, allowing only what is needed like `allow-scripts`, and the `allow` attribute to control features such as camera or fullscreen. Prevent your own pages from being framed with CSP `frame-ancestors`.

## Question 021

### Question
What is the difference between `<section>`, `<article>`, and `<div>`?

### Answer
`<article>` is self-contained content that makes sense independently, such as a blog post or comment. `<section>` groups thematically related content, usually with a heading. `<div>` has no semantics and is used for styling or scripting hooks.

## Question 022

### Question
How do you include video and audio accessibly?

### Answer
Use `<video>` and `<audio>` with `controls`, multiple `<source>` formats, and `<track kind="captions">` with WebVTT files for captions or subtitles. Avoid autoplaying with sound, and provide transcripts for audio content.

## Question 023

### Question
What does the `lang` attribute affect?

### Answer
It tells screen readers which pronunciation rules to use, and helps browsers with hyphenation, spell checking, and translation. Set it on `<html>` and on elements containing text in another language, like `<span lang="de">`.

## Question 024

### Question
What is the difference between `hidden`, `display: none`, and `visually-hidden` content?

### Answer
The `hidden` attribute and `display: none` remove content from rendering and from the accessibility tree. A visually-hidden CSS class hides content visually but keeps it available to screen readers, useful for extra labels. `aria-hidden="true"` hides content from assistive technologies only.

## Question 025

### Question
How do you make HTML emails render reliably?

### Answer
Email clients support limited, outdated HTML and CSS, so use table-based layouts, inline styles, web-safe fonts, explicit image dimensions with `alt` text, and test across clients with tools like Litmus. Avoid scripts entirely.
