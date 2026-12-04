

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 32 — Bash Automation

---

## Lab Information

**Lab Number:** 32  
**Category:** Automation  
**Difficulty:** Intermediate–Advanced  
**Estimated Duration:** 120–180 Minutes  
**Tool:** Gobuster  
**Scripting Language:** Bash  
**Environment:** Linux / Ubuntu / WSL

---

# Table of Contents

1. Lab Objective
2. Why Automate Gobuster?
3. Bash Fundamentals
4. Prepare the Automation Environment
5. Exercise 1 — Your First Bash Script
6. Exercise 2 — Execute Gobuster from Bash
7. Exercise 3 — Command-Line Arguments
8. Exercise 4 — Input Validation
9. Exercise 5 — Timestamped Output
10. Exercise 6 — Error Handling
11. Exercise 7 — Reusable Functions
12. Exercise 8 — Directory Enumeration Automation
13. Exercise 9 — Multiple Target Processing
14. Exercise 10 — Logging and Reporting
15. Final Project — Gobuster Bash Automation Runner
16. Troubleshooting
17. Knowledge Questions
18. Evaluation Rubric
19. Completion Checklist

---

# 1. Lab Objective

In this laboratory, you will learn how to automate Gobuster using Bash.

You will build a command-line script that can:

- Accept a target URL.
- Accept a wordlist path.
- Validate user input.
- Check whether Gobuster is installed.
- Execute directory enumeration.
- Create timestamped output directories.
- Save scan results.
- Record execution logs.
- Handle errors.
- Process multiple approved targets.
- Produce a basic summary.

By the end of this laboratory, you should understand how to build a reusable Bash automation tool rather than repeatedly typing the same Gobuster commands.

## Learning Outcomes

After completing this lab, you should be able to:

1. Write Bash scripts.
2. Use variables and functions.
3. Handle command-line arguments.
4. Validate files and directories.
5. Execute external commands.
6. Capture exit codes.
7. Redirect command output.
8. Process multiple targets.
9. Organize scan results.
10. Build a reusable automation workflow.

---

# 2. Why Automate Gobuster?

Imagine that you need to perform directory enumeration against five authorized training applications.

Without automation, you might execute:

```bash
gobuster dir -u http://127.0.0.1:8000 -w wordlist.txt
gobuster dir -u http://127.0.0.1:8002 -w wordlist.txt
gobuster dir -u http://127.0.0.1:8003 -w wordlist.txt
gobuster dir -u http://127.0.0.1:8004 -w wordlist.txt
gobuster dir -u http://127.0.0.1:8005 -w wordlist.txt
```

This approach has several disadvantages:

- Repetitive commands.
- Inconsistent output locations.
- Manual result management.
- Greater possibility of typing errors.
- Difficulties reproducing an assessment.

Automation helps standardize the workflow.

## 2.1 Manual vs Automated Workflow

| Manual Workflow | Automated Workflow |
|---|---|
| Execute commands individually | Execute a reusable script |
| Create output files manually | Generate output files automatically |
| Check dependencies manually | Validate dependencies |
| Repeat target configuration | Read targets from an input file |
| Organize results manually | Create structured directories |

Automation does not replace understanding.

You must still know what the commands do and how to interpret their output.

---

# 3. Bash Fundamentals

Before building the automation tool, understand the Bash concepts you will use.

## 3.1 Variables

Variables store values.

```bash
TARGET="http://127.0.0.1:8000"
WORDLIST="wordlist.txt"

echo "$TARGET"
echo "$WORDLIST"
```

Use `$VARIABLE` to access a variable's value.

## 3.2 Command Substitution

Command substitution captures the output of a command.

```bash
CURRENT_DATE=$(date +%Y-%m-%d)
```

Display it:

```bash
echo "$CURRENT_DATE"
```

## 3.3 Conditions

Bash supports conditional statements.

```bash
if [ -f "wordlist.txt" ]; then
    echo "Wordlist exists."
else
    echo "Wordlist not found."
fi
```

Useful file checks:

| Expression | Meaning |
|---|---|
| `-f` | File exists and is a regular file |
| `-d` | Directory exists |
| `-e` | Path exists |
| `-r` | File is readable |
| `-x` | File is executable |
| `-z` | String is empty |
| `-n` | String is not empty |

## 3.4 Loops

A `for` loop processes multiple values.

```bash
for number in 1 2 3 4 5; do
    echo "Target number: $number"
done
```

## 3.5 Functions

Functions let you reuse code.

```bash
show_message() {
    echo "Gobuster automation started."
}

show_message
```

## 3.6 Exit Codes

Commands return an exit code.

```bash
gobuster version

echo "$?"
```

Generally:

- `0` indicates success.
- A nonzero value indicates an error or unsuccessful execution.

The exact meaning of a particular tool's exit code should be checked in its documentation.

---

# 4. Prepare the Automation Environment

## 4.1 Create the Project Directory

Run:

```bash
mkdir -p ~/Gobuster-Lab/Bash-Automation
```

Enter the directory:

```bash
cd ~/Gobuster-Lab/Bash-Automation
```

Create the project structure:

```bash
mkdir -p scripts
mkdir -p wordlists
mkdir -p targets
mkdir -p results
mkdir -p logs
```

Your structure should resemble:

```text
Bash-Automation/
|
+-- scripts/
+-- wordlists/
+-- targets/
+-- results/
+-- logs/
```

## 4.2 Verify Bash

Run:

```bash
bash --version
```

## 4.3 Verify Gobuster

Run:

```bash
gobuster version
```

## 4.4 Verify the Current Directory

Run:

```bash
pwd
```

---

# 5. Exercise 1 — Your First Bash Script

Let's create a basic script.

Create:

```text
scripts/hello.sh
```

Add:

```bash
#!/usr/bin/env bash

echo "================================"
echo "     Gobuster Master Academy"
echo "================================"

echo "Bash automation is working."
echo "Current user: $(whoami)"
echo "Current directory: $(pwd)"
echo "Current date: $(date)"
```

## 5.1 Make the Script Executable

Run:

```bash
chmod +x scripts/hello.sh
```

## 5.2 Execute It

Run:

```bash
./scripts/hello.sh
```

Alternatively:

```bash
bash scripts/hello.sh
```

## Expected Observation

You should see:

- Academy title.
- Current username.
- Current working directory.
- Current date.

## Exercise Task

Modify the script to also display:

- Bash version.
- Gobuster version.
- Operating system information.

Useful commands:

```bash
bash --version
gobuster version
uname -a
```

---

# 6. Exercise 2 — Execute Gobuster from Bash

Now we will execute Gobuster from a script.

Create:

```text
scripts/basic-scan.sh
```

Add:

```bash
#!/usr/bin/env bash

TARGET="http://127.0.0.1:8000"
WORDLIST="wordlists/directories.txt"

echo "[INFO] Starting Gobuster"
echo "[INFO] Target: $TARGET"
echo "[INFO] Wordlist: $WORDLIST"

gobuster dir \
    -u "$TARGET" \
    -w "$WORDLIST"
```

## 6.1 Prepare the Wordlist

Create:

```text
wordlists/directories.txt
```

Add:

```text
admin
dashboard
login
api
health
robots.txt
```

## 6.2 Execute the Script

Run:

```bash
chmod +x scripts/basic-scan.sh
```

Then:

```bash
./scripts/basic-scan.sh
```

Make sure the local training application is running on port `8000`.

## Exercise Task

Modify the script to:

1. Display a start message.
2. Execute Gobuster.
3. Display a completion message.

Do not assume that displaying a completion message means the scan succeeded. You will add proper exit-code handling later.

---

# 7. Exercise 3 — Command-Line Arguments

Hardcoded targets make scripts less reusable.

Instead of changing the script every time, accept arguments.

## 7.1 Understand Positional Arguments

Example:

```bash
#!/usr/bin/env bash

TARGET="$1"
WORDLIST="$2"

echo "Target: $TARGET"
echo "Wordlist: $WORDLIST"
```

Here:

- `$1` is the first argument.
- `$2` is the second argument.
- `$#` represents the number of arguments.
- `$@` represents all arguments.

## 7.2 Create a Parameterized Script

Create:

```text
scripts/scan-arguments.sh
```

Add:

```bash
#!/usr/bin/env bash

TARGET="$1"
WORDLIST="$2"

if [ -z "$TARGET" ] || [ -z "$WORDLIST" ]; then
    echo "Usage: $0 <target-url> <wordlist>"
    exit 1
fi

gobuster dir \
    -u "$TARGET" \
    -w "$WORDLIST"
```

## 7.3 Execute the Script

Run:

```bash
./scripts/scan-arguments.sh \
    http://127.0.0.1:8000 \
    wordlists/directories.txt
```

## 7.4 Test Missing Arguments

Run:

```bash
./scripts/scan-arguments.sh
```

The script should display usage instructions.

## Exercise Task

Modify the script to reject:

- Missing target.
- Missing wordlist.
- More than two arguments.

---

# 8. Exercise 4 — Input Validation

A professional automation script should validate its inputs before executing a scan.

## 8.1 Validate Gobuster Installation

Add:

```bash
if ! command -v gobuster >/dev/null 2>&1; then
    echo "[ERROR] Gobuster is not installed."
    exit 1
fi
```

`command -v` checks whether a command can be found in the current environment.

## 8.2 Validate the Wordlist

Add:

```bash
if [ ! -f "$WORDLIST" ]; then
    echo "[ERROR] Wordlist does not exist."
    exit 1
fi
```

## 8.3 Validate Read Permissions

Add:

```bash
if [ ! -r "$WORDLIST" ]; then
    echo "[ERROR] Wordlist is not readable."
    exit 1
fi
```

## 8.4 Validate the Target

For this laboratory, accept only HTTP and HTTPS URLs:

```bash
if [[ ! "$TARGET" =~ ^https?:// ]]; then
    echo "[ERROR] Target must start with http:// or https://"
    exit 1
fi
```

This is a basic format check, not proof that the destination is safe or authorized.

The script must also enforce a fixed approved target list before scanning.

## Exercise Task

Test these inputs:

| Input | Expected Behavior |
|---|---|
| Valid local URL | Continue |
| Missing URL | Reject |
| Missing wordlist | Reject |
| Nonexistent wordlist | Reject |
| Invalid URL prefix | Reject |
| Gobuster unavailable | Reject |

---

# 9. Exercise 5 — Timestamped Output

Saving every scan to the same file can overwrite earlier results.

Use timestamps to create unique filenames.

## 9.1 Understand Date Formatting

Run:

```bash
date +"%Y%m%d_%H%M%S"
```

Example:

```text
20261204_143015
```

## 9.2 Create a Timestamped Result

Add:

```bash
TIMESTAMP=$(date +"%Y%m%d_%H%M%S")

OUTPUT_DIR="results/$TIMESTAMP"

mkdir -p "$OUTPUT_DIR"

OUTPUT_FILE="$OUTPUT_DIR/gobuster-results.txt"
```

Execute Gobuster:

```bash
gobuster dir \
    -u "$TARGET" \
    -w "$WORDLIST" \
    -o "$OUTPUT_FILE"
```

## 9.3 Verify the Output

Run:

```bash
find results -type f
```

You should see a timestamped result file.

## Exercise Task

Add the following information to a separate metadata file:

- Target.
- Wordlist.
- Start timestamp.
- Gobuster version.
- Output filename.

---

# 10. Exercise 6 — Error Handling

An automation script must detect failures.

## 10.1 Capture the Exit Code

Example:

```bash
gobuster dir \
    -u "$TARGET" \
    -w "$WORDLIST" \
    -o "$OUTPUT_FILE"

EXIT_CODE=$?

if [ "$EXIT_CODE" -eq 0 ]; then
    echo "[SUCCESS] Gobuster completed."
else
    echo "[ERROR] Gobuster failed with exit code $EXIT_CODE"
fi
```

The exit code must be captured immediately after the command.

## 10.2 Use `set -u`

Add:

```bash
set -u
```

This helps detect attempts to use unset variables.

## 10.3 Understand `set -e`

`set -e` can cause a script to terminate when certain commands fail.

However, its behavior depends on the command context and shell rules.

Do not blindly combine `set -e` with custom error handling. Understand which failures should stop execution and which should be recorded.

## Exercise Task

Modify your script so that:

- Invalid input stops execution.
- A missing dependency stops execution.
- A failed scan is recorded.
- A successful scan is recorded.
- The script displays a final status.

---

# 11. Exercise 7 — Reusable Functions

Functions make the automation script easier to maintain.

## 11.1 Create a Logging Function

```bash
log_info() {
    echo "[INFO] $1"
}

log_error() {
    echo "[ERROR] $1" >&2
}

log_success() {
    echo "[SUCCESS] $1"
}
```

Use:

```bash
log_info "Starting assessment"
log_success "Configuration loaded"
log_error "Wordlist not found"
```

## 11.2 Create a Dependency Check Function

```bash
check_gobuster() {
    if ! command -v gobuster >/dev/null 2>&1; then
        log_error "Gobuster is not installed."
        return 1
    fi

    log_success "Gobuster is available."
}
```

Call:

```bash
check_gobuster || exit 1
```

## 11.3 Create a Wordlist Validation Function

```bash
check_wordlist() {
    local wordlist="$1"

    if [ ! -f "$wordlist" ] || [ ! -r "$wordlist" ]; then
        log_error "Wordlist is missing or unreadable."
        return 1
    fi

    return 0
}
```

## Exercise Task

Create separate functions for:

1. Dependency validation.
2. Wordlist validation.
3. Target validation.
4. Output directory creation.
5. Gobuster execution.
6. Result reporting.

---

# 12. Exercise 8 — Directory Enumeration Automation

Now combine the concepts.

Create:

```text
scripts/gobuster-dir.sh
```

Use the following implementation:

```bash
#!/usr/bin/env bash

set -u

log_info() {
    echo "[INFO] $1"
}

log_error() {
    echo "[ERROR] $1" >&2
}

log_success() {
    echo "[SUCCESS] $1"
}

check_gobuster() {
    command -v gobuster >/dev/null 2>&1 || {
        log_error "Gobuster is not installed."
        return 1
    }
}

validate_target() {
    local target="$1"

    if [[ ! "$target" =~ ^https?:// ]]; then
        log_error "Invalid URL format."
        return 1
    fi

    return 0
}

validate_wordlist() {
    local wordlist="$1"

    if [ ! -f "$wordlist" ] || [ ! -r "$wordlist" ]; then
        log_error "Wordlist is missing or unreadable."
        return 1
    fi

    return 0
}

create_output_directory() {
    local timestamp

    timestamp=$(date +"%Y%m%d_%H%M%S")

    OUTPUT_DIR="results/$timestamp"

    mkdir -p "$OUTPUT_DIR"
}

run_scan() {
    local target="$1"
    local wordlist="$2"
    local output_file="$3"

    log_info "Starting directory enumeration."
    log_info "Target: $target"

    gobuster dir \
        -u "$target" \
        -w "$wordlist" \
        -o "$output_file"

    local exit_code=$?

    if [ "$exit_code" -eq 0 ]; then
        log_success "Scan completed."
    else
        log_error "Scan failed with exit code $exit_code."
        return "$exit_code"
    fi
}

main() {
    if [ "$#" -ne 2 ]; then
        log_error "Usage: $0 <target-url> <wordlist>"
        return 1
    fi

    local target="$1"
    local wordlist="$2"

    check_gobuster || return 1
    validate_target "$target" || return 1
    validate_wordlist "$wordlist" || return 1

    create_output_directory || return 1

    local output_file="$OUTPUT_DIR/gobuster-results.txt"

    run_scan "$target" "$wordlist" "$output_file"
}

main "$@"
```

## 12.1 Execute the Script

Run:

```bash
chmod +x scripts/gobuster-dir.sh
```

Then:

```bash
./scripts/gobuster-dir.sh \
    http://127.0.0.1:8000 \
    wordlists/directories.txt
```

## 12.2 Verify the Result

Run:

```bash
find results -type f
```

Read the result:

```bash
cat results/*/gobuster-results.txt
```

## Important Security Improvement

The URL format check above does not enforce authorization.

For a real automation tool, do not allow arbitrary destinations.

Use an explicit allowlist of approved lab targets and verify the destination against that list before executing Gobuster.

---

# 13. Exercise 9 — Multiple Target Processing

A common automation requirement is processing multiple approved targets.

## 13.1 Create a Target List

Create:

```text
targets/approved-targets.txt
```

Add only the local training targets that you have configured:

```text
http://127.0.0.1:8000
```

You can add another target only after verifying that it belongs to your controlled lab.

## 13.2 Understand the While Loop

```bash
while IFS= read -r target; do
    echo "Processing: $target"
done < targets/approved-targets.txt
```

This reads the file line by line.

## 13.3 Create a Multi-Target Script

Create:

```text
scripts/multi-target.sh
```

Add:

```bash
#!/usr/bin/env bash

set -u

WORDLIST="wordlists/directories.txt"
TARGET_FILE="targets/approved-targets.txt"

if [ ! -f "$TARGET_FILE" ]; then
    echo "[ERROR] Target file not found."
    exit 1
fi

if [ ! -f "$WORDLIST" ]; then
    echo "[ERROR] Wordlist not found."
    exit 1
fi

while IFS= read -r target || [ -n "$target" ]; do

    [ -z "$target" ] && continue

    echo "[INFO] Processing: $target"

    ./scripts/gobuster-dir.sh "$target" "$WORDLIST"

done < "$TARGET_FILE"
```

## 13.4 Test the Script

Run:

```bash
chmod +x scripts/multi-target.sh
```

Then:

```bash
./scripts/multi-target.sh
```

Only populate the input file with approved local targets.

## Exercise Task

Modify the script to:

- Count the number of processed targets.
- Count successful scans.
- Count failed scans.
- Display a final summary.

---

# 14. Exercise 10 — Logging and Reporting

A professional automation tool should preserve execution history.

## 14.1 Create a Log File

Use:

```bash
LOG_FILE="logs/automation.log"
```

Append a message:

```bash
echo "[$(date)] Scan started" >> "$LOG_FILE"
```

## 14.2 Redirect Standard Output and Errors

Example:

```bash
gobuster dir \
    -u "$TARGET" \
    -w "$WORDLIST" \
    -o "$OUTPUT_FILE" \
    >> "$LOG_FILE" 2>&1
```

Understand the redirections:

| Syntax | Meaning |
|---|---|
| `>` | Redirect standard output, replacing the destination |
| `>>` | Append standard output |
| `2>` | Redirect standard error |
| `2>&1` | Send standard error to the same destination as standard output |

Gobuster's `-o` option saves its scan output separately. Shell redirection captures the command's terminal output and error messages.

## 14.3 Generate a Summary

Example:

```bash
echo "Assessment Summary"
echo "=================="

echo "Target: $TARGET"
echo "Wordlist: $WORDLIST"
echo "Output: $OUTPUT_FILE"
echo "Date: $(date)"
```

## Exercise Task

Create:

```text
Reports/
```

Generate a report containing:

- Assessment start time.
- Assessment end time.
- Target count.
- Successful scan count.
- Failed scan count.
- Output file locations.

---

# 15. Final Project — Gobuster Bash Automation Runner

You will now build a small command-line automation tool.

## 15.1 Project Requirements

Your final script must:

1. Verify Gobuster installation.
2. Verify the wordlist.
3. Accept a target list.
4. Validate every target against an explicit allowlist.
5. Create a unique output directory.
6. Execute directory enumeration.
7. Capture exit codes.
8. Log each scan.
9. Count successful and failed scans.
10. Generate a final summary.

## 15.2 Required Project Structure

```text
Bash-Automation/
|
+-- scripts/
|   +-- hello.sh
|   +-- basic-scan.sh
|   +-- scan-arguments.sh
|   +-- gobuster-dir.sh
|   +-- multi-target.sh
|   +-- gobuster-runner.sh
|
+-- wordlists/
|   +-- directories.txt
|
+-- targets/
|   +-- approved-targets.txt
|
+-- results/
|
+-- logs/
|   +-- automation.log
|
+-- Reports/
|   +-- assessment-summary.txt
|
+-- README.md
```

## 15.3 Final Project Rules

- Use only local or explicitly authorized targets.
- Do not accept arbitrary URLs without authorization validation.
- Do not store passwords or session tokens in source files.
- Do not commit private assessment results.
- Do not run multiple scans simultaneously unless the lab specifically requires it and resource limits are defined.
- Keep the script readable.
- Use functions instead of duplicating code.
- Document the script's usage.

## 15.4 Final Project Challenge

Build the complete script independently.

Do not copy the previous exercises into one file without understanding them.

You should be able to explain:

- How arguments enter the script.
- How validation works.
- How the target allowlist is enforced.
- How Gobuster is executed.
- How exit codes are captured.
- How logs are created.
- How the final summary is generated.

---

# 16. Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| `Permission denied` | Script is not executable | Use `chmod +x` |
| `command not found` | Gobuster is unavailable in PATH | Verify installation |
| `Wordlist not found` | Incorrect path | Check the working directory |
| `No such file or directory` | Missing directory | Create the required directory |
| Empty result file | No matching results or scan failure | Check terminal output and exit code |
| Invalid URL | Incorrect URL format | Validate the target |
| Connection refused | Training service is not running | Start the local application |
| Previous results overwritten | Fixed output filename | Use timestamped directories |

## Diagnostic Commands

```bash
pwd
```

```bash
ls -la
```

```bash
command -v gobuster
```

```bash
gobuster version
```

```bash
bash -x scripts/gobuster-dir.sh \
    http://127.0.0.1:8000 \
    wordlists/directories.txt
```

`bash -x` displays the commands executed by the script. Avoid using it with scripts containing secrets because expanded values may appear in terminal output.

---

# 17. Knowledge Questions

Answer these questions without looking at the previous exercises.

1. What is Bash automation?
2. Why automate Gobuster?
3. What is the purpose of a shebang?
4. What does `chmod +x` do?
5. What does `$1` represent?
6. What does `$#` represent?
7. What does `$@` represent?
8. What is command substitution?
9. What is the purpose of `-f`?
10. What is the purpose of `-r`?
11. How does `command -v` work?
12. What is an exit code?
13. What does exit code `0` generally indicate?
14. Why should the exit code be captured immediately?
15. What is the difference between `>` and `>>`?
16. What does `2>&1` do?
17. Why are functions useful?
18. What is the purpose of a timestamped output directory?
19. How does a `while` loop read a file line by line?
20. Why should targets be validated before execution?
21. Why is a URL format check not sufficient authorization validation?
22. Why should automation logs be preserved?
23. How can a script count successful and failed scans?
24. Why should session tokens not be hardcoded?
25. What makes an automation script reusable?

---

# 18. Evaluation Rubric

| Category | Points |
|---|---:|
| Bash fundamentals | 10 |
| Script execution | 5 |
| Command-line arguments | 10 |
| Input validation | 10 |
| Gobuster integration | 15 |
| Error handling | 10 |
| Functions | 10 |
| Multiple target processing | 10 |
| Logging and reporting | 10 |
| Final project quality | 10 |
| **Total** | **100** |

## Assessment Levels

| Score | Level |
|---|---|
| 90–100 | Excellent |
| 80–89 | Very Good |
| 70–79 | Good |
| 60–69 | Developing |
| Below 60 | Requires Additional Practice |

---

# 19. Completion Checklist

- [ ] Bash version verified.
- [ ] Gobuster installation verified.
- [ ] Project directory created.
- [ ] First Bash script written.
- [ ] Gobuster executed from Bash.
- [ ] Command-line arguments implemented.
- [ ] Input validation implemented.
- [ ] Timestamped output created.
- [ ] Exit codes handled.
- [ ] Reusable functions created.
- [ ] Directory enumeration automated.
- [ ] Approved target list created.
- [ ] Multiple target processing implemented.
- [ ] Logging implemented.
- [ ] Summary report generated.
- [ ] Final automation runner completed.
- [ ] Knowledge questions answered.

---

# Part 07 — Automation

**Lab 32 — Bash Automation**

You have learned how to integrate Gobuster with Bash and build a reusable automation workflow.

The next laboratory will move beyond shell scripting.

You will use Python to create a more flexible Gobuster automation system with structured data handling, subprocess management, and result processing.

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>Automate Repetitive Tasks. Validate Every Input. Understand Every Result.</em>
</p>

