

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 01 — Introduction to Gobuster Modes

---

## Course Information

**Course Number:** 01

**Module:** Part 01 — Introduction

**Difficulty:** Beginner

**Estimated Reading Time:** 20–25 minutes

**Prerequisites:**
- Basic Linux terminal knowledge.
- Basic networking concepts.
- Basic understanding of HTTP and DNS.
- Gobuster installed.

**Tool:** Gobuster

**Category:** Mode Fundamentals

---

# Table of Contents

1. Introduction to Gobuster Modes
2. What Is a Gobuster Mode?
3. Why Does Gobuster Use Different Modes?
4. Overview of Available Modes
5. Understanding the Seven Modes
6. How Modes Process Wordlists
7. Mode Selection Examples
8. Basic Command Structure
9. Practical Demonstrations
10. Common Misconceptions
11. Practical Exercises

---

# 1. Introduction to Gobuster Modes

Gobuster is a command-line enumeration tool written in Go.

It helps security professionals discover resources and identify potential entry points during authorized security assessments.

Gobuster supports several enumeration techniques through a mode-based architecture.

Instead of using one command for every discovery task, Gobuster provides dedicated modes for different purposes.

For example:

- Directory enumeration.
- DNS subdomain discovery.
- Virtual host discovery.
- Web application fuzzing.
- Cloud storage bucket enumeration.
- TFTP file enumeration.

Each mode has its own purpose, configuration options, and execution behavior.

Understanding these differences is essential before performing advanced enumeration.

---

# 2. What Is a Gobuster Mode?

A mode defines the type of enumeration Gobuster performs.

The mode determines:

- What kind of target is processed.
- How wordlist entries are used.
- What requests or queries are generated.
- How responses are interpreted.
- What information is returned.

For example:

```bash
gobuster dir -u http://127.0.0.1:8080 -w wordlist.txt
```

The `dir` argument selects directory enumeration mode.

Gobuster then uses the supplied wordlist to construct requests against the target web server.

Another example:

```bash
gobuster dns -do example.com -w subdomains.txt
```

The `dns` argument selects DNS enumeration mode.

Gobuster uses the wordlist to construct candidate subdomains and checks their DNS resolution.

Although both commands use wordlists, their underlying discovery objectives are different.

---

# 3. Why Does Gobuster Use Different Modes?

Different technologies require different enumeration methods.

A web server, DNS server, cloud storage service, and TFTP server do not process requests in the same way.

Using dedicated modes allows Gobuster to implement functionality appropriate to each target.

Consider these examples:

| Target | Discovery Objective | Appropriate Mode |
|---|---|---|
| Web server | Discover directories | `dir` |
| DNS domain | Discover subdomains | `dns` |
| Web server | Discover virtual hosts | `vhost` |
| Web application | Test custom inputs | `fuzz` |
| Amazon S3 | Enumerate bucket names | `s3` |
| Google Cloud Storage | Enumerate bucket names | `gcs` |
| TFTP server | Discover files | `tftp` |

The most important principle is:

**Choose the mode according to what you want to discover, not simply according to the target's hostname.**

---

# 4. Overview of Available Modes

Gobuster currently provides seven primary modes.

<text color="secondary" size="sm">Mode overview based on the official Gobuster repository.</text>

| Mode | Primary Purpose |
|---|---|
| `dir` | Directory and file enumeration |
| `dns` | DNS subdomain discovery |
| `vhost` | Virtual host discovery |
| `fuzz` | Custom input fuzzing |
| `s3` | Amazon S3 bucket enumeration |
| `gcs` | Google Cloud Storage bucket enumeration |
| `tftp` | TFTP file enumeration |

Each mode will receive dedicated lessons in this section.

---

# 5. Understanding the Seven Modes

## 5.1 Directory Mode — `dir`

<badge color="success">Web Enumeration</badge>

Directory mode discovers directories and files on web servers.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt
```

Gobuster takes entries from the wordlist and tests them as URL paths.

For example:

```text
admin
login
backup
uploads
dashboard
```

Potential requests include:

```text
http://127.0.0.1:8080/admin
http://127.0.0.1:8080/login
http://127.0.0.1:8080/backup
http://127.0.0.1:8080/uploads
http://127.0.0.1:8080/dashboard
```

Possible discoveries include:

- Administrative interfaces.
- Login pages.
- Application directories.
- Backup locations.
- Publicly accessible files.

Directory mode is the focus of Part 02.

## 5.2 DNS Mode — `dns`

<badge color="info">DNS Enumeration</badge>

DNS mode discovers potential subdomains by querying DNS.

Example:

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt
```

Example wordlist:

```text
www
dev
staging
api
mail
```

Gobuster constructs candidate names such as:

```text
www.example.com
dev.example.com
staging.example.com
api.example.com
mail.example.com
```

It then checks DNS resolution.

Possible discoveries include:

- Development subdomains.
- Staging environments.
- API hostnames.
- Mail-related hostnames.

A DNS result does not automatically mean that a web server is available at that hostname.

DNS mode is covered in Part 03.

## 5.3 Virtual Host Mode — `vhost`

<badge color="info">Web Server Enumeration</badge>

Virtual host mode identifies potential virtual hosts configured on a web server.

Example:

```bash
gobuster vhost \
  -u https://example.com \
  --append-domain \
  -w vhosts.txt
```

A web server can host multiple websites using the same IP address.

The server can return different content depending on the HTTP `Host` header.

Example:

```http
GET / HTTP/1.1
Host: dev.example.com
```

This is different from a DNS lookup.

A virtual host can be recognized by a web server even when the corresponding hostname is not independently discoverable through ordinary DNS resolution.

Virtual host enumeration is covered in Part 03.

## 5.4 Fuzz Mode — `fuzz`

<badge color="success">Input Testing</badge>

Fuzz mode replaces the special `FUZZ` keyword with entries from a wordlist.

Example:

```bash
gobuster fuzz \
  -u http://127.0.0.1:8080/search?category=FUZZ \
  -w values.txt
```

If the wordlist contains:

```text
books
music
games
movies
```

Gobuster tests different input values.

Potential requests include:

```text
/search?category=books
/search?category=music
/search?category=games
/search?category=movies
```

The `FUZZ` keyword can also be used in:

- URLs.
- HTTP headers.
- Request bodies.

Fuzz mode is covered in Part 04.

## 5.5 S3 Mode — `s3`

<badge color="discovery">Cloud Enumeration</badge>

S3 mode enumerates potential Amazon S3 bucket names.

Example:

```bash
gobuster s3 -w bucket-names.txt
```

A wordlist might contain:

```text
company-backups
company-assets
company-uploads
company-public
```

Gobuster checks candidate bucket names against Amazon S3.

Important distinction:

Discovering a bucket name does not automatically establish that its contents are publicly accessible or that the bucket contains sensitive information.

S3 enumeration is covered in Part 05.

## 5.6 GCS Mode — `gcs`

<badge color="discovery">Cloud Enumeration</badge>

GCS mode enumerates potential Google Cloud Storage bucket names.

Example:

```bash
gobuster gcs -w bucket-names.txt
```

Example candidate names:

```text
company-storage
company-backup
company-media
company-data
```

GCS mode is designed for Google Cloud Storage rather than Amazon S3.

Cloud bucket enumeration is covered in Part 05.

## 5.7 TFTP Mode — `tftp`

<badge color="warning">Network Service Enumeration</badge>

TFTP mode enumerates files on a TFTP server.

Example:

```bash
gobuster tftp \
  -s 127.0.0.1 \
  -w files.txt
```

TFTP stands for Trivial File Transfer Protocol.

It is a simple file transfer protocol commonly associated with network devices and specialized environments.

Gobuster can test candidate filenames against an authorized TFTP server.

TFTP enumeration is covered in Part 05.

---

# 6. How Modes Process Wordlists

Wordlists are central to many Gobuster modes.

However, each mode interprets entries differently.

Consider this wordlist:

```text
admin
dev
backup
api
```

Different modes use the same entries for different purposes.

| Mode | Example Interpretation |
|---|---|
| `dir` | URL paths |
| `dns` | Subdomain labels |
| `vhost` | Candidate virtual host names |
| `fuzz` | Replacement input values |
| `s3` | Candidate bucket names |
| `gcs` | Candidate bucket names |
| `tftp` | Candidate filenames |

This is why selecting the correct wordlist is important.

A directory wordlist is not automatically suitable for DNS enumeration.

Similarly, a list of subdomain names may not be useful for testing application parameters.

---

# 7. Mode Selection Examples

Consider the following scenarios.

## Scenario A: Hidden Application Directories

You have an authorized web application:

```text
http://127.0.0.1:8080
```

Your objective is to discover directories.

Correct mode:

```bash
gobuster dir
```

## Scenario B: Subdomain Discovery

You have authorization to enumerate:

```text
example.com
```

Your objective is to discover subdomains.

Correct mode:

```bash
gobuster dns
```

## Scenario C: Virtual Host Discovery

You want to identify alternative websites served by the same web server.

Correct mode:

```bash
gobuster vhost
```

## Scenario D: Parameter Input Testing

You want to replace a parameter value with entries from a wordlist.

Correct mode:

```bash
gobuster fuzz
```

## Scenario E: Cloud Bucket Enumeration

You want to enumerate potential Amazon S3 bucket names.

Correct mode:

```bash
gobuster s3
```

## Scenario F: TFTP File Discovery

You want to enumerate filenames on an authorized TFTP server.

Correct mode:

```bash
gobuster tftp
```

---

# 8. Basic Command Structure

Gobuster follows a mode-based command structure:

```bash
gobuster [mode] [options]
```

The main components are:

| Component | Description |
|---|---|
| `gobuster` | Executes the tool |
| `[mode]` | Selects the enumeration method |
| `[options]` | Configures the selected mode |

Example:

```bash
gobuster dir -u http://127.0.0.1:8080 -w wordlist.txt
```

Breakdown:

```text
gobuster
   |
   +-- dir
   |     |
   |     +-- -u http://127.0.0.1:8080
   |     |
   |     +-- -w wordlist.txt
```

The selected mode determines which options are available.

Not every flag is supported by every mode.

## 8.1 Display Available Modes

```bash
gobuster help
```

## 8.2 Display Mode-Specific Help

```bash
gobuster help dir
```

Alternative:

```bash
gobuster dir --help
```

## 8.3 Check Gobuster Version

```bash
gobuster version
```

Always check your installed version before relying on commands from external tutorials.

---

# 9. Practical Demonstrations

For this lesson, focus on identifying modes rather than performing extensive enumeration.

Use a local lab or an explicitly authorized environment.

## Demonstration 1: Inspect Available Modes

Run:

```bash
gobuster help
```

Identify:

- The available modes.
- Their command names.
- The general help option.

## Demonstration 2: Inspect Directory Mode

```bash
gobuster dir --help
```

Observe:

- Required target options.
- Wordlist configuration.
- Filtering options.
- Directory-specific flags.

## Demonstration 3: Inspect DNS Mode

```bash
gobuster dns --help
```

Observe how DNS configuration differs from directory mode.

## Demonstration 4: Inspect Fuzz Mode

```bash
gobuster fuzz --help
```

Look for the options used to configure URLs, headers, and request bodies.

## Demonstration 5: Compare Modes

Create this table in your notes:

| Mode | What Does It Discover? | Main Input |
|---|---|---|
| `dir` | | |
| `dns` | | |
| `vhost` | | |
| `fuzz` | | |
| `s3` | | |
| `gcs` | | |
| `tftp` | | |

Fill in the missing information without looking at the lesson.

---

# 10. Common Misconceptions

## Misconception 1: DNS and VHost Are the Same

They are different.

DNS mode checks DNS resolution for candidate hostnames.

VHost mode checks how a web server responds to different virtual host names.

## Misconception 2: Every Mode Uses Wordlists in the Same Way

Different modes interpret wordlist entries differently.

A filename, subdomain label, and parameter value are not interchangeable concepts.

## Misconception 3: A Discovered Resource Is Automatically Vulnerable

A discovery is not proof of a vulnerability.

Additional validation is required.

## Misconception 4: More Wordlist Entries Always Mean Better Results

Large wordlists can increase scan duration and produce irrelevant requests.

Choose wordlists according to the objective.

## Misconception 5: Every Mode Targets a Web Server

Not all modes perform ordinary HTTP directory enumeration.

DNS, cloud storage, and TFTP modes interact with different services and systems.

---

# 11. Practical Exercises

## Exercise 1: Identify the Modes

Match each objective with the correct Gobuster mode.

| Objective | Your Answer |
|---|---|
| Discover directories | ? |
| Discover DNS subdomains | ? |
| Discover virtual hosts | ? |
| Replace a URL parameter value | ? |
| Enumerate Amazon S3 bucket names | ? |
| Enumerate Google Cloud Storage bucket names | ? |
| Discover TFTP filenames | ? |

## Exercise 2: Understand Command Structure

Analyze:

```bash
gobuster dns -do example.com -w subdomains.txt
```

Answer:

1. Which program is being executed?
2. Which mode is selected?
3. What does `-do` represent?
4. What is the purpose of the wordlist?
5. What type of discovery is being performed?

## Exercise 3: DNS vs. VHost

Explain the difference between:

```bash
gobuster dns
```

and:

```bash
gobuster vhost
```

Include an example of a situation where each mode would be appropriate.

## Exercise 4: Understand Fuzz Mode

Analyze:

```bash
gobuster fuzz \
  -u http://127.0.0.1:8080/search?category=FUZZ \
  -w values.txt
```

Answer:

1. What does `FUZZ` represent?
2. What happens to each wordlist entry?
3. Can `FUZZ` be used outside the URL?
4. Which module covers these techniques?

## Exercise 5: Mode Selection Challenge

Choose the correct mode for each scenario.

**A.** You want to find hidden directories on a web application.

**B.** You want to discover candidate subdomains through DNS.

**C.** You want to test different HTTP header values.

**D.** You want to discover potential cloud storage bucket names on Amazon S3.

**E.** You want to identify virtual hosts on a web server.

**F.** You want to enumerate filenames on a TFTP server.

Explain each answer.

---

# Summary

In this lesson, you learned:

- What Gobuster modes are.
- Why Gobuster uses dedicated modes.
- The purpose of all seven primary modes.
- How wordlists are interpreted differently.
- How to select a mode based on the discovery objective.
- How Gobuster commands are structured.
- How to inspect mode-specific help.
- Why discovery results require validation.

---

# Final Key Takeaways

✓ Gobuster uses a mode-based architecture.

✓ Each mode performs a different enumeration task.

✓ `dir` discovers directories and files.

✓ `dns` discovers potential subdomains through DNS.

✓ `vhost` identifies potential virtual hosts.

✓ `fuzz` replaces the `FUZZ` keyword in supported request locations.

✓ `s3` and `gcs` enumerate potential cloud storage bucket names.

✓ `tftp` enumerates files on TFTP servers.

✓ Wordlists must match the selected enumeration objective.

✓ A discovery is not automatically a vulnerability.

---

# What's Next?

In the next lesson, we will explore how Gobuster's mode-based architecture works internally.

We will examine how the main application selects a mode, how mode-specific components are initialized, and how execution is organized.

**Next Lesson:** `02_Mode_Architecture.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Official Gobuster README — Available Modes](https://github.com/OJ/gobuster/blob/master/README.md)
- [Gobuster Main Application](https://github.com/OJ/gobuster/blob/master/main.go)
- [Gobuster Official Releases](https://github.com/OJ/gobuster/releases)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

