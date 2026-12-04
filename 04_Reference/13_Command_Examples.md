

# Gobuster Master Academy

# 04 — Reference

# Reference 13 — Command Examples

---

## Reference Information

**Reference Number:** 13

**Category:** Practical Command Reference  
**Difficulty:** Beginner to Intermediate  
**Estimated Reading Time:** 15–20 minutes  
**Tool:** Gobuster  
**Mode:** Multiple Modes  
**Reference Type:** Practical Command Reference

---

# Table of Contents

1. Introduction
2. Basic Command Structure
3. Directory Mode Examples
4. DNS Mode Examples
5. VHost Mode Examples
6. Fuzz Mode Examples
7. S3 and GCS Mode Examples
8. TFTP Mode Examples
9. Output and Performance Examples
10. Troubleshooting Examples
11. Command Selection Strategy
12. Quick Reference Table
13. References

---

# 1. Introduction

Gobuster is a multi-purpose enumeration tool with several operating modes.

Each mode has a different purpose and requires different arguments.

This reference provides practical command examples for common enumeration tasks.

The examples use placeholder targets such as:

```text
http://target.local
target.local
192.0.2.10
```

Replace these values with systems you own or are explicitly authorized to assess.

**Important:** Gobuster flags and defaults can change between versions. Always verify commands using the help output of your installed version.

---

# 2. Basic Command Structure

The general Gobuster command structure is:

```bash
gobuster MODE [OPTIONS]
```

Examples:

```bash
gobuster dir --help
gobuster dns --help
gobuster vhost --help
gobuster fuzz --help
```

Each mode has its own required and optional parameters.

A typical command includes:

| Component | Purpose |
|---|---|
| Mode | Selects the enumeration method |
| Target | Defines the system being tested |
| Wordlist | Supplies candidate values |
| Threads | Controls concurrent requests |
| Output | Saves results to a file |
| Filters | Controls which results are displayed |

---

# 3. Directory Mode Examples

Directory Mode discovers directories and files on a web server.

## 3.1 Basic Directory Enumeration

```bash
gobuster dir -u http://target.local -w common.txt
```

Purpose:

- Enumerate common directories.
- Identify accessible paths.
- Establish an initial content-discovery baseline.

## 3.2 Enumerating with File Extensions

```bash
gobuster dir -u http://target.local -w common.txt -x php,html,txt
```

Purpose:

- Search for files with common extensions.
- Discover extension-based endpoints.
- Expand the search beyond extensionless paths.

## 3.3 Using a Custom User-Agent

```bash
gobuster dir -u http://target.local -w common.txt -a "Mozilla/5.0"
```

Purpose:

- Set a custom HTTP User-Agent.
- Test how the application responds to different clients.

## 3.4 Adding HTTP Headers

```bash
gobuster dir -u http://target.local -w common.txt -H "X-Test: Gobuster"
```

Purpose:

- Send a custom HTTP header.
- Test authorized environments that require specific request headers.

## 3.5 Following Redirects

```bash
gobuster dir -u http://target.local -w common.txt -r
```

Purpose:

- Follow HTTP redirects.
- Observe the destination response.

Redirect handling can affect how results are interpreted. Review the final destination and response behavior.

## 3.6 Saving Results

```bash
gobuster dir -u http://target.local -w common.txt -o directory-results.txt
```

Purpose:

- Preserve scan output.
- Support later analysis.
- Maintain assessment evidence.

## 3.7 Using Multiple Options

```bash
gobuster dir \
  -u http://target.local \
  -w common.txt \
  -x php,html,txt \
  -t 20 \
  -o directory-results.txt
```

Purpose:

- Combine extension enumeration, concurrency, and output.
- Keep results organized for review.

---

# 4. DNS Mode Examples

DNS Mode discovers subdomains using a wordlist.

## 4.1 Basic Subdomain Enumeration

```bash
gobuster dns -d target.local -w subdomains.txt
```

Purpose:

- Test candidate subdomain names.
- Identify DNS records associated with the target domain.

## 4.2 Using a Custom DNS Resolver

```bash
gobuster dns -d target.local -w subdomains.txt -r 192.0.2.53
```

Purpose:

- Use a specified DNS resolver.
- Compare results with the default resolver.

The resolver address above is a documentation-only placeholder.

## 4.3 Showing IP Addresses

```bash
gobuster dns -d target.local -w subdomains.txt -i
```

Purpose:

- Display resolved IP addresses.
- Collect additional information about discovered subdomains.

## 4.4 Checking Wildcard DNS

```bash
gobuster dns -d target.local -w subdomains.txt
```

Review the tool's wildcard DNS warning and behavior.

Wildcard DNS can cause random or nonexistent subdomains to resolve to the same destination. This may create misleading results.

## 4.5 Saving DNS Results

```bash
gobuster dns -d target.local -w subdomains.txt -o dns-results.txt
```

Purpose:

- Save discovered subdomains.
- Preserve enumeration results for later verification.

---

# 5. VHost Mode Examples

VHost Mode tests candidate virtual hostnames against a web server.

It is useful when multiple websites may be hosted on the same IP address.

## 5.1 Basic VHost Enumeration

```bash
gobuster vhost -u http://target.local -w vhosts.txt
```

Purpose:

- Test candidate virtual hostnames.
- Identify possible additional web applications.

## 5.2 Using a Custom User-Agent

```bash
gobuster vhost -u http://target.local -w vhosts.txt -a "Mozilla/5.0"
```

Purpose:

- Send a custom User-Agent.
- Compare virtual host responses under different request conditions.

## 5.3 Saving VHost Results

```bash
gobuster vhost -u http://target.local -w vhosts.txt -o vhost-results.txt
```

Purpose:

- Preserve discovered hostnames.
- Support manual validation.

**Important:** A VHost result does not automatically prove that a separate website exists. Verify interesting hostnames through appropriate HTTP requests and response comparisons.

---

# 6. Fuzz Mode Examples

Fuzz Mode replaces a designated marker in a URL with values from a wordlist.

The default marker is commonly `FUZZ`; verify the installed version's help output.

## 6.1 Basic URL Fuzzing

```bash
gobuster fuzz -u http://target.local/FUZZ -w common.txt
```

Purpose:

- Test candidate URL path values.
- Identify potentially valid endpoints.

## 6.2 Fuzzing a Query Parameter

```bash
gobuster fuzz -u "http://target.local/search?q=FUZZ" -w search-terms.txt
```

Purpose:

- Test different parameter values.
- Observe application response differences.

## 6.3 Fuzzing a Specific File Path

```bash
gobuster fuzz -u http://target.local/api/FUZZ -w api-endpoints.txt
```

Purpose:

- Discover possible API paths.
- Compare endpoint responses.

## 6.4 Fuzzing with a Custom HTTP Method

```bash
gobuster fuzz -u http://target.local/FUZZ -w common.txt -m GET
```

Purpose:

- Specify the HTTP request method.
- Keep the request method consistent during testing.

Use only methods appropriate for the authorized test. Avoid methods that modify application state unless explicitly approved.

## 6.5 Fuzzing with a Custom Header

```bash
gobuster fuzz -u http://target.local/FUZZ -w common.txt -H "X-Test: Gobuster"
```

Purpose:

- Add a custom request header.
- Test application behavior under a specific request context.

---

# 7. S3 and GCS Mode Examples

Gobuster supports enumeration of publicly discoverable bucket names for supported cloud storage providers.

Only assess buckets and cloud resources you are authorized to test.

## 7.1 S3 Bucket Enumeration

```bash
gobuster s3 -w bucket-names.txt
```

Purpose:

- Test candidate S3 bucket names.
- Identify buckets that produce relevant responses.

## 7.2 GCS Bucket Enumeration

```bash
gobuster gcs -w bucket-names.txt
```

Purpose:

- Test candidate Google Cloud Storage bucket names.
- Identify potentially existing bucket names.

## 7.3 Saving Cloud Enumeration Results

```bash
gobuster s3 -w bucket-names.txt -o s3-results.txt
```

```bash
gobuster gcs -w bucket-names.txt -o gcs-results.txt
```

Purpose:

- Preserve cloud enumeration results.
- Support later verification and reporting.

**Note:** Bucket existence, public accessibility, and permission levels are different concepts. Do not assume that a discovered bucket is publicly readable or writable.

---

# 8. TFTP Mode Examples

TFTP Mode tests candidate filenames against a TFTP server.

TFTP commonly uses UDP port 69.

## 8.1 Basic TFTP Enumeration

```bash
gobuster tftp -s 192.0.2.10 -w filenames.txt
```

Purpose:

- Test candidate filenames.
- Identify files that may be available through the TFTP service.

## 8.2 Using a Custom Timeout

```bash
gobuster tftp -s 192.0.2.10 -w filenames.txt --timeout 2s
```

Purpose:

- Increase the response timeout.
- Accommodate slower or higher-latency lab environments.

Check the installed version's help output for the accepted timeout syntax.

## 8.3 Saving TFTP Results

```bash
gobuster tftp -s 192.0.2.10 -w filenames.txt -o tftp-results.txt
```

Purpose:

- Preserve discovered filenames.
- Support later manual verification.

---

# 9. Output and Performance Examples

Performance options should be selected according to the target environment and authorization scope.

## 9.1 Increasing Thread Count

```bash
gobuster dir -u http://target.local -w common.txt -t 30
```

Purpose:

- Increase concurrent requests.
- Potentially reduce scan duration.

Higher thread counts can increase server load and trigger rate limits.

## 9.2 Reducing Thread Count

```bash
gobuster dir -u http://target.local -w common.txt -t 5
```

Purpose:

- Reduce request concurrency.
- Use a more conservative scan configuration.

## 9.3 Adding a Delay

```bash
gobuster dir -u http://target.local -w common.txt -d 500ms
```

Purpose:

- Add a delay between requests.
- Reduce request frequency.

Verify the delay flag and accepted duration syntax with the installed version.

## 9.4 Quiet Output

```bash
gobuster dir -u http://target.local -w common.txt -q
```

Purpose:

- Reduce informational output.
- Make result review more focused.

## 9.5 Disabling Progress Display

```bash
gobuster dir -u http://target.local -w common.txt --no-progress
```

Purpose:

- Suppress progress updates.
- Produce cleaner output in certain terminal or automation workflows.

## 9.6 Debug Output

```bash
gobuster dir -u http://target.local -w common.txt --debug
```

Purpose:

- Obtain additional diagnostic information.
- Investigate unexpected behavior.

Debug options may expose request details. Avoid sharing logs containing credentials, tokens, or other secrets.

---

# 10. Troubleshooting Examples

## 10.1 Checking Available Options

```bash
gobuster --help
```

For a specific mode:

```bash
gobuster dir --help
```

Use this when:

- An option is rejected.
- A command behaves differently from expected.
- A tutorial uses an older Gobuster version.

## 10.2 Checking the Installed Version

```bash
gobuster version
```

If the command is not supported by the installed release, check the version information provided by:

```bash
gobuster --help
```

## 10.3 Checking Wordlist Availability

Linux:

```bash
ls -l /path/to/wordlist.txt
```

Windows PowerShell:

```powershell
Get-Item .\wordlist.txt
```

## 10.4 Checking Network Connectivity

Linux:

```bash
curl -I http://target.local
```

Windows PowerShell:

```powershell
Test-NetConnection target.local -Port 80
```

These commands help distinguish connectivity problems from Gobuster configuration problems.

## 10.5 Checking DNS Resolution

Linux:

```bash
nslookup target.local
```

Windows PowerShell:

```powershell
Resolve-DnsName target.local
```

A DNS resolution failure may prevent hostname-based enumeration from working.

---

# 11. Command Selection Strategy

A useful enumeration workflow should be deliberate rather than random.

## Step 1 — Identify the Target

Determine:

- Target hostname or IP address
- Relevant service
- Authorized testing scope
- Available network access

## Step 2 — Select the Mode

| Objective | Gobuster Mode |
|---|---|
| Discover web directories and files | `dir` |
| Discover subdomains | `dns` |
| Identify virtual hosts | `vhost` |
| Replace a marker in a URL | `fuzz` |
| Enumerate S3 bucket names | `s3` |
| Enumerate GCS bucket names | `gcs` |
| Test TFTP filenames | `tftp` |

## Step 3 — Select a Wordlist

Choose a wordlist that matches the target and objective.

Avoid unnecessarily large wordlists during initial testing.

## Step 4 — Start with Conservative Settings

Use a moderate thread count and observe the target's behavior.

Increase concurrency only when appropriate.

## Step 5 — Save and Review Results

Use output files to preserve findings.

Review results manually and validate important discoveries.

## Step 6 — Document the Findings

Record:

- Command used
- Gobuster version
- Wordlist
- Target
- Relevant options
- Interesting responses
- Manual validation results

---

# 12. Quick Reference Table

| Objective | Example Command |
|---|---|
| Directory enumeration | `gobuster dir -u http://target.local -w common.txt` |
| Extension enumeration | `gobuster dir -u http://target.local -w common.txt -x php,html` |
| DNS enumeration | `gobuster dns -d target.local -w subdomains.txt` |
| VHost enumeration | `gobuster vhost -u http://target.local -w vhosts.txt` |
| URL fuzzing | `gobuster fuzz -u http://target.local/FUZZ -w common.txt` |
| S3 enumeration | `gobuster s3 -w bucket-names.txt` |
| GCS enumeration | `gobuster gcs -w bucket-names.txt` |
| TFTP enumeration | `gobuster tftp -s 192.0.2.10 -w filenames.txt` |
| Save results | `-o results.txt` |
| Check mode help | `gobuster MODE --help` |

## Essential Commands

Check the installed version:

```bash
gobuster version
```

Display general help:

```bash
gobuster --help
```

Display mode-specific help:

```bash
gobuster dir --help
```

---

# 13. References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster README](https://github.com/OJ/gobuster#readme)
- [Gobuster Releases](https://github.com/OJ/gobuster/releases)
- [SecLists — Discovery Wordlists](https://github.com/danielmiessler/SecLists/tree/master/Discovery)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>04 — Reference</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

