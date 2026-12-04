

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 18 — IP and CNAME Resolution

---

## Course Information

**Course Number:** 18

**Module:** Part 03 — DNS and VHost  
**Difficulty:** Intermediate  
**Estimated Reading Time:** 35–40 minutes  
**Prerequisites:** DNS Fundamentals, DNS Mode, Subdomain Enumeration, DNS Wildcard Detection, Custom DNS Resolvers  
**Tool:** Gobuster  
**Category:** DNS Records and Host Resolution

---

# Table of Contents

1. Introduction to IP and CNAME Resolution
2. Understanding DNS Records
3. IPv4 and A Records
4. IPv6 and AAAA Records
5. Understanding CNAME Records
6. How DNS Resolution Works
7. DNS Resolution with Gobuster
8. Inspecting DNS Records with dig
9. Inspecting DNS Records with nslookup
10. Understanding CNAME Chains
11. DNS Resolution and Shared Infrastructure
12. DNS Resolution and Wildcard Records
13. IP Address Relationships
14. Common DNS Resolution Problems
15. Professional Analysis Workflow
16. Practical Examples
17. Practical Exercises
18. Knowledge Check
19. Summary
20. Final Key Takeaways
21. What's Next?

---

# 1. Introduction to IP and CNAME Resolution

DNS translates domain names into information that computers can use to communicate with network services.

For example:

```text
example.com
```

may resolve to an IPv4 address:

```text
192.0.2.10
```

A hostname may also point to another hostname through a CNAME record.

Example:

```text
shop.example.com
    |
    v
shops.example.net
```

Understanding these relationships is important during DNS enumeration.

## 1.1 Why IP Resolution Matters

IP resolution helps security professionals:

- Identify addresses associated with discovered hostnames.
- Understand how services are hosted.
- Compare DNS responses.
- Identify shared infrastructure.
- Investigate DNS relationships.
- Validate discovered subdomains.

## 1.2 Why CNAME Resolution Matters

CNAME records can reveal that a hostname is an alias for another hostname.

This may provide information about:

- Hosting providers.
- Cloud platforms.
- CDN infrastructure.
- External services.
- DNS dependencies.

## 1.3 Learning Objectives

By the end of this lesson, you should be able to:

- Explain A and AAAA records.
- Explain CNAME records.
- Resolve hostnames to IP addresses.
- Inspect DNS records using command-line tools.
- Understand CNAME chains.
- Interpret shared IP addresses.
- Validate Gobuster DNS discoveries.
- Document DNS relationships.

---

# 2. Understanding DNS Records

DNS supports multiple record types.

Each record type provides different information about a domain.

Common examples:

| Record | Purpose |
|---|---|
| A | Maps a hostname to an IPv4 address |
| AAAA | Maps a hostname to an IPv6 address |
| CNAME | Defines an alias to another hostname |
| MX | Identifies mail exchange servers |
| NS | Identifies authoritative name servers |
| TXT | Stores text-based DNS information |
| SOA | Contains authoritative zone information |

Gobuster DNS Mode focuses on discovering and resolving candidate hostnames. It is not a complete DNS record enumeration platform.

Other tools such as `dig` are useful when you need to inspect individual DNS record types.

---

# 3. IPv4 and A Records

An A record maps a hostname to an IPv4 address.

Example:

```text
api.example.com A 192.0.2.20
```

This means that `api.example.com` has an A record containing the IPv4 address `192.0.2.20`.

## 3.1 IPv4 Address Structure

An IPv4 address contains four decimal octets.

Example:

```text
192.0.2.20
```

Each octet ranges from 0 to 255.

IPv4 addresses are commonly used by web servers, network devices, and other internet services.

## 3.2 Query an A Record

Using `dig`:

```bash
dig api.example.com A
```

Using `nslookup`:

```bash
nslookup -type=A api.example.com
```

Using `host`:

```bash
host -t A api.example.com
```

## 3.3 Example DNS Response

Illustrative response:

```text
api.example.com. 300 IN A 192.0.2.20
```

Interpretation:

| Field | Meaning |
|---|---|
| api.example.com | Queried hostname |
| 300 | TTL in seconds |
| IN | Internet DNS class |
| A | Record type |
| 192.0.2.20 | IPv4 address |

## 3.4 Multiple A Records

A hostname may have multiple IPv4 addresses.

Example:

```text
api.example.com A 192.0.2.20
api.example.com A 192.0.2.21
```

This may be used for load balancing or other infrastructure configurations.

Do not assume that multiple addresses represent separate applications.

---

# 4. IPv6 and AAAA Records

An AAAA record maps a hostname to an IPv6 address.

Example:

```text
api.example.com AAAA 2001:db8::20
```

IPv6 uses 128-bit addresses.

## 4.1 Query an AAAA Record

```bash
dig api.example.com AAAA
```

Using `nslookup`:

```bash
nslookup -type=AAAA api.example.com
```

Using `host`:

```bash
host -t AAAA api.example.com
```

## 4.2 Example Response

```text
api.example.com. 300 IN AAAA 2001:db8::20
```

Interpretation:

- Hostname: `api.example.com`
- Record type: `AAAA`
- IPv6 address: `2001:db8::20`
- TTL: 300 seconds

## 4.3 Why IPv6 Matters

An organization may expose services over both IPv4 and IPv6.

If an assessment examines only A records, it may miss IPv6-related infrastructure.

During a DNS investigation, consider checking both:

```bash
dig hostname.example.com A
dig hostname.example.com AAAA
```

---

# 5. Understanding CNAME Records

CNAME stands for Canonical Name.

A CNAME record creates an alias from one hostname to another hostname.

Example:

```text
shop.example.com CNAME shops.example.net
```

This means `shop.example.com` is an alias for `shops.example.net`.

## 5.1 CNAME Structure

```text
shop.example.com
        |
        | CNAME
        v
shops.example.net
        |
        | A
        v
192.0.2.50
```

The final IPv4 address is obtained by resolving the target hostname.

## 5.2 Query a CNAME Record

```bash
dig shop.example.com CNAME
```

Using `nslookup`:

```bash
nslookup -type=CNAME shop.example.com
```

Using `host`:

```bash
host -t CNAME shop.example.com
```

## 5.3 Important Difference

A CNAME points to another hostname, not directly to an IP address.

Compare:

```text
A:
api.example.com → 192.0.2.20
```

```text
CNAME:
shop.example.com → shops.example.net
```

The CNAME target can then have its own A or AAAA records.

## 5.4 CNAME Restrictions

A conventional CNAME record cannot coexist with other ordinary data records at the same owner name.

For example, a hostname configured with a CNAME generally cannot also have an ordinary A record at that same name.

Some DNS providers offer special alias mechanisms, but these are not identical to standard CNAME records.

---

# 6. How DNS Resolution Works

Consider:

```text
shop.example.com
```

Suppose its DNS configuration contains:

```text
shop.example.com CNAME shops.example.net
shops.example.net A 192.0.2.50
```

The simplified resolution process is:

1. Query `shop.example.com`.
2. Receive a CNAME response.
3. Identify `shops.example.net`.
4. Resolve `shops.example.net`.
5. Obtain its A record.
6. Return the resulting IPv4 address.

## 6.1 Resolution Flow

<CodeBlock language="mermaid" editable>
flowchart TD
    A["Query shop.example.com"] --> B{"CNAME Record?"}
    B -->|Yes| C["Resolve CNAME Target"]
    B -->|No| D["Inspect Direct DNS Records"]
    C --> E{"A or AAAA Record Found?"}
    E -->|Yes| F["Obtain IP Address"]
    E -->|No| G["Continue DNS Resolution or Fail"]
    D --> F
    F --> H["Analyze DNS Relationship"]
</CodeBlock>

This is a simplified representation. Real DNS resolution may involve caching, additional records, and multiple resolver queries.

---

# 7. DNS Resolution with Gobuster

Gobuster DNS Mode discovers candidate hostnames using a wordlist.

Basic syntax:

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt
```

Gobuster attempts to resolve the generated candidate names.

## 7.1 Enable CNAME Checking

Gobuster DNS Mode provides the `-c` option:

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  -c
```

The option enables CNAME checking.

## 7.2 Save Results

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  -c \
  -o dns-results.txt
```

## 7.3 Important Limitation

Gobuster's DNS Mode is designed for hostname discovery and resolution.

Do not assume that it performs a complete DNS record inventory for every discovered hostname.

For detailed record analysis, use tools such as:

```bash
dig
nslookup
host
```

---

# 8. Inspecting DNS Records with dig

`dig` is a command-line DNS lookup utility.

It is particularly useful for inspecting specific record types.

## 8.1 Query A Records

```bash
dig api.example.com A
```

## 8.2 Query AAAA Records

```bash
dig api.example.com AAAA
```

## 8.3 Query CNAME Records

```bash
dig shop.example.com CNAME
```

## 8.4 Query Multiple Record Types

Run separate queries:

```bash
dig shop.example.com A
dig shop.example.com AAAA
dig shop.example.com CNAME
```

## 8.5 Short Output

Use `+short` to display a compact response.

```bash
dig api.example.com A +short
```

Example:

```text
192.0.2.20
```

For CNAME:

```bash
dig shop.example.com CNAME +short
```

Example:

```text
shops.example.net.
```

## 8.6 Trace DNS Resolution

```bash
dig +trace example.com
```

This displays the DNS delegation and resolution path.

It is useful for understanding how DNS information is obtained from the DNS hierarchy.

---

# 9. Inspecting DNS Records with nslookup

`nslookup` is another command-line DNS lookup utility.

It is available on Windows and commonly available on Linux systems.

## 9.1 Query A Records

```bash
nslookup -type=A api.example.com
```

## 9.2 Query AAAA Records

```bash
nslookup -type=AAAA api.example.com
```

## 9.3 Query CNAME Records

```bash
nslookup -type=CNAME shop.example.com
```

## 9.4 Specify a DNS Server

```bash
nslookup api.example.com 1.1.1.1
```

This sends the query to the specified DNS server.

## 9.5 Compare with dig

Both tools can inspect DNS records.

However:

- `dig` provides detailed DNS response information.
- `nslookup` provides a simpler interface.
- Both can be useful for independent validation.

---

# 10. Understanding CNAME Chains

A CNAME chain occurs when one hostname points to another hostname that itself points to another hostname.

Example:

```text
shop.example.com
        |
        v
shops.example.net
        |
        v
platform.example.org
        |
        v
192.0.2.50
```

## 10.1 Why CNAME Chains Matter

They can reveal:

- External service dependencies.
- Hosting relationships.
- CDN infrastructure.
- Third-party platforms.
- DNS configuration complexity.

## 10.2 Inspect a CNAME Chain

Start with:

```bash
dig shop.example.com CNAME +short
```

Then inspect the returned target:

```bash
dig shops.example.net CNAME +short
```

Continue until you reach a hostname with an address record or another relevant DNS response.

## 10.3 Identify the Final IP Address

```bash
dig platform.example.org A +short
```

You can also check IPv6:

```bash
dig platform.example.org AAAA +short
```

## 10.4 Avoid Unsupported Conclusions

A CNAME pointing to an external provider does not automatically indicate:

- A vulnerable application.
- A misconfigured cloud service.
- A dangling DNS record.
- An exploitable takeover condition.

Further evidence is necessary before making security conclusions.

---

# 11. DNS Resolution and Shared Infrastructure

Multiple hostnames may resolve to the same IP address.

Example:

```text
www.example.com  → 192.0.2.20
api.example.com  → 192.0.2.20
shop.example.com → 192.0.2.20
```

This may happen because of:

- Reverse proxies.
- Shared hosting.
- CDN infrastructure.
- Virtual hosting.
- Load balancing.

## 11.1 Shared IP Does Not Mean Same Application

Different hostnames can share an IP while serving completely different applications.

The HTTP `Host` header may determine which application responds.

Example:

```http
GET / HTTP/1.1
Host: www.example.com
```

Compared with:

```http
GET / HTTP/1.1
Host: api.example.com
```

The server may return different responses.

This is one reason DNS enumeration and VHost enumeration are related but distinct techniques.

## 11.2 Document Shared Addresses

| Hostname | IPv4 Address | Observation |
|---|---|---|
| www.example.com | 192.0.2.20 | Shared address |
| api.example.com | 192.0.2.20 | Shared address |
| shop.example.com | 192.0.2.20 | Shared address |

The addresses are illustrative.

---

# 12. DNS Resolution and Wildcard Records

Wildcard DNS may affect IP and CNAME analysis.

Example:

```text
*.example.com A 192.0.2.20
```

Random hostnames may receive the same address.

This can make it difficult to distinguish explicitly configured hostnames from wildcard-derived answers.

## 12.1 Compare Known and Random Names

```bash
dig www.example.com A +short
dig random-12345.example.com A +short
```

## 12.2 Compare CNAME Responses

```bash
dig www.example.com CNAME +short
dig random-12345.example.com CNAME +short
```

## 12.3 Important Consideration

A matching IP address does not prove wildcard DNS.

A matching CNAME target does not independently prove wildcard DNS either.

Combine observations with other DNS evidence before reaching a conclusion.

---

# 13. IP Address Relationships

IP addresses provide useful infrastructure context.

## 13.1 One Hostname, Multiple IP Addresses

```text
api.example.com
    ├── 192.0.2.20
    └── 192.0.2.21
```

Possible explanations:

- Load balancing.
- Multiple application servers.
- DNS rotation.
- High availability.

## 13.2 Multiple Hostnames, One IP Address

```text
www.example.com  ─┐
api.example.com  ─┼── 192.0.2.20
shop.example.com ─┘
```

Possible explanations:

- Reverse proxy.
- Virtual hosting.
- Shared hosting.
- CDN.

## 13.3 One Hostname, CNAME and IP

```text
shop.example.com
        |
        v
shops.example.net
        |
        v
192.0.2.50
```

This shows an alias relationship followed by address resolution.

## 13.4 Keep DNS and Network Evidence Separate

A DNS record identifies a name-to-address relationship.

It does not prove:

- The address is reachable.
- A particular port is open.
- A web server is available.
- The application is vulnerable.

These require separate validation.

---

# 14. Common DNS Resolution Problems

## 14.1 No A Record

A hostname may not have an A record.

It may have:

- An AAAA record.
- A CNAME record.
- Another relevant DNS record.
- No usable address record.

Check other record types before concluding that the hostname does not resolve.

## 14.2 CNAME Query Returns No Answer

Possible explanations:

- The hostname has a direct A record.
- The hostname has an AAAA record.
- No CNAME record exists.
- The resolver returned a negative response.

A missing CNAME response does not automatically mean DNS resolution failed.

## 14.3 Different IP Addresses

Possible explanations:

- Load balancing.
- Geographic DNS.
- DNS caching.
- Multiple records.
- CDN infrastructure.

Record the resolver and timestamp when comparing answers.

## 14.4 CNAME Chain Does Not Resolve

Possible causes:

- Target hostname does not resolve.
- DNS configuration is incomplete.
- Resolver cannot reach the necessary DNS infrastructure.
- A record has been removed or changed.

Inspect each link independently.

---

# 15. Professional Analysis Workflow

Use this workflow when investigating discovered subdomains.

## Phase 1 — Collect Candidate Hostnames

Run:

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  -c \
  -o discovered-hostnames.txt
```

## Phase 2 — Inspect A Records

```bash
dig api.example.com A
```

## Phase 3 — Inspect AAAA Records

```bash
dig api.example.com AAAA
```

## Phase 4 — Inspect CNAME Records

```bash
dig api.example.com CNAME
```

## Phase 5 — Follow CNAME Targets

If a CNAME exists:

```bash
dig cname-target.example.net A
```

## Phase 6 — Compare IP Relationships

Group hostnames by returned IP address.

## Phase 7 — Check Wildcard Behavior

Compare known hostnames with random candidates.

## Phase 8 — Prepare a DNS Relationship Report

Record:

- Original hostname.
- DNS record type.
- Returned value.
- CNAME target.
- Final IP address.
- TTL.
- Resolver.
- Validation status.

---

# 16. Practical Examples

All examples use documentation-only domains and IP addresses. Perform testing only against infrastructure you own or are explicitly authorized to assess.

## Example 1 — Query an IPv4 Address

```bash
dig api.example.com A +short
```

**Objective:** Obtain the IPv4 address associated with a hostname.

## Example 2 — Query an IPv6 Address

```bash
dig api.example.com AAAA +short
```

**Objective:** Check for IPv6 resolution.

## Example 3 — Inspect a CNAME

```bash
dig shop.example.com CNAME +short
```

**Objective:** Identify the alias target.

## Example 4 — Follow a CNAME Chain

```bash
dig shop.example.com CNAME +short
dig shops.example.net CNAME +short
dig platform.example.org A +short
```

**Objective:** Understand how a hostname connects to its final address.

## Example 5 — Compare Resolvers

```bash
dig @1.1.1.1 api.example.com A +short
dig @8.8.8.8 api.example.com A +short
```

**Objective:** Compare responses from two DNS resolvers.

## Example 6 — Combine Gobuster and DNS Validation

First, discover candidate hostnames:

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  -c \
  -o discovered.txt
```

Then independently inspect selected results:

```bash
dig api.example.com A
dig api.example.com AAAA
dig api.example.com CNAME
```

**Objective:** Separate hostname discovery from detailed DNS record analysis.

---

# 17. Practical Exercises

## Exercise 1 — Understand A and AAAA

Explain the difference between:

```text
A     → IPv4
AAAA  → IPv6
```

Give one example of each.

## Exercise 2 — Inspect DNS Records

Run:

```bash
dig example.com A
dig example.com AAAA
dig example.com CNAME
```

Record the response from each query.

Explain why different record types may return different results.

## Exercise 3 — CNAME Investigation

Using a domain you control:

1. Find a hostname with a CNAME record.
2. Identify its target.
3. Query the target.
4. Identify its A and AAAA records.
5. Draw the relationship.

## Exercise 4 — Shared IP Analysis

Find two authorized hostnames that resolve to the same IP address.

Explain possible reasons for the shared address.

Do not assume they host the same application.

## Exercise 5 — Gobuster Validation

Run:

```bash
gobuster dns \
  -do YOUR_AUTHORIZED_DOMAIN \
  -w subdomains.txt \
  -c \
  -o results.txt
```

Select discovered names and validate their A, AAAA, and CNAME records independently.

## Exercise 6 — Create a DNS Relationship Report

Use this structure:

```text
Assessment:
Target Domain:
Authorization:
Gobuster Version:
Wordlist:

Discovered Hostname:
A Record:
AAAA Record:
CNAME Record:
CNAME Target:
Final IP Address:
TTL:
Resolver:

Shared Infrastructure:
Wildcard DNS Observations:
Validation:

Conclusion:
```

---

# 18. Knowledge Check

**Question 1:** What does an A record provide?

A) IPv4 address  
B) IPv6 address  
C) Mail server information  
D) Text information

**Question 2:** What does an AAAA record provide?

A) IPv4 address  
B) IPv6 address  
C) CNAME target  
D) Name server information

**Question 3:** What does a CNAME record represent?

A) An alias to another hostname  
B) An IPv4 address  
C) A TCP connection  
D) An HTTP response

**Question 4:** Which command queries an A record?

A) `dig api.example.com A`  
B) `dig api.example.com MX`  
C) `curl api.example.com A`  
D) `gobuster dir -A`

**Question 5:** What does `+short` do in dig?

A) Displays a compact response  
B) Changes the DNS server  
C) Disables DNS caching  
D) Forces TCP

**Question 6:** Can multiple hostnames resolve to the same IP address?

A) Yes  
B) No

**Question 7:** Does a shared IP prove that two hostnames serve the same application?

A) Yes  
B) No

**Question 8:** What can a CNAME chain reveal?

A) Hostname alias relationships  
B) Password hashes  
C) Open TCP ports  
D) HTTP status codes

**Question 9:** Does Gobuster DNS Mode perform a complete DNS record inventory?

A) Yes  
B) No

**Question 10:** What should you do after discovering a hostname?

A) Assume it is vulnerable  
B) Validate its DNS records independently  
C) Ignore its DNS information  
D) Assume its IP is unique

---

# 19. Summary

In this lesson, we explored IP and CNAME resolution.

We covered:

- DNS record fundamentals.
- IPv4 and A records.
- IPv6 and AAAA records.
- CNAME records.
- DNS resolution flow.
- Gobuster DNS Mode.
- DNS inspection with dig.
- DNS inspection with nslookup.
- CNAME chains.
- Shared infrastructure.
- Wildcard DNS considerations.
- IP address relationships.
- Professional DNS analysis.

The key principle is that DNS relationships provide infrastructure information, but they do not independently prove service availability or security vulnerabilities.

---

# 20. Final Key Takeaways

✓ A records map hostnames to IPv4 addresses.

✓ AAAA records map hostnames to IPv6 addresses.

✓ CNAME records create aliases to other hostnames.

✓ CNAME chains can reveal infrastructure relationships.

✓ `dig` and `nslookup` help validate DNS information.

✓ Gobuster DNS Mode focuses on hostname discovery and resolution.

✓ Multiple hostnames can share an IP address.

✓ One hostname can resolve to multiple IP addresses.

✓ DNS resolution does not prove that a service is reachable.

✓ Always validate DNS findings independently.

---

# 21. What's Next?

In the next lesson, we will study **VHost Mode**.

You will learn how virtual hosting works, how web servers use the HTTP Host header, and how Gobuster can discover virtual hosts associated with a target server.

**Next Lesson:** `19_VHost_Mode.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster DNS Mode Source Code](https://github.com/OJ/gobuster/blob/master/cli/dns/dns.go)
- [RFC 1035 — Domain Names Implementation](https://www.rfc-editor.org/rfc/rfc1035)
- [RFC 3596 — DNS Extensions to Support IP Version 6](https://www.rfc-editor.org/rfc/rfc3596)
- [RFC 1034 — Domain Names](https://www.rfc-editor.org/rfc/rfc1034)
- [RFC 2181 — Clarifications to the DNS Specification](https://www.rfc-editor.org/rfc/rfc2181)
- [ISC BIND 9 Documentation](https://bind9.readthedocs.io/)
- [Google Public DNS Documentation](https://developers.google.com/speed/public-dns)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

