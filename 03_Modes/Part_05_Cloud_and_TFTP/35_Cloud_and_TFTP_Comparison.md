

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 35 — Cloud and TFTP Comparison

---

## Course Information

**Course Number:** 35

**Module:** Part 05 — Cloud and TFTP  
**Difficulty:** Intermediate–Advanced  
**Estimated Reading Time:** 40–50 minutes  
**Prerequisites:** S3 Mode, AWS Bucket Enumeration, GCS Mode, Google Cloud Enumeration, TFTP Mode, TFTP File Enumeration  
**Tool:** Gobuster  
**Category:** Cloud Storage and Network File Transfer

---

# Table of Contents

1. Introduction
2. Understanding the Three Technologies
3. Amazon S3 Overview
4. Google Cloud Storage Overview
5. TFTP Overview
6. Architecture Comparison
7. Enumeration Method Comparison
8. Gobuster Mode Comparison
9. Wordlist Requirements
10. Response Analysis
11. Access Control Comparison
12. Common Security Risks
13. Practical Command Comparison
14. Choosing the Right Mode
15. Professional Assessment Workflow
16. Reporting and Evidence
17. Common Mistakes
18. Troubleshooting
19. Practical Exercises
20. Knowledge Check
21. Final Assessment
22. Summary
23. Final Key Takeaways
24. What's Next?

---

# 1. Introduction

Gobuster supports multiple enumeration techniques.

Some modes focus on web applications, while others focus on DNS, virtual hosts, cloud storage, and network file transfer.

In this lesson, we compare three technologies:

- Amazon S3
- Google Cloud Storage (GCS)
- Trivial File Transfer Protocol (TFTP)

Although all three can involve file discovery, their architectures and security models are fundamentally different.

Understanding these differences helps security professionals select the appropriate enumeration technique.

## 1.1 Learning Objectives

By the end of this lesson, you should be able to:

- Explain the differences between S3, GCS, and TFTP.
- Compare their architectures.
- Understand their discovery mechanisms.
- Select the appropriate Gobuster mode.
- Compare wordlist requirements.
- Interpret access-control responses.
- Identify common security risks.
- Design a professional enumeration workflow.
- Document findings with appropriate evidence.

## 1.2 Important Principle

**File discovery, resource existence, and resource accessibility are three different concepts.**

A discovered resource is not automatically publicly accessible.

This distinction applies to all three technologies.

---

# 2. Understanding the Three Technologies

Before comparing Gobuster modes, we need to understand what each technology does.

| Technology | Purpose | Architecture |
|---|---|---|
| Amazon S3 | Cloud object storage | AWS-managed object storage |
| Google Cloud Storage | Cloud object storage | Google Cloud-managed object storage |
| TFTP | Lightweight file transfer | Client-server network protocol |

## 2.1 Amazon S3

Amazon S3 is an object storage service provided by AWS.

It stores data as objects inside buckets.

Gobuster S3 Mode tests candidate bucket names.

## 2.2 Google Cloud Storage

Google Cloud Storage is an object storage service provided by Google Cloud.

It also organizes data into buckets and objects.

Gobuster GCS Mode tests candidate bucket names.

## 2.3 TFTP

TFTP is a lightweight file transfer protocol.

It uses UDP and does not provide a standard directory listing operation.

Gobuster TFTP Mode tests candidate filenames against a TFTP server.

---

# 3. Amazon S3 Overview

Amazon S3 is designed to store and retrieve objects.

Its main components include:

- AWS account.
- Bucket.
- Object.
- Object key.
- Region.
- Access policies.

## 3.1 Bucket

A bucket is a container for objects.

Example:

```text
company-backups
```

## 3.2 Object

An object represents stored data.

Example:

```text
company-backups/
    reports/
        annual-report.pdf
    backups/
        database-backup.zip
```

## 3.3 Object Key

An object key identifies an object within a bucket.

For example:

```text
reports/annual-report.pdf
```

S3 uses a flat object storage model. The slash-separated structure commonly displayed as folders is based on object key prefixes.

## 3.4 Gobuster S3 Mode

Basic syntax:

```bash
gobuster s3 -w bucket-names.txt
```

Gobuster tests candidate bucket names.

Example wordlist:

```text
company
company-backups
company-storage
company-assets
company-data
```

The objective is to identify candidate S3 buckets.

## 3.5 Important Distinction

Discovering a bucket does not prove that its objects are publicly readable.

AWS evaluates access through its applicable permissions and policies.

---

# 4. Google Cloud Storage Overview

Google Cloud Storage is Google's object storage service.

Its primary components include:

- Google Cloud project.
- Bucket.
- Object.
- Object name.
- IAM permissions.
- Optional access control lists.

## 4.1 Bucket

A bucket is a container for stored objects.

Example:

```text
company-data
```

## 4.2 Object

An object stores data inside a bucket.

Example:

```text
company-data/
    documents/
        report.pdf
    backups/
        backup.zip
```

## 4.3 IAM

Google Cloud uses Identity and Access Management (IAM) to control access to resources.

Depending on configuration, access control lists and other mechanisms may also be relevant.

## 4.4 Gobuster GCS Mode

Basic syntax:

```bash
gobuster gcs -w bucket-names.txt
```

Example wordlist:

```text
company
company-assets
company-backups
company-storage
company-public
```

Gobuster tests candidate bucket names.

## 4.5 Important Distinction

Finding a candidate GCS bucket does not automatically mean that its objects can be accessed.

Google Cloud provides controls such as IAM and Public Access Prevention.

---

# 5. TFTP Overview

TFTP stands for Trivial File Transfer Protocol.

It is a lightweight file transfer protocol defined in RFC 1350.

Unlike cloud object storage, TFTP does not organize resources into cloud-managed buckets.

## 5.1 Common Characteristics

- Uses UDP.
- Initial requests normally use UDP port 69.
- Supports read and write requests.
- Uses DATA and ACK packets.
- Does not provide built-in authentication.
- Does not provide built-in encryption.
- Has no standard directory listing operation.

## 5.2 Gobuster TFTP Mode

Basic syntax:

```bash
gobuster tftp -s 192.0.2.10 -w filenames.txt
```

The target is an illustrative documentation address.

Example wordlist:

```text
config.txt
backup.cfg
firmware.bin
pxelinux.0
startup-config
```

Gobuster tests candidate filenames against the specified TFTP server.

## 5.3 Important Distinction

TFTP enumeration focuses on filenames.

S3 and GCS enumeration focus on bucket names.

---

# 6. Architecture Comparison

The three technologies use different architectures.

## 6.1 Amazon S3 Architecture

```text
+-------------------+
| Gobuster S3 Mode  |
+-------------------+
          |
          | Candidate Bucket Name
          v
+-------------------+
| AWS S3 Service    |
+-------------------+
          |
          v
+-------------------+
| Bucket Evaluation |
+-------------------+
          |
          v
+-------------------+
| Response Analysis |
+-------------------+
```

## 6.2 Google Cloud Storage Architecture

```text
+-------------------+
| Gobuster GCS Mode |
+-------------------+
          |
          | Candidate Bucket Name
          v
+-------------------+
| Google Cloud      |
| Storage           |
+-------------------+
          |
          v
+-------------------+
| Bucket Evaluation |
+-------------------+
          |
          v
+-------------------+
| Response Analysis |
+-------------------+
```

## 6.3 TFTP Architecture

```text
+-------------------+
| Gobuster TFTP     |
+-------------------+
          |
          | Candidate Filename
          v
+-------------------+
| TFTP Server       |
+-------------------+
          |
          v
+-------------------+
| Read Request      |
+-------------------+
          |
          v
+-------------------+
| Protocol Response |
+-------------------+
```

## 6.4 Architecture Differences

| Feature | S3 | GCS | TFTP |
|---|---|---|---|
| Resource | Bucket | Bucket | File |
| Storage Model | Object storage | Object storage | File transfer |
| Provider | AWS | Google Cloud | Depends on server |
| Transport | HTTPS-based API | HTTPS-based API | UDP |
| Initial Port | Usually 443 | Usually 443 | UDP 69 |
| Authentication | AWS authorization mechanisms | Google Cloud IAM and related mechanisms | No built-in authentication |
| Encryption | Supported | Supported | No built-in encryption |

---

# 7. Enumeration Method Comparison

The most important difference is what Gobuster attempts to discover.

## 7.1 S3 Enumeration

Input:

```text
bucket-names.txt
```

Example:

```text
company
company-backups
company-assets
```

Target:

```text
Amazon S3
```

Objective:

Identify candidate bucket names.

## 7.2 GCS Enumeration

Input:

```text
bucket-names.txt
```

Example:

```text
company
company-storage
company-public
```

Target:

```text
Google Cloud Storage
```

Objective:

Identify candidate bucket names.

## 7.3 TFTP Enumeration

Input:

```text
filenames.txt
```

Example:

```text
config.txt
backup.cfg
firmware.bin
```

Target:

```text
TFTP Server
```

Objective:

Identify candidate filenames.

## 7.4 Comparison

| Feature | S3 | GCS | TFTP |
|---|---|---|---|
| Enumeration Target | Bucket names | Bucket names | Filenames |
| Wordlist Content | Bucket candidates | Bucket candidates | File candidates |
| Resource Discovery | Cloud bucket | Cloud bucket | Server file |
| Directory Listing | Not the discovery mechanism | Not the discovery mechanism | Not standardized |
| Network Model | Cloud API | Cloud API | UDP-based protocol |

---

# 8. Gobuster Mode Comparison

The following commands represent the basic syntax documented by Gobuster.

## 8.1 S3 Mode

```bash
gobuster s3 -w bucket-names.txt
```

Purpose:

Candidate Amazon S3 bucket discovery.

## 8.2 GCS Mode

```bash
gobuster gcs -w bucket-names.txt
```

Purpose:

Candidate Google Cloud Storage bucket discovery.

## 8.3 TFTP Mode

```bash
gobuster tftp \
  -s 192.0.2.10 \
  -w filenames.txt
```

Purpose:

Candidate TFTP filename discovery.

## 8.4 Common Global Options

Depending on the mode and Gobuster version, common global options include:

| Option | Purpose |
|---|---|
| `-w` | Wordlist |
| `-t` | Number of threads |
| `-d` | Delay between requests per thread |
| `--timeout` | Request timeout |
| `-o` | Output file |
| `--debug` | Debug output |
| `-q` | Quiet mode |
| `-nc` | Disable colors |

Always verify mode-specific options using:

```bash
gobuster s3 --help
gobuster gcs --help
gobuster tftp --help
```

---

# 9. Wordlist Requirements

Wordlist design depends on the resource being discovered.

## 9.1 S3 Wordlists

S3 candidate names may be based on:

- Organization name.
- Application name.
- Project name.
- Environment.
- Department.
- Backup purpose.

Example:

```text
company
company-assets
company-backups
company-logs
company-reports
company-production
```

## 9.2 GCS Wordlists

GCS candidate names may be based on:

- Organization name.
- Project naming conventions.
- Application purpose.
- Environment.
- Deployment structure.

Example:

```text
company
company-data
company-storage
company-analytics
company-backup
```

## 9.3 TFTP Wordlists

TFTP candidates are filenames.

Example:

```text
config.txt
network.conf
startup-config
firmware.bin
pxelinux.0
backup.cfg
```

## 9.4 Wordlist Comparison

| Property | S3 | GCS | TFTP |
|---|---|---|---|
| Candidate Type | Bucket name | Bucket name | Filename |
| Naming Context | Organization/project | Organization/project | Device/application |
| Extensions | Usually not central to bucket discovery | Usually not central to bucket discovery | Often important |
| Pattern Expansion | Useful for naming candidates | Useful for naming candidates | Useful for filename variants |

## 9.5 Professional Recommendation

Do not use the same wordlist blindly across all three modes.

Build candidate lists based on the actual target technology.

---

# 10. Response Analysis

Response interpretation is critical.

A response should not be treated as definitive evidence without considering the relevant protocol and authorization model.

## 10.1 S3 Responses

S3 operations may produce different outcomes depending on the request and permissions.

Examples:

- Successful response.
- Access Denied.
- No Such Bucket.
- Redirect or endpoint-related response.

A `403 Forbidden` response is not sufficient by itself to establish every detail about bucket existence or object accessibility.

## 10.2 GCS Responses

GCS requests can also produce:

- Successful responses.
- Permission errors.
- Missing-resource errors.
- Authentication-related errors.

Interpret them in the context of the operation being performed.

## 10.3 TFTP Responses

TFTP uses protocol error codes.

| Code | Meaning |
|---|---|
| 1 | File not found |
| 2 | Access violation |
| 3 | Disk full or allocation exceeded |
| 4 | Illegal operation |
| 5 | Unknown transfer ID |
| 6 | File already exists |
| 7 | No such user |

## 10.4 Evidence-Based Interpretation

Separate the following questions:

1. Was a resource identified?
2. Did the requested operation succeed?
3. Was the resource content accessible?
4. Was the resource sensitive?
5. Was the access unauthorized?

These questions should not be combined into one conclusion.

---

# 11. Access Control Comparison

Access control is one of the most important differences between the technologies.

## 11.1 Amazon S3

S3 uses several access-management mechanisms.

These include:

- IAM identity-based policies.
- Bucket policies.
- Access Control Lists (ACLs), where enabled.
- Access Points.
- Block Public Access settings.

Modern S3 deployments commonly use policies with ACLs disabled through Bucket owner enforced Object Ownership.

AWS recommends keeping public access blocked unless public access is explicitly required.

## 11.2 Google Cloud Storage

GCS supports:

- IAM policies.
- Access Control Lists, where applicable.
- Public Access Prevention.
- Signed URLs.
- Other access restrictions.

Public Access Prevention can prevent public access through the `allUsers` and `allAuthenticatedUsers` principals.

## 11.3 TFTP

TFTP does not provide built-in user authentication.

Security controls depend on:

- Server configuration.
- Filesystem permissions.
- Network segmentation.
- Firewall policies.
- Read/write restrictions.

## 11.4 Comparison

| Security Feature | S3 | GCS | TFTP |
|---|---|---|---|
| Built-in Cloud IAM | Yes | Yes | No |
| Built-in Authentication Model | AWS authorization | Google Cloud authorization | No built-in authentication |
| Encryption Support | Yes | Yes | No built-in encryption |
| Public Access Controls | Block Public Access | Public Access Prevention | Server/network configuration |
| Resource-Level Policies | Yes | Yes | Depends on implementation |

---

# 12. Common Security Risks

Each technology introduces different security concerns.

## 12.1 Amazon S3 Risks

Potential issues:

- Publicly exposed buckets.
- Excessive bucket permissions.
- Overly permissive bucket policies.
- Sensitive backup objects.
- Unnecessary cross-account access.
- Misconfigured object access.

## 12.2 Google Cloud Storage Risks

Potential issues:

- Publicly accessible buckets.
- Excessive IAM permissions.
- Unnecessary public principals.
- Exposed backups.
- Inadequate object access restrictions.
- Misconfigured signed URL usage.

## 12.3 TFTP Risks

Potential issues:

- Unrestricted file reads.
- Unrestricted file writes.
- Exposed network configuration.
- Insecure firmware distribution.
- Unnecessary network exposure.
- Lack of encryption.

## 12.4 Risk Comparison

| Risk | S3 | GCS | TFTP |
|---|---|---|---|
| Public Data Exposure | Yes | Yes | Yes |
| Sensitive Backup Exposure | Yes | Yes | Yes |
| Excessive Permissions | Yes | Yes | Configuration-dependent |
| Missing Built-in Authentication | No | No | Yes |
| Unencrypted Transfer by Protocol | No | No | Yes |
| Unauthorized File Upload | Permission-dependent | Permission-dependent | Configuration-dependent |

---

# 13. Practical Command Comparison

This section demonstrates the syntax differences.

All examples are for authorized lab environments.

## 13.1 S3

Create a candidate list:

```text
s3-candidates.txt
```

Contents:

```text
company-assets
company-backups
company-data
```

Command:

```bash
gobuster s3 \
  -w s3-candidates.txt \
  -o s3-results.txt
```

## 13.2 GCS

Create:

```text
gcs-candidates.txt
```

Contents:

```text
company-storage
company-analytics
company-public
```

Command:

```bash
gobuster gcs \
  -w gcs-candidates.txt \
  -o gcs-results.txt
```

## 13.3 TFTP

Create:

```text
tftp-candidates.txt
```

Contents:

```text
config.txt
backup.cfg
firmware.bin
pxelinux.0
```

Command:

```bash
gobuster tftp \
  -s 192.0.2.10 \
  -w tftp-candidates.txt \
  -o tftp-results.txt
```

## 13.4 Compare the Results

| Mode | Input | Target | Output |
|---|---|---|---|
| S3 | Bucket names | AWS S3 | Candidate buckets |
| GCS | Bucket names | Google Cloud Storage | Candidate buckets |
| TFTP | Filenames | TFTP server | Candidate files |

---

# 14. Choosing the Right Mode

The correct mode depends on the target.

## 14.1 When to Use S3 Mode

Use S3 Mode when the authorized assessment concerns Amazon S3 bucket discovery.

Examples:

- AWS storage assessment.
- S3 naming convention review.
- Authorized bucket exposure assessment.

## 14.2 When to Use GCS Mode

Use GCS Mode when the authorized assessment concerns Google Cloud Storage.

Examples:

- Google Cloud storage assessment.
- GCS bucket discovery.
- Authorized storage exposure review.

## 14.3 When to Use TFTP Mode

Use TFTP Mode when the authorized assessment concerns a TFTP server.

Examples:

- Network infrastructure assessment.
- Device provisioning review.
- TFTP file exposure assessment.

## 14.4 Decision Table

| Target | Recommended Mode |
|---|---|
| Amazon S3 | `s3` |
| Google Cloud Storage | `gcs` |
| TFTP server | `tftp` |
| Web directories | `dir` |
| DNS subdomains | `dns` |
| Virtual hosts | `vhost` |
| Custom request fuzzing | `fuzz` |

---

# 15. Professional Assessment Workflow

A professional assessment should follow a repeatable process.

## Phase 1 — Define Scope

Identify:

- Authorized target.
- Target technology.
- Testing permissions.
- Permitted operations.
- Time window.
- Data-handling requirements.

## Phase 2 — Identify the Technology

Determine whether the target is:

- Amazon S3.
- Google Cloud Storage.
- TFTP.

Do not select a mode based only on the fact that the target stores files.

## Phase 3 — Prepare Wordlists

Use technology-specific candidates.

For example:

```text
wordlists/
    s3-buckets.txt
    gcs-buckets.txt
    tftp-files.txt
```

## Phase 4 — Verify Gobuster

```bash
gobuster version
```

Inspect the selected mode:

```bash
gobuster s3 --help
gobuster gcs --help
gobuster tftp --help
```

## Phase 5 — Perform Controlled Enumeration

Use the appropriate mode and conservative settings.

## Phase 6 — Analyze Results

Separate:

- Discovered resources.
- Accessible resources.
- Permission errors.
- Missing resources.
- Uncertain results.

## Phase 7 — Validate

Perform only the validation operations authorized by the assessment.

Do not upload, overwrite, delete, or modify resources unless explicitly permitted.

## Phase 8 — Report

Document:

- Technology.
- Target.
- Gobuster version.
- Wordlist.
- Command.
- Results.
- Evidence.
- Impact.
- Recommendations.

---

# 16. Reporting and Evidence

A good report should be reproducible and evidence-based.

## 16.1 General Report Template

```text
Assessment Title:

Target:
Technology:
Gobuster Mode:

Authorization:
Assessment Date:

Gobuster Version:
Wordlist:
Command:

Discovered Resource:

Observed Response:

Access Status:

Evidence:

Security Impact:

Risk Level:

Recommendation:

Conclusion:
```

## 16.2 S3 Finding Example

```text
Technology: Amazon S3
Mode: S3

Observation:
A candidate bucket was identified during
authorized enumeration.

Validation:
The permitted read operation was evaluated.

Impact:
Describe the demonstrated exposure.

Recommendation:
Review bucket policies and Block Public Access settings.
```

## 16.3 GCS Finding Example

```text
Technology: Google Cloud Storage
Mode: GCS

Observation:
A candidate bucket was identified.

Validation:
Access behavior was evaluated within the
approved assessment scope.

Impact:
Describe the demonstrated exposure.

Recommendation:
Review IAM permissions and Public Access Prevention.
```

## 16.4 TFTP Finding Example

```text
Technology: TFTP
Mode: TFTP

Observation:
A candidate filename was identified.

Validation:
The permitted read operation was evaluated.

Impact:
Describe the demonstrated file exposure.

Recommendation:
Restrict network access and limit readable files.
```

---

# 17. Common Mistakes

## Mistake 1 — Using the Wrong Mode

S3, GCS, and TFTP have different discovery mechanisms.

## Mistake 2 — Reusing the Same Wordlist

Bucket names and TFTP filenames are not interchangeable.

## Mistake 3 — Treating Discovery as Public Access

A discovered resource may still require authentication or authorization.

## Mistake 4 — Misinterpreting HTTP 403

Access Denied does not automatically prove that a resource is publicly accessible or that every resource operation is permitted.

## Mistake 5 — Ignoring TFTP Transfer Ports

TFTP uses transfer identifiers after the initial request.

## Mistake 6 — Ignoring Cloud Access Policies

Bucket discovery alone does not evaluate the complete access-control configuration.

## Mistake 7 — Excessive Enumeration

Large wordlists and unnecessary concurrency can generate excessive traffic.

## Mistake 8 — Reporting Unsupported Conclusions

Only report what the available evidence demonstrates.

---

# 18. Troubleshooting

## Problem 1 — Incorrect Mode

Check:

```bash
gobuster help
```

Select the mode that matches the technology.

## Problem 2 — No Cloud Buckets Discovered

Review:

- Candidate naming conventions.
- Wordlist quality.
- Provider-specific behavior.
- Network connectivity.
- Gobuster version.

## Problem 3 — TFTP Requests Time Out

Review:

- UDP connectivity.
- Server availability.
- Firewall behavior.
- Transfer-port handling.
- Timeout configuration.

## Problem 4 — Access Denied

Review the authorization context.

Do not attempt to bypass restrictions without explicit permission.

## Problem 5 — Unexpected Results

Use:

```bash
gobuster MODE --help
```

and:

```bash
gobuster MODE --debug
```

Replace `MODE` with the selected mode.

---

# 19. Practical Exercises

## Exercise 1 — Technology Identification

Identify the correct technology for each scenario:

1. An AWS-hosted object storage bucket.
2. A Google Cloud storage bucket.
3. A network device exposing a TFTP service.
4. A server containing files accessible through HTTP.

## Exercise 2 — Mode Selection

Write the appropriate Gobuster mode for:

- Amazon S3.
- Google Cloud Storage.
- TFTP.
- Web directory enumeration.

## Exercise 3 — Wordlist Design

Create three separate files:

```text
s3-buckets.txt
gcs-buckets.txt
tftp-files.txt
```

Add at least five relevant candidates to each.

## Exercise 4 — Command Construction

Write a basic Gobuster command for each technology.

Requirements:

- S3: use `s3-buckets.txt`.
- GCS: use `gcs-buckets.txt`.
- TFTP: use `tftp-files.txt` and an authorized lab server.

## Exercise 5 — Response Interpretation

Explain why the following observations are not equivalent:

- Bucket discovered.
- Bucket objects readable.
- TFTP filename identified.
- TFTP file successfully transferred.

## Exercise 6 — Access Control

Compare:

- AWS IAM and bucket policies.
- Google Cloud IAM and Public Access Prevention.
- TFTP server permissions and network restrictions.

## Exercise 7 — Risk Analysis

Identify two security risks for each technology.

## Exercise 8 — Reporting

Create one professional report template that can be adapted to all three technologies.

---

# 20. Knowledge Check

**Question 1:** Which Gobuster mode is used for Amazon S3?

A) `gcs`  
B) `s3`  
C) `tftp`  
D) `dir`

**Question 2:** Which Gobuster mode is used for Google Cloud Storage?

A) `dns`  
B) `dir`  
C) `gcs`  
D) `vhost`

**Question 3:** Which Gobuster mode tests filenames against a TFTP server?

A) `tftp`  
B) `s3`  
C) `fuzz`  
D) `dns`

**Question 4:** What does S3 store?

A) Only directories  
B) Objects inside buckets  
C) DNS records  
D) UDP packets

**Question 5:** What is the primary discovery target in GCS Mode?

A) Filenames  
B) Subdomains  
C) Bucket names  
D) HTTP headers

**Question 6:** Which protocol does TFTP use?

A) TCP  
B) UDP  
C) SMTP  
D) SSH

**Question 7:** Does discovering an S3 bucket prove that its objects are publicly readable?

A) Yes  
B) No

**Question 8:** Which Google Cloud feature can prevent public access?

A) Public Access Prevention  
B) TFTP Access Control  
C) FTP Encryption  
D) DNS Wildcard Detection

**Question 9:** Which of the following does TFTP lack by default?

A) DATA packets  
B) UDP transport  
C) Built-in authentication  
D) File transfer

**Question 10:** What should determine the Gobuster mode selection?

A) Wordlist size alone  
B) Target technology  
C) Operating system theme  
D) Output filename

---

# 21. Final Assessment

Complete the following tasks to demonstrate your understanding of Gobuster's cloud and TFTP modes.

## Task 1 — Explain the Technologies

Write a short explanation of:

- Amazon S3.
- Google Cloud Storage.
- TFTP.

## Task 2 — Compare Their Architectures

Describe how their resource models differ.

## Task 3 — Build Wordlists

Create separate candidate lists for:

- S3 bucket names.
- GCS bucket names.
- TFTP filenames.

## Task 4 — Write Commands

Prepare one basic command for each mode.

## Task 5 — Interpret Results

Explain the difference between resource discovery and successful access.

## Task 6 — Security Review

Identify the most important access-control risks for each technology.

## Task 7 — Write a Report

Create a concise assessment report containing:

- Scope.
- Tool version.
- Mode.
- Wordlist.
- Command.
- Evidence.
- Impact.
- Recommendation.

## Completion Criteria

You should be able to:

- Select the correct mode.
- Build an appropriate wordlist.
- Construct a valid command.
- Explain the discovery process.
- Interpret results accurately.
- Identify relevant security controls.
- Produce an evidence-based report.

---

# 22. Summary

In this lesson, we compared Gobuster's S3, GCS, and TFTP modes.

We covered:

- Amazon S3 architecture.
- Google Cloud Storage architecture.
- TFTP architecture.
- Resource discovery mechanisms.
- Bucket and filename enumeration.
- Wordlist requirements.
- Gobuster command syntax.
- Response analysis.
- Access-control differences.
- Security risks.
- Professional assessment workflows.
- Reporting and evidence.

The central principle:

**S3 and GCS modes discover candidate cloud storage buckets, while TFTP Mode discovers candidate filenames on a TFTP server. Correct mode selection requires understanding the target technology and its access-control model.**

---

# 23. Final Key Takeaways

✓ S3 is an AWS object storage service.

✓ GCS is a Google Cloud object storage service.

✓ TFTP is a lightweight file transfer protocol.

✓ Gobuster S3 Mode tests candidate bucket names.

✓ Gobuster GCS Mode tests candidate bucket names.

✓ Gobuster TFTP Mode tests candidate filenames.

✓ S3 and GCS use cloud access-control mechanisms.

✓ TFTP does not provide built-in authentication or encryption.

✓ Bucket discovery does not prove public object access.

✓ Filename discovery does not automatically prove successful file transfer.

✓ Response interpretation must be evidence-based.

✓ Wordlists should match the target technology.

✓ Professional assessments require authorization, documentation, and controlled validation.

---

# 24. What's Next?

Congratulations!

You have completed the 35 lessons in:

**03 — Gobuster Modes**

You have studied:

- Mode architecture.
- Directory enumeration.
- DNS enumeration.
- Virtual host discovery.
- Fuzzing.
- S3 enumeration.
- Google Cloud Storage enumeration.
- TFTP file discovery.

The next stage of Gobuster Master Academy moves beyond individual modes and focuses on practical workflows, integrated techniques, and realistic security assessment scenarios.

**Next Module:** `04 — Practical Labs`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster Releases](https://github.com/OJ/gobuster/releases)
- [Gobuster S3 Mode Source](https://github.com/OJ/gobuster/tree/master/gobusters3)
- [Gobuster GCS Mode Source](https://github.com/OJ/gobuster/tree/master/gobustergcs)
- [Gobuster TFTP Mode Source](https://github.com/OJ/gobuster/tree/master/gobustertftp)
- [AWS S3 Access Management](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-management.html)
- [AWS S3 Bucket Policies](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-policies.html)
- [Google Cloud Storage Access Control](https://docs.cloud.google.com/storage/docs/access-control)
- [RFC 1350 — The TFTP Protocol](https://www.rfc-editor.org/rfc/rfc1350)
- [Wireshark Documentation](https://www.wireshark.org/docs/)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

