

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 17 — Basic URL Fuzzing

---

## Lab Information

**Lab Number:** 17  
**Category:** Fuzzing  
**Difficulty:** Intermediate  
**Estimated Duration:** 60–75 Minutes  
**Tool:** Gobuster  
**Mode:** Fuzz Mode  
**Lab Type:** Practical Exercise

---

# Table of Contents

1. Lab Objective
2. Understanding URL Fuzzing
3. Understanding the FUZZ Keyword
4. Prepare the Local Lab Environment
5. Create a Fuzzing Wordlist
6. Perform Manual URL Testing
7. Configure Gobuster Fuzz Mode
8. Analyze Fuzzing Results
9. Response Filtering and False Positives
10. Troubleshooting
11. Lab Tasks
12. Completion Criteria

---

# 1. Lab Objective

The objective of this lab is to understand URL fuzzing and use Gobuster to discover potential resources by replacing a placeholder in a URL with candidate values.

By the end of this lab, you should be able to:

- Explain URL fuzzing.
- Understand the `FUZZ` keyword.
- Identify where fuzzing can be applied in a URL.
- Create a custom fuzzing wordlist.
- Perform manual URL testing.
- Execute Gobuster Fuzz Mode.
- Interpret HTTP responses.
- Identify potential false positives.
- Verify interesting results manually.

---

# 2. Understanding URL Fuzzing

URL fuzzing is a technique that tests multiple candidate values in a specific part of a URL.

Instead of manually requesting every possible path, a tool replaces a placeholder with entries from a wordlist.

For example:

```text
http://127.0.0.1:8000/FUZZ
```

The placeholder can be replaced with:

```text
admin
dashboard
api
backup
uploads
```

This generates requests such as:

```text
http://127.0.0.1:8000/admin
http://127.0.0.1:8000/dashboard
http://127.0.0.1:8000/api
http://127.0.0.1:8000/backup
http://127.0.0.1:8000/uploads
```

The server's responses help identify potentially interesting resources.

## 2.1 Why URL Fuzzing Matters

Applications may expose endpoints that are not linked from their homepages.

Examples include:

- Administrative routes.
- API endpoints.
- Backup directories.
- Development paths.
- Documentation pages.
- Upload directories.
- Internal application routes.

URL fuzzing helps test candidate paths systematically.

A discovered path is only a lead. Its existence does not automatically indicate a security vulnerability.

---

# 3. Understanding the FUZZ Keyword

Gobuster Fuzz Mode uses the `FUZZ` keyword as a placeholder.

The position of `FUZZ` determines which part of the URL is replaced.

## 3.1 Path Fuzzing

```text
http://127.0.0.1:8000/FUZZ
```

Possible requests:

```text
http://127.0.0.1:8000/admin
http://127.0.0.1:8000/api
http://127.0.0.1:8000/dashboard
```

## 3.2 Nested Path Fuzzing

```text
http://127.0.0.1:8000/api/FUZZ
```

Possible requests:

```text
http://127.0.0.1:8000/api/users
http://127.0.0.1:8000/api/products
http://127.0.0.1:8000/api/reports
```

## 3.3 File Name Fuzzing

```text
http://127.0.0.1:8000/FUZZ.txt
```

Possible requests:

```text
http://127.0.0.1:8000/config.txt
http://127.0.0.1:8000/backup.txt
http://127.0.0.1:8000/notes.txt
```

The placeholder can be positioned in different URL components depending on the objective.

---

# 4. Prepare the Local Lab Environment

We will use a local Flask application to create predictable HTTP responses.

Create a directory:

```bash
mkdir -p ~/Gobuster-Lab/Targets/url-fuzz-lab
cd ~/Gobuster-Lab/Targets/url-fuzz-lab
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

Add the following code:

```python
from flask import Flask, jsonify, abort

app = Flask(__name__)

@app.route("/")
def index():
    return jsonify({
        "application": "Gobuster URL Fuzz Lab",
        "status": "running"
    })

@app.route("/admin")
def admin():
    return jsonify({
        "endpoint": "admin",
        "description": "Administrative demonstration endpoint"
    })

@app.route("/dashboard")
def dashboard():
    return jsonify({
        "endpoint": "dashboard",
        "description": "Dashboard demonstration endpoint"
    })

@app.route("/api")
def api():
    return jsonify({
        "endpoint": "api",
        "version": "1.0"
    })

@app.route("/api/users")
def users():
    return jsonify({
        "endpoint": "users",
        "data": ["user1", "user2"]
    })

@app.route("/api/products")
def products():
    return jsonify({
        "endpoint": "products",
        "data": ["product1", "product2"]
    })

@app.route("/backup.txt")
def backup():
    return "This is a harmless training file."

@app.route("/uploads")
def uploads():
    return jsonify({
        "endpoint": "uploads",
        "files": []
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

# 5. Create a Fuzzing Wordlist

Create the custom wordlist directory if it does not already exist:

```bash
mkdir -p ~/Gobuster-Lab/Wordlists/custom
```

Create:

```text
url-fuzz.txt
```

Add:

```text
admin
dashboard
api
backup
uploads
config
users
products
reports
docs
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/custom/url-fuzz.txt
```

Inspect the entries:

```bash
cat ~/Gobuster-Lab/Wordlists/custom/url-fuzz.txt
```

Count the entries:

```bash
wc -l ~/Gobuster-Lab/Wordlists/custom/url-fuzz.txt
```

The wordlist contains both valid and invalid candidates.

This is intentional. A useful fuzzing exercise should include responses that can be compared.

---

# 6. Perform Manual URL Testing

Before automating requests, understand how the target responds.

## 6.1 Test the Homepage

```bash
curl -i http://127.0.0.1:8000/
```

Observe:

- HTTP status code.
- Response headers.
- Response body.

## 6.2 Test a Known Endpoint

```bash
curl -i http://127.0.0.1:8000/admin
```

Expected result: an HTTP `200` response containing the administrative demonstration endpoint.

## 6.3 Test an Unknown Endpoint

```bash
curl -i http://127.0.0.1:8000/unknown
```

Expected result: an HTTP `404` response.

## 6.4 Compare the Responses

Compare:

```text
/admin
```

with:

```text
/unknown
```

Record the status codes and response lengths.

This establishes a basic baseline for later analysis.

---

# 7. Configure Gobuster Fuzz Mode

Gobuster provides Fuzz Mode for testing candidate values in a URL.

Inspect the available options:

```bash
gobuster fuzz --help
```

Check your installed version:

```bash
gobuster version
```

Common options include:

| Option | Purpose |
|---|---|
| `fuzz` | Select Fuzz Mode |
| `-u` | Specify the target URL containing `FUZZ` |
| `-w` | Specify the wordlist |
| `-t` | Configure concurrent threads |
| `-o` | Save output |
| `-b` | Configure excluded status codes where supported |
| `--exclude-length` | Exclude responses by length where supported |

Always use the options supported by your installed version.

## 7.1 Basic URL Fuzzing

Run:

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/FUZZ \
  -w ~/Gobuster-Lab/Wordlists/custom/url-fuzz.txt
```

Observe the results.

Pay attention to:

- Candidate path.
- HTTP status code.
- Response length.
- Error messages.
- Differences between valid and invalid paths.

## 7.2 Configure Threads

Run a controlled scan with a smaller thread count:

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/FUZZ \
  -w ~/Gobuster-Lab/Wordlists/custom/url-fuzz.txt \
  -t 5
```

Compare the execution with your first scan.

Thread count affects concurrency, not the validity of a discovered endpoint.

## 7.3 Save the Results

Create a results directory:

```bash
mkdir -p ~/Gobuster-Lab/Results/fuzz
```

Run:

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/FUZZ \
  -w ~/Gobuster-Lab/Wordlists/custom/url-fuzz.txt \
  -t 5 \
  -o ~/Gobuster-Lab/Results/fuzz/basic-url-fuzz.txt
```

Inspect the output:

```bash
cat ~/Gobuster-Lab/Results/fuzz/basic-url-fuzz.txt
```

---

# 8. Analyze Fuzzing Results

A fuzzing result must be interpreted in context.

An HTTP status code alone does not tell the entire story.

## 8.1 Understand Common HTTP Responses

| Status Code | Meaning | Assessment Consideration |
|---|---|---|
| 200 | OK | Resource returned successfully |
| 301 | Moved Permanently | Inspect the redirect |
| 302 | Found | Inspect the redirect |
| 401 | Unauthorized | Resource may require authentication |
| 403 | Forbidden | Access is restricted |
| 404 | Not Found | Resource was not found |
| 500 | Internal Server Error | Application encountered an error |

A `403` response can still be an interesting discovery because it may indicate that a resource exists but access is restricted.

A `404` response is not always definitive either. Some applications return custom error pages or use unusual routing behavior.

## 8.2 Verify Interesting Results

Choose three candidates from your output.

For each candidate:

```bash
curl -i http://127.0.0.1:8000/admin
```

Replace `/admin` with the endpoint you want to investigate.

Record:

- Status code.
- Response body.
- Redirect location.
- Response length.
- Whether the response is consistent.

## 8.3 Compare Against an Invalid Path

```bash
curl -i http://127.0.0.1:8000/not-a-real-endpoint
```

Compare the invalid response with the candidate responses.

This helps identify generic responses that might otherwise be mistaken for real endpoints.

---

# 9. Response Filtering and False Positives

Fuzzing can produce many results that are not useful.

For example, an application may return the same custom error page for every unknown path.

In that situation, response filtering can help reduce noise.

## 9.1 Inspect Filtering Options

```bash
gobuster fuzz --help
```

Check whether your version supports:

```text
-b
--exclude-length
```

Do not assume the exact syntax is identical across versions.

## 9.2 Exclude a Known Response Length

If your installed version supports `--exclude-length`, you can exclude a response length after measuring the baseline.

Example:

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/FUZZ \
  -w ~/Gobuster-Lab/Wordlists/custom/url-fuzz.txt \
  --exclude-length 25
```

The value `25` is only an example. Do not use it without measuring the actual response length of your target.

## 9.3 Avoid Over-Filtering

Filtering can hide useful results.

For example:

- A real endpoint may return the same status code as an error page.
- A restricted endpoint may return `403`.
- A redirect may indicate a real resource.
- Two different resources may have identical response lengths.

Use filtering to reduce noise, not as a replacement for verification.

---

# 10. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| No results | Incorrect target URL | Verify the application with `curl` |
| Connection refused | Flask application stopped | Restart `python app.py` |
| Wordlist not found | Incorrect file path | Check with `ls` |
| Too many similar results | Generic error responses | Establish a baseline |
| Fuzz keyword error | Missing or incorrectly positioned placeholder | Inspect the target URL |
| Unsupported option | Gobuster version difference | Run `gobuster fuzz --help` |
| Unexpected status codes | Application routing behavior | Inspect responses manually |
| Results disappear after filtering | Filter too broad | Recheck baseline measurements |

Useful commands:

```bash
gobuster version
```

```bash
gobuster fuzz --help
```

```bash
curl -i http://127.0.0.1:8000/
```

```bash
curl -i http://127.0.0.1:8000/unknown
```

---

# 11. Lab Tasks

Complete these tasks independently.

## Task 1 — Understand URL Fuzzing

Answer:

1. What is URL fuzzing?
2. What is the purpose of the `FUZZ` keyword?
3. How does a wordlist influence fuzzing?
4. Why should fuzzing be performed against authorized targets?

## Task 2 — Prepare the Local Application

Create and run the Flask application.

Verify that the homepage responds.

## Task 3 — Manual Testing

Test:

- `/`
- `/admin`
- `/dashboard`
- `/api`
- `/unknown`

Record the HTTP status code and response body for each.

## Task 4 — Create a Wordlist

Create `url-fuzz.txt`.

Include at least ten candidate paths.

Explain why you selected those candidates.

## Task 5 — Execute Gobuster Fuzz Mode

Run a basic fuzzing scan.

Record:

- Gobuster version.
- Command used.
- Wordlist.
- Number of candidates.
- Results.

## Task 6 — Compare Thread Counts

Run the same scan with two different thread counts.

Compare:

- Execution time.
- Output.
- Any errors.

Explain why more threads do not necessarily mean better results.

## Task 7 — Investigate False Positives

Test an invalid path.

Compare its response with the discovered endpoints.

Explain how a generic error page can affect fuzzing results.

## Task 8 — Verify Findings

Choose at least three results.

Verify each one with `curl`.

Document whether the endpoint is confirmed, inconclusive, or invalid.

## Task 9 — Knowledge Questions

1. What is the difference between URL fuzzing and directory enumeration?
2. Why is the `FUZZ` placeholder important?
3. What does an HTTP `403` response indicate?
4. Why should redirects be inspected?
5. What is a response baseline?
6. How can response-length filtering help?
7. What risks come with excessive filtering?
8. Why should interesting results be manually verified?

---

# 12. Completion Criteria

- [ ] URL fuzzing concepts understood.
- [ ] `FUZZ` placeholder understood.
- [ ] Local Flask application prepared.
- [ ] Custom wordlist created.
- [ ] Manual URL testing completed.
- [ ] Gobuster Fuzz Mode executed.
- [ ] Results saved.
- [ ] HTTP responses analyzed.
- [ ] Baseline established.
- [ ] False positives investigated.
- [ ] Findings manually verified.
- [ ] Knowledge questions answered.

**Next Lab:** `18_Parameter_Fuzzing.md`

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>05 — Practical Labs</em><br><br>
  Discover • Test • Analyze • Verify
</p>

