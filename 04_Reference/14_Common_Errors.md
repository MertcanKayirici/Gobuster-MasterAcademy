

# Gobuster Master Academy

# 04 — Reference

# Reference 14 — Common Errors

---

## Reference Information

**Reference Number:** 14

**Category:** Troubleshooting and Error Handling  
**Difficulty:** Beginner to Intermediate  
**Estimated Reading Time:** 15–20 minutes  
**Tool:** Gobuster  
**Mode:** Multiple Modes  
**Reference Type:** Troubleshooting Reference

---

# Table of Contents

1. Introduction
2. Understanding Gobuster Errors
3. Installation and Execution Errors
4. Wordlist Errors
5. Connection Errors
6. HTTP Errors
7. Wildcard and False Positive Errors
8. DNS Errors
9. VHost and Fuzzing Errors
10. Permission and Authentication Errors
11. Performance Problems
12. Debugging Workflow
13. Common Errors Quick Reference
14. References

---

# 1. Introduction

Gobuster is a command-line enumeration tool that interacts with different services.

During enumeration, users may encounter problems related to:

- Incorrect command syntax
- Missing wordlists
- Network connectivity
- HTTP responses
- DNS resolution
- Wildcard configurations
- Authentication
- TLS certificates
- Performance and request limits

Understanding these errors is important because not every failed scan indicates a problem with Gobuster itself.

This reference explains common issues, their possible causes, and practical troubleshooting methods.

---

# 2. Understanding Gobuster Errors

Gobuster errors can generally be divided into four categories.

| Category | Description |
|---|---|
| Configuration Errors | Incorrect options, arguments, or command syntax |
| Environment Errors | Missing files, permissions, dependencies, or network configuration |
| Target Errors | Server responses, timeouts, DNS problems, or access restrictions |
| Detection Errors | Wildcard responses, false positives, or misleading results |

Before changing multiple parameters, identify which category best describes the problem.

A systematic troubleshooting process is more effective than randomly changing options.

---

# 3. Installation and Execution Errors

## 3.1 Command Not Found

Possible message:

```text
gobuster: command not found
```

Possible causes:

- Gobuster is not installed.
- The executable is not in the system PATH.
- The installation directory is not configured correctly.

### Linux Troubleshooting

Check whether Gobuster is available:

```bash
which gobuster
```

Check the version:

```bash
gobuster version
```

Search common executable locations:

```bash
ls -l /usr/local/bin/gobuster
```

If Gobuster is installed outside the PATH, add its installation directory to the PATH or execute it using its full path.

### Windows Troubleshooting

PowerShell:

```powershell
Get-Command gobuster
```

Check the executable:

```powershell
where.exe gobuster
```

If the command cannot be found, verify the installation and PATH configuration.

---

## 3.2 Unknown Command or Invalid Option

Possible message:

```text
Incorrect Usage
```

Or:

```text
flag provided but not defined
```

Possible causes:

- An option belongs to another mode.
- The flag was removed or renamed.
- The command uses syntax from an older release.
- An argument is missing.

### Solution

Display general help:

```bash
gobuster --help
```

Display mode-specific help:

```bash
gobuster dir --help
```

Check the installed version:

```bash
gobuster version
```

Compare the command with the official documentation for that release.

**Important:** Gobuster changed its command-line interface over time. Older tutorials may use options that no longer exist.

---

## 3.3 Incorrect Mode Selection

Example:

```bash
gobuster dns -u http://target.local -w common.txt
```

Possible problem:

The command uses an HTTP URL option for DNS enumeration.

### Solution

Use the options required by the selected mode.

DNS example:

```bash
gobuster dns -d target.local -w subdomains.txt
```

Directory example:

```bash
gobuster dir -u http://target.local -w common.txt
```

Always check the help output for the selected mode.

---

# 4. Wordlist Errors

## 4.1 Wordlist File Not Found

Possible message:

```text
wordlist.txt: no such file or directory
```

Possible causes:

- Incorrect file path.
- Typographical error.
- File does not exist.
- Relative path points to another working directory.

### Linux Solution

Check the current directory:

```bash
pwd
```

List available files:

```bash
ls -l
```

Check the wordlist:

```bash
ls -l /path/to/wordlist.txt
```

Run Gobuster using an absolute path:

```bash
gobuster dir -u http://target.local -w /home/user/wordlists/common.txt
```

### Windows PowerShell Solution

Check the current directory:

```powershell
Get-Location
```

Check the file:

```powershell
Test-Path .\wordlist.txt
```

Use an absolute path:

```powershell
gobuster dir -u http://target.local -w "C:\Wordlists\common.txt"
```

---

## 4.2 Permission Denied When Reading a Wordlist

Possible message:

```text
permission denied
```

Possible causes:

- The current user cannot read the file.
- The file permissions are restrictive.
- The directory does not allow access.

### Linux Solution

Inspect permissions:

```bash
ls -l wordlist.txt
```

Grant read permission when appropriate:

```bash
chmod u+r wordlist.txt
```

Avoid changing permissions on files you do not own or administer.

---

## 4.3 Empty Wordlist

Possible problem:

Gobuster starts but produces no meaningful enumeration results.

Possible causes:

- The wordlist is empty.
- The file contains only blank lines.
- The wrong file was selected.

### Solution

Check the file size:

```bash
wc -l wordlist.txt
```

Inspect the contents:

```bash
head wordlist.txt
```

Check whether the file contains usable entries.

---

## 4.4 Incorrect Wordlist Format

Possible causes:

- Unexpected encoding.
- Incorrect line endings.
- Malformed entries.
- A file containing unrelated data.

### Solution

Inspect the file:

```bash
file wordlist.txt
```

Display the first entries:

```bash
head -n 20 wordlist.txt
```

Use a plain-text wordlist containing one candidate per line.

**Version note:** Current Gobuster releases no longer ignore comments beginning with `#` in wordlists. Treat such lines as potential entries unless your installed version behaves differently.

---

# 5. Connection Errors

## 5.1 Connection Refused

Possible message:

```text
connection refused
```

Possible causes:

- The target service is not running.
- The wrong port was specified.
- A firewall rejects the connection.
- The target is unavailable.

### Linux Troubleshooting

Check HTTP connectivity:

```bash
curl -I http://target.local
```

Check a TCP port:

```bash
nc -vz target.local 80
```

### Windows PowerShell Troubleshooting

```powershell
Test-NetConnection target.local -Port 80
```

Verify:

1. The target address.
2. The service port.
3. The service status.
4. Firewall and network configuration.

---

## 5.2 Connection Timeout

Possible message:

```text
context deadline exceeded
```

Possible causes:

- Slow target response.
- Network latency.
- Firewall filtering.
- Incorrect target address.
- Excessive request concurrency.

### Solution

Reduce concurrency:

```bash
gobuster dir -u http://target.local -w common.txt -t 5
```

Increase the HTTP timeout when supported by the selected mode:

```bash
gobuster dir -u http://target.local -w common.txt --timeout 20s
```

Check network connectivity before repeating the scan.

**Important:** Increasing the timeout does not fix an unreachable target.

---

## 5.3 Unexpected Network Disconnection

Possible causes:

- Unstable network connection.
- VPN disconnection.
- Target service restart.
- Network restrictions.
- Server-side connection limits.

### Solution

Check the connection independently:

```bash
curl -I http://target.local
```

For internal lab environments, verify the VPN connection and routing configuration.

Avoid immediately increasing thread counts when the network is unstable.

---

# 6. HTTP Errors

## 6.1 HTTP 401 Unauthorized

Meaning:

The server requires authentication.

Possible causes:

- Missing credentials.
- Invalid credentials.
- Expired session.
- Authentication requirements on the target.

### Solution

If the assessment is authorized, use the appropriate authentication mechanism.

Basic Authentication example:

```bash
gobuster dir \
  -u http://target.local \
  -w common.txt \
  -U testuser \
  -P testpassword
```

Do not place real passwords in shared command histories or public documentation.

---

## 6.2 HTTP 403 Forbidden

Meaning:

The server understood the request but refuses to authorize access.

Possible causes:

- Access control rules.
- Directory listing restrictions.
- Authentication or authorization policies.
- Web application firewall rules.

### Interpretation

A 403 response does not necessarily mean the resource is nonexistent.

It may indicate that the resource exists but access is restricted.

For an authorized assessment, record the response and verify its meaning through approved testing.

---

## 6.3 HTTP 404 Not Found

Meaning:

The server reports that the requested resource was not found.

Possible causes:

- Incorrect path.
- Nonexistent resource.
- Application routing behavior.
- Custom error pages.

### Solution

Verify the target URL and compare responses for known existing and nonexistent paths.

Do not assume every 404 response has identical behavior.

---

## 6.4 HTTP 429 Too Many Requests

Meaning:

The server is limiting request frequency.

Possible causes:

- High request rate.
- Rate limiting.
- API gateway restrictions.
- Automated traffic protection.

### Solution

Reduce concurrency:

```bash
gobuster dir -u http://target.local -w common.txt -t 3
```

Introduce a delay:

```bash
gobuster dir -u http://target.local -w common.txt -t 3 -d 1s
```

Respect the target's rate limits and testing rules.

Do not attempt to bypass access restrictions without explicit authorization.

---

## 6.5 HTTP 500 Internal Server Error

Meaning:

The server encountered an internal error while processing the request.

Possible causes:

- Application exception.
- Backend failure.
- Invalid application input.
- Server-side configuration problem.

### Solution

Compare the behavior of the target with normal browser or HTTP requests.

If the issue is on a system you administer, inspect the server-side application logs.

A 500 response does not automatically indicate a Gobuster problem.

---

# 7. Wildcard and False Positive Errors

## 7.1 Wildcard Response Detected

A common Directory Mode error is:

```text
the server returns a status code that matches the provided options for non existing urls
```

This indicates that Gobuster's pre-check received a response matching the configured success criteria for a randomly generated, likely nonexistent URL.

Possible causes:

- Custom 404 pages.
- Application fallback routing.
- Wildcard response behavior.
- Server configuration returning the same status code for unknown paths.

### Solution

First, inspect a random path manually:

```bash
curl -i http://target.local/random-nonexistent-path-12345
```

Compare its response with a known valid path.

Check response status and length.

If the response is consistently misleading, consider excluding its response length:

```bash
gobuster dir \
  -u http://target.local \
  -w common.txt \
  --exclude-length 1234
```

Replace `1234` with the measured response length.

Gobuster also supports a wildcard-related option in applicable modes and versions. In Directory Mode, `--force` can allow execution to continue after pre-check errors.

Example:

```bash
gobuster dir \
  -u http://target.local \
  -w common.txt \
  --force
```

**Important:** Continuing after a wildcard warning does not eliminate false positives. Results must still be validated.

---

## 7.2 Every Path Returns HTTP 200

Possible behavior:

```text
/admin       (Status: 200)
/login       (Status: 200)
/random      (Status: 200)
/doesnotexist (Status: 200)
```

Possible cause:

The application returns a generic page for unknown paths.

### Solution

Compare response lengths:

```bash
curl -s -o /dev/null -w "%{http_code} %{size_download}\n" \
  http://target.local/random-path
```

Repeat with a known valid path.

If both responses have the same status and length, investigate whether the application is returning a generic fallback page.

---

## 7.3 Identical Response Lengths

Possible behavior:

Multiple candidate paths return the same response size.

Possible cause:

- Generic error page.
- Wildcard response.
- Application fallback.
- Reverse proxy behavior.

### Solution

Inspect the response body:

```bash
curl -i http://target.local/random-path
```

Compare:

- HTTP status code
- Response length
- Page title
- Response body
- Redirect destination
- Relevant HTTP headers

Do not classify a result as valid based only on its status code.

---

# 8. DNS Errors

## 8.1 DNS Resolution Failed

Possible message:

```text
no such host
```

Possible causes:

- Incorrect domain name.
- DNS server unavailable.
- Incorrect resolver configuration.
- VPN or internal DNS problems.

### Linux Solution

```bash
nslookup target.local
```

Or:

```bash
dig target.local
```

### Windows PowerShell Solution

```powershell
Resolve-DnsName target.local
```

Verify that the domain resolves correctly before running Gobuster.

---

## 8.2 Wildcard DNS Detected

Wildcard DNS means that arbitrary subdomains may resolve to an address or record.

Example:

```text
random123.target.local
random456.target.local
random789.target.local
```

These names may all resolve even if they are not individually configured.

### Solution

Check a random subdomain:

```bash
dig random12345.target.local
```

Compare its DNS response with known subdomains.

If wildcard DNS is confirmed, Gobuster DNS Mode can continue with:

```bash
gobuster dns \
  -d target.local \
  -w subdomains.txt \
  --wildcard
```

This forces continued processing when wildcard DNS is detected.

**Important:** It does not automatically remove wildcard-related false positives.

---

## 8.3 Custom Resolver Problems

Possible causes:

- Incorrect resolver address.
- Resolver unavailable.
- UDP or TCP restrictions.
- DNS server does not know the target zone.

### Solution

Check the resolver:

```bash
nslookup target.local 192.0.2.53
```

Gobuster DNS example:

```bash
gobuster dns \
  -d target.local \
  -w subdomains.txt \
  -r 192.0.2.53
```

Use the correct resolver for the environment.

**Platform note:** Current Gobuster source reports that custom DNS resolver configuration is not supported on Windows through its DNS mode implementation. Verify the behavior of your installed release and platform.

---

# 9. VHost and Fuzzing Errors

## 9.1 VHost Results Contain Unexpected Hostnames

Possible causes:

- Default virtual host behavior.
- Reverse proxy configuration.
- Similar responses for unknown hostnames.
- Incorrect target baseline.

### Solution

Compare candidate hostnames with a random, nonexistent hostname.

Inspect:

- Status codes
- Response lengths
- Redirects
- Page content
- Hostname-dependent behavior

A discovered hostname should be manually verified.

---

## 9.2 Missing Domain in VHost Enumeration

VHost enumeration may require the candidate hostname to be constructed with the appropriate domain.

For example:

```text
admin.target.local
dev.target.local
staging.target.local
```

Check the installed version's VHost help for domain-appending options.

A missing domain can produce unexpected results.

---

## 9.3 FUZZ Marker Missing

Incorrect example:

```bash
gobuster fuzz -u http://target.local/search -w values.txt
```

The URL does not contain a fuzzing marker.

Correct example:

```bash
gobuster fuzz -u "http://target.local/search?q=FUZZ" -w values.txt
```

The marker identifies where Gobuster inserts each candidate value.

---

## 9.4 Incorrect Fuzzing Request

Possible causes:

- Incorrect marker placement.
- Wrong HTTP method.
- Incorrect request body.
- Invalid header format.
- Application requires authentication.

### Solution

Inspect the mode's options:

```bash
gobuster fuzz --help
```

Start with a simple GET request and add custom parameters only when necessary.

---

# 10. Permission and Authentication Errors

## 10.1 Access Denied

Possible causes:

- Missing authentication.
- Insufficient permissions.
- Network access restrictions.
- Web server access rules.

### Solution

Confirm the authorized test account and scope.

Do not assume that access denial means a service is unavailable.

---

## 10.2 TLS Certificate Verification Failed

Possible message:

```text
certificate signed by unknown authority
```

Possible causes:

- Self-signed certificate.
- Missing certificate authority.
- Incorrect certificate chain.
- Hostname mismatch.

### Solution

First, verify the certificate configuration.

For a controlled lab environment, Directory Mode supports skipping TLS certificate verification:

```bash
gobuster dir \
  -u https://target.local \
  -w common.txt \
  -k
```

**Security warning:** Disabling certificate verification weakens TLS security. Do not use it as a routine setting against production systems.

---

# 11. Performance Problems

## 11.1 Enumeration Is Too Slow

Possible causes:

- Large wordlist.
- Low concurrency.
- Slow network.
- High response latency.
- Request delays.

### Solution

Review the wordlist and select one appropriate for the target.

Adjust threads carefully:

```bash
gobuster dir -u http://target.local -w common.txt -t 20
```

Measure performance before increasing concurrency further.

---

## 11.2 Target Becomes Unresponsive

Possible causes:

- Excessive concurrent requests.
- Server resource limitations.
- Rate limiting.
- Network saturation.

### Solution

Reduce threads:

```bash
gobuster dir -u http://target.local -w common.txt -t 3
```

Add a delay when appropriate:

```bash
gobuster dir -u http://target.local -w common.txt -t 3 -d 1s
```

Stop the scan if it negatively affects the target.

---

## 11.3 Output Is Too Large

Possible causes:

- Very large wordlist.
- Too many extensions.
- Excessive response matches.
- Verbose diagnostic output.

### Solution

Use a focused wordlist and save results:

```bash
gobuster dir \
  -u http://target.local \
  -w common.txt \
  -o results.txt \
  -q
```

Avoid combining unrelated extensions and wordlists without a clear testing objective.

---

# 12. Debugging Workflow

When Gobuster fails, follow a consistent troubleshooting process.

## Step 1 — Verify Installation

```bash
gobuster version
```

## Step 2 — Check Command Syntax

```bash
gobuster --help
```

Then:

```bash
gobuster dir --help
```

## Step 3 — Verify the Wordlist

Linux:

```bash
ls -l /path/to/wordlist.txt
```

Windows:

```powershell
Test-Path "C:\Wordlists\common.txt"
```

## Step 4 — Verify Target Connectivity

```bash
curl -I http://target.local
```

## Step 5 — Run a Small Test

```bash
gobuster dir \
  -u http://target.local \
  -w small.txt \
  -t 5
```

## Step 6 — Inspect the Results

Review:

- Error messages
- HTTP status codes
- Response lengths
- Redirects
- Network behavior

## Step 7 — Enable Debugging

```bash
gobuster dir \
  -u http://target.local \
  -w small.txt \
  --debug
```

Debug output can provide additional information about requests and internal behavior.

Avoid publishing logs containing credentials, session cookies, or sensitive target information.

---

# 13. Common Errors Quick Reference

| Error or Symptom | Possible Cause | First Action |
|---|---|---|
| `command not found` | Installation or PATH issue | Check executable location |
| `flag provided but not defined` | Invalid or outdated option | Check mode help |
| `no such file or directory` | Incorrect wordlist path | Verify file path |
| `permission denied` | Insufficient file permissions | Inspect file permissions |
| `connection refused` | Service unavailable | Check target port |
| `context deadline exceeded` | Timeout or network issue | Check connectivity and timeout |
| HTTP 401 | Authentication required | Verify credentials |
| HTTP 403 | Access restricted | Review authorization behavior |
| HTTP 404 | Resource not found | Verify requested path |
| HTTP 429 | Rate limiting | Reduce request frequency |
| HTTP 500 | Server-side failure | Inspect application behavior |
| Wildcard detected | Generic responses | Compare random paths |
| DNS resolution failed | Resolver or domain issue | Test DNS independently |
| TLS verification failed | Certificate issue | Inspect certificate chain |
| No results found | Wordlist or target mismatch | Verify target and wordlist |
| Identical response sizes | Generic application response | Compare response bodies |

---

# 14. References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster README and Troubleshooting Information](https://github.com/OJ/gobuster#readme)
- [Gobuster Releases and Changelog](https://github.com/OJ/gobuster/releases)
- [Gobuster Directory Mode Source](https://github.com/OJ/gobuster/blob/master/gobusterdir/gobusterdir.go)
- [Gobuster DNS Mode Source](https://github.com/OJ/gobuster/blob/master/cli/dns/dns.go)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>04 — Reference</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

