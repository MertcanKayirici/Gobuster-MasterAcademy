

# Gobuster Master Academy

# 06 — Quizzes

# Answer Key — Quiz 05: Cloud Storage and TFTP

**Labs Covered:** 22–25  
**Total Questions:** 25  
**Total Points:** 100  
**Correct Answer:** 4 Points Each

---

# Section 1 — AWS S3 Enumeration

### Question 1

**Correct Answer: B — An object storage service provided by AWS.**

Amazon Simple Storage Service (S3) is an object storage service. It stores data as objects inside buckets.

### Question 2

**Correct Answer: A — A container used to organize objects.**

A bucket contains objects such as images, documents, backups, and application data.

### Question 3

**Correct Answer: A**

```bash
gobuster s3 -w wordlist.txt
```

This selects S3 Mode and provides the bucket-name wordlist.

### Question 4

**Correct Answer: A — Enable diagnostic debug output.**

In Gobuster 3.7 and later, `--debug` enables diagnostic debug output. The older verbose flag was removed in 3.7; verify the installed version with `gobuster s3 --help`.

### Question 5

**Correct Answer: B — Listing objects and retrieving objects are separate permissions.**

A bucket may allow anonymous object retrieval without allowing anonymous object listing.

The reverse and other permission combinations must also be evaluated independently.

---

# Section 2 — Google Cloud Storage and Cloud Assessment

### Question 6

**Correct Answer: B — Google Cloud Storage.**

GCS is Google's object storage service. Like S3, it organizes data using buckets and objects.

### Question 7

**Correct Answer: C — `gobuster gcs`**

Gobuster provides a dedicated GCS Mode.

### Question 8

**Correct Answer: A**

```bash
gobuster gcs -w bucket-names.txt
```

The `-w` option specifies the candidate bucket-name wordlist.

### Question 9

**Correct Answer: A — Public Access Prevention.**

Google Cloud Storage Public Access Prevention is a security control designed to prevent public access to buckets and objects.

### Question 10

**Correct Answer: C — Bucket discovery requires permission and access verification.**

Discovering a candidate does not establish:

- Public object listing.
- Public object retrieval.
- Unauthorized uploads.
- Unauthorized deletion.
- Exposure of sensitive information.

These must be investigated separately.

---

# Section 3 — TFTP Fundamentals and File Discovery

### Question 11

**Correct Answer: A — Trivial File Transfer Protocol.**

TFTP is a simple file transfer protocol commonly used in environments such as network equipment and PXE boot infrastructure.

### Question 12

**Correct Answer: B — UDP**

TFTP uses UDP for communication.

### Question 13

**Correct Answer: A — Read Request.**

RRQ is used by a client to request a file from a TFTP server.

### Question 14

**Correct Answer: A — Write Request.**

WRQ is used by a client to request permission to upload a file.

Whether the upload succeeds depends on the server configuration and permissions.

### Question 15

**Correct Answer: C — TFTP does not provide its own standard username and password authentication mechanism.**

This makes access restrictions and network segmentation important security considerations.

---

# Section 4 — Gobuster TFTP Mode

### Question 16

**Correct Answer: A**

```bash
gobuster tftp \
  -s 127.0.0.1 \
  -w tftp-basic.txt
```

The command selects TFTP Mode, specifies the local TFTP server, and provides the filename wordlist.

### Question 17

**Correct Answer: A — The TFTP server.**

The `-s` option specifies the server address in the lab's TFTP command.

### Question 18

**Correct Answer: B — Bootloader and initialization files.**

PXE environments may use filenames such as:

```text
pxelinux.0
undionly.kpxe
boot.img
initrd.img
vmlinuz
grub.cfg
```

These are candidate filenames, not guaranteed files on every server.

### Question 19

**Correct Answer: B — Prevent unnecessary file exposure and unauthorized uploads.**

Restricting read and write permissions reduces the risk of sensitive configuration exposure and unauthorized file uploads.

### Question 20

**Correct Answer: C — The candidate filename requires verification and its permissions must be understood.**

A discovered filename does not automatically establish that the file contains sensitive information or that unauthorized access is possible.

---

# Section 5 — Cloud Storage Assessment

### Question 21

**Correct Answer: A — S3 Block Public Access.**

AWS S3 Block Public Access provides controls to prevent unintended public access at account and bucket levels.

### Question 22

**Correct Answer: A — Uniform Bucket-Level Access.**

GCS Uniform Bucket-Level Access centralizes access management using IAM at the bucket level.

### Question 23

**Correct Answer: C — An interesting candidate requiring further verification.**

The discovery result alone does not establish public object access, sensitive content, or write permissions.

### Question 24

**Correct Answer: B — Bucket existence, listing, retrieval, write, and delete permissions.**

A complete assessment investigates each permission separately rather than assuming that one result proves every access capability.

### Question 25 — Final Scenario

**Expected analysis:**

**1. Which S3 candidate demonstrates anonymous object retrieval?**

`academy-backups`

The scenario explicitly states that one approved test object can be retrieved anonymously.

This establishes anonymous retrieval of that test object. It does not automatically establish that every object in the bucket is accessible.

**2. Does denied anonymous listing prove that `academy-assets` is private in every respect?**

No.

Anonymous listing being denied does not prove that anonymous retrieval of known object URLs is also denied.

The relevant permissions must be tested independently using authorized methods.

**3. What can you conclude about `academy-private`?**

The available observation is that access was denied.

This is consistent with restricted access, but the exact permissions and bucket configuration require authorized verification.

**4. Why is `academy-public` not a confirmed public exposure?**

The scenario says that public access configuration requires review.

A discovery result and an unreviewed configuration do not establish actual anonymous access.

The relevant IAM policies and Public Access Prevention settings must be inspected.

**5. What additional checks would you perform on TFTP files?**

A strong answer should include:

- Verify that the reported files actually exist.
- Retrieve only authorized training files.
- Inspect their contents and classify their sensitivity.
- Review TFTP service-account permissions.
- Check whether read access is unnecessarily broad.
- Review write permissions without attempting unauthorized uploads.
- Document any exposed configuration or backup data.

**6. What should the final report contain?**

- Scope and authorization.
- Tool version and methodology.
- S3 and GCS candidate results.
- TFTP server configuration.
- Discovered filenames.
- Verified access permissions.
- Public exposure observations.
- Evidence and timestamps.
- False-positive analysis.
- Security recommendations.
- Limitations and conclusion.

**Scoring:** Award points for each correctly reasoned part. Give full credit when the answer distinguishes observations from verified permissions.

---

# Practical Challenge — Evaluation Guidance

The practical challenge is assessed separately from the 25-question score.

## Task A — AWS S3 Enumeration

A successful submission should demonstrate:

- Correct S3 Mode usage.
- A targeted bucket-name wordlist.
- Version verification.
- Debug output (`--debug` in Gobuster 3.7+).
- Saved results.
- Comparison between targeted and generic wordlists.
- Correct interpretation of candidate results.

Example:

```bash
gobuster s3 \
  -w ~/Gobuster-Lab/Wordlists/custom/s3-basic.txt \
  -o ~/Gobuster-Lab/Results/s3/s3-basic-results.txt
```

## Task B — Google Cloud Storage Enumeration

A successful submission should demonstrate:

- Correct GCS Mode usage.
- Wordlist creation.
- Version verification.
- Debug output (`--debug` in Gobuster 3.7+).
- Saved results.
- Comparison with S3 Mode.
- Understanding of GCS security controls.

Example:

```bash
gobuster gcs \
  -w ~/Gobuster-Lab/Wordlists/cloud/training-portal-cloud.txt \
  -o ~/Gobuster-Lab/Results/cloud/gcs/gcs-results.txt
```

## Task C — TFTP Environment

A successful submission should demonstrate:

- Local TFTP server installation.
- Configuration inspection.
- Controlled TFTP directory creation.
- Sample file creation.
- Appropriate service-account permissions.
- Successful service restart and verification.

Example training files:

```text
config.cfg
readme.txt
firmware.bin
device-backup.cfg
```

## Task D — TFTP Enumeration

A successful submission should demonstrate:

- Basic filename wordlist.
- Network-device wordlist.
- PXE and boot wordlist.
- Wordlist entry counts.
- Successful local enumeration.
- Comparison with known training files.
- Understanding of timeouts and failed requests.

Example:

```bash
gobuster tftp \
  -s 127.0.0.1 \
  -w ~/Gobuster-Lab/Wordlists/custom/tftp-basic.txt
```

## Task E — Security Assessment

A successful submission should distinguish:

| Finding | Required Evidence |
|---|---|
| Resource existence | Verified resource |
| Anonymous listing | Listing permission evidence |
| Anonymous retrieval | Retrieval evidence |
| Write permission | Authorized permission review |
| Delete permission | Authorized permission review |
| Public exposure | Actual effective access configuration |
| TFTP file exposure | Verified file and access scope |

Do not infer one permission from another.

## Task F — Final Assessment Report

A successful report should include:

1. Assessment scope.
2. AWS S3 findings.
3. GCS findings.
4. TFTP configuration and findings.
5. Access-control analysis.
6. Evidence and verification.
7. False-positive analysis.
8. Recommendations.
9. Limitations.
10. Conclusion.

---

# Final Score Sheet

| Section | Questions | Maximum Points |
|---|---:|---:|
| AWS S3 Enumeration | 1–5 | 20 |
| GCS and Cloud Assessment | 6–10 | 20 |
| TFTP Fundamentals | 11–15 | 20 |
| Gobuster TFTP Mode | 16–20 | 20 |
| Cloud Storage Assessment | 21–25 | 20 |
| **Total** | **25** | **100** |

## Performance Levels

| Score | Assessment |
|---|---|
| 90–100 | Excellent |
| 80–89 | Very Good |
| 70–79 | Passed |
| 0–69 | Needs Improvement |

---

# Learning Outcome

After completing Labs 22–25 and this quiz, you should be able to:

- Explain S3 buckets and objects.
- Perform Gobuster S3 enumeration.
- Perform Gobuster GCS enumeration.
- Understand cloud bucket naming conventions.
- Distinguish resource existence from public exposure.
- Understand S3 Block Public Access.
- Understand GCS Public Access Prevention and Uniform Bucket-Level Access.
- Explain TFTP communication and its request types.
- Configure a controlled local TFTP server.
- Perform TFTP filename discovery.
- Evaluate file access and permission risks.
- Produce a structured cloud storage and TFTP assessment report.

**Remember:** Finding a bucket is not the same as finding exposed data. Finding a filename is not the same as proving a security issue. Verify each claim independently.

**End of Answer Key — Quiz 05**

