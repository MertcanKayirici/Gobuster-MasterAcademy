

# Gobuster Master Academy

## Part 07 — Final Exam
### 02 — Directory Enumeration

**Coverage:** Labs 06–11  
**Total Questions:** 20  
**Maximum Score:** 100 points  
**Passing Score:** 70 points

---

## Section 1 — Directory Enumeration Fundamentals

**Q1.** What is directory enumeration, and what is its primary purpose?

**Q2.** Explain the difference between discovering a directory and discovering a file.

**Q3.** Which Gobuster mode is used for web directory and file enumeration?

**Q4.** Write a basic Gobuster command to enumerate directories on `http://127.0.0.1:8000` using `wordlists/common.txt`.

**Q5.** Why should discovered paths be manually verified?

## Section 2 — Extensions and HTTP Status Codes

**Q6.** What does the `-x` option do? Provide an example using `php`, `html`, and `txt`.

**Q7.** Explain the difference between HTTP status codes `200`, `301`, `302`, `403`, and `404`.

**Q8.** What is the purpose of the `-s` option?

**Q9.** What is the purpose of the `-b` option?

**Q10.** Why should you check your installed Gobuster version's help output before combining status-code options?

## Section 3 — Response Filtering

**Q11.** What does `--exclude-length` do?

**Q12.** A server returns the same response length for many nonexistent paths. How can response-length filtering help?

**Q13.** Why is response length alone insufficient to determine whether a discovered endpoint is valid?

**Q14.** Two endpoints return HTTP 200 but contain different response bodies. Explain why status-code filtering alone may be insufficient.

## Section 4 — Authentication and Advanced Scanning

**Q15.** What is HTTP Basic Authentication?

**Q16.** Write a Gobuster command using the training credentials:

- Username: `academy`
- Password: `lab-password`

**Q17.** What is the purpose of the `-c` option?

**Q18.** How can custom HTTP headers be supplied to Gobuster?

## Section 5 — Practical Assessment

**Q19.** You are assessing an authorized local training application at:

`http://127.0.0.1:8000`

You need to:

- Search for directories and files.
- Test `php`, `html`, and `txt` extensions.
- Filter responses using relevant status codes.
- Exclude a known response length.
- Save the results to a file.

Write a suitable command. Explain each option and mention any version-specific considerations.

**Q20.** During enumeration, Gobuster discovers `/admin`, `/backup`, and `/config.php`.

Describe how you would:

1. Verify each result manually.
2. Distinguish a real endpoint from a misleading response.
3. Record HTTP status codes and response characteristics.
4. Decide whether the finding belongs in your assessment report.
5. Avoid accessing or exposing sensitive information.

---

## Practical Evaluation Rubric

| Evaluation Area | Points |
|---|---:|
| Directory enumeration concepts | 15 |
| Extension discovery | 10 |
| HTTP status-code interpretation | 15 |
| Response filtering | 15 |
| Authentication and headers | 15 |
| Practical command construction | 15 |
| Manual verification and reporting | 15 |
| **Total** | **100** |

## Completion Checklist

- [ ] I understand directory and file enumeration.
- [ ] I can use extension discovery.
- [ ] I understand HTTP status codes.
- [ ] I can apply status-code filtering.
- [ ] I understand response-length filtering limitations.
- [ ] I can perform authorized authenticated enumeration.
- [ ] I can use cookies and custom headers.
- [ ] I can verify findings manually.
- [ ] I can document findings without exposing sensitive data.

**Next file:** `03_DNS_and_VHost.md`

