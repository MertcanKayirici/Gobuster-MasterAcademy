

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 34 — Batch Scanning

---

## Lab Information

**Lab Number:** 34  
**Category:** Automation  
**Difficulty:** Advanced  
**Estimated Duration:** 150–210 Minutes  
**Tool:** Gobuster  
**Languages:** Bash / Python  
**Environment:** Linux / Ubuntu / WSL

---

# Table of Contents

1. Lab Objective
2. What Is Batch Scanning?
3. Batch Scanning Architecture
4. Prepare the Environment
5. Exercise 1 — Create a Target Inventory
6. Exercise 2 — Validate Target Scope
7. Exercise 3 — Sequential Batch Scanning
8. Exercise 4 — Per-Target Output Management
9. Exercise 5 — Failure Isolation
10. Exercise 6 — Scan Configuration
11. Exercise 7 — Controlled Concurrency
12. Exercise 8 — Batch Result Collection
13. Exercise 9 — Batch Reporting
14. Exercise 10 — Resume and Retry Logic
15. Final Project — Gobuster Batch Scanner
16. Troubleshooting
17. Knowledge Questions
18. Evaluation Rubric
19. Completion Checklist

---

# 1. Lab Objective

In this laboratory, you will build a batch scanning workflow for Gobuster.

Instead of launching individual commands manually, you will process a predefined inventory of authorized training targets.

You will learn how to:

- Create and maintain a target inventory.
- Validate target scope.
- Process multiple targets.
- Execute scans sequentially.
- Manage individual target outputs.
- Isolate failures.
- Configure scan parameters.
- Understand controlled concurrency.
- Collect results.
- Generate consolidated reports.
- Resume incomplete assessments.
- Retry failed scans safely.

## Learning Outcomes

After completing this lab, you should be able to:

1. Design a batch scanning workflow.
2. Maintain a target inventory.
3. Enforce an explicit authorization scope.
4. Execute Gobuster against multiple approved targets.
5. Track scan states.
6. Handle individual failures without losing the entire batch.
7. Manage output files.
8. Understand concurrency and resource limits.
9. Generate consolidated reports.
10. Resume incomplete jobs.

---

# 2. What Is Batch Scanning?

Batch scanning means processing a collection of targets through a predefined workflow.

For example, an authorized training environment may contain:

```text
http://127.0.0.1:8000
http://127.0.0.1:8001
http://127.0.0.1:8002
```

Instead of manually executing Gobuster three times, an automation script reads the inventory and processes each target.

## 2.1 Manual Workflow

```text
Target 1
   |
   v
Manual Command
   |
   v
Save Result

Target 2
   |
   v
Manual Command
   |
   v
Save Result

Target 3
   |
   v
Manual Command
   |
   v
Save Result
```

## 2.2 Batch Workflow

```text
Target Inventory
       |
       v
Scope Validation
       |
       v
Batch Controller
       |
       +----------+----------+
       |          |          |
       v          v          v
    Target 1   Target 2   Target 3
       |          |          |
       v          v          v
    Gobuster   Gobuster   Gobuster
       |          |          |
       v          v          v
    Results    Results    Results
       |          |          |
       +----------+----------+
                  |
                  v
          Consolidated Report
```

## 2.3 Why Batch Scanning?

| Challenge | Batch Scanning Solution |
|---|---|
| Repetitive commands | Automated execution |
| Inconsistent settings | Central configuration |
| Mixed output files | Per-target directories |
| One target fails | Failure isolation |
| Difficult tracking | Central job status |
| Manual reporting | Consolidated report |

Batch scanning is not simply executing many commands quickly.

A professional workflow must control the targets, execution rate, resource usage, and result handling.

---

# 3. Batch Scanning Architecture

A well-structured batch scanner separates responsibilities.

```text
Gobuster Batch Scanner
|
+-- Target Inventory
|
+-- Scope Validator
|
+-- Configuration Manager
|
+-- Batch Controller
|   |
|   +-- Target Scheduler
|   +-- Process Manager
|   +-- Failure Handler
|
+-- Result Manager
|   |
|   +-- Raw Output
|   +-- Metadata
|   +-- Status Tracking
|
+-- Report Generator
```

## 3.1 Target States

Every target should have a recognizable execution state.

| State | Meaning |
|---|---|
| Pending | Not started |
| Running | Currently executing |
| Completed | Process finished successfully |
| Failed | Process returned an error |
| Skipped | Target was rejected or excluded |
| Interrupted | Execution was interrupted |

Do not treat `Completed` as proof that every discovered resource is valid.

It only indicates that the process completed according to the application's execution rules.

---

# 4. Prepare the Environment

## 4.1 Create the Project Directory

```bash
mkdir -p ~/Gobuster-Lab/Batch-Scanning
cd ~/Gobuster-Lab/Batch-Scanning
```

Create the directory structure:

```bash
mkdir -p scripts
mkdir -p targets
mkdir -p wordlists
mkdir -p results/raw
mkdir -p results/metadata
mkdir -p reports
mkdir -p logs
```

## 4.2 Verify Gobuster

```bash
gobuster version
```

## 4.3 Verify Python

```bash
python3 --version
```

## 4.4 Prepare the Wordlist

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

## 4.5 Start the Local Training Application

Use the application from previous laboratories.

Verify:

```bash
curl -i http://127.0.0.1:8000/
```

You may create additional local training applications on other loopback ports if needed.

Do not assume a service exists simply because its address appears in an example.

---

# 5. Exercise 1 — Create a Target Inventory

A target inventory is the source of truth for a batch assessment.

## 5.1 Create the Inventory

Create:

```text
targets/approved-targets.txt
```

Add:

```text
http://127.0.0.1:8000
```

Only add additional targets after configuring and verifying those local services.

## 5.2 Read the Inventory

Run:

```bash
cat targets/approved-targets.txt
```

Count the entries:

```bash
wc -l targets/approved-targets.txt
```

## 5.3 Understand Inventory Management

A target inventory should contain:

- Approved targets.
- Assessment identifiers.
- Target ownership information where appropriate.
- Scope restrictions.
- Optional descriptions.

Avoid placing passwords, session cookies, or other secrets in a plain-text target inventory.

## 5.4 Exercise Task

Create a second inventory containing only targets that you have explicitly configured.

Compare the two inventories.

Answer:

1. Which inventory is used for the current assessment?
2. How are unauthorized targets excluded?
3. How would you document a target that is temporarily unavailable?

---

# 6. Exercise 2 — Validate Target Scope

Reading a URL from a file does not make it authorized.

The batch controller must check every target before execution.

## 6.1 Create an Explicit Allowlist

For this laboratory:

```python
APPROVED_TARGETS = {
    "http://127.0.0.1:8000"
}
```

This is intentionally restrictive.

Add other entries only when you have created and verified the corresponding local services.

## 6.2 Implement Target Validation

Create:

```text
scripts/validate_targets.py
```

Add:

```python
from pathlib import Path
from urllib.parse import urlparse


APPROVED_TARGETS = {
    "http://127.0.0.1:8000"
}


def load_targets(path):
    target_file = Path(path)

    if not target_file.is_file():
        raise FileNotFoundError("Target inventory not found.")

    return [
        line.strip()
        for line in target_file.read_text(
            encoding="utf-8"
        ).splitlines()
        if line.strip()
    ]


def validate_target(target):
    parsed = urlparse(target)

    if parsed.scheme not in ("http", "https"):
        return False

    if not parsed.hostname:
        return False

    return target in APPROVED_TARGETS


targets = load_targets("targets/approved-targets.txt")

for target in targets:
    if validate_target(target):
        print(f"[APPROVED] {target}")
    else:
        print(f"[REJECTED] {target}")
```

Execute:

```bash
python scripts/validate_targets.py
```

## 6.3 Understand the Validation Layers

There are two separate checks:

**URL validation**

Checks whether the target has an acceptable URL structure.

**Scope validation**

Checks whether the target belongs to the assessment's approved inventory.

A syntactically valid URL can still be unauthorized.

## Exercise Task

Modify the script to produce three lists:

- Approved targets.
- Rejected targets.
- Duplicate targets.

Do not silently remove rejected entries. Preserve them in the assessment record.

---

# 7. Exercise 3 — Sequential Batch Scanning

Start with sequential execution.

This is easier to debug and makes resource usage predictable.

## 7.1 Understand Sequential Processing

```text
Target 1
   |
   v
Scan
   |
   v
Finish
   |
   v
Target 2
   |
   v
Scan
   |
   v
Finish
```

The next scan begins after the previous scan finishes.

## 7.2 Create the Batch Script

Create:

```text
scripts/sequential_batch.py
```

Add:

```python
import shutil
import subprocess
from pathlib import Path


APPROVED_TARGETS = {
    "http://127.0.0.1:8000"
}

WORDLIST = Path("wordlists/directories.txt")
TARGET_FILE = Path("targets/approved-targets.txt")


def load_targets():
    return [
        line.strip()
        for line in TARGET_FILE.read_text(
            encoding="utf-8"
        ).splitlines()
        if line.strip()
    ]


def run_scan(target, index):

    output_file = Path(
        f"results/raw/target_{index}.txt"
    )

    output_file.parent.mkdir(
        parents=True,
        exist_ok=True
    )

    command = [
        "gobuster",
        "dir",
        "-u", target,
        "-w", str(WORDLIST),
        "-o", str(output_file)
    ]

    print(f"[INFO] Scanning {target}")

    result = subprocess.run(
        command,
        capture_output=True,
        text=True
    )

    return result


def main():

    if shutil.which("gobuster") is None:
        raise RuntimeError("Gobuster is unavailable.")

    if not WORDLIST.is_file():
        raise FileNotFoundError("Wordlist not found.")

    targets = load_targets()

    for index, target in enumerate(targets, start=1):

        if target not in APPROVED_TARGETS:
            print(f"[SKIPPED] {target}")
            continue

        result = run_scan(target, index)

        if result.returncode == 0:
            print(f"[SUCCESS] {target}")
        else:
            print(f"[FAILED] {target}")
            print(result.stderr)


if __name__ == "__main__":
    main()
```

Execute:

```bash
python scripts/sequential_batch.py
```

## 7.3 Review the Results

```bash
find results -type f
```

Read an output file:

```bash
cat results/raw/target_1.txt
```

## Exercise Task

Modify the script to record:

- Target.
- Start time.
- End time.
- Exit code.
- Execution status.
- Output filename.

---

# 8. Exercise 4 — Per-Target Output Management

A batch assessment must keep results separate.

Using one output file for every target can cause overwriting and confusion.

## 8.1 Use Target Identifiers

Example:

```text
results/
|
+-- raw/
|   +-- target_001.txt
|   +-- target_002.txt
|   +-- target_003.txt
|
+-- metadata/
    +-- target_001.json
    +-- target_002.json
    +-- target_003.json
```

## 8.2 Create Unique Filenames

Use Python:

```python
from datetime import datetime


timestamp = datetime.now().strftime(
    "%Y%m%d_%H%M%S"
)

filename = f"target_001_{timestamp}.txt"

print(filename)
```

## 8.3 Save Metadata

Example:

```python
import json


metadata = {
    "target_id": "target_001",
    "target": "http://127.0.0.1:8000",
    "mode": "dir",
    "status": "pending",
    "output_file": "results/raw/target_001.txt"
}

with open(
    "results/metadata/target_001.json",
    "w",
    encoding="utf-8"
) as file:
    json.dump(metadata, file, indent=4)
```

## Exercise Task

Generate a separate metadata file for every target.

Include:

- Target ID.
- Target URL.
- Scan mode.
- Wordlist.
- Start time.
- End time.
- Exit code.
- Status.
- Output file.

---

# 9. Exercise 5 — Failure Isolation

One target failing should not necessarily stop the entire batch.

For example:

```text
Target 1: Completed
Target 2: Failed
Target 3: Completed
```

The batch controller should preserve the failure information and continue with the remaining approved targets when appropriate.

## 9.1 Understand Failure Isolation

There are different failure types:

| Failure | Example |
|---|---|
| Input failure | Missing target inventory |
| Scope failure | Target not authorized |
| Dependency failure | Gobuster not installed |
| Target failure | Local service unavailable |
| Execution failure | Gobuster returns an error |
| Output failure | Result file cannot be written |

Not all failures should be handled the same way.

For example:

- Missing Gobuster should stop the batch.
- A rejected target should be skipped and recorded.
- An individual target connection failure may allow the next target to continue.

## 9.2 Implement Per-Target Error Handling

Example:

```python
for target in targets:

    try:
        result = run_scan(target, index)

        if result.returncode != 0:
            print(f"[FAILED] {target}")
            continue

        print(f"[SUCCESS] {target}")

    except OSError as error:
        print(f"[ERROR] {target}: {error}")
        continue
```

## 9.3 Exercise Task

Introduce an intentionally unavailable loopback training port into a separate test inventory.

Make sure:

1. The unavailable target is recorded as failed.
2. The valid target is still processed.
3. The batch summary contains both outcomes.
4. No unauthorized external target is introduced.

---

# 10. Exercise 6 — Scan Configuration

A batch system should use consistent configuration.

## 10.1 Create a Configuration File

Create:

```text
targets/scan-config.json
```

Add:

```json
{
    "mode": "dir",
    "wordlist": "wordlists/directories.txt",
    "threads": 10,
    "timeout": 10,
    "output_directory": "results",
    "continue_on_error": true
}
```

These are example settings for the controlled lab.

Verify that each option is supported by the installed Gobuster version before using it.

## 10.2 Load the Configuration

```python
import json
from pathlib import Path


config_path = Path("targets/scan-config.json")

config = json.loads(
    config_path.read_text(encoding="utf-8")
)

print(config["mode"])
print(config["wordlist"])
print(config["threads"])
```

## 10.3 Build the Command from Configuration

```python
command = [
    "gobuster",
    config["mode"],
    "-u", target,
    "-w", config["wordlist"],
    "-t", str(config["threads"])
]
```

Inspect:

```bash
gobuster dir --help
```

If the installed version does not support a configured option, reject the configuration or remove the unsupported setting.

## Exercise Task

Add validation for:

- Mode.
- Wordlist path.
- Thread count.
- Timeout.
- Output directory.
- Continue-on-error setting.

For this lab, only allow `dir` mode in the batch runner.

---

# 11. Exercise 7 — Controlled Concurrency

Sequential processing is predictable, but it may become slow when the authorized inventory grows.

Concurrency allows multiple jobs to execute at the same time.

However, it also increases resource usage and request volume.

## 11.1 Understand Concurrency

Sequential:

```text
Target 1 → Target 2 → Target 3
```

Concurrent:

```text
Target 1 ────────┐
Target 2 ────────┼── Running at the same time
Target 3 ────────┘
```

## 11.2 Why Limit Concurrency?

Excessive concurrency can cause:

- High CPU usage.
- Memory pressure.
- Increased network traffic.
- Unstable training applications.
- Incomplete results.
- Unintended service disruption.

Use conservative limits and only process targets explicitly included in the approved scope.

## 11.3 Use ThreadPoolExecutor

Python provides `concurrent.futures`.

Example:

```python
from concurrent.futures import ThreadPoolExecutor


def process_target(target):
    print(f"Processing: {target}")


targets = [
    "http://127.0.0.1:8000"
]

with ThreadPoolExecutor(max_workers=1) as executor:
    results = list(
        executor.map(process_target, targets)
    )
```

This example uses one worker intentionally.

## 11.4 Understand the Worker Limit

`max_workers` controls how many Python tasks may execute concurrently.

It does not directly control Gobuster's internal thread count.

If you run several Gobuster processes, each process can also create its own internal workers.

Therefore, total activity can increase quickly.

For example:

```text
2 concurrent Gobuster processes
×
10 Gobuster threads each
=
20 internal workers
```

This is a simplified illustration, not a guaranteed one-to-one mapping to network requests.

## 11.5 Exercise Task

Create a concurrency experiment using only your local training service.

Compare:

- Sequential execution.
- One worker.
- Two workers.

Record:

- Execution time.
- CPU usage.
- Memory usage.
- Target behavior.
- Completion status.

Do not increase concurrency if the local service becomes unstable.

---

# 12. Exercise 8 — Batch Result Collection

After all scans finish, collect the result metadata.

## 12.1 Define a Result Structure

Each target should produce a record similar to:

```json
{
    "target_id": "target_001",
    "target": "http://127.0.0.1:8000",
    "status": "completed",
    "exit_code": 0,
    "output_file": "results/raw/target_001.txt"
}
```

## 12.2 Create a Batch Results File

Create:

```text
results/batch-results.json
```

Example:

```json
{
    "assessment": "Gobuster Batch Assessment",
    "total_targets": 1,
    "completed": 1,
    "failed": 0,
    "skipped": 0,
    "targets": [
        {
            "target_id": "target_001",
            "target": "http://127.0.0.1:8000",
            "status": "completed",
            "exit_code": 0
        }
    ]
}
```

The values above are illustrative. Generate real counts from execution records.

## 12.3 Aggregate the Results

Your collector should:

1. Read individual metadata files.
2. Validate their JSON structure.
3. Group records by status.
4. Count each status.
5. Preserve target identifiers.
6. Generate a batch-level JSON document.

## Exercise Task

Implement the collector without reading or modifying the raw Gobuster output files.

Use the metadata files as the source for execution status.

---

# 13. Exercise 9 — Batch Reporting

A batch report should explain what happened during the entire assessment.

## 13.1 Create a Summary Report

Create:

```text
reports/batch-report.md
```

Use this structure:

```markdown
# Gobuster Batch Assessment Report

## Assessment Information

- Assessment Name:
- Date:
- Gobuster Version:
- Operating System:
- Wordlist:

## Scope

List the authorized targets.

## Execution Summary

- Total Targets:
- Completed:
- Failed:
- Skipped:
- Interrupted:

## Target Details

| Target ID | Target | Status | Exit Code |
|---|---|---|---|

## Result Files

List the raw output locations.

## Execution Errors

Document failed scans and their error messages.

## Limitations

Document unavailable targets and unexecuted phases.

## Conclusion

Summarize the batch execution.
```

## 13.2 Distinguish Execution from Findings

A completed Gobuster process does not automatically establish a vulnerability.

Your report must distinguish:

- Scan execution status.
- Discovered candidates.
- Manually verified resources.
- Confirmed security findings.

## Exercise Task

Generate the Markdown report automatically from `batch-results.json`.

---

# 14. Exercise 10 — Resume and Retry Logic

Large batch assessments may be interrupted.

A useful system should avoid repeating every successful scan unnecessarily.

## 14.1 Understand Resume Logic

Example:

```text
Target 1: Completed
Target 2: Failed
Target 3: Pending
Target 4: Completed
```

When resuming, the controller should:

- Preserve completed results.
- Retry eligible failed targets.
- Execute pending targets.
- Record every new attempt.

## 14.2 Preserve Attempt History

A target can have multiple attempts.

Use:

```json
{
    "target_id": "target_002",
    "attempts": [
        {
            "attempt": 1,
            "status": "failed",
            "exit_code": 1
        },
        {
            "attempt": 2,
            "status": "completed",
            "exit_code": 0
        }
    ],
    "current_status": "completed"
}
```

These values are examples.

## 14.3 Retry Rules

Do not retry blindly.

A retry should be based on the failure type.

| Failure | Retry Decision |
|---|---|
| Temporary local service unavailability | Retry after checking service state |
| Missing wordlist | Fix configuration first |
| Unauthorized target | Never retry |
| Invalid URL | Fix input first |
| Gobuster missing | Fix dependency first |
| Interrupted process | Review state before retry |

## 14.4 Exercise Task

Implement a resume feature that:

1. Reads previous batch metadata.
2. Identifies completed targets.
3. Identifies failed targets.
4. Identifies pending targets.
5. Skips completed targets by default.
6. Allows explicitly requested retries.
7. Records every attempt.

---

# 15. Final Project — Gobuster Batch Scanner

You will now build a complete batch scanning application.

## 15.1 Project Requirements

Your application must:

1. Read an approved target inventory.
2. Load a scan configuration.
3. Verify Gobuster availability.
4. Validate the wordlist.
5. Enforce target authorization.
6. Reject duplicate targets.
7. Execute scans sequentially by default.
8. Support a conservative worker limit if concurrency is implemented.
9. Create separate raw output files.
10. Create per-target metadata.
11. Isolate individual failures.
12. Track target states.
13. Aggregate batch results.
14. Generate a Markdown report.
15. Support resume behavior.
16. Preserve attempt history.

## 15.2 Required Project Structure

```text
Batch-Scanning/
|
+-- scripts/
|   +-- validate_targets.py
|   +-- sequential_batch.py
|   +-- result_collector.py
|   +-- batch_report.py
|   +-- gobuster_batch.py
|
+-- targets/
|   +-- approved-targets.txt
|   +-- scan-config.json
|
+-- wordlists/
|   +-- directories.txt
|
+-- results/
|   +-- raw/
|   +-- metadata/
|   +-- batch-results.json
|
+-- logs/
|   +-- batch.log
|
+-- reports/
|   +-- batch-report.md
|
+-- README.md
```

## 15.3 Final Execution Example

Your program should support a command similar to:

```bash
python scripts/gobuster_batch.py \
    --targets targets/approved-targets.txt \
    --config targets/scan-config.json
```

The program must validate every target against the approved scope before executing any scan.

## 15.4 Final Challenge

Build the complete application independently.

Test these scenarios:

**Scenario A — Successful batch**

All configured local services are available.

**Scenario B — Partial failure**

One approved local service is unavailable.

**Scenario C — Invalid target**

The inventory contains a target outside the allowlist.

**Scenario D — Missing wordlist**

The configured wordlist does not exist.

**Scenario E — Interrupted batch**

Stop execution and test resume behavior.

For each scenario, document the expected and actual results.

---

# 16. Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| Target rejected | Target is outside the allowlist | Review scope |
| Gobuster not found | Missing executable | Verify installation |
| Connection refused | Local service is unavailable | Start the training application |
| Results overwritten | Reused output filename | Use unique target IDs |
| JSON decoding error | Invalid metadata | Validate JSON |
| Batch stops unexpectedly | Unhandled exception | Add per-target error handling |
| Excessive resource usage | Too many concurrent jobs | Reduce worker count |
| Missing targets | Incorrect inventory parsing | Inspect whitespace and blank lines |
| Duplicate scans | Duplicate inventory entries | Deduplicate and record exclusions |
| Resume repeats everything | No persistent state | Read previous metadata |

## Useful Diagnostic Commands

```bash
gobuster version
```

```bash
python3 --version
```

```bash
find results -type f
```

```bash
python -m json.tool results/batch-results.json
```

```bash
ss -ltnp
```

---

# 17. Knowledge Questions

Answer these questions independently.

1. What is batch scanning?
2. Why is a target inventory important?
3. What is the difference between URL validation and scope validation?
4. Why should an allowlist be used?
5. What is sequential execution?
6. What is concurrency?
7. What is the purpose of `ThreadPoolExecutor`?
8. Why can excessive concurrency be harmful?
9. What is failure isolation?
10. Why should one target failure not always stop the batch?
11. What is a target execution state?
12. What is the difference between `Failed` and `Skipped`?
13. Why should each target have a separate output file?
14. What belongs in per-target metadata?
15. What is a batch-level report?
16. Why separate execution status from security findings?
17. What is resume logic?
18. Why should attempt history be preserved?
19. Which failures should not be retried automatically?
20. How can duplicate targets affect a batch assessment?
21. Why should configuration be separated from application code?
22. How can you calculate batch success and failure counts?
23. Why should raw output be preserved?
24. What is the purpose of a result collector?
25. How would you test a batch scanner before using it in an assessment?

---

# 18. Evaluation Rubric

| Category | Points |
|---|---:|
| Target inventory | 10 |
| Scope validation | 15 |
| Sequential execution | 10 |
| Output management | 10 |
| Failure isolation | 10 |
| Configuration management | 10 |
| Concurrency understanding | 10 |
| Result collection | 10 |
| Reporting | 5 |
| Resume and retry logic | 10 |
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

- [ ] Batch scanning architecture understood.
- [ ] Target inventory created.
- [ ] Scope validation implemented.
- [ ] Duplicate detection implemented.
- [ ] Sequential scanning implemented.
- [ ] Per-target output management implemented.
- [ ] Failure isolation implemented.
- [ ] Scan configuration created.
- [ ] Controlled concurrency understood.
- [ ] Batch metadata generated.
- [ ] Result collection implemented.
- [ ] Markdown report generated.
- [ ] Resume behavior implemented.
- [ ] Retry rules documented.
- [ ] Final project completed.
- [ ] Knowledge questions answered.

---

# Part 07 — Automation

**Lab 34 — Batch Scanning**

You have learned how to manage multiple authorized targets through a structured Gobuster automation workflow.

You now understand how to organize target inventories, control execution, isolate failures, preserve results, and generate batch reports.

The next laboratory will focus on processing and analyzing Gobuster results.

You will learn how to extract useful information from raw output, normalize records, filter results, and prepare data for reporting.

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>Batch Scanning — Control Execution. Preserve Evidence. Analyze Results.</em>
</p>

