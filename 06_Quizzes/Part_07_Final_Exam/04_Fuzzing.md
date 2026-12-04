

# Gobuster Master Academy

## Part 07 — Final Exam
### 04 — Fuzzing

**Coverage:** Labs 17–21  
**Total Questions:** 20  
**Maximum Score:** 100 points  
**Passing Score:** 70 points

---

## Section 1 — Fuzzing Fundamentals

**Q1.** What is fuzzing in the context of Gobuster, and how does it differ from directory enumeration?

**Q2.** What does the `FUZZ` placeholder represent?

**Q3.** Which Gobuster mode is used for fuzzing URLs, parameters, headers, and request bodies?

**Q4.** Why should you establish a baseline response before starting a fuzzing assessment?

**Q5.** Why should fuzzing be performed only against systems within an explicitly authorized scope?

## Section 2 — URL and Parameter Fuzzing

**Q6.** Write a basic Gobuster fuzzing command that tests URL paths on an authorized local application at `http://127.0.0.1:8000/FUZZ`.

**Q7.** Explain the difference between parameter-name fuzzing and parameter-value fuzzing.

**Q8.** Write an example URL that uses `FUZZ` to discover possible parameter names.

**Q9.** Write an example URL that uses `FUZZ` to test possible values for an existing parameter named `id`.

**Q10.** Why should parameter fuzzing use a controlled test application rather than an arbitrary public endpoint?

## Section 3 — Header and POST Body Fuzzing

**Q11.** How can a custom HTTP header be supplied to Gobuster?

**Q12.** Write an example command that tests values for the `X-Forwarded-For` header using `FUZZ`.

**Q13.** What does the `-m` option specify in the fuzzing mode?

**Q14.** What is the purpose of the `-B` option?

**Q15.** When fuzzing a JSON POST body, what must you verify after the `FUZZ` placeholder is replaced?

## Section 4 — Pattern-Based Fuzzing

**Q16.** What is pattern-based fuzzing?

**Q17.** What is the purpose of the `-p` option?

**Q18.** In a pattern file, what does the `{GOBUSTER}` placeholder represent?

**Q19.** A wordlist contains 2 base words, and a pattern file contains 3 patterns. How many candidate values are generated if every base word is combined with every pattern? Explain your calculation.

## Section 5 — Practical Assessment

**Q20.** You have permission to test a local training application at `http://127.0.0.1:8000`.

Design a controlled fuzzing assessment that includes:

1. URL path fuzzing.
2. Parameter-name fuzzing.
3. Parameter-value fuzzing.
4. Header fuzzing.
5. POST body fuzzing.
6. Pattern-based fuzzing.
7. Baseline comparison and manual verification.

For each test:

- Provide an example Gobuster command.
- Explain where the `FUZZ` placeholder is used.
- Identify the HTTP method and relevant options.
- Explain how you would interpret the responses.
- Describe how you would avoid false positives and excessive requests.

Check your installed Gobuster version's help output for exact syntax and supported options before running commands.

---

## Practical Evaluation Rubric

| Evaluation Area | Points |
|---|---:|
| Fuzzing fundamentals | 10 |
| URL path fuzzing | 10 |
| Parameter-name and value fuzzing | 15 |
| Header fuzzing | 15 |
| POST body fuzzing | 15 |
| Pattern-based fuzzing | 10 |
| Baseline comparison and verification | 15 |
| Safety and reporting | 10 |
| **Total** | **100** |

## Completion Checklist

- [ ] I understand the purpose of Gobuster fuzzing.
- [ ] I can use the `FUZZ` placeholder correctly.
- [ ] I can perform URL path fuzzing.
- [ ] I understand parameter-name and parameter-value fuzzing.
- [ ] I can test custom headers.
- [ ] I can construct controlled POST body tests.
- [ ] I understand pattern-based fuzzing.
- [ ] I can compare responses against a baseline.
- [ ] I can identify false positives.
- [ ] I can document results responsibly.

**Next file:** `05_Cloud_and_TFTP.md`

