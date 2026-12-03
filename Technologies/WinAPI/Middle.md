# WinAPI Middle Interview Questions

Build robust native Windows components: high-performance I/O, memory management, security, COM, and diagnostics.

## Question 001

### Question
How does virtual memory management work in Win32?

### Answer
`VirtualAlloc` reserves address ranges and commits pages separately, allowing large sparse structures. `VirtualProtect` changes page protection, and `VirtualFree` releases memory. Heaps from `HeapCreate` and the C runtime build on these primitives.

## Question 002

### Question
When would you use memory-mapped files?

### Answer
For random access to large files without explicit reads, sharing data between processes, or loading data lazily on demand. The OS pages data in as accessed. Map views sized appropriately, and handle `EXCEPTION_IN_PAGE_ERROR` if the underlying file becomes unavailable.

## Question 003

### Question
How do you design a high-performance server with I/O completion ports?

### Answer
Create one completion port, associate sockets or files, issue overlapped operations, and run a pool of worker threads sized near the CPU count calling `GetQueuedCompletionStatusEx` to process batches. Keep per-operation context in structures that extend `OVERLAPPED`.

## Question 004

### Question
What are the pitfalls of overlapped I/O?

### Answer
The buffer and `OVERLAPPED` structure must remain valid until completion, operations can complete synchronously, cancellation with `CancelIoEx` still produces a completion, and closing handles with pending I/O needs careful sequencing. Leaks and use-after-free bugs are common.

## Question 005

### Question
How do you implement a robust named pipe server?

### Answer
Create multiple pipe instances with `CreateNamedPipeW`, use overlapped I/O to accept and serve clients concurrently, apply a restrictive security descriptor, validate all input, and handle client disconnects. Use `PIPE_REJECT_REMOTE_CLIENTS` for local-only communication.

## Question 006

### Question
How do you secure IPC endpoints?

### Answer
Set explicit DACLs on pipes, shared memory, and events, verify client identity with functions like `GetNamedPipeClientProcessId` or impersonation, avoid predictable global object names that allow squatting, and treat all received data as untrusted.

## Question 007

### Question
What is impersonation?

### Answer
A thread temporarily running with a client's security context, using `ImpersonateNamedPipeClient` or `ImpersonateLoggedOnUser`, so access checks apply to the client. Always revert with `RevertToSelf`, and be careful with impersonation levels.

## Question 008

### Question
How do COM threading apartments work?

### Answer
Single-threaded apartments (STA) serialize calls to objects on one thread with a message loop, as required for UI components. The multithreaded apartment (MTA) allows calls from any thread, and objects must be thread-safe. Calls across apartments are marshalled through proxies.

## Question 009

### Question
What causes deadlocks with COM and STA threads?

### Answer
An STA thread blocking without pumping messages, for example waiting on a lock while a cross-apartment call needs to be dispatched to it. Use `CoWaitForMultipleHandles` or message-pumping waits in STA threads, and avoid blocking UI threads.

## Question 010

### Question
How do you write a COM component in modern C++?

### Answer
Use WRL or C++/WinRT to implement interfaces, `IUnknown` reference counting, and class factories with less boilerplate. Register with registry entries or registration-free COM manifests, and define interfaces in IDL for marshalling.

## Question 011

### Question
What is C++/WinRT?

### Answer
A header-only C++17 projection for Windows Runtime APIs, giving modern C++ access to WinRT types with smart references and coroutines for async operations. It replaces C++/CX and is used with the Windows App SDK.

## Question 012

### Question
What is the Windows App SDK?

### Answer
A set of libraries decoupled from the OS release, providing WinUI 3, windowing, app lifecycle, notifications, and other modern APIs to desktop Win32 applications, including unpackaged ones. It lets classic desktop apps adopt modern features.

## Question 013

### Question
How do you handle structured exceptions?

### Answer
Structured Exception Handling catches hardware and OS exceptions like access violations with `__try`/`__except`. Use it for crash reporting or isolating specific risky operations, not to hide bugs. Vectored exception handlers and `SetUnhandledExceptionFilter` support global handling.

## Question 014

### Question
How do you produce useful crash dumps?

### Answer
Configure Windows Error Reporting LocalDumps in the registry or call `MiniDumpWriteDump` from an unhandled exception filter in a separate watchdog process, include relevant memory, and keep symbols on a symbol server for analysis in WinDbg.

## Question 015

### Question
How do you diagnose handle and memory leaks?

### Answer
Monitor handle counts and private bytes in Task Manager or Performance Monitor, use `!htrace` and `!heap` in WinDbg, enable Application Verifier, use UMDH or Windows Performance Recorder heap tracing to find allocation stacks, and wrap resources in RAII types.

## Question 016

### Question
What is ETW, and why use it?

### Answer
Event Tracing for Windows is a high-performance kernel-level tracing system. Applications emit events through TraceLogging or manifest-based providers, and tools like Windows Performance Recorder and Analyzer correlate them with CPU, disk, and scheduling data for deep performance analysis.

## Question 017

### Question
How do you implement efficient file system change monitoring?

### Answer
Use `ReadDirectoryChangesW` with overlapped I/O, handle buffer overflows by rescanning, and debounce bursts of events. For volume-wide indexing, the USN change journal is more reliable and efficient.

## Question 018

### Question
How do you work with job objects?

### Answer
Job objects group processes to apply limits on memory, CPU rate, and process count, and to terminate all child processes together with `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`. They are useful for sandboxing and managing worker processes.

## Question 019

### Question
What are the integrity levels, and how do they affect applications?

### Answer
Processes run at low, medium, high, or system integrity. Lower-integrity processes cannot write to higher-integrity objects, and UI Privilege Isolation blocks sending certain messages to higher-integrity windows. Sandboxed browsers use low integrity or AppContainers.

## Question 020

### Question
What is an AppContainer?

### Answer
A sandbox that restricts a process to declared capabilities, isolating file, registry, and network access. Store apps and browser sandboxes use it. Win32 apps can run components in AppContainers for defense in depth.

## Question 021

### Question
How do you handle Unicode correctly at Win32 boundaries?

### Answer
Use UTF-16 `W` APIs internally, convert to and from UTF-8 with `MultiByteToWideChar` and `WideCharToMultiByte` at boundaries, handle surrogate pairs, and do not assume one `wchar_t` equals one character. Windows 10 1903+ allows UTF-8 as the process code page via manifest.

## Question 022

### Question
How do you integrate a Win32 app with modern Windows features?

### Answer
Use the Windows App SDK for notifications and windowing, give the app package identity with sparse packages for features requiring identity, implement jump lists and share targets, and support dark mode via `DwmSetWindowAttribute` for title bars.

## Question 023

### Question
How do you implement a robust single-instance application?

### Answer
Create a named mutex in the session namespace to detect existing instances, forward arguments over a named pipe or `WM_COPYDATA`, and bring the existing window to front with `AllowSetForegroundWindow` and `SetForegroundWindow`. Account for multiple user sessions.

## Question 024

### Question
What considerations apply to writing shell extensions?

### Answer
They run inside Explorer and other processes, so crashes and slowness affect the shell. Keep them small, thread-safe, and fast, avoid heavy dependencies, register carefully, and consider out-of-process alternatives such as packaged extensions or the modern context menu APIs.

## Question 025

### Question
How do you use Windows Performance Recorder to find slowness?

### Answer
Record a trace with CPU, disk, and file I/O profiles while reproducing the issue, open it in Windows Performance Analyzer, inspect CPU usage by process and stack with symbols, look at wait analysis for blocked threads, and correlate with your ETW events.
