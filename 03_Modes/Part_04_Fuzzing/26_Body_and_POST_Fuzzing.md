

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 26 — HTTP Body and POST Fuzzing

---

## Course Information

**Course Number:** 26

**Module:** Part 04 — Fuzzing  
**Difficulty:** Intermediate  
**Estimated Reading Time:** 45–50 minutes  
**Prerequisites:** Fuzz Mode Introduction, FUZZ Keyword, URL Fuzzing, Header Fuzzing, HTTP Fundamentals  
**Tool:** Gobuster  
**Category:** HTTP Request Body Fuzzing

---

# Table of Contents

1. Introduction to Body Fuzzing
2. Understanding HTTP Request Bodies
3. GET vs POST Requests
4. Gobuster Body Fuzzing
5. Understanding the `-B` Option
6. Form-Based POST Fuzzing
7. JSON Body Fuzzing
8. URL-Encoded Form Data
9. Testing Multiple Parameters
10. Content-Type and Request Formatting
11. Authentication and POST Requests
12. Response Analysis
13. Filtering and False Positives
14. Wordlist Preparation
15. Practical Examples
16. Common Mistakes
17. Troubleshooting
18. Professional POST Fuzzing Workflow
19. Practical Exercises
20. Knowledge Check
21. Summary
22. Final Key Takeaways
23. What's Next?

---

# 1. Introduction to Body Fuzzing

HTTP request body fuzzing is a technique used to test how a web application processes different input values inside an HTTP request body.

Unlike URL fuzzing, which replaces values in the URL, body fuzzing replaces values inside the data sent with an HTTP request.

For example, consider this request:

```http
POST /login HTTP/1.1
Host: example.test
Content-Type: application/x-www-form-urlencoded

username=admin&password=FUZZ
```

Gobuster replaces `FUZZ` with each entry from the wordlist.

Example substitutions:

```text
username=admin&password=test123
username=admin&password=password
username=admin&password=admin123
```

This allows you to observe how the application responds to different request-body values.

## 1.1 Learning Objectives

By the end of this lesson, you should be able to:

- Explain HTTP request bodies.
- Understand GET and POST differences.
- Configure Gobuster Body Fuzzing.
- Use the `-B` option.
- Fuzz form-based request bodies.
- Fuzz JSON request bodies.
- Configure Content-Type headers.
- Understand URL-encoded form data.
- Analyze POST responses.
- Identify false positives.
- Build a controlled POST fuzzing workflow.

---

# 2. Understanding HTTP Request Bodies

An HTTP request body contains data sent from a client to a server.

It is commonly used when submitting:

- Login forms.
- Registration forms.
- Search forms.
- API requests.
- Profile updates.
- Application data.
- File upload requests.

Example:

```http
POST /api/users HTTP/1.1
Host: example.test
Content-Type: application/json

{
    "username": "alice",
    "email": "alice@example.test"
}
```

The request body contains the JSON data.

## 2.1 Request Structure

A simplified HTTP request contains:

```text
Request Line
Headers

Blank Line

Request Body
```

Example:

```http
POST /api/login HTTP/1.1
Host: example.test
Content-Type: application/json
Content-Length: 42

{"username":"admin","password":"test"}
```

The request line identifies the method and resource.

The headers provide metadata.

The body contains the submitted data.

## 2.2 Common Request Body Formats

| Format | Example Content-Type | Typical Usage |
|---|---|---|
| URL-encoded | `application/x-www-form-urlencoded` | HTML forms |
| JSON | `application/json` | REST APIs |
| XML | `application/xml` | XML-based APIs |
| Plain text | `text/plain` | Custom applications |
| Multipart | `multipart/form-data` | File uploads and forms |

Gobuster can substitute the `FUZZ` keyword in the request body. The body format must still be valid for the application being tested.

---

# 3. GET vs POST Requests

GET and POST are HTTP methods with different typical purposes.

## 3.1 GET Request

GET requests commonly retrieve resources.

Example:

```http
GET /products?id=10 HTTP/1.1
Host: example.test
```

The input is included in the URL query string.

Gobuster example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/products?id=FUZZ" \
  -w ids.txt
```

## 3.2 POST Request

POST requests commonly submit data for processing.

Example:

```http
POST /products/search HTTP/1.1
Host: example.test
Content-Type: application/x-www-form-urlencoded

category=electronics
```

Gobuster example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/products/search" \
  -m POST \
  -B "category=FUZZ" \
  -w categories.txt
```

## 3.3 Comparison

| Feature | GET | POST |
|---|---|---|
| Common purpose | Retrieve data | Submit data |
| Typical input location | URL | Request body |
| Request body | Usually absent | Commonly present |
| Gobuster input location | `-u` | `-B` |
| Method configuration | Default | `-m POST` |

Remember: HTTP method semantics are defined by the protocol. GET can technically have a body, but it is not generally used for that purpose.

---

# 4. Gobuster Body Fuzzing

Gobuster Fuzz Mode supports replacing `FUZZ` in the request body.

A basic POST fuzzing command:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/login" \
  -m POST \
  -B "username=admin&password=FUZZ" \
  -w passwords.txt
```

Let's break it down.

| Option | Purpose |
|---|---|
| `fuzz` | Selects Fuzz Mode |
| `-u` | Specifies the target URL |
| `-m POST` | Sets the HTTP method |
| `-B` | Specifies the request body |
| `-w` | Specifies the wordlist |

The important distinction is that `-B` configures the request body.

## 4.1 Basic Substitution

Request body:

```text
username=admin&password=FUZZ
```

Wordlist:

```text
test123
password
admin123
welcome
```

Generated bodies:

```text
username=admin&password=test123
```

```text
username=admin&password=password
```

```text
username=admin&password=admin123
```

Each wordlist entry produces a substituted request.

---

# 5. Understanding the `-B` Option

The `-B` option specifies the request body in Gobuster Fuzz Mode.

Example:

```bash
-B "username=admin&password=FUZZ"
```

The body is provided as a string.

Gobuster substitutes the keyword with the current wordlist entry.

## 5.1 Incorrect Option Usage

Do not confuse the request-body option with other command-line options.

For current Gobuster 3.8.x syntax:

```bash
-B "username=admin&password=FUZZ"
```

is the request-body configuration.

Always verify the installed version:

```bash
gobuster fuzz --help
```

## 5.2 Basic Command Template

```bash
gobuster fuzz \
  -u "TARGET_URL" \
  -m POST \
  -B "PARAMETER=FUZZ" \
  -w WORDLIST
```

This is the fundamental structure for body fuzzing.

---

# 6. Form-Based POST Fuzzing

Traditional HTML forms often submit URL-encoded data.

Example form:

```html
<form method="POST" action="/login">
    <input name="username">
    <input name="password">
    <button type="submit">Login</button>
</form>
```

A submitted request may look like:

```http
POST /login HTTP/1.1
Content-Type: application/x-www-form-urlencoded

username=admin&password=test123
```

## 6.1 Fuzzing a Form Parameter

Command:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/login" \
  -m POST \
  -B "username=admin&password=FUZZ" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -w test-values.txt
```

The `Content-Type` header tells the application how to interpret the submitted data.

## 6.2 Fuzzing a Different Parameter

You can place `FUZZ` in another parameter.

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/search" \
  -m POST \
  -B "category=FUZZ&sort=ascending" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -w categories.txt
```

Here:

- `category` changes.
- `sort` remains constant.

## 6.3 Understanding the Result

Suppose the wordlist contains:

```text
books
electronics
clothing
furniture
```

The application receives one request for each substituted value.

The objective is to observe whether the application processes those values differently.

---

# 7. JSON Body Fuzzing

Modern APIs frequently accept JSON request bodies.

Example:

```json
{
    "username": "admin",
    "password": "test123"
}
```

The corresponding Content-Type is usually:

```http
Content-Type: application/json
```

## 7.1 Fuzzing a JSON Value

Command:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/login" \
  -m POST \
  -H "Content-Type: application/json" \
  -B '{"username":"admin","password":"FUZZ"}' \
  -w test-values.txt
```

The `FUZZ` keyword is inside the JSON password value.

## 7.2 Example Substitution

Original body:

```json
{
    "username": "admin",
    "password": "FUZZ"
}
```

Substituted body:

```json
{
    "username": "admin",
    "password": "test123"
}
```

Another substitution:

```json
{
    "username": "admin",
    "password": "welcome"
}
```

## 7.3 Fuzzing Other JSON Fields

You can also place `FUZZ` in another field.

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/search" \
  -m POST \
  -H "Content-Type: application/json" \
  -B '{"category":"FUZZ","active":true}' \
  -w categories.txt
```

This changes the `category` value.

## 7.4 JSON Formatting Matters

Incorrect JSON:

```json
{
    "username": "admin",
    "password": FUZZ
}
```

The substituted value may not produce valid JSON if it is intended to be a string.

Correct structure:

```json
{
    "username": "admin",
    "password": "FUZZ"
}
```

The placeholder is inside quotation marks so ordinary text substitutions remain JSON strings.

---

# 8. URL-Encoded Form Data

URL-encoded form data uses key-value pairs.

Example:

```text
username=admin&password=test123
```

The `&` character separates parameters.

The `=` character separates a parameter name from its value.

## 8.1 Common Encoded Characters

| Character | Encoded Form |
|---|---|
| Space | `%20` or `+` in form encoding |
| `&` | `%26` |
| `=` | `%3D` |
| `+` | `%2B` |
| `/` | `%2F` |

## 8.2 Why Encoding Matters

A value containing reserved characters may change how the server interprets the request.

For example:

```text
name=Alice%20Smith
```

represents a value containing a space.

Do not assume that every wordlist entry is automatically encoded in the way your application expects.

Inspect the actual request and verify how the server receives the value.

---

# 9. Testing Multiple Parameters

A request body can contain multiple parameters.

Example:

```text
username=admin&role=user&status=active
```

You can place `FUZZ` in one field while keeping the others constant.

## 9.1 One Fuzzed Parameter

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/users" \
  -m POST \
  -B "username=FUZZ&role=user&status=active" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -w usernames.txt
```

Only `username` changes.

## 9.2 Repeated FUZZ Keywords

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/test" \
  -m POST \
  -B "first=FUZZ&second=FUZZ" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -w values.txt
```

Both occurrences receive the same current wordlist entry.

For example:

```text
first=alpha&second=alpha
```

This does not create two independent fuzzing streams.

## 9.3 Independent Parameters

If you need to test two parameters independently, run separate fuzzing operations.

For example:

First operation:

```text
username=FUZZ&role=user
```

Second operation:

```text
username=admin&role=FUZZ
```

This gives you better control over the test and makes the results easier to interpret.

---

# 10. Content-Type and Request Formatting

The `Content-Type` header identifies the media type of the request body.

A correct Content-Type is important because the server needs to understand the submitted data.

## 10.1 URL-Encoded Form

```http
Content-Type: application/x-www-form-urlencoded
```

Gobuster:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/form" \
  -m POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -B "name=FUZZ" \
  -w names.txt
```

## 10.2 JSON

```http
Content-Type: application/json
```

Gobuster:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/" \
  -m POST \
  -H "Content-Type: application/json" \
  -B '{"name":"FUZZ"}' \
  -w names.txt
```

## 10.3 XML

```http
Content-Type: application/xml
```

Example body:

```xml
<user>
    <name>FUZZ</name>
</user>
```

Gobuster:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/xml" \
  -m POST \
  -H "Content-Type: application/xml" \
  -B '<user><name>FUZZ</name></user>' \
  -w names.txt
```

The application must support the corresponding format.

## 10.4 Important Rule

Do not select a Content-Type randomly.

First identify the format expected by the endpoint.

---

# 11. Authentication and POST Requests

POST endpoints may require authentication.

For example, an API may require a Bearer token.

Example request:

```http
POST /api/profile HTTP/1.1
Authorization: Bearer example-token
Content-Type: application/json

{"displayName":"Alice"}
```

Gobuster configuration:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/profile" \
  -m POST \
  -H "Authorization: Bearer TEST_TOKEN" \
  -H "Content-Type: application/json" \
  -B '{"displayName":"FUZZ"}' \
  -w display-names.txt
```

## 11.1 Basic Authentication

Gobuster also provides Basic Authentication options:

- `-U` — Username.
- `-P` — Password.

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/profile" \
  -m POST \
  -U testuser \
  -P testpassword \
  -H "Content-Type: application/json" \
  -B '{"displayName":"FUZZ"}' \
  -w display-names.txt
```

Use synthetic credentials in a controlled lab.

## 11.2 Important Considerations

- Authentication may be required before the endpoint processes the body.
- Invalid authentication can make every test appear identical.
- Session cookies may be necessary.
- CSRF protections may affect form submissions.
- Some applications require additional headers or tokens.

Always establish a valid baseline request before starting a larger fuzzing operation.

---

# 12. Response Analysis

A successful fuzzing operation does not automatically mean that an interesting input has been discovered.

You must analyze the responses.

## 12.1 HTTP Status Codes

Example:

| Input | Status Code |
|---|---:|
| alpha | 400 |
| beta | 400 |
| gamma | 200 |
| delta | 400 |

The `gamma` result is different and deserves further investigation.

However, a status code alone does not establish why the response changed.

## 12.2 Response Length

Example:

| Input | Status | Length |
|---|---:|---:|
| alpha | 400 | 350 |
| beta | 400 | 350 |
| gamma | 200 | 820 |
| delta | 400 | 350 |

The response length can help identify behavior changes.

## 12.3 Response Body

Inspect the body for:

- Validation messages.
- Error messages.
- Application-specific responses.
- Redirect instructions.
- JSON status fields.
- Different page content.

## 12.4 Response Headers

Check:

- `Content-Type`
- `Location`
- `Set-Cookie`
- `Cache-Control`
- Application-specific response headers

## 12.5 Manual Validation

Use `curl` to reproduce an interesting request.

Example:

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"gamma"}' \
  "http://127.0.0.1:8080/api/login"
```

Compare the response with a normal test value.

Manual validation helps determine whether the result is reproducible.

---

# 13. Filtering and False Positives

Applications often return the same response for invalid inputs.

Gobuster supports response filtering to reduce repetitive output.

## 13.1 Excluding Status Codes

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/login" \
  -m POST \
  -B '{"username":"admin","password":"FUZZ"}' \
  -H "Content-Type: application/json" \
  -w test-values.txt \
  -b 400
```

This excludes HTTP 400 responses.

## 13.2 Excluding Response Lengths

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/login" \
  -m POST \
  -B '{"username":"admin","password":"FUZZ"}' \
  -H "Content-Type: application/json" \
  -w test-values.txt \
  --exclude-length 350
```

This excludes responses with the specified content length.

## 13.3 Why Filtering Can Be Dangerous

Suppose most invalid requests return HTTP 400, but one unusual error also returns HTTP 400.

Excluding all HTTP 400 responses could hide that behavior.

Filtering should be based on an established baseline.

## 13.4 Baseline Testing

Before fuzzing:

```bash
curl -i \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"invalid"}' \
  "http://127.0.0.1:8080/api/login"
```

Record:

- Status code.
- Response length.
- Response headers.
- Response body.

Use this response as a comparison point.

---

# 14. Wordlist Preparation

The wordlist should match the parameter being tested.

## 14.1 Generic Test Values

```text
alpha
beta
gamma
delta
```

## 14.2 Username Values

```text
admin
operator
developer
testuser
```

## 14.3 Application Categories

```text
books
electronics
clothing
furniture
```

## 14.4 Display Names

```text
Alice
Bob
Charlie
Developer
```

## 14.5 Controlled Test Values

```text
test123
example-value
sample-input
demo-data
```

## 14.6 Wordlist Quality

A good wordlist should be:

- Relevant to the parameter.
- Free of unnecessary duplicates.
- Properly formatted.
- Small enough for controlled testing.
- Built around a specific objective.

Avoid using large, unrelated wordlists when a small targeted list is sufficient.

---

# 15. Practical Examples

All examples use illustrative local targets. Run them only against systems you own or are explicitly authorized to test.

## Example 1 — Basic URL-Encoded POST Fuzzing

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/search" \
  -m POST \
  -B "category=FUZZ" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -w categories.txt
```

**Objective:** Test category values.

## Example 2 — Fuzz a JSON Field

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/users" \
  -m POST \
  -B '{"username":"FUZZ"}' \
  -H "Content-Type: application/json" \
  -w usernames.txt
```

**Objective:** Test JSON username values.

## Example 3 — Fuzz One Field in a Multi-Parameter Form

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/register" \
  -m POST \
  -B "username=admin&email=admin@example.test&role=FUZZ" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -w roles.txt
```

**Objective:** Change the role field while keeping other fields constant.

## Example 4 — JSON API Testing

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/search" \
  -m POST \
  -H "Content-Type: application/json" \
  -B '{"query":"FUZZ","page":1}' \
  -w search-terms.txt
```

**Objective:** Test different search terms.

## Example 5 — Authenticated JSON Request

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/profile" \
  -m POST \
  -H "Authorization: Bearer TEST_TOKEN" \
  -H "Content-Type: application/json" \
  -B '{"displayName":"FUZZ"}' \
  -w display-names.txt
```

**Objective:** Test an authenticated endpoint using a synthetic token.

## Example 6 — Exclude Common Error Responses

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/search" \
  -m POST \
  -H "Content-Type: application/json" \
  -B '{"query":"FUZZ"}' \
  -w search-terms.txt \
  -b 400,404
```

**Objective:** Exclude common error status codes after establishing a baseline.

## Example 7 — Save Results

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/search" \
  -m POST \
  -H "Content-Type: application/json" \
  -B '{"query":"FUZZ"}' \
  -w search-terms.txt \
  -o post-fuzz-results.txt
```

**Objective:** Save the output for later analysis.

---

# 16. Common Mistakes

## Mistake 1 — Forgetting the HTTP Method

Incorrect:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/login" \
  -B "username=FUZZ"
```

Correct:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/login" \
  -m POST \
  -B "username=FUZZ" \
  -w usernames.txt
```

The default method is GET. Explicitly set POST when the endpoint expects POST.

## Mistake 2 — Using the Wrong Body Option

For current Gobuster 3.8.x syntax, use:

```bash
-B "username=FUZZ"
```

Do not assume that examples from different versions use identical flags.

## Mistake 3 — Missing Content-Type

A JSON endpoint may reject a request if the expected Content-Type is missing.

Add:

```bash
-H "Content-Type: application/json"
```

## Mistake 4 — Invalid JSON

Incorrect:

```json
{"username":FUZZ}
```

Correct for string substitutions:

```json
{"username":"FUZZ"}
```

## Mistake 5 — Fuzzing the Wrong Parameter

Before testing, inspect the actual request generated by the application.

Confirm:

- Parameter names.
- Data format.
- Endpoint.
- HTTP method.

## Mistake 6 — Ignoring Authentication

An endpoint may return the same unauthorized response for every wordlist entry.

Verify authentication independently before interpreting results.

## Mistake 7 — Assuming Every Different Response Is Important

A different response may be caused by validation, rate limiting, or an application error.

Always validate manually.

## Mistake 8 — Ignoring Special Characters

Special characters may affect form encoding, JSON parsing, or shell interpretation.

Use suitable wordlists and validate the resulting requests.

---

# 17. Troubleshooting

## 17.1 Gobuster Rejects the Command

Inspect:

```bash
gobuster fuzz --help
```

Verify the installed version and available flags.

## 17.2 Server Returns HTTP 415

HTTP 415 indicates that the server does not support the submitted media type.

Check:

```http
Content-Type: application/json
```

or:

```http
Content-Type: application/x-www-form-urlencoded
```

Use the format expected by the endpoint.

## 17.3 Server Returns HTTP 400

Possible causes:

- Invalid JSON.
- Missing required parameters.
- Incorrect field names.
- Invalid form encoding.
- Missing request metadata.

Inspect the application response body.

## 17.4 Every Request Returns HTTP 401

Possible causes:

- Missing authentication.
- Invalid token.
- Expired session.
- Missing cookies.

Verify the authentication mechanism first.

## 17.5 Every Request Returns the Same Response

Possible causes:

- The endpoint ignores the tested parameter.
- The application returns a generic response.
- The request body is not being parsed.
- The application rejects the request before processing the body.

Validate the request format and compare against a known-good request.

## 17.6 Unexpected JSON Parsing Errors

Possible causes:

- Invalid JSON structure.
- Incorrect quotation marks.
- Unescaped special characters.
- Incorrect Content-Type.

Use a valid baseline JSON request before fuzzing.

---

# 18. Professional POST Fuzzing Workflow

A professional assessment should follow a controlled sequence.

## Phase 1 — Identify the Endpoint

Record:

```text
Target:
Endpoint:
HTTP Method:
Authentication:
Expected Content-Type:
```

## Phase 2 — Inspect the Original Request

Determine:

- Parameter names.
- Parameter types.
- Required fields.
- Request body format.
- Authentication requirements.

## Phase 3 — Establish a Baseline

Send a normal request.

Record:

```text
HTTP Status:
Response Length:
Response Headers:
Response Body:
```

## Phase 4 — Select the Fuzzing Parameter

Example:

```text
Parameter: category
Location: Request Body
Format: JSON
```

## Phase 5 — Prepare the Wordlist

Use a targeted list relevant to the parameter.

## Phase 6 — Construct the Gobuster Command

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/search" \
  -m POST \
  -H "Content-Type: application/json" \
  -B '{"category":"FUZZ"}' \
  -w categories.txt \
  -t 5
```

## Phase 7 — Analyze Results

Compare:

- HTTP status.
- Response length.
- Response body.
- Response headers.
- Redirect behavior.

## Phase 8 — Validate Interesting Results

Reproduce selected requests using `curl`.

## Phase 9 — Document Findings

```text
Finding:
Target:
Endpoint:
HTTP Method:
Content-Type:
Parameter:
Test Value:

Baseline Status:
Observed Status:

Baseline Length:
Observed Length:

Response Difference:
Manual Validation:
Conclusion:
```

---

# 19. Practical Exercises

## Exercise 1 — Understand Request Bodies

Given:

```http
POST /login HTTP/1.1
Content-Type: application/x-www-form-urlencoded

username=admin&password=test123
```

Identify:

1. HTTP method.
2. Endpoint.
3. Content-Type.
4. Request body.
5. Parameter names.

## Exercise 2 — Build a Basic POST Command

Construct a Gobuster command that tests:

```text
username=FUZZ
```

Requirements:

- Target: `http://127.0.0.1:8080/login`
- Method: POST
- Wordlist: `usernames.txt`

## Exercise 3 — JSON Body Fuzzing

Construct a command that tests:

```json
{
    "username": "admin",
    "password": "FUZZ"
}
```

Include the correct Content-Type.

## Exercise 4 — Understand the `-B` Option

Explain the purpose of:

```bash
-B '{"query":"FUZZ"}'
```

## Exercise 5 — Multiple Parameters

Given:

```text
username=admin&role=user&status=active
```

Modify the body so that only the `role` parameter is fuzzed.

## Exercise 6 — Content-Type

Explain the difference between:

```text
application/json
```

and:

```text
application/x-www-form-urlencoded
```

## Exercise 7 — Response Analysis

Given:

| Input | Status | Length |
|---|---:|---:|
| alpha | 400 | 350 |
| beta | 400 | 350 |
| gamma | 200 | 820 |
| delta | 400 | 350 |

Answer:

1. Which result is different?
2. Why should it be manually validated?
3. Is the result automatically a vulnerability?

## Exercise 8 — Troubleshooting

Your POST fuzzing command returns HTTP 415.

Identify the likely cause and explain how you would investigate it.

## Exercise 9 — Mini Assessment

Create a complete POST fuzzing plan containing:

```text
Target:
Endpoint:
HTTP Method:
Content-Type:
Request Body:
Fuzzed Parameter:
Wordlist:
Baseline:
Expected Behavior:
Result Analysis:
Manual Validation:
```

---

# 20. Knowledge Check

**Question 1:** Which option specifies the request body in current Gobuster 3.8.x Fuzz Mode?

A) `-d`  
B) `-B`  
C) `-H`  
D) `-w`

**Question 2:** Which option selects the HTTP method?

A) `-m`  
B) `-u`  
C) `-o`  
D) `-t`

**Question 3:** What is the default HTTP method in Gobuster Fuzz Mode?

A) POST  
B) PUT  
C) GET  
D) PATCH

**Question 4:** Which Content-Type is commonly used for JSON?

A) `text/html`  
B) `application/json`  
C) `image/png`  
D) `text/plain`

**Question 5:** What does `FUZZ` represent in a request body?

A) A fixed HTTP header  
B) A substitution placeholder  
C) A response status  
D) A URL scheme

**Question 6:** What separates URL-encoded form parameters?

A) `:`  
B) `&`  
C) `/`  
D) `#`

**Question 7:** What does HTTP 415 commonly indicate?

A) Unsupported media type  
B) Successful response  
C) Redirect  
D) Unauthorized access

**Question 8:** Why should you establish a baseline?

A) To increase the number of requests  
B) To compare normal and fuzzed responses  
C) To disable authentication  
D) To change the HTTP method

**Question 9:** If two `FUZZ` occurrences are present in the same body, what happens?

A) They receive independent wordlist entries  
B) Both receive the same current wordlist entry  
C) Only the first is replaced  
D) The command always fails

**Question 10:** Does an HTTP 200 response automatically indicate a successful or vulnerable application state?

A) Yes  
B) No

---

# 21. Summary

In this lesson, we explored HTTP Body and POST Fuzzing with Gobuster.

We covered:

- HTTP request body fundamentals.
- GET and POST differences.
- Gobuster's `-B` option.
- Form-based POST requests.
- JSON body fuzzing.
- URL-encoded form data.
- Multiple request parameters.
- Content-Type configuration.
- Authentication requirements.
- Response analysis.
- Filtering and false positives.
- Practical POST fuzzing workflows.

The central concept is:

**Gobuster Body Fuzzing replaces the `FUZZ` keyword inside an HTTP request body, allowing you to systematically test how an application processes different input values.**

---

# 22. Final Key Takeaways

✓ Request bodies carry data submitted to web applications.

✓ POST is commonly used for submitting request-body data.

✓ `-m POST` selects the POST method.

✓ `-B` specifies the request body in current Gobuster 3.8.x syntax.

✓ `FUZZ` identifies the substitution position.

✓ JSON requests commonly use `application/json`.

✓ Traditional HTML forms commonly use `application/x-www-form-urlencoded`.

✓ Multiple occurrences of `FUZZ` receive the same wordlist entry.

✓ Authentication and valid request formatting may be required.

✓ Baseline comparison helps identify meaningful response differences.

✓ Interesting results must be manually validated.

---

# 23. What's Next?

In the next lesson, we will study Pattern-Based Fuzzing.

You will learn how Gobuster patterns expand wordlist entries, how `{GOBUSTER}` works, and how pattern files can generate multiple test values.

**Next Lesson:** `27_Pattern_Based_Fuzzing.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster Official README](https://github.com/OJ/gobuster/blob/master/README.md)
- [Gobuster Fuzz Mode Help — Version 3.8.2](https://man.cgr.dev/os/gobuster/3.8.2-r25/help/usr/bin/gobuster)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 9112 — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112)
- [RFC 8259 — The JSON Data Interchange Format](https://www.rfc-editor.org/rfc/rfc8259)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

