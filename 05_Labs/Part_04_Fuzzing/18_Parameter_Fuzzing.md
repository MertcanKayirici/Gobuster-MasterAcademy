

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 18 — Parameter Fuzzing

---

## Lab Information

**Lab Number:** 18  
**Category:** Fuzzing  
**Difficulty:** Intermediate–Advanced  
**Estimated Duration:** 75–90 Minutes  
**Tool:** Gobuster  
**Mode:** Fuzz Mode  
**Lab Type:** Practical Exercise

---

# Table of Contents

1. Lab Objective
2. Understanding HTTP Parameters
3. Parameter Name vs Parameter Value Fuzzing
4. Prepare the Local Lab Environment
5. Create Parameter Wordlists
6. Manual Parameter Testing
7. GET Parameter Name Fuzzing
8. GET Parameter Value Fuzzing
9. Analyze and Verify Results
10. Troubleshooting
11. Lab Tasks
12. Completion Criteria

---

# 1. Lab Objective

The objective of this lab is to understand how HTTP query parameters work and how Gobuster can test parameter names and values.

By the end of this lab, you should be able to:

- Explain HTTP query parameters.
- Distinguish parameter name fuzzing from parameter value fuzzing.
- Understand the `FUZZ` placeholder in query strings.
- Create parameter-specific wordlists.
- Perform manual GET request testing.
- Execute parameter fuzzing with Gobuster.
- Compare HTTP responses.
- Identify potentially meaningful parameters.
- Recognize false positives and verify findings.

---

# 2. Understanding HTTP Parameters

HTTP parameters allow clients to send additional information to web applications.

They are commonly used for:

- Searching.
- Filtering.
- Pagination.
- Sorting.
- Resource identification.
- Language selection.
- Application configuration.

Consider this URL:

```text
http://127.0.0.1:8000/search?q=python
```

It contains:

| Component | Value |
|---|---|
| Endpoint | `/search` |
| Parameter name | `q` |
| Parameter value | `python` |

Another example:

```text
http://127.0.0.1:8000/profile?id=10
```

Here:

- `id` is the parameter name.
- `10` is the parameter value.

A web application may behave differently depending on the supplied parameter and value.

---

# 3. Parameter Name vs Parameter Value Fuzzing

There are two important approaches.

## 3.1 Parameter Name Fuzzing

Parameter name fuzzing attempts to discover which parameter names an endpoint recognizes.

Example:

```text
http://127.0.0.1:8000/search?FUZZ=test
```

With a wordlist containing:

```text
q
id
page
search
debug
category
```

Gobuster generates requests such as:

```text
/search?q=test
/search?id=test
/search?page=test
/search?search=test
```

The objective is to identify parameters that produce distinguishable responses.

## 3.2 Parameter Value Fuzzing

Parameter value fuzzing tests different values for a known parameter.

Example:

```text
http://127.0.0.1:8000/profile?id=FUZZ
```

With a wordlist containing:

```text
1
2
3
10
100
admin
guest
```

Gobuster substitutes each value into the `id` parameter.

Generated requests include:

```text
/profile?id=1
/profile?id=2
/profile?id=3
/profile?id=admin
```

## 3.3 Comparison

| Feature | Parameter Name Fuzzing | Parameter Value Fuzzing |
|---|---|---|
| What changes? | Parameter name | Parameter value |
| What remains fixed? | Test value | Parameter name |
| Main objective | Discover recognized parameters | Discover accepted or interesting values |
| Example | `?FUZZ=test` | `?id=FUZZ` |
| Wordlist type | Parameter names | Candidate values |

---

# 4. Prepare the Local Lab Environment

We will use a local Flask application.

Create the directory:

```bash
mkdir -p ~/Gobuster-Lab/Targets/parameter-fuzz-lab
cd ~/Gobuster-Lab/Targets/parameter-fuzz-lab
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
        "application": "Parameter Fuzz Lab",
        "status": "running"
    })

@app.route("/search")
def search():
    args = request.args

    if "q" in args:
        return jsonify({
            "parameter": "q",
            "value": args.get("q"),
            "result": "Search parameter recognized"
        })

    if "category" in args:
        return jsonify({
            "parameter": "category",
            "value": args.get("category"),
            "result": "Category parameter recognized"
        })

    return jsonify({
        "result": "No recognized search parameter"
    })

@app.route("/profile")
def profile():
    user_id = request.args.get("id")

    if user_id == "10":
        return jsonify({
            "user": "alice",
            "role": "user"
        })

    if user_id == "20":
        return jsonify({
            "user": "bob",
            "role": "user"
        })

    if user_id is None:
        return jsonify({
            "error": "Missing id parameter"
        }), 400

    return jsonify({
        "error": "User not found"
    }), 404

@app.route("/debug")
def debug():
    if request.args.get("debug") == "true":
        return jsonify({
            "debug": True,
            "message": "Training debug endpoint"
        })

    return jsonify({
        "debug": False,
        "message": "Debug mode disabled"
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

# 5. Create Parameter Wordlists

Create the custom wordlist directory if necessary:

```bash
mkdir -p ~/Gobuster-Lab/Wordlists/custom
```

## 5.1 Parameter Name Wordlist

Create:

```text
parameter-names.txt
```

Add:

```text
q
id
page
search
category
debug
sort
filter
limit
offset
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/custom/parameter-names.txt
```

## 5.2 Parameter Value Wordlist

Create:

```text
parameter-values.txt
```

Add:

```text
1
2
3
10
20
30
100
admin
guest
true
false
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/custom/parameter-values.txt
```

## 5.3 Inspect the Wordlists

```bash
cat ~/Gobuster-Lab/Wordlists/custom/parameter-names.txt
```

```bash
cat ~/Gobuster-Lab/Wordlists/custom/parameter-values.txt
```

Count the entries:

```bash
wc -l ~/Gobuster-Lab/Wordlists/custom/parameter-names.txt
```

```bash
wc -l ~/Gobuster-Lab/Wordlists/custom/parameter-values.txt
```

Parameter names and values should be stored separately because they serve different testing purposes.

---

# 6. Manual Parameter Testing

Before running Gobuster, understand how the application responds to different requests.

## 6.1 Test the Search Endpoint Without Parameters

```bash
curl -i http://127.0.0.1:8000/search
```

Expected result:

```json
{
  "result": "No recognized search parameter"
}
```

## 6.2 Test a Recognized Parameter

```bash
curl -i "http://127.0.0.1:8000/search?q=python"
```

Expected result:

```json
{
  "parameter": "q",
  "value": "python",
  "result": "Search parameter recognized"
}
```

## 6.3 Test Another Recognized Parameter

```bash
curl -i "http://127.0.0.1:8000/search?category=security"
```

Expected result:

```json
{
  "parameter": "category",
  "value": "security",
  "result": "Category parameter recognized"
}
```

## 6.4 Test an Unknown Parameter

```bash
curl -i "http://127.0.0.1:8000/search?unknown=test"
```

Expected result:

```json
{
  "result": "No recognized search parameter"
}
```

Compare the responses.

Record:

- HTTP status code.
- Response length.
- Response body.
- Differences between recognized and unrecognized parameters.

---

# 7. GET Parameter Name Fuzzing

## 7.1 Inspect Gobuster Fuzz Options

```bash
gobuster fuzz --help
```

Check your installed version:

```bash
gobuster version
```

Gobuster Fuzz Mode uses `FUZZ` to identify the position where wordlist entries are substituted.

## 7.2 Basic Parameter Name Fuzzing

Run:

```bash
gobuster fuzz \
  -u 'http://127.0.0.1:8000/search?FUZZ=test' \
  -w ~/Gobuster-Lab/Wordlists/custom/parameter-names.txt
```

The URL contains:

```text
?FUZZ=test
```

The wordlist entries replace `FUZZ`.

Examples:

```text
/search?q=test
/search?id=test
/search?page=test
/search?debug=test
```

Observe the responses.

## 7.3 Save the Results

Create:

```bash
mkdir -p ~/Gobuster-Lab/Results/fuzz
```

Run:

```bash
gobuster fuzz \
  -u 'http://127.0.0.1:8000/search?FUZZ=test' \
  -w ~/Gobuster-Lab/Wordlists/custom/parameter-names.txt \
  -o ~/Gobuster-Lab/Results/fuzz/parameter-name-results.txt
```

Inspect:

```bash
cat ~/Gobuster-Lab/Results/fuzz/parameter-name-results.txt
```

---

# 8. GET Parameter Value Fuzzing

Parameter value fuzzing requires a known parameter name.

In this exercise, we will test the `id` parameter.

## 8.1 Basic Parameter Value Fuzzing

Run:

```bash
gobuster fuzz \
  -u 'http://127.0.0.1:8000/profile?id=FUZZ' \
  -w ~/Gobuster-Lab/Wordlists/custom/parameter-values.txt
```

The requests will include:

```text
/profile?id=1
/profile?id=2
/profile?id=10
/profile?id=20
/profile?id=admin
```

Observe the differences in responses.

## 8.2 Save the Results

```bash
gobuster fuzz \
  -u 'http://127.0.0.1:8000/profile?id=FUZZ' \
  -w ~/Gobuster-Lab/Wordlists/custom/parameter-values.txt \
  -o ~/Gobuster-Lab/Results/fuzz/parameter-value-results.txt
```

Inspect:

```bash
cat ~/Gobuster-Lab/Results/fuzz/parameter-value-results.txt
```

## 8.3 Test Boolean Values

The local application also contains a debug endpoint.

Test manually:

```bash
curl -i "http://127.0.0.1:8000/debug?debug=true"
```

Then:

```bash
curl -i "http://127.0.0.1:8000/debug?debug=false"
```

You can test the values using:

```bash
gobuster fuzz \
  -u 'http://127.0.0.1:8000/debug?debug=FUZZ' \
  -w ~/Gobuster-Lab/Wordlists/custom/parameter-values.txt
```

Compare the responses.

---

# 9. Analyze and Verify Results

Fuzzing results should not be interpreted using status codes alone.

## 9.1 Establish a Baseline

Test an unrecognized parameter:

```bash
curl -i "http://127.0.0.1:8000/search?random_parameter=test"
```

Record the response.

This is your baseline for unknown parameter names.

## 9.2 Compare Recognized and Unknown Parameters

Compare:

```text
/search?q=test
```

with:

```text
/search?random_parameter=test
```

Look for differences in:

- Status code.
- Response body.
- Response length.
- Error messages.
- Application behavior.

## 9.3 Verify Parameter Names

For each interesting parameter, send a manual request.

Example:

```bash
curl -i "http://127.0.0.1:8000/search?q=manual-test"
```

A parameter that changes application behavior is worth investigating.

However, a response difference does not automatically establish a vulnerability.

## 9.4 Verify Parameter Values

For the profile endpoint, compare:

```bash
curl -i "http://127.0.0.1:8000/profile?id=10"
```

```bash
curl -i "http://127.0.0.1:8000/profile?id=999"
```

Record the differences.

Determine whether the parameter value is recognized and whether the application returns distinct results.

## 9.5 Important Considerations

- Some parameters are accepted but ignored.
- Some parameters only affect the response under specific conditions.
- Some endpoints require authentication.
- Some applications return identical status codes for different outcomes.
- A parameter name discovered through fuzzing is not automatically sensitive.
- A valid parameter value does not automatically indicate an authorization issue.

---

# 10. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| No results | Incorrect URL or stopped application | Test manually with `curl` |
| All responses look identical | Unknown parameters receive generic responses | Establish a baseline |
| Query string behaves unexpectedly | Shell interprets special characters | Put the URL in single quotes |
| FUZZ is not replaced | Placeholder is missing or misplaced | Inspect the target URL |
| Unsupported option | Gobuster version difference | Run `gobuster fuzz --help` |
| Unexpected HTTP status | Application logic or missing parameter | Inspect the Flask response |
| Wordlist not found | Incorrect file path | Verify with `ls` |
| Parameter appears ignored | Application does not use that parameter | Compare response bodies |

Useful commands:

```bash
gobuster version
```

```bash
gobuster fuzz --help
```

```bash
curl -i "http://127.0.0.1:8000/search?q=test"
```

```bash
curl -i "http://127.0.0.1:8000/profile?id=10"
```

---

# 11. Lab Tasks

Complete these tasks independently.

## Task 1 — Understand Parameters

Answer:

1. What is an HTTP query parameter?
2. What is the difference between a parameter name and value?
3. What does the `?` character represent in a URL?
4. What does the `&` character separate?
5. Why are parameter-specific wordlists useful?

## Task 2 — Prepare the Environment

Create and run the Flask application.

Verify all endpoints manually.

## Task 3 — Manual Parameter Testing

Test:

- `/search?q=python`
- `/search?category=security`
- `/search?unknown=test`
- `/profile?id=10`
- `/profile?id=999`

Record the status codes and response bodies.

## Task 4 — Parameter Name Fuzzing

Execute Gobuster against:

```text
/search?FUZZ=test
```

Record:

- Command.
- Wordlist.
- Results.
- Response differences.

Identify the recognized parameter names.

## Task 5 — Parameter Value Fuzzing

Execute Gobuster against:

```text
/profile?id=FUZZ
```

Identify the values that produce distinguishable responses.

Verify them manually.

## Task 6 — Boolean Parameter Testing

Test:

```text
/debug?debug=FUZZ
```

Determine which values change the application's response.

## Task 7 — False Positive Investigation

Compare recognized parameters with random parameter names.

Explain how you distinguish a recognized parameter from an ignored parameter.

## Task 8 — Assessment Notes

Create:

```text
parameter-fuzz-assessment.md
```

Use this structure:

```markdown
# Parameter Fuzzing Assessment

## 1. Assessment Information

- Target:
- Gobuster Version:
- Date:
- Scope:

## 2. Parameter Name Fuzzing

- Endpoint:
- Wordlist:
- Command:
- Findings:

## 3. Parameter Value Fuzzing

- Endpoint:
- Wordlist:
- Command:
- Findings:

## 4. Manual Verification

- Tested parameters:
- Tested values:
- Response differences:

## 5. False Positive Analysis

- Baseline response:
- Unknown parameter behavior:
- Potential false positives:

## 6. Conclusion

Summarize confirmed observations and remaining uncertainties.
```

## Task 9 — Knowledge Questions

1. What is parameter name fuzzing?
2. What is parameter value fuzzing?
3. How does `?FUZZ=test` work?
4. How does `?id=FUZZ` work?
5. Why should parameter names and values use separate wordlists?
6. Why is a baseline important?
7. Can an accepted parameter be ignored by an application?
8. Why should interesting parameters be tested manually?
9. Does discovering a parameter prove a security vulnerability?
10. What evidence would you collect before reporting a parameter-related security issue?

---

# 12. Completion Criteria

- [ ] HTTP query parameters understood.
- [ ] Parameter names and values distinguished.
- [ ] Local Flask application prepared.
- [ ] Parameter name wordlist created.
- [ ] Parameter value wordlist created.
- [ ] Manual parameter testing completed.
- [ ] GET parameter name fuzzing completed.
- [ ] GET parameter value fuzzing completed.
- [ ] Boolean value testing completed.
- [ ] Baseline established.
- [ ] Interesting results manually verified.
- [ ] Assessment notes completed.
- [ ] Knowledge questions answered.

**Next Lab:** `19_Header_Fuzzing.md`

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>05 — Practical Labs</em><br><br>
  Discover • Substitute • Compare • Verify
</p>

