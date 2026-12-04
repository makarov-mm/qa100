# Bash — Middle

## Question 001

### Question
Why can a pipeline appear successful after its producer fails?

### Answer
By default Bash reports the last command's status for the pipeline. Enable pipefail when an earlier failing stage should affect the overall result and handle expected nonzero statuses.

## Question 002

### Question
What is the "unofficial Bash strict mode", and what are its limits?

### Answer
`set -euo pipefail` with a safer `IFS`. It catches many errors, but `set -e` is ignored in conditions, in functions called from conditions, and in some command substitutions, and `pipefail` can fail on harmless `SIGPIPE`. Explicit checks remain necessary.

## Question 003

### Question
Why can `local var=$(cmd)` hide a failure?

### Answer
The exit status of the line is that of `local`, which succeeds, not of `cmd`. Declare first with `local var`, then assign `var=$(cmd)` so `set -e` or explicit checks see the failure.

## Question 004

### Question
How do you handle `SIGPIPE` in pipelines with `pipefail`?

### Answer
When a consumer like `head` exits early, the producer may receive `SIGPIPE` and exit with status 141, failing the pipeline. Avoid early-exit consumers for critical pipelines or handle status 141 explicitly.

## Question 005

### Question
How do you write robust deployment scripts for Linux servers?

### Answer
Use strict mode with explicit checks, validate inputs and environment, make steps idempotent, use atomic operations like writing to a temp file then `mv`, log each step, clean up with traps, and verify postconditions.

## Question 006

### Question
How do you update a file atomically?

### Answer
Write the new content to a temporary file in the same directory, `fsync` if durability matters, then `mv` it over the original. `rename` is atomic on the same filesystem, so readers see either the old or new file.

## Question 007

### Question
How do you deploy a new release directory safely?

### Answer
Upload to a versioned directory, run checks, then atomically switch a `current` symlink with `ln -sfn` and a `mv -T` of a temporary link, and restart or reload services. Keep previous releases for rollback.

## Question 008

### Question
How do you manage services with systemd from scripts?

### Answer
Use `systemctl daemon-reload` after unit changes, `systemctl restart` or `reload`, and check status with `systemctl is-active --quiet`. Inspect logs with `journalctl -u service --since`.

## Question 009

### Question
How do you test Bash scripts?

### Answer
Use Bats or shUnit2 for unit tests of functions, run scripts in containers for integration tests, mock commands by placing stubs earlier on `PATH`, and test failure scenarios such as missing files and failing commands.

## Question 010

### Question
How do you make scripts safe for file names with newlines or special characters?

### Answer
Use null-delimited processing with `find -print0`, `read -r -d ''`, and `xargs -0`, quote every expansion, and use `--` before file arguments so names starting with `-` are not treated as options.

## Question 011

### Question
How do you handle signals for graceful shutdown in a wrapper script?

### Answer
Trap `TERM` and `INT`, forward them to child processes, wait for them to exit, and run cleanup. Use `exec` for the final command when the script should be replaced by the process, so signals reach it directly.

## Question 012

### Question
Why use `exec` in container entrypoint scripts?

### Answer
Without `exec`, the shell remains PID 1 and may not forward signals, so containers fail to stop gracefully. `exec "$@"` replaces the shell with the main process.

## Question 013

### Question
How do you handle timeouts for external commands?

### Answer
Use `timeout 30s cmd` from coreutils, check for exit status 124 indicating a timeout, and combine with retries for network operations.

## Question 014

### Question
How do you implement retries with backoff?

### Answer
Loop with an attempt counter, run the command, break on success, sleep with increasing delays such as doubling, and fail after the maximum attempts with a clear message.

## Question 015

### Question
How do you secure scripts that handle secrets?

### Answer
Pass secrets through environment variables or files with restrictive permissions rather than command-line arguments visible in `ps`, disable tracing with `set +x` around secret usage, and avoid writing secrets to logs.

## Question 016

### Question
How do you parse JSON in shell scripts?

### Answer
Use `jq` to extract and transform JSON safely instead of grep or sed. For complex data processing, switch to Python or another language.

## Question 017

### Question
When should a script be rewritten in another language?

### Answer
When it grows beyond a few hundred lines, needs complex data structures, error handling, JSON processing, concurrency, or unit testing. Python or Go scripts are easier to maintain for such logic.

## Question 018

### Question
How do you use `set -x` output effectively in CI?

### Answer
Enable it selectively for debugging sections, customize `PS4` with file, line, and function names, and send trace output to stderr or a separate file descriptor with `BASH_XTRACEFD`.

## Question 019

### Question
How do you handle locale-dependent behavior?

### Answer
Sorting, character classes, and number formats depend on the locale. Set `LC_ALL=C` for byte-wise, predictable processing in scripts, or set a specific UTF-8 locale when needed.

## Question 020

### Question
How do you check disk space and fail early?

### Answer
Use `df --output=avail -B1 "$dir"` to check available bytes before large operations and abort with a clear message if below a threshold.

## Question 021

### Question
How do you write a script that works in minimal containers?

### Answer
Check for required tools at startup, avoid GNU-specific options when running on Alpine with BusyBox, or install needed packages explicitly. Test the script in the target image.

## Question 022

### Question
How do you compare versions in Bash?

### Answer
Use `sort -V` to order version strings, for example checking whether the smallest of two versions is the required minimum. Avoid naive string comparison, which fails for `1.10` versus `1.9`.

## Question 023

### Question
How do you structure a larger Bash script?

### Answer
Use a `main` function called at the end, small functions with local variables, constants at the top, a usage function, argument parsing, and a library file sourced for shared helpers.

## Question 024

### Question
How do you prevent destructive mistakes such as `rm -rf "$dir/"*` with an empty variable?

### Answer
Use `set -u`, validate variables with `${dir:?}`, check paths are under an expected root, and prefer `rm -rf -- "${dir:?}/subdir"`. Dry-run options help for destructive operations.

## Question 025

### Question
How do you parallelize work in shell scripts?

### Answer
Use `xargs -P` or GNU parallel with a concurrency limit, or start background jobs with `&` and `wait`, checking each job's exit status. Limit parallelism to avoid overloading systems.
