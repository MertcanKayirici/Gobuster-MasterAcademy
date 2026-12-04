

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 21 — Pattern-Based Fuzzing

---

## Lab Information

**Lab Number:** 21  
**Category:** Fuzzing  
**Difficulty:** Advanced  
**Estimated Duration:** 75–90 Minutes  
**Tool:** Gobuster  
**Mode:** Fuzz Mode  
**Lab Type:** Practical Exercise

---

# Table of Contents

1. Lab Objective
2. Understanding Pattern-Based Fuzzing
3. Understanding the Pattern File
4. Prepare the Local Lab Environment
5. Create Wordlists and Pattern Files
6. Manual Pattern Testing
7. Configure Gobuster Pattern-Based Fuzzing
8. Analyze Generated Requests
9. Request Count and Performance
10. Troubleshooting
11. Lab Tasks
12. Completion Criteria

---

# 1. Lab Objective

The objective of this lab is to understand Gobuster's pattern-based fuzzing functionality.

By the end of this lab, you should be able to:

- Explain pattern-based fuzzing.
- Understand the `{GOBUSTER}` placeholder.
- Create custom pattern files.
- Combine wordlists with multiple patterns.
- Execute pattern-based fuzzing.
- Analyze generated request variations.
- Understand the impact of patterns on request volume.
- Identify useful patterns for controlled assessments.
- Document and verify results.

---

# 2. Understanding Pattern-Based Fuzzing

Traditional fuzzing replaces a placeholder with a wordlist entry.

For example:

```text
FUZZ
```

If the wordlist contains:

```text
admin
test
backup
```

The generated values are:

```text
admin
test
backup
```

Pattern-based fuzzing allows us to transform each word into multiple variations.

Instead of manually creating every possible combination, we define reusable patterns.

## 2.1 A Simple Example

Suppose our wordlist contains:

```text
admin
test
backup
```

Our pattern file contains:

```text
{GOBUSTER}
dev-{GOBUSTER}
{GOBUSTER}-api
```

Gobuster generates:

```text
admin
dev-admin
admin-api

test
dev-test
test-api

backup
dev-backup
backup-api
```

One wordlist entry now produces three variations.

## 2.2 Why Is This Useful?

Pattern-based fuzzing can help with:

- Discovering naming conventions.
- Testing common endpoint prefixes.
- Testing common endpoint suffixes.
- Generating environment-specific names.
- Creating structured candidate values.
- Reducing the need for manually maintained combination wordlists.

## 2.3 Pattern-Based vs Traditional Fuzzing

| Feature | Traditional Fuzzing | Pattern-Based Fuzzing |
|---|---|---|
| Input | Wordlist | Wordlist + pattern file |
| Transformation | Direct substitution | Template-based substitution |
| Variations | Usually one per word | Multiple per word |
| Flexibility | Basic | Higher |
| Request volume | Depends on wordlist | Depends on wordlist and patterns |

---

# 3. Understanding the Pattern File

Gobuster uses the `-p` option to specify a pattern file.

Each line represents one pattern.

The special placeholder is:

```text
{GOBUSTER}
```

Gobuster replaces this placeholder with the current wordlist entry.

## 3.1 Example Pattern File

Create:

```text
patterns.txt
```

Contents:

```text
{GOBUSTER}
dev-{GOBUSTER}
test-{GOBUSTER}
{GOBUSTER}-api
{GOBUSTER}-admin
```

For the word:

```text
portal
```

The generated candidates are:

```text
portal
dev-portal
test-portal
portal-api
portal-admin
```

## 3.2 Multiple Patterns

A pattern file can contain multiple lines.

Example:

```text
api-{GOBUSTER}
v1-{GOBUSTER}
v2-{GOBUSTER}
internal-{GOBUSTER}
{GOBUSTER}-service
```

Each line creates another variation.

## 3.3 Important Behavior

Pattern-based fuzzing is not unlimited recursive generation.

Each pattern is applied to the current wordlist entry.

For example:

```text
dev-{GOBUSTER}
```

With:

```text
portal
```

Produces:

```text
dev-portal
```

It does not automatically produce:

```text
dev-dev-portal
```

unless that transformation is explicitly defined in the pattern file.

---

# 4. Prepare the Local Lab Environment

We will create a local Flask application that recognizes specific generated paths.

Create the directory:

```bash
mkdir -p ~/Gobuster-Lab/Targets/pattern-fuzz-lab
cd ~/Gobuster-Lab/Targets/pattern-fuzz-lab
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
from flask import Flask, jsonify

app = Flask(__name__)

KNOWN_PATHS = {
    "/portal",
    "/dev-portal",
    "/portal-api",
    "/admin",
    "/test-admin",
    "/backup-service"
}


@app.route("/")
def index():
    return jsonify({
        "application": "Pattern Fuzz Lab",
        "status": "running"
    })


@app.route("/<path:requested_path>")
def check_path(requested_path):
    normalized_path = "/" + requested_path

    if normalized_path in KNOWN_PATHS:
        return jsonify({
            "result": "recognized",
            "path": normalized_path
        }), 200

    return jsonify({
        "result": "not_found"
    }), 404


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

# 5. Create Wordlists and Pattern Files

Create the directories:

```bash
mkdir -p ~/Gobuster-Lab/Wordlists/custom
mkdir -p ~/Gobuster-Lab/Patterns
mkdir -p ~/Gobuster-Lab/Results/fuzz
```

## 5.1 Create the Base Wordlist

Create:

```text
base-names.txt
```

Add:

```text
portal
admin
backup
dashboard
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/custom/base-names.txt
```

## 5.2 Create the Pattern File

Create:

```text
endpoint-patterns.txt
```

Add:

```text
{GOBUSTER}
dev-{GOBUSTER}
test-{GOBUSTER}
{GOBUSTER}-api
{GOBUSTER}-admin
{GOBUSTER}-service
```

Save it to:

```text
~/Gobuster-Lab/Patterns/endpoint-patterns.txt
```

## 5.3 Inspect the Files

```bash
cat ~/Gobuster-Lab/Wordlists/custom/base-names.txt
```

```bash
cat ~/Gobuster-Lab/Patterns/endpoint-patterns.txt
```

Count the entries:

```bash
wc -l ~/Gobuster-Lab/Wordlists/custom/base-names.txt
```

```bash
wc -l ~/Gobuster-Lab/Patterns/endpoint-patterns.txt
```

Our current configuration contains:

- 4 base words.
- 6 patterns.

This creates up to 24 generated candidate requests, assuming every word is processed against every pattern.

---

# 6. Manual Pattern Testing

Before running Gobuster, understand the expected combinations.

## 6.1 Test a Base Path

```bash
curl -i http://127.0.0.1:8000/portal
```

Expected status:

```text
200 OK
```

## 6.2 Test a Generated Prefix

```bash
curl -i http://127.0.0.1:8000/dev-portal
```

Expected status:

```text
200 OK
```

## 6.3 Test a Generated Suffix

```bash
curl -i http://127.0.0.1:8000/portal-api
```

Expected status:

```text
200 OK
```

## 6.4 Test an Unknown Candidate

```bash
curl -i http://127.0.0.1:8000/dev-backup
```

Expected status:

```text
404 Not Found
```

Record the responses.

The purpose is to establish which generated candidates are recognized by the application.

---

# 7. Configure Gobuster Pattern-Based Fuzzing

Inspect your installed Gobuster version:

```bash
gobuster version
```

Inspect Fuzz Mode:

```bash
gobuster fuzz --help
```

Inspect the global options:

```bash
gobuster help
```

The pattern option is:

| Option | Purpose |
|---|---|
| `-p` | Specify a file containing replacement patterns |
| `-w` | Specify the base wordlist |
| `-u` | Specify the target URL |
| `-o` | Save results to a file |
| `-t` | Configure concurrent threads |

## 7.1 Execute Pattern-Based Fuzzing

Run:

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/FUZZ \
  -w ~/Gobuster-Lab/Wordlists/custom/base-names.txt \
  -p ~/Gobuster-Lab/Patterns/endpoint-patterns.txt
```

Gobuster processes the wordlist and applies the patterns.

Observe:

- Generated candidate paths.
- HTTP status codes.
- Response lengths.
- Recognized paths.
- Errors.

## 7.2 Save Results

Run:

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/FUZZ \
  -w ~/Gobuster-Lab/Wordlists/custom/base-names.txt \
  -p ~/Gobuster-Lab/Patterns/endpoint-patterns.txt \
  -o ~/Gobuster-Lab/Results/fuzz/pattern-results.txt
```

Inspect the output:

```bash
cat ~/Gobuster-Lab/Results/fuzz/pattern-results.txt
```

## 7.3 Verify Interesting Results

For each interesting result, manually test the path.

Example:

```bash
curl -i http://127.0.0.1:8000/dev-portal
```

Compare the manual response with the Gobuster result.

Do not assume that a candidate is valid simply because it appears in the output.

---

# 8. Analyze Generated Requests

Pattern files allow us to build structured candidate names.

## 8.1 Prefix Patterns

Example:

```text
dev-{GOBUSTER}
test-{GOBUSTER}
internal-{GOBUSTER}
```

For:

```text
portal
```

Generated values:

```text
dev-portal
test-portal
internal-portal
```

These patterns are useful for testing naming conventions.

## 8.2 Suffix Patterns

Example:

```text
{GOBUSTER}-api
{GOBUSTER}-service
{GOBUSTER}-admin
```

For:

```text
portal
```

Generated values:

```text
portal-api
portal-service
portal-admin
```

## 8.3 Environment Patterns

Example:

```text
dev-{GOBUSTER}
staging-{GOBUSTER}
test-{GOBUSTER}
```

These can help test common environment naming conventions within an authorized assessment.

## 8.4 Combined Naming Patterns

Example:

```text
api-{GOBUSTER}
internal-{GOBUSTER}
{GOBUSTER}-v1
{GOBUSTER}-v2
```

These patterns can be useful for endpoint discovery and naming-convention analysis.

## 8.5 Pattern Selection

Avoid creating large pattern files without a clear objective.

A good pattern file should reflect:

- Known application naming conventions.
- The assessment scope.
- Relevant endpoint structures.
- Reasonable candidate variations.

---

# 9. Request Count and Performance

Pattern-based fuzzing can increase the number of requests considerably.

A simple estimate is:

\[
R = W \times P
\]

Where:

- \(R\) = Total generated requests.
- \(W\) = Number of wordlist entries.
- \(P\) = Number of patterns.

Example:

| Wordlist Entries | Patterns | Generated Requests |
|---:|---:|---:|
| 10 | 3 | 30 |
| 100 | 5 | 500 |
| 1,000 | 10 | 10,000 |
| 5,000 | 20 | 100,000 |

The actual number of requests can vary with input processing and errors.

## 9.1 Control Request Volume

Use small wordlists while developing patterns.

For example:

```bash
head -n 10 \
  ~/Gobuster-Lab/Wordlists/custom/base-names.txt
```

For a controlled assessment, consider reducing concurrency:

```bash
-t 5
```

You can also use a delay where supported:

```bash
--delay 200ms
```

Check the installed help output for the exact option syntax.

## 9.2 Avoid Unnecessary Combinations

A large pattern file can generate many irrelevant requests.

Before expanding your wordlist:

1. Identify the naming convention.
2. Create a small pattern file.
3. Test a few candidate words.
4. Review the responses.
5. Expand only when justified.

---

# 10. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| Pattern file not found | Incorrect path | Verify the file location |
| No generated variations | Incorrect placeholder | Use `{GOBUSTER}` |
| Pattern option rejected | Version or mode difference | Inspect `gobuster help` |
| All candidates return 404 | No matching application paths | Check the local target |
| Unexpected results | Application behavior differs | Verify using curl |
| Too many requests | Too many words or patterns | Reduce the input size |
| Connection refused | Flask application stopped | Restart `python app.py` |
| Results are difficult to interpret | Pattern file is too large | Start with fewer patterns |

Useful commands:

```bash
gobuster version
```

```bash
gobuster help
```

```bash
gobuster fuzz --help
```

```bash
ls -l ~/Gobuster-Lab/Patterns/
```

```bash
cat ~/Gobuster-Lab/Patterns/endpoint-patterns.txt
```

---

# 11. Lab Tasks

Complete these tasks independently.

## Task 1 — Understand Pattern-Based Fuzzing

Answer:

1. What is pattern-based fuzzing?
2. What does `{GOBUSTER}` represent?
3. What is the purpose of the `-p` option?
4. How is pattern-based fuzzing different from traditional fuzzing?
5. Why can patterns increase the number of requests?

## Task 2 — Prepare the Environment

Create and run the Flask application.

Verify the homepage and at least three candidate paths manually.

## Task 3 — Create a Wordlist

Create:

```text
base-names.txt
```

Include at least five candidate names.

## Task 4 — Create a Pattern File

Create:

```text
endpoint-patterns.txt
```

Include:

- Two prefix patterns.
- Two suffix patterns.
- One environment pattern.
- One API-related pattern.

## Task 5 — Calculate Request Volume

Use:

```text
Wordlist entries: 5
Patterns: 6
```

Calculate the expected number of generated requests.

Explain how the number changes if you double the wordlist size.

## Task 6 — Execute Gobuster

Run pattern-based fuzzing against the local application.

Save the output.

Record:

- Target URL.
- Wordlist.
- Pattern file.
- Gobuster version.
- Generated request count.
- Interesting results.

## Task 7 — Manual Verification

Select at least three generated paths.

Test them with curl.

Compare the HTTP status codes and response bodies.

## Task 8 — Optimize Your Patterns

Create a second pattern file with fewer patterns.

Run both configurations and compare:

- Request count.
- Execution time.
- Number of interesting results.
- Noise in the output.

Explain which pattern file was more efficient.

## Task 9 — Knowledge Questions

1. What is the difference between a wordlist and a pattern file?
2. How does Gobuster replace `{GOBUSTER}`?
3. Does one wordlist entry always produce only one request?
4. How do prefix and suffix patterns differ?
5. How can environment naming conventions be tested?
6. Why should patterns be based on assessment context?
7. How can excessive pattern combinations affect performance?
8. Why is manual verification important?

---

# 12. Completion Criteria

- [ ] Pattern-based fuzzing understood.
- [ ] `{GOBUSTER}` placeholder understood.
- [ ] Wordlist created.
- [ ] Pattern file created.
- [ ] Prefix patterns tested.
- [ ] Suffix patterns tested.
- [ ] Manual candidate testing completed.
- [ ] Gobuster pattern-based fuzzing completed.
- [ ] Results saved.
- [ ] Request volume calculated.
- [ ] Pattern configurations compared.
- [ ] Interesting results manually verified.
- [ ] Knowledge questions answered.

**Part 04 Status:** Completed

**Next Section:** `Part_05_Cloud_and_TFTP`

**Next Lab:** `22_AWS_S3_Enumeration.md`

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>05 — Practical Labs</em><br><br>
  Generate • Transform • Enumerate • Verify
</p>

