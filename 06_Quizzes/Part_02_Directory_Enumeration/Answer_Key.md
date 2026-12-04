

# Gobuster Master Academy

# 06 — Quizzes

# Quiz 02 — Answer Key

---

## Quiz Information

| Field | Details |
|---|---|
| Quiz Number | 02 |
| Section | Part 02 — Directory Enumeration |
| Related Labs | Labs 06–11 |
| Total Questions | 25 |
| Total Score | 100 Points |
| Passing Score | 70 Points |

**Purpose:** This document provides the correct answers and explanations for Quiz 02.

Keep this file separate from the student-facing quiz when using the assessment in a classroom or training environment.

---

# Section 1 — Directory Enumeration Fundamentals

### Question 1

**Correct Answer: B**

Gobuster Directory Mode tests candidate paths from a wordlist against a web server.

It can identify directories and files that may not be linked from the application's homepage.

### Question 2

**Correct Answer: B**

```bash
gobuster dir -u http://127.0.0.1:8000 -w wordlist.txt
```

- `dir` selects Directory Mode.
- `-u` specifies the target URL.
- `-w` specifies the wordlist.

### Question 3

**Correct Answer: A**

Testing a known directory and a nonexistent path establishes a baseline for the target's response behavior.

This helps distinguish real resources from generic responses.

### Question 4

**Correct Answer: B**

HTTP 301 indicates a permanent redirect.

For example, a server may redirect:

```text
/admin
```

to:

```text
/admin/
```

The redirect should be inspected manually.

### Question 5

**Correct Answer: B**

Manual verification helps establish:

- Whether the resource exists.
- Which status code is returned.
- Whether a redirect occurs.
- What the response headers contain.
- Whether the response body is meaningful.

A discovered path is not automatically a vulnerability.

---

# Section 2 — File Extension Discovery

### Question 6

**Correct Answer: A**

The `-x` option specifies file extensions in Gobuster Directory Mode.

Example:

```bash
-x txt,json,bak
```

### Question 7

**Correct Answer: B**

The wordlist entries are combined with the specified extensions.

Examples:

```text
config.txt
config.json
config.bak

backup.txt
backup.json
backup.bak

status.txt
status.json
status.bak
```

### Question 8

**Correct Answer: A**

Using extension-free base names makes candidate generation easier to understand and avoids unintended extension combinations.

### Question 9

**Correct Answer: A**

```bash
gobuster dir -u http://127.0.0.1:8000 -w names.txt -x txt,bak,json
```

This performs directory and file discovery using the selected extensions.

### Question 10

**Correct Answer: C**

A filename ending in `.zip` does not guarantee that the file is a valid ZIP archive.

The Lab 07 exercise explicitly uses a placeholder file created with plain-text output.

---

# Section 3 — HTTP Status Code Analysis

### Question 11

**Correct Answer: B**

The `-s` option is commonly used to specify status codes to include.

Example:

```bash
-s 200
```

### Question 12

**Correct Answer: B**

```bash
-s 200,204,301,302
```

This selects the listed status codes for inclusion in the results.

The target does not need to return every selected status code.

### Question 13

**Correct Answer: A**

The `-b` option is commonly used to specify status codes to exclude.

Example:

```bash
-b 404
```

### Question 14

**Correct Answer: A**

| Method | Behavior |
|---|---|
| Allowlist | Includes selected status codes |
| Blacklist | Excludes selected status codes |

These approaches are different filtering strategies.

### Question 15

**Correct Answer: B**

```bash
-b 404
```

Excludes responses with HTTP status code 404.

### Question 16

**Correct Answer: A**

Some Gobuster versions treat status code allowlisting and blacklisting as mutually exclusive configurations.

Inspect:

```bash
gobuster dir --help
```

Use one filtering strategy per scan if the installed version does not allow both.

---

# Section 4 — Response Length Filtering

### Question 17

**Correct Answer: B**

The `--exclude-length` option is commonly used to exclude responses with specified body lengths.

Example:

```bash
--exclude-length 1240
```

### Question 18

**Correct Answer: B**

A random nonexistent path provides a useful baseline.

Compare its response with candidate paths to determine whether the server is returning a generic fallback page.

### Question 19

**Correct Answer: A**

Two different response bodies can have the same length.

For that reason, response length is a useful filtering signal but not definitive proof that two responses contain identical content.

### Question 20

**Correct Answer: A**

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  --exclude-length 1240
```

The length value should be measured from the target's actual behavior.

Do not copy a value from another environment without verification.

---

# Section 5 — Authenticated Scanning

### Question 21

**Correct Answer: A**

Gobuster commonly uses:

| Option | Purpose |
|---|---|
| `-U` | Username |
| `-P` | Password |

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w wordlist.txt \
  -U academy \
  -P lab-password
```

These are the fake credentials used by the local training application in Lab 10.

### Question 22

**Correct Answer: B**

The Lab 10 training application uses:

```text
academy_session=valid-lab-session
```

This is an intentionally fake, local-only training value.

### Question 23

**Correct Answer: A**

The `-c` option is commonly used to provide cookies.

Example:

```bash
-c "academy_session=valid-lab-session"
```

### Question 24

**Correct Answer: A**

The `-H` option is commonly used to provide a custom HTTP header.

Example:

```bash
-H "X-Academy-Token: valid-lab-token"
```

### Question 25

**Correct Answer: A**

Comparing authenticated and unauthenticated scans helps identify differences in application behavior.

For example:

| Request | Possible Response |
|---|---|
| No authentication | `401 Unauthorized` |
| Valid authentication | `200 OK` |

The comparison helps determine which resources require authentication.

---

# Section 6 — Practical Challenge Evaluation

The practical challenge is evaluated separately from the 25 multiple-choice questions.

| Evaluation Criteria | Points |
|---|---:|
| Basic directory enumeration | 2 |
| File extension discovery | 2 |
| Status code filtering comparison | 2 |
| Response length investigation | 2 |
| Authentication testing and comparison | 2 |
| **Total** | **10 Points** |

### Practical Evaluation Notes

A successful submission should demonstrate:

- Correct command construction.
- Appropriate use of Directory Mode.
- Understanding of the `-x`, `-s`, `-b`, and `--exclude-length` options.
- Correct use of Basic Authentication, cookies, and custom headers.
- Manual response verification.
- Clear documentation of observations.

The exact scan output may differ depending on the local server and Gobuster version.

Do not penalize students for differences in results when their environment is correctly configured and their reasoning is accurate.

---

# Scoring Guide

Each multiple-choice question is worth 4 points.

| Correct Answers | Score | Result |
|---:|---:|---|
| 23–25 | 92–100 | Excellent |
| 20–22 | 80–88 | Strong |
| 18–19 | 72–76 | Passed |
| 15–17 | 60–68 | Needs Improvement |
| 0–14 | 0–56 | Review Required |

**Passing Score:** 70/100.

The practical challenge is scored separately.

---

# Recommended Review Topics

Use the following labs to review incorrect answers.

| Topic | Recommended Lab |
|---|---|
| Basic directory enumeration | Lab 06 |
| File extension discovery | Lab 07 |
| HTTP status code filtering | Lab 08 |
| Response length filtering | Lab 09 |
| Basic, cookie, and header authentication | Lab 10 |
| Combining advanced Directory Mode options | Lab 11 |

---

## Quiz 02 Completion

- [ ] All answers have been reviewed.
- [ ] Incorrect answers have been identified.
- [ ] Relevant labs have been revisited.
- [ ] Practical challenge has been completed.
- [ ] Passing score has been achieved.

**Next:** `Part_03_DNS_and_VHost/Quiz_03.md`

---

**Gobuster Master Academy — Directory Enumeration Assessment**

