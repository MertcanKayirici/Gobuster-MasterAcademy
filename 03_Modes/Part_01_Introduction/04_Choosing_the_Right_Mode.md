

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 04 — Choosing the Right Mode

---

## Course Information

**Course Number:** 04

**Module:** Part 01 — Introduction

**Difficulty:** Intermediate

**Estimated Reading Time:** 25–30 minutes

**Prerequisites:**
- Introduction to Gobuster Modes.
- Mode Architecture.
- Mode Selection.
- Basic HTTP, DNS, and networking knowledge.

**Tool:** Gobuster

**Category:** Practical Mode Selection

---

# Table of Contents

1. Introduction
2. The Importance of a Clear Enumeration Objective
3. The Five-Step Mode Selection Framework
4. Choosing a Mode Based on the Target
5. Choosing a Mode Based on the Expected Result
6. Combining Gobuster Modes
7. Building an Enumeration Workflow
8. Practical Assessment Scenarios
9. Decision Matrix
10. Common Mistakes
11. Practical Exercises
12. Knowledge Check

---

# 1. Introduction

Gobuster provides multiple modes for discovering resources across different services.

Knowing the available modes is only the first step.

A professional security assessment requires selecting the appropriate technique based on:

- The target environment.
- The assessment scope.
- The discovery objective.
- The protocol being tested.
- The expected result.
- Available resources and time.

For example, discovering a hidden directory and discovering a DNS subdomain are two different tasks.

Although both can involve wordlists, they require different enumeration techniques.

This lesson introduces a practical framework for making those decisions.

---

# 2. The Importance of a Clear Enumeration Objective

Before executing Gobuster, define exactly what you want to discover.

Consider the following objectives:

| Objective | Discovery Target |
|---|---|
| Find hidden application paths | URL paths |
| Discover subdomains | DNS names |
| Identify alternative websites | Virtual hosts |
| Test request input values | HTTP request parameters |
| Discover potential cloud buckets | Cloud storage names |
| Identify files on a network service | TFTP filenames |

Each objective suggests a different Gobuster mode.

## 2.1 Poorly Defined Objective

Example:

```text
I want to scan example.com.
```

This is not a sufficiently clear objective.

It does not explain what information should be discovered.

## 2.2 Well-Defined Objective

Example:

```text
I want to discover potential directories and files
on an authorized web application.
```

This objective points toward directory enumeration.

Another example:

```text
I want to identify candidate subdomains of a domain
that is included in my assessment scope.
```

This objective points toward DNS enumeration.

The more precise the objective, the easier it becomes to select the appropriate technique.

---

# 3. The Five-Step Mode Selection Framework

Use the following framework before starting an enumeration task.

## Step 1 — Identify the Target

Determine what you are assessing.

Examples:

- Web application.
- Domain name.
- Web server.
- Cloud storage service.
- TFTP server.

## Step 2 — Identify the Protocol or Service

Determine how the target is accessed.

Examples:

- HTTP/HTTPS.
- DNS.
- Amazon S3.
- Google Cloud Storage.
- TFTP.

## Step 3 — Define the Discovery Objective

Ask what you want to find.

Examples:

- Directories.
- Subdomains.
- Virtual hosts.
- Request input behavior.
- Cloud bucket names.
- TFTP filenames.

## Step 4 — Select the Mode

Match the objective with the appropriate Gobuster mode.

## Step 5 — Validate the Configuration

Inspect the selected mode's help output and verify:

- Target parameters.
- Wordlist path.
- Required options.
- Optional configuration.
- Expected output.

Example:

```bash
gobuster dir --help
```

This step is important because available flags and their behavior can differ between modes and Gobuster versions.

---

# 4. Choosing a Mode Based on the Target

The target provides useful information about which mode may be appropriate.

## 4.1 Web Application

Example:

```text
http://127.0.0.1:8080
```

Possible objectives:

| Objective | Mode |
|---|---|
| Discover directories | `dir` |
| Discover files | `dir` |
| Test parameter values | `fuzz` |
| Discover virtual hosts | `vhost` |

A single web application can require multiple techniques depending on the assessment objective.

## 4.2 Domain Name

Example:

```text
example.com
```

Possible objective:

Discover candidate subdomains.

Appropriate mode:

```bash
gobuster dns -do example.com -w subdomains.txt
```

DNS enumeration focuses on candidate DNS names rather than application URL paths.

## 4.3 Cloud Storage

When the target involves cloud storage, identify the provider first.

| Provider | Gobuster Mode |
|---|---|
| Amazon Web Services | `s3` |
| Google Cloud | `gcs` |

These modes have different provider-specific behavior.

Do not assume that a bucket discovered through enumeration is publicly readable.

## 4.4 TFTP Server

Example:

```text
127.0.0.1
```

If the objective is to discover candidate filenames on an authorized TFTP server, use:

```bash
gobuster tftp
```

TFTP enumeration is not ordinary web directory enumeration.

---

# 5. Choosing a Mode Based on the Expected Result

Sometimes the target is known, but the discovery objective is unclear.

In this situation, begin with the expected result.

| Expected Result | Mode |
|---|---|
| `/admin`, `/login`, `/backup` | `dir` |
| `dev.example.com`, `api.example.com` | `dns` |
| Alternative HTTP host responses | `vhost` |
| Responses to different input values | `fuzz` |
| Potential Amazon S3 bucket names | `s3` |
| Potential Google Cloud Storage bucket names | `gcs` |
| Candidate TFTP filenames | `tftp` |

This approach is useful when planning an assessment from a list of requirements.

---

# 6. Combining Gobuster Modes

A complete assessment may require more than one mode.

The important point is that each mode should serve a specific purpose.

Consider an authorized web application assessment.

You have the following objectives:

1. Discover candidate subdomains.
2. Discover hidden directories.
3. Identify virtual hosts.
4. Test application input values.

A possible workflow:

```text
             Authorized Assessment
                      |
                      v
             Define Scope and Goals
                      |
                      v
                DNS Discovery
                      |
                      v
               gobuster dns
                      |
                      v
             Identify Web Targets
                      |
                      v
            Directory Enumeration
                      |
                      v
               gobuster dir
                      |
                      v
             Virtual Host Testing
                      |
                      v
               gobuster vhost
                      |
                      v
               Input Testing
                      |
                      v
               gobuster fuzz
```

This is an illustrative workflow, not a mandatory order.

The actual sequence should follow the assessment scope and available evidence.

## 6.1 Why Combine Modes?

Combining appropriate techniques can provide a broader understanding of an environment.

For example:

- DNS enumeration may identify candidate hostnames.
- Directory enumeration may identify application paths.
- Virtual host enumeration may identify alternative websites.
- Fuzzing may help examine how an application handles different inputs.

## 6.2 Avoid Unnecessary Enumeration

Using every available mode is not automatically a good strategy.

Before running another mode, ask:

- Is this technique relevant?
- Is the target in scope?
- Is the required service available?
- Will the result answer a specific question?
- Can the activity affect service availability?

A focused assessment is generally more useful than an uncontrolled scan.

---

# 7. Building an Enumeration Workflow

A structured workflow makes enumeration easier to reproduce and analyze.

## 7.1 Define Scope

Document:

- Authorized targets.
- Excluded systems.
- Permitted testing methods.
- Time restrictions.
- Rate limitations.
- Contact and reporting procedures.

## 7.2 Identify the Objective

Example:

```text
Objective:
Discover application directories on a local test server.
```

## 7.3 Select the Mode

```text
Selected Mode:
dir
```

## 7.4 Select the Wordlist

```text
Wordlist:
directories.txt
```

The wordlist should contain relevant candidate directory and file names.

## 7.5 Review Configuration

```bash
gobuster dir --help
```

Verify the available options before execution.

## 7.6 Execute the Enumeration

Example against a local lab:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -t 5
```

## 7.7 Analyze Results

Do not treat every result as a confirmed security issue.

Investigate:

- HTTP status codes.
- Redirect behavior.
- Response lengths.
- Authentication requirements.
- Whether the resource is actually accessible.

## 7.8 Document Findings

Record:

- Target.
- Selected mode.
- Wordlist.
- Relevant configuration.
- Execution date.
- Findings.
- Limitations.
- Follow-up actions.

---

# 8. Practical Assessment Scenarios

## Scenario A — Web Application Discovery

**Target:**

```text
http://127.0.0.1:8080
```

**Objective:**

Find hidden directories.

**Mode:**

```text
dir
```

**Example:**

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt
```

**Expected Result:**

Potential URL paths and files.

## Scenario B — DNS Discovery

**Target:**

```text
example.com
```

**Objective:**

Discover candidate subdomains.

**Mode:**

```text
dns
```

**Example:**

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt
```

**Expected Result:**

Candidate names that resolve through DNS.

## Scenario C — Virtual Host Discovery

**Target:**

```text
http://127.0.0.1:8080
```

**Objective:**

Identify alternative virtual hosts.

**Mode:**

```text
vhost
```

**Example:**

```bash
gobuster vhost \
  -u http://127.0.0.1:8080 \
  -w vhosts.txt
```

**Expected Result:**

Potential virtual host responses.

## Scenario D — Request Fuzzing

**Target:**

```text
http://127.0.0.1:8080/search
```

**Objective:**

Test different values in a search parameter.

**Mode:**

```text
fuzz
```

**Example:**

```bash
gobuster fuzz \
  -u 'http://127.0.0.1:8080/search?category=FUZZ' \
  -w categories.txt
```

**Expected Result:**

Responses generated from different candidate input values.

## Scenario E — Amazon S3 Enumeration

**Objective:**

Enumerate candidate bucket names in an authorized assessment.

**Mode:**

```text
s3
```

**Expected Result:**

Potential S3 bucket information.

## Scenario F — Google Cloud Storage Enumeration

**Objective:**

Enumerate candidate bucket names in an authorized assessment.

**Mode:**

```text
gcs
```

**Expected Result:**

Potential GCS bucket information.

## Scenario G — TFTP Enumeration

**Objective:**

Discover candidate filenames on an authorized TFTP server.

**Mode:**

```text
tftp
```

**Expected Result:**

Potential filenames available through the TFTP service.

---

# 9. Decision Matrix

Use this matrix as a quick reference when planning an assessment.

| Question | Recommended Mode |
|---|---|
| Am I looking for directories or files on a web server? | `dir` |
| Am I looking for candidate DNS subdomains? | `dns` |
| Am I testing alternative HTTP hostnames? | `vhost` |
| Am I replacing custom request input values? | `fuzz` |
| Am I checking candidate Amazon S3 buckets? | `s3` |
| Am I checking candidate Google Cloud Storage buckets? | `gcs` |
| Am I testing candidate filenames on TFTP? | `tftp` |

## Quick Decision Rules

- URL paths → `dir`
- DNS names → `dns`
- HTTP virtual hosts → `vhost`
- Request input values → `fuzz`
- Amazon S3 buckets → `s3`
- Google Cloud Storage buckets → `gcs`
- TFTP filenames → `tftp`

---

# 10. Common Mistakes

## Mistake 1: Starting Without an Objective

A scan should answer a specific question.

Avoid running commands without understanding what you want to discover.

## Mistake 2: Selecting a Mode Based Only on the Target URL

A URL does not automatically mean directory enumeration is the correct technique.

The objective determines the mode.

## Mistake 3: Using DNS and VHost Interchangeably

DNS resolution and HTTP virtual host behavior are different.

Understand what each technique verifies.

## Mistake 4: Using Every Mode Automatically

Not every assessment requires every Gobuster mode.

Use only techniques that are relevant and authorized.

## Mistake 5: Ignoring Wordlist Quality

An unsuitable wordlist can reduce the usefulness of an otherwise correctly configured scan.

## Mistake 6: Ignoring Service Limitations

A mode cannot discover information that the target service does not expose or that the technique cannot test.

## Mistake 7: Treating Enumeration as Vulnerability Confirmation

A discovered path, hostname, or bucket is a lead for investigation, not automatic proof of a security vulnerability.

---

# 11. Practical Exercises

## Exercise 1 — Mode Selection

Choose the correct mode.

| Situation | Your Answer |
|---|---|
| Find `/admin` on a web server | ? |
| Discover `dev.example.com` through DNS | ? |
| Test `Host: staging.example.com` behavior | ? |
| Replace a `FUZZ` marker in a URL | ? |
| Enumerate candidate Amazon S3 bucket names | ? |
| Enumerate candidate Google Cloud Storage bucket names | ? |
| Discover candidate filenames on a TFTP server | ? |

## Exercise 2 — Explain Your Reasoning

For each situation, explain:

1. What is the discovery objective?
2. What service or protocol is involved?
3. Why is the selected mode appropriate?
4. What kind of result should be expected?

## Exercise 3 — Build a Workflow

You have an authorized local environment:

```text
Web Application:
http://127.0.0.1:8080

DNS Lab:
example.com

TFTP Server:
127.0.0.1
```

Create a workflow containing:

- Target identification.
- Discovery objectives.
- Selected Gobuster modes.
- Wordlist categories.
- Expected results.
- Validation steps.

## Exercise 4 — Identify the Mistake

A tester wants to discover hidden web directories but runs:

```bash
gobuster dns -do example.com -w directories.txt
```

Explain:

1. What is the tester trying to discover?
2. Which mode should be selected?
3. Why is the current command unsuitable?
4. What type of wordlist would be more appropriate?

## Exercise 5 — Assessment Planning

You have authorization to assess a web application hosted on a server that may contain multiple virtual hosts.

Prepare a plan to investigate:

1. Application directories.
2. Candidate virtual hosts.
3. Search parameter behavior.

For each objective, identify the mode and explain the expected output.

---

# 12. Knowledge Check

Answer these questions without looking at the previous lessons.

1. What is the primary purpose of Gobuster mode selection?
2. Which mode is used for directory enumeration?
3. What is the difference between DNS and VHost enumeration?
4. When should you use Fuzz mode?
5. Which mode is designed for Amazon S3?
6. Which mode is designed for Google Cloud Storage?
7. Which mode is used for TFTP filename enumeration?
8. Why should wordlists match the selected mode?
9. Why is it unnecessary to use every Gobuster mode in every assessment?
10. What should happen after an enumeration finding is discovered?

---

# Summary

In this lesson, you learned how to select the appropriate Gobuster mode using a structured decision-making framework.

You explored how to evaluate targets, protocols, discovery objectives, wordlists, and expected results.

You also learned how multiple modes can complement each other in a controlled security assessment.

---

# Final Key Takeaways

✓ Define the discovery objective before executing Gobuster.

✓ Identify the target and its relevant protocol.

✓ Select the mode based on the expected result.

✓ Use appropriate wordlists for each enumeration objective.

✓ Combine modes only when they serve a clear purpose.

✓ Validate configuration before execution.

✓ Respect assessment scope and operational restrictions.

✓ Treat discoveries as investigation leads, not automatic vulnerabilities.

---

# What's Next?

Part 01 — Introduction is now complete.

We will move into Part 02 — Directory Enumeration.

In the next lesson, we will examine Directory Mode in detail, including how it works, what it discovers, and how it fits into web application security assessments.

**Next Lesson:** `05_Directory_Mode.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster Official README](https://github.com/OJ/gobuster/blob/master/README.md)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP Testing Guide — Information Gathering](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/01-Information_Gathering/)
- [SecLists Wordlists](https://github.com/danielmiessler/SecLists)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

