# PowerShell — Senior

## Question 001

### Question
What makes a deployment script safe to resume after a partial run?

### Answer
Inspect actual state before each change, keep versioned inputs, and verify postconditions. A rerun should handle an already-created resource without repeating an irreversible effect.

## Question 002

### Question
When should automation be written in PowerShell versus other tools?

### Answer
PowerShell excels at Windows administration, .NET integration, and object-based scripting across platforms. For declarative infrastructure use Terraform or Bicep, for complex applications use a general-purpose language, and for Linux-only shell glue Bash may be simpler.

## Question 003

### Question
How do you design a maintainable automation codebase?

### Answer
Organize code into modules with tested functions, keep scripts thin as entry points, use consistent parameter conventions, version and publish modules, enforce PSScriptAnalyzer rules, and document usage with comment-based help.

## Question 004

### Question
How do you design deployment scripts that are safe to rerun?

### Answer
Make every step check actual state, separate planning from execution, use versioned inputs, record progress markers, and verify postconditions. Irreversible steps such as data migrations need explicit guards and backups.

## Question 005

### Question
How do you handle partial failures in multi-server deployments?

### Answer
Deploy in batches with health checks, stop on failure thresholds, record which servers were updated, and provide rollback or roll-forward procedures. Avoid leaving mixed versions without knowing their state.

## Question 006

### Question
How do you secure CI/CD credentials used by PowerShell automation?

### Answer
Use workload identity federation or managed identities instead of stored secrets, scope permissions narrowly per pipeline, rotate remaining secrets, mask secrets in logs, and review who can modify pipeline scripts.

## Question 007

### Question
How do you audit PowerShell activity in an enterprise?

### Answer
Enable script block logging, module logging, and transcription through Group Policy, forward logs to a SIEM, and monitor for suspicious patterns such as encoded commands or downloaded scripts. Attackers frequently abuse PowerShell.

## Question 008

### Question
What are Constrained Language Mode and application control?

### Answer
With Windows Defender Application Control or AppLocker policies, PowerShell runs untrusted scripts in Constrained Language Mode, restricting .NET access and dangerous features, while signed trusted scripts run in Full Language mode.

## Question 009

### Question
How do you test infrastructure automation?

### Answer
Unit test functions with Pester mocks, run integration tests against ephemeral environments, validate templates and configurations before deployment, and use what-if modes to preview changes.

## Question 010

### Question
How do you manage module dependencies across many teams?

### Answer
Maintain an internal repository, pin versions in requirements files, publish compatible releases with semantic versioning, provide changelogs, and test common modules against the scripts that consume them.

## Question 011

### Question
How do you handle Windows build automation for native and .NET projects?

### Answer
Locate tools with `vswhere`, invoke MSBuild or `dotnet` with explicit configurations, check exit codes, cache dependencies, sign binaries in a controlled step, and produce versioned artifacts with checksums.

## Question 012

### Question
How do you evaluate replacing legacy batch or VBScript automation?

### Answer
VBScript is deprecated on Windows. Inventory scripts, rewrite critical ones in PowerShell with tests, preserve behavior with characterization runs, and remove dependencies on deprecated components.

## Question 013

### Question
How do you approach cross-platform automation in mixed environments?

### Answer
Use PowerShell 7 for shared logic, abstract platform-specific operations, use SSH remoting for Linux hosts, and test on all target platforms. Consider configuration management tools for large fleets.

## Question 014

### Question
How do you make automation observable?

### Answer
Emit structured logs with correlation IDs, report metrics such as duration and failure counts, send notifications for failures, and keep run histories for audits. Long-running automation should report progress.

## Question 015

### Question
How do you approach error handling conventions in a module library?

### Answer
Throw terminating errors for invalid usage, write non-terminating errors for per-item failures in pipelines, use typed exceptions or error IDs, and document behavior so callers can handle errors consistently.

## Question 016

### Question
How do you manage secrets for on-premises automation?

### Answer
Use the SecretManagement module with vault extensions for enterprise vaults, Group Managed Service Accounts for services, and avoid DPAPI-encrypted files shared between machines.

## Question 017

### Question
How do you handle large-scale remoting operations?

### Answer
Use `Invoke-Command` with multiple computers and throttling, handle unreachable hosts, collect structured results with computer names, and consider PowerShell 7 parallelism or orchestration tools for thousands of hosts.

## Question 018

### Question
How do you review PowerShell code?

### Answer
Check error handling and exit codes, idempotency, input validation, secret handling, use of approved verbs and full cmdlet names, pipeline efficiency, testability, and PSScriptAnalyzer results.

## Question 019

### Question
How do you introduce PowerShell standards in an organization?

### Answer
Publish a style guide, provide module templates with Plaster or similar tools, enforce analysis and tests in CI, offer shared modules for common tasks, and run internal training sessions.

## Question 020

### Question
How do you migrate scripts from Windows PowerShell 5.1 to PowerShell 7?

### Answer
Test scripts under PowerShell 7, update modules to compatible versions, replace removed features such as some WMI cmdlets with CIM equivalents, use compatibility sessions for remaining Windows-only modules, and update scheduled tasks to call `pwsh`.

## Question 021

### Question
How do you protect production from accidental destructive commands?

### Answer
Require `-WhatIf` previews and `-Confirm` for destructive actions, implement `SupportsShouldProcess` with high `ConfirmImpact`, restrict credentials by environment, and require approvals for production pipelines.

## Question 022

### Question
How do you handle state between deployment runs?

### Answer
Store state explicitly in files, tags, or a database, query actual resource state rather than trusting stored state alone, and reconcile differences. Implicit state on build agents leads to unreliable deployments.

## Question 023

### Question
How do you version and release automation alongside application code?

### Answer
Keep deployment scripts in the same repository or versioned with the application, tag releases together, and ensure each application version deploys with the scripts it was tested with.

## Question 024

### Question
How do you mentor engineers who write PowerShell like Bash?

### Answer
Explain the object pipeline, show how text parsing becomes property access, teach error streams and exit codes, and refactor real scripts together to demonstrate idiomatic patterns.

## Question 025

### Question
What does a healthy PowerShell automation codebase look like to you?

### Answer
Modular, tested functions; idempotent deployment steps with verification; strict error handling; no embedded secrets; pinned module versions; consistent logging; documentation; and analysis in CI.
