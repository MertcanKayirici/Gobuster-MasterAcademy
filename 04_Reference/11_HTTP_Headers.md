

# Gobuster Master Academy

# 04 — Reference

# Reference 11 — HTTP Headers

---

## Reference Information

**Reference Number:** 11

**Category:** HTTP Request Configuration  
**Difficulty:** Beginner–Intermediate  
**Estimated Reading Time:** 15–20 minutes  
**Tool:** Gobuster  
**Modes:** Directory, DNS, VHost, Fuzz  
**Reference Type:** Technical Reference

---

# Table of Contents

1. Introduction
2. What Are HTTP Headers?
3. HTTP Request Headers
4. Common HTTP Headers
5. Custom Headers in Gobuster
6. User-Agent Configuration
7. Authentication Headers
8. Cookie Headers
9. Headers in Different Gobuster Modes
10. Practical Command Examples
11. Troubleshooting Header Issues
12. Security Considerations
13. Common Mistakes
14. Quick Reference Table
15. References

---

# 1. Introduction

HTTP headers are metadata fields exchanged between clients and servers during HTTP communication.

Gobuster supports custom HTTP headers, allowing testers to modify requests during authorized enumeration.

Headers can be useful when:

- A website requires a specific User-Agent.
- An application expects an authentication token.
- A session cookie is required.
- A custom header influences application behavior.
- A virtual host or reverse proxy uses request metadata.
- The target environment requires specific request configuration.

Understanding HTTP headers helps you interpret how a web application responds to different requests.

---

# 2. What Are HTTP Headers?

HTTP headers provide additional information about an HTTP request or response.

Example HTTP request:

```http
GET /admin HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: text/html
Connection: close
```

Example HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1250
Server: nginx
```

HTTP headers are commonly divided into two categories:

| Header Type | Description |
|---|---|
| Request Headers | Sent by the client to the server |
| Response Headers | Sent by the server to the client |

Gobuster primarily uses request headers to configure outgoing HTTP requests.

---

# 3. HTTP Request Headers

A request header can influence how a server processes an HTTP request.

For example:

```http
Authorization: Bearer YOUR_TOKEN
```

This header provides an authentication credential.

Another example:

```http
User-Agent: Mozilla/5.0
```

This identifies the client software to the server.

Gobuster can send custom headers with its HTTP requests using the appropriate command-line option.

---

# 4. Common HTTP Headers

## 4.1 Host

```http
Host: example.com
```

Identifies the hostname targeted by an HTTP/1.1 request.

It is particularly relevant to virtual hosting, where multiple websites may share the same IP address.

## 4.2 User-Agent

```http
User-Agent: Mozilla/5.0
```

Identifies the client application.

Servers may use this information for compatibility, analytics, or request filtering.

## 4.3 Accept

```http
Accept: text/html,application/json
```

Indicates which response media types the client can accept.

## 4.4 Accept-Language

```http
Accept-Language: en-US,en;q=0.9
```

Indicates the client's preferred response languages.

## 4.5 Content-Type

```http
Content-Type: application/json
```

Describes the media type of the request body.

It is especially important when sending JSON or form data.

## 4.6 Authorization

```http
Authorization: Bearer YOUR_TOKEN
```

Carries authentication credentials.

Common authentication schemes include:

- Basic
- Bearer
- Digest

The application determines which authentication scheme it accepts.

## 4.7 Cookie

```http
Cookie: session=YOUR_SESSION_VALUE
```

Sends cookies previously issued by the server.

Cookies can maintain authenticated sessions and application state.

## 4.8 Referer

```http
Referer: https://example.com/dashboard
```

Indicates the page from which a request originated.

Applications sometimes use this header for navigation logic or request validation.

## 4.9 Origin

```http
Origin: https://example.com
```

Identifies the origin associated with a request.

It is commonly relevant to Cross-Origin Resource Sharing (CORS).

## 4.10 X-Forwarded-For

```http
X-Forwarded-For: 192.0.2.10
```

A commonly used header for identifying the originating client IP address through proxies.

It is important to remember that this value is not inherently trustworthy. Applications should rely on properly configured trusted proxies.

## 4.11 Custom Application Headers

Applications may define their own headers.

Examples:

```http
X-API-Key: YOUR_API_KEY
X-Requested-With: XMLHttpRequest
X-Client-Version: 1.0
```

Their meaning depends on the application.

---

# 5. Custom Headers in Gobuster

Gobuster supports custom HTTP headers through:

```bash
-H, --headers
```

General syntax:

```bash
gobuster dir -u TARGET -w WORDLIST -H "Header: Value"
```

Example:

```bash
gobuster dir \
  -u https://example.com \
  -w common.txt \
  -H "X-Custom-Header: test"
```

This sends the custom header with the requests generated by Gobuster.

## 5.1 Multiple Headers

Multiple custom headers can be supplied by repeating the header option.

Example:

```bash
gobuster dir \
  -u https://example.com \
  -w common.txt \
  -H "X-Environment: staging" \
  -H "Accept: application/json"
```

Always verify the syntax supported by the installed Gobuster version:

```bash
gobuster dir --help
```

## 5.2 When to Use Custom Headers

Custom headers may be useful when:

- An API requires a specific request header.
- A staging application expects an environment header.
- A web application uses custom request metadata.
- An authorized test requires a particular content type.
- The application behaves differently depending on request headers.

---

# 6. User-Agent Configuration

The User-Agent header identifies the client software.

Gobuster provides a dedicated User-Agent option:

```bash
-a, --useragent
```

Example:

```bash
gobuster dir \
  -u https://example.com \
  -w common.txt \
  -a "Mozilla/5.0"
```

A custom User-Agent can help reproduce the behavior of a particular client.

## 6.1 Why User-Agent Matters

Some applications return different responses depending on the User-Agent.

For example:

```http
User-Agent: Mozilla/5.0
```

May receive a different response from:

```http
User-Agent: Gobuster
```

This behavior may be caused by:

- Compatibility rules.
- Reverse proxy configuration.
- Application logic.
- Security filtering.
- Automated traffic detection.

## 6.2 User-Agent vs Custom Header

These two approaches serve different purposes:

| Option | Purpose |
|---|---|
| `-a` | Sets the User-Agent |
| `-H` | Adds custom HTTP headers |

Use the dedicated User-Agent option when configuring that header.

---

# 7. Authentication Headers

Some applications require authentication before exposing protected resources.

Gobuster supports authentication-related configuration in applicable HTTP modes.

## 7.1 Basic Authentication

Gobuster Directory Mode provides:

```bash
-U, --username
-P, --password
```

Example:

```bash
gobuster dir \
  -u https://example.com \
  -w common.txt \
  -U testuser \
  -P 'YOUR_PASSWORD'
```

Use credentials only when they have been explicitly provided for the authorized assessment.

## 7.2 Bearer Token Authentication

Bearer authentication commonly uses:

```http
Authorization: Bearer YOUR_TOKEN
```

It can be supplied as a custom header:

```bash
gobuster dir \
  -u https://example.com \
  -w common.txt \
  -H "Authorization: Bearer YOUR_TOKEN"
```

## 7.3 API Key Authentication

Some applications require an API key:

```http
X-API-Key: YOUR_API_KEY
```

Example:

```bash
gobuster dir \
  -u https://example.com \
  -w common.txt \
  -H "X-API-Key: YOUR_API_KEY"
```

Authentication requirements vary by application.

---

# 8. Cookie Headers

Cookies are commonly used to maintain application sessions.

Example:

```http
Cookie: session=YOUR_SESSION_VALUE
```

Gobuster Directory Mode supports cookie configuration through:

```bash
-c, --cookies
```

Example:

```bash
gobuster dir \
  -u https://example.com \
  -w common.txt \
  -c "session=YOUR_SESSION_VALUE"
```

## 8.1 Multiple Cookies

Multiple cookies can be included in the cookie string:

```bash
gobuster dir \
  -u https://example.com \
  -w common.txt \
  -c "session=VALUE1; preference=VALUE2"
```

## 8.2 When Cookies Are Useful

Cookies may be necessary when:

- Testing authenticated application paths.
- Accessing protected pages.
- Reproducing a browser session.
- Investigating session-dependent responses.

## 8.3 Session Expiration

A session cookie may expire or become invalid.

If Gobuster starts receiving authentication errors during a scan, verify whether the session is still valid.

---

# 9. Headers in Different Gobuster Modes

HTTP headers are relevant to Gobuster modes that make HTTP requests.

| Mode | Header Relevance |
|---|---|
| Directory | Custom headers, authentication, cookies |
| VHost | Host-related request behavior and custom headers |
| Fuzz | Custom headers and request configuration |
| DNS | Not applicable to ordinary DNS queries |
| S3 | Depends on the mode's supported HTTP configuration |
| GCS | Depends on the mode's supported HTTP configuration |
| TFTP | Not applicable; TFTP does not use HTTP headers |

**Important:** Not every flag is available in every mode. Always inspect the relevant mode's help output.

---

# 10. Practical Command Examples

All examples are intended for authorized testing environments.

## Example 1 — Basic Custom Header

```bash
gobuster dir \
  -u https://example.com \
  -w common.txt \
  -H "X-Test-Header: academy"
```

Purpose:

- Adds a custom HTTP header.
- Tests how the application responds to that request metadata.

## Example 2 — Custom User-Agent

```bash
gobuster dir \
  -u https://example.com \
  -w common.txt \
  -a "Mozilla/5.0"
```

Purpose:

- Sets a custom User-Agent.
- Helps reproduce client-specific behavior.

## Example 3 — Bearer Token

```bash
gobuster dir \
  -u https://example.com \
  -w common.txt \
  -H "Authorization: Bearer YOUR_TOKEN"
```

Purpose:

- Sends an authorization token.
- Supports testing protected paths with authorized credentials.

## Example 4 — Session Cookie

```bash
gobuster dir \
  -u https://example.com \
  -w common.txt \
  -c "session=YOUR_SESSION_VALUE"
```

Purpose:

- Sends a session cookie.
- Allows requests to use an existing authorized session.

## Example 5 — Multiple Custom Headers

```bash
gobuster dir \
  -u https://example.com \
  -w common.txt \
  -H "Accept: application/json" \
  -H "X-Environment: staging" \
  -a "Mozilla/5.0"
```

Purpose:

- Combines custom headers and a User-Agent.
- Reproduces a more specific HTTP request configuration.

## Example 6 — Authenticated Directory Enumeration

```bash
gobuster dir \
  -u https://example.com \
  -w common.txt \
  -U testuser \
  -P 'YOUR_PASSWORD' \
  -H "Accept: text/html"
```

Purpose:

- Uses HTTP Basic Authentication.
- Adds a custom Accept header.

---

# 11. Troubleshooting Header Issues

## 11.1 Unexpected 401 Unauthorized

Possible causes:

- Missing authentication credentials.
- Invalid username or password.
- Expired session.
- Incorrect authentication scheme.

Check the authentication requirements before repeating the scan.

## 11.2 Unexpected 403 Forbidden

Possible causes:

- The authenticated user lacks permission.
- The application blocks the request.
- A proxy or security control rejects the request.
- The application requires additional request metadata.

A 403 response does not automatically mean the resource does not exist.

## 11.3 Different Results Between Browser and Gobuster

Possible causes:

- Different User-Agent values.
- Missing cookies.
- Missing authorization headers.
- Different Accept headers.
- Redirect behavior.
- Different session state.

Compare the requests sent by the browser and Gobuster.

## 11.4 Invalid Header Syntax

Incorrect:

```bash
-H "Authorization Bearer TOKEN"
```

Correct:

```bash
-H "Authorization: Bearer TOKEN"
```

Header fields require a colon between the field name and its value.

## 11.5 Header Option Not Recognized

Check the installed version:

```bash
gobuster version
```

Inspect the relevant mode:

```bash
gobuster dir --help
```

Do not assume that every version supports identical flags.

---

# 12. Security Considerations

HTTP headers can contain sensitive information.

Examples include:

- Bearer tokens.
- API keys.
- Session cookies.
- Authentication credentials.
- Internal application metadata.

Follow these practices:

1. Never publish real credentials in command examples.
2. Avoid committing tokens to Git repositories.
3. Use placeholders in documentation.
4. Protect terminal history containing sensitive values.
5. Use authorized test accounts.
6. Revoke exposed credentials when necessary.
7. Avoid sharing session cookies or authentication headers in screenshots.

For repeatable testing, use a dedicated test account and credentials managed securely.

---

# 13. Common Mistakes

## 13.1 Confusing User-Agent and Custom Headers

Use `-a` for User-Agent configuration and `-H` for other custom headers.

## 13.2 Forgetting the Header Colon

HTTP header syntax requires:

```text
Header-Name: Header-Value
```

## 13.3 Using Expired Tokens

An expired token can cause every request to return an authentication error.

Verify the token before starting a long scan.

## 13.4 Sending Unnecessary Headers

Unnecessary headers can make requests harder to reproduce and analyze.

Use only the headers required by the assessment.

## 13.5 Assuming Headers Work in Every Mode

Gobuster modes have different capabilities.

Check mode-specific help before using a flag.

## 13.6 Exposing Credentials in Shell History

Command-line arguments may be stored in shell history or visible to other processes.

Use secure credential-handling practices and avoid placing real secrets in shared documentation.

---

# 14. Quick Reference Table

| Header / Option | Purpose |
|---|---|
| `Host` | Identifies the requested hostname |
| `User-Agent` | Identifies the client |
| `Accept` | Specifies acceptable response media types |
| `Accept-Language` | Specifies preferred languages |
| `Content-Type` | Describes request body format |
| `Authorization` | Sends authentication credentials |
| `Cookie` | Sends session or application cookies |
| `Referer` | Identifies the referring page |
| `Origin` | Identifies the request origin |
| `X-Forwarded-For` | Commonly carries a client IP through proxies |
| `-H` | Adds custom HTTP headers |
| `-a` | Sets the User-Agent |
| `-c` | Sets cookies in Directory Mode |
| `-U` | Sets the Basic Authentication username in Directory Mode |
| `-P` | Sets the Basic Authentication password in Directory Mode |

## Essential Commands

Custom header:

```bash
gobuster dir -u https://example.com -w common.txt -H "X-Test: value"
```

Custom User-Agent:

```bash
gobuster dir -u https://example.com -w common.txt -a "Mozilla/5.0"
```

Cookie:

```bash
gobuster dir -u https://example.com -w common.txt -c "session=VALUE"
```

Bearer token:

```bash
gobuster dir -u https://example.com -w common.txt -H "Authorization: Bearer TOKEN"
```

Mode help:

```bash
gobuster dir --help
```

---

# 15. References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster README](https://github.com/OJ/gobuster#readme)
- [MDN — HTTP Headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers)
- [MDN — HTTP Authentication](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Authentication)
- [OWASP — Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>04 — Reference</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

