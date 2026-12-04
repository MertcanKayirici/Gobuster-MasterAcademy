

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 31 — GCS Mode

---

## Course Information

**Course Number:** 31

**Module:** Part 05 — Cloud and TFTP  
**Difficulty:** Intermediate  
**Estimated Reading Time:** 35–45 minutes  
**Prerequisites:** S3 Mode, AWS Bucket Enumeration, Command Syntax  
**Tool:** Gobuster  
**Category:** Google Cloud Storage Enumeration

---

# Table of Contents

1. Introduction to GCS Mode
2. Understanding Google Cloud Storage
3. Understanding Buckets and Objects
4. GCS vs Amazon S3
5. How Gobuster GCS Mode Works
6. GCS Bucket Naming
7. Installing and Verifying Gobuster
8. Basic GCS Enumeration
9. Understanding GCS Responses
10. Public and Private Buckets
11. GCS Access Control
12. Wordlist Preparation
13. Performance and Request Management
14. Practical Scenarios
15. Professional Enumeration Workflow
16. Common Mistakes
17. Troubleshooting
18. Practical Exercises
19. Knowledge Check
20. Summary
21. Final Key Takeaways
22. What's Next?

---

# 1. Introduction to GCS Mode

Modern applications frequently rely on cloud storage services.

Amazon S3 is one popular option, but it is not the only object storage platform.

Google Cloud provides **Google Cloud Storage (GCS)**.

Organizations use GCS to store:

- Application assets.
- Images and documents.
- Backups.
- Logs.
- Static website content.
- Data exports.
- Machine learning datasets.
- Application-generated files.

Gobuster includes GCS Mode to help identify candidate Google Cloud Storage buckets.

This makes it useful during authorized cloud security assessments.

## 1.1 Learning Objectives

By the end of this lesson, you should be able to:

- Explain Google Cloud Storage.
- Understand buckets and objects.
- Distinguish GCS from Amazon S3.
- Explain Gobuster GCS Mode.
- Prepare bucket-name wordlists.
- Perform basic GCS enumeration.
- Interpret common responses.
- Understand public and private access.
- Recognize enumeration limitations.
- Document GCS assessment results.

## 1.2 Authorization

Only test cloud resources that you own or have explicit permission to assess.

Identifying a bucket does not grant permission to access its contents.

Do not download, modify, upload, or delete objects outside your authorized scope.

---

# 2. Understanding Google Cloud Storage

Google Cloud Storage is an object storage service provided by Google Cloud.

It allows applications and organizations to store and retrieve data.

A simplified architecture:

```text
Google Cloud
     |
     +-- Project A
     |      |
     |      +-- Bucket: application-assets
     |      |       |
     |      |       +-- logo.png
     |      |       +-- banner.jpg
     |      |
     |      +-- Bucket: application-backups
     |              |
     |              +-- backup.zip
     |
     +-- Project B
            |
            +-- Bucket: static-content
                    |
                    +-- index.html
                    +-- style.css
```

## 2.1 Google Cloud Project

A Google Cloud project provides an organizational boundary for cloud resources.

Projects can contain resources such as:

- Storage buckets.
- Compute instances.
- Cloud Functions.
- Databases.
- Networking resources.

A project ID is different from a bucket name.

## 2.2 Storage Bucket

A bucket is a container that stores objects.

Example:

```text
application-assets
```

## 2.3 Object

An object represents stored data.

Example:

```text
images/logo.png
```

## 2.4 Object Name

An object name identifies an object within a bucket.

Example:

```text
documents/report.pdf
```

As with Amazon S3, object names may resemble filesystem paths without necessarily representing traditional directories.

---

# 3. Understanding Buckets and Objects

A bucket contains objects and their associated metadata.

Example:

```text
Bucket: example-assets

Objects:
    images/logo.png
    images/banner.jpg
    documents/manual.pdf
    css/style.css
    js/application.js
```

## 3.1 Bucket Responsibilities

A bucket provides a location for storing objects.

Its configuration can include:

- Location.
- Storage class.
- Access controls.
- Lifecycle configuration.
- Retention settings.
- Encryption configuration.

## 3.2 Object Responsibilities

An object contains stored data and metadata.

Examples include:

- Images.
- Documents.
- Archives.
- Application files.
- Logs.

## 3.3 Why Bucket Enumeration Matters

Bucket names can reveal information about:

- Application architecture.
- Development environments.
- Internal projects.
- Deployment infrastructure.
- Storage purposes.

However, a recognizable name does not prove ownership or exposure.

---

# 4. GCS vs Amazon S3

Both services provide object storage, but they belong to different cloud platforms.

<text> </text>

| Feature | Amazon S3 | Google Cloud Storage |
|---|---|---|
| Provider | AWS | Google Cloud |
| Container | Bucket | Bucket |
| Stored data | Objects | Objects |
| Organizational boundary | AWS Account | Google Cloud Project |
| Identity management | AWS IAM | Google Cloud IAM |
| Enumeration mode | S3 | GCS |
| Main purpose | Object storage | Object storage |

## 4.1 Similarities

Both platforms support:

- Bucket-based storage.
- Object retrieval.
- Access control.
- Regional storage options.
- Lifecycle management.
- Public and restricted access configurations.

## 4.2 Differences

The services use different:

- Authentication systems.
- IAM policy models.
- API endpoints.
- Resource organization.
- Configuration mechanisms.

Understanding these differences is important when performing cloud assessments.

---

# 5. How Gobuster GCS Mode Works

Gobuster GCS Mode tests candidate bucket names against Google Cloud Storage.

Conceptually:

```text
Wordlist
   |
   v
Candidate Bucket Names
   |
   v
GCS Requests
   |
   v
Google Cloud Responses
   |
   v
Gobuster Result Classification
```

## 5.1 Candidate Testing

Example wordlist:

```text
example-assets
example-backups
example-logs
example-static
example-development
```

Gobuster processes these candidate names using its GCS implementation.

## 5.2 What Can It Discover?

GCS Mode helps identify candidate bucket names that may exist.

It does not automatically provide a complete analysis of:

- Bucket IAM policies.
- Project IAM permissions.
- Organization policies.
- Object-level permissions.
- Service account access.
- Audit logs.

## 5.3 Discovery Is Not Permission Validation

Keep these questions separate:

1. Does the bucket exist?
2. Can an anonymous user list objects?
3. Can an anonymous user retrieve objects?
4. Can an anonymous user upload objects?
5. Can an anonymous user delete objects?

Each question concerns a different security property.

---

# 6. GCS Bucket Naming

GCS bucket names must satisfy Google's naming requirements.

Common requirements include:

- Names must be between 3 and 63 characters.
- Names generally use lowercase letters, numbers, hyphens, underscores, and periods subject to applicable naming rules.
- Names must begin and end with an allowed character.
- Names must satisfy Google's domain and naming restrictions.
- Bucket names must be globally unique within the relevant namespace.

Some naming restrictions depend on the specific bucket configuration and current Google Cloud requirements.

Always consult the official documentation before preparing a large candidate list.

## 6.1 Example Names

Illustrative candidates:

```text
example-assets
example-backups
example-logs
example-static
example-development
```

## 6.2 Invalid or Problematic Candidates

Examples:

```text
Example-Assets
ab
example assets
```

These examples include uppercase characters, an insufficiently short name, or a space.

## 6.3 Naming Conventions

Organizations may use:

```text
company-assets
company-backups
company-production
company-development
```

These are naming conventions, not proof that the buckets exist.

---

# 7. Installing and Verifying Gobuster

Gobuster can be installed through supported Linux package managers or its official installation methods.

## 7.1 Verify Installation

```bash
gobuster version
```

## 7.2 Check GCS Mode

```bash
gobuster gcs --help
```

## 7.3 Check Available Modes

```bash
gobuster help
```

Verify that your installed release supports GCS Mode.

## 7.4 Version Compatibility

Gobuster options can change between releases.

Use the local help output as the authoritative reference for your installed version.

---

# 8. Basic GCS Enumeration

The general command structure is:

```bash
gobuster gcs -w wordlist.txt
```

## 8.1 Create a Wordlist

```bash
nano gcs-buckets.txt
```

Example contents:

```text
example-assets
example-backups
example-logs
example-static
example-development
example-production
```

## 8.2 Execute Enumeration

```bash
gobuster gcs -w gcs-buckets.txt
```

Gobuster processes the candidate names and reports results according to its GCS Mode implementation.

## 8.3 Save Results

```bash
gobuster gcs \
  -w gcs-buckets.txt \
  -o gcs-results.txt
```

## 8.4 Command Breakdown

| Component | Purpose |
|---|---|
| `gobuster` | Starts Gobuster |
| `gcs` | Selects Google Cloud Storage Mode |
| `-w` | Specifies the wordlist |
| `-o` | Saves output |

Check your installed version's help for exact option support.

---

# 9. Understanding GCS Responses

Cloud storage responses need careful interpretation.

## 9.1 HTTP 200

A successful response indicates that the requested operation succeeded.

However, determine exactly which operation was performed.

A successful bucket-listing request and a successful object retrieval request demonstrate different capabilities.

## 9.2 HTTP 403

A `403 Forbidden` response indicates that the requested operation was not authorized.

It does not automatically prove that a bucket exists.

Interpret the response together with the request and endpoint behavior.

## 9.3 HTTP 404

A `404 Not Found` response may indicate that the requested resource does not exist.

However, confirm that the endpoint and request were correct.

## 9.4 HTTP 301

A redirect may be associated with endpoint or resource-location behavior.

Do not automatically interpret it as a successful discovery result.

## 9.5 Response Interpretation

| Response | Possible Meaning |
|---|---|
| 200 | Requested operation succeeded |
| 301 | Redirect or endpoint behavior |
| 403 | Requested operation denied |
| 404 | Resource not found |
| 5xx | Server-side error |

The exact meaning depends on the request and service response.

---

# 10. Public and Private Buckets

GCS supports different access configurations.

## 10.1 Private Bucket

A private bucket restricts access to authorized identities.

Example:

```text
Bucket: company-backups

Anonymous listing: Denied
Anonymous object retrieval: Denied
```

## 10.2 Publicly Accessible Bucket

A bucket or its objects may be accessible to unauthenticated users.

Example:

```text
Bucket: public-assets

Anonymous listing: Allowed
Anonymous object retrieval: Allowed
```

Public accessibility can vary by permission and object.

## 10.3 Important Distinction

A bucket can prevent listing while still allowing access to individual objects when their names are known.

Therefore:

- Listing permission.
- Object retrieval permission.
- Object creation permission.
- Object deletion permission.

must be assessed separately.

---

# 11. GCS Access Control

Google Cloud Storage uses Google Cloud IAM and related access-control mechanisms.

## 11.1 IAM

Identity and Access Management defines which identities can perform which operations.

Identities can include:

- Users.
- Groups.
- Service accounts.
- Other principals.

## 11.2 Bucket-Level Permissions

Permissions can be granted at the bucket level.

They determine which operations are permitted on resources in that bucket.

## 11.3 Uniform Bucket-Level Access

Uniform bucket-level access allows access to be managed through IAM rather than combining IAM with object ACLs.

This can simplify access management.

## 11.4 Public Access Prevention

Google Cloud provides Public Access Prevention to help prevent public exposure.

It can be enforced through applicable organization, project, and bucket configurations.

## 11.5 Gobuster's Limitation

Gobuster GCS Mode is an enumeration feature.

It does not replace an authorized Google Cloud configuration audit.

For a full assessment, review:

- IAM policies.
- Bucket configuration.
- Public Access Prevention.
- Uniform bucket-level access.
- Object access permissions.
- Audit logs.

---

# 12. Wordlist Preparation

A good wordlist should reflect the target's naming conventions.

## 12.1 Organization-Based Candidates

```text
example-assets
example-backups
example-logs
example-data
```

## 12.2 Application-Based Candidates

```text
portal-assets
api-storage
dashboard-files
mobile-uploads
```

## 12.3 Environment-Based Candidates

```text
example-dev
example-test
example-staging
example-production
```

## 12.4 Clean the Wordlist

Remove duplicates:

```bash
sort -u gcs-buckets.txt -o gcs-buckets.txt
```

Count entries:

```bash
wc -l gcs-buckets.txt
```

Inspect contents:

```bash
cat gcs-buckets.txt
```

## 12.5 Separate Candidate Categories

For larger authorized assessments:

```text
wordlists/
    organizations.txt
    applications.txt
    environments.txt
    purposes.txt
    final-gcs-candidates.txt
```

This improves reproducibility and makes the candidate-generation process easier to understand.

---

# 13. Performance and Request Management

Cloud enumeration should be controlled.

Consider:

- Candidate count.
- Network latency.
- Request failures.
- Service behavior.
- Assessment restrictions.

## 13.1 Start Small

Begin with a small candidate list.

```bash
gobuster gcs -w small-list.txt
```

## 13.2 Monitor Execution

Record:

```text
Total Candidates:
Interesting Results:
Errors:
Execution Time:
Notes:
```

## 13.3 Avoid Excessive Requests

Use relevant candidates instead of generating huge random wordlists.

Respect the organization's testing window and traffic restrictions.

---

# 14. Practical Scenarios

All scenarios use illustrative names. Live testing must be restricted to authorized resources.

## Scenario 1 — Basic GCS Enumeration

Wordlist:

```text
training-assets
training-backups
training-logs
training-static
```

Command:

```bash
gobuster gcs -w gcs-buckets.txt
```

Objective:

Understand how GCS Mode processes candidate bucket names.

## Scenario 2 — Organization-Based Enumeration

Wordlist:

```text
example-assets
example-backups
example-logs
example-development
example-production
```

Command:

```bash
gobuster gcs \
  -w organization-buckets.txt \
  -o organization-gcs-results.txt
```

Objective:

Use naming conventions to create a relevant candidate list.

## Scenario 3 — Wordlist Cleanup

```bash
sort -u gcs-buckets.txt -o gcs-buckets.txt
```

Then:

```bash
gobuster gcs -w gcs-buckets.txt
```

Objective:

Remove duplicate candidates before testing.

## Scenario 4 — Result Documentation

Record:

```text
Candidate:
Observed Response:
Existence Assessment:
Anonymous Listing:
Anonymous Object Retrieval:
Validation:
```

Objective:

Separate discovery from access-control analysis.

---

# 15. Professional Enumeration Workflow

## Phase 1 — Authorization

Confirm:

- Target organization.
- Approved Google Cloud projects.
- Authorized resources.
- Testing restrictions.
- Reporting requirements.

## Phase 2 — Naming Research

Identify:

- Organization identifiers.
- Application names.
- Environment labels.
- Known naming conventions.

## Phase 3 — Wordlist Preparation

Prepare a relevant candidate list.

Remove duplicates and invalid entries.

## Phase 4 — Tool Verification

```bash
gobuster version
gobuster gcs --help
```

## Phase 5 — Enumeration

```bash
gobuster gcs \
  -w gcs-buckets.txt \
  -o gcs-results.txt
```

## Phase 6 — Result Classification

Separate:

- Potentially existing buckets.
- Inaccessible buckets.
- Accessible resources.
- Uncertain responses.
- Invalid candidates.

## Phase 7 — Authorized Validation

Determine which operations are accessible.

Do not modify or delete resources unless explicitly authorized.

## Phase 8 — Reporting

Document:

```text
Finding:
Bucket Name:
Evidence:
Observed Response:
Operation Tested:
Access Level:
Security Impact:
Recommendation:
```

---

# 16. Common Mistakes

## Mistake 1 — Confusing GCS and S3

Both are object storage services, but their authentication and configuration models differ.

## Mistake 2 — Assuming Bucket Discovery Proves Public Access

Existence and accessibility are separate properties.

## Mistake 3 — Using Invalid Bucket Names

Invalid candidates waste requests.

## Mistake 4 — Ignoring Project Context

A bucket name alone does not establish which organization owns it.

## Mistake 5 — Treating Every 403 as Proof of Existence

Response behavior must be validated.

## Mistake 6 — Ignoring Object-Level Permissions

Bucket listing and object retrieval are different capabilities.

## Mistake 7 — Treating Gobuster as a Complete Cloud Audit

GCS Mode is focused on enumeration, not full configuration analysis.

---

# 17. Troubleshooting

## Problem 1 — GCS Mode Is Not Recognized

Check:

```bash
gobuster help
gobuster version
```

Install a release that supports GCS Mode if necessary.

## Problem 2 — No Results

Review:

- Candidate names.
- Wordlist quality.
- Network connectivity.
- Tool version.
- Naming assumptions.

## Problem 3 — Invalid Candidate Names

Check:

- Name length.
- Uppercase characters.
- Spaces.
- Unsupported punctuation.
- Naming restrictions.

## Problem 4 — Access Denied

Determine which operation was denied.

Do not assume that every operation is inaccessible.

## Problem 5 — Unexpected Responses

Review the exact request, endpoint, and response.

## Problem 6 — Command Options Fail

Inspect:

```bash
gobuster gcs --help
```

Use the options supported by your installed release.

---

# 18. Practical Exercises

## Exercise 1 — GCS Fundamentals

Explain:

- Google Cloud project.
- Bucket.
- Object.
- Object name.

## Exercise 2 — GCS vs S3

List at least three differences between Google Cloud Storage and Amazon S3.

## Exercise 3 — Bucket Naming

Create ten illustrative GCS bucket candidates using:

```text
Organization: example
Applications: portal, api
Environments: dev, staging, production
Purposes: assets, backups, logs
```

## Exercise 4 — Basic Enumeration

Write a command that uses:

```text
gcs-buckets.txt
```

with Gobuster GCS Mode.

## Exercise 5 — Output Management

Modify the command to save results into:

```text
gcs-results.txt
```

## Exercise 6 — Response Analysis

Explain the possible meanings of:

```text
200
301
403
404
```

Why is the request context important?

## Exercise 7 — Access Control

Explain the difference between:

- Bucket listing.
- Object retrieval.
- Object creation.
- Object deletion.

## Exercise 8 — Professional Reporting

Prepare a short GCS assessment report using:

```text
Target:
Authorization:
Tool Version:
Wordlist:
Candidate:
Observed Response:
Operation Tested:
Validation:
Conclusion:
```

---

# 19. Knowledge Check

**Question 1:** What is Google Cloud Storage?

A) A DNS service  
B) An object storage service  
C) A network scanner  
D) A database engine

**Question 2:** What is a GCS bucket?

A) A container for objects  
B) An IAM user  
C) A DNS record  
D) A virtual machine

**Question 3:** Which Gobuster mode is used for Google Cloud Storage?

A) `s3`  
B) `dns`  
C) `gcs`  
D) `vhost`

**Question 4:** Does a bucket-name match prove public access?

A) Yes  
B) No

**Question 5:** What is the purpose of a Google Cloud project?

A) Organize and manage cloud resources  
B) Replace object storage  
C) Generate wordlists  
D) Perform DNS transfers

**Question 6:** What does IAM control?

A) Identity permissions  
B) Bucket-name length  
C) Network cable configuration  
D) File compression

**Question 7:** What does Public Access Prevention help protect against?

A) Unintended public access  
B) Duplicate wordlists  
C) DNS resolution failures  
D) Invalid HTTP methods

**Question 8:** Can object retrieval be allowed while bucket listing is denied?

A) Yes  
B) No

**Question 9:** Does Gobuster GCS Mode perform a complete Google Cloud security audit?

A) Yes  
B) No

**Question 10:** What should happen after discovering a potentially existing bucket?

A) Validate within authorized scope  
B) Delete its objects  
C) Change its IAM policy  
D) Download all stored data

---

# 20. Summary

In this lesson, we explored Google Cloud Storage and Gobuster GCS Mode.

We covered:

- Google Cloud Storage architecture.
- Projects, buckets, and objects.
- GCS vs Amazon S3.
- GCS bucket naming.
- Basic Gobuster enumeration.
- Response interpretation.
- Public and private access.
- Google Cloud IAM.
- Public Access Prevention.
- Wordlist preparation.
- Performance management.
- Professional assessment workflows.

The central principle:

**GCS bucket discovery identifies potential storage resources. It does not independently establish ownership, public accessibility, or security impact.**

---

# 21. Final Key Takeaways

✓ Google Cloud Storage is an object storage service.

✓ Buckets contain objects.

✓ Google Cloud projects organize cloud resources.

✓ Gobuster GCS Mode tests candidate bucket names.

✓ GCS and S3 use different cloud security models.

✓ Bucket naming conventions help generate relevant candidates.

✓ HTTP responses must be interpreted in context.

✓ Bucket existence and accessibility are separate properties.

✓ IAM controls access to Google Cloud resources.

✓ Public Access Prevention helps prevent unintended exposure.

✓ Gobuster is not a complete Google Cloud security auditing platform.

✓ All enumeration must remain within authorized scope.

---

# 22. What's Next?

In the next lesson, we will move from GCS Mode fundamentals to practical Google Cloud Storage enumeration.

We will explore bucket discovery workflows, naming strategies, response analysis, and how to document potential findings.

**Next Lesson:** `32_Google_Cloud_Enumeration.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster Releases](https://github.com/OJ/gobuster/releases)
- [Google Cloud Storage Documentation](https://cloud.google.com/storage/docs)
- [Cloud Storage Buckets](https://cloud.google.com/storage/docs/buckets)
- [Cloud Storage Objects](https://cloud.google.com/storage/docs/objects)
- [Cloud Storage Bucket Naming Guidelines](https://cloud.google.com/storage/docs/buckets#naming)
- [Google Cloud IAM Documentation](https://cloud.google.com/iam/docs)
- [Public Access Prevention](https://cloud.google.com/storage/docs/public-access-prevention)
- [Uniform Bucket-Level Access](https://cloud.google.com/storage/docs/uniform-bucket-level-access)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

