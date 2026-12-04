# Gobuster Master Academy

# Course 13

# HTTP Headers and Cookies

---

## Course Information

**Course Number:** 13

**Difficulty:** Beginner – Intermediate

**Estimated Reading Time:** 30–35 minutes

**Prerequisites:** HTTP Fundamentals, HTTP Status Codes, Command Syntax

**Tool:** Gobuster

**Category:** HTTP Headers, Cookies and Session Management

---

# Table of Contents

1. Introduction to HTTP Headers
2. Request Headers
3. Response Headers
4. Important HTTP Headers
5. Custom Headers in Gobuster
6. Introduction to HTTP Cookies
7. How Cookies Work
8. Cookie Attributes
9. Authentication and Session Cookies
10. Sending Cookies with Gobuster
11. Header and Cookie Analysis
12. Practical Examples
13. Security Considerations
14. Common Mistakes
15. Practical Exercises
16. Summary
17. Final Key Takeaways
18. What's Next?

---

# 1. Introduction to HTTP Headers

HTTP headers are metadata fields exchanged between clients and servers during HTTP communication.

They provide additional information about requests and responses.

For example:

```http
GET /admin HTTP/1.1
Host: example.test
User-Agent: Gobuster
Accept: */*
```

In this request:

- `Host` identifies the target host.
- `User-Agent` identifies the client.
- `Accept` describes acceptable response content.

Headers can influence how a web application processes a request.

## 1.1 Why Headers Matter

Headers are important in web enumeration because applications may behave differently depending on the information included in a request.

For example:

- Some endpoints require authentication headers.
- Some applications expect specific content types.
- Some systems use custom headers for access control.
- Some applications behave differently depending on the User-Agent.
- Some resources require session cookies.

Gobuster supports custom HTTP headers, allowing you to configure requests for authorized testing.

## 1.2 Header Structure

A typical HTTP header follows this structure:

```text
Header-Name: Header-Value
```

Example:

```http
User-Agent: Gobuster
```

Here:

- Header name: `User-Agent`
- Header value: `Gobuster`

HTTP field names are case-insensitive.

---

# 2. Request Headers

Request headers are sent by the client to the server.

Example:

```http
GET /dashboard HTTP/1.1
Host: example.test
User-Agent: Mozilla/5.0
Accept: text/html
Accept-Language: en-US
Connection: keep-alive
```

Let's examine some important request headers.

## 2.1 Host

```http
Host: example.test
```

Identifies the target host.

In HTTP/1.1, the Host header is required for requests using the standard origin-form request target.

It is especially relevant when multiple websites share the same IP address.

## 2.2 User-Agent

```http
User-Agent: Gobuster
```

Identifies the client software or its characteristics.

Servers may use this information for:

- Logging.
- Compatibility decisions.
- Analytics.
- Automated traffic detection.
- Application-specific behavior.

## 2.3 Accept

```http
Accept: text/html,application/json
```

Indicates which media types the client can process.

Common media types include:

| Media Type | Description |
|---|---|
| `text/html` | HTML documents |
| `application/json` | JSON data |
| `text/plain` | Plain text |
| `image/png` | PNG images |
| `*/*` | Any media type |

## 2.4 Accept-Language

```http
Accept-Language: en-US,en;q=0.9
```

Indicates language preferences.

A web application may return different content depending on this header.

## 2.5 Authorization

```http
Authorization: Bearer example-token
```

Carries authentication credentials.

Common authentication schemes include:

- Basic.
- Bearer.
- Digest.

The actual authentication mechanism depends on the application.

## 2.6 Cookie

```http
Cookie: sessionid=example123
```

Sends stored cookie values to the server.

Cookies are commonly used to maintain application sessions.

## 2.7 Content-Type

```http
Content-Type: application/json
```

Describes the media type of the request content.

It is particularly relevant for requests containing a body.

## 2.8 Referer

```http
Referer: https://example.test/login
```

Indicates the address of the resource from which the request originated, subject to browser privacy and referrer-policy behavior.

---

# 3. Response Headers

Response headers are sent by the server to the client.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1024
Server: nginx
Set-Cookie: sessionid=example123; HttpOnly; Secure
```

These headers provide information about the returned response.

## 3.1 Content-Type

```http
Content-Type: text/html
```

Describes the media type of the response body.

## 3.2 Content-Length

```http
Content-Length: 1024
```

Indicates the size of the message content in bytes when this field is used.

Gobuster can display response length information using its length option:

```bash
gobuster dir -u http://127.0.0.1:8080 -w common.txt -l
```

## 3.3 Location

```http
Location: /login
```

Identifies a redirect destination or another location relevant to the response.

It is commonly encountered with 3xx responses.

## 3.4 Server

```http
Server: nginx
```

May identify the server software.

However, this header can be removed, modified, or intentionally misleading.

Do not rely on it as definitive evidence of the underlying server.

## 3.5 Set-Cookie

```http
Set-Cookie: sessionid=example123; HttpOnly; Secure
```

Instructs the user agent to store a cookie and send it with applicable future requests.

## 3.6 Cache-Control

```http
Cache-Control: no-store
```

Defines caching behavior for the response.

## 3.7 Strict-Transport-Security

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

Instructs supporting browsers to access the site using HTTPS for the specified period.

This header is commonly called HSTS.

## 3.8 X-Content-Type-Options

```http
X-Content-Type-Options: nosniff
```

Helps prevent browsers from interpreting a response as a different content type through MIME sniffing.

## 3.9 X-Frame-Options

```http
X-Frame-Options: DENY
```

Controls whether a page can be displayed inside a frame.

---

# 4. Important HTTP Headers

The following table summarizes commonly encountered headers.

| Header | Direction | Purpose |
|---|---|---|
| Host | Request | Identifies target host |
| User-Agent | Request | Identifies client software |
| Accept | Request | Specifies acceptable media types |
| Accept-Language | Request | Specifies language preferences |
| Authorization | Request | Provides authentication credentials |
| Cookie | Request | Sends cookie values |
| Content-Type | Both | Describes message content type |
| Content-Length | Both | Describes message content length |
| Referer | Request | Identifies referring resource |
| Location | Response | Provides redirect destination |
| Server | Response | May identify server software |
| Set-Cookie | Response | Sets cookies |
| Cache-Control | Both | Defines caching behavior |
| Strict-Transport-Security | Response | Enforces HTTPS in supporting browsers |
| X-Content-Type-Options | Response | Controls MIME sniffing behavior |
| X-Frame-Options | Response | Controls frame embedding |

Understanding these headers helps you interpret application behavior during enumeration.

---

# 5. Custom Headers in Gobuster

Gobuster supports custom HTTP headers.

The relevant option is:

```bash
-H, --headers
```

This allows you to include additional headers in requests.

## 5.1 Basic Custom Header

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -H "X-Test: Academy"
```

This adds a custom header:

```http
X-Test: Academy
```

## 5.2 Multiple Custom Headers

You can provide multiple header values using repeated header options.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -H "X-Test: Academy" \
  -H "Accept: application/json"
```

Check your installed version's help output if the syntax behaves differently.

## 5.3 Custom User-Agent

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -H "User-Agent: Academy-Lab"
```

This changes the User-Agent header sent with requests.

## 5.4 Custom Authorization Header

For an authorized lab application that accepts Bearer authentication:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -H "Authorization: Bearer YOUR_TEST_TOKEN"
```

Replace the placeholder with a test token issued for your own lab.

Do not commit real authentication tokens to GitHub or place them in public screenshots.

## 5.5 Why Custom Headers Matter

Some applications use headers to determine:

- Authentication state.
- API response format.
- Client compatibility.
- Request origin information.
- Application-specific access rules.

Custom headers can therefore affect which resources Gobuster can discover.

---

# 6. Introduction to HTTP Cookies

Cookies are small pieces of data stored by a user agent and associated with a website.

They are commonly used to maintain state between HTTP requests.

Remember that HTTP is stateless at its core.

Cookies provide one mechanism through which applications can associate multiple requests with the same session.

## 6.1 Example Cookie

```http
Set-Cookie: sessionid=abc123
```

This response header instructs the client to store a cookie.

The client may later send:

```http
Cookie: sessionid=abc123
```

The server can use this value to identify the corresponding session.

## 6.2 Common Cookie Uses

Cookies are commonly used for:

- User authentication sessions.
- Shopping carts.
- User preferences.
- Language settings.
- Analytics.
- Application state.

## 6.3 Cookie Structure

A basic cookie contains a name-value pair:

```text
name=value
```

Example:

```text
sessionid=abc123
```

A request can contain multiple cookies:

```http
Cookie: sessionid=abc123; theme=dark; language=en
```

Cookie pairs are separated by semicolons.

---

# 7. How Cookies Work

Let's examine the cookie lifecycle.

## 7.1 Step 1: Client Sends a Request

```http
GET /login HTTP/1.1
Host: example.test
```

The client requests the login page.

## 7.2 Step 2: Server Sends a Cookie

```http
HTTP/1.1 200 OK
Set-Cookie: sessionid=abc123; HttpOnly; Secure
```

The server instructs the client to store a session cookie.

## 7.3 Step 3: Client Stores the Cookie

The browser stores the cookie according to its attributes and policies.

## 7.4 Step 4: Client Sends the Cookie Again

```http
GET /dashboard HTTP/1.1
Host: example.test
Cookie: sessionid=abc123
```

The browser sends the applicable cookie with the request.

## 7.5 Step 5: Server Identifies the Session

The application checks the cookie and determines whether it corresponds to a valid session.

If valid, the application may return authenticated content.

If invalid or expired, the application may redirect the user to the login page or return an authentication error.

## 7.6 Cookie Lifecycle Diagram

```text
Client
  |
  | GET /login
  v
Server
  |
  | Set-Cookie: sessionid=abc123
  v
Client stores cookie
  |
  | GET /dashboard
  | Cookie: sessionid=abc123
  v
Server validates session
  |
  v
Authenticated response
```

---

# 8. Cookie Attributes

Cookies can contain attributes that control their lifetime, scope, and security behavior.

Example:

```http
Set-Cookie: sessionid=abc123; Path=/; HttpOnly; Secure; SameSite=Lax
```

## 8.1 Domain

```http
Set-Cookie: sessionid=abc123; Domain=example.test
```

Defines which hosts can receive the cookie.

If the Domain attribute is omitted, the cookie is generally restricted to the host that set it.

## 8.2 Path

```http
Set-Cookie: sessionid=abc123; Path=/
```

Defines the URL path scope for which the cookie is sent.

For example:

```http
Set-Cookie: preference=dark; Path=/dashboard
```

The cookie is sent for matching paths such as `/dashboard` and its subpaths.

The Path attribute is not an access-control security boundary.

## 8.3 Expires

```http
Set-Cookie: sessionid=abc123; Expires=Wed, 21 Oct 2027 07:28:00 GMT
```

Defines an expiration date.

## 8.4 Max-Age

```http
Set-Cookie: sessionid=abc123; Max-Age=3600
```

Defines the cookie lifetime in seconds.

When both Max-Age and Expires are specified, Max-Age takes precedence.

## 8.5 HttpOnly

```http
Set-Cookie: sessionid=abc123; HttpOnly
```

Prevents ordinary JavaScript access through APIs such as `document.cookie`.

It does not prevent the browser from sending the cookie with applicable HTTP requests.

This attribute helps reduce cookie theft through certain XSS scenarios.

## 8.6 Secure

```http
Set-Cookie: sessionid=abc123; Secure
```

Restricts cookie transmission to secure connections, normally HTTPS.

There is a localhost exception in browser cookie behavior.

## 8.7 SameSite

SameSite controls whether a cookie is sent with cross-site requests.

Common values:

| Value | General Behavior |
|---|---|
| Strict | Restricts sending to same-site contexts |
| Lax | Allows certain cross-site top-level navigations |
| None | Allows cross-site sending, subject to Secure requirements |

Example:

```http
Set-Cookie: sessionid=abc123; SameSite=Lax
```

SameSite can help mitigate certain Cross-Site Request Forgery (CSRF) scenarios.

## 8.8 Cookie Attribute Summary

| Attribute | Purpose |
|---|---|
| Domain | Defines host scope |
| Path | Defines URL path scope |
| Expires | Defines expiration date |
| Max-Age | Defines lifetime in seconds |
| HttpOnly | Restricts JavaScript access |
| Secure | Restricts transmission to secure connections |
| SameSite | Controls cross-site sending behavior |
| Partitioned | Enables partitioned cookie storage in supporting browsers |

---

# 9. Authentication and Session Cookies

Many web applications use cookies to maintain authenticated sessions.

For example:

```http
Set-Cookie: ASP.NET_SessionId=example123; Path=/; HttpOnly; Secure
```

The exact cookie name depends on the application and framework.

## 9.1 Authentication Cookie vs. Session Cookie

These concepts are related but not identical.

**Session cookie:**

- Identifies or references an application session.
- May be used to retrieve server-side session state.
- Often expires when the browser session ends.

**Authentication cookie:**

- Represents or references an authenticated identity.
- May contain a protected authentication ticket.
- May have a defined expiration period.

An application can use the same cookie for both purposes, but this is not required.

## 9.2 Why Authentication Matters for Gobuster

Suppose an application has:

```text
/public
/dashboard
/admin
```

An unauthenticated request may return:

```http
HTTP/1.1 302 Found
Location: /login
```

An authenticated request may return:

```http
HTTP/1.1 200 OK
```

The same path can produce different responses depending on the session.

This is why authenticated enumeration may be necessary during authorized security assessments.

---

# 10. Sending Cookies with Gobuster

Gobuster provides a cookie option:

```bash
-c, --cookies
```

This allows cookies to be included in HTTP requests.

## 10.1 Basic Cookie Usage

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -c "sessionid=abc123"
```

This sends a cookie similar to:

```http
Cookie: sessionid=abc123
```

## 10.2 Multiple Cookies

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -c "sessionid=abc123; theme=dark"
```

Multiple cookie pairs are separated by semicolons.

## 10.3 Cookies and Custom Headers Together

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -c "sessionid=abc123" \
  -H "Accept: text/html"
```

This combines a cookie with a custom header.

## 10.4 Verify the Options

Use:

```bash
gobuster dir --help
```

Look for:

```text
-c, --cookies
-H, --headers
```

The installed version's help output is the authority for the available options.

## 10.5 Important Security Warning

Never use another person's session cookie or authentication token.

Only use credentials and session values that you are authorized to use.

Treat session cookies as secrets: anyone who obtains a valid session cookie may be able to access the associated account until the session expires or is revoked.

---

# 11. Header and Cookie Analysis

Understanding headers and cookies helps explain why different requests produce different results.

## 11.1 Inspect Response Headers with curl

```bash
curl -I http://127.0.0.1:8080
```

This sends a HEAD request and displays response headers.

## 11.2 Inspect Full HTTP Communication

```bash
curl -v http://127.0.0.1:8080
```

This displays additional connection and request information.

Be careful when sharing verbose output because it may contain sensitive information.

## 11.3 Send a Custom Header with curl

```bash
curl \
  -H "X-Test: Academy" \
  http://127.0.0.1:8080
```

## 11.4 Send a Cookie with curl

```bash
curl \
  -b "sessionid=abc123" \
  http://127.0.0.1:8080/dashboard
```

## 11.5 Inspect Cookies Returned by the Server

```bash
curl -i http://127.0.0.1:8080/login
```

Look for:

```http
Set-Cookie: sessionid=abc123; HttpOnly; Secure
```

## 11.6 Save and Reuse Cookies with curl

Save cookies received from the server:

```bash
curl \
  -c cookies.txt \
  -i http://127.0.0.1:8080/login
```

Reuse the saved cookies:

```bash
curl \
  -b cookies.txt \
  -i http://127.0.0.1:8080/dashboard
```

This is useful for understanding session-based application behavior.

Protect `cookies.txt` because it may contain active session credentials.

---

# 12. Practical Examples

All examples in this section assume a local application that you own or are authorized to test.

## Example 1: Basic Custom Header

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -H "X-Test: Academy"
```

**Objective:** Add a custom HTTP header.

## Example 2: Custom User-Agent

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -H "User-Agent: Gobuster-Academy"
```

**Objective:** Change the User-Agent value.

## Example 3: Cookie-Based Enumeration

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -c "sessionid=lab-session"
```

**Objective:** Include a test session cookie.

## Example 4: Custom Header and Cookie

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -H "Accept: application/json" \
  -c "sessionid=lab-session"
```

**Objective:** Combine custom headers and cookies.

## Example 5: Debugging Request Configuration

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -H "X-Test: Academy" \
  -c "sessionid=lab-session" \
  --debug
```

**Objective:** Investigate request behavior with debug output enabled.

Review the output carefully and redact session values before sharing it.

---

# 13. Security Considerations

HTTP headers and cookies are important security components.

Incorrect configurations can introduce security weaknesses.

## 13.1 Exposed Session Cookies

Session cookies should not be published in:

- GitHub repositories.
- Screenshots.
- Public reports.
- Shared terminal logs.
- Unprotected configuration files.

## 13.2 Missing Secure Attribute

Authentication cookies should generally use the Secure attribute when the application operates over HTTPS.

Without it, cookies may be exposed through insecure HTTP communication in environments where they are sent over such connections.

## 13.3 Missing HttpOnly Attribute

Without HttpOnly, JavaScript running in the page may be able to read the cookie through ordinary browser cookie APIs.

HttpOnly reduces this exposure.

It does not prevent all forms of session compromise.

## 13.4 Missing SameSite Configuration

Inappropriate SameSite settings may increase exposure to certain cross-site request forgery scenarios.

Applications should choose a policy appropriate for their authentication and cross-site requirements.

## 13.5 Sensitive Authorization Headers

Example:

```http
Authorization: Bearer SECRET_TOKEN
```

Treat authorization values as credentials.

Do not store real tokens directly in public command examples.

## 13.6 Security Review Checklist

- [ ] Authentication cookies use Secure where appropriate.
- [ ] Sensitive cookies use HttpOnly.
- [ ] SameSite is configured appropriately.
- [ ] Session expiration is defined.
- [ ] Authorization headers are protected.
- [ ] Session values are not exposed in public logs.
- [ ] Cookies are transmitted only to their intended scope.

---

# 14. Common Mistakes

| Mistake | Why It Is a Problem | Better Approach |
|---|---|---|
| Confusing Cookie and Set-Cookie | They have different directions and purposes | Understand request and response headers |
| Forgetting quotation marks | Shell parsing may split header values | Quote header and cookie arguments |
| Using expired cookies | Authentication may fail | Obtain a fresh authorized session |
| Exposing session values | Sessions may be compromised | Redact credentials |
| Confusing authentication and session cookies | Their purposes are not always identical | Inspect application behavior |
| Assuming every server honors User-Agent | Server behavior is application-dependent | Verify the actual response |
| Ignoring cookie attributes | Security and scope may be misunderstood | Inspect Set-Cookie carefully |
| Treating a 403 as proof of a valid directory | Access policies can produce generic responses | Verify independently |

---

# 15. Practical Exercises

Complete these exercises in your own local lab.

## Exercise 1: Identify Request Headers

Analyze:

```http
GET /dashboard HTTP/1.1
Host: localhost:8080
User-Agent: Gobuster
Accept: text/html
Authorization: Bearer test-token
Cookie: sessionid=lab123
```

Answer:

1. Which header identifies the target host?
2. Which header identifies the client?
3. Which header carries authentication credentials?
4. Which header sends cookies?
5. What does the Accept header describe?

## Exercise 2: Identify Response Headers

Analyze:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1024
Set-Cookie: sessionid=lab123; HttpOnly; Secure; SameSite=Lax
```

Answer:

1. What does Content-Type describe?
2. What does Content-Length indicate?
3. What does Set-Cookie do?
4. What is the purpose of HttpOnly?
5. What does Secure control?
6. What does SameSite influence?

## Exercise 3: Custom Header with Gobuster

Run:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -H "X-Test: Academy"
```

Answer:

1. Which custom header is being sent?
2. What is its value?
3. How could you inspect the request?
4. Did the response behavior change?

## Exercise 4: Cookie with Gobuster

Run:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -c "sessionid=lab123"
```

Answer:

1. Which cookie is being sent?
2. What is its value?
3. How can cookies affect enumeration?
4. What happens if the session expires?

## Exercise 5: Compare Authenticated and Unauthenticated Requests

Against a local application, compare:

**Without a session cookie:**

```bash
curl -i http://127.0.0.1:8080/dashboard
```

**With a valid lab session:**

```bash
curl -i \
  -b "sessionid=YOUR_LAB_SESSION" \
  http://127.0.0.1:8080/dashboard
```

Answer:

1. Are the status codes different?
2. Does one request redirect to a login page?
3. Does the response content change?
4. What does this tell you about application authentication?

## Exercise 6: Build a Header and Cookie Report

Create a short report containing:

- Request headers used.
- Response headers observed.
- Cookie names and attributes.
- Authentication behavior.
- Status code differences.
- Security observations.
- Sensitive values removed from the report.

---

# 16. Summary

In this lesson, you learned how HTTP headers and cookies influence web communication.

You explored:

- Request headers.
- Response headers.
- Important HTTP header fields.
- Custom headers in Gobuster.
- Cookie creation and transmission.
- Cookie attributes.
- Authentication and session cookies.
- Sending cookies with Gobuster.
- Header and cookie inspection with curl.
- Security considerations.

Headers and cookies provide important context for understanding application behavior.

They can also determine whether Gobuster receives public or authenticated responses.

---

# 17. Final Key Takeaways

✓ HTTP headers carry metadata between clients and servers.

✓ Request headers and response headers have different purposes.

✓ `User-Agent`, `Host`, `Accept`, and `Authorization` are important request headers.

✓ `Set-Cookie` instructs the client to store a cookie.

✓ `Cookie` sends stored cookie values to the server.

✓ `HttpOnly` restricts ordinary JavaScript access to cookies.

✓ `Secure` restricts cookie transmission to secure connections, subject to browser localhost behavior.

✓ `SameSite` controls cookie behavior in cross-site contexts.

✓ Gobuster supports custom headers with `-H`.

✓ Gobuster supports cookies with `-c`.

✓ Authentication state can change enumeration results.

✓ Never expose real session cookies or authorization tokens.

---

# 18. What's Next?

In the next lesson, we will explore authentication mechanisms.

You will learn how Basic Authentication, Bearer tokens, session-based authentication, and other authentication methods affect HTTP communication and Gobuster enumeration.

**Next Lesson:** `14_Authentication.md`

---

## References

- [MDN – HTTP Headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers)
- [MDN – Cookie Header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cookie)
- [MDN – Set-Cookie Header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)
- [MDN – Using HTTP Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies)
- [RFC 6265 – HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265.html)
- [RFC 9110 – HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
- [Gobuster – Official GitHub Repository](https://github.com/OJ/gobuster)
- [curl Documentation](https://curl.se/docs/)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Improve
</p>