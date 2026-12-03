# WinAPI Junior Interview Questions

Understand the Win32 programming model: windows, messages, handles, and basic system calls.

## Question 001

### Question
What is the Windows API?

### Answer
The native C interface to Windows, also called Win32, exposing functions for windows, files, processes, threads, memory, registry, and more through system DLLs like `kernel32.dll`, `user32.dll`, and `gdi32.dll`. Frameworks like .NET, MFC, and Qt build on it.

## Question 002

### Question
What is a handle?

### Answer
An opaque value identifying a system resource, such as `HWND` for windows, `HANDLE` for files, processes, and events, `HDC` for device contexts, and `HICON` for icons. Handles must be released with the matching function, like `CloseHandle`, `DestroyWindow`, or `DeleteObject`.

## Question 003

### Question
What is the structure of a minimal Win32 GUI program?

### Answer
`wWinMain` registers a window class with `RegisterClassExW`, creates a window with `CreateWindowExW`, shows it, and runs a message loop with `GetMessage`, `TranslateMessage`, and `DispatchMessage`. A window procedure handles messages like `WM_PAINT` and `WM_DESTROY`.

## Question 004

### Question
What is a window procedure?

### Answer
A callback `LRESULT CALLBACK WndProc(HWND, UINT msg, WPARAM, LPARAM)` that Windows calls for each message sent to a window. It handles relevant messages and passes others to `DefWindowProc` for default behavior.

## Question 005

### Question
What is the message loop?

### Answer
A loop retrieving messages from the thread's queue with `GetMessage` and dispatching them to window procedures. It exits when `GetMessage` returns 0 after `PostQuitMessage` posts `WM_QUIT`. A blocked loop makes the window unresponsive.

## Question 006

### Question
What is the difference between `SendMessage` and `PostMessage`?

### Answer
`SendMessage` calls the target window procedure and waits for it to return a result; across threads it blocks until the target thread processes it. `PostMessage` places the message in the queue and returns immediately. Posting avoids deadlocks but provides no result.

## Question 007

### Question
What are `WPARAM` and `LPARAM`?

### Answer
Generic message parameters, pointer-sized integers whose meaning depends on the message. For `WM_SIZE`, `LPARAM` packs width and height, extracted with `LOWORD` and `HIWORD`. For `WM_COMMAND`, `WPARAM` contains the control ID and notification code.

## Question 008

### Question
How do you handle painting in Win32?

### Answer
Handle `WM_PAINT` by calling `BeginPaint`, drawing with GDI functions on the returned `HDC`, and calling `EndPaint`. Request repainting with `InvalidateRect`. Do not draw outside `WM_PAINT` for persistent content.

## Question 009

### Question
What is the difference between ANSI and Unicode functions?

### Answer
Many functions have `A` (ANSI code page) and `W` (UTF-16) versions, like `CreateFileA` and `CreateFileW`. The `UNICODE` macro selects the `W` version for unsuffixed names. Use the `W` functions with wide strings, since ANSI versions cannot represent all characters.

## Question 010

### Question
How do you get error details from a failed Win32 call?

### Answer
Many functions return `FALSE`, `NULL`, or `INVALID_HANDLE_VALUE` on failure; call `GetLastError()` immediately afterwards and convert the code to text with `FormatMessage`. Check each function's documentation, because conventions differ.

## Question 011

### Question
How do you open and read a file with Win32?

### Answer
Call `CreateFileW` with access rights and a creation disposition such as `OPEN_EXISTING`, check for `INVALID_HANDLE_VALUE`, read with `ReadFile`, and close with `CloseHandle`. `CreateFile` opens devices and pipes as well as files.

## Question 012

### Question
What is `HRESULT`?

### Answer
A 32-bit error code used by COM and many newer APIs, where negative values indicate failure. Check it with `SUCCEEDED(hr)` or `FAILED(hr)`. Examples are `S_OK`, `E_FAIL`, and `E_INVALIDARG`.

## Question 013

### Question
What is a DLL?

### Answer
A dynamic-link library containing code and data loaded into processes at runtime. Executables link to DLL exports through import libraries or load them dynamically with `LoadLibraryW` and `GetProcAddress`. Windows itself is mostly implemented as DLLs.

## Question 014

### Question
How do you create a process?

### Answer
Call `CreateProcessW` with the application path and command line, receiving process and thread handles in `PROCESS_INFORMATION`. Wait for exit with `WaitForSingleObject` and read the exit code with `GetExitCodeProcess`. Close both handles afterwards.

## Question 015

### Question
How do you create a thread?

### Answer
Use `CreateThread`, or `_beginthreadex` when using the C runtime, passing a thread function and parameter. Wait with `WaitForSingleObject` and close the handle. In C++, `std::thread` wraps these APIs.

## Question 016

### Question
What are common synchronization objects in Win32?

### Answer
Critical sections and slim reader/writer locks for in-process locking, mutexes for cross-process locking, events for signaling, semaphores for counting, and waitable timers. Kernel objects work with `WaitForSingleObject` and `WaitForMultipleObjects`.

## Question 017

### Question
What is the registry?

### Answer
A hierarchical database storing system and application configuration under root keys like `HKEY_CURRENT_USER` and `HKEY_LOCAL_MACHINE`. Use `RegOpenKeyExW`, `RegGetValueW`, and `RegSetValueExW`. Applications should store per-user settings under `HKCU\Software\<Company>\<App>`.

## Question 018

### Question
What are common controls?

### Answer
Standard UI controls such as buttons, edit boxes, list views, tree views, progress bars, and tab controls, created as child windows with predefined class names like `BUTTON` or `WC_LISTVIEW`. Enable modern visual styles with a manifest dependency on Common Controls version 6.

## Question 019

### Question
What are dialog boxes in Win32?

### Answer
Windows defined in resource templates and created with `DialogBox` (modal) or `CreateDialog` (modeless), using a dialog procedure to handle messages like `WM_INITDIALOG` and `WM_COMMAND`. They simplify forms with standard controls.

## Question 020

### Question
What are resources in a Win32 executable?

### Answer
Data compiled into the binary from `.rc` files: icons, menus, dialogs, strings, version information, and manifests. Load them with functions like `LoadIconW` and `LoadStringW`. String tables support localization.

## Question 021

### Question
How do you show a message box?

### Answer
`MessageBoxW(hwnd, L"File saved.", L"Info", MB_OK | MB_ICONINFORMATION);`. It returns the button the user pressed, such as `IDYES`. Pass the owner window so the dialog is modal to it.

## Question 022

### Question
What is a device context?

### Answer
An `HDC` represents a drawing surface, such as a window, printer, or memory bitmap, together with selected objects like pens, brushes, and fonts. Restore previously selected objects before deleting your GDI objects to avoid leaks.

## Question 023

### Question
What is the difference between `WM_CLOSE`, `WM_DESTROY`, and `WM_QUIT`?

### Answer
`WM_CLOSE` is sent when the user requests closing; the default handling calls `DestroyWindow`. `WM_DESTROY` is sent while the window is being destroyed, where the main window typically calls `PostQuitMessage`. `WM_QUIT` ends the message loop and is never dispatched to a window procedure.

## Question 024

### Question
What are window styles?

### Answer
Flags passed to `CreateWindowExW` controlling appearance and behavior, such as `WS_OVERLAPPEDWINDOW` for a standard top-level window, `WS_CHILD` for child controls, `WS_VISIBLE`, and extended styles like `WS_EX_TOPMOST`. They can be changed later with `SetWindowLongPtrW`.

## Question 025

### Question
How do you call Win32 functions from C#?

### Answer
Use P/Invoke with `[DllImport]` or source-generated `[LibraryImport]` declarations, or generate declarations with CsWin32. Match parameter types carefully, specify `CharSet` or string marshalling, and set `SetLastError = true` to read errors with `Marshal.GetLastPInvokeError()`.
