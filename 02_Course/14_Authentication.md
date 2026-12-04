# Gobuster Master Academy

# Course 14

# Authentication

---

## Course Information

**Course Number:** 14

**Difficulty:** Intermediate

**Estimated Reading Time:** 30–35 minutes

**Prerequisites:** HTTP Fundamentals, HTTP Headers and Cookies, HTTP Status Codes

**Tool:** Gobuster

**Category:** Authentication and Access Control

---

# Table of Contents

1. Introduction to Authentication
2. Authentication vs. Authorization
3. HTTP Authentication Framework
4. Basic Authentication
5. Digest Authentication
6. Bearer Token Authentication
7. Session-Based Authentication
8. API Key Authentication
9. Authentication in Gobuster
10. Username and Password Options
11. Custom Authorization Headers
12. Cookie-Based Authentication
13. Redirects and Authentication Responses
14. Authentication Troubleshooting
15. Security Considerations
16. Practical Exercises
17. Summary
18. Final Key Takeaways
19. What's Next?

---

# 1. Introduction to Authentication

Authentication is the process of verifying the identity of a user, application, or system.

Web applications use authentication to determine who is making a request.

Common authentication methods include:

- Username and password.
- HTTP Basic Authentication.
- HTTP Digest Authentication.
- Bearer tokens.
- Session cookies.
- API keys.
- Client certificates.

During web enumeration, authentication can significantly affect the responses returned by a server.

Consider the following example:

```http
GET /dashboard HTTP/1.1
Host: example.test
```

The server responds:

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Basic realm="Restricted"
```

This indicates that the resource requires authentication using the advertised Basic scheme.

After providing valid credentials, the response may become:

```http
HTTP/1.1 200 OK
```

This difference is important when performing authorized enumeration.

## 1.1 Why Authentication Matters in Gobuster

Consider an application with these paths:

```text
/
/login
/dashboard
/admin
/api
```

Without authentication, Gobuster may receive:

```text
/dashboard (Status: 302)
/admin     (Status: 403)
/api       (Status: 401)
```

With valid authentication, the responses may change.

For example:

```text
/dashboard (Status: 200)
/admin     (Status: 200)
/api       (Status: 200)
```

The actual behavior depends on the application.

Authentication allows you to examine resources available to an authorized user rather than only public resources.

---

# 2. Authentication vs. Authorization

Authentication and authorization are related but different concepts.

## 2.1 Authentication

Authentication answers:

**Who are you?**

Examples:

- Username and password.
- Session authentication.
- Bearer token validation.
- Client certificate authentication.

## 2.2 Authorization

Authorization answers:

**What are you allowed to access?**

Examples:

- Administrator permissions.
- Standard user permissions.
- Read-only access.
- Resource-specific permissions.

## 2.3 Practical Example

Imagine an application with three user roles:

| User | Role | Permissions |
|---|---|---|
| Alice | Administrator | Full application access |
| Bob | Editor | Create and modify content |
| Charlie | Viewer | Read-only access |

All three users may authenticate successfully.

However, their authorization levels are different.

A successful login does not automatically grant access to every resource.

## 2.4 Why This Distinction Matters

Suppose Gobuster discovers:

```text
/admin (Status: 403)
```

Possible explanations include:

- The user is not authenticated.
- The user is authenticated but lacks permission.
- A proxy or firewall blocks the request.
- The application returns a generic forbidden response.

A status code alone cannot distinguish these possibilities.

---

# 3. HTTP Authentication Framework

HTTP defines a framework for authentication using request and response headers.

Two important headers are:

**WWW-Authenticate**

Sent by the server to advertise an authentication challenge.

Example:

```http
WWW-Authenticate: Basic realm="Restricted"
```

**Authorization**

Sent by the client to provide authentication credentials.

Example:

```http
Authorization: Basic dXNlcjpwYXNzd29yZA==
```

## 3.1 Authentication Flow

```text
Client
  |
  | Request without credentials
  v
Server
  |
  | 401 Unauthorized
  | WWW-Authenticate: Basic
  v
Client
  |
  | Request with Authorization
  v
Server validates credentials
  |
  +------ Valid ------> Protected resource
  |
  +------ Invalid ----> Authentication failure
```

## 3.2 Common Authentication Schemes

| Scheme | Description |
|---|---|
| Basic | Username and password encoded with Base64 |
| Digest | Challenge-response authentication |
| Bearer | Access token presented by the client |
| Negotiate | Negotiated authentication mechanisms, commonly involving Kerberos or NTLM |
| Mutual | Certificate-based mutual authentication |

The available authentication mechanisms depend on the server and application.

---

# 4. Basic Authentication

Basic Authentication is an HTTP authentication scheme defined by RFC 7617.

It sends a username and password in the Authorization header.

The credentials are encoded using Base64.

## 4.1 Basic Authentication Structure

```http
Authorization: Basic BASE64_CREDENTIALS
```

For example, the test credentials:

```text
username:password
```

Can be represented as:

```text
dXNlcm5hbWU6cGFzc3dvcmQ=
```

The resulting request header is:

```http
Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=
```

## 4.2 Important: Base64 Is Not Encryption

Base64 is an encoding mechanism.

It does not protect credentials from being read by someone who can inspect the encoded value.

For this reason, Basic Authentication should be used over HTTPS.

## 4.3 Basic Authentication with curl

```bash
curl -u username:password \
  http://127.0.0.1:8080/protected
```

curl constructs the Basic Authorization header.

For safer interactive use, omit the password:

```bash
curl -u username \
  http://127.0.0.1:8080/protected
```

curl can prompt for the password.

## 4.4 Basic Authentication with Gobuster

Gobuster provides two options for Basic Authentication:

```text
-U, --username
-P, --password
```

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -U testuser \
  -P testpassword
```

When the username is supplied but the password is omitted, Gobuster prompts for the password interactively.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -U testuser
```

This is preferable to placing a real password directly in the command line.

## 4.5 When to Use Basic Authentication

Use this method when the authorized target explicitly requires HTTP Basic Authentication.

Do not assume that every login form uses Basic Authentication.

---

# 5. Digest Authentication

Digest Authentication is an HTTP authentication scheme defined by RFC 7616.

Unlike Basic Authentication, Digest uses a challenge-response mechanism.

## 5.1 How Digest Works

A simplified flow:

1. Client sends an unauthenticated request.
2. Server returns a `401 Unauthorized` response.
3. Server provides a Digest challenge.
4. Client calculates a response using the challenge and credentials.
5. Client sends the calculated response.
6. Server validates the response.

Example challenge:

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Digest realm="Restricted",
                  nonce="example-nonce",
                  qop="auth",
                  algorithm=MD5
```

## 5.2 Important Concepts

| Parameter | Purpose |
|---|---|
| realm | Identifies the protection space |
| nonce | Server-provided challenge value |
| qop | Quality of protection |
| algorithm | Digest calculation algorithm |
| response | Client-calculated authentication response |

## 5.3 Digest Authentication and Gobuster

Gobuster's documented username and password options implement Basic Authentication.

They should not be assumed to implement HTTP Digest Authentication.

If the target requires Digest Authentication, verify the installed Gobuster version's capabilities and consider an appropriate HTTP client for testing the authentication flow.

Example using curl:

```bash
curl --digest \
  -u testuser \
  http://127.0.0.1:8080/protected
```

curl prompts for the password when it is omitted.

---

# 6. Bearer Token Authentication

Bearer Authentication uses an access token to authorize requests.

It is commonly used by APIs and OAuth 2.0-protected resources.

## 6.1 Authorization Header

The standard structure is:

```http
Authorization: Bearer ACCESS_TOKEN
```

Example:

```http
GET /api/profile HTTP/1.1
Host: example.test
Authorization: Bearer example-token
```

The server validates the token before granting access.

## 6.2 What Is a Bearer Token?

A bearer token is a credential that grants access to resources according to the permissions associated with that token.

Possession of a valid bearer token is generally sufficient to use it.

Therefore, bearer tokens must be protected.

## 6.3 Bearer Token with curl

```bash
curl \
  -H "Authorization: Bearer YOUR_TEST_TOKEN" \
  http://127.0.0.1:8080/api/profile
```

## 6.4 Bearer Token with Gobuster

Gobuster supports custom headers through:

```text
-H, --headers
```

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -H "Authorization: Bearer YOUR_TEST_TOKEN"
```

This sends the Authorization header with requests.

## 6.5 JWT and Bearer Tokens

A JWT (JSON Web Token) is a token format.

A JWT may be used as a Bearer token, but not every Bearer token is a JWT.

A JWT commonly contains three Base64URL-encoded parts:

```text
HEADER.PAYLOAD.SIGNATURE
```

The server must validate the token according to its security configuration.

Decoding a JWT does not prove that it is valid.

---

# 7. Session-Based Authentication

Many web applications use session-based authentication.

After a successful login, the server creates or references a session and sends a session cookie.

## 7.1 Session Authentication Flow

```text
Client
  |
  | POST /login
  | username + password
  v
Server validates credentials
  |
  | Set-Cookie: sessionid=abc123
  v
Client stores session cookie
  |
  | GET /dashboard
  | Cookie: sessionid=abc123
  v
Server validates session
  |
  v
Authenticated response
```

## 7.2 Example Session Cookie

```http
Set-Cookie: sessionid=abc123; HttpOnly; Secure; SameSite=Lax
```

The browser stores the cookie according to its attributes.

## 7.3 Session Authentication with curl

Send a known test cookie:

```bash
curl \
  -b "sessionid=YOUR_LAB_SESSION" \
  http://127.0.0.1:8080/dashboard
```

## 7.4 Session Authentication with Gobuster

Gobuster supports cookies through:

```text
-c, --cookies
```

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -c "sessionid=YOUR_LAB_SESSION"
```

## 7.5 Session Expiration

Sessions can expire because of:

- A configured expiration time.
- User logout.
- Server-side session invalidation.
- Password changes.
- Security policy enforcement.

An expired session may cause:

```http
HTTP/1.1 302 Found
Location: /login
```

or:

```http
HTTP/1.1 401 Unauthorized
```

The exact response depends on the application.

---

# 8. API Key Authentication

API keys are credentials used to identify or authorize API clients.

An application may accept API keys through HTTP headers.

Example:

```http
X-API-Key: YOUR_TEST_API_KEY
```

Another application may use:

```http
Authorization: ApiKey YOUR_TEST_API_KEY
```

There is no single universal API-key header format.

Always follow the target application's documentation.

## 8.1 API Key with curl

```bash
curl \
  -H "X-API-Key: YOUR_TEST_API_KEY" \
  http://127.0.0.1:8080/api/data
```

## 8.2 API Key with Gobuster

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -H "X-API-Key: YOUR_TEST_API_KEY"
```

## 8.3 API Key vs. Bearer Token

| API Key | Bearer Token |
|---|---|
| Identifies or authorizes an API client | Grants access through token possession |
| Header format depends on application | Commonly uses `Authorization: Bearer` |
| May have limited permissions | May contain scopes or other claims |
| Often long-lived, depending on design | Often issued with an expiration |

These are conceptual distinctions; implementations vary.

---

# 9. Authentication in Gobuster

Gobuster provides several HTTP options relevant to authentication.

The following options are particularly important:

| Option | Description |
|---|---|
| `-U, --username` | Username for Basic Authentication |
| `-P, --password` | Password for Basic Authentication |
| `-c, --cookies` | Cookies to use for requests |
| `-H, --headers` | Custom HTTP headers |
| `-r, --follow-redirect` | Follow redirects |
| `-u, --url` | Target URL |

## 9.1 Check Your Installed Version

Always verify the available options:

```bash
gobuster dir --help
```

You can also inspect the general help:

```bash
gobuster --help
```

## 9.2 Choose the Correct Authentication Method

| Target Requirement | Gobuster Configuration |
|---|---|
| HTTP Basic Authentication | `-U` and `-P` |
| Bearer token | `-H "Authorization: Bearer ..."` |
| Session cookie | `-c "sessionid=..."` |
| API key header | `-H "X-API-Key: ..."` |
| Custom authentication header | `-H "Header: Value"` |
| Digest Authentication | Verify support; use an appropriate client if necessary |

Gobuster does not automatically log in through arbitrary HTML login forms.

If an application uses a custom login workflow, you may need to authenticate separately and obtain a valid session cookie or token.

---

# 10. Username and Password Options

Let's examine Basic Authentication more closely.

## 10.1 Username and Password Together

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -U testuser \
  -P testpassword
```

## 10.2 Interactive Password Prompt

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -U testuser
```

Gobuster prompts for the password when the username is supplied without one.

This avoids writing the password directly in the command.

## 10.3 Why Interactive Input Is Better

Command-line passwords may be exposed through:

- Shell history.
- Process inspection.
- Terminal recordings.
- Screenshots.
- Shared command logs.

Interactive input reduces some of these risks.

It does not eliminate every possible credential exposure.

## 10.4 Verify Authentication

Use curl or another appropriate client to confirm that the credentials work before running a larger enumeration.

Example:

```bash
curl -u testuser \
  -I http://127.0.0.1:8080/protected
```

Compare the response with an unauthenticated request.

---

# 11. Custom Authorization Headers

When an application uses a non-Basic authentication scheme, custom headers are often the most flexible approach.

## 11.1 Bearer Authorization

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -H "Authorization: Bearer YOUR_TEST_TOKEN"
```

## 11.2 API Key

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -H "X-API-Key: YOUR_TEST_API_KEY"
```

## 11.3 Custom Application Header

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -H "X-Application-Token: YOUR_TEST_VALUE"
```

## 11.4 Multiple Headers

Gobuster supports repeated `-H` options.

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -H "Authorization: Bearer YOUR_TEST_TOKEN" \
  -H "Accept: application/json" \
  -H "X-Client: Academy"
```

Each header is supplied as a separate argument.

---

# 12. Cookie-Based Authentication

Some applications authenticate users through cookies rather than an Authorization header.

## 12.1 Example

```http
Cookie: sessionid=abc123
```

Gobuster command:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -c "sessionid=abc123"
```

## 12.2 Multiple Cookies

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -c "sessionid=abc123; theme=dark"
```

## 12.3 Cookies vs. Authorization Header

| Cookie | Authorization Header |
|---|---|
| Commonly used for browser sessions | Commonly used for API authentication |
| Can be sent automatically by browsers | Usually configured explicitly by the client |
| Controlled by cookie scope and browser policies | Sent as an HTTP request header |
| May be vulnerable to CSRF depending on application design | Not automatically attached by browsers in the same way |

The application determines which mechanism is accepted.

---

# 13. Redirects and Authentication Responses

Authentication frequently affects redirect behavior.

## 13.1 Redirect to Login

Example:

```http
HTTP/1.1 302 Found
Location: /login
```

This may indicate that the application requires an authenticated session.

## 13.2 Follow Redirects with Gobuster

Gobuster provides:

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

This enables redirect following.

## 13.3 Important Consideration

Following redirects changes how responses are handled.

For example, an unauthenticated request to `/admin` may redirect to `/login`.

If redirects are followed, the final response may represent the login page rather than the original protected path.

Therefore, inspect redirect behavior carefully.

## 13.4 Compare Redirect Behavior

Without following redirects:

```bash
curl -I http://127.0.0.1:8080/admin
```

Following redirects:

```bash
curl -IL http://127.0.0.1:8080/admin
```

Compare:

- Initial status code.
- Redirect destination.
- Final status code.
- Final response headers.

---

# 14. Authentication Troubleshooting

Authentication problems can make valid resources appear inaccessible.

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| 401 Unauthorized | Missing or invalid credentials | Verify authentication scheme |
| 403 Forbidden | Insufficient permissions or access policy | Check authorized account permissions |
| 302 to login | Missing or expired session | Obtain a valid session |
| Basic Authentication fails | Incorrect username or password | Verify credentials |
| Bearer token rejected | Expired, invalid, or insufficiently scoped token | Obtain a valid authorized token |
| Cookie rejected | Expired or incorrect session cookie | Refresh the session |
| API key rejected | Incorrect key or header format | Check API documentation |
| Gobuster returns unexpected results | Authentication configuration differs from application requirements | Verify requests independently |
| Redirect loop | Application or session configuration problem | Inspect redirect chain |

## 14.1 Verify Basic Authentication

```bash
curl -u testuser \
  -i http://127.0.0.1:8080/protected
```

## 14.2 Verify Bearer Authentication

```bash
curl \
  -H "Authorization: Bearer YOUR_TEST_TOKEN" \
  -i http://127.0.0.1:8080/api/profile
```

## 14.3 Verify Cookie Authentication

```bash
curl \
  -b "sessionid=YOUR_LAB_SESSION" \
  -i http://127.0.0.1:8080/dashboard
```

## 14.4 Compare Authenticated and Unauthenticated Responses

Always compare the two request states.

A successful authentication test should establish that the application recognizes the supplied credentials or session.

Do not assume that a successful HTTP response proves the intended user identity or authorization level without further verification.

---

# 15. Security Considerations

Authentication credentials are sensitive information.

During security testing, protect them carefully.

## 15.1 Use HTTPS

Basic credentials and bearer tokens must be protected during transport.

Use HTTPS and validate the server certificate.

Avoid disabling TLS verification in real environments.

## 15.2 Protect Bearer Tokens

Anyone who obtains a valid bearer token may be able to use it.

Recommended practices:

- Use short-lived tokens where appropriate.
- Limit token permissions.
- Avoid sharing tokens.
- Revoke compromised tokens.
- Never commit tokens to GitHub.

## 15.3 Protect Session Cookies

Session cookies can provide access to authenticated sessions.

Never publish:

- Session identifiers.
- Authentication cookies.
- Refresh tokens.
- API keys.
- Authorization headers.

## 15.4 Avoid Exposing Credentials in Shell History

Avoid writing production credentials directly into shell commands.

Prefer interactive prompts or controlled secret-management mechanisms where supported.

## 15.5 Use Only Authorized Credentials

Only test credentials and authentication mechanisms that you own or have explicit permission to use.

Do not attempt to access another user's account or reuse another person's session.

---

# 16. Practical Exercises

Complete these exercises using an application you own or an authorized local lab.

## Exercise 1: Authentication vs. Authorization

Answer:

1. What is authentication?
2. What is authorization?
3. Can a user authenticate successfully but still receive a 403 response?
4. Why?

## Exercise 2: Basic Authentication

Run:

```bash
curl -u testuser \
  -i http://127.0.0.1:8080/protected
```

Answer:

1. What authentication scheme is being used?
2. What does the `-u` option do?
3. What happens if the credentials are invalid?
4. Why should Basic Authentication use HTTPS?

## Exercise 3: Gobuster Basic Authentication

Run:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -U testuser
```

Answer:

1. What does `-U` specify?
2. What happens when `-P` is omitted?
3. Why is an interactive password prompt useful?

## Exercise 4: Bearer Token Authentication

Run:

```bash
curl \
  -H "Authorization: Bearer YOUR_TEST_TOKEN" \
  -i http://127.0.0.1:8080/api/profile
```

Answer:

1. Which HTTP header carries the token?
2. What does the Bearer scheme represent?
3. Why must bearer tokens be protected?
4. Is every bearer token a JWT?

## Exercise 5: Gobuster with a Bearer Token

Run:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -H "Authorization: Bearer YOUR_TEST_TOKEN"
```

Answer:

1. Which option adds the Authorization header?
2. Does Gobuster automatically obtain the token?
3. What must you do if the token expires?

## Exercise 6: Session-Based Authentication

Run:

```bash
curl \
  -b "sessionid=YOUR_LAB_SESSION" \
  -i http://127.0.0.1:8080/dashboard
```

Answer:

1. Which option sends the cookie?
2. How does the server use the session identifier?
3. What happens when the session expires?
4. Why should session cookies be protected?

## Exercise 7: Compare Authentication Methods

Complete the table:

| Authentication Method | Gobuster Configuration |
|---|---|
| Basic Authentication | ? |
| Bearer Token | ? |
| Session Cookie | ? |
| API Key | ? |

## Exercise 8: Build an Authentication Report

Prepare a short report containing:

- Target application.
- Authentication method.
- Request headers used.
- Cookie information, if applicable.
- Response status codes.
- Redirect behavior.
- Authentication result.
- Authorization observations.
- Sensitive values redacted.

---

# 17. Summary

In this lesson, you learned how authentication works and how it affects web enumeration.

You explored:

- Authentication and authorization.
- The HTTP authentication framework.
- Basic Authentication.
- Digest Authentication.
- Bearer tokens.
- Session-based authentication.
- API keys.
- Gobuster username and password options.
- Custom Authorization headers.
- Cookie-based authentication.
- Redirect behavior.
- Authentication troubleshooting.
- Credential security.

The most important concept is selecting the correct authentication method for the target application.

Gobuster can send credentials through Basic Authentication, cookies, and custom headers, but it does not automatically handle every application-specific login workflow.

---

# 18. Final Key Takeaways

✓ Authentication verifies identity.

✓ Authorization determines access permissions.

✓ Basic Authentication uses Base64-encoded username and password credentials.

✓ Base64 is encoding, not encryption.

✓ Digest Authentication uses a challenge-response mechanism.

✓ Bearer tokens are commonly sent through the Authorization header.

✓ A JWT is a token format, not an authentication scheme by itself.

✓ Session-based authentication commonly uses cookies.

✓ API key header formats depend on the application.

✓ Gobuster supports Basic Authentication with `-U` and `-P`.

✓ Gobuster supports custom authentication headers with `-H`.

✓ Gobuster supports session cookies with `-c`.

✓ Gobuster does not automatically log in through arbitrary web forms.

✓ Authentication and authorization must be analyzed separately.

✓ Never expose credentials, tokens, or session cookies.

---

# 19. What's Next?

In the next lesson, we will explore proxies and TLS.

You will learn how HTTP and HTTPS communication works through proxies, how TLS certificates are validated, and how Gobuster can be configured for authorized testing environments that use proxies or custom certificates.

**Next Lesson:** `15_Proxies_and_TLS.md`

---

## References

- [Gobuster – Official GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster – HTTP Options Implementation](https://github.com/OJ/gobuster/blob/master/cli/options.go)
- [RFC 7617 – The Basic HTTP Authentication Scheme](https://www.rfc-editor.org/rfc/rfc7617.html)
- [RFC 7616 – HTTP Digest Authentication](https://www.rfc-editor.org/rfc/rfc7616.html)
- [RFC 6750 – OAuth 2.0 Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750.html)
- [MDN – HTTP Authentication](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Authentication)
- [IANA – HTTP Authentication Scheme Registry](https://www.iana.org/assignments/http-authschemes/http-authschemes.xhtml)
- [curl – HTTP Authentication](https://curl.se/docs/httpscripting.html)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Improve
</p>