

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 30 — AWS Bucket Enumeration

---

## Course Information

**Course Number:** 30

**Module:** Part 05 — Cloud and TFTP  
**Difficulty:** Advanced  
**Estimated Reading Time:** 45–55 minutes  
**Prerequisites:** S3 Mode, DNS Mode, Wordlist Preparation, Command Syntax  
**Tool:** Gobuster  
**Category:** AWS Cloud Storage Enumeration

---

# Table of Contents

1. Introduction to AWS Bucket Enumeration
2. Understanding the AWS S3 Architecture
3. Bucket Enumeration Methodology
4. Bucket Naming Conventions
5. Candidate Generation Strategies
6. Wordlist Engineering
7. Gobuster S3 Enumeration
8. Understanding S3 Endpoints
9. Interpreting Enumeration Results
10. Bucket Existence vs Accessibility
11. Access Control Analysis
12. Regional Considerations
13. False Positive Management
14. Performance and Request Management
15. Practical Assessment Workflow
16. Common Mistakes
17. Troubleshooting
18. Practical Exercises
19. Knowledge Check
20. Summary
21. Final Key Takeaways
22. What's Next?

---

# 1. Introduction to AWS Bucket Enumeration

Amazon S3 is widely used for storing application and organizational data.

During an authorized security assessment, identifying potentially relevant S3 buckets can help an organization understand its cloud storage exposure.

Bucket enumeration is the process of testing candidate bucket names to determine whether they correspond to existing S3 resources.

Gobuster provides an S3 Mode designed for this purpose.

However, successful enumeration requires more than running a command.

A professional workflow includes:

- Understanding the target organization.
- Identifying naming conventions.
- Preparing candidate names.
- Selecting an appropriate wordlist.
- Running controlled enumeration.
- Interpreting responses.
- Validating access permissions.
- Documenting results.

## 1.1 Learning Objectives

By the end of this lesson, you should be able to:

- Explain the AWS S3 bucket discovery process.
- Understand bucket naming conventions.
- Generate structured bucket-name candidates.
- Prepare context-aware wordlists.
- Use Gobuster S3 Mode effectively.
- Understand S3 endpoint and regional behavior.
- Distinguish existence from accessibility.
- Recognize misleading responses.
- Document an AWS bucket enumeration assessment.

---

# 2. Understanding the AWS S3 Architecture

Before enumerating buckets, understand the basic architecture.

```text
AWS
 |
 +-- AWS Account
       |
       +-- S3 Service
             |
             +-- Bucket A
             |     |
             |     +-- Object 1
             |     +-- Object 2
             |
             +-- Bucket B
             |     |
             |     +-- Object 1
             |
             +-- Bucket C
                   |
                   +-- Object 1
```

## 2.1 AWS Account

An AWS account is the administrative boundary used to manage AWS resources.

An organization may have multiple accounts for:

- Development.
- Testing.
- Production.
- Security.
- Shared infrastructure.

## 2.2 S3 Bucket

A bucket is a named container for objects.

Example:

```text
company-production-assets
```

## 2.3 S3 Object

An object is a stored data item.

Example:

```text
images/logo.png
```

## 2.4 Bucket Name Uniqueness

General-purpose S3 bucket names must satisfy AWS naming and uniqueness requirements within the applicable AWS partition.

This means a candidate name can already belong to another AWS customer.

Therefore, an existing bucket name does not automatically belong to the organization being assessed.

**Important:** Never assume ownership based only on a recognizable company name in a bucket name.

---

# 3. Bucket Enumeration Methodology

A professional enumeration process follows a structured workflow.

```text
Target Identification
        |
        v
Naming Convention Research
        |
        v
Candidate Generation
        |
        v
Wordlist Validation
        |
        v
Gobuster S3 Enumeration
        |
        v
Response Classification
        |
        v
Authorized Permission Validation
        |
        v
Documentation
```

## 3.1 Phase 1 — Target Identification

Identify the organization and the resources explicitly included in the assessment.

Record:

```text
Organization:
Authorized AWS Accounts:
Approved Domains:
Approved Applications:
Assessment Scope:
Testing Restrictions:
```

## 3.2 Phase 2 — Naming Convention Research

Look for approved information that helps identify naming conventions.

Examples:

- Application names.
- Project identifiers.
- Environment labels.
- Infrastructure naming standards.
- Existing bucket names supplied by the organization.

Do not assume that a naming convention used by one AWS account applies to every account.

## 3.3 Phase 3 — Candidate Generation

Create candidate bucket names based on the information gathered.

Example:

```text
example-assets
example-backups
example-logs
example-static
example-development
example-production
```

## 3.4 Phase 4 — Enumeration

Use Gobuster S3 Mode with the prepared candidate list.

## 3.5 Phase 5 — Result Classification

Classify results based on observed behavior.

Do not immediately label every interesting response as a security vulnerability.

---

# 4. Bucket Naming Conventions

Organizations often use predictable naming structures.

Understanding these structures helps produce more relevant candidates.

## 4.1 Organization-Based Naming

Examples:

```text
example-assets
example-backups
example-storage
example-logs
```

## 4.2 Application-Based Naming

Examples:

```text
portal-assets
dashboard-storage
api-backups
mobile-app-files
```

## 4.3 Environment-Based Naming

Examples:

```text
example-dev
example-test
example-staging
example-prod
```

## 4.4 Purpose-Based Naming

Examples:

```text
static-assets
user-uploads
database-backups
application-logs
```

## 4.5 Region-Based Naming

Some organizations include region identifiers.

Illustrative examples:

```text
example-assets-eu
example-backups-us
example-storage-eu-west-1
```

A region suffix is a naming convention, not proof that the bucket is physically located in that region.

---

# 5. Candidate Generation Strategies

Candidate generation should be based on meaningful naming patterns.

## 5.1 Prefix-Based Candidates

Suppose the authorized organization identifier is:

```text
example
```

Possible candidates:

```text
example-assets
example-backups
example-logs
example-static
```

## 5.2 Environment Suffixes

Possible environment labels:

```text
dev
development
test
testing
staging
prod
production
```

Illustrative combinations:

```text
example-dev
example-staging
example-production
```

## 5.3 Purpose Suffixes

Possible purpose labels:

```text
assets
files
media
uploads
backups
logs
storage
static
```

## 5.4 Application Identifiers

For an authorized application called `portal`:

```text
portal-assets
portal-static
portal-uploads
portal-backups
```

## 5.5 Candidate Quality

Candidate quality matters more than candidate quantity.

A useful candidate should be supported by some naming context.

Avoid producing huge lists of random names without a clear assessment purpose.

---

# 6. Wordlist Engineering

A wordlist is one of the most important components of enumeration.

A poorly prepared wordlist produces unnecessary requests.

## 6.1 Create a Candidate File

```bash
nano aws-buckets.txt
```

Example:

```text
example-assets
example-backups
example-logs
example-static
example-dev
example-staging
example-production
portal-assets
portal-backups
portal-static
```

## 6.2 Remove Duplicate Entries

```bash
sort -u aws-buckets.txt -o aws-buckets.txt
```

## 6.3 Count Candidates

```bash
wc -l aws-buckets.txt
```

## 6.4 Inspect the File

```bash
cat aws-buckets.txt
```

## 6.5 Check for Invalid Characters

S3 bucket names have naming restrictions.

Avoid candidates containing:

- Uppercase letters.
- Underscores.
- Spaces.
- Invalid punctuation.

Examples:

```text
Example-Assets
example_assets
example assets
```

Prefer:

```text
example-assets
example-backups
example-static
```

## 6.6 Wordlist Organization

For larger authorized assessments, maintain separate lists:

```text
wordlists/
    organization.txt
    applications.txt
    environments.txt
    purposes.txt
    final-candidates.txt
```

This makes the assessment easier to reproduce.

---

# 7. Gobuster S3 Enumeration

Gobuster provides a dedicated S3 mode.

## 7.1 Verify S3 Mode

```bash
gobuster s3 --help
```

## 7.2 Basic Command

```bash
gobuster s3 -w aws-buckets.txt
```

## 7.3 Save Results

```bash
gobuster s3 \
  -w aws-buckets.txt \
  -o aws-s3-results.txt
```

## 7.4 Understand the Command

| Option | Purpose |
|---|---|
| `s3` | Selects S3 Mode |
| `-w` | Specifies the wordlist |
| `-o` | Saves output to a file |

Use the installed Gobuster release's help output to verify supported options.

## 7.5 What Happens During Enumeration?

Conceptually:

```text
Candidate: example-assets
       |
       v
S3 Request
       |
       v
AWS Response
       |
       v
Gobuster Result Classification
```

Gobuster processes candidates and reports results according to its S3 implementation.

The exact HTTP requests and response classification depend on the installed version.

---

# 8. Understanding S3 Endpoints

Amazon S3 uses service endpoints to receive requests.

Understanding endpoint behavior is important when interpreting responses.

## 8.1 General S3 Endpoint Concept

An S3 endpoint identifies the service location used for requests.

Examples of endpoint styles include:

- Regional S3 endpoints.
- Virtual-hosted-style requests.
- Path-style requests where supported.

## 8.2 Virtual-Hosted-Style Addressing

A virtual-hosted-style S3 URL generally places the bucket name in the hostname.

Conceptual example:

```text
https://bucket-name.s3.region.amazonaws.com/object-key
```

## 8.3 Path-Style Addressing

A path-style URL places the bucket name in the URL path.

Conceptual example:

```text
https://s3.region.amazonaws.com/bucket-name/object-key
```

AWS has changed support and recommendations for S3 addressing over time.

Do not assume that every endpoint style is interchangeable.

## 8.4 Why Endpoint Behavior Matters

A response can be influenced by:

- Bucket location.
- Endpoint selection.
- Request addressing style.
- Redirect behavior.
- TLS configuration.
- AWS service behavior.

A redirect should not automatically be interpreted as a successful discovery result.

---

# 9. Interpreting Enumeration Results

Enumeration results need careful classification.

## 9.1 Potentially Existing Bucket

A response may suggest that a bucket exists.

However, this must be evaluated using the actual response and the tool's classification logic.

## 9.2 Access Denied

A restricted response may indicate that the requested operation is not authorized.

It does not establish public accessibility.

## 9.3 Not Found

A not-found response may indicate that the requested resource does not exist.

However, endpoint and request details should be considered.

## 9.4 Redirect

A redirect may indicate regional or endpoint behavior.

Investigate it within the authorized scope rather than treating it as proof of a security issue.

## 9.5 Result Classification

| Classification | Meaning |
|---|---|
| Potentially existing | Response suggests a bucket may exist |
| Inaccessible | Requested operation was denied |
| Accessible | The tested operation succeeded |
| Uncertain | Response does not support a reliable conclusion |
| Invalid candidate | Candidate does not satisfy naming requirements |

---

# 10. Bucket Existence vs Accessibility

This is one of the most important concepts in S3 enumeration.

There are two separate questions:

**Question 1:** Does the bucket exist?

**Question 2:** Can an unauthorized user access it?

These questions must not be confused.

## 10.1 Example

Imagine the following assessment results:

| Candidate | Observed Behavior |
|---|---|
| example-assets | Successful listing response |
| example-backups | Access denied |
| example-logs | Not found |

Possible interpretations:

- `example-assets`: The tested listing operation appears to have succeeded.
- `example-backups`: The tested operation was denied.
- `example-logs`: The requested resource was not found.

These results do not establish ownership or overall security posture.

## 10.2 Separate Permission Tests

S3 permissions can apply to different operations.

| Permission | Function |
|---|---|
| ListBucket | List objects in a bucket |
| GetObject | Retrieve an object |
| PutObject | Upload an object |
| DeleteObject | Delete an object |

A bucket may allow one operation while denying another.

---

# 11. Access Control Analysis

AWS S3 supports multiple mechanisms for controlling access.

These include:

- IAM policies.
- Bucket policies.
- Access Control Lists (ACLs), where enabled.
- S3 Block Public Access settings.
- Access Points.

## 11.1 IAM Policies

IAM policies define what an identity is permitted to do.

An identity may be:

- An IAM user.
- An IAM role.
- An AWS service identity.

## 11.2 Bucket Policies

Bucket policies define access permissions associated with a bucket.

They can grant or restrict access to specified principals and operations.

## 11.3 Block Public Access

S3 Block Public Access provides safeguards against unintended public exposure.

Settings can exist at account and bucket levels.

## 11.4 Why Gobuster Is Not Enough

Gobuster can help identify candidate buckets.

It does not provide a complete analysis of:

- IAM trust relationships.
- Bucket policy conditions.
- Organization-level security controls.
- Access Point policies.
- Full object-level permissions.
- CloudTrail activity.

A full AWS assessment requires appropriate authorized cloud configuration review.

---

# 12. Regional Considerations

AWS resources can operate in different regions.

S3 bucket location can influence endpoint behavior.

## 12.1 Region Example

Illustrative AWS region identifiers:

```text
eu-west-1
eu-central-1
us-east-1
us-west-2
```

## 12.2 Regional Redirects

A request sent to an unsuitable endpoint may result in a redirect or region-related error.

This does not necessarily mean that the bucket is invalid.

## 12.3 Important Distinction

A region included in a bucket name is simply part of the name.

It is not authoritative evidence of the bucket's actual location.

Use authorized AWS configuration information when verifying bucket location.

---

# 13. False Positive Management

False positives can make an enumeration report misleading.

## 13.1 Common Causes

- Incorrect response interpretation.
- Regional endpoint redirects.
- Invalid candidate names.
- Network failures.
- Tool-version differences.
- Misunderstanding access-denied responses.

## 13.2 Validation Questions

For each interesting result, ask:

1. What exact request was made?
2. What response was returned?
3. Which operation was tested?
4. Does the response indicate existence or access?
5. Is the result reproducible?
6. Is the resource within the authorized scope?

## 13.3 Evidence Quality

A good finding includes:

- Candidate name.
- Tool version.
- Wordlist source.
- Observed response.
- Date and time.
- Validation method.
- Scope confirmation.

Do not report a bucket as publicly exposed based only on a candidate-name match.

---

# 14. Performance and Request Management

Enumeration should be controlled and predictable.

## 14.1 Wordlist Size

A larger wordlist means more candidate requests.

Example:

```text
100 candidates
1,000 candidates
10,000 candidates
```

Choose a list that is justified by the assessment.

## 14.2 Request Volume

The theoretical candidate count is approximately the number of valid wordlist entries.

For example:

\[
N = 1{,}000
\]

means approximately 1,000 candidates are available for testing.

Actual request behavior may vary with tool implementation, errors, and retries.

## 14.3 Controlled Execution

A good workflow:

1. Start with a small wordlist.
2. Validate the command.
3. Observe network behavior.
4. Check errors.
5. Expand the candidate list when justified.
6. Preserve output.

## 14.4 Avoid Unnecessary Enumeration

Do not generate huge candidate lists without a clear objective.

Cloud services are production infrastructure, and unnecessary requests should be avoided.

---

# 15. Practical Assessment Workflow

The following is a reusable professional workflow.

## Phase 1 — Scope

```text
Organization:
Authorized Resources:
Assessment Window:
Testing Restrictions:
Contact:
```

## Phase 2 — Naming Research

```text
Organization Identifier:
Application Names:
Environment Labels:
Known Naming Conventions:
Approved Candidate Sources:
```

## Phase 3 — Candidate Preparation

```text
Wordlist:
Total Candidates:
Invalid Entries Removed:
Duplicates Removed:
```

## Phase 4 — Tool Execution

```bash
gobuster version
gobuster s3 --help
gobuster s3 -w aws-buckets.txt -o aws-s3-results.txt
```

## Phase 5 — Result Analysis

```text
Potentially Existing:
Inaccessible:
Accessible:
Uncertain:
Invalid:
```

## Phase 6 — Authorized Validation

Determine which permissions are relevant to the assessment.

Do not perform uploads or deletions unless explicitly authorized.

## Phase 7 — Reporting

```text
Finding:
Bucket:
Evidence:
Observed Response:
Operation Tested:
Access Level:
Security Impact:
Recommendation:
```

---

# 16. Common Mistakes

## Mistake 1 — Assuming the Bucket Belongs to the Target

S3 bucket names are globally unique within the applicable partition.

A recognizable name does not prove ownership.

## Mistake 2 — Treating Every 403 as Proof of Existence

Response behavior must be evaluated in context.

## Mistake 3 — Treating Every 200 as Proof of Public Exposure

Determine which operation succeeded.

## Mistake 4 — Ignoring Regional Behavior

Endpoint redirects and region-related responses can affect results.

## Mistake 5 — Using Invalid Candidates

Validate the wordlist before execution.

## Mistake 6 — Confusing Enumeration with Auditing

Bucket discovery is not a complete AWS security assessment.

## Mistake 7 — Reporting Without Validation

An interesting response is an investigation lead, not automatically a vulnerability.

---

# 17. Troubleshooting

## Problem 1 — No Results

Check:

```bash
wc -l aws-buckets.txt
```

Review candidate names and naming assumptions.

## Problem 2 — Invalid Candidate Errors

Check:

- Character restrictions.
- Name length.
- Uppercase characters.
- Underscores.
- Spaces.

## Problem 3 — Unexpected Redirects

Review the endpoint and region behavior.

## Problem 4 — Access Denied

Determine which operation was denied.

Do not assume that all bucket operations are inaccessible.

## Problem 5 — Gobuster Option Errors

Inspect the installed version:

```bash
gobuster version
gobuster s3 --help
```

Use options supported by that version.

## Problem 6 — Network Problems

Check:

- DNS resolution.
- Internet connectivity.
- Proxy configuration.
- TLS connectivity.
- Firewall restrictions.

---

# 18. Practical Exercises

## Exercise 1 — Naming Convention Analysis

Given:

```text
Organization: example
Applications: portal, api
Environments: dev, staging, production
Purposes: assets, backups, logs
```

Create at least ten candidate bucket names.

## Exercise 2 — Wordlist Preparation

Create:

```text
aws-buckets.txt
```

Remove duplicates and count the remaining entries.

## Exercise 3 — Gobuster Command

Write a command that:

- Uses S3 Mode.
- Reads `aws-buckets.txt`.
- Saves output to `aws-s3-results.txt`.

## Exercise 4 — Response Interpretation

Interpret the following:

```text
Candidate A: 200
Candidate B: 403
Candidate C: 404
Candidate D: 301
```

Explain why additional context may be necessary.

## Exercise 5 — Access Control

Explain why these operations must be evaluated separately:

```text
ListBucket
GetObject
PutObject
DeleteObject
```

## Exercise 6 — Regional Behavior

Explain why a redirect or region-related error should not automatically be classified as a nonexistent bucket.

## Exercise 7 — False Positive Analysis

Prepare a validation checklist for a potentially existing bucket.

## Exercise 8 — Professional Report

Create a short report using:

```text
Target:
Scope:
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

**Question 1:** What is the primary purpose of AWS bucket enumeration?

A) Discover candidate S3 buckets  
B) Scan local network ports  
C) Extract database credentials  
D) Modify AWS IAM policies

**Question 2:** Does a recognizable bucket name prove ownership?

A) Yes  
B) No

**Question 3:** What is the purpose of a naming convention?

A) Help generate relevant candidates  
B) Disable public access  
C) Change bucket regions  
D) Create IAM roles

**Question 4:** What does `ListBucket` allow?

A) Listing objects in a bucket  
B) Deleting all objects  
C) Changing bucket ownership  
D) Creating an AWS account

**Question 5:** Does an HTTP 403 response automatically prove that a bucket exists?

A) Yes  
B) No

**Question 6:** What can cause an S3 redirect?

A) Endpoint or regional behavior  
B) A successful object upload in every case  
C) A DNS zone transfer  
D) A local filesystem error

**Question 7:** What should be done before reporting a potentially exposed bucket?

A) Validate the finding within authorized scope  
B) Download every object  
C) Modify its policy  
D) Delete its contents

**Question 8:** Which command selects Gobuster S3 Mode?

A) `gobuster dns`  
B) `gobuster s3`  
C) `gobuster dir`  
D) `gobuster vhost`

**Question 9:** Can a bucket permit object retrieval but deny object listing?

A) Yes  
B) No

**Question 10:** Is Gobuster a complete AWS security auditing platform?

A) Yes  
B) No

---

# 20. Summary

In this lesson, we examined AWS bucket enumeration in greater detail.

We covered:

- AWS S3 architecture.
- Bucket naming conventions.
- Candidate generation.
- Wordlist engineering.
- Gobuster S3 Mode.
- S3 endpoints.
- Regional considerations.
- Response interpretation.
- Access control.
- False positive management.
- Performance considerations.
- Professional assessment workflows.

The most important lesson:

**A bucket-name match is only the beginning of an assessment. Ownership, existence, accessibility, and security impact must be evaluated separately.**

---

# 21. Final Key Takeaways

✓ S3 bucket names follow AWS naming rules.

✓ Bucket names are globally unique within the applicable AWS partition.

✓ Naming conventions help produce relevant candidates.

✓ Context-aware wordlists improve enumeration quality.

✓ Gobuster S3 Mode tests candidate bucket names.

✓ Endpoint and regional behavior can affect responses.

✓ Bucket existence does not prove ownership.

✓ Bucket existence does not prove public accessibility.

✓ S3 permissions are operation-specific.

✓ False positives must be validated.

✓ Gobuster does not replace a full AWS security audit.

✓ All testing must remain within authorized scope.

---

# 22. What's Next?

In the next lesson, we will explore Google Cloud Storage enumeration.

You will learn how Gobuster's GCS Mode differs from S3 Mode and how cloud storage discovery works across different providers.

**Next Lesson:** `31_GCS_Mode.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster Releases](https://github.com/OJ/gobuster/releases)
- [Amazon S3 Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [S3 Bucket Naming Rules](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucketnamingrules.html)
- [S3 Request Routing](https://docs.aws.amazon.com/AmazonS3/latest/userguide/VirtualHosting.html)
- [S3 Access Control](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-overview.html)
- [S3 Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)
- [AWS IAM Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

