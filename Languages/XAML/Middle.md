# XAML — Middle

## Question 001

### Question
Why can a WPF list show new items but fail to update a property on an existing item?

### Answer
Collection change notifications describe membership. Each item must also notify bindings about its own property changes when the UI should update.

## Question 002

### Question
How do you organize XAML resources in a large application?

### Answer
Split resources into dictionaries by purpose, such as colors, typography, control styles, and templates, merge them in `App.xaml` in dependency order, use semantic keys, and avoid duplicating resources in individual views.

## Question 003

### Question
What is the cost of many merged dictionaries?

### Answer
Each dictionary is parsed and its resources may be instantiated, increasing startup time and memory, especially when dictionaries are merged repeatedly in many controls. Merge shared dictionaries once at application level.

## Question 004

### Question
How do `StaticResource` and `DynamicResource` affect theming?

### Answer
`StaticResource` resolves once, so changing the resource later does not update the UI. `DynamicResource` tracks changes, enabling runtime theme switching at a small performance cost. Use dynamic references for theme-dependent brushes.

## Question 005

### Question
How do you design a lookless custom control?

### Answer
Put behavior in a class deriving from `Control`, define its default style and template in a generic theme dictionary, use named template parts retrieved in `OnApplyTemplate`, and expose visual states. Consumers can replace the template without changing behavior.

## Question 006

### Question
What are template parts, and how do you handle missing ones?

### Answer
Named elements like `PART_TextBox` that the control code accesses after applying the template. Document them with `TemplatePart` attributes and handle their absence gracefully, since custom templates may omit them.

## Question 007

### Question
How do you implement attached behaviors in XAML?

### Answer
Define an attached property whose change callback subscribes to events on the target element, for example selecting all text on focus. Unsubscribe when the property is cleared or the element unloads to avoid leaks.

## Question 008

### Question
How do you keep XAML maintainable as screens grow?

### Answer
Extract repeated parts into user controls or data templates, use styles for consistent visuals, keep view logic in view models, limit nesting, and format consistently with tooling.

## Question 009

### Question
How do you make a responsive XAML layout?

### Answer
Use proportional grid sizing, adaptive triggers or visual states based on window width, `WrapPanel` or `UniformGridLayout` for flowing content, and avoid fixed pixel sizes. MAUI uses `OnIdiom` and state triggers.

## Question 010

### Question
How do you share XAML between WPF, WinUI, MAUI, and Avalonia?

### Answer
The dialects differ in controls, namespaces, binding features, and styling, so sharing markup directly is limited. Share view models and services instead, and keep each platform's XAML idiomatic.

## Question 011

### Question
How do you handle validation display in XAML?

### Answer
Bind with `ValidatesOnNotifyDataErrors=True` in WPF, customize `Validation.ErrorTemplate` to show messages near fields, and expose error text in view models for frameworks without built-in validation visuals.

## Question 012

### Question
How do you diagnose layout problems?

### Answer
Use Live Visual Tree and Live Property Explorer to inspect sizes and margins, temporarily add borders or background colors, check `Auto` sizing inside `StackPanel`s, which gives infinite space, and verify alignment defaults.

## Question 013

### Question
Why do controls inside a `StackPanel` not scroll or stretch as expected?

### Answer
A `StackPanel` measures children with infinite space along its orientation, so `ScrollViewer`s and star-sized content inside cannot constrain themselves. Use a `Grid` with star rows to give bounded space.

## Question 014

### Question
How do you animate in XAML efficiently?

### Answer
Animate `Opacity` and `RenderTransform` rather than layout properties like `Width`, use storyboards in visual states, and keep animations short. Composition-based animations in WinUI run off the UI thread.

## Question 015

### Question
What is `x:Shared="False"`?

### Answer
In WPF, it makes a resource return a new instance each time it is referenced instead of a shared instance, needed when a visual element is used as a resource in multiple places.

## Question 016

### Question
How do you apply MVVM consistently in XAML?

### Answer
Bind properties and commands to view models, use converters sparingly, avoid code-behind logic except purely visual behavior, and use behaviors or attached properties for event-to-command needs.

## Question 017

### Question
How do you handle images and icons for multiple DPI scales?

### Answer
Prefer vector icons as `Path` geometries or font glyphs, provide multiple bitmap scales where frameworks support them, and set `DecodePixelWidth` for large images to save memory.

## Question 018

### Question
How do you test XAML views?

### Answer
Test view models with unit tests, use UI automation tests for critical flows with automation IDs set in XAML, and use visual regression screenshots for themed controls.

## Question 019

### Question
What causes memory leaks related to XAML?

### Answer
Bindings to sources without change notification in some cases, event handlers from long-lived objects, static resources holding visuals, and animations that never stop. Profile with memory tools and use weak events.

## Question 020

### Question
How do you implement theming with high contrast support?

### Answer
Use system color resources or theme dictionaries keyed for high contrast in WinUI, avoid hardcoded colors in templates, and test with Windows high contrast modes.

## Question 021

### Question
How do you load XAML dynamically?

### Answer
Use `XamlReader.Load` in WPF or WinUI for runtime markup, such as user-defined layouts. Validate the source, because loaded XAML can instantiate arbitrary types, and never load untrusted XAML.

## Question 022

### Question
How do you keep binding paths safe during refactoring?

### Answer
Use compiled bindings where available so renames produce compile errors, enable binding failure diagnostics in tests, and avoid string-based paths in code when possible.

## Question 023

### Question
How do you structure navigation in XAML applications?

### Answer
Use frames and pages in WinUI, Shell routes in MAUI, and content controls with data templates or Prism regions in WPF. Keep navigation decisions in view models or services, not in code-behind.

## Question 024

### Question
What is the difference between logical and visual children for styling?

### Answer
Styles apply to elements in the visual tree within the resource scope, including template elements. Templates create visual children not present in logical XAML, which may receive implicit styles unexpectedly.

## Question 025

### Question
How do you review XAML in code reviews?

### Answer
Check binding correctness, layout structure and nesting, use of shared styles and resources, accessibility properties, virtualization in lists, and absence of business logic in code-behind.
