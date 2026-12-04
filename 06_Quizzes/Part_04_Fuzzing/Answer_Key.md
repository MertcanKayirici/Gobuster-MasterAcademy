

# Gobuster Master Academy

# 06 — Quizzes

# Answer Key — Quiz 04: Fuzzing

**Labs Covered:** 17–21  
**Total Questions:** 25  
**Total Points:** 100  
**Correct Answer:** 4 Points Each

---

# Section 1 — Basic URL Fuzzing

### Question 1

**Correct Answer: B — Replace a placeholder with candidate values and analyze responses.**

Gobuster Fuzz Mode substitutes wordlist entries into a specified location and sends the resulting requests.

### Question 2

**Correct Answer: C — A placeholder that Gobuster replaces with wordlist entries.**

`FUZZ` identifies the position where each wordlist entry will be inserted.

### Question 3

**Correct Answer: B — `http://127.0.0.1:8000/api/products`**

The placeholder is located after `/api/`. The second wordlist entry is `products`.

### Question 4

**Correct Answer: A**

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/FUZZ \
  -w words.txt
```

The command selects Fuzz Mode, specifies a URL containing `FUZZ`, and supplies a wordlist.

### Question 5

**Correct Answer: B — Identify whether the candidate response differs meaningfully from default behavior.**

Applications may return similar responses for valid and invalid paths. Baseline comparison helps identify potential false positives.

---

# Section 2 — Parameter Fuzzing

### Question 6

**Correct Answer: B — Parameter names**

In `?FUZZ=test`, Gobuster replaces the parameter name while keeping the value `test` fixed.

### Question 7

**Correct Answer: A — Parameter values**

In `?id=FUZZ`, the parameter name remains `id`, while Gobuster replaces its value.

### Question 8

**Correct Answer: A**

```bash
gobuster fuzz \
  -u 'http://127.0.0.1:8000/search?FUZZ=test' \
  -w parameter-names.txt
```

This tests candidate parameter names against the `/search` endpoint.

### Question 9

**Correct Answer: C — Compare response bodies and other characteristics, then manually verify.**

HTTP 200 does not necessarily indicate that a parameter was recognized. Compare response content, length, headers, and application behavior.

### Question 10

**Correct Answer: B — `http://127.0.0.1:8000/debug?debug=FUZZ`**

The parameter name is fixed, and the wordlist supplies candidate values such as `true`, `false`, `1`, and `0`.

---

# Section 3 — Header Fuzzing

### Question 11

**Correct Answer: A — Testing candidate values or names in HTTP request headers.**

Header fuzzing investigates how an application responds to different request header inputs.

### Question 12

**Correct Answer: B — `-H`**

The labs use `-H` to supply custom HTTP headers.

### Question 13

**Correct Answer: A**

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/header-check \
  -w user-agents.txt \
  -H "User-Agent: FUZZ"
```

The wordlist entries replace `FUZZ` in the User-Agent header.

### Question 14

**Correct Answer: A — User-Agent, Referer, Origin**

These are the three request headers investigated in the header fuzzing lab.

### Question 15

**Correct Answer: B — Repeat the test and compare against baseline and unknown values.**

A response difference is an observation, not proof of a vulnerability. Repeatability and manual verification improve confidence.

---

# Section 4 — POST Body Fuzzing

### Question 16

**Correct Answer: B — HTTP request body**

POST requests commonly carry submitted form data or JSON in the request body.

### Question 17

**Correct Answer: A — `-m`**

The lab uses `-m POST` to select the HTTP method.

### Question 18

**Correct Answer: B — `-B`**

The lab uses `-B` to specify the request body template.

### Question 19

**Correct Answer: A**

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/form-check \
  -m POST \
  -B 'department=FUZZ' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -w department-values.txt
```

The command:

- Selects POST.
- Supplies a form-encoded body.
- Replaces the department value.
- Sets the appropriate Content-Type.
- Reads candidate values from the wordlist.

### Question 20

**Correct Answer: B — The request body must remain valid JSON after replacement.**

For example:

```json
{"role":"FUZZ"}
```

If `FUZZ` is replaced with `student`, the result is:

```json
{"role":"student"}
```

The resulting body must preserve valid JSON syntax.

---

# Section 5 — Pattern-Based Fuzzing

### Question 21

**Correct Answer: C — `{GOBUSTER}`**

Pattern files use `{GOBUSTER}` as the placeholder for the current wordlist entry.

### Question 22

**Correct Answer: A — `-p`**

The `-p` option specifies the pattern file in the lab examples.

### Question 23

**Correct Answer: D — 6**

There are two wordlist entries and three patterns:

\[
2 \times 3 = 6
\]

Generated candidates:

```text
portal
dev-portal
portal-api

admin
dev-admin
admin-api
```

### Question 24

**Correct Answer: B — 100**

\[
20 \times 5 = 100
\]

Twenty base words combined with five patterns produce 100 candidate variations, assuming every pattern applies successfully to every entry.

### Question 25 — Final Scenario

**Expected analysis:**

**1. Number of generated candidate requests**

There are two base words and three patterns:

\[
2 \times 3 = 6
\]

**2. Candidates with a different response length from `/portal`**

The `/portal` response length is 120.

Different-length candidates:

- `/dev-portal` — 260
- `/portal-api` — 85
- `/dev-backup` — 260
- `/backup-api` — 85

**3. Why response length is insufficient**

Response length alone does not establish that a resource is meaningful.

Different lengths may result from:

- Generic error pages.
- Dynamic response content.
- Redirect behavior.
- Different application templates.
- Default server responses.

The response body, status, headers, and application behavior should also be inspected.

**4. Manual verification**

A strong answer should include:

- Request `/dev-portal` manually.
- Request `/dev-backup` manually.
- Compare both against an invalid-path baseline.
- Inspect HTTP status and response body.
- Check redirects and relevant headers.
- Repeat requests to establish consistent behavior.
- Document which results are verified and which remain inconclusive.

**5. Reducing unnecessary request volume**

- Remove irrelevant base words.
- Remove redundant patterns.
- Use only patterns justified by the assessment objective.
- Test a smaller sample first.
- Calculate expected combinations before running the scan.

---

# Practical Challenge — Evaluation Guidance

The practical challenge is assessed separately from the 25-question score.

## Task A — Basic URL Fuzzing

A successful submission should demonstrate:

- A running local Flask application.
- A custom URL wordlist.
- Manual testing of known and unknown endpoints.
- Correct `FUZZ` placement.
- A saved Gobuster result.
- Comparison against an invalid-path baseline.

Example:

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/FUZZ \
  -w ~/Gobuster-Lab/Wordlists/custom/url-fuzz.txt \
  -t 5 \
  -o ~/Gobuster-Lab/Results/fuzz/basic-url-fuzz.txt
```

## Task B — Parameter Fuzzing

A successful submission should demonstrate both approaches.

Parameter name:

```bash
gobuster fuzz \
  -u 'http://127.0.0.1:8000/search?FUZZ=test' \
  -w ~/Gobuster-Lab/Wordlists/custom/parameter-names.txt
```

Parameter value:

```bash
gobuster fuzz \
  -u 'http://127.0.0.1:8000/profile?id=FUZZ' \
  -w ~/Gobuster-Lab/Wordlists/custom/parameter-values.txt
```

The student should explain which part of the query string changes in each test.

## Task C — Header Fuzzing

A successful submission should demonstrate User-Agent, Referer, and Origin fuzzing.

Example:

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/header-check \
  -w ~/Gobuster-Lab/Wordlists/custom/user-agents.txt \
  -H "User-Agent: FUZZ"
```

The student should manually verify candidate values and explain response differences.

## Task D — POST Body Fuzzing

Form-encoded example:

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/form-check \
  -m POST \
  -B 'department=FUZZ' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -w ~/Gobuster-Lab/Wordlists/custom/department-values.txt
```

JSON example:

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/api/profile \
  -m POST \
  -B '{"role":"FUZZ"}' \
  -H 'Content-Type: application/json' \
  -w ~/Gobuster-Lab/Wordlists/custom/role-values.txt
```

The student should demonstrate that the request body remains valid and explain the difference between the two content types.

## Task E — Pattern-Based Fuzzing

Example pattern file:

```text
{GOBUSTER}
dev-{GOBUSTER}
test-{GOBUSTER}
{GOBUSTER}-api
{GOBUSTER}-admin
```

Example execution:

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/FUZZ \
  -w ~/Gobuster-Lab/Wordlists/custom/base-names.txt \
  -p ~/Gobuster-Lab/Patterns/endpoint-patterns.txt \
  -o ~/Gobuster-Lab/Results/fuzz/pattern-results.txt
```

The student should calculate the expected candidate count and manually verify selected results.

---

# Final Score Sheet

| Section | Questions | Maximum Points |
|---|---:|---:|
| Basic URL Fuzzing | 1–5 | 20 |
| Parameter Fuzzing | 6–10 | 20 |
| Header Fuzzing | 11–15 | 20 |
| POST Body Fuzzing | 16–20 | 20 |
| Pattern-Based Fuzzing | 21–25 | 20 |
| **Total** | **25** | **100** |

## Performance Levels

| Score | Assessment |
|---|---|
| 90–100 | Excellent |
| 80–89 | Very Good |
| 70–79 | Passed |
| 0–69 | Needs Improvement |

---

# Learning Outcome

After completing Labs 17–21 and this quiz, you should be able to:

- Use Gobuster Fuzz Mode for URL discovery.
- Test parameter names and values independently.
- Investigate HTTP request header behavior.
- Fuzz form-encoded and JSON POST bodies.
- Create and apply pattern files.
- Calculate generated request volume.
- Analyze response differences.
- Identify potential false positives.
- Verify interesting results manually.
- Produce a structured fuzzing assessment report.

**Remember:** A different response is a clue, not a conclusion. Understand what changed, establish a baseline, and verify the result.

**End of Answer Key — Quiz 04**

