

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 22 — AWS S3 Enumeration

---

## Lab Information

**Lab Number:** 22  
**Category:** Cloud Storage Enumeration  
**Difficulty:** Intermediate–Advanced  
**Estimated Duration:** 90–120 Minutes  
**Tool:** Gobuster  
**Mode:** S3 Mode  
**Lab Type:** Practical Exercise

---

# Table of Contents

1. Lab Objective
2. Understanding Amazon S3
3. Understanding S3 Buckets and Naming
4. S3 Access Permissions
5. Prepare the Lab Environment
6. Create Bucket Name Wordlists
7. Understand Gobuster S3 Mode
8. Execute S3 Enumeration
9. Analyze and Verify Results
10. Security Risks and Misconfigurations
11. Troubleshooting
12. Lab Tasks
13. Completion Criteria

---

# 1. Lab Objective

The objective of this lab is to understand Amazon S3 storage and how Gobuster can enumerate candidate bucket names.

By the end of this lab, you should be able to:

- Explain Amazon S3.
- Understand buckets and objects.
- Understand common S3 bucket naming conventions.
- Explain public and private bucket access.
- Understand the purpose of Gobuster S3 Mode.
- Create custom bucket name wordlists.
- Execute S3 enumeration.
- Interpret enumeration results.
- Understand common S3 exposure risks.
- Document findings responsibly.

---

# 2. Understanding Amazon S3

Amazon Simple Storage Service (Amazon S3) is an object storage service provided by Amazon Web Services.

It is commonly used to store:

- Images.
- Documents.
- Backups.
- Application assets.
- Log files.
- Static website content.
- Data exports.
- Software packages.

S3 stores data as objects inside buckets.

## 2.1 Understanding the Basic Structure

The basic hierarchy is:

```text
Amazon S3
   |
   +-- Bucket
         |
         +-- Object
         |
         +-- Object
         |
         +-- Object
```

Example:

```text
company-assets
    |
    +-- logo.png
    |
    +-- images/banner.jpg
    |
    +-- documents/manual.pdf
```

A bucket is a container for objects.

An object represents the stored data and its associated metadata.

## 2.2 Example S3 Bucket Names

Organizations frequently use names based on:

- Company names.
- Product names.
- Application names.
- Development environments.
- Geographic locations.
- Backup purposes.
- Department names.

Examples:

```text
acme-assets
acme-backups
acme-dev
acme-production
acme-logs
acme-static
```

These are illustrative names, not real targets.

## 2.3 S3 URLs

An S3 bucket can be accessed through AWS endpoints.

A common virtual-hosted-style URL looks like:

```text
https://bucket-name.s3.region.amazonaws.com
```

For example:

```text
https://example-assets.s3.us-east-1.amazonaws.com
```

The actual endpoint and region depend on the bucket configuration.

---

# 3. Understanding S3 Buckets and Naming

Bucket name discovery is one part of cloud storage enumeration.

Gobuster can test candidate names against S3 endpoints.

## 3.1 Common Naming Conventions

Organizations may use naming patterns such as:

| Purpose | Example |
|---|---|
| Public assets | `company-assets` |
| Backups | `company-backups` |
| Development | `company-dev` |
| Production | `company-prod` |
| Logs | `company-logs` |
| Documents | `company-documents` |
| Static website | `company-static` |
| Application data | `company-data` |

These naming conventions can help construct a targeted wordlist.

## 3.2 Bucket Name Requirements

Amazon S3 bucket names have naming restrictions.

Important considerations include:

- Bucket names must be globally unique within an AWS partition.
- Names generally contain lowercase letters, numbers, periods, and hyphens.
- Names must satisfy AWS length requirements.
- Certain reserved prefixes and suffixes have special purposes.
- Some names are incompatible with virtual-hosted-style HTTPS addressing.

Always consult current AWS documentation when validating naming rules.

---

# 4. S3 Access Permissions

Finding a bucket does not mean that its contents are publicly accessible.

This distinction is critical.

## 4.1 Private Buckets

A private bucket restricts access according to its permissions and policies.

An unauthenticated request may receive an access-denied response.

## 4.2 Publicly Accessible Buckets

A bucket may allow anonymous users to perform certain operations.

Possible permissions include:

- Listing objects.
- Reading objects.
- Writing objects.
- Deleting objects.

These permissions are separate.

A bucket might allow object downloads without allowing object listing.

## 4.3 Common Access Outcomes

| Outcome | Meaning |
|---|---|
| Bucket does not exist | The candidate name does not identify an existing bucket |
| Access denied | The requested operation is not authorized |
| Public listing | Anonymous listing is permitted |
| Public object access | Some objects can be retrieved anonymously |
| Authentication required | Access requires appropriate AWS credentials |

The exact response depends on the endpoint, request, and bucket configuration.

## 4.4 Important Distinction

Do not confuse:

**Bucket existence**

with:

**Public object access**

and:

**Public object listing**

These are three different observations.

A bucket can exist while remaining completely private.

---

# 5. Prepare the Lab Environment

We will use Gobuster and a controlled wordlist.

No AWS account or cloud credentials are required for the basic enumeration exercise.

Create the directories:

```bash
mkdir -p ~/Gobuster-Lab/Wordlists/custom
mkdir -p ~/Gobuster-Lab/Results/s3
```

Check the Gobuster installation:

```bash
gobuster version
```

Confirm that S3 Mode is available:

```bash
gobuster help
```

You should see an S3 mode entry similar to:

```text
s3    Uses AWS bucket enumeration mode
```

Inspect its options:

```bash
gobuster s3 --help
```

Read the options carefully before running a scan.

---

# 6. Create Bucket Name Wordlists

A good bucket wordlist should contain relevant candidate names.

## 6.1 Create a Basic Wordlist

Create:

```text
s3-basic.txt
```

Add:

```text
example-assets
example-backups
example-dev
example-prod
example-logs
example-documents
example-static
example-data
example-media
example-uploads
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/custom/s3-basic.txt
```

These names are training examples.

## 6.2 Create a Generic Wordlist

Create:

```text
s3-generic.txt
```

Add:

```text
assets
backups
dev
development
prod
production
logs
documents
static
media
uploads
downloads
archive
storage
data
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/custom/s3-generic.txt
```

## 6.3 Inspect the Wordlists

```bash
cat ~/Gobuster-Lab/Wordlists/custom/s3-basic.txt
```

```bash
cat ~/Gobuster-Lab/Wordlists/custom/s3-generic.txt
```

Count the entries:

```bash
wc -l ~/Gobuster-Lab/Wordlists/custom/s3-basic.txt
```

```bash
wc -l ~/Gobuster-Lab/Wordlists/custom/s3-generic.txt
```

## 6.4 Build a Target-Specific Wordlist

For an authorized assessment, candidate names can be based on known application terminology.

For example, if an organization uses the application name `portal`, reasonable naming hypotheses might include:

```text
portal-assets
portal-backups
portal-logs
portal-static
portal-documents
```

Do not assume that a naming convention proves the existence of a bucket.

---

# 7. Understand Gobuster S3 Mode

Gobuster provides a dedicated S3 enumeration mode.

Its purpose is to test candidate bucket names and identify interesting responses.

## 7.1 Basic Syntax

```bash
gobuster s3 -w wordlist.txt
```

The `-w` option specifies the bucket name wordlist.

## 7.2 Important Options

| Option | Purpose |
|---|---|
| `s3` | Select Amazon S3 enumeration mode |
| `-w` | Specify the bucket name wordlist |
| `-o` | Save results to a file |
| `-t` | Configure concurrent threads |
| `-v` | Enable verbose output |
| `--debug` | Display debugging information |

Available options can vary by Gobuster version.

Use:

```bash
gobuster s3 --help
```

as the authoritative reference for your installed version.

## 7.3 Understand the Enumeration Process

Conceptually, Gobuster:

1. Reads a candidate bucket name.
2. Constructs an S3 request for that candidate.
3. Sends the request.
4. Evaluates the response.
5. Reports interesting results.
6. Continues with the remaining wordlist entries.

The exact request and response handling depend on the Gobuster implementation and version.

---

# 8. Execute S3 Enumeration

Only perform these exercises against systems and cloud resources you are authorized to assess.

## 8.1 Inspect the Basic Command

Run:

```bash
gobuster s3 --help
```

Review the available options.

## 8.2 Execute a Small Enumeration

For this exercise, use the training wordlist:

```bash
gobuster s3 \
  -w ~/Gobuster-Lab/Wordlists/custom/s3-basic.txt
```

Observe:

- Candidate names.
- Reported bucket results.
- Error messages.
- Execution time.

The training names are illustrative. The scan may not find any existing buckets.

## 8.3 Enable Verbose Output

Run:

```bash
gobuster s3 \
  -w ~/Gobuster-Lab/Wordlists/custom/s3-basic.txt \
  -v
```

Verbose output can provide additional information about discovered buckets.

## 8.4 Enable Debug Output

Run:

```bash
gobuster s3 \
  -w ~/Gobuster-Lab/Wordlists/custom/s3-basic.txt \
  --debug
```

Use debug output to understand how Gobuster processes requests and handles errors.

## 8.5 Save Results

Run:

```bash
gobuster s3 \
  -w ~/Gobuster-Lab/Wordlists/custom/s3-basic.txt \
  -o ~/Gobuster-Lab/Results/s3/s3-basic-results.txt
```

Inspect:

```bash
cat ~/Gobuster-Lab/Results/s3/s3-basic-results.txt
```

## 8.6 Test the Generic Wordlist

Run:

```bash
gobuster s3 \
  -w ~/Gobuster-Lab/Wordlists/custom/s3-generic.txt \
  -o ~/Gobuster-Lab/Results/s3/s3-generic-results.txt
```

Compare the output with the first scan.

Consider:

- Which wordlist is more targeted?
- Which one contains more irrelevant candidates?
- How does wordlist quality affect enumeration?
- Why should large scans be carefully scoped?

---

# 9. Analyze and Verify Results

An enumeration result should be treated as an observation that requires interpretation.

## 9.1 Identify the Result Type

For every interesting result, determine whether the evidence supports:

- Bucket existence.
- Anonymous object listing.
- Anonymous object retrieval.
- Access denial.
- An inconclusive result.

Do not report a bucket as publicly exposed solely because its name was identified.

## 9.2 Verify Through AWS Documentation and Tools

AWS provides official documentation and tools for S3 access and configuration.

Useful resources:

- Amazon S3 User Guide:
  https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html

- S3 Block Public Access:
  https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html

- S3 Bucket Policies:
  https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-policies.html

- AWS CLI S3 Commands:
  https://docs.aws.amazon.com/cli/latest/reference/s3/

For resources you own or are authorized to assess, use the appropriate AWS account and permissions to verify configuration.

## 9.3 What Should Be Recorded?

For each finding, document:

| Field | Description |
|---|---|
| Candidate name | Tested bucket name |
| Result | Gobuster output |
| Evidence | Relevant response or output |
| Access state | Confirmed, denied, or unknown |
| Verification | How the result was checked |
| Notes | Remaining uncertainty |

## 9.4 Avoid Unsupported Conclusions

Examples:

**Observation:** Gobuster reports a candidate bucket.

**Unsupported conclusion:** The bucket contains sensitive information.

**Better conclusion:** The candidate produced a response that Gobuster identified as interesting. Its object permissions and contents require separate authorized verification.

---

# 10. Security Risks and Misconfigurations

Misconfigured S3 buckets can expose sensitive information.

Potential risks include:

## 10.1 Public Data Exposure

Sensitive files may be accessible without authentication.

Examples:

- Internal documents.
- Backups.
- Application exports.
- Log files.
- Configuration files.

## 10.2 Public Write Access

Unrestricted write permissions can allow unauthorized uploads.

Possible consequences include:

- Hosting malicious files.
- Content tampering.
- Storage abuse.
- Reputational damage.

## 10.3 Insecure Backup Storage

Backup buckets may contain:

- Database exports.
- Archived application data.
- Configuration snapshots.
- Old application releases.

## 10.4 Excessive Permissions

Bucket policies and access controls should follow least privilege.

A resource should only grant the permissions required for its intended use.

## 10.5 Defensive Recommendations

Organizations should:

- Enable S3 Block Public Access where appropriate.
- Review bucket policies.
- Review access control lists.
- Apply least-privilege permissions.
- Enable appropriate logging and monitoring.
- Audit public access regularly.
- Protect backups and sensitive exports.
- Review access changes over time.

---

# 11. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| S3 mode unavailable | Incorrect or old Gobuster installation | Check `gobuster version` |
| No results | No matching candidate names | Review wordlist quality |
| Access denied | Bucket or operation is restricted | Record the access state |
| Network errors | Connectivity or DNS issue | Verify network access |
| Unexpected output | Version-specific behavior | Inspect `gobuster s3 --help` |
| Wordlist not found | Incorrect file path | Verify using `ls` |
| Scan takes too long | Large wordlist or concurrency settings | Use a smaller authorized test list |
| Debug output is confusing | Request or response details are unfamiliar | Review one result at a time |

Useful commands:

```bash
gobuster version
```

```bash
gobuster help
```

```bash
gobuster s3 --help
```

```bash
ls -l ~/Gobuster-Lab/Wordlists/custom/
```

```bash
cat ~/Gobuster-Lab/Results/s3/s3-basic-results.txt
```

---

# 12. Lab Tasks

Complete these tasks independently.

## Task 1 — Understand Amazon S3

Answer:

1. What is Amazon S3?
2. What is a bucket?
3. What is an object?
4. What is the difference between a bucket and an object?
5. What types of data are commonly stored in S3?

## Task 2 — Understand Bucket Naming

Create a list of ten plausible bucket names for a fictional application called `training-portal`.

Separate them into:

- Development.
- Production.
- Backups.
- Static assets.
- Logs.

Explain why naming conventions are useful during enumeration.

## Task 3 — Understand Access Permissions

Explain the difference between:

- Existing bucket.
- Publicly listable bucket.
- Publicly readable object.
- Private bucket.

Why is it incorrect to treat these as equivalent?

## Task 4 — Prepare Gobuster

Run:

```bash
gobuster version
```

Then:

```bash
gobuster s3 --help
```

Record the version and available options.

## Task 5 — Create Wordlists

Create:

- `s3-basic.txt`
- `s3-generic.txt`

Include at least ten entries in each.

## Task 6 — Execute S3 Enumeration

Run Gobuster using the basic wordlist.

Save the output.

Repeat with the generic wordlist.

Compare the results.

## Task 7 — Analyze Results

For every interesting result, record:

- Candidate bucket name.
- Gobuster output.
- What the output establishes.
- What remains unverified.

## Task 8 — Security Research

Read the AWS documentation linked in this lab.

Explain:

1. What is S3 Block Public Access?
2. What is a bucket policy?
3. Why is least privilege important?
4. Why should backups receive special protection?

## Task 9 — Assessment Notes

Create:

```text
s3-enumeration-assessment.md
```

Use this structure:

```markdown
# AWS S3 Enumeration Assessment

## 1. Assessment Information

- Date:
- Gobuster Version:
- Scope:
- Authorization:

## 2. Wordlist Information

- Wordlist:
- Number of Entries:
- Naming Strategy:

## 3. Enumeration

- Command:
- Output File:
- Interesting Results:

## 4. Result Analysis

- Candidate:
- Observed Result:
- Access State:
- Verification Evidence:

## 5. Security Considerations

- Potential Exposure:
- Permissions:
- Unverified Assumptions:

## 6. Conclusion

Summarize confirmed observations and remaining uncertainties.
```

## Task 10 — Knowledge Questions

1. What does Gobuster S3 Mode enumerate?
2. What does the `-w` option specify?
3. What is the purpose of verbose output?
4. What is the purpose of debug output?
5. Why are targeted wordlists useful?
6. Does discovering a bucket prove that it is publicly readable?
7. What is the difference between public listing and public object access?
8. What risks can public write access introduce?
9. Why should backup buckets receive additional attention?
10. What is the purpose of S3 Block Public Access?

---

# 13. Completion Criteria

- [ ] Amazon S3 architecture understood.
- [ ] Buckets and objects distinguished.
- [ ] Bucket naming conventions understood.
- [ ] Public and private access distinguished.
- [ ] Gobuster S3 Mode inspected.
- [ ] Basic bucket wordlist created.
- [ ] Generic bucket wordlist created.
- [ ] S3 enumeration commands executed.
- [ ] Verbose output reviewed.
- [ ] Debug output reviewed.
- [ ] Results saved.
- [ ] Findings interpreted carefully.
- [ ] AWS security documentation reviewed.
- [ ] Assessment notes completed.
- [ ] Knowledge questions answered.

**Next Lab:** `23_GCS_Bucket_Enumeration.md`

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>05 — Practical Labs</em><br><br>
  Discover • Enumerate • Interpret • Secure
</p>

