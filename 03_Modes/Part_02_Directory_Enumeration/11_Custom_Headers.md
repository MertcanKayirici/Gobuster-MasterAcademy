

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 11 — Custom Headers

---

## Course Information

**Course Number:** 11

**Module:** Part 02 — Directory Enumeration  
**Difficulty:** Intermediate  
**Estimated Reading Time:** 25–30 minutes  
**Prerequisites:** Directory Mode, Basic Directory Scanning, Authentication and Cookies  
**Tool:** Gobuster  
**Category:** HTTP Header Manipulation

---

# Table of Contents

1. Introduction to HTTP Headers
2. Request Headers vs. Response Headers
3. Why Custom Headers Matter
4. The `-H` Flag
5. Common HTTP Headers
6. Using Multiple Custom Headers
7. Host Header Considerations
8. Authorization Headers
9. User-Agent Manipulation
10. Content Negotiation
11. Combining Headers with Other Gobuster Options
12. Analyzing Requests with cURL
13. Practical Examples
14. Troubleshooting
15. Common Mistakes
16. Practical Exercises
17. Knowledge Check
18. Summary
19. Final Key Takeaways
20. What's Next?

---

# 1. Introduction to HTTP Headers

HTTP headers are metadata fields exchanged between clients and web servers during HTTP communication.

They provide additional information about a request or response.

When Gobuster performs directory enumeration, it sends HTTP requests to the target application. By default, these requests use standard HTTP behavior.

However, some web applications behave differently depending on the headers included in a request.

For example:

- A server may expect a specific `User-Agent`.
- An application may require an authorization token.
- A reverse proxy may route requests based on the `Host` header.
- An API may return different content depending on the `Accept` header.
- A custom application may inspect an `X-API-Key` header.

Custom headers allow us to control this part of the HTTP request.

## 1.1 Basic HTTP Request Example

```http
GET /admin HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: text/html
Connection: close
```

In this example:

| Header | Purpose |
|---|---|
| Host | Identifies the requested host |
| User-Agent | Identifies the client |
| Accept | Specifies acceptable response formats |
| Connection | Controls connection behavior |

Gobuster can send additional headers to influence how the server processes requests.

---

# 2. Request Headers vs. Response Headers

Understanding the difference is important.

## 2.1 Request Headers

Request headers are sent from the client to the server.

Example:

```http
GET /dashboard HTTP/1.1
Host: example.com
Authorization: Bearer example-token
User-Agent: CustomScanner/1.0
```

Gobuster's `-H` option allows us to add custom request headers.

## 2.2 Response Headers

Response headers are returned from the server to the client.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 2048
Server: nginx
```

These headers describe the server's response.

**Important:** Gobuster's `-H` flag adds request headers. It does not directly modify response headers.

---

# 3. Why Custom Headers Matter

A web application may produce different responses depending on request metadata.

Consider the following scenarios:

| Scenario | Relevant Header |
|---|---|
| Application requires a custom client identifier | User-Agent |
| API requires a token | Authorization |
| Server routes requests by hostname | Host |
| Application returns JSON instead of HTML | Accept |
| Application checks the request origin | Origin |
| Custom API gateway requires a key | X-API-Key |

Without the required header, Gobuster might receive:

```text
403 Forbidden
```

With an appropriate header, the application might return a different response.

This does not mean that a custom header automatically bypasses authentication or security controls. The server must explicitly support and accept the supplied value.

---

# 4. The `-H` Flag

Gobuster Directory Mode uses `-H` to add custom HTTP request headers.

## 4.1 Basic Syntax

```bash
gobuster dir -u <URL> -w <WORDLIST> -H "<HEADER>: <VALUE>"
```

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -H "User-Agent: CustomScanner/1.0"
```

This command sends the following header with requests:

```http
User-Agent: CustomScanner/1.0
```

## 4.2 Header Formatting

The expected format is:

```text
Header-Name: Header-Value
```

Correct:

```bash
-H "X-API-Key: example-key"
```

Incorrect:

```bash
-H "X-API-Key example-key"
```

The colon separates the header name from its value.

## 4.3 Quotation Marks

Quotation marks are especially important when header values contain spaces.

Correct:

```bash
-H "User-Agent: My Custom Scanner"
```

Without proper quoting, the shell may interpret parts of the value as separate arguments.

---

# 5. Common HTTP Headers

The following headers are useful to understand during web enumeration.

## 5.1 User-Agent

Identifies the client making the request.

Example:

```bash
-H "User-Agent: Mozilla/5.0"
```

Useful for testing applications that behave differently depending on the client identifier.

## 5.2 Accept

Specifies the content formats the client can process.

Example:

```bash
-H "Accept: application/json"
```

A server may return JSON instead of HTML when the application supports content negotiation.

## 5.3 Accept-Language

Indicates the preferred language.

Example:

```bash
-H "Accept-Language: en-US,en;q=0.9"
```

Useful when an application serves localized content.

## 5.4 Referer

Indicates the page from which the request originated.

Example:

```bash
-H "Referer: http://127.0.0.1:8080/"
```

Some applications use this value for request validation or application-specific behavior.

It should not be treated as a reliable authentication mechanism.

## 5.5 Authorization

Carries authentication credentials.

Example:

```bash
-H "Authorization: Bearer example-token"
```

The token must be valid for the target application and the current testing context.

## 5.6 Origin

Identifies the origin associated with a request.

Example:

```bash
-H "Origin: http://127.0.0.1:8080"
```

This header is commonly relevant to Cross-Origin Resource Sharing (CORS) behavior.

## 5.7 Custom X-Headers

Applications and APIs may define custom headers.

Examples:

```bash
-H "X-API-Key: example-key"
```

```bash
-H "X-Client-ID: academy-client"
```

```bash
-H "X-Environment: staging"
```

These headers have no universal meaning. Their behavior depends on the application.

---

# 6. Using Multiple Custom Headers

Gobuster supports adding multiple headers by using `-H` more than once.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -H "User-Agent: AcademyScanner/1.0" \
  -H "Accept: application/json" \
  -H "Accept-Language: en-US"
```

This request includes three custom headers.

Conceptually, the request contains:

```http
GET /admin HTTP/1.1
Host: 127.0.0.1:8080
User-Agent: AcademyScanner/1.0
Accept: application/json
Accept-Language: en-US
```

## 6.1 Why Multiple Headers Are Useful

A web application may evaluate several request properties simultaneously.

For example:

- `Authorization` provides authentication.
- `Accept` requests a particular response format.
- `User-Agent` identifies the client.
- `X-API-Key` provides an application-specific key.

Testing these together can help reproduce the behavior of a legitimate client.

---

# 7. Host Header Considerations

The `Host` header identifies the hostname requested by an HTTP client.

Example:

```http
GET / HTTP/1.1
Host: example.com
```

This is especially important when multiple websites share the same IP address.

## 7.1 Custom Host Header

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -H "Host: internal.example"
```

The network connection is made to the URL's address, while the supplied header identifies the requested host.

The server or reverse proxy may use this value to select an application or virtual host.

## 7.2 Host Header vs. VHost Mode

These concepts are related but not identical.

| Feature | Directory Mode with Host Header | VHost Mode |
|---|---|---|
| Main purpose | Enumerate paths | Discover virtual hosts |
| Wordlist represents | Directory and file names | Hostname candidates |
| Request target | URL with custom header | Candidate hostnames |
| Typical use | Test paths under a selected host | Identify host-based applications |

A custom Host header does not automatically perform virtual-host enumeration.

For systematic hostname discovery, Gobuster's VHost Mode is the appropriate mode.

---

# 8. Authorization Headers

Some applications require a valid authorization token before returning protected resources.

Gobuster can include an authorization header in its requests.

## 8.1 Bearer Token Example

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -H "Authorization: Bearer YOUR_TEST_TOKEN"
```

The request includes:

```http
Authorization: Bearer YOUR_TEST_TOKEN
```

## 8.2 Basic Authentication Header

An application may use HTTP Basic Authentication.

Example header format:

```text
Authorization: Basic <BASE64_CREDENTIALS>
```

Gobuster can send a supplied header:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -H "Authorization: Basic YOUR_BASE64_VALUE"
```

Only use credentials supplied for your authorized lab or testing environment.

## 8.3 Security Considerations

Never:

- Commit real API keys to GitHub.
- Store production tokens in course examples.
- Share session credentials in screenshots.
- Place sensitive credentials in public command history.
- Use credentials against systems without permission.

Use placeholders in documentation and isolated test credentials in labs.

---

# 9. User-Agent Manipulation

The User-Agent header identifies the client.

Applications may use it for analytics, compatibility, logging, or client-specific behavior.

## 9.1 Default Behavior

Gobuster uses its configured default User-Agent unless you override it.

## 9.2 Custom User-Agent

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -H "User-Agent: AcademyScanner/1.0"
```

## 9.3 Browser-Like User-Agent

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -H "User-Agent: Mozilla/5.0"
```

This changes the User-Agent value. It does not make Gobuster a browser or reproduce every browser behavior.

**Important:** A User-Agent change should be used to test application behavior, not to assume that detection or access controls have been bypassed.

---

# 10. Content Negotiation

Content negotiation allows clients and servers to agree on an appropriate response format.

The `Accept` header is one of the mechanisms used for this purpose.

## 10.1 Request JSON

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -H "Accept: application/json"
```

## 10.2 Request HTML

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -H "Accept: text/html"
```

## 10.3 Compare the Results

Run the same enumeration with different `Accept` values.

Compare:

- HTTP status codes.
- Response lengths.
- Redirect behavior.
- Whether the response represents HTML or JSON.
- Whether the application returns an error.

A different response may reveal how the application handles content negotiation.

---

# 11. Combining Headers with Other Gobuster Options

Custom headers can be combined with other Directory Mode options.

## 11.1 Headers and Extensions

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -x php,html,txt \
  -H "User-Agent: AcademyScanner/1.0"
```

This tests directory and filename candidates with the selected extensions while including the custom User-Agent.

## 11.2 Headers and Status Filtering

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -s 200,204,301,302,403 \
  -b "" \
  -H "Accept: application/json"
```

The command explicitly selects the status codes to display and clears the default negative status-code list.

## 11.3 Headers and Cookies

Headers and cookies can be used together.

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -H "User-Agent: AcademyScanner/1.0" \
  -c "session=YOUR_TEST_SESSION"
```

Gobuster's `-c` option is intended for cookie values. Use it when you need to provide a test session cookie.

## 11.4 Headers and Output Reporting

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -H "Accept: application/json" \
  -o custom-header-results.txt
```

This saves the scan results to a file.

---

# 12. Analyzing Requests with cURL

Before running a large Gobuster scan, it is useful to test how the target responds to a specific request.

cURL allows us to send individual HTTP requests with custom headers.

## 12.1 Basic Request

```bash
curl -i http://127.0.0.1:8080/
```

The `-i` option includes response headers in the output.

## 12.2 Custom User-Agent

```bash
curl -i \
  -H "User-Agent: AcademyScanner/1.0" \
  http://127.0.0.1:8080/
```

## 12.3 Multiple Headers

```bash
curl -i \
  -H "Accept: application/json" \
  -H "X-Client-ID: academy-client" \
  http://127.0.0.1:8080/
```

## 12.4 Verbose Request Analysis

```bash
curl -v \
  -H "User-Agent: AcademyScanner/1.0" \
  http://127.0.0.1:8080/
```

The `-v` option displays detailed connection and request information.

This helps verify whether the intended headers are being sent.

**Recommended workflow:**

1. Test the request with cURL.
2. Confirm the target's response.
3. Reproduce the same headers in Gobuster.
4. Run a small enumeration.
5. Compare the results.

---

# 13. Practical Examples

All examples in this section use a local or explicitly authorized testing environment.

## Example 1 — Custom User-Agent

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -H "User-Agent: GobusterAcademy/1.0"
```

**Objective:** Observe how the application responds to a custom client identifier.

## Example 2 — Multiple Headers

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -H "User-Agent: GobusterAcademy/1.0" \
  -H "Accept: application/json" \
  -H "Accept-Language: en-US"
```

**Objective:** Send multiple custom request headers in the same scan.

## Example 3 — Authorization Header

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -H "Authorization: Bearer YOUR_TEST_TOKEN"
```

**Objective:** Enumerate paths using a valid test authorization token.

## Example 4 — Custom Host Header

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -H "Host: internal.example"
```

**Objective:** Observe whether the local server routes requests differently based on the Host header.

## Example 5 — Combined Enumeration

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -x php,html,txt \
  -H "User-Agent: GobusterAcademy/1.0" \
  -H "Accept: application/json" \
  -t 5 \
  -o header-enumeration.txt
```

**Objective:** Combine custom headers, extensions, controlled concurrency, and output reporting.

---

# 14. Troubleshooting

## 14.1 Invalid Header Format

**Possible cause:** The header is missing its colon or contains incorrect formatting.

Incorrect:

```bash
-H "X-API-Key example"
```

Correct:

```bash
-H "X-API-Key: example"
```

## 14.2 Header Value Contains Spaces

**Possible cause:** The shell interprets the header as multiple arguments.

Solution:

```bash
-H "User-Agent: My Custom Scanner"
```

## 14.3 Unexpected HTTP Status Codes

**Possible causes:**

- The header value is incorrect.
- The application requires another header.
- The token is expired.
- The server uses a different authentication mechanism.
- The target responds differently to the supplied content type.

Test the request independently with cURL.

## 14.4 No Difference in Results

Not every application uses custom headers to change its behavior.

If the server ignores a supplied header, the response may remain identical.

This is not necessarily a Gobuster error.

## 14.5 Header Appears to Be Missing

Check:

- Whether the command contains the correct `-H` option.
- Whether the header is enclosed in quotation marks.
- Whether the shell parsed the command correctly.
- Whether the request is reaching the intended server.

Use cURL's verbose output to inspect a comparable request.

---

# 15. Common Mistakes

| Mistake | Why It Matters |
|---|---|
| Forgetting the colon | Produces an incorrectly formatted header |
| Forgetting quotation marks | May break values containing spaces |
| Using an expired token | Authentication may fail |
| Assuming User-Agent changes browser behavior | User-Agent is only one request header |
| Confusing Host with VHost Mode | They serve different enumeration purposes |
| Repeating unnecessary headers | Makes testing harder to interpret |
| Publishing real tokens | Exposes sensitive credentials |
| Ignoring response differences | May cause incorrect conclusions |

---

# 16. Practical Exercises

Complete these exercises in a local lab or an environment where you have explicit authorization.

## Exercise 1 — Basic Custom Header

Run a Directory Mode scan with:

```text
User-Agent: AcademyScanner/1.0
```

**Tasks:**

1. Add the header using `-H`.
2. Run a small scan.
3. Record the results.
4. Compare them with a scan using the default User-Agent.

## Exercise 2 — Multiple Headers

Send these headers together:

```http
User-Agent: AcademyScanner/1.0
Accept: application/json
Accept-Language: en-US
```

**Tasks:**

1. Use multiple `-H` arguments.
2. Run the scan.
3. Compare the response codes and lengths.
4. Record any differences.

## Exercise 3 — cURL Verification

Use cURL to send a request with:

```http
X-Client-ID: academy-client
```

**Tasks:**

1. Use `curl -i`.
2. Repeat with `curl -v`.
3. Inspect the request and response information.
4. Explain what each command displays.

## Exercise 4 — Authorization Testing

In a local application configured with a test token:

1. Run a scan without authorization.
2. Record the response behavior.
3. Run a scan with the valid test token.
4. Compare the results.

Do not use real production credentials.

## Exercise 5 — Header Comparison Report

Create a small report containing:

| Test | Header | Status Code | Response Length | Observation |
|---|---|---|---|---|
| 1 | Default | | | |
| 2 | Custom User-Agent | | | |
| 3 | Accept: application/json | | | |
| 4 | Custom X-Header | | | |

Explain which headers changed the application's response, if any.

---

# 17. Knowledge Check

**Question 1:** Which Gobuster option adds a custom HTTP request header?

A) `-c`  
B) `-H`  
C) `-x`  
D) `-r`

**Question 2:** What is the correct header format?

A) `Authorization Bearer token`  
B) `Authorization = Bearer token`  
C) `Authorization: Bearer token`  
D) `Authorization/Bearer/token`

**Question 3:** Can Gobuster accept multiple custom headers?

A) No  
B) Yes, by repeating `-H`  
C) Only in DNS Mode  
D) Only through a configuration file

**Question 4:** What does the `Accept` header communicate?

A) The server's IP address  
B) The client's preferred response media types  
C) The client's password  
D) The requested TCP port

**Question 5:** What is the primary difference between a custom Host header and VHost Mode?

A) They are identical  
B) Host headers change the wordlist  
C) Directory Mode can send a selected Host value, while VHost Mode systematically tests hostname candidates  
D) VHost Mode only works with cookies

**Question 6:** Does changing the User-Agent automatically bypass authentication?

A) Yes  
B) No  
C) Only with HTTPS  
D) Only with JSON

---

# 18. Summary

In this lesson, we explored how custom HTTP headers influence Gobuster Directory Mode requests.

We covered:

- HTTP request and response headers.
- The `-H` option.
- Common HTTP headers.
- Multiple custom headers.
- Host header behavior.
- Authorization headers.
- User-Agent manipulation.
- Content negotiation.
- Combining headers with other Gobuster options.
- cURL request analysis.
- Troubleshooting and practical exercises.

Custom headers help reproduce specific client behavior and investigate how web applications process HTTP requests.

They are particularly useful when an application expects additional request metadata.

---

# 19. Final Key Takeaways

✓ `-H` adds custom HTTP request headers.

✓ Multiple headers can be supplied by repeating `-H`.

✓ Header values should use the correct `Name: Value` format.

✓ `Authorization` can provide a valid test credential.

✓ `User-Agent` identifies the HTTP client.

✓ `Accept` can influence content negotiation.

✓ The Host header can influence virtual-host routing.

✓ cURL is useful for verifying individual requests.

✓ Custom headers do not automatically bypass authentication or security controls.

✓ Never expose real tokens or API keys in public repositories.

---

# 20. What's Next?

In the next lesson, we will explore **Recursive Enumeration**.

You will learn how recursive directory discovery works, how Gobuster can enumerate discovered directories, and how recursion depth affects the scanning process.

**Next Lesson:** `12_Recursive_Enumeration.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster Directory Mode Source Code](https://github.com/OJ/gobuster/blob/master/cli/dir/dir.go)
- [Gobuster Releases](https://github.com/OJ/gobuster/releases)
- [MDN — HTTP Headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers)
- [MDN — HTTP Requests](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)
- [curl Documentation](https://curl.se/docs/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

