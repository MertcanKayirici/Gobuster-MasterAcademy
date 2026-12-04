

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 25 — Cloud Storage Assessment

---

## Lab Information

**Lab Number:** 25  
**Category:** Cloud Storage Security Assessment  
**Difficulty:** Advanced  
**Estimated Duration:** 120–150 Minutes  
**Tool:** Gobuster  
**Modes:** S3 and GCS  
**Lab Type:** Practical Assessment

---

# Table of Contents

1. Lab Objective
2. Cloud Storage Security Overview
3. Understanding S3 and GCS
4. Assessment Methodology
5. Define the Assessment Scope
6. Prepare Assessment Wordlists
7. Amazon S3 Assessment
8. Google Cloud Storage Assessment
9. Analyze Access Permissions
10. Identify Security Risks
11. Compare S3 and GCS
12. Reporting and Documentation
13. Final Assessment Scenario
14. Knowledge Questions
15. Completion Criteria

---

# 1. Lab Objective

The objective of this lab is to combine the knowledge acquired in Labs 22 and 23 into a structured cloud storage security assessment.

You will practice:

- Understanding cloud object storage security.
- Identifying candidate S3 and GCS bucket names.
- Preparing targeted wordlists.
- Using Gobuster S3 Mode.
- Using Gobuster GCS Mode.
- Interpreting enumeration results.
- Distinguishing bucket existence from public access.
- Identifying potentially exposed storage resources.
- Understanding access control configurations.
- Preparing professional assessment reports.

This is an assessment-focused lab. The objective is not simply to discover bucket names, but to understand what the results actually demonstrate.

---

# 2. Cloud Storage Security Overview

Cloud storage is widely used to store application data, backups, documents, media, and infrastructure files.

Two commonly used object storage services are:

- Amazon Simple Storage Service (Amazon S3).
- Google Cloud Storage (GCS).

Both services use buckets to organize objects.

A simplified architecture:

```text
Cloud Provider
    |
    +-- Object Storage
          |
          +-- Bucket
                |
                +-- Object
                +-- Object
                +-- Object
```

Incorrect access configurations can expose sensitive information.

## 2.1 Common Exposure Scenarios

| Scenario | Potential Risk |
|---|---|
| Public backup bucket | Exposure of backup archives |
| Public configuration files | Infrastructure information disclosure |
| Public object listing | Discovery of stored object names |
| Excessive write permissions | Unauthorized file uploads |
| Weak access policies | Unauthorized data access |
| Exposed application exports | Disclosure of business or user data |

## 2.2 Assessment Mindset

A professional assessment separates observation from conclusion.

For example:

**Observation:** A bucket candidate was reported by Gobuster.

**Not established:** The bucket contains sensitive information.

**Next step:** Verify the resource's existence, permissions, and exposure using authorized methods.

---

# 3. Understanding S3 and GCS

## 3.1 Amazon S3

Amazon S3 is an object storage service provided by Amazon Web Services.

Important concepts:

- Buckets.
- Objects.
- Bucket policies.
- IAM policies.
- Access Control Lists.
- Block Public Access.
- Object ownership.

Official documentation:

https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html

## 3.2 Google Cloud Storage

Google Cloud Storage is an object storage service provided by Google Cloud.

Important concepts:

- Buckets.
- Objects.
- IAM policies.
- Uniform Bucket-Level Access.
- Public Access Prevention.
- Object metadata.

Official documentation:

https://cloud.google.com/storage/docs

## 3.3 S3 vs GCS

| Feature | Amazon S3 | Google Cloud Storage |
|---|---|---|
| Provider | AWS | Google Cloud |
| Storage container | Bucket | Bucket |
| Stored resource | Object | Object |
| Access management | IAM, bucket policies, ACLs | IAM, ACLs depending on configuration |
| Public access protection | Block Public Access | Public Access Prevention |
| Unified access management | S3 Object Ownership and policy controls | Uniform Bucket-Level Access |
| Gobuster mode | `s3` | `gcs` |

Both platforms support fine-grained permission management, but their configuration models and terminology differ.

---

# 4. Assessment Methodology

A cloud storage assessment should follow a repeatable process.

## 4.1 Assessment Workflow

```text
Define Scope
     |
     v
Identify Cloud Provider
     |
     v
Prepare Wordlists
     |
     v
Run Gobuster Enumeration
     |
     v
Analyze Results
     |
     v
Verify Access Permissions
     |
     v
Assess Potential Exposure
     |
     v
Document Findings
     |
     v
Prepare Final Report
```

## 4.2 Assessment Phases

| Phase | Objective |
|---|---|
| Preparation | Define authorized targets |
| Discovery | Generate candidate bucket names |
| Enumeration | Test candidates using Gobuster |
| Verification | Confirm actual access permissions |
| Analysis | Evaluate potential security impact |
| Reporting | Document evidence and recommendations |

## 4.3 Important Rule

A successful enumeration result does not automatically establish a security vulnerability.

A vulnerability requires evidence of an unintended security weakness or exposure.

---

# 5. Define the Assessment Scope

Before executing any commands, define the assessment scope.

## 5.1 Authorized Targets

Use only:

- Your own AWS accounts.
- Your own Google Cloud projects.
- Explicitly authorized assessment environments.
- Controlled training resources.

Do not enumerate random third-party bucket names or attempt to access unrelated organizations' storage.

## 5.2 Scope Template

Create:

```text
cloud-assessment-scope.md
```

Use:

```markdown
# Cloud Storage Assessment Scope

## Assessment Information

- Assessment Name:
- Date:
- Assessor:
- Authorization Reference:

## AWS Scope

- Account:
- Approved Bucket Names or Naming Prefixes:
- Allowed Operations:
- Excluded Resources:

## GCS Scope

- Project:
- Approved Bucket Names or Naming Prefixes:
- Allowed Operations:
- Excluded Resources:

## Restrictions

- No unauthorized data access.
- No unauthorized uploads.
- No deletion or modification.
- No access to unrelated resources.
- No public internet-wide scanning.

## Assessment Objectives

- Bucket discovery.
- Permission review.
- Public exposure verification.
- Security configuration review.
- Reporting.
```

A clear scope prevents accidental testing outside the approved environment.

---

# 6. Prepare Assessment Wordlists

The first practical step is to create targeted candidate lists.

## 6.1 Create Directories

```bash
mkdir -p ~/Gobuster-Lab/Wordlists/cloud
mkdir -p ~/Gobuster-Lab/Results/cloud/aws
mkdir -p ~/Gobuster-Lab/Results/cloud/gcs
```

## 6.2 Create a Company-Based Wordlist

For this exercise, use the fictional company name `training-portal`.

Create:

```text
training-portal-cloud.txt
```

Add:

```text
training-portal-assets
training-portal-backups
training-portal-logs
training-portal-documents
training-portal-uploads
training-portal-media
training-portal-static
training-portal-data
training-portal-dev
training-portal-prod
training-portal-archive
training-portal-storage
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/cloud/training-portal-cloud.txt
```

## 6.3 Create a Purpose-Based Wordlist

Create:

```text
cloud-purpose.txt
```

Add:

```text
assets
backups
archive
documents
uploads
downloads
logs
media
static
data
storage
database
exports
development
production
staging
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/cloud/cloud-purpose.txt
```

## 6.4 Create Environment-Based Candidates

Create:

```text
cloud-environments.txt
```

Add:

```text
dev
development
test
testing
stage
staging
prod
production
backup
backup-storage
internal
private
public
archive
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/cloud/cloud-environments.txt
```

## 6.5 Inspect Wordlists

```bash
wc -l ~/Gobuster-Lab/Wordlists/cloud/*.txt
```

Review the contents:

```bash
cat ~/Gobuster-Lab/Wordlists/cloud/training-portal-cloud.txt
```

```bash
cat ~/Gobuster-Lab/Wordlists/cloud/cloud-purpose.txt
```

```bash
cat ~/Gobuster-Lab/Wordlists/cloud/cloud-environments.txt
```

## 6.6 Wordlist Strategy

A good cloud storage wordlist should be based on relevant naming conventions.

Useful information includes:

- Approved organization names.
- Application names.
- Environment names.
- Known storage purposes.
- Existing naming conventions.

Avoid assuming that every company uses the same bucket naming structure.

---

# 7. Amazon S3 Assessment

This section combines the S3 knowledge from Lab 22 with a structured assessment workflow.

## 7.1 Inspect S3 Mode

Run:

```bash
gobuster s3 --help
```

Check your installed version:

```bash
gobuster version
```

The available options may differ between releases.

## 7.2 Basic S3 Enumeration

The basic syntax is:

```bash
gobuster s3 -w bucket-names.txt
```

For the controlled training exercise:

```bash
gobuster s3 \
  -w ~/Gobuster-Lab/Wordlists/cloud/training-portal-cloud.txt
```

The candidate names are fictional. This exercise may produce no discoveries.

## 7.3 Verbose Enumeration

Run:

```bash
gobuster s3 \
  -w ~/Gobuster-Lab/Wordlists/cloud/training-portal-cloud.txt \
  -v
```

Review the additional output.

## 7.4 Debug Output

Run:

```bash
gobuster s3 \
  -w ~/Gobuster-Lab/Wordlists/cloud/training-portal-cloud.txt \
  --debug
```

Debug output can help investigate unexpected behavior.

## 7.5 Save Results

Run:

```bash
gobuster s3 \
  -w ~/Gobuster-Lab/Wordlists/cloud/training-portal-cloud.txt \
  -o ~/Gobuster-Lab/Results/cloud/aws/s3-results.txt
```

Inspect:

```bash
cat ~/Gobuster-Lab/Results/cloud/aws/s3-results.txt
```

## 7.6 S3 Assessment Considerations

When reviewing an S3 result, consider:

- Does the result establish bucket existence?
- Is anonymous listing permitted?
- Can an object be retrieved anonymously?
- Are write operations restricted?
- Are permissions consistent with the intended business purpose?

Do not assume that bucket discovery proves public object access.

## 7.7 Review AWS Security Controls

For resources you own or are authorized to assess, review:

**S3 Block Public Access**

https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html

**Amazon S3 Security Best Practices**

https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html

Important controls include:

- Account-level Block Public Access.
- Bucket-level Block Public Access.
- Bucket policies.
- IAM permissions.
- Object ownership settings.
- Access logging and monitoring.

AWS recommends using S3 Block Public Access unless public access is explicitly required. <https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html>

---

# 8. Google Cloud Storage Assessment

This section applies the same assessment workflow to GCS.

## 8.1 Inspect GCS Mode

Run:

```bash
gobuster gcs --help
```

Check the installed version:

```bash
gobuster version
```

## 8.2 Basic GCS Enumeration

The basic syntax is:

```bash
gobuster gcs -w bucket-names.txt
```

Run the controlled exercise:

```bash
gobuster gcs \
  -w ~/Gobuster-Lab/Wordlists/cloud/training-portal-cloud.txt
```

## 8.3 Verbose Enumeration

Run:

```bash
gobuster gcs \
  -w ~/Gobuster-Lab/Wordlists/cloud/training-portal-cloud.txt \
  -v
```

Review the results and compare them with the S3 assessment.

## 8.4 Debug Output

Run:

```bash
gobuster gcs \
  -w ~/Gobuster-Lab/Wordlists/cloud/training-portal-cloud.txt \
  --debug
```

Use the output to investigate unexpected responses.

## 8.5 Save Results

Run:

```bash
gobuster gcs \
  -w ~/Gobuster-Lab/Wordlists/cloud/training-portal-cloud.txt \
  -o ~/Gobuster-Lab/Results/cloud/gcs/gcs-results.txt
```

Inspect:

```bash
cat ~/Gobuster-Lab/Results/cloud/gcs/gcs-results.txt
```

## 8.6 Review GCS Security Controls

For authorized resources, review:

**Public Access Prevention**

https://cloud.google.com/storage/docs/public-access-prevention

**Uniform Bucket-Level Access**

https://cloud.google.com/storage/docs/uniform-bucket-level-access

**Access Control Overview**

https://cloud.google.com/storage/docs/access-control

Important controls include:

- IAM policies.
- Public Access Prevention.
- Uniform Bucket-Level Access.
- Service account permissions.
- Object access configuration.
- Audit logging.

Google recommends using Uniform Bucket-Level Access for centralized IAM-based permissions and Public Access Prevention where public exposure is not intended. <Cite refs={["turn733228search1","turn733228search4","turn733228search0"]}/>

---

# 9. Analyze Access Permissions

This is one of the most important sections of the assessment.

Discovering a bucket and proving that its contents are accessible are separate tasks.

## 9.1 Access Levels

Evaluate these questions independently:

| Assessment Question | What It Establishes |
|---|---|
| Does the bucket exist? | Resource existence |
| Can anonymous users list objects? | Listing exposure |
| Can anonymous users retrieve objects? | Read exposure |
| Can unauthorized users upload objects? | Write exposure |
| Can unauthorized users delete objects? | Delete exposure |

A positive result for one operation does not automatically prove the others.

## 9.2 Example Assessment Scenario

Imagine Gobuster reports an interesting candidate:

```text
training-portal-backups
```

You should not immediately conclude that the bucket is vulnerable.

Instead, document:

```text
Candidate:
training-portal-backups

Discovery:
Reported by Gobuster

Existence:
Requires independent verification

Anonymous Listing:
Not yet verified

Anonymous Object Retrieval:
Not yet verified

Write Permissions:
Not tested

Security Conclusion:
Insufficient evidence to establish exposure
```

## 9.3 Permission Verification

For an owned AWS account, use the AWS Console or authorized AWS CLI credentials to review bucket policies and public access settings.

For example:

```bash
aws s3api get-public-access-block \
  --bucket YOUR_OWN_BUCKET
```

Review the bucket policy:

```bash
aws s3api get-bucket-policy \
  --bucket YOUR_OWN_BUCKET
```

These commands require appropriate AWS permissions.

For an owned GCS project, use the Google Cloud Console or authorized `gcloud` commands.

Inspect a bucket's metadata:

```bash
gcloud storage buckets describe gs://YOUR_OWN_BUCKET
```

Review the IAM policy:

```bash
gcloud storage buckets get-iam-policy gs://YOUR_OWN_BUCKET
```

Replace the placeholders with resources you own or are authorized to inspect.

Do not use these commands against unrelated resources.

## 9.4 Public Access Indicators

For AWS S3, investigate:

- Public access block settings.
- Bucket policies.
- ACL configuration.
- Object ownership.

For GCS, investigate:

- IAM bindings.
- `allUsers` and `allAuthenticatedUsers` principals.
- Public Access Prevention.
- Uniform Bucket-Level Access.

A public-access setting must be interpreted together with the actual permissions and intended application behavior.

---

# 10. Identify Security Risks

After verification, assess the potential impact.

## 10.1 Sensitive Backup Exposure

Backup archives may contain:

- Database exports.
- Application configuration.
- Internal documents.
- User information.
- Infrastructure metadata.

## 10.2 Configuration Exposure

Configuration files may reveal:

- Internal hostnames.
- IP addresses.
- Application settings.
- Service endpoints.
- Credentials or secret references.

Never reproduce actual secrets in a report.

## 10.3 Public Object Listing

Public listing may reveal:

- File naming conventions.
- Internal project names.
- Backup schedules.
- Application architecture.
- Stored data categories.

## 10.4 Unauthorized Write Access

Unintended write permissions can introduce:

- Unauthorized file uploads.
- Data tampering.
- Malicious content hosting.
- Storage abuse.
- Application integrity problems.

## 10.5 Risk Assessment

Use this simple matrix:

| Severity | Description |
|---|---|
| Critical | Confirmed exposure of highly sensitive data or severe unauthorized control |
| High | Confirmed access to sensitive information or significant unauthorized modification capability |
| Medium | Limited exposure or meaningful information disclosure |
| Low | Minor information disclosure with limited impact |
| Informational | Observation without a confirmed security weakness |

Severity must be based on evidence, data sensitivity, exposure, and business impact.

Do not assign severity based only on a Gobuster result.

---

# 11. Compare S3 and GCS

Create a comparison based on your observations.

| Assessment Area | Amazon S3 | Google Cloud Storage |
|---|---|---|
| Gobuster Mode | `s3` | `gcs` |
| Basic command | `gobuster s3 -w list.txt` | `gobuster gcs -w list.txt` |
| Storage resource | Bucket | Bucket |
| Access management | IAM, policies, ACLs | IAM, ACLs depending on configuration |
| Public protection | Block Public Access | Public Access Prevention |
| Centralized permissions | IAM and S3 ownership controls | Uniform Bucket-Level Access |
| Result verification | AWS Console and authorized CLI | Google Cloud Console and authorized CLI |

## 11.1 Comparison Questions

Answer:

1. What are the similarities between S3 and GCS?
2. How do their public access controls differ?
3. What does Gobuster discover in each mode?
4. Why is permission verification necessary?
5. Which service's access control model do you find easier to understand?
6. Why should cloud storage assessments be evidence-driven?

---

# 12. Reporting and Documentation

A professional assessment report should communicate what was tested, what was discovered, and what was verified.

## 12.1 Create the Final Report

Create:

```text
cloud-storage-assessment-report.md
```

Use the following structure:

```markdown
# Cloud Storage Security Assessment Report

## 1. Executive Summary

Summarize the assessment objective, scope, and overall outcome.

## 2. Assessment Information

- Assessment Date:
- Assessor:
- Gobuster Version:
- Authorization Reference:

## 3. Scope

### AWS

- Approved Resources:
- Allowed Operations:
- Exclusions:

### GCS

- Approved Resources:
- Allowed Operations:
- Exclusions:

## 4. Methodology

- Wordlist Preparation:
- S3 Enumeration:
- GCS Enumeration:
- Permission Verification:
- Risk Analysis:

## 5. Findings

### Finding 01

- Title:
- Affected Resource:
- Severity:
- Description:
- Evidence:
- Impact:
- Recommendation:

### Finding 02

- Title:
- Affected Resource:
- Severity:
- Description:
- Evidence:
- Impact:
- Recommendation:

## 6. Technical Observations

- S3 Results:
- GCS Results:
- Access Control Review:
- Unverified Observations:

## 7. Recommendations

- Review public access settings.
- Apply least-privilege permissions.
- Protect backup storage.
- Review IAM policies.
- Enable appropriate monitoring.
- Remove unnecessary permissions.

## 8. Conclusion

Summarize confirmed findings and remaining limitations.

## 9. References

- AWS S3 Documentation:
- Google Cloud Storage Documentation:
- Gobuster Documentation:
```

## 12.2 Evidence Requirements

For each finding, include:

- The affected resource.
- The assessment command or verification method.
- Relevant output.
- The verified access condition.
- The security impact.
- A practical remediation.

Remove secrets and personal data from evidence.

## 12.3 Example Finding

```markdown
### Finding 01 — Unintended Public Object Access

**Severity:** High

**Affected Resource:** Authorized training bucket

**Description:**

The assessment identified an object that could be retrieved
without the intended authentication requirement.

**Evidence:**

The object access condition was independently verified
using an authorized test.

**Impact:**

An unauthorized party could retrieve the exposed object.

**Recommendation:**

Review bucket IAM policies, remove unnecessary public
permissions, and enforce appropriate public access controls.
```

This is a report template. It is not a claim that your lab has a confirmed vulnerability.

---

# 13. Final Assessment Scenario

You are performing a cloud storage assessment for a fictional organization called `training-portal`.

The organization uses both AWS and Google Cloud.

Your task is to prepare a complete assessment workflow.

## Scenario Objectives

### Phase 1 — Preparation

1. Create the assessment directory.
2. Define the authorized scope.
3. Prepare three targeted wordlists.
4. Record the installed Gobuster version.
5. Inspect S3 and GCS help output.

### Phase 2 — Enumeration

1. Execute S3 Mode using the approved wordlist.
2. Save the results.
3. Execute GCS Mode using the approved wordlist.
4. Save the results.
5. Compare the outputs.

### Phase 3 — Verification

For each interesting candidate:

1. Record the discovery result.
2. Verify existence using an authorized method.
3. Review access policies.
4. Determine whether anonymous listing is permitted.
5. Determine whether object retrieval is permitted.
6. Record any unverified permissions.

### Phase 4 — Risk Assessment

Evaluate:

- Sensitive data exposure.
- Public listing.
- Unintended read access.
- Unintended write access.
- Excessive permissions.
- Missing public access protections.

### Phase 5 — Reporting

Prepare:

- Scope document.
- Wordlist inventory.
- Enumeration output.
- Verification notes.
- Risk assessment.
- Final report.

## Expected Deliverables

```text
Cloud-Storage-Assessment/
|
+-- Scope/
|     +-- cloud-assessment-scope.md
|
+-- Wordlists/
|     +-- training-portal-cloud.txt
|     +-- cloud-purpose.txt
|     +-- cloud-environments.txt
|
+-- Results/
|     +-- aws/
|     |     +-- s3-results.txt
|     |
|     +-- gcs/
|           +-- gcs-results.txt
|
+-- Evidence/
|     +-- verification-notes.md
|
+-- Reports/
      +-- cloud-storage-assessment-report.md
```

Your final report must distinguish confirmed findings from unverified observations.

---

# 14. Knowledge Questions

Answer all questions independently.

1. What is object storage?
2. What is the difference between a bucket and an object?
3. What is Amazon S3?
4. What is Google Cloud Storage?
5. What does Gobuster S3 Mode enumerate?
6. What does Gobuster GCS Mode enumerate?
7. Why are targeted wordlists important?
8. Does a discovered bucket automatically represent a vulnerability?
9. What is the difference between public listing and public object retrieval?
10. What is AWS S3 Block Public Access?
11. What is Google Cloud Public Access Prevention?
12. What is Uniform Bucket-Level Access?
13. Why is least privilege important?
14. How can public write access affect an organization?
15. What information should be included in an assessment report?
16. Why should every security finding have supporting evidence?
17. Why should severity not be assigned based only on discovery output?
18. What is the difference between an observation and a confirmed finding?

---

# 15. Completion Criteria

- [ ] Cloud storage architecture understood.
- [ ] S3 and GCS differences understood.
- [ ] Assessment scope documented.
- [ ] Three targeted wordlists created.
- [ ] Gobuster S3 Mode reviewed.
- [ ] Gobuster GCS Mode reviewed.
- [ ] S3 enumeration executed within authorized scope.
- [ ] GCS enumeration executed within authorized scope.
- [ ] Results saved.
- [ ] Bucket existence distinguished from object access.
- [ ] Access permissions reviewed.
- [ ] Security risks evaluated.
- [ ] AWS security controls reviewed.
- [ ] Google Cloud security controls reviewed.
- [ ] Assessment report completed.
- [ ] Knowledge questions answered.
- [ ] Final assessment deliverables organized.

---

# Part 05 — Completion

<em>Cloud Storage and TFTP</em>

You have completed the five practical labs in Part 05.

The topics covered:

| Lab | Topic |
|---|---|
| 22 | AWS S3 Enumeration |
| 23 | GCS Bucket Enumeration |
| 24 | TFTP File Discovery |
| 25 | Cloud Storage Assessment |

The skills developed in this section include cloud storage enumeration, TFTP file discovery, access control analysis, and security reporting.

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>05 — Practical Labs Completed</em><br><br>
  Discover • Enumerate • Verify • Assess • Report
</p>

