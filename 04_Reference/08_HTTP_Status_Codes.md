

# Gobuster Master Academy

# 04 — Reference

# Reference 08 — HTTP Status Codes

---

## Reference Information

**Reference Number:** 08

**Category:** HTTP Response Analysis  
**Difficulty:** Beginner–Intermediate  
**Estimated Reading Time:** 20–25 minutes  
**Tool:** Gobuster  
**Mode:** HTTP-Based Modes  
**Reference Type:** Technical Reference

---

# Table of Contents

1. Introduction to HTTP Status Codes
2. 1xx — Informational Responses
3. 2xx — Successful Responses
4. 3xx — Redirection Responses
5. 4xx — Client Error Responses
6. 5xx — Server Error Responses
7. Status Codes in Gobuster
8. Status Code Filtering
9. Interpreting Scan Results
10. Common Response Patterns
11. Common Mistakes
12. Practical Examples
13. Quick Reference Table
14. References

---

# 1. Introduction to HTTP Status Codes

HTTP status codes are three-digit numbers returned by a web server in response to an HTTP request.

They provide information about the result of a request.

Gobuster uses HTTP responses in its HTTP-based modes to help identify potentially interesting resources.

For example:

```text
200 OK
301 Moved Permanently
403 Forbidden
404 Not Found
500 Internal Server Error
```

Understanding these responses is essential when analyzing:

- Directory enumeration results.
- File discovery results.
- Virtual host responses.
- Fuzzing results.
- Application behavior.

## 1.1 HTTP Status Code Categories

HTTP status codes are divided into five categories.

| Range | Category | General Meaning |
|---|---|---|
| 100–199 | Informational | Request processing information |
| 200–299 | Success | Request was successfully processed |
| 300–399 | Redirection | Further action or another location |
| 400–499 | Client Error | Request could not be fulfilled |
| 500–599 | Server Error | Server encountered an error |

**Important:** A status code alone does not prove that a resource is vulnerable, accessible, or sensitive.

---

# 2. 1xx — Informational Responses

Informational responses indicate that the request has been received and the process is continuing.

These responses are less commonly encountered during ordinary Gobuster enumeration.

## 2.1 `100 Continue`

Indicates that the initial part of a request has been received and the client should continue sending the request.

## 2.2 `101 Switching Protocols`

Indicates that the server is switching protocols as requested by the client.

For example, this can occur during a WebSocket protocol upgrade.

## 2.3 `103 Early Hints`

Allows a server to send preliminary response information before the final response.

### Gobuster Relevance

Informational responses are not usually the primary results of directory enumeration.

When analyzing unusual responses, consider the complete HTTP exchange rather than interpreting an informational code in isolation.

---

# 3. 2xx — Successful Responses

The 2xx category indicates that the request was successfully received, understood, and processed.

These responses can be interesting during enumeration.

## 3.1 `200 OK`

The request succeeded.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
```

Possible interpretations:

- A page exists and was returned.
- An API endpoint responded successfully.
- The server returned a generic application page.
- A fallback page was returned for an invalid path.

**Important:** A `200` response does not automatically mean the requested resource is valid.

## 3.2 `201 Created`

The request succeeded and created a resource.

This is commonly associated with resource creation through API requests.

## 3.3 `202 Accepted`

The request was accepted for processing, but processing may not have completed.

## 3.4 `204 No Content`

The request succeeded, but the response does not contain a message body.

This can be normal behavior for APIs and certain HTTP methods.

## 3.5 `206 Partial Content`

The server is returning only part of the requested resource.

This is commonly associated with HTTP range requests.

### Gobuster Relevance

A `200` response is frequently interesting during directory enumeration, but other successful responses may also reveal valid application behavior.

Do not restrict analysis to `200` alone.

---

# 4. 3xx — Redirection Responses

The 3xx category indicates that the client needs to take additional action, often by requesting another URL.

Redirect responses can reveal application structure and canonical paths.

## 4.1 `300 Multiple Choices`

The requested resource has multiple possible representations.

## 4.2 `301 Moved Permanently`

The resource has been permanently moved to another URL.

Example:

```http
HTTP/1.1 301 Moved Permanently
Location: https://example.com/admin/
```

Possible interpretation:

- The server redirects to a canonical URL.
- A directory path may require a trailing slash.
- The application uses a different preferred URL.

## 4.3 `302 Found`

The resource is temporarily available at another URL.

Example:

```http
HTTP/1.1 302 Found
Location: /login
```

Possible interpretations:

- Authentication is required.
- The application redirects unauthenticated users.
- A temporary application route is being used.

## 4.4 `303 See Other`

Indicates that the client should retrieve another resource, commonly using GET.

## 4.5 `304 Not Modified`

Indicates that the resource has not changed according to the conditional request.

This is associated with HTTP caching.

## 4.6 `307 Temporary Redirect`

Indicates a temporary redirect while preserving the original HTTP method.

## 4.7 `308 Permanent Redirect`

Indicates a permanent redirect while preserving the original HTTP method.

### Gobuster Relevance

Redirects can be useful during directory discovery.

Example:

```text
/admin      → 301
/admin/     → 200
```

This may indicate that the application uses a trailing slash for the directory route.

Always inspect the `Location` header when investigating redirects.

---

# 5. 4xx — Client Error Responses

The 4xx category indicates that the server considers the request to contain an error or that the requested operation cannot be fulfilled.

These responses are especially important during enumeration.

## 5.1 `400 Bad Request`

The server cannot process the request because it considers the request invalid.

Possible causes:

- Invalid request syntax.
- Malformed headers.
- Invalid request body.
- Application-specific validation failure.

## 5.2 `401 Unauthorized`

The request lacks valid authentication credentials.

Despite the name, this response generally means authentication is required or failed.

Example:

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Basic realm="Restricted Area"
```

Possible interpretation:

- The resource may require authentication.
- The server may be using HTTP Basic Authentication.
- Valid credentials may be required.

## 5.3 `403 Forbidden`

The server understood the request but refuses to authorize it.

Example:

```http
HTTP/1.1 403 Forbidden
```

Possible interpretations:

- Access is restricted.
- Directory listing is disabled.
- Authentication or authorization rules block access.
- A security control is rejecting the request.

**Important:** A `403` response does not always prove that a resource exists. Some servers return `403` for nonexistent paths or blocked requests.

## 5.4 `404 Not Found`

The server cannot find the requested resource.

Example:

```http
HTTP/1.1 404 Not Found
```

This is one of the most common responses during directory enumeration.

A `404` is often used as a baseline for identifying paths that do not exist.

However, some applications return custom pages with `200` status codes instead of `404`.

## 5.5 `405 Method Not Allowed`

The HTTP method is not supported for the requested resource.

Example:

```http
HTTP/1.1 405 Method Not Allowed
Allow: GET, HEAD
```

The `Allow` header may reveal which methods are supported.

## 5.6 `406 Not Acceptable`

The server cannot provide a representation matching the request's acceptable content types or other negotiation requirements.

## 5.7 `407 Proxy Authentication Required`

Authentication is required by an intermediary proxy.

This is different from origin-server authentication.

## 5.8 `408 Request Timeout`

The server did not receive a complete request within the expected time.

## 5.9 `409 Conflict`

The request conflicts with the current state of the resource.

This is commonly encountered in APIs.

## 5.10 `410 Gone`

The resource is no longer available and the server indicates that this is likely permanent.

## 5.11 `413 Content Too Large`

The request body is larger than the server is willing or able to process.

## 5.12 `414 URI Too Long`

The requested URI is longer than the server is willing to interpret.

## 5.13 `415 Unsupported Media Type`

The server refuses to process the request because its media type is unsupported.

## 5.14 `416 Range Not Satisfiable`

The requested range cannot be provided.

## 5.15 `418 I'm a Teapot`

An intentionally humorous status code defined in an experimental context.

It is not a normal indicator of a security issue.

## 5.16 `421 Misdirected Request`

The request was directed to a server that cannot produce a response for the requested authority.

## 5.17 `422 Unprocessable Content`

The server understands the request content type and syntax but cannot process the contained instructions.

## 5.18 `423 Locked`

The requested resource is locked.

## 5.19 `424 Failed Dependency`

The request failed because it depended on another request that failed.

## 5.20 `426 Upgrade Required`

The server requires the client to use a different protocol.

## 5.21 `429 Too Many Requests`

The client has sent too many requests within a given period.

Example:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 60
```

Possible interpretations:

- Rate limiting is active.
- The server is restricting request frequency.
- Automated enumeration may be triggering a protection mechanism.

Reduce request volume and respect the server's limits.

## 5.22 `431 Request Header Fields Too Large`

The server refuses to process the request because its headers are too large.

## 5.23 `451 Unavailable For Legal Reasons`

The resource is unavailable due to legal restrictions.

### Gobuster Relevance

4xx responses should not automatically be treated as useless.

For example:

- `401` may indicate an authentication boundary.
- `403` may indicate restricted access.
- `405` may reveal supported HTTP methods.
- `429` may indicate rate limiting.
- `404` may provide a baseline for filtering.

---

# 6. 5xx — Server Error Responses

The 5xx category indicates that the server encountered an error while attempting to fulfill a request.

These responses can reveal application behavior, but they are not proof of a vulnerability.

## 6.1 `500 Internal Server Error`

The server encountered an unexpected condition.

Possible causes:

- Application exception.
- Unhandled input.
- Backend dependency failure.
- Configuration problem.

## 6.2 `501 Not Implemented`

The server does not support the functionality required to fulfill the request.

## 6.3 `502 Bad Gateway`

A gateway or proxy received an invalid response from an upstream server.

## 6.4 `503 Service Unavailable`

The server is temporarily unable to handle the request.

Possible causes:

- Maintenance.
- Resource exhaustion.
- Temporary service failure.
- Overloaded infrastructure.

## 6.5 `504 Gateway Timeout`

A gateway or proxy did not receive a timely response from an upstream server.

## 6.6 `505 HTTP Version Not Supported`

The server does not support the HTTP version used in the request.

## 6.7 `506 Variant Also Negotiates`

An internal server configuration problem occurred during transparent content negotiation.

## 6.8 `507 Insufficient Storage`

The server cannot store the representation required to complete the request.

## 6.9 `508 Loop Detected`

The server detected an infinite loop while processing a request.

## 6.10 `510 Not Extended`

Further extensions to the request are required for the server to fulfill it.

## 6.11 `511 Network Authentication Required`

The client needs to authenticate to gain network access.

### Gobuster Relevance

Repeated 5xx responses can indicate:

- An unstable application.
- An overloaded backend.
- A temporary network issue.
- An endpoint that behaves differently for specific inputs.

Before drawing conclusions, repeat the test carefully and compare the results with normal application behavior.

---

# 7. Status Codes in Gobuster

Gobuster's HTTP-based modes use response information to identify and report potential findings.

The exact filtering behavior depends on the selected mode and installed Gobuster version.

## 7.1 Directory Mode

Directory Mode commonly encounters:

```text
200 OK
204 No Content
301 Moved Permanently
302 Found
401 Unauthorized
403 Forbidden
404 Not Found
500 Internal Server Error
```

Example output:

```text
/admin              (Status: 301)
/dashboard          (Status: 200)
/backup             (Status: 403)
/missing            (Status: 404)
```

These results require further interpretation.

## 7.2 DNS Mode

DNS Mode does not use HTTP status codes to determine whether a DNS name resolves.

It relies on DNS responses and resolution behavior.

## 7.3 VHost Mode

VHost Mode uses HTTP responses to investigate how a web server responds to different Host header values.

Differences in status codes, response sizes, and headers may help identify virtual hosts.

## 7.4 Fuzz Mode

Fuzz Mode uses HTTP response behavior to compare candidate substitutions.

Status codes are only one part of the analysis.

## 7.5 S3 and GCS Modes

Cloud storage modes interact with provider-specific services.

Their results should be interpreted using the cloud provider's response behavior, rather than assuming ordinary website status-code semantics.

---

# 8. Status Code Filtering

Gobuster provides status-code filtering options in applicable HTTP modes.

Always verify the options supported by the installed version.

## 8.1 `-s, --status-codes`

Specifies which HTTP status codes should be considered.

**Example:**

```bash
gobuster dir -u https://example.com \
  -w wordlist.txt \
  -s 200,204,301,302
```

This configures Gobuster to consider the listed response codes.

## 8.2 `-b, --status-codes-blacklist`

Specifies HTTP status codes to exclude.

**Example:**

```bash
gobuster dir -u https://example.com \
  -w wordlist.txt \
  -b 404
```

This excludes responses with status code `404`.

## 8.3 Allowlist vs Blacklist

| Approach | Meaning | Example |
|---|---|---|
| Allowlist | Include selected codes | `-s 200,301,403` |
| Blacklist | Exclude selected codes | `-b 404` |

In applicable Gobuster versions, the status-code allowlist and blacklist are mutually exclusive.

Check the installed help output before combining them.

## 8.4 Status Code Ranges

Some Gobuster versions support status-code ranges.

Example:

```bash
gobuster dir -u https://example.com \
  -w wordlist.txt \
  -s 200-299,301,403
```

Confirm range syntax in the installed version.

## 8.5 Filtering Is Not Validation

Filtering changes which results are displayed or considered.

It does not prove that a response represents a real resource.

Always validate interesting results manually.

---

# 9. Interpreting Scan Results

Status codes should be analyzed alongside other response characteristics.

## 9.1 Response Length

Compare response body sizes.

Example:

```text
/admin       403   153 bytes
/backup      403   153 bytes
/config      403   153 bytes
/dashboard   200   8420 bytes
```

The identical `403` responses may indicate a common server-generated denial page.

The different `200` response deserves further investigation.

## 9.2 Response Headers

Headers can provide additional information.

Examples:

```http
Location: /login
Content-Type: application/json
Server: nginx
Allow: GET, HEAD
Retry-After: 60
```

Useful headers include:

| Header | Purpose |
|---|---|
| `Location` | Redirect destination |
| `Content-Type` | Response media type |
| `Server` | Server identification, if disclosed |
| `Allow` | Supported HTTP methods |
| `Retry-After` | Suggested retry delay |
| `WWW-Authenticate` | Authentication challenge |

Headers may be absent, modified, or generated by an intermediary.

## 9.3 Response Body

Inspect the response content when authorized.

Look for:

- Application-specific error messages.
- Login forms.
- Default server pages.
- Custom not-found pages.
- API error objects.
- Debug information.

## 9.4 Redirect Behavior

A redirect may be meaningful even when the final destination is not immediately accessible.

Record both:

- The original status code.
- The `Location` header.

## 9.5 Establish a Baseline

Before interpreting results, request a path that is expected not to exist.

For example:

```text
https://example.com/this-path-should-not-exist-12345
```

Record:

- Status code.
- Response length.
- Response headers.
- Redirect behavior.
- Response body characteristics.

Use this baseline to compare enumeration results.

---

# 10. Common Response Patterns

| Pattern | Possible Interpretation | Recommended Analysis |
|---|---|---|
| `200` with normal content | Resource or application response | Inspect content |
| `200` for every path | Possible soft 404 | Establish a baseline |
| `301` or `302` | Redirect behavior | Inspect `Location` |
| `401` | Authentication required | Inspect authentication challenge |
| `403` | Access denied | Compare with nonexistent paths |
| `404` | Resource not found | Use as a possible baseline |
| `405` | Method not allowed | Inspect `Allow` |
| `429` | Rate limiting | Reduce request frequency |
| `500` | Server-side error | Repeat carefully and inspect behavior |
| `503` | Service unavailable | Check service stability |
| `504` | Upstream timeout | Investigate network or backend behavior |

**Important:** These are possible interpretations, not definitive conclusions.

---

# 11. Common Mistakes

## 11.1 Assuming `200` Means a Valid Resource

Some applications return the same page for every path.

A `200` response may represent a soft 404.

## 11.2 Ignoring `403`

A `403` can be relevant because it may reveal an authorization boundary.

However, it does not conclusively prove that the requested path exists.

## 11.3 Treating `404` as Absolute Proof of Absence

Applications can return custom responses, rewrite requests, or hide resources behind generic error pages.

## 11.4 Ignoring Redirect Destinations

A `301` or `302` without inspecting the `Location` header can hide important routing behavior.

## 11.5 Ignoring Rate Limiting

A large number of `429` responses may indicate that the test is exceeding permitted request limits.

Do not attempt to bypass protections without explicit authorization.

## 11.6 Treating Server Errors as Vulnerabilities

A `500` response may result from ordinary application failure.

Additional evidence is needed before reporting a security issue.

## 11.7 Using Incompatible Filtering Options

Status-code allowlists and blacklists may be mutually exclusive.

Check the installed version's help output.

---

# 12. Practical Examples

All examples are intended for authorized testing environments.

## 12.1 Include Common Successful and Redirect Responses

```bash
gobuster dir -u https://example.com \
  -w wordlist.txt \
  -s 200,204,301,302
```

Purpose:

- Focuses on selected response codes.
- Includes common successful and redirect responses.

## 12.2 Exclude Not Found Responses

```bash
gobuster dir -u https://example.com \
  -w wordlist.txt \
  -b 404
```

Purpose:

- Removes ordinary `404` responses from the results.

## 12.3 Include Forbidden Responses

```bash
gobuster dir -u https://example.com \
  -w wordlist.txt \
  -s 200,301,302,403
```

Purpose:

- Includes access-denied responses for further investigation.

## 12.4 Save Results for Analysis

```bash
gobuster dir -u https://example.com \
  -w wordlist.txt \
  -o gobuster-results.txt
```

Purpose:

- Saves results for later review.
- Makes it easier to document findings.

## 12.5 Inspect a Redirect Manually

```bash
curl -I https://example.com/admin
```

Purpose:

- Retrieves response headers.
- Helps inspect status codes and redirect destinations.

## 12.6 Compare a Potential Resource with a Baseline

```bash
curl -i https://example.com/admin
```

Then compare it with a path expected not to exist:

```bash
curl -i https://example.com/this-path-should-not-exist-12345
```

Compare:

- Status code.
- Response headers.
- Response body.
- Redirect behavior.

---

# 13. Quick Reference Table

| Status Code | Meaning |
|---|---|
| `100` | Continue |
| `101` | Switching Protocols |
| `103` | Early Hints |
| `200` | OK |
| `201` | Created |
| `202` | Accepted |
| `204` | No Content |
| `206` | Partial Content |
| `301` | Moved Permanently |
| `302` | Found |
| `303` | See Other |
| `304` | Not Modified |
| `307` | Temporary Redirect |
| `308` | Permanent Redirect |
| `400` | Bad Request |
| `401` | Unauthorized |
| `403` | Forbidden |
| `404` | Not Found |
| `405` | Method Not Allowed |
| `406` | Not Acceptable |
| `407` | Proxy Authentication Required |
| `408` | Request Timeout |
| `409` | Conflict |
| `410` | Gone |
| `413` | Content Too Large |
| `414` | URI Too Long |
| `415` | Unsupported Media Type |
| `416` | Range Not Satisfiable |
| `418` | I'm a Teapot |
| `421` | Misdirected Request |
| `422` | Unprocessable Content |
| `423` | Locked |
| `424` | Failed Dependency |
| `426` | Upgrade Required |
| `429` | Too Many Requests |
| `431` | Request Header Fields Too Large |
| `451` | Unavailable For Legal Reasons |
| `500` | Internal Server Error |
| `501` | Not Implemented |
| `502` | Bad Gateway |
| `503` | Service Unavailable |
| `504` | Gateway Timeout |
| `505` | HTTP Version Not Supported |
| `506` | Variant Also Negotiates |
| `507` | Insufficient Storage |
| `508` | Loop Detected |
| `510` | Not Extended |
| `511` | Network Authentication Required |

---

# 14. References

- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 9111 — HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111)
- [IANA — HTTP Status Code Registry](https://www.iana.org/assignments/http-status-codes/http-status-codes.xhtml)
- [MDN — HTTP Response Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>04 — Reference</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

