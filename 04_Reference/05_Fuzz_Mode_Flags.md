

# Gobuster Master Academy

# 04 — Reference

# Reference 05 — Fuzz Mode Flags

---

## Reference Information

**Reference Number:** 05

**Category:** Web Application Fuzzing  
**Difficulty:** Intermediate  
**Estimated Reading Time:** 20–25 minutes  
**Tool:** Gobuster  
**Mode:** Fuzz Mode  
**Reference Type:** Technical Reference

---

# Table of Contents

1. Introduction to Fuzz Mode
2. The FUZZ Keyword
3. Target URL Configuration
4. HTTP Method Configuration
5. Request Body Configuration
6. HTTP Header Configuration
7. Response Filtering
8. Authentication and Request Configuration
9. Global Flags
10. Practical Command Examples
11. Common Mistakes
12. Operational Considerations
13. Quick Reference Table
14. References

---

# 1. Introduction to Fuzz Mode

Gobuster Fuzz Mode allows testers to replace a specific marker in HTTP requests with entries from a wordlist.

The marker is:

```text
FUZZ
```

Unlike Directory Mode, which primarily discovers paths and files, Fuzz Mode provides more flexibility over where wordlist entries are inserted.

Common use cases include:

- Discovering HTTP query parameter names.
- Testing parameter values.
- Fuzzing URL paths.
- Testing custom HTTP headers.
- Testing POST request bodies.
- Investigating application behavior.

Fuzz Mode is useful when the tester knows where to insert candidate values but does not yet know which values produce interesting responses.

---

# 2. The FUZZ Keyword

## 2.1 How FUZZ Works

Gobuster searches for the literal `FUZZ` marker in the configured request data.

Each wordlist entry replaces that marker.

Example URL:

```text
https://example.com/search?FUZZ=test
```

Wordlist:

```text
id
name
category
debug
```

Conceptual requests:

```text
https://example.com/search?id=test
https://example.com/search?name=test
https://example.com/search?category=test
https://example.com/search?debug=test
```

The marker identifies the position where Gobuster inserts each candidate.

## 2.2 Important Rules

- Include `FUZZ` in the location you want to test.
- Use a wordlist containing relevant candidates.
- Make sure the request is valid for the target application.
- Analyze response differences instead of assuming every result is meaningful.

If the marker is missing, the intended substitution cannot take place.

---

# 3. Target URL Configuration

## 3.1 `-u, --url`

Specifies the target URL.

**Syntax:**

```bash
-u <URL>
```

**Example — Path Fuzzing:**

```bash
gobuster fuzz -u https://example.com/FUZZ -w wordlist.txt
```

Possible substitutions:

```text
https://example.com/admin
https://example.com/api
https://example.com/dashboard
```

**Example — Query Parameter Name Fuzzing:**

```bash
gobuster fuzz -u 'https://example.com/search?FUZZ=test' -w parameters.txt
```

Possible substitutions:

```text
https://example.com/search?id=test
https://example.com/search?name=test
https://example.com/search?debug=test
```

**Example — Query Parameter Value Fuzzing:**

```bash
gobuster fuzz -u 'https://example.com/profile?id=FUZZ' -w values.txt
```

Possible substitutions:

```text
https://example.com/profile?id=1
https://example.com/profile?id=100
https://example.com/profile?id=admin
```

**Important:** Quote URLs containing `?`, `&`, or shell-special characters to prevent shell interpretation.

---

# 4. HTTP Method Configuration

## 4.1 `-m, --method`

Specifies the HTTP request method.

**Syntax:**

```bash
-m <METHOD>
```

Common methods include:

| Method | Purpose |
|---|---|
| GET | Retrieve a resource |
| POST | Submit data |
| PUT | Create or replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |
| HEAD | Retrieve response headers |

**Example:**

```bash
gobuster fuzz -u https://example.com/api -m POST -w wordlist.txt
```

Use the method expected by the application.

**Security Note:** Avoid testing methods that modify or delete data unless the environment is specifically designed for that test.

---

# 5. Request Body Configuration

## 5.1 `-B, --body`

Specifies the HTTP request body.

This option is useful when fuzzing POST data or other requests that contain a body.

**Syntax:**

```bash
-B "<REQUEST_BODY>"
```

**Example:**

```bash
gobuster fuzz -u https://example.com/login \
  -m POST \
  -B "username=admin&password=FUZZ" \
  -w values.txt
```

Gobuster replaces `FUZZ` with each wordlist entry.

Example request body substitutions:

```text
username=admin&password=test
username=admin&password=password123
username=admin&password=admin
```

## 5.2 JSON Request Body

JSON data can also contain the marker.

**Example:**

```bash
gobuster fuzz -u https://example.com/api/search \
  -m POST \
  -H "Content-Type: application/json" \
  -B '{"query":"FUZZ"}' \
  -w values.txt
```

This sends a JSON request body with each candidate value.

**Important:**

- Ensure the JSON syntax is valid.
- Use the correct Content-Type header.
- Understand how the application processes the submitted data.
- Use a controlled test endpoint.

---

# 6. HTTP Header Configuration

## 6.1 `-H, --headers`

Adds custom HTTP headers to requests.

**Syntax:**

```bash
-H "Header-Name: Value"
```

The `FUZZ` marker can be placed inside a header value.

**Example:**

```bash
gobuster fuzz -u https://example.com \
  -H "X-Custom-Header: FUZZ" \
  -w values.txt
```

Possible header values:

```text
X-Custom-Header: test
X-Custom-Header: admin
X-Custom-Header: internal
```

## 6.2 Multiple Headers

Multiple custom headers can be supplied by repeating the option where supported by the installed version.

**Example:**

```bash
gobuster fuzz -u https://example.com \
  -H "X-Custom-Header: FUZZ" \
  -H "Accept: application/json" \
  -w values.txt
```

## 6.3 Host Header Fuzzing

Gobuster supports fuzzing the HTTP Host header.

**Example:**

```bash
gobuster fuzz -u https://example.com \
  -H "Host: FUZZ" \
  -w hosts.txt
```

This can help investigate name-based routing behavior.

A changed response does not automatically prove that a hostname is a valid public DNS record.

---

# 7. Response Filtering

Fuzzing can generate many responses. Filtering helps reduce output and focus on potentially interesting results.

## 7.1 `-b, --status-codes-blacklist`

Excludes responses with specified HTTP status codes.

**Syntax:**

```bash
-b <CODES>
```

**Example:**

```bash
gobuster fuzz -u https://example.com/FUZZ \
  -w wordlist.txt \
  -b 404
```

This excludes responses with status code `404`.

Multiple codes can be specified:

```bash
gobuster fuzz -u https://example.com/FUZZ \
  -w wordlist.txt \
  -b 404,403
```

## 7.2 `--exclude-length`

Excludes responses based on their response-body length.

**Syntax:**

```bash
--exclude-length <LENGTH>
```

**Example:**

```bash
gobuster fuzz -u https://example.com/FUZZ \
  -w wordlist.txt \
  --exclude-length 1234
```

This excludes responses matching the configured body length.

Multiple lengths and ranges are supported in applicable Gobuster versions.

**Example:**

```bash
--exclude-length 100,200-250
```

## 7.3 Understanding False Positives

Imagine that an application returns the same generic page for every invalid request.

```text
candidate-a → 200
candidate-b → 200
candidate-c → 200
candidate-d → 200
```

The status code alone does not establish that all four candidates are valid.

Compare:

- Response length.
- Response body.
- Response headers.
- Redirect behavior.
- Application-specific messages.

Filtering should be based on observed baseline behavior.

---

# 8. Authentication and Request Configuration

Some applications require authentication or specific request headers.

## 8.1 Basic Authentication

Gobuster supports HTTP Basic Authentication configuration.

The credentials can be fuzzed by placing `FUZZ` in the appropriate credential value when supported by the request configuration.

Example request:

```text
Authorization: Basic <encoded-credentials>
```

For credential testing, use only synthetic accounts and an explicitly authorized test environment.

## 8.2 Cookies

Cookies can be supplied to maintain an authenticated or application-specific session.

Example:

```bash
gobuster fuzz -u https://example.com/profile?id=FUZZ \
  -c "session=test-session" \
  -w values.txt
```

Use a valid test session and protect session values from being exposed in logs or shared output.

## 8.3 Request Timeout

The HTTP timeout controls how long Gobuster waits for a request.

**Example:**

```bash
gobuster fuzz -u https://example.com/FUZZ \
  -w wordlist.txt \
  --timeout 10s
```

A longer timeout can help with slower test environments but may increase the total duration of a scan.

## 8.4 TLS Certificate Validation

The `-k` option disables TLS certificate validation.

**Example:**

```bash
gobuster fuzz -u https://example.com/FUZZ \
  -w wordlist.txt \
  -k
```

Use only when necessary in controlled environments.

---

# 9. Global Flags

Fuzz Mode also uses general Gobuster options.

| Flag | Purpose |
|---|---|
| `-t, --threads` | Number of concurrent threads |
| `-d, --delay` | Delay between requests |
| `-o, --output` | Save results to a file |
| `-q, --quiet` | Suppress banner and status output |
| `-z, --no-progress` | Disable progress output |
| `--no-color` | Disable colored output |
| `--debug` | Enable debug output |
| `--proxy` | Use an HTTP proxy |
| `--timeout` | Set request timeout |
| `-k` | Skip TLS certificate validation |

**Example:**

```bash
gobuster fuzz -u https://example.com/FUZZ \
  -w wordlist.txt \
  -t 10 \
  -o fuzz-results.txt
```

Check the installed version's help output for the exact available flags and aliases.

---

# 10. Practical Command Examples

All examples are intended for authorized testing environments.

## 10.1 Basic Path Fuzzing

```bash
gobuster fuzz -u https://example.com/FUZZ -w wordlist.txt
```

Purpose:

- Tests candidate URL paths.
- Replaces the `FUZZ` marker with each wordlist entry.

## 10.2 Query Parameter Name Fuzzing

```bash
gobuster fuzz -u 'https://example.com/search?FUZZ=test' \
  -w parameters.txt
```

Purpose:

- Tests possible parameter names.
- Helps identify application input fields.

## 10.3 Query Parameter Value Fuzzing

```bash
gobuster fuzz -u 'https://example.com/profile?id=FUZZ' \
  -w values.txt
```

Purpose:

- Tests candidate values.
- Helps investigate application responses to different inputs.

## 10.4 POST Body Fuzzing

```bash
gobuster fuzz -u https://example.com/api/search \
  -m POST \
  -B "query=FUZZ" \
  -w values.txt
```

Purpose:

- Places each candidate into the request body.
- Tests how the application handles different submitted values.

## 10.5 Header Fuzzing

```bash
gobuster fuzz -u https://example.com \
  -H "X-Test: FUZZ" \
  -w values.txt
```

Purpose:

- Tests custom header values.
- Helps investigate header-dependent application behavior.

## 10.6 Excluding Common Error Responses

```bash
gobuster fuzz -u https://example.com/FUZZ \
  -w wordlist.txt \
  -b 404
```

Purpose:

- Excludes responses with status code `404`.
- Reduces output when missing paths return a consistent response.

## 10.7 Excluding a Known Response Length

```bash
gobuster fuzz -u https://example.com/FUZZ \
  -w wordlist.txt \
  --exclude-length 1234
```

Purpose:

- Excludes responses matching a known baseline length.
- Helps reduce repetitive results.

## 10.8 Save Results

```bash
gobuster fuzz -u https://example.com/FUZZ \
  -w wordlist.txt \
  -o fuzz-results.txt
```

Purpose:

- Preserves output for later analysis.
- Makes repeated test runs easier to compare.

---

# 11. Common Mistakes

## 11.1 Forgetting the FUZZ Marker

Incorrect:

```bash
gobuster fuzz -u https://example.com/admin -w wordlist.txt
```

Correct:

```bash
gobuster fuzz -u https://example.com/FUZZ -w wordlist.txt
```

The marker identifies where candidate values should be inserted.

## 11.2 Incorrect Shell Quoting

Incorrect:

```bash
gobuster fuzz -u https://example.com/search?name=FUZZ&active=true -w wordlist.txt
```

Correct:

```bash
gobuster fuzz -u 'https://example.com/search?name=FUZZ&active=true' -w wordlist.txt
```

Quoting protects special characters from shell interpretation.

## 11.3 Using an Incorrect HTTP Method

A request may fail or produce unexpected responses if the application expects POST but receives GET.

Use the method required by the endpoint.

## 11.4 Invalid JSON

Incorrect JSON syntax can cause the application to reject every request.

Validate the body before beginning a fuzzing run.

## 11.5 Ignoring Baseline Responses

A server may return identical responses for valid and invalid candidates.

Establish baseline behavior before interpreting results.

## 11.6 Excessive Concurrency

Too many threads can cause:

- Rate limiting.
- Timeouts.
- Connection failures.
- Unnecessary server load.

Use conservative thread counts.

---

# 12. Operational Considerations

## 12.1 Start with a Small Wordlist

A smaller wordlist makes it easier to understand the request and response behavior.

Expand the wordlist after confirming that the configuration works.

## 12.2 Change One Variable at a Time

When investigating application behavior, keep the request configuration consistent.

For example:

1. Test parameter names.
2. Identify interesting parameters.
3. Test values for those parameters.
4. Compare response differences.

Changing several request components simultaneously makes results harder to interpret.

## 12.3 Understand the Difference Between Fuzzing and Exploitation

Fuzzing is a testing technique. It does not automatically exploit a vulnerability.

An unusual response should be investigated and validated before drawing conclusions.

## 12.4 Respect Testing Scope

Only fuzz applications and endpoints you own or are explicitly authorized to assess.

Avoid destructive request methods and production-sensitive operations.

---

# 13. Quick Reference Table

| Option | Purpose |
|---|---|
| `fuzz` | Select Fuzz Mode |
| `-u` | Target URL |
| `-w` | Wordlist |
| `FUZZ` | Substitution marker |
| `-m` | HTTP method |
| `-B` | Request body |
| `-H` | Custom HTTP header |
| `-b` | Exclude status codes |
| `--exclude-length` | Exclude response lengths |
| `-c` | Cookie configuration |
| `-a` | Custom User-Agent |
| `-t` | Thread count |
| `-d` | Request delay |
| `-o` | Output file |
| `-k` | Skip TLS certificate validation |
| `--timeout` | Request timeout |
| `--proxy` | HTTP proxy |

**Note:** Confirm option availability and aliases using:

```bash
gobuster fuzz --help
```

---

# 14. References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Official Gobuster README](https://github.com/OJ/gobuster/blob/master/README.md)
- [Gobuster Fuzz CLI Source](https://github.com/OJ/gobuster/tree/master/cli/fuzz)
- [Gobuster Fuzz Implementation](https://github.com/OJ/gobuster/tree/master/gobusterfuzz)
- [Gobuster Releases](https://github.com/OJ/gobuster/releases)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>04 — Reference</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

