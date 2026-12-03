# WinAPI Senior Interview Questions

Lead native Windows development: architecture, security hardening, compatibility, and modernization of Win32 codebases.

## Question 001

### Question
How do you decide when native Win32 code is still the right choice?

### Answer
For system utilities, drivers' user-mode components, shell integrations, high-performance or low-latency software, game engines, and products requiring minimal dependencies. For business UI, higher-level frameworks are usually more productive. Isolate native parts behind clear interfaces.

## Question 002

### Question
How do you modernize a large legacy Win32 or MFC application?

### Answer
Migrate to current compilers and C++ standards, adopt RAII and WIL, fix DPI awareness, add tests around business logic, extract logic from UI code, introduce modern UI gradually with XAML Islands, WebView2, or separate processes, and keep the build reproducible.

## Question 003

### Question
What are XAML Islands, and when would you use them?

### Answer
They host WinUI controls inside Win32 windows, allowing legacy apps to adopt modern UI incrementally. They add dependency and packaging complexity, so use them for specific screens where modern controls provide clear value.

## Question 004

### Question
How do you harden a native Windows application against attacks?

### Answer
Enable compiler and linker mitigations like ASLR, DEP, Control Flow Guard, CET shadow stacks, and `/GS`, use safe string functions, fuzz parsers, validate all external input, minimize privileges, secure DLL loading, sign binaries, and run static analysis such as `/analyze` and CodeQL.

## Question 005

### Question
How do you design privilege separation in a Windows product?

### Answer
Run the main app at medium integrity as `asInvoker`, move privileged operations into a service with a narrow, authenticated IPC interface, validate every request, and log actions. Avoid running entire applications elevated.

## Question 006

### Question
What are common vulnerabilities in privileged Windows services?

### Answer
Unquoted service paths, writable service binaries or directories, insecure IPC endpoints, DLL search order hijacking, TOCTOU issues with file paths, and trusting client-supplied paths without impersonation. Review ACLs and use secure defaults.

## Question 007

### Question
How do you maintain backward compatibility across Windows versions?

### Answer
Check feature availability with `GetProcAddress` or API sets rather than version numbers, declare supported OS in manifests, test on the oldest supported version, and use delay loading for optional newer APIs. Document minimum supported versions.

## Question 008

### Question
How do you approach packaging and deployment for native apps?

### Answer
Use MSIX for clean install and uninstall, automatic updates, and package identity, or MSI for enterprise scenarios needing custom actions. Sign all binaries, provide silent installation, and test upgrades and rollbacks. Avoid writing to protected locations at runtime.

## Question 009

### Question
How do you design a native plugin system with stable ABI?

### Answer
Expose C interfaces or COM-style interfaces with versioning, avoid passing C++ standard library types across module boundaries, define memory ownership and allocators explicitly, and load plugins with secure search paths. Consider running untrusted plugins out of process.

## Question 010

### Question
Why is passing C++ objects across DLL boundaries risky?

### Answer
Different compiler versions, settings, or C runtime instances may lay out types differently and use separate heaps. Passing `std::string` or freeing memory allocated in another module can crash. Use C ABI, COM interfaces, or ensure identical toolchains and shared runtime.

## Question 011

### Question
How do you approach high-DPI and multi-monitor support in a legacy app?

### Answer
Start with system DPI awareness, then move to per-monitor V2 window by window using `SetThreadDpiAwarenessContext`, fix layout code relying on fixed pixels, and replace bitmap assets. Mixed-mode DPI lets old windows remain bitmap-scaled during migration.

## Question 012

### Question
How do you plan diagnostics for native products in the field?

### Answer
Emit ETW and TraceLogging events, collect crash dumps through WER or a crash reporting service with symbol server integration, include build IDs in telemetry, and provide support tools to capture traces. Privacy and consent requirements apply.

## Question 013

### Question
How do you manage symbols and source indexing?

### Answer
Publish PDBs to a symbol server for every release build, embed source link or source indexing information, keep symbols for all supported versions, and ensure crash analysis tools can fetch them automatically.

## Question 014

### Question
How do you evaluate performance in native Windows applications?

### Answer
Use Windows Performance Toolkit for system-level traces, Visual Studio profiler and VTune for CPU hotspots, ETW events for application-level timing, and measure startup, responsiveness, and memory. Focus on wait chains and lock contention as well as CPU.

## Question 015

### Question
How do you handle Windows on ARM support?

### Answer
Build native ARM64 binaries, or ARM64EC to mix ARM64 code with x64 dependencies incrementally, test all native dependencies, avoid architecture-specific assumptions and intrinsics without fallbacks, and validate performance on real ARM devices.

## Question 016

### Question
What is ARM64EC?

### Answer
An ABI for Windows on ARM that is compatible with x64 code in the same process, allowing an application to port modules to native ARM64 gradually while still loading x64 plugins and libraries under emulation.

## Question 017

### Question
How do you set coding standards for Win32 C++ teams?

### Answer
Require RAII for all handles, consistent error handling with `HRESULT` and WIL macros, Unicode APIs only, compiler warnings as errors with `/W4`, static analysis, safe DLL loading, and code review checklists for security-sensitive code.

## Question 018

### Question
How do you handle accessibility in custom Win32 controls?

### Answer
Implement UI Automation providers exposing roles, names, states, and patterns, raise automation events on changes, support keyboard navigation and high contrast, and test with Narrator, NVDA, and Accessibility Insights.

## Question 019

### Question
How do you approach testing native Windows code?

### Answer
Unit test logic with Google Test or the Microsoft C++ test framework, abstract OS calls behind interfaces for fault injection, run tests under Application Verifier and AddressSanitizer, fuzz parsers, and automate UI tests with UI Automation-based tools for key scenarios.

## Question 020

### Question
How do you decide between Win32, WinUI 3, WPF, and web technologies for a new Windows desktop app?

### Answer
Consider team skills, required performance, UI richness, deployment, and cross-platform needs. Win32 offers maximum control, WinUI 3 modern native UI, WPF mature .NET tooling, and web technologies cross-platform reach. Many products combine a native core with a higher-level UI.

## Question 021

### Question
How do you handle code signing and SmartScreen reputation?

### Answer
Sign every binary and installer with a trusted certificate, preferably with hardware-protected keys or cloud signing services, timestamp signatures, and build reputation over time. Unsigned or newly signed binaries trigger SmartScreen warnings for users.

## Question 022

### Question
How do you manage third-party native dependencies?

### Answer
Use a package manager like vcpkg with versioned manifests, track licenses and vulnerabilities, build dependencies with the same compiler settings, and avoid vendoring modified copies without documentation. Update regularly to receive security fixes.

## Question 023

### Question
How would you reduce crash rates in a mature native product?

### Answer
Analyze crash buckets from WER or telemetry by frequency, fix top crashes first, add assertions and defensive checks around frequent failure sites, run fuzzers and verifiers in CI, and monitor crash rates per release to catch regressions early.

## Question 024

### Question
How do you mentor developers new to Win32 programming?

### Answer
Teach the message loop, handles and ownership, error handling patterns, Unicode, threading and synchronization, and debugging tools. Use small exercises like a custom control and a named pipe server, and review code for resource management and security.

## Question 025

### Question
What does a healthy native Windows codebase look like to you?

### Answer
Modern C++ with RAII for all resources, consistent error handling, DPI awareness, secure defaults and mitigations, automated builds with symbols published, tests and fuzzers in CI, clear module boundaries, and reliable crash diagnostics.
