# .NET MAUI JuniorPlus Interview Questions

Customize controls with handlers, manage performance and state, and integrate platform services correctly.

## Question 001

### Question
What are handlers in MAUI?

### Answer
Handlers map cross-platform controls (virtual views) to native platform views and synchronize properties through mappers. They replace Xamarin.Forms renderers, are lighter, and can be customized globally by appending to mappers.

## Question 002

### Question
How do you customize a native control with handlers?

### Answer
Append to a mapper in `MauiProgram` and change the native view inside the mapping:

```csharp
EntryHandler.Mapper.AppendToMapping("NoUnderline", (handler, view) =>
{
#if ANDROID
    handler.PlatformView.Background = null;
#endif
});
```

To customize only certain instances, check a custom subclass or attached property inside the mapping.

## Question 003

### Question
What are behaviors and triggers in MAUI?

### Answer
Behaviors attach reusable functionality to controls, such as validation on an `Entry`. Triggers change properties based on conditions: property triggers, data triggers, event triggers, and multi-triggers. The Community Toolkit includes many ready behaviors.

## Question 004

### Question
What is the .NET MAUI Community Toolkit?

### Answer
An open-source library adding converters, behaviors, popups, media elements, drawing views, and helpers like `EventToCommandBehavior` and `StatusBarBehavior`. It fills common gaps in the core framework.

## Question 005

### Question
How do you show popups and dialogs?

### Answer
Use `DisplayAlert`, `DisplayActionSheet`, and `DisplayPromptAsync` on pages for simple dialogs, or popups from the Community Toolkit for custom content. Wrap them in a dialog service so view models remain testable.

## Question 006

### Question
How do you handle the back button and navigation lifecycle?

### Answer
Override `OnBackButtonPressed` on Android to intercept back navigation, and use Shell's `Navigating` event to cancel navigation when there are unsaved changes. Page events `OnAppearing` and `OnDisappearing` handle refreshes and cleanup.

## Question 007

### Question
Why should you avoid heavy work in `OnAppearing`?

### Answer
It runs every time the page appears, including returning from other pages, and blocking it delays rendering. Start async loading without blocking, cache data, and avoid repeated subscriptions that cause duplicates.

## Question 008

### Question
How do you improve `CollectionView` performance?

### Answer
Keep item templates simple with few nested layouts, use compiled bindings, avoid `ScrollView` wrapping the `CollectionView`, size images appropriately and cache them, use `ItemSizingStrategy` appropriately, and load data incrementally with `RemainingItemsThreshold`.

## Question 009

### Question
How do you implement pull-to-refresh and incremental loading?

### Answer
Wrap content in `RefreshView` with `IsRefreshing` and `Command` bindings. For incremental loading, bind `RemainingItemsThresholdReachedCommand` on `CollectionView` to load more pages while guarding against concurrent loads.

## Question 010

### Question
How do you implement local persistence with SQLite?

### Answer
Use `sqlite-net-pcl` or EF Core with SQLite, store the database file in `FileSystem.AppDataDirectory`, initialize tables on first use asynchronously, and access it through a repository service registered in DI.

## Question 011

### Question
How do you handle connectivity changes?

### Answer
Check `Connectivity.Current.NetworkAccess` before network calls and subscribe to `ConnectivityChanged` to update UI and trigger sync. Network availability does not guarantee your API is reachable, so handle request failures too.

## Question 012

### Question
How do you manage permissions properly?

### Answer
Declare permissions in `AndroidManifest.xml` and `Info.plist` with usage descriptions, check status with `Permissions.CheckStatusAsync`, request at the moment the feature is used, explain why, and handle denial gracefully with alternatives or settings links.

## Question 013

### Question
How do you support light and dark themes?

### Answer
Use `AppThemeBinding` in styles and resources, respond to `Application.Current.RequestedThemeChanged`, and optionally let users override with `UserAppTheme`. Test colors and images in both modes.

## Question 014

### Question
How do you localize a MAUI app?

### Answer
Store strings in `.resx` files with culture-specific versions, reference them via generated resource classes in bindings or `x:Static`, format dates and numbers with culture-aware APIs, and declare supported languages in platform projects, especially for iOS.

## Question 015

### Question
What are the differences between `ContentView` and custom controls?

### Answer
A `ContentView` composes existing controls into a reusable component with bindable properties, similar to a user control. For entirely new native behavior, create a custom control with a handler mapping to native views on each platform.

## Question 016

### Question
How do you create bindable properties?

### Answer
Use `BindableProperty.Create(nameof(Title), typeof(string), typeof(CardView), default(string), propertyChanged: OnTitleChanged)` and wrap it in a CLR property using `GetValue` and `SetValue`. Bindable properties support binding, styles, and change notifications.

## Question 017

### Question
How do you draw custom graphics?

### Answer
Use `GraphicsView` with an `IDrawable` implementation that draws on an `ICanvas` using `Microsoft.Maui.Graphics`. Call `Invalidate()` to redraw. For complex graphics or games, use SkiaSharp views.

## Question 018

### Question
How do you handle app state across process termination?

### Answer
Persist important state such as drafts and navigation context when the app deactivates or stops, and restore it on launch. Mobile operating systems kill background apps to free memory, so in-memory state is lost.

## Question 019

### Question
How do you implement authentication in a MAUI app?

### Answer
Use `WebAuthenticator` or MSAL for OAuth/OIDC with system browser flows and PKCE, store tokens in `SecureStorage`, refresh tokens before expiry, and attach them to API calls with a delegating handler. Never embed client secrets in the app.

## Question 020

### Question
How do you send and receive push notifications?

### Answer
Use Firebase Cloud Messaging on Android and Apple Push Notification service on iOS, typically through a backend or Azure Notification Hubs. Register the device token, handle notifications in platform code or plugins, and request notification permission on iOS and Android 13+.

## Question 021

### Question
How do you test view models in MAUI?

### Answer
Keep view models in a class library targeting plain .NET, avoiding MAUI-specific types, and test them with xUnit or NUnit and mocked services. Abstract navigation, dialogs, and device APIs behind interfaces.

## Question 022

### Question
What are common causes of slow startup in MAUI apps?

### Answer
Heavy work in `App` or the first page constructor, many registered services resolved eagerly, large XAML pages, unoptimized images, and reflection-heavy libraries. Use AOT options, trimming, and profiling tools to find hotspots.

## Question 023

### Question
How do you build release versions for app stores?

### Answer
Configure signing, application IDs, and versions, build with `dotnet publish` in Release, produce AAB files for Google Play and IPA files for the App Store, enable trimming and AOT where appropriate, and test release builds because trimming can break reflection-based code.

## Question 024

### Question
What is trimming, and how can it break an app?

### Answer
The trimmer removes unused code to reduce app size. Code using reflection, such as some serializers or DI scanning, may lose types it needs at runtime. Use source-generated serialization, compiled bindings, and trimming annotations or preservation settings.

## Question 025

### Question
How do you embed web content in a MAUI app?

### Answer
Use `WebView` for web pages, or `BlazorWebView` to host Blazor components inside a native app with access to native APIs. `HybridWebView` hosts JavaScript frameworks with interop to C#.
