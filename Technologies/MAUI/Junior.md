# .NET MAUI Junior Interview Questions

Build cross-platform apps with .NET MAUI pages, layouts, data binding, and navigation.

## Question 001

### Question
What is .NET MAUI?

### Answer
.NET Multi-platform App UI is a framework for building native apps for Android, iOS, macOS (via Mac Catalyst), and Windows from a single C# and XAML codebase. It is the successor to Xamarin.Forms and maps cross-platform controls to native platform controls through handlers.

## Question 002

### Question
How is a .NET MAUI project structured?

### Answer
A single project targets multiple platforms with `TargetFrameworks` like `net9.0-android;net9.0-ios`. Shared code, XAML, and resources live together, and platform-specific code goes in the `Platforms` folder. `MauiProgram.cs` configures the app with `MauiApp.CreateBuilder()`.

## Question 003

### Question
What does `MauiProgram.CreateMauiApp` do?

### Answer
It creates the app builder, registers the `App` class, fonts, handlers, and services for dependency injection, and returns the built `MauiApp`. It is the central place for startup configuration.

## Question 004

### Question
What are pages in MAUI?

### Answer
Top-level screens: `ContentPage` for a single view, `NavigationPage` for stack navigation, `TabbedPage` for tabs, and `FlyoutPage` for side menus. Shell provides an alternative navigation structure with flyouts, tabs, and URI routing.

## Question 005

### Question
What is Shell?

### Answer
A container that defines app structure, including flyout menus and tabs, in XAML and provides URI-based navigation with `Shell.Current.GoToAsync("details?id=5")`. It reduces navigation boilerplate and is the recommended starting point.

## Question 006

### Question
What layouts does MAUI provide?

### Answer
`Grid`, `VerticalStackLayout`, `HorizontalStackLayout`, `FlexLayout`, and `AbsoluteLayout`. `Grid` is flexible for most screens; stack layouts are simple and efficient for linear content.

## Question 007

### Question
What are common MAUI controls?

### Answer
`Label`, `Button`, `Entry` for single-line text, `Editor` for multi-line text, `Image`, `CheckBox`, `Switch`, `Picker`, `DatePicker`, `Slider`, `CollectionView`, `ScrollView`, `Border`, and `ActivityIndicator`.

## Question 008

### Question
How does data binding work in MAUI?

### Answer
Like WPF: set `BindingContext` to a view model and bind properties with `{Binding Name}`. View models implement `INotifyPropertyChanged`. Compiled bindings using `x:DataType` are faster and give compile-time checking.

## Question 009

### Question
What are compiled bindings, and why use them?

### Answer
Setting `x:DataType="vm:ProductViewModel"` on a page or template lets the XAML compiler resolve bindings at build time instead of using reflection at runtime. They improve performance and catch typos at compile time. Recent versions also support type-safe bindings in code.

## Question 010

### Question
How do you implement MVVM in MAUI?

### Answer
Create view models with observable properties and commands, often with CommunityToolkit.Mvvm's `[ObservableProperty]` and `[RelayCommand]`, set them as the page's `BindingContext` through dependency injection, and bind UI to them.

## Question 011

### Question
How do you register and inject services?

### Answer
Register in `MauiProgram` with `builder.Services.AddSingleton<IDataService, DataService>()` and `AddTransient<MainPage>()`. Pages and view models registered in the container receive dependencies through constructors, including when Shell creates registered pages.

## Question 012

### Question
How do you display lists of data?

### Answer
Use `CollectionView` with `ItemsSource` bound to an `ObservableCollection` and an `ItemTemplate`. It supports selection, grouping, empty views, and incremental loading, and virtualizes items on supported platforms. It replaces the older `ListView` for most cases.

## Question 013

### Question
How do you navigate and pass data with Shell?

### Answer
Register routes with `Routing.RegisterRoute("details", typeof(DetailsPage))`, navigate with `await Shell.Current.GoToAsync("details", new Dictionary<string, object> { ["Product"] = product })`, and receive data via `[QueryProperty]` or `IQueryAttributable`.

## Question 014

### Question
What are resources and styles in MAUI?

### Answer
Resource dictionaries hold colors, styles, and templates, usually in `Resources/Styles`. Implicit styles apply to all controls of a type. `AppThemeBinding` provides different values for light and dark themes.

## Question 015

### Question
How are images and fonts handled?

### Answer
Place images in `Resources/Images`; SVGs are converted to platform PNGs at build time with proper scaling. Fonts in `Resources/Fonts` are registered with `ConfigureFonts`. The app icon and splash screen are configured with `MauiIcon` and `MauiSplashScreen` items.

## Question 016

### Question
How do you handle platform-specific code?

### Answer
Use files in `Platforms/<Platform>` folders, conditional compilation with `#if ANDROID`, partial classes with platform implementations, or dependency injection of interfaces implemented per platform. `DeviceInfo.Platform` checks the platform at runtime.

## Question 017

### Question
What is the app lifecycle in MAUI?

### Answer
The `Window` raises events like `Created`, `Activated`, `Deactivated`, `Stopped`, `Resumed`, and `Destroying`. Save state when deactivated or stopped, because mobile operating systems can terminate background apps without warning.

## Question 018

### Question
How do you access device features like location or camera?

### Answer
MAUI Essentials APIs in `Microsoft.Maui.Devices` and related namespaces provide geolocation, sensors, media picking, connectivity, preferences, secure storage, and more. Request permissions with `Permissions.RequestAsync<Permissions.LocationWhenInUse>()` and declare them in platform manifests.

## Question 019

### Question
How do you store simple settings and secrets?

### Answer
`Preferences` stores small key-value settings. `SecureStorage` stores sensitive values like tokens using Keychain on iOS and encrypted shared preferences with Keystore on Android. Use a local database such as SQLite for structured data.

## Question 020

### Question
How do you call web APIs from a MAUI app?

### Answer
Use `HttpClient` registered via `IHttpClientFactory` or as a singleton, call APIs asynchronously, deserialize with `System.Text.Json`, handle offline and timeout cases, and check `Connectivity.NetworkAccess` before requests.

## Question 021

### Question
What is hot reload in MAUI?

### Answer
XAML Hot Reload updates the UI in a running app when you edit XAML, and .NET Hot Reload applies supported C# changes without restarting. They speed up UI development on emulators and devices.

## Question 022

### Question
How do you test a MAUI app on different platforms?

### Answer
Use Android emulators and devices, the iOS simulator or devices via a Mac (paired from Windows or directly), and Windows locally. Unit test view models in a separate .NET project. UI tests can use Appium.

## Question 023

### Question
What do you need to build iOS apps with MAUI?

### Answer
A Mac with Xcode for building and signing, either directly or paired from Visual Studio on Windows, an Apple Developer account for device deployment and distribution, and provisioning profiles and certificates.

## Question 024

### Question
How do you handle different screen sizes?

### Answer
Use flexible layouts like `Grid` with star sizing, avoid fixed sizes, use `OnIdiom` and `OnPlatform` markup for device-specific values, and adapt layouts with visual state triggers based on width. Test on phones, tablets, and desktop windows.

## Question 025

### Question
What is the relationship between Xamarin.Forms and MAUI?

### Answer
MAUI evolved from Xamarin.Forms with a single-project structure, handler architecture instead of renderers, modern .NET, and desktop support. Xamarin support ended in May 2024, so Xamarin.Forms apps should be migrated to MAUI.
