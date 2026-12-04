

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 12 — DNS Subdomain Discovery

---

## Lab Information

**Lab Number:** 12  
**Category:** DNS Enumeration  
**Difficulty:** Intermediate  
**Estimated Duration:** 45–60 Minutes  
**Tool:** Gobuster  
**Mode:** DNS Mode  
**Lab Type:** Practical Exercise

---

# Table of Contents

1. Lab Objective
2. Understanding DNS Subdomains
3. DNS Enumeration Overview
4. Prepare the Lab Environment
5. Inspect Gobuster DNS Mode
6. Perform Your First DNS Scan
7. Wordlist-Based Subdomain Discovery
8. DNS Record Verification
9. Analyze DNS Results
10. Troubleshooting
11. Lab Tasks
12. Completion Criteria

---

# 1. Lab Objective

The objective of this lab is to understand how Gobuster discovers subdomains through DNS enumeration.

By the end of this lab, you should be able to:

- Explain the relationship between domains and subdomains.
- Understand DNS resolution.
- Identify the purpose of DNS Mode.
- Perform wordlist-based subdomain discovery.
- Configure a DNS enumeration scan.
- Verify discovered subdomains independently.
- Interpret DNS responses.
- Recognize limitations and potential false positives.

---

# 2. Understanding DNS Subdomains

A domain name identifies a location within the Domain Name System (DNS).

A subdomain is a domain that exists under another domain.

Example:

```text
example.com
```

Possible subdomains:

```text
www.example.com
mail.example.com
api.example.com
dev.example.com
admin.example.com
```

Each subdomain may serve a different purpose.

| Subdomain | Possible Purpose |
|---|---|
| `www` | Main website |
| `mail` | Mail services |
| `api` | Application API |
| `dev` | Development environment |
| `admin` | Administrative interface |
| `staging` | Pre-production environment |
| `vpn` | Remote access service |

These names are examples, not proof that the corresponding services exist.

## 2.1 What Is DNS?

DNS translates domain names into information such as IP addresses and other DNS records.

A simplified resolution process:

```text
+----------------------+
|   Client Application |
+----------+-----------+
           |
           v
+----------------------+
|     DNS Resolver     |
+----------+-----------+
           |
           v
+----------------------+
|     DNS Response     |
+----------+-----------+
           |
           v
+----------------------+
|     IP Address       |
+----------------------+
```

For example:

```text
example.com -> 192.0.2.10
```

The IP address above belongs to a documentation range and is illustrative.

---

# 3. DNS Enumeration Overview

DNS enumeration attempts to identify additional subdomains associated with a domain.

Gobuster DNS Mode uses a wordlist to generate candidate subdomain names and query DNS.

Example:

```text
Target domain: example.com

Wordlist:
www
mail
api
dev
admin
```

Candidate names:

```text
www.example.com
mail.example.com
api.example.com
dev.example.com
admin.example.com
```

Gobuster checks whether the generated names resolve through DNS.

## 3.1 DNS Enumeration vs Directory Enumeration

| Feature | Directory Mode | DNS Mode |
|---|---|---|
| Purpose | Discover web paths | Discover subdomains |
| Target | Website URL | Domain |
| Wordlist entries | Directories and files | Subdomain labels |
| Main protocol | HTTP/HTTPS | DNS |
| Example | `/admin` | `admin.example.com` |

The two modes investigate different parts of an application's infrastructure.

---

# 4. Prepare the Lab Environment

This lab uses a controlled target.

Use a domain that you own or have explicit authorization to assess.

For basic syntax verification, you can use a documentation domain:

```text
example.com
```

However, do not treat a public domain as a target for unrestricted scanning. The preferred practical exercise is a local DNS lab or an explicitly authorized training environment.

Check Gobuster:

```bash
gobuster version
```

Check DNS Mode help:

```bash
gobuster dns --help
```

Check whether the system can resolve the documentation domain:

```bash
nslookup example.com
```

Or:

```bash
dig example.com
```

If `dig` is not installed on Ubuntu or WSL:

```bash
sudo apt update
sudo apt install dnsutils
```

---

# 5. Inspect Gobuster DNS Mode

Before executing a scan, inspect the available options:

```bash
gobuster dns --help
```

Common DNS Mode options in Gobuster v3 include:

| Option | Purpose |
|---|---|
| `-d` | Target domain |
| `-w` | Wordlist |
| `-t` | Number of concurrent threads |
| `-i` | Show IP addresses |
| `-r` | Custom DNS resolver |
| `--timeout` | DNS request timeout |
| `-o` | Output file |
| `-q` | Quiet output |

Option availability and behavior may vary by version.

Always use your installed help output as the source of truth.

---

# 6. Perform Your First DNS Scan

Use an explicitly authorized domain.

The following command demonstrates the syntax with the documentation domain:

```bash
gobuster dns \
  -d example.com \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt
```

Observe the output.

Record:

- Target domain.
- Number of wordlist entries.
- Discovered names.
- Resolved IP addresses, if displayed.
- Errors or DNS resolution failures.

**Important:** A small custom wordlist may not contain any existing subdomains. An empty result does not necessarily indicate a problem with Gobuster.

---

# 7. Wordlist-Based Subdomain Discovery

Wordlist quality is important in DNS enumeration.

Create a dedicated DNS wordlist:

```bash
mkdir -p ~/Gobuster-Lab/Wordlists/dns
```

Create:

```text
academy-subdomains.txt
```

Add:

```text
www
mail
api
dev
staging
test
admin
portal
vpn
support
blog
shop
cdn
status
docs
```

Save it under:

```text
~/Gobuster-Lab/Wordlists/dns/academy-subdomains.txt
```

Inspect the entries:

```bash
cat ~/Gobuster-Lab/Wordlists/dns/academy-subdomains.txt
```

Count the entries:

```bash
wc -l ~/Gobuster-Lab/Wordlists/dns/academy-subdomains.txt
```

## 7.1 Execute the Scan

For an authorized domain:

```bash
gobuster dns \
  -d YOUR-AUTHORIZED-DOMAIN \
  -w ~/Gobuster-Lab/Wordlists/dns/academy-subdomains.txt
```

Replace `YOUR-AUTHORIZED-DOMAIN` with your approved target.

## 7.2 Increase Thread Count

Example:

```bash
gobuster dns \
  -d YOUR-AUTHORIZED-DOMAIN \
  -w ~/Gobuster-Lab/Wordlists/dns/academy-subdomains.txt \
  -t 10
```

Increasing concurrency can increase DNS query volume.

Use conservative settings and respect the assessment scope.

## 7.3 Display IP Addresses

Where supported, use:

```bash
gobuster dns \
  -d YOUR-AUTHORIZED-DOMAIN \
  -w ~/Gobuster-Lab/Wordlists/dns/academy-subdomains.txt \
  -i
```

This requests IP address information for discovered names.

---

# 8. DNS Record Verification

A Gobuster discovery should be verified independently.

## 8.1 Verify with nslookup

```bash
nslookup api.YOUR-AUTHORIZED-DOMAIN
```

Replace the example hostname with an actual discovered result.

## 8.2 Verify with dig

```bash
dig api.YOUR-AUTHORIZED-DOMAIN
```

Request a specific record type:

```bash
dig api.YOUR-AUTHORIZED-DOMAIN A
```

Check IPv6 records:

```bash
dig api.YOUR-AUTHORIZED-DOMAIN AAAA
```

Check canonical names:

```bash
dig api.YOUR-AUTHORIZED-DOMAIN CNAME
```

## 8.3 Understand Common DNS Record Types

| Record | Purpose |
|---|---|
| A | Maps a hostname to an IPv4 address |
| AAAA | Maps a hostname to an IPv6 address |
| CNAME | Maps a name to another canonical name |
| MX | Identifies mail exchange servers |
| NS | Identifies authoritative name servers |
| TXT | Stores text-based DNS information |
| SOA | Contains zone authority information |

Gobuster DNS enumeration is focused on discovering names through DNS resolution. It is not a complete DNS record assessment tool.

Use `dig` or another DNS utility when you need to investigate specific record types.

---

# 9. Analyze DNS Results

Create an assessment table.

| Discovered Hostname | DNS Result | Record Type | Verification |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

For each discovered hostname, investigate:

1. Does the hostname resolve?
2. Which IP address is returned?
3. Does it use a CNAME?
4. Does it resolve consistently?
5. Is the result within the authorized assessment scope?

## 9.1 Understand DNS Resolution Limitations

A discovered hostname does not necessarily mean that a web application is running there.

DNS resolution only confirms that DNS returned an answer.

Additional investigation may be needed to determine:

- Whether a service is available.
- Whether the hostname is associated with a web application.
- Whether the address belongs to the expected infrastructure.
- Whether the result is relevant to the assessment.

## 9.2 Wildcard DNS

Some DNS configurations return an answer for many nonexistent subdomains.

This behavior is called wildcard DNS.

For example:

```text
random-one.example.com
random-two.example.com
random-three.example.com
```

All may resolve even though the names are not individually configured as meaningful services.

This can produce misleading enumeration results.

Wildcard handling is covered in the next lab:

`13_Wildcard_DNS_Handling.md`

---

# 10. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| No subdomains found | Wordlist does not contain valid names | Review the wordlist |
| DNS resolution failure | Resolver unavailable | Check DNS connectivity |
| Timeout errors | Slow resolver or network | Verify resolver and timeout |
| Too many results | Wildcard DNS | Investigate wildcard behavior |
| Invalid domain | Incorrect target syntax | Verify the domain |
| Unknown option | Version-specific syntax | Inspect DNS Mode help |
| Different IP addresses | DNS load balancing or changing records | Repeat independent queries |

Useful commands:

```bash
gobuster version
gobuster dns --help
```

```bash
nslookup example.com
```

```bash
dig example.com
```

---

# 11. Lab Tasks

Complete these tasks independently.

## Task 1 — DNS Fundamentals

Explain:

1. What is DNS?
2. What is a subdomain?
3. What is DNS resolution?
4. What is the difference between a domain and a subdomain?

## Task 2 — Inspect DNS Mode

Run:

```bash
gobuster dns --help
```

Identify at least five DNS Mode options available in your version.

Explain their purpose.

## Task 3 — Create a DNS Wordlist

Create:

```text
academy-subdomains.txt
```

Include at least 15 subdomain labels.

Explain why you selected them.

## Task 4 — First DNS Scan

Perform a scan against an authorized target.

Record:

- Target domain.
- Wordlist.
- Thread count.
- Discovered subdomains.
- Errors.

## Task 5 — IP Address Discovery

If supported, use:

```bash
-i
```

Record the returned IP addresses.

## Task 6 — Manual DNS Verification

Choose up to three discovered names.

Verify them with:

```bash
nslookup HOSTNAME
```

And:

```bash
dig HOSTNAME
```

Compare the results.

## Task 7 — Record Analysis

Identify which DNS record types are relevant to:

- IPv4 addresses.
- IPv6 addresses.
- Canonical names.
- Mail servers.
- Name servers.

## Task 8 — Knowledge Questions

Answer:

1. What does Gobuster DNS Mode do?
2. How does a DNS wordlist work?
3. What does `-d` configure?
4. What is the purpose of `-i`?
5. Why should discovered hostnames be verified?
6. Can a DNS-resolving hostname still have no web application?
7. What is wildcard DNS?
8. Why is DNS enumeration different from directory enumeration?

---

# 12. Completion Criteria

The lab is complete when:

- [ ] DNS fundamentals are understood.
- [ ] Gobuster DNS Mode help is inspected.
- [ ] A dedicated DNS wordlist is created.
- [ ] An authorized DNS enumeration scan is performed.
- [ ] Discovered hostnames are recorded.
- [ ] IP addresses are inspected where supported.
- [ ] DNS results are verified with `dig` or `nslookup`.
- [ ] DNS record types are understood.
- [ ] Wildcard DNS behavior is recognized.
- [ ] All lab questions are answered.

**Next Lab:** `13_Wildcard_DNS_Handling.md`

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>05 — Practical Labs</em><br><br>
  Discover • Resolve • Verify • Analyze
</p>

