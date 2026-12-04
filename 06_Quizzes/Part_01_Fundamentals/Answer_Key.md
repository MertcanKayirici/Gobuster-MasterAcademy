

# Gobuster Master Academy

# 06 — Quizzes

# Quiz 01 — Answer Key

---

## Quiz Information

| Field | Details |
|---|---|
| Quiz Number | 01 |
| Section | Part 01 — Fundamentals |
| Related Labs | Labs 01–05 |
| Total Questions | 25 |
| Total Score | 100 Points |
| Passing Score | 70 Points |

**Purpose:** This document contains the correct answers and explanations for Quiz 01.

Do not distribute this file together with the student-facing quiz if the assessment is intended to be completed without access to the answers.

---

# Section 1 — Multiple Choice

### Question 1

**Correct Answer: B**

A controlled environment provides predictable testing conditions and ensures that enumeration takes place against authorized targets.

### Question 2

**Correct Answer: B**

```bash
gobuster version
```

This command displays the installed Gobuster version.

### Question 3

**Correct Answer: A**

```bash
gobuster --help
```

This displays general help information, including available commands and options.

### Question 4

**Correct Answer: C**

Go provides the toolchain used by the Go installation workflow to install or build Gobuster.

### Question 5

**Correct Answer: B**

```bash
curl -I http://127.0.0.1:8000
```

This sends an HTTP HEAD request and displays response headers if the server is reachable.

### Question 6

**Correct Answer: C**

`gobuster dir` is used for directory and file enumeration.

### Question 7

**Correct Answer: A**

The `-u` option specifies the target URL.

### Question 8

**Correct Answer: B**

The `-w` option specifies the wordlist file containing candidate names.

### Question 9

**Correct Answer: C**

A wordlist provides candidate directory, file, subdomain, or other names that Gobuster can test.

### Question 10

**Correct Answer: A**

```bash
wc -l wordlist.txt
```

The `-l` option counts lines in the specified file.

---

# Section 2 — Technical Understanding

### Question 11

**Correct Answer: B**

Inspecting a wordlist helps identify:

- Empty lines.
- Duplicate entries.
- Incorrect formatting.
- Irrelevant candidates.
- Encoding or line-ending problems.

A clean wordlist improves the quality and efficiency of an assessment.

### Question 12

**Correct Answer: B**

Duplicate entries can cause unnecessary repeated requests. Removing them reduces redundant work.

### Question 13

**Correct Answer: B**

A small, relevant wordlist is a practical starting point. Larger wordlists can be used when the assessment scope and requirements justify them.

### Question 14

**Correct Answer: B**

The `-t` option configures the number of concurrent threads.

More threads can increase request concurrency, but they can also increase load on the target.

### Question 15

**Correct Answer: A**

The timeout setting controls how long Gobuster waits for a request before treating it as timed out.

A timeout does not necessarily mean that the target is offline.

### Question 16

**Correct Answer: B**

The `-o` option saves scan output to a specified file.

Example:

```bash
gobuster dir -u http://127.0.0.1:8000 -w wordlist.txt -o results.txt
```

### Question 17

**Correct Answer: C**

Quiet mode reduces certain informational output.

Verbose mode provides additional diagnostic details where supported.

They serve different purposes.

### Question 18

**Correct Answer: A**

The User-Agent is an HTTP request header that identifies the client software or application making the request.

Gobuster can customize it through the `-a` option in versions that support it.

---

# Section 3 — Command Analysis

### Question 19

**Correct Answer: B**

The command:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w wordlists/directories.txt \
  -t 10 \
  -o results.txt
```

Performs directory enumeration against the local web server.

| Option | Purpose |
|---|---|
| `dir` | Selects directory enumeration mode |
| `-u` | Specifies the target URL |
| `-w` | Specifies the wordlist |
| `-t 10` | Configures ten concurrent threads |
| `-o` | Saves output to a file |

### Question 20

**Correct Answer: A**

```bash
sort -u input.txt > cleaned.txt
```

`sort -u` sorts the entries and removes duplicates.

### Question 21

**Correct Answer: C**

Options can differ between Gobuster releases and modes.

Inspect:

```bash
gobuster version
gobuster dir --help
```

Do not assume that an option supported by one release is available in another.

### Question 22

**Correct Answer: B**

A connection-refused error commonly indicates that no proxy service is listening at the specified address and port, or that the service is not reachable.

The proxy should be verified independently.

---

# Section 4 — Scenario-Based Questions

### Question 23

**Correct Answer: B**

The wordlist should be inspected and cleaned before scanning.

A good preparation process includes:

1. Removing empty lines.
2. Removing duplicates.
3. Filtering irrelevant entries.
4. Checking file encoding and line endings.
5. Selecting candidates relevant to the target.

### Question 24

**Correct Answer: A**

A suitable troubleshooting sequence is:

```bash
curl -I http://127.0.0.1:8000
```

Check whether the local service is running.

Linux:

```bash
ss -lnt
```

Windows PowerShell:

```powershell
Get-NetTCPConnection -State Listen
```

Verify that the expected service is listening on the correct port.

### Question 25

**Correct Answer: C**

A reproducible assessment should record:

- Target URL.
- Gobuster version.
- Execution environment.
- Wordlist filename and relevant details.
- Command options.
- Date and time.
- Output location.

These details allow another analyst to understand and reproduce the test.

---

# Section 5 — Practical Challenge Evaluation

The practical challenge is evaluated separately from the 25 multiple-choice questions.

| Evaluation Criteria | Points |
|---|---:|
| Local target preparation | 2 |
| Wordlist creation and inspection | 2 |
| Correct Gobuster command | 2 |
| Correct use of five threads | 1 |
| Output file creation | 1 |
| Explanation of command options | 1 |
| Target connectivity verification | 1 |
| **Total** | **10** |

The practical challenge is intended to evaluate command execution and understanding, not merely the ability to copy a command.

---

# Scoring Guide

Each of the 25 questions is worth 4 points.

| Correct Answers | Score | Result |
|---:|---:|---|
| 23–25 | 92–100 | Excellent |
| 20–22 | 80–88 | Strong |
| 18–19 | 72–76 | Passed |
| 15–17 | 60–68 | Needs Improvement |
| 0–14 | 0–56 | Review Required |

**Passing Score:** 70/100.

The practical challenge can be evaluated independently or added as a separate practical score.

---

# Recommended Review Topics

If you answered a question incorrectly, revisit the corresponding lab:

| Topic | Recommended Lab |
|---|---|
| Environment and authorization | Lab 01 |
| Installation and verification | Lab 02 |
| Basic Gobuster commands | Lab 03 |
| Wordlist preparation | Lab 04 |
| Global options and configuration | Lab 05 |

---

## Quiz 01 Completion

After reviewing your answers:

- [ ] Correct answers have been reviewed.
- [ ] Incorrect answers have been identified.
- [ ] Weak topics have been revised.
- [ ] Practical challenge has been completed.
- [ ] Passing score has been achieved.

**Next:** `Part_02_Directory_Enumeration/Quiz_02.md`

---

**Gobuster Master Academy — Fundamentals Assessment**

