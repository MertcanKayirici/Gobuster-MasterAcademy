

# Gobuster Master Academy

# 04 — Reference

# Reference 04 — VHost Mode Flags

---

## Reference Information

**Reference Number:** 04

**Category:** Virtual Host Enumeration  
**Difficulty:** Intermediate  
**Estimated Reading Time:** 15–20 minutes  
**Tool:** Gobuster  
**Mode:** VHost Mode  
**Reference Type:** Technical Reference

---

# Table of Contents

1. Introduction to VHost Mode
2. VHost Mode Syntax
3. Target Configuration
4. Wordlist Configuration
5. Status Code Filtering
6. HTTP Request Configuration
7. TLS and Redirect Options
8. Global Flags
9. Practical Command Examples
10. Common Mistakes
11. Operational Considerations
12. Quick Reference Table
13. References

---

# 1. Introduction to VHost Mode

Gobuster's Virtual Host (VHost) mode helps identify virtual hosts configured on a web server.

A single IP address can host multiple websites. The web server uses the HTTP `Host` header to determine which website should handle a request.

For example:

```text
192.0.2.10
 ├── example.com
 ├── admin.example.com
 ├── dev.example.com
 └── staging.example.com
```

These websites may share the same IP address while serving different content.

VHost enumeration tests candidate hostnames against a target web server and analyzes the responses.

## 1.1 VHost vs DNS Enumeration

| Feature | DNS Mode | VHost Mode |
|---|---|---|
| Main purpose | Discover DNS records | Discover virtual hosts |
| Protocol | DNS | HTTP/HTTPS |
| Main interaction | DNS queries | HTTP requests |
| Target | Domain and DNS resolver | Web server |
| Typical result | Subdomains and IP addresses | Candidate virtual hosts |

A hostname discovered through VHost mode is not necessarily a publicly resolvable DNS record. The web server may recognize it internally.

---

# 2. VHost Mode Syntax

The general command structure is:

```bash
gobuster vhost -u <URL> -w <WORDLIST>
```

Example:

```bash
gobuster vhost -u https://example.com -w subdomains.txt
```

The command contains:

- `vhost`: Selects Virtual Host mode.
- `-u`: Specifies the target URL.
- `-w`: Specifies the wordlist.

Gobuster generates candidate hostnames and sends HTTP requests to the target.

---

# 3. Target Configuration

## 3.1 `-u, --url`

Specifies the target URL.

**Syntax:**

```bash
-u <URL>
```

**Example:**

```bash
gobuster vhost -u http://192.0.2.10 -w subdomains.txt
```

You can also use a domain:

```bash
gobuster vhost -u https://example.com -w subdomains.txt
```

**Important:**

- Use a valid URL.
- Include the correct protocol.
- Ensure the target is reachable.
- Use a target you are authorized to test.

---

# 4. Wordlist Configuration

## 4.1 `-w, --wordlist`

Specifies the wordlist containing candidate virtual hostnames.

**Syntax:**

```bash
-w <WORDLIST>
```

**Example:**

```bash
gobuster vhost -u http://192.0.2.10 -w /usr/share/wordlists/dirb/common.txt
```

A simplified wordlist might contain:

```text
admin
dev
staging
test
api
portal
internal
```

Gobuster uses these entries to construct candidate hostnames.

For example, with a target domain of `example.com`, candidates may include:

```text
admin.example.com
dev.example.com
staging.example.com
test.example.com
```

The exact hostname construction depends on the VHost implementation and the target configuration.

**Best Practice:**

Choose wordlists that match the target's technology, size, and testing scope.

---

# 5. Status Code Filtering

## 5.1 `-s, --status-codes`

Specifies HTTP status codes considered interesting.

**Syntax:**

```bash
-s <CODES>
```

**Example:**

```bash
gobuster vhost -u http://192.0.2.10 -w subdomains.txt -s 200,301,302
```

Common HTTP status codes:

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 301 | Moved Permanently |
| 302 | Found |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |

A response code alone does not prove that a virtual host exists. Analyze the response body, headers, redirects, and baseline behavior.

**Important:** Verify the installed Gobuster version's filtering behavior before relying on a particular status-code configuration.

---

# 6. HTTP Request Configuration

VHost enumeration relies on HTTP requests. Request configuration can affect the responses returned by the server.

## 6.1 `-H, --headers`

Adds custom HTTP headers to requests.

**Syntax:**

```bash
-H "Header: Value"
```

**Example:**

```bash
gobuster vhost -u http://192.0.2.10 -w subdomains.txt -H "User-Agent: GobusterAcademy"
```

Multiple headers can be supplied by repeating the option where supported by the installed version.

Example:

```bash
gobuster vhost -u http://192.0.2.10 -w subdomains.txt \
  -H "User-Agent: GobusterAcademy" \
  -H "Accept: text/html"
```

**Use Cases:**

- Testing applications that require specific headers.
- Simulating a browser-like request.
- Investigating applications with header-based routing.

Do not assume that changing a header will bypass authentication or access controls.

## 6.2 `-a, --useragent`

Sets the HTTP User-Agent value.

**Syntax:**

```bash
-a "<USER_AGENT>"
```

**Example:**

```bash
gobuster vhost -u http://192.0.2.10 -w subdomains.txt -a "Mozilla/5.0"
```

The User-Agent identifies the client making the request.

---

# 7. TLS and Redirect Options

## 7.1 `-k, --no-tls-validation`

Skips TLS certificate validation.

**Syntax:**

```bash
-k
```

**Example:**

```bash
gobuster vhost -u https://example.com -w subdomains.txt -k
```

This can be useful in authorized test environments using self-signed or otherwise untrusted certificates.

**Security Note:**

Disabling certificate validation reduces connection security. Use it only when necessary in a controlled testing environment.

## 7.2 `-r, --follow-redirect`

Enables following HTTP redirects.

**Syntax:**

```bash
-r
```

**Example:**

```bash
gobuster vhost -u http://example.com -w subdomains.txt -r
```

Redirect behavior can affect the response observed during enumeration.

Compare results with and without redirect following when investigating unexpected responses.

---

# 8. Global Flags

VHost mode also uses several general Gobuster options.

| Flag | Description |
|---|---|
| `-t, --threads` | Number of concurrent threads |
| `-d, --delay` | Delay between requests |
| `-o, --output` | Write results to a file |
| `-q, --quiet` | Suppress banner and status output |
| `-v, --verbose` | Display additional information |
| `-z, --no-progress` | Disable progress output |
| `-e, --expanded` | Display full URLs |
| `-n, --no-status` | Do not print status codes |
| `--no-color` | Disable colored output |
| `--timeout` | HTTP timeout |
| `--proxy` | Use an HTTP proxy |
| `--debug` | Enable debug output |

Check the installed version's help output because available options and aliases may differ between releases.

**Example:**

```bash
gobuster vhost -u http://192.0.2.10 -w subdomains.txt -t 20 -o vhost-results.txt
```

---

# 9. Practical Command Examples

All examples below are intended for systems you own or have explicit permission to test.

## 9.1 Basic VHost Enumeration

```bash
gobuster vhost -u http://example.com -w subdomains.txt
```

Purpose:

- Starts VHost enumeration.
- Uses the specified wordlist.
- Tests candidate virtual hosts against the target.

## 9.2 Enumeration Against an IP Address

```bash
gobuster vhost -u http://192.0.2.10 -w subdomains.txt
```

Purpose:

- Sends requests to a known server IP.
- Tests candidate hostnames against that server.

## 9.3 Save Results

```bash
gobuster vhost -u http://example.com -w subdomains.txt -o vhost-results.txt
```

Purpose:

- Saves the output for later analysis.
- Makes it easier to compare multiple test runs.

## 9.4 Adjust Thread Count

```bash
gobuster vhost -u http://example.com -w subdomains.txt -t 10
```

Purpose:

- Limits concurrent requests.
- Helps control request volume.

## 9.5 Use a Custom User-Agent

```bash
gobuster vhost -u http://example.com -w subdomains.txt -a "Mozilla/5.0"
```

Purpose:

- Changes the User-Agent header.
- Helps investigate applications that respond differently to client identifiers.

## 9.6 Test an HTTPS Target

```bash
gobuster vhost -u https://example.com -w subdomains.txt
```

If the authorized test environment uses an untrusted certificate:

```bash
gobuster vhost -u https://example.com -w subdomains.txt -k
```

---

# 10. Common Mistakes

## 10.1 Using an Incorrect Target URL

Incorrect:

```bash
gobuster vhost -u example.com -w subdomains.txt
```

Correct:

```bash
gobuster vhost -u https://example.com -w subdomains.txt
```

The target should be provided as a valid URL.

## 10.2 Using an Unsuitable Wordlist

A wordlist containing unrelated entries can produce noisy results.

Use a wordlist appropriate to the target and the scope of the assessment.

## 10.3 Treating Every Response as a Valid Virtual Host

A web server may return the same response for unknown hostnames.

A matching status code does not automatically confirm a virtual host.

Investigate:

- Response length.
- Response body.
- HTTP headers.
- Redirect destinations.
- Differences from the baseline response.

## 10.4 Ignoring Redirects

Some virtual hosts redirect to another hostname or application path.

Inspect the `Location` header and compare redirect behavior.

## 10.5 Using Too Many Threads

High concurrency can:

- Increase server load.
- Cause request timeouts.
- Trigger rate limiting.
- Produce unstable results.

Start with a conservative thread count.

---

# 11. Operational Considerations

## 11.1 Baseline Analysis

Before interpreting results, understand how the target responds to an unknown hostname.

A baseline comparison helps distinguish real virtual hosts from default server responses.

## 11.2 Response Analysis

Do not rely on a single response attribute.

Consider multiple signals:

| Signal | Why It Matters |
|---|---|
| Status code | Indicates the HTTP response category |
| Response length | May reveal different content |
| Response body | Can identify different applications |
| Server headers | May reveal server configuration |
| Redirect destination | May expose routing behavior |
| TLS behavior | May differ between hostnames |

## 11.3 Authorization

VHost enumeration sends requests to a web server.

Only perform testing against:

- Your own infrastructure.
- Dedicated training environments.
- Systems covered by explicit authorization.
- Bug bounty targets within their published scope.

---

# 12. Quick Reference Table

| Option | Purpose |
|---|---|
| `vhost` | Select VHost mode |
| `-u` | Target URL |
| `-w` | Wordlist |
| `-s` | Status-code selection |
| `-H` | Custom HTTP header |
| `-a` | Custom User-Agent |
| `-r` | Follow redirects |
| `-k` | Skip TLS certificate validation |
| `-t` | Thread count |
| `-d` | Request delay |
| `-o` | Output file |
| `-q` | Quiet mode |
| `-v` | Verbose output |
| `-z` | Disable progress |
| `--timeout` | Request timeout |
| `--proxy` | HTTP proxy |

**Note:** This table is a practical overview. Confirm exact option availability and aliases with the installed Gobuster version.

---

# 13. References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Official Gobuster README](https://github.com/OJ/gobuster/blob/master/README.md)
- [Gobuster CLI Source Code](https://github.com/OJ/gobuster/tree/master/cli)
- [Gobuster VHost Plugin Source](https://github.com/OJ/gobuster/tree/master/gobustervhost)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>04 — Reference</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

