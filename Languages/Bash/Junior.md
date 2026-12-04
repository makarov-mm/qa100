# Bash — Junior

## Question 001

### Question
Why quote a variable expansion used as a path?

### Answer
Double quotes keep the expanded value together, including spaces, and prevent pathname expansion. An unquoted expansion can turn one input into multiple arguments.

## Question 002

### Question
What does the shebang line do?

### Answer
`#!/usr/bin/env bash` at the top of a script tells the kernel which interpreter to run when the script is executed directly. Using `env` finds Bash on the `PATH`. The script also needs execute permission, set with `chmod +x`.

## Question 003

### Question
How do you declare and use variables?

### Answer
Assign without spaces, `name="value"`, and expand with `"$name"` or `"${name}"`. Variables are strings by default. Use `local` inside functions to avoid changing global state.

## Question 004

### Question
What is the difference between single and double quotes?

### Answer
Single quotes preserve every character literally. Double quotes allow variable and command expansion but prevent word splitting and globbing. Quote expansions by default.

## Question 005

### Question
What is word splitting?

### Answer
Unquoted expansions are split on characters in `IFS`, typically spaces, tabs, and newlines, and then globbed. A file named `my report.txt` becomes two arguments if `$file` is unquoted.

## Question 006

### Question
What do `$?`, `$#`, `$@`, and `$0` mean?

### Answer
`$?` is the last command's exit status, `$#` the number of positional arguments, `"$@"` all arguments as separate words, and `$0` the script name.

## Question 007

### Question
What is an exit status?

### Answer
Every command returns an integer from 0 to 255; 0 means success, nonzero means failure. `if`, `&&`, and `||` use exit statuses. Scripts should exit with nonzero codes on failure.

## Question 008

### Question
How do `&&` and `||` work?

### Answer
`cmd1 && cmd2` runs `cmd2` only if `cmd1` succeeds; `cmd1 || cmd2` runs `cmd2` only if `cmd1` fails. Combining them as an if-else can misbehave if the middle command fails.

## Question 009

### Question
How do you write an `if` statement?

### Answer
`if [[ -f "$file" ]]; then ...; elif ...; else ...; fi`. `[[ ]]` is a Bash test construct safer than `[ ]`, supporting pattern matching and avoiding many quoting pitfalls.

## Question 010

### Question
What are common file test operators?

### Answer
`-f` regular file exists, `-d` directory exists, `-e` path exists, `-r`, `-w`, `-x` for permissions, `-s` non-empty file, and `-L` symbolic link.

## Question 011

### Question
How do you compare numbers and strings?

### Answer
Use `(( a > b ))` or `[[ $a -gt $b ]]` for integers and `[[ $s == "text" ]]` for strings. `<` inside `[[ ]]` compares strings lexicographically, not numbers.

## Question 012

### Question
How do you loop over files safely?

### Answer
`for f in ./*.log; do [[ -e "$f" ]] || continue; ...; done`, quoting `"$f"` inside. Never loop over `$(ls)` output, which breaks on spaces and special characters.

## Question 013

### Question
How do you read a file line by line?

### Answer
`while IFS= read -r line; do ...; done < file.txt`. `IFS=` preserves leading and trailing whitespace, and `-r` prevents backslash interpretation.

## Question 014

### Question
What is command substitution?

### Answer
`$(command)` runs a command and substitutes its output, with trailing newlines removed. Prefer it over backticks because it nests cleanly. Quote it when the result may contain spaces.

## Question 015

### Question
What is a pipeline?

### Answer
`cmd1 | cmd2` connects standard output of `cmd1` to standard input of `cmd2`, running them concurrently. The pipeline's exit status is the last command's status unless `pipefail` is set.

## Question 016

### Question
How does redirection work?

### Answer
`>` writes stdout to a file, `>>` appends, `<` reads stdin from a file, `2>` redirects stderr, and `2>&1` sends stderr where stdout goes. `&>` redirects both in Bash.

## Question 017

### Question
How do you define and call a function?

### Answer
`greet() { local name="$1"; echo "Hello, $name"; }` and call it as `greet "Ann"`. Functions return exit statuses with `return`; output data by printing it.

## Question 018

### Question
What are arrays in Bash?

### Answer
Indexed arrays like `files=(a.txt "b c.txt")` accessed with `"${files[@]}"`, and associative arrays declared with `declare -A`. Quoting `"${arr[@]}"` preserves each element as one word.

## Question 019

### Question
What are `stdin`, `stdout`, and `stderr`?

### Answer
File descriptors 0, 1, and 2. Print normal output to stdout and diagnostics to stderr with `echo "error" >&2`, so pipelines and logs separate data from messages.

## Question 020

### Question
What does `set -e` do?

### Answer
It makes the script exit when a command fails, with many exceptions such as commands in conditions, parts of `&&` lists, and in some function contexts. It helps but does not replace explicit error handling.

## Question 021

### Question
What do `set -u` and `set -o pipefail` do?

### Answer
`set -u` treats unset variables as errors, catching typos. `pipefail` makes a pipeline fail if any command in it fails, not just the last one.

## Question 022

### Question
How do you make a script portable between Bash and `sh`?

### Answer
Scripts using Bash features like `[[ ]]`, arrays, and `local` must run with Bash. Target POSIX `sh` only when required and test with `dash`. Declare the interpreter explicitly.

## Question 023

### Question
What are environment variables, and how do you export them?

### Answer
Variables passed to child processes. `export NAME=value` makes a variable available to commands started afterwards. `VAR=value command` sets it for one command only.

## Question 024

### Question
How do you check a script for common mistakes?

### Answer
Run ShellCheck, which flags unquoted variables, useless constructs, and portability issues, and `bash -n script.sh` for syntax checks. Integrate both into CI.

## Question 025

### Question
How do you debug a Bash script?

### Answer
Run `bash -x script.sh` or add `set -x` to print each command after expansion. `PS4` can include line numbers, such as `PS4='+${LINENO}: '`.
