

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 14 — DNS Mode

---

## Course Information

**Course Number:** 14

**Module:** Part 03 — DNS and VHost  
**Difficulty:** Intermediate  
**Estimated Reading Time:** 30–35 minutes  
**Prerequisites:** Gobuster Installation, Command Syntax, Wordlists, Threads and Concurrency  
**Tool:** Gobuster  
**Category:** DNS Enumeration and Subdomain Discovery

---

# Table of Contents

1. Introduction to DNS Mode
2. Understanding DNS
3. What Is a Subdomain?
4. How DNS Enumeration Works
5. Introducing Gobuster DNS Mode
6. Basic DNS Enumeration
7. Understanding DNS Records
8. DNS Wordlists
9. Threads and Timeouts
10. Wildcard DNS Detection
11. DNS Resolution and Validation
12. DNS Mode vs. Directory Mode
13. DNS Mode vs. VHost Mode
14. Practical Examples
15. Troubleshooting
16. Practical Exercises
17. Knowledge Check
18. Summary
19. Final Key Takeaways
20. What's Next?

---

# 1. Introduction to DNS Mode

Gobuster supports several enumeration techniques.

Directory Mode discovers web paths and files.

DNS Mode discovers potential subdomains by testing candidate names against a target domain.

For example, consider:

```text
example.com
```

The domain may have subdomains such as:

```text
www.example.com
mail.example.com
api.example.com
dev.example.com
admin.example.com
```

These subdomains may represent different services, applications, or environments.

DNS enumeration helps identify names that resolve through the Domain Name System.

## 1.1 What Is DNS Enumeration?

DNS enumeration is the process of collecting information about domain names and their associated DNS records.

In subdomain enumeration, candidate names are combined with a target domain and checked through DNS resolution.

For example:

```text
Candidate: admin
Domain: example.com

Result:
admin.example.com
```

If the candidate resolves successfully, Gobuster can report it as a discovered subdomain.

## 1.2 Why DNS Enumeration Matters

Subdomains can expose different parts of an organization's infrastructure.

Examples:

| Subdomain | Possible Purpose |
|---|---|
| www.example.com | Main website |
| mail.example.com | Mail service |
| api.example.com | API service |
| dev.example.com | Development environment |
| staging.example.com | Staging environment |
| admin.example.com | Administrative application |

These names are examples. Their actual purpose must be verified.

---

# 2. Understanding DNS

DNS stands for **Domain Name System**.

It translates human-readable domain names into information used to locate network services.

For example:

```text
example.com
```

may resolve to an IP address:

```text
203.0.113.10
```

The address above belongs to a documentation range and is used only as an example.

## 2.1 Why DNS Exists

Computers communicate using network addresses.

Remembering IP addresses for every website would be inconvenient.

DNS provides a naming system that allows users and applications to access services through domain names.

## 2.2 Basic DNS Resolution

A simplified DNS lookup process:

1. A client requests information about a domain.
2. A DNS resolver receives the query.
3. The resolver checks its cache.
4. If necessary, it queries other DNS infrastructure.
5. The resolver returns the available DNS information.

## 2.3 DNS Resolution Diagram

<CodeBlock language="mermaid" editable>
flowchart TD
    A["Client"] --> B["DNS Resolver"]
    B --> C{"Cached Answer?"}
    C -->|Yes| D["Return Cached Result"]
    C -->|No| E["Query DNS Infrastructure"]
    E --> F["Obtain DNS Answer"]
    F --> G["Return Result to Client"]
</CodeBlock>

This is a simplified representation. Actual DNS resolution can involve several recursive and authoritative DNS servers.

---

# 3. What Is a Subdomain?

A subdomain is a domain name that exists beneath another domain in the DNS hierarchy.

Consider:

```text
example.com
```

Possible subdomains include:

```text
www.example.com
api.example.com
mail.example.com
dev.example.com
```

The labels before the registered domain identify different names within the DNS hierarchy.

## 3.1 Domain Structure

Consider:

```text
api.dev.example.com
```

The components are:

| Component | Description |
|---|---|
| `com` | Top-level domain |
| `example` | Registered domain label |
| `dev` | Subdomain label |
| `api` | Additional subdomain label |

## 3.2 Subdomain Hierarchy

<CodeBlock language="text" editable>
example.com
│
├── www.example.com
│
├── mail.example.com
│
├── api.example.com
│
├── dev.example.com
│   ├── api.dev.example.com
│   └── dashboard.dev.example.com
│
└── staging.example.com
</CodeBlock>

A domain can have many levels of subdomains.

---

# 4. How DNS Enumeration Works

Gobuster DNS Mode uses a wordlist containing potential subdomain labels.

It combines each candidate with the target domain.

Example wordlist:

```text
www
mail
admin
api
dev
staging
test
```

Target domain:

```text
example.com
```

Generated candidates:

```text
www.example.com
mail.example.com
admin.example.com
api.example.com
dev.example.com
staging.example.com
test.example.com
```

Gobuster checks whether these names resolve through DNS.

## 4.1 Enumeration Workflow

<CodeBlock language="mermaid" editable>
flowchart TD
    A["Select Target Domain"] --> B["Load DNS Wordlist"]
    B --> C["Read Candidate"]
    C --> D["Combine Candidate with Domain"]
    D --> E["Perform DNS Lookup"]
    E --> F{"Name Resolves?"}
    F -->|Yes| G["Record Discovery"]
    F -->|No| H["Continue"]
    G --> H
    H --> I{"More Candidates?"}
    I -->|Yes| C
    I -->|No| J["Finish Enumeration"]
</CodeBlock>

## 4.2 Important Concept

DNS enumeration does not automatically prove that a discovered subdomain hosts a website.

A DNS name can resolve to:

- A web server.
- A mail server.
- A load balancer.
- A cloud service.
- Another network endpoint.

Additional investigation is required to determine the service's purpose.

---

# 5. Introducing Gobuster DNS Mode

Gobuster provides a dedicated mode for DNS subdomain enumeration.

The mode name is:

```text
dns
```

Unlike Directory Mode, DNS Mode does not require an HTTP URL.

It requires a target domain.

## 5.1 DNS Mode Syntax

```bash
gobuster dns -do <DOMAIN> -w <WORDLIST>
```

Example:

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt
```

The command instructs Gobuster to:

1. Use DNS Mode.
2. Target `example.com`.
3. Read candidate labels from `subdomains.txt`.
4. Check the generated names through DNS resolution.

## 5.2 Important DNS Flags

The current Gobuster DNS implementation supports several DNS-specific options.

| Flag | Long Option | Purpose |
|---|---|---|
| `-do` | `--domain` | Target domain |
| `-c` | `--check-cname` | Also check CNAME records |
| `-to` | `--timeout` | DNS resolver timeout |
| `-wc` | `--wildcard` | Continue when wildcard DNS is detected |
| `-nf` | `--no-fqdn` | Do not automatically append a trailing dot to the domain |
| — | `--resolver` | Specify a custom DNS server |
| — | `--protocol` | Select UDP or TCP for the custom resolver |

Global options are also available, including:

- `-w` — Wordlist.
- `-t` — Number of threads.
- `-o` — Output file.
- `--delay` — Delay between requests handled by each worker.
- `-z` — Disable progress output.

Always confirm the installed version's available options with:

```bash
gobuster dns --help
```

---

# 6. Basic DNS Enumeration

Let's perform a basic DNS enumeration command.

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt
```

## 6.1 Understanding the Command

| Component | Meaning |
|---|---|
| `gobuster` | Starts Gobuster |
| `dns` | Selects DNS Mode |
| `-do example.com` | Sets the target domain |
| `-w subdomains.txt` | Specifies the candidate wordlist |

## 6.2 Example Wordlist

Create a file named:

```text
subdomains.txt
```

Example contents:

```text
www
mail
admin
api
dev
staging
test
portal
support
vpn
```

Save the file and use it in the command.

## 6.3 Example Output

The following is illustrative output:

```text
===============================================================
Gobuster
===============================================================

[+] Mode: dns
[+] Domain: example.com
[+] Wordlist: subdomains.txt
[+] Threads: 10

===============================================================

Found: www.example.com
Found: mail.example.com
Found: api.example.com
Found: dev.example.com

===============================================================
Finished
```

The actual results depend on the target domain, DNS configuration, and wordlist.

---

# 7. Understanding DNS Records

DNS contains several record types.

Understanding them helps interpret DNS enumeration findings.

## 7.1 A Record

An A record maps a hostname to an IPv4 address.

Example:

```text
api.example.com → 192.0.2.10
```

## 7.2 AAAA Record

An AAAA record maps a hostname to an IPv6 address.

Example:

```text
api.example.com → 2001:db8::10
```

## 7.3 CNAME Record

A CNAME record creates an alias pointing to another domain name.

Example:

```text
shop.example.com → shops.example.net
```

## 7.4 MX Record

An MX record identifies mail servers responsible for receiving email for a domain.

Example:

```text
example.com → mail.example.com
```

## 7.5 NS Record

An NS record identifies authoritative name servers for a DNS zone.

Example:

```text
example.com → ns1.example.net
```

## 7.6 TXT Record

A TXT record stores text information associated with a domain.

It is commonly used for:

- Domain ownership verification.
- SPF email policies.
- DKIM information.
- DMARC policies.
- Service verification.

## 7.7 Record Comparison

| Record | Purpose |
|---|---|
| A | IPv4 address |
| AAAA | IPv6 address |
| CNAME | Alias to another hostname |
| MX | Mail exchange |
| NS | Authoritative name server |
| TXT | Text-based DNS information |

**Important:** Gobuster DNS Mode is primarily designed for subdomain discovery. It is not a complete DNS record auditing tool.

Use dedicated DNS utilities when you need detailed record analysis.

---

# 8. DNS Wordlists

The quality of DNS enumeration depends heavily on the wordlist.

A wordlist contains possible subdomain labels.

## 8.1 Small Wordlists

Useful for quick initial discovery.

Example:

```text
www
mail
api
admin
dev
test
```

## 8.2 Medium Wordlists

Contain more common infrastructure and application names.

Example:

```text
portal
dashboard
staging
support
vpn
remote
git
monitor
```

## 8.3 Large Wordlists

Contain extensive candidate collections.

They may discover additional names but can significantly increase DNS query volume and scan duration.

## 8.4 SecLists

A commonly used security wordlist collection is:

[SecLists — Discovery/DNS](https://github.com/danielmiessler/SecLists/tree/master/Discovery/DNS)

Example Linux or WSL path:

```bash
/usr/share/seclists/Discovery/DNS/
```

The actual installation path may differ.

Check whether a candidate file exists:

```bash
ls /usr/share/seclists/Discovery/DNS/
```

## 8.5 Wordlist Selection Strategy

Use a progressive approach:

1. Start with a small list.
2. Review the discoveries.
3. Select a broader list if needed.
4. Avoid unnecessary duplicate scans.
5. Save the exact wordlist name in your report.

A larger wordlist does not guarantee more meaningful findings.

---

# 9. Threads and Timeouts

Gobuster supports concurrent DNS lookups.

## 9.1 Thread Count

Use `-t` to control the number of workers.

Example:

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  -t 5
```

A higher number of threads can increase throughput, but it may also increase DNS traffic and trigger resolver limitations.

## 9.2 DNS Timeout

Use `--timeout` to control how long Gobuster waits for DNS resolution.

Example:

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --timeout 2s
```

The documented default in the current DNS command implementation is one second.

## 9.3 Delay

Use `--delay` to introduce a delay between requests handled by each worker.

Example:

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  -t 5 \
  --delay 200ms
```

## 9.4 Practical Configuration

For a controlled lab:

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  -t 5 \
  --timeout 2s \
  -o dns-results.txt
```

Adjust settings according to the authorized testing environment.

---

# 10. Wildcard DNS Detection

Wildcard DNS is one of the most important concepts in DNS enumeration.

## 10.1 What Is Wildcard DNS?

A wildcard DNS record allows otherwise undefined subdomains to resolve to a configured destination.

For example, a domain may resolve arbitrary names:

```text
random123.example.com
test456.example.com
unknown789.example.com
```

All three names might resolve to the same IP address.

This can create misleading enumeration results.

## 10.2 Why Wildcard DNS Matters

Imagine a wordlist containing:

```text
admin
api
dev
mail
random
```

If every generated subdomain resolves because of wildcard DNS, the results may look like:

```text
Found: admin.example.com
Found: api.example.com
Found: dev.example.com
Found: mail.example.com
Found: random.example.com
```

Not every result necessarily represents a separately configured service.

## 10.3 Gobuster Wildcard Detection

Gobuster performs wildcard DNS checks.

If wildcard behavior is detected, Gobuster may stop and report an error instead of continuing with potentially misleading results.

## 10.4 The `--wildcard` Option

To force processing when wildcard DNS is detected:

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --wildcard
```

The short form is:

```bash
-wc
```

This option allows the enumeration to continue.

**Important:** Enabling `--wildcard` does not eliminate wildcard-related false positives. Results still require validation.

---

# 11. DNS Resolution and Validation

A discovered DNS name should be investigated before drawing conclusions.

## 11.1 Verify with nslookup

```bash
nslookup api.example.com
```

This performs a DNS lookup using the configured resolver.

## 11.2 Verify with dig

On Linux or WSL:

```bash
dig api.example.com
```

Request a specific record type:

```bash
dig api.example.com A
```

```bash
dig api.example.com AAAA
```

```bash
dig api.example.com CNAME
```

## 11.3 Verify with host

```bash
host api.example.com
```

## 11.4 Compare Results

Suppose Gobuster discovers:

```text
api.example.com
dev.example.com
admin.example.com
```

You can verify them individually:

```bash
dig api.example.com
dig dev.example.com
dig admin.example.com
```

Compare:

- DNS response status.
- Returned records.
- IP addresses.
- CNAME targets.
- Whether multiple names resolve to the same destination.

## 11.5 DNS Resolution Does Not Prove HTTP Availability

A hostname can resolve successfully while:

- Port 80 is closed.
- Port 443 is closed.
- No website is configured.
- The service is internal.
- The service requires a specific hostname or application configuration.

DNS discovery and web service discovery are separate steps.

---

# 12. DNS Mode vs. Directory Mode

Both modes use wordlists, but they investigate different resources.

| Feature | DNS Mode | Directory Mode |
|---|---|---|
| Main purpose | Subdomain discovery | Directory and file discovery |
| Target | Domain | HTTP/HTTPS URL |
| Wordlist entries | Subdomain labels | Paths and filenames |
| Main protocol | DNS | HTTP/HTTPS |
| Example | `api.example.com` | `/admin/` |
| Typical result | Resolved hostname | HTTP response |

## 12.1 DNS Mode Example

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt
```

## 12.2 Directory Mode Example

```bash
gobuster dir \
  -u https://example.com \
  -w directories.txt
```

DNS Mode discovers names.

Directory Mode discovers paths within a web application.

---

# 13. DNS Mode vs. VHost Mode

DNS Mode and VHost Mode are related but fundamentally different.

## 13.1 DNS Mode

DNS Mode tests whether candidate subdomains resolve through DNS.

Example:

```text
api.example.com
dev.example.com
mail.example.com
```

## 13.2 VHost Mode

VHost Mode tests candidate hostnames against a web server by sending HTTP requests with different Host values.

A hostname may be configured on a web server even if it does not have a separately discoverable public DNS record.

## 13.3 Comparison

| Feature | DNS Mode | VHost Mode |
|---|---|---|
| Main purpose | Discover DNS subdomains | Discover HTTP virtual hosts |
| Protocol | DNS | HTTP/HTTPS |
| Uses DNS resolution | Yes | Not as its primary discovery mechanism |
| Uses Host header testing | No | Yes |
| Requires HTTP URL | No | Yes |
| Typical output | Resolved domain names | Candidate virtual hosts |

Do not treat DNS discovery and virtual-host discovery as interchangeable techniques.

---

# 14. Practical Examples

Perform these examples only against domains and infrastructure you own or are explicitly authorized to assess.

## Example 1 — Basic DNS Enumeration

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt
```

**Objective:** Discover candidate subdomains using a wordlist.

## Example 2 — Increase Thread Count

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  -t 10
```

**Objective:** Observe how concurrency affects enumeration performance.

## Example 3 — Custom DNS Resolver

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --resolver 1.1.1.1
```

**Objective:** Perform DNS resolution using a selected resolver.

Use only resolvers you are permitted to query.

## Example 4 — CNAME Checking

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  -c
```

**Objective:** Also check CNAME records for discovered names.

The current long option is `--check-cname`.

## Example 5 — Output to File

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  -o dns-results.txt
```

**Objective:** Save the enumeration results.

## Example 6 — Wildcard DNS Handling

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --wildcard
```

**Objective:** Continue processing even when wildcard DNS has been detected.

Remember that this does not remove false positives.

---

# 15. Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Base domain cannot be validated | DNS resolution problem | Verify the target domain independently |
| No subdomains discovered | Unsuitable wordlist | Use a relevant DNS wordlist |
| Wildcard DNS detected | Wildcard record configuration | Validate results carefully |
| DNS timeouts | Resolver latency or network issues | Review timeout and resolver settings |
| Custom resolver fails | Incorrect resolver address or unsupported environment | Verify the resolver configuration |
| Too many results | Wildcard behavior | Compare random names and DNS answers |
| Different IP addresses | Load balancing or DNS rotation | Repeat lookups and record variations |
| No CNAME information | No CNAME record or unavailable data | Verify with `dig` |

## 15.1 Windows Consideration

The current Gobuster DNS implementation does not support specifying a custom resolver on Windows.

The source code explicitly checks this condition.

If you need the `--resolver` option, use a supported Linux environment such as WSL.

Normal DNS enumeration can still use the system's configured DNS resolution.

---

# 16. Practical Exercises

Complete these exercises in a controlled lab or on infrastructure you own.

## Exercise 1 — Understand DNS Mode

Answer the following:

1. What is DNS?
2. What is a subdomain?
3. Why does Gobuster use a wordlist?
4. How is DNS Mode different from Directory Mode?

## Exercise 2 — Create a DNS Wordlist

Create:

```text
subdomains.txt
```

Add these entries:

```text
www
mail
admin
api
dev
staging
test
portal
support
```

Tasks:

1. Save the file.
2. Inspect its contents.
3. Use it with Gobuster DNS Mode.
4. Record the results.

## Exercise 3 — Basic Enumeration

Run:

```bash
gobuster dns \
  -do YOUR_AUTHORIZED_DOMAIN \
  -w subdomains.txt \
  -t 5
```

Tasks:

1. Identify discovered names.
2. Record the scan duration.
3. Save the output.
4. Explain the result.

## Exercise 4 — DNS Record Validation

Select one discovered hostname.

Run:

```bash
dig hostname.example.com
```

Then:

```bash
nslookup hostname.example.com
```

Compare the results.

## Exercise 5 — Wildcard DNS Investigation

In a domain you control:

1. Test a known hostname.
2. Test a random, unlikely hostname.
3. Compare DNS responses.
4. Determine whether wildcard behavior is present.
5. Explain how it affects Gobuster results.

## Exercise 6 — DNS Enumeration Report

Create a report containing:

```text
Target Domain:
Wordlist:
Gobuster Version:
Thread Count:
Resolver:
Wildcard Detection:
Discovered Names:
DNS Records:
Validation Results:
Conclusion:
```

Do not include confidential infrastructure details in public reports.

---

# 17. Knowledge Check

**Question 1:** What is the primary purpose of Gobuster DNS Mode?

A) Discover web directories  
B) Discover potential DNS subdomains  
C) Scan open TCP ports  
D) Enumerate HTTP headers

**Question 2:** Which option specifies the target domain?

A) `-u`  
B) `-do`  
C) `-x`  
D) `-H`

**Question 3:** What does an A record contain?

A) An IPv4 address  
B) An IPv6 address  
C) A mail server  
D) A text policy

**Question 4:** What does a CNAME record represent?

A) A directory  
B) An alias to another hostname  
C) A TCP connection  
D) An HTTP response

**Question 5:** What is wildcard DNS?

A) A DNS configuration that can resolve arbitrary subdomain names  
B) A directory scanning technique  
C) A type of HTTP authentication  
D) A wordlist format

**Question 6:** What does `--wildcard` do in Gobuster DNS Mode?

A) Disables DNS resolution  
B) Forces processing to continue when wildcard DNS is detected  
C) Changes the target domain  
D) Enables Directory Mode

**Question 7:** Which option checks CNAME records?

A) `-c`  
B) `-t`  
C) `-o`  
D) `-nf`

**Question 8:** Does a successfully resolved subdomain guarantee that a website is running?

A) Yes  
B) No

**Question 9:** What is the primary difference between DNS Mode and VHost Mode?

A) They are identical  
B) DNS Mode tests DNS names, while VHost Mode tests HTTP virtual hosts  
C) VHost Mode only uses UDP  
D) DNS Mode scans HTTP directories

---

# 18. Summary

In this lesson, we introduced Gobuster DNS Mode and the fundamentals of subdomain enumeration.

We covered:

- DNS fundamentals.
- Domain and subdomain structure.
- DNS enumeration workflow.
- Gobuster DNS Mode syntax.
- DNS-specific flags.
- DNS record types.
- Wordlist selection.
- Threads and timeouts.
- Wildcard DNS detection.
- DNS result validation.
- DNS Mode vs. Directory Mode.
- DNS Mode vs. VHost Mode.
- Practical exercises and troubleshooting.

The most important concept is that DNS Mode discovers candidate hostnames through DNS resolution.

A discovered hostname is not automatically a confirmed website or an accessible service.

Always validate findings before drawing conclusions.

---

# 19. Final Key Takeaways

✓ Gobuster DNS Mode discovers potential subdomains.

✓ DNS translates domain names into network information.

✓ Subdomains can represent different services and environments.

✓ `-do` specifies the target domain.

✓ `-w` specifies the candidate wordlist.

✓ `-c` enables CNAME checking.

✓ `--resolver` selects a custom DNS resolver.

✓ `--timeout` controls DNS lookup timeout.

✓ `--wildcard` allows processing to continue when wildcard DNS is detected.

✓ Wildcard DNS can create false positives.

✓ DNS resolution does not prove HTTP availability.

✓ DNS Mode and VHost Mode are different techniques.

✓ Validate discoveries using dedicated DNS utilities.

---

# 20. What's Next?

In the next lesson, we will explore **Subdomain Enumeration** in greater detail.

You will learn how to build effective subdomain wordlists, organize discovery results, investigate naming conventions, and develop a structured subdomain enumeration workflow.

**Next Lesson:** `15_Subdomain_Enumeration.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster DNS Mode Source Code](https://github.com/OJ/gobuster/blob/master/cli/dns/dns.go)
- [Gobuster DNS Implementation](https://github.com/OJ/gobuster/tree/master/gobusterdns)
- [Gobuster Releases](https://github.com/OJ/gobuster/releases)
- [SecLists — DNS Wordlists](https://github.com/danielmiessler/SecLists/tree/master/Discovery/DNS)
- [Google Public DNS Documentation](https://developers.google.com/speed/public-dns)
- [Cloudflare DNS Documentation](https://developers.cloudflare.com/dns/)
- [RFC 1034 — Domain Names: Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034)
- [RFC 1035 — Domain Names: Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

