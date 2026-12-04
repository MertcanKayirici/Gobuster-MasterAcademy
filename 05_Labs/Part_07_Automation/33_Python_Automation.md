

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 33 — Python Automation

---

## Lab Information

**Lab Number:** 33  
**Category:** Automation  
**Difficulty:** Intermediate–Advanced  
**Estimated Duration:** 150–210 Minutes  
**Tool:** Gobuster  
**Programming Language:** Python 3  
**Environment:** Linux / Ubuntu / WSL

---

# Table of Contents

1. Lab Objective
2. Why Python Automation?
3. Prepare the Environment
4. Python Fundamentals for Automation
5. Exercise 1 — Your First Automation Script
6. Exercise 2 — Execute Gobuster with Subprocess
7. Exercise 3 — Command-Line Arguments
8. Exercise 4 — Input Validation
9. Exercise 5 — Process and Exit-Code Management
10. Exercise 6 — Capture and Parse Output
11. Exercise 7 — JSON Result Storage
12. Exercise 8 — Multiple Target Processing
13. Exercise 9 — Logging and Error Handling
14. Exercise 10 — Result Analysis
15. Final Project — Gobuster Python Automation Framework
16. Troubleshooting
17. Knowledge Questions
18. Evaluation Rubric
19. Completion Checklist

---

# 1. Lab Objective

In this laboratory, you will learn how to automate Gobuster using Python.

You will build a Python-based automation tool that can:

- Execute Gobuster commands.
- Accept target and wordlist arguments.
- Validate user input.
- Manage subprocesses.
- Capture standard output and standard error.
- Handle process exit codes.
- Save results as JSON.
- Process multiple approved targets.
- Generate structured logs.
- Analyze scan results.
- Produce an assessment summary.

By the end of this laboratory, you should be able to integrate Gobuster into a Python application.

## Learning Outcomes

You should understand:

1. Python subprocess management.
2. Command construction.
3. Argument parsing.
4. Input validation.
5. Exception handling.
6. File operations.
7. JSON serialization.
8. Regular expressions.
9. Logging.
10. Structured result processing.

---

# 2. Why Python Automation?

Bash is useful for straightforward command automation.

Python offers additional capabilities when the workflow becomes more complex.

| Bash | Python |
|---|---|
| Shell-oriented automation | General-purpose programming |
| Simple command execution | Advanced process management |
| Basic text processing | Structured data processing |
| Shell functions | Reusable modules and classes |
| Basic file handling | Extensive file and data libraries |
| Simple reports | JSON and other structured formats |

## 2.1 Python Automation Architecture

Your application will follow this workflow:

```text
User Input
    |
    v
Argument Parser
    |
    v
Input Validation
    |
    v
Target Authorization Check
    |
    v
Gobuster Command Builder
    |
    v
Subprocess Execution
    |
    v
Output Capture
    |
    v
Result Processing
    |
    v
JSON Storage
    |
    v
Final Report
```

## 2.2 Important Principle

Python does not replace Gobuster.

Python manages the execution workflow, while Gobuster performs the enumeration.

Your automation system should never hide important execution details from the user.

---

# 3. Prepare the Environment

## 3.1 Create the Project Directory

Run:

```bash
mkdir -p ~/Gobuster-Lab/Python-Automation
cd ~/Gobuster-Lab/Python-Automation
```

Create the project structure:

```bash
mkdir -p scripts
mkdir -p wordlists
mkdir -p targets
mkdir -p results
mkdir -p logs
mkdir -p reports
```

## 3.2 Verify Python

Run:

```bash
python3 --version
```

## 3.3 Verify Gobuster

Run:

```bash
gobuster version
```

## 3.4 Create a Virtual Environment

Run:

```bash
python3 -m venv .venv
```

Activate it:

```bash
source .venv/bin/activate
```

Verify:

```bash
python --version
```

Deactivate it when necessary:

```bash
deactivate
```

This laboratory primarily uses Python's standard library, so installing external packages is not required.

## 3.5 Prepare a Wordlist

Create:

```text
wordlists/directories.txt
```

Add:

```text
admin
dashboard
login
logout
api
health
robots.txt
reports
inventory
profile
```

## 3.6 Prepare a Local Target

Use the local training application from previous laboratories:

```text
http://127.0.0.1:8000
```

Verify it:

```bash
curl -i http://127.0.0.1:8000/
```

Only use the local training target or another explicitly authorized target.

---

# 4. Python Fundamentals for Automation

Before integrating Gobuster, understand the Python concepts used in this lab.

## 4.1 Variables

```python
target = "http://127.0.0.1:8000"
wordlist = "wordlists/directories.txt"

print(target)
print(wordlist)
```

## 4.2 Lists

```python
targets = [
    "http://127.0.0.1:8000",
    "http://127.0.0.1:8002"
]

for target in targets:
    print(target)
```

The second target is only an example. Add it to your actual target list only if you have created and authorized that local service.

## 4.3 Functions

```python
def show_message(message):
    print(f"[INFO] {message}")


show_message("Automation started")
```

## 4.4 Exception Handling

```python
try:
    number = int("123")
    print(number)

except ValueError:
    print("Invalid number")
```

## 4.5 File Operations

```python
with open("example.txt", "w", encoding="utf-8") as file:
    file.write("Gobuster Python Automation")
```

Read it:

```python
with open("example.txt", "r", encoding="utf-8") as file:
    content = file.read()

print(content)
```

## 4.6 JSON

JSON is commonly used for structured data exchange.

```python
import json

result = {
    "target": "http://127.0.0.1:8000",
    "mode": "dir",
    "status": "completed"
}

with open("result.json", "w", encoding="utf-8") as file:
    json.dump(result, file, indent=4)
```

---

# 5. Exercise 1 — Your First Automation Script

Create:

```text
scripts/hello.py
```

Add:

```python
import platform
import shutil
import subprocess
from datetime import datetime


print("=" * 40)
print("     Gobuster Master Academy")
print("=" * 40)

print(f"Date: {datetime.now()}")
print(f"Operating System: {platform.system()}")
print(f"Python Version: {platform.python_version()}")

gobuster_path = shutil.which("gobuster")

if gobuster_path:
    print(f"Gobuster Path: {gobuster_path}")

    result = subprocess.run(
        ["gobuster", "version"],
        capture_output=True,
        text=True
    )

    print(result.stdout)
    print(result.stderr)

else:
    print("[ERROR] Gobuster is not available.")
```

Execute:

```bash
python scripts/hello.py
```

## Expected Observation

The script should display:

- Operating system.
- Python version.
- Gobuster executable path.
- Gobuster version information.

## Exercise Task

Modify the script to also display:

- Current working directory.
- Python executable path.
- Current username.
- Whether the local training application is reachable.

Hint:

```python
import os
import getpass
```

For local application availability, investigate Python's `urllib.request` module.

---

# 6. Exercise 2 — Execute Gobuster with Subprocess

The `subprocess` module allows Python to execute external programs.

It is the central component of this laboratory.

## 6.1 Understand subprocess.run()

Example:

```python
import subprocess

result = subprocess.run(
    ["gobuster", "version"],
    capture_output=True,
    text=True
)

print(result.stdout)
print(result.stderr)
print(result.returncode)
```

Important properties:

| Property | Meaning |
|---|---|
| `stdout` | Standard output |
| `stderr` | Standard error |
| `returncode` | Process exit code |
| `capture_output=True` | Capture output streams |
| `text=True` | Return output as strings |

## 6.2 Create a Gobuster Execution Script

Create:

```text
scripts/basic_scan.py
```

Add:

```python
import subprocess


target = "http://127.0.0.1:8000"
wordlist = "wordlists/directories.txt"

command = [
    "gobuster",
    "dir",
    "-u", target,
    "-w", wordlist
]

print("[INFO] Starting Gobuster")
print(f"[INFO] Target: {target}")

result = subprocess.run(
    command,
    capture_output=True,
    text=True
)

print(result.stdout)

if result.stderr:
    print("[STDERR]")
    print(result.stderr)

print(f"Exit code: {result.returncode}")
```

Execute:

```bash
python scripts/basic_scan.py
```

## 6.3 Why Use a List of Arguments?

Prefer:

```python
command = [
    "gobuster",
    "dir",
    "-u", target,
    "-w", wordlist
]
```

Avoid constructing an entire shell command string and passing it through `shell=True`.

Using an argument list avoids unnecessary shell interpretation and reduces command-injection risk.

## Exercise Task

Modify the script to save Gobuster output to:

```text
results/basic-results.txt
```

Use Gobuster's `-o` option.

---

# 7. Exercise 3 — Command-Line Arguments

Hardcoded values limit reusability.

Python's `argparse` module provides a standard way to accept command-line arguments.

## 7.1 Understand argparse

Example:

```python
import argparse

parser = argparse.ArgumentParser(
    description="Gobuster Python Automation"
)

parser.add_argument(
    "--target",
    required=True,
    help="Authorized target URL"
)

parser.add_argument(
    "--wordlist",
    required=True,
    help="Wordlist file"
)

args = parser.parse_args()

print(args.target)
print(args.wordlist)
```

## 7.2 Create a Parameterized Script

Create:

```text
scripts/scan_arguments.py
```

Add:

```python
import argparse


parser = argparse.ArgumentParser(
    description="Gobuster Directory Enumeration"
)

parser.add_argument(
    "--target",
    required=True,
    help="Target URL"
)

parser.add_argument(
    "--wordlist",
    required=True,
    help="Wordlist path"
)

args = parser.parse_args()

print(f"Target: {args.target}")
print(f"Wordlist: {args.wordlist}")
```

Execute:

```bash
python scripts/scan_arguments.py \
    --target http://127.0.0.1:8000 \
    --wordlist wordlists/directories.txt
```

## 7.3 Test Missing Arguments

Run:

```bash
python scripts/scan_arguments.py
```

`argparse` should display usage information and report missing required arguments.

## Exercise Task

Add:

- `--output`
- `--mode`
- `--threads`

For this lab, restrict `--mode` to `dir`.

Inspect the installed Gobuster version's help before using any additional flags.

---

# 8. Exercise 4 — Input Validation

Never assume user input is correct.

## 8.1 Validate Gobuster Installation

```python
import shutil


gobuster_path = shutil.which("gobuster")

if gobuster_path is None:
    raise RuntimeError("Gobuster is not installed or unavailable in PATH.")
```

## 8.2 Validate the Wordlist

```python
from pathlib import Path


wordlist_path = Path("wordlists/directories.txt")

if not wordlist_path.is_file():
    raise FileNotFoundError("Wordlist does not exist.")

if not wordlist_path.stat().st_size:
    raise ValueError("Wordlist is empty.")
```

For stronger validation, also check that the file can be opened for reading.

## 8.3 Validate the Target Format

```python
from urllib.parse import urlparse


def validate_target(target):
    parsed = urlparse(target)

    if parsed.scheme not in ("http", "https"):
        raise ValueError("Only HTTP and HTTPS targets are accepted.")

    if not parsed.hostname:
        raise ValueError("Target hostname is missing.")

    return True
```

This checks URL structure, not authorization.

## 8.4 Enforce an Explicit Allowlist

For this exercise, permit only the local training target:

```python
APPROVED_TARGETS = {
    "http://127.0.0.1:8000"
}


def check_authorization(target):
    if target not in APPROVED_TARGETS:
        raise PermissionError("Target is not in the approved target list.")
```

A real assessment tool should use a scope file maintained by the assessment owner and validate the normalized destination, including hostname, port, and allowed path where applicable.

## Exercise Task

Test:

| Input | Expected Result |
|---|---|
| `http://127.0.0.1:8000` | Accepted |
| `https://example.com` | Rejected by the lab allowlist |
| `ftp://127.0.0.1` | Rejected |
| Empty target | Rejected |
| Missing wordlist | Rejected |
| Empty wordlist | Rejected |

---

# 9. Exercise 5 — Process and Exit-Code Management

A scan can fail even if the Python script itself starts successfully.

You must inspect the subprocess result.

## 9.1 Check the Exit Code

```python
import subprocess


result = subprocess.run(
    ["gobuster", "version"],
    capture_output=True,
    text=True
)

if result.returncode == 0:
    print("[SUCCESS] Command completed.")

else:
    print("[ERROR] Command failed.")
    print(result.stderr)
```

## 9.2 Use check=True

Another approach:

```python
subprocess.run(
    ["gobuster", "version"],
    check=True,
    capture_output=True,
    text=True
)
```

When the process returns a nonzero exit code, `subprocess.run()` raises `CalledProcessError`.

## 9.3 Handle Timeouts

Long-running processes may need a timeout.

```python
try:
    result = subprocess.run(
        ["gobuster", "version"],
        capture_output=True,
        text=True,
        timeout=10
    )

except subprocess.TimeoutExpired:
    print("[ERROR] Process timed out.")
```

A timeout is not a substitute for appropriate scan limits.

## Exercise Task

Modify your scan script to:

1. Capture the exit code.
2. Display a success message on success.
3. Display standard error on failure.
4. Handle timeout exceptions.
5. Preserve the output generated before a failure where available.

---

# 10. Exercise 6 — Capture and Parse Output

Gobuster's human-readable output can be processed with Python.

However, do not assume every output line has the same structure.

First inspect real output from your installed version.

## 10.1 Capture the Output

```python
result = subprocess.run(
    command,
    capture_output=True,
    text=True
)

output = result.stdout

print(output)
```

## 10.2 Split Output into Lines

```python
lines = output.splitlines()

for line in lines:
    print(line)
```

## 10.3 Identify Candidate Result Lines

Example:

```python
for line in lines:
    if "(Status:" in line:
        print(f"[CANDIDATE] {line}")
```

This is a simple demonstration, not a complete Gobuster output parser.

The output format can vary by version and mode.

## 10.4 Use Regular Expressions

Example:

```python
import re

sample = "/dashboard (Status: 200) [Size: 512]"

pattern = r"^(\S+)\s+\(Status:\s*(\d+)\)\s+\[Size:\s*(\d+)\]$"

match = re.search(pattern, sample)

if match:
    path = match.group(1)
    status = int(match.group(2))
    size = int(match.group(3))

    print(path)
    print(status)
    print(size)
```

## 10.5 Understand the Limitation

The regular expression above only demonstrates one specific output shape.

Before using a parser in production:

- Inspect the actual Gobuster output.
- Test different status codes.
- Test redirects.
- Test missing size fields.
- Test errors and interrupted scans.
- Handle output changes between versions.

Do not silently discard lines that your parser does not recognize.

## Exercise Task

Build a parser that:

1. Reads a saved result file.
2. Identifies candidate result lines.
3. Extracts path, status code, and response size where available.
4. Stores unrecognized lines separately.
5. Reports how many lines were successfully parsed.

---

# 11. Exercise 7 — JSON Result Storage

JSON makes scan results easier to consume in other applications.

## 11.1 Create a Result Object

```python
result_data = {
    "target": "http://127.0.0.1:8000",
    "mode": "dir",
    "status": "completed",
    "findings": []
}
```

## 11.2 Write JSON

```python
import json

with open("results/scan.json", "w", encoding="utf-8") as file:
    json.dump(
        result_data,
        file,
        indent=4
    )
```

## 11.3 Read JSON

```python
with open("results/scan.json", "r", encoding="utf-8") as file:
    data = json.load(file)

print(data["target"])
print(data["status"])
```

## 11.4 Recommended Result Structure

Use the following structure:

```json
{
    "assessment": "Gobuster Python Automation",
    "tool": "Gobuster",
    "target": "http://127.0.0.1:8000",
    "mode": "dir",
    "started_at": "2026-12-04T12:00:00",
    "completed_at": "2026-12-04T12:01:00",
    "exit_code": 0,
    "status": "completed",
    "findings": [],
    "unparsed_lines": [],
    "errors": []
}
```

The timestamps above are examples. Generate actual timestamps during execution.

## Exercise Task

Create one JSON file per scan.

Each file should contain:

- Target.
- Mode.
- Wordlist.
- Start time.
- End time.
- Exit code.
- Execution status.
- Parsed findings.
- Unparsed lines.
- Error information.

Never store passwords, session cookies, or authorization tokens in the JSON report.

---

# 12. Exercise 8 — Multiple Target Processing

Python makes it straightforward to process multiple approved targets.

## 12.1 Create a Target File

Create:

```text
targets/approved-targets.txt
```

Add:

```text
http://127.0.0.1:8000
```

Only add additional targets after creating and verifying their local training services.

## 12.2 Read the Target File

```python
from pathlib import Path


target_file = Path("targets/approved-targets.txt")

targets = [
    line.strip()
    for line in target_file.read_text(encoding="utf-8").splitlines()
    if line.strip()
]

print(targets)
```

## 12.3 Process the Targets

```python
for target in targets:
    print(f"[INFO] Processing: {target}")
```

## 12.4 Add Authorization Validation

Before executing a scan:

```python
APPROVED_TARGETS = {
    "http://127.0.0.1:8000"
}

for target in targets:

    if target not in APPROVED_TARGETS:
        print(f"[REJECTED] {target}")
        continue

    print(f"[APPROVED] {target}")
```

## 12.5 Count Results

Use:

```python
successful_scans = 0
failed_scans = 0
```

Update these counters based on the actual subprocess exit code.

## Exercise Task

Build a multi-target processor that:

- Reads targets from a file.
- Validates each target.
- Rejects targets outside the allowlist.
- Executes scans sequentially.
- Counts successful scans.
- Counts failed scans.
- Produces a final summary.

---

# 13. Exercise 9 — Logging and Error Handling

Printing information to the terminal is useful, but persistent logs are important for assessment reproducibility.

## 13.1 Configure Logging

Create:

```text
scripts/logging_example.py
```

Add:

```python
import logging
from pathlib import Path


Path("logs").mkdir(exist_ok=True)

logging.basicConfig(
    filename="logs/automation.log",
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

logging.info("Automation started.")
logging.warning("This is a warning.")
logging.error("This is an error.")
```

Execute:

```bash
python scripts/logging_example.py
```

Inspect:

```bash
cat logs/automation.log
```

## 13.2 Log Subprocess Failures

Example:

```python
import logging
import subprocess


try:
    result = subprocess.run(
        ["gobuster", "version"],
        capture_output=True,
        text=True,
        check=True
    )

    logging.info("Gobuster version command succeeded.")

except subprocess.CalledProcessError as error:
    logging.error(
        "Gobuster failed with exit code %s",
        error.returncode
    )

except FileNotFoundError:
    logging.exception("Gobuster executable was not found.")
```

## 13.3 Separate Operational Logs from Findings

Use:

- `logs/automation.log` for execution history.
- `results/` for raw Gobuster output.
- `reports/` for analyzed findings.

This separation makes the project easier to maintain.

## Exercise Task

Add logging for:

1. Script initialization.
2. Target validation.
3. Wordlist validation.
4. Scan start.
5. Scan completion.
6. Scan failure.
7. Report generation.

---

# 14. Exercise 10 — Result Analysis

The final stage is converting raw output into useful information.

## 14.1 Load a Result File

```python
from pathlib import Path

result_file = Path("results/basic-results.txt")

if not result_file.exists():
    raise FileNotFoundError("Result file not found.")

content = result_file.read_text(encoding="utf-8")
```

## 14.2 Count Candidate Lines

```python
candidate_lines = [
    line
    for line in content.splitlines()
    if "(Status:" in line
]

print(f"Candidate count: {len(candidate_lines)}")
```

This count is only as reliable as the matching rule.

## 14.3 Count Status Codes

For the output format used in this lab:

```python
import re
from collections import Counter


status_codes = []

for line in candidate_lines:

    match = re.search(r"Status:\s*(\d+)", line)

    if match:
        status_codes.append(int(match.group(1)))

summary = Counter(status_codes)

for status, count in sorted(summary.items()):
    print(f"HTTP {status}: {count}")
```

## 14.4 Create a Text Summary

Example:

```python
summary_text = f"""
Gobuster Assessment Summary
===========================

Candidate Lines: {len(candidate_lines)}
Parsed Status Codes: {len(status_codes)}
Status Distribution: {dict(summary)}
"""

Path("reports").mkdir(exist_ok=True)

Path("reports/summary.txt").write_text(
    summary_text,
    encoding="utf-8"
)
```

## Important Note

A discovered path is not automatically a vulnerability.

Your report must distinguish:

- Tool output.
- Parsed candidates.
- Manually verified resources.
- Confirmed security findings.

## Exercise Task

Create a result analyzer that:

1. Reads a Gobuster output file.
2. Extracts status codes.
3. Counts candidate lines.
4. Identifies unparsed lines.
5. Generates a summary.
6. Saves the analysis in JSON.

---

# 15. Final Project — Gobuster Python Automation Framework

Now combine the previous exercises into one reusable application.

## 15.1 Project Requirements

Your application must:

1. Accept command-line arguments.
2. Check Gobuster availability.
3. Validate the wordlist.
4. Validate the target URL.
5. Enforce an explicit target allowlist.
6. Execute Gobuster using `subprocess`.
7. Capture standard output and errors.
8. Record the exit code.
9. Parse recognizable output lines.
10. Preserve unparsed lines.
11. Save raw output.
12. Save structured JSON.
13. Generate logs.
14. Generate a final report.

## 15.2 Required Project Structure

```text
Python-Automation/
|
+-- scripts/
|   +-- hello.py
|   +-- basic_scan.py
|   +-- scan_arguments.py
|   +-- logging_example.py
|   +-- gobuster_runner.py
|   +-- result_parser.py
|
+-- wordlists/
|   +-- directories.txt
|
+-- targets/
|   +-- approved-targets.txt
|
+-- results/
|   +-- raw/
|   +-- json/
|
+-- logs/
|   +-- automation.log
|
+-- reports/
|   +-- summary.json
|   +-- summary.txt
|
+-- README.md
```

## 15.3 Suggested Architecture

Organize your code into logical components.

```text
GobusterRunner
    |
    +-- ArgumentParser
    |
    +-- TargetValidator
    |
    +-- WordlistValidator
    |
    +-- CommandBuilder
    |
    +-- ProcessManager
    |
    +-- OutputParser
    |
    +-- ResultExporter
    |
    +-- ReportGenerator
```

## 15.4 Final Project Challenge

Implement the framework independently.

Do not simply copy the individual exercises into one large script.

Try to separate responsibilities into functions or Python modules.

Your final program should be understandable by another developer who has never seen your code before.

## 15.5 Example Execution

Your application should support a command similar to:

```bash
python scripts/gobuster_runner.py \
    --target http://127.0.0.1:8000 \
    --wordlist wordlists/directories.txt \
    --output results
```

The actual implementation must enforce the approved target list before executing the command.

---

# 16. Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| `FileNotFoundError` | Gobuster is missing from PATH | Check `shutil.which()` |
| `CalledProcessError` | Command returned nonzero | Inspect exit code and stderr |
| `PermissionError` | Insufficient file permissions | Check file access |
| `FileNotFoundError` for wordlist | Incorrect path | Verify the working directory |
| Empty stdout | Output may be on stderr or saved using `-o` | Inspect both streams and output file |
| JSON decoding error | Invalid JSON file | Validate the JSON structure |
| No parsed findings | Parser does not match output format | Inspect raw output |
| Timeout | Process exceeded configured limit | Review timeout and scan settings |
| Target rejected | Target is outside the allowlist | Review authorized scope |

## Useful Diagnostic Commands

```bash
python --version
```

```bash
which python
```

```bash
which gobuster
```

```bash
gobuster version
```

```bash
gobuster dir --help
```

```bash
python -m json.tool results/scan.json
```

---

# 17. Knowledge Questions

Answer these questions independently.

1. Why use Python to automate Gobuster?
2. What is the purpose of the `subprocess` module?
3. What does `subprocess.run()` do?
4. What is the difference between `stdout` and `stderr`?
5. What does `returncode` represent?
6. Why is an argument list preferable to `shell=True`?
7. What is the purpose of `argparse`?
8. What does `Path.is_file()` check?
9. What is URL parsing?
10. Why is URL validation not authorization validation?
11. What is an allowlist?
12. What is the purpose of `CalledProcessError`?
13. What does `TimeoutExpired` represent?
14. What is JSON serialization?
15. Why is structured output useful?
16. What is the purpose of regular expressions?
17. Why should unparsed output be preserved?
18. How can Python process multiple targets?
19. What is the purpose of Python logging?
20. Why separate raw results from reports?
21. Why should sensitive tokens be excluded from result files?
22. What is the difference between a candidate and a confirmed finding?
23. Why should the original Gobuster output be preserved?
24. What is the advantage of modular application architecture?
25. How could another application consume your JSON results?

---

# 18. Evaluation Rubric

| Category | Points |
|---|---:|
| Python fundamentals | 10 |
| Subprocess integration | 15 |
| Command-line arguments | 10 |
| Input and authorization validation | 15 |
| Exit-code and exception handling | 10 |
| Output parsing | 10 |
| JSON storage | 10 |
| Multiple target processing | 5 |
| Logging | 5 |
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

- [ ] Python environment prepared.
- [ ] Virtual environment created.
- [ ] First automation script written.
- [ ] Gobuster executed with subprocess.
- [ ] Command-line arguments implemented.
- [ ] Target validation implemented.
- [ ] Explicit allowlist implemented.
- [ ] Wordlist validation implemented.
- [ ] Exit codes handled.
- [ ] Timeouts handled.
- [ ] Output captured.
- [ ] Basic parser implemented.
- [ ] JSON result storage implemented.
- [ ] Multiple target processing implemented.
- [ ] Logging implemented.
- [ ] Result analysis implemented.
- [ ] Final report generated.
- [ ] Final framework completed.
- [ ] Knowledge questions answered.

---

# Part 07 — Automation

**Lab 33 — Python Automation**

You have learned how to integrate Gobuster with Python and build a structured automation workflow.

You now have experience with both Bash-based and Python-based automation.

The next laboratory will focus on processing multiple approved targets systematically.

You will build a batch scanning workflow with controlled execution, target inventories, scan scheduling within a single run, and consolidated results.

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>Python Automation — From Commands to Reusable Applications</em>
</p>

