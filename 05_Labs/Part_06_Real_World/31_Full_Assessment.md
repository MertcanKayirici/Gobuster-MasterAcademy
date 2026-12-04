

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 31 — Full Assessment

---

## Lab Information

**Lab Number:** 31  
**Category:** Complete Web Enumeration Assessment  
**Difficulty:** Advanced  
**Estimated Duration:** 180–240 Minutes  
**Tool:** Gobuster  
**Modes:** Directory, DNS, VHost, Fuzz, S3, GCS, TFTP  
**Lab Type:** Final Practical Assessment

---

# Table of Contents

1. Lab Objective
2. Assessment Overview
3. Assessment Scope
4. Assessment Methodology
5. Prepare the Assessment Environment
6. Phase 1 — Environment Verification
7. Phase 2 — Directory Enumeration
8. Phase 3 — DNS Enumeration
9. Phase 4 — Virtual Host Enumeration
10. Phase 5 — Fuzzing Assessment
11. Phase 6 — Authentication Assessment
12. Phase 7 — Cloud and TFTP Assessment
13. Phase 8 — Result Correlation
14. Phase 9 — Manual Verification
15. Phase 10 — Final Reporting
16. Final Assessment Deliverables
17. Knowledge Questions
18. Evaluation Rubric
19. Completion Criteria

---

# 1. Lab Objective

This laboratory is the final practical assessment for Part 06 — Real World.

You will combine the techniques covered in previous laboratories to perform a structured web enumeration assessment.

The objective is not simply to execute every Gobuster mode.

You must demonstrate that you can:

- Understand an assessment scope.
- Select the correct Gobuster mode.
- Prepare appropriate wordlists.
- Perform directory enumeration.
- Perform DNS enumeration.
- Understand virtual host discovery.
- Perform URL and parameter fuzzing.
- Understand authenticated enumeration.
- Understand cloud storage discovery.
- Understand TFTP enumeration.
- Verify candidate resources manually.
- Identify false positives.
- Correlate results.
- Produce a professional assessment report.

This assessment uses controlled local targets and explicitly authorized training resources.

---

# 2. Assessment Overview

You are acting as a security tester performing an authorized web application enumeration assessment.

The fictional organization has several services:

```text
                 Training Organization
                          |
          +---------------+---------------+
          |               |               |
          v               v               v
      Web Portal      Internal API     Cloud Storage
          |               |               |
          v               v               v
     Directories       Endpoints       Bucket Names
          |
          v
      Authentication
          |
          v
       Protected Resources
```

Your task is to identify and document the relevant attack surface without exploiting systems or accessing unauthorized data.

## 2.1 Assessment Objectives

| Objective | Expected Result |
|---|---|
| Web discovery | Identify candidate paths |
| DNS discovery | Understand hostname enumeration |
| VHost discovery | Understand hostname-based routing |
| Fuzzing | Identify candidate URL components |
| Authentication | Compare access states |
| Cloud storage | Understand bucket discovery |
| TFTP | Understand file discovery |
| Verification | Confirm or reject candidates |
| Reporting | Produce a consolidated inventory |

## 2.2 Assessment Workflow

```text
Scope Definition
       |
       v
Environment Verification
       |
       v
Directory Enumeration
       |
       v
DNS Enumeration
       |
       v
VHost Enumeration
       |
       v
Fuzzing
       |
       v
Authentication Assessment
       |
       v
Cloud and TFTP Review
       |
       v
Result Correlation
       |
       v
Manual Verification
       |
       v
Final Report
```

---

# 3. Assessment Scope

Before starting, define what is authorized.

## 3.1 Fictional Training Scope

```text
Assessment Name:
Gobuster Full Assessment

Assessment Type:
Controlled Training Assessment

Local Web Target:
http://127.0.0.1:8000

Local Authentication Target:
http://127.0.0.1:8001

DNS Domain:
example.test

DNS Environment:
Controlled training DNS only

Cloud Storage:
Approved training resources only

TFTP:
Local training service only
```

The domain `example.test` is reserved for documentation and training.

It is not an instruction to scan a real public domain.

## 3.2 Rules of Engagement

The following restrictions apply:

- Scan only explicitly authorized targets.
- Use only approved wordlists.
- Do not perform password guessing.
- Do not attempt unauthorized login.
- Do not access confidential files.
- Do not modify or delete remote resources.
- Do not perform denial-of-service testing.
- Do not scan unrelated network ranges.
- Do not expose credentials or session tokens in reports.
- Stop if the target behaves unexpectedly or falls outside the approved scope.

## 3.3 Assessment Success Criteria

A successful assessment should demonstrate:

1. Correct tool selection.
2. Correct target selection.
3. Appropriate wordlist selection.
4. Reproducible commands.
5. Accurate interpretation.
6. Manual verification.
7. Clear documentation.

A large number of discovered paths does not automatically mean a successful assessment.

---

# 4. Assessment Methodology

Use the following methodology throughout the exercise.

## 4.1 Identify

Determine which resources and services are within scope.

## 4.2 Enumerate

Use the appropriate Gobuster mode to identify candidates.

## 4.3 Analyze

Review status codes, response lengths, redirects, and other observable behavior.

## 4.4 Verify

Use manual requests and controlled comparisons to confirm results.

## 4.5 Document

Record commands, outputs, observations, and limitations.

## 4.6 Report

Produce a consolidated report that distinguishes confirmed findings from unverified candidates.

---

# 5. Prepare the Assessment Environment

## 5.1 Create the Main Directory

Run:

```bash
mkdir -p ~/Gobuster-Lab/Full-Assessment
```

Create the subdirectories:

```bash
cd ~/Gobuster-Lab/Full-Assessment

mkdir -p Wordlists
mkdir -p Results/dir
mkdir -p Results/dns
mkdir -p Results/vhost
mkdir -p Results/fuzz
mkdir -p Results/auth
mkdir -p Results/cloud
mkdir -p Results/tftp
mkdir -p Evidence
mkdir -p Reports
mkdir -p Logs
```

## 5.2 Verify Gobuster

Run:

```bash
gobuster version
```

Record the installed version.

## 5.3 Verify Available Modes

Run:

```bash
gobuster --help
```

Inspect the individual modes:

```bash
gobuster dir --help
gobuster dns --help
gobuster vhost --help
gobuster fuzz --help
gobuster s3 --help
gobuster gcs --help
gobuster tftp --help
```

Record any differences between the installed version and the commands used in earlier laboratories.

## 5.4 Create Assessment Metadata

Create:

```text
Logs/assessment-metadata.txt
```

Add:

```text
Assessment: Gobuster Full Assessment
Tool: Gobuster
Version: Record Installed Version
Operating System: Record Environment
Start Date: Record Date
Target Type: Local Training Environment
Scope: Explicitly Authorized Targets
```

---

# 6. Phase 1 — Environment Verification

Before enumeration, verify that the training targets are available.

## 6.1 Verify the First Application

Run:

```bash
curl -i http://127.0.0.1:8000/
```

If the application from previous laboratories is not running, start it.

## 6.2 Verify the Authentication Application

Run:

```bash
curl -i http://127.0.0.1:8001/
```

If the application is unavailable, start the authentication training application from Lab 29.

## 6.3 Verify Local Network Information

Run:

```bash
ip addr
```

Then:

```bash
ip route
```

Check listening services:

```bash
ss -ltnp
```

Confirm that the training applications are bound to the intended local interfaces.

## 6.4 Record Environment Information

Create:

```text
Evidence/environment-verification.md
```

Document:

- Operating system.
- Gobuster version.
- Python version.
- Target URLs.
- Listening ports.
- Network interface information.
- Any environment limitations.

---

# 7. Phase 2 — Directory Enumeration

Directory Mode is used to discover paths and files within a web application.

## 7.1 Prepare the Wordlist

Create:

```text
Wordlists/full-assessment-paths.txt
```

Add:

```text
admin
dashboard
login
logout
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
internal-docs
inventory
profile
```

## 7.2 Verify the Wordlist

Run:

```bash
wc -l Wordlists/full-assessment-paths.txt
```

Inspect:

```bash
cat Wordlists/full-assessment-paths.txt
```

## 7.3 Execute Directory Enumeration

Run:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w Wordlists/full-assessment-paths.txt \
  -o Results/dir/directory-results.txt
```

## 7.4 Analyze the Output

Record:

- Candidate path.
- HTTP status.
- Response length.
- Redirect behavior.
- Verification status.

## 7.5 Verify Important Results

For example:

```bash
curl -i http://127.0.0.1:8000/dashboard
```

Compare with a nonexistent path:

```bash
curl -i http://127.0.0.1:8000/does-not-exist
```

Document the differences.

## 7.6 Directory Assessment Questions

1. Which paths were discovered?
2. Which paths returned successful responses?
3. Which paths were missing?
4. Were there any unexpected responses?
5. Did manual verification confirm the results?

Save your observations to:

```text
Evidence/directory-analysis.md
```

---

# 8. Phase 3 — DNS Enumeration

DNS Mode is used to identify candidate subdomains under an authorized domain.

## 8.1 Prepare a DNS Wordlist

Create:

```text
Wordlists/full-assessment-dns.txt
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

## 8.2 Inspect DNS Mode

Run:

```bash
gobuster dns --help
```

Review the supported options.

## 8.3 Understand the Command

Typical command structure:

```bash
gobuster dns \
  -d authorized.example \
  -w approved-dns-wordlist.txt
```

This is a syntax reference only.

Do not substitute an unrelated public domain.

## 8.4 Wildcard DNS Analysis

A DNS server may resolve nonexistent names through wildcard DNS.

Compare candidate results against a random hostname in the controlled DNS environment.

For example:

```bash
dig random-name.example.test
```

A result must be interpreted in the context of the DNS configuration.

## 8.5 Record DNS Findings

Create:

```text
Evidence/dns-analysis.md
```

Document:

- Authorized DNS domain.
- Wordlist.
- Command.
- Candidate hostnames.
- Resolution behavior.
- Wildcard DNS observations.
- Verification status.

If no controlled DNS service is available, document the phase as not executed. Do not substitute an unrelated public target.

---

# 9. Phase 4 — Virtual Host Enumeration

VHost Mode identifies candidate hostnames served by a web application.

## 9.1 Prepare a VHost Wordlist

Create:

```text
Wordlists/full-assessment-vhosts.txt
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

## 9.2 Inspect VHost Mode

Run:

```bash
gobuster vhost --help
```

Review:

- Target URL.
- Wordlist.
- Domain handling.
- Append-domain behavior.
- Output options.

## 9.3 Understand the Command

Typical command structure:

```bash
gobuster vhost \
  -u https://authorized.example \
  --append-domain \
  -w approved-vhosts.txt
```

Use only an explicitly authorized virtual-host training target.

## 9.4 Baseline Verification

Compare:

1. The base hostname.
2. A candidate hostname.
3. A random nonexistent hostname.

Inspect:

- HTTP status.
- Response length.
- Page title.
- Redirect behavior.
- Response content.

## 9.5 Record VHost Findings

Create:

```text
Evidence/vhost-analysis.md
```

Document:

- Target hostname.
- Candidate virtual hosts.
- Baseline response.
- Candidate response.
- Verification result.
- False positive observations.

If the local application does not support virtual-host routing, mark the test as a conceptual or unexecuted phase. Do not report fabricated results.

---

# 10. Phase 5 — Fuzzing Assessment

Fuzz Mode replaces the `FUZZ` keyword with candidate values.

## 10.1 Prepare a Parameter Wordlist

Create:

```text
Wordlists/full-assessment-parameters.txt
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
type
format
```

## 10.2 Inspect Fuzz Mode

Run:

```bash
gobuster fuzz --help
```

Review the options supported by your version.

## 10.3 Perform Local Path Fuzzing

Run:

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/FUZZ \
  -w Wordlists/full-assessment-paths.txt \
  -o Results/fuzz/path-fuzz-results.txt
```

## 10.4 Perform Local Parameter Fuzzing

Run:

```bash
gobuster fuzz \
  -u 'http://127.0.0.1:8000/search?FUZZ=training' \
  -w Wordlists/full-assessment-parameters.txt \
  -o Results/fuzz/parameter-fuzz-results.txt
```

The training application does not implement a search endpoint. Therefore, this exercise demonstrates parameter fuzzing syntax and result interpretation rather than confirming functional parameters.

## 10.5 Analyze the Results

Record:

- Candidate values.
- Status codes.
- Response lengths.
- Response differences.
- Error behavior.
- Manual verification status.

Create:

```text
Evidence/fuzz-analysis.md
```

---

# 11. Phase 6 — Authentication Assessment

Authentication can affect which resources are accessible.

Use the local authentication application from Lab 29.

## 11.1 Verify the Unauthenticated State

Run:

```bash
curl -i http://127.0.0.1:8001/dashboard
```

Record the response.

## 11.2 Authenticate with the Training Account

Use the approved local training credentials:

```bash
curl -i \
  -c cookies.txt \
  -X POST \
  -d "username=student&password=LabOnly-2026" \
  http://127.0.0.1:8001/login
```

This credential belongs only to the deliberately created local training application.

## 11.3 Verify the Authenticated State

Run:

```bash
curl -i \
  -b cookies.txt \
  http://127.0.0.1:8001/dashboard
```

Compare the result with the unauthenticated request.

## 11.4 Run Authenticated Directory Enumeration

Inspect cookie support:

```bash
gobuster dir --help
```

Use the actual session value from the local training cookie file:

```bash
gobuster dir \
  -u http://127.0.0.1:8001 \
  -w Wordlists/full-assessment-paths.txt \
  -c "session_id=YOUR_LOCAL_SESSION_VALUE" \
  -o Results/auth/authenticated-results.txt
```

Replace the placeholder with the locally generated session value.

Do not save the session value in the report.

## 11.5 Compare Authentication States

Create:

```text
Evidence/authentication-analysis.md
```

Record:

| Resource | Unauthenticated | Authenticated |
|---|---|---|
| `/` | Record | Record |
| `/dashboard` | Record | Record |
| `/profile` | Record | Record |
| `/admin` | Record | Record |

Do not assume that authentication grants administrator permissions.

## 11.6 Clean Up

After the exercise:

```bash
rm -f cookies.txt
```

Log out of the training application and verify that the session is no longer accepted.

---

# 12. Phase 7 — Cloud and TFTP Assessment

Cloud storage and TFTP are separate discovery areas.

Do not treat them as ordinary web directory enumeration.

## 12.1 S3 Mode

Inspect:

```bash
gobuster s3 --help
```

Understand the command structure:

```bash
gobuster s3 \
  -w approved-bucket-names.txt
```

Use only explicitly approved training bucket names.

## 12.2 GCS Mode

Inspect:

```bash
gobuster gcs --help
```

Understand the command structure:

```bash
gobuster gcs \
  -w approved-bucket-names.txt
```

Use only explicitly approved training resources.

## 12.3 TFTP Mode

Inspect:

```bash
gobuster tftp --help
```

Understand the command structure:

```bash
gobuster tftp \
  -s AUTHORIZED_TFTP_SERVER \
  -w approved-tftp-files.txt
```

Use only a local or explicitly authorized TFTP training server.

## 12.4 Record Results

Create:

```text
Evidence/cloud-tftp-analysis.md
```

Include:

- Mode.
- Authorized target.
- Wordlist.
- Command.
- Candidate resources.
- Verification.
- Limitations.

If the relevant training infrastructure is unavailable, record the phase as not executed.

A documented limitation is better than an invented result.

---

# 13. Phase 8 — Result Correlation

The goal is to combine all findings into one assessment inventory.

## 13.1 Review All Output Files

List the result files:

```bash
find Results -type f
```

Count lines in a result:

```bash
wc -l Results/dir/directory-results.txt
```

Search for a candidate:

```bash
grep -i "dashboard" Results/dir/directory-results.txt
```

## 13.2 Build a Consolidated Inventory

Create:

```text
Reports/consolidated-inventory.md
```

Use:

```markdown
# Consolidated Enumeration Inventory

## 1. Web Directories

| Path | Status | Verification | Confidence |
|---|---|---|---|

## 2. DNS Candidates

| Hostname | Resolution | Verification | Confidence |
|---|---|---|---|

## 3. Virtual Hosts

| Hostname | Response | Verification | Confidence |
|---|---|---|---|

## 4. Fuzzing Candidates

| Candidate | Response | Verification | Confidence |
|---|---|---|---|

## 5. Authentication

| Resource | Unauthenticated | Authenticated | Notes |
|---|---|---|---|

## 6. Cloud Storage

| Provider | Candidate | Access Observation |
|---|---|---|

## 7. TFTP

| Filename | Observation | Verification |
|---|---|---|

## 8. Summary

- Confirmed Resources:
- Probable Candidates:
- Unverified Candidates:
- False Positives:
- Unexecuted Phases:
```

## 13.3 Confidence Classification

| Classification | Meaning |
|---|---|
| Confirmed | Manually verified |
| Probable | Strong evidence but incomplete verification |
| Unverified | Tool output only |
| False Positive | Verification disproved the candidate |
| Not Tested | Outside available lab capabilities |

Do not combine these categories.

---

# 14. Phase 9 — Manual Verification

Manual verification is essential.

A tool result alone is not sufficient evidence for a security finding.

## 14.1 Verify HTTP Paths

Use:

```bash
curl -i http://127.0.0.1:8000/dashboard
```

Compare with:

```bash
curl -i http://127.0.0.1:8000/not-a-real-path
```

## 14.2 Verify Authentication

Use:

```bash
curl -i http://127.0.0.1:8001/dashboard
```

Then:

```bash
curl -i -b cookies.txt \
  http://127.0.0.1:8001/dashboard
```

## 14.3 Verify DNS Candidates

In a controlled DNS environment:

```bash
dig candidate.example.test
```

## 14.4 Verify VHost Candidates

Compare the candidate response with a random hostname.

Use the approved target and avoid unrelated public infrastructure.

## 14.5 Document Evidence

Create:

```text
Evidence/manual-verification.md
```

For every candidate, record:

- Original Gobuster result.
- Manual request.
- Manual response.
- Comparison result.
- Final classification.

---

# 15. Phase 10 — Final Reporting

Create:

```text
Reports/final-assessment-report.md
```

Use the following structure.

```markdown
# Gobuster Full Assessment Report

## 1. Executive Summary

Summarize the assessment objectives and results.

## 2. Assessment Information

- Assessment Date:
- Assessor:
- Gobuster Version:
- Operating System:
- Authorized Scope:

## 3. Methodology

Describe the enumeration workflow.

## 4. Tools and Wordlists

Document the Gobuster modes and wordlists used.

## 5. Directory Enumeration

Document discovered paths and verification results.

## 6. DNS Enumeration

Document candidate hostnames and resolution behavior.

## 7. Virtual Host Enumeration

Document candidate virtual hosts and baseline comparisons.

## 8. Fuzzing Assessment

Document candidate paths and parameters.

## 9. Authentication Assessment

Document access differences between authenticated and
unauthenticated requests.

Do not include passwords or session tokens.

## 10. Cloud Storage Assessment

Document the approved storage checks and limitations.

## 11. TFTP Assessment

Document the approved TFTP checks and limitations.

## 12. False Positive Analysis

Describe candidates rejected during manual verification.

## 13. Confirmed Findings

List only manually verified observations.

## 14. Unverified Candidates

List candidates requiring additional verification.

## 15. Limitations

Document unavailable services and unexecuted phases.

## 16. Recommendations

Provide practical recommendations based on confirmed evidence.

## 17. Conclusion

Summarize the assessment outcome.
```

---

# 16. Final Assessment Deliverables

Your final directory should resemble:

```text
Full-Assessment/
|
+-- Wordlists/
|   +-- full-assessment-paths.txt
|   +-- full-assessment-dns.txt
|   +-- full-assessment-vhosts.txt
|   +-- full-assessment-parameters.txt
|   +-- approved-tftp-files.txt
|
+-- Results/
|   +-- dir/
|   |   +-- directory-results.txt
|   |
|   +-- dns/
|   +-- vhost/
|   +-- fuzz/
|   +-- auth/
|   +-- cloud/
|   +-- tftp/
|
+-- Evidence/
|   +-- environment-verification.md
|   +-- directory-analysis.md
|   +-- dns-analysis.md
|   +-- vhost-analysis.md
|   +-- fuzz-analysis.md
|   +-- authentication-analysis.md
|   +-- cloud-tftp-analysis.md
|   +-- manual-verification.md
|
+-- Reports/
|   +-- consolidated-inventory.md
|   +-- final-assessment-report.md
|
+-- Logs/
    +-- assessment-metadata.txt
```

Not every result directory must contain output.

If a phase could not be executed, document why rather than creating artificial findings.

---

# 17. Knowledge Questions

Answer these questions independently.

1. What is the purpose of a full Gobuster assessment?
2. Why should the assessment scope be defined first?
3. What is the difference between discovery and verification?
4. Which Gobuster mode discovers directories?
5. Which mode discovers DNS subdomains?
6. What is the difference between DNS and VHost enumeration?
7. What does the `FUZZ` keyword represent?
8. How does authentication affect directory enumeration?
9. How can Gobuster send a session cookie?
10. What is the difference between authentication and authorization?
11. What does S3 Mode help identify?
12. What does GCS Mode help identify?
13. What does TFTP Mode help identify?
14. Why should every result be manually verified?
15. What is wildcard DNS?
16. What is a false positive?
17. Why should a random hostname be used as a VHost baseline?
18. Why should unverified candidates not be reported as confirmed findings?
19. What information belongs in an assessment inventory?
20. Why should the Gobuster version be recorded?
21. Why should wordlists be documented?
22. Why should session tokens be excluded from reports?
23. What should happen when a training service is unavailable?
24. Why is a documented limitation better than an invented result?
25. What are the most important qualities of a professional enumeration report?

---

# 18. Evaluation Rubric

Use this rubric to evaluate your work.

| Category | Points |
|---|---:|
| Scope and planning | 10 |
| Environment verification | 5 |
| Directory enumeration | 15 |
| DNS and VHost understanding | 15 |
| Fuzzing | 10 |
| Authentication assessment | 10 |
| Cloud and TFTP understanding | 10 |
| Result correlation | 10 |
| Manual verification | 10 |
| Final report quality | 5 |
| **Total** | **100** |

## Assessment Levels

| Score | Level |
|---|---|
| 90–100 | Excellent |
| 80–89 | Very Good |
| 70–79 | Good |
| 60–69 | Developing |
| Below 60 | Requires Additional Practice |

## Independent Performance Requirement

To consider this assessment complete, you should be able to explain:

- Why you selected each Gobuster mode.
- What each command does.
- What the output means.
- Which findings you verified.
- Which findings remain uncertain.
- What limitations affected the assessment.

Running commands without understanding the results is not sufficient.

---

# 19. Completion Criteria

- [ ] Assessment scope defined.
- [ ] Rules of engagement reviewed.
- [ ] Assessment environment prepared.
- [ ] Gobuster version recorded.
- [ ] Available modes reviewed.
- [ ] Wordlists prepared.
- [ ] Environment verified.
- [ ] Directory enumeration completed.
- [ ] DNS enumeration reviewed or documented as unavailable.
- [ ] VHost enumeration reviewed or documented as unavailable.
- [ ] Fuzzing completed.
- [ ] Authentication assessment completed.
- [ ] S3 Mode reviewed.
- [ ] GCS Mode reviewed.
- [ ] TFTP Mode reviewed.
- [ ] Results organized.
- [ ] Findings correlated.
- [ ] False positives identified.
- [ ] Manual verification completed.
- [ ] Consolidated inventory created.
- [ ] Final report written.
- [ ] Evaluation rubric completed.
- [ ] Knowledge questions answered.

---

# Part 06 — Real World

<em>Lab 31 — Full Assessment Completed</em>

You have completed the six laboratories in Part 06 — Real World.

The section covered:

| Lab | Topic |
|---|---|
| 26 | Web Application Assessment |
| 27 | API Endpoint Discovery |
| 28 | Internal Web Applications |
| 29 | Authentication Assessment |
| 30 | Multi-Mode Enumeration |
| 31 | Full Assessment |

You have now practiced a structured assessment workflow that combines discovery, analysis, verification, and reporting.

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>06 — Real World Completed</em><br><br>
  Discover • Enumerate • Verify • Report
</p>

