

# Gobuster Master Academy

# 06 — Quizzes

# Answer Key — Quiz 03: DNS and VHost Enumeration

**Labs Covered:** 12–16  
**Total Questions:** 25  
**Total Points:** 100  
**Correct Answer:** 4 Points Each

---

# Section 1 — DNS Fundamentals

### Question 1

**Correct Answer: B — Discover potential subdomains using DNS queries.**

Gobuster DNS Mode generates candidate hostnames from a wordlist and checks them through DNS queries. It is not designed to discover directories or scan TCP ports.

### Question 2

**Correct Answer: B — `gobuster dns -do academy.test -w wordlist.txt`**

The command selects DNS Mode, specifies the target domain with `-do`, and supplies the candidate wordlist with `-w`.

### Question 3

**Correct Answer: C — A**

An A record maps a hostname to an IPv4 address. Other record types serve different purposes, such as MX for mail exchange and TXT for text information.

### Question 4

**Correct Answer: B — The queried domain name does not exist according to the DNS response.**

NXDOMAIN is a DNS response indicating that the queried name does not exist. It does not establish whether a web server is online or offline.

### Question 5

**Correct Answer: B — Directory enumeration discovers web paths, while DNS enumeration discovers potential subdomains.**

Directory Mode investigates paths such as `/admin`. DNS Mode investigates hostnames such as `admin.academy.test`.

---

# Section 2 — Wildcard DNS Handling

### Question 6

**Correct Answer: A — A DNS configuration that can cause otherwise undefined subdomains to resolve.**

Wildcard DNS can cause arbitrary or previously undefined names under a DNS zone to resolve to a configured destination.

### Question 7

**Correct Answer: B — Whether wildcard DNS behavior is present.**

Multiple random hostnames resolving similarly is a reason to investigate wildcard DNS.

It is an indication, not definitive proof. Resolver behavior and other DNS configurations can influence observations.

### Question 8

**Correct Answer: C — Allows Gobuster to continue when wildcard DNS is detected.**

The lab describes `--wildcard` as an option that allows DNS enumeration to continue when wildcard DNS is detected.

### Question 9

**Correct Answer: C — No, it does not prove that discovered names host real applications.**

The option changes Gobuster's handling of wildcard detection. It does not independently verify the existence of distinct services or applications.

### Question 10

**Correct Answer: B — Query multiple randomly generated hostnames and compare DNS responses.**

Random-name testing helps establish a baseline. Compare response status, returned addresses, and CNAME information where available.

---

# Section 3 — Custom DNS Resolvers

### Question 11

**Correct Answer: B — Processing DNS queries and returning DNS responses.**

A resolver handles DNS queries and provides the corresponding responses. Resolver selection can affect the observations made during enumeration.

### Question 12

**Correct Answer: C — `-r`**

The labs use `-r` to specify a custom DNS resolver in Gobuster DNS Mode.

Always inspect the installed version's help output before using version-specific options.

### Question 13

**Correct Answer: A**

```bash
gobuster dns -do academy.test -w subdomains.txt -r 1.1.1.1
```

The `-r` argument specifies the resolver. The example uses Cloudflare's public DNS resolver.

Only use public resolvers when the target and testing activity are authorized and appropriate for that resolver.

### Question 14

**Correct Answer: A — DNS responses can differ because of caching, resolver policies, DNS configuration, or network conditions.**

Different resolvers may have different cached data, policies, or access to internal DNS zones.

A difference does not automatically mean one resolver is incorrect.

### Question 15

**Correct Answer: B — The authorized internal DNS resolver.**

An internal training domain may only be available through the organization's DNS infrastructure. An external public resolver may not know about internal records.

---

# Section 4 — Virtual Host Discovery

### Question 16

**Correct Answer: B — A hostname-based web server configuration.**

Virtual hosting allows a web server to serve multiple websites or applications using hostname-based routing.

Different hostnames can point to the same server IP while producing different application responses.

### Question 17

**Correct Answer: C — `Host`**

The HTTP Host header communicates the hostname requested by the client.

A web server can use this value to select the appropriate virtual host.

### Question 18

**Correct Answer: A**

```bash
curl -i \
  -H "Host: admin.academy.test" \
  http://127.0.0.1:8000/
```

This command sends an HTTP request to the local application while explicitly setting the Host header.

It allows manual inspection of how the application responds to a particular hostname.

### Question 19

**Correct Answer: B — Understand how the server responds to an unknown hostname.**

A random-host baseline helps identify default or catch-all behavior.

Without this baseline, a scanner may report responses that are not meaningfully different from the server's default response.

### Question 20

**Correct Answer: B — Verify the hostname manually and compare its HTTP response with the baseline.**

A Gobuster result is a candidate finding. Compare the response status, body, redirects, and other relevant behavior before classifying it.

---

# Section 5 — DNS vs VHost Assessment

### Question 21

**Correct Answer: B — DNS examines hostname resolution, while VHost examines HTTP behavior.**

DNS Mode uses DNS queries. VHost Mode sends HTTP requests with candidate hostnames.

They investigate different mechanisms and can produce different findings.

### Question 22

**Correct Answer: B — DNS resolution is observed, but distinct virtual host behavior has not been established.**

The hostname resolves, but the HTTP response does not demonstrate a distinct application.

Additional investigation may be necessary.

### Question 23

**Correct Answer: A — VHost behavior can exist without the candidate hostname resolving through the tested DNS resolver.**

The web server may recognize a supplied Host header even when the hostname does not resolve through the DNS resolver being tested.

DNS and HTTP virtual hosting are separate mechanisms.

### Question 24

**Correct Answer: C — A repeatable response difference supported by manual verification.**

A candidate should be compared with an unknown-host baseline.

A meaningful and repeatable difference provides stronger evidence than a single scanner output line.

### Question 25 — Final Scenario

**Expected analysis:**

**1. Candidate with both DNS resolution and distinct VHost behavior**

`admin.academy.test`

It resolves through DNS and returns a distinct Admin Portal response through HTTP Host header testing.

**2. Candidate demonstrating VHost behavior without successful DNS resolution**

`dev.academy.test`

It does not resolve through the tested DNS resolver, but the local web server returns a distinct Development response when the hostname is supplied in the Host header.

**3. Why the random hostname should not automatically be classified as a real application**

`random-12345.academy.test` resolves, but its HTTP response is the default website.

This may indicate wildcard DNS behavior. DNS resolution alone does not establish that a distinct application exists.

**4. Additional verification**

A strong answer should include:

- Repeat the DNS queries and compare responses.
- Test additional random hostnames to investigate wildcard behavior.
- Compare candidate HTTP responses with the default and random-host baselines.
- Inspect response status codes, body content, redirects, and relevant headers.
- Repeat tests to check consistency.
- Record the resolver and testing environment.
- Clearly distinguish verified findings from inconclusive observations.

**Scoring:** 1 point for each of the first two parts, 1 point for the third part, and 1 point for a reasonable verification approach.

---

# Practical Challenge — Evaluation Guidance

The practical challenge is assessed separately from the 25-question score.

## Task A — DNS Enumeration

A successful submission should demonstrate:

- Correct use of DNS Mode.
- A relevant candidate wordlist.
- Appropriate target scope.
- Manual verification with `dig` or `nslookup`.
- Clear recording of DNS responses.

Example command:

```bash
gobuster dns \
  -do AUTHORIZED-DOMAIN \
  -w subdomains.txt
```

The target must be an authorized domain or controlled training zone.

## Task B — Wildcard DNS Analysis

A successful submission should:

- Generate multiple random hostname labels.
- Query each hostname.
- Record DNS response status and returned addresses.
- Compare random names with known hostnames.
- Explain whether wildcard behavior appears likely.

Do not classify all resolving names as genuine applications.

## Task C — Custom Resolver

A successful submission should:

- Identify the default resolver configuration.
- Perform a controlled query using the default resolver.
- Repeat with an authorized custom resolver.
- Record differences.
- Explain possible reasons for those differences.

Example:

```bash
gobuster dns \
  -do AUTHORIZED-DOMAIN \
  -w subdomains.txt \
  -r AUTHORIZED-RESOLVER-IP
```

The exact syntax should be checked against the installed Gobuster version.

## Task D — VHost Enumeration

A successful submission should:

- Start the local training application.
- Test the default hostname.
- Test the supplied training hostnames.
- Create a hostname wordlist.
- Inspect VHost Mode help.
- Execute a scan using supported syntax.
- Compare candidate responses with a random-host baseline.

Example manual test:

```bash
curl -i \
  -H "Host: admin.academy.test" \
  http://127.0.0.1:8000/
```

## Task E — Final Assessment Report

A successful report should separate:

1. Observed DNS results.
2. Observed HTTP responses.
3. Manually verified findings.
4. Potential false positives.
5. Inconclusive results.
6. Assessment limitations.

A technically correct report must not claim that a DNS record or HTTP response proves a vulnerability.

---

# Final Score Sheet

| Section | Questions | Maximum Points |
|---|---:|---:|
| DNS Fundamentals | 1–5 | 20 |
| Wildcard DNS Handling | 6–10 | 20 |
| Custom DNS Resolvers | 11–15 | 20 |
| Virtual Host Discovery | 16–20 | 20 |
| DNS vs VHost Assessment | 21–25 | 20 |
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

After completing Labs 12–16 and this quiz, you should be able to:

- Perform basic DNS subdomain enumeration.
- Recognize potential wildcard DNS behavior.
- Use custom DNS resolvers.
- Understand and test HTTP virtual hosts.
- Compare DNS and VHost findings.
- Establish baselines and investigate false positives.
- Produce a technical assessment report based on evidence.

**Remember:** Enumeration produces candidates. Verification turns candidates into defensible findings.

**End of Answer Key — Quiz 03**

