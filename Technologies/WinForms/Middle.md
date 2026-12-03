# WinForms Middle Interview Questions

Design maintainable WinForms applications, integrate with native Windows features, and migrate from .NET Framework.

## Question 001

### Question
How do you migrate a WinForms application from .NET Framework to modern .NET?

### Answer
Analyze dependencies with the .NET Upgrade Assistant and API portability tools, convert the project to SDK style, replace unsupported components such as some third-party controls or `BinaryFormatter`-based resources, update NuGet packages, and test thoroughly. Designer support differs, so verify forms open in the new designer.

## Question 002

### Question
What issues arise with third-party control libraries during migration?

### Answer
Older versions may target only .NET Framework, rely on removed APIs, or ship designers incompatible with the out-of-process designer used for modern .NET. Upgrade to vendor versions supporting modern .NET or replace the controls.

## Question 003

### Question
How does the out-of-process designer work?

### Answer
For modern .NET projects, Visual Studio runs the designer surface in a separate process targeting your project's runtime, while Visual Studio itself runs on .NET Framework. Custom designers and type editors must be updated to the new designer SDK.

## Question 004

### Question
How do you handle per-monitor DPI changes at runtime?

### Answer
With `PerMonitorV2`, WinForms scales forms when moved between monitors and raises `DpiChanged` events. Custom-drawn controls should use `DeviceDpi` and `LogicalToDeviceUnits` to scale measurements and images. Test dragging windows between monitors with different scaling.

## Question 005

### Question
How do you interoperate with Win32 APIs from WinForms?

### Answer
Use P/Invoke with `DllImport` or source-generated `LibraryImport`, or the CsWin32 generator, and override `WndProc` to handle custom messages. `Control.Handle` gives the `HWND`. Be careful with marshalling and handle lifetimes.

## Question 006

### Question
When would you override `WndProc`?

### Answer
To handle Windows messages not exposed as events, such as `WM_DEVICECHANGE` for device notifications, custom non-client area behavior, or registered window messages for interprocess communication. Always call `base.WndProc(ref m)` for messages you do not fully handle.

## Question 007

### Question
How do you host WPF content inside WinForms, or vice versa?

### Answer
Use `ElementHost` to host WPF controls in WinForms, and `WindowsFormsHost` to host WinForms controls in WPF. This enables gradual migration or using rich WPF controls in legacy apps. Airspace limitations prevent overlapping rendering between technologies.

## Question 008

### Question
How do you embed modern web content in WinForms?

### Answer
Use the WebView2 control, based on Microsoft Edge Chromium. Initialize it with `EnsureCoreWebView2Async`, handle navigation events, and communicate with JavaScript through `PostWebMessageAsJson` and `WebMessageReceived`. Distribute or require the WebView2 runtime.

## Question 009

### Question
How do you structure a large WinForms application?

### Answer
Use a shell form with navigation, user controls for screens, MVP or MVVM for logic, dependency injection for services, an event aggregator for cross-screen communication, and separate projects for UI, application logic, and data access.

## Question 010

### Question
How do you make custom controls designer-friendly?

### Answer
Use attributes like `[Category]`, `[Description]`, `[DefaultValue]`, and `[Browsable]`, implement `ShouldSerialize` and `Reset` methods for complex properties, provide type converters and editors, and avoid code in constructors that requires runtime services. Check `DesignMode` carefully, since it is not set in constructors.

## Question 011

### Question
How do you improve startup performance of WinForms apps?

### Answer
Reduce work in constructors and `Load`, load data asynchronously after showing the form, lazy-create rarely used forms, use ReadyToRun compilation, trim unused dependencies, and measure startup with profiling tools.

## Question 012

### Question
How do you implement undo and redo in a WinForms editor?

### Answer
Use the Command pattern with an undo stack and redo stack: each user action becomes a command with `Execute` and `Undo`. Group related changes into composite commands and clear the redo stack when new commands are executed.

## Question 013

### Question
How do you handle large images or drawings efficiently?

### Answer
Cache rendered bitmaps, draw only visible regions, use `Graphics.Clip` and invalidation rectangles, choose interpolation modes appropriately, and dispose bitmaps promptly. For heavy rendering, consider Direct2D through interop or hosting a GPU-backed control.

## Question 014

### Question
How do you store and restore window layout?

### Answer
Save `WindowState` and `RestoreBounds` when closing, validate that the restored bounds are visible on current monitors with `Screen.AllScreens`, and restore splitter positions and column widths. Store per user in settings files.

## Question 015

### Question
How do you implement a single-instance application?

### Answer
Use a named `Mutex` to detect another instance, and an IPC mechanism such as named pipes to forward command-line arguments and bring the existing window to front. `WindowsFormsApplicationBase` from VisualBasic also provides single-instance support.

## Question 016

### Question
How do you secure credentials in a WinForms client?

### Answer
Never embed secrets in the binary. Authenticate users with Windows authentication or OIDC through the system browser or WAM, store tokens using DPAPI (`ProtectedData`) or Windows Credential Manager, and call APIs that enforce authorization server-side.

## Question 017

### Question
How do you handle asynchronous event handlers safely?

### Answer
`async void` handlers are acceptable for events, but wrap their body in try-catch to log exceptions, prevent re-entrancy by disabling controls during work, and handle cancellation. Unhandled exceptions in async void handlers can crash the application.

## Question 018

### Question
What is re-entrancy in WinForms, and why is it dangerous?

### Answer
Calling `Application.DoEvents` or awaiting allows other events to run while a handler is in progress, so a user can click the same button again or close the form. Disable controls, track busy state, and avoid `DoEvents`.

## Question 019

### Question
How do you implement theming or dark mode?

### Answer
.NET 9 adds experimental `Application.SetColorMode` with system dark mode support. For earlier versions or custom themes, apply colors through a theme manager traversing controls, use owner-drawn controls where needed, and test third-party controls separately.

## Question 020

### Question
How do you log and diagnose issues in deployed desktop applications?

### Answer
Use structured logging with Serilog or `Microsoft.Extensions.Logging` to rolling files, include version and environment information, collect crash dumps with Windows Error Reporting or custom handlers, and optionally send telemetry with user consent.

## Question 021

### Question
How do you update deployed WinForms applications automatically?

### Answer
ClickOnce and MSIX support automatic updates. Custom updaters download new versions, verify signatures, and replace files using a separate updater process. Velopack and similar tools provide modern update frameworks.

## Question 022

### Question
What are the limitations of WinForms compared with WPF?

### Answer
WinForms uses pixel-based GDI rendering with limited styling, animations, and vector graphics, and its data binding is less powerful. It is simpler and faster to develop with for standard forms. WPF offers richer UI, templating, and MVVM-centric binding.

## Question 023

### Question
How do you test custom controls and rendering logic?

### Answer
Extract measurement and layout logic into testable classes, render controls into bitmaps with `DrawToBitmap` for snapshot comparisons, and use UI Automation tests for interaction. Keep tests deterministic by fixing DPI and fonts.

## Question 024

### Question
How do you handle data concurrency in WinForms clients editing shared data?

### Answer
Use optimistic concurrency with row versions, detect conflicts on save, show the user both versions and let them merge or reload, and refresh data periodically or with push notifications from the server.

## Question 025

### Question
How do you approach accessibility compliance in a WinForms application?

### Answer
Verify controls with Accessibility Insights for Windows, set accessible names and roles, implement `AccessibleObject` for custom controls, support keyboard navigation and high contrast, and test with Narrator or NVDA.
