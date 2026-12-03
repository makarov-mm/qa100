# HTML Junior Interview Questions

Structure web pages with correct, semantic, and accessible markup.

## Question 001

### Question
What is HTML?

### Answer
HyperText Markup Language describes the structure and meaning of web content with elements such as headings, paragraphs, links, and images. Browsers parse it into the DOM. CSS handles presentation and JavaScript handles behavior.

## Question 002

### Question
What does a minimal valid HTML document look like?

### Answer
It starts with `<!DOCTYPE html>`, then `<html lang="en">` containing `<head>` with `<meta charset="utf-8">`, a viewport meta tag, and `<title>`, followed by `<body>` with the content. The doctype makes browsers use standards mode.

## Question 003

### Question
What is the purpose of `<!DOCTYPE html>`?

### Answer
It tells the browser to render the page in standards mode. Without it, browsers fall back to quirks mode, emulating old browser bugs, which changes layout behavior such as the box model.

## Question 004

### Question
What is the difference between elements, tags, and attributes?

### Answer
Tags like `<p>` and `</p>` mark the start and end of an element; the element is the whole structure including content. Attributes provide extra information in the start tag, such as `href` on `<a>` or `alt` on `<img>`.

## Question 005

### Question
What are void elements?

### Answer
Elements that cannot have content or closing tags, such as `<img>`, `<br>`, `<input>`, `<meta>`, and `<link>`. In HTML, the trailing slash as in `<br />` is allowed but has no meaning.

## Question 006

### Question
What is semantic HTML?

### Answer
Using elements according to their meaning: `<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<aside>`, `<footer>`, `<button>`, and headings. Semantic markup helps screen readers, search engines, and maintainability compared with generic `<div>` and `<span>`.

## Question 007

### Question
What is the difference between block and inline elements?

### Answer
Block elements such as `<div>`, `<p>`, and headings start on a new line and take the full available width by default. Inline elements such as `<span>`, `<a>`, and `<strong>` flow within text. CSS `display` can change this.

## Question 008

### Question
How should headings be used?

### Answer
Use `<h1>` to `<h6>` to form a logical outline, typically one `<h1>` describing the page, without skipping levels for styling purposes. Screen reader users navigate by headings, so choose levels by structure, not size.

## Question 009

### Question
Why is the `alt` attribute important on images?

### Answer
It provides a text alternative for screen readers and when images fail to load. Describe the image's purpose in context. Decorative images should have `alt=""` so assistive technologies skip them.

## Question 010

### Question
What is the difference between `<a>` and `<button>`?

### Answer
Links navigate to another URL or location and should use `<a href>`. Buttons perform actions on the page, such as submitting a form or opening a dialog. Using the correct element provides proper keyboard behavior and screen reader announcements.

## Question 011

### Question
How do you open a link in a new tab safely?

### Answer
Use `target="_blank"`. Modern browsers imply `rel="noopener"` for it, which prevents the new page from accessing `window.opener`; adding `rel="noopener noreferrer"` explicitly is still common. Opening new tabs should be used sparingly.

## Question 012

### Question
What are the main parts of an HTML form?

### Answer
`<form>` with `action` and `method`, inputs like `<input>`, `<select>`, and `<textarea>` with `name` attributes, `<label>` elements associated with inputs, and a submit `<button>`. Only fields with a `name` are submitted.

## Question 013

### Question
Why must form inputs have labels?

### Answer
Labels tell users and screen readers what to enter, and clicking a label focuses its input. Associate them with `<label for="email">` and `id="email"`, or by wrapping the input. Placeholders are not a substitute for labels.

## Question 014

### Question
What input types does HTML provide?

### Answer
Besides `text`, there are `email`, `password`, `number`, `tel`, `url`, `date`, `checkbox`, `radio`, `file`, `range`, `color`, and others. Specific types show appropriate mobile keyboards and enable built-in validation.

## Question 015

### Question
What is built-in form validation?

### Answer
Attributes like `required`, `minlength`, `maxlength`, `min`, `max`, `pattern`, and `type="email"` let browsers validate input before submission. Client-side validation improves user experience but never replaces server-side validation.

## Question 016

### Question
What is the difference between GET and POST for forms?

### Answer
GET appends form data to the URL query string, suitable for searches and bookmarkable results. POST sends data in the request body, used for creating or changing data and for sensitive or large inputs. Neither encrypts data; HTTPS does.

## Question 017

### Question
How do you create tables correctly?

### Answer
Use `<table>` with `<caption>`, `<thead>`, `<tbody>`, `<tr>`, `<th>` for headers with `scope` attributes, and `<td>` for data. Tables are for tabular data only, not for page layout.

## Question 018

### Question
What are lists in HTML?

### Answer
`<ul>` for unordered lists, `<ol>` for ordered lists, both containing `<li>` items, and `<dl>` with `<dt>` and `<dd>` for term-description pairs. Navigation menus are commonly marked up as lists inside `<nav>`.

## Question 019

### Question
What do `<meta charset>` and the viewport meta tag do?

### Answer
`<meta charset="utf-8">` declares the character encoding so text displays correctly. `<meta name="viewport" content="width=device-width, initial-scale=1">` makes mobile browsers use the device width instead of a zoomed-out desktop layout.

## Question 020

### Question
How do you include CSS and JavaScript in a page?

### Answer
Link stylesheets in the head with `<link rel="stylesheet" href="styles.css">`. Include scripts with `<script src="app.js" defer></script>` or `type="module"`. Avoid blocking scripts in the head without `defer` or `async`.

## Question 021

### Question
What do `defer` and `async` on scripts do?

### Answer
Both download scripts without blocking HTML parsing. `defer` executes scripts after parsing in document order. `async` executes each script as soon as it downloads, in any order. Module scripts are deferred by default.

## Question 022

### Question
What are `data-*` attributes?

### Answer
Custom attributes like `data-user-id="42"` for storing extra information on elements, accessible in JavaScript through `element.dataset.userId`. They should not hold sensitive data, since anyone can read the page source.

## Question 023

### Question
How do you embed images responsively?

### Answer
Use `srcset` and `sizes` so the browser picks an appropriately sized image, add `width` and `height` to reserve space and prevent layout shifts, and use `loading="lazy"` for images below the fold. `<picture>` allows art direction and modern formats like AVIF or WebP.

## Question 024

### Question
What is the difference between `id` and `class`?

### Answer
An `id` must be unique within the page and is used for fragment links, label associations, and ARIA references. A `class` can apply to many elements and is the usual hook for styling. Avoid styling with ids because of high specificity.

## Question 025

### Question
How do you check that HTML is valid?

### Answer
Use the W3C Nu HTML Checker or editor and linter integrations. Browsers are forgiving and silently fix errors, which can create unexpected DOM structures, so validation catches problems like misnested elements or duplicate ids.
