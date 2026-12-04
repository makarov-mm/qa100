# PowerShell — JuniorPlus

## Question 001

### Question
Why use -LiteralPath for a filename containing square brackets?

### Answer
It treats the supplied path literally. Parameters that interpret wildcard syntax may otherwise select a different item or fail to find the intended name.

## Question 002

### Question
What does `[CmdletBinding()]` add to a function?

### Answer
It makes the function an advanced function with common parameters like `-Verbose`, `-ErrorAction`, and `-WhatIf` support, parameter validation, and pipeline binding like compiled cmdlets.

## Question 003

### Question
How do you validate parameters?

### Answer
Use attributes such as `[Parameter(Mandatory)]`, `[ValidateSet('Dev','Prod')]`, `[ValidateRange(1, 10)]`, `[ValidatePattern()]`, and `[ValidateScript()]`. Invalid input fails before the function body runs.

## Question 004

### Question
How do you accept pipeline input in a function?

### Answer
Mark parameters with `ValueFromPipeline` or `ValueFromPipelineByPropertyName` and process items in a `process {}` block. `begin` and `end` blocks run once before and after the items.

## Question 005

### Question
Why is `$ErrorActionPreference = 'Stop'` common in automation scripts?

### Answer
It turns non-terminating errors into terminating ones so `try`/`catch` catches them and scripts stop on the first failure instead of continuing with partial state. It does not affect native executables' exit codes.

## Question 006

### Question
How do you handle native command failures in PowerShell 7?

### Answer
Check `$LASTEXITCODE` after each call, or enable `$PSNativeCommandUseErrorActionPreference = $true` (PowerShell 7.3+) so nonzero exit codes raise errors under `$ErrorActionPreference = 'Stop'`.

## Question 007

### Question
How do you pass arguments with spaces or quotes to native programs?

### Answer
Pass arguments as separate array elements, `& $tool @('--path', $path)`, and let PowerShell quote them. PowerShell 7.3+ improved native argument passing; check `$PSNativeCommandArgumentPassing` for edge cases with embedded quotes.

## Question 008

### Question
What is `-LiteralPath` versus `-Path`?

### Answer
`-Path` interprets wildcard characters like `*`, `?`, and square brackets, while `-LiteralPath` uses the exact string. Use `-LiteralPath` for paths from data that may contain brackets.

## Question 009

### Question
How do you create custom objects?

### Answer
Use `[pscustomobject]@{ Name = 'app'; Status = 'ok' }`. They work well with pipelines, export cleanly to CSV and JSON, and display as tables.

## Question 010

### Question
How do you work with REST APIs?

### Answer
`Invoke-RestMethod` sends requests and converts JSON responses to objects; `Invoke-WebRequest` gives access to raw responses and headers. Use `-Headers`, `-Body` with `ConvertTo-Json`, and handle errors with `try`/`catch`.

## Question 011

### Question
How do you manage credentials securely?

### Answer
Avoid plain-text passwords in scripts. Use `Get-Credential`, the SecretManagement module with a vault, managed identities in cloud environments, or CI secret variables. `SecureString` encryption with DPAPI is per user and machine.

## Question 012

### Question
What is PowerShell remoting?

### Answer
Running commands on remote machines with `Invoke-Command` and `Enter-PSSession`, over WinRM on Windows or SSH in PowerShell 7. It returns deserialized objects, so methods are not available on results.

## Question 013

### Question
How do you run tasks in parallel?

### Answer
PowerShell 7 supports `ForEach-Object -Parallel` with `-ThrottleLimit`, using runspaces. Variables from the outer scope need `$using:`. Jobs with `Start-ThreadJob` provide another option.

## Question 014

### Question
How do you write tests for PowerShell code?

### Answer
Use Pester with `Describe`, `It`, and `Should` assertions, mock commands with `Mock`, and run tests in CI. Pester 5 separates discovery and run phases, so setup goes in `BeforeAll`.

## Question 015

### Question
What is PSScriptAnalyzer?

### Answer
A static analysis tool checking scripts against best practices, such as using approved verbs, avoiding aliases in scripts, and not using `Write-Host` for output. Run it in CI and editors.

## Question 016

### Question
Why avoid aliases in scripts?

### Answer
Aliases like `%`, `?`, and `ls` are convenient interactively but reduce readability and may differ across platforms, for example `ls` and `curl` map to native commands on Linux. Use full cmdlet names in scripts.

## Question 017

### Question
How do you build a script module?

### Answer
Put functions in a `.psm1` file, export public functions with `Export-ModuleMember` or the manifest, create a `.psd1` manifest with metadata and version, and organize public and private functions in separate folders.

## Question 018

### Question
How do scopes work in PowerShell?

### Answer
Variables are scoped to scripts, functions, and modules, with child scopes reading parent variables. Use `$script:` for script-wide state, avoid `$global:`, and pass values through parameters.

## Question 019

### Question
How do you write log output for automation?

### Answer
Use `Write-Verbose`, `Write-Information`, and `Write-Warning` with structured messages, enable transcripts with `Start-Transcript` when needed, and write to files or CI logs consistently with timestamps.

## Question 020

### Question
What is the difference between `Invoke-Expression` and the call operator?

### Answer
`Invoke-Expression` evaluates a string as code, which risks injection when the string includes external input. The call operator `&` runs a command with explicit arguments and is safer. Avoid `Invoke-Expression` in automation.

## Question 021

### Question
How do you work with dates and time zones?

### Answer
Use `Get-Date`, `[datetime]::UtcNow`, and `[DateTimeOffset]` for unambiguous timestamps, format with `-Format 'o'` for ISO 8601, and convert time zones with .NET's `TimeZoneInfo`.

## Question 022

### Question
How do you call .NET APIs from PowerShell?

### Answer
Use static members with `[System.IO.Path]::Combine($a, $b)`, create objects with `[System.Text.StringBuilder]::new()`, and load assemblies with `Add-Type`. This fills gaps where no cmdlet exists.

## Question 023

### Question
What is the difference between `Write-Output` and `return`?

### Answer
All uncaptured output in a function becomes its output, not only the returned value. `return` exits the function and optionally outputs a value. Unintended output from commands like `ArrayList.Add` pollutes results; suppress with `$null =`.

## Question 024

### Question
How do you make scripts cross-platform?

### Answer
Use `Join-Path` and `[IO.Path]` for paths, avoid Windows-only cmdlets and aliases, check `$IsWindows`, `$IsLinux`, and `$IsMacOS`, and test on each platform in CI.

## Question 025

### Question
How do you parse text output from native tools?

### Answer
Prefer tools' structured output options such as JSON, then use `ConvertFrom-Json`. Otherwise use `-match` with named regex groups or `ConvertFrom-String` cautiously, and handle localized output differences.
