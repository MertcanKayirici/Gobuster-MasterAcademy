

# Gobuster Master Academy

# 04 — Reference

# Reference 03 — DNS Mode Flags

---

## Reference Information

**Reference Number:** 03

**Category:** DNS Enumeration Options  
**Difficulty:** Intermediate–Advanced  
**Estimated Reading Time:** 25–30 minutes  
**Tool:** Gobuster  
**Mode:** DNS (`dns`)  
**Reference Type:** Mode-Specific Command-Line Reference

---

# Table of Contents

1. Introduction
2. DNS Mode Syntax
3. Target Domain
4. Wordlist
5. Threads
6. Custom DNS Resolver
7. DNS Timeout
8. CNAME Checking
9. IP Address Display
10. Wildcard DNS
11. No FQDN
12. DNS Protocol
13. Global Flags in DNS Mode
14. Practical Command Examples
15. Common Mistakes
16. Quick Reference Table
17. Verification Commands
18. References

---

# 1. Introduction

Gobuster DNS Mode discovers potential subdomains by testing candidate names from a wordlist.

Example:

```bash
gobuster dns \
  -d example.com \
  -w subdomains.txt
```

DNS Mode provides options for controlling:

- Target domain.
- DNS resolver.
- DNS protocol.
- DNS timeout.
- CNAME checking.
- IP address display.
- Wildcard DNS behavior.
- FQDN handling.

Understanding these options helps improve enumeration accuracy and troubleshoot DNS-related issues.

---

# 2. DNS Mode Syntax

General syntax:

```bash
gobuster dns [flags]
```

Basic example:

```bash
gobuster dns \
  -d example.com \
  -w subdomains.txt
```

The following sections describe DNS-specific options.

**Version note:** The flag names in this reference follow the current upstream Gobuster DNS CLI structure. Always verify your installed version.

---

# 3. Target Domain

**Long Flag:** `--domain`

**Short Alias:** `-d` or `-do`

**Type:** String

**Required:** Yes

**Purpose:** Specifies the domain to enumerate.

## Syntax

```bash
-d <domain>
```

## Example

```bash
gobuster dns \
  -d example.com \
  -w subdomains.txt
```

## Example Wordlist

```text
www
mail
dev
staging
api
admin
vpn
portal
```

Gobuster combines each candidate with the target domain.

Example candidates:

```text
www.example.com
mail.example.com
dev.example.com
staging.example.com
api.example.com
```

## Important Notes

- Provide a domain, not a complete HTTP URL.
- Do not include `https://`.
- Do not include a path.
- Use a domain within the authorized assessment scope.

Correct:

```bash
-d example.com
```

Incorrect:

```bash
-d https://example.com
```

---

# 4. Wordlist

**Short Flag:** `-w`

**Long Flag:** `--wordlist`

**Type:** String

**Purpose:** Specifies the candidate subdomain wordlist.

## Example

```bash
gobuster dns \
  -d example.com \
  -w subdomains.txt
```

## Example Wordlist

```text
www
mail
ftp
dev
test
staging
api
admin
vpn
portal
```

## Standard Input

Gobuster supports reading a wordlist from standard input:

```bash
cat subdomains.txt | gobuster dns \
  -d example.com \
  -w -
```

## Wordlist Recommendations

A DNS wordlist should contain likely subdomain labels rather than complete URLs.

Good candidates:

```text
dev
staging
api
admin
mail
```

Unnecessary entries:

```text
https://example.com
https://admin.example.com/login
```

---

# 5. Threads

**Short Flag:** `-t`

**Long Flag:** `--threads`

**Type:** Integer

**Default:** 10

**Purpose:** Controls the number of concurrent workers.

## Example

```bash
gobuster dns \
  -d example.com \
  -w subdomains.txt \
  -t 20
```

## Illustrative Configurations

| Threads | Typical Use |
|---:|---|
| 1 | Sequential testing |
| 5 | Conservative enumeration |
| 10 | Default configuration |
| 20 | Moderate concurrency |
| 50 | Higher concurrency |

## Important Notes

Higher concurrency does not automatically mean better results.

Consider:

- DNS resolver capacity.
- Network conditions.
- Rate limiting.
- Resolver response times.
- Assessment scope.

Use controlled settings for authorized testing.

---

# 6. Custom DNS Resolver

**Long Flag:** `--resolver`

**Type:** String

**Purpose:** Specifies a custom DNS resolver.

## Syntax

```bash
-r <resolver>
```

or:

```bash
--resolver <server>
```

The resolver can be specified as a hostname or an address, optionally with a port.

## Example — Google Public DNS

```bash
gobuster dns \
  -d example.com \
  -w subdomains.txt \
  --resolver 8.8.8.8
```

## Example — Cloudflare DNS

```bash
gobuster dns \
  -d example.com \
  -w subdomains.txt \
  --resolver 1.1.1.1
```

## Example — Custom Port

```bash
gobuster dns \
  -d example.com \
  -w subdomains.txt \
  --resolver 8.8.8.8:53
```

## Why Use a Custom Resolver?

Possible reasons include:

- Testing against an authorized internal DNS server.
- Using a specific resolver for reproducibility.
- Comparing DNS resolution behavior.
- Investigating resolver-specific differences.

## Important Windows Limitation

The current Gobuster DNS implementation rejects custom resolver configuration when running natively on Windows.

Example error:

```text
currently can not set custom dns resolver on windows
```

A Linux environment, such as Ubuntu under WSL, can be used when custom resolver configuration is required.

This limitation concerns Gobuster's native Windows DNS resolver implementation.

---

# 7. DNS Timeout

**Long Flag:** `--timeout`

**Short Alias:** `-to`

**Type:** Duration

**Default:** 1 second

**Purpose:** Controls how long Gobuster waits for DNS resolver operations.

## Example — Five Seconds

```bash
gobuster dns \
  -d example.com \
  -w subdomains.txt \
  --timeout 5s
```

## Example — Two Seconds

```bash
gobuster dns \
  -d example.com \
  -w subdomains.txt \
  --timeout 2s
```

## Supported Duration Examples

```text
500ms
1s
2s
5s
10s
```

## Timeout Considerations

A very short timeout may cause valid DNS responses to be missed.

A very long timeout may increase total execution time when many candidates fail to resolve.

## Timeout vs. Delay

| Option | Purpose |
|---|---|
| `--timeout` | DNS resolver timeout |
| `--delay` | Delay between requests per thread |

These options control different parts of the enumeration process.

---

# 8. CNAME Checking

**Long Flag:** `--check-cname`

**Short Flag:** `-c`

**Type:** Boolean

**Default:** False

**Purpose:** Also checks CNAME records.

## Example

```bash
gobuster dns \
  -d example.com \
  -w subdomains.txt \
  -c
```

## What Is a CNAME?

A CNAME record creates an alias from one DNS name to another.

Example:

```text
shop.example.com
    CNAME
store.provider.example
```

This means `shop.example.com` is configured as an alias for another hostname.

## Why CNAME Information Matters

CNAME information can help identify:

- Third-party hosting.
- External service dependencies.
- Cloud-hosted applications.
- DNS alias relationships.

## Important Notes

CNAME information does not automatically establish that a third-party service is vulnerable.

Any further security assessment must be separately authorized.

---

# 9. IP Address Display

**Long Flag:** `--show-ips`

**Short Flag:** `-i`

**Type:** Boolean

**Default:** False

**Purpose:** Displays IP addresses associated with discovered subdomains.

## Example

```bash
gobuster dns \
  -d example.com \
  -w subdomains.txt \
  -i
```

## Example Output

```text
Found: www.example.com -> 192.0.2.10
Found: mail.example.com -> 192.0.2.20
Found: api.example.com -> 192.0.2.30
```

The addresses above are illustrative documentation addresses.

## Why IP Information Matters

IP addresses can help with:

- Understanding DNS resolution.
- Identifying shared infrastructure.
- Documenting discovered hosts.
- Comparing DNS records.
- Planning authorized follow-up assessments.

## Important Limitation

An IP address does not necessarily identify a unique server or application.

Multiple hostnames can resolve to the same IP address.

---

# 10. Wildcard DNS

**Long Flag:** `--wildcard`

**Short Alias:** `-wc`

**Type:** Boolean

**Default:** False

**Purpose:** Forces continued enumeration when wildcard DNS is detected.

## What Is Wildcard DNS?

Wildcard DNS allows otherwise undefined subdomains to resolve through a wildcard record.

For example:

```text
random123.example.com -> 192.0.2.10
random456.example.com -> 192.0.2.10
random789.example.com -> 192.0.2.10
```

If random names resolve successfully, a normal enumeration process may produce misleading results.

## Why Wildcard Detection Matters

Without proper handling, wildcard DNS can create false positives.

Gobuster detects wildcard behavior and may stop enumeration rather than treating every candidate as a confirmed subdomain.

## Example

```bash
gobuster dns \
  -d example.com \
  -w subdomains.txt
```

If wildcard DNS is detected, Gobuster can report an error and stop.

## Force Continued Enumeration

```bash
gobuster dns \
  -d example.com \
  -w subdomains.txt \
  --wildcard
```

## Important Warning

Forcing continued enumeration does not eliminate wildcard responses.

It only allows the scan to continue.

Results must still be analyzed carefully.

---

# 11. No FQDN

**Long Flag:** `--no-fqdn`

**Short Alias:** `-nf`

**Type:** Boolean

**Default:** False

**Purpose:** Prevents Gobuster from automatically adding a trailing dot to the domain, allowing the resolver to use its DNS search domain.

## What Is an FQDN?

A Fully Qualified Domain Name identifies a complete DNS name.

For example:

```text
www.example.com.
```

The trailing dot represents the DNS root.

## Default Behavior

Gobuster normally adds a trailing dot to the domain.

Example:

```text
www.example.com.
```

## No-FQDN Example

```bash
gobuster dns \
  -d example.com \
  -w subdomains.txt \
  --no-fqdn
```

## When Is It Useful?

This option can matter in environments where DNS search domains affect name resolution.

For example:

- Internal network environments.
- Specific resolver configurations.
- Controlled DNS lab environments.

## Important Notes

This is not a general-purpose subdomain discovery enhancement.

Use it only when you understand the DNS search-domain behavior of the environment.

---

# 12. DNS Protocol

**Long Flag:** `--protocol`

**Type:** String

**Supported Values:**

- `udp`
- `tcp`

**Default:** `udp`

**Purpose:** Selects the protocol used with a custom DNS resolver.

## UDP Example

```bash
gobuster dns \
  -d example.com \
  -w subdomains.txt \
  --resolver 8.8.8.8 \
  --protocol udp
```

## TCP Example

```bash
gobuster dns \
  -d example.com \
  -w subdomains.txt \
  --resolver 8.8.8.8 \
  --protocol tcp
```

## Important Requirements

The current implementation requires a custom resolver when selecting a non-default protocol.

For example, this configuration is invalid:

```bash
gobuster dns \
  -d example.com \
  -w subdomains.txt \
  --protocol tcp
```

Because a custom resolver was not supplied.

## Valid Configuration

```bash
gobuster dns \
  -d example.com \
  -w subdomains.txt \
  --resolver 8.8.8.8:53 \
  --protocol tcp
```

## Protocol Comparison

| Protocol | Description |
|---|---|
| UDP | Default DNS transport |
| TCP | Alternative DNS transport |

DNS uses both UDP and TCP depending on the query and network conditions.

---

# 13. Global Flags in DNS Mode

DNS Mode also supports common global options.

| Flag | Long Option | Purpose |
|---|---|---|
| `-w` | `--wordlist` | Candidate wordlist |
| `-t` | `--threads` | Concurrent workers |
| `-d` | `--delay` | Delay between requests per thread |
| `-o` | `--output` | Save results |
| `-q` | `--quiet` | Suppress banner and extra output |
| `-np` | `--no-progress` | Disable progress display |
| `-ne` | `--no-error` | Suppress error messages |
| `-p` | `--pattern` | Pattern file |
| `-wo` | `--wordlist-offset` | Wordlist starting position |
| `--debug` | — | Debug output |

Remember that `-d` means different things in different contexts:

- In DNS Mode, `-d` is an alias for `--domain`.
- In global options, `--delay` is available as a long option and uses its corresponding alias according to the installed CLI definition.

To avoid ambiguity, use long options when combining DNS-specific and global settings.

For example:

```bash
gobuster dns \
  --domain example.com \
  --wordlist subdomains.txt \
  --delay 500ms
```

---

# 14. Practical Command Examples

All examples are intended for authorized assessments.

## Example 1 — Basic Enumeration

```bash
gobuster dns \
  -d example.com \
  -w subdomains.txt
```

## Example 2 — Display IP Addresses

```bash
gobuster dns \
  -d example.com \
  -w subdomains.txt \
  -i
```

## Example 3 — Check CNAME Records

```bash
gobuster dns \
  -d example.com \
  -w subdomains.txt \
  -c
```

## Example 4 — Custom Resolver

Linux or WSL:

```bash
gobuster dns \
  -d example.com \
  -w subdomains.txt \
  --resolver 8.8.8.8
```

## Example 5 — Custom Timeout

```bash
gobuster dns \
  -d example.com \
  -w subdomains.txt \
  --timeout 5s
```

## Example 6 — Wildcard DNS Handling

```bash
gobuster dns \
  -d example.com \
  -w subdomains.txt \
  --wildcard
```

## Example 7 — TCP Resolver

Linux or WSL:

```bash
gobuster dns \
  -d example.com \
  -w subdomains.txt \
  --resolver 8.8.8.8:53 \
  --protocol tcp
```

## Example 8 — Controlled Enumeration

```bash
gobuster dns \
  --domain example.com \
  --wordlist subdomains.txt \
  --threads 10 \
  --timeout 3s \
  --output dns-results.txt
```

## Example 9 — No FQDN

```bash
gobuster dns \
  -d example.com \
  -w subdomains.txt \
  --no-fqdn
```

## Example 10 — Combined DNS Information

```bash
gobuster dns \
  -d example.com \
  -w subdomains.txt \
  -t 10 \
  --timeout 3s \
  -o dns-results.txt
```

Use either CNAME checking or IP display according to the output you need. The current implementation does not support enabling `--check-cname` and `--show-ips` together.

---

# 15. Common Mistakes

## Mistake 1 — Providing a URL Instead of a Domain

Incorrect:

```bash
-d https://example.com
```

Correct:

```bash
-d example.com
```

## Mistake 2 — Using a Wordlist of Complete URLs

DNS Mode expects candidate subdomain labels.

## Mistake 3 — Ignoring Wildcard DNS

Wildcard DNS can create misleading results.

## Mistake 4 — Using Custom Resolver on Native Windows

The current implementation rejects custom DNS resolver configuration on native Windows.

Use Linux or WSL when required.

## Mistake 5 — Selecting TCP Without a Custom Resolver

The current implementation requires a custom resolver when using TCP.

## Mistake 6 — Combining CNAME and IP Output

The current implementation does not allow `--check-cname` and `--show-ips` simultaneously.

## Mistake 7 — Setting an Extremely Short Timeout

Short timeouts may cause valid results to be missed.

## Mistake 8 — Assuming Every Resolved Name Is a Unique Host

Multiple subdomains may resolve to the same IP address.

---

# 16. Quick Reference Table

| Flag | Long Option | Purpose |
|---|---|---|
| `-d` / `-do` | `--domain` | Target domain |
| `-r` | `--resolver` | Custom DNS resolver |
| `-c` | `--check-cname` | Check CNAME records |
| `-i` | `--show-ips` | Display IP addresses |
| `--timeout` | `--timeout` | DNS resolver timeout |
| `--wildcard` / `-wc` | `--wildcard` | Continue despite wildcard DNS |
| `--no-fqdn` / `-nf` | `--no-fqdn` | Disable automatic trailing dot |
| `--protocol` | `--protocol` | UDP or TCP with custom resolver |
| `-w` | `--wordlist` | Candidate wordlist |
| `-t` | `--threads` | Concurrent workers |
| `-o` | `--output` | Save output |
| `-q` | `--quiet` | Quiet output |
| `-np` | `--no-progress` | Disable progress |
| `-ne` | `--no-error` | Suppress errors |

---

# 17. Verification Commands

Always verify the installed version.

## Version

```bash
gobuster version
```

## General Help

```bash
gobuster help
```

## DNS Mode Help

```bash
gobuster dns --help
```

## Save DNS Help

Linux:

```bash
gobuster dns --help > gobuster-dns-help.txt
```

PowerShell:

```powershell
gobuster dns --help | Out-File gobuster-dns-help.txt
```

## Inspect Current DNS Options

Check the official implementation:

[Gobuster DNS CLI Source](https://github.com/OJ/gobuster/blob/master/cli/dns/dns.go)

---

# 18. References

- [Official Gobuster Repository](https://github.com/OJ/gobuster)
- [Gobuster DNS CLI Source](https://github.com/OJ/gobuster/blob/master/cli/dns/dns.go)
- [Gobuster DNS Implementation](https://github.com/OJ/gobuster/tree/master/gobusterdns)
- [Gobuster Releases](https://github.com/OJ/gobuster/releases)
- [RFC 1034 — Domain Names: Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034)
- [RFC 1035 — Domain Names: Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035)
- [RFC 3596 — DNS Extensions to Support IP Version 6](https://www.rfc-editor.org/rfc/rfc3596)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>04 — Reference</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

