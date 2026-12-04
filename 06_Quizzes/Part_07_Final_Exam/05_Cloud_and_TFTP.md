

# Gobuster Master Academy

## Part 07 — Final Exam
### 05 — Cloud Storage and TFTP

**Coverage:** Labs 22–25  
**Total Questions:** 20  
**Maximum Score:** 100 points  
**Passing Score:** 70 points

---

## Section 1 — Cloud Storage Fundamentals

**Q1.** What is cloud object storage, and how does it differ from traditional file system storage?

**Q2.** Explain the relationship between an Amazon S3 bucket and the objects stored inside it.

**Q3.** What is the purpose of Gobuster's S3 mode?

**Q4.** Write a basic Gobuster command to enumerate candidate S3 bucket names using an approved training wordlist.

**Q5.** What is Google Cloud Storage (GCS), and what is the purpose of Gobuster's GCS mode?

## Section 2 — Cloud Storage Enumeration

**Q6.** Write a basic Gobuster command for GCS bucket enumeration using `wordlists/common.txt`.

**Q7.** Explain the difference between discovering a bucket and accessing its contents.

**Q8.** What is Amazon S3 Block Public Access?

**Q9.** What are Google Cloud Storage Public Access Prevention and Uniform Bucket-Level Access?

**Q10.** Why does a successful bucket discovery not automatically mean that the bucket contains publicly accessible data?

## Section 3 — TFTP Fundamentals

**Q11.** What is TFTP, and what is its primary use?

**Q12.** Which transport protocol does TFTP use, and what is its commonly used port?

**Q13.** Explain the difference between an RRQ and a WRQ request.

**Q14.** Does standard TFTP provide username/password authentication? Explain the security implications.

**Q15.** Write a basic Gobuster TFTP command that tests candidate filenames against an authorized local TFTP server at `127.0.0.1`.

## Section 4 — Access Control Assessment

**Q16.** Explain why object existence, listing permission, retrieval permission, write permission, and delete permission must be assessed separately.

**Q17.** Why should cloud storage enumeration be limited to explicitly approved training resources?

**Q18.** What risks can arise when a TFTP server exposes files without appropriate access controls?

## Section 5 — Practical Assessment

**Q19.** You have permission to assess a dedicated cloud storage training environment.

Describe how you would:

1. Prepare an approved candidate wordlist.
2. Perform S3 bucket enumeration.
3. Perform GCS bucket enumeration.
4. Record discovered resources.
5. Distinguish resource discovery from access permission.
6. Document findings without retrieving confidential data.

Include example Gobuster commands and explain their purpose.

**Q20.** You are assessing an authorized local TFTP training service at `127.0.0.1`.

Design a safe assessment that includes:

1. Checking the local TFTP service.
2. Preparing a controlled filename wordlist.
3. Performing Gobuster TFTP enumeration.
4. Verifying candidate filenames without modifying remote resources.
5. Recording confirmed and unconfirmed results.
6. Explaining the limitations of TFTP authentication and access control.

Do not attempt unauthorized uploads, overwrites, or deletions. Check the installed Gobuster version's help output for exact syntax.

---

## Practical Evaluation Rubric

| Evaluation Area | Points |
|---|---:|
| Cloud storage fundamentals | 10 |
| S3 enumeration | 15 |
| GCS enumeration | 15 |
| Cloud access controls | 15 |
| TFTP fundamentals | 15 |
| TFTP enumeration | 15 |
| Practical verification and reporting | 10 |
| Safety and scope compliance | 5 |
| **Total** | **100** |

## Completion Checklist

- [ ] I understand cloud object storage.
- [ ] I can explain S3 buckets and objects.
- [ ] I understand Gobuster S3 mode.
- [ ] I understand Gobuster GCS mode.
- [ ] I can distinguish bucket discovery from object access.
- [ ] I understand cloud public-access controls.
- [ ] I understand TFTP and its transport protocol.
- [ ] I can explain RRQ and WRQ.
- [ ] I understand TFTP authentication limitations.
- [ ] I can perform authorized local TFTP enumeration.
- [ ] I can document access-control findings responsibly.

**Next file:** `06_Real_World.md`

