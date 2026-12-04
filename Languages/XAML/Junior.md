# XAML — Junior

## Question 001

### Question
How does XAML describe a button's content?

### Answer
A markup element represents the control and a property supplies its displayed content. The UI framework constructs the object tree from those declarations.

## Question 002

### Question
What is XAML?

### Answer
An XML-based markup language for declaring .NET object trees, mainly user interfaces in WPF, WinUI, .NET MAUI, and Avalonia. Elements create objects and attributes set properties.

## Question 003

### Question
How do XAML namespaces work?

### Answer
`xmlns` declarations map XML prefixes to CLR namespaces or framework schemas. The default namespace maps to UI controls, `x:` maps to XAML language features, and custom prefixes like `xmlns:vm="clr-namespace:App.ViewModels"` reference your own types.

## Question 004

### Question
What does `x:Name` do?

### Answer
It gives an element a name that generates a field in the code-behind class and lets other XAML reference it with `ElementName`. Name only elements you need to access.

## Question 005

### Question
What is property element syntax?

### Answer
Setting a property with a nested element instead of an attribute, like `<Button.Background><LinearGradientBrush>...</LinearGradientBrush></Button.Background>`, used when the value is a complex object.

## Question 006

### Question
What is a markup extension?

### Answer
Syntax in curly braces evaluated at load time, such as `{Binding Name}`, `{StaticResource Key}`, `{x:Static local:Constants.Max}`, or `{x:Null}`. They provide values that cannot be expressed as simple strings.

## Question 007

### Question
How are string attribute values converted to typed properties?

### Answer
Type converters convert strings like `"Red"`, `"10,5,10,5"`, or `"Auto"` into `Brush`, `Thickness`, or `GridLength` objects. Invalid strings cause parse errors at load time.

## Question 008

### Question
What is the content property?

### Answer
A class can designate one property set by child content without property element syntax, like a `Button`'s `Content` or a panel's `Children`. `<Button>Save</Button>` sets `Content` to the string.

## Question 009

### Question
How do you lay out a simple form with a `Grid`?

### Answer
Define `RowDefinitions` and `ColumnDefinitions` with `Auto` and `*` sizes, and place labels and inputs with `Grid.Row` and `Grid.Column` attached properties.

## Question 010

### Question
What is the difference between `Margin` and `Padding`?

### Answer
`Margin` is space outside an element, separating it from neighbors. `Padding` is space inside a control between its border and content. Both take `Thickness` values like `"8,4"`.

## Question 011

### Question
How do `HorizontalAlignment` and `VerticalAlignment` work?

### Answer
They position an element within the space its parent gives it: `Left`, `Center`, `Right`, or `Stretch`. Stretch fills available space unless the element has an explicit size.

## Question 012

### Question
What is data binding syntax in XAML?

### Answer
`{Binding Path=Name, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}` connects a property to a source property, usually from the `DataContext`. `Path=` can be omitted for the first positional argument.

## Question 013

### Question
How do you define and use resources?

### Answer
Declare resources in a `Resources` section with `x:Key`, such as `<SolidColorBrush x:Key="Accent" Color="#0A66C2"/>`, and reference them with `{StaticResource Accent}`.

## Question 014

### Question
What is an implicit style?

### Answer
A `Style` with `TargetType` but no `x:Key`, automatically applied to all elements of that type within the resource scope. It is a simple way to set consistent defaults.

## Question 015

### Question
How do you handle events in XAML?

### Answer
Attach handlers with attributes like `Click="SaveButton_Click"`, implemented in code-behind. In MVVM, bind `Command="{Binding SaveCommand}"` instead.

## Question 016

### Question
What is a `DataTemplate`?

### Answer
A template describing how to display a data object, used as `ItemTemplate` in lists. It contains bindings relative to each item.

## Question 017

### Question
What does `x:Class` mean?

### Answer
It links the XAML file to a partial class in code-behind. The build generates the other part with `InitializeComponent`, which loads the XAML.

## Question 018

### Question
What are attached properties in XAML?

### Answer
Properties defined by one type and set on other elements, like `Grid.Row="1"` or `ToolTipService.ToolTip`. Panels and services read them from children.

## Question 019

### Question
How do you display a list of items?

### Answer
Use an `ItemsControl` or `ListBox` with `ItemsSource="{Binding Items}"` and an `ItemTemplate`. Use `ListView` or `DataGrid` for columns and selection features.

## Question 020

### Question
What does `StringFormat` do in bindings?

### Answer
It formats bound values without a converter, like `{Binding Price, StringFormat=C2}` or `{Binding Date, StringFormat='{}{0:yyyy-MM-dd}'}`. The `{}` escape prevents misinterpretation of braces.

## Question 021

### Question
What is `x:Static`?

### Answer
A markup extension that references static fields or properties, like `{x:Static SystemParameters.PrimaryScreenWidth}` or application constants, in XAML.

## Question 022

### Question
How do you set a default `DataContext` for design-time previews?

### Answer
Use `d:DataContext` with the design namespace, for example `d:DataContext="{d:DesignInstance Type=vm:MainViewModel}"`, to get IntelliSense and previews without affecting runtime.

## Question 023

### Question
What are XAML comments and escaping rules?

### Answer
Comments use `<!-- -->`. Special XML characters must be escaped, such as `&amp;` and `&lt;`, and literal braces at the start of attribute values need `{}` to avoid being parsed as markup extensions.

## Question 024

### Question
What is the difference between `Visibility.Collapsed` and `Hidden`?

### Answer
In WPF, `Hidden` keeps the element's layout space while not rendering it; `Collapsed` removes it from layout. Some XAML frameworks only support `Visible` and `Collapsed`.

## Question 025

### Question
What tools help write XAML?

### Answer
Visual Studio and Rider designers, XAML Hot Reload, the Live Visual Tree for inspecting running apps, and formatters like XamlStyler for consistent attribute ordering.
