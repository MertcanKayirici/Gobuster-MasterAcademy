

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 30 — Multi-Mode Enumeration

---

## Lab Information

**Lab Number:** 30  
**Category:** Multi-Mode Enumeration and Assessment Workflow  
**Difficulty:** Advanced  
**Estimated Duration:** 150–180 Minutes  
**Tool:** Gobuster  
**Modes:** Directory, DNS, VHost, Fuzz, S3, GCS, TFTP  
**Lab Type:** Integrated Practical Assessment

---

# Table of Contents

1. Lab Objective
2. Understanding Multi-Mode Enumeration
3. Gobuster Mode Selection
4. Assessment Planning
5. Prepare the Lab Environment
6. Directory Enumeration
7. DNS Enumeration
8. Virtual Host Enumeration
9. Fuzz Mode Enumeration
10. Cloud Storage Enumeration
11. TFTP Enumeration
12. Correlating Results
13. False Positive Management
14. Automation and Result Organization
15. Troubleshooting
16. Final Assessment Scenario
17. Knowledge Questions
18. Completion Criteria

---

# 1. Lab Objective

The objective of this lab is to combine multiple Gobuster modes into one structured assessment workflow.

In previous laboratories, each mode was studied individually. In this lab, you will learn how to select the appropriate mode based on the target and the assessment objective.

By the end of this lab, you should be able to:

- Explain the purpose of each Gobuster mode.
- Select an appropriate mode for a given discovery task.
- Perform directory enumeration.
- Perform DNS enumeration in a controlled environment.
- Understand virtual host discovery.
- Perform URL and parameter fuzzing.
- Understand cloud storage enumeration.
- Understand TFTP enumeration.
- Organize results from multiple scans.
- Correlate findings across different modes.
- Identify false positives.
- Produce a consolidated assessment report.

This laboratory uses local services, explicitly authorized targets, and controlled training environments.

---

# 2. Understanding Multi-Mode Enumeration

Gobuster is a multi-purpose enumeration tool.

Different modes address different discovery objectives.

A single application assessment may require several types of enumeration.

For example:

```text
                  Web Application
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
     Directories       DNS Names      Virtual Hosts
          |              |              |
          v              v              v
       dir mode       dns mode        vhost mode
          |
          v
      URL Fuzzing
          |
          v
       fuzz mode
```

Other environments may require cloud storage or TFTP enumeration.

## 2.1 Why Multiple Modes Matter

Consider a fictional organization with:

- A public website.
- Several internal applications.
- Multiple hostnames.
- API endpoints.
- Cloud storage.
- A legacy TFTP service.

Directory enumeration alone cannot identify every relevant resource.

Different discovery methods provide different information.

## 2.2 Discovery vs Verification

These are separate activities.

**Discovery:**

A tool identifies a possible resource.

**Verification:**

A tester manually confirms that the resource exists and behaves as reported.

A Gobuster result should be treated as a candidate until it has been verified.

---

# 3. Gobuster Mode Selection

## 3.1 Mode Reference

| Mode | Primary Objective | Example Target |
|---|---|---|
| `dir` | Directory and file discovery | Web application |
| `dns` | DNS subdomain discovery | Authorized DNS domain |
| `vhost` | Virtual host discovery | Web server |
| `fuzz` | URL and request component fuzzing | Controlled endpoint |
| `s3` | S3 bucket enumeration | Authorized bucket assessment |
| `gcs` | Google Cloud Storage bucket enumeration | Authorized storage assessment |
| `tftp` | TFTP file discovery | Authorized TFTP server |

## 3.2 Important Distinctions

| Question | Appropriate Mode |
|---|---|
| Which directories exist? | `dir` |
| Which DNS names may exist? | `dns` |
| Which hostnames may be served by a web server? | `vhost` |
| Which URL component may be accepted? | `fuzz` |
| Which bucket names may be accessible? | `s3` or `gcs` |
| Which files may be exposed through TFTP? | `tftp` |

Do not choose a mode simply because it is available.

Choose it because it answers a specific assessment question.

## 3.3 Check Your Installed Version

Run:

```bash
gobuster version
```

Review the available modes:

```bash
gobuster --help
```

Inspect mode-specific options:

```bash
gobuster dir --help
gobuster dns --help
gobuster vhost --help
gobuster fuzz --help
gobuster s3 --help
gobuster gcs --help
gobuster tftp --help
```

Gobuster options can vary between releases. Always use the help output from your installed version.

---

# 4. Assessment Planning

Before running multiple scans, define the scope.

## 4.1 Example Assessment Scope

The following is a fictional training scope:

```text
Assessment Name: Multi-Mode Training Assessment

Web Application:
http://127.0.0.1:8000

DNS Domain:
lab.example.test

Cloud Storage:
Explicitly approved training bucket names only

TFTP:
Local training server only

Restrictions:
- No production systems
- No third-party infrastructure
- No credential attacks
- No destructive requests
- No access outside the approved scope
```

The example DNS domain is reserved for documentation and training. It is not a real target.

## 4.2 Build an Assessment Plan

Create:

```text
~/Gobuster-Lab/Reports/multi-mode/assessment-plan.md
```

Use:

```markdown
# Multi-Mode Assessment Plan

## Scope

- Assessment Name:
- Authorized Targets:
- Start Date:
- End Date:

## Discovery Objectives

- Directory Enumeration:
- DNS Enumeration:
- Virtual Host Enumeration:
- URL Fuzzing:
- Cloud Storage:
- TFTP:

## Wordlists

- Directory Wordlist:
- DNS Wordlist:
- VHost Wordlist:
- Fuzz Wordlist:

## Restrictions

- Approved IP Addresses:
- Approved Domains:
- Approved Services:
- Excluded Systems:

## Reporting

- Output Directory:
- Evidence Location:
- Final Report:
```

A clearly defined scope prevents accidental scanning of unrelated systems.

---

# 5. Prepare the Lab Environment

## 5.1 Create the Directory Structure

Run:

```bash
mkdir -p ~/Gobuster-Lab/Targets/multi-mode
mkdir -p ~/Gobuster-Lab/Wordlists/multi-mode
mkdir -p ~/Gobuster-Lab/Results/multi-mode/dir
mkdir -p ~/Gobuster-Lab/Results/multi-mode/dns
mkdir -p ~/Gobuster-Lab/Results/multi-mode/vhost
mkdir -p ~/Gobuster-Lab/Results/multi-mode/fuzz
mkdir -p ~/Gobuster-Lab/Results/multi-mode/cloud
mkdir -p ~/Gobuster-Lab/Results/multi-mode/tftp
mkdir -p ~/Gobuster-Lab/Reports/multi-mode
```

## 5.2 Verify Gobuster

Run:

```bash
gobuster version
```

Confirm that the required modes are available:

```bash
gobuster --help
```

## 5.3 Prepare a General Wordlist

Create:

```text
multi-mode-paths.txt
```

Add:

```text
admin
dashboard
login
api
api/v1
health
status
docs
documentation
backup
config
reports
uploads
static
assets
robots.txt
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/multi-mode/multi-mode-paths.txt
```

## 5.4 Verify the Wordlist

Run:

```bash
wc -l ~/Gobuster-Lab/Wordlists/multi-mode/multi-mode-paths.txt
```

Inspect:

```bash
cat ~/Gobuster-Lab/Wordlists/multi-mode/multi-mode-paths.txt
```

---

# 6. Directory Enumeration

Directory Mode discovers paths on a web application.

## 6.1 Select the Target

Use the local training application from the previous laboratories:

```text
http://127.0.0.1:8000
```

Verify it:

```bash
curl -i http://127.0.0.1:8000/
```

If the training application is not running, start it before continuing.

## 6.2 Run Directory Enumeration

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/multi-mode/multi-mode-paths.txt
```

## 6.3 Save the Results

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/multi-mode/multi-mode-paths.txt \
  -o ~/Gobuster-Lab/Results/multi-mode/dir/directory-results.txt
```

## 6.4 Analyze the Results

Record:

- Discovered paths.
- HTTP status codes.
- Response lengths.
- Redirects.
- Errors.
- Manually verified resources.

## 6.5 Manual Verification

For each interesting result:

```bash
curl -i http://127.0.0.1:8000/dashboard
```

Replace the path with a discovered candidate.

Do not classify a path as a vulnerability simply because it exists.

---

# 7. DNS Enumeration

DNS Mode discovers possible subdomains.

## 7.1 Understand the Objective

DNS enumeration answers:

**Which hostnames may exist under an authorized DNS domain?**

For example:

```text
portal.example.test
dev.example.test
mail.example.test
```

This is different from directory enumeration.

## 7.2 Create a DNS Wordlist

Create:

```text
dns-subdomains.txt
```

Add:

```text
www
portal
dev
staging
test
mail
vpn
api
admin
monitoring
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/multi-mode/dns-subdomains.txt
```

## 7.3 Inspect DNS Mode

Run:

```bash
gobuster dns --help
```

Review:

- Target domain option.
- Wordlist option.
- Resolver options.
- Wildcard handling.
- Output options.

## 7.4 Understand the Command Structure

A typical DNS enumeration command is:

```bash
gobuster dns \
  -d authorized.example \
  -w approved-subdomains.txt
```

This is a syntax example.

Do not replace the domain with an unrelated organization or public target.

## 7.5 Understand DNS Resolution

A DNS result should be verified separately.

For example:

```bash
dig portal.example.test
```

Or:

```bash
getent hosts portal.example.test
```

A discovered hostname may:

- Resolve to an IP address.
- Return multiple addresses.
- Resolve only through an internal DNS server.
- Stop resolving after a configuration change.
- Be affected by wildcard DNS.

## 7.6 Wildcard DNS

Wildcard DNS can make nonexistent subdomains appear to resolve.

For example, a DNS server may return an address for:

```text
random-name.example.test
```

even when that hostname is not a separately configured application.

Always compare candidate results against a random, nonexistent hostname.

---

# 8. Virtual Host Enumeration

VHost Mode looks for possible virtual hosts served by a web server.

## 8.1 Understand the Difference

DNS enumeration:

```text
portal.example.test -> DNS resolution
```

VHost enumeration:

```text
HTTP request with Host: portal.example.test
```

A hostname may resolve to the same IP as another hostname while the server responds with different applications.

## 8.2 Create a VHost Wordlist

Create:

```text
vhosts.txt
```

Add:

```text
portal
admin
dev
staging
monitoring
reports
intranet
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/multi-mode/vhosts.txt
```

## 8.3 Inspect VHost Options

Run:

```bash
gobuster vhost --help
```

Review the `--append-domain` option.

This option appends the target domain to candidate labels.

For example, a candidate label such as `portal` can be tested as:

```text
portal.example.test
```

If your wordlist already contains full hostnames, do not append the domain again.

## 8.4 Command Structure

For an authorized target:

```bash
gobuster vhost \
  -u https://authorized.example \
  --append-domain \
  -w approved-vhosts.txt
```

Do not run this against a public website without authorization.

## 8.5 Baseline Comparison

Before trusting a candidate:

1. Request the base hostname.
2. Request a random hostname.
3. Compare status codes.
4. Compare response lengths.
5. Inspect redirects.
6. Compare page content.

A default virtual host may respond identically to unknown names.

---

# 9. Fuzz Mode Enumeration

Fuzz Mode tests candidate values in a URL or request component.

The `FUZZ` keyword identifies the location where Gobuster substitutes wordlist entries.

## 9.1 URL Path Fuzzing

Example URL:

```text
http://127.0.0.1:8000/FUZZ
```

Command:

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/FUZZ \
  -w ~/Gobuster-Lab/Wordlists/multi-mode/multi-mode-paths.txt
```

This example targets the local training application.

## 9.2 Query Parameter Fuzzing

Example URL:

```text
http://127.0.0.1:8000/search?FUZZ=training
```

The candidate values replace `FUZZ`.

Create a parameter wordlist:

```text
parameters.txt
```

Add:

```text
q
query
search
page
id
category
sort
filter
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/multi-mode/parameters.txt
```

Run:

```bash
gobuster fuzz \
  -u 'http://127.0.0.1:8000/search?FUZZ=training' \
  -w ~/Gobuster-Lab/Wordlists/multi-mode/parameters.txt
```

The training application does not implement a search endpoint, so this exercise demonstrates command structure rather than meaningful application behavior.

## 9.3 Understand Fuzzing Results

Analyze:

- Status code.
- Response length.
- Redirect behavior.
- Response differences.
- Errors.
- Candidate values requiring verification.

A response difference does not automatically mean that a parameter is functional.

## 9.4 Header Fuzzing

Fuzz Mode can also be used to test a request component such as a header value when the request URL and supported options are configured accordingly.

Inspect the installed help output before building a custom request.

Do not assume every Gobuster version supports identical header configuration.

---

# 10. Cloud Storage Enumeration

Gobuster includes S3 and GCS modes.

These modes are intended for identifying bucket names and evaluating publicly accessible storage resources.

Use only explicitly authorized names and training resources.

## 10.1 S3 Enumeration

Inspect:

```bash
gobuster s3 --help
```

A typical command structure is:

```bash
gobuster s3 \
  -w approved-bucket-names.txt
```

Save the results in:

```text
~/Gobuster-Lab/Results/multi-mode/cloud/s3-results.txt
```

Do not assume that discovering a bucket name means that its contents are publicly accessible.

## 10.2 GCS Enumeration

Inspect:

```bash
gobuster gcs --help
```

A typical command structure is:

```bash
gobuster gcs \
  -w approved-bucket-names.txt
```

Save the results in:

```text
~/Gobuster-Lab/Results/multi-mode/cloud/gcs-results.txt
```

## 10.3 Cloud Storage Verification

For every candidate, distinguish:

- Bucket name discovered.
- Bucket existence confirmed.
- Anonymous listing permitted.
- Object access permitted.
- Access denied.
- Result inconclusive.

Do not attempt to download, modify, or delete data unless that activity is explicitly included in the assessment scope.

---

# 11. TFTP Enumeration

TFTP is a simple file transfer protocol.

Gobuster includes a TFTP mode for checking candidate file names against an authorized TFTP server.

## 11.1 Inspect TFTP Options

Run:

```bash
gobuster tftp --help
```

Review the target server and wordlist options.

## 11.2 Create a TFTP Wordlist

Create:

```text
tftp-files.txt
```

Add:

```text
config.txt
backup.cfg
network.cfg
readme.txt
firmware.bin
device.cfg
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/multi-mode/tftp-files.txt
```

## 11.3 Understand the Command Structure

A typical command is:

```bash
gobuster tftp \
  -s AUTHORIZED_TFTP_SERVER \
  -w approved-tftp-files.txt
```

Use only an explicitly authorized TFTP training server.

## 11.4 Analyze TFTP Results

Document:

- Candidate filename.
- Whether the server responds.
- Whether the file is confirmed.
- Whether access is permitted.
- Whether the result is inconclusive.

A candidate filename is not proof that a file exists.

---

# 12. Correlating Results

This is one of the most important parts of multi-mode enumeration.

The goal is to combine observations without confusing discovery with confirmation.

## 12.1 Example Correlation

Suppose an authorized assessment identifies:

```text
DNS:
portal.lab.example.test

VHost:
portal.lab.example.test

Directory:
 /dashboard
 /reports
 /api

Fuzz:
Candidate parameter: page
```

These results may describe different aspects of the same application.

A structured inventory could look like this:

| Discovery Source | Candidate | Observation | Verification |
|---|---|---|---|
| DNS | portal.lab.example.test | Hostname resolved | Confirmed |
| VHost | portal.lab.example.test | Host-based response | Pending |
| Directory | /dashboard | HTTP 200 | Confirmed |
| Directory | /reports | HTTP 403 | Access restricted |
| Fuzz | page | Response difference | Pending |

## 12.2 Build a Consolidated Inventory

Create:

```text
multi-mode-inventory.md
```

Use:

```markdown
# Multi-Mode Discovery Inventory

## DNS Findings

| Hostname | Resolution | Verification |
|---|---|---|

## Virtual Hosts

| Hostname | HTTP Status | Verification |
|---|---|---|

## Directories

| Path | Status | Response Length | Verification |
|---|---|---|---|

## Fuzzing Candidates

| Component | Candidate | Observation | Verification |
|---|---|---|---|

## Cloud Storage

| Provider | Candidate | Access Observation |
|---|---|---|

## TFTP

| Filename | Observation | Verification |
|---|---|---|

## Summary

- Confirmed Resources:
- Unverified Candidates:
- False Positives:
- Limitations:
```

---

# 13. False Positive Management

A professional assessment must distinguish confirmed resources from tool-generated candidates.

## 13.1 Common Causes

False positives may result from:

- Wildcard DNS.
- Default virtual hosts.
- Custom 404 pages.
- Redirect behavior.
- Generic application responses.
- Reverse proxy rules.
- Dynamic response lengths.
- Error handling behavior.

## 13.2 Verification Checklist

For every interesting candidate:

1. Repeat the request manually.
2. Compare it with a nonexistent resource.
3. Inspect the response body.
4. Check the response headers.
5. Follow redirects when appropriate.
6. Confirm that the hostname resolves.
7. Record the evidence.
8. Assign a confidence level.

## 13.3 Confidence Levels

| Level | Meaning |
|---|---|
| Confirmed | Manually verified |
| Probable | Strong evidence, not fully verified |
| Unverified | Tool result only |
| False Positive | Manual verification disproved the result |

Never report an unverified candidate as a confirmed vulnerability.

---

# 14. Automation and Result Organization

Multi-mode assessments produce multiple output files.

Organizing them consistently makes analysis easier.

## 14.1 Result Directory

The expected structure is:

```text
Results/
└── multi-mode/
    ├── dir/
    │   └── directory-results.txt
    ├── dns/
    │   └── dns-results.txt
    ├── vhost/
    │   └── vhost-results.txt
    ├── fuzz/
    │   └── fuzz-results.txt
    ├── cloud/
    │   ├── s3-results.txt
    │   └── gcs-results.txt
    └── tftp/
        └── tftp-results.txt
```

## 14.2 Create an Assessment Metadata File

Create:

```text
assessment-metadata.txt
```

Example:

```text
Assessment: Multi-Mode Training
Tool: Gobuster
Version: Record installed version
Date: Record execution date
Scope: Local training environment
Operator: Training Student
```

## 14.3 Record Commands

For reproducibility, save the commands used for each mode.

Create:

```text
commands-used.md
```

Record:

- Mode.
- Target.
- Wordlist.
- Options.
- Output file.
- Execution date.
- Verification status.

Do not save passwords, session tokens, or private credentials in this file.

## 14.4 Compare Results

Use:

```bash
wc -l ~/Gobuster-Lab/Results/multi-mode/dir/directory-results.txt
```

Inspect:

```bash
cat ~/Gobuster-Lab/Results/multi-mode/dir/directory-results.txt
```

Search for a candidate:

```bash
grep -i "dashboard" \
  ~/Gobuster-Lab/Results/multi-mode/dir/directory-results.txt
```

The same approach can be used for other output files.

---

# 15. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| No directory results | Incorrect target or wordlist | Verify the application |
| DNS results are inconsistent | Wildcard DNS | Compare random hostnames |
| VHost results look identical | Default virtual host | Compare baseline responses |
| Fuzz results are noisy | Generic response behavior | Analyze status and body differences |
| Cloud results are inconclusive | Access restrictions | Document limitations |
| TFTP connection fails | Service unavailable | Verify the authorized lab service |
| Invalid option | Version differences | Inspect mode-specific help |
| Output file missing | Incorrect path | Verify directory permissions |
| Results contain false positives | Application response behavior | Manually verify candidates |
| Assessment is difficult to reproduce | Missing command records | Save exact commands and metadata |

Useful commands:

```bash
gobuster version
```

```bash
gobuster --help
```

```bash
ip addr
```

```bash
ip route
```

```bash
dig example.test
```

```bash
curl -i http://127.0.0.1:8000/
```

---

# 16. Final Assessment Scenario

You are conducting a multi-mode assessment of a fictional training environment.

Your objective is to produce a consolidated resource inventory.

## Phase 1 — Planning

1. Define the authorized scope.
2. Create the assessment directory structure.
3. Record your Gobuster version.
4. Prepare the wordlists.
5. Record the assessment restrictions.

## Phase 2 — Directory Enumeration

1. Start the local training application.
2. Run Directory Mode.
3. Save the output.
4. Identify candidate paths.
5. Verify interesting results manually.

## Phase 3 — DNS Enumeration

1. Review the DNS wordlist.
2. Inspect DNS Mode help.
3. Use only a controlled DNS training environment.
4. Check candidate resolution.
5. Account for wildcard DNS.

## Phase 4 — Virtual Host Enumeration

1. Review VHost Mode help.
2. Prepare a hostname wordlist.
3. Understand the target domain behavior.
4. Compare candidate responses with a random hostname.
5. Record verified and unverified candidates.

## Phase 5 — Fuzzing

1. Prepare a path wordlist.
2. Prepare a parameter wordlist.
3. Review Fuzz Mode help.
4. Run a controlled local fuzzing exercise.
5. Compare candidate responses.
6. Manually verify interesting results.

## Phase 6 — Cloud Storage and TFTP

1. Review S3 Mode help.
2. Review GCS Mode help.
3. Review TFTP Mode help.
4. Identify the required target information.
5. Use only approved training resources.
6. Document limitations and results.

## Phase 7 — Correlation

1. Combine results from all applicable modes.
2. Identify resources that appear in multiple result sets.
3. Remove false positives.
4. Assign confidence levels.
5. Build a consolidated inventory.

## Phase 8 — Reporting

Create:

```text
multi-mode-final-report.md
```

Include:

- Assessment scope.
- Tool version.
- Modes used.
- Commands executed.
- Wordlists used.
- Results.
- Verification evidence.
- False positives.
- Limitations.
- Final observations.

## Expected Deliverables

```text
Multi-Mode-Assessment/
|
+-- Wordlists/
|     +-- multi-mode-paths.txt
|     +-- dns-subdomains.txt
|     +-- vhosts.txt
|     +-- parameters.txt
|     +-- tftp-files.txt
|
+-- Results/
|     +-- dir/
|     +-- dns/
|     +-- vhost/
|     +-- fuzz/
|     +-- cloud/
|     +-- tftp/
|
+-- Evidence/
|     +-- manual-verification.md
|     +-- false-positive-analysis.md
|
+-- Reports/
      +-- assessment-plan.md
      +-- multi-mode-inventory.md
      +-- multi-mode-final-report.md
```

---

# 17. Knowledge Questions

Answer these questions independently.

1. What is multi-mode enumeration?
2. Why should an assessment use more than one discovery method?
3. What is the purpose of Gobuster Directory Mode?
4. What is the purpose of DNS Mode?
5. What is the difference between DNS and VHost enumeration?
6. What is the purpose of Fuzz Mode?
7. What does the `FUZZ` keyword represent?
8. What is wildcard DNS?
9. Why should a random hostname be used as a baseline?
10. What is a default virtual host?
11. Why can a response difference be misleading?
12. What does S3 Mode help identify?
13. What does GCS Mode help identify?
14. What is the purpose of TFTP Mode?
15. Why does a discovered bucket name not prove public access?
16. What is a false positive?
17. What is manual verification?
18. Why should every result have a confidence level?
19. Why should commands be recorded?
20. What is result correlation?
21. How can DNS and VHost findings complement each other?
22. Why should unverified candidates not be reported as confirmed vulnerabilities?
23. Why is assessment scope important?
24. What information belongs in a consolidated inventory?
25. How does multi-mode enumeration improve an assessment workflow?

---

# 18. Completion Criteria

- [ ] Multi-mode enumeration understood.
- [ ] Gobuster modes reviewed.
- [ ] Installed version recorded.
- [ ] Assessment scope defined.
- [ ] Directory wordlist prepared.
- [ ] Directory enumeration completed.
- [ ] Directory results manually verified.
- [ ] DNS Mode help reviewed.
- [ ] DNS discovery concepts understood.
- [ ] Wildcard DNS understood.
- [ ] VHost Mode help reviewed.
- [ ] VHost baseline comparison understood.
- [ ] Fuzz Mode reviewed.
- [ ] Path fuzzing understood.
- [ ] Parameter fuzzing understood.
- [ ] S3 Mode reviewed.
- [ ] GCS Mode reviewed.
- [ ] TFTP Mode reviewed.
- [ ] Results organized by mode.
- [ ] False positives identified.
- [ ] Findings correlated.
- [ ] Confidence levels assigned.
- [ ] Consolidated inventory created.
- [ ] Final assessment report completed.
- [ ] Knowledge questions answered.

---

# Part 06 — Real World

<em>Lab 30 — Multi-Mode Enumeration Completed</em>

You have learned how to combine Gobuster modes into a structured discovery workflow.

You practiced:

| Skill | Objective |
|---|---|
| Mode Selection | Choose the correct enumeration method |
| Directory Enumeration | Identify web paths |
| DNS Enumeration | Discover possible hostnames |
| VHost Enumeration | Identify hostname-based applications |
| Fuzzing | Test URL components |
| Cloud Enumeration | Understand storage discovery |
| TFTP Enumeration | Understand file discovery |
| Result Correlation | Combine related findings |
| Verification | Separate real findings from false positives |
| Reporting | Produce a consolidated inventory |

The next laboratory brings together the knowledge from the entire Real World section in a full assessment scenario.

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>06 — Real World</em><br><br>
  Discover • Correlate • Verify • Report
</p>

