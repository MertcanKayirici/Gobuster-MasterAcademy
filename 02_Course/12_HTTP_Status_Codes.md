# Gobuster Master Academy

# Course 12

# HTTP Status Codes

---

## Course Information

**Course Number:** 12

**Difficulty:** Beginner – Intermediate

**Estimated Reading Time:** 25–30 minutes

**Prerequisites:** HTTP Fundamentals, Command Syntax, Output and Reporting

**Tool:** Gobuster

**Category:** HTTP Response Analysis and Enumeration

---

# Table of Contents

1. Introduction to HTTP Status Codes
2. Understanding Status Code Classes
3. Informational Responses (1xx)
4. Successful Responses (2xx)
5. Redirection Responses (3xx)
6. Client Error Responses (4xx)
7. Server Error Responses (5xx)
8. Important Status Codes for Gobuster
9. Status Codes and Directory Enumeration
10. Status Code Filtering in Gobuster
11. False Positives and Custom Error Pages
12. Practical HTTP Status Code Analysis
13. Troubleshooting Status Code Problems
14. Practical Exercises
15. Summary
16. Final Key Takeaways
17. What's Next?

---

# 1. Introduction to HTTP Status Codes

An HTTP status code is a three-digit number returned by a web server to describe the result of an HTTP request.

For example:

```http
HTTP/1.1 200 OK
```

The status code is:

```text
200
```

It indicates that the request succeeded.

Another example:

```http
HTTP/1.1 404 Not Found
```

The status code is:

```text
404
```

It indicates that the requested resource was not found.

## 1.1 Why Status Codes Matter

Status codes are particularly important during web enumeration.

When Gobuster sends requests to candidate paths, the server returns HTTP responses.

Gobuster uses response information to determine which results should be displayed according to its configuration.

For example:

```text
/admin       (Status: 200)
/login       (Status: 302)
/backup      (Status: 403)
/unknown     (Status: 404)
```

These results have different meanings.

Understanding them helps you distinguish potentially interesting resources from ordinary responses.

---

# 2. Understanding Status Code Classes

HTTP status codes are divided into five major classes.

The first digit identifies the response category.

| Range | Category | General Meaning |
|---|---|---|
| 100–199 | Informational | Request processing information |
| 200–299 | Successful | Request succeeded |
| 300–399 | Redirection | Further action is required |
| 400–499 | Client Error | Request cannot be fulfilled |
| 500–599 | Server Error | Server failed to fulfill the request |

## 2.1 Status Code Structure

Consider:

```text
403
```

Its components are:

```text
4 → Client Error
03 → Specific status within the category
```

The first digit determines the class. The last two digits do not have an additional general categorization role.

## 2.2 Important Rule

An HTTP status code describes the result of an HTTP request.

It does not automatically establish:

- Whether a resource contains sensitive information.
- Whether a directory is accessible.
- Whether authentication can be bypassed.
- Whether a server is vulnerable.
- Whether the application is secure.

Always interpret the response in its application context.

---

# 3. Informational Responses (1xx)

The 1xx category represents informational responses.

These are interim responses sent before the final response.

## 3.1 Common Informational Codes

| Code | Name | Meaning |
|---|---|---|
| 100 | Continue | The server indicates that the client may continue sending the request |
| 101 | Switching Protocols | The server agrees to switch protocols |
| 102 | Processing | The server has received and is processing the request |
| 103 | Early Hints | The server provides preliminary information before the final response |

## 3.2 Example: 100 Continue

```http
HTTP/1.1 100 Continue
```

This response indicates that the client can continue sending the request content.

## 3.3 Example: 101 Switching Protocols

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
```

This indicates that the server is switching to another protocol, such as WebSocket.

## 3.4 Relevance to Gobuster

Informational responses are generally not the primary focus of directory enumeration.

Gobuster users will more commonly analyze final responses in the 2xx, 3xx, 4xx, and 5xx categories.

---

# 4. Successful Responses (2xx)

The 2xx category indicates that the request was successfully received, understood, and accepted.

These responses are important during enumeration because they may indicate that a requested resource exists and is accessible.

## 4.1 200 OK

<badge color="success">Important</badge>

```http
HTTP/1.1 200 OK
Content-Type: text/html
```

The request succeeded.

Example Gobuster result:

```text
/admin (Status: 200)
```

Possible interpretation:

- The server returned a successful response.
- The requested path may be valid.
- The resource may be accessible.

**Important:** A `200 OK` response does not guarantee that the resource exists as a distinct file or directory. Custom fallback pages can return `200` for nonexistent paths.

## 4.2 201 Created

```http
HTTP/1.1 201 Created
Location: /api/users/10
```

The request succeeded and resulted in a new resource being created.

This is commonly encountered in APIs.

## 4.3 202 Accepted

```http
HTTP/1.1 202 Accepted
```

The request has been accepted for processing, but processing may not be complete.

## 4.4 204 No Content

```http
HTTP/1.1 204 No Content
```

The request succeeded, but the response does not contain content.

## 4.5 206 Partial Content

```http
HTTP/1.1 206 Partial Content
Content-Range: bytes 0-99/1000
```

The server is returning part of a resource, commonly in response to a range request.

## 4.6 2xx Summary

| Code | Name | Meaning |
|---|---|---|
| 200 | OK | Request succeeded |
| 201 | Created | Resource created |
| 202 | Accepted | Request accepted for processing |
| 204 | No Content | Successful response without content |
| 206 | Partial Content | Partial resource returned |

**Gobuster perspective:** A successful status code is worth investigating, but the response body, path, and application behavior also matter.

---

# 5. Redirection Responses (3xx)

The 3xx category indicates that additional action is needed to complete the request.

Redirects are common in web applications.

## 5.1 301 Moved Permanently

<badge color="info">Important</badge>

```http
HTTP/1.1 301 Moved Permanently
Location: /admin/
```

The requested resource has been assigned a permanent new URI.

Example:

```text
/admin (Status: 301)
```

The server may be redirecting `/admin` to `/admin/`.

This often happens when the application expects a trailing slash.

## 5.2 302 Found

<badge color="info">Important</badge>

```http
HTTP/1.1 302 Found
Location: /login
```

The server is temporarily redirecting the request.

Possible reasons:

- The user is not authenticated.
- The application redirects to a login page.
- The resource has a temporary location.

A `302` response should be investigated rather than automatically treated as a successful discovery.

## 5.3 303 See Other

```http
HTTP/1.1 303 See Other
Location: /result
```

The client is directed to retrieve another resource, commonly using GET.

## 5.4 304 Not Modified

```http
HTTP/1.1 304 Not Modified
```

The resource has not changed relative to the client's conditional request.

This response is commonly associated with caching.

## 5.5 307 Temporary Redirect

```http
HTTP/1.1 307 Temporary Redirect
Location: /new-location
```

The resource is temporarily available at another URI.

Unlike a typical 302 response, a 307 redirect preserves the request method.

## 5.6 308 Permanent Redirect

```http
HTTP/1.1 308 Permanent Redirect
Location: /new-location
```

The resource has a permanent new URI.

A 308 redirect preserves the request method.

## 5.7 3xx Summary

| Code | Name | Meaning |
|---|---|---|
| 301 | Moved Permanently | Permanent redirect |
| 302 | Found | Temporary redirect |
| 303 | See Other | Redirect to another resource |
| 304 | Not Modified | Cached representation remains valid |
| 307 | Temporary Redirect | Temporary redirect preserving method |
| 308 | Permanent Redirect | Permanent redirect preserving method |

## 5.8 Redirect Analysis in Gobuster

Suppose Gobuster returns:

```text
/admin (Status: 301)
```

Use curl to inspect the response:

```bash
curl -I http://127.0.0.1:8080/admin
```

Possible response:

```http
HTTP/1.1 301 Moved Permanently
Location: /admin/
```

You can then inspect the destination:

```bash
curl -I http://127.0.0.1:8080/admin/
```

This helps determine whether the redirect leads to an accessible resource.

---

# 6. Client Error Responses (4xx)

The 4xx category indicates that the server believes the request cannot be fulfilled because of a client-side problem or restriction.

These codes are particularly important during web enumeration.

## 6.1 400 Bad Request

```http
HTTP/1.1 400 Bad Request
```

The server cannot or will not process the request because it considers the request invalid.

Possible causes:

- Malformed request syntax.
- Invalid request framing.
- Invalid routing information.
- Application-specific validation.

## 6.2 401 Unauthorized

<badge color="warning">Important</badge>

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Basic realm="Restricted"
```

The request lacks valid authentication credentials for the requested resource.

This may indicate that the resource requires authentication.

A `401` response is not proof that a resource is completely inaccessible or that authentication can be bypassed.

## 6.3 403 Forbidden

<badge color="warning">Important</badge>

```http
HTTP/1.1 403 Forbidden
```

The server understood the request but refuses to fulfill it.

Possible reasons:

- Access restrictions.
- Insufficient permissions.
- Server configuration rules.
- Application authorization policies.

Example Gobuster result:

```text
/admin (Status: 403)
```

This is potentially interesting.

A `403` response may indicate that the server recognizes the path but restricts access. However, it can also be generated by firewalls, reverse proxies, or custom application behavior.

Do not assume that a `403` always confirms a real directory.

## 6.4 404 Not Found

<badge color="danger">Important</badge>

```http
HTTP/1.1 404 Not Found
```

The server did not find a current representation for the target resource, or is unwilling to disclose that one exists.

Example:

```text
/random-path (Status: 404)
```

This is commonly used for nonexistent resources.

However, some applications use custom 404 pages or return different status codes for missing paths.

## 6.5 405 Method Not Allowed

```http
HTTP/1.1 405 Method Not Allowed
Allow: GET, HEAD
```

The server recognizes the method but does not allow it for the target resource.

## 6.6 406 Not Acceptable

```http
HTTP/1.1 406 Not Acceptable
```

The server cannot provide a response matching the client's requested content negotiation criteria.

## 6.7 407 Proxy Authentication Required

```http
HTTP/1.1 407 Proxy Authentication Required
```

The client must authenticate with the proxy.

This is different from a `401` response, which concerns authentication with the target resource.

## 6.8 408 Request Timeout

```http
HTTP/1.1 408 Request Timeout
```

The server did not receive a complete request within the time it was prepared to wait.

## 6.9 409 Conflict

```http
HTTP/1.1 409 Conflict
```

The request conflicts with the current state of the target resource.

## 6.10 410 Gone

```http
HTTP/1.1 410 Gone
```

The resource is no longer available and this condition is likely permanent.

## 6.11 422 Unprocessable Content

```http
HTTP/1.1 422 Unprocessable Content
```

The server understands the content type and request syntax but cannot process the contained instructions.

## 6.12 4xx Summary

| Code | Name | Meaning |
|---|---|---|
| 400 | Bad Request | Invalid request |
| 401 | Unauthorized | Valid authentication credentials are missing |
| 403 | Forbidden | Server refuses access |
| 404 | Not Found | Resource not found |
| 405 | Method Not Allowed | Method is not supported for the resource |
| 406 | Not Acceptable | Requested representation cannot be provided |
| 407 | Proxy Authentication Required | Proxy authentication required |
| 408 | Request Timeout | Request was not received in time |
| 409 | Conflict | Conflict with resource state |
| 410 | Gone | Resource is no longer available |
| 422 | Unprocessable Content | Request content cannot be processed |

---

# 7. Server Error Responses (5xx)

The 5xx category indicates that the server failed to fulfill an apparently valid request.

These responses can reveal operational problems or application failures.

## 7.1 500 Internal Server Error

<badge color="warning">Important</badge>

```http
HTTP/1.1 500 Internal Server Error
```

A generic server-side error occurred.

Possible causes:

- Application exceptions.
- Database failures.
- Configuration errors.
- Unhandled application conditions.

A `500` response does not automatically identify the underlying vulnerability or root cause.

## 7.2 501 Not Implemented

```http
HTTP/1.1 501 Not Implemented
```

The server does not support the functionality required to fulfill the request.

## 7.3 502 Bad Gateway

```http
HTTP/1.1 502 Bad Gateway
```

A gateway or proxy received an invalid response from an upstream server.

## 7.4 503 Service Unavailable

```http
HTTP/1.1 503 Service Unavailable
Retry-After: 60
```

The server is temporarily unable to handle the request.

Possible causes:

- Maintenance.
- Overloaded services.
- Temporary application unavailability.

## 7.5 504 Gateway Timeout

```http
HTTP/1.1 504 Gateway Timeout
```

A gateway or proxy did not receive a timely response from an upstream server.

## 7.6 5xx Summary

| Code | Name | Meaning |
|---|---|---|
| 500 | Internal Server Error | Unexpected server-side failure |
| 501 | Not Implemented | Required functionality unsupported |
| 502 | Bad Gateway | Invalid upstream response |
| 503 | Service Unavailable | Temporary service unavailability |
| 504 | Gateway Timeout | Upstream response timeout |

**Gobuster perspective:** If a target repeatedly returns 5xx responses, investigate service health and request behavior before continuing enumeration.

---

# 8. Important Status Codes for Gobuster

Some HTTP status codes are especially relevant when interpreting directory enumeration results.

| Status Code | General Interpretation | What to Investigate |
|---|---|---|
| 200 | Successful response | Content and whether it is a real resource |
| 201 | Resource created | Application behavior and request context |
| 204 | Successful response without content | Headers and resource behavior |
| 301 | Permanent redirect | Location header |
| 302 | Temporary redirect | Authentication and destination |
| 307 | Temporary redirect | Destination and method preservation |
| 401 | Authentication required | Authentication configuration |
| 403 | Access refused | Authorization and server rules |
| 404 | Resource not found | Whether the response is a genuine 404 |
| 405 | Method not allowed | Allowed methods |
| 429 | Too Many Requests | Rate limiting and Retry-After |
| 500 | Server error | Application and server logs |
| 502 | Bad gateway | Upstream service |
| 503 | Service unavailable | Service health |
| 504 | Gateway timeout | Upstream response time |

Note: `429 Too Many Requests` is defined in RFC 6585.

## 8.1 Why 200 Is Not Always Positive

Consider these requests:

```text
/admin
/random-path
/nonexistent
```

Suppose all return:

```http
HTTP/1.1 200 OK
Content-Length: 1500
```

This may indicate that the application returns the same fallback page for every path.

You must inspect the content and compare responses.

## 8.2 Why 403 Can Be Interesting

A `403` response may indicate that a resource is recognized but access is denied.

However, the same status may be generated by a security appliance or generic access policy.

Investigate before drawing conclusions.

## 8.3 Why 301 and 302 Matter

Redirects can reveal:

- Canonical URL behavior.
- Trailing slash requirements.
- Login redirection.
- Application routing.
- Alternate resource locations.

Always inspect the `Location` header.

---

# 9. Status Codes and Directory Enumeration

Gobuster's directory mode uses status codes to decide which responses should be displayed.

The behavior is controlled through status-code options.

Two important options are:

```bash
-s, --status-codes
```

and:

```bash
-b, --status-codes-blacklist
```

## 9.1 Positive Status Code Selection

The `--status-codes` option defines status codes to include.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -s 200,204,301,302
```

This configures the positive status-code selection.

## 9.2 Status Code Ranges

Gobuster supports ranges.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -s 200,300-399
```

This includes:

- `200`
- All codes from `300` through `399`

## 9.3 Blacklist Selection

The `--status-codes-blacklist` option defines status codes to exclude.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -b 404
```

This excludes responses with status code `404`.

## 9.4 Important Option Interaction

In the directory mode implementation, the blacklist takes precedence when both status-code options are supplied.

The default blacklist is `404`.

If you explicitly provide `--status-codes`, you should understand how the options interact rather than assuming both selections are combined.

Verify the current behavior using:

```bash
gobuster dir --help
```

---

# 10. Status Code Filtering in Gobuster

Filtering helps reduce unnecessary output.

However, filtering does not make an incorrect interpretation correct.

## 10.1 Example: Include Successful and Redirect Responses

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -s 200,301,302
```

This focuses on successful responses and common redirects.

## 10.2 Example: Exclude Forbidden Responses

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -b 403
```

This excludes `403` responses from the result set.

Be careful: excluding a status code may hide useful information.

## 10.3 Example: Include a Range

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -s 200,300-399,403
```

This selects:

- `200`
- All 3xx responses
- `403`

## 10.4 Verify the Configuration

Before running a larger enumeration:

```bash
gobuster dir --help
```

Confirm that your status-code options match your intended filtering behavior.

---

# 11. False Positives and Custom Error Pages

One of the most important challenges in directory enumeration is false-positive detection.

A false positive occurs when a result appears meaningful but does not represent the resource you think it does.

## 11.1 Custom 404 Pages

Some web applications return a custom error page.

Example:

```http
HTTP/1.1 404 Not Found
Content-Type: text/html
```

The response body may contain:

```html
<h1>Page not found</h1>
```

This is normal.

However, some applications return the same page with a `200 OK` response.

## 11.2 Soft 404

A soft 404 occurs when a nonexistent resource produces a response that appears successful, commonly because the application returns a fallback page.

Example:

```http
GET /this-path-does-not-exist HTTP/1.1
Host: 127.0.0.1:8080
```

Response:

```http
HTTP/1.1 200 OK
Content-Length: 1500
```

The status code alone is misleading.

## 11.3 Comparing Response Sizes

Suppose the results are:

```text
/admin       (Status: 200) [Size: 1500]
/login       (Status: 200) [Size: 1500]
/random      (Status: 200) [Size: 1500]
```

Identical response sizes may indicate that all requests received the same fallback page.

However, equal response sizes do not prove that the content is identical.

## 11.4 Manual Verification

Use curl:

```bash
curl -i http://127.0.0.1:8080/admin
```

Compare it with a random path:

```bash
curl -i http://127.0.0.1:8080/random
```

Inspect:

- Status codes.
- Response headers.
- Response body.
- Redirect destinations.
- Content differences.

A reliable enumeration workflow verifies interesting results instead of trusting one status code.

---

# 12. Practical HTTP Status Code Analysis

This section combines HTTP knowledge with Gobuster workflows.

## 12.1 Inspect a Response

```bash
curl -i http://127.0.0.1:8080/admin
```

The `-i` option displays response headers and content.

## 12.2 Inspect Redirects

```bash
curl -I http://127.0.0.1:8080/admin
```

Look for:

```http
Location: /admin/
```

To follow redirects:

```bash
curl -IL http://127.0.0.1:8080/admin
```

## 12.3 Compare a Known and Unknown Path

Known candidate:

```bash
curl -i http://127.0.0.1:8080/login
```

Random candidate:

```bash
curl -i http://127.0.0.1:8080/not-a-real-resource
```

Compare the returned content and status codes.

## 12.4 Run Gobuster with Status Filtering

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -s 200,301,302,403
```

Review the results and manually verify interesting paths.

All examples assume an authorized local test environment.

---

# 13. Troubleshooting Status Code Problems

| Situation | Possible Explanation | Recommended Investigation |
|---|---|---|
| Every path returns 200 | Soft 404 or fallback page | Compare response bodies |
| Every path returns 403 | Access policy or security appliance | Verify server behavior |
| Many paths return 302 | Login or application redirect | Inspect Location headers |
| Many paths return 404 | Paths may not exist or routing may differ | Verify the target and wordlist |
| Many paths return 429 | Rate limiting | Review Retry-After and reduce request pressure |
| Many paths return 500 | Application or backend failure | Inspect server logs |
| Responses vary unexpectedly | Dynamic application behavior | Compare multiple requests |
| No expected results appear | Filtering configuration may exclude them | Review status-code options |

## 13.1 Status Codes vs. Connection Errors

Remember the difference:

**HTTP response:**

```http
HTTP/1.1 403 Forbidden
```

The server returned an HTTP response.

**Connection error:**

```text
connection refused
```

A successful HTTP exchange did not take place.

**TLS error:**

```text
certificate verification failed
```

The secure connection could not be established or validated as expected.

These are different diagnostic situations.

---

# 14. Practical Exercises

Complete these exercises using your own local lab.

## Exercise 1: Identify the Status Code Class

Match each code to its category.

| Code | Category |
|---|---|
| 100 | ? |
| 200 | ? |
| 301 | ? |
| 403 | ? |
| 500 | ? |

## Exercise 2: Analyze HTTP Responses

Analyze the following responses.

**Response A**

```http
HTTP/1.1 200 OK
Content-Type: text/html
```

**Response B**

```http
HTTP/1.1 301 Moved Permanently
Location: /admin/
```

**Response C**

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Basic realm="Restricted"
```

**Response D**

```http
HTTP/1.1 503 Service Unavailable
Retry-After: 60
```

Questions:

1. Which response indicates a successful request?
2. Which response indicates a redirect?
3. Which response indicates missing or invalid authentication credentials?
4. Which response indicates temporary service unavailability?

## Exercise 3: Investigate a 403 Response

Run:

```bash
curl -i http://127.0.0.1:8080/admin
```

Questions:

1. Did the server return `403`?
2. What does the response body contain?
3. Does the response establish that `/admin` exists?
4. What additional evidence would help?

## Exercise 4: Investigate a Redirect

Run:

```bash
curl -I http://127.0.0.1:8080/admin
```

Questions:

1. What status code was returned?
2. Is there a `Location` header?
3. What is the redirect destination?
4. What happens when you request the destination?

## Exercise 5: Configure Gobuster Filtering

Run:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -s 200,301,302,403
```

Questions:

1. Which status codes did you include?
2. Which responses are excluded?
3. Does the output contain potentially false positives?
4. How would you verify the results?

## Exercise 6: Detect a Soft 404

Send requests to:

```text
/admin
/random-path
/does-not-exist
```

Compare:

- Status codes.
- Response sizes.
- Response bodies.

Determine whether the application returns a consistent fallback page.

---

# 15. Summary

In this lesson, you learned how HTTP status codes describe the results of web requests.

You explored:

- The five HTTP status code classes.
- Informational responses.
- Successful responses.
- Redirect responses.
- Client errors.
- Server errors.
- Important status codes for Gobuster.
- Status-code filtering.
- False positives and soft 404 responses.
- Manual verification with curl.

The most important lesson is that a status code is evidence, not a complete conclusion.

A professional enumeration workflow combines status codes with response content, headers, redirects, and application behavior.

---

# 16. Final Key Takeaways

✓ HTTP status codes are three-digit response codes.

✓ The first digit identifies the response category.

✓ `200` indicates a successful request, not necessarily a genuine resource.

✓ `301` and `302` indicate redirects that should be investigated.

✓ `401` indicates missing or invalid authentication credentials.

✓ `403` indicates that the server refuses the request.

✓ `404` indicates that the requested resource was not found.

✓ `429` indicates that the client has sent too many requests within a given period.

✓ `500`, `502`, `503`, and `504` indicate server-side or gateway problems.

✓ Gobuster supports status-code inclusion and exclusion.

✓ Soft 404 responses can produce false positives.

✓ Always verify interesting results manually.

---

# 17. What's Next?

In the next lesson, we will explore HTTP headers and cookies.

You will learn how headers influence web communication, how cookies maintain application sessions, and how these mechanisms affect Gobuster enumeration.

**Next Lesson:** `13_HTTP_Headers_and_Cookies.md`

---

## References

- [RFC 9110 – HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
- [RFC 6585 – Additional HTTP Status Codes](https://www.rfc-editor.org/rfc/rfc6585.html)
- [IANA – HTTP Status Code Registry](https://www.iana.org/assignments/http-status-codes/http-status-codes.xhtml)
- [MDN – HTTP Response Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
- [Gobuster – Official GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster – Directory Mode Implementation](https://github.com/OJ/gobuster/blob/master/cli/dir/dir.go)
- [curl Documentation](https://curl.se/docs/)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Improve
</p>