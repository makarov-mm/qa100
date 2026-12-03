# WinAPI JuniorPlus Interview Questions

Manage resources safely, handle DPI and Unicode, and use Win32 threading, I/O, and IPC correctly.

## Question 001

### Question
How do you manage Win32 handles safely in C++?

### Answer
Wrap them in RAII types that close the handle in the destructor, such as `wil::unique_handle`, `wil::unique_hkey`, or custom `std::unique_ptr` deleters. This prevents leaks on early returns and exceptions.

## Question 002

### Question
What is the Windows Implementation Library (WIL)?

### Answer
A header-only C++ library from Microsoft with RAII wrappers for handles and resources, error handling macros like `RETURN_IF_FAILED` and `THROW_LAST_ERROR_IF`, and helpers for registry, strings, and COM. It makes Win32 code safer and shorter.

## Question 003

### Question
How do you make a Win32 application DPI aware?

### Answer
Declare per-monitor V2 awareness in the application manifest, handle `WM_DPICHANGED` by resizing to the suggested rectangle, scale sizes with `GetDpiForWindow`, and use DPI-aware metrics functions like `GetSystemMetricsForDpi`. Load icons and fonts at the correct size per DPI.

## Question 004

### Question
Why should you avoid `TerminateThread`?

### Answer
It kills a thread immediately without running cleanup, possibly leaving locks held, heap state corrupted, and resources leaked. Signal threads to exit cooperatively with an event or flag and wait for them.

## Question 005

### Question
What is the difference between a critical section and a mutex?

### Answer
A critical section works only within one process and is fast because it avoids kernel transitions when uncontended. A mutex is a kernel object usable across processes, supports waiting with timeouts, and detects abandonment. SRW locks are lighter and support shared mode.

## Question 006

### Question
What is overlapped I/O?

### Answer
Asynchronous I/O where functions like `ReadFile` return immediately with `ERROR_IO_PENDING` and completion is signaled via an event, a completion routine, or an I/O completion port. The file must be opened with `FILE_FLAG_OVERLAPPED`, and the `OVERLAPPED` structure must stay valid until completion.

## Question 007

### Question
What is an I/O completion port?

### Answer
A kernel object that queues completion notifications for many asynchronous I/O operations, serviced by a small pool of threads calling `GetQueuedCompletionStatus`. It is the scalable model for high-performance servers on Windows. The Windows thread pool API builds on it.

## Question 008

### Question
What does the Windows thread pool API provide?

### Answer
Functions like `CreateThreadpoolWork`, `CreateThreadpoolTimer`, `CreateThreadpoolWait`, and `CreateThreadpoolIo` submit callbacks to a managed pool of threads, avoiding manual thread creation. Cleanup groups help release callbacks safely on shutdown.

## Question 009

### Question
How do processes communicate on Windows?

### Answer
Options include named pipes, shared memory with file mappings, sockets, window messages like `WM_COPYDATA`, mailslots, COM, and RPC. Named pipes with security descriptors are a common choice for local client-server communication.

## Question 010

### Question
How do you create shared memory between processes?

### Answer
Call `CreateFileMappingW` with `INVALID_HANDLE_VALUE` and a name to create a section backed by the page file, map it with `MapViewOfFile`, and synchronize access with named mutexes or events. Apply security attributes to restrict access.

## Question 011

### Question
What are security descriptors and access tokens?

### Answer
An access token describes a process or thread's user, groups, and privileges. A security descriptor attached to an object contains its owner and access control list. Windows compares them to decide whether access is granted.

## Question 012

### Question
What is User Account Control?

### Answer
UAC runs administrators with a filtered token by default and requires elevation for administrative tasks. Applications declare required elevation in their manifest with `requestedExecutionLevel`. Most applications should run as `asInvoker` and elevate only separate helper processes when needed.

## Question 013

### Question
What is subclassing a window?

### Answer
Replacing or intercepting a window's procedure to customize behavior of an existing control. Use `SetWindowSubclass` and `DefSubclassProc` from comctl32, which are safer than replacing `GWLP_WNDPROC` directly, and remove the subclass before the window is destroyed.

## Question 014

### Question
How do you avoid flicker in custom painting?

### Answer
Handle `WM_ERASEBKGND` by returning nonzero if you paint the whole area, and use double buffering with a memory DC or `BeginBufferedPaint`. Invalidate only changed regions.

## Question 015

### Question
What is the difference between GDI and Direct2D?

### Answer
GDI is the legacy CPU-based 2D API with limited antialiasing. Direct2D is hardware-accelerated, supports antialiasing and transparency, and integrates with DirectWrite for high-quality text. New graphics-intensive code should prefer Direct2D.

## Question 016

### Question
What is DirectWrite?

### Answer
The modern text rendering and layout API, supporting high-quality antialiasing, complex scripts, font fallback, color fonts, and DPI independence. It is used with Direct2D or custom renderers.

## Question 017

### Question
How do you handle keyboard input in a window?

### Answer
Handle `WM_KEYDOWN` and `WM_KEYUP` for keys and `WM_CHAR` for translated characters produced by `TranslateMessage`. Use `WM_CHAR` for text input to respect keyboard layouts and IMEs. Accelerators handle keyboard shortcuts through `TranslateAccelerator`.

## Question 018

### Question
How do you load a DLL safely?

### Answer
Use full paths or `LoadLibraryExW` with `LOAD_LIBRARY_SEARCH_SYSTEM32` or `LOAD_LIBRARY_SEARCH_APPLICATION_DIR` flags, and call `SetDefaultDllDirectories` at startup. Loading by bare name from the current directory can enable DLL hijacking attacks.

## Question 019

### Question
What are some rules for code running in `DllMain`?

### Answer
The loader lock is held, so avoid loading other DLLs, creating and waiting on threads, calling COM, or doing complex work. Keep it minimal, using explicit initialization functions instead. Violations cause deadlocks.

## Question 020

### Question
How do you read environment and system information?

### Answer
Use functions like `GetEnvironmentVariableW`, `GetSystemInfo`, `GlobalMemoryStatusEx`, `GetComputerNameExW`, and `GetVersionEx` alternatives such as version helper functions. Version checks are discouraged; check for feature availability instead.

## Question 021

### Question
How do you implement a Windows service?

### Answer
Write a program that calls `StartServiceCtrlDispatcherW` with a service main function, registers a control handler with `RegisterServiceCtrlHandlerExW`, reports status with `SetServiceStatus`, and installs with `CreateServiceW` or `sc create`. In .NET, `BackgroundService` with `UseWindowsService` simplifies this.

## Question 022

### Question
What are COM basics a Win32 developer must know?

### Answer
Initialize COM on each thread with `CoInitializeEx` and choose an apartment model, create objects with `CoCreateInstance`, use interfaces derived from `IUnknown`, manage lifetime with `AddRef` and `Release` (or smart pointers like `Microsoft::WRL::ComPtr`), and check `HRESULT` values.

## Question 023

### Question
What is a manifest, and what does it control?

### Answer
An XML resource embedded in executables declaring DPI awareness, UAC execution level, supported OS versions, dependencies like Common Controls v6, and long path awareness. Missing manifest entries cause old-style controls or OS compatibility shims.

## Question 024

### Question
How do you support long file paths?

### Answer
Paths are traditionally limited to `MAX_PATH` (260 characters). Use `\\?\`-prefixed paths with Unicode APIs, or enable long path awareness in the manifest together with the system policy on Windows 10 version 1607 and later.

## Question 025

### Question
How do you debug Win32 applications?

### Answer
Use Visual Studio or WinDbg, enable debug symbols, check `GetLastError` and `HRESULT` values, use Spy++ to inspect windows and messages, Process Monitor for file and registry activity, and Application Verifier to catch handle and heap misuse.
