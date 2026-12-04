

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 34 — TFTP File Enumeration

---

## Course Information

**Course Number:** 34

**Module:** Part 05 — Cloud and TFTP  
**Difficulty:** Intermediate–Advanced  
**Estimated Reading Time:** 40–50 minutes  
**Prerequisites:** TFTP Mode, Wordlists, Output and Reporting  
**Tool:** Gobuster  
**Category:** TFTP File Discovery

---

# Table of Contents

1. Introduction to TFTP File Enumeration
2. Understanding Filename Discovery
3. TFTP Enumeration Methodology
4. Identifying Common File Categories
5. Building Specialized Wordlists
6. Filename Variations
7. File Extension Enumeration
8. Gobuster TFTP Commands
9. Pattern-Based Enumeration
10. Response Analysis
11. File Discovery vs File Access
12. Understanding Sensitive Files
13. Practical Enumeration Scenarios
14. Performance Optimization
15. False Positives and Limitations
16. Professional Reporting
17. Troubleshooting
18. Practical Exercises
19. Knowledge Check
20. Summary
21. Final Key Takeaways
22. What's Next?

---

# 1. Introduction to TFTP File Enumeration

TFTP does not provide a standard directory listing operation.

A client generally needs to know the filename it wants to retrieve.

This creates an important challenge during security assessments:

**How can we discover files when we cannot list the server's directory?**

The answer is filename enumeration.

Gobuster TFTP Mode addresses this problem by testing candidate filenames from a wordlist.

For example:

```text
config.txt
backup.cfg
firmware.bin
startup-config
pxelinux.0
```

Gobuster requests these candidates from the authorized TFTP server and analyzes the responses.

## 1.1 Learning Objectives

By the end of this lesson, you should be able to:

- Explain filename-based enumeration.
- Identify common TFTP file categories.
- Build specialized wordlists.
- Generate filename variations.
- Use Gobuster TFTP Mode effectively.
- Understand pattern-based enumeration.
- Interpret successful and unsuccessful responses.
- Distinguish file discovery from file access.
- Document findings professionally.

## 1.2 Authorization

Perform enumeration only against TFTP servers that you own or have explicit permission to assess.

Do not retrieve, modify, upload, or delete files outside the authorized scope.

---

# 2. Understanding Filename Discovery

Filename enumeration is the process of testing possible filenames against a service.

Unlike web directory enumeration, TFTP does not expose a standard directory browsing interface.

Therefore, the process depends on candidate generation.

## 2.1 Basic Example

Suppose an authorized lab server contains:

```text
/
├── config.txt
├── firmware.bin
├── backup.cfg
└── pxelinux.0
```

The client does not automatically know these filenames.

A candidate wordlist could contain:

```text
config.txt
backup.cfg
firmware.bin
pxelinux.0
```

Gobuster tests the candidates.

## 2.2 Enumeration Flow

```text
Filename Candidates
        |
        v
Gobuster TFTP Mode
        |
        v
TFTP Read Requests
        |
        v
TFTP Server
        |
        v
Protocol Responses
        |
        v
Result Classification
```

## 2.3 Why Candidate Quality Matters

A wordlist containing relevant filenames is generally more useful than a much larger list of unrelated words.

Candidate quality depends on:

- Server purpose.
- Device type.
- Application.
- Operating environment.
- Deployment conventions.
- File naming practices.

---

# 3. TFTP Enumeration Methodology

A structured workflow improves reliability.

## Phase 1 — Understand the Target

Determine the authorized target's purpose.

For example:

```text
Target Type: Network Device
Service: TFTP
Assessment Scope: Approved Lab Server
```

## Phase 2 — Identify Relevant File Categories

Possible categories:

- Configuration files.
- Backup files.
- Firmware.
- Boot files.
- Provisioning files.
- Application configuration.

## Phase 3 — Generate Candidates

Create filenames based on the target's purpose.

## Phase 4 — Prepare Wordlists

Remove duplicates and organize candidates.

## Phase 5 — Run Gobuster

Execute a controlled enumeration process.

## Phase 6 — Analyze Responses

Separate successful discoveries from errors and uncertain results.

## Phase 7 — Validate

Perform only the additional checks permitted by the assessment scope.

## Phase 8 — Report

Document evidence, impact, and recommendations.

---

# 4. Identifying Common File Categories

The target environment should guide wordlist construction.

## 4.1 Network Configuration Files

Network devices may use configuration files containing:

```text
startup-config
running-config
router.cfg
switch.cfg
network.conf
config.txt
```

Potential information:

- Interface configuration.
- Network addresses.
- Routing information.
- Device settings.
- Credential references.

## 4.2 Backup Files

Examples:

```text
backup.cfg
config.bak
network-backup.cfg
backup.tar
backup.zip
```

Backups may contain older configuration data.

## 4.3 Firmware Files

Examples:

```text
firmware.bin
update.img
device-firmware.bin
router-image.bin
```

Firmware may reveal implementation details or embedded configuration.

## 4.4 Boot Files

Examples:

```text
pxelinux.0
boot.cfg
grub.cfg
initrd.img
vmlinuz
```

These files may be associated with network boot infrastructure.

## 4.5 Provisioning Files

Examples:

```text
provision.cfg
device-config.txt
autoinstall.cfg
```

Provisioning files may contain deployment settings.

## 4.6 Application Configuration

Examples:

```text
application.conf
settings.ini
server.conf
service.cfg
```

Their relevance depends on the target environment.

---

# 5. Building Specialized Wordlists

A specialized wordlist should reflect the target's likely file naming conventions.

## 5.1 Create a Project Structure

```bash
mkdir -p tftp-assessment/wordlists
mkdir -p tftp-assessment/results
cd tftp-assessment
```

## 5.2 Create a General Wordlist

```bash
nano wordlists/general-files.txt
```

Example:

```text
config.txt
backup.cfg
firmware.bin
startup-config
running-config
pxelinux.0
boot.cfg
network.conf
```

## 5.3 Create Category-Specific Lists

```text
wordlists/
    network-config.txt
    backups.txt
    firmware.txt
    boot-files.txt
    provisioning.txt
    general-files.txt
```

This separation makes the enumeration process easier to understand.

## 5.4 Combine Wordlists

```bash
cat wordlists/*.txt > wordlists/combined.txt
```

Remove duplicates:

```bash
sort -u wordlists/combined.txt \
  -o wordlists/combined.txt
```

Count candidates:

```bash
wc -l wordlists/combined.txt
```

## 5.5 Inspect the Final List

```bash
cat wordlists/combined.txt
```

Check for:

- Duplicate entries.
- Empty lines.
- Invalid characters.
- Irrelevant candidates.
- Unexpected path formats.

---

# 6. Filename Variations

A file may have several naming variations.

For example:

```text
config
config.txt
config.cfg
config.bak
```

These names represent different candidates.

## 6.1 Prefix Variations

```text
backup-config.cfg
old-config.cfg
device-config.cfg
```

## 6.2 Suffix Variations

```text
config-backup
config-old
config-2026
```

## 6.3 Extension Variations

```text
config.txt
config.cfg
config.conf
config.bak
```

## 6.4 Environment Variations

```text
router-dev.cfg
router-test.cfg
router-production.cfg
```

Only use naming variations that are relevant to the authorized target.

## 6.5 Avoid Blind Expansion

A large number of arbitrary variations can create excessive requests.

Prioritize candidates using available environmental information.

---

# 7. File Extension Enumeration

File extensions help organize candidate names.

Common categories include:

| Extension | Possible File Type |
|---|---|
| `.txt` | Text file |
| `.cfg` | Configuration |
| `.conf` | Configuration |
| `.ini` | Application settings |
| `.bak` | Backup |
| `.bin` | Binary data |
| `.img` | Image or firmware |
| `.zip` | Archive |
| `.tar` | Archive |
| `.gz` | Compressed file |

An extension does not prove the actual file format or contents.

## 7.1 Create an Extension-Based List

```text
config.txt
config.cfg
config.conf
config.ini
config.bak
firmware.bin
firmware.img
```

## 7.2 Important Distinction

Gobuster TFTP Mode tests complete candidate filenames.

It does not automatically apply the directory mode's `-x` extension functionality.

Prepare the filenames in the wordlist itself.

---

# 8. Gobuster TFTP Commands

The basic command structure is:

```bash
gobuster tftp -s TARGET -w WORDLIST
```

## 8.1 Basic Enumeration

```bash
gobuster tftp \
  -s 192.0.2.10 \
  -w wordlists/general-files.txt
```

The target address is an illustrative documentation address.

## 8.2 Save Output

```bash
gobuster tftp \
  -s 192.0.2.10 \
  -w wordlists/general-files.txt \
  -o results/general-results.txt
```

## 8.3 Configure Timeout

```bash
gobuster tftp \
  -s 192.0.2.10 \
  -w wordlists/general-files.txt \
  --timeout 3s
```

## 8.4 Configure Threads

```bash
gobuster tftp \
  -s 192.0.2.10 \
  -w wordlists/general-files.txt \
  -t 5
```

## 8.5 Add a Delay

```bash
gobuster tftp \
  -s 192.0.2.10 \
  -w wordlists/general-files.txt \
  -t 5 \
  -d 500ms
```

## 8.6 Enable Debug Output

```bash
gobuster tftp \
  -s 192.0.2.10 \
  -w wordlists/general-files.txt \
  --debug
```

## 8.7 Use Standard Input

Gobuster supports `-` as a wordlist source for standard input.

Example:

```bash
cat wordlists/general-files.txt | \
  gobuster tftp \
  -s 192.0.2.10 \
  -w -
```

This allows wordlists to be processed through shell pipelines.

---

# 9. Pattern-Based Enumeration

Gobuster supports pattern-based candidate generation.

A pattern file can contain `{GOBUSTER}` as a replacement marker.

Each occurrence is replaced with the current wordlist entry.

## 9.1 Example Pattern File

Create:

```bash
nano patterns.txt
```

Contents:

```text
{GOBUSTER}
{GOBUSTER}.cfg
{GOBUSTER}.txt
{GOBUSTER}.bak
backup-{GOBUSTER}.cfg
```

## 9.2 Base Wordlist

```text
config
router
switch
network
```

## 9.3 Generated Candidates

For the word `config`, the patterns produce:

```text
config
config.cfg
config.txt
config.bak
backup-config.cfg
```

## 9.4 Execute Pattern-Based Enumeration

```bash
gobuster tftp \
  -s 192.0.2.10 \
  -w base-names.txt \
  -p patterns.txt
```

## 9.5 Candidate Count

If:

- Wordlist contains \(W\) entries.
- Pattern file contains \(P\) patterns.

Then the approximate candidate count is:

\[
N = W \times P
\]

For example:

\[
N = 100 \times 5 = 500
\]

This is an estimate of generated candidate combinations, not a guarantee of successful requests.

## 9.6 Discover Patterns from Successful Guesses

Gobuster also supports `--discover-pattern` (`--pd`).

This option applies a pattern file to successful guesses.

Example:

```bash
gobuster tftp \
  -s 192.0.2.10 \
  -w base-names.txt \
  --discover-pattern discovered-patterns.txt
```

Check your installed version's help for exact behavior.

## 9.7 Pattern Safety

Pattern-based expansion can multiply the number of requests significantly.

Use small, relevant patterns and keep the assessment within scope.

---

# 10. Response Analysis

TFTP responses should be interpreted carefully.

## 10.1 Successful Transfer

A successful read operation indicates that the requested file was transferred.

This is evidence of file availability through the tested operation.

It does not automatically establish a vulnerability.

## 10.2 File Not Found

TFTP ERROR code 1 indicates that the requested file was not found.

## 10.3 Access Violation

TFTP ERROR code 2 indicates that the requested operation was denied.

## 10.4 Timeout

A timeout does not necessarily mean that the file is missing.

Possible causes:

- Network packet loss.
- Firewall restrictions.
- Server unavailability.
- Transfer-port filtering.
- Incorrect timeout settings.

## 10.5 Illegal Operation

TFTP ERROR code 4 indicates an illegal or unsupported operation.

## 10.6 Result Classification

| Observation | Classification |
|---|---|
| Successful DATA transfer | File transfer succeeded |
| ERROR 1 | File not found |
| ERROR 2 | Access violation |
| ERROR 4 | Illegal operation |
| Timeout | Uncertain |
| Network error | Requires investigation |

---

# 11. File Discovery vs File Access

This distinction is essential.

A candidate filename appearing in enumeration output does not establish every possible access permission.

Consider these separate questions:

1. Was the filename identified?
2. Did the server successfully transfer the file?
3. Was the content readable and interpretable?
4. Did the content contain sensitive information?
5. Was the access authorized?

## 11.1 Example

Suppose a candidate named:

```text
network-backup.cfg
```

produces a successful transfer in an authorized lab.

This establishes that the requested file was available through the tested read operation.

It does not automatically prove:

- The file contains credentials.
- The file belongs to a production system.
- The file is sensitive.
- The service allows uploads.
- The server is vulnerable in every context.

## 11.2 Evidence-Based Conclusions

Prefer:

```text
The TFTP server successfully transferred the
requested candidate file during the authorized test.
```

Avoid:

```text
The server exposes administrator credentials.
```

unless that claim has been verified and is necessary to document the finding.

---

# 12. Understanding Sensitive Files

Certain file categories deserve additional attention during an authorized review.

## 12.1 Network Configuration

May reveal:

- Internal network ranges.
- Device names.
- Routing information.
- Management interfaces.
- Authentication configuration.

## 12.2 Backups

May contain:

- Historical configurations.
- Old credentials.
- Internal application settings.
- Network architecture details.

## 12.3 Firmware

May reveal:

- Software versions.
- Embedded configuration.
- Device implementation details.
- Internal resource names.

## 12.4 Boot Configuration

May reveal:

- Boot server information.
- Operating system images.
- Network boot settings.
- Deployment infrastructure.

## 12.5 Handling Sensitive Results

If a file appears sensitive:

- Stop unnecessary inspection.
- Preserve only approved evidence.
- Avoid sharing its contents.
- Follow the assessment's data-handling requirements.
- Notify the responsible owner through the approved process.

---

# 13. Practical Enumeration Scenarios

All examples use illustrative filenames and documentation-only target addresses.

## Scenario 1 — Network Configuration Enumeration

Create:

```text
network-config.txt
```

Contents:

```text
startup-config
running-config
router.cfg
switch.cfg
network.conf
```

Command:

```bash
gobuster tftp \
  -s 192.0.2.10 \
  -w network-config.txt \
  -o network-results.txt
```

Objective:

Understand how target-specific filename candidates are tested.

## Scenario 2 — Backup Filename Enumeration

Create:

```text
backup-files.txt
```

Contents:

```text
backup.cfg
config.bak
network-backup.cfg
system-backup.zip
```

Command:

```bash
gobuster tftp \
  -s 192.0.2.10 \
  -w backup-files.txt \
  -o backup-results.txt
```

Objective:

Understand backup-oriented candidate lists.

## Scenario 3 — Firmware Filename Enumeration

Create:

```text
firmware-files.txt
```

Contents:

```text
firmware.bin
update.img
device-firmware.bin
router-image.bin
```

Command:

```bash
gobuster tftp \
  -s 192.0.2.10 \
  -w firmware-files.txt
```

Objective:

Understand firmware-related filename candidates.

## Scenario 4 — Pattern-Based Enumeration

Create:

`base-names.txt`

```text
config
router
switch
```

Create:

`patterns.txt`

```text
{GOBUSTER}
{GOBUSTER}.cfg
{GOBUSTER}.txt
{GOBUSTER}.bak
```

Run:

```bash
gobuster tftp \
  -s 192.0.2.10 \
  -w base-names.txt \
  -p patterns.txt
```

Objective:

Understand how patterns expand candidate names.

## Scenario 5 — Result Documentation

Create:

```text
tftp-assessment-report.txt
```

Record:

```text
Target:
Authorization:
Tool Version:
Wordlist:
Command:
Candidate:
Observed Response:
Transfer Status:
Validation:
Conclusion:
```

Objective:

Create a reproducible assessment record.

---

# 14. Performance Optimization

TFTP enumeration can be affected by network conditions and server behavior.

## 14.1 Thread Count

Higher thread counts can increase request concurrency.

However, more threads do not always improve performance.

Start conservatively.

## 14.2 Timeout

A timeout that is too short may produce incomplete results.

A timeout that is too long may slow down the assessment.

Adjust it based on observed network conditions.

## 14.3 Delay

A delay helps control request frequency.

It can be useful when the assessment requires reduced traffic.

## 14.4 Wordlist Size

A focused wordlist reduces unnecessary requests.

Prioritize likely filenames over arbitrary combinations.

## 14.5 Recommended Starting Point

For a controlled lab:

```bash
gobuster tftp \
  -s 192.0.2.10 \
  -w wordlists/general-files.txt \
  -t 5 \
  --timeout 3s \
  -d 500ms
```

This is an illustrative configuration, not a universal performance recommendation.

---

# 15. False Positives and Limitations

## 15.1 No Standard Directory Listing

Gobuster cannot enumerate arbitrary unknown filenames through a standard TFTP directory-listing operation.

## 15.2 Filename Assumptions

A wordlist may miss files that use unusual names.

## 15.3 Network Errors

A failed request may be caused by network behavior rather than file absence.

## 15.4 Access Restrictions

A server may deny a request even when the requested resource exists.

## 15.5 Content Is Not Automatically Analyzed

Gobuster's discovery result is not a complete file-content security assessment.

## 15.6 Pattern Expansion

Large pattern files can produce many candidates and unnecessary traffic.

---

# 16. Professional Reporting

A professional report separates observed facts from interpretation.

## 16.1 Finding Template

```text
Finding Title:
Potentially Accessible TFTP File

Target:
TFTP Server:

File Candidate:
Observed Response:

Gobuster Version:
Wordlist:
Command:
Timestamp:

Evidence:
Describe the observed transfer behavior.

Validation:
Explain what was verified within the authorized scope.

Impact:
Describe the demonstrated security impact.

Recommendation:
Restrict TFTP access, limit readable files,
and remove unnecessary exposure.

Confidence:
Confirmed / Unconfirmed / Requires Further Validation.
```

## 16.2 Risk Assessment

Consider:

- File sensitivity.
- Network exposure.
- Access restrictions.
- Business impact.
- Availability of alternative access controls.

A successful file transfer is not automatically a critical vulnerability.

## 16.3 Recommendations

Depending on the demonstrated issue:

- Restrict TFTP to trusted networks.
- Disable unnecessary read access.
- Disable write access unless required.
- Restrict the server's file root.
- Remove sensitive files from accessible locations.
- Monitor TFTP requests.
- Consider a more secure transfer mechanism.

---

# 17. Troubleshooting

## Problem 1 — No Files Discovered

Review:

- Filename candidates.
- File extensions.
- Target configuration.
- Network connectivity.
- TFTP server behavior.

## Problem 2 — All Requests Time Out

Investigate:

- UDP connectivity.
- Firewall rules.
- Server availability.
- Transfer-port handling.
- Timeout configuration.

## Problem 3 — Access Violations

The server may restrict read operations.

Do not attempt to bypass restrictions without explicit authorization.

## Problem 4 — Pattern File Does Not Work

Check:

- File path.
- Pattern syntax.
- Presence of `{GOBUSTER}`.
- Local Gobuster version.

## Problem 5 — Enumeration Is Too Slow

Review:

- Wordlist size.
- Timeout.
- Thread count.
- Delay.
- Network latency.

## Problem 6 — Unexpected Results

Enable debug output:

```bash
gobuster tftp \
  -s 192.0.2.10 \
  -w wordlists/general-files.txt \
  --debug
```

Use the diagnostic output to investigate the behavior.

---

# 18. Practical Exercises

## Exercise 1 — File Categories

Create five candidate filenames for each category:

- Network configuration.
- Backup.
- Firmware.
- Boot.
- Provisioning.

## Exercise 2 — Specialized Wordlists

Create separate files for each category.

Combine them into:

```text
all-tftp-candidates.txt
```

Remove duplicates.

## Exercise 3 — Basic Enumeration

Write a command that uses:

```text
Server: Authorized lab server
Wordlist: all-tftp-candidates.txt
Output: tftp-results.txt
```

## Exercise 4 — Filename Variations

For the base name `router`, generate:

- A `.cfg` variation.
- A `.txt` variation.
- A `.bak` variation.
- A `backup-` prefix variation.

## Exercise 5 — Pattern-Based Enumeration

Create a pattern file containing:

```text
{GOBUSTER}
{GOBUSTER}.cfg
{GOBUSTER}.bak
backup-{GOBUSTER}
```

Calculate the number of generated candidates for a wordlist containing 25 entries.

## Exercise 6 — Response Analysis

Explain the difference between:

- Successful transfer.
- File not found.
- Access violation.
- Timeout.

## Exercise 7 — Security Assessment

Explain why unrestricted access to network configuration backups can be dangerous.

## Exercise 8 — Reporting

Create a report that includes:

- Target.
- Authorization.
- Wordlist.
- Command.
- Observed result.
- Evidence.
- Impact.
- Recommendation.

---

# 19. Knowledge Check

**Question 1:** Why does TFTP enumeration rely on filename wordlists?

A) TFTP requires HTTP headers  
B) TFTP has no standard directory listing operation  
C) TFTP uses DNS records  
D) TFTP only supports binary files

**Question 2:** Which Gobuster mode is used for TFTP file discovery?

A) `dir`  
B) `dns`  
C) `tftp`  
D) `gcs`

**Question 3:** Which option specifies the TFTP server?

A) `-s`  
B) `-u`  
C) `-H`  
D) `-x`

**Question 4:** What does `{GOBUSTER}` represent in a pattern file?

A) Target IP  
B) Current wordlist entry  
C) UDP port  
D) Output filename

**Question 5:** What is the purpose of `-p`?

A) Specify a pattern file  
B) Select a proxy  
C) Change the server port  
D) Enable FTP

**Question 6:** What does a successful TFTP DATA exchange demonstrate?

A) The requested file transfer succeeded  
B) The server is completely secure  
C) All files are publicly accessible  
D) Upload permission is enabled

**Question 7:** What does TFTP ERROR code 2 indicate?

A) File not found  
B) Access violation  
C) Disk full  
D) Unknown transfer ID

**Question 8:** Does a successful read prove that writing is also permitted?

A) Yes  
B) No

**Question 9:** Why should large pattern files be used carefully?

A) They can multiply the number of candidates  
B) They disable UDP  
C) They remove file extensions  
D) They change the server IP

**Question 10:** What should a professional report distinguish?

A) Observed evidence and interpretation  
B) Only the filename  
C) Only the tool version  
D) Guesses and confirmed facts as equivalent

---

# 20. Summary

In this lesson, we explored systematic TFTP file enumeration.

We covered:

- Filename-based discovery.
- TFTP enumeration methodology.
- Common file categories.
- Specialized wordlists.
- Filename variations.
- Extension-based candidate generation.
- Gobuster TFTP commands.
- Pattern-based enumeration.
- Response analysis.
- File discovery versus file access.
- Sensitive file handling.
- Performance optimization.
- Professional reporting.

The central principle:

**TFTP enumeration is only as useful as its candidate generation and evidence analysis. A discovered filename must be evaluated within its actual access and security context.**

---

# 21. Final Key Takeaways

✓ TFTP does not provide standard directory listing.

✓ Gobuster TFTP Mode discovers candidate filenames through wordlists.

✓ Specialized wordlists improve candidate relevance.

✓ File extensions must be included in candidate filenames.

✓ Pattern files use `{GOBUSTER}` for substitution.

✓ Pattern expansion can significantly increase request volume.

✓ Successful transfer demonstrates that the requested read operation succeeded.

✓ File discovery does not prove upload permission.

✓ A timeout does not automatically mean a file is missing.

✓ Sensitive configuration and backup files require careful handling.

✓ Security findings must be supported by evidence.

✓ All testing must remain within authorized scope.

---

# 22. What's Next?

In the next lesson, we will compare Gobuster's cloud storage and TFTP capabilities.

We will examine:

- Amazon S3.
- Google Cloud Storage.
- TFTP.
- Their discovery mechanisms.
- Their access-control models.
- Their security assessment use cases.

**Next Lesson:** `35_Cloud_and_TFTP_Comparison.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster TFTP Source Code](https://github.com/OJ/gobuster/tree/master/gobustertftp)
- [Gobuster TFTP Mode Documentation](https://github.com/OJ/gobuster)
- [Gobuster 3.8.2 TFTP Manual](https://manpages.debian.org/unstable/gobuster/gobuster.1.en.html)
- [RFC 1350 — The TFTP Protocol](https://www.rfc-editor.org/rfc/rfc1350)
- [RFC 2347 — TFTP Option Extension](https://www.rfc-editor.org/rfc/rfc2347)
- [RFC 2348 — TFTP Blocksize Option](https://www.rfc-editor.org/rfc/rfc2348)
- [RFC 2349 — TFTP Timeout Interval and Transfer Size Options](https://www.rfc-editor.org/rfc/rfc2349)
- [Wireshark Documentation](https://www.wireshark.org/docs/)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

