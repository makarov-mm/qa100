# Bash — JuniorPlus

## Question 001

### Question
How do you forward a script's original arguments to another command?

### Answer
Use quoted "$@" so each positional argument retains its own boundary, including empty arguments.

## Question 002

### Question
How do you parse command-line options?

### Answer
Use `getopts` for short options in a `while` loop with a `case` statement, or a manual loop with `case "$1"` and `shift` for long options. Validate required arguments and print usage on errors.

## Question 003

### Question
What is parameter expansion with defaults?

### Answer
`${var:-default}` uses a default if `var` is unset or empty, `${var:=default}` also assigns it, and `${var:?message}` exits with an error if unset. They make scripts robust to missing input.

## Question 004

### Question
What string manipulations does parameter expansion support?

### Answer
`${file%.txt}` removes a suffix, `${path##*/}` removes the longest prefix up to the last slash (basename), `${var/old/new}` replaces text, and `${#var}` gives the length. They avoid spawning external tools.

## Question 005

### Question
How do you create temporary files safely?

### Answer
Use `tmp=$(mktemp)` or `mktemp -d` for directories and remove them in a `trap` on `EXIT`. Never use predictable names like `/tmp/myscript.tmp`, which can be exploited.

## Question 006

### Question
What does `trap` do?

### Answer
It runs a command when the shell receives a signal or exits: `trap 'rm -rf "$tmpdir"' EXIT`. Use it for cleanup on success, failure, and interruption.

## Question 007

### Question
What is a here-document?

### Answer
A block of input passed to a command: `cat <<'EOF' > config.yml ... EOF`. Quoting the delimiter disables expansion inside; `<<-` strips leading tabs.

## Question 008

### Question
How do subshells affect variables?

### Answer
Commands in `( )`, pipelines, and command substitution run in subshells, so variable changes do not persist. A `while read` loop at the end of a pipeline loses its variables unless `shopt -s lastpipe` is used or input is redirected.

## Question 009

### Question
What is process substitution?

### Answer
`<(command)` provides command output as a file path, useful for commands expecting files: `diff <(sort a.txt) <(sort b.txt)`. It also avoids subshell variable loss with `while read ... done < <(cmd)`.

## Question 010

### Question
How do you use `find` safely with file names containing spaces?

### Answer
Use `find . -name '*.log' -print0 | xargs -0 rm` or `find ... -exec cmd {} +`. Null-delimited output handles any characters except null bytes.

## Question 011

### Question
What are `grep`, `sed`, and `awk` used for?

### Answer
`grep` searches lines by pattern, `sed` edits streams with substitutions, and `awk` processes columns and fields with a small programming language. Combine them in pipelines for text processing.

## Question 012

### Question
How do you check whether a command exists?

### Answer
Use `command -v tool >/dev/null 2>&1 || { echo "tool is required" >&2; exit 1; }`. Avoid `which`, whose behavior varies between systems.

## Question 013

### Question
How do you handle errors without `set -e` surprises?

### Answer
Check critical commands explicitly with `if ! cmd; then ...; fi` or `cmd || die "message"`, define a `die` function that prints to stderr and exits, and test failure paths.

## Question 014

### Question
What is `shift` used for?

### Answer
It removes the first positional parameter, moving the rest down. It is used while parsing options and arguments in loops.

## Question 015

### Question
How do you do arithmetic?

### Answer
Use `$(( a + b ))` for integer math and `(( count++ ))` for updates. Bash has no floating-point arithmetic; use `bc`, `awk`, or another language for decimals.

## Question 016

### Question
How do you write a `case` statement?

### Answer
`case "$env" in dev|test) ... ;; prod) ... ;; *) echo "unknown" >&2; exit 1 ;; esac`. It matches glob patterns and is clearer than chains of `if` statements.

## Question 017

### Question
How do you make scripts idempotent?

### Answer
Check state before changing it, use `mkdir -p`, `ln -sfn`, and conditional creation, and make reruns produce the same result. Idempotent scripts are safe to retry after failures.

## Question 018

### Question
How do you log from scripts?

### Answer
Write a `log` function that prints timestamps and levels to stderr, such as `printf '%s [%s] %s\n' "$(date -u +%FT%TZ)" "$level" "$*" >&2`. Keep stdout for data.

## Question 019

### Question
Why prefer `printf` over `echo`?

### Answer
`echo` behavior varies between shells for escape sequences and options like `-n` or `-e`. `printf` has consistent behavior and precise formatting.

## Question 020

### Question
How do you check exit statuses of all commands in a pipeline?

### Answer
Use `set -o pipefail` for the overall status, or inspect the `PIPESTATUS` array immediately after the pipeline for each command's status.

## Question 021

### Question
How do you read user input securely?

### Answer
Use `read -r` to avoid backslash interpretation and `read -rs` for passwords without echo. Validate input before using it in commands, and never pass it to `eval`.

## Question 022

### Question
What is `eval`, and why avoid it?

### Answer
`eval` re-parses a string as shell code. With untrusted input it enables command injection, and even with trusted input it makes code hard to reason about. Use arrays and parameter expansion instead.

## Question 023

### Question
How do you pass a list of arguments to another command safely?

### Answer
Build an array `args=(--verbose --output "$out")` and call `cmd "${args[@]}"`. Building a string and expanding it unquoted breaks on spaces.

## Question 024

### Question
How do you schedule scripts?

### Answer
Use cron or systemd timers. Cron runs with a minimal environment, so set `PATH`, use absolute paths, redirect output to logs, and prevent overlapping runs with `flock`.

## Question 025

### Question
How do you prevent concurrent runs of a script?

### Answer
Use `flock` with a lock file: `exec 9>/var/lock/deploy.lock; flock -n 9 || exit 1`. The lock is released automatically when the process exits.
