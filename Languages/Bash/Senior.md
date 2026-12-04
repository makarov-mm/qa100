# Bash — Senior

## Question 001

### Question
How would you test a Bash release script's failure handling?

### Answer
Run it in a temporary directory with controlled inputs and a deliberately failing dependency. Check its exit status, cleanup, and whether a previous successful release remains usable.

## Question 002

### Question
What role should Bash play in a modern delivery pipeline?

### Answer
Glue code: invoking tools, setting up environments, and simple orchestration. Business logic, complex parsing, and long workflows belong in tested programs or declarative tools. Keep Bash scripts short, strict, and well tested.

## Question 003

### Question
How do you set standards for shell scripts in an organization?

### Answer
Define a style guide, require a Bash shebang and strict mode with explicit error handling, enforce ShellCheck and shfmt in CI, provide shared helper libraries for logging and retries, and require tests for release-critical scripts.

## Question 004

### Question
How do you design release scripts that are safe to resume?

### Answer
Make each step check the current state before acting, record completed steps, use idempotent operations, separate irreversible actions with confirmation or guards, and verify the final state. Test resuming after failures at each step.

## Question 005

### Question
How do you test a release script's failure handling systematically?

### Answer
Inject failures by stubbing commands to fail at specific steps, run the script in disposable containers, assert exit codes, cleanup actions, and that no partial state remains, and test reruns after each failure point.

## Question 006

### Question
How do you reduce risk from scripts running with root privileges?

### Answer
Run as non-root wherever possible, use `sudo` for specific commands with restricted rules, validate all inputs and paths, avoid `eval`, set a safe `PATH`, and review scripts like production code.

## Question 007

### Question
How do you handle portability across Linux distributions and macOS?

### Answer
Know differences between GNU and BSD tools such as `sed -i`, `date`, and `readlink -f`, detect the platform, require GNU tools explicitly, or move portable logic into a language with consistent runtimes.

## Question 008

### Question
How do you approach migrating complex shell automation to another tool?

### Answer
Inventory scripts and their responsibilities, identify declarative replacements such as Ansible, Terraform, or CI features, rewrite complex logic in Python or Go with tests, and keep thin shell wrappers for compatibility during migration.

## Question 009

### Question
How do you ensure reproducibility of build scripts?

### Answer
Pin tool versions, run builds in containers with defined images, avoid relying on the host environment, set locale and time zone, and record versions in build logs.

## Question 010

### Question
How do you audit and observe automation scripts in production?

### Answer
Log structured events with timestamps and context, send logs centrally, record who ran what and when, emit metrics for durations and failures, and alert on failed scheduled jobs.

## Question 011

### Question
How do you prevent supply-chain risks in scripts such as `curl | bash` installers?

### Answer
Avoid piping remote scripts directly to a shell; download, verify checksums or signatures, pin versions, and review installers. Prefer package managers with signed packages.

## Question 012

### Question
How do you design CI jobs that use shell steps safely?

### Answer
Enable strict mode in each step, avoid inline secrets, quote variables from CI contexts, guard against injection from untrusted inputs like branch names or pull request titles, and keep complex logic in versioned scripts.

## Question 013

### Question
What is shell injection in CI workflows?

### Answer
Interpolating untrusted values such as pull request titles directly into shell commands can execute attacker-controlled code. Pass values through environment variables and quote them instead of embedding them in script text.

## Question 014

### Question
How do you manage configuration for scripts across environments?

### Answer
Load configuration from files or environment variables with validation, keep defaults explicit, fail when required values are missing, and avoid environment-specific branches scattered throughout code.

## Question 015

### Question
How do you handle concurrency between multiple scheduled scripts?

### Answer
Use `flock` locks per resource, design jobs to tolerate running concurrently or skip if locked, and monitor for jobs that exceed their schedule interval.

## Question 016

### Question
How do you review shell scripts effectively?

### Answer
Check quoting, error handling, behavior with empty or unexpected input, idempotency, use of temporary files and cleanup, secret handling, and ShellCheck results. Ask how the script behaves when interrupted.

## Question 017

### Question
How do you handle long-running operations in shell scripts?

### Answer
Provide progress output, set timeouts, make operations resumable, handle signals for cleanup, and consider moving them to job systems with retry and monitoring capabilities.

## Question 018

### Question
How do you document shell scripts?

### Answer
Include a usage message with examples, comments explaining non-obvious logic and assumptions, required tools and environment variables, exit codes, and links to runbooks for operational scripts.

## Question 019

### Question
How do you decide between Bash and PowerShell for cross-platform automation?

### Answer
Bash is ubiquitous on Linux and macOS, while PowerShell 7 offers object pipelines and runs cross-platform, which helps mixed Windows and Linux environments. Choose based on target systems and team skills, avoiding mixing both without reason.

## Question 020

### Question
How do you handle versioned deployments with rollback in shell?

### Answer
Keep release directories versioned, switch via atomic symlinks, maintain database migration compatibility, record the previous version, and implement a tested rollback command that switches back and restarts services.

## Question 021

### Question
How do you protect against accidental execution in the wrong environment?

### Answer
Require explicit environment arguments, display the target and ask for confirmation for production unless running in approved CI, check hostnames or account IDs, and use separate credentials per environment.

## Question 022

### Question
How do you manage shared shell libraries?

### Answer
Version them, source them by absolute path or from a known location, use namespaced function names to avoid collisions, keep them small and tested, and document their functions.

## Question 023

### Question
How do you handle exit codes consistently across many scripts?

### Answer
Define conventions such as 0 for success, 1 for general failure, and specific codes for usage errors or missing dependencies, document them, and make CI and orchestrators interpret them consistently.

## Question 024

### Question
How do you mentor engineers on writing safe shell scripts?

### Answer
Teach quoting, exit statuses, strict mode limitations, arrays for arguments, traps for cleanup, and ShellCheck usage through reviewing real scripts, and encourage moving complex logic to other languages.

## Question 025

### Question
What does a healthy collection of shell scripts look like to you?

### Answer
Short, focused scripts with strict mode and explicit checks, ShellCheck-clean, formatted consistently, tested with Bats in CI, idempotent, documented usage, no embedded secrets, and complex logic moved into proper programs.
