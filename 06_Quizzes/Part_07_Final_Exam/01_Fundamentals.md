

# Gobuster Master Academy

# Part 07 — Final Exam

# 01 — Fundamentals

**Exam Type:** Comprehensive Section Assessment  
**Difficulty:** Intermediate  
**Coverage:** Labs 01–05  
**Questions:** 20  
**Total Points:** 100  
**Passing Score:** 70

---

## Exam Instructions

- Answer all questions.
- Each question is worth 5 points.
- Select one answer for multiple-choice questions.
- Read scenario-based questions carefully.
- Explain your reasoning where requested.
- Use the academy's controlled lab environment for practical tasks.
- Do not use unauthorized targets.

This assessment evaluates your understanding of Gobuster fundamentals, installation, configuration, wordlists, and basic execution.

---

# Section 1 — Gobuster Fundamentals

### Question 1

What is Gobuster primarily designed to do?

A. Exploit remote vulnerabilities automatically.  
B. Discover directories, files, DNS subdomains, virtual hosts, and other resources through supported enumeration modes.  
C. Perform unrestricted network port scanning.  
D. Crack password hashes.

### Question 2

Which statement best describes directory enumeration?

A. Searching for hidden or unlinked web paths using candidate names.  
B. Identifying operating system kernel vulnerabilities.  
C. Capturing network packets.  
D. Testing database passwords.

### Question 3

What is the role of a wordlist in Gobuster?

A. It stores discovered vulnerabilities.  
B. It provides candidate names or values to test during enumeration.  
C. It controls the target's firewall.  
D. It automatically authenticates users.

### Question 4

Which statement about Gobuster is correct?

A. Every discovered path represents a vulnerability.  
B. Gobuster is a content discovery and enumeration tool, not a complete vulnerability scanner.  
C. Gobuster can only enumerate DNS records.  
D. Gobuster does not require a target.

### Question 5

Why is authorization important before using Gobuster?

A. It improves wordlist quality.  
B. It ensures testing is performed within an approved scope.  
C. It guarantees HTTP 200 responses.  
D. It removes false positives.

---

# Section 2 — Installation and Environment

### Question 6

Which command is commonly used to verify that Gobuster is available?

A. `gobuster version`  
B. `gobuster install`  
C. `gobuster start`  
D. `gobuster enable`

### Question 7

Why should you verify the installed Gobuster version?

A. Different versions may have different features, flags, or behavior.  
B. The version determines whether a website is vulnerable.  
C. The version automatically selects a wordlist.  
D. Version checking disables errors.

### Question 8

What should you do if a command-line option shown in an online tutorial does not work?

A. Assume Gobuster is broken.  
B. Check the installed version's help output and supported options.  
C. Run the command repeatedly.  
D. Increase the thread count.

### Question 9

Which command displays Gobuster's available modes and general help?

A. `gobuster --help`  
B. `gobuster --remove`  
C. `gobuster --scan-all`  
D. `gobuster --repair`

### Question 10

Why should a training environment be isolated?

A. To make unauthorized scanning easier.  
B. To reduce unintended effects on external systems and keep exercises controlled.  
C. To eliminate the need for evidence.  
D. To bypass access controls.

---

# Section 3 — First Enumeration

### Question 11

Which Gobuster mode is used for directory and file enumeration?

A. `dns`  
B. `dir`  
C. `vhost`  
D. `tftp`

### Question 12

What is the purpose of the `-u` option in a typical directory enumeration command?

A. Specify the target URL.  
B. Specify the output filename.  
C. Specify the number of threads.  
D. Specify the HTTP status blacklist.

### Question 13

What is the purpose of the `-w` option?

A. Set the HTTP method.  
B. Specify the wordlist file.  
C. Set the user agent.  
D. Disable redirects.

### Question 14

What does the `-o` option commonly specify?

A. Output file path.  
B. Target operating system.  
C. HTTP response code.  
D. DNS resolver.

### Question 15

You execute a directory scan and receive several discovered paths.

What should you do next?

A. Assume all paths are sensitive.  
B. Manually verify relevant results and interpret their responses.  
C. Immediately report every path as a vulnerability.  
D. Delete the scan output.

---

# Section 4 — Wordlists and Global Options

### Question 16

What should you consider when selecting a wordlist?

A. Only its filename.  
B. Its relevance, size, quality, and suitability for the target.  
C. Whether it contains the largest possible number of entries.  
D. Whether it guarantees successful discovery.

### Question 17

What is the potential disadvantage of using an unnecessarily large wordlist?

A. It may increase execution time and generate unnecessary requests.  
B. It automatically disables HTTP.  
C. It guarantees false negatives.  
D. It prevents output from being saved.

### Question 18

What does the thread option control?

A. The number of concurrent workers used by the scan.  
B. The number of discovered directories.  
C. The number of wordlist files.  
D. The HTTP response length.

### Question 19

Why should thread counts be configured carefully?

A. Higher thread counts are always better.  
B. Excessive concurrency can increase resource usage and place unnecessary load on the target.  
C. Threads determine whether a result is vulnerable.  
D. Thread counts disable logging.

### Question 20 — Practical Scenario

You are authorized to enumerate a local training application:

`http://127.0.0.1:8000`

Your wordlist is:

`wordlists/common.txt`

You need to:

1. Verify Gobuster is installed.
2. Inspect the directory mode's help.
3. Verify the wordlist exists.
4. Run a basic directory enumeration.
5. Save the output to a file.
6. Explain why discovered paths require manual verification.

Write the commands you would use and explain the purpose of each command.

---

# Practical Assessment

Complete the following tasks in your authorized local lab.

## Task 1 — Environment Verification

- Verify the Gobuster installation.
- Record the installed version.
- Inspect the general help output.
- Inspect directory mode help.
- Confirm the selected wordlist exists.

## Task 2 — Basic Enumeration

- Identify the correct Gobuster mode.
- Construct a valid command.
- Use the local training application.
- Select an appropriate wordlist.
- Configure a conservative thread count.
- Save the scan output.

## Task 3 — Result Interpretation

For each discovered path:

- Record the HTTP status code.
- Record response size when available.
- Verify the path manually.
- Distinguish observed results from confirmed findings.
- Record false-positive candidates.
- Explain any limitations.

## Practical Scoring

| Evaluation Area | Points |
|---|---:|
| Environment verification | 15 |
| Correct command construction | 20 |
| Wordlist selection | 15 |
| Scan execution | 15 |
| Output preservation | 10 |
| Manual verification | 15 |
| Result interpretation | 10 |
| **Total** | **100** |

---

# Completion Checklist

- [ ] I understand Gobuster's purpose.
- [ ] I understand directory enumeration.
- [ ] I can explain how wordlists work.
- [ ] I can verify my Gobuster installation.
- [ ] I can inspect Gobuster help.
- [ ] I understand the `dir` mode.
- [ ] I understand `-u`, `-w`, and `-o`.
- [ ] I can select an appropriate wordlist.
- [ ] I understand thread configuration.
- [ ] I can execute a basic directory scan.
- [ ] I can preserve scan output.
- [ ] I can manually verify discovered paths.
- [ ] I can distinguish discovery from vulnerability confirmation.

**End of Part 07 — Fundamentals Assessment**

