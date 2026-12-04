

# Gobuster Master Academy

# 04 — Reference

# Reference 12 — Response Filtering

---

## Reference Information

**Reference Number:** 12

**Category:** HTTP Response Analysis and Filtering  
**Difficulty:** Intermediate  
**Estimated Reading Time:** 20–25 minutes  
**Tool:** Gobuster  
**Mode:** Primarily Directory Mode  
**Reference Type:** Technical Reference

---

# Table of Contents

1. Introduction
2. Understanding HTTP Responses
3. HTTP Status Code Filtering
4. Allowlist and Blacklist
5. Response Length Filtering
6. Excluding Specific Response Lengths
7. Wildcard Responses
8. Redirect Handling
9. Filtering Strategies
10. Practical Command Examples
11. Troubleshooting
12. Common Mistakes
13. Security Considerations
14. Quick Reference Table
15. References

---

# 1. Introduction

Response filtering is an important part of web content enumeration.

When Gobuster sends requests, the target server returns HTTP responses. These responses contain information such as:

- HTTP status codes
- Response body length
- Redirect locations
- Response headers
- Server behavior

Not every response indicates that a resource exists.

For example, some applications return `200 OK` even when the requested path does not exist. Other applications return the same response length for many unrelated paths.

Response filtering helps reduce noise and identify potentially interesting results.

The goal is not simply to collect responses. It is to distinguish meaningful behavior from normal application behavior.

---

# 2. Understanding HTTP Responses

An HTTP response contains a status line, headers, and optionally a response body.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1250

<html>
<body>
<h1>Welcome</h1>
</body>
</html>
```

Important response properties include:

| Property | Description |
|---|---|
| Status Code | Indicates the HTTP response status |
| Content-Length | Declared response body size |
| Response Body | Content returned by the server |
| Location | Redirect destination |
| Content-Type | Type of returned content |
| Server | Server identification header, if provided |

Gobuster uses response behavior to report and filter discovered paths.

---

# 3. HTTP Status Code Filtering

HTTP status codes are three-digit values grouped into five categories.

| Range | Category | Meaning |
|---|---|---|
| 1xx | Informational | Request processing information |
| 2xx | Success | Request was successfully processed |
| 3xx | Redirection | Additional action or redirection |
| 4xx | Client Error | Request could not be fulfilled |
| 5xx | Server Error | Server encountered an error |

## 3.1 Common Status Codes

| Status Code | Meaning |
|---|---|
| `200` | OK |
| `201` | Created |
| `204` | No Content |
| `301` | Moved Permanently |
| `302` | Found |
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

A status code alone does not prove whether a resource is interesting or accessible.

For example, a `403` response may indicate that a path exists but access is denied. However, some applications also return `403` for unrelated or nonexistent paths.

## 3.2 Allowlist Status Codes

An allowlist specifies which response status codes should be included.

Gobuster Directory Mode supports:

```bash
-s, --status-codes
```

Example:

```bash
gobuster dir \
  -u http://target.local \
  -w common.txt \
  -s 200,204,301,302,307,401,403
```

This configures Gobuster to include the specified status codes.

## 3.3 Blacklist Status Codes

A blacklist specifies which response status codes should be excluded.

Gobuster Directory Mode supports:

```bash
-b, --status-codes-blacklist
```

Example:

```bash
gobuster dir \
  -u http://target.local \
  -w common.txt \
  -b 404
```

This excludes responses with the specified status code.

## 3.4 Allowlist vs Blacklist

| Feature | Allowlist | Blacklist |
|---|---|---|
| Option | `-s` | `-b` |
| Purpose | Include selected codes | Exclude selected codes |
| Example | `200,301,403` | `404` |
| Strategy | Explicit selection | Exclusion-based filtering |

**Important:** Gobuster versions may have different defaults and validation behavior. Check the installed version's help output before combining status-code options.

---

# 4. Allowlist and Blacklist

Allowlist and blacklist filtering determine which HTTP responses Gobuster reports.

## 4.1 Allowlist Example

```bash
gobuster dir \
  -u http://target.local \
  -w common.txt \
  -s 200,301,302,403
```

Useful when you want to focus on a defined set of response codes.

## 4.2 Blacklist Example

```bash
gobuster dir \
  -u http://target.local \
  -w common.txt \
  -b 404
```

Useful when you want to exclude a known response code.

## 4.3 Choosing a Strategy

Use an allowlist when:

- You know which status codes are relevant.
- You want explicit control over reported results.
- The target has predictable response behavior.

Use a blacklist when:

- You want to remove a known uninteresting response.
- You want to retain other response categories for analysis.
- The target has several potentially relevant response codes.

Do not assume that one strategy is always better.

---

# 5. Response Length Filtering

Response length can help distinguish valid resources from generic error pages.

Consider these example responses:

| Requested Path | Status | Response Length |
|---|---:|---:|
| `/admin` | 200 | 2450 |
| `/login` | 200 | 3100 |
| `/random-path` | 200 | 2450 |
| `/dashboard` | 200 | 5200 |

The `/random-path` response has the same length as `/admin`.

This may indicate that the application returns a generic response for nonexistent paths.

Response length is useful as a comparison signal, but it does not establish that two responses contain identical content.

## 5.1 Excluding a Response Length

Gobuster Directory Mode supports:

```bash
--exclude-length
```

Example:

```bash
gobuster dir \
  -u http://target.local \
  -w common.txt \
  --exclude-length 2450
```

This excludes responses with the specified body length.

## 5.2 Excluding Multiple Lengths

Multiple response lengths can be supplied as a comma-separated list.

Example:

```bash
gobuster dir \
  -u http://target.local \
  -w common.txt \
  --exclude-length 2450,3100
```

Check the installed version's help for the accepted syntax.

## 5.3 When to Use Length Filtering

Length filtering may help when:

- The server returns a generic `200 OK` page.
- Missing resources have a consistent response size.
- The application has predictable error pages.
- A scan produces many similar responses.

Avoid excluding a length without first checking whether legitimate resources use the same size.

---

# 6. Excluding Specific Response Lengths

Length-based filtering is useful when the target produces a repeatable baseline response.

A baseline response is the response returned for a path that is expected not to exist.

## 6.1 Establish a Baseline

In an authorized lab, request a deliberately nonexistent path:

```text
https://target.local/this-path-should-not-exist
```

Observe:

- Status code
- Response length
- Response body
- Redirect behavior

Suppose the response length is consistently `2450`.

You can test excluding that length:

```bash
gobuster dir \
  -u https://target.local \
  -w common.txt \
  --exclude-length 2450
```

## 6.2 Verify the Baseline

Do not rely on a single request.

Repeat the baseline check with several nonexistent paths.

If the response length changes between requests, possible explanations include:

- Dynamic page content
- Request identifiers
- Timestamps
- Session-specific data
- Randomized error messages

A changing baseline makes simple length filtering less reliable.

---

# 7. Wildcard Responses

A wildcard response occurs when a server or application responds similarly to many paths, including paths that do not exist.

Example:

```text
/admin        → 200 OK
/random       → 200 OK
/not-real     → 200 OK
/anything     → 200 OK
```

This behavior can produce misleading enumeration results.

## 7.1 Why Wildcard Responses Matter

Without proper analysis, Gobuster may report many paths that are not actual resources.

Possible causes include:

- Single-page application routing
- Custom error pages
- Reverse proxy configuration
- Catch-all application routes
- Web server fallback behavior

## 7.2 Identifying Wildcard Behavior

Compare several nonexistent paths.

Example:

```text
https://target.local/random-one
https://target.local/random-two
https://target.local/random-three
```

Compare their:

- Status codes
- Response lengths
- Response bodies
- Redirect destinations

If the responses are consistently similar, investigate whether the application uses wildcard routing.

## 7.3 Handling Wildcard Responses

Possible approaches:

1. Establish a reliable baseline.
2. Compare response lengths.
3. Inspect response bodies manually.
4. Exclude known generic response lengths when appropriate.
5. Use another discovery technique to validate results.

Do not automatically assume every `200 OK` response represents a valid resource.

---

# 8. Redirect Handling

Redirects are HTTP responses that instruct a client to access another location.

Common redirect status codes include:

- `301`
- `302`
- `303`
- `307`
- `308`

Gobuster Directory Mode provides:

```bash
-r, --follow-redirect
```

This enables following redirects.

## 8.1 Example Without Following Redirects

A request to:

```text
/admin
```

May return:

```http
HTTP/1.1 301 Moved Permanently
Location: /admin/
```

Gobuster can report the redirect response without following it.

## 8.2 Example With Redirect Following

```bash
gobuster dir \
  -u https://target.local \
  -w common.txt \
  -r
```

This enables redirect following for supported HTTP requests.

## 8.3 When Redirect Following Is Useful

Redirect following may help when:

- Directories redirect to trailing-slash versions.
- Applications redirect to canonical URLs.
- HTTP requests redirect to another route.
- The final response provides more useful information.

## 8.4 Redirect Considerations

Following redirects can affect how results are interpreted.

Consider:

- Redirect destinations.
- Authentication behavior.
- Cross-host redirects.
- Redirect loops.
- Changes in response status and content.

A redirect does not automatically prove that the destination is accessible.

---

# 9. Filtering Strategies

A good filtering strategy begins with understanding normal target behavior.

## 9.1 Start Without Aggressive Filtering

Run an initial scan and observe the responses.

Example:

```bash
gobuster dir \
  -u https://target.local \
  -w common.txt
```

Record the most common status codes and response lengths.

## 9.2 Identify Generic Responses

Test several nonexistent paths.

Compare the results with paths discovered by Gobuster.

## 9.3 Apply Status Code Filtering

Choose an allowlist or blacklist based on the target's response behavior.

## 9.4 Apply Length Filtering

Exclude a known generic response length only after validating the baseline.

## 9.5 Review Interesting Results

Do not rely entirely on automatic filtering.

Manually inspect unusual:

- Status codes
- Response lengths
- Redirects
- Paths
- Response behavior

## 9.6 Keep an Unfiltered Baseline

When possible, preserve the original scan output.

This makes it easier to revisit results if filtering removes something important.

---

# 10. Practical Command Examples

All examples are intended for authorized lab environments.

## Example 1 — Include Selected Status Codes

```bash
gobuster dir \
  -u https://target.local \
  -w common.txt \
  -s 200,301,302,403
```

Purpose:

- Focuses on selected response codes.
- Reduces unrelated output.

## Example 2 — Exclude Not Found Responses

```bash
gobuster dir \
  -u https://target.local \
  -w common.txt \
  -b 404
```

Purpose:

- Excludes responses with status code `404`.

## Example 3 — Exclude a Generic Response Length

```bash
gobuster dir \
  -u https://target.local \
  -w common.txt \
  --exclude-length 2450
```

Purpose:

- Removes responses matching the specified body length.

## Example 4 — Exclude Multiple Response Lengths

```bash
gobuster dir \
  -u https://target.local \
  -w common.txt \
  --exclude-length 2450,3100
```

Purpose:

- Excludes multiple known response lengths.

## Example 5 — Follow Redirects

```bash
gobuster dir \
  -u https://target.local \
  -w common.txt \
  -r
```

Purpose:

- Follows HTTP redirects.

## Example 6 — Combined Filtering

```bash
gobuster dir \
  -u https://target.local \
  -w common.txt \
  -b 404 \
  --exclude-length 2450 \
  -r
```

Purpose:

- Excludes `404` responses.
- Excludes a known generic response length.
- Follows redirects.

**Note:** Combined options should be checked against the installed Gobuster version. Status-code allowlist and blacklist options may have precedence or compatibility constraints.

---

# 11. Troubleshooting

## 11.1 Too Many Results

Possible causes:

- Wildcard responses.
- Generic application pages.
- Broad wordlists.
- Missing response filtering.

Recommended actions:

1. Test nonexistent paths.
2. Compare response lengths.
3. Inspect response bodies.
4. Establish a baseline.
5. Apply appropriate filtering.

## 11.2 No Results

Possible causes:

- Overly restrictive status-code filtering.
- Incorrect response-length exclusion.
- Wrong target URL.
- Authentication requirements.
- Network or server errors.

Recommended actions:

1. Review the command.
2. Check the target manually.
3. Temporarily remove filters.
4. Inspect the server response.
5. Verify the selected Gobuster mode.

## 11.3 Unexpected 200 Responses

Possible causes:

- Single-page application fallback.
- Custom error handling.
- Wildcard routing.
- Reverse proxy behavior.

Recommended action:

Compare several nonexistent paths before interpreting the results.

## 11.4 Results Disappear After Length Filtering

Possible cause:

A legitimate resource may share the excluded response length.

Recommended action:

Remove the length filter and inspect the original responses.

## 11.5 Redirect Results Are Confusing

Possible causes:

- Multiple redirect stages.
- Cross-host redirects.
- Canonical URL handling.
- Authentication redirects.

Recommended action:

Inspect the redirect destination and compare behavior with redirect following disabled.

---

# 12. Common Mistakes

## 12.1 Treating Every 200 Response as Valid

A `200 OK` response can contain a generic error page.

Always compare the response content and baseline behavior.

## 12.2 Ignoring 403 Responses

A `403 Forbidden` response may be relevant during enumeration.

Do not automatically discard it without understanding the target.

## 12.3 Filtering Without a Baseline

Excluding response lengths without checking normal server behavior can hide legitimate results.

Establish a baseline first.

## 12.4 Using Too Many Filters

Combining aggressive filters can remove useful information.

Start with minimal filtering and increase it gradually.

## 12.5 Ignoring Redirect Destinations

A redirect can reveal important application behavior.

Review the destination rather than focusing only on the status code.

## 12.6 Assuming Response Length Means Identical Content

Two responses can have the same length but different content.

Length is a useful signal, not definitive proof.

## 12.7 Ignoring Version Differences

Gobuster options and defaults can change between versions.

Check the installed help output before relying on a command.

---

# 13. Security Considerations

Response filtering is useful during authorized security assessments because it helps identify potentially exposed resources without treating every response as meaningful.

Consider the following:

- Do not bypass access controls without authorization.
- Do not interpret a `403` response as permission to access a resource.
- Avoid excessive request rates.
- Preserve original scan results.
- Validate findings before reporting vulnerabilities.
- Avoid collecting sensitive data unnecessarily.

Filtering improves analysis, but it does not replace manual verification.

---

# 14. Quick Reference Table

| Option | Description |
|---|---|
| `-s` | Include selected status codes |
| `-b` | Exclude selected status codes |
| `--exclude-length` | Exclude responses with specified body lengths |
| `-r` | Follow redirects |
| `-o` | Save scan output |
| `-q` | Suppress banner and progress output |

## Common Status Codes

| Code | Meaning |
|---|---|
| `200` | OK |
| `301` | Moved Permanently |
| `302` | Found |
| `403` | Forbidden |
| `404` | Not Found |
| `500` | Internal Server Error |

## Essential Commands

Status-code allowlist:

```bash
gobuster dir -u https://target.local -w common.txt -s 200,301,403
```

Status-code blacklist:

```bash
gobuster dir -u https://target.local -w common.txt -b 404
```

Length filtering:

```bash
gobuster dir -u https://target.local -w common.txt --exclude-length 2450
```

Redirect following:

```bash
gobuster dir -u https://target.local -w common.txt -r
```

Mode help:

```bash
gobuster dir --help
```

---

# 15. References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster README](https://github.com/OJ/gobuster#readme)
- [MDN — HTTP Response Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
- [MDN — HTTP Redirections](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Redirections)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>04 — Reference</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

