

# Gobuster Master Academy

# 04 — Reference

# Reference 02 — Directory Mode Flags

---

## Reference Information

**Reference Number:** 02

**Category:** Directory Enumeration Options  
**Difficulty:** Intermediate  
**Estimated Reading Time:** 30–35 minutes  
**Tool:** Gobuster  
**Mode:** Directory (`dir`)  
**Reference Type:** Mode-Specific Command-Line Reference

---

# Table of Contents

1. Introduction
2. Directory Mode Syntax
3. Target URL
4. File Extensions
5. Extension Files
6. HTTP Status Code Filtering
7. Status Code Blacklist
8. Response Length Filtering
9. Directory Slash Handling
10. Redirect Handling
11. Expanded Output
12. Response Length Display
13. Status Display
14. Custom HTTP Headers
15. Cookies
16. Basic Authentication
17. HTTP Method
18. User-Agent
19. TLS Certificate Validation
20. Proxy Configuration
21. Timeout
22. Backup File Discovery
23. Practical Command Examples
24. Common Mistakes
25. Quick Reference Table
26. Verification Commands
27. References

---

# 1. Introduction

Gobuster Directory Mode discovers directories and files on HTTP and HTTPS web servers.

It works by combining:

- A target URL.
- A wordlist.
- Optional file extensions.
- HTTP request configuration.
- Response filtering rules.

Example:

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt
```

Directory Mode provides additional flags that control how requests are constructed and how responses are interpreted.

This reference focuses exclusively on Directory Mode options.

---

# 2. Directory Mode Syntax

General syntax:

```bash
gobuster dir [flags]
```

Basic command:

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt
```

The following sections explain the available mode-specific options.

**Version note:** Gobuster flags can change between releases. The commands in this document follow the current upstream CLI structure. Verify the installed binary using `gobuster dir --help`.

---

# 3. Target URL

**Short Flag:** `-u`

**Long Flag:** `--url`

**Type:** String

**Purpose:** Specifies the target URL.

## Syntax

```bash
-u <URL>
```

## Examples

HTTP:

```bash
-u http://example.com
```

HTTPS:

```bash
-u https://example.com
```

Target with a path:

```bash
-u https://example.com/application
```

## Full Command

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt
```

## Important Notes

- Include the URL scheme (`http://` or `https://`).
- Use a target within the authorized scope.
- A target path can change where enumeration begins.
- Ensure the target is reachable before starting.

---

# 4. File Extensions

**Short Flag:** `-x`

**Long Flag:** `--extensions`

**Type:** String

**Purpose:** Specifies file extensions to test.

## Syntax

```bash
-x <extension1,extension2,...>
```

## Example

```bash
-x php,html,js,txt
```

## Full Command

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -x php,html,js,txt
```

## How It Works

Suppose the wordlist contains:

```text
admin
login
config
```

With:

```bash
-x php,html
```

Gobuster can test candidates such as:

```text
/admin
/admin.php
/admin.html

/login
/login.php
/login.html

/config
/config.php
/config.html
```

The exact request behavior depends on the wordlist entry and extension handling.

## Common Extensions

| Extension | Typical File Type |
|---|---|
| `php` | PHP application |
| `html` | HTML document |
| `htm` | HTML document |
| `js` | JavaScript |
| `css` | Stylesheet |
| `txt` | Text file |
| `json` | JSON data |
| `xml` | XML document |
| `asp` | Classic ASP |
| `aspx` | ASP.NET Web Forms |
| `bak` | Backup file |
| `zip` | ZIP archive |
| `old` | Older file copy |
| `conf` | Configuration file |

## Important Notes

- Extensions increase the number of candidate requests.
- Use extensions relevant to the target technology.
- Do not assume a file exists just because its extension is common.

---

# 5. Extension Files

**Short Flag:** `-X`

**Long Flag:** `--extensions-file`

**Type:** String

**Purpose:** Reads file extensions from a separate file.

## Example Extension File

Create:

```text
extensions.txt
```

Contents:

```text
php
html
js
txt
json
xml
```

## Command

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -X extensions.txt
```

## When to Use It

Extension files are useful when:

- Working with many extensions.
- Reusing extension configurations.
- Maintaining consistent assessments.
- Separating wordlists from extension settings.

## Important Notes

Check the expected extension format using:

```bash
gobuster dir --help
```

Do not assume that an extension file accepts arbitrary formatting.

---

# 6. HTTP Status Code Filtering

**Short Flag:** `-s`

**Long Flag:** `--status-codes`

**Type:** String

**Purpose:** Specifies positive HTTP status codes to display.

## Syntax

```bash
-s <code1,code2,...>
```

## Example

```bash
-s 200,301,302,403
```

## Full Command

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -s 200,301,302,403
```

## Common Status Codes

| Status | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 301 | Moved Permanently |
| 302 | Found |
| 307 | Temporary Redirect |
| 308 | Permanent Redirect |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

## Status Code Ranges

Gobuster supports status-code ranges in relevant versions.

Example:

```bash
-s 200,300-399,403
```

This selects:

- HTTP 200.
- HTTP 300 through 399.
- HTTP 403.

## Important Notes

A status code does not independently establish whether a resource contains sensitive information.

Always validate findings within the authorized scope.

---

# 7. Status Code Blacklist

**Short Flag:** `-b`

**Long Flag:** `--status-codes-blacklist`

**Type:** String

**Purpose:** Excludes specified HTTP status codes.

## Example

```bash
-b 404
```

## Full Command

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -b 404
```

## Multiple Codes

```bash
-b 404,403
```

## Status Codes vs. Blacklist

| Option | Purpose |
|---|---|
| `-s` | Select positive status codes |
| `-b` | Exclude negative status codes |

## Important Behavior

When a blacklist is explicitly configured, it takes precedence over the positive status-code configuration.

For example:

```bash
-s 200,301,302 -b 404
```

The blacklist configuration overrides the positive status-code list.

Do not combine these flags unless you understand the precedence behavior of your installed version.

---

# 8. Response Length Filtering

**Long Flag:** `--exclude-length`

**Short Alias:** `--xl`

**Type:** Integer values or ranges, depending on the version.

**Purpose:** Excludes responses based on their body length.

## Example

```bash
--exclude-length 1234
```

## Multiple Lengths

```bash
--exclude-length 1234,5678
```

## Length Ranges

```bash
--exclude-length 1000-1500
```

## Full Command

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  --exclude-length 1234
```

## Why It Matters

Some applications return the same custom error page for nonexistent paths.

For example:

```text
/random-path-1 -> 200
/random-path-2 -> 200
/random-path-3 -> 200
```

All responses may have an identical body length.

Filtering that baseline length can reduce false positives.

## Important Notes

- Response length is not proof of content similarity.
- Different pages can have identical lengths.
- Dynamic pages can change length between requests.
- Determine the baseline before applying filters.
- The filtering option may ignore status-code distinctions for excluded lengths.

---

# 9. Directory Slash Handling

**Short Flag:** `-f`

**Long Flag:** `--add-slash`

**Type:** Boolean

**Purpose:** Appends a trailing slash to requests.

## Example

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -f
```

## Request Comparison

Without the option:

```text
/admin
/dashboard
/uploads
```

With the option:

```text
/admin/
/dashboard/
/uploads/
```

## When to Use It

This option may be useful when:

- The application distinguishes directory-style paths.
- The server expects trailing slashes.
- You are evaluating redirect behavior.

## Important Notes

Not every application requires trailing slashes.

Test the behavior before enabling this option.

---

# 10. Redirect Handling

**Short Flag:** `-r`

**Long Flag:** `--follow-redirect`

**Type:** Boolean

**Purpose:** Follows HTTP redirects.

## Example

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -r
```

## Redirect Example

A request to:

```text
/admin
```

may return:

```http
HTTP/1.1 301 Moved Permanently
Location: /admin/
```

With redirect following enabled, Gobuster follows the redirect.

## Common Redirect Status Codes

- 301
- 302
- 303
- 307
- 308

## Important Notes

Redirect following can affect the response observed during enumeration.

Always distinguish between:

- The original response.
- The redirect destination.
- The final response.

---

# 11. Expanded Output

**Short Flag:** `-e`

**Long Flag:** `--expanded`

**Type:** Boolean

**Purpose:** Displays full URLs instead of relative paths.

## Example

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -e
```

## Output Comparison

Without expanded mode:

```text
/admin
/login
/uploads
```

With expanded mode:

```text
https://example.com/admin
https://example.com/login
https://example.com/uploads
```

## When to Use It

- Multi-target assessments.
- Result collection.
- Reporting.
- Log processing.
- Comparing multiple target URLs.

---

# 12. Response Length Display

**Short Flag:** `-l`

**Long Flag:** `--include-length`

**Type:** Boolean

**Purpose:** Includes response body length in the output.

## Example

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -l
```

## Example Output

```text
/admin (Status: 200) [Size: 1250]
/login (Status: 200) [Size: 2480]
/backup (Status: 403) [Size: 310]
```

The values are illustrative.

## Why It Matters

Response length can help identify:

- Similar error pages.
- Potentially interesting responses.
- Redirect differences.
- Unusual application behavior.

It should be combined with status codes and manual validation.

---

# 13. Status Display

**Short Flag:** `-n`

**Long Flag:** `--no-status`

**Type:** Boolean

**Purpose:** Hides HTTP status codes in the output.

## Example

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -n
```

## Output Comparison

Normal output:

```text
/admin (Status: 200)
/login (Status: 302)
```

With `-n`:

```text
/admin
/login
```

## When to Use It

This option is useful when only discovered paths are needed.

For security analysis, retaining status codes is generally more informative.

---

# 14. Custom HTTP Headers

**Short Flag:** `-H`

**Long Flag:** `--headers`

**Type:** Repeatable string option

**Purpose:** Adds custom HTTP headers to requests.

## Syntax

```bash
-H 'Header-Name: value'
```

## Example

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -H 'X-Assessment: authorized'
```

## Multiple Headers

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -H 'X-Assessment: authorized' \
  -H 'Accept: application/json'
```

## Common Headers

| Header | Purpose |
|---|---|
| `Accept` | Preferred response format |
| `Authorization` | Authentication information |
| `Content-Type` | Request body media type |
| `Cookie` | Cookie information |
| `User-Agent` | Client identification |
| `X-Forwarded-For` | Forwarding-related metadata |
| `Referer` | Referring URL |

## Important Notes

- Header names should follow HTTP conventions.
- Use appropriate quoting in your shell.
- Do not expose real credentials in shared command examples.
- Some headers may be rejected or modified by intermediaries.

---

# 15. Cookies

**Short Flag:** `-c`

**Long Flag:** `--cookies`

**Type:** String

**Purpose:** Sends cookies with HTTP requests.

## Example

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -c 'session=example-session'
```

## Multiple Cookies

```bash
-c 'session=example-session; preference=dark'
```

## Typical Use Cases

- Authenticated testing.
- Session-based applications.
- Authorized user-level enumeration.
- Testing access differences between roles.

## Important Notes

A valid session cookie may provide access to sensitive application functionality.

Treat session values as secrets.

Never commit real session cookies to GitHub or include them in public reports.

---

# 16. Basic Authentication

Directory Mode supports HTTP Basic Authentication.

**Username Flag:** `-U`

**Long:** `--username`

**Password Flag:** `-P`

**Long:** `--password`

## Example

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -U testuser \
  -P 'LabPassword123!'
```

## When to Use It

- Authorized Basic Authentication testing.
- Protected lab applications.
- Testing resources available to a specific account.

## Security Notes

- Avoid hardcoding production credentials.
- Be careful with shell history.
- Prefer a controlled lab account.
- Use HTTPS when transmitting credentials.
- Never test credentials against systems without permission.

---

# 17. HTTP Method

**Short Flag:** `-m`

**Long Flag:** `--method`

**Type:** String

**Default:** `GET`

**Purpose:** Selects the HTTP request method.

## Example

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -m GET
```

## Other HTTP Methods

| Method | General Purpose |
|---|---|
| GET | Retrieve a resource |
| HEAD | Retrieve response headers |
| POST | Submit data |
| PUT | Create or replace a resource |
| DELETE | Request resource deletion |
| OPTIONS | Discover supported communication options |
| PATCH | Apply partial modifications |

## Important Warning

Changing the HTTP method can change application behavior.

Methods such as PUT, POST, PATCH, and DELETE may modify application state.

Only use potentially state-changing methods when the assessment explicitly authorizes them.

---

# 18. User-Agent

**Short Flag:** `-a`

**Long Flag:** `--useragent`

**Type:** String

**Purpose:** Sets the User-Agent header.

## Example

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -a 'Gobuster-Academy-Lab'
```

## Typical Use Cases

- Controlled compatibility testing.
- Identifying application behavior.
- Reproducing specific client conditions.
- Authorized testing environments.

## Important Notes

A custom User-Agent does not make traffic anonymous.

It only changes the client identification string.

---

# 19. TLS Certificate Validation

**Short Flag:** `-k`

**Long Flag:** `--no-tls-validation`

**Type:** Boolean

**Purpose:** Skips TLS certificate validation.

## Example

```bash
gobuster dir \
  -u https://lab.example.com \
  -w wordlist.txt \
  -k
```

## When It May Be Needed

- Self-signed certificates.
- Internal lab environments.
- Controlled testing with private certificate authorities.

## Security Warning

Disabling certificate validation weakens TLS security.

It should not be used casually against production systems.

Prefer installing or trusting the correct certificate chain.

---

# 20. Proxy Configuration

**Long Flag:** `--proxy`

**Type:** String

**Purpose:** Routes requests through a proxy.

## Example

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  --proxy http://127.0.0.1:8080
```

## Common Proxy Types

| Proxy | Example |
|---|---|
| HTTP | `http://127.0.0.1:8080` |
| HTTPS | `https://proxy.example.com:8443` |
| SOCKS5 | `socks5://127.0.0.1:1080` |

Support depends on the installed Gobuster version and its HTTP client configuration.

## Typical Use Cases

- Authorized traffic inspection.
- Debugging requests.
- Controlled lab environments.
- Proxy-based security testing.

## Important Notes

Ensure that the proxy supports the scheme and protocol required by the target.

---

# 21. Timeout

**Long Flag:** `--timeout`

**Type:** Duration

**Default:** Commonly 10 seconds in current Directory Mode implementations.

**Purpose:** Controls the HTTP request timeout.

## Example

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  --timeout 15s
```

## Other Examples

```bash
--timeout 5s
```

```bash
--timeout 30s
```

## Timeout vs. Delay

| Option | Purpose |
|---|---|
| `--timeout` | Maximum waiting time for a request |
| `--delay` | Wait between requests per thread |

These options solve different problems.

---

# 22. Backup File Discovery

**Short Flag:** `-db`

**Long Flag:** `--discover-backup`

**Type:** Boolean

**Purpose:** Searches for backup-file variations after discovering a file.

## Example

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  --discover-backup
```

## Potential Backup Naming Patterns

```text
config.php
config.php.bak
config.php.old
config.php.orig
config.php.save
```

## Why It Matters

Backup files may accidentally expose:

- Old application source code.
- Configuration details.
- Database connection settings.
- Development artifacts.
- Sensitive application data.

## Important Notes

Backup discovery can generate additional requests.

Use it only within an authorized scope.

---

# 23. Practical Command Examples

The following examples are intended for authorized lab targets.

## Example 1 — Basic Directory Enumeration

```bash
gobuster dir \
  -u https://lab.example.com \
  -w common.txt
```

## Example 2 — Extension Enumeration

```bash
gobuster dir \
  -u https://lab.example.com \
  -w common.txt \
  -x php,html,txt,json
```

## Example 3 — Status Code Selection

```bash
gobuster dir \
  -u https://lab.example.com \
  -w common.txt \
  -s 200,301,302,403
```

## Example 4 — Response Length Analysis

```bash
gobuster dir \
  -u https://lab.example.com \
  -w common.txt \
  -l
```

## Example 5 — Custom Headers

```bash
gobuster dir \
  -u https://lab.example.com \
  -w common.txt \
  -H 'X-Assessment: authorized'
```

## Example 6 — Authenticated Enumeration

```bash
gobuster dir \
  -u https://lab.example.com \
  -w common.txt \
  -c 'session=lab-session'
```

## Example 7 — Redirect Handling

```bash
gobuster dir \
  -u https://lab.example.com \
  -w common.txt \
  -r
```

## Example 8 — Proxy-Based Enumeration

```bash
gobuster dir \
  -u https://lab.example.com \
  -w common.txt \
  --proxy http://127.0.0.1:8080
```

## Example 9 — Controlled Enumeration

```bash
gobuster dir \
  -u https://lab.example.com \
  -w common.txt \
  -t 5 \
  --delay 500ms \
  --timeout 15s \
  -o directory-results.txt
```

## Example 10 — Backup Discovery

```bash
gobuster dir \
  -u https://lab.example.com \
  -w common.txt \
  --discover-backup
```

---

# 24. Common Mistakes

## Mistake 1 — Confusing `-s` and `-b`

- `-s` selects positive status codes.
- `-b` excludes status codes.

## Mistake 2 — Using Too Many Extensions

Every additional extension can increase request volume.

**Solution:** Select extensions relevant to the target.

## Mistake 3 — Ignoring Response Length

Custom error pages can create false positives.

**Solution:** Establish a baseline and evaluate response lengths.

## Mistake 4 — Using `-k` Everywhere

Skipping TLS validation removes an important security check.

**Solution:** Prefer a valid certificate chain.

## Mistake 5 — Exposing Authentication Data

Cookies and passwords may appear in command history or logs.

**Solution:** Use dedicated lab credentials and protect sensitive values.

## Mistake 6 — Following Every Redirect Without Analysis

Redirects can change the effective destination.

**Solution:** Understand the redirect chain and target scope.

## Mistake 7 — Using State-Changing HTTP Methods

PUT, POST, PATCH, and DELETE may alter application data.

**Solution:** Use them only when explicitly authorized.

## Mistake 8 — Assuming All Flags Exist in Every Release

Gobuster evolves.

**Solution:** Verify:

```bash
gobuster dir --help
```

---

# 25. Quick Reference Table

| Flag | Long Option | Description |
|---|---|---|
| `-u` | `--url` | Target URL |
| `-x` | `--extensions` | File extensions |
| `-X` | `--extensions-file` | Extension file |
| `-s` | `--status-codes` | Positive status codes |
| `-b` | `--status-codes-blacklist` | Excluded status codes |
| — | `--exclude-length` | Exclude response lengths |
| `-f` | `--add-slash` | Append trailing slash |
| `-r` | `--follow-redirect` | Follow redirects |
| `-e` | `--expanded` | Display full URLs |
| `-l` | `--include-length` | Display response length |
| `-n` | `--no-status` | Hide status codes |
| `-H` | `--headers` | Custom HTTP headers |
| `-c` | `--cookies` | Send cookies |
| `-U` | `--username` | Basic Auth username |
| `-P` | `--password` | Basic Auth password |
| `-m` | `--method` | HTTP method |
| `-a` | `--useragent` | Custom User-Agent |
| `-k` | `--no-tls-validation` | Skip TLS validation |
| — | `--proxy` | HTTP/SOCKS proxy |
| — | `--timeout` | HTTP timeout |
| `-db` | `--discover-backup` | Discover backup variations |

---

# 26. Verification Commands

Use the following commands to inspect your installed version.

## Version

```bash
gobuster version
```

## Directory Mode Help

```bash
gobuster dir --help
```

## General Help

```bash
gobuster help
```

## Save Help Output

Linux:

```bash
gobuster dir --help > gobuster-dir-help.txt
```

PowerShell:

```powershell
gobuster dir --help | Out-File gobuster-dir-help.txt
```

Compare your installed help output against this reference before using an unfamiliar flag.

---

# 27. References

- [Official Gobuster Repository](https://github.com/OJ/gobuster)
- [Gobuster Directory Mode CLI Source](https://github.com/OJ/gobuster/blob/master/cli/dir/dir.go)
- [Gobuster Directory Mode Implementation](https://github.com/OJ/gobuster/tree/master/gobusterdir)
- [Gobuster Releases](https://github.com/OJ/gobuster/releases)
- [HTTP Semantics — RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)
- [HTTP Status Codes — MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>04 — Reference</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

