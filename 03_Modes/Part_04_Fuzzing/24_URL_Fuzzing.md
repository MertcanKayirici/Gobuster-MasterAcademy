

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 24 — URL Fuzzing

---

## Course Information

**Course Number:** 24

**Module:** Part 04 — Fuzzing  
**Difficulty:** Intermediate  
**Estimated Reading Time:** 40–45 minutes  
**Prerequisites:** Fuzz Mode Introduction, FUZZ Keyword, Command Syntax, Directory Enumeration, HTTP Fundamentals  
**Tool:** Gobuster  
**Category:** URL Fuzzing and Web Application Enumeration

---

# Table of Contents

1. Introduction to URL Fuzzing
2. Understanding URL Structure
3. URL Path Fuzzing
4. Nested Path Fuzzing
5. File and Extension Fuzzing
6. API Endpoint Fuzzing
7. URL Parameter Fuzzing
8. Query String Fuzzing
9. URL Position Strategies
10. HTTP Methods and URL Fuzzing
11. Response Analysis
12. Filtering and False Positives
13. Wordlist Selection
14. URL Encoding and Special Characters
15. Performance and Request Management
16. Practical Examples
17. Common Mistakes
18. Troubleshooting
19. Professional URL Fuzzing Workflow
20. Practical Exercises
21. Knowledge Check
22. Summary
23. Final Key Takeaways
24. What's Next?

---

# 1. Introduction to URL Fuzzing

URL fuzzing is a technique used to test different values within a URL.

Instead of manually creating requests, a security tester defines a substitution position using the `FUZZ` keyword.

Gobuster then replaces that keyword with entries from a wordlist.

For example:

```text
https://example.com/FUZZ
```

A wordlist containing:

```text
admin
dashboard
profile
settings
```

produces candidate URLs:

```text
https://example.com/admin
https://example.com/dashboard
https://example.com/profile
https://example.com/settings
```

The purpose is to observe how the application responds to different URL structures.

## 1.1 Learning Objectives

By the end of this lesson, you should be able to:

- Understand URL structure.
- Perform URL path fuzzing.
- Test nested URL paths.
- Test file extensions.
- Explore API endpoint names.
- Fuzz query parameters.
- Understand URL encoding.
- Analyze HTTP responses.
- Identify false positives.
- Build a structured URL fuzzing workflow.

---

# 2. Understanding URL Structure

Before fuzzing URLs, you need to understand their components.

Consider:

```text
https://example.com:443/api/users?id=10&sort=name#results
```

This URL contains several components.

| Component | Value |
|---|---|
| Scheme | `https` |
| Host | `example.com` |
| Port | `443` |
| Path | `/api/users` |
| Query string | `id=10&sort=name` |
| Fragment | `results` |

A URL can be represented as:

```text
scheme://host:port/path?query#fragment
```

## 2.1 Why Does This Matter?

The position of `FUZZ` determines which component changes.

Examples:

**Path:**

```text
https://example.com/FUZZ
```

**Query parameter name:**

```text
https://example.com/search?FUZZ=test
```

**Query parameter value:**

```text
https://example.com/search?id=FUZZ
```

**File extension:**

```text
https://example.com/backup.FUZZ
```

Each configuration tests a different input.

---

# 3. URL Path Fuzzing

Path fuzzing tests candidate URL paths.

It is one of the simplest applications of Gobuster Fuzz Mode.

## 3.1 Basic Path Fuzzing

Command:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w paths.txt
```

Wordlist:

```text
admin
dashboard
profile
settings
uploads
```

Generated requests:

```text
http://127.0.0.1:8080/admin
http://127.0.0.1:8080/dashboard
http://127.0.0.1:8080/profile
http://127.0.0.1:8080/settings
http://127.0.0.1:8080/uploads
```

## 3.2 When Is This Useful?

Path fuzzing can help identify:

- Application endpoints.
- Administrative interfaces.
- User-facing sections.
- API routes.
- Upload endpoints.
- Application-specific resources.

## 3.3 Directory Mode vs. Path Fuzzing

Directory Mode is usually the more direct choice for conventional directory and file enumeration.

Fuzz Mode becomes useful when you need to control the exact position of the input inside a URL.

For example:

```text
https://example.com/api/vFUZZ/users
```

This URL structure is more specific than ordinary directory enumeration.

---

# 4. Nested Path Fuzzing

Web applications often use nested routes.

Example:

```text
/api/users
/api/products
/api/orders
/api/settings
```

You can test one part of the route while keeping the rest constant.

## 4.1 Fuzz the First Path Segment

Target:

```text
https://example.com/FUZZ/users
```

Command:

```bash
gobuster fuzz \
  -u "https://example.com/FUZZ/users" \
  -w route-groups.txt
```

Wordlist:

```text
api
internal
v1
services
```

Generated paths:

```text
/api/users
/internal/users
/v1/users
/services/users
```

## 4.2 Fuzz the Final Path Segment

Target:

```text
https://example.com/api/FUZZ
```

Wordlist:

```text
users
products
orders
reports
```

Command:

```bash
gobuster fuzz \
  -u "https://example.com/api/FUZZ" \
  -w api-endpoints.txt
```

## 4.3 Fuzz a Version Segment

Target:

```text
https://example.com/api/vFUZZ/users
```

Wordlist:

```text
1
2
3
```

Generated paths:

```text
/api/v1/users
/api/v2/users
/api/v3/users
```

This can help investigate versioned API routes.

---

# 5. File and Extension Fuzzing

Applications may expose files with different extensions.

Examples:

```text
config.php
backup.zip
database.sql
settings.json
```

Fuzzing an extension position can test candidate file types.

## 5.1 Basic Extension Fuzzing

Target:

```text
https://example.com/backup.FUZZ
```

Wordlist:

```text
zip
bak
old
txt
json
```

Command:

```bash
gobuster fuzz \
  -u "https://example.com/backup.FUZZ" \
  -w extensions.txt
```

Generated URLs:

```text
https://example.com/backup.zip
https://example.com/backup.bak
https://example.com/backup.old
https://example.com/backup.txt
https://example.com/backup.json
```

## 5.2 Why Test Extensions?

Extension fuzzing may help identify:

- Alternative file formats.
- Backup files.
- Configuration files.
- Exported data.
- Legacy application resources.

A successful HTTP response does not mean a file contains sensitive information.

Always validate the response and remain within the authorized scope.

## 5.3 Extension Wordlist Examples

```text
php
html
js
json
xml
txt
bak
old
zip
```

Choose extensions based on the application's technology and test objective.

---

# 6. API Endpoint Fuzzing

Modern applications often expose API routes.

For example:

```text
/api/users
/api/products
/api/orders
/api/reports
```

URL fuzzing can help identify candidate endpoint names.

## 6.1 Basic API Endpoint Fuzzing

Command:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/FUZZ" \
  -w api-endpoints.txt
```

Wordlist:

```text
users
products
orders
reports
settings
health
```

## 6.2 Versioned API Fuzzing

Target:

```text
http://127.0.0.1:8080/api/vFUZZ/users
```

Command:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/vFUZZ/users" \
  -w versions.txt
```

Wordlist:

```text
1
2
3
```

## 6.3 API Endpoint Considerations

An API may return different responses depending on:

- HTTP method.
- Authentication.
- Required headers.
- Request body.
- API version.
- Parameter validation.

A 404 response for a GET request does not necessarily mean the endpoint is unavailable for every HTTP method.

---

# 7. URL Parameter Fuzzing

Query parameters are commonly used to transfer data to web applications.

Example:

```text
https://example.com/profile?id=10
```

Here:

- `profile` is the path.
- `id` is the parameter name.
- `10` is the parameter value.

Gobuster can test either the parameter name or its value.

## 7.1 Parameter Name Fuzzing

Target:

```text
https://example.com/search?FUZZ=test
```

Command:

```bash
gobuster fuzz \
  -u "https://example.com/search?FUZZ=test" \
  -w parameter-names.txt
```

Wordlist:

```text
q
query
search
term
category
```

Generated URLs:

```text
/search?q=test
/search?query=test
/search?search=test
/search?term=test
/search?category=test
```

## 7.2 Parameter Value Fuzzing

Target:

```text
https://example.com/profile?id=FUZZ
```

Command:

```bash
gobuster fuzz \
  -u "https://example.com/profile?id=FUZZ" \
  -w identifiers.txt
```

Wordlist:

```text
1
2
10
100
```

Generated URLs:

```text
/profile?id=1
/profile?id=2
/profile?id=10
/profile?id=100
```

## 7.3 Multiple Parameters

Target:

```text
https://example.com/search?category=books&sort=FUZZ
```

Wordlist:

```text
name
date
price
rating
```

The `category` parameter remains unchanged.

The `sort` parameter changes.

## 7.4 Important Distinction

| URL | Fuzzing Objective |
|---|---|
| `?FUZZ=test` | Parameter names |
| `?id=FUZZ` | Parameter values |
| `?category=books&sort=FUZZ` | One selected parameter value |
| `?FUZZ=FUZZ` | Same wordlist entry in both positions |

Multiple `FUZZ` occurrences do not represent independent input variables.

---

# 8. Query String Fuzzing

A query string begins with `?`.

Additional parameters are separated by `&`.

Example:

```text
https://example.com/search?category=books&sort=name
```

## 8.1 Fuzz a Single Query Value

```bash
gobuster fuzz \
  -u "https://example.com/search?category=books&sort=FUZZ" \
  -w sort-options.txt
```

## 8.2 Fuzz a Parameter Name

```bash
gobuster fuzz \
  -u "https://example.com/search?FUZZ=books" \
  -w parameter-names.txt
```

## 8.3 Fuzz a Parameter in an API Request

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/products?limit=FUZZ" \
  -w numeric-values.txt
```

Possible entries:

```text
5
10
20
50
100
```

This can help observe how an application handles different pagination values.

## 8.4 Shell Quoting

Always quote URLs containing query strings.

Correct:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/search?q=FUZZ&sort=name" \
  -w values.txt
```

The `&` character has special meaning in many shells.

Without quotation marks, the shell may interpret part of the URL as a separate command.

---

# 9. URL Position Strategies

Choosing the correct substitution position is more important than using a large wordlist.

Consider these strategies.

| Strategy | Example | Objective |
|---|---|---|
| Root path | `/FUZZ` | Candidate application routes |
| Nested path | `/api/FUZZ` | API endpoints |
| Middle segment | `/FUZZ/users` | Route hierarchy |
| Version segment | `/api/vFUZZ/users` | API versions |
| Extension | `/backup.FUZZ` | Candidate file formats |
| Parameter name | `?FUZZ=test` | Query parameter discovery |
| Parameter value | `?id=FUZZ` | Input value testing |

## 9.1 Start With a Hypothesis

Before running a scan, define what you want to discover.

Example:

```text
Objective: Identify candidate API endpoints.

Known path: /api/
Unknown component: Endpoint name
Fuzzing URL: /api/FUZZ
Wordlist: api-endpoints.txt
```

This approach makes results easier to interpret.

---

# 10. HTTP Methods and URL Fuzzing

HTTP methods define the intended operation of a request.

Common methods include:

| Method | Typical Purpose |
|---|---|
| GET | Retrieve a resource |
| POST | Submit data |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Request resource deletion |
| HEAD | Retrieve response headers |

Gobuster Fuzz Mode supports specifying the request method with `-m`.

## 10.1 GET Request

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/FUZZ" \
  -m GET \
  -w endpoints.txt
```

## 10.2 POST Request

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/FUZZ" \
  -m POST \
  -w endpoints.txt
```

## 10.3 Important Considerations

Changing the HTTP method may change application behavior.

For example:

- An endpoint may support GET but not POST.
- An endpoint may require authentication.
- An endpoint may require a request body.
- Some methods may modify application state.

Use non-destructive test endpoints and dedicated test data.

Do not use DELETE, PUT, or other state-changing operations against production systems without explicit authorization and a defined test procedure.

---

# 11. Response Analysis

URL fuzzing produces HTTP responses.

The most important step is determining which responses deserve further investigation.

## 11.1 Status Codes

| Status | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 301 | Moved Permanently |
| 302 | Found |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 429 | Too Many Requests |
| 500 | Internal Server Error |

## 11.2 Response Length

Two different paths may return the same status code but different response lengths.

Example:

| URL | Status | Length |
|---|---:|---:|
| `/admin` | 403 | 1200 |
| `/dashboard` | 200 | 2500 |
| `/profile` | 200 | 2500 |
| `/unknown` | 404 | 850 |

The response length can provide an additional comparison point.

## 11.3 Response Body

Inspect the response body to determine whether the server returned:

- A real application page.
- A generic error page.
- A redirect page.
- An authentication message.
- An API response.
- A proxy-generated response.

## 11.4 Redirect Behavior

A response may redirect to another location.

For example:

```http
HTTP/1.1 302 Found
Location: /login
```

This may indicate authentication is required.

It does not automatically mean the original route is accessible.

---

# 12. Filtering and False Positives

Web applications sometimes return similar responses for many invalid paths.

This can make results difficult to interpret.

## 12.1 Excluding Status Codes

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w paths.txt \
  -b 404
```

This excludes responses with the specified status code.

## 12.2 Excluding Response Lengths

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w paths.txt \
  --exclude-length 850
```

This excludes responses with the specified content length.

## 12.3 Understanding False Positives

Imagine an application that returns HTTP 200 for every unknown path.

Example:

```text
/admin       → 200
/dashboard   → 200
/unknown     → 200
/random      → 200
```

The status code alone cannot distinguish valid paths.

Inspect the response bodies and compare the results against a known invalid path.

## 12.4 Baseline Testing

A baseline is a reference response used for comparison.

Example:

```bash
curl -i "http://127.0.0.1:8080/definitely-not-a-real-route"
```

Record:

- Status code.
- Content length.
- Response body.
- Redirect behavior.

Compare this response with interesting fuzzing results.

---

# 13. Wordlist Selection

Wordlists should match the URL component being tested.

## 13.1 Path Wordlists

Useful for:

```text
/admin
/dashboard
/uploads
/settings
```

## 13.2 API Wordlists

Useful for:

```text
/users
/products
/orders
/reports
```

## 13.3 Extension Wordlists

Useful for:

```text
.php
.json
.zip
.bak
.txt
```

## 13.4 Parameter Name Wordlists

Useful for:

```text
id
page
limit
sort
filter
search
```

## 13.5 Numeric Wordlists

Useful for controlled tests involving:

```text
1
2
5
10
20
100
```

## 13.6 Wordlist Quality

A useful wordlist should be:

- Relevant.
- Focused.
- Free of unnecessary duplicates.
- Appropriate for the application.
- Sized according to the test scope.

A larger wordlist does not automatically produce better results.

---

# 14. URL Encoding and Special Characters

URLs contain reserved characters.

Examples:

```text
?
&
#
=
/
%
```

These characters have specific meanings.

For example:

```text
https://example.com/search?q=hello&sort=name
```

Here:

- `?` starts the query string.
- `&` separates parameters.
- `=` separates parameter names and values.

## 14.1 Percent Encoding

Certain characters must be represented using percent encoding when they are intended as data.

| Character | Encoded Form |
|---|---|
| Space | `%20` |
| `&` | `%26` |
| `?` | `%3F` |
| `#` | `%23` |
| `=` | `%3D` |
| `/` | `%2F` |

Example:

```text
hello world
```

Encoded:

```text
hello%20world
```

## 14.2 Why Does This Matter?

A wordlist value containing reserved characters may change the structure of a URL.

Always inspect how the application receives the value.

Do not assume that every replacement is automatically encoded in the way your test requires.

---

# 15. Performance and Request Management

URL fuzzing can generate a large number of HTTP requests.

Request volume should be controlled.

## 15.1 Thread Count

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w paths.txt \
  -t 5
```

Start with a conservative number of threads.

Increase it only when the environment and authorization permit.

## 15.2 Delay

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w paths.txt \
  --delay 500ms
```

A delay can reduce request pressure.

## 15.3 Timeout

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w paths.txt \
  --timeout 10s
```

Timeout controls how long Gobuster waits for an HTTP response.

## 15.4 Output File

Save results:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w paths.txt \
  -o url-fuzz-results.txt
```

Check your installed version's help for the exact options:

```bash
gobuster fuzz --help
```

---

# 16. Practical Examples

All targets below are illustrative. Use a local lab or an application you are explicitly authorized to test.

## Example 1 — Basic Path Fuzzing

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w paths.txt
```

**Objective:** Identify candidate application routes.

## Example 2 — Nested API Path

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/FUZZ" \
  -w api-endpoints.txt
```

**Objective:** Test candidate API endpoint names.

## Example 3 — API Version Testing

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/vFUZZ/users" \
  -w versions.txt
```

**Objective:** Test candidate API versions.

## Example 4 — File Extension Testing

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/backup.FUZZ" \
  -w extensions.txt
```

**Objective:** Test candidate file extensions.

## Example 5 — Parameter Name Testing

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/search?FUZZ=test" \
  -w parameters.txt
```

**Objective:** Test candidate query parameter names.

## Example 6 — Parameter Value Testing

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/search?id=FUZZ" \
  -w identifiers.txt
```

**Objective:** Test candidate parameter values.

## Example 7 — Controlled Request Rate

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w paths.txt \
  -t 5 \
  --delay 500ms
```

**Objective:** Perform a controlled fuzzing run.

## Example 8 — Save Results

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/FUZZ" \
  -w api-endpoints.txt \
  -o api-fuzz-results.txt
```

**Objective:** Preserve results for analysis.

---

# 17. Common Mistakes

## Mistake 1 — Using the Wrong Fuzzing Position

Incorrect objective:

Testing parameter values with:

```text
/search?FUZZ=test
```

This changes parameter names.

For parameter values, use:

```text
/search?id=FUZZ
```

## Mistake 2 — Forgetting URL Quotation Marks

Incorrect:

```bash
gobuster fuzz -u http://127.0.0.1:8080/search?q=FUZZ&sort=name -w paths.txt
```

Correct:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/search?q=FUZZ&sort=name" \
  -w paths.txt
```

## Mistake 3 — Using an Irrelevant Wordlist

An extension wordlist is not suitable for API endpoint discovery.

Choose wordlists based on the input component.

## Mistake 4 — Ignoring Baseline Responses

A generic error page may look like a valid result.

Establish a baseline before interpreting unusual responses.

## Mistake 5 — Treating HTTP 200 as Proof of Success

An application may return HTTP 200 for invalid routes.

Inspect the response body and behavior.

## Mistake 6 — Excessive Request Volume

Large wordlists combined with high concurrency can overload an application.

Use controlled testing parameters.

## Mistake 7 — Assuming Every Endpoint Uses GET

An API may support different HTTP methods.

Understand the endpoint before interpreting the result.

---

# 18. Troubleshooting

## 18.1 No Useful Results

Possible causes:

- Incorrect path structure.
- Irrelevant wordlist.
- Authentication requirements.
- Generic server responses.
- Incorrect HTTP method.

Solution:

Review the endpoint and validate it manually.

## 18.2 Every Result Returns HTTP 200

Possible cause:

The application may use a generic fallback page.

Solution:

Compare response lengths and bodies against a known invalid route.

## 18.3 HTTP 403 Responses

Possible causes:

- Access restrictions.
- Authentication requirements.
- Web application firewall behavior.
- Proxy restrictions.

A 403 response does not prove that a resource exists.

Validate the response carefully.

## 18.4 HTTP 429 Responses

Possible cause:

Rate limiting.

Solution:

Reduce concurrency, introduce a delay, and follow the application's testing limits.

## 18.5 HTTP 400 Responses

Possible causes:

- Invalid query string.
- Incorrect encoding.
- Missing required parameters.
- Application validation.

Solution:

Inspect the generated request and compare it with a valid manual request.

## 18.6 Connection Timeouts

Possible causes:

- Slow server.
- Network problems.
- Request volume.
- Incorrect timeout settings.

Solution:

Check connectivity and use appropriate timeout and concurrency values.

---

# 19. Professional URL Fuzzing Workflow

A professional workflow should be structured and repeatable.

## Phase 1 — Define the Scope

```text
Target:
Authorized Scope:
Application:
Testing Objective:
```

## Phase 2 — Understand the URL

```text
Scheme:
Host:
Port:
Path:
Query Parameters:
HTTP Method:
```

## Phase 3 — Identify the Unknown Component

Example:

```text
Known Path: /api/
Unknown Component: Endpoint Name
Fuzzing Position: /api/FUZZ
```

## Phase 4 — Select a Wordlist

```text
Wordlist:
Wordlist Size:
Reason for Selection:
```

## Phase 5 — Establish a Baseline

Test a known invalid path.

Record its:

- HTTP status.
- Response length.
- Response body.
- Redirect behavior.

## Phase 6 — Run the Test

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/FUZZ" \
  -w api-endpoints.txt \
  -t 5
```

## Phase 7 — Analyze Results

Compare interesting responses with the baseline.

## Phase 8 — Validate

Use a manual HTTP client:

```bash
curl -i "http://127.0.0.1:8080/api/users"
```

## Phase 9 — Document Findings

```text
Finding:
Request:
Input:
HTTP Status:
Response Length:
Response Difference:
Manual Validation:
Conclusion:
```

---

# 20. Practical Exercises

## Exercise 1 — Understand URL Components

Analyze:

```text
https://example.com:443/api/users?id=10&sort=name
```

Identify:

1. Scheme.
2. Host.
3. Port.
4. Path.
5. Query parameters.

## Exercise 2 — Basic Path Fuzzing

Create:

```text
paths.txt
```

Add at least ten candidate paths.

Construct a Gobuster command that tests:

```text
http://127.0.0.1:8080/FUZZ
```

## Exercise 3 — Nested API Fuzzing

Construct a command that tests:

```text
http://127.0.0.1:8080/api/FUZZ
```

Create a suitable API endpoint wordlist.

## Exercise 4 — File Extension Fuzzing

Create:

```text
extensions.txt
```

Include at least eight candidate extensions.

Construct a command that tests:

```text
http://127.0.0.1:8080/backup.FUZZ
```

## Exercise 5 — Parameter Name Fuzzing

Construct a command that tests parameter names in:

```text
http://127.0.0.1:8080/search?FUZZ=test
```

## Exercise 6 — Parameter Value Fuzzing

Construct a command that tests candidate values in:

```text
http://127.0.0.1:8080/profile?id=FUZZ
```

## Exercise 7 — Analyze False Positives

Imagine these responses:

| URL | Status | Length |
|---|---:|---:|
| `/admin` | 200 | 1200 |
| `/dashboard` | 200 | 1200 |
| `/unknown` | 200 | 1200 |
| `/profile` | 200 | 2500 |

Answer:

1. Which response is different?
2. Why might the first three be false positives?
3. What should you inspect next?

## Exercise 8 — Create a Baseline

Use `curl` against a nonexistent route in your authorized lab.

Record:

- Status code.
- Response length.
- Response body.

Explain how this helps interpret Gobuster results.

## Exercise 9 — Build a Complete Test Plan

```text
Assessment Name:
Target:
Scope:
URL Structure:
HTTP Method:
Fuzzing Position:
Wordlist:
Thread Count:
Delay:
Baseline Response:
Interesting Results:
Manual Validation:
Conclusion:
```

---

# 21. Knowledge Check

**Question 1:** What does URL path fuzzing primarily test?

A) DNS records  
B) Candidate URL paths  
C) Open ports  
D) TLS certificates

**Question 2:** What does this URL test?

```text
https://example.com/api/FUZZ
```

A) API endpoint names  
B) DNS subdomains  
C) HTTP cookies  
D) TLS versions

**Question 3:** Which URL tests file extensions?

A) `/FUZZ`  
B) `/backup.FUZZ`  
C) `?id=FUZZ`  
D) `?FUZZ=test`

**Question 4:** What does this URL test?

```text
/search?FUZZ=test
```

A) Parameter values  
B) Parameter names  
C) HTTP methods  
D) Response headers

**Question 5:** What does this URL test?

```text
/search?id=FUZZ
```

A) Parameter values  
B) Parameter names  
C) DNS records  
D) File extensions

**Question 6:** Which character separates query parameters?

A) `#`  
B) `&`  
C) `/`  
D) `:`

**Question 7:** Which option specifies the HTTP method?

A) `-m`  
B) `-w`  
C) `-o`  
D) `-t`

**Question 8:** Why is a baseline useful?

A) It increases the wordlist size  
B) It provides a reference for comparing responses  
C) It changes the target URL  
D) It disables HTTP errors

**Question 9:** Does HTTP 200 automatically mean that a path exists?

A) Yes  
B) No

**Question 10:** What should you do after identifying an unusual response?

A) Declare a vulnerability immediately  
B) Ignore the response  
C) Validate it manually  
D) Increase threads indefinitely

---

# 22. Summary

In this lesson, we explored URL Fuzzing with Gobuster.

We covered:

- URL structure.
- Path fuzzing.
- Nested path fuzzing.
- File extension fuzzing.
- API endpoint fuzzing.
- Query parameter names and values.
- HTTP methods.
- Response analysis.
- Filtering and false positives.
- Wordlist selection.
- URL encoding.
- Performance management.
- Professional testing workflows.

The key concept is:

**URL Fuzzing allows you to systematically test different URL components by placing the `FUZZ` keyword exactly where candidate values should be inserted.**

---

# 23. Final Key Takeaways

✓ Understand URL structure before testing.

✓ Use `FUZZ` to identify the substitution position.

✓ Path fuzzing tests candidate routes.

✓ Nested path fuzzing tests specific route components.

✓ Extension fuzzing tests candidate file formats.

✓ API fuzzing helps investigate candidate endpoints.

✓ Parameter-name and parameter-value fuzzing are different techniques.

✓ Analyze response bodies, not just status codes.

✓ Use baseline responses to identify false positives.

✓ Choose relevant wordlists.

✓ Control request volume.

✓ Validate interesting results manually.

---

# 24. What's Next?

In the next lesson, we will study HTTP Header Fuzzing.

We will explore how to test HTTP request headers, understand header substitution, and analyze how web applications respond to different header values.

**Next Lesson:** `25_Header_Fuzzing.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster Fuzz Mode Documentation](https://github.com/OJ/gobuster/blob/master/README.md)
- [Gobuster Fuzz Implementation](https://github.com/OJ/gobuster/tree/master/gobusterfuzz)
- [RFC 3986 — Uniform Resource Identifier](https://www.rfc-editor.org/rfc/rfc3986)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [curl Documentation](https://curl.se/docs/)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

