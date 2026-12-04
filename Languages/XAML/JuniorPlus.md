# XAML — JuniorPlus

## Question 001

### Question
Where does a typical WPF binding look for its source?

### Answer
Without an explicit source it uses the element's DataContext, which commonly propagates from its parent. Inspect the actual context when a property path appears empty.

## Question 002

### Question
What are `RelativeSource` bindings used for?

### Answer
Binding relative to the target element: `Self` for its own properties, `FindAncestor` to reach a parent's `DataContext` from inside a template, and `TemplatedParent` within control templates.

## Question 003

### Question
How do you bind to a command on the parent view model from inside an item template?

### Answer
Use `{Binding DataContext.DeleteCommand, RelativeSource={RelativeSource AncestorType=ListBox}}` and pass the item with `CommandParameter="{Binding}"`, or use `ElementName` to a named parent.

## Question 004

### Question
What is `FallbackValue` versus `TargetNullValue`?

### Answer
`FallbackValue` is used when a binding cannot resolve, such as a missing property. `TargetNullValue` is used when the source value is null. Both prevent empty or broken displays.

## Question 005

### Question
What is a `MultiBinding`?

### Answer
A binding combining several source values through an `IMultiValueConverter` or `StringFormat`, like formatting a full name from first and last names.

## Question 006

### Question
How do you write a value converter in XAML?

### Answer
Implement `IValueConverter`, declare an instance as a resource, and reference it with `Converter={StaticResource BoolToVisibility}`. Pass extra data with `ConverterParameter`.

## Question 007

### Question
What are triggers in XAML styles?

### Answer
`Trigger` changes setters when a property has a value, `DataTrigger` reacts to bound data, `MultiTrigger` requires several conditions, and `EventTrigger` starts animations. WinUI and MAUI use visual states more often.

## Question 008

### Question
What is `BasedOn` in styles?

### Answer
It inherits setters from another style, such as `BasedOn="{StaticResource {x:Type Button}}"` to extend the default implicit style instead of replacing it.

## Question 009

### Question
How do merged resource dictionaries work?

### Answer
`ResourceDictionary.MergedDictionaries` includes separate XAML files of resources, organizing colors, styles, and templates. Lookup searches local resources before merged dictionaries.

## Question 010

### Question
What is a `ControlTemplate`?

### Answer
It defines a control's visual tree. Elements inside use `TemplateBinding` to map control properties like `Background` to template parts, and `ContentPresenter` to show content.

## Question 011

### Question
What is the difference between `TemplateBinding` and `{Binding RelativeSource={RelativeSource TemplatedParent}}`?

### Answer
`TemplateBinding` is a lightweight, one-way binding optimized for use inside control templates. The full binding supports two-way mode, converters, and freezable properties, at higher cost.

## Question 012

### Question
How do you use `ItemsPanel` to change list layout?

### Answer
Set `ItemsControl.ItemsPanel` to an `ItemsPanelTemplate` with a different panel, such as a `WrapPanel` for tiles or a horizontal `StackPanel`. Keep virtualizing panels for large lists.

## Question 013

### Question
What is `DataTemplateSelector`?

### Answer
A class that chooses a template for each item at runtime based on its data, for example different templates for messages from the user and from others.

## Question 014

### Question
How do implicit data templates work?

### Answer
A `DataTemplate` with `DataType` and no key applies automatically wherever an object of that type is displayed, enabling view-model-first navigation with `ContentControl`.

## Question 015

### Question
What are compiled bindings, and which frameworks support them?

### Answer
WinUI and UWP use `x:Bind`, and .NET MAUI and Avalonia use `x:DataType` for compiled bindings resolved at build time, giving better performance and compile-time errors. WPF uses reflection-based bindings.

## Question 016

### Question
How does `x:Bind` differ from `Binding`?

### Answer
`x:Bind` is compiled, defaults to `OneTime` mode, binds relative to the page or control rather than `DataContext`, and can call functions. It is faster and type-checked.

## Question 017

### Question
How do you define a reusable user control with bindable properties?

### Answer
Create a `UserControl`, register dependency or bindable properties in code-behind, and bind template elements to them with `ElementName` or `RelativeSource` so consumers can bind values from outside.

## Question 018

### Question
Why should a user control not set its own `DataContext`?

### Answer
Setting it to itself or another object breaks bindings from the consumer, which expect the inherited `DataContext`. Bind internal elements relative to the control instead.

## Question 019

### Question
How do you handle focus and keyboard navigation in XAML?

### Answer
Set `TabIndex` and `IsTabStop`, use `KeyboardNavigation` attached properties in WPF, provide access keys with underscores in labels, and set focus initially with `FocusManager.FocusedElement`.

## Question 020

### Question
How do you make XAML UIs accessible?

### Answer
Set `AutomationProperties.Name` and `HelpText` for controls without visible labels, use `AutomationProperties.LabeledBy`, keep logical tab order, and support high contrast through system resources.

## Question 021

### Question
How do you localize text in XAML?

### Answer
Reference resource strings through markup extensions or bindings to localized resources, avoid hardcoded text, and allow layouts to resize for longer translations. Frameworks have different localization mechanisms.

## Question 022

### Question
What are design-time attributes?

### Answer
The `d:` namespace attributes like `d:DesignWidth` and `d:Text` affect only the designer, ignored at runtime when `mc:Ignorable="d"` is set. They improve previews.

## Question 023

### Question
How do you use `VisualStateManager` in XAML?

### Answer
Define `VisualStateGroups` with states containing setters or storyboards, and switch states from code or with `AdaptiveTrigger` in WinUI for responsive layouts.

## Question 024

### Question
What common performance mistakes appear in XAML?

### Answer
Deeply nested panels, disabling virtualization, heavy converters per item, many bindings in item templates, and large images without decoding at display size.

## Question 025

### Question
How do you debug XAML binding errors?

### Answer
Check the debug output or XAML Binding Failures window, verify `DataContext` with Live Visual Tree, use `PresentationTraceSources.TraceLevel` in WPF, and prefer compiled bindings where available to catch errors at build time.
