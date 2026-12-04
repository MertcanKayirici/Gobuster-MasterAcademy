

# Gobuster Master Academy

# 06 — Quizzes

# Quiz 04 — Fuzzing

**Labs Covered:** 17–21  
**Difficulty:** Intermediate – Advanced  
**Total Questions:** 25  
**Total Points:** 100  
**Passing Score:** 70

---

## Exam Instructions

- Answer all 25 questions.
- Each question is worth 4 points.
- Select the most accurate answer for multiple-choice questions.
- Explain your reasoning in scenario-based questions.
- Perform practical exercises only against your local training applications or explicitly authorized targets.
- Check `gobuster fuzz --help` before relying on version-specific options.

### Scoring

| Score | Result |
|---|---|
| 90–100 | Excellent |
| 80–89 | Very Good |
| 70–79 | Passed |
| 0–69 | Needs Improvement |

---

# Section 1 — Basic URL Fuzzing

**Questions 1–5 | 20 Points**

### Question 1

What is the primary purpose of Gobuster Fuzz Mode?

A. Scan TCP ports  
B. Replace a placeholder with candidate values and analyze responses  
C. Modify DNS records  
D. Encrypt HTTP requests

### Question 2

What does the `FUZZ` keyword represent in a fuzzing URL?

A. A fixed directory name  
B. A response status code  
C. A placeholder that Gobuster replaces with wordlist entries  
D. A DNS resolver

### Question 3

Given the URL:

```text
http://127.0.0.1:8000/api/FUZZ
```

And this wordlist:

```text
users
products
reports
```

Which URL will Gobuster generate for the second entry?

A. `http://127.0.0.1:8000/FUZZ/products`  
B. `http://127.0.0.1:8000/api/products`  
C. `http://127.0.0.1:8000/products/api`  
D. `http://127.0.0.1:8000/api/FUZZ/products`

### Question 4

Which command performs basic URL fuzzing against the local training application?

A.

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/FUZZ \
  -w words.txt
```

B.

```bash
gobuster dns \
  -u http://127.0.0.1:8000/FUZZ
```

C.

```bash
gobuster dir \
  -d 127.0.0.1 \
  -w words.txt
```

D.

```bash
gobuster fuzz \
  -d 127.0.0.1 \
  -w words.txt
```

### Question 5

Why should you manually compare an interesting fuzzing result with an invalid-path response?

A. To change the server's configuration  
B. To identify whether the candidate response differs meaningfully from the application's default behavior  
C. To increase the number of wordlist entries  
D. To disable HTTP status codes

---

# Section 2 — Parameter Fuzzing

**Questions 6–10 | 20 Points**

### Question 6

Consider this URL:

```text
http://127.0.0.1:8000/search?FUZZ=test
```

What is being tested?

A. HTTP response headers  
B. Parameter names  
C. POST body values  
D. DNS subdomains

### Question 7

Consider this URL:

```text
http://127.0.0.1:8000/profile?id=FUZZ
```

What is being tested?

A. Parameter values  
B. Parameter names  
C. HTTP methods  
D. Host headers

### Question 8

Which command performs parameter name fuzzing?

A.

```bash
gobuster fuzz \
  -u 'http://127.0.0.1:8000/search?FUZZ=test' \
  -w parameter-names.txt
```

B.

```bash
gobuster fuzz \
  -u 'http://127.0.0.1:8000/search?id=FUZZ' \
  -w parameter-names.txt
```

C.

```bash
gobuster dns \
  -d academy.test \
  -w parameter-names.txt
```

D.

```bash
gobuster dir \
  -u http://127.0.0.1:8000/search \
  -w parameter-names.txt
```

### Question 9

A recognized parameter and an unknown parameter both return HTTP 200.

What should you do?

A. Assume both parameters are valid.  
B. Stop the assessment.  
C. Compare response bodies and other characteristics, then manually verify the candidate.  
D. Assume the server is vulnerable.

### Question 10

You are testing the `debug` parameter with these values:

```text
true
false
1
0
```

Which URL template is appropriate?

A. `http://127.0.0.1:8000/debug?FUZZ=true`  
B. `http://127.0.0.1:8000/debug?debug=FUZZ`  
C. `http://127.0.0.1:8000/FUZZ?debug`  
D. `http://127.0.0.1:8000/FUZZ/debug`

---

# Section 3 — Header Fuzzing

**Questions 11–15 | 20 Points**

### Question 11

What is HTTP header fuzzing?

A. Testing candidate values or names in HTTP request headers  
B. Discovering DNS records  
C. Scanning server ports  
D. Replacing directory names in a filesystem

### Question 12

Which Gobuster option is used in the labs to provide a custom HTTP header?

A. `-B`  
B. `-H`  
C. `-r`  
D. `-x`

### Question 13

Which command performs User-Agent value fuzzing?

A.

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/header-check \
  -w user-agents.txt \
  -H "User-Agent: FUZZ"
```

B.

```bash
gobuster dns \
  -d academy.test \
  -H "User-Agent: FUZZ"
```

C.

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/FUZZ \
  -w user-agents.txt
```

D.

```bash
gobuster dir \
  -u http://127.0.0.1:8000/header-check \
  -w user-agents.txt
```

### Question 14

Which set contains only HTTP request headers used in the header fuzzing lab?

A. `User-Agent`, `Referer`, `Origin`  
B. `Content-Length`, `Status-Code`, `DNS-Resolver`  
C. `A-Record`, `CNAME`, `MX`  
D. `Directory`, `Extension`, `Wordlist`

### Question 15

A custom User-Agent produces a different response from the default User-Agent.

What is the best next step?

A. Immediately report a critical vulnerability.  
B. Repeat the test and manually compare the candidate response with a baseline and an unknown value.  
C. Assume the server is compromised.  
D. Ignore the response body.

---

# Section 4 — POST Body Fuzzing

**Questions 16–20 | 20 Points**

### Question 16

Where is POST request data commonly transmitted?

A. DNS record  
B. HTTP request body  
C. URL hostname only  
D. TCP port number

### Question 17

Which Gobuster Fuzz option is used in the labs to specify the HTTP method?

A. `-m`  
B. `-x`  
C. `-r`  
D. `-p`

### Question 18

Which option specifies the request body in the POST fuzzing examples?

A. `-H`  
B. `-B`  
C. `-w`  
D. `-t`

### Question 19

Which command correctly performs form-encoded POST body fuzzing?

A.

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/form-check \
  -m POST \
  -B 'department=FUZZ' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -w department-values.txt
```

B.

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/form-check \
  -m GET \
  -B 'department=FUZZ' \
  -w department-values.txt
```

C.

```bash
gobuster dns \
  -d academy.test \
  -B 'department=FUZZ'
```

D.

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/form-check \
  -H 'Content-Type: application/json' \
  -w department-values.txt
```

### Question 20

Which statement about JSON POST body fuzzing is correct?

A. JSON requests never require a Content-Type header.  
B. The request body must remain valid JSON after replacing the `FUZZ` placeholder.  
C. JSON data must always be sent using GET.  
D. Gobuster automatically converts every request body into JSON.

---

# Section 5 — Pattern-Based Fuzzing

**Questions 21–25 | 20 Points**

### Question 21

What is the special placeholder used in Gobuster pattern files?

A. `FUZZ`  
B. `{WORD}`  
C. `{GOBUSTER}`  
D. `{{PATTERN}}`

### Question 22

Which option specifies a pattern file in the pattern-based fuzzing lab?

A. `-p`  
B. `-r`  
C. `-m`  
D. `-B`

### Question 23

A base wordlist contains:

```text
portal
admin
```

A pattern file contains:

```text
{GOBUSTER}
dev-{GOBUSTER}
{GOBUSTER}-api
```

How many candidate variations are generated?

A. 2  
B. 3  
C. 5  
D. 6

### Question 24

Your base wordlist contains 20 entries, and your pattern file contains 5 patterns.

Assuming every pattern is applied to every wordlist entry, how many candidate requests are generated?

A. 25  
B. 100  
C. 20  
D. 5

### Question 25 — Final Scenario

You are testing the local training application with the following setup:

**Base wordlist:**

```text
portal
backup
```

**Pattern file:**

```text
{GOBUSTER}
dev-{GOBUSTER}
{GOBUSTER}-api
```

**Observed responses:**

| Candidate | HTTP Status | Response Length |
|---|---:|---:|
| `/portal` | 200 | 120 |
| `/dev-portal` | 200 | 260 |
| `/portal-api` | 404 | 85 |
| `/backup` | 200 | 120 |
| `/dev-backup` | 200 | 260 |
| `/backup-api` | 404 | 85 |

Answer all parts:

1. How many candidate requests are generated?
2. Which candidates have a response different in length from the `/portal` baseline?
3. Why is response length alone insufficient to confirm that `/dev-portal` and `/dev-backup` are meaningful resources?
4. What manual tests would you perform before documenting these results?
5. How would you reduce unnecessary request volume if the wordlist and pattern file became much larger?

---

# Practical Challenge — Multi-Vector Fuzzing Assessment

**Included in Question 25's practical evaluation.**

Complete this challenge using the five local training applications from Labs 17–21.

## Task A — Basic URL Fuzzing

1. Start the URL fuzzing Flask application.
2. Inspect `gobuster fuzz --help`.
3. Create a custom wordlist.
4. Test the homepage and at least one known endpoint manually.
5. Perform basic URL fuzzing.
6. Save the results.
7. Compare interesting results against an invalid-path baseline.

## Task B — Parameter Fuzzing

1. Start the parameter fuzzing application.
2. Test `/search` manually.
3. Create a parameter-name wordlist.
4. Perform parameter name fuzzing.
5. Create a parameter-value wordlist.
6. Perform parameter value fuzzing against `/profile?id=FUZZ`.
7. Compare recognized and unknown parameter responses.

## Task C — Header Fuzzing

1. Start the header fuzzing application.
2. Test the default request.
3. Create User-Agent, Referer, and Origin wordlists.
4. Perform User-Agent value fuzzing.
5. Perform Referer and Origin fuzzing.
6. Compare candidate responses with baseline responses.
7. Repeat interesting tests manually.

## Task D — POST Body Fuzzing

1. Start the POST body fuzzing application.
2. Test the form endpoint manually.
3. Create a department-value wordlist.
4. Perform form-encoded POST body fuzzing.
5. Create a role-value wordlist.
6. Perform JSON POST body fuzzing.
7. Verify interesting values manually.
8. Compare form and JSON response behavior.

## Task E — Pattern-Based Fuzzing

1. Start the pattern fuzzing application.
2. Create a base wordlist.
3. Create a pattern file using `{GOBUSTER}`.
4. Calculate the expected candidate count.
5. Execute pattern-based fuzzing.
6. Save the results.
7. Manually verify interesting generated paths.
8. Optimize the pattern file to avoid unnecessary combinations.

## Task F — Final Assessment Report

Create a report containing:

- Assessment scope
- Gobuster version
- Local application details
- URL fuzzing results
- Parameter fuzzing results
- Header fuzzing results
- POST body fuzzing results
- Pattern-based fuzzing results
- Response comparisons
- False-positive analysis
- Manually verified findings
- Request-volume calculations
- Limitations and conclusion

### Practical Evaluation Rubric

| Evaluation Area | Points |
|---|---:|
| Basic URL fuzzing | 15 |
| Parameter fuzzing | 15 |
| Header fuzzing | 15 |
| POST body fuzzing | 20 |
| Pattern-based fuzzing | 20 |
| Final report and evidence quality | 15 |
| **Total** | **100** |

---

# Completion Checklist

- [ ] I understand the `FUZZ` placeholder.
- [ ] I can perform basic URL fuzzing.
- [ ] I can distinguish parameter name and value fuzzing.
- [ ] I can fuzz HTTP request headers.
- [ ] I understand POST request bodies.
- [ ] I can perform form-encoded POST body fuzzing.
- [ ] I can perform JSON body fuzzing.
- [ ] I understand the `{GOBUSTER}` placeholder.
- [ ] I can create and use pattern files.
- [ ] I can calculate generated request volume.
- [ ] I can compare responses and investigate false positives.
- [ ] I can manually verify interesting results.
- [ ] I can document a multi-vector fuzzing assessment.

**End of Quiz 04 — Fuzzing**

