

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 29 — S3 Mode

---

## Course Information

**Course Number:** 29

**Module:** Part 05 — Cloud and TFTP  
**Difficulty:** Intermediate  
**Estimated Reading Time:** 35–45 minutes  
**Prerequisites:** Gobuster Introduction, Command Syntax, DNS Mode, Fuzz Mode  
**Tool:** Gobuster  
**Category:** Cloud Storage Enumeration

---

# Table of Contents

1. Introduction to S3 Mode
2. Understanding Amazon S3
3. What Is an S3 Bucket?
4. How Gobuster S3 Mode Works
5. S3 Bucket Naming
6. Installing and Verifying Gobuster
7. Basic S3 Enumeration
8. Understanding S3 Responses
9. Public and Private Buckets
10. Bucket Naming Strategies
11. Wordlist Preparation
12. Performance and Request Management
13. Common Errors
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

# 1. Introduction to S3 Mode

Gobuster is not limited to discovering directories, DNS records, and virtual hosts.

It also supports cloud storage enumeration.

One of its cloud-related capabilities is **S3 Mode**, which helps identify Amazon S3 buckets using candidate names.

Amazon S3 is an object storage service provided by Amazon Web Services (AWS).

Organizations use S3 to store:

- Images
- Documents
- Backups
- Application assets
- Static website files
- Logs
- Data exports
- Software packages

Misconfigured cloud storage can expose sensitive information.

S3 Mode helps security professionals identify bucket names that may be associated with a target.

## 1.1 Learning Objectives

By the end of this lesson, you should be able to:

- Explain what Amazon S3 is.
- Understand buckets and objects.
- Explain how Gobuster S3 Mode works.
- Prepare bucket-name wordlists.
- Run basic S3 enumeration.
- Interpret common S3 responses.
- Understand the difference between bucket existence and public access.
- Recognize common false positives.
- Perform controlled cloud storage assessments.

## 1.2 Important Authorization Requirement

Only enumerate cloud resources that you own or have explicit authorization to assess.

Do not access, download, modify, or delete objects belonging to other organizations.

Discovering a bucket name does not grant permission to inspect its contents.

---

# 2. Understanding Amazon S3

<text> <escape> </escape> </text>

Amazon S3 stands for **Amazon Simple Storage Service**.

It is an object storage service designed to store and retrieve data over the internet.

Unlike a traditional filesystem, S3 organizes data into buckets and objects.

A simplified structure:

```text
AWS Account
    |
    +-- Bucket: company-assets
    |       |
    |       +-- logo.png
    |       +-- banner.jpg
    |       +-- documents/
    |
    +-- Bucket: application-backups
    |       |
    |       +-- backup-2026.zip
    |       +-- database.sql
    |
    +-- Bucket: static-website
            |
            +-- index.html
            +-- style.css
            +-- app.js
```

## 2.1 Bucket

A bucket is a container for objects.

Example:

```text
company-assets
```

## 2.2 Object

An object is an individual piece of data stored in a bucket.

Example:

```text
logo.png
```

An object consists of:

- Object data
- Object key
- Metadata

## 2.3 Object Key

An object key identifies an object inside a bucket.

Example:

```text
images/logo.png
```

The key resembles a filesystem path, but S3 uses object keys rather than traditional directory structures.

---

# 3. What Is an S3 Bucket?

An S3 bucket has a globally unique name within the AWS partition.

For example:

```text
my-company-assets
```

A bucket may be used for:

| Bucket Name | Possible Purpose |
|---|---|
| company-assets | Images and static files |
| application-backups | Application backups |
| user-uploads | User-uploaded content |
| logs-production | Application logs |
| static-website | Website resources |
| development-data | Development files |

These names are illustrative examples.

A bucket's name may reveal information about:

- Application names
- Environment names
- Organization names
- Internal project names
- Deployment infrastructure

This is why bucket-name enumeration can be useful during an authorized security assessment.

## 3.1 S3 Bucket Naming Rules

S3 bucket names follow specific naming requirements.

Common rules include:

- Names must be between 3 and 63 characters.
- Names must use lowercase letters, numbers, periods, and hyphens.
- Names must begin and end with a letter or number.
- Certain reserved naming patterns are not permitted.
- Bucket names must satisfy AWS uniqueness requirements.

A wordlist containing uppercase letters or invalid characters may generate unnecessary requests.

For the complete naming requirements, consult AWS documentation.

---

# 4. How Gobuster S3 Mode Works

Gobuster S3 Mode uses candidate bucket names and checks them against Amazon S3.

Conceptually:

```text
Wordlist
   |
   v
Candidate Bucket Names
   |
   v
S3 Requests
   |
   v
AWS Responses
   |
   v
Result Analysis
```

Example candidate list:

```text
company
company-assets
company-backups
company-logs
company-dev
```

Gobuster tests these names and reports responses that match its S3 enumeration logic.

## 4.1 What Does It Discover?

S3 Mode can help identify candidate buckets that exist.

However, bucket discovery is not equivalent to determining whether the bucket is publicly readable.

These are separate security questions:

1. Does the bucket exist?
2. Is the bucket accessible?
3. Can anonymous users list its objects?
4. Can anonymous users retrieve objects?
5. Can unauthorized users modify its contents?

Each question requires separate validation and appropriate authorization.

## 4.2 S3 Mode Is Not a Full AWS Audit

Gobuster does not replace:

- AWS IAM policy analysis.
- S3 bucket policy review.
- Access Point analysis.
- CloudTrail auditing.
- AWS Security Hub.
- Full cloud configuration assessments.

It is a focused enumeration tool.

---

# 5. S3 Bucket Naming

Bucket names often follow organizational naming conventions.

Examples:

```text
company-production
company-development
company-staging
company-backups
company-assets
```

Understanding naming conventions can improve wordlist quality.

## 5.1 Common Naming Components

| Component | Examples |
|---|---|
| Organization | company, acme, example |
| Environment | dev, test, staging, prod |
| Purpose | assets, backups, logs |
| Application | portal, api, dashboard |
| Region | eu, us, eu-west-1 |
| Year | 2025, 2026 |

## 5.2 Naming Combinations

Possible naming patterns:

```text
company-assets
company-backups
company-production
company-dev
portal-static
api-logs
```

A good assessment uses relevant candidate names rather than generating an unnecessarily large number of random combinations.

---

# 6. Installing and Verifying Gobuster

Gobuster can be installed through the package manager on supported Linux distributions or through its official release and source installation methods.

## 6.1 Verify Installation

```bash
gobuster version
```

## 6.2 Check S3 Mode

```bash
gobuster s3 --help
```

This displays the options supported by the installed release.

## 6.3 Check Available Modes

```bash
gobuster help
```

Confirm that S3 Mode is available in your installed version.

## 6.4 Version Compatibility

Gobuster command-line options can change between releases.

Always use the local help output as the authoritative reference for your installed version.

---

# 7. Basic S3 Enumeration

The general command structure is:

```bash
gobuster s3 -w wordlist.txt
```

Here:

| Component | Purpose |
|---|---|
| `gobuster` | Starts Gobuster |
| `s3` | Selects S3 Mode |
| `-w` | Specifies the wordlist |

## 7.1 Example Wordlist

Create a file:

```bash
nano buckets.txt
```

Add:

```text
company-assets
company-backups
company-logs
company-development
company-production
```

## 7.2 Run Enumeration

```bash
gobuster s3 -w buckets.txt
```

Gobuster processes the candidate bucket names and reports results according to its S3 mode implementation.

## 7.3 Save Results

Use the global output option:

```bash
gobuster s3 \
  -w buckets.txt \
  -o s3-results.txt
```

The output file helps preserve assessment evidence.

---

# 8. Understanding S3 Responses

S3 responses can provide useful information about a bucket.

However, response interpretation requires care.

## 8.1 HTTP 200

A successful response may indicate that the requested operation was accepted.

For example, a successful bucket listing response may indicate that anonymous listing is permitted for that request.

The exact operation and response context matter.

## 8.2 HTTP 403

A `403 Forbidden` response may indicate that the bucket exists but the requested operation is not authorized.

However, do not treat every 403 response as definitive proof of bucket existence.

AWS response behavior and endpoint configuration can affect the result.

## 8.3 HTTP 404

A `404 Not Found` response may indicate that the requested bucket or resource does not exist.

Again, interpret the response in the context of the exact request.

## 8.4 Response Interpretation Table

| Response | Possible Meaning | Important Consideration |
|---|---|---|
| 200 | Request succeeded | Determine what operation succeeded |
| 403 | Access denied | May indicate an existing restricted resource |
| 404 | Resource not found | Confirm endpoint and request |
| 301 | Redirect | Check region or endpoint behavior |
| 400 | Invalid request | Check naming and request format |
| 5xx | Server-side failure | Retry only when appropriate |

## 8.5 Key Principle

**Bucket existence and bucket permissions are different properties.**

A bucket may exist while preventing anonymous access.

---

# 9. Public and Private Buckets

Understanding access control is essential when assessing S3 security.

## 9.1 Private Bucket

A private bucket restricts access to authorized identities and operations.

Example:

```text
Bucket: company-backups
Anonymous listing: Denied
Anonymous object retrieval: Denied
```

## 9.2 Publicly Accessible Bucket

A bucket may permit some operations to anonymous users.

For example:

```text
Bucket: public-assets
Anonymous listing: Allowed
Anonymous object retrieval: Allowed
```

However, public access can be limited to specific objects or operations.

## 9.3 Different Permission Levels

Do not treat S3 access as a single on/off setting.

Consider these separate permissions:

| Permission | Description |
|---|---|
| ListBucket | List objects in a bucket |
| GetObject | Retrieve an object |
| PutObject | Upload an object |
| DeleteObject | Delete an object |

A bucket may allow object retrieval while preventing object listing.

A security assessment should distinguish between these capabilities.

## 9.4 Block Public Access

AWS provides S3 Block Public Access settings.

These settings can be configured at account and bucket levels.

They help prevent unintended public exposure.

A bucket's effective accessibility depends on its policies, access controls, account settings, and the requested operation.

---

# 10. Bucket Naming Strategies

A useful wordlist should reflect the target's naming conventions.

## 10.1 Organization-Based Names

Example:

```text
example-assets
example-backups
example-logs
example-data
```

## 10.2 Environment-Based Names

Example:

```text
example-dev
example-test
example-staging
example-prod
```

## 10.3 Application-Based Names

Example:

```text
portal-assets
portal-backups
api-storage
dashboard-static
```

## 10.4 Purpose-Based Names

Example:

```text
static-files
user-uploads
database-backups
application-logs
```

## 10.5 Keep Wordlists Relevant

A smaller, context-aware wordlist is often more useful than a massive list of unrelated names.

---

# 11. Wordlist Preparation

## 11.1 Create a Wordlist

```bash
nano buckets.txt
```

Example:

```text
example-assets
example-backups
example-logs
example-static
example-development
example-staging
```

## 11.2 Remove Duplicate Entries

```bash
sort -u buckets.txt -o buckets.txt
```

## 11.3 Count Entries

```bash
wc -l buckets.txt
```

## 11.4 Inspect the Wordlist

```bash
cat buckets.txt
```

## 11.5 Validate Naming Format

Avoid:

```text
Example-Assets
company_assets
ab
```

These examples contain uppercase letters, an underscore, or an invalidly short name.

Prefer:

```text
example-assets
company-assets
company-backups
```

---

# 12. Performance and Request Management

Cloud enumeration should be controlled.

Consider:

- Wordlist size.
- Number of candidate names.
- Network latency.
- Request failures.
- Rate limits.
- Assessment scope.

## 12.1 Start Small

Use a small candidate list first.

```bash
gobuster s3 -w small-buckets.txt
```

## 12.2 Monitor Results

Record:

```text
Total Candidates:
Interesting Results:
Errors:
Execution Time:
Notes:
```

## 12.3 Avoid Unnecessary Traffic

A professional assessment does not require testing millions of unrelated names.

Use a justified wordlist and follow the engagement's traffic restrictions.

---

# 13. Common Errors

## 13.1 Invalid Bucket Name

Possible causes:

- Uppercase letters.
- Invalid characters.
- Name shorter than the minimum.
- Name longer than the maximum.

Review the wordlist.

## 13.2 Network Error

Possible causes:

- DNS resolution failure.
- Network connectivity problems.
- Firewall restrictions.
- Proxy configuration.
- AWS endpoint connectivity issues.

## 13.3 Access Denied

A bucket may exist but deny the requested operation.

Do not assume that access denial means the bucket is irrelevant.

## 13.4 No Results

Possible causes:

- No matching candidate names.
- Inappropriate wordlist.
- Incorrect assumptions about naming conventions.
- Network problems.
- Tool version differences.

## 13.5 Unexpected Output

Verify the installed version:

```bash
gobuster version
```

Then inspect:

```bash
gobuster s3 --help
```

---

# 14. Practical Scenarios

The following scenarios use illustrative bucket names. Only run live tests against resources you own or are explicitly authorized to assess.

## Scenario 1 — Basic Bucket Enumeration

Wordlist:

```text
training-assets
training-backups
training-logs
training-static
```

Command:

```bash
gobuster s3 -w buckets.txt
```

Objective:

Understand how S3 Mode processes candidate bucket names.

## Scenario 2 — Organization-Based Wordlist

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
gobuster s3 \
  -w organization-buckets.txt \
  -o organization-results.txt
```

Objective:

Use a context-aware wordlist and preserve the results.

## Scenario 3 — Clean Wordlist

```bash
sort -u buckets.txt -o buckets.txt
```

Then:

```bash
gobuster s3 -w buckets.txt
```

Objective:

Remove duplicate candidates before enumeration.

## Scenario 4 — Result Documentation

Record:

```text
Candidate:
Observed Response:
Bucket Existence Confidence:
Anonymous Listing:
Anonymous Object Retrieval:
Additional Validation:
```

Objective:

Separate bucket discovery from permission analysis.

---

# 15. Professional Enumeration Workflow

A structured S3 assessment should follow these steps.

## Phase 1 — Authorization

Confirm:

- Target organization.
- Authorized AWS resources.
- Permitted testing operations.
- Traffic restrictions.
- Reporting requirements.

## Phase 2 — Naming Research

Identify relevant naming conventions from approved sources.

## Phase 3 — Wordlist Preparation

Prepare a small, relevant candidate list.

## Phase 4 — Gobuster Execution

Run S3 Mode:

```bash
gobuster s3 \
  -w buckets.txt \
  -o s3-results.txt
```

## Phase 5 — Result Classification

Separate:

- Potentially existing buckets.
- Inaccessible buckets.
- Accessible buckets.
- Uncertain responses.

## Phase 6 — Permission Validation

Only within the authorized scope, assess the relevant permissions.

Distinguish:

- Object listing.
- Object retrieval.
- Object upload.
- Object deletion.

Do not perform destructive actions unless they are explicitly authorized and necessary.

## Phase 7 — Reporting

Document:

```text
Finding:
Bucket Name:
Evidence:
Observed Response:
Access Level:
Security Impact:
Validation Method:
Recommendation:
```

---

# 16. Common Mistakes

## Mistake 1 — Confusing Bucket Existence with Public Access

A bucket can exist without allowing anonymous access.

## Mistake 2 — Using Invalid Names

Invalid candidates waste requests and reduce wordlist quality.

## Mistake 3 — Using Unrelated Wordlists

Bucket names often follow predictable naming conventions.

Choose candidates based on the assessment context.

## Mistake 4 — Assuming 403 Always Proves Existence

Response behavior must be interpreted carefully.

## Mistake 5 — Treating S3 Mode as a Full Cloud Audit

Gobuster does not analyze every AWS security configuration.

## Mistake 6 — Ignoring Permissions

Listing objects and retrieving individual objects are different operations.

## Mistake 7 — Performing Unauthorized Access

Bucket discovery does not grant permission to access its contents.

---

# 17. Troubleshooting

## Problem 1 — Gobuster Does Not Recognize S3 Mode

Check:

```bash
gobuster help
gobuster version
```

Update or install a release that supports S3 Mode.

## Problem 2 — No Candidates Are Reported

Review:

- Wordlist quality.
- Candidate naming.
- Network connectivity.
- Tool version.
- Target scope.

## Problem 3 — Invalid Bucket Names

Check for:

- Uppercase characters.
- Underscores.
- Invalid punctuation.
- Incorrect length.

## Problem 4 — Access Denied

Determine whether the response indicates a restricted operation.

Do not assume that a restricted bucket is nonexistent.

## Problem 5 — Network Failures

Check DNS resolution and connectivity to the relevant AWS endpoints.

---

# 18. Practical Exercises

## Exercise 1 — S3 Fundamentals

Explain the difference between:

- AWS account
- Bucket
- Object
- Object key

## Exercise 2 — Bucket Naming

Identify which candidate names are invalid and explain why:

```text
Company-Assets
company_assets
company-assets
ab
company-backups
```

## Exercise 3 — Basic Enumeration

Create a wordlist containing five illustrative bucket names.

Write a Gobuster S3 command that uses the wordlist.

## Exercise 4 — Output Management

Modify your command to save results to:

```text
s3-results.txt
```

## Exercise 5 — Response Interpretation

Explain the possible meaning of:

```text
200
403
404
301
```

Why should these responses be interpreted in context?

## Exercise 6 — Permission Analysis

Explain the difference between:

```text
ListBucket
GetObject
PutObject
DeleteObject
```

## Exercise 7 — Wordlist Optimization

Create a naming strategy based on:

```text
Organization: example
Environments: dev, staging, production
Purposes: assets, backups, logs
```

Write at least six candidate names.

## Exercise 8 — Professional Reporting

Prepare a short assessment report containing:

```text
Target:
Authorization:
Wordlist:
Command:
Observed Results:
Response Interpretation:
Permission Validation:
Conclusion:
```

---

# 19. Knowledge Check

**Question 1:** What does Amazon S3 provide?

A) DNS resolution  
B) Object storage  
C) Network scanning  
D) Database query execution

**Question 2:** What is an S3 bucket?

A) A container for objects  
B) An HTTP header  
C) A DNS record  
D) A network interface

**Question 3:** What does Gobuster S3 Mode primarily help discover?

A) Database passwords  
B) Candidate S3 bucket names  
C) Open network ports  
D) Local files

**Question 4:** Does discovering a bucket prove that it is publicly readable?

A) Yes  
B) No

**Question 5:** What does `ListBucket` relate to?

A) Listing bucket objects  
B) Deleting a bucket  
C) Creating a DNS record  
D) Changing an IP address

**Question 6:** Which response may indicate that a requested operation is not authorized?

A) 200  
B) 301  
C) 403  
D) 404

**Question 7:** Why should bucket-name wordlists be relevant?

A) To reduce unnecessary candidates  
B) To disable AWS security  
C) To increase object permissions  
D) To change bucket ownership

**Question 8:** Which command displays S3 Mode options?

A) `gobuster s3 --help`  
B) `gobuster dns --help`  
C) `gobuster version --s3`  
D) `gobuster cloud`

**Question 9:** Can a bucket allow object retrieval while preventing object listing?

A) Yes  
B) No

**Question 10:** What should you do after identifying a potentially existing bucket?

A) Immediately download its contents  
B) Validate only within the authorized scope  
C) Delete the bucket  
D) Change its permissions

---

# 20. Summary

In this lesson, we explored Gobuster S3 Mode.

We covered:

- Amazon S3 fundamentals.
- Buckets and objects.
- S3 naming conventions.
- Gobuster S3 Mode.
- Basic bucket enumeration.
- Wordlist preparation.
- HTTP response interpretation.
- Public and private bucket concepts.
- S3 permissions.
- Performance management.
- Common errors.
- Professional assessment workflows.

The most important distinction:

**Finding an S3 bucket is not the same as proving that its contents are publicly accessible.**

A reliable assessment separates resource discovery from permission validation.

---

# 21. Final Key Takeaways

✓ Amazon S3 is an object storage service.

✓ Buckets contain objects.

✓ Object keys identify individual objects.

✓ Gobuster S3 Mode checks candidate bucket names.

✓ Bucket names must follow AWS naming rules.

✓ Relevant wordlists improve enumeration quality.

✓ HTTP responses must be interpreted in context.

✓ A 403 response does not automatically prove bucket existence.

✓ Bucket existence and public accessibility are separate properties.

✓ Listing and retrieving objects require different permissions.

✓ Gobuster is not a complete AWS security auditing solution.

✓ All testing must remain within authorized scope.

---

# 22. What's Next?

In the next lesson, we will go deeper into S3 enumeration.

We will explore how bucket naming conventions, candidate generation, and response interpretation fit into a more structured AWS bucket discovery workflow.

**Next Lesson:** `30_AWS_Bucket_Enumeration.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster Releases](https://github.com/OJ/gobuster/releases)
- [Amazon S3 Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [AWS S3 Bucket Naming Rules](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucketnamingrules.html)
- [AWS S3 Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)
- [AWS S3 Access Control](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-overview.html)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

