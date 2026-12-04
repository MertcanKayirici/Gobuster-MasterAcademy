

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 03 — Mode Selection

---

## Course Information

**Course Number:** 03

**Module:** Part 01 — Introduction

**Difficulty:** Beginner–Intermediate

**Estimated Reading Time:** 20–25 minutes

**Prerequisites:**
- Introduction to Gobuster Modes.
- Mode Architecture.
- Basic HTTP and DNS knowledge.

**Tool:** Gobuster

**Category:** Mode Selection and Decision Making

---

# Table of Contents

1. Introduction to Mode Selection
2. Why Mode Selection Matters
3. Understanding the Assessment Objective
4. Mode Selection Decision Process
5. Comparing Similar Modes
6. Selecting the Correct Wordlist
7. Understanding Target Requirements
8. Practical Mode Selection Scenarios
9. Common Selection Mistakes
10. Practical Exercises

---

# 1. Introduction to Mode Selection

Gobuster provides different modes for different enumeration objectives.

However, knowing the available modes is not enough.

A security professional must understand when and why to use each mode.

Selecting an inappropriate mode can result in:

- Irrelevant requests.
- Unnecessary network traffic.
- Incorrect assumptions.
- Incomplete enumeration.
- Wasted assessment time.

The goal of this lesson is to develop a systematic approach to selecting the correct mode.

---

# 2. Why Mode Selection Matters

Consider an authorized assessment involving a web application.

You have the following objectives:

1. Discover hidden directories.
2. Identify possible subdomains.
3. Find alternative virtual hosts.
4. Test parameter values.
5. Enumerate cloud storage buckets.

These objectives require different techniques.

| Objective | Correct Mode |
|---|---|
| Discover directories | `dir` |
| Discover subdomains | `dns` |
| Discover virtual hosts | `vhost` |
| Test input values | `fuzz` |
| Enumerate Amazon S3 buckets | `s3` |
| Enumerate Google Cloud Storage buckets | `gcs` |
| Enumerate TFTP filenames | `tftp` |

The selected mode should match the discovery objective.

**Remember:** A tool can have many capabilities, but an assessment should use only the capabilities relevant to its scope.

---

# 3. Understanding the Assessment Objective

Before selecting a mode, identify what you want to discover.

Ask these questions:

1. What is the target?
2. Which service or protocol is involved?
3. What information am I trying to discover?
4. What input format is required?
5. What kind of response or result should I expect?

## 3.1 Target Identification

First, identify the target type.

Examples:

| Target | Description |
|---|---|
| Web application | An HTTP or HTTPS application |
| Domain | A DNS name |
| Web server | A server that may host multiple websites |
| Cloud storage | A storage service |
| TFTP server | A server using the TFTP protocol |

## 3.2 Discovery Objective

Next, define the desired result.

Examples:

- A list of directories.
- Candidate subdomains.
- Potential virtual hosts.
- Responses to different input values.
- Candidate cloud bucket names.
- Candidate TFTP filenames.

## 3.3 Protocol Awareness

The protocol provides another important clue.

| Protocol or Service | Relevant Mode |
|---|---|
| HTTP/HTTPS paths | `dir` |
| DNS | `dns` |
| HTTP Host header | `vhost` |
| HTTP request fuzzing | `fuzz` |
| Amazon S3 | `s3` |
| Google Cloud Storage | `gcs` |
| TFTP | `tftp` |

Understanding the service helps eliminate unsuitable modes.

---

# 4. Mode Selection Decision Process

A simple decision process can help determine which mode to use.

```text
                 Start
                   |
                   v
          Define Discovery Goal
                   |
                   v
          Identify Target Type
                   |
          +--------+--------+
          |        |        |
          v        v        v
       Web App   Domain   Other Service
          |        |        |
          v        v        v
       What do   Discover  Identify
       you need? subdomains protocol
          |        |        |
     +----+----+   |    +---+---------+
     |         |   |    |             |
     v         v   v    v             v
   Paths   Input  DNS  Cloud        TFTP
     |      Tests       Storage
     v         |    |    |             |
    DIR       FUZZ DNS  S3/GCS        TFTP
```

This diagram is a simplified decision guide.

For web servers, virtual host enumeration is another option when the objective is to identify alternative hostnames served by the same server.

---

# 5. Comparing Similar Modes

Some Gobuster modes can appear similar because they may use the same target domain or wordlist format.

Understanding their differences is essential.

## 5.1 Directory Mode vs. DNS Mode

**Directory mode:**

```bash
gobuster dir \
  -u http://example.com \
  -w directories.txt
```

Purpose:

Discover paths on a web server.

Example candidates:

```text
/admin
/login
/backup
/uploads
```

**DNS mode:**

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt
```

Purpose:

Discover candidate subdomains through DNS queries.

Example candidates:

```text
admin.example.com
dev.example.com
api.example.com
```

Key difference:

Directory mode tests URL paths. DNS mode tests candidate DNS names.

## 5.2 DNS Mode vs. VHost Mode

These two modes are particularly important to distinguish.

**DNS mode:**

Checks whether candidate names resolve through DNS.

**VHost mode:**

Tests whether a web server responds differently when different hostnames are supplied.

Example HTTP request:

```http
GET / HTTP/1.1
Host: dev.example.com
```

A virtual host may be configured on a web server even when ordinary DNS discovery does not identify the hostname.

Therefore, DNS and VHost enumeration are complementary techniques rather than interchangeable operations.

## 5.3 Directory Mode vs. Fuzz Mode

**Directory mode** tests candidate paths.

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w paths.txt
```

**Fuzz mode** replaces the `FUZZ` marker with candidate values.

```bash
gobuster fuzz \
  -u http://127.0.0.1:8080/search?category=FUZZ \
  -w values.txt
```

Directory mode focuses on path discovery.

Fuzz mode provides more flexible input testing across supported request locations.

## 5.4 S3 vs. GCS

Both modes focus on cloud storage bucket enumeration.

| Feature | S3 | GCS |
|---|---|---|
| Cloud provider | Amazon Web Services | Google Cloud |
| Service | Amazon S3 | Google Cloud Storage |
| Gobuster mode | `s3` | `gcs` |
| Main objective | Candidate bucket discovery | Candidate bucket discovery |

Use the mode appropriate to the cloud storage provider.

---

# 6. Selecting the Correct Wordlist

Mode selection and wordlist selection are closely connected.

A correct mode with an inappropriate wordlist can still produce poor results.

## 6.1 Directory Wordlists

Useful for discovering:

- Administrative paths.
- Application directories.
- Backup locations.
- Common files.
- Upload directories.

Example filename:

```text
directory-list.txt
```

## 6.2 DNS Wordlists

Useful for discovering:

- Development subdomains.
- Staging environments.
- API hostnames.
- Mail-related hostnames.
- Common infrastructure names.

Example filename:

```text
subdomains.txt
```

## 6.3 Virtual Host Wordlists

Useful for generating candidate virtual host names.

Example filename:

```text
vhosts.txt
```

## 6.4 Fuzzing Wordlists

These depend on the input being tested.

Examples:

| Input Type | Example Wordlist |
|---|---|
| Categories | `categories.txt` |
| Usernames | `usernames.txt` |
| Parameter values | `values.txt` |
| File extensions | `extensions.txt` |

## 6.5 Cloud Storage Wordlists

Useful for testing candidate bucket names.

Example:

```text
bucket-names.txt
```

## 6.6 TFTP Wordlists

Useful for testing candidate filenames.

Example:

```text
tftp-files.txt
```

## 6.7 Wordlist Selection Principles

Consider:

- Target technology.
- Assessment scope.
- Expected naming conventions.
- Wordlist size.
- Available time.
- Potential impact on the target.

Do not automatically use the largest available wordlist.

A smaller, relevant wordlist can be more useful than a massive, unfocused one.

---

# 7. Understanding Target Requirements

Each mode expects different target information.

| Mode | Important Target Information |
|---|---|
| `dir` | Base URL |
| `dns` | Target domain |
| `vhost` | Web server URL |
| `fuzz` | Request template containing `FUZZ` |
| `s3` | Candidate bucket names and S3 context |
| `gcs` | Candidate bucket names and GCS context |
| `tftp` | TFTP server address |

Examples:

**Directory mode:**

```bash
gobuster dir -u http://127.0.0.1:8080 -w paths.txt
```

**DNS mode:**

```bash
gobuster dns -do example.com -w subdomains.txt
```

**VHost mode:**

```bash
gobuster vhost -u http://127.0.0.1:8080 -w vhosts.txt
```

**Fuzz mode:**

```bash
gobuster fuzz -u http://127.0.0.1:8080/search?item=FUZZ -w values.txt
```

The examples illustrate the different target requirements. Use them only within an authorized environment.

---

# 8. Practical Mode Selection Scenarios

## Scenario A: Hidden Directories

You are assessing a local web application.

Target:

```text
http://127.0.0.1:8080
```

Objective:

Discover hidden application paths.

Correct mode:

```bash
gobuster dir
```

Reason:

The discovery objective involves URL paths.

## Scenario B: Development Subdomains

You have authorization to assess a domain.

Target:

```text
example.com
```

Objective:

Identify candidate development subdomains.

Correct mode:

```bash
gobuster dns
```

Reason:

The objective involves DNS name resolution.

## Scenario C: Multiple Websites on One Server

You suspect that a web server hosts multiple virtual websites.

Objective:

Identify candidate virtual host names.

Correct mode:

```bash
gobuster vhost
```

Reason:

The objective involves HTTP virtual host behavior.

## Scenario D: Search Parameter Testing

You have a test application with a search parameter.

Objective:

Test different values.

Correct mode:

```bash
gobuster fuzz
```

Reason:

The objective involves replacing a request input with candidate values.

## Scenario E: Cloud Storage Discovery

You are assessing an authorized AWS environment.

Objective:

Enumerate candidate S3 bucket names.

Correct mode:

```bash
gobuster s3
```

For a Google Cloud Storage assessment, use:

```bash
gobuster gcs
```

Reason:

The modes are designed for different cloud storage services.

## Scenario F: TFTP File Discovery

You have access to an authorized TFTP lab.

Objective:

Identify candidate files.

Correct mode:

```bash
gobuster tftp
```

Reason:

The objective involves TFTP file enumeration.

---

# 9. Common Selection Mistakes

## Mistake 1: Using DNS Mode to Discover Directories

DNS mode does not perform ordinary URL path enumeration.

Use `dir` for directories and files.

## Mistake 2: Confusing DNS and VHost Enumeration

DNS resolution and HTTP virtual host behavior are different.

Choose based on what you want to verify.

## Mistake 3: Using Directory Mode for Parameter Fuzzing

Directory mode is designed for path enumeration.

Use `fuzz` when your objective is to replace the `FUZZ` marker in a request.

## Mistake 4: Ignoring the Target Protocol

Different modes interact with different services.

Confirm that your target supports the protocol required by the selected mode.

## Mistake 5: Using an Unrelated Wordlist

A wordlist should match the discovery objective.

For example, a list of directory names is not automatically a good DNS subdomain list.

## Mistake 6: Treating Every Finding as a Vulnerability

Enumeration identifies potential resources.

Further investigation is required to establish security impact.

---

# 10. Practical Exercises

## Exercise 1: Select the Correct Mode

Choose the appropriate mode for each objective.

| Objective | Your Answer |
|---|---|
| Discover hidden web directories | ? |
| Identify candidate DNS subdomains | ? |
| Identify virtual hosts | ? |
| Test different URL parameter values | ? |
| Enumerate Amazon S3 buckets | ? |
| Enumerate Google Cloud Storage buckets | ? |
| Discover TFTP filenames | ? |

## Exercise 2: Explain Your Decision

For each answer in Exercise 1, explain:

1. What is the target?
2. What is the discovery objective?
3. Which protocol or service is involved?
4. Why is the selected mode appropriate?

## Exercise 3: Compare DNS and VHost

A web server is configured to respond differently to different hostnames.

Explain:

1. What DNS enumeration checks.
2. What VHost enumeration checks.
3. Why the two techniques can produce different findings.
4. When you would use both techniques in an authorized assessment.

## Exercise 4: Wordlist Selection

Choose a suitable wordlist for each task.

| Task | Suitable Wordlist |
|---|---|
| Directory discovery | ? |
| Subdomain discovery | ? |
| Virtual host discovery | ? |
| Parameter fuzzing | ? |
| Cloud bucket enumeration | ? |
| TFTP filename enumeration | ? |

Explain why each wordlist is appropriate.

## Exercise 5: Assessment Planning

You are given the following authorized lab environment:

```text
Web Application:
http://127.0.0.1:8080

DNS Lab Domain:
example.com

Cloud Storage:
Amazon S3 test environment

TFTP Server:
127.0.0.1
```

Create a simple assessment plan.

Your plan should include:

1. Discovery objective.
2. Selected Gobuster mode.
3. Required target information.
4. Appropriate wordlist category.
5. Expected discovery result.

Do not perform scans against systems outside your authorized scope.

---

# Summary

In this lesson, you learned how to select the correct Gobuster mode based on the assessment objective.

You explored the differences between directory enumeration, DNS discovery, virtual host enumeration, fuzzing, cloud storage enumeration, and TFTP file enumeration.

You also learned why target identification, protocol awareness, and wordlist selection are important.

---

# Final Key Takeaways

✓ Always define the discovery objective before selecting a mode.

✓ Identify the target type and relevant protocol.

✓ Use `dir` for web paths and files.

✓ Use `dns` for candidate DNS subdomains.

✓ Use `vhost` for virtual host discovery.

✓ Use `fuzz` for flexible request input testing.

✓ Use `s3` and `gcs` for their respective cloud storage services.

✓ Use `tftp` for TFTP file enumeration.

✓ Select wordlists according to the target and objective.

✓ Validate discoveries before drawing security conclusions.

---

# What's Next?

In the next lesson, we will bring the concepts together and build a practical decision-making framework.

You will learn how to choose the right mode in different assessment situations and avoid common enumeration mistakes.

**Next Lesson:** `04_Choosing_the_Right_Mode.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster Official README](https://github.com/OJ/gobuster/blob/master/README.md)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP Web Security Testing Framework](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

