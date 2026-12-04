

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 15 — Subdomain Enumeration

---

## Course Information

**Course Number:** 15

**Module:** Part 03 — DNS and VHost  
**Difficulty:** Intermediate  
**Estimated Reading Time:** 35–40 minutes  
**Prerequisites:** DNS Mode, DNS Fundamentals, Wordlists, Threads and Concurrency  
**Tool:** Gobuster  
**Category:** Subdomain Discovery and Enumeration

---

# Table of Contents

1. Introduction to Subdomain Enumeration
2. Understanding Subdomain Naming Conventions
3. How Subdomain Enumeration Works
4. Building Effective DNS Wordlists
5. Common Subdomain Categories
6. Basic Subdomain Enumeration with Gobuster
7. Improving Wordlist Coverage
8. DNS Resolution and Validation
9. Identifying Wildcard DNS
10. CNAME and Infrastructure Relationships
11. Organizing Enumeration Results
12. Advanced Enumeration Workflow
13. Common Mistakes
14. Troubleshooting
15. Practical Examples
16. Practical Exercises
17. Knowledge Check
18. Summary
19. Final Key Takeaways
20. What's Next?

---

# 1. Introduction to Subdomain Enumeration

Subdomain enumeration is the process of discovering subdomains associated with a target domain.

Consider:

```text
example.com
```

An organization may operate multiple services under this domain:

```text
www.example.com
api.example.com
mail.example.com
dev.example.com
staging.example.com
portal.example.com
```

Each subdomain may point to a different service or infrastructure component.

Subdomain enumeration helps security professionals understand the externally visible domain structure of an organization.

## 1.1 Why Subdomain Enumeration Matters

Different subdomains may represent:

- Public websites.
- API services.
- Development environments.
- Staging environments.
- Administrative applications.
- Authentication services.
- Cloud-hosted applications.
- Mail infrastructure.

These environments may have different configurations and security requirements.

## 1.2 Subdomain Enumeration and Attack Surface

An organization's attack surface includes the systems and services that may be exposed to potential threats.

Subdomain discovery helps build an inventory of domain names that may require further investigation.

For example:

```text
example.com
│
├── www.example.com
├── api.example.com
├── dev.example.com
├── staging.example.com
├── admin.example.com
└── mail.example.com
```

Discovering these names does not prove that they are vulnerable.

It provides information for authorized security assessment.

---

# 2. Understanding Subdomain Naming Conventions

Organizations often follow naming conventions when creating subdomains.

Recognizing these conventions helps create more relevant wordlists.

## 2.1 Environment-Based Names

Applications may use names that describe their deployment environment.

Examples:

```text
dev.example.com
test.example.com
staging.example.com
qa.example.com
prod.example.com
```

| Prefix | Possible Meaning |
|---|---|
| dev | Development |
| test | Testing |
| staging | Pre-production |
| qa | Quality assurance |
| prod | Production |

## 2.2 Service-Based Names

Some subdomains describe the service they provide.

Examples:

```text
api.example.com
mail.example.com
vpn.example.com
ftp.example.com
git.example.com
```

## 2.3 Application-Based Names

These names identify specific applications or portals.

Examples:

```text
portal.example.com
dashboard.example.com
support.example.com
help.example.com
account.example.com
```

## 2.4 Infrastructure-Based Names

Some subdomains identify infrastructure components.

Examples:

```text
ns1.example.com
ns2.example.com
proxy.example.com
cdn.example.com
monitor.example.com
```

These naming conventions are common examples, not guaranteed naming rules.

---

# 3. How Subdomain Enumeration Works

Gobuster DNS Mode performs wordlist-based discovery.

It combines each wordlist entry with the target domain and attempts DNS resolution.

Example wordlist:

```text
www
api
admin
dev
staging
mail
```

Target:

```text
example.com
```

Generated candidates:

```text
www.example.com
api.example.com
admin.example.com
dev.example.com
staging.example.com
mail.example.com
```

The resolver checks these candidate names.

## 3.1 Enumeration Workflow

<CodeBlock language="mermaid" editable>
flowchart TD
    A["Select Authorized Domain"] --> B["Prepare DNS Wordlist"]
    B --> C["Load Candidate Name"]
    C --> D["Generate Full Subdomain"]
    D --> E["Perform DNS Lookup"]
    E --> F{"DNS Resolution Successful?"}
    F -->|Yes| G["Record Candidate"]
    F -->|No| H["Continue"]
    G --> I["Validate Result"]
    H --> J{"More Candidates?"}
    I --> J
    J -->|Yes| C
    J -->|No| K["Prepare Enumeration Report"]
</CodeBlock>

## 3.2 Important Distinction

A successful DNS lookup indicates that the queried name resolved.

It does not automatically establish:

- That a website exists.
- That an HTTP service is running.
- That the service is publicly accessible.
- That the hostname belongs to a specific application.
- That the system contains a vulnerability.

Each conclusion requires additional evidence.

---

# 4. Building Effective DNS Wordlists

Wordlists are one of the most important parts of subdomain enumeration.

A suitable wordlist improves discovery coverage and helps avoid unnecessary queries.

## 4.1 Basic Wordlist

Create a file named:

```text
subdomains.txt
```

Example:

```text
www
api
admin
mail
dev
test
staging
portal
support
vpn
```

## 4.2 Categorized Wordlists

A more organized approach separates candidates by category.

**Web Applications:**

```text
www
web
portal
dashboard
app
account
```

**Development Environments:**

```text
dev
development
test
testing
staging
qa
```

**Infrastructure:**

```text
vpn
proxy
gateway
cdn
monitor
status
```

**Services:**

```text
api
mail
smtp
ftp
git
docs
```

## 4.3 Why Categorization Helps

Categorized wordlists make it easier to:

- Understand the discovery strategy.
- Compare results between scans.
- Identify naming patterns.
- Track which categories were investigated.
- Avoid unnecessary repetition.

## 4.4 SecLists DNS Wordlists

SecLists provides DNS-related wordlists.

Repository:

[SecLists — DNS Discovery](https://github.com/danielmiessler/SecLists/tree/master/Discovery/DNS)

Example Linux/WSL directory:

```bash
/usr/share/seclists/Discovery/DNS/
```

Inspect available files:

```bash
ls /usr/share/seclists/Discovery/DNS/
```

The actual installation path may differ.

---

# 5. Common Subdomain Categories

Understanding categories helps interpret discovered names.

## 5.1 Development Subdomains

Examples:

```text
dev.example.com
development.example.com
test.example.com
staging.example.com
```

These may host development or pre-production applications.

Do not assume that a development hostname is insecure simply because of its name.

## 5.2 Administrative Subdomains

Examples:

```text
admin.example.com
manage.example.com
dashboard.example.com
control.example.com
```

These names may indicate management interfaces.

A discovered administrative hostname should be recorded and validated without attempting unauthorized access.

## 5.3 API Subdomains

Examples:

```text
api.example.com
api-v1.example.com
api-v2.example.com
gateway.example.com
```

These may indicate API services or gateways.

## 5.4 Authentication Subdomains

Examples:

```text
auth.example.com
login.example.com
sso.example.com
identity.example.com
```

These may provide authentication or identity-related services.

## 5.5 Infrastructure Subdomains

Examples:

```text
vpn.example.com
mail.example.com
ns1.example.com
cdn.example.com
monitor.example.com
```

These names may identify infrastructure rather than conventional websites.

---

# 6. Basic Subdomain Enumeration with Gobuster

Gobuster DNS Mode is the primary tool used in this lesson.

## 6.1 Basic Syntax

```bash
gobuster dns -do <DOMAIN> -w <WORDLIST>
```

Example:

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt
```

## 6.2 Add Thread Control

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  -t 5
```

The `-t` option controls the number of concurrent workers.

## 6.3 Add a Timeout

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  -t 5 \
  --timeout 2s
```

## 6.4 Save Results

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  -t 5 \
  -o subdomain-results.txt
```

This stores the enumeration output in a file.

## 6.5 Check CNAME Records

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  -c
```

This enables CNAME checking.

Use the installed version's help output to verify the exact supported options.

---

# 7. Improving Wordlist Coverage

A basic wordlist may not contain every possible subdomain.

Improving coverage requires a structured approach.

## 7.1 Use Multiple Categories

Instead of relying on one generic list, prepare lists for:

- Common web services.
- Development environments.
- Application names.
- Infrastructure.
- Authentication services.

## 7.2 Review Naming Patterns

Suppose you discover:

```text
api.example.com
api-v2.example.com
```

This may suggest a version-based naming convention.

You can investigate additional candidates based on that pattern in an authorized environment.

## 7.3 Avoid Blind Expansion

Do not automatically generate enormous lists without a clear reason.

Large lists can:

- Increase DNS query volume.
- Take longer to process.
- Produce more irrelevant results.
- Make validation harder.

Use evidence from previous results to guide further testing.

## 7.4 Maintain Wordlist Versions

Record:

```text
Wordlist: subdomains.txt
Version: 1.0
Date: 2026-12-04
Target: Authorized test domain
```

This helps make enumeration reproducible.

---

# 8. DNS Resolution and Validation

A discovered hostname should be validated before being treated as a confirmed asset.

## 8.1 Validate with dig

```bash
dig api.example.com
```

Request an A record:

```bash
dig api.example.com A
```

Request an AAAA record:

```bash
dig api.example.com AAAA
```

Request a CNAME:

```bash
dig api.example.com CNAME
```

## 8.2 Validate with nslookup

```bash
nslookup api.example.com
```

## 8.3 Validate with host

```bash
host api.example.com
```

## 8.4 Compare DNS Answers

For each discovered hostname, record:

- Whether the name resolves.
- Returned IP addresses.
- CNAME targets.
- Record type.
- Resolver used.
- Lookup date.

## 8.5 Example Validation Table

| Subdomain | DNS Result | Record | Validation |
|---|---|---|---|
| api.example.com | Resolves | A | Confirmed DNS response |
| mail.example.com | Resolves | MX-related service | Further inspection |
| dev.example.com | Resolves | CNAME | Target recorded |
| unknown.example.com | No answer | — | Not confirmed |

The table is illustrative.

---

# 9. Identifying Wildcard DNS

Wildcard DNS can significantly affect subdomain enumeration.

## 9.1 Example

Suppose the following names all resolve:

```text
random123.example.com
unknown456.example.com
testing789.example.com
```

This may indicate wildcard DNS behavior.

## 9.2 Why It Creates False Positives

Gobuster checks candidate names from a wordlist.

If arbitrary names resolve, the tool may report many candidates even though they are not independently configured subdomains.

## 9.3 Gobuster Wildcard Option

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --wildcard
```

This allows enumeration to continue despite wildcard detection.

However, the results must be carefully validated.

## 9.4 Validation Strategy

Compare:

1. A known hostname.
2. A random nonexistent hostname.
3. Another random nonexistent hostname.

Check whether their DNS answers are consistent.

Compare:

- Returned IP addresses.
- CNAME targets.
- DNS response behavior.
- Whether the results match known wildcard configuration.

---

# 10. CNAME and Infrastructure Relationships

A discovered subdomain may point to another hostname through a CNAME record.

Example:

```text
shop.example.com
    |
    └── shops.example.net
```

This relationship may indicate that an external platform or hosting provider serves the application.

## 10.1 Why CNAME Information Matters

CNAME records can help identify:

- Hosting platforms.
- Content delivery services.
- External application providers.
- Infrastructure dependencies.
- DNS naming relationships.

## 10.2 Gobuster CNAME Checking

Use:

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  -c
```

## 10.3 Independent Verification

Use:

```bash
dig shop.example.com CNAME
```

This helps verify the DNS relationship independently.

## 10.4 Avoid Unsupported Conclusions

A CNAME pointing to an external service does not automatically indicate a security vulnerability.

Record the relationship and investigate only within the authorized assessment scope.

---

# 11. Organizing Enumeration Results

A large enumeration can produce many hostnames.

Keeping them organized makes analysis easier.

## 11.1 Suggested Directory Structure

```text
Subdomain-Enumeration/
│
├── Wordlists/
│   ├── common.txt
│   ├── infrastructure.txt
│   └── applications.txt
│
├── Results/
│   ├── initial-results.txt
│   ├── infrastructure-results.txt
│   └── application-results.txt
│
└── Reports/
    └── enumeration-report.md
```

## 11.2 Results Table

| Subdomain | Category | DNS Status | Notes |
|---|---|---|---|
| www.example.com | Web | Resolved | Main website candidate |
| api.example.com | API | Resolved | API candidate |
| dev.example.com | Development | Resolved | Environment candidate |
| mail.example.com | Mail | Resolved | Mail infrastructure candidate |

## 11.3 Keep Evidence

Preserve:

- Original command.
- Wordlist name.
- Gobuster version.
- Resolver configuration.
- Scan output.
- Validation results.
- Date and time.

Never include confidential credentials or sensitive infrastructure information in public reports.

---

# 12. Advanced Enumeration Workflow

A professional workflow should be repeatable and controlled.

## Phase 1 — Define Scope

Record:

```text
Target Domain:
Authorization:
Testing Scope:
Date:
```

## Phase 2 — Prepare Wordlists

Create categorized wordlists.

```text
common.txt
applications.txt
infrastructure.txt
```

## Phase 3 — Initial Enumeration

```bash
gobuster dns \
  -do example.com \
  -w common.txt \
  -t 5 \
  -o initial-results.txt
```

## Phase 4 — Targeted Enumeration

Use additional categorized lists when justified.

```bash
gobuster dns \
  -do example.com \
  -w applications.txt \
  -t 5 \
  -o application-results.txt
```

## Phase 5 — Validate Results

Use:

```bash
dig
nslookup
host
```

## Phase 6 — Investigate DNS Relationships

Review relevant A, AAAA, and CNAME records.

## Phase 7 — Identify Wildcard Behavior

Compare discovered names with random candidate names.

## Phase 8 — Prepare a Report

Document:

- Confirmed DNS names.
- Record information.
- Validation status.
- Potential wildcard behavior.
- Limitations.
- Follow-up recommendations.

---

# 13. Common Mistakes

| Mistake | Consequence | Better Approach |
|---|---|---|
| Using an unsuitable wordlist | Important names may be missed | Select relevant wordlists |
| Using an extremely large list immediately | Unnecessary DNS traffic | Expand progressively |
| Assuming every result is a website | Incorrect conclusions | Validate services separately |
| Ignoring wildcard DNS | False positives | Test random names |
| Ignoring CNAME records | Missing infrastructure context | Inspect CNAME relationships |
| Repeating identical scans | Wasted resources | Track previous scans |
| Not saving results | Poor reproducibility | Use output files |
| Ignoring authorization scope | Unauthorized testing | Define scope first |

---

# 14. Troubleshooting

## 14.1 No Subdomains Found

Possible causes:

- The wordlist does not contain relevant names.
- The domain has few publicly resolvable subdomains.
- DNS resolution is failing.
- The configured resolver is unavailable.

Recommended actions:

1. Verify the base domain.
2. Check the wordlist.
3. Test DNS independently.
4. Review resolver configuration.

## 14.2 Too Many Subdomains Found

Possible causes:

- Wildcard DNS.
- Broad wordlist.
- DNS behavior that resolves arbitrary names.

Recommended actions:

1. Test random names.
2. Compare DNS answers.
3. Identify wildcard behavior.
4. Validate results individually.

## 14.3 Inconsistent DNS Results

Possible causes:

- DNS load balancing.
- Different resolver caches.
- DNS propagation.
- Multiple DNS records.

Record the resolver and lookup time when comparing results.

## 14.4 Custom Resolver Problems

Check:

- Resolver address.
- Network connectivity.
- DNS protocol support.
- Operating system limitations.

On Windows, use the system resolver rather than assuming the custom `--resolver` option is available.

---

# 15. Practical Examples

All examples must be performed against domains you own or are explicitly authorized to assess.

## Example 1 — Basic Subdomain Discovery

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt
```

**Objective:** Identify candidate subdomains.

## Example 2 — Categorized Wordlist

```bash
gobuster dns \
  -do example.com \
  -w infrastructure.txt \
  -t 5 \
  -o infrastructure-results.txt
```

**Objective:** Investigate infrastructure-related naming candidates.

## Example 3 — CNAME Checking

```bash
gobuster dns \
  -do example.com \
  -w applications.txt \
  -c \
  -o cname-results.txt
```

**Objective:** Include CNAME checks during discovery.

## Example 4 — Controlled Enumeration

```bash
gobuster dns \
  -do example.com \
  -w common.txt \
  -t 5 \
  --timeout 2s \
  --delay 200ms \
  -o controlled-results.txt
```

**Objective:** Control concurrency, timeout, and request pacing.

## Example 5 — Wildcard-Aware Enumeration

```bash
gobuster dns \
  -do example.com \
  -w common.txt \
  --wildcard \
  -o wildcard-results.txt
```

**Objective:** Continue processing when wildcard DNS is detected, then validate potential findings.

---

# 16. Practical Exercises

## Exercise 1 — Create Categorized Wordlists

Create three files:

```text
common.txt
applications.txt
infrastructure.txt
```

Add relevant candidate names to each.

Explain why you grouped the names this way.

## Exercise 2 — Perform Initial Enumeration

Run:

```bash
gobuster dns \
  -do YOUR_AUTHORIZED_DOMAIN \
  -w common.txt \
  -t 5 \
  -o initial-results.txt
```

Record:

- Number of candidates.
- Discovered names.
- Scan duration.
- Wordlist used.

## Exercise 3 — Compare Wordlists

Run enumeration with two different wordlists.

Compare:

- Number of candidates.
- Discovered names.
- New discoveries.
- Duplicate discoveries.

Explain which wordlist produced more useful results.

## Exercise 4 — Validate CNAME Records

Select a discovered hostname.

Run:

```bash
dig hostname.example.com CNAME
```

Document the response and explain what the CNAME relationship indicates.

## Exercise 5 — Investigate Wildcard DNS

In a domain you control:

1. Query a known subdomain.
2. Query a random candidate name.
3. Compare DNS answers.
4. Determine whether wildcard behavior exists.
5. Explain how it affects enumeration.

## Exercise 6 — Prepare a Subdomain Report

Your report should contain:

```text
Assessment Name:
Target Domain:
Authorization Scope:
Gobuster Version:
Wordlists:
Thread Count:
DNS Resolver:
Discovered Subdomains:
DNS Records:
Wildcard Analysis:
Validation:
Conclusion:
```

---

# 17. Knowledge Check

**Question 1:** What is the primary objective of subdomain enumeration?

A) Discover website directories  
B) Discover potential subdomains associated with a domain  
C) Scan local files  
D) Analyze HTTP response bodies

**Question 2:** What is the role of a DNS wordlist?

A) Store passwords  
B) Provide candidate subdomain labels  
C) Store HTTP headers  
D) Configure TCP ports

**Question 3:** Which subdomain might represent a development environment?

A) `dev.example.com`  
B) `mail.example.com`  
C) `cdn.example.com`  
D) `ns1.example.com`

**Question 4:** What does a CNAME record represent?

A) An alias to another hostname  
B) An IPv4 address  
C) A directory  
D) An HTTP status code

**Question 5:** Why is wildcard DNS important?

A) It disables DNS resolution  
B) It can cause false-positive subdomain discoveries  
C) It changes the target domain  
D) It enables HTTP authentication

**Question 6:** Which command can independently inspect a CNAME record?

A) `dig hostname.example.com CNAME`  
B) `ping -c`  
C) `gobuster dir -x`  
D) `curl -H`

**Question 7:** Does DNS resolution guarantee that a web server is running?

A) Yes  
B) No

**Question 8:** Why should wordlists be categorized?

A) To make every DNS lookup successful  
B) To organize discovery and improve analysis  
C) To disable wildcard DNS  
D) To remove duplicate DNS records automatically

**Question 9:** What should be recorded in a professional enumeration report?

A) Only the number of subdomains  
B) Only the wordlist filename  
C) Scope, methodology, findings, and validation evidence  
D) Only the target IP address

---

# 18. Summary

In this lesson, we explored subdomain enumeration as a structured discovery process.

We covered:

- Subdomain naming conventions.
- Environment-based and service-based names.
- Wordlist creation and categorization.
- Gobuster DNS Mode.
- Improving wordlist coverage.
- DNS resolution and validation.
- Wildcard DNS behavior.
- CNAME relationships.
- Result organization.
- Professional enumeration workflows.
- Reporting and troubleshooting.

Subdomain enumeration helps build an inventory of domain names associated with an organization.

The most important principle is to distinguish between a candidate discovery and a validated finding.

---

# 19. Final Key Takeaways

✓ Subdomain enumeration discovers potential hostnames associated with a domain.

✓ Naming conventions can guide wordlist preparation.

✓ Categorized wordlists improve organization.

✓ Gobuster DNS Mode uses `-do` and `-w`.

✓ CNAME records can reveal DNS relationships.

✓ Wildcard DNS can produce false positives.

✓ DNS resolution does not guarantee HTTP availability.

✓ Validate discoveries with `dig`, `nslookup`, or `host`.

✓ Record wordlists, commands, and resolver settings.

✓ Always work within an authorized scope.

---

# 20. What's Next?

In the next lesson, we will study **DNS Wildcard Detection**.

You will learn how wildcard DNS works, why it creates false positives, and how to interpret Gobuster's wildcard detection behavior.

**Next Lesson:** `16_DNS_Wildcard_Detection.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster DNS Mode Source Code](https://github.com/OJ/gobuster/blob/master/cli/dns/dns.go)
- [Gobuster DNS Implementation](https://github.com/OJ/gobuster/tree/master/gobusterdns)
- [SecLists — DNS Discovery Wordlists](https://github.com/danielmiessler/SecLists/tree/master/Discovery/DNS)
- [RFC 1034 — Domain Names](https://www.rfc-editor.org/rfc/rfc1034)
- [RFC 1035 — Domain Names Implementation](https://www.rfc-editor.org/rfc/rfc1035)
- [Google Public DNS](https://developers.google.com/speed/public-dns)
- [Cloudflare DNS Documentation](https://developers.cloudflare.com/dns/)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

