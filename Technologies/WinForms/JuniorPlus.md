# WinForms JuniorPlus Interview Questions

Structure WinForms applications cleanly, handle DPI and custom drawing, and avoid resource and threading bugs.

## Question 001

### Question
How do you separate business logic from forms?

### Answer
Keep forms thin: move logic into services or presenters, use patterns like Model-View-Presenter, and bind to view models. Forms handle only UI concerns. This makes logic testable without creating forms.

## Question 002

### Question
What is Model-View-Presenter in WinForms?

### Answer
The view (form) implements an interface exposing properties and events, and the presenter contains logic, reacts to view events, and updates the view through the interface. Presenters can be unit tested with fake views.

## Question 003

### Question
Can you use MVVM in WinForms?

### Answer
Modern .NET WinForms supports command binding with `ICommand` on buttons and menu items, and data binding to view models implementing `INotifyPropertyChanged`. This allows sharing view models with WPF or MAUI, using libraries such as CommunityToolkit.Mvvm.

## Question 004

### Question
How do you use dependency injection in a WinForms app?

### Answer
Build a host with `Host.CreateApplicationBuilder()`, register forms and services, resolve the main form from the service provider, and pass it to `Application.Run`. Child forms can be created through factories that use the container.

## Question 005

### Question
How does high DPI support work in modern WinForms?

### Answer
Set `ApplicationHighDpiMode` to `PerMonitorV2` in the project file or `Application.SetHighDpiMode`. Use layout panels and `AutoScaleMode.Dpi` or `Font`, avoid absolute pixel positions, and provide scalable images. Test on monitors with different scaling.

## Question 006

### Question
What is `AutoScaleMode`?

### Answer
It defines how forms scale controls when the runtime DPI or font differs from design time: `Font`, `Dpi`, `None`, or `Inherit`. Inconsistent settings across forms and user controls cause layout issues, so standardize one mode.

## Question 007

### Question
How do you draw custom graphics on a control?

### Answer
Override `OnPaint` or handle the `Paint` event and draw with `e.Graphics`. Call `Invalidate()` to request a repaint instead of drawing outside paint handlers. Dispose pens, brushes, and fonts you create.

## Question 008

### Question
How do you reduce flicker in custom-drawn controls?

### Answer
Enable double buffering with `DoubleBuffered = true` or `SetStyle(ControlStyles.OptimizedDoubleBuffer | ControlStyles.AllPaintingInWmPaint | ControlStyles.UserPaint, true)`. Invalidate only the changed regions.

## Question 009

### Question
What is the difference between a user control and a custom control?

### Answer
A `UserControl` is a composite of existing controls designed visually, suitable for reusable form sections. A custom control derives from `Control` or an existing control and draws or extends behavior itself, providing more flexibility with more work.

## Question 010

### Question
How do you load large data into a `DataGridView` efficiently?

### Answer
Use virtual mode with `CellValueNeeded`, page data from the database, suspend layout during bulk updates, avoid autosizing all columns on every change, and load data asynchronously. Binding to a `DataTable` with hundreds of thousands of rows can be slow.

## Question 011

### Question
How do you report progress from background work?

### Answer
Pass an `IProgress<T>` created on the UI thread with `new Progress<int>(p => progressBar.Value = p)` to the background method, which calls `Report`. `Progress<T>` posts callbacks to the captured synchronization context automatically.

## Question 012

### Question
How do you cancel long-running operations?

### Answer
Create a `CancellationTokenSource`, pass its token to async methods, and call `Cancel()` from a Cancel button. Handle `OperationCanceledException` to update the UI. Dispose the source when finished.

## Question 013

### Question
What is a GDI handle leak, and how do you detect one?

### Answer
Each window, font, brush, and bitmap uses GDI or USER handles, limited to 10,000 per process by default. Failing to dispose them leads to crashes or drawing failures. Watch GDI object counts in Task Manager and dispose objects with `using`.

## Question 014

### Question
Why can event handlers cause memory leaks in WinForms?

### Answer
If a long-lived object, such as a service or static event, holds a handler referencing a form, the form cannot be garbage collected after closing. Unsubscribe in `FormClosed` or `Dispose`, or use weak event patterns.

## Question 015

### Question
How do you handle unhandled exceptions globally?

### Answer
Subscribe to `Application.ThreadException` for UI thread exceptions and `AppDomain.CurrentDomain.UnhandledException` for others, set `Application.SetUnhandledExceptionMode`, and `TaskScheduler.UnobservedTaskException` for tasks. Log errors and show a friendly message.

## Question 016

### Question
How do you localize a WinForms application?

### Answer
Set the form's `Localizable` property to true, and the designer stores texts and layouts in `.resx` files per culture. Set `Thread.CurrentThread.CurrentUICulture` before forms are created. Use layout panels with autosize to handle different text lengths.

## Question 017

### Question
How do you make WinForms applications accessible?

### Answer
Set `AccessibleName` and `AccessibleDescription`, ensure a logical tab order, provide keyboard shortcuts and access keys, support high contrast themes, and use standard controls where possible. Recent .NET versions improved UI Automation support for controls like `DataGridView`.

## Question 018

### Question
What is the difference between `Invoke` and `BeginInvoke`?

### Answer
`Invoke` runs a delegate on the UI thread and waits for it to finish. `BeginInvoke` posts it and returns immediately. Calling `Invoke` from a background thread while the UI thread waits for that thread causes a deadlock.

## Question 019

### Question
What is `InvokeAsync` in recent .NET versions?

### Answer
`Control.InvokeAsync`, introduced in .NET 9, lets background code marshal synchronous or async work to the UI thread and await its completion, avoiding the deadlock risks and awkwardness of `Invoke` with async delegates.

## Question 020

### Question
How do you use a `ComboBox` with objects instead of strings?

### Answer
Bind a list of objects to `DataSource`, set `DisplayMember` to the property shown and `ValueMember` to the value property, then read `SelectedItem` or `SelectedValue`. Set `DropDownStyle` to `DropDownList` to prevent free text.

## Question 021

### Question
How do you implement drag and drop?

### Answer
Set `AllowDrop = true` on the target, handle `DragEnter` to set `e.Effect` based on `e.Data` formats, and `DragDrop` to process the data. Start dragging from a source with `DoDragDrop` in `MouseDown` or `ItemDrag`. Files arrive as `DataFormats.FileDrop`.

## Question 022

### Question
How do you access a database from WinForms?

### Answer
Use ADO.NET, Dapper, or Entity Framework Core in a data layer, call it asynchronously from the UI, and keep connections short-lived. Avoid putting SQL in event handlers. Use a `DbContext` per unit of work, not one for the application lifetime.

## Question 023

### Question
How do you print documents from WinForms?

### Answer
Use `PrintDocument` and handle `PrintPage` to draw each page with `e.Graphics`, setting `e.HasMorePages` for multiple pages. `PrintPreviewDialog` and `PrintDialog` provide preview and printer selection. Reporting tools simplify complex reports.

## Question 024

### Question
How do you test WinForms applications?

### Answer
Unit test presenters, view models, and services without UI. For UI tests, use automation frameworks like FlaUI based on UI Automation, keeping them few and focused on critical workflows.

## Question 025

### Question
How do you deploy a WinForms application?

### Answer
Options include MSIX packages, ClickOnce with automatic updates, installers built with WiX or similar tools, or self-contained single-file publishing with `dotnet publish -r win-x64 --self-contained`. Sign the binaries to avoid SmartScreen warnings.
