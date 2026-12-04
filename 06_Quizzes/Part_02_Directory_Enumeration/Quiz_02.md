

# Gobuster Master Academy

# 06 — Quizzes

# Quiz 02 — Directory Enumeration

---

## Quiz Information

| Field | Details |
|---|---|
| Quiz Number | 02 |
| Section | Part 02 — Directory Enumeration |
| Related Labs | Labs 06–11 |
| Difficulty | Beginner–Intermediate |
| Question Count | 25 |
| Recommended Time | 35–45 Minutes |
| Total Score | 100 Points |
| Passing Score | 70 Points |

---

## Instructions

- Answer all questions.
- Select one answer for each multiple-choice question.
- Read command examples carefully.
- Do not use the answer key during the assessment.
- Complete the practical challenge in your local training environment.
- Use only authorized targets.

Each question is worth 4 points.

---

# Section 1 — Directory Enumeration Fundamentals

### Question 1

What is the primary purpose of Gobuster Directory Mode?

A. Discovering open network ports.

B. Testing candidate paths to discover directories and files on a web server.

C. Capturing network packets.

D. Modifying web server configuration.

### Question 2

Which command performs a basic directory enumeration scan against the local training application?

A. `gobuster dns -d 127.0.0.1`

B. `gobuster dir -u http://127.0.0.1:8000 -w wordlist.txt`

C. `gobuster vhost -u http://127.0.0.1:8000`

D. `gobuster tftp -s 127.0.0.1`

### Question 3

Why should you inspect a known directory and a nonexistent path before performing enumeration?

A. To identify how the server responds to existing and missing resources.

B. To increase the wordlist size.

C. To disable redirects.

D. To authenticate automatically.

### Question 4

A directory scan reports:

```text
/admin (Status: 301)
```

What is a reasonable interpretation?

A. The resource is definitely vulnerable.

B. The server returned a redirect for the candidate path.

C. The directory does not exist.

D. The server is offline.

### Question 5

What is the purpose of manually verifying a discovered path with `curl`?

A. To install Gobuster.

B. To confirm the response, inspect headers, and investigate redirect behavior.

C. To increase the number of threads.

D. To create a new wordlist.

---

# Section 2 — File Extension Discovery

### Question 6

Which Gobuster option is used to test file extensions in Directory Mode?

A. `-x`

B. `-s`

C. `-b`

D. `-t`

### Question 7

Consider the following wordlist:

```text
config
backup
status
```

Which candidates can be generated using:

```bash
-x txt,json,bak
```

A. Only `config.txt`.

B. `config.txt`, `config.json`, `config.bak`, and corresponding combinations for the other entries.

C. Only directories.

D. Only files ending in `.html`.

### Question 8

Why should you use extension-free base names when practicing extension discovery?

A. To avoid unintended extension combinations and keep candidate generation understandable.

B. To prevent HTTP redirects.

C. To increase response length.

D. To disable status code filtering.

### Question 9

A training environment contains:

```text
config.txt
backup.bak
status.json
```

Which command tests these extensions using a base-name wordlist?

A.

```bash
gobuster dir -u http://127.0.0.1:8000 -w names.txt -x txt,bak,json
```

B.

```bash
gobuster dns -d http://127.0.0.1:8000 -x txt,bak,json
```

C.

```bash
gobuster dir -u http://127.0.0.1:8000 -s txt,bak,json
```

D.

```bash
gobuster dir -u http://127.0.0.1:8000 -t txt,bak,json
```

### Question 10

A file named `archive.zip` is created in the training environment using ordinary text output redirection. What should you understand?

A. It is automatically a valid ZIP archive.

B. Its extension proves that it contains sensitive information.

C. It may only be a placeholder and does not necessarily contain a valid ZIP archive.

D. Gobuster automatically extracts it.

---

# Section 3 — HTTP Status Code Analysis

### Question 11

Which option is commonly used in Gobuster Directory Mode to specify an HTTP status code allowlist?

A. `-b`

B. `-s`

C. `-x`

D. `-c`

### Question 12

What does the following option configure?

```bash
-s 200,204,301,302
```

A. Excludes those status codes.

B. Includes responses matching the selected status codes.

C. Tests four file extensions.

D. Configures four concurrent threads.

### Question 13

Which option is commonly used to exclude selected HTTP status codes?

A. `-b`

B. `-s`

C. `-w`

D. `-o`

### Question 14

What is the main difference between status code allowlisting and blacklisting?

A. Allowlisting selects response codes to include; blacklisting selects response codes to exclude.

B. Allowlisting controls threads; blacklisting controls timeouts.

C. Both options always perform identical filtering.

D. Blacklisting changes the HTTP request method.

### Question 15

A scan uses:

```bash
-b 404
```

What does this configuration mean?

A. Only HTTP 404 responses are displayed.

B. HTTP 404 responses are excluded.

C. All requests are redirected.

D. The target must return HTTP 404 before scanning.

### Question 16

Why should you not assume that `-s` and `-b` can always be combined?

A. Their behavior can be mutually exclusive in Gobuster versions, and the installed version's help should be checked.

B. Both options change the target port.

C. Both options disable the wordlist.

D. They are DNS-only options.

---

# Section 4 — Response Length Filtering

### Question 17

Which option is commonly used to exclude responses with specified body lengths?

A. `--timeout`

B. `--exclude-length`

C. `-x`

D. `-U`

### Question 18

A web application returns the same generic response for many nonexistent paths. The responses have identical status codes and similar body lengths.

What is the most appropriate next step?

A. Assume every path is a valid directory.

B. Investigate a random nonexistent path and compare response bodies.

C. Increase threads to 100.

D. Ignore all HTTP responses.

### Question 19

Why is response length alone insufficient to establish that two responses are identical?

A. Different response bodies can have the same length.

B. HTTP responses never have a body.

C. Response length is always random.

D. Gobuster does not send HTTP requests.

### Question 20

You observed a generic response length of `1240` in your own environment.

Which command applies a corresponding length filter?

A.

```bash
gobuster dir -u http://127.0.0.1:8000 -w wordlist.txt --exclude-length 1240
```

B.

```bash
gobuster dir -u http://127.0.0.1:8000 -w wordlist.txt -x 1240
```

C.

```bash
gobuster dir -u http://127.0.0.1:8000 -w wordlist.txt -t 1240
```

D.

```bash
gobuster dns -d 1240
```

---

# Section 5 — Authenticated Scanning

### Question 21

Which options are commonly used for HTTP Basic Authentication in Gobuster Directory Mode?

A. `-U` and `-P`

B. `-x` and `-s`

C. `-t` and `-o`

D. `-b` and `-w`

### Question 22

In the authentication training application, which cookie is used for the example cookie-based authentication?

A. `session_id=admin`

B. `academy_session=valid-lab-session`

C. `auth=production`

D. `gobuster_session=12345`

### Question 23

Which option is commonly used to provide cookies to Gobuster Directory Mode?

A. `-c`

B. `-x`

C. `-s`

D. `-o`

### Question 24

Which option is commonly used to add custom HTTP headers?

A. `-H`

B. `-b`

C. `-t`

D. `-w`

### Question 25

Why should authenticated and unauthenticated scan results be compared?

A. To determine how authentication changes the application's responses and resource accessibility.

B. To automatically bypass the authentication system.

C. To remove all HTTP status codes.

D. To increase the wordlist size.

---

# Section 6 — Practical Challenge

Complete the following exercise using the local training application from Labs 06–11.

**Authorized target:**

```text
http://127.0.0.1:8000
```

### Task 1 — Basic Directory Enumeration

Run a directory scan using:

- Directory Mode.
- The local training application.
- Your custom wordlist.
- Five threads.
- An output file.

Record your command and the results.

### Task 2 — File Extension Discovery

Test:

```text
txt,json,bak
```

Use an appropriate base-name wordlist.

Record which candidate files were discovered.

### Task 3 — Status Code Filtering

Run a scan using:

```bash
-s 200,301,302
```

Record the results and compare them with a scan using:

```bash
-b 404
```

Explain the difference.

### Task 4 — Response Length Investigation

1. Run an initial scan without response length filtering.
2. Inspect a random nonexistent path.
3. Compare the response body with an interesting candidate.
4. Identify whether a generic fallback response exists.
5. If appropriate, apply `--exclude-length` using a measured value.

### Task 5 — Authentication

Using the local authentication application:

- Test a protected endpoint without credentials.
- Test it with Basic Authentication.
- Test cookie-based authentication.
- Test a custom HTTP header.
- Compare the responses.

Use only the fake training credentials from Lab 10.

### Practical Submission

Create a short report containing:

```markdown
# Quiz 02 Practical Submission

## Target
http://127.0.0.1:8000

## Gobuster Version

## Wordlist

## Basic Directory Scan

## Extension Discovery

## Status Code Analysis

## Response Length Analysis

## Authentication Results

## Manual Verification

## Conclusion
```

Do not include real passwords, session cookies, or secrets.

---

## Completion Checklist

- [ ] Answered all 25 questions.
- [ ] Completed the directory enumeration exercise.
- [ ] Tested file extension discovery.
- [ ] Compared status code filters.
- [ ] Investigated response lengths.
- [ ] Practiced authenticated scanning.
- [ ] Completed the practical submission.

**Next Quiz:** `Part_03_DNS_and_VHost/Quiz_03.md`

