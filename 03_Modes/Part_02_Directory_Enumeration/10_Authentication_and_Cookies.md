

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 10 — Authentication and Cookies

---

## Course Information

**Course Number:** 10

**Module:** Part 02 — Directory Enumeration

**Difficulty:** Intermediate

**Estimated Reading Time:** 35–40 minutes

**Prerequisites:**

- Gobuster installation and setup.
- Directory Mode fundamentals.
- Basic HTTP knowledge.
- HTTP Headers and Cookies.
- Response Length Analysis.

**Tool:** Gobuster

**Category:** Authentication-Based Enumeration

---

# Table of Contents

1. Introduction
2. Understanding Web Authentication
3. Authentication and Directory Enumeration
4. Understanding HTTP Cookies
5. The `-c` Cookie Option
6. Using Session Cookies
7. Authentication with Custom Headers
8. Basic Authentication
9. Combining Authentication with Other Options
10. Analyzing Authenticated Responses
11. Session Management and Security
12. Practical Authentication Workflow
13. Troubleshooting
14. Common Mistakes
15. Practical Exercises
16. Knowledge Check

---

# 1. Introduction

Not every web resource is publicly accessible.

Many web applications protect certain pages behind authentication.

For example:

```text
/login
/dashboard
/admin
/profile
/settings
```

An unauthenticated user may receive:

```text
HTTP/1.1 302 Found
Location: /login
```

However, an authenticated user may receive:

```text
HTTP/1.1 200 OK
```

This means enumeration results can change depending on the authentication state of the request.

Gobuster Directory Mode supports authentication-related request configuration through options such as:

- `-c` for cookies.
- `-H` for custom HTTP headers.
- `-U` and `-P` for HTTP Basic Authentication credentials.

In this lesson, you will learn how to perform authenticated directory enumeration in an authorized lab.

---

# 2. Understanding Web Authentication

Authentication is the process of verifying the identity of a user or system.

A typical web application authentication process looks like this:

```text
           User Opens Application
                    |
                    v
              Login Page
                    |
                    v
          User Submits Credentials
                    |
                    v
          Server Validates Credentials
                    |
             +------+------+
             |             |
          Invalid        Valid
             |             |
             v             v
        Login Error    Session Created
                           |
                           v
                   Session Identifier
                           |
                           v
                   Protected Resources
```

After successful authentication, the application may issue a session cookie.

The browser sends this cookie with subsequent requests.

The server uses it to associate requests with an authenticated session.

## 2.1 Authentication vs. Authorization

These concepts are related but different.

| Concept | Meaning |
|---|---|
| Authentication | Determines who the user is |
| Authorization | Determines what the user can access |

For example:

- Authentication confirms that a user has logged in.
- Authorization determines whether that user can access `/admin`.

A valid session does not necessarily provide administrator privileges.

---

# 3. Authentication and Directory Enumeration

Gobuster sends HTTP requests to candidate paths generated from a wordlist.

Without authentication, the application may redirect protected requests to a login page.

Example:

```text
/admin       (Status: 302)
/dashboard   (Status: 302)
/settings    (Status: 302)
```

After authentication, the same paths may produce different responses:

```text
/admin       (Status: 403)
/dashboard   (Status: 200)
/settings    (Status: 200)
```

This illustrates why authentication state matters.

## 3.1 Unauthenticated Enumeration

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt
```

The application receives requests without an authenticated session.

## 3.2 Authenticated Enumeration

After obtaining a valid session cookie from your own lab application:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -c "session=YOUR_SESSION_VALUE"
```

The requests include the specified cookie.

The application can then process them according to the session's permissions.

---

# 4. Understanding HTTP Cookies

HTTP cookies are small pieces of data stored by a client and sent to a server through HTTP requests.

A server can issue a cookie using the `Set-Cookie` response header.

Example:

```http
HTTP/1.1 200 OK
Set-Cookie: session=abc123; HttpOnly; Secure; SameSite=Lax
```

The browser may later send:

```http
GET /dashboard HTTP/1.1
Host: 127.0.0.1:8080
Cookie: session=abc123
```

The server can use the session identifier to identify the authenticated session.

## 4.1 Common Cookie Attributes

| Attribute | Purpose |
|---|---|
| `HttpOnly` | Prevents ordinary JavaScript access to the cookie |
| `Secure` | Restricts transmission to secure HTTPS connections |
| `SameSite` | Controls certain cross-site cookie behaviors |
| `Path` | Defines the URL path scope |
| `Domain` | Defines the domain scope |
| `Expires` | Defines an expiration date |
| `Max-Age` | Defines the cookie lifetime in seconds |

These attributes influence how browsers handle cookies.

Gobuster sends configured cookies as part of its HTTP requests; it does not reproduce the complete browser cookie-management process.

## 4.2 Session Cookies vs. Persistent Cookies

**Session cookies** are generally associated with a temporary browser session.

**Persistent cookies** have an expiration time or maximum age.

An application may use either type for authentication.

---

# 5. The `-c` Cookie Option

Gobuster Directory Mode uses `-c` to specify cookies.

## 5.1 Basic Syntax

```bash
gobuster dir \
  -u TARGET_URL \
  -w WORDLIST \
  -c "COOKIE_NAME=COOKIE_VALUE"
```

## 5.2 Example

Assume your local application provides this session cookie:

```text
session=abc123
```

You can use:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -c "session=abc123"
```

The cookie is included in the requests Gobuster sends.

The example value is illustrative. Replace it with a valid session value generated by your own lab.

## 5.3 Multiple Cookies

An application may require multiple cookies.

Example:

```text
session=abc123
theme=dark
```

Pass them together:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -c "session=abc123; theme=dark"
```

Separate cookies using semicolons.

## 5.4 Important Considerations

- Use valid cookies from your authorized test session.
- Check whether the session has expired.
- Confirm that the cookie belongs to the correct application.
- Avoid sharing session values in reports.
- Do not commit real session cookies to Git repositories.

---

# 6. Using Session Cookies

A session cookie is often required to access protected application resources.

## 6.1 Obtain a Session from Your Lab

Log in to your local application using a browser.

Open the browser's developer tools.

Navigate to the storage or application section and locate the cookies associated with your local application.

Identify the session cookie used by the application.

Do not copy cookies from accounts or systems you do not own or have explicit permission to test.

## 6.2 Inspect the Session with curl

You can test a session cookie independently before using Gobuster.

```bash
curl -i \
  -H "Cookie: session=YOUR_SESSION_VALUE" \
  http://127.0.0.1:8080/dashboard
```

Review:

- HTTP status code.
- Redirect destination.
- Response headers.
- Response body.
- Whether the application recognizes the session.

## 6.3 Compare Authenticated and Unauthenticated Requests

Unauthenticated request:

```bash
curl -i http://127.0.0.1:8080/dashboard
```

Authenticated request:

```bash
curl -i \
  -H "Cookie: session=YOUR_SESSION_VALUE" \
  http://127.0.0.1:8080/dashboard
```

Compare the responses.

Possible differences include:

- HTTP status codes.
- Redirect behavior.
- Response body.
- Response length.
- Access permissions.

## 6.4 Run Gobuster with the Session

After verifying the session:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -c "session=YOUR_SESSION_VALUE" \
  -t 5
```

This performs directory enumeration using the configured session cookie.

---

# 7. Authentication with Custom Headers

Some applications use custom headers to identify requests or provide authentication information.

Gobuster supports custom HTTP headers with `-H`.

## 7.1 Basic Syntax

```bash
gobuster dir \
  -u TARGET_URL \
  -w WORDLIST \
  -H "HEADER_NAME: HEADER_VALUE"
```

## 7.2 Example: Custom Header

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -H "X-Lab-Token: YOUR_TEST_TOKEN"
```

This sends the specified header with requests.

The example header is for a controlled lab application. It is not a standard authentication mechanism.

## 7.3 Example: Bearer Token

Some applications use bearer tokens in the `Authorization` header.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -H "Authorization: Bearer YOUR_TEST_TOKEN"
```

The token must be valid for the target application.

## 7.4 Multiple Custom Headers

You can provide multiple `-H` options.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -H "Authorization: Bearer YOUR_TEST_TOKEN" \
  -H "X-Lab-Client: Gobuster"
```

Use only headers required by the application.

---

# 8. Basic Authentication

HTTP Basic Authentication is an authentication scheme in which credentials are transmitted using the HTTP `Authorization` header.

Gobuster provides:

- `-U` for the username.
- `-P` for the password.

## 8.1 Basic Syntax

```bash
gobuster dir \
  -u TARGET_URL \
  -w WORDLIST \
  -U USERNAME \
  -P PASSWORD
```

## 8.2 Example

For a local application configured with test credentials:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -U labuser \
  -P labpassword
```

Replace the example credentials with the credentials configured in your own lab.

## 8.3 How Basic Authentication Works

Conceptually, the client sends an authorization header containing a Base64-encoded representation of the username and password.

Example structure:

```http
Authorization: Basic BASE64_ENCODED_CREDENTIALS
```

Base64 is an encoding format, not encryption.

For this reason, Basic Authentication should be protected by HTTPS when used outside an isolated local lab.

## 8.4 Basic Authentication vs. Session Cookies

| Feature | Basic Authentication | Session Cookie |
|---|---|---|
| Credentials | Username and password | Session identifier |
| Request mechanism | Authorization header | Cookie header |
| Session management | Usually handled by the authentication scheme or server | Usually managed by the application |
| Typical use | Protected HTTP resources | Logged-in web applications |

The correct method depends on how the target application implements authentication.

---

# 9. Combining Authentication with Other Options

Authentication can be combined with other Directory Mode options.

## 9.1 Authenticated Scan with Response Length

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -c "session=YOUR_SESSION_VALUE" \
  -l
```

This displays response lengths while using the session cookie.

## 9.2 Authenticated Scan with Extensions

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -c "session=YOUR_SESSION_VALUE" \
  -x html,txt,json
```

## 9.3 Authenticated Scan with Output File

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -c "session=YOUR_SESSION_VALUE" \
  -o authenticated-results.txt
```

## 9.4 Authenticated Scan with Custom Headers

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -H "Authorization: Bearer YOUR_TEST_TOKEN" \
  -t 5
```

## 9.5 Verify the Available Flags

Before using authentication options, inspect the installed version:

```bash
gobuster dir --help
```

This is especially important when working with different Gobuster releases.

---

# 10. Analyzing Authenticated Responses

An authenticated scan can produce different results from an unauthenticated scan.

Consider this illustrative comparison:

| Path | Without Authentication | With Authentication |
|---|---|---|
| `/dashboard` | 302 | 200 |
| `/profile` | 302 | 200 |
| `/settings` | 302 | 200 |
| `/admin` | 302 | 403 |

Possible interpretations:

- `/dashboard` may be available to authenticated users.
- `/profile` may be available to authenticated users.
- `/settings` may require an authenticated session.
- `/admin` may require additional privileges.

These are hypotheses, not confirmed conclusions.

## 10.1 Investigate Redirects

An unauthenticated request may redirect to:

```text
/login
```

Inspect the response:

```bash
curl -i http://127.0.0.1:8080/dashboard
```

Then compare it with an authenticated request.

## 10.2 Investigate Session Expiration

If an authenticated scan unexpectedly behaves like an unauthenticated scan, the session may have expired.

Test the cookie again:

```bash
curl -i \
  -H "Cookie: session=YOUR_SESSION_VALUE" \
  http://127.0.0.1:8080/dashboard
```

If the application redirects to the login page, obtain a new valid session through the authorized login process.

## 10.3 Investigate Authorization Differences

A valid session does not guarantee access to every resource.

For example:

```text
/dashboard   200
/admin       403
```

This may indicate role-based authorization.

Validate the expected permissions using the test account's documented role.

---

# 11. Session Management and Security

Authentication introduces additional operational considerations.

## 11.1 Protect Session Cookies

Session cookies can provide access to an authenticated account.

Treat them as sensitive credentials.

Never:

- Publish real session cookies.
- Add session values to Git commits.
- Share them in screenshots.
- Store them in public documentation.
- Use another person's session without authorization.

## 11.2 Session Expiration

Sessions can expire because of:

- Time limits.
- User logout.
- Server-side session invalidation.
- Password changes.
- Security policy.
- Application restarts.

A previously valid cookie may no longer work.

## 11.3 HTTPS Considerations

Authentication information should be protected in transit.

For real applications, use HTTPS and verify TLS behavior.

Do not disable certificate validation merely to make an authenticated scan succeed.

## 11.4 Avoid Exposing Credentials in Shell History

Commands containing passwords or session values may be saved in shell history or process information.

For sensitive environments:

- Prefer controlled test credentials.
- Avoid placing real secrets in reusable scripts.
- Use temporary lab accounts.
- Protect terminal logs and output files.
- Follow the organization's credential-handling policy.

---

# 12. Practical Authentication Workflow

Use this workflow for authorized authenticated enumeration.

## Step 1 — Identify the Authentication Method

Determine whether the application uses:

- Session cookies.
- HTTP Basic Authentication.
- Bearer tokens.
- Custom authentication headers.

## Step 2 — Obtain Authorized Credentials

Use a test account created for the lab or assessment.

## Step 3 — Authenticate Manually

Log in through the application or use its documented authentication method.

## Step 4 — Obtain the Required Session Information

Identify the relevant session cookie or token.

## Step 5 — Test with curl

Verify that the application accepts the authentication information.

## Step 6 — Execute Gobuster

Choose the matching authentication options.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -c "session=YOUR_SESSION_VALUE" \
  -t 5 \
  -o authenticated-results.txt
```

## Step 7 — Analyze Results

Compare authenticated and unauthenticated responses.

## Step 8 — Validate Findings

Inspect relevant resources and determine whether access matches the expected permissions.

## Step 9 — Document the Results

Record:

- Authentication method.
- Test account role.
- Target.
- Wordlist.
- Gobuster command.
- HTTP responses.
- Relevant findings.
- Session limitations.

Never include actual passwords or session tokens in the report.

---

# 13. Troubleshooting

## Problem 1 — Authentication Does Not Work

Possible causes:

- Invalid session cookie.
- Expired session.
- Incorrect cookie name.
- Missing additional cookie.
- Incorrect token format.
- Authentication method mismatch.

Test the request independently with curl.

## Problem 2 — Every Path Redirects to Login

Possible causes:

- Cookie was not accepted.
- Session expired.
- Required authentication header is missing.
- The test account lacks the necessary permissions.

Inspect the response's `Location` header.

## Problem 3 — HTTP 403 Responses

Possible explanations:

- Authenticated user lacks authorization.
- Resource access is restricted.
- Application security rules block the request.
- The application expects additional request information.

Do not assume that a 403 response means authentication failed.

## Problem 4 — Cookie Syntax Error

Verify the format:

```text
session=VALUE
```

For multiple cookies:

```text
session=VALUE; theme=dark
```

## Problem 5 — Basic Authentication Fails

Verify:

- Username.
- Password.
- Whether the target actually uses HTTP Basic Authentication.
- Whether HTTPS is required.
- Whether the application is configured to accept the credentials.

## Problem 6 — Results Differ Between Browser and Gobuster

Possible explanations:

- Browser-specific cookies.
- Additional request headers.
- JavaScript-generated authentication.
- CSRF-related application behavior.
- Different redirect handling.
- Different HTTP methods.

Compare the actual requests and responses before changing the scan configuration.

---

# 14. Common Mistakes

## Mistake 1 — Using an Expired Session

Always verify the session before starting a long scan.

## Mistake 2 — Confusing Authentication with Authorization

A logged-in user may still lack permission to access a resource.

## Mistake 3 — Using the Wrong Cookie Name

Check the application's actual cookie configuration.

## Mistake 4 — Sending Unnecessary Headers

Use only the headers required by the application.

## Mistake 5 — Treating Every 403 as an Authentication Failure

A 403 response may indicate an authorization restriction.

## Mistake 6 — Exposing Session Tokens

Treat session values as sensitive credentials.

## Mistake 7 — Assuming Browser Behavior Is Identical

Gobuster is an HTTP enumeration tool, not a full browser.

Some applications depend on client-side behavior that Gobuster does not reproduce automatically.

## Mistake 8 — Ignoring Session Expiration During Scanning

Long scans may continue after the session becomes invalid.

Check whether authentication remains valid throughout the assessment.

---

# 15. Practical Exercises

## Exercise 1 — Understand Authentication

Explain the difference between:

- Authentication.
- Authorization.
- Session management.

Give one practical web application example for each.

## Exercise 2 — Inspect a Session Cookie

Using your own local lab application:

1. Log in with a test account.
2. Open browser developer tools.
3. Locate the session cookie.
4. Identify its name and attributes.
5. Explain what the cookie is used for.

Do not share the actual session value.

## Exercise 3 — Compare Authenticated and Unauthenticated Requests

Run:

```bash
curl -i http://127.0.0.1:8080/dashboard
```

Then:

```bash
curl -i \
  -H "Cookie: session=YOUR_SESSION_VALUE" \
  http://127.0.0.1:8080/dashboard
```

Compare the responses.

## Exercise 4 — Run an Authenticated Gobuster Scan

Execute:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -c "session=YOUR_SESSION_VALUE"
```

Record the discovered paths and their status codes.

## Exercise 5 — Test Custom Headers

Using a lab application that accepts a custom test header:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -H "X-Lab-Token: YOUR_TEST_TOKEN"
```

Explain how the response changes when the header is present or absent.

## Exercise 6 — Compare Authentication Methods

Create a comparison table for:

- Session cookies.
- HTTP Basic Authentication.
- Bearer tokens.
- Custom headers.

Include the corresponding Gobuster options where applicable.

## Exercise 7 — Write an Authentication Assessment Report

Document:

- Target.
- Authentication method.
- Test account role.
- Session validation.
- Gobuster command.
- Results.
- Authorization observations.
- Security considerations.

Do not include real credentials or session tokens.

---

# 16. Knowledge Check

1. What is authentication?
2. What is the difference between authentication and authorization?
3. What is the purpose of an HTTP session cookie?
4. Which Gobuster option specifies cookies?
5. How can you send multiple cookies?
6. Which option is used to provide custom HTTP headers?
7. Which options configure HTTP Basic Authentication credentials?
8. Why can an authenticated scan produce different results?
9. Why should session cookies be treated as sensitive information?
10. Why does a valid session not guarantee access to every resource?
11. How can you verify whether a session is still valid?
12. Why might browser and Gobuster responses differ?

---

# Summary

In this lesson, you learned how authentication affects directory enumeration.

You explored session cookies, custom HTTP headers, HTTP Basic Authentication, and the Gobuster options used to configure authenticated requests.

You also learned how to compare authenticated and unauthenticated responses, investigate session expiration, and handle authentication information securely.

---

# Final Key Takeaways

✓ Authentication verifies identity; authorization determines access.

✓ Use `-c` to provide cookies.

✓ Use `-H` to provide custom HTTP headers.

✓ Use `-U` and `-P` for HTTP Basic Authentication credentials.

✓ Verify sessions before starting enumeration.

✓ Compare authenticated and unauthenticated responses.

✓ A valid session does not guarantee administrator privileges.

✓ Protect session cookies and credentials.

✓ Validate discovered resources before reporting findings.

---

# What's Next?

In the next lesson, we will explore custom HTTP headers in greater detail.

You will learn how headers influence HTTP requests, how to configure multiple headers in Gobuster, and how to analyze applications that depend on specific request metadata.

**Next Lesson:** `11_Custom_Headers.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster Official README](https://github.com/OJ/gobuster/blob/master/README.md)
- [Gobuster Directory Mode Source](https://github.com/OJ/gobuster/tree/master/gobusterdir)
- [MDN — HTTP Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies)
- [MDN — Authorization Header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Authorization)
- [RFC 7617 — The Basic HTTP Authentication Scheme](https://www.rfc-editor.org/rfc/rfc7617)
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

