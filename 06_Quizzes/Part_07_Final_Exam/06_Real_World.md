

# Gobuster Master Academy

## Part 07 — Final Exam
### 06 — Real-World Assessment

**Coverage:** Labs 26–31  
**Total Questions:** 20  
**Maximum Score:** 100 points  
**Passing Score:** 70 points

---

## Section 1 — Web Application Assessment

**Q1.** What should you establish before beginning a real-world web application assessment with Gobuster?

**Q2.** Why is defining the assessment scope important?

**Q3.** Explain how directory enumeration can support a web application security assessment.

**Q4.** Your authorized local application is hosted at `http://127.0.0.1:8000`. Write a basic directory enumeration command and explain its main options.

## Section 2 — API and Internal Application Discovery

**Q5.** Why might API endpoint discovery require a different wordlist from traditional website directory enumeration?

**Q6.** Give examples of API endpoint paths that might be relevant in a controlled training application.

**Q7.** Why should an HTTP 200 response from an API endpoint not automatically be considered a security vulnerability?

**Q8.** What additional considerations apply when enumerating internal web applications?

**Q9.** Why must DNS names, local host mappings, and virtual host behavior be verified independently?

## Section 3 — Authentication Assessment

**Q10.** Explain the difference between authentication and authorization.

**Q11.** In the local authentication training application at `http://127.0.0.1:8001`, the authorized test account is:

- Username: `student`
- Password: `LabOnly-2026`

Explain how Basic Authentication differs from cookie-based session authentication.

**Q12.** What is the purpose of the `-c` option in Gobuster Directory mode?

**Q13.** Why should session cookies, authentication tokens, and credentials never be included in a public assessment report?

## Section 4 — Multi-Mode Enumeration

**Q14.** Explain why a security assessment may combine Directory, DNS, VHost, and Fuzzing modes.

**Q15.** What factors should determine which Gobuster mode you use for a particular assessment objective?

**Q16.** Why should findings from different enumeration modes be correlated rather than reported as unrelated results?

## Section 5 — Full Assessment Scenario

**Q17.** You are authorized to assess the following local training services:

| Service | Target |
|---|---|
| Web application | `http://127.0.0.1:8000` |
| Authentication application | `http://127.0.0.1:8001` |
| API training application | `http://127.0.0.1:5000` |
| DNS training domain | `example.test` |
| TFTP service | Local training service only |
| Cloud storage | Approved training resources only |

Create an assessment plan that identifies:

1. The objective of each test.
2. The appropriate Gobuster mode.
3. The wordlists required.
4. The commands you intend to run.
5. The expected evidence.
6. The manual verification steps.

**Q18.** During your assessment, you discover:

- Several directories returning HTTP 200.
- An API path returning HTTP 403.
- A virtual host showing a different page.
- A candidate cloud bucket.
- A filename discovered on the local TFTP server.

Explain how you would verify each observation, distinguish confirmed findings from assumptions, and document the limitations of your assessment.

**Q19.** Your team asks you to increase Gobuster's thread count significantly to finish faster.

Explain the potential impact of aggressive enumeration and describe how you would select a reasonable scanning intensity.

**Q20.** Prepare a professional assessment report structure for the entire exercise. Include:

- Executive summary.
- Scope and authorization.
- Environment and methodology.
- Tools and configurations.
- Commands and evidence.
- Confirmed findings.
- False positives and unverified observations.
- Limitations.
- Recommendations.
- Conclusion.

Explain why each section is important.

---

## Practical Evaluation Rubric

| Evaluation Area | Points |
|---|---:|
| Scope and assessment planning | 10 |
| Web application enumeration | 15 |
| API and internal application discovery | 10 |
| Authentication assessment | 15 |
| Multi-mode selection and correlation | 15 |
| Manual verification and evidence | 15 |
| Reporting quality | 10 |
| Safety and professional conduct | 10 |
| **Total** | **100** |

## Completion Checklist

- [ ] I can define an authorized assessment scope.
- [ ] I can assess a web application using Directory mode.
- [ ] I understand API endpoint discovery.
- [ ] I understand internal application enumeration.
- [ ] I can distinguish authentication from authorization.
- [ ] I understand cookie-based authentication.
- [ ] I can select the appropriate Gobuster mode.
- [ ] I can correlate findings from multiple modes.
- [ ] I can identify false positives.
- [ ] I can prepare a professional assessment report.
- [ ] I can explain my methodology without relying solely on AI-generated commands.

---

## Assessment Rules

- Use only explicitly authorized systems and resources.
- Do not perform password guessing or unauthorized login attempts.
- Do not access confidential files or expose sensitive information.
- Do not modify or delete remote resources.
- Do not conduct denial-of-service testing.
- Do not scan unrelated networks or systems.
- Keep credentials and session tokens out of reports.
- Mark unavailable services as not tested rather than claiming successful testing.

**Next file:** `Final_Exam.md`

