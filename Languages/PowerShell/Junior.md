# PowerShell — Junior

## Question 001

### Question
What flows through a typical PowerShell cmdlet pipeline?

### Answer
Cmdlets generally pass objects with properties and types. Select a property directly before formatting the final human-readable output.

## Question 002

### Question
What is the difference between Windows PowerShell and PowerShell 7?

### Answer
Windows PowerShell 5.1 ships with Windows and runs on .NET Framework. PowerShell 7 is cross-platform, open source, runs on modern .NET, and is installed separately as `pwsh`. New scripts should target PowerShell 7 unless they need Windows-only modules.

## Question 003

### Question
What is a cmdlet?

### Answer
A lightweight command following the Verb-Noun naming convention, such as `Get-ChildItem` or `Set-Content`. Cmdlets output objects, accept pipeline input, and share common parameters like `-Verbose` and `-ErrorAction`.

## Question 004

### Question
How do you discover commands and help?

### Answer
Use `Get-Command *service*` to find commands, `Get-Help Get-Service -Examples` for documentation, and `Get-Member` to see an object's properties and methods.

## Question 005

### Question
How do you filter and select objects in a pipeline?

### Answer
`Where-Object` filters objects by condition and `Select-Object` chooses properties: `Get-Process | Where-Object CPU -gt 100 | Select-Object Name, CPU`. Filter as early as possible, ideally with cmdlet parameters.

## Question 006

### Question
What are variables and how are they declared?

### Answer
Variables start with `$`, like `$count = 5`. They are dynamically typed but can be constrained with type accelerators such as `[int]$count = 5`. Automatic variables include `$_`, `$PSItem`, `$LASTEXITCODE`, and `$Error`.

## Question 007

### Question
What is the difference between single and double quotes?

### Answer
Double-quoted strings expand variables and subexpressions like `"Hello $name"` and `"$($user.Name)"`. Single-quoted strings are literal. Use single quotes when no expansion is intended.

## Question 008

### Question
How do arrays and hash tables work?

### Answer
Arrays are created with `@(1, 2, 3)` and indexed from zero. Hash tables use `@{ Name = 'app'; Port = 8080 }`. `[ordered]@{}` preserves key order. Adding to arrays with `+=` creates new arrays and is slow in loops.

## Question 009

### Question
How do you write a loop?

### Answer
`foreach ($item in $items) { ... }`, `for ($i = 0; $i -lt 10; $i++) { ... }`, or the pipeline with `ForEach-Object`. The `foreach` statement is usually faster than `ForEach-Object` for in-memory collections.

## Question 010

### Question
What are comparison operators?

### Answer
`-eq`, `-ne`, `-gt`, `-lt`, `-ge`, `-le`, `-like` for wildcards, `-match` for regex, and `-contains` or `-in` for collection membership. String comparisons are case-insensitive by default; `-ceq` is case-sensitive.

## Question 011

### Question
How do you define a function?

### Answer
`function Get-Greeting { param([string]$Name) "Hello $Name" }`. Use approved verbs, typed parameters, and return objects rather than formatted text.

## Question 012

### Question
What is the execution policy?

### Answer
A safety setting controlling which scripts can run, such as `RemoteSigned` or `AllSigned`, mainly on Windows. It is not a security boundary against malicious users but prevents accidental execution of unsigned downloaded scripts.

## Question 013

### Question
How do you handle errors?

### Answer
Use `try`/`catch`/`finally`. Non-terminating errors are not caught unless you set `-ErrorAction Stop` or `$ErrorActionPreference = 'Stop'`. Inspect `$_` in `catch` for details.

## Question 014

### Question
What is the difference between terminating and non-terminating errors?

### Answer
A terminating error stops the current command or script and can be caught. A non-terminating error is written to the error stream while the command continues with other items. Many cmdlets produce non-terminating errors by default.

## Question 015

### Question
How do you read and write files?

### Answer
`Get-Content` reads lines, `Set-Content` and `Add-Content` write text, and `Out-File` writes formatted output. Specify `-Encoding utf8` explicitly when compatibility matters. Use `-Raw` to read the whole file as one string.

## Question 016

### Question
How do you work with CSV and JSON?

### Answer
`Import-Csv` and `Export-Csv -NoTypeInformation` convert between CSV and objects; `ConvertFrom-Json` and `ConvertTo-Json -Depth 10` handle JSON. Set `-Depth` because the default truncates nested objects.

## Question 017

### Question
Why should formatting cmdlets be used only at the end of a pipeline?

### Answer
`Format-Table` and `Format-List` produce formatting objects for display, not data. Passing their output to `Export-Csv` or other commands produces useless results. Select properties first, format last.

## Question 018

### Question
How do you run external programs?

### Answer
Call them directly, like `git status`, or with the call operator `& $exePath args`. Check `$LASTEXITCODE` afterwards. `Start-Process` is useful when you need a new window, elevation, or `-Wait`.

## Question 019

### Question
What are the output streams in PowerShell?

### Answer
Success output, error, warning, verbose, debug, and information streams. Use `Write-Output` or implicit output for data, `Write-Verbose` for diagnostics, and `Write-Error` for errors. `Write-Host` writes to the information stream for display.

## Question 020

### Question
What is splatting?

### Answer
Passing parameters from a hash table with `@params`, for example `Copy-Item @copyArgs`. It makes long commands readable and lets you build parameters conditionally.

## Question 021

### Question
How do you work with the registry and environment variables?

### Answer
The registry is exposed as drives like `HKCU:` and used with `Get-ItemProperty` and `Set-ItemProperty`. Environment variables are accessed through `$env:PATH` or the `Env:` drive.

## Question 022

### Question
What are modules?

### Answer
Packages of functions, cmdlets, and resources, loaded with `Import-Module` or automatically when commands are used. Install modules from the PowerShell Gallery with `Install-PSResource` or `Install-Module`.

## Question 023

### Question
What is the `-WhatIf` parameter?

### Answer
A common parameter supported by cmdlets that change state, showing what would happen without making changes. Your own functions support it with `[CmdletBinding(SupportsShouldProcess)]` and `$PSCmdlet.ShouldProcess`.

## Question 024

### Question
How do you measure how long a command takes?

### Answer
`Measure-Command { ... }` returns a `TimeSpan`. For repeated measurements, run several times and compare, since the first run may include module loading.

## Question 025

### Question
How do you edit and debug scripts?

### Answer
Use Visual Studio Code with the PowerShell extension for syntax highlighting, IntelliSense, PSScriptAnalyzer warnings, and breakpoints. `Set-PSBreakpoint` works from the console.
