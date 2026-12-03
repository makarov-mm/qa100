# WPF Junior Interview Questions

Build WPF user interfaces with XAML, layout panels, data binding, and basic MVVM.

## Question 001

### Question
What is WPF?

### Answer
Windows Presentation Foundation is a .NET UI framework for Windows desktop applications. It uses XAML for declarative UI, vector-based rendering through DirectX, powerful data binding, styles, and templates. It runs on .NET Framework and modern .NET (Windows only).

## Question 002

### Question
What is XAML?

### Answer
eXtensible Application Markup Language, an XML-based language describing object trees such as windows, controls, and resources. Elements map to classes and attributes to properties. XAML is compiled into BAML and loaded at runtime together with the code-behind partial class.

## Question 003

### Question
What is code-behind?

### Answer
The partial class file (`MainWindow.xaml.cs`) paired with a XAML file, containing the constructor calling `InitializeComponent()` and event handlers. In MVVM, code-behind stays minimal, and logic moves to view models.

## Question 004

### Question
What are the main layout panels?

### Answer
`Grid` arranges elements in rows and columns, `StackPanel` stacks them vertically or horizontally, `DockPanel` docks to edges, `WrapPanel` wraps content, `Canvas` uses absolute coordinates, and `UniformGrid` makes equal cells. `Grid` is the most common for forms and layouts.

## Question 005

### Question
How do row and column sizes work in a `Grid`?

### Answer
Sizes can be absolute (`100`), `Auto` (fit content), or star (`*`, `2*`) for proportional shares of remaining space. Elements set `Grid.Row`, `Grid.Column`, and spans through attached properties.

## Question 006

### Question
What is data binding in WPF?

### Answer
Connecting a target property of a UI element to a source property, as in `Text="{Binding Name}"`. The source is usually the element's `DataContext`. When the source implements change notification, the UI updates automatically.

## Question 007

### Question
What is `DataContext`?

### Answer
The default source object for bindings on an element, inherited down the visual tree. Setting a window's `DataContext` to a view model lets all child bindings refer to its properties by name.

## Question 008

### Question
What binding modes exist?

### Answer
`OneWay` (source to target), `TwoWay` (both directions, default for editable properties like `TextBox.Text`), `OneTime`, `OneWayToSource`, and `Default`. `UpdateSourceTrigger` controls when `TwoWay` bindings write back, such as `PropertyChanged` or `LostFocus`.

## Question 009

### Question
What is `INotifyPropertyChanged`?

### Answer
An interface with the `PropertyChanged` event that view models raise when a property changes, so bindings refresh the UI. Libraries like CommunityToolkit.Mvvm generate this code with `[ObservableProperty]` attributes.

## Question 010

### Question
What is `ObservableCollection<T>`?

### Answer
A collection that raises `CollectionChanged` when items are added, removed, or moved, so bound `ItemsControl`s update. It does not notify about property changes inside items; those items must implement `INotifyPropertyChanged`.

## Question 011

### Question
What is MVVM?

### Answer
Model-View-ViewModel separates UI (view in XAML) from presentation logic (view model) and data (model). Views bind to view model properties and commands. View models are testable without UI and do not reference controls.

## Question 012

### Question
What are commands in WPF?

### Answer
Objects implementing `ICommand` with `Execute` and `CanExecute`, bound to buttons and menu items with `Command="{Binding SaveCommand}"`. They replace click handlers in MVVM, and `CanExecute` automatically enables or disables controls.

## Question 013

### Question
What is `RelayCommand`?

### Answer
A reusable `ICommand` implementation that wraps delegates for execute and can-execute logic. CommunityToolkit.Mvvm provides `RelayCommand` and `AsyncRelayCommand`, generated with the `[RelayCommand]` attribute.

## Question 014

### Question
What are resources in WPF?

### Answer
Reusable objects like brushes, styles, and templates stored in `ResourceDictionary` collections on elements, windows, or `App.xaml`, referenced with `{StaticResource Key}` or `{DynamicResource Key}`. Merged dictionaries organize them in separate files.

## Question 015

### Question
What is the difference between `StaticResource` and `DynamicResource`?

### Answer
`StaticResource` resolves once when XAML loads and is faster. `DynamicResource` resolves at runtime and updates when the resource changes, enabling theme switching. Use static by default and dynamic for values that change.

## Question 016

### Question
What is a style?

### Answer
A set of property setters applied to elements of a target type, defined with `<Style TargetType="Button">`. Styles without a key apply implicitly to all elements of that type in scope. `BasedOn` inherits from another style, and triggers change properties conditionally.

## Question 017

### Question
What is a control template?

### Answer
It defines the visual structure of a control, letting you completely change appearance while keeping behavior. A button's template can be replaced with a custom border and content presenter. `TemplateBinding` connects template elements to control properties.

## Question 018

### Question
What is a data template?

### Answer
It defines how data objects are displayed, for example in a `ListBox` showing each `Customer` with a name and photo. Assign it with `ItemTemplate` or implicitly by `DataType`.

## Question 019

### Question
What are value converters?

### Answer
Classes implementing `IValueConverter` that transform values between source and target in bindings, such as converting a boolean to `Visibility`. WPF includes `BooleanToVisibilityConverter`. Many simple cases can also use `StringFormat` or triggers.

## Question 020

### Question
What are routed events?

### Answer
Events that travel through the element tree: bubbling events go from the source up to ancestors, tunneling events (prefixed `Preview`) go from the root down. A parent can handle `Button.Click` from many children in one handler.

## Question 021

### Question
What is a dependency property?

### Answer
A property backed by WPF's property system rather than a field, supporting data binding, styles, animations, default values, inheritance, and change callbacks. Controls expose most properties as dependency properties. You define them with `DependencyProperty.Register`.

## Question 022

### Question
What is an attached property?

### Answer
A dependency property defined by one class but set on other elements, like `Grid.Row` or `DockPanel.Dock`. Panels read them from children for layout. Custom attached properties are also used for attached behaviors.

## Question 023

### Question
How do you display a list of items?

### Answer
Use an `ItemsControl` derivative such as `ListBox`, `ListView`, `ComboBox`, or `DataGrid`, binding `ItemsSource` to a collection in the view model and defining an `ItemTemplate`. Bind `SelectedItem` to track selection.

## Question 024

### Question
How do you keep the UI responsive in WPF?

### Answer
Run I/O asynchronously with `async`/`await`, offload CPU work with `Task.Run`, and update bound properties after awaiting, which resumes on the UI thread. Never block the dispatcher thread with long synchronous operations.

## Question 025

### Question
How do you update UI from a background thread?

### Answer
Use `Application.Current.Dispatcher.InvokeAsync(...)` or await back on the UI context. Bound properties can be changed from other threads for scalar properties, but `ObservableCollection` changes require the UI thread or `BindingOperations.EnableCollectionSynchronization`.
