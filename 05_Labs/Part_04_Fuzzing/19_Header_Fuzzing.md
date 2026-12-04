

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 19 — Header Fuzzing

---

## Lab Information

**Lab Number:** 19  
**Category:** Fuzzing  
**Difficulty:** Intermediate–Advanced  
**Estimated Duration:** 75–90 Minutes  
**Tool:** Gobuster  
**Mode:** Fuzz Mode  
**Lab Type:** Practical Exercise

---

# Table of Contents

1. Lab Objective
2. Understanding HTTP Headers
3. Header Name vs Header Value Fuzzing
4. Prepare the Local Lab Environment
5. Create Header Wordlists
6. Manual Header Testing
7. Configure Gobuster Header Fuzzing
8. Analyze Fuzzing Results
9. False Positives and Verification
10. Troubleshooting
11. Lab Tasks
12. Completion Criteria

---

# 1. Lab Objective

The objective of this lab is to understand HTTP request headers and how Gobuster can test candidate header values.

By the end of this lab, you should be able to:

- Explain HTTP request headers.
- Understand the difference between request and response headers.
- Identify common HTTP headers.
- Perform manual header testing.
- Use the `FUZZ` placeholder in HTTP headers.
- Execute Gobuster Header Fuzzing.
- Compare HTTP responses.
- Identify potentially meaningful header behavior.
- Recognize false positives.

---

# 2. Understanding HTTP Headers

HTTP headers carry additional information between a client and a server.

They can describe:

- Client information.
- Accepted content formats.
- Authentication credentials.
- Requested hostname.
- Request origin.
- Referring page.
- Content type.
- Application-specific metadata.

Example HTTP request:

```http
GET / HTTP/1.1
Host: example.test
User-Agent: Mozilla/5.0
Accept: application/json
Connection: close
```

The server can use these headers to determine how it should process the request.

## 2.1 Common Request Headers

| Header | Purpose |
|---|---|
| `Host` | Identifies the requested hostname |
| `User-Agent` | Describes the client |
| `Accept` | Specifies acceptable response formats |
| `Authorization` | Carries authentication information |
| `Cookie` | Sends stored cookies |
| `Referer` | Identifies the referring URL |
| `Origin` | Identifies the origin of a request |
| `Content-Type` | Describes the request body format |
| `X-Forwarded-For` | Commonly used to convey client IP information through proxies |

These headers have different meanings and should not be treated as interchangeable.

## 2.2 Request Headers vs Response Headers

**Request headers** are sent by the client.

Example:

```http
User-Agent: Gobuster-Lab
Accept: application/json
```

**Response headers** are returned by the server.

Example:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Server: Werkzeug
```

In this lab, we focus on request header fuzzing.

---

# 3. Header Name vs Header Value Fuzzing

Header testing can investigate two different things.

## 3.1 Header Value Fuzzing

Header value fuzzing replaces the value of an existing header.

Example:

```http
User-Agent: FUZZ
```

Candidate values:

```text
Gobuster-Lab
Mozilla/5.0
CustomClient
TrainingScanner
```

The objective is to observe whether different values change the application's response.

## 3.2 Header Name Fuzzing

Header name fuzzing tests different header names.

Conceptual example:

```http
FUZZ: test-value
```

Candidate names:

```text
User-Agent
Referer
Origin
X-Forwarded-For
X-Custom-Header
```

Not every fuzzing tool or Gobuster version supports arbitrary header-name substitution in the same way.

For this lab, prioritize header value fuzzing using the documented Gobuster `-H` option and the `FUZZ` placeholder.

## 3.3 Comparison

| Feature | Header Name Fuzzing | Header Value Fuzzing |
|---|---|---|
| What changes? | Header name | Header value |
| Example | `FUZZ: test` | `User-Agent: FUZZ` |
| Main objective | Discover recognized header names | Observe behavior for different values |
| Wordlist | Header names | Header values |

---

# 4. Prepare the Local Lab Environment

We will create a Flask application that responds differently to selected request headers.

Create the directory:

```bash
mkdir -p ~/Gobuster-Lab/Targets/header-fuzz-lab
cd ~/Gobuster-Lab/Targets/header-fuzz-lab
```

Create a virtual environment:

```bash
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

Create:

```text
app.py
```

Add:

```python
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route("/")
def index():
    return jsonify({
        "application": "Header Fuzz Lab",
        "status": "running"
    })

@app.route("/header-check")
def header_check():
    user_agent = request.headers.get("User-Agent", "")
    referer = request.headers.get("Referer", "")
    origin = request.headers.get("Origin", "")

    if user_agent == "AcademyScanner":
        return jsonify({
            "result": "Recognized User-Agent",
            "header": "User-Agent"
        })

    if referer == "https://academy.test":
        return jsonify({
            "result": "Recognized Referer",
            "header": "Referer"
        })

    if origin == "https://trusted.academy.test":
        return jsonify({
            "result": "Recognized Origin",
            "header": "Origin"
        })

    return jsonify({
        "result": "Default response",
        "user_agent": user_agent,
        "referer": referer,
        "origin": origin
    })

if __name__ == "__main__":
    app.run(
        host="127.0.0.1",
        port=8000,
        debug=False
    )
```

Start the application:

```bash
python app.py
```

The application listens on:

```text
http://127.0.0.1:8000
```

Keep the server running.

Open another terminal for the remaining exercises.

---

# 5. Create Header Wordlists

Create the custom wordlist directory if necessary:

```bash
mkdir -p ~/Gobuster-Lab/Wordlists/custom
```

## 5.1 User-Agent Wordlist

Create:

```text
user-agents.txt
```

Add:

```text
AcademyScanner
Mozilla/5.0
Gobuster-Lab
CustomClient
TrainingScanner
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/custom/user-agents.txt
```

## 5.2 Referer Wordlist

Create:

```text
referers.txt
```

Add:

```text
https://academy.test
https://example.test
https://localhost
https://trusted.academy.test
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/custom/referers.txt
```

## 5.3 Origin Wordlist

Create:

```text
origins.txt
```

Add:

```text
https://trusted.academy.test
https://academy.test
https://example.test
http://localhost
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/custom/origins.txt
```

Inspect the files:

```bash
cat ~/Gobuster-Lab/Wordlists/custom/user-agents.txt
```

```bash
cat ~/Gobuster-Lab/Wordlists/custom/referers.txt
```

```bash
cat ~/Gobuster-Lab/Wordlists/custom/origins.txt
```

---

# 6. Manual Header Testing

Before automating requests, test the application manually.

## 6.1 Test the Default Request

```bash
curl -i http://127.0.0.1:8000/header-check
```

Observe the response.

## 6.2 Test a Custom User-Agent

```bash
curl -i \
  -H "User-Agent: AcademyScanner" \
  http://127.0.0.1:8000/header-check
```

Expected result:

```json
{
  "result": "Recognized User-Agent",
  "header": "User-Agent"
}
```

## 6.3 Test an Unrecognized User-Agent

```bash
curl -i \
  -H "User-Agent: UnknownClient" \
  http://127.0.0.1:8000/header-check
```

Expected result: the default response.

## 6.4 Test the Referer Header

```bash
curl -i \
  -H "Referer: https://academy.test" \
  http://127.0.0.1:8000/header-check
```

Expected result:

```json
{
  "result": "Recognized Referer",
  "header": "Referer"
}
```

## 6.5 Test the Origin Header

```bash
curl -i \
  -H "Origin: https://trusted.academy.test" \
  http://127.0.0.1:8000/header-check
```

Expected result:

```json
{
  "result": "Recognized Origin",
  "header": "Origin"
}
```

Record the response status codes and bodies.

---

# 7. Configure Gobuster Header Fuzzing

Inspect Gobuster's Fuzz Mode options:

```bash
gobuster fuzz --help
```

Check the installed version:

```bash
gobuster version
```

Gobuster supports custom HTTP headers through `-H` in applicable modes and versions.

## 7.1 User-Agent Header Fuzzing

Run:

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/header-check \
  -w ~/Gobuster-Lab/Wordlists/custom/user-agents.txt \
  -H "User-Agent: FUZZ"
```

The placeholder is replaced by each candidate User-Agent value.

Observe:

- HTTP status codes.
- Response lengths.
- Response bodies, where available.
- Differences between candidate values.

## 7.2 Save User-Agent Results

Create the results directory:

```bash
mkdir -p ~/Gobuster-Lab/Results/fuzz
```

Run:

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/header-check \
  -w ~/Gobuster-Lab/Wordlists/custom/user-agents.txt \
  -H "User-Agent: FUZZ" \
  -o ~/Gobuster-Lab/Results/fuzz/header-user-agent.txt
```

Inspect:

```bash
cat ~/Gobuster-Lab/Results/fuzz/header-user-agent.txt
```

## 7.3 Referer Header Fuzzing

Run:

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/header-check \
  -w ~/Gobuster-Lab/Wordlists/custom/referers.txt \
  -H "Referer: FUZZ"
```

Compare the responses.

## 7.4 Origin Header Fuzzing

Run:

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/header-check \
  -w ~/Gobuster-Lab/Wordlists/custom/origins.txt \
  -H "Origin: FUZZ"
```

Observe whether a candidate changes the response.

**Important:** A changed `Origin` response does not prove that CORS is configured securely or insecurely. CORS requires separate analysis of response headers such as `Access-Control-Allow-Origin`.

---

# 8. Analyze Fuzzing Results

Header fuzzing is useful when application behavior depends on request metadata.

## 8.1 Compare Candidate Responses

For each scan, record:

- Header name.
- Candidate value.
- HTTP status code.
- Response length.
- Response behavior.
- Manual verification result.

## 8.2 Understand Potential Findings

A response change may indicate:

- The application recognizes a specific header value.
- The application uses the header for routing or behavior.
- The application applies a special rule.
- The response is affected by a proxy or middleware.
- The result is caused by an unrelated application behavior.

Do not assume that every response difference represents a security weakness.

## 8.3 Verify Manually

For an interesting User-Agent result:

```bash
curl -i \
  -H "User-Agent: AcademyScanner" \
  http://127.0.0.1:8000/header-check
```

For an interesting Referer result:

```bash
curl -i \
  -H "Referer: https://academy.test" \
  http://127.0.0.1:8000/header-check
```

For an interesting Origin result:

```bash
curl -i \
  -H "Origin: https://trusted.academy.test" \
  http://127.0.0.1:8000/header-check
```

Compare each response with the default request.

---

# 9. False Positives and Verification

Header fuzzing can produce misleading results.

Potential causes include:

- The application ignores the tested header.
- A proxy modifies request headers.
- Middleware changes the response.
- The server returns dynamic content.
- Different headers produce the same application behavior.
- The response length changes for unrelated reasons.

## 9.1 Establish a Baseline

Send a request without the custom header:

```bash
curl -i http://127.0.0.1:8000/header-check
```

Record its response.

## 9.2 Compare Against an Unknown Value

```bash
curl -i \
  -H "User-Agent: RandomTrainingValue" \
  http://127.0.0.1:8000/header-check
```

Compare it with the known candidate.

## 9.3 Verify Repeatability

Repeat the same request several times.

A meaningful result should be reproducible under the same conditions.

## 9.4 Important Security Considerations

- `User-Agent` can be changed by clients and should not be trusted for authentication.
- `Referer` can be absent or manipulated.
- `Origin` is relevant to browser-origin security, but it is not a standalone authentication mechanism.
- `X-Forwarded-For` should only be trusted when supplied by a trusted proxy configuration.
- A header-dependent response does not automatically demonstrate an access-control vulnerability.

---

# 10. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| No results | Incorrect target or header syntax | Test with `curl` |
| All responses look identical | Application ignores candidate values | Inspect application logic |
| Header option rejected | Gobuster version difference | Check `gobuster fuzz --help` |
| FUZZ is not replaced | Incorrect header placeholder | Inspect the `-H` argument |
| Connection refused | Flask application stopped | Restart `python app.py` |
| Results change unexpectedly | Dynamic application responses | Repeat manual tests |
| Unexpected response length | Different JSON values | Compare response bodies |
| Wordlist not found | Incorrect path | Verify with `ls` |

Useful commands:

```bash
gobuster version
```

```bash
gobuster fuzz --help
```

```bash
curl -i http://127.0.0.1:8000/header-check
```

```bash
curl -i \
  -H "User-Agent: AcademyScanner" \
  http://127.0.0.1:8000/header-check
```

---

# 11. Lab Tasks

Complete these tasks independently.

## Task 1 — Understand HTTP Headers

Answer:

1. What is an HTTP request header?
2. What is the difference between request and response headers?
3. What is the purpose of `User-Agent`?
4. What is the purpose of `Referer`?
5. What is the purpose of `Origin`?

## Task 2 — Prepare the Environment

Create and run the Flask application.

Verify that the default endpoint responds.

## Task 3 — Manual Header Testing

Test:

- Default request.
- Custom User-Agent.
- Unknown User-Agent.
- Recognized Referer.
- Recognized Origin.

Record the response differences.

## Task 4 — Create Header Wordlists

Create the three wordlists:

- `user-agents.txt`
- `referers.txt`
- `origins.txt`

Include at least four candidate values in each.

## Task 5 — User-Agent Fuzzing

Execute Gobuster using:

```text
User-Agent: FUZZ
```

Record the results and verify interesting findings manually.

## Task 6 — Referer Fuzzing

Execute Gobuster using:

```text
Referer: FUZZ
```

Determine whether different values produce distinguishable responses.

## Task 7 — Origin Fuzzing

Execute Gobuster using:

```text
Origin: FUZZ
```

Record the results.

Explain why response differences alone do not establish a CORS vulnerability.

## Task 8 — False Positive Analysis

Compare candidate responses with the default request.

Explain how dynamic content, proxies, and ignored headers can affect your results.

## Task 9 — Knowledge Questions

1. What does `-H` do in Gobuster?
2. How does `FUZZ` work inside a header?
3. Why might a server respond differently to different User-Agent values?
4. Can a client freely modify its User-Agent?
5. Why should Referer not be used as an authentication mechanism?
6. What is the relationship between Origin and CORS?
7. Why should `X-Forwarded-For` be trusted only under appropriate proxy configurations?
8. Why is manual verification necessary?

---

# 12. Completion Criteria

- [ ] HTTP headers understood.
- [ ] Request and response headers distinguished.
- [ ] Header wordlists created.
- [ ] Local Flask application prepared.
- [ ] Manual header testing completed.
- [ ] User-Agent fuzzing completed.
- [ ] Referer fuzzing completed.
- [ ] Origin fuzzing completed.
- [ ] Results compared against a baseline.
- [ ] Interesting findings manually verified.
- [ ] False positives investigated.
- [ ] Knowledge questions answered.

**Next Lab:** `20_POST_Body_Fuzzing.md`

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>05 — Practical Labs</em><br><br>
  Modify • Test • Compare • Verify
</p>

