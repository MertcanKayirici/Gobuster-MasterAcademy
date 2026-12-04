

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 20 — POST Body Fuzzing

---

## Lab Information

**Lab Number:** 20  
**Category:** Fuzzing  
**Difficulty:** Intermediate–Advanced  
**Estimated Duration:** 75–90 Minutes  
**Tool:** Gobuster  
**Mode:** Fuzz Mode  
**Lab Type:** Practical Exercise

---

# Table of Contents

1. Lab Objective
2. Understanding HTTP POST Requests
3. Understanding Request Body Fuzzing
4. Prepare the Local Lab Environment
5. Create POST Body Wordlists
6. Manual POST Request Testing
7. Configure Gobuster POST Body Fuzzing
8. JSON Body Fuzzing
9. Analyze and Verify Results
10. Troubleshooting
11. Lab Tasks
12. Completion Criteria

---

# 1. Lab Objective

The objective of this lab is to understand HTTP POST requests and use Gobuster to replace values inside request bodies.

By the end of this lab, you should be able to:

- Explain HTTP POST requests.
- Understand the difference between GET parameters and POST body data.
- Identify common request body formats.
- Create custom POST body wordlists.
- Perform manual POST requests.
- Use Gobuster Fuzz Mode with POST requests.
- Fuzz form-encoded request bodies.
- Fuzz JSON request bodies.
- Analyze response differences.
- Verify interesting findings manually.

---

# 2. Understanding HTTP POST Requests

HTTP POST is a method commonly used to submit data to a web application.

Typical use cases include:

- Submitting forms.
- Creating resources.
- Sending JSON data to APIs.
- Updating application state.
- Submitting search or filter data.
- Sending structured information to backend services.

Consider this example:

```http
POST /submit HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/x-www-form-urlencoded

username=alice&role=student
```

The request contains:

| Component | Value |
|---|---|
| HTTP Method | POST |
| Endpoint | `/submit` |
| Content-Type | `application/x-www-form-urlencoded` |
| Field 1 | `username=alice` |
| Field 2 | `role=student` |

Unlike a typical GET query string, the submitted form data is carried in the request body.

## 2.1 GET vs POST

| Feature | GET | POST |
|---|---|---|
| Common purpose | Retrieve resources | Submit data |
| Data location | Usually URL query string | Request body |
| Example | `/search?q=python` | `/submit` with body data |
| Data visibility | Query appears in URL | Body is not part of URL |
| Typical content | Query parameters | Form data or JSON |

POST does not automatically make submitted data secure. HTTPS, appropriate validation, authorization, and application security controls are still necessary.

---

# 3. Understanding Request Body Fuzzing

Request body fuzzing replaces a placeholder inside the HTTP request body with entries from a wordlist.

For example:

```text
username=alice&role=FUZZ
```

A wordlist might contain:

```text
student
editor
viewer
guest
```

Gobuster generates requests with different values.

Conceptually:

```text
username=alice&role=student
username=alice&role=editor
username=alice&role=viewer
username=alice&role=guest
```

The application may return different responses depending on the submitted value.

## 3.1 Form-Encoded Body

A common form content type is:

```http
Content-Type: application/x-www-form-urlencoded
```

Example body:

```text
username=alice&department=security
```

This format uses key-value pairs separated by `&`.

## 3.2 JSON Body

APIs frequently accept JSON request bodies.

Example:

```json
{
  "username": "alice",
  "department": "security"
}
```

A JSON request generally uses:

```http
Content-Type: application/json
```

The body structure must be valid JSON.

## 3.3 Where Does FUZZ Go?

The `FUZZ` placeholder identifies the value Gobuster will replace.

Example:

```text
username=alice&department=FUZZ
```

Only the value represented by `FUZZ` changes.

A wordlist should contain candidate values that make sense for the field being tested.

---

# 4. Prepare the Local Lab Environment

We will build a local Flask application with two demonstration endpoints:

- `/form-check` — accepts form-encoded POST data.
- `/api/profile` — accepts JSON POST data.

The application will return predictable responses for controlled training values.

Create the directory:

```bash
mkdir -p ~/Gobuster-Lab/Targets/post-body-fuzz-lab
cd ~/Gobuster-Lab/Targets/post-body-fuzz-lab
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
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route("/")
def index():
    return jsonify({
        "application": "POST Body Fuzz Lab",
        "status": "running"
    })


@app.route("/form-check", methods=["POST"])
def form_check():
    department = request.form.get("department", "")

    if department == "security":
        return jsonify({
            "result": "recognized",
            "department": department,
            "message": "Security department recognized"
        })

    if department == "development":
        return jsonify({
            "result": "recognized",
            "department": department,
            "message": "Development department recognized"
        })

    return jsonify({
        "result": "default",
        "message": "Unknown department"
    })


@app.route("/api/profile", methods=["POST"])
def profile():
    if not request.is_json:
        return jsonify({
            "error": "JSON content type required"
        }), 415

    data = request.get_json(silent=True)

    if not isinstance(data, dict):
        return jsonify({
            "error": "Invalid JSON body"
        }), 400

    role = data.get("role", "")

    if role == "student":
        return jsonify({
            "result": "recognized",
            "role": role,
            "message": "Student role recognized"
        })

    if role == "instructor":
        return jsonify({
            "result": "recognized",
            "role": role,
            "message": "Instructor role recognized"
        })

    return jsonify({
        "result": "default",
        "message": "Unknown role"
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

# 5. Create POST Body Wordlists

Create the custom wordlist directory if necessary:

```bash
mkdir -p ~/Gobuster-Lab/Wordlists/custom
```

## 5.1 Form Value Wordlist

Create:

```text
department-values.txt
```

Add:

```text
security
development
marketing
finance
support
operations
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/custom/department-values.txt
```

## 5.2 JSON Role Wordlist

Create:

```text
role-values.txt
```

Add:

```text
student
instructor
viewer
editor
guest
contributor
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/custom/role-values.txt
```

## 5.3 Inspect the Wordlists

```bash
cat ~/Gobuster-Lab/Wordlists/custom/department-values.txt
```

```bash
cat ~/Gobuster-Lab/Wordlists/custom/role-values.txt
```

Count the entries:

```bash
wc -l ~/Gobuster-Lab/Wordlists/custom/department-values.txt
```

```bash
wc -l ~/Gobuster-Lab/Wordlists/custom/role-values.txt
```

These wordlists contain both recognized and unrecognized values.

This makes it possible to compare application responses.

---

# 6. Manual POST Request Testing

Before using Gobuster, test the endpoints manually.

## 6.1 Test the Homepage

```bash
curl -i http://127.0.0.1:8000/
```

Confirm that the application is running.

## 6.2 Test a Form-Encoded POST Request

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "department=security" \
  http://127.0.0.1:8000/form-check
```

Expected result:

```json
{
  "result": "recognized",
  "department": "security",
  "message": "Security department recognized"
}
```

## 6.3 Test an Unknown Department

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "department=unknown" \
  http://127.0.0.1:8000/form-check
```

Expected result: the default response.

## 6.4 Test a JSON POST Request

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"role":"student"}' \
  http://127.0.0.1:8000/api/profile
```

Expected result:

```json
{
  "result": "recognized",
  "role": "student",
  "message": "Student role recognized"
}
```

## 6.5 Test an Unknown JSON Value

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"role":"unknown"}' \
  http://127.0.0.1:8000/api/profile
```

Expected result: the default response.

Record the status code and response body for each request.

---

# 7. Configure Gobuster POST Body Fuzzing

First, inspect the installed Gobuster version:

```bash
gobuster version
```

Inspect Fuzz Mode:

```bash
gobuster fuzz --help
```

Relevant options in current Gobuster versions include:

| Option | Purpose |
|---|---|
| `fuzz` | Select Fuzz Mode |
| `-u` | Specify the target URL |
| `-w` | Specify the wordlist |
| `-m` | Specify the HTTP method |
| `-B` | Specify the request body |
| `-H` | Specify an HTTP header |
| `-o` | Save results |
| `-t` | Configure concurrent threads |

Check your installed help output before using these flags. Older versions may use different request-body syntax.

## 7.1 Form-Encoded POST Body Fuzzing

We will fuzz the `department` field.

Run:

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/form-check \
  -m POST \
  -B 'department=FUZZ' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -w ~/Gobuster-Lab/Wordlists/custom/department-values.txt
```

Gobuster replaces `FUZZ` with each wordlist entry.

Example request bodies:

```text
department=security
department=development
department=marketing
department=finance
```

Observe:

- HTTP status codes.
- Response lengths.
- Different results.
- Errors.
- Whether recognized values can be distinguished.

## 7.2 Save Form Fuzzing Results

Create the results directory:

```bash
mkdir -p ~/Gobuster-Lab/Results/fuzz
```

Run:

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/form-check \
  -m POST \
  -B 'department=FUZZ' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -w ~/Gobuster-Lab/Wordlists/custom/department-values.txt \
  -o ~/Gobuster-Lab/Results/fuzz/post-form-results.txt
```

Inspect:

```bash
cat ~/Gobuster-Lab/Results/fuzz/post-form-results.txt
```

---

# 8. JSON Body Fuzzing

JSON APIs require a correctly structured request body.

For this exercise, we will test the `role` field.

## 8.1 Understand the JSON Template

Our request body is:

```json
{
  "role": "FUZZ"
}
```

Gobuster replaces the placeholder while preserving the JSON structure.

The request must also include:

```http
Content-Type: application/json
```

## 8.2 Execute JSON Body Fuzzing

Run:

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/api/profile \
  -m POST \
  -B '{"role":"FUZZ"}' \
  -H 'Content-Type: application/json' \
  -w ~/Gobuster-Lab/Wordlists/custom/role-values.txt
```

Observe the output.

Look for differences between:

- `student`
- `instructor`
- `viewer`
- `editor`
- `guest`
- `contributor`

## 8.3 Save JSON Fuzzing Results

Run:

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/api/profile \
  -m POST \
  -B '{"role":"FUZZ"}' \
  -H 'Content-Type: application/json' \
  -w ~/Gobuster-Lab/Wordlists/custom/role-values.txt \
  -o ~/Gobuster-Lab/Results/fuzz/post-json-results.txt
```

Inspect:

```bash
cat ~/Gobuster-Lab/Results/fuzz/post-json-results.txt
```

## 8.4 Important JSON Considerations

When fuzzing JSON bodies:

- Keep the JSON structure valid.
- Use the correct `Content-Type`.
- Quote shell arguments carefully.
- Avoid inserting values that break the JSON syntax.
- Compare responses against a known invalid value.

A malformed JSON request can produce an error unrelated to the candidate value.

---

# 9. Analyze and Verify Results

A successful POST request does not automatically indicate a security issue.

The objective is to understand how the application processes submitted data.

## 9.1 Establish a Baseline

Send an unknown department value:

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "department=unknown" \
  http://127.0.0.1:8000/form-check
```

Record:

- Status code.
- Response length.
- Response body.

## 9.2 Compare Recognized Values

Test:

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "department=security" \
  http://127.0.0.1:8000/form-check
```

Compare the result with the baseline.

## 9.3 Verify JSON Results

Test a recognized role:

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"role":"student"}' \
  http://127.0.0.1:8000/api/profile
```

Then test an unknown role:

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"role":"unknown"}' \
  http://127.0.0.1:8000/api/profile
```

Compare the responses.

## 9.4 Understand Response Differences

A response difference may indicate:

- A recognized input value.
- Application-specific validation.
- A different processing path.
- A change in returned data.
- A malformed request.
- An unrelated application error.

Do not classify a response difference as a vulnerability without further evidence.

## 9.5 Important Security Considerations

- Do not test real login forms with password lists unless you have explicit authorization and a specifically approved test plan.
- Do not use this lab to perform password spraying or credential attacks.
- Do not assume that a role value accepted by an endpoint changes a user's actual privileges.
- Do not assume that a successful POST response means the submitted action was authorized.
- Validate application behavior through controlled, non-destructive tests.

---

# 10. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| HTTP 405 | Endpoint does not accept POST | Check Flask route methods |
| HTTP 415 | Incorrect Content-Type | Use the expected content type |
| HTTP 400 | Invalid JSON or malformed body | Validate the JSON structure |
| All responses look identical | Generic application response | Establish a baseline |
| FUZZ is not replaced | Incorrect placeholder placement | Inspect the body argument |
| Unknown option `-B` | Gobuster version difference | Check `gobuster fuzz --help` |
| Connection refused | Flask application stopped | Restart `python app.py` |
| Wordlist not found | Incorrect file path | Verify with `ls` |
| Unexpected response length | Different response bodies | Compare responses manually |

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
curl -i \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"role":"student"}' \
  http://127.0.0.1:8000/api/profile
```

---

# 11. Lab Tasks

Complete these tasks independently.

## Task 1 — Understand POST Requests

Answer:

1. What is an HTTP POST request?
2. Where is POST data usually transmitted?
3. What is the purpose of `Content-Type`?
4. What is the difference between form-encoded data and JSON?
5. Why should the request body structure be valid?

## Task 2 — Prepare the Environment

Create and run the Flask application.

Verify both endpoints manually.

## Task 3 — Manual Form Testing

Test:

- `department=security`
- `department=development`
- `department=unknown`

Record the status codes and response bodies.

## Task 4 — Form Body Fuzzing

Execute Gobuster against:

```text
department=FUZZ
```

Record:

- Command.
- Wordlist.
- Number of candidates.
- Interesting responses.
- Manual verification results.

## Task 5 — JSON Body Fuzzing

Execute Gobuster against:

```json
{
  "role": "FUZZ"
}
```

Record the results.

Identify values that produce distinguishable responses.

## Task 6 — Compare Body Formats

Explain the differences between:

- `application/x-www-form-urlencoded`
- `application/json`

Describe why the correct `Content-Type` matters.

## Task 7 — Investigate False Positives

Compare recognized and unrecognized values.

Explain how malformed JSON or generic error responses can affect the results.

## Task 8 — Assessment Notes

Create:

```text
post-body-fuzz-assessment.md
```

Use this structure:

```markdown
# POST Body Fuzzing Assessment

## 1. Assessment Information

- Target:
- Gobuster Version:
- Date:
- Scope:

## 2. Form-Encoded Testing

- Endpoint:
- Content-Type:
- Wordlist:
- Command:
- Findings:

## 3. JSON Testing

- Endpoint:
- Content-Type:
- Wordlist:
- Command:
- Findings:

## 4. Manual Verification

- Tested values:
- Response differences:
- Confirmed observations:

## 5. False Positive Analysis

- Baseline:
- Unknown value behavior:
- Potential false positives:

## 6. Conclusion

Summarize confirmed observations and remaining uncertainties.
```

## Task 9 — Knowledge Questions

1. What is POST body fuzzing?
2. What does `-m POST` specify?
3. What does `-B` specify in current Gobuster Fuzz Mode versions?
4. Why is `Content-Type` important?
5. How does Gobuster replace `FUZZ` inside a JSON body?
6. Why should malformed requests be excluded from meaningful conclusions?
7. What is the difference between a recognized value and an authorized action?
8. Why should a baseline be established?
9. How can response length help identify different application behavior?
10. Why must interesting results be manually verified?

---

# 12. Completion Criteria

- [ ] HTTP POST requests understood.
- [ ] GET and POST differences understood.
- [ ] Form-encoded data understood.
- [ ] JSON request bodies understood.
- [ ] Local Flask application prepared.
- [ ] Form value wordlist created.
- [ ] JSON role wordlist created.
- [ ] Manual POST requests completed.
- [ ] Form body fuzzing completed.
- [ ] JSON body fuzzing completed.
- [ ] Results saved.
- [ ] Baseline established.
- [ ] Interesting responses manually verified.
- [ ] False positives investigated.
- [ ] Assessment notes completed.
- [ ] Knowledge questions answered.

**Next Lab:** `21_Pattern_Based_Fuzzing.md`

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>05 — Practical Labs</em><br><br>
  Submit • Substitute • Analyze • Verify
</p>

