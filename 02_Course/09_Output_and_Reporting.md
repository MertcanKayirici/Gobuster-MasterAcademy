# Gobuster Master Academy

# Course 09

# Output and Reporting

---

## Course Information

**Course Number:** 09

**Difficulty:** Beginner to Intermediate

**Estimated Reading Time:** 45–55 Minutes

**Prerequisites:** Courses 01–08

**Tool:** Gobuster

**Category:** Output Management and Security Reporting

---

# Table of Contents

1. Introduction to Output and Reporting
2. Understanding Gobuster Output
3. Standard Output (stdout)
4. The Output Flag
5. Saving Results to a File
6. Understanding Output File Behavior
7. Quiet Mode and Output Management
8. Progress Display
9. Error Output
10. Debug Output
11. Wordlist Offset and Resuming Work
12. Organizing Scan Results
13. Building a Professional Report
14. Evidence and Reproducibility
15. Common Output Problems
16. Troubleshooting
17. Practical Exercises
18. Summary

---

# 1. Introduction to Output and Reporting

Enumeration is not complete when a scan finishes.

The results must be collected, reviewed, organized, and interpreted.

Gobuster provides several options for managing its output.

You can:

- Display results in the terminal.
- Save results to a file.
- Suppress the banner and additional messages.
- Disable progress information.
- Suppress error messages.
- Enable debug output.
- Organize results for later analysis.

Output management is especially important during professional security assessments.

A useful finding should be reproducible and supported by evidence.

## Learning Objectives

After completing this lesson, you should be able to:

- Understand Gobuster's output behavior.
- Explain standard output and standard error.
- Save results using `-o`.
- Understand quiet mode.
- Control progress information.
- Understand error and debug output.
- Organize scan results.
- Build a basic enumeration report.
- Preserve evidence for later analysis.
- Troubleshoot output-related problems.

---

# 2. Understanding Gobuster Output

Gobuster produces different types of information during execution.

For example:

```text
===============================================================
Gobuster
===============================================================
[+] Mode: directory enumeration
[+] Url: http://127.0.0.1:8080
[+] Wordlist: wordlist.txt
[+] Threads: 10
===============================================================
/admin                (Status: 200) [Size: 1250]
/backup               (Status: 403) [Size: 280]
/login                (Status: 301) [Size: 0]
===============================================================
Finished
```

The exact output format depends on the Gobuster version and selected mode.

## 2.1 Configuration Information

Gobuster displays information about the scan configuration.

This can include:

- Selected mode.
- Target.
- Wordlist.
- Thread count.
- Other active options.

## 2.2 Enumeration Results

Results represent candidates that meet the selected mode's reporting criteria.

For directory enumeration, a result may contain:

- Discovered path.
- HTTP status code.
- Response length.

## 2.3 Progress Information

Gobuster can display information about scan progress.

This helps you understand how much work has been completed.

## 2.4 Errors and Warnings

Gobuster may display errors when:

- A request fails.
- A connection cannot be established.
- A configuration is invalid.
- A required resource is unavailable.

These messages are useful during troubleshooting.

---

# 3. Standard Output (stdout)

Standard output, commonly called `stdout`, is the default destination for normal program output.

When you execute Gobuster in a terminal, its output is normally displayed there.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt
```

The terminal displays the results.

## 3.1 Redirecting Standard Output

Linux allows you to redirect standard output using `>`.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  > terminal-output.txt
```

This redirects standard output to a file.

However, this is not identical to Gobuster's built-in output option.

Progress information and errors may use different output streams.

## 3.2 Appending Output

Use `>>` to append standard output to an existing file.

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  >> terminal-output.txt
```

Unlike `>`, this does not overwrite the existing file.

## Important

For normal Gobuster result collection, prefer its built-in `-o` option.

It provides a dedicated output mechanism for discovered results.

---

# 4. The Output Flag

Gobuster provides a global output option.

Short form:

```bash
-o
```

Long form:

```bash
--output
```

## Purpose

The output option specifies a file where Gobuster writes discovered results.

## Syntax

```bash
-o results.txt
```

Or:

```bash
--output results.txt
```

## Example 1 — Basic Output

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -o results.txt
```

Results are written to:

```text
results.txt
```

## Example 2 — Save to a Directory

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -o reports/directory-results.txt
```

The parent directory must already exist.

## Example 3 — Absolute Path

Linux:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -o /home/user/reports/results.txt
```

Windows:

```powershell
gobuster dir -u http://127.0.0.1:8080 -w wordlist.txt -o C:\Reports\results.txt
```

Make sure the destination directory exists and is writable.

---

# 5. Saving Results to a File

Saving results allows you to review findings after enumeration.

Consider the following command:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 5 \
  -o gobuster-results.txt
```

The command:

1. Starts directory enumeration.
2. Uses five concurrent workers.
3. Processes the specified wordlist.
4. Writes discovered results to the output file.

## Inspect the File

Use:

```bash
cat gobuster-results.txt
```

To inspect the first lines:

```bash
head gobuster-results.txt
```

To inspect the last lines:

```bash
tail gobuster-results.txt
```

To count lines:

```bash
wc -l gobuster-results.txt
```

## Why Save Results?

Saved results help you:

- Review discoveries later.
- Compare different scans.
- Share findings with authorized team members.
- Preserve assessment evidence.
- Build reports.
- Analyze results using other tools.

---

# 6. Understanding Output File Behavior

One important detail is how Gobuster handles the output file.

The current upstream implementation creates the specified output file when the result worker starts.

This means an existing file with the same path can be overwritten.

## Example

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -o results.txt
```

If `results.txt` already exists, do not assume Gobuster will append new results.

The file may be recreated.

## Recommended Practice

Use a unique filename for each assessment or scan.

For example:

```text
results/
├── scan-01.txt
├── scan-02.txt
├── scan-03.txt
└── final-results.txt
```

You can also include dates in filenames:

```text
gobuster-2026-12-04.txt
```

This makes it easier to distinguish different scan runs.

## Important

If you need to preserve an earlier result file, back it up before running another scan with the same output path.

---

# 7. Quiet Mode and Output Management

Gobuster provides a quiet option.

Short form:

```bash
-q
```

Long form:

```bash
--quiet
```

## Purpose

Quiet mode suppresses the banner and additional informational output.

It is useful when you want a cleaner terminal or a more automation-friendly execution.

## Example

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -q
```

## Quiet Mode with Output File

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -q \
  -o results.txt
```

This provides a quieter terminal experience while saving discovered results.

## Important

Quiet mode is not the same as disabling all output.

Gobuster can still display discovered results.

The output option is responsible for saving results to a file.

---

# 8. Progress Display

Gobuster normally displays progress information during execution.

Progress can help you understand:

- Number of processed requests.
- Expected request count.
- Completion percentage.

Gobuster provides the `--no-progress` option.

Short alias:

```bash
-np
```

Long form:

```bash
--no-progress
```

## Example

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --no-progress
```

This disables progress display.

## Quiet vs No Progress

These options serve different purposes.

| Option | Purpose |
|---|---|
| `--quiet` | Suppresses banner and additional informational output |
| `--no-progress` | Disables progress display |

You can combine them:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -q \
  --no-progress \
  -o results.txt
```

This creates a quieter execution environment and saves discovered results.

---

# 9. Error Output

Gobuster can display errors during enumeration.

Examples include:

- Connection failures.
- Request timeouts.
- Invalid configuration.
- Missing wordlists.
- Permission problems.

Error messages are valuable because they explain why some operations did not complete successfully.

## No Error Option

Gobuster provides:

```bash
--no-error
```

Short alias:

```bash
-ne
```

## Example

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --no-error
```

This suppresses error display.

## When Should You Use It?

It may be useful when:

- You need cleaner output.
- You already have another way to monitor failures.
- You are performing a controlled automated workflow.

## When Should You Avoid It?

Avoid suppressing errors during initial troubleshooting.

Otherwise, important diagnostic information may be hidden.

**Professional recommendation:** Keep errors visible until you understand the target's behavior.

---

# 10. Debug Output

Gobuster provides a debug option.

```bash
--debug
```

Unlike some older versions, current Gobuster versions use debug output rather than the previous verbose flag.

## Purpose

Debug output provides additional diagnostic information.

It can help investigate:

- Request behavior.
- Configuration problems.
- Unexpected responses.
- Internal execution details.

## Example

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --debug
```

## Debug and Quiet

These options have different purposes.

| Option | Purpose |
|---|---|
| `--quiet` | Reduces ordinary informational output |
| `--debug` | Enables diagnostic debug information |
| `--no-error` | Suppresses error display |
| `--no-progress` | Disables progress display |

Do not assume that combining these options will always produce useful diagnostic output.

For troubleshooting, start with normal output and add `--debug` when necessary.

---

# 11. Wordlist Offset and Resuming Work

Gobuster provides a global wordlist offset option.

Short form:

```bash
-wo
```

Long form:

```bash
--wordlist-offset
```

## Purpose

This option skips a specified number of entries from the beginning of the wordlist.

It can help resume work from a known position.

## Example

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --wordlist-offset 1000
```

This skips the first 1,000 wordlist entries.

## Another Example

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -wo 5000
```

This starts processing from the position after the first 5,000 entries.

## Important Limitations

Wordlist offset is not a complete automatic resume system.

It does not automatically remember:

- Which requests succeeded.
- Which requests failed.
- Which results were already collected.
- The exact state of a previous scan.

You must track the wordlist and offset yourself.

The current implementation also does not support a positive wordlist offset when reading from standard input.

## Verify the Option

```bash
gobuster dir --help
```

Look for:

```text
-wo, --wordlist-offset int
```

---

# 12. Organizing Scan Results

A professional assessment should use a predictable directory structure.

Example:

```text
Gobuster-Assessment/
│
├── wordlists/
│   └── common.txt
│
├── commands/
│   └── directory-scan.sh
│
├── results/
│   ├── directory-results.txt
│   ├── vhost-results.txt
│   └── dns-results.txt
│
├── notes/
│   └── observations.md
│
└── reports/
    └── final-report.md
```

This separates:

- Input files.
- Commands.
- Raw results.
- Notes.
- Final reports.

## Recommended Naming Convention

Use descriptive filenames.

Good examples:

```text
directory-enumeration.txt
api-discovery.txt
subdomain-enumeration.txt
vhost-discovery.txt
```

Avoid names such as:

```text
test.txt
output2.txt
final-final.txt
```

Clear filenames reduce confusion.

---

# 13. Building a Professional Report

A Gobuster output file is not a complete security report.

A professional report should explain what was tested and what the results mean.

## Recommended Report Structure

```markdown
# Enumeration Report

## 1. Assessment Information

- Assessment Name:
- Date:
- Tester:
- Authorized Scope:

## 2. Tool Configuration

- Tool: Gobuster
- Mode:
- Target:
- Wordlist:
- Threads:
- Additional Options:

## 3. Methodology

Describe how the enumeration was performed.

## 4. Findings

List the discovered paths or resources.

## 5. Analysis

Explain the significance of the discoveries.

## 6. Limitations

Document any errors, restrictions, or incomplete scans.

## 7. Recommendations

Describe appropriate next steps.

## 8. Evidence

Reference the saved output files.

## 9. Conclusion

Summarize the assessment.
```

## Example Finding

```markdown
### Finding: Discovered Administrative Path

**Path:** /admin

**HTTP Status:** 403

**Observation:**
The server returned HTTP 403 for the discovered path.

**Analysis:**
The response indicates that access was forbidden.
It does not establish that the resource is vulnerable.

**Evidence:**
results/directory-results.txt
```

## Important

A discovered path is not automatically a vulnerability.

For example:

- HTTP 200 does not prove sensitive information is exposed.
- HTTP 403 does not prove a security weakness.
- HTTP 301 does not prove a redirect is unsafe.

Further validation is required.

---

# 14. Evidence and Reproducibility

Security findings should be supported by evidence.

Useful evidence includes:

- Exact command used.
- Target and authorized scope.
- Gobuster version.
- Wordlist name.
- Scan date and time.
- Output file.
- Relevant response information.
- Observations and limitations.

## Record the Gobuster Version

```bash
gobuster version
```

## Save the Exact Command

Create a file:

```text
commands/directory-scan.sh
```

Example contents:

```bash
#!/usr/bin/env bash

gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlists/common.txt \
  -t 5 \
  -o results/directory-results.txt
```

## Record the Date

Linux:

```bash
date -Is
```

## Calculate an Evidence File Hash

```bash
sha256sum results/directory-results.txt
```

A hash helps identify whether a saved evidence file has changed.

## Why Is This Important?

Reproducibility allows another authorized tester to understand how the result was obtained.

It also helps you compare findings between assessment periods.

---

# 15. Common Output Problems

## Problem 1 — Output File Is Empty

Possible explanations:

- No results matched the selected criteria.
- The scan did not complete.
- The target was unavailable.
- The selected mode produced no findings.

Solution:

Inspect terminal output and error messages.

## Problem 2 — Output File Is Not Created

Possible explanations:

- Destination directory does not exist.
- Insufficient write permissions.
- Invalid file path.

Solution:

Check the directory and permissions.

## Problem 3 — Previous Results Disappear

Possible explanation:

- The same output path was reused and the file was recreated.

Solution:

Use a unique filename for every scan.

## Problem 4 — Too Much Terminal Output

Possible explanation:

- Banner, progress, or informational messages are enabled.

Solution:

Consider:

```bash
-q --no-progress
```

## Problem 5 — Useful Errors Are Missing

Possible explanation:

- `--no-error` is enabled.

Solution:

Remove that option while troubleshooting.

## Problem 6 — Debug Information Is Missing

Possible explanations:

- Debug mode is not enabled.
- The installed version behaves differently.
- The relevant diagnostic event did not occur.

Solution:

Check the installed version and use:

```bash
--debug
```

---

# 16. Troubleshooting

| Symptom | Possible Cause | First Action |
|---|---|---|
| Empty output file | No matching results | Review terminal output |
| File creation failure | Invalid path or permissions | Check destination |
| Previous file overwritten | Same output filename reused | Use a unique filename |
| No progress shown | `--no-progress` enabled | Review flags |
| Errors hidden | `--no-error` enabled | Remove the option |
| Banner hidden | Quiet mode enabled | Remove `-q` |
| Debug messages absent | Debug not enabled | Add `--debug` |
| Incomplete scan | Interrupted execution | Review logs and scan state |

## Diagnostic Commands

Inspect the output file:

```bash
cat results.txt
```

Check whether the file exists:

```bash
ls -l results.txt
```

Check the number of lines:

```bash
wc -l results.txt
```

Inspect the installed version:

```bash
gobuster version
```

Inspect available global options:

```bash
gobuster --help
```

---

# 17. Practical Exercises

Use a local lab or an authorized testing environment.

## Exercise 1 — Save Results

Run a directory enumeration and save results using:

```bash
-o results.txt
```

Verify that the file exists.

## Exercise 2 — Inspect Results

Use:

```bash
cat results.txt
```

Then use:

```bash
wc -l results.txt
```

Explain what each command does.

## Exercise 3 — Quiet Mode

Run the same authorized lab scan using:

```bash
-q
```

Compare the terminal output.

## Exercise 4 — Disable Progress

Run a scan using:

```bash
--no-progress
```

Explain what information is no longer displayed.

## Exercise 5 — Understand Error Suppression

Inspect the behavior of:

```bash
--no-error
```

Explain why it is not recommended during initial troubleshooting.

## Exercise 6 — Enable Debug

Run:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --debug
```

Observe the additional diagnostic information.

## Exercise 7 — Wordlist Offset

Run a controlled test using:

```bash
--wordlist-offset 100
```

Explain which entries are skipped.

## Exercise 8 — Build a Result Directory

Create this structure:

```text
assessment/
├── commands/
├── results/
├── notes/
└── reports/
```

Save your Gobuster output under `results/`.

## Exercise 9 — Write a Finding

Document one discovered path.

Include:

- Path.
- HTTP status.
- Observation.
- Analysis.
- Evidence location.

Do not classify a discovery as a vulnerability without additional validation.

## Exercise 10 — Reproducibility

Record:

- Gobuster version.
- Exact command.
- Wordlist.
- Date.
- Output filename.

Explain why these details matter.

---

# 18. Summary

Gobuster provides several options for managing enumeration output.

The `-o` or `--output` option saves discovered results to a file.

The `-q` or `--quiet` option suppresses the banner and additional informational output.

The `--no-progress` option disables progress display.

The `--no-error` option suppresses error messages.

The `--debug` option enables diagnostic information.

The `--wordlist-offset` option skips a specified number of entries at the beginning of a wordlist.

A professional workflow should preserve raw results, record the exact command, and document the meaning and limitations of each finding.

---

# Final Key Takeaways

✓ Gobuster displays results through its output system.

✓ Standard output and standard error are different streams.

✓ `-o` saves discovered results to a file.

✓ Gobuster's output file should not be assumed to append to an existing file.

✓ Use unique filenames to preserve earlier results.

✓ `-q` suppresses the banner and additional informational output.

✓ `--no-progress` disables progress display.

✓ `--no-error` suppresses error messages.

✓ `--debug` enables diagnostic output.

✓ `--wordlist-offset` skips entries at the beginning of a wordlist.

✓ A raw output file is not a complete security report.

✓ Every important finding should have supporting evidence.

✓ Record the exact command and tool version for reproducibility.

✓ A discovered path is not automatically a vulnerability.

---

# What's Next?

In the next lesson, you will learn:

- How Gobuster debugging works.
- Debug output and diagnostic messages.
- Understanding errors and warnings.
- Identifying configuration problems.
- Investigating failed requests.
- Using verbose terminology across Gobuster versions.
- Practical troubleshooting workflows.

**Next Lesson:** `10_Debugging_and_Verbose.md`

---

## References

- [Official Gobuster Repository](https://github.com/OJ/gobuster)
- [Gobuster Global Options](https://github.com/OJ/gobuster/blob/master/cli/options.go)
- [Gobuster Output and Result Workers](https://github.com/OJ/gobuster/blob/master/cli/gobuster.go)
- [Gobuster Releases and Changelog](https://github.com/OJ/gobuster/releases)
- [Linux Standard Streams](https://www.gnu.org/software/bash/manual/html_node/Redirections.html)
- [GNU Coreutils — sha256sum](https://www.gnu.org/software/coreutils/manual/html_node/sha2-utilities.html)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Improve
</p>