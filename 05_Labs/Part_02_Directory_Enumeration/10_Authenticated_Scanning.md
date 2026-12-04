

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 10 — Authenticated Scanning

---

## Lab Information

**Lab Number:** 10  
**Category:** Directory Enumeration  
**Difficulty:** Intermediate  
**Estimated Duration:** 50–60 Minutes  
**Tool:** Gobuster  
**Mode:** Directory Mode  
**Lab Type:** Practical Exercise

---

# Table of Contents

1. Lab Objective
2. Understanding Authenticated Scanning
3. Authentication Methods
4. Prepare the Lab Environment
5. HTTP Basic Authentication
6. Cookie-Based Authentication
7. Custom HTTP Headers
8. Compare Authenticated and Unauthenticated Scans
9. Troubleshooting
10. Lab Tasks
11. Completion Criteria

---

# 1. Lab Objective

The objective of this lab is to understand how authentication affects directory enumeration.

By the end of this lab, you should be able to:

- Explain why authentication matters during directory enumeration.
- Understand HTTP Basic Authentication.
- Configure username and password authentication.
- Send session cookies with Gobuster.
- Configure custom HTTP headers.
- Compare authenticated and unauthenticated responses.
- Identify common authentication-related errors.
- Handle credentials securely during authorized assessments.

---

# 2. Understanding Authenticated Scanning

Some web applications restrict access to their resources.

An unauthenticated request may receive:

- `401 Unauthorized`
- `403 Forbidden`
- `302 Found` redirecting to a login page.
- A generic response that does not reveal the protected resource.

After successful authentication, the same endpoint may return different content.

Authenticated scanning allows Gobuster to send requests using the authentication information required by the application.

## 2.1 Example Request Flow

```text
+----------------------+
|       Gobuster       |
+----------+-----------+
           |
           v
+----------------------+
| Authentication Data  |
| Credentials / Cookie |
+----------+-----------+
           |
           v
+----------------------+
|    Web Application   |
+----------+-----------+
           |
           v
+----------------------+
|   HTTP Response      |
|   200 / 403 / 401    |
+----------------------+
```

The goal is to understand how the application's responses change when valid authentication information is supplied.

---

# 3. Authentication Methods

Web applications can use different authentication mechanisms.

| Method | Description | Gobuster Configuration |
|---|---|---|
| HTTP Basic Authentication | Username and password | `-U` and `-P` |
| Cookie Authentication | Session information stored in cookies | `-c` |
| Custom Header Authentication | Authentication data sent in an HTTP header | `-H` |
| Bearer Token | Token sent through the Authorization header | `-H` |

The exact flags and accepted formats must be verified using:

```bash
gobuster dir --help
```

---

# 4. Prepare the Lab Environment

This lab uses a local environment.

Create a separate directory:

```bash
mkdir -p ~/Gobuster-Lab/Targets/auth-lab
```

Create a Python virtual environment:

```bash
cd ~/Gobuster-Lab/Targets/auth-lab
python3 -m venv .venv
```

Activate it:

```bash
source .venv/bin/activate
```

Install Flask:

```bash
pip install flask
```

Create a file named:

```text
app.py
```

Add the following application:

```python
from flask import Flask, request, jsonify, make_response
from functools import wraps

app = Flask(__name__)

USERNAME = "academy"
PASSWORD = "lab-password"

def basic_auth_required(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        auth = request.authorization

        if not auth:
            return make_response(
                "Authentication required",
                401,
                {"WWW-Authenticate": 'Basic realm="Academy"'}
            )

        if auth.username != USERNAME or auth.password != PASSWORD:
            return make_response("Invalid credentials", 401)

        return func(*args, **kwargs)

    return wrapper


@app.route("/")
def index():
    return "Gobuster Authentication Lab"


@app.route("/public")
def public():
    return jsonify({"message": "Public endpoint"})


@app.route("/basic-area")
@basic_auth_required
def basic_area():
    return jsonify({"message": "Basic authentication successful"})


@app.route("/cookie-area")
def cookie_area():
    session = request.cookies.get("academy_session")

    if session != "valid-lab-session":
        return make_response("Authentication required", 401)

    return jsonify({"message": "Cookie authentication successful"})


@app.route("/header-area")
def header_area():
    token = request.headers.get("X-Academy-Token")

    if token != "valid-lab-token":
        return make_response("Authentication required", 401)

    return jsonify({"message": "Custom header authentication successful"})


if __name__ == "__main__":
    app.run(host="127.0.0.1", port=8000, debug=False)
```

Start the application:

```bash
python app.py
```

The local application should now listen on:

```text
http://127.0.0.1:8000
```

Keep the application running.

Open another terminal for the Gobuster exercises.

**Lab security note:** The credentials and tokens in this exercise are intentionally fake, local-only training values. Never reuse them in real applications.

---

# 5. HTTP Basic Authentication

HTTP Basic Authentication sends a username and password through the HTTP Authorization header.

Gobuster commonly provides:

| Option | Purpose |
|---|---|
| `-U` | Username |
| `-P` | Password |

## 5.1 Test Without Authentication

First, send a request without credentials:

```bash
curl -i http://127.0.0.1:8000/basic-area
```

Expected response:

```text
HTTP/1.1 401 UNAUTHORIZED
```

The application requires authentication.

## 5.2 Test With Valid Credentials

Use:

```bash
curl -i -u academy:lab-password \
  http://127.0.0.1:8000/basic-area
```

Expected response:

```text
HTTP/1.1 200 OK
```

The application should return a successful authentication message.

## 5.3 Configure Gobuster

Execute:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt \
  -U academy \
  -P lab-password
```

Gobuster will send the configured Basic Authentication credentials with its requests.

## 5.4 Important Considerations

HTTP Basic Authentication is not encryption by itself.

Without HTTPS, credentials can be exposed to network observers.

For real assessments:

- Use HTTPS whenever available.
- Never reuse personal passwords.
- Avoid storing credentials in shared command history.
- Use only explicitly authorized credentials.

---

# 6. Cookie-Based Authentication

Many web applications use session cookies to maintain authenticated sessions.

A cookie may contain a session identifier that the server uses to recognize an authenticated user.

## 6.1 Test Without a Cookie

Execute:

```bash
curl -i http://127.0.0.1:8000/cookie-area
```

Expected response:

```text
HTTP/1.1 401 UNAUTHORIZED
```

## 6.2 Send a Valid Cookie

Use:

```bash
curl -i \
  -H "Cookie: academy_session=valid-lab-session" \
  http://127.0.0.1:8000/cookie-area
```

Expected response:

```text
HTTP/1.1 200 OK
```

The server recognizes the training session value.

## 6.3 Configure Gobuster

Gobuster commonly supports the `-c` option for cookies.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt \
  -c "academy_session=valid-lab-session"
```

This sends the specified cookie with requests.

## 6.4 Multiple Cookies

An application may require more than one cookie.

Example:

```bash
-c "academy_session=valid-lab-session; theme=dark"
```

Confirm the accepted cookie syntax in your installed version.

## 6.5 Cookie Security

Session cookies are sensitive authentication material.

Do not:

- Publish real session cookies.
- Commit session values to GitHub.
- Share cookies through screenshots.
- Reuse another user's session.
- Store production cookies in training files.

A leaked session cookie may allow unauthorized access to an account.

---

# 7. Custom HTTP Headers

Some applications use custom headers for authentication or access control.

Gobuster commonly supports the `-H` option to add HTTP headers.

## 7.1 Test Without a Header

Execute:

```bash
curl -i http://127.0.0.1:8000/header-area
```

Expected response:

```text
HTTP/1.1 401 UNAUTHORIZED
```

## 7.2 Send a Custom Header

Execute:

```bash
curl -i \
  -H "X-Academy-Token: valid-lab-token" \
  http://127.0.0.1:8000/header-area
```

Expected response:

```text
HTTP/1.1 200 OK
```

## 7.3 Configure Gobuster

Use:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt \
  -H "X-Academy-Token: valid-lab-token"
```

Gobuster will include the custom header in its requests.

## 7.4 Bearer Token Example

Some APIs use Bearer token authentication.

The HTTP header format is:

```text
Authorization: Bearer YOUR_TOKEN
```

Example Gobuster configuration:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt \
  -H "Authorization: Bearer academy-training-token"
```

This is an example of header formatting. The local Flask application above does not implement Bearer token authentication.

---

# 8. Compare Authenticated and Unauthenticated Scans

Now compare the behavior of the application.

## 8.1 Unauthenticated Scan

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt
```

Record the results.

## 8.2 Basic Authentication Scan

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt \
  -U academy \
  -P lab-password
```

## 8.3 Cookie Authentication Scan

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt \
  -c "academy_session=valid-lab-session"
```

## 8.4 Header Authentication Scan

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt \
  -H "X-Academy-Token: valid-lab-token"
```

## 8.5 Comparison Table

| Scan | Authentication | Expected Behavior |
|---|---|---|
| A | None | Protected routes return authentication errors |
| B | Basic Auth | Basic-authenticated route becomes accessible |
| C | Cookie | Cookie-authenticated route becomes accessible |
| D | Custom Header | Header-authenticated route becomes accessible |

Record the actual response codes and findings.

Do not assume that every route will be discovered by your wordlist. Add the lab route names to a dedicated wordlist if necessary.

---

# 9. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| `401 Unauthorized` | Missing or incorrect credentials | Verify authentication data |
| `403 Forbidden` | Access denied by application | Investigate access rules |
| Cookie not accepted | Incorrect cookie name or value | Inspect the required cookie |
| Header not accepted | Incorrect header name or format | Compare with application requirements |
| Basic Auth fails | Incorrect username or password | Test with curl first |
| Gobuster option unavailable | Version-specific syntax | Inspect `gobuster dir --help` |
| No protected routes found | Wordlist does not contain route names | Add known lab paths |
| Application unavailable | Flask server stopped | Restart `python app.py` |

Useful verification commands:

```bash
curl -i http://127.0.0.1:8000/basic-area
```

```bash
curl -i -u academy:lab-password \
  http://127.0.0.1:8000/basic-area
```

```bash
curl -i \
  -H "Cookie: academy_session=valid-lab-session" \
  http://127.0.0.1:8000/cookie-area
```

```bash
curl -i \
  -H "X-Academy-Token: valid-lab-token" \
  http://127.0.0.1:8000/header-area
```

---

# 10. Lab Tasks

Complete these tasks independently.

## Task 1 — Prepare the Authentication Lab

Create the Flask application and start the local server.

Verify that the application is accessible.

## Task 2 — Basic Authentication

1. Request `/basic-area` without credentials.
2. Record the response.
3. Request it with valid credentials.
4. Compare the results.
5. Configure Gobuster to use Basic Authentication.

## Task 3 — Cookie Authentication

1. Request `/cookie-area` without a cookie.
2. Add the training session cookie.
3. Verify the response.
4. Configure Gobuster with `-c`.

## Task 4 — Custom Header

1. Request `/header-area` without a custom header.
2. Send `X-Academy-Token`.
3. Compare the response codes.
4. Configure Gobuster with `-H`.

## Task 5 — Wordlist Improvement

Create:

```text
academy-auth-wordlist.txt
```

Include these paths:

```text
public
basic-area
cookie-area
header-area
admin
dashboard
```

Run an authenticated scan using this wordlist.

Explain which routes were discovered.

## Task 6 — Compare Authentication Methods

Complete:

| Authentication Method | Request Without Authentication | Request With Authentication |
|---|---|---|
| Basic Auth | | |
| Cookie | | |
| Custom Header | | |

## Task 7 — Credential Handling

Explain:

1. Why should real credentials not be committed to GitHub?
2. Why are session cookies sensitive?
3. Why should HTTPS be used for Basic Authentication?
4. Why should training credentials differ from production credentials?

## Task 8 — Knowledge Questions

Answer:

1. What is authenticated directory enumeration?
2. What is HTTP Basic Authentication?
3. What is the purpose of `-U` and `-P`?
4. What is the purpose of `-c`?
5. What is the purpose of `-H`?
6. What is the difference between cookie authentication and header authentication?
7. Why might an authenticated scan reveal results that an unauthenticated scan cannot?
8. Why is a `401` response not necessarily evidence of a vulnerability?

---

# 11. Completion Criteria

The lab is complete when:

- [ ] Local Flask application is running.
- [ ] Basic Authentication is tested.
- [ ] Cookie Authentication is tested.
- [ ] Custom Header Authentication is tested.
- [ ] Gobuster is configured for Basic Authentication.
- [ ] Gobuster is configured for Cookie Authentication.
- [ ] Gobuster is configured for custom headers.
- [ ] Authenticated and unauthenticated scans are compared.
- [ ] Credential-handling risks are understood.
- [ ] All lab questions are answered.

**Next Lab:** `11_Advanced_Directory_Scan.md`

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>05 — Practical Labs</em><br><br>
  Authenticate • Configure • Enumerate • Verify
</p>

