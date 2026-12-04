

# Gobuster Master Academy

# 06 — Quizzes

# Quiz 05 — Cloud Storage and TFTP

**Labs Covered:** 22–25  
**Difficulty:** Intermediate – Advanced  
**Total Questions:** 25  
**Total Points:** 100  
**Passing Score:** 70

---

## Exam Instructions

- Answer all 25 questions.
- Each question is worth 4 points.
- Select the most accurate answer for multiple-choice questions.
- Explain your reasoning in scenario-based questions.
- Use only cloud resources and TFTP servers you own or are explicitly authorized to assess.
- Check your installed Gobuster version's help output before relying on version-specific options.
- Do not assume that discovering a resource proves that it is publicly accessible.

### Scoring

| Score | Result |
|---|---|
| 90–100 | Excellent |
| 80–89 | Very Good |
| 70–79 | Passed |
| 0–69 | Needs Improvement |

---

# Section 1 — AWS S3 Enumeration

**Questions 1–5 | 20 Points**

### Question 1

What is Amazon S3?

A. A network port scanner  
B. An object storage service provided by AWS  
C. A DNS resolver  
D. A file transfer protocol

### Question 2

In Amazon S3, what is a bucket?

A. A container used to organize objects  
B. A TCP connection  
C. A DNS record  
D. A local Linux directory required by Gobuster

### Question 3

Which command performs basic Gobuster S3 enumeration?

A. `gobuster s3 -w wordlist.txt`  
B. `gobuster dir -w wordlist.txt`  
C. `gobuster dns -d bucket-name`  
D. `gobuster s3 -u https://example.com`

### Question 4

What is the purpose of the `--debug` option in the S3 lab (Gobuster 3.7 and later)?

A. Enable diagnostic debug output  
B. Disable verification  
C. Change the bucket region  
D. Enable anonymous write access

### Question 5

Which statement about S3 permissions is correct?

A. If a bucket exists, everyone can list its objects.  
B. Listing objects and retrieving objects are separate permissions.  
C. Every private bucket returns the same response.  
D. Gobuster automatically verifies all object permissions.

---

# Section 2 — Google Cloud Storage and Cloud Assessment

**Questions 6–10 | 20 Points**

### Question 6

What does GCS stand for?

A. Global Cloud Security  
B. Google Cloud Storage  
C. General Configuration Service  
D. Gobuster Cloud Scanner

### Question 7

Which Gobuster mode is used for Google Cloud Storage bucket enumeration?

A. `gobuster dns`  
B. `gobuster s3`  
C. `gobuster gcs`  
D. `gobuster tftp`

### Question 8

Which command performs basic GCS enumeration?

A.

```bash
gobuster gcs -w bucket-names.txt
```

B.

```bash
gobuster gcs -u bucket-names.txt
```

C.

```bash
gobuster dns -w bucket-names.txt
```

D.

```bash
gobuster dir -d bucket-names.txt
```

### Question 9

Which Google Cloud Storage control is designed to prevent public access to buckets and objects?

A. Public Access Prevention  
B. HTTP Basic Authentication  
C. DNS Wildcard Protection  
D. TFTP Read Protection

### Question 10

Which statement best describes the relationship between bucket discovery and security exposure?

A. Bucket discovery automatically proves public access.  
B. Bucket discovery establishes that sensitive files are exposed.  
C. Bucket discovery is an observation that requires permission and access verification.  
D. Bucket discovery proves that unauthorized uploads are possible.

---

# Section 3 — TFTP Fundamentals and File Discovery

**Questions 11–15 | 20 Points**

### Question 11

What does TFTP stand for?

A. Trivial File Transfer Protocol  
B. Transfer File Testing Protocol  
C. Trusted File Transmission Process  
D. Terminal File Transfer Program

### Question 12

Which transport protocol does TFTP use?

A. TCP  
B. UDP  
C. ICMP  
D. HTTP

### Question 13

What does an RRQ message represent in TFTP?

A. Read Request  
B. Remote Response Query  
C. Read Response Queue  
D. Resource Routing Query

### Question 14

What does a WRQ message represent?

A. Write Request  
B. Web Resource Query  
C. Wireless Read Queue  
D. Write Response Query

### Question 15

Which statement about TFTP authentication is correct?

A. TFTP always requires a username and password.  
B. TFTP provides built-in multi-factor authentication.  
C. TFTP does not provide its own standard username and password authentication mechanism.  
D. TFTP uses HTTP cookies for authentication.

---

# Section 4 — Gobuster TFTP Mode

**Questions 16–20 | 20 Points**

### Question 16

Which command performs TFTP file discovery against the local training server?

A.

```bash
gobuster tftp \
  -s 127.0.0.1 \
  -w tftp-basic.txt
```

B.

```bash
gobuster dns \
  -d 127.0.0.1 \
  -w tftp-basic.txt
```

C.

```bash
gobuster tftp \
  -u http://127.0.0.1 \
  -w tftp-basic.txt
```

D.

```bash
gobuster dir \
  -s 127.0.0.1 \
  -w tftp-basic.txt
```

### Question 17

What does the `-s` option specify in the TFTP lab?

A. The TFTP server  
B. The HTTP status code  
C. The S3 bucket name  
D. The wordlist separator

### Question 18

Which filename category is especially relevant when assessing a PXE boot environment?

A. CSS stylesheets  
B. Bootloader and initialization files  
C. Browser cookies  
D. SQL query logs only

### Question 19

Why should TFTP read and write permissions be restricted?

A. To increase DNS resolution speed  
B. To prevent unnecessary file exposure and unauthorized uploads  
C. To enable public bucket listing  
D. To disable UDP communication entirely

### Question 20

What is the most appropriate interpretation of a filename reported by Gobuster TFTP?

A. The file is automatically sensitive.  
B. The file has been modified.  
C. The candidate filename requires verification and its permissions must be understood.  
D. The server is automatically vulnerable.

---

# Section 5 — Cloud Storage Assessment

**Questions 21–25 | 20 Points**

### Question 21

Which AWS security control helps prevent unintended public access to S3 resources?

A. S3 Block Public Access  
B. TFTP RRQ  
C. HTTP User-Agent  
D. DNS CNAME

### Question 22

Which GCS feature provides centralized IAM-based access management at the bucket level?

A. Uniform Bucket-Level Access  
B. S3 Block Public Access  
C. TFTP Write Request  
D. DNS Wildcard Handling

### Question 23

A Gobuster S3 scan reports:

```text
training-portal-backups
```

What can you conclude from this result alone?

A. The bucket contains database backups.  
B. All objects are publicly downloadable.  
C. Gobuster reported an interesting candidate that requires further verification.  
D. Unauthorized users can upload files.

### Question 24

Which set of checks provides a more complete cloud storage assessment?

A. Bucket discovery only  
B. Bucket existence, anonymous listing, anonymous retrieval, write permissions, and delete permissions  
C. DNS lookup only  
D. Checking the bucket name's length only

### Question 25 — Final Scenario

You are assessing an authorized training environment.

Your results:

**AWS S3**

| Candidate | Enumeration Result | Additional Observation |
|---|---|---|
| `academy-assets` | Reported | Anonymous listing denied |
| `academy-backups` | Reported | One approved test object can be retrieved anonymously |
| `academy-private` | Reported | Access denied |

**Google Cloud Storage**

| Candidate | Enumeration Result | Additional Observation |
|---|---|---|
| `academy-public` | Reported | Public access configuration requires review |
| `academy-internal` | Not reported | Existence is not established by this scan |

**TFTP**

| Candidate File | Result |
|---|---|
| `config.cfg` | Found |
| `readme.txt` | Found |
| `firmware.bin` | Not found |
| `device-backup.cfg` | Found |

Answer all parts:

1. Which S3 candidate demonstrates anonymous object retrieval?
2. Does denied anonymous listing prove that `academy-assets` is private in every respect? Explain.
3. What can you conclude about `academy-private` from the available evidence?
4. Why is the GCS candidate `academy-public` not yet a confirmed public exposure?
5. What additional checks would you perform on the TFTP files?
6. What information should be included in the final cloud and TFTP assessment report?

---

# Practical Challenge — Cloud Storage and TFTP Assessment

**Included in Question 25's practical evaluation.**

Perform all exercises using resources you own or are explicitly authorized to assess.

## Task A — AWS S3 Enumeration

1. Inspect `gobuster s3 --help`.
2. Check your Gobuster version.
3. Create a small S3 bucket-name wordlist.
4. Perform a controlled enumeration exercise.
5. Repeat with debug output using `--debug`.
6. Repeat with debug output.
7. Save results to a file.
8. Compare a targeted wordlist with a generic wordlist.
9. Explain why a reported candidate does not automatically prove public access.

Example:

```bash
gobuster s3 \
  -w ~/Gobuster-Lab/Wordlists/custom/s3-basic.txt \
  -o ~/Gobuster-Lab/Results/s3/s3-basic-results.txt
```

## Task B — Google Cloud Storage Enumeration

1. Inspect `gobuster gcs --help`.
2. Check the installed version.
3. Create a small GCS bucket-name wordlist.
4. Perform an authorized enumeration exercise.
5. Review debug output.
6. Review debug output.
7. Save the results.
8. Compare the S3 and GCS workflows.
9. Identify the security controls relevant to each platform.

Example:

```bash
gobuster gcs \
  -w ~/Gobuster-Lab/Wordlists/cloud/training-portal-cloud.txt \
  -o ~/Gobuster-Lab/Results/cloud/gcs/gcs-results.txt
```

The fictional training names may produce no discoveries. Do not substitute unrelated third-party bucket names.

## Task C — TFTP Environment

1. Install or inspect a local TFTP server.
2. Review its configuration.
3. Create a controlled TFTP directory.
4. Create the following training files:
   - `config.cfg`
   - `readme.txt`
   - `firmware.bin`
   - `device-backup.cfg`
5. Set appropriate service-account permissions.
6. Restart and verify the local service.
7. Inspect `gobuster tftp --help`.

## Task D — TFTP Enumeration

1. Create a basic filename wordlist.
2. Create a network-device filename wordlist.
3. Create a PXE and boot filename wordlist.
4. Count the entries in each wordlist.
5. Perform enumeration against `127.0.0.1`.
6. Compare results with files created in the training directory.
7. Review timeout behavior and failed requests.
8. Explain why TFTP read and write permissions matter.

Example:

```bash
gobuster tftp \
  -s 127.0.0.1 \
  -w ~/Gobuster-Lab/Wordlists/custom/tftp-basic.txt
```

## Task E — Security Assessment

For each relevant resource, distinguish:

- Resource existence
- Anonymous listing
- Anonymous object retrieval
- Write permission
- Delete permission
- Authentication requirements
- Security controls
- Verification status

Use authorized administrative tools and credentials to inspect permissions. Do not attempt unauthorized modifications, uploads, or deletions.

## Task F — Final Assessment Report

Create a report containing:

- Assessment scope
- Gobuster version
- AWS S3 methodology and results
- GCS methodology and results
- TFTP server configuration
- TFTP wordlists and results
- Permission analysis
- Public access analysis
- False-positive analysis
- Manually verified findings
- Security recommendations
- Limitations and conclusion

### Practical Evaluation Rubric

| Evaluation Area | Points |
|---|---:|
| AWS S3 enumeration | 15 |
| GCS enumeration | 15 |
| TFTP setup and configuration | 15 |
| TFTP file discovery | 20 |
| Permission and exposure analysis | 20 |
| Final report and evidence quality | 15 |
| **Total** | **100** |

---

# Completion Checklist

- [ ] I understand Amazon S3 buckets and objects.
- [ ] I can perform Gobuster S3 enumeration.
- [ ] I understand S3 bucket naming conventions.
- [ ] I can distinguish bucket existence from public access.
- [ ] I understand Google Cloud Storage enumeration.
- [ ] I understand Public Access Prevention.
- [ ] I understand Uniform Bucket-Level Access.
- [ ] I understand TFTP and its use of UDP.
- [ ] I can explain RRQ and WRQ.
- [ ] I can configure a local TFTP server.
- [ ] I can create targeted TFTP filename wordlists.
- [ ] I can perform Gobuster TFTP enumeration.
- [ ] I can evaluate read and write permissions.
- [ ] I can produce a structured cloud storage assessment report.

**End of Quiz 05 — Cloud Storage and TFTP**

