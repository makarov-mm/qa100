# PowerShell — Middle

## Question 001

### Question
How do you make a failed native build tool fail a PowerShell deployment step?

### Answer
Capture the tool's exit status in $LASTEXITCODE immediately and handle a nonzero result explicitly. A native process has its own exit-code contract.

## Question 002

### Question
How do you design a reliable build script in PowerShell?

### Answer
Set strict mode and stop-on-error preferences, check every native exit code, use functions for steps with clear inputs, log each step, fail fast with meaningful messages, and keep paths and versions in parameters or configuration files.

## Question 003

### Question
What does `Set-StrictMode -Version Latest` do?

### Answer
It makes PowerShell raise errors for references to uninitialized variables, nonexistent properties, and certain bad syntax. It catches typos that would otherwise silently produce `$null`.

## Question 004

### Question
How do you structure deployment automation for idempotency?

### Answer
Check current state before each action, for example whether a service, folder, or IIS site exists, make changes only when needed, and verify the result. Desired State Configuration and similar tools apply this approach declaratively.

## Question 005

### Question
What is PowerShell Desired State Configuration?

### Answer
DSC declares the desired configuration of machines with resources, and a configuration engine applies and monitors it. DSC v3 is a cross-platform, standalone tool; Azure Machine Configuration uses DSC concepts for cloud policy.

## Question 006

### Question
How do you use PowerShell in CI/CD pipelines?

### Answer
Run `pwsh` steps in GitHub Actions or Azure Pipelines, pass secrets via pipeline variables, fail on errors and exit codes, publish test results from Pester as NUnit or JUnit XML, and keep scripts in version control alongside code.

## Question 007

### Question
How do you return a meaningful exit code from a PowerShell script?

### Answer
Use `exit 1` for failure or let a terminating error end the script; `pwsh -File` returns a nonzero exit code on unhandled errors. CI systems rely on exit codes, so do not swallow errors.

## Question 008

### Question
How do you handle errors from native tools that write to stderr?

### Answer
Many tools write progress to stderr. In PowerShell 7, stderr output does not trigger errors by default, so rely on exit codes. Redirect with `2>&1` when you need to capture all output.

## Question 009

### Question
How do you manage module versions in automation?

### Answer
Pin module versions with `#Requires -Modules @{ ModuleName='Az.Accounts'; RequiredVersion='...' }` or install specific versions in CI, avoid relying on whatever is installed on agents, and vendor modules if needed.

## Question 010

### Question
How do you write performant PowerShell for large data?

### Answer
Avoid `+=` on arrays in loops and use `[System.Collections.Generic.List[object]]` or pipeline output collection, filter early with cmdlet parameters, use `foreach` statements over `ForEach-Object` for in-memory data, and stream large files.

## Question 011

### Question
How do you automate Azure with PowerShell?

### Answer
Use the Az modules, authenticate with managed identities or service principals using federated credentials in CI, set the subscription context explicitly, and prefer idempotent deployments with Bicep or ARM templates over imperative scripts for infrastructure.

## Question 012

### Question
How do you secure PowerShell automation?

### Answer
Use least-privilege accounts, avoid embedding secrets, enable script block logging and transcription for auditing, sign scripts where required, and constrain remote endpoints with Just Enough Administration (JEA).

## Question 013

### Question
What is Just Enough Administration?

### Answer
JEA creates constrained remoting endpoints where users can run only specific commands with defined parameters under a privileged virtual account, reducing the need for full administrator rights.

## Question 014

### Question
How do you test functions that call external systems?

### Answer
Wrap external calls in small functions and mock them in Pester, use `Should -Invoke` to verify calls, and run integration tests separately against real or containerized systems.

## Question 015

### Question
How do you handle configuration for multiple environments?

### Answer
Store environment-specific values in JSON or PSD1 files loaded with `Import-PowerShellDataFile`, select by parameter, validate required keys at startup, and keep secrets in vaults.

## Question 016

### Question
How do you produce structured logs from scripts?

### Answer
Emit objects or JSON lines with timestamps, levels, and context, use `Write-Information` with tags, and send logs to central systems in CI or production. Structured logs are easier to search than free text.

## Question 017

### Question
How do runspaces differ from jobs?

### Answer
Runspaces are in-process execution environments used by `ForEach-Object -Parallel` and thread jobs, fast but sharing the process. Background jobs (`Start-Job`) run in separate processes with more isolation and overhead.

## Question 018

### Question
How do you deal with differences between Windows PowerShell and PowerShell 7 in scripts?

### Answer
Check `$PSVersionTable.PSVersion` and edition, avoid features unavailable in 5.1 if both must be supported, test in both, and use the Windows compatibility layer in PowerShell 7 for Windows-only modules where needed.

## Question 019

### Question
How do you implement retries for flaky operations?

### Answer
Wrap calls in a loop with a maximum attempt count, exponential backoff with `Start-Sleep`, and retry only on transient errors. Log each attempt and fail clearly after the final attempt.

## Question 020

### Question
How do you manage IIS or Windows services with PowerShell?

### Answer
Use the IISAdministration or WebAdministration modules for sites and app pools, `Get-Service`, `Set-Service`, and `New-Service` for services, and verify states after changes. Stop and start services gracefully with timeouts.

## Question 021

### Question
How do you package and distribute internal PowerShell modules?

### Answer
Publish to a private repository with PSResourceGet, version modules semantically, include manifests with dependencies, sign them if policies require, and document installation.

## Question 022

### Question
How do you prevent command injection in scripts that build commands?

### Answer
Pass arguments as arrays to the call operator instead of building strings, avoid `Invoke-Expression`, validate inputs with parameter attributes, and quote values correctly when calling shells.

## Question 023

### Question
How do you debug scripts that run in CI?

### Answer
Enable `-Verbose` and `Set-PSDebug -Trace` temporarily, print environment and version information, capture transcripts as artifacts, and reproduce locally with the same PowerShell version and modules.

## Question 024

### Question
How do you handle long paths and special characters on Windows?

### Answer
PowerShell 7 supports long paths when the OS setting is enabled. Use `-LiteralPath`, avoid relying on legacy APIs, and test with paths containing spaces, brackets, and Unicode characters.

## Question 025

### Question
How do you verify a deployment succeeded?

### Answer
Check postconditions explicitly: service running, health endpoint responding, correct file versions or hashes deployed, and configuration applied. Fail the deployment if verification fails and keep rollback steps ready.
