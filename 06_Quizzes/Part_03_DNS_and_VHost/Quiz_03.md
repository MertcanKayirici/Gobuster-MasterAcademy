

# Gobuster Master Academy

# 06 — Quizzes

# Quiz 03 — DNS and VHost Enumeration

**Labs Covered:** 12–16  
**Difficulty:** Intermediate – Advanced  
**Total Questions:** 25  
**Total Points:** 100  
**Passing Score:** 70

---

## Exam Instructions

- Answer all 25 questions.
- Each question is worth 4 points.
- Select the most accurate answer for multiple-choice questions.
- For scenario-based questions, explain your reasoning.
- Use only authorized domains and controlled lab environments.
- Verify Gobuster options with your installed version's help output.
- Do not treat DNS resolution or an HTTP response as automatic proof of a real application.

### Scoring

| Score | Result |
|---|---|
| 90–100 | Excellent |
| 80–89 | Very Good |
| 70–79 | Passed |
| 0–69 | Needs Improvement |

---

# Section 1 — DNS Fundamentals

**Questions 1–5 | 20 Points**

### Question 1

What is the primary purpose of Gobuster DNS Mode?

A. Discover directories on a web server  
B. Discover potential subdomains using DNS queries  
C. Identify open TCP ports  
D. Analyze HTTP response headers

### Question 2

Which command performs DNS enumeration against an authorized domain?

A. `gobuster dir -u academy.test -w wordlist.txt`  
B. `gobuster dns -do academy.test -w wordlist.txt`  
C. `gobuster vhost -d academy.test -w wordlist.txt`  
D. `gobuster scan -d academy.test`

### Question 3

Which DNS record type is commonly associated with mapping a hostname to an IPv4 address?

A. MX  
B. TXT  
C. A  
D. NS

### Question 4

What does `NXDOMAIN` generally indicate?

A. The web server is offline.  
B. The queried domain name does not exist according to the DNS response.  
C. The hostname is protected by authentication.  
D. The DNS resolver is always misconfigured.

### Question 5

What is the primary difference between directory enumeration and DNS enumeration?

A. Directory enumeration uses DNS, while DNS enumeration uses HTTP.  
B. Directory enumeration discovers web paths, while DNS enumeration discovers potential subdomains.  
C. Both discover exactly the same resources.  
D. DNS enumeration requires a browser.

---

# Section 2 — Wildcard DNS Handling

**Questions 6–10 | 20 Points**

### Question 6

What is wildcard DNS?

A. A DNS configuration that can cause otherwise undefined subdomains to resolve.  
B. A method for encrypting DNS traffic.  
C. A technique for discovering HTTP directories.  
D. A DNS record that blocks all unknown hostnames.

### Question 7

You query three randomly generated subdomains under an authorized test domain. All three resolve to the same IP address.

What should you investigate?

A. Whether the server has SSH enabled.  
B. Whether wildcard DNS behavior is present.  
C. Whether the website uses JavaScript.  
D. Whether the domain has an MX record.

### Question 8

What does Gobuster's `--wildcard` option do in DNS Mode, according to the lab?

A. Removes all wildcard DNS records.  
B. Automatically verifies every discovered application.  
C. Allows Gobuster to continue when wildcard DNS is detected.  
D. Converts DNS results into HTTP requests.

### Question 9

Does using `--wildcard` automatically eliminate false positives?

A. Yes, all returned hostnames are verified.  
B. Yes, it removes every wildcard response.  
C. No, it changes how Gobuster handles wildcard detection but does not prove that discovered names host real applications.  
D. No, because the option disables DNS queries.

### Question 10

Which approach is most appropriate for investigating possible wildcard DNS?

A. Trust every result returned by Gobuster.  
B. Query multiple randomly generated hostnames and compare DNS responses.  
C. Increase the thread count until results become consistent.  
D. Ignore DNS response addresses.

---

# Section 3 — Custom DNS Resolvers

**Questions 11–15 | 20 Points**

### Question 11

What is a DNS resolver responsible for?

A. Translating source code into machine code.  
B. Processing DNS queries and returning DNS responses.  
C. Hosting virtual websites.  
D. Filtering HTTP response bodies.

### Question 12

Which Gobuster DNS option is used to specify a custom DNS resolver in the labs?

A. `-u`  
B. `-x`  
C. `-r`  
D. `-H`

### Question 13

Which command uses Cloudflare DNS as a custom resolver?

A. `gobuster dns -do academy.test -w subdomains.txt -r 1.1.1.1`  
B. `gobuster dns -u 1.1.1.1 -w subdomains.txt`  
C. `gobuster dir -d academy.test -r 1.1.1.1`  
D. `gobuster vhost -r 1.1.1.1`

### Question 14

Why might two DNS resolvers return different results?

A. DNS responses can differ because of caching, resolver policies, DNS configuration, or network conditions.  
B. One resolver always returns incorrect results.  
C. Gobuster automatically changes the target domain.  
D. DNS resolvers control HTTP Host headers.

### Question 15

You are assessing an internal training domain that is only available through your organization's internal DNS infrastructure.

Which resolver should you consider?

A. An arbitrary public resolver.  
B. The authorized internal DNS resolver.  
C. A random external IP address.  
D. No resolver is necessary.

---

# Section 4 — Virtual Host Discovery

**Questions 16–20 | 20 Points**

### Question 16

What is a virtual host?

A. A physical network cable.  
B. A web server configuration that allows multiple websites or applications to be served using hostname-based routing.  
C. A DNS encryption protocol.  
D. A directory inside a Linux filesystem.

### Question 17

Which HTTP header is central to the hostname-based behavior demonstrated in the VHost lab?

A. `Authorization`  
B. `Content-Length`  
C. `Host`  
D. `User-Agent`

### Question 18

Which command demonstrates manual VHost testing against the local training application?

A. `curl -i -H "Host: admin.academy.test" http://127.0.0.1:8000/`  
B. `dig admin.academy.test`  
C. `nslookup 127.0.0.1:8000`  
D. `gobuster dir -u admin.academy.test`

### Question 19

What is the purpose of establishing a random-host baseline before analyzing VHost results?

A. To discover the server's operating system.  
B. To understand how the server responds to an unknown hostname and identify possible catch-all behavior.  
C. To disable the default virtual host.  
D. To determine the DNS resolver's IP address.

### Question 20

What should you do when Gobuster reports a potential VHost?

A. Immediately classify it as a vulnerability.  
B. Verify the hostname manually and compare its HTTP response with the baseline.  
C. Assume it has a public DNS record.  
D. Ignore the HTTP response body.

---

# Section 5 — DNS vs VHost Assessment

**Questions 21–25 | 20 Points**

### Question 21

Which statement correctly describes DNS and VHost enumeration?

A. Both techniques use DNS queries.  
B. DNS enumeration examines hostname resolution, while VHost enumeration examines HTTP server behavior for supplied hostnames.  
C. VHost enumeration always requires a public DNS record.  
D. DNS enumeration requires a running web server.

### Question 22

A hostname resolves successfully through DNS, but the web server returns the same default page as an unknown hostname.

What is the most accurate conclusion?

A. The hostname definitely hosts a separate application.  
B. DNS resolution is observed, but distinct virtual host behavior has not been established.  
C. The hostname is vulnerable.  
D. The DNS record must be deleted.

### Question 23

A candidate hostname does not resolve through the configured DNS resolver. However, sending that hostname in the HTTP `Host` header produces a distinct application response from the local server.

What does this demonstrate?

A. VHost behavior can exist without the candidate hostname resolving through the tested DNS resolver.  
B. DNS and VHost enumeration are identical.  
C. The web server cannot process Host headers.  
D. The HTTP response is automatically invalid.

### Question 24

Which combination provides stronger evidence that a candidate hostname represents a distinct virtual host?

A. A single Gobuster output line.  
B. A random hostname and a candidate hostname returning identical responses.  
C. A repeatable response difference between the candidate hostname and a random-host baseline, supported by manual verification.  
D. A successful ping to the server IP.

### Question 25 — Final Scenario

You are assessing a controlled training environment containing a local web application and an authorized DNS test zone.

Your results:

| Candidate | DNS Result | HTTP Host Response |
|---|---|---|
| `admin.academy.test` | Resolves | Distinct Admin Portal response |
| `dev.academy.test` | Does not resolve | Distinct Development response |
| `random-12345.academy.test` | Resolves | Default Website response |
| `unknown.academy.test` | Does not resolve | Default Website response |

Answer all parts:

1. Which candidate provides evidence of both DNS resolution and distinct VHost behavior?
2. Which candidate demonstrates VHost behavior without successful resolution through the tested DNS resolver?
3. Why should `random-12345.academy.test` not automatically be classified as a real application?
4. What additional verification would you perform before documenting the findings?

---

# Practical Challenge — DNS and VHost Assessment

**Included in Question 25's practical evaluation.**

Complete this challenge in your authorized local training environment.

## Task A — DNS Enumeration

1. Inspect `gobuster dns --help`.
2. Create a small subdomain wordlist.
3. Perform DNS enumeration against your controlled DNS test zone.
4. Record discovered candidates.
5. Verify interesting results with `dig` or `nslookup`.

## Task B — Wildcard DNS Analysis

1. Generate at least three random subdomain labels.
2. Query each label.
3. Compare DNS response status and returned addresses.
4. Document whether wildcard DNS behavior appears to exist.
5. Explain how this affects your enumeration results.

## Task C — Custom Resolver

1. Inspect the resolver configuration on your system.
2. Perform a controlled DNS query using the default resolver.
3. Repeat using an authorized custom resolver.
4. Compare the results.
5. Explain any differences.

## Task D — VHost Enumeration

1. Start the local VHost application from Lab 15.
2. Test the default hostname using `curl`.
3. Test `main.academy.test`, `admin.academy.test`, and `dev.academy.test` using the HTTP `Host` header.
4. Create a hostname wordlist.
5. Inspect `gobuster vhost --help`.
6. Perform VHost enumeration using the syntax supported by your installed version.

## Task E — Final Assessment Report

Create a report containing:

- Assessment scope
- Environment and tool version
- DNS enumeration methodology
- Wildcard DNS observations
- Resolver comparison
- VHost enumeration methodology
- DNS and VHost comparison table
- False-positive analysis
- Manually verified findings
- Limitations and conclusion

### Practical Evaluation Rubric

| Evaluation Area | Points |
|---|---:|
| DNS enumeration and verification | 20 |
| Wildcard DNS investigation | 20 |
| Custom resolver comparison | 15 |
| VHost enumeration and baseline testing | 25 |
| Final report and evidence quality | 20 |
| **Total** | **100** |

**Important:** The practical challenge is evaluated separately from the 25-question score. A successful scan alone is not sufficient; your analysis and verification matter.

---

# Completion Checklist

- [ ] I understand DNS subdomain enumeration.
- [ ] I can explain wildcard DNS behavior.
- [ ] I understand the purpose of `--wildcard`.
- [ ] I can configure a custom DNS resolver.
- [ ] I understand HTTP virtual hosts.
- [ ] I can manually test the HTTP `Host` header.
- [ ] I can establish a random-host baseline.
- [ ] I can distinguish DNS findings from VHost findings.
- [ ] I can identify potential false positives.
- [ ] I can produce a structured assessment report.

**End of Quiz 03 — DNS and VHost Enumeration**

