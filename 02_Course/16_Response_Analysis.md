# Gobuster Master Academy

# Course 16

# HTTP Response Analysis

---

## Course Information

**Course Number:** 16

**Difficulty:** Intermediate

**Estimated Reading Time:** 35–40 minutes

**Prerequisites:** HTTP Fundamentals, HTTP Status Codes, HTTP Headers and Cookies, Authentication, Proxies and TLS

**Tool:** Gobuster

**Category:** Web Response Analysis and Enumeration

---

# Table of Contents

1. Introduction to HTTP Response Analysis
2. Anatomy of an HTTP Response
3. HTTP Status Codes and Their Meaning
4. Response Body and Content
5. Response Length Analysis
6. Displaying Response Length in Gobuster
7. Excluding Response Lengths
8. Identifying Soft 404 Responses
9. Redirect Analysis
10. Header Analysis
11. Content-Type Analysis
12. Comparing Responses
13. Wildcard Responses and Prechecks
14. False Positives and False Negatives
15. Practical Response Analysis Workflow
16. Troubleshooting
17. Practical Exercises
18. Summary
19. Final Key Takeaways
20. What's Next?

---

# 1. Introduction to HTTP Response Analysis

Gobuster sends HTTP requests to discover directories and files.

However, receiving an HTTP response does not automatically mean that a resource exists.

A server may return:

- `200 OK` for an existing page.
- `301 Moved Permanently` for a redirected resource.
- `403 Forbidden` for a restricted resource.
- `404 Not Found` for a missing resource.
- `200 OK` for a custom error page.

This is why response analysis is important.

The objective is not simply to collect HTTP status codes. It is to understand what the server is communicating.

## 1.1 Example

Imagine Gobuster sends requests for:

```text
/admin
/dashboard
/backup
/does-not-exist
```

The server responds:

```text
/admin             403
/dashboard         200
/backup            200
/does-not-exist    200
```

At first glance, all four paths appear interesting.

But suppose the response bodies are:

```text
/admin             Access denied
/dashboard         Dashboard page
/backup            Backup files
/does-not-exist    Page not found
```

The final path is a custom error page returning `200 OK`.

A status code alone would not reveal this behavior.

---

# 2. Anatomy of an HTTP Response

An HTTP response contains several important components.

Example:

```http
HTTP/1.1 200 OK
Date: Fri, 04 Dec 2026 10:00:00 GMT
Server: nginx
Content-Type: text/html; charset=UTF-8
Content-Length: 1250
Connection: keep-alive

<html>
  <body>
    <h1>Dashboard</h1>
  </body>
</html>
```

## 2.1 Response Components

| Component | Description |
|---|---|
| HTTP version | Protocol version used |
| Status code | Numeric response status |
| Reason phrase | Human-readable status description |
| Headers | Metadata about the response |
| Body | Response content |

## 2.2 Why Each Component Matters

**Status code**

Indicates the general result of the request.

**Headers**

Provide information about the server, content, caching, redirects, and other response properties.

**Body**

Contains the actual content returned by the server.

**Content-Length**

May indicate the size of the response body in bytes.

These components should be analyzed together.

---

# 3. HTTP Status Codes and Their Meaning

Status codes are the first useful indicator when analyzing Gobuster results.

## 3.1 Common Status Codes

| Status | Meaning | Possible Interpretation |
|---|---|---|
| 200 | OK | Request succeeded |
| 201 | Created | Resource created |
| 204 | No Content | Successful request without a response body |
| 301 | Moved Permanently | Permanent redirect |
| 302 | Found | Temporary redirect |
| 307 | Temporary Redirect | Redirect preserving request method |
| 308 | Permanent Redirect | Permanent redirect preserving request method |
| 400 | Bad Request | Invalid request |
| 401 | Unauthorized | Authentication required or failed |
| 403 | Forbidden | Access denied |
| 404 | Not Found | Resource not found |
| 405 | Method Not Allowed | HTTP method not supported |
| 429 | Too Many Requests | Rate limit reached |
| 500 | Internal Server Error | Server-side failure |
| 502 | Bad Gateway | Invalid upstream response |
| 503 | Service Unavailable | Service temporarily unavailable |

## 3.2 Status Codes Are Not Absolute Proof

Consider:

```text
/admin (Status: 403)
```

This does not necessarily prove that an administrator panel exists.

The server may return the same response for every inaccessible path.

Likewise:

```text
/random-path (Status: 200)
```

does not prove that the requested resource exists.

Always investigate response behavior.

## 3.3 Status Code and Content Together

A useful analysis combines:

- Status code.
- Response length.
- Response headers.
- Response body.
- Redirect destination.
- Behavior of known nonexistent paths.

---

# 4. Response Body and Content

The response body contains the content returned by the application.

It may contain:

- HTML documents.
- JSON data.
- XML documents.
- Plain text.
- Images.
- JavaScript.
- CSS.
- Error messages.

## 4.1 HTML Response

```html
<html>
  <head>
    <title>Admin Dashboard</title>
  </head>
  <body>
    <h1>Welcome Administrator</h1>
  </body>
</html>
```

This response suggests that the requested resource returned an administrator dashboard.

However, content should still be verified in context.

## 4.2 JSON Response

```json
{
  "status": "success",
  "message": "Authenticated",
  "data": {
    "role": "user"
  }
}
```

This type of response may be returned by an API endpoint.

## 4.3 Error Page

```html
<html>
  <body>
    <h1>404 - Page Not Found</h1>
    <p>The requested page does not exist.</p>
  </body>
</html>
```

The application may return this body even when its HTTP status code is `200`.

That behavior is commonly called a soft 404.

---

# 5. Response Length Analysis

Response length is a useful signal during directory enumeration.

Two different paths may return responses with identical lengths.

For example:

```text
/admin             200  [Size: 1250]
/dashboard         200  [Size: 5430]
/random-path       200  [Size: 1250]
```

The first and third responses have the same length.

This may indicate that both requests returned the same custom error page.

## 5.1 Why Response Length Matters

Response length can help identify:

- Custom 404 pages.
- Default application pages.
- Repeated error responses.
- Redirect response patterns.
- Potentially meaningful differences between resources.

However, equal lengths do not guarantee identical content.

Two different responses can have the same number of bytes.

Likewise, dynamically generated pages may have different lengths even when their structure is identical.

## 5.2 Example Comparison

| Path | Status | Length | Initial Interpretation |
|---|---:|---:|---|
| `/admin` | 200 | 1250 | Investigate |
| `/dashboard` | 200 | 5430 | Potential resource |
| `/backup` | 200 | 1250 | Investigate |
| `/missing-test` | 200 | 1250 | Possible soft 404 |

If `/missing-test` is known to be nonexistent, the repeated length may indicate that the other two responses are also error pages.

This is a hypothesis that must be verified.

---

# 6. Displaying Response Length in Gobuster

Gobuster's directory mode supports:

```text
-l, --include-length
```

This option includes the response body length in the output.

## 6.1 Basic Example

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -l
```

Example output:

```text
/admin       (Status: 403) [Size: 1250]
/dashboard   (Status: 200) [Size: 5430]
/backup      (Status: 200) [Size: 1250]
```

The length provides an additional comparison point.

## 6.2 Why Use It?

Use response length when:

- A target returns unusual status codes.
- Custom error pages are suspected.
- Multiple paths produce similar responses.
- You need to distinguish response patterns.
- You want more information in the enumeration report.

## 6.3 Hide Length Information

Modern Gobuster versions also provide:

```text
--hide-length
```

This hides the response body length in output.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  --hide-length
```

Use this when response lengths are not relevant to the current task.

---

# 7. Excluding Response Lengths

Gobuster supports excluding responses based on their body length.

The option is:

```text
--exclude-length
```

It also supports the short alias:

```text
-xl
```

## 7.1 Exclude One Length

Suppose the known error page has a response length of 1250 bytes.

Run:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  --exclude-length 1250
```

Gobuster excludes responses with that length.

## 7.2 Exclude Multiple Lengths

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  --exclude-length 1250,1300
```

## 7.3 Exclude a Range

Gobuster also supports length ranges.

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  --exclude-length 1200-1300
```

This excludes responses whose lengths fall within the specified range.

## 7.4 Important Behavior

Length exclusion is independent of the response status code.

A response matching an excluded length is ignored even if its status code would otherwise be included.

This means you should understand the response patterns before applying exclusions.

## 7.5 When Should You Use It?

Use length exclusion when:

- You have identified a repeated error response.
- The target returns a consistent default page.
- Many false positives share the same response length.
- You have verified that the excluded length does not hide meaningful resources.

Do not blindly exclude response lengths.

---

# 8. Identifying Soft 404 Responses

A soft 404 occurs when a server returns an error page without using the expected `404 Not Found` status code.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1250
```

Body:

```html
<h1>Page Not Found</h1>
<p>The requested resource does not exist.</p>
```

The status is `200 OK`, but the content indicates that the resource was not found.

## 8.1 Why Soft 404 Responses Happen

Possible reasons include:

- Custom application error handling.
- Incorrect server configuration.
- Frontend routing behavior.
- Content management system behavior.
- Reverse proxy configuration.

## 8.2 Detection Workflow

First, request a path that should not exist:

```bash
curl -i http://127.0.0.1:8080/definitely-not-a-real-page
```

Record:

- Status code.
- Response length.
- Content-Type.
- Response body.
- Redirect behavior.

Then compare it with a discovered path:

```bash
curl -i http://127.0.0.1:8080/admin
```

If both responses are similar, `/admin` may be a soft 404 rather than a real resource.

## 8.3 Important Note

A soft 404 may use dynamically generated content.

For this reason, compare the response body and structure, not just its length.

---

# 9. Redirect Analysis

Redirects indicate that the server wants the client to access another URL.

The most common redirect status codes include:

- `301 Moved Permanently`
- `302 Found`
- `303 See Other`
- `307 Temporary Redirect`
- `308 Permanent Redirect`

## 9.1 Location Header

A redirect response commonly contains a `Location` header.

Example:

```http
HTTP/1.1 302 Found
Location: /login
```

This tells the client where to navigate.

## 9.2 Inspect Redirects with curl

Without following redirects:

```bash
curl -I http://127.0.0.1:8080/admin
```

Follow redirects:

```bash
curl -IL http://127.0.0.1:8080/admin
```

The second command displays the redirect chain.

## 9.3 Redirects in Gobuster

Gobuster supports:

```text
-r, --follow-redirect
```

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -r
```

Following redirects can change the final response observed by the client.

For accurate analysis, compare results with and without redirect following.

## 9.4 Common Redirect Patterns

| Redirect Destination | Possible Meaning |
|---|---|
| `/login` | Authentication required |
| `/dashboard` | Application routing |
| `/` | Default redirect |
| HTTPS URL | HTTP-to-HTTPS redirection |
| Different hostname | Canonical host or application routing |

A redirect destination is a clue, not proof of the reason behind the redirect.

---

# 10. Header Analysis

HTTP headers provide important information about the response.

## 10.1 Important Response Headers

| Header | Purpose |
|---|---|
| `Content-Type` | Describes the response content type |
| `Content-Length` | Indicates the body length when supplied |
| `Location` | Identifies a redirect destination |
| `Server` | May identify server software |
| `Set-Cookie` | Sends cookies to the client |
| `Cache-Control` | Defines caching behavior |
| `WWW-Authenticate` | Advertises an authentication challenge |
| `Content-Encoding` | Indicates content encoding |

## 10.2 Inspect Headers with curl

```bash
curl -I http://127.0.0.1:8080/admin
```

This sends a HEAD request.

To inspect a normal GET response with headers:

```bash
curl -i http://127.0.0.1:8080/admin
```

## 10.3 Why Compare Headers?

Suppose:

```text
/admin
Server: nginx
Content-Type: text/html
```

And:

```text
/api
Server: nginx
Content-Type: application/json
```

The different Content-Type values may indicate that the paths are handled by different application components.

Headers can help you understand how the application behaves.

They should not be treated as definitive proof of backend architecture.

---

# 11. Content-Type Analysis

The `Content-Type` header identifies the media type of the response body.

Examples:

```http
Content-Type: text/html
```

```http
Content-Type: application/json
```

```http
Content-Type: text/plain
```

```http
Content-Type: application/xml
```

## 11.1 Common Content Types

| Content-Type | Typical Content |
|---|---|
| `text/html` | HTML pages |
| `application/json` | JSON API responses |
| `text/plain` | Plain text |
| `application/xml` | XML documents |
| `text/css` | CSS stylesheets |
| `application/javascript` | JavaScript |
| `image/png` | PNG image |
| `application/pdf` | PDF document |

## 11.2 Example Analysis

Consider:

```text
/admin      text/html
/api        application/json
/robots.txt text/plain
```

This suggests that the discovered paths return different types of content.

Use this information to determine which resources deserve further inspection.

## 11.3 Inspect Content-Type

```bash
curl -s -D - -o /dev/null \
  http://127.0.0.1:8080/api
```

This displays response headers without printing the response body.

---

# 12. Comparing Responses

Response comparison is one of the most useful techniques when investigating ambiguous results.

## 12.1 Compare Status Codes

Example:

```text
/admin       403
/dashboard   200
/backup      404
```

Different status codes suggest different server behavior.

However, status codes alone are insufficient.

## 12.2 Compare Response Lengths

```text
/admin       1250 bytes
/dashboard   5430 bytes
/backup      1250 bytes
```

The matching lengths may indicate similar responses.

## 12.3 Compare Response Bodies

Save two responses:

```bash
curl -s \
  http://127.0.0.1:8080/admin \
  -o admin.html
```

```bash
curl -s \
  http://127.0.0.1:8080/definitely-missing \
  -o missing.html
```

Compare them:

```bash
diff -u admin.html missing.html
```

If the responses are identical, `/admin` may be returning the same error page as the nonexistent path.

## 12.4 Compare Response Headers

```bash
curl -s -D admin-headers.txt \
  -o /dev/null \
  http://127.0.0.1:8080/admin
```

```bash
curl -s -D missing-headers.txt \
  -o /dev/null \
  http://127.0.0.1:8080/definitely-missing
```

Compare:

```bash
diff -u admin-headers.txt missing-headers.txt
```

This can reveal differences in redirects, cookies, content types, and other response metadata.

---

# 13. Wildcard Responses and Prechecks

Some applications return similar responses for paths that do not exist.

This can create false positives during enumeration.

Gobuster performs a precheck to detect certain wildcard response behaviors in directory mode.

## 13.1 Example

Imagine these requests:

```text
/random-one
/random-two
/random-three
```

All return:

```http
HTTP/1.1 200 OK
Content-Length: 1250
```

This may indicate that the server returns a generic page for nonexistent paths.

## 13.2 Gobuster Wildcard Detection

Gobuster may detect that the target returns a status code matching the configured positive response criteria for nonexistent paths.

It can then report a wildcard-related error during its precheck.

## 13.3 Force Execution

Gobuster provides:

```text
--force
```

This allows execution to continue when certain prechecks fail.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  --force
```

Use this only after understanding the precheck warning.

Continuing does not make the results reliable automatically.

## 13.4 Exclude a Known Wildcard Length

If the generic response has a known body length:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  --exclude-length 1250
```

This may help remove repeated generic responses.

---

# 14. False Positives and False Negatives

A false positive is a result that appears meaningful but is not actually a valid discovery.

A false negative occurs when a real resource is not detected.

## 14.1 False Positive Examples

- A custom 404 page returns `200`.
- A generic error page returns `403`.
- Multiple nonexistent paths return identical responses.
- A reverse proxy returns a default page for unknown paths.
- An authentication gateway redirects every path to a login page.

## 14.2 False Negative Examples

- The server returns a status code excluded by your configuration.
- A real resource has a response length that you excluded.
- The resource requires authentication.
- The wordlist does not contain the path.
- The application only accepts a particular HTTP method.
- The server applies access restrictions.

## 14.3 Reducing False Positives

1. Test a known nonexistent path.
2. Record its response behavior.
3. Compare discovered paths against the baseline.
4. Inspect response headers.
5. Compare response bodies.
6. Examine redirects.
7. Apply exclusions only after verification.

## 14.4 Reducing False Negatives

1. Use an appropriate wordlist.
2. Verify authentication requirements.
3. Review status-code filters.
4. Review response-length exclusions.
5. Inspect redirect behavior.
6. Check whether the application requires a specific request configuration.

---

# 15. Practical Response Analysis Workflow

Use this workflow when reviewing Gobuster results.

## Step 1: Run a Baseline Enumeration

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -l
```

Record the results.

## Step 2: Request a Known Nonexistent Path

```bash
curl -i \
  http://127.0.0.1:8080/definitely-not-a-real-resource
```

This establishes a baseline response.

## Step 3: Compare Interesting Results

For example:

```bash
curl -i \
  http://127.0.0.1:8080/admin
```

Compare:

- Status.
- Headers.
- Content-Type.
- Body length.
- Body content.

## Step 4: Investigate Redirects

```bash
curl -IL \
  http://127.0.0.1:8080/admin
```

Record the redirect chain.

## Step 5: Identify Generic Responses

If multiple paths return the same response, investigate whether they are generic error pages.

## Step 6: Apply Exclusions

Only after identifying the pattern:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -l \
  --exclude-length 1250
```

## Step 7: Re-run and Verify

Review the filtered output.

Manually inspect important findings before reporting them as valid resources.

## Step 8: Document Your Findings

Record:

- Discovered path.
- HTTP status code.
- Response length.
- Content-Type.
- Redirect destination.
- Authentication requirements.
- Verification result.
- Confidence level.

---

# 16. Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Too many 200 responses | Soft 404 or wildcard behavior | Compare against a nonexistent path |
| Too many 403 responses | Generic access-denied behavior | Inspect response bodies and headers |
| No useful results | Incorrect status filters | Review positive and negative status codes |
| Real paths disappear | Overly broad length exclusion | Review excluded lengths |
| Same length for many paths | Shared error template | Compare actual response bodies |
| Different lengths for identical pages | Dynamic content | Compare page structure and stable sections |
| Unexpected redirects | Authentication or routing behavior | Inspect Location headers |
| Gobuster stops during precheck | Wildcard response detected | Investigate the baseline before considering `--force` |
| API results look empty | Different content type or application behavior | Inspect response headers and body |

---

# 17. Practical Exercises

Complete these exercises using an application you own or an authorized lab.

## Exercise 1: Understand HTTP Responses

Answer:

1. What are the main components of an HTTP response?
2. What does the status code represent?
3. What information do response headers provide?
4. Why should the response body be inspected?

## Exercise 2: Response Length

Run:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -l
```

Answer:

1. What does `-l` display?
2. Why can two paths have the same response length?
3. Does equal response length prove identical content?
4. How can you verify the response bodies?

## Exercise 3: Exclude Response Lengths

Run:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  --exclude-length 1250
```

Answer:

1. What does `--exclude-length` do?
2. Can you exclude multiple lengths?
3. Can you exclude a range?
4. Why can excluding the wrong length hide valid resources?

## Exercise 4: Identify a Soft 404

Request a nonexistent path:

```bash
curl -i \
  http://127.0.0.1:8080/this-path-should-not-exist
```

Answer:

1. What status code does the server return?
2. What does the response body contain?
3. Does the response indicate a real resource?
4. Why is this called a soft 404?

## Exercise 5: Analyze Redirects

Run:

```bash
curl -IL \
  http://127.0.0.1:8080/admin
```

Answer:

1. Which header identifies the redirect destination?
2. What is the difference between 301 and 302?
3. Why might an authentication system redirect a request?
4. How can redirect following affect Gobuster results?

## Exercise 6: Compare Responses

Save two responses:

```bash
curl -s \
  http://127.0.0.1:8080/admin \
  -o admin.html
```

```bash
curl -s \
  http://127.0.0.1:8080/definitely-missing \
  -o missing.html
```

Compare:

```bash
diff -u admin.html missing.html
```

Answer:

1. Are the responses identical?
2. What differences do you observe?
3. Could the discovered path be a false positive?
4. What additional evidence would you collect?

## Exercise 7: Wildcard Detection

Answer:

1. What is a wildcard response?
2. Why can wildcard behavior create false positives?
3. What does Gobuster's precheck attempt to identify?
4. What does `--force` change?
5. Why should you investigate the warning before continuing?

## Exercise 8: Create a Response Analysis Report

Prepare a report containing:

- Target URL.
- Gobuster command.
- Discovered paths.
- Status codes.
- Response lengths.
- Content-Type values.
- Redirect destinations.
- Baseline response for a nonexistent path.
- False-positive observations.
- Verified findings.

---

# 18. Summary

In this lesson, you learned how to analyze HTTP responses during Gobuster enumeration.

You explored:

- HTTP response structure.
- Status codes.
- Response headers and bodies.
- Response length.
- Gobuster's `-l` option.
- Response-length exclusions.
- Soft 404 behavior.
- Redirect analysis.
- Content-Type inspection.
- Response comparison.
- Wildcard detection.
- False positives and false negatives.
- A practical response analysis workflow.

The most important lesson is that an HTTP response must be interpreted in context.

A status code or response length alone is not enough to confirm that a resource exists.

---

# 19. Final Key Takeaways

✓ HTTP responses contain a status line, headers, and potentially a body.

✓ Status codes indicate the general result of an HTTP request.

✓ Response bodies provide information about the actual content returned.

✓ Response length is useful for identifying repeated response patterns.

✓ Gobuster's `-l` option displays response body length.

✓ `--exclude-length` filters responses by body length.

✓ Equal response lengths do not guarantee identical content.

✓ A soft 404 can return `200 OK` while displaying an error page.

✓ The `Location` header identifies a redirect destination.

✓ Content-Type helps identify the format of a response.

✓ Gobuster performs prechecks for certain wildcard response behaviors.

✓ `--force` allows execution to continue after certain precheck failures.

✓ False positives and false negatives must be considered during enumeration.

✓ Always compare discovered paths against a known nonexistent path.

✓ Verify important findings manually before reporting them.

---

# 20. What's Next?

In the next lesson, we will explore filtering and exclusions.

You will learn how to control Gobuster output using status-code filters, blacklist rules, response-length exclusions, and other filtering techniques.

**Next Lesson:** `17_Filtering_and_Exclusions.md`

---

## References

- [Gobuster – Official GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster – Directory Mode Options](https://github.com/OJ/gobuster/blob/master/cli/dir/dir.go)
- [Gobuster – Directory Enumeration Implementation](https://github.com/OJ/gobuster/blob/master/gobusterdir/gobusterdir.go)
- [RFC 9110 – HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
- [MDN – HTTP Response Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
- [MDN – Content-Length](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Length)
- [MDN – Content-Type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Type)
- [curl – Documentation](https://curl.se/docs/)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Improve
</p>