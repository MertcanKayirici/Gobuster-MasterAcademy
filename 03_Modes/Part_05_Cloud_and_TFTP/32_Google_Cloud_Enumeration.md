

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 32 — Google Cloud Enumeration

---

## Course Information

**Course Number:** 32

**Module:** Part 05 — Cloud and TFTP  
**Difficulty:** Intermediate–Advanced  
**Estimated Reading Time:** 40–50 minutes  
**Prerequisites:** GCS Mode, AWS Bucket Enumeration, Wordlist Preparation  
**Tool:** Gobuster  
**Category:** Cloud Storage Enumeration

---

# Table of Contents

1. Introduction
2. Google Cloud Storage Enumeration Concepts
3. Enumeration Methodology
4. Understanding Bucket Naming Patterns
5. Building Candidate Wordlists
6. Preparing the Environment
7. Basic GCS Enumeration
8. Improving Candidate Quality
9. Interpreting Enumeration Results
10. Validating Findings
11. Understanding Access Permissions
12. Common Cloud Storage Misconfigurations
13. False Positives and Limitations
14. Performance and Operational Safety
15. Practical Scenarios
16. Professional Reporting
17. Troubleshooting
18. Practical Exercises
19. Knowledge Check
20. Summary
21. Final Key Takeaways
22. What's Next?

---

# 1. Introduction

Google Cloud Storage is widely used by organizations to store application files, backups, documents, logs, and other data.

During an authorized security assessment, identifying potentially relevant storage buckets can help map an organization's cloud infrastructure.

Gobuster provides GCS Mode for testing candidate bucket names.

However, successful enumeration is not simply about using a large wordlist.

A professional workflow requires:

- Understanding the target organization.
- Researching naming conventions.
- Building relevant candidates.
- Running controlled enumeration.
- Interpreting responses correctly.
- Validating findings within scope.
- Documenting evidence.

## 1.1 Learning Objectives

By the end of this lesson, you should be able to:

- Explain the GCS enumeration workflow.
- Identify useful bucket naming patterns.
- Build structured candidate wordlists.
- Execute Gobuster GCS Mode.
- Interpret possible discovery results.
- Distinguish discovery from access validation.
- Recognize common storage security issues.
- Produce a professional assessment report.

## 1.2 Authorization and Scope

All practical testing must be limited to resources you own or have explicit permission to assess.

Do not attempt to access, download, modify, upload, or delete data belonging to unrelated organizations.

A discovered bucket name is not authorization to interact with its contents.

---

# 2. Google Cloud Storage Enumeration Concepts

Before starting enumeration, understand the resources involved.

## 2.1 Google Cloud Project

A project organizes Google Cloud resources.

It can contain:

- Storage buckets.
- Compute resources.
- Databases.
- Networking resources.
- Serverless applications.

## 2.2 Storage Bucket

A bucket is a container for objects.

Example:

```text
company-assets
```

## 2.3 Stored Objects

Objects represent the data stored inside a bucket.

Example:

```text
images/logo.png
documents/manual.pdf
backups/archive.zip
```

## 2.4 Enumeration Target

During GCS enumeration, the primary candidate is a bucket name.

Example candidates:

```text
company-assets
company-backups
company-logs
company-static
```

These names are hypotheses, not confirmed resources.

---

# 3. Enumeration Methodology

A structured enumeration workflow can be divided into six phases.

```text
Target Research
      |
      v
Naming Analysis
      |
      v
Candidate Generation
      |
      v
Wordlist Preparation
      |
      v
Gobuster GCS Enumeration
      |
      v
Authorized Validation
      |
      v
Reporting
```

## 3.1 Phase 1 — Target Research

Collect information that is explicitly within the assessment scope.

Examples:

- Organization name.
- Approved application names.
- Known project identifiers.
- Environment labels.
- Publicly documented naming conventions.

## 3.2 Phase 2 — Naming Analysis

Identify likely combinations.

For example:

```text
organization + purpose
organization + environment
application + purpose
application + environment
```

## 3.3 Phase 3 — Candidate Generation

Create a candidate list using the naming information.

## 3.4 Phase 4 — Wordlist Preparation

Remove duplicates and invalid candidates.

## 3.5 Phase 5 — Enumeration

Run Gobuster GCS Mode against the prepared candidate list.

## 3.6 Phase 6 — Validation and Reporting

Determine what the results actually demonstrate.

Do not confuse:

- A candidate name.
- A potentially existing bucket.
- An accessible bucket.
- An exposed object.
- A confirmed security vulnerability.

Each requires separate evidence.

---

# 4. Understanding Bucket Naming Patterns

Bucket naming conventions often reflect organizational structure.

## 4.1 Organization-Based Names

```text
company-assets
company-backups
company-documents
company-logs
```

## 4.2 Application-Based Names

```text
portal-assets
api-storage
mobile-uploads
dashboard-files
```

## 4.3 Environment-Based Names

```text
company-development
company-staging
company-production
```

## 4.4 Purpose-Based Names

```text
company-images
company-reports
company-exports
company-archives
```

## 4.5 Combined Naming Patterns

```text
company-production-assets
company-development-backups
portal-staging-files
api-production-logs
```

These are illustrative naming patterns.

A naming convention does not guarantee that a bucket exists.

---

# 5. Building Candidate Wordlists

Wordlist quality has a significant impact on enumeration efficiency.

A large wordlist is not necessarily a good wordlist.

## 5.1 Create a Project Directory

```bash
mkdir -p gcs-assessment/wordlists
mkdir -p gcs-assessment/results
cd gcs-assessment
```

## 5.2 Create a Candidate List

```bash
nano wordlists/gcs-candidates.txt
```

Example:

```text
example-assets
example-backups
example-logs
example-documents
example-static
example-development
example-staging
example-production
portal-assets
api-storage
```

## 5.3 Remove Duplicate Entries

```bash
sort -u wordlists/gcs-candidates.txt \
  -o wordlists/gcs-candidates.txt
```

## 5.4 Count Candidates

```bash
wc -l wordlists/gcs-candidates.txt
```

## 5.5 Validate Candidate Formatting

Inspect the list:

```bash
cat wordlists/gcs-candidates.txt
```

Look for:

- Empty lines.
- Duplicate entries.
- Spaces.
- Uppercase characters.
- Invalid punctuation.
- Names outside the supported naming rules.

## 5.6 Organize Candidate Sources

For a larger assessment:

```text
wordlists/
    organization-names.txt
    application-names.txt
    environment-names.txt
    storage-purposes.txt
    gcs-candidates.txt
```

Keeping candidate sources separate makes the process easier to reproduce.

---

# 6. Preparing the Environment

## 6.1 Verify Gobuster

```bash
gobuster version
```

## 6.2 Check GCS Mode

```bash
gobuster gcs --help
```

## 6.3 Check the Wordlist

```bash
wc -l wordlists/gcs-candidates.txt
```

## 6.4 Verify Network Connectivity

Ensure your assessment environment can reach the required Google Cloud endpoints.

If requests fail, investigate DNS resolution, proxy settings, firewall rules, and network connectivity before interpreting enumeration results.

## 6.5 Version Compatibility

Gobuster options can change between releases.

Always use:

```bash
gobuster gcs --help
```

as the reference for your installed version.

---

# 7. Basic GCS Enumeration

The basic command is:

```bash
gobuster gcs -w wordlists/gcs-candidates.txt
```

## 7.1 Command Breakdown

| Component | Explanation |
|---|---|
| `gobuster` | Starts Gobuster |
| `gcs` | Selects GCS Mode |
| `-w` | Specifies the candidate wordlist |

## 7.2 Save Results

```bash
gobuster gcs \
  -w wordlists/gcs-candidates.txt \
  -o results/gcs-enumeration.txt
```

## 7.3 Inspect Results

```bash
cat results/gcs-enumeration.txt
```

For longer files:

```bash
less results/gcs-enumeration.txt
```

## 7.4 Preserve the Original Wordlist

Do not overwrite your original candidate source with generated or filtered results.

Keep:

- Original candidates.
- Processed candidates.
- Gobuster output.
- Validation notes.

This makes the assessment reproducible.

---

# 8. Improving Candidate Quality

Candidate quality is often more important than candidate quantity.

## 8.1 Use Known Organization Names

Use organization identifiers that are explicitly in scope.

## 8.2 Use Application Names

For an approved application named `portal`, possible candidates might include:

```text
portal-assets
portal-files
portal-uploads
portal-backups
```

## 8.3 Use Environment Labels

```text
portal-dev
portal-staging
portal-production
```

## 8.4 Use Storage Purposes

```text
portal-images
portal-documents
portal-exports
portal-logs
```

## 8.5 Avoid Blind Candidate Expansion

Generating millions of random combinations is rarely a good starting point.

It can:

- Waste requests.
- Increase execution time.
- Produce difficult-to-analyze output.
- Create unnecessary network traffic.

Start with a small, relevant candidate set.

---

# 9. Interpreting Enumeration Results

Enumeration output must be interpreted in context.

## 9.1 Potentially Existing Bucket

A result indicating a candidate bucket has been identified should be recorded as a discovery lead.

It is not automatically a security vulnerability.

## 9.2 Access Denied

A denied operation does not necessarily mean that the bucket is absent.

The requested operation may simply require authorization.

## 9.3 Not Found

A not-found response may indicate that the requested resource does not exist.

Confirm the endpoint and request behavior before classifying it.

## 9.4 Unexpected Responses

Redirects and server errors should be investigated rather than automatically classified as successful discoveries.

## 9.5 Maintain Evidence

Record:

```text
Candidate Name:
Timestamp:
Gobuster Version:
Observed Result:
Response Details:
Interpretation:
Confidence:
```

Avoid recording assumptions as confirmed facts.

---

# 10. Validating Findings

Enumeration identifies candidates. Validation determines what can actually be demonstrated.

For an authorized assessment, separate the following questions.

## 10.1 Does the Bucket Exist?

Determine whether the candidate is a valid storage resource.

## 10.2 Can an Unauthenticated User List Objects?

Bucket listing is a separate permission from object retrieval.

## 10.3 Can an Unauthenticated User Retrieve an Object?

Object retrieval must be evaluated separately.

## 10.4 Can an Unauthenticated User Upload Objects?

Write permissions create a different risk from read permissions.

## 10.5 Can an Unauthenticated User Delete Objects?

Deletion permissions may create integrity and availability risks.

## 10.6 Validation Matrix

| Capability | Security Question |
|---|---|
| Bucket discovery | Does the resource exist? |
| Object listing | Can object names be enumerated? |
| Object retrieval | Can stored data be read? |
| Object creation | Can new objects be uploaded? |
| Object deletion | Can stored objects be removed? |

Only test operations explicitly permitted by the assessment scope.

---

# 11. Understanding Access Permissions

Google Cloud Storage uses IAM and related access-control mechanisms.

## 11.1 Identity and Access Management

IAM determines which principals can perform actions on cloud resources.

Principals may include:

- Users.
- Groups.
- Service accounts.
- Other identities.

## 11.2 Uniform Bucket-Level Access

Uniform bucket-level access centralizes access management through IAM.

It prevents the use of object ACLs when enabled.

## 11.3 Public Access Prevention

Public Access Prevention helps prevent unintended public access.

It can be enforced at different organizational levels.

## 11.4 Least Privilege

A secure configuration grants only the permissions required for a specific task.

For example:

- A public website may need read access to selected assets.
- An application service account may need write access to an upload bucket.
- A backup process may need access to a dedicated backup bucket.

Avoid granting broad permissions when narrower permissions are sufficient.

---

# 12. Common Cloud Storage Misconfigurations

The following are common issues to consider during authorized reviews.

## 12.1 Unintended Public Object Access

Sensitive files may be readable by unauthenticated users.

Potential impact:

- Data exposure.
- Privacy violations.
- Disclosure of internal documents.

## 12.2 Excessive IAM Permissions

Overly broad permissions can increase the impact of compromised identities.

## 12.3 Public Listing

Public object listing may reveal:

- File names.
- Directory-like prefixes.
- Backup names.
- Application structure.

## 12.4 Unrestricted Write Access

Unrestricted write access may allow unauthorized content to be stored.

Potential impact:

- Content manipulation.
- Hosting of malicious files.
- Storage abuse.

## 12.5 Unrestricted Delete Access

Unauthorized deletion can affect data integrity and availability.

## 12.6 Missing Lifecycle Controls

Unnecessary retention of old data can increase exposure.

## 12.7 Important Assessment Principle

Do not report a configuration as vulnerable solely because a bucket name was discovered.

A security finding requires evidence of an actual weakness and its impact.

---

# 13. False Positives and Limitations

Gobuster is a useful enumeration tool, but its output has limitations.

## 13.1 Discovery Is Not a Full Audit

Gobuster GCS Mode does not replace:

- IAM policy reviews.
- Organization policy reviews.
- Bucket configuration audits.
- Application security testing.
- Cloud audit-log analysis.

## 13.2 Access Denial Is Not Definitive Proof

A denied request must be interpreted in the context of the operation performed.

## 13.3 Candidate Quality Matters

Invalid or irrelevant names reduce the value of an assessment.

## 13.4 Service Behavior Can Change

Cloud service behavior, endpoint responses, and tool implementations can change over time.

Use current documentation and verify findings.

## 13.5 Avoid Unsupported Conclusions

Prefer:

```text
The candidate produced a response consistent with a
potentially existing storage bucket. Further authorized
validation is required.
```

Avoid:

```text
The bucket is publicly exposed.
```

unless public access has actually been demonstrated.

---

# 14. Performance and Operational Safety

## 14.1 Start with a Small Wordlist

Use a manageable candidate list first.

## 14.2 Keep Testing Within Scope

Do not expand to unrelated organizations or projects.

## 14.3 Monitor Errors

Record:

- Network failures.
- Timeouts.
- Unexpected responses.
- Tool errors.

## 14.4 Preserve Logs

Save command output and record the tool version.

## 14.5 Avoid Unnecessary Requests

A targeted candidate list improves efficiency and reduces operational noise.

---

# 15. Practical Scenarios

All names below are illustrative. Use only resources explicitly authorized for your assessment.

## Scenario 1 — Organization-Based Candidates

Create:

```text
organization-assets
organization-backups
organization-logs
organization-documents
```

Save them to:

```text
organization-candidates.txt
```

Run:

```bash
gobuster gcs -w organization-candidates.txt
```

Objective:

Understand organization-based candidate generation.

## Scenario 2 — Application-Based Candidates

Create:

```text
portal-assets
portal-files
portal-uploads
portal-backups
api-storage
api-logs
```

Run:

```bash
gobuster gcs \
  -w application-candidates.txt \
  -o application-results.txt
```

Objective:

Use application context to create relevant candidates.

## Scenario 3 — Environment-Based Candidates

Create:

```text
training-dev
training-staging
training-production
```

Run:

```bash
gobuster gcs -w environment-candidates.txt
```

Objective:

Understand environment-based naming patterns.

## Scenario 4 — Result Classification

Create a report with these categories:

```text
Potential Discovery
Access Denied
Not Found
Unexpected Response
Requires Validation
```

Objective:

Avoid treating every response as a confirmed finding.

## Scenario 5 — Assessment Documentation

Record:

```text
Assessment Name:
Authorization:
Target Scope:
Gobuster Version:
Wordlist Source:
Command:
Candidate:
Observed Response:
Validation Status:
Conclusion:
```

Objective:

Create a reproducible assessment record.

---

# 16. Professional Reporting

A professional report should distinguish observations from conclusions.

## 16.1 Finding Template

```text
Finding Title:
Potential Google Cloud Storage Exposure

Asset:
Bucket Name:

Description:
Describe the observed behavior.

Evidence:
Include the relevant command output and timestamp.

Operation Tested:
Bucket discovery / object listing / object retrieval /
object creation / object deletion.

Access Level:
Authenticated / Unauthenticated / Not Determined.

Impact:
Explain the demonstrated security impact.

Recommendation:
Review IAM permissions, public access settings,
and the principle of least privilege.

Validation Status:
Confirmed / Unconfirmed / Requires Further Testing.
```

## 16.2 Evidence Quality

Good evidence should include:

- Exact command.
- Tool version.
- Relevant output.
- Timestamp.
- Scope authorization.
- Validation method.

Do not include sensitive object contents in reports unless explicitly required and approved.

## 16.3 Recommendations

Depending on the demonstrated issue:

- Review bucket IAM policies.
- Enable Public Access Prevention where appropriate.
- Apply least-privilege permissions.
- Review object access.
- Enable appropriate audit logging.
- Remove unnecessary permissions.
- Establish retention and lifecycle policies.

---

# 17. Troubleshooting

## Problem 1 — No Results

Review:

- Candidate quality.
- Naming assumptions.
- Network connectivity.
- Gobuster version.
- GCS Mode support.

## Problem 2 — Access Denied

Determine which operation was denied.

Do not automatically classify the bucket as nonexistent or publicly exposed.

## Problem 3 — Invalid Candidate Names

Review the current Google Cloud bucket naming requirements.

## Problem 4 — Unexpected HTTP Responses

Investigate endpoint behavior and request context.

## Problem 5 — Gobuster Command Errors

Run:

```bash
gobuster gcs --help
```

Use the options supported by your installed release.

## Problem 6 — Incomplete Assessment

Remember that bucket discovery alone does not establish the complete access-control configuration.

---

# 18. Practical Exercises

## Exercise 1 — Naming Analysis

Create ten candidate names using:

```text
Organization: training
Applications: portal, api
Environments: dev, staging, production
Purposes: assets, backups, logs
```

## Exercise 2 — Wordlist Preparation

Create a file named:

```text
gcs-candidates.txt
```

Remove duplicate entries and count the final candidates.

## Exercise 3 — Basic Enumeration

Write a Gobuster command that uses your candidate list.

## Exercise 4 — Output Management

Modify your command to save results into:

```text
gcs-assessment.txt
```

## Exercise 5 — Response Classification

Explain why the following observations are not interchangeable:

- A candidate appears to exist.
- A bucket denies listing.
- An object can be retrieved.
- An object can be uploaded.

## Exercise 6 — Security Analysis

Explain the possible impact of:

- Public object retrieval.
- Public object listing.
- Unrestricted object creation.
- Unrestricted object deletion.

## Exercise 7 — Professional Reporting

Write a short report that separates:

- Observation.
- Evidence.
- Interpretation.
- Impact.
- Recommendation.

---

# 19. Knowledge Check

**Question 1:** What is the primary purpose of GCS enumeration?

A) Discover candidate Google Cloud Storage buckets  
B) Scan local network ports  
C) Enumerate DNS records  
D) Test SQL injection

**Question 2:** What is the purpose of a candidate wordlist?

A) Store passwords  
B) Provide possible bucket names  
C) Configure IAM  
D) Create Google Cloud projects

**Question 3:** Does bucket discovery automatically prove public access?

A) Yes  
B) No

**Question 4:** What does Uniform Bucket-Level Access provide?

A) Centralized IAM-based bucket access management  
B) Automatic public access  
C) DNS enumeration  
D) Object compression

**Question 5:** What does Public Access Prevention help prevent?

A) Unintended public access  
B) Duplicate candidates  
C) Invalid filenames  
D) Network timeouts

**Question 6:** Which operation is different from bucket listing?

A) Object retrieval  
B) Reading a wordlist  
C) Running Gobuster  
D) Counting candidates

**Question 7:** What is the best approach to wordlist preparation?

A) Generate unlimited random names  
B) Use relevant naming conventions and remove duplicates  
C) Ignore naming restrictions  
D) Use only uppercase names

**Question 8:** What should a professional report contain?

A) Only the discovered name  
B) Evidence, interpretation, impact, and recommendations  
C) Only a screenshot  
D) Unverified assumptions

**Question 9:** Does Gobuster replace a full Google Cloud IAM audit?

A) Yes  
B) No

**Question 10:** What should you do when a result requires additional validation?

A) Mark it as confirmed immediately  
B) Perform only authorized validation and document uncertainty  
C) Modify the bucket  
D) Download all objects

---

# 20. Summary

In this lesson, we explored a structured approach to Google Cloud Storage enumeration.

We covered:

- GCS architecture and resources.
- Bucket naming conventions.
- Candidate wordlist generation.
- Gobuster GCS Mode.
- Result interpretation.
- Authorized validation.
- IAM and access control.
- Common cloud storage misconfigurations.
- False positives and limitations.
- Professional reporting.

The central principle:

**Enumeration produces leads. Validation produces evidence. Evidence supports security findings.**

---

# 21. Final Key Takeaways

✓ GCS enumeration focuses on candidate bucket discovery.

✓ Naming conventions improve candidate quality.

✓ Wordlists should be relevant, valid, and deduplicated.

✓ Gobuster GCS Mode is an enumeration tool, not a complete cloud audit.

✓ Discovery does not prove public accessibility.

✓ Bucket listing and object retrieval are separate capabilities.

✓ IAM and Public Access Prevention are important security controls.

✓ Unrestricted write and delete access can create serious risks.

✓ Professional reports must distinguish observations from conclusions.

✓ All testing must remain within authorized scope.

---

# 22. What's Next?

In the next lesson, we will move to **TFTP Mode**.

We will explore the Trivial File Transfer Protocol, its basic architecture, and how Gobuster interacts with TFTP during authorized file enumeration.

**Next Lesson:** `33_TFTP_Mode.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster Releases](https://github.com/OJ/gobuster/releases)
- [Google Cloud Storage Documentation](https://cloud.google.com/storage/docs)
- [Cloud Storage Buckets](https://cloud.google.com/storage/docs/buckets)
- [Cloud Storage Objects](https://cloud.google.com/storage/docs/objects)
- [Cloud Storage IAM](https://cloud.google.com/storage/docs/access-control/iam)
- [Uniform Bucket-Level Access](https://cloud.google.com/storage/docs/uniform-bucket-level-access)
- [Public Access Prevention](https://cloud.google.com/storage/docs/public-access-prevention)
- [Google Cloud IAM Documentation](https://cloud.google.com/iam/docs)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

