

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 29 — Authentication Assessment

---

## Lab Information

**Lab Number:** 29  
**Category:** Authentication and Access Control Assessment  
**Difficulty:** Advanced  
**Estimated Duration:** 120–150 Minutes  
**Tool:** Gobuster  
**Modes:** Directory Mode, Fuzz Mode  
**Lab Type:** Practical Assessment

---

# Table of Contents

1. Lab Objective
2. Authentication Fundamentals
3. Authentication vs Authorization
4. Common Authentication Mechanisms
5. Authentication-Related Attack Surface
6. Prepare the Lab Environment
7. Build a Local Authentication Lab
8. Unauthenticated Resource Enumeration
9. Authenticated Directory Enumeration
10. Cookie-Based Authentication
11. HTTP Basic Authentication
12. Authentication Response Analysis
13. Common Authentication Weaknesses
14. Troubleshooting
15. Assessment Documentation
16. Final Assessment Scenario
17. Knowledge Questions
18. Completion Criteria

---

# 1. Lab Objective

The objective of this lab is to understand how authentication affects web application enumeration.

Many web applications expose different resources depending on whether a user is authenticated.

A directory that returns `403 Forbidden` to an unauthenticated visitor may return `200 OK` after a valid login.

By the end of this lab, you should be able to:

- Explain authentication and authorization.
- Understand common web authentication mechanisms.
- Identify authentication-related endpoints.
- Understand session cookies.
- Understand HTTP Basic Authentication.
- Perform unauthenticated directory enumeration.
- Perform authenticated directory enumeration.
- Understand Gobuster cookie options.
- Understand the role of HTTP authorization headers.
- Compare authenticated and unauthenticated responses.
- Identify potential authentication weaknesses.
- Document findings without exposing credentials.

This laboratory focuses on authorized testing using deliberately simple local applications.

---

# 2. Authentication Fundamentals

Authentication is the process of verifying the identity of a user or system.

A web application may require authentication before allowing access to protected resources.

Examples:

- Employee dashboards.
- Administrative panels.
- Customer accounts.
- Internal reporting systems.
- Application management interfaces.

## 2.1 Typical Authentication Flow

```text
User Opens Application
          |
          v
Authentication Required?
          |
          +------ No ------> Public Resource
          |
          v
User Submits Credentials
          |
          v
Server Validates Credentials
          |
          +------ Invalid ------> Authentication Failed
          |
          v
Session Created
          |
          v
Session Cookie Returned
          |
          v
User Accesses Protected Resources
```

## 2.2 Authentication Components

| Component | Purpose |
|---|---|
| Username | Identifies an account |
| Password | Proves knowledge of a secret |
| Session | Maintains authenticated state |
| Cookie | Stores or references session information |
| Token | Represents an authentication credential |
| Login endpoint | Accepts authentication requests |
| Logout endpoint | Terminates an authenticated session |

## 2.3 Why Authentication Matters During Enumeration

Authentication can change:

- HTTP status codes.
- Response body length.
- Available directories.
- Redirect behavior.
- Application navigation.
- API responses.

A directory enumeration performed without authentication may produce incomplete results.

However, authenticated enumeration should only use an account explicitly provided or approved for the assessment.

---

# 3. Authentication vs Authorization

These concepts are related but different.

## 3.1 Authentication

Authentication answers:

**Who are you?**

Example:

A user submits a valid username and password.

The application verifies the identity and creates a session.

## 3.2 Authorization

Authorization answers:

**What are you allowed to access?**

Example:

A regular employee may access:

```text
/dashboard
/profile
/reports
```

An administrator may additionally access:

```text
/admin
/users
/settings
```

## 3.3 Comparison

| Feature | Authentication | Authorization |
|---|---|---|
| Main question | Who are you? | What can you access? |
| Purpose | Verify identity | Enforce permissions |
| Example | Login | Role-based access |
| Failure | Invalid credentials | Insufficient permissions |
| Typical status | 401 | 403 |

HTTP status codes are not absolute proof of a particular authentication or authorization failure. Applications may use redirects, custom error pages, or other response codes.

## 3.4 Important Security Principle

A hidden directory is not a security boundary.

Changing a URL or discovering a path should never be enough to bypass authorization.

The application must enforce permissions on the server side.

---

# 4. Common Authentication Mechanisms

## 4.1 Form-Based Authentication

A user submits credentials through a login form.

Example:

```html
<form method="POST" action="/login">
    <input type="text" name="username">
    <input type="password" name="password">
    <button type="submit">Login</button>
</form>
```

The server validates the credentials and may create a session.

## 4.2 Cookie-Based Authentication

After successful authentication, the server may return a cookie:

```http
HTTP/1.1 200 OK
Set-Cookie: session_id=example-session-value; HttpOnly; Secure; SameSite=Lax
```

The browser sends the cookie with subsequent requests:

```http
GET /dashboard HTTP/1.1
Host: example.local
Cookie: session_id=example-session-value
```

A cookie may contain a session identifier rather than the actual user credentials.

## 4.3 HTTP Basic Authentication

HTTP Basic Authentication uses an Authorization header.

Example:

```http
Authorization: Basic BASE64_ENCODED_CREDENTIALS
```

The credentials are encoded, not encrypted.

Basic Authentication should be used over HTTPS in real deployments.

## 4.4 Bearer Token Authentication

A server may issue a token that clients use in later requests.

Example:

```http
Authorization: Bearer example-token
```

Bearer tokens must be treated as secrets.

Never publish real tokens in GitHub repositories, screenshots, terminal recordings, or assessment reports.

## 4.5 Session Expiration

Sessions should expire according to the application's security requirements.

A session that remains valid indefinitely can increase the impact of credential or session theft.

---

# 5. Authentication-Related Attack Surface

During an authorized assessment, common authentication-related paths may include:

```text
/login
/logout
/register
/forgot-password
/reset-password
/account
/profile
/dashboard
/admin
/auth
/api/auth
/api/login
```

These are examples for training wordlists.

Their presence does not prove a vulnerability.

## 5.1 Authentication Discovery Goals

A tester should identify:

- Login endpoints.
- Logout endpoints.
- Password recovery pages.
- Registration pages.
- Protected directories.
- Authentication redirects.
- Session-related response headers.
- Different access levels, when authorized test accounts exist.

## 5.2 What Gobuster Can and Cannot Do

Gobuster can help identify paths and compare server responses.

It does not:

- Validate whether a stolen credential works.
- Automatically determine the user's authorization level.
- Replace manual session analysis.
- Prove that an endpoint is vulnerable.
- Replace a dedicated authentication security assessment.

---

# 6. Prepare the Lab Environment

We will build a local authentication application using Python.

The application will have:

- A public home page.
- A login endpoint.
- A protected dashboard.
- A protected admin page.
- A logout endpoint.
- A simple session cookie.

The training application will use a fixed, non-production credential.

## 6.1 Create Directories

Run:

```bash
mkdir -p ~/Gobuster-Lab/Targets/auth-lab
mkdir -p ~/Gobuster-Lab/Wordlists/auth
mkdir -p ~/Gobuster-Lab/Results/auth
mkdir -p ~/Gobuster-Lab/Reports/auth
```

Move into the target directory:

```bash
cd ~/Gobuster-Lab/Targets/auth-lab
```

## 6.2 Check Python

Run:

```bash
python3 --version
```

No third-party Python package is required for this exercise.

---

# 7. Build a Local Authentication Lab

## 7.1 Create the Application

Create:

```text
auth_app.py
```

Add the following code:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer
from http.cookies import SimpleCookie
from urllib.parse import parse_qs
import secrets


USERNAME = "student"
PASSWORD = "LabOnly-2026"

SESSIONS = {}


class AuthHandler(BaseHTTPRequestHandler):

    def send_text(self, status, body, headers=None):
        self.send_response(status)
        self.send_header("Content-Type", "text/plain; charset=utf-8")
        self.send_header("Content-Length", str(len(body.encode())))

        if headers:
            for name, value in headers.items():
                self.send_header(name, value)

        self.end_headers()
        self.wfile.write(body.encode())

    def get_session_user(self):
        cookie = SimpleCookie()
        cookie.load(self.headers.get("Cookie", ""))

        if "session_id" not in cookie:
            return None

        session_id = cookie["session_id"].value
        return SESSIONS.get(session_id)

    def do_GET(self):

        path = self.path.split("?")[0]
        user = self.get_session_user()

        if path == "/":
            return self.send_text(
                200,
                "Public Home Page"
            )

        if path == "/login":
            return self.send_text(
                200,
                "Login endpoint. Submit POST credentials."
            )

        if path == "/dashboard":
            if not user:
                return self.send_text(
                    401,
                    "Authentication Required"
                )

            return self.send_text(
                200,
                "Welcome to the protected dashboard."
            )

        if path == "/profile":
            if not user:
                return self.send_text(
                    401,
                    "Authentication Required"
                )

            return self.send_text(
                200,
                "Student Profile"
            )

        if path == "/admin":
            if not user:
                return self.send_text(
                    401,
                    "Authentication Required"
                )

            if user != "admin":
                return self.send_text(
                    403,
                    "Administrator Role Required"
                )

            return self.send_text(
                200,
                "Administrator Panel"
            )

        if path == "/logout":
            return self.send_text(
                200,
                "Send POST to terminate the session."
            )

        if path == "/health":
            return self.send_text(
                200,
                '{"status":"healthy"}',
                {"Content-Type": "application/json"}
            )

        return self.send_text(
            404,
            "Not Found"
        )

    def do_POST(self):

        path = self.path.split("?")[0]

        content_length = int(
            self.headers.get("Content-Length", 0)
        )

        body = self.rfile.read(content_length).decode()
        form = parse_qs(body)

        if path == "/login":

            username = form.get("username", [""])[0]
            password = form.get("password", [""])[0]

            if username == USERNAME and password == PASSWORD:

                session_id = secrets.token_urlsafe(24)
                SESSIONS[session_id] = username

                return self.send_text(
                    200,
                    "Login successful",
                    {
                        "Set-Cookie": (
                            f"session_id={session_id}; "
                            "HttpOnly; SameSite=Lax; Path=/"
                        )
                    }
                )

            return self.send_text(
                401,
                "Invalid credentials"
            )

        if path == "/logout":

            user = self.get_session_user()

            if not user:
                return self.send_text(
                    401,
                    "Authentication Required"
                )

            cookie = SimpleCookie()
            cookie.load(self.headers.get("Cookie", ""))

            session_id = cookie["session_id"].value
            SESSIONS.pop(session_id, None)

            return self.send_text(
                200,
                "Logged out",
                {
                    "Set-Cookie": (
                        "session_id=; Max-Age=0; "
                        "HttpOnly; SameSite=Lax; Path=/"
                    )
                }
            )

        return self.send_text(
            404,
            "Not Found"
        )

    def log_message(self, format, *args):
        print("[HTTP]", format % args)


if __name__ == "__main__":

    server = HTTPServer(
        ("127.0.0.1", 8001),
        AuthHandler
    )

    print("Authentication training app: http://127.0.0.1:8001")

    server.serve_forever()
```

This is a deliberately simplified educational application.

It is not production-ready. It uses in-memory sessions, a hardcoded training credential, and HTTP without TLS. Do not deploy it or reuse its credentials in a real environment.

## 7.2 Start the Application

Run:

```bash
python3 auth_app.py
```

Expected output:

```text
Authentication training app: http://127.0.0.1:8001
```

Keep this terminal open.

## 7.3 Test the Public Endpoint

Open another terminal:

```bash
curl -i http://127.0.0.1:8001/
```

Expected:

```text
HTTP/1.0 200 OK
```

## 7.4 Test the Protected Dashboard

Run:

```bash
curl -i http://127.0.0.1:8001/dashboard
```

Expected:

```text
HTTP/1.0 401 Unauthorized
```

The application returns an authentication-required response because no valid session was provided.

## 7.5 Test the Admin Page

Run:

```bash
curl -i http://127.0.0.1:8001/admin
```

Expected:

```text
HTTP/1.0 401 Unauthorized
```

At this stage, the request is unauthenticated.

---

# 8. Unauthenticated Resource Enumeration

Before authentication, enumerate the application's available paths.

## 8.1 Create an Authentication Wordlist

Create:

```text
auth-paths.txt
```

Add:

```text
login
logout
register
forgot-password
reset-password
account
profile
dashboard
admin
auth
api
health
settings
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/auth/auth-paths.txt
```

## 8.2 Run Gobuster

Run:

```bash
gobuster dir \
  -u http://127.0.0.1:8001 \
  -w ~/Gobuster-Lab/Wordlists/auth/auth-paths.txt
```

## 8.3 Save Results

Run:

```bash
gobuster dir \
  -u http://127.0.0.1:8001 \
  -w ~/Gobuster-Lab/Wordlists/auth/auth-paths.txt \
  -o ~/Gobuster-Lab/Results/auth/unauthenticated-results.txt
```

## 8.4 Analyze the Results

Pay attention to:

- `200` responses.
- `401` responses.
- `403` responses.
- `404` responses.
- Response lengths.
- Redirects.

The important observation is that a protected endpoint may still be discoverable.

Authentication can restrict access without hiding the resource from enumeration.

---

# 9. Authenticated Directory Enumeration

Now we will authenticate using the training account.

## 9.1 Login with curl

Run:

```bash
curl -i \
  -X POST \
  -d "username=student&password=LabOnly-2026" \
  http://127.0.0.1:8001/login
```

The response should contain a `Set-Cookie` header.

Example:

```text
Set-Cookie: session_id=example-session-value; HttpOnly; SameSite=Lax; Path=/
```

The actual session value will be randomly generated.

## 9.2 Store the Session Cookie

Instead of manually copying the session value, use a cookie jar.

Run:

```bash
curl -i \
  -c cookies.txt \
  -X POST \
  -d "username=student&password=LabOnly-2026" \
  http://127.0.0.1:8001/login
```

Inspect the cookie file:

```bash
cat cookies.txt
```

Treat this file as a credential.

Do not commit it to Git.

## 9.3 Verify the Authenticated Session

Run:

```bash
curl -i \
  -b cookies.txt \
  http://127.0.0.1:8001/dashboard
```

Expected:

```text
HTTP/1.0 200 OK
```

Now compare it with the unauthenticated request:

```bash
curl -i http://127.0.0.1:8001/dashboard
```

Record the difference.

## 9.4 Run Gobuster with a Cookie

Gobuster Directory Mode supports cookies through its `-c` option in versions that expose this flag.

First, verify:

```bash
gobuster dir --help
```

Then inspect the cookie file:

```bash
cat cookies.txt
```

The Gobuster `-c` option expects a cookie header value, not a curl cookie-jar file path.

For this local lab, copy the session cookie value from the file and construct the header:

```text
session_id=YOUR_SESSION_VALUE
```

Run:

```bash
gobuster dir \
  -u http://127.0.0.1:8001 \
  -w ~/Gobuster-Lab/Wordlists/auth/auth-paths.txt \
  -c "session_id=YOUR_SESSION_VALUE"
```

Replace `YOUR_SESSION_VALUE` with the actual value from your local lab.

Do not paste real production session tokens into shared terminals or reports.

## 9.5 Compare Results

Compare:

```text
unauthenticated-results.txt
```

with your authenticated scan output.

Questions:

- Did any status codes change?
- Did response lengths change?
- Were additional resources accessible?
- Did any path remain restricted?
- Were the results consistent with manual curl tests?

Remember: Gobuster does not automatically know whether the account is an administrator or a regular user.

---

# 10. Cookie-Based Authentication

Cookies are frequently used to maintain authenticated sessions.

## 10.1 Inspect the Cookie

Run:

```bash
cat cookies.txt
```

Look for:

- Cookie name.
- Domain.
- Path.
- Expiration.
- HttpOnly flag.
- Secure flag.
- SameSite setting.

The exact representation depends on the cookie-jar format.

## 10.2 HttpOnly

The `HttpOnly` attribute prevents ordinary browser JavaScript from reading the cookie through the `document.cookie` interface.

It does not make the cookie impossible to steal through every attack scenario.

## 10.3 Secure

The `Secure` attribute instructs browsers to send the cookie only over secure connections.

The training application does not use HTTPS, so it does not set this attribute.

A real application should use HTTPS and appropriate cookie security settings.

## 10.4 SameSite

The `SameSite` attribute helps control when browsers attach cookies to cross-site requests.

Common values:

- `Strict`
- `Lax`
- `None`

The correct setting depends on the application's requirements.

## 10.5 Session Expiration and Logout

Run:

```bash
curl -i \
  -b cookies.txt \
  -X POST \
  http://127.0.0.1:8001/logout
```

Now test the dashboard again:

```bash
curl -i \
  -b cookies.txt \
  http://127.0.0.1:8001/dashboard
```

Expected:

```text
HTTP/1.0 401 Unauthorized
```

The session should no longer be valid.

---

# 11. HTTP Basic Authentication

Gobuster can also be used against applications protected by HTTP Basic Authentication.

## 11.1 Understand the Authorization Header

Example:

```http
Authorization: Basic BASE64_ENCODED_CREDENTIALS
```

The Base64 value is an encoding, not encryption.

Never assume Basic Authentication protects credentials when used over unencrypted HTTP.

## 11.2 Inspect Gobuster Help

Run:

```bash
gobuster dir --help
```

Look for the username and password options supported by your installed version.

Commonly documented options include:

```text
-U    Username
-P    Password
```

## 11.3 Understand the Command Structure

A typical authorized assessment command is:

```bash
gobuster dir \
  -u https://authorized.example \
  -w approved-wordlist.txt \
  -U approved-user \
  -P 'APPROVED_TRAINING_PASSWORD'
```

This is a syntax example, not a command to run against a public target.

Use only credentials explicitly provided for the assessment.

## 11.4 Important Distinction

Cookie-based authentication and HTTP Basic Authentication are different mechanisms.

| Feature | Cookie Authentication | Basic Authentication |
|---|---|---|
| Credential exchange | Usually login form or identity provider | Authorization header |
| Session | Commonly session-based | May be stateless |
| Request data | Cookie header | Authorization header |
| Expiration | Session or token policy | Depends on credential and server policy |
| Gobuster support | Cookie option | Username/password options |

---

# 12. Authentication Response Analysis

Authentication-related responses should be interpreted carefully.

## 12.1 Common HTTP Responses

| Status | Meaning | Possible Authentication Context |
|---|---|---|
| 200 | OK | Request succeeded |
| 301 | Moved Permanently | Redirect |
| 302 | Found | Often redirects to login |
| 401 | Unauthorized | Authentication required or failed |
| 403 | Forbidden | Request refused |
| 404 | Not Found | Resource not found or intentionally hidden |
| 500 | Internal Server Error | Server-side error |

## 12.2 Compare Login Responses

Test the training login with an invalid password:

```bash
curl -i \
  -X POST \
  -d "username=student&password=wrong-password" \
  http://127.0.0.1:8001/login
```

Expected:

```text
HTTP/1.0 401 Unauthorized
```

Test the correct training credentials:

```bash
curl -i \
  -c cookies.txt \
  -X POST \
  -d "username=student&password=LabOnly-2026" \
  http://127.0.0.1:8001/login
```

Expected:

```text
HTTP/1.0 200 OK
```

Compare:

- Status code.
- Response body.
- Set-Cookie header.
- Session behavior.

## 12.3 Why Status Codes Are Not Enough

An application may:

- Return `200` for a login page.
- Return `302` after successful login.
- Return `200` with an error message after failed login.
- Return `403` for an unauthenticated request.
- Return a generic `404` for restricted resources.

Always combine response analysis with manual verification.

---

# 13. Common Authentication Weaknesses

The following are assessment topics, not instructions to exploit real accounts.

## 13.1 Weak Password Policy

A weak password policy can make accounts easier to compromise.

Assessment questions:

- Does the application enforce reasonable password requirements?
- Are password reset mechanisms secure?
- Are users protected against automated login attempts?

## 13.2 Insecure Session Management

Potential issues include:

- Sessions that never expire.
- Session identifiers exposed in URLs.
- Missing cookie security attributes.
- Sessions not invalidated after logout.
- Session identifiers not rotated after authentication.

## 13.3 Broken Access Control

A user may be authenticated but still lack permission to access a particular resource.

Authentication alone must not grant access to every application function.

## 13.4 User Enumeration

Different login responses may reveal whether a username exists.

For example:

```text
Unknown user
```

versus:

```text
Incorrect password
```

A well-designed application should avoid unnecessarily revealing account existence.

## 13.5 Missing Multi-Factor Authentication

Sensitive applications may require an additional authentication factor.

Whether MFA is required depends on the application's risk and security requirements.

## 13.6 Missing Transport Security

Credentials and session cookies should not be transmitted over unencrypted connections.

HTTPS is essential for protecting authentication traffic in real applications.

---

# 14. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| Login returns 401 | Incorrect training credentials | Check the local application code |
| Dashboard returns 401 | Missing or invalid cookie | Inspect cookie handling |
| Gobuster finds no paths | Incorrect target or wordlist | Verify URL and file |
| Cookie option rejected | Version-specific syntax | Run `gobuster dir --help` |
| Authenticated scan behaves like unauthenticated scan | Incorrect cookie value | Inspect the Cookie header |
| Session stops working | Application restarted | Log in again |
| Logout does not work | Missing session cookie | Inspect the request |
| Port unavailable | Another process is listening | Select another local port |
| Unexpected 403 | Application authorization rules | Verify the account's role |
| Results differ from curl | Different request headers or behavior | Compare the actual requests |

Useful commands:

```bash
gobuster version
```

```bash
gobuster dir --help
```

```bash
curl -i http://127.0.0.1:8001/dashboard
```

```bash
curl -i -b cookies.txt http://127.0.0.1:8001/dashboard
```

```bash
ss -ltnp
```

---

# 15. Assessment Documentation

Create:

```text
authentication-assessment.md
```

Use this template:

```markdown
# Authentication Assessment

## 1. Assessment Information

- Date:
- Assessor:
- Gobuster Version:
- Authorized Scope:

## 2. Application Information

- Application:
- Base URL:
- Authentication Type:
- Login Endpoint:

## 3. Unauthenticated Enumeration

- Wordlist:
- Command:
- Output:
- Discovered Resources:

## 4. Authentication Process

- Approved Test Account:
- Authentication Method:
- Session Handling:
- Login Response:

Do not record passwords or live session tokens.

## 5. Authenticated Enumeration

- Command:
- Cookie or Authentication Method:
- Discovered Resources:
- Response Differences:

## 6. Access Control Observations

- Public Resources:
- Protected Resources:
- Restricted Resources:
- Manual Verification:

## 7. Session Management

- Cookie Attributes:
- Logout Behavior:
- Session Expiration:
- Observations:

## 8. Security Observations

- Authentication:
- Authorization:
- Session Management:
- Transport Security:

## 9. Limitations

Document anything not tested.

## 10. Conclusion

Summarize confirmed findings and recommendations.
```

---

# 16. Final Assessment Scenario

You are assessing a fictional internal application using an approved training account.

Your objective is to determine how authentication changes resource accessibility.

## Phase 1 — Environment

1. Create the lab directory structure.
2. Create the Python application.
3. Start the application.
4. Verify the public endpoint.
5. Verify that protected endpoints require authentication.

## Phase 2 — Unauthenticated Enumeration

1. Create an authentication-focused wordlist.
2. Run Gobuster Directory Mode.
3. Save the output.
4. Identify authentication-related paths.
5. Identify protected resources.

## Phase 3 — Authentication

1. Submit the approved training credentials.
2. Inspect the login response.
3. Identify the session cookie.
4. Store the cookie in a local cookie jar.
5. Access the protected dashboard.

## Phase 4 — Authenticated Enumeration

1. Inspect Gobuster cookie support.
2. Extract the local training cookie value.
3. Run an authenticated directory scan.
4. Compare the results with the unauthenticated scan.
5. Manually verify interesting paths.

## Phase 5 — Session Management

1. Inspect cookie attributes.
2. Access the dashboard with the session.
3. Log out.
4. Repeat the dashboard request.
5. Confirm that the old session is no longer accepted.

## Phase 6 — Reporting

Document:

- Authentication flow.
- Protected paths.
- Unauthenticated responses.
- Authenticated responses.
- Session behavior.
- Access control observations.
- Assessment limitations.

## Expected Deliverables

```text
Authentication-Assessment/
|
+-- Wordlists/
|     +-- auth-paths.txt
|
+-- Results/
|     +-- unauthenticated-results.txt
|     +-- authenticated-results.txt
|
+-- Evidence/
|     +-- login-response.txt
|     +-- session-analysis.md
|     +-- access-control-analysis.md
|
+-- Reports/
      +-- authentication-assessment.md
```

Do not commit `cookies.txt` or any real authentication secrets.

---

# 17. Knowledge Questions

Answer these independently.

1. What is authentication?
2. What is authorization?
3. What is the difference between authentication and authorization?
4. What is a session?
5. What is a session cookie?
6. What is the purpose of the `HttpOnly` attribute?
7. What is the purpose of the `Secure` attribute?
8. What does `SameSite` control?
9. What is HTTP Basic Authentication?
10. Is Base64 encryption?
11. What is a Bearer token?
12. What does HTTP 401 generally indicate?
13. What does HTTP 403 generally indicate?
14. Why might an unauthenticated Gobuster scan miss protected application resources?
15. How can Gobuster send a cookie?
16. Why should an authenticated scan use an approved test account?
17. What is session invalidation?
18. Why should a logout operation invalidate the session?
19. What is user enumeration?
20. Why should authentication traffic use HTTPS?
21. Can a user be authenticated but still receive a 403 response?
22. Why should response bodies be checked instead of relying only on status codes?
23. What is broken access control?
24. Why should session tokens never be committed to Git?

---

# 18. Completion Criteria

- [ ] Authentication fundamentals understood.
- [ ] Authentication and authorization distinguished.
- [ ] Common authentication mechanisms reviewed.
- [ ] Local authentication application created.
- [ ] Public endpoint verified.
- [ ] Protected endpoint verified.
- [ ] Authentication wordlist created.
- [ ] Unauthenticated Gobuster scan completed.
- [ ] Results saved.
- [ ] Training login tested.
- [ ] Session cookie inspected.
- [ ] Cookie jar created.
- [ ] Authenticated dashboard verified.
- [ ] Gobuster cookie support reviewed.
- [ ] Authenticated enumeration completed.
- [ ] Authenticated and unauthenticated results compared.
- [ ] Logout tested.
- [ ] Session invalidation verified.
- [ ] Authentication response behavior analyzed.
- [ ] Security observations documented.
- [ ] Assessment report completed.
- [ ] Knowledge questions answered.

---

# Part 06 — Real World

<em>Lab 29 — Authentication Assessment Completed</em>

You have learned how authentication changes the results of web application enumeration.

You practiced:

| Skill | Objective |
|---|---|
| Authentication | Understand identity verification |
| Authorization | Understand access permissions |
| Session Management | Inspect session behavior |
| Cookie Handling | Work with authenticated requests |
| Basic Authentication | Understand HTTP authorization |
| Directory Enumeration | Discover protected resources |
| Response Analysis | Compare access states |
| Reporting | Document authentication observations |

The next laboratory combines multiple Gobuster modes into one structured assessment workflow.

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>06 — Real World</em><br><br>
  Discover • Authenticate • Verify • Document
</p>

