

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 20 — VHost vs. DNS

---

## Course Information

**Course Number:** 20

**Module:** Part 03 — DNS and VHost  
**Difficulty:** Intermediate  
**Estimated Reading Time:** 35–40 minutes  
**Prerequisites:** DNS Mode, Subdomain Enumeration, DNS Wildcard Detection, Custom DNS Resolvers, IP and CNAME Resolution, VHost Mode  
**Tool:** Gobuster  
**Category:** DNS and Virtual Host Comparison

---

# Table of Contents

1. Introduction
2. Understanding the Core Difference
3. How DNS Enumeration Works
4. How VHost Enumeration Works
5. DNS vs. VHost Comparison
6. Practical Scenario: Same IP, Different Applications
7. When to Use DNS Mode
8. When to Use VHost Mode
9. Combining DNS and VHost Enumeration
10. Understanding False Positives
11. Wordlist Selection
12. Result Validation
13. Advanced Enumeration Workflow
14. Common Mistakes
15. Troubleshooting
16. Practical Examples
17. Practical Exercises
18. Knowledge Check
19. Summary
20. Final Key Takeaways
21. What's Next?

---

# 1. Introduction

DNS and Virtual Host enumeration are two important techniques used during web infrastructure reconnaissance.

Although both techniques can help discover subdomains, they work differently.

**DNS Mode** attempts to discover hostnames through DNS resolution.

**VHost Mode** tests candidate hostnames against a web server using HTTP requests.

Understanding this distinction is important because a hostname can exist in a web server configuration without being publicly resolvable through DNS.

Likewise, a hostname can resolve through DNS without having a separately configured virtual host.

## 1.1 Learning Objectives

By the end of this lesson, you should be able to:

- Explain the difference between DNS and VHost enumeration.
- Understand how both techniques work.
- Identify when to use each mode.
- Combine DNS and VHost enumeration.
- Understand their limitations.
- Identify false positives.
- Validate discovered hostnames.
- Build a professional reconnaissance workflow.

---

# 2. Understanding the Core Difference

Consider this infrastructure:

```text
                    192.0.2.10
                         |
              ┌──────────┼──────────┐
              |          |          |
              v          v          v
           Website     Admin       Dev
```

The server hosts three applications.

However, DNS may contain only one publicly resolvable hostname.

```text
www.example.com → 192.0.2.10
```

The other applications might be configured as:

```text
admin.example.com
dev.example.com
```

without corresponding public DNS records.

This creates two different discovery opportunities.

- DNS enumeration searches for names that resolve.
- VHost enumeration searches for names that produce distinguishable web server responses.

Neither technique replaces the other.

---

# 3. How DNS Enumeration Works

DNS Mode uses DNS queries to determine whether candidate hostnames resolve.

For example, suppose your wordlist contains:

```text
www
admin
api
dev
staging
mail
```

Gobuster generates candidate names:

```text
www.example.com
admin.example.com
api.example.com
dev.example.com
staging.example.com
mail.example.com
```

It then attempts DNS resolution.

## 3.1 Basic Command

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt
```

## 3.2 DNS Resolution Process

<CodeBlock language="mermaid" editable>
flowchart TD
    A["Gobuster DNS Mode"] --> B["Read Wordlist"]
    B --> C["Generate Candidate Hostname"]
    C --> D["Send DNS Query"]
    D --> E{"Hostname Resolves?"}
    E -->|Yes| F["Record Discovery"]
    E -->|No| G["Continue"]
    F --> H["Next Wordlist Entry"]
    G --> H
    H --> C
</CodeBlock>

## 3.3 What DNS Mode Can Discover

- Publicly resolvable subdomains.
- Hostnames with A records.
- Hostnames with AAAA records.
- Hostnames with relevant CNAME relationships.
- Potential infrastructure naming patterns.

## 3.4 Important Limitation

DNS Mode depends on DNS responses.

A hostname that is configured only inside a web server may not be discovered through ordinary DNS enumeration.

---

# 4. How VHost Enumeration Works

VHost Mode tests candidate hostnames against a web server.

Instead of relying on DNS resolution for each candidate, it sends HTTP requests using different hostname values.

Example:

```http
GET / HTTP/1.1
Host: admin.example.com
```

The server may respond with the application configured for `admin.example.com`.

## 4.1 Basic Command

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt \
  --append-domain \
  --domain example.com
```

The wordlist can contain:

```text
admin
api
dev
staging
portal
```

With `--append-domain`, Gobuster constructs candidate hostnames using the configured domain.

For example:

```text
admin.example.com
api.example.com
dev.example.com
staging.example.com
portal.example.com
```

## 4.2 VHost Request Process

<CodeBlock language="mermaid" editable>
flowchart TD
    A["Gobuster VHost Mode"] --> B["Read Wordlist"]
    B --> C["Generate Candidate Hostname"]
    C --> D["Connect to Target Web Server"]
    D --> E["Send HTTP Request"]
    E --> F["Set Host Header"]
    F --> G["Analyze HTTP Response"]
    G --> H{"Response Matches Detection Criteria?"}
    H -->|Yes| I["Record Candidate"]
    H -->|No| J["Continue"]
    I --> K["Next Wordlist Entry"]
    J --> K
    K --> C
</CodeBlock>

## 4.3 What VHost Mode Can Discover

- Name-based virtual hosts.
- Alternative applications on the same server.
- Development and staging environments.
- Hostnames that may not have public DNS records.
- Different web server responses based on hostname.

## 4.4 Important Limitation

A different HTTP response does not automatically prove that a valid virtual host exists.

Default virtual hosts, generic error pages, reverse proxies, and redirects can produce misleading results.

Manual validation is necessary.

---

# 5. DNS vs. VHost Comparison

| Feature | DNS Mode | VHost Mode |
|---|---|---|
| Main purpose | Discover resolvable hostnames | Discover virtual hosts |
| Protocol | DNS | HTTP/HTTPS |
| Primary mechanism | DNS queries | HTTP requests |
| Wordlist | Subdomain names | Hostname candidates |
| Requires DNS resolution | Yes | Not necessarily for each candidate |
| Uses HTTP Host header | No | Yes |
| Identifies DNS records | Yes, within its supported behavior | No |
| Identifies web applications | No | Potentially |
| Can test hidden virtual hosts | Not directly | Yes |
| Response analysis | DNS responses | HTTP responses |
| Typical target | Domain | Web server URL or IP |

## 5.1 DNS Mode Example

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt
```

Question being answered:

> Does this candidate hostname resolve through DNS?

## 5.2 VHost Mode Example

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt \
  --append-domain \
  --domain example.com
```

Question being answered:

> Does the web server respond differently when this hostname is requested?

These are different questions, so their results should be interpreted separately.

---

# 6. Practical Scenario: Same IP, Different Applications

Imagine an organization with this infrastructure:

| Hostname | DNS Result | Web Application |
|---|---|---|
| www.example.com | 192.0.2.10 | Main website |
| admin.example.com | No public DNS record | Admin portal |
| dev.example.com | No public DNS record | Development app |
| api.example.com | 192.0.2.10 | API service |

This is an illustrative scenario.

## 6.1 DNS Enumeration

You execute:

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt
```

Possible discoveries:

```text
www.example.com
api.example.com
```

The other names might not appear because they do not resolve through public DNS.

## 6.2 VHost Enumeration

You execute:

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt \
  --append-domain \
  --domain example.com
```

Possible discoveries:

```text
admin.example.com
dev.example.com
```

The server may recognize these names even though they are absent from public DNS.

## 6.3 Combined Interpretation

The two techniques reveal different information about the same infrastructure.

DNS provides hostname resolution evidence.

VHost provides HTTP response evidence.

Combining both gives a broader view of the target's web infrastructure.

---

# 7. When to Use DNS Mode

DNS Mode is appropriate when your objective is to discover publicly resolvable hostnames.

Use it when:

- Starting subdomain reconnaissance.
- Investigating an organization's DNS footprint.
- Identifying publicly exposed services.
- Finding hostnames associated with a domain.
- Comparing DNS responses from different resolvers.
- Investigating wildcard DNS behavior.

## 7.1 Recommended Command

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  -c \
  -o dns-results.txt
```

The `-c` option enables CNAME checking in supported current Gobuster versions.

Check the installed version's help for exact option names.

## 7.2 Follow-Up Analysis

After discovering a hostname:

```bash
dig admin.example.com A
```

```bash
dig admin.example.com AAAA
```

```bash
dig admin.example.com CNAME
```

This provides additional DNS information.

---

# 8. When to Use VHost Mode

VHost Mode is appropriate when you want to investigate how a web server responds to different hostnames.

Use it when:

- You know the target server IP.
- You suspect name-based virtual hosting.
- DNS enumeration has limited results.
- You want to identify alternative web applications.
- You want to investigate staging or development environments.
- You need to test hostname-based routing.

## 8.1 Recommended Command

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt \
  --append-domain \
  --domain example.com \
  -o vhost-results.txt
```

## 8.2 Follow-Up Analysis

Manually validate candidates:

```bash
curl -i \
  -H "Host: admin.example.com" \
  http://192.0.2.10/
```

Compare the result with an invalid hostname:

```bash
curl -i \
  -H "Host: random-987654.example.com" \
  http://192.0.2.10/
```

---

# 9. Combining DNS and VHost Enumeration

A professional reconnaissance workflow can use both techniques.

## 9.1 Step 1 — DNS Discovery

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  -o dns-results.txt
```

Collect publicly resolvable hostnames.

## 9.2 Step 2 — Resolve Discovered Names

```bash
dig www.example.com A +short
dig api.example.com A +short
dig dev.example.com A +short
```

Identify the addresses associated with discovered names.

## 9.3 Step 3 — Select a Web Server

Choose an IP address associated with an authorized target.

For example:

```text
192.0.2.10
```

## 9.4 Step 4 — Run VHost Enumeration

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt \
  --append-domain \
  --domain example.com \
  -o vhost-results.txt
```

## 9.5 Step 5 — Validate Candidates

Use:

```bash
curl -i \
  -H "Host: admin.example.com" \
  http://192.0.2.10/
```

Inspect the response.

## 9.6 Combined Workflow

<CodeBlock language="mermaid" editable>
flowchart TD
    A["Start Reconnaissance"] --> B["DNS Enumeration"]
    B --> C["Collect Resolvable Hostnames"]
    C --> D["Resolve IP Addresses"]
    D --> E["Identify Authorized Web Servers"]
    E --> F["VHost Enumeration"]
    F --> G["Collect HTTP Candidates"]
    G --> H["Manual Validation"]
    H --> I["Correlate DNS and HTTP Evidence"]
    I --> J["Prepare Findings Report"]
</CodeBlock>

---

# 10. Understanding False Positives

Both techniques can produce misleading results.

However, the causes are different.

## 10.1 DNS False Positives

Possible causes:

- Wildcard DNS.
- Resolver behavior.
- Shared DNS infrastructure.
- Cached responses.
- Unexpected DNS configuration.

Example:

```text
random-123.example.com → 192.0.2.10
random-456.example.com → 192.0.2.10
random-789.example.com → 192.0.2.10
```

These results may indicate wildcard DNS behavior.

They do not automatically indicate three independently configured applications.

## 10.2 VHost False Positives

Possible causes:

- Default virtual host responses.
- Generic web server error pages.
- Identical response lengths.
- Generic redirects.
- Reverse proxy behavior.

Example:

```text
admin.example.com → 200
dev.example.com → 200
random.example.com → 200
```

If all responses have identical content, the results may represent a generic fallback page.

## 10.3 Validation Strategy

For DNS:

- Compare random hostnames.
- Check A, AAAA, and CNAME records.
- Compare multiple resolvers when appropriate.
- Record TTL values.

For VHost:

- Establish a baseline response.
- Compare status codes.
- Compare content lengths.
- Inspect response bodies.
- Inspect redirect destinations.
- Check application-specific headers.

Never conclude that a hostname is valid based on one indicator alone.

---

# 11. Wordlist Selection

Wordlist quality affects both techniques.

However, their wordlists may have different purposes.

## 11.1 DNS Wordlists

DNS wordlists contain candidate subdomain labels.

Examples:

```text
www
mail
ftp
api
admin
dev
staging
vpn
portal
```

Common source:

[SecLists — Discovery/DNS](https://github.com/danielmiessler/SecLists/tree/master/Discovery/DNS)

## 11.2 VHost Wordlists

VHost wordlists contain hostname candidates or labels that can be combined with a base domain.

Examples:

```text
admin
internal
dashboard
development
staging
test
api
portal
```

The appropriate format depends on the `--append-domain` configuration.

### Without `--append-domain`

The wordlist should contain fully qualified hostnames:

```text
admin.example.com
dev.example.com
staging.example.com
```

### With `--append-domain`

The wordlist can contain labels:

```text
admin
dev
staging
```

Gobuster combines them with the configured base domain.

## 11.3 Important Current-Version Behavior

Current Gobuster VHost implementation provides:

- `--append-domain` / `--ad`
- `--domain` / `--do`
- `--exclude-length` / `--xl`
- `--exclude-status` / `--xs`
- `--exclude-hostname-length` / `--xh`

Do not rely on old tutorials that assume the base domain is automatically appended.

Verify your installed version:

```bash
gobuster vhost --help
```

---

# 12. Result Validation

Finding a hostname is only the beginning of the investigation.

You should validate the result before documenting it as a confirmed discovery.

## 12.1 DNS Validation

```bash
dig admin.example.com A
```

Check:

- Does it resolve?
- Which address is returned?
- Is there an AAAA record?
- Is there a CNAME record?

## 12.2 HTTP Validation

```bash
curl -i \
  -H "Host: admin.example.com" \
  http://192.0.2.10/
```

Check:

- HTTP status.
- Response body.
- Redirect location.
- Server headers.
- Cookies.
- Application-specific content.

## 12.3 Baseline Validation

```bash
curl -i \
  -H "Host: random-987654.example.com" \
  http://192.0.2.10/
```

Compare the candidate with the baseline.

## 12.4 Evidence Classification

Use three categories:

| Classification | Meaning |
|---|---|
| DNS-confirmed | Candidate hostname returned a relevant DNS response |
| HTTP candidate | Candidate produced an interesting HTTP response |
| Manually validated | Independent checks confirmed the relevant behavior |

Keep the evidence type explicit in your report.

---

# 13. Advanced Enumeration Workflow

A more comprehensive workflow combines both methods with independent validation.

## Phase 1 — Scope Definition

Record:

```text
Assessment:
Target Domain:
Authorized IP Ranges:
Allowed Ports:
Testing Restrictions:
Date:
```

## Phase 2 — DNS Enumeration

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  -o dns-results.txt
```

## Phase 3 — DNS Record Inspection

```bash
dig example.com NS
dig api.example.com A
dig api.example.com AAAA
dig api.example.com CNAME
```

## Phase 4 — Identify Shared Infrastructure

Group hostnames by IP address.

Example:

```text
192.0.2.10
  ├── www.example.com
  ├── api.example.com
  └── shop.example.com
```

## Phase 5 — VHost Enumeration

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt \
  --append-domain \
  --domain example.com \
  --exclude-hostname-length
```

The last option helps account for response lengths that change with the candidate hostname. Check the installed version for exact support.

## Phase 6 — Response Analysis

Compare:

- Baseline status.
- Candidate status.
- Response length.
- Redirect behavior.
- Response body.
- Hostname-dependent content.

## Phase 7 — Manual Validation

Use `curl` or a browser to inspect selected candidates.

## Phase 8 — Documentation

Create a combined report containing both DNS and HTTP evidence.

---

# 14. Common Mistakes

## Mistake 1 — Assuming DNS and VHost Are the Same

They use different protocols and test different behaviors.

**Correction:** Treat their results as separate evidence.

## Mistake 2 — Running VHost Without Appending the Domain

A wordlist containing:

```text
admin
dev
staging
```

may be interpreted as incomplete hostnames if domain appending is not enabled.

**Correction:**

```bash
--append-domain --domain example.com
```

## Mistake 3 — Ignoring Wildcard DNS

Wildcard DNS can make many random hostnames appear valid.

**Correction:** Compare random names with discovered names.

## Mistake 4 — Trusting Every HTTP 200 Response

The server may return a generic default page.

**Correction:** Establish a baseline and compare response content.

## Mistake 5 — Assuming a DNS Discovery Is a Working Website

DNS resolution does not prove that an HTTP service is available.

**Correction:** Perform separate HTTP validation.

## Mistake 6 — Ignoring HTTPS SNI

Changing only the HTTP Host header may not reproduce the intended TLS hostname.

**Correction:** Use an HTTPS-aware validation approach such as `curl --resolve`.

## Mistake 7 — Using Outdated Flags

Gobuster's CLI has changed across releases.

**Correction:**

```bash
gobuster version
gobuster dns --help
gobuster vhost --help
```

---

# 15. Troubleshooting

## 15.1 DNS Finds Nothing

Check:

- Target domain spelling.
- Wordlist quality.
- DNS resolver configuration.
- Wildcard behavior.
- Network connectivity.

Test manually:

```bash
dig www.example.com
```

## 15.2 VHost Finds Nothing

Check:

- Target IP.
- Target port.
- HTTP versus HTTPS.
- Wordlist format.
- Domain appending.
- Server virtual host configuration.

Test manually:

```bash
curl -i \
  -H "Host: admin.example.com" \
  http://192.0.2.10/
```

## 15.3 VHost Produces Too Many Results

Check whether the server returns the same fallback response for unknown hostnames.

Inspect the current VHost filtering options:

```bash
gobuster vhost --help
```

Options such as `--exclude-length`, `--exclude-status`, and `--exclude-hostname-length` may help.

## 15.4 DNS and VHost Results Do Not Match

This is not necessarily an error.

A hostname can:

- Resolve through DNS without a dedicated application.
- Be configured as a virtual host without public DNS.
- Point to another server.
- Return a default page.
- Be routed differently by a reverse proxy.

Investigate the difference instead of assuming one tool is incorrect.

---

# 16. Practical Examples

All targets and addresses in these examples are illustrative. Run scans only against systems you own or have explicit permission to test.

## Example 1 — DNS Enumeration

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  -o dns-results.txt
```

**Objective:** Discover resolvable hostnames.

## Example 2 — VHost Enumeration

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt \
  --append-domain \
  --domain example.com
```

**Objective:** Test candidate virtual hosts.

## Example 3 — DNS Record Validation

```bash
dig admin.example.com A +short
```

**Objective:** Check whether a discovered hostname resolves to an IPv4 address.

## Example 4 — Manual Host Header Validation

```bash
curl -i \
  -H "Host: admin.example.com" \
  http://192.0.2.10/
```

**Objective:** Inspect the HTTP response associated with a candidate hostname.

## Example 5 — Baseline Comparison

```bash
curl -i \
  -H "Host: random-987654.example.com" \
  http://192.0.2.10/
```

**Objective:** Establish how the server responds to an unknown hostname.

## Example 6 — Combined Enumeration

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  -o dns-results.txt
```

Then:

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt \
  --append-domain \
  --domain example.com \
  -o vhost-results.txt
```

**Objective:** Compare DNS-based discoveries with HTTP-based virtual host candidates.

---

# 17. Practical Exercises

## Exercise 1 — Explain the Difference

In your own words, explain:

1. What does DNS Mode test?
2. What does VHost Mode test?
3. Why are the results not necessarily identical?

## Exercise 2 — Compare Wordlists

Create two files:

```text
dns-wordlist.txt
vhost-wordlist.txt
```

Add appropriate hostname candidates to each.

Explain when you would use fully qualified names and when you would use `--append-domain`.

## Exercise 3 — DNS Enumeration

Run:

```bash
gobuster dns \
  -do YOUR_AUTHORIZED_DOMAIN \
  -w dns-wordlist.txt \
  -o dns-results.txt
```

Record discovered hostnames and validate them with `dig`.

## Exercise 4 — VHost Enumeration

Against an authorized lab server:

```bash
gobuster vhost \
  -u http://YOUR_LAB_IP \
  -w vhost-wordlist.txt \
  --append-domain \
  --domain YOUR_LAB_DOMAIN \
  -o vhost-results.txt
```

Record interesting responses.

## Exercise 5 — Compare Both Results

Create a table:

| Hostname | DNS Result | VHost Result | Validation |
|---|---|---|---|
| www.example.com | | | |
| admin.example.com | | | |
| dev.example.com | | | |
| api.example.com | | | |

Explain why the results may differ.

## Exercise 6 — False Positive Investigation

1. Select one DNS result.
2. Select one VHost result.
3. Establish a baseline for each method.
4. Compare the results.
5. Explain whether each result is confirmed or still a candidate.

## Exercise 7 — Create a Professional Report

Use:

```text
Assessment:
Target Domain:
Authorized IP:
Date:
Gobuster Version:

DNS Enumeration:
Wordlist:
Discovered Hostnames:
DNS Records:
Wildcard Observations:

VHost Enumeration:
Target URL:
Wordlist:
Domain Configuration:
Candidate Virtual Hosts:
Baseline Response:

Validation:
Confirmed DNS Results:
Confirmed HTTP Results:
Unverified Candidates:

Conclusion:
```

---

# 18. Knowledge Check

**Question 1:** Which protocol does Gobuster DNS Mode primarily use?

A) HTTP  
B) DNS  
C) FTP  
D) SMTP

**Question 2:** Which mode tests candidate hostnames using HTTP requests?

A) DNS  
B) Dir  
C) VHost  
D) S3

**Question 3:** Does DNS Mode prove that a web application exists?

A) Yes  
B) No

**Question 4:** Does VHost Mode require every candidate hostname to resolve publicly through DNS?

A) Yes  
B) No

**Question 5:** What does `--append-domain` do?

A) Appends the base domain to wordlist entries  
B) Changes the target IP  
C) Enables DNS wildcard detection  
D) Changes the HTTP method

**Question 6:** Why should you establish a baseline during VHost enumeration?

A) To identify generic fallback responses  
B) To increase DNS TTL  
C) To change the server configuration  
D) To discover open ports

**Question 7:** Can a hostname resolve through DNS without having a dedicated virtual host?

A) Yes  
B) No

**Question 8:** Can a configured virtual host exist without public DNS resolution?

A) Yes  
B) No

**Question 9:** What should you do after discovering an interesting VHost candidate?

A) Immediately declare it vulnerable  
B) Manually validate its HTTP behavior  
C) Ignore the response body  
D) Assume its DNS records exist

**Question 10:** What is the best approach for comprehensive hostname reconnaissance?

A) Use only DNS Mode  
B) Use only VHost Mode  
C) Combine DNS and VHost enumeration with independent validation  
D) Use neither

---

# 19. Summary

In this lesson, we compared Gobuster DNS and VHost modes.

We covered:

- DNS enumeration fundamentals.
- HTTP-based virtual host discovery.
- Differences between both techniques.
- Shared infrastructure scenarios.
- Appropriate use cases.
- Combining both methods.
- False-positive identification.
- Wordlist selection.
- Independent validation.
- Advanced reconnaissance workflows.
- Common mistakes and troubleshooting.

The central lesson is that DNS discovery and virtual host discovery provide different types of evidence.

A professional assessment benefits from using both methods when the scope and infrastructure justify them.

---

# 20. Final Key Takeaways

✓ DNS Mode discovers hostnames through DNS resolution.

✓ VHost Mode tests hostnames through HTTP requests.

✓ Both methods investigate different aspects of an infrastructure.

✓ A hostname can exist without public DNS resolution.

✓ A DNS record does not prove that a web application exists.

✓ `--append-domain` helps construct fully qualified candidate hostnames.

✓ Wildcard DNS can produce misleading results.

✓ Default virtual hosts can produce VHost false positives.

✓ Baseline comparison is essential for reliable analysis.

✓ Combine both techniques and validate findings independently.

---

# 21. What's Next?

In the next lesson, we will study **Advanced VHost Enumeration**.

You will move beyond basic hostname testing and explore more advanced filtering, response analysis, domain handling, and validation strategies.

**Next Lesson:** `21_Advanced_VHost_Enumeration.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster VHost CLI Source Code](https://github.com/OJ/gobuster/blob/master/cli/vhost/vhost.go)
- [Gobuster VHost Implementation](https://github.com/OJ/gobuster/blob/master/gobustervhost/gobustervhost.go)
- [Gobuster DNS Mode Source Code](https://github.com/OJ/gobuster/tree/master/cli/dns)
- [RFC 1034 — Domain Names](https://www.rfc-editor.org/rfc/rfc1034)
- [RFC 1035 — Domain Names Implementation](https://www.rfc-editor.org/rfc/rfc1035)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 9112 — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112)
- [Apache Name-Based Virtual Hosting](https://httpd.apache.org/docs/current/vhosts/name-based.html)
- [Nginx Server Names](https://nginx.org/en/docs/http/server_names.html)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

