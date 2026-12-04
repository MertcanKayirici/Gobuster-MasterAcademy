

# Gobuster Master Academy

## Part 07 — Final Exam
### 03 — DNS and VHost Enumeration

**Coverage:** Labs 12–16  
**Total Questions:** 20  
**Maximum Score:** 100 points  
**Passing Score:** 70 points

---

## Section 1 — DNS Fundamentals

**Q1.** What is DNS, and why is it relevant to security assessments?

**Q2.** Explain the difference between A, AAAA, and CNAME records.

**Q3.** What is a DNS subdomain? Give an example using `example.test`.

**Q4.** Which Gobuster mode is used for DNS subdomain enumeration?

**Q5.** Write a basic Gobuster DNS command that uses `wordlists/common.txt` to enumerate subdomains of `example.test`.

## Section 2 — DNS Enumeration and Wildcards

**Q6.** What is wildcard DNS?

**Q7.** Why can wildcard DNS produce misleading subdomain enumeration results?

**Q8.** How would you establish a baseline to identify wildcard DNS behavior?

**Q9.** What is the purpose of specifying a custom DNS resolver?

**Q10.** Explain the difference between a recursive DNS resolver and an authoritative DNS server.

## Section 3 — Virtual Host Enumeration

**Q11.** What is a virtual host (VHost)?

**Q12.** Explain how the HTTP `Host` header affects virtual host routing.

**Q13.** Which Gobuster mode is used for virtual host discovery?

**Q14.** What is the role of the `FUZZ` placeholder in a VHost enumeration command?

**Q15.** Write a basic VHost enumeration command for an authorized local web server using the domain `example.test` and `wordlists/common.txt`.

## Section 4 — DNS vs. VHost

**Q16.** Explain the difference between DNS subdomain enumeration and VHost enumeration.

**Q17.** Can a virtual host exist without a publicly resolvable DNS record? Explain.

**Q18.** Can a DNS subdomain resolve successfully without a corresponding configured virtual host? Explain.

## Section 5 — Practical Assessment

**Q19.** You have permission to assess a controlled training environment using `example.test`.

Describe how you would:

1. Perform DNS subdomain enumeration.
2. Check for wildcard DNS behavior.
3. Use a custom resolver if required.
4. Perform VHost enumeration against the authorized web server.
5. Verify interesting results manually.

Include example Gobuster commands and explain the purpose of each important option. Check your installed version's help output before using version-dependent flags.

**Q20.** Your assessment produces the following observations:

- `dev.example.test` resolves to an IP address.
- `admin.example.test` does not resolve through your configured DNS resolver.
- Sending a request with `Host: admin.example.test` returns a different page from the default website.
- Several random subdomains resolve to the same IP address.

Analyze these observations. Explain:

1. What they suggest about DNS configuration.
2. Whether wildcard DNS may be present.
3. Why VHost discovery can reveal information that DNS enumeration misses.
4. What additional manual verification is necessary.
5. How you would document confirmed findings and uncertainties.

---

## Practical Evaluation Rubric

| Evaluation Area | Points |
|---|---:|
| DNS fundamentals and records | 15 |
| Subdomain enumeration | 15 |
| Wildcard DNS analysis | 15 |
| Custom resolver concepts | 10 |
| Virtual host enumeration | 20 |
| DNS vs. VHost analysis | 15 |
| Manual verification and reporting | 10 |
| **Total** | **100** |

## Completion Checklist

- [ ] I understand DNS records and subdomains.
- [ ] I can perform DNS enumeration.
- [ ] I can recognize wildcard DNS behavior.
- [ ] I understand custom DNS resolvers.
- [ ] I understand virtual hosts and the HTTP Host header.
- [ ] I can perform authorized VHost enumeration.
- [ ] I understand the difference between DNS and VHost discovery.
- [ ] I can manually verify and document results.

**Next file:** `04_Fuzzing.md`

