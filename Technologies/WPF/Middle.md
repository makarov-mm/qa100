# WPF Middle Interview Questions

Optimize rendering and data-heavy UIs, design control libraries, and structure large MVVM applications.

## Question 001

### Question
How does WPF render content?

### Answer
WPF builds a retained visual tree; the UI thread manages layout and visuals, and a separate render thread composes and draws them with DirectX. Changes are batched and sent to the render thread. Expensive layout or many visuals on the UI thread still cause stutter.

## Question 002

### Question
How do you profile WPF performance problems?

### Answer
Use the Visual Studio performance profiler, PerfView for CPU and allocations, and WPF-specific tools for visual tree size and layout passes. Check for disabled virtualization, deep visual trees, frequent layout invalidation, and slow bindings or converters.

## Question 003

### Question
How do you make large data grids or lists fast?

### Answer
Keep UI virtualization and container recycling enabled, use data virtualization or paging for large data sets, simplify item templates, avoid `Auto` sized rows or columns that require measuring all items, and batch collection updates instead of adding items one by one.

## Question 004

### Question
How do you add many items to an `ObservableCollection` efficiently?

### Answer
Each `Add` raises a notification and triggers layout. Replace the whole collection, use a custom collection that raises a single `Reset` after bulk changes, or use libraries like DynamicData that batch updates.

## Question 005

### Question
What is `DrawingVisual`, and when do you use it?

### Answer
A lightweight visual for drawing shapes, text, and images without the overhead of full `FrameworkElement`s with layout and input. It suits charts and visualizations with thousands of elements, hosted in a custom element that manages the visuals.

## Question 006

### Question
How do you integrate high-performance rendering like Direct3D in WPF?

### Answer
Use `D3DImage` to display a Direct3D surface in WPF, or host native windows via `HwndHost` with airspace limitations. Libraries wrap these for DirectX 11 or 12 interop. `WriteableBitmap` suits CPU-rendered pixel updates.

## Question 007

### Question
How do you structure a large modular WPF application?

### Answer
Use a shell with regions, modules per feature loaded independently, dependency injection, an event aggregator for loosely coupled communication, and navigation services. Prism provides these patterns. Keep modules independent and communicate through contracts.

## Question 008

### Question
How do you design a reusable control library?

### Answer
Build lookless custom controls with default templates in `Generic.xaml`, expose dependency properties and routed events, use template parts declared with `TemplatePart` attributes, support theming through resource keys, and document styling points. Provide automation peers for accessibility.

## Question 009

### Question
What are automation peers?

### Answer
Classes that expose controls to UI Automation for screen readers and test tools. Custom controls override `OnCreateAutomationPeer` to return a peer describing their role, name, and patterns such as `IInvokeProvider` or `IValueProvider`.

## Question 010

### Question
How do you handle threading with collections bound to the UI?

### Answer
Update collections on the UI thread, or call `BindingOperations.EnableCollectionSynchronization(collection, lockObject)` and lock when modifying from other threads. Reactive libraries often observe changes on the dispatcher scheduler.

## Question 011

### Question
How do you implement async loading states in MVVM?

### Answer
Expose properties like `IsLoading`, `Error`, and data, set them around awaited calls, bind visibility of spinners and error messages, and support cancellation when the user navigates away. A reusable `NotifyTaskCompletion` or similar wrapper reduces boilerplate.

## Question 012

### Question
How do you avoid blocking the dispatcher with heavy bindings or converters?

### Answer
Precompute values in view models, use asynchronous loading with `IsAsync` sparingly, avoid expensive converters per item, and reduce binding counts in templates. Profiling shows time spent in binding and layout.

## Question 013

### Question
How do you handle high DPI in WPF?

### Answer
WPF uses device-independent units and is DPI aware. For per-monitor DPI, declare it in the application manifest; WPF on .NET Framework 4.6.2 and later and modern .NET support per-monitor scaling. Bitmaps may blur, so prefer vector icons or provide multiple resolutions.

## Question 014

### Question
What is the airspace problem?

### Answer
When hosting Win32 or WinForms content in WPF with `HwndHost` or `WindowsFormsHost`, each pixel belongs to one technology, so WPF content cannot overlap or be transparent over the hosted window. Design layouts to avoid overlaps.

## Question 015

### Question
How do you handle undo and redo in a WPF editor?

### Answer
Implement the Command pattern in the model or view model layer, recording reversible operations, grouping changes into transactions, and integrating with `ApplicationCommands.Undo` and `Redo` bindings. Text boxes have their own undo stacks, which may need coordination.

## Question 016

### Question
How do you write unit tests for converters and behaviors?

### Answer
Converters are plain classes; call `Convert` and `ConvertBack` directly. For behaviors and controls, run tests on an STA thread and create elements in code, or test logic separated from the element. UI automation tests cover end-to-end interaction.

## Question 017

### Question
How do you use reactive programming in WPF?

### Answer
ReactiveUI and Rx.NET model user input and data changes as observables, enabling throttling, combining, and switching of async operations declaratively. Observe results on the dispatcher scheduler. They reduce imperative state management in complex screens.

## Question 018

### Question
How do you migrate a WPF app from .NET Framework to modern .NET?

### Answer
Use the .NET Upgrade Assistant, convert to SDK-style projects, update NuGet packages and third-party controls, replace unsupported APIs, check designer support, and test performance and rendering. Modern .NET offers better performance and new features like Fluent themes.

## Question 019

### Question
What is the role of `Dispatcher` priorities?

### Answer
Work queued to the dispatcher runs by priority, such as `Send`, `Normal`, `Render`, `Loaded`, `Input`, and `Background`. Running low-priority work with `DispatcherPriority.Background` keeps input and rendering responsive while processing deferred updates.

## Question 020

### Question
How do you implement drag and drop in MVVM?

### Answer
Use attached behaviors or libraries like gong-wpf-dragdrop that translate drag and drop events into view model callbacks, keeping logic out of code-behind. Provide visual feedback with adorners.

## Question 021

### Question
What are adorners?

### Answer
Visual elements rendered in an `AdornerLayer` above other content, attached to a specific element. They are used for drag feedback, resize handles, and validation markers, without modifying the adorned element's layout.

## Question 022

### Question
How do you handle printing and document output in WPF?

### Answer
Use `PrintDialog.PrintVisual` for simple visuals or `FixedDocument` and `FlowDocument` with `DocumentPaginator` for multi-page documents. XPS documents support preview and printing. Reporting tools or PDF libraries handle complex reports.

## Question 023

### Question
How do you secure sensitive data in WPF clients?

### Answer
`PasswordBox` does not support binding its password for security reasons; pass `SecurePassword` or the control to a command parameter carefully. Store tokens with DPAPI, avoid logging sensitive values, and keep authorization on the server.

## Question 024

### Question
How do you diagnose rendering issues such as tearing or blurry text?

### Answer
Check `UseLayoutRounding` and `SnapsToDevicePixels`, `TextOptions.TextFormattingMode="Display"` for small text, transforms causing fractional positions, and software rendering fallbacks on remote desktop or unsupported GPUs. WPF can be forced into software rendering, which is slower.

## Question 025

### Question
How do you choose between WPF, WinUI 3, MAUI, and Avalonia for a new desktop app?

### Answer
WPF is mature and stable for Windows-only line-of-business apps. WinUI 3 provides modern Windows UI with Fluent design but a younger ecosystem. MAUI targets mobile and desktop with one codebase. Avalonia offers WPF-like XAML across Windows, macOS, and Linux. Base the choice on platforms, controls, and team experience.
