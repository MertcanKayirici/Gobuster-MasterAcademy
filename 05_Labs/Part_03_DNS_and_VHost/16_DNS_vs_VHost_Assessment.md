

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 16 — DNS vs VHost Assessment

---

## Lab Information

**Lab Number:** 16  
**Category:** DNS and Virtual Host Enumeration  
**Difficulty:** Intermediate–Advanced  
**Estimated Duration:** 75–90 Minutes  
**Tool:** Gobuster  
**Modes:** DNS and VHost  
**Lab Type:** Comparative Practical Assessment

---

# Table of Contents

1. Lab Objective
2. Assessment Overview
3. Understanding the Two Discovery Methods
4. Prepare the Assessment Environment
5. Build a Candidate Wordlist
6. Perform DNS Enumeration
7. Perform VHost Enumeration
8. Compare and Verify Results
9. Build an Assessment Report
10. Troubleshooting
11. Lab Tasks
12. Completion Criteria

---

# 1. Lab Objective

The objective of this lab is to compare DNS subdomain enumeration and HTTP virtual host discovery.

You will perform both techniques, collect evidence, and determine which findings are supported by your observations.

By the end of this lab, you should be able to:

- Explain the differences between DNS and VHost enumeration.
- Select the appropriate Gobuster mode.
- Execute controlled DNS and VHost assessments.
- Compare DNS and HTTP responses.
- Identify findings discovered by only one method.
- Recognize false positives and inconclusive results.
- Produce a structured technical assessment report.

---

# 2. Assessment Overview

You will investigate a controlled test domain and its associated web server.

The assessment consists of two independent discovery processes.

```text
                 Authorized Target
                        |
             +----------+----------+
             |                     |
             v                     v
       DNS Enumeration       VHost Enumeration
             |                     |
             v                     v
       DNS Responses          HTTP Responses
             |                     |
             v                     v
       DNS Findings           VHost Findings
             |                     |
             +----------+----------+
                        |
                        v
                Result Comparison
                        |
                        v
                 Manual Verification
                        |
                        v
                 Assessment Report
```

The important point is that DNS resolution and HTTP virtual host behavior are different observations.

A hostname resolving successfully does not prove that it hosts a distinct website.

Likewise, a web server responding to a supplied `Host` header does not prove that the hostname has a public DNS record.

---

# 3. Understanding the Two Discovery Methods

## 3.1 DNS Enumeration

DNS enumeration checks whether candidate hostnames have DNS records.

Example:

```bash
gobuster dns \
  -d academy.test \
  -w subdomains.txt
```

Typical questions:

- Does the hostname resolve?
- What IP address does it resolve to?
- Does it have an A or AAAA record?
- Does it resolve differently through another resolver?

## 3.2 VHost Enumeration

VHost enumeration sends HTTP requests using candidate hostnames.

Example:

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  --domain academy.test \
  -w subdomains.txt
```

Typical questions:

- Does the web server respond differently to this hostname?
- Does the response body change?
- Does the HTTP status code change?
- Does the server redirect to another location?
- Is the response different from the default virtual host?

Check your installed Gobuster version before using mode-specific options:

```bash
gobuster dns --help
```

```bash
gobuster vhost --help
```

## 3.3 Comparison Table

| Characteristic | DNS Mode | VHost Mode |
|---|---|---|
| Protocol | DNS | HTTP/HTTPS |
| Main purpose | Hostname resolution discovery | Virtual host discovery |
| Target input | Domain name | Web server URL |
| Candidate input | Subdomain wordlist | Hostname wordlist |
| Main evidence | DNS response | HTTP response |
| Requires a web server | No | Yes |
| Requires public DNS resolution | Not necessarily for the candidate assessment | No |
| Common false-positive source | Wildcard DNS | Default or catch-all virtual host |

---

# 4. Prepare the Assessment Environment

This lab uses a controlled local environment.

You will use:

- A local DNS test domain.
- A local web application.
- A candidate hostname wordlist.
- Gobuster DNS Mode.
- Gobuster VHost Mode.

## 4.1 Create the Workspace

```bash
mkdir -p ~/Gobuster-Lab/Assessments/dns-vhost
cd ~/Gobuster-Lab/Assessments/dns-vhost
```

Create result directories:

```bash
mkdir -p results/dns
mkdir -p results/vhost
mkdir -p reports
```

## 4.2 Prepare the Web Application

You can reuse the Flask application from Lab 15.

It should distinguish between these hostnames:

```text
main.academy.test
admin.academy.test
dev.academy.test
```

Confirm that the application is running:

```bash
curl -i http://127.0.0.1:8000/
```

Test the admin hostname:

```bash
curl -i \
  -H "Host: admin.academy.test" \
  http://127.0.0.1:8000/
```

Record the responses.

## 4.3 Prepare DNS Test Records

For a local DNS lab, you need a DNS server or a controlled resolver that serves your test zone.

You can use a local DNS service such as `dnsmasq` if available.

A simplified example configuration is:

```ini
address=/academy.test/127.0.0.1
```

This configuration directs names under `academy.test` to the local address. It is a wildcard-style test configuration, not a collection of independently configured records.

**Important:** This setup is useful for learning wildcard DNS behavior, but it cannot demonstrate independently configured DNS records for each hostname. For a realistic comparison, configure individual records in a controlled DNS zone.

Inspect your resolver configuration:

```bash
cat /etc/resolv.conf
```

Test a candidate:

```bash
dig main.academy.test
```

If your local DNS service uses a specific address, query it explicitly:

```bash
dig @127.0.0.1 main.academy.test
```

Do not proceed with DNS scanning until you understand which resolver is answering your queries.

---

# 5. Build a Candidate Wordlist

Create:

```text
subdomains.txt
```

Add:

```text
main
admin
dev
staging
test
api
portal
dashboard
mail
vpn
```

Save it in:

```text
~/Gobuster-Lab/Assessments/dns-vhost/subdomains.txt
```

Inspect the file:

```bash
cat subdomains.txt
```

Count the entries:

```bash
wc -l subdomains.txt
```

The same candidate list will be used for both discovery methods.

This makes the comparison easier because both methods investigate the same hostname candidates.

---

# 6. Perform DNS Enumeration

## 6.1 Inspect DNS Mode Options

```bash
gobuster dns --help
```

Identify the options required for:

- Domain selection.
- Wordlist selection.
- Thread configuration.
- Resolver selection.
- Output file.

## 6.2 Execute the DNS Scan

Only run this against your controlled DNS zone.

```bash
gobuster dns \
  -d academy.test \
  -w subdomains.txt \
  -t 10 \
  -o results/dns/dns-results.txt
```

If your version supports a custom resolver option, inspect its syntax and configure it for your local DNS server.

For example, the commonly used resolver option is `-r`:

```bash
gobuster dns \
  -d academy.test \
  -w subdomains.txt \
  -r 127.0.0.1 \
  -o results/dns/dns-results-custom-resolver.txt
```

Validate the exact syntax with your installed version.

## 6.3 Inspect the Results

```bash
cat results/dns/dns-results.txt
```

Record:

- Discovered hostnames.
- Returned IP addresses, if shown.
- DNS errors.
- Whether wildcard behavior is suspected.

## 6.4 Verify DNS Findings

Choose at least three candidate hostnames.

For each one:

```bash
dig admin.academy.test
```

Also test a random hostname:

```bash
dig random-93842.academy.test
```

Compare the answers.

If random hostnames resolve in the same way as discovered names, wildcard DNS may be influencing the results.

Do not treat every resolving hostname as a confirmed independently configured subdomain.

---

# 7. Perform VHost Enumeration

## 7.1 Inspect VHost Mode Options

```bash
gobuster vhost --help
```

Identify:

- Target URL.
- Candidate wordlist.
- Domain configuration.
- Thread configuration.
- Output options.

## 7.2 Execute the VHost Scan

Use the local application:

```bash
gobuster vhost \
  -u http://127.0.0.1:8000 \
  --domain academy.test \
  -w subdomains.txt \
  -t 10 \
  -o results/vhost/vhost-results.txt
```

The exact behavior and supported options can differ between Gobuster versions.

If `--domain` is unavailable, inspect the installed help and use the syntax supported by your release.

## 7.3 Inspect the Results

```bash
cat results/vhost/vhost-results.txt
```

Record:

- Candidate hostnames.
- HTTP status codes.
- Response lengths.
- Redirect behavior.
- Any errors or warnings.

## 7.4 Establish a Random-Host Baseline

Test a hostname that is not in your wordlist:

```bash
curl -i \
  -H "Host: random-93842.academy.test" \
  http://127.0.0.1:8000/
```

Compare this response with:

```bash
curl -i \
  -H "Host: admin.academy.test" \
  http://127.0.0.1:8000/
```

A distinct response is evidence worth investigating, but it should not be considered proof without further verification.

---

# 8. Compare and Verify Results

This is the most important part of the assessment.

You must compare the DNS and VHost findings rather than treating them as interchangeable.

## 8.1 Create a Comparison Table

Use this structure:

| Candidate | DNS Result | VHost Result | Assessment |
|---|---|---|---|
| main | To be tested | To be tested | Pending |
| admin | To be tested | To be tested | Pending |
| dev | To be tested | To be tested | Pending |
| staging | To be tested | To be tested | Pending |
| api | To be tested | To be tested | Pending |

Do not fill the table using assumptions. Use your actual scan and verification results.

## 8.2 Understand Possible Outcomes

### Scenario A — DNS and VHost Both Identify the Host

This suggests:

- The hostname resolves through the tested DNS resolver.
- The web server responds to requests using that hostname.

Further verification is still required to establish whether it serves a distinct application.

### Scenario B — DNS Identifies the Host, VHost Does Not

Possible explanations:

- The hostname resolves but does not have a distinct virtual host.
- The web server uses a default site.
- The application is hosted on another server.
- The target URL or port is incorrect.
- The service is not accessible over HTTP.

### Scenario C — VHost Identifies the Host, DNS Does Not

Possible explanations:

- The hostname is not publicly registered in DNS.
- The server recognizes the supplied `Host` header.
- The hostname is configured internally.
- The DNS resolver does not have the relevant record.
- The web server uses a default or catch-all response that creates a false positive.

### Scenario D — Neither Method Identifies the Host

Possible explanations:

- The candidate is not configured.
- The wordlist does not contain the correct name.
- The target is incorrect.
- The DNS or web service is unavailable.
- The required hostname uses a different naming convention.

These are possible interpretations, not definitive conclusions.

## 8.3 Verify with Independent Evidence

For DNS:

```bash
dig admin.academy.test
```

For HTTP:

```bash
curl -i \
  -H "Host: admin.academy.test" \
  http://127.0.0.1:8000/
```

For response comparison:

```bash
curl -s \
  -H "Host: admin.academy.test" \
  http://127.0.0.1:8000/ \
  -o admin-response.txt
```

```bash
curl -s \
  -H "Host: random-93842.academy.test" \
  http://127.0.0.1:8000/ \
  -o baseline-response.txt
```

Compare:

```bash
diff -u baseline-response.txt admin-response.txt
```

This helps identify differences in the response bodies.

Remember that a different response body alone does not establish that a hostname is a real production application. Interpret the evidence in context.

---

# 9. Build an Assessment Report

Create:

```text
reports/dns-vhost-assessment.md
```

Use the following structure:

```markdown
# DNS and VHost Assessment Report

## 1. Assessment Information

- Target:
- Assessment Date:
- Gobuster Version:
- DNS Resolver:
- Scope:

## 2. Methodology

### DNS Enumeration
- Command:
- Wordlist:
- Results:

### VHost Enumeration
- Command:
- Wordlist:
- Results:

## 3. Findings

| Candidate | DNS | VHost | Verification |
|---|---|---|---|
| main | | | |
| admin | | | |
| dev | | | |

## 4. False Positive Analysis

- Wildcard DNS observations:
- Default VHost observations:
- Random-host baseline:

## 5. Key Observations

- DNS findings:
- VHost findings:
- Differences:

## 6. Conclusion

Summarize what was confirmed, what remains uncertain,
and what additional evidence would be required.
```

A professional report must distinguish:

- Confirmed observations.
- Potential findings.
- Unverified assumptions.
- Limitations.

Never report an unverified candidate as a confirmed application.

---

# 10. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| DNS scan returns no results | Incorrect resolver or domain | Verify with `dig` |
| DNS scan returns many results | Wildcard DNS | Test random hostnames |
| VHost scan returns many results | Default virtual host | Establish a response baseline |
| VHost scan returns no results | Incorrect URL or domain | Check target and Gobuster help |
| DNS and VHost results differ | Different discovery mechanisms | Verify each independently |
| Connection refused | Local service is stopped | Restart the DNS or web service |
| Candidate resolves but HTTP fails | No web service for that hostname | Check port and server configuration |
| Gobuster rejects an option | Version difference | Inspect mode-specific help |

Useful commands:

```bash
gobuster version
```

```bash
gobuster dns --help
```

```bash
gobuster vhost --help
```

```bash
dig academy.test
```

```bash
curl -i http://127.0.0.1:8000/
```

---

# 11. Lab Tasks

Complete the following tasks independently.

## Task 1 — Explain the Difference

Explain DNS enumeration and VHost enumeration in your own words.

Your explanation must include:

- The protocol used.
- The type of evidence collected.
- The purpose of each technique.

## Task 2 — Prepare the Environment

Prepare the local web application and a controlled DNS zone.

Document your configuration.

## Task 3 — DNS Enumeration

Execute a DNS scan.

Save the output and independently verify at least three results.

## Task 4 — VHost Enumeration

Execute a VHost scan using the same candidate wordlist.

Save the output and manually verify at least three candidates.

## Task 5 — Compare the Results

Create a comparison table.

Identify:

- Candidates discovered by both methods.
- Candidates discovered only by DNS.
- Candidates discovered only by VHost.
- Candidates that could be false positives.

## Task 6 — False Positive Investigation

Test random hostnames.

Determine whether wildcard DNS or default virtual host behavior affects your results.

Explain your evidence.

## Task 7 — Assessment Report

Complete `dns-vhost-assessment.md`.

Your report must contain actual observations from your environment.

## Task 8 — Knowledge Questions

1. Does DNS resolution prove that a virtual host exists?
2. Can VHost enumeration discover a hostname that does not resolve publicly?
3. What does wildcard DNS change during an assessment?
4. What is a default virtual host?
5. Why should DNS and HTTP evidence be evaluated independently?
6. What can cause a DNS-only discovery?
7. What can cause a VHost-only discovery?
8. Why is a random-host baseline important?
9. What evidence would you require before confirming a distinct web application?
10. Which method would you choose if your objective were to discover DNS records? Why?

---

# 12. Completion Criteria

- [ ] DNS enumeration concepts understood.
- [ ] VHost enumeration concepts understood.
- [ ] Local assessment environment prepared.
- [ ] Candidate wordlist created.
- [ ] DNS scan completed.
- [ ] VHost scan completed.
- [ ] Results independently verified.
- [ ] Random-host baseline tested.
- [ ] DNS and VHost results compared.
- [ ] False positives investigated.
- [ ] Assessment report completed.
- [ ] Knowledge questions answered.

**Next Section:** `Part_04_Fuzzing`

**Next Lab:** `17_Basic_URL_Fuzzing.md`

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>05 — Practical Labs</em><br><br>
  Discover • Compare • Verify • Report
</p>

