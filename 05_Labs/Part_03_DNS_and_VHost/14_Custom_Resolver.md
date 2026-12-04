

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 14 — Custom DNS Resolver

---

## Lab Information

**Lab Number:** 14  
**Category:** DNS Enumeration  
**Difficulty:** Intermediate  
**Estimated Duration:** 45–60 Minutes  
**Tool:** Gobuster  
**Mode:** DNS Mode  
**Lab Type:** Practical Exercise

---

# Table of Contents

1. Lab Objective
2. Understanding DNS Resolvers
3. Default Resolver vs Custom Resolver
4. Inspect the Current DNS Configuration
5. Test DNS Resolvers Manually
6. Configure Gobuster with a Custom Resolver
7. Compare Resolver Results
8. Troubleshooting
9. Lab Tasks
10. Completion Criteria

---

# 1. Lab Objective

The objective of this lab is to understand how DNS resolver selection affects subdomain enumeration.

By the end of this lab, you should be able to:

- Explain what a DNS resolver does.
- Identify the resolver currently used by your system.
- Query DNS records using a specific resolver.
- Configure Gobuster to use a custom DNS resolver.
- Compare responses from different DNS resolvers.
- Recognize resolver-related inconsistencies.
- Understand the limitations of DNS enumeration.

---

# 2. Understanding DNS Resolvers

A DNS resolver is responsible for helping clients obtain DNS information.

When an application needs to resolve a hostname, it sends a DNS query through a configured resolver.

For example:

```text
www.example.com
       |
       v
DNS Resolver
       |
       v
DNS Response
       |
       v
IP Address
```

The resolver may:

- Answer from its cache.
- Contact other DNS servers.
- Return an authoritative DNS response.
- Return an error or no answer.

## 2.1 Common DNS Resolvers

Examples of publicly available recursive DNS resolvers include:

| Provider | IPv4 Address |
|---|---|
| Google Public DNS | `8.8.8.8` |
| Cloudflare DNS | `1.1.1.1` |
| Quad9 | `9.9.9.9` |

These are examples, not mandatory choices.

An organization's internal DNS resolver may contain private DNS information that public resolvers cannot access.

## 2.2 Why Resolver Selection Matters

Different resolvers can return different results because of:

- DNS caching.
- Network policies.
- Split-horizon DNS.
- Internal DNS zones.
- Filtering policies.
- DNS propagation differences.
- Resolver availability.

For example, an internal hostname may resolve inside a company network but fail through a public DNS resolver.

---

# 3. Default Resolver vs Custom Resolver

A system normally uses the DNS resolver configured by its operating system or network.

Gobuster can use this default configuration or, where supported, a specified resolver.

| Configuration | Description |
|---|---|
| Default resolver | Uses the system's configured DNS resolution |
| Custom resolver | Sends DNS queries to a specified resolver |
| Internal resolver | Uses an organization's authorized internal DNS server |
| Public resolver | Uses a publicly available recursive DNS service |

## 3.1 Example

Suppose your system uses:

```text
192.168.1.1
```

But you want to compare results with:

```text
1.1.1.1
```

The DNS answers may differ depending on the domain and network configuration.

Do not assume that a different answer means one resolver is incorrect.

---

# 4. Inspect the Current DNS Configuration

Before configuring Gobuster, identify your current DNS setup.

## 4.1 Linux / WSL

Run:

```bash
cat /etc/resolv.conf
```

Example:

```text
nameserver 172.28.64.1
```

The listed address is an example. Your actual resolver may be different.

You can also inspect the system resolver configuration:

```bash
resolvectl status
```

This command may not be available in every WSL installation.

## 4.2 Windows

Open PowerShell:

```powershell
Get-DnsClientServerAddress
```

This displays DNS server addresses configured for network interfaces.

Alternatively:

```powershell
ipconfig /all
```

Find the DNS Servers section.

## 4.3 Record Your Configuration

Complete:

| Environment | DNS Resolver |
|---|---|
| Windows | |
| WSL Ubuntu | |

The values may differ between Windows and WSL.

---

# 5. Test DNS Resolvers Manually

Before using a custom resolver with Gobuster, verify that it can answer DNS queries.

Use a domain that you own or are authorized to assess.

## 5.1 Query the Default Resolver

```bash
dig YOUR-AUTHORIZED-DOMAIN
```

Record the returned answer.

## 5.2 Query Google Public DNS

```bash
dig @8.8.8.8 YOUR-AUTHORIZED-DOMAIN
```

## 5.3 Query Cloudflare DNS

```bash
dig @1.1.1.1 YOUR-AUTHORIZED-DOMAIN
```

## 5.4 Query Quad9

```bash
dig @9.9.9.9 YOUR-AUTHORIZED-DOMAIN
```

## 5.5 Compare the Results

Complete:

| Resolver | DNS Status | Returned Address | Response Time |
|---|---|---|---|
| Default | | | |
| Google | | | |
| Cloudflare | | | |
| Quad9 | | | |

Use the same hostname and record type when comparing responses.

For an A record specifically:

```bash
dig @1.1.1.1 YOUR-AUTHORIZED-DOMAIN A
```

For an AAAA record:

```bash
dig @1.1.1.1 YOUR-AUTHORIZED-DOMAIN AAAA
```

For a CNAME record:

```bash
dig @1.1.1.1 YOUR-AUTHORIZED-DOMAIN CNAME
```

---

# 6. Configure Gobuster with a Custom Resolver

Gobuster DNS Mode supports specifying DNS resolvers in commonly used v3 releases.

The option is:

```text
-r
```

Check your installed version:

```bash
gobuster dns --help
```

## 6.1 Use Google Public DNS

Example:

```bash
gobuster dns \
  -d YOUR-AUTHORIZED-DOMAIN \
  -w ~/Gobuster-Lab/Wordlists/dns/academy-subdomains.txt \
  -r 8.8.8.8
```

## 6.2 Use Cloudflare DNS

```bash
gobuster dns \
  -d YOUR-AUTHORIZED-DOMAIN \
  -w ~/Gobuster-Lab/Wordlists/dns/academy-subdomains.txt \
  -r 1.1.1.1
```

## 6.3 Use an Internal Resolver

If an authorized assessment provides an internal resolver, use its address.

Example:

```bash
gobuster dns \
  -d YOUR-AUTHORIZED-DOMAIN \
  -w ~/Gobuster-Lab/Wordlists/dns/academy-subdomains.txt \
  -r 10.10.10.53
```

The address above is illustrative. Do not use an internal resolver unless you are authorized and connected to the relevant network.

## 6.4 Multiple Resolvers

Some Gobuster versions accept comma-separated resolver addresses.

Example:

```bash
gobuster dns \
  -d YOUR-AUTHORIZED-DOMAIN \
  -w ~/Gobuster-Lab/Wordlists/dns/academy-subdomains.txt \
  -r 8.8.8.8,1.1.1.1
```

Check `gobuster dns --help` for the exact syntax supported by your installed version.

Do not assume that specifying multiple resolvers guarantees identical answers or a particular failover behavior.

---

# 7. Compare Resolver Results

The purpose of this exercise is to understand whether resolver selection changes your enumeration results.

## 7.1 Default Resolver Scan

```bash
gobuster dns \
  -d YOUR-AUTHORIZED-DOMAIN \
  -w ~/Gobuster-Lab/Wordlists/dns/academy-subdomains.txt
```

Save the output if supported by your installed version:

```bash
-o ~/Gobuster-Lab/Results/dns/default-resolver.txt
```

## 7.2 Custom Resolver Scan

```bash
gobuster dns \
  -d YOUR-AUTHORIZED-DOMAIN \
  -w ~/Gobuster-Lab/Wordlists/dns/academy-subdomains.txt \
  -r 1.1.1.1 \
  -o ~/Gobuster-Lab/Results/dns/cloudflare-resolver.txt
```

## 7.3 Compare the Findings

Record:

- Number of discovered names.
- DNS errors.
- Differences between returned names.
- Whether the same hostnames resolve.
- Whether wildcard DNS affects the results.

Use:

```bash
diff \
  ~/Gobuster-Lab/Results/dns/default-resolver.txt \
  ~/Gobuster-Lab/Results/dns/cloudflare-resolver.txt
```

The exact output format may vary by Gobuster version.

## 7.4 Interpret Differences Carefully

A difference between resolver results does not automatically indicate a vulnerability.

Possible explanations include:

- Different cached records.
- Internal versus public DNS.
- DNS filtering.
- Different network paths.
- DNS configuration changes.
- Temporary resolver failures.

Investigate the cause before drawing conclusions.

---

# 8. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| Resolver timeout | Network or DNS connectivity issue | Test with `dig` |
| Resolver unreachable | Incorrect IP or blocked traffic | Verify resolver address |
| Different results | DNS policies or caching | Compare individual records |
| Internal hostname fails publicly | Private DNS zone | Use authorized internal resolver |
| `-r` unavailable | Version-specific syntax | Inspect `gobuster dns --help` |
| No results | Incorrect target or wordlist | Verify domain and wordlist |
| Gobuster stops due to wildcard | Wildcard DNS detected | Review Lab 13 |
| WSL DNS differs from Windows | Different network configuration | Inspect both resolver configurations |

Useful commands:

```bash
gobuster dns --help
```

```bash
cat /etc/resolv.conf
```

```bash
dig @1.1.1.1 YOUR-AUTHORIZED-DOMAIN
```

```powershell
Get-DnsClientServerAddress
```

---

# 9. Lab Tasks

Complete these tasks independently.

## Task 1 — Inspect DNS Configuration

Identify the DNS resolver used by:

- Windows.
- WSL Ubuntu.

Record both addresses.

Explain why they may differ.

## Task 2 — Test Public Resolvers

Use `dig` to query the same authorized hostname through:

- Default resolver.
- Google Public DNS.
- Cloudflare DNS.
- Quad9.

Record the responses.

## Task 3 — Configure Gobuster

Run a DNS scan using a custom resolver.

Use:

```bash
-r 1.1.1.1
```

Verify that your installed version supports this option.

## Task 4 — Compare Results

Compare your default-resolver and custom-resolver results.

Explain any differences.

## Task 5 — Internal DNS Scenario

Imagine an organization uses an internal DNS resolver.

Answer:

1. Why might public DNS resolvers fail to resolve internal hostnames?
2. Why must an internal resolver only be used with authorization?
3. How can split-horizon DNS affect assessment results?

## Task 6 — Knowledge Questions

Answer:

1. What is a DNS resolver?
2. What is the difference between authoritative and recursive DNS servers?
3. What does the Gobuster `-r` option do?
4. Why might two resolvers return different answers?
5. What is split-horizon DNS?
6. Why should DNS queries be tested manually before enumeration?
7. Does a custom resolver guarantee more accurate results?
8. Why should resolver differences be documented?

---

# 10. Completion Criteria

The lab is complete when:

- [ ] Windows DNS configuration is inspected.
- [ ] WSL DNS configuration is inspected.
- [ ] Public resolvers are tested manually.
- [ ] DNS responses are compared.
- [ ] Gobuster custom resolver configuration is tested.
- [ ] Default and custom resolver scans are compared.
- [ ] Resolver-related differences are explained.
- [ ] All knowledge questions are answered.

**Next Lab:** `15_VHost_Discovery.md`

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>05 — Practical Labs</em><br><br>
  Configure • Resolve • Compare • Verify
</p>

