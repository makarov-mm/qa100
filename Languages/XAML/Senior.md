# XAML — Senior

## Question 001

### Question
How do you share a XAML control's appearance without duplicating interaction logic?

### Answer
Put reusable styles and templates in resource dictionaries and define a stable control contract. Test keyboard interaction and state changes against each template.

## Question 002

### Question
How do you design a XAML design system for several applications?

### Answer
Define semantic tokens for colors, typography, spacing, and corner radii as resources, build lookless controls with default templates, provide light, dark, and high contrast themes, document usage in a gallery app, and version the library.

## Question 003

### Question
How do you keep control templates and behavior decoupled?

### Answer
Implement behavior in control classes with documented template parts and visual states, keep templates purely visual, and let consumers restyle without touching logic. Interaction logic should never live in resource dictionaries' code-behind.

## Question 004

### Question
How do you choose a XAML framework for a new product?

### Answer
WPF for mature Windows desktop needs, WinUI 3 for modern Windows UI, .NET MAUI for mobile plus desktop, and Avalonia or Uno Platform for cross-platform desktop or web. Consider control availability, performance, and long-term support.

## Question 005

### Question
How do you migrate XAML from WPF to WinUI or Avalonia?

### Answer
Port view models unchanged, rewrite views using equivalent controls and binding syntax, replace WPF-specific features like triggers with visual states or styles, and migrate custom controls one at a time with visual comparisons.

## Question 006

### Question
How do you manage performance in XAML-heavy applications?

### Answer
Measure startup, layout, and rendering, reduce visual tree depth, use virtualization and compiled bindings, defer loading of hidden content with `x:Load` or lazy templates, and optimize resource loading.

## Question 007

### Question
How do you approach accessibility across a XAML product?

### Answer
Build accessibility into shared controls through automation peers, focus visuals, keyboard support, and high contrast themes, set automation properties in templates, and test with screen readers in CI where possible.

## Question 008

### Question
How do you establish XAML coding standards?

### Answer
Define naming and file organization, attribute ordering with XamlStyler, rules for code-behind, binding conventions, resource usage, and accessibility requirements, and check them in code reviews and automated formatting.

## Question 009

### Question
How do you handle theming that must change at runtime without restarting?

### Answer
Reference theme resources dynamically, swap merged dictionaries or theme keys at the application level, ensure custom controls respond to theme changes, and test every control in all themes.

## Question 010

### Question
How do you test a control library?

### Answer
Unit test control logic, render controls in a test host to verify templates apply, take screenshot comparisons per theme and DPI, run accessibility checks, and test keyboard interactions with automation.

## Question 011

### Question
How do you prevent XAML resources from becoming unmanageable?

### Answer
Track resource usage, remove unused keys, avoid one-off resources in shared dictionaries, use naming conventions by category, and keep component-specific resources close to components.

## Question 012

### Question
How do you handle backward compatibility in a shared control library?

### Answer
Keep resource keys and template part names stable, deprecate properties before removal, version themes, provide migration notes, and test consuming applications against new versions.

## Question 013

### Question
How do you approach localization at scale in XAML apps?

### Answer
Use resource files managed by translation workflows, avoid concatenated strings, support right-to-left with `FlowDirection`, test pseudo-localization for layout issues, and keep text out of templates.

## Question 014

### Question
How do you design for touch, mouse, and keyboard simultaneously?

### Answer
Use adequate target sizes, support hover and pointer states without relying on them, provide keyboard focus visuals and shortcuts, and test on touch devices.

## Question 015

### Question
How do you handle complex data visualization in XAML?

### Answer
For simple charts, compose shapes in templates; for dense data, use custom drawing with lower-level APIs like `DrawingVisual`, Win2D, or SkiaSharp, or specialized charting libraries with virtualization.

## Question 016

### Question
How do you review architecture of a XAML application?

### Answer
Check separation between views and logic, navigation structure, resource organization, control reuse, performance practices, accessibility, and testability. Identify screens that need refactoring based on complexity and change frequency.

## Question 017

### Question
How do you prevent designers' and developers' XAML from diverging?

### Answer
Share tokens between design tools and XAML resources through automated export, use a component gallery as the source of truth, and review visual changes with screenshot comparisons.

## Question 018

### Question
How do you manage complexity in very large views?

### Answer
Split views into user controls with their own view models, compose with regions or content presenters, lazy-load rarely used sections, and keep each XAML file focused on one responsibility.

## Question 019

### Question
What security considerations apply to XAML?

### Answer
Never load untrusted XAML because it can instantiate arbitrary types and run code, avoid binding to sensitive data unnecessarily, and do not expose secrets through design-time data or resources.

## Question 020

### Question
How do you evaluate third-party XAML control vendors?

### Answer
Check performance with large data, theming flexibility, accessibility, documentation, support for your target frameworks and future versions, licensing, and responsiveness to bugs.

## Question 021

### Question
How do you mentor developers on XAML best practices?

### Answer
Teach layout fundamentals, binding and `DataContext`, resources and styles, templates, and visual tree debugging using real examples, and review XAML for maintainability and accessibility.

## Question 022

### Question
How do you plan modernization of legacy XAML UI?

### Answer
Introduce a design system and themes first, refactor high-traffic screens, replace custom legacy controls with standard or library controls, fix accessibility and DPI issues, and measure performance improvements.

## Question 023

### Question
How do you measure the quality of a XAML codebase?

### Answer
Binding error counts, visual tree depth of key screens, startup and navigation timings, accessibility audit results, reuse of shared styles, and the amount of code-behind logic.

## Question 024

### Question
How do you approach cross-platform XAML with Uno Platform or Avalonia?

### Answer
Validate target platform support for required controls, structure shared views and platform-specific overrides, test rendering on each platform, and keep heavy platform-specific features behind services.

## Question 025

### Question
What does a healthy XAML codebase look like to you?

### Answer
Consistent styles from a shared design system, minimal code-behind, compiled or verified bindings, accessible controls, virtualized lists, organized resources, automated visual tests, and documented theming.
