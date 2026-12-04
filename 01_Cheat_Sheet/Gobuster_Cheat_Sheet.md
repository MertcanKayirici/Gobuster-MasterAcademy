# Gobuster Master Academy

## Gobuster Cheat Sheet

**Version:** 1.0

**Document Type:** Quick Reference Guide

**Language:** English

**Difficulty Level:** Beginner • Intermediate • Advanced

**Compatible With:** Gobuster 3.8.2+

---

### Description

This cheat sheet provides a comprehensive reference to the most commonly used Gobuster commands, enumeration techniques, options, and best practices. It is designed for cybersecurity students, penetration testers, system administrators, and security professionals who need a practical reference during security assessments or while learning Gobuster.

---

**Master Academy**

Professional Cybersecurity Documentation Series

---

# 1. Basic Syntax

Gobuster uses a mode-based command structure. Each mode provides functionality for a specific enumeration task, including directory discovery, DNS subdomain enumeration, virtual host discovery, and fuzzing.

| Command | Description |
|---|---|
| `gobuster` | Display general command information. |
| `gobuster help` | Display available commands and modes. |
| `gobuster --help` | Display general help. |
| `gobuster --version` | Display installed version information. |
| `gobuster help dir` | Display directory mode help. |
| `gobuster help dns` | Display DNS mode help. |
| `gobuster help vhost` | Display virtual host mode help. |

### Syntax

```bash
gobuster [MODE] [OPTIONS]
```

### General Structure

```text
gobuster [MODE] [MODE-SPECIFIC OPTIONS] [GLOBAL OPTIONS]
```

### Example Commands

```bash
# Display general help
gobuster help

# Display directory mode options
gobuster dir --help

# Display DNS mode options
gobuster dns --help

# Display virtual host options
gobuster vhost --help

# Display installed version
gobuster --version
```

### Notes

- Gobuster uses separate modes for different enumeration tasks.
- Each mode has its own required and optional parameters.
- The `-w` option specifies a wordlist in wordlist-based modes.
- The `-u` option specifies a target URL in HTTP-based modes.
- The `-do` option specifies a target domain in DNS mode.
- Always verify available options using the installed version's help output.

---

# 2. Mode Specification

Mode selection determines which enumeration technique Gobuster performs.

## Available Modes

| Mode | Command | Description |
|---|---|---|
| Directory | `dir` | Enumerate web directories and files. |
| DNS | `dns` | Discover DNS subdomains. |
| Virtual Host | `vhost` | Identify name-based virtual hosts. |
| Fuzzing | `fuzz` | Perform customizable URL, header, and body fuzzing. |
| Amazon S3 | `s3` | Enumerate Amazon S3 buckets. |
| Google Cloud Storage | `gcs` | Enumerate Google Cloud Storage buckets. |
| TFTP | `tftp` | Discover candidate files on TFTP servers. |

## Directory Mode

```bash
gobuster dir -u https://example.com -w wordlist.txt
```

Used for:

- Directory discovery
- File discovery
- Endpoint enumeration
- Backup file discovery

## DNS Mode

```bash
gobuster dns -do example.com -w wordlist.txt
```

Used for:

- Subdomain discovery
- DNS record investigation
- Wildcard DNS detection
- CNAME inspection

## Virtual Host Mode

```bash
gobuster vhost -u https://example.com --append-domain -w wordlist.txt
```

Used for:

- Virtual host discovery
- Hostname enumeration
- Alternative web application identification

## Fuzzing Mode

```bash
gobuster fuzz -u https://example.com/FUZZ -w wordlist.txt
```

Used for:

- URL fuzzing
- Query parameter fuzzing
- HTTP header fuzzing
- Request body fuzzing

## Cloud Storage Modes

```bash
# Amazon S3
gobuster s3 -w bucket-names.txt

# Google Cloud Storage
gobuster gcs -w bucket-names.txt
```

## TFTP Mode

```bash
gobuster tftp -s 192.168.1.10 -w filenames.txt
```

## Mode Selection Summary

| Objective | Recommended Mode |
|---|---|
| Discover directories | `dir` |
| Discover files | `dir` |
| Discover subdomains | `dns` |
| Discover virtual hosts | `vhost` |
| Fuzz URL paths | `fuzz` |
| Fuzz parameters | `fuzz` |
| Fuzz HTTP headers | `fuzz` |
| Enumerate S3 buckets | `s3` |
| Enumerate GCS buckets | `gcs` |
| Discover TFTP files | `tftp` |

### Best Practices

- Select the mode according to the assessment objective.
- Understand the difference between DNS and virtual host enumeration.
- Use appropriate wordlists for each mode.
- Validate discovered resources manually.
- Do not assume that discovery automatically means accessibility.

---

# 3. Installation & Version Information

Gobuster is an open-source enumeration tool written in Go.

## Installation Using Go

```bash
go install github.com/OJ/gobuster/v3@latest
```

## Verify Installation

```bash
gobuster --version
```

## Check Go Version

```bash
go version
```

## Locate Gobuster Binary

```bash
which gobuster
```

## Docker Installation

```bash
docker pull ghcr.io/oj/gobuster:latest
```

## Run Gobuster with Docker

```bash
docker run --rm -it ghcr.io/oj/gobuster:latest --help
```

## Building from Source

```bash
git clone https://github.com/OJ/gobuster.git

cd gobuster

go mod tidy

go build
```

## Help Commands

| Command | Description |
|---|---|
| `gobuster help` | General help. |
| `gobuster help dir` | Directory mode help. |
| `gobuster help dns` | DNS mode help. |
| `gobuster help vhost` | Virtual host mode help. |
| `gobuster help fuzz` | Fuzz mode help. |
| `gobuster help s3` | S3 mode help. |
| `gobuster help gcs` | GCS mode help. |
| `gobuster help tftp` | TFTP mode help. |

### Notes

- Go must be installed for the Go installation method.
- The Go binary directory must be available in the system PATH.
- Docker provides an alternative execution environment.
- Use a version-specific release when reproducibility is important.
- Gobuster 3.8 introduced additional options and improvements over earlier releases.

---

# 4. Wordlist Specification

Wordlists contain candidate values that Gobuster tests during enumeration.

Depending on the selected mode, these values may represent directories, filenames, subdomains, hostnames, bucket names, or TFTP filenames.

## Basic Wordlist Option

| Option | Description |
|---|---|
| `-w` | Specify the wordlist file. |
| `--wordlist` | Long-form wordlist option. |

## Basic Usage

```bash
gobuster dir -u https://example.com -w wordlist.txt
```

## Absolute Wordlist Path

```bash
gobuster dir -u https://example.com -w /usr/share/wordlists/dirb/common.txt
```

## DNS Wordlist

```bash
gobuster dns -do example.com -w subdomains.txt
```

## Fuzzing Wordlist

```bash
gobuster fuzz -u https://example.com/FUZZ -w wordlist.txt
```

## Common Wordlist Collections

| Collection | Description |
|---|---|
| SecLists | Extensive security testing wordlist collection. |
| Dirb | Common web directory and file names. |
| DirBuster | Directory and file discovery wordlists. |
| Custom Wordlists | User-created candidate lists. |

## Wordlist Selection

| Enumeration Objective | Recommended Wordlist |
|---|---|
| Directory discovery | Directory wordlist |
| File discovery | File wordlist |
| Subdomain discovery | DNS wordlist |
| Virtual host discovery | Hostname wordlist |
| URL fuzzing | Endpoint wordlist |
| Parameter fuzzing | Parameter wordlist |
| S3 enumeration | Bucket name wordlist |
| GCS enumeration | Bucket name wordlist |
| TFTP enumeration | Filename wordlist |

## Wordlist Example

```text
admin
login
dashboard
backup
config
uploads
api
```

## Wordlist Best Practices

- Begin with smaller, focused wordlists.
- Select wordlists according to the target technology.
- Remove duplicate entries when appropriate.
- Keep custom wordlists organized.
- Check file permissions before execution.
- Consider request volume when using large wordlists.

### Notes

- Wordlist quality affects enumeration coverage.
- Larger wordlists generally require more requests.
- Comments and special entries should be understood according to the installed version's parsing behavior.
- Candidate entries are not confirmed findings.

---

# 5. Directory & File Enumeration

Directory mode is one of Gobuster's primary features. It discovers web directories and files by requesting candidate paths generated from a wordlist.

## Basic Directory Scan

```bash
gobuster dir -u https://example.com -w wordlist.txt
```

## Common Directory Options

| Option | Description |
|---|---|
| `-u, --url` | Target URL. |
| `-w, --wordlist` | Wordlist file. |
| `-t, --threads` | Number of concurrent threads. |
| `-x, --extensions` | File extensions to enumerate. |
| `-X, --extensions-file` | Load extensions from a file. |
| `-s, --status-codes` | Positive HTTP status codes. |
| `-b, --status-codes-blacklist` | HTTP status codes to exclude. |
| `-e, --expanded` | Display full URLs. |
| `-n, --no-status` | Hide status codes in output. |
| `-f, --add-slash` | Append a slash to requests. |
| `-l, --include-length` | Display response body length. |
| `-k, --no-tls-validation` | Skip TLS certificate verification. |
| `-r, --follow-redirect` | Follow redirects. |
| `--force` | Continue when prechecks fail. |
| `--discover-backup` | Discover backup filename variations. |

## Basic Examples

```bash
# Basic directory enumeration
gobuster dir -u https://example.com -w wordlist.txt

# Use a custom wordlist
gobuster dir -u https://example.com -w /path/to/wordlist.txt

# Increase thread count
gobuster dir -u https://example.com -w wordlist.txt -t 30

# Display full URLs
gobuster dir -u https://example.com -w wordlist.txt -e

# Append a slash
gobuster dir -u https://example.com -w wordlist.txt -f

# Follow redirects
gobuster dir -u https://example.com -w wordlist.txt -r

# Display response length
gobuster dir -u https://example.com -w wordlist.txt -l
```

## Directory Enumeration Workflow

```text
Target URL
    |
    v
Load Wordlist
    |
    v
Generate Candidate Paths
    |
    v
Send HTTP Requests
    |
    v
Analyze HTTP Responses
    |
    v
Apply Filtering
    |
    v
Display Results
```

## Example Output

```text
===============================================================
Gobuster
===============================================================
[+] Url: https://example.com
[+] Method: GET
[+] Threads: 10
[+] Wordlist: wordlist.txt
===============================================================
/admin          (Status: 301)
/login          (Status: 200)
/uploads        (Status: 403)
/robots.txt     (Status: 200)
===============================================================
```

## Result Interpretation

| Result | Interpretation |
|---|---|
| `200` | Successful HTTP response. |
| `301` | Permanent redirect. |
| `302` | Temporary redirect. |
| `403` | Access forbidden. |
| `404` | Resource not found. |
| `500` | Server-side error. |

### Best Practices

- Begin with a relevant wordlist.
- Investigate redirects.
- Do not automatically discard `403` responses.
- Compare response behavior.
- Validate important paths manually.
- Use recursive discovery as a separate workflow when needed.

### Notes

- Directory mode does not automatically perform recursive enumeration.
- Gobuster uses a default status code blacklist of `404`.
- `--force` allows execution to continue when prechecks fail; it does not bypass access controls.
- A discovered path does not necessarily indicate a vulnerability.

---

# 6. File Extension Enumeration

File extension enumeration tests candidate filenames with specified extensions.

This technique can help identify application files, backup files, scripts, and other web resources.

## Extension Options

| Option | Description |
|---|---|
| `-x` | Specify file extensions. |
| `--extensions` | Long-form extension option. |
| `-X` | Load extensions from a file. |
| `--extensions-file` | Long-form extension file option. |

## Basic Extension Scan

```bash
gobuster dir -u https://example.com -w wordlist.txt -x php
```

## Multiple Extensions

```bash
gobuster dir -u https://example.com -w wordlist.txt -x php,html,txt
```

## Common Extensions

| Extension | Common Usage |
|---|---|
| `.php` | PHP applications |
| `.html` | HTML documents |
| `.htm` | HTML documents |
| `.txt` | Text files |
| `.js` | JavaScript files |
| `.css` | Stylesheets |
| `.json` | JSON resources |
| `.xml` | XML documents |
| `.asp` | Classic ASP applications |
| `.aspx` | ASP.NET applications |
| `.jsp` | Java web applications |
| `.bak` | Backup files |
| `.old` | Older file versions |
| `.zip` | Archive files |
| `.sql` | SQL-related files |

## Extension File Example

Create `extensions.txt`:

```text
php
html
txt
json
xml
bak
```

Execute:

```bash
gobuster dir -u https://example.com -w wordlist.txt -X extensions.txt
```

## Backup Discovery

```bash
gobuster dir -u https://example.com -w wordlist.txt -x php --discover-backup
```

## Example Candidate Combinations

Given a wordlist:

```text
admin
config
backup
login
```

And extensions:

```text
php
txt
bak
```

Gobuster can test candidates such as:

```text
admin.php
admin.txt
admin.bak

config.php
config.txt
config.bak

backup.php
backup.txt
backup.bak

login.php
login.txt
login.bak
```

### Best Practices

- Select extensions according to the application.
- Avoid unnecessary extension combinations.
- Use extension files for repeatable assessments.
- Investigate backup-related results carefully.
- Verify discovered files manually.

### Notes

- `-x` accepts comma-separated extensions.
- `-X` loads extensions from a file.
- Extension enumeration increases request volume.
- Backup discovery is an additional feature.

---

# 7. HTTP Request Configuration

Gobuster supports several HTTP request configuration options. These allow users to customize how requests are sent to a web application.

## Common HTTP Options

| Option | Description |
|---|---|
| `-u` | Target URL. |
| `-m, --method` | HTTP request method. |
| `-H, --headers` | Custom HTTP headers. |
| `-c, --cookies` | HTTP cookies. |
| `-a, --useragent` | Custom User-Agent. |
| `-U, --username` | Basic authentication username. |
| `-P, --password` | Basic authentication password. |
| `-d, --data` | Request body data in supported modes. |
| `-r, --follow-redirect` | Follow HTTP redirects. |
| `--timeout` | HTTP request timeout. |
| `--delay` | Delay between requests. |

## Custom User-Agent

```bash
gobuster dir -u https://example.com -w wordlist.txt -a "Mozilla/5.0"
```

## Custom HTTP Header

```bash
gobuster dir -u https://example.com -w wordlist.txt -H "X-Custom-Header: Value"
```

## Multiple Headers

```bash
gobuster dir -u https://example.com -w wordlist.txt \
-H "Accept: application/json" \
-H "X-Custom-Header: Value"
```

## Cookie Configuration

```bash
gobuster dir -u https://example.com -w wordlist.txt -c "session=example"
```

## Basic Authentication

```bash
gobuster dir -u https://example.com -w wordlist.txt \
-U username -P password
```

## Custom HTTP Method

```bash
gobuster dir -u https://example.com -w wordlist.txt -m GET
```

## Redirect Handling

```bash
gobuster dir -u https://example.com -w wordlist.txt -r
```

## Authentication Considerations

| Authentication Type | Gobuster Configuration |
|---|---|
| Basic Authentication | `-U`, `-P` |
| Cookie-based Session | `-c` |
| Bearer Token | `-H "Authorization: Bearer TOKEN"` |
| Custom Header | `-H` |

### Best Practices

- Use test accounts in authorized environments.
- Protect credentials from shell history and shared logs.
- Prefer HTTPS when sending authentication information.
- Verify that the application accepts the configured HTTP method.
- Understand that authentication behavior may differ between endpoints.

### Notes

- HTTP configuration options can differ between modes.
- Request bodies are primarily relevant to fuzzing mode.
- Basic authentication options are not interchangeable with arbitrary authentication mechanisms.
- Custom headers can change server response behavior.

---

# 8. DNS Enumeration

DNS mode discovers potential subdomains by combining candidate names from a wordlist with a specified domain.

## Basic DNS Enumeration

```bash
gobuster dns -do example.com -w subdomains.txt
```

## DNS Options

| Option | Description |
|---|---|
| `-do, --domain` | Target domain. |
| `-w, --wordlist` | Wordlist file. |
| `-t, --threads` | Concurrent threads. |
| `-r, --resolver` | Custom DNS resolver. |
| `-i, --show-ips` | Display resolved IP addresses. |
| `-c, --check-cname` | Check CNAME records. |
| `-z, --no-progress` | Disable progress output. |
| `--wildcard` | Force wildcard DNS processing. |
| `--no-fqdn` | Disable system search-domain expansion. |

## Basic Examples

```bash
# Basic subdomain enumeration
gobuster dns -do example.com -w subdomains.txt

# Increase threads
gobuster dns -do example.com -w subdomains.txt -t 50

# Use a custom DNS resolver
gobuster dns -do example.com -w subdomains.txt -r 8.8.8.8:53

# Display resolved IP addresses
gobuster dns -do example.com -w subdomains.txt -i

# Check CNAME records
gobuster dns -do example.com -w subdomains.txt -c

# Disable progress output
gobuster dns -do example.com -w subdomains.txt -z
```

## DNS Enumeration Workflow

```text
Target Domain
     |
     v
Load Subdomain Wordlist
     |
     v
Generate Candidate Names
     |
     v
Perform DNS Queries
     |
     v
Analyze DNS Responses
     |
     v
Identify Resolved Subdomains
     |
     v
Validate Results
```

## Example Candidates

```text
admin.example.com
dev.example.com
staging.example.com
api.example.com
mail.example.com
```

## DNS Record Types

| Record | Description |
|---|---|
| A | Maps a hostname to an IPv4 address. |
| AAAA | Maps a hostname to an IPv6 address. |
| CNAME | Defines a canonical name alias. |
| MX | Specifies mail servers. |
| NS | Specifies authoritative name servers. |
| TXT | Stores text-based DNS information. |
| SOA | Contains DNS zone authority information. |

### Best Practices

- Use relevant subdomain wordlists.
- Understand wildcard DNS behavior.
- Compare results against known nonexistent subdomains.
- Use trusted DNS resolvers.
- Investigate discovered CNAME records.
- Validate DNS findings independently.

### Notes

- DNS enumeration does not automatically identify active web applications.
- Wildcard DNS can produce misleading results.
- A resolved subdomain does not necessarily mean that a service is accessible.
- DNS mode is different from virtual host enumeration.

---

# 9. Virtual Host Enumeration

Virtual host mode identifies potential virtual hosts by sending HTTP requests with different Host header values.

A web server can host multiple applications under one IP address.

## Basic VHost Enumeration

```bash
gobuster vhost -u https://example.com -w wordlist.txt --append-domain
```

## Common Options

| Option | Description |
|---|---|
| `-u` | Target URL. |
| `-w` | Hostname wordlist. |
| `-t` | Number of threads. |
| `--append-domain` | Append the target domain to candidate names. |
| `--exclude-length` | Exclude responses by body length. |
| `--exclude-status` | Exclude selected status codes. |

## Basic Examples

```bash
# Basic virtual host enumeration
gobuster vhost -u https://example.com -w wordlist.txt --append-domain

# Increase concurrency
gobuster vhost -u https://example.com -w wordlist.txt \
--append-domain -t 30
```

## Virtual Host Discovery Concept

```text
Target Web Server
       |
       v
Load Hostname Wordlist
       |
       v
Generate Host Header Values
       |
       v
Send HTTP Requests
       |
       v
Compare Server Responses
       |
       v
Identify Potential Virtual Hosts
```

## DNS vs Virtual Host Enumeration

| Feature | DNS Mode | VHost Mode |
|---|---|---|
| Main Purpose | Discover DNS subdomains | Discover web virtual hosts |
| Technique | DNS resolution | HTTP Host header |
| Wordlist | Subdomain names | Hostname candidates |
| Requires DNS Resolution | Yes | Not necessarily for each candidate |
| Result | Resolved names | Different HTTP response behavior |

### Best Practices

- Use `--append-domain` when candidate entries are short host labels.
- Compare responses against the baseline host.
- Investigate differences in status codes and response lengths.
- Validate discovered virtual hosts manually.
- Consider HTTP and HTTPS behavior separately.

### Notes

- A virtual host can exist without a publicly resolvable DNS record.
- DNS discovery does not guarantee virtual host discovery.
- Proxies and TLS configuration can affect results.
- A different response does not automatically confirm a valid virtual host.

---

# 10. Fuzzing

Fuzz mode replaces the `FUZZ` keyword with entries from a wordlist.

It supports flexible testing of URL paths, query parameters, HTTP headers, and request bodies.

## Basic Fuzzing Syntax

```bash
gobuster fuzz -u https://example.com/FUZZ -w wordlist.txt
```

## Common Fuzz Options

| Option | Description |
|---|---|
| `-u` | Target URL containing the fuzz marker. |
| `-w` | Wordlist file. |
| `-H` | Custom HTTP header. |
| `-d` | Request body data. |
| `-m` | HTTP method. |
| `-c` | HTTP cookies. |
| `-a` | Custom User-Agent. |
| `-s` | Positive status code filtering. |
| `-b` | Status code blacklist. |
| `--exclude-length` | Exclude response lengths. |
| `-t` | Number of threads. |

## URL Path Fuzzing

```bash
gobuster fuzz -u https://example.com/FUZZ -w wordlist.txt
```

## Query Parameter Name Fuzzing

```bash
gobuster fuzz -u 'https://example.com?FUZZ=test' -w parameters.txt
```

## Query Parameter Value Fuzzing

```bash
gobuster fuzz -u 'https://example.com?username=FUZZ' -w values.txt
```

## HTTP Header Fuzzing

```bash
gobuster fuzz -u https://example.com \
-H "X-Custom-Header: FUZZ" \
-w wordlist.txt
```

## POST Body Fuzzing

```bash
gobuster fuzz -u https://example.com/login \
-m POST \
-d "username=admin&password=FUZZ" \
-w passwords.txt
```

## Pattern-Based Fuzzing

Gobuster supports pattern files containing the `{GOBUSTER}` placeholder.

Example `patterns.txt`:

```text
{GOBUSTER}
{GOBUSTER}.php
{GOBUSTER}.bak
backup-{GOBUSTER}
```

Example command:

```bash
gobuster fuzz -u https://example.com/FUZZ \
-w wordlist.txt \
-p patterns.txt
```

## Fuzzing Workflow

```text
Target Request
      |
      v
Identify FUZZ Position
      |
      v
Load Wordlist
      |
      v
Replace FUZZ Placeholder
      |
      v
Send HTTP Requests
      |
      v
Analyze Responses
      |
      v
Apply Filters
      |
      v
Validate Findings
```

### Best Practices

- Identify the correct fuzzing position.
- Use focused wordlists.
- Test one variable at a time.
- Compare response behavior.
- Understand the impact of HTTP methods.
- Avoid excessive request volume.
- Use test environments for sensitive request bodies.

### Notes

- The `FUZZ` keyword is the replacement marker.
- Query parameter fuzzing can test parameter names or values.
- Pattern files can significantly increase the number of generated requests.
- Fuzzing results require manual interpretation.
- Only test authentication-related values using authorized test accounts.

---

# 11. Cloud Storage & TFTP Enumeration

Gobuster supports enumeration of Amazon S3 buckets, Google Cloud Storage buckets, and TFTP filenames.

## Amazon S3 Mode

```bash
gobuster s3 -w bucket-names.txt
```

### S3 Options

| Option | Description |
|---|---|
| `-w` | Bucket name wordlist. |
| `-t` | Number of threads. |
| `--debug` | Display debugging information. |

### Example

```bash
gobuster s3 -w bucket-names.txt
```

## Google Cloud Storage Mode

```bash
gobuster gcs -w bucket-names.txt
```

### Example

```bash
gobuster gcs -w bucket-names.txt
```

## TFTP Mode

```bash
gobuster tftp -s 192.168.1.10 -w filenames.txt
```

### TFTP Options

| Option | Description |
|---|---|
| `-s` | Target TFTP server. |
| `-w` | Filename wordlist. |
| `-t` | Number of threads. |
| `--timeout` | Request timeout. |

## Example Commands

```bash
# Amazon S3
gobuster s3 -w bucket-names.txt

# Google Cloud Storage
gobuster gcs -w bucket-names.txt

# TFTP
gobuster tftp -s 192.168.1.10 -w filenames.txt
```

## Cloud Storage Concepts

| Concept | Description |
|---|---|
| Bucket | Logical storage container. |
| Object | Individual stored file or data object. |
| Public Access | Resources accessible without normal authentication. |
| Access Policy | Rules governing access to storage resources. |
| Bucket Enumeration | Testing candidate bucket names. |

## TFTP Concepts

| Concept | Description |
|---|---|
| TFTP | Trivial File Transfer Protocol. |
| UDP | Transport protocol used by TFTP. |
| RRQ | Read Request. |
| WRQ | Write Request. |
| DATA | Data packet. |
| ACK | Acknowledgment packet. |
| ERROR | Error packet. |

### Best Practices

- Use organization-approved bucket name lists.
- Validate storage ownership and access policies.
- Do not download or modify unauthorized objects.
- Use controlled TFTP laboratory environments.
- Record only the minimum evidence necessary.

### Notes

- Finding a bucket name does not guarantee public access.
- Public accessibility and resource ownership are different concepts.
- TFTP generally uses UDP port 69 for initial requests.
- Cloud enumeration results should be interpreted carefully.

---

# 12. Threads & Performance

Gobuster supports concurrent execution to improve enumeration performance.

Thread configuration determines how many workers process candidate entries simultaneously.

## Thread Option

| Option | Description |
|---|---|
| `-t, --threads` | Number of concurrent threads. |

## Basic Examples

```bash
# Default thread configuration
gobuster dir -u https://example.com -w wordlist.txt

# Use 10 threads
gobuster dir -u https://example.com -w wordlist.txt -t 10

# Use 25 threads
gobuster dir -u https://example.com -w wordlist.txt -t 25

# Use 50 threads
gobuster dir -u https://example.com -w wordlist.txt -t 50
```

## Delay Configuration

| Option | Description |
|---|---|
| `--delay` | Delay between requests. |
| `--timeout` | Maximum request timeout. |

## Examples

```bash
# Add a delay between requests
gobuster dir -u https://example.com \
-w wordlist.txt --delay 500ms

# Increase request timeout
gobuster dir -u https://example.com \
-w wordlist.txt --timeout 20s
```

## Performance Factors

| Factor | Impact |
|---|---|
| Thread Count | Controls concurrent work. |
| Wordlist Size | Determines the number of candidates. |
| Network Latency | Affects response time. |
| Server Capacity | Affects response reliability. |
| Timeout | Determines how long requests can wait. |
| Delay | Reduces request frequency. |
| Response Filtering | Reduces irrelevant output. |

## Performance Comparison

| Configuration | Typical Characteristics |
|---|---|
| Low Threads | Lower request concurrency. |
| Moderate Threads | Balanced concurrency. |
| High Threads | Higher resource and server load. |
| High Delay | Lower request frequency. |
| Short Timeout | Faster failure handling but greater risk of missed slow responses. |

### Best Practices

- Start with conservative thread settings.
- Increase concurrency gradually.
- Respect rate limits.
- Monitor network behavior.
- Use delays when required.
- Avoid assuming that maximum threads always provide maximum efficiency.

### Notes

- Thread count is not a guarantee of scanning speed.
- Excessive concurrency can cause errors and server overload.
- Performance depends on the target and network environment.
- Use the lowest practical request rate for the assessment.

---

# 13. HTTP Status Codes & Response States

HTTP status codes indicate how a server processed a request.

Gobuster uses response information to help identify potentially interesting resources.

## Common HTTP Status Codes

| Status Code | Description |
|---|---|
| `200` | OK |
| `201` | Created |
| `204` | No Content |
| `301` | Moved Permanently |
| `302` | Found |
| `303` | See Other |
| `307` | Temporary Redirect |
| `308` | Permanent Redirect |
| `400` | Bad Request |
| `401` | Unauthorized |
| `403` | Forbidden |
| `404` | Not Found |
| `405` | Method Not Allowed |
| `429` | Too Many Requests |
| `500` | Internal Server Error |
| `502` | Bad Gateway |
| `503` | Service Unavailable |

## Status Code Options

| Option | Description |
|---|---|
| `-s` | Positive status code selection. |
| `-b` | Status code blacklist. |

## Positive Status Code Filtering

```bash
gobuster dir -u https://example.com \
-w wordlist.txt -s 200,301,302 -b ""
```

## Status Code Blacklisting

```bash
gobuster dir -u https://example.com \
-w wordlist.txt -b 404
```

## Multiple Status Codes

```bash
gobuster dir -u https://example.com \
-w wordlist.txt -b 404,500
```

## Status Code Ranges

```bash
gobuster dir -u https://example.com \
-w wordlist.txt -s 200,300-399 -b ""
```

## Status Interpretation

| Observation | Possible Meaning |
|---|---|
| `200` | Resource responded successfully. |
| `301` | Permanent redirect. |
| `302` | Temporary redirect. |
| `401` | Authentication is required. |
| `403` | Access is restricted. |
| `404` | Resource was not found. |
| `429` | Request rate may be limited. |
| `500` | Server encountered an error. |

## Decision Flow

```text
HTTP Response Received
         |
         v
Read Status Code
         |
         v
Is It Interesting?
     /       \
   Yes        No
    |          |
    v          v
Analyze      Apply
Response     Filters
    |
    v
Validate Resource
```

### Best Practices

- Investigate `403` responses.
- Analyze redirects.
- Pay attention to `429` responses.
- Compare responses against baseline behavior.
- Do not treat a status code as proof of vulnerability.

### Notes

- The default blacklist is `404`.
- Positive and negative status code filtering are mutually exclusive when both contain values.
- Gobuster supports status code ranges.
- HTTP status codes describe server responses, not the security of a resource.

---

# 14. Response Length & Filtering

Response length filtering helps identify meaningful results by excluding responses with specific body lengths.

It is especially useful when applications return similar responses for nonexistent paths.

## Response Length Options

| Option | Description |
|---|---|
| `-l, --include-length` | Display response body length. |
| `--exclude-length` | Exclude specified response body lengths. |
| `--exclude-hostname-length` | Dynamically adjust excluded length based on hostname length in supported modes. |

## Display Response Length

```bash
gobuster dir -u https://example.com -w wordlist.txt -l
```

## Exclude a Response Length

```bash
gobuster dir -u https://example.com \
-w wordlist.txt --exclude-length 1234
```

## Multiple Lengths

```bash
gobuster dir -u https://example.com \
-w wordlist.txt --exclude-length 1234,5678
```

## Length Ranges

```bash
gobuster dir -u https://example.com \
-w wordlist.txt --exclude-length 1000-1200
```

## Combined Length Filtering

```bash
gobuster dir -u https://example.com \
-w wordlist.txt --exclude-length 1000,1200,1500-1600
```

## Exclude Hostname Length

```bash
gobuster vhost -u https://example.com \
-w wordlist.txt --append-domain \
--exclude-hostname-length
```

## Example Output

```text
/admin          (Status: 200) [Size: 2450]
/login          (Status: 200) [Size: 1850]
/random-path    (Status: 200) [Size: 1234]
/dashboard      (Status: 403) [Size: 153]
```

If nonexistent paths consistently return a response length of `1234`, excluding that length can reduce irrelevant results.

### Response Analysis

| Observation | Possible Interpretation |
|---|---|
| Identical lengths | Potential default response. |
| Different lengths | Different response content. |
| Large response | More content may be present. |
| Small response | Minimal or restricted response. |
| Dynamic lengths | Application-generated content may vary. |

### Best Practices

- Establish a baseline using nonexistent paths.
- Compare multiple responses.
- Use length filtering to reduce noise.
- Recheck important findings without aggressive filtering.
- Consider dynamic content.

### Notes

- Response length filtering does not establish whether a resource exists.
- Length ranges are supported.
- `--include-length` affects output presentation.
- `--exclude-length` affects which responses are displayed.
- Dynamic applications may produce varying response sizes.

---

# 15. HTTP Communication & Request Lifecycle

Understanding HTTP communication is essential when using Gobuster's directory, virtual host, and fuzzing modes.

Gobuster sends requests and analyzes the responses returned by web servers.

## HTTP Request Structure

```http
GET /admin HTTP/1.1
Host: example.com
User-Agent: Gobuster
Accept: */*
Connection: close
```

## HTTP Response Structure

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1250

<html>
<body>
<h1>Example Application</h1>
</body>
</html>
```

## Common HTTP Methods

| Method | Description |
|---|---|
| GET | Retrieve a resource. |
| POST | Submit data. |
| HEAD | Retrieve response headers without the normal response body. |
| PUT | Create or replace a resource. |
| DELETE | Delete a resource. |
| PATCH | Partially modify a resource. |
| OPTIONS | Discover supported communication options. |

## HTTP Request Configuration

```bash
# GET request
gobuster dir -u https://example.com -w wordlist.txt -m GET

# Custom header
gobuster dir -u https://example.com -w wordlist.txt \
-H "Accept: application/json"

# Custom cookie
gobuster dir -u https://example.com -w wordlist.txt \
-c "session=test"
```

## Request Lifecycle

```text
Gobuster
    |
    v
Construct HTTP Request
    |
    v
Send Request
    |
    v
Web Server
    |
    v
Process Request
    |
    v
Generate HTTP Response
    |
    v
Gobuster Analyzes Response
    |
    v
Display or Filter Result
```

## Response Components

| Component | Description |
|---|---|
| Status Line | HTTP version and status code. |
| Headers | Additional response metadata. |
| Body | Returned content. |
| Content-Type | Indicates content format. |
| Content-Length | Indicates response body size. |
| Location | Redirect destination. |
| Server | Server identification header, if provided. |

### Best Practices

- Understand HTTP request and response behavior.
- Compare responses against known baseline requests.
- Examine redirects and response headers.
- Use the correct HTTP method.
- Avoid interpreting server metadata as definitive technology identification.

### Notes

- Gobuster does not replace a full HTTP proxy or web application testing framework.
- Response behavior can vary based on application logic.
- HTTP methods may be restricted by the target server.
- A response body can contain dynamic content.

---

# 16. HTTP Headers, Cookies & Authentication

HTTP headers, cookies, and authentication mechanisms can influence application responses.

Gobuster allows custom request configuration to support authorized testing of protected resources.

## Common HTTP Headers

| Header | Purpose |
|---|---|
| Host | Identifies the target hostname. |
| User-Agent | Identifies the client application. |
| Authorization | Carries authentication information. |
| Accept | Specifies acceptable response formats. |
| Content-Type | Describes request body format. |
| Cookie | Sends stored session information. |
| Referer | Indicates the referring URL. |
| Origin | Identifies the request origin. |
| Accept-Language | Specifies preferred language. |

## Custom Headers

```bash
gobuster dir -u https://example.com \
-w wordlist.txt \
-H "X-Custom-Header: Value"
```

## Authorization Header

```bash
gobuster dir -u https://example.com \
-w wordlist.txt \
-H "Authorization: Bearer TEST_TOKEN"
```

## Cookie Authentication

```bash
gobuster dir -u https://example.com \
-w wordlist.txt \
-c "session=TEST_SESSION"
```

## Basic Authentication

```bash
gobuster dir -u https://example.com \
-w wordlist.txt \
-U testuser -P testpassword
```

## Custom User-Agent

```bash
gobuster dir -u https://example.com \
-w wordlist.txt \
-a "Mozilla/5.0"
```

## Authentication Comparison

| Authentication Type | Configuration |
|---|---|
| Basic Authentication | `-U`, `-P` |
| Bearer Token | `-H` |
| Session Cookie | `-c` |
| Custom Header Authentication | `-H` |

### Best Practices

- Use dedicated test credentials.
- Avoid storing sensitive values in public command examples.
- Prefer secure connections.
- Verify session expiration.
- Keep credentials out of version control.
- Confirm that the server accepts the supplied authentication mechanism.

### Notes

- Gobuster does not automatically obtain valid credentials.
- Cookies may expire during long-running assessments.
- Incorrect authentication can generate misleading results.
- Authentication success does not imply authorization to access every resource.

---

# 17. TLS, Proxy & Network Configuration

Gobuster supports HTTP-related network configuration options for authorized assessment environments.

## TLS Options

| Option | Description |
|---|---|
| `-k, --no-tls-validation` | Skip TLS certificate validation. |
| `-p, --proxy` | Configure an HTTP proxy. |
| `--timeout` | Set request timeout. |
| `--interface` | Specify the outgoing network interface. |
| `--local-ip` | Specify the local source IP address. |

## Ignore TLS Certificate Validation

```bash
gobuster dir -u https://example.com \
-w wordlist.txt -k
```

## Configure a Proxy

```bash
gobuster dir -u https://example.com \
-w wordlist.txt \
-p http://127.0.0.1:8080
```

## Configure Request Timeout

```bash
gobuster dir -u https://example.com \
-w wordlist.txt --timeout 20s
```

## Network Interface

```bash
gobuster dir -u https://example.com \
-w wordlist.txt --interface eth0
```

## Local IP Configuration

```bash
gobuster dir -u https://example.com \
-w wordlist.txt --local-ip 192.168.1.100
```

### Best Practices

- Use trusted TLS certificates whenever possible.
- Disable certificate validation only in controlled environments.
- Configure proxies carefully.
- Verify network interface availability.
- Monitor request routing.
- Understand the security implications of proxying authentication traffic.

### Notes

- Proxy configuration can affect DNS and HTTP behavior.
- TLS certificate validation should not be disabled by default.
- Network interface and local IP settings depend on the operating system.
- Some options may not apply to every mode.

---

# 18. DNS, HTTP & Network Reference

This section provides quick reference information for common DNS records, network services, and HTTP ports relevant to Gobuster assessments.

## Common DNS Records

| Record | Description |
|---|---|
| A | IPv4 address mapping. |
| AAAA | IPv6 address mapping. |
| CNAME | Canonical name alias. |
| MX | Mail exchange record. |
| NS | Name server record. |
| TXT | Text information. |
| SOA | Start of Authority. |
| PTR | Reverse DNS record. |
| SRV | Service location record. |
| CAA | Certificate Authority Authorization. |

## Common Network Ports

| Port | Service | Protocol |
|---|---|---|
| 21 | FTP | TCP |
| 22 | SSH | TCP |
| 25 | SMTP | TCP |
| 53 | DNS | TCP/UDP |
| 69 | TFTP | UDP |
| 80 | HTTP | TCP |
| 110 | POP3 | TCP |
| 143 | IMAP | TCP |
| 443 | HTTPS | TCP |
| 445 | SMB | TCP |
| 3306 | MySQL | TCP |
| 3389 | RDP | TCP |
| 5432 | PostgreSQL | TCP |
| 8080 | Alternative HTTP | TCP |
| 8443 | Alternative HTTPS | TCP |

## Common Web Technologies

| Technology | Typical File Extensions |
|---|---|
| PHP | `.php` |
| ASP.NET | `.aspx` |
| Classic ASP | `.asp` |
| Java | `.jsp` |
| Static Web | `.html`, `.htm` |
| JavaScript | `.js` |
| JSON APIs | `.json` |

## HTTP Response Classes

| Class | Meaning |
|---|---|
| 1xx | Informational |
| 2xx | Successful |
| 3xx | Redirection |
| 4xx | Client Error |
| 5xx | Server Error |

### Best Practices

- Understand DNS records before interpreting enumeration results.
- Identify common application services.
- Use relevant file extensions.
- Verify the actual service behind a port.
- Do not assume default ports are always used.

### Notes

- Port numbers are conventions, not proof of service identity.
- DNS records can change over time.
- HTTP services may operate on non-standard ports.
- Gobuster is not a replacement for a dedicated port scanner.

---

# 19. URL & DNS Naming Quick Reference

Understanding URL structure and DNS naming conventions helps users build accurate enumeration commands.

## URL Structure

```text
https://sub.example.com:443/admin/login?user=test#section
```

| Component | Value |
|---|---|
| Scheme | `https` |
| Subdomain | `sub` |
| Domain | `example.com` |
| Port | `443` |
| Path | `/admin/login` |
| Query | `user=test` |
| Fragment | `section` |

## URL Examples

```text
https://example.com/
https://example.com/admin
https://example.com/api/v1
https://api.example.com/
http://example.com:8080/
```

## DNS Name Structure

```text
admin.example.com
```

| Component | Value |
|---|---|
| Hostname | `admin` |
| Registered Domain | `example.com` |
| Fully Qualified Domain Name | `admin.example.com` |

## Common Subdomain Names

```text
www
admin
api
dev
test
staging
mail
vpn
portal
dashboard
```

## URL vs DNS vs VHost

| Technique | What It Discovers |
|---|---|
| Directory Enumeration | Web paths. |
| DNS Enumeration | Resolvable hostnames. |
| VHost Enumeration | HTTP virtual host behavior. |
| Fuzzing | Variable request inputs. |

### Best Practices

- Verify the scheme and port.
- Use the correct target hostname.
- Distinguish between domain names and URL paths.
- Understand URL encoding.
- Consider redirects and canonical hostnames.

### Notes

- URL fragments are not normally sent as part of HTTP requests.
- DNS names and web paths are different resources.
- A hostname can resolve without hosting an accessible web application.

---

# 20. Output Formats & Reporting

Gobuster provides output options that allow results to be saved and reviewed later.

## Output Options

| Option | Description |
|---|---|
| `-o, --output` | Save results to a file. |
| `-q, --quiet` | Suppress banner and non-essential output. |
| `-z, --no-progress` | Disable progress output. |
| `--debug` | Display debugging information. |

## Save Output

```bash
gobuster dir -u https://example.com \
-w wordlist.txt -o results.txt
```

## Save DNS Results

```bash
gobuster dns -do example.com \
-w subdomains.txt -o dns-results.txt
```

## Quiet Mode

```bash
gobuster dir -u https://example.com \
-w wordlist.txt -q
```

## Disable Progress Output

```bash
gobuster dir -u https://example.com \
-w wordlist.txt -z
```

## Debug Mode

```bash
gobuster dir -u https://example.com \
-w wordlist.txt --debug
```

## Combine Output Options

```bash
gobuster dir -u https://example.com \
-w wordlist.txt \
-t 20 \
-q \
-z \
-o results.txt
```

## Suggested Report Structure

```text
Assessment/
|
+-- scope/
|   +-- targets.txt
|
+-- wordlists/
|   +-- directories.txt
|   +-- subdomains.txt
|
+-- results/
|   +-- directory-results.txt
|   +-- dns-results.txt
|   +-- fuzz-results.txt
|
+-- reports/
    +-- findings.md
    +-- evidence/
```

## Reporting Information

| Field | Description |
|---|---|
| Target | Assessed domain or IP. |
| Mode | Gobuster mode used. |
| Version | Installed Gobuster version. |
| Wordlist | Wordlist used. |
| Threads | Configured concurrency. |
| Date | Assessment date. |
| Findings | Discovered resources. |
| Validation | Manual verification results. |

### Best Practices

- Save important results.
- Use descriptive filenames.
- Record the Gobuster version.
- Keep raw output separate from final reports.
- Protect sensitive assessment results.
- Document false positives and validation steps.

### Notes

- Gobuster output is primarily intended for command-line and file-based review.
- Do not assume that output files use structured JSON or XML formats.
- Debug output may contain sensitive request information.
- Always protect assessment evidence.

---

# 21. Troubleshooting & Error Interpretation

Gobuster may encounter issues related to connectivity, DNS resolution, TLS, wordlists, server behavior, and request configuration.

## Common Errors

| Error | Possible Cause |
|---|---|
| Connection refused | Target service is not accepting connections. |
| Connection timeout | Network or server response delay. |
| DNS resolution failure | Domain cannot be resolved. |
| Permission denied | Insufficient file or system permissions. |
| Wordlist not found | Incorrect wordlist path. |
| Invalid URL | Incorrect URL format. |
| TLS certificate error | Certificate validation failure. |
| Too many requests | Rate limiting or server restrictions. |
| Wildcard DNS detected | DNS wildcard configuration. |
| No results found | Wordlist, filters, or target behavior. |

## Common Troubleshooting Commands

```bash
# Check version
gobuster --version

# Verify help
gobuster help

# Verify directory mode options
gobuster dir --help

# Check target connectivity
curl -I https://example.com

# Check DNS resolution
nslookup example.com

# Check wordlist
ls -l wordlist.txt
```

## Debug Mode

```bash
gobuster dir -u https://example.com \
-w wordlist.txt --debug
```

## Troubleshooting Checklist

| Check | Purpose |
|---|---|
| Target URL | Verify URL syntax. |
| Network | Confirm connectivity. |
| DNS | Verify hostname resolution. |
| Wordlist | Confirm file availability. |
| Permissions | Check file access. |
| TLS | Validate certificate configuration. |
| Threads | Reduce concurrency if necessary. |
| Timeout | Allow sufficient response time. |
| Filters | Verify that valid results are not excluded. |
| Version | Confirm option compatibility. |

## Common Scan States

| Observation | Possible Explanation |
|---|---|
| No output | Filtering, connectivity, or target behavior. |
| Many identical results | Default or wildcard responses. |
| Slow execution | Latency or server restrictions. |
| Repeated errors | Incorrect configuration or unstable service. |
| Inconsistent results | Dynamic application behavior. |

### Best Practices

- Check the installed version.
- Read error messages carefully.
- Verify the target independently.
- Use debug mode when needed.
- Reduce concurrency if the server is unstable.
- Review filtering rules before concluding that no resources exist.

### Notes

- An empty result does not prove that no resources exist.
- Errors may originate from the network rather than Gobuster.
- Exit behavior should be evaluated together with command output.
- Do not use `--force` as a general solution for configuration errors.

---

# 22. Gobuster Workflow & Assessment Methodology

Gobuster is most effective when used as part of a structured reconnaissance and enumeration workflow.

## Basic Web Enumeration Workflow

```text
Define Authorized Scope
        |
        v
Identify Target
        |
        v
Verify Connectivity
        |
        v
Select Wordlist
        |
        v
Choose Gobuster Mode
        |
        v
Perform Enumeration
        |
        v
Analyze Responses
        |
        v
Validate Findings
        |
        v
Document Results
```

## Directory Enumeration Workflow

```bash
# Step 1: Basic directory discovery
gobuster dir -u https://example.com -w wordlist.txt

# Step 2: Extension enumeration
gobuster dir -u https://example.com -w wordlist.txt -x php,html,txt

# Step 3: Response length analysis
gobuster dir -u https://example.com -w wordlist.txt -l

# Step 4: Save results
gobuster dir -u https://example.com -w wordlist.txt -o results.txt
```

## DNS Enumeration Workflow

```bash
# Discover subdomains
gobuster dns -do example.com -w subdomains.txt

# Use a custom resolver
gobuster dns -do example.com -w subdomains.txt -r 8.8.8.8:53

# Display resolved IP addresses
gobuster dns -do example.com -w subdomains.txt -i
```

## Virtual Host Workflow

```bash
gobuster vhost -u https://example.com \
-w wordlist.txt --append-domain
```

## Fuzzing Workflow

```bash
gobuster fuzz -u https://example.com/FUZZ \
-w endpoints.txt
```

## Assessment Phases

| Phase | Objective |
|---|---|
| Reconnaissance | Understand the target. |
| Enumeration | Discover resources. |
| Analysis | Interpret responses. |
| Validation | Confirm findings. |
| Documentation | Record evidence. |
| Reporting | Communicate results. |

### Best Practices

- Define the scope before starting.
- Select the appropriate enumeration mode.
- Use focused wordlists.
- Validate findings independently.
- Record commands and results.
- Respect service limitations and assessment rules.

### Notes

- Gobuster is an enumeration tool, not a complete penetration testing framework.
- Enumeration findings should be validated with additional methods.
- Always maintain a clear record of assessment activity.

---

# 23. Gobuster One-Liners Cheat Sheet

This section contains frequently used Gobuster commands for quick reference.

## Basic Commands

```bash
# Display help
gobuster help

# Display version
gobuster --version

# Directory enumeration
gobuster dir -u https://example.com -w wordlist.txt

# DNS enumeration
gobuster dns -do example.com -w wordlist.txt

# Virtual host enumeration
gobuster vhost -u https://example.com -w wordlist.txt --append-domain
```

## Directory Enumeration

```bash
# Basic directory scan
gobuster dir -u https://example.com -w wordlist.txt

# File extension discovery
gobuster dir -u https://example.com -w wordlist.txt -x php,html,txt

# Increase threads
gobuster dir -u https://example.com -w wordlist.txt -t 30

# Display response length
gobuster dir -u https://example.com -w wordlist.txt -l

# Follow redirects
gobuster dir -u https://example.com -w wordlist.txt -r

# Save results
gobuster dir -u https://example.com -w wordlist.txt -o results.txt

# Custom headers
gobuster dir -u https://example.com -w wordlist.txt -H "X-Test: Value"

# Cookie authentication
gobuster dir -u https://example.com -w wordlist.txt -c "session=test"
```

## DNS Enumeration

```bash
# Basic DNS enumeration
gobuster dns -do example.com -w subdomains.txt

# Custom DNS resolver
gobuster dns -do example.com -w subdomains.txt -r 8.8.8.8:53

# Show IP addresses
gobuster dns -do example.com -w subdomains.txt -i

# Check CNAME records
gobuster dns -do example.com -w subdomains.txt -c
```

## Virtual Host Enumeration

```bash
gobuster vhost -u https://example.com \
-w wordlist.txt --append-domain
```

## Fuzzing

```bash
# URL path fuzzing
gobuster fuzz -u https://example.com/FUZZ -w wordlist.txt

# Query parameter name fuzzing
gobuster fuzz -u 'https://example.com?FUZZ=test' -w parameters.txt

# Query parameter value fuzzing
gobuster fuzz -u 'https://example.com?id=FUZZ' -w values.txt

# Header fuzzing
gobuster fuzz -u https://example.com -H "X-Test: FUZZ" -w wordlist.txt

# POST body fuzzing
gobuster fuzz -u https://example.com/login -m POST -d "username=admin&password=FUZZ" -w passwords.txt
```

## Cloud Enumeration

```bash
# Amazon S3
gobuster s3 -w bucket-names.txt

# Google Cloud Storage
gobuster gcs -w bucket-names.txt
```

## TFTP Enumeration

```bash
gobuster tftp -s 192.168.1.10 -w filenames.txt
```

## Performance

```bash
# Set thread count
gobuster dir -u https://example.com -w wordlist.txt -t 20

# Add request delay
gobuster dir -u https://example.com -w wordlist.txt --delay 500ms

# Set timeout
gobuster dir -u https://example.com -w wordlist.txt --timeout 20s
```

## Filtering

```bash
# Positive status code filtering
gobuster dir -u https://example.com -w wordlist.txt -s 200,301 -b ""

# Exclude status codes
gobuster dir -u https://example.com -w wordlist.txt -b 404,500

# Exclude response lengths
gobuster dir -u https://example.com -w wordlist.txt --exclude-length 1234
```

## Output

```bash
# Save output
gobuster dir -u https://example.com -w wordlist.txt -o results.txt

# Quiet output
gobuster dir -u https://example.com -w wordlist.txt -q

# Disable progress
gobuster dir -u https://example.com -w wordlist.txt -z

# Debug output
gobuster dir -u https://example.com -w wordlist.txt --debug
```

### Best Practices

- Keep commonly used commands available for reference.
- Adjust commands to the installed version.
- Use appropriate wordlists.
- Validate findings before reporting.
- Never execute commands against unauthorized systems.

### Notes

- Replace example targets with authorized laboratory targets.
- Replace wordlist paths with valid local paths.
- Some options are mode-specific.
- Always check `gobuster MODE --help` when uncertain.

---

# 24. Gobuster Mode Comparison Matrix

Gobuster provides several modes, each designed for a different enumeration objective.

## Mode Overview

| Mode | Main Function | Input | Output |
|---|---|---|---|
| `dir` | Directory and file enumeration | URL + Wordlist | Web paths |
| `dns` | DNS subdomain discovery | Domain + Wordlist | Resolved hostnames |
| `vhost` | Virtual host enumeration | URL + Wordlist | Potential virtual hosts |
| `fuzz` | Request fuzzing | URL + Wordlist | Response variations |
| `s3` | Amazon S3 enumeration | Wordlist | Bucket findings |
| `gcs` | Google Cloud Storage enumeration | Wordlist | Bucket findings |
| `tftp` | TFTP file enumeration | Server + Wordlist | File findings |

## Feature Comparison

| Feature | dir | dns | vhost | fuzz | s3 | gcs | tftp |
|---|---|---|---|---|---|---|---|
| Wordlist Support | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| HTTP Requests | Yes | No | Yes | Yes | Cloud HTTP | Cloud HTTP | No |
| DNS Resolution | Through HTTP client | Yes | May occur | Through HTTP client | No | No | No |
| Custom Headers | Yes | No | HTTP-related | Yes | No | No | No |
| File Extensions | Yes | No | No | Manual | No | No | No |
| Response Filtering | Yes | DNS-specific | Yes | Yes | Mode-specific | Mode-specific | Mode-specific |

## Detection Characteristics

| Mode | Primary Discovery Method | Important Consideration |
|---|---|---|
| Directory | HTTP path requests | Response filtering |
| DNS | DNS queries | Wildcard records |
| VHost | Host header testing | Baseline comparison |
| Fuzz | Request variation | Response analysis |
| S3 | Bucket name testing | Access permissions |
| GCS | Bucket name testing | Access permissions |
| TFTP | Filename requests | UDP communication |

## Recommended Use Cases

| Situation | Recommended Mode |
|---|---|
| Web application path discovery | `dir` |
| Hidden file discovery | `dir` |
| Subdomain reconnaissance | `dns` |
| Name-based web hosting discovery | `vhost` |
| Custom request testing | `fuzz` |
| Amazon cloud storage assessment | `s3` |
| Google cloud storage assessment | `gcs` |
| TFTP server file discovery | `tftp` |

## Decision Guide

```text
What do you want to discover?
             |
      +------+------+
      |             |
   Web Paths      Hostnames
      |             |
     dir        +----+----+
                |         |
               DNS      VHosts
                |         |
               dns      vhost

Other Objectives:
    |
    +-- Custom HTTP Inputs ---> fuzz
    |
    +-- Amazon Storage -------> s3
    |
    +-- Google Storage -------> gcs
    |
    +-- TFTP Files -----------> tftp
```

## Best Practices

- Understand each mode's purpose.
- Select the mode according to the discovery objective.
- Combine results carefully.
- Validate findings independently.
- Keep enumeration within authorized scope.
- Document the methodology and limitations.

## Notes

- Different modes produce different types of findings.
- No single mode replaces all other enumeration techniques.
- DNS discovery and virtual host discovery are complementary.
- Response filtering can affect visibility.
- Cloud storage discovery does not establish ownership or authorization.

---

# Final Reference

## Important Official Resources

| Resource | Link |
|---|---|
| Official Gobuster Repository | https://github.com/OJ/gobuster |
| Gobuster Releases | https://github.com/OJ/gobuster/releases |
| Gobuster README | https://github.com/OJ/gobuster/blob/master/README.md |
| SecLists | https://github.com/danielmiessler/SecLists |
| Go Documentation | https://go.dev/doc/ |

---

## Security & Authorization

Gobuster is intended for authorized security assessments, educational laboratories, and systems that users own or have explicit permission to test.

Before performing enumeration:

- Define the authorized scope.
- Respect rate limits and operational restrictions.
- Avoid disrupting production services.
- Protect credentials and sensitive information.
- Validate findings before reporting.
- Follow responsible disclosure procedures where applicable.

---

**Gobuster Master Academy**

*Learn. Enumerate. Analyze. Validate.*

**Professional Cybersecurity Documentation Series**