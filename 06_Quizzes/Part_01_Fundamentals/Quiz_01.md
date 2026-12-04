

# Gobuster Master Academy

# 06 — Quizzes

# Quiz 01 — Fundamentals

---

## Quiz Information

| Field | Details |
|---|---|
| Quiz Number | 01 |
| Section | Part 01 — Fundamentals |
| Related Labs | Labs 01–05 |
| Difficulty | Beginner |
| Question Count | 25 |
| Recommended Time | 30–40 Minutes |
| Total Score | 100 Points |
| Passing Score | 70 Points |

---

## Instructions

- Answer all questions.
- Select only one answer for multiple-choice questions unless otherwise specified.
- Read command examples carefully.
- Explain your reasoning for short-answer questions.
- Do not use the answer key while completing the quiz.
- Review incorrect answers before moving to Part 02.

Each question is worth 4 points.

---

# Section 1 — Multiple Choice

### Question 1

What is the primary purpose of preparing a controlled lab environment before using Gobuster?

A. To increase internet bandwidth.

B. To ensure testing is performed in a predictable and authorized environment.

C. To disable network security controls.

D. To access production systems.

### Question 2

Which command displays the installed Gobuster version?

A. `gobuster --install`

B. `gobuster version`

C. `gobuster --update`

D. `gobuster check`

### Question 3

Which command displays Gobuster's general help information?

A. `gobuster --help`

B. `gobuster --version-only`

C. `gobuster install`

D. `gobuster status`

### Question 4

What is the purpose of Go when installing Gobuster through the Go installation workflow?

A. It provides a web server.

B. It manages DNS records.

C. It provides the Go toolchain used to install or build Gobuster.

D. It generates wordlists automatically.

### Question 5

Which command checks whether a local HTTP server is responding?

A. `git status`

B. `curl -I http://127.0.0.1:8000`

C. `gobuster install`

D. `python3 --version`

### Question 6

Which Gobuster mode is used for directory and file enumeration?

A. `gobuster dns`

B. `gobuster vhost`

C. `gobuster dir`

D. `gobuster tftp`

### Question 7

In a basic directory enumeration command, what does the `-u` option specify?

A. The target URL.

B. The username.

C. The User-Agent.

D. The output filename.

### Question 8

What does the `-w` option specify?

A. The web server version.

B. The wordlist file.

C. The working directory.

D. The number of workers.

### Question 9

What is the primary purpose of a wordlist?

A. To encrypt HTTP requests.

B. To store discovered vulnerabilities.

C. To provide candidate names for enumeration.

D. To configure the target server.

### Question 10

Which command counts the number of lines in a wordlist on Linux?

A. `wc -l wordlist.txt`

B. `cat -c wordlist.txt`

C. `count wordlist.txt`

D. `gobuster count wordlist.txt`

---

# Section 2 — Technical Understanding

### Question 11

Why should you inspect a wordlist before using it?

A. To increase the target's response speed.

B. To identify empty lines, duplicates, formatting problems, and irrelevant entries.

C. To disable HTTP status codes.

D. To change the target's DNS configuration.

### Question 12

What is the purpose of removing duplicate entries from a wordlist?

A. To make the target return more HTTP responses.

B. To reduce repeated candidate requests and unnecessary work.

C. To change the HTTP method.

D. To bypass authentication.

### Question 13

Which wordlist strategy is generally appropriate for an initial, controlled test?

A. Always use the largest available wordlist.

B. Use a small, relevant wordlist first.

C. Use random binary files.

D. Avoid wordlists completely.

### Question 14

What does the `-t` option control?

A. The timeout unit.

B. The number of concurrent threads.

C. The target port.

D. The file extension.

### Question 15

What is the purpose of the `--timeout` option?

A. To control how long Gobuster waits for a request before timing out.

B. To determine how many directories exist.

C. To change the User-Agent.

D. To select a wordlist.

### Question 16

What does the `-o` option do?

A. Opens the target in a browser.

B. Saves scan output to a file.

C. Changes the HTTP method.

D. Disables the scan.

### Question 17

What is the difference between quiet and verbose output?

A. Quiet output displays more diagnostic information.

B. Verbose output suppresses all results.

C. Quiet output reduces informational output, while verbose output provides additional diagnostic details.

D. They always produce identical terminal output.

### Question 18

What is the purpose of the User-Agent header?

A. It identifies the client software making an HTTP request.

B. It stores the target's password.

C. It replaces the HTTP status code.

D. It selects the DNS resolver.

---

# Section 3 — Command Analysis

### Question 19

Analyze the following command:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w wordlists/directories.txt \
  -t 10 \
  -o results.txt
```

What does this command do?

A. Performs DNS enumeration with ten resolvers.

B. Performs directory enumeration against a local web server using a specified wordlist, ten threads, and a result file.

C. Starts a web server on port 8000.

D. Downloads a wordlist from the internet.

### Question 20

Which command removes duplicate lines from a wordlist and writes the cleaned result to a new file?

A. `sort -u input.txt > cleaned.txt`

B. `curl input.txt > cleaned.txt`

C. `gobuster dir input.txt`

D. `wc -l input.txt > cleaned.txt`

### Question 21

A Gobuster command returns an error indicating that an option is unknown. What should you do first?

A. Increase the number of threads.

B. Reinstall the operating system.

C. Inspect the installed version and the relevant mode's help output.

D. Ignore the error and continue.

### Question 22

You configure a proxy using:

```bash
-p http://127.0.0.1:8080
```

However, the connection is refused. What is a reasonable first explanation?

A. The wordlist contains duplicates.

B. No proxy service is listening at that address and port, or it is unreachable.

C. Gobuster automatically changed the target URL.

D. The User-Agent is missing.

---

# Section 4 — Scenario-Based Questions

### Question 23

You are preparing a directory enumeration exercise.

Your wordlist contains:

- 2,000 entries.
- 150 duplicate entries.
- 30 empty lines.
- Several irrelevant file extensions.

What should you do before running the scan?

A. Increase the thread count to 100.

B. Clean, deduplicate, inspect, and select relevant entries.

C. Disable all output.

D. Change the target server.

### Question 24

You are testing a local web server at:

```text
http://127.0.0.1:8000
```

Gobuster reports that the target cannot be reached.

Which troubleshooting sequence is most appropriate?

A. Verify the local server is running, test it with `curl`, and check the listening port.

B. Immediately switch to a public website.

C. Delete the wordlist.

D. Increase the thread count.

### Question 25

You are asked to create a reproducible scan configuration.

Which information should you record?

A. Only the target URL.

B. Only the final HTTP status code.

C. Target, Gobuster version, wordlist, options, execution environment, and output location.

D. Only the number of discovered directories.

---

# Section 5 — Practical Challenge

Complete this section in your local authorized training environment.

Create a local web server and a small custom wordlist.

Run a directory enumeration command using:

- Target: `http://127.0.0.1:8000`
- Mode: `dir`
- Wordlist: Your custom wordlist
- Threads: 5
- Output: `fundamentals-quiz-results.txt`

### Practical Questions

1. Write the complete command you executed.
2. Explain the purpose of each command option.
3. How did you verify that the target was available?
4. How many entries were in your original wordlist?
5. Did you find duplicate or empty entries?
6. Did the scan complete successfully?
7. Where did you save the results?

<details>
<summary>Submission Reminder</summary>

Do not include credentials, session cookies, or other sensitive information in your submission.

</details>

---

## Completion Checklist

- [ ] Answered all 25 questions.
- [ ] Reviewed command syntax.
- [ ] Completed the practical challenge.
- [ ] Checked the relevant laboratory notes.
- [ ] Recorded incorrect answers for revision.

**Next Quiz:** `Part_02_Directory_Enumeration/Quiz_02.md`

