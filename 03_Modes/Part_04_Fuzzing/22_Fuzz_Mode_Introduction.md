

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 22 — Fuzz Mode Introduction

---

## Course Information

**Course Number:** 22

**Module:** Part 04 — Fuzzing  
**Difficulty:** Beginner to Intermediate  
**Estimated Reading Time:** 35–40 minutes  
**Prerequisites:** Gobuster Installation, Command Syntax, Global Flags, HTTP Fundamentals, HTTP Headers and Cookies, Response Analysis  
**Tool:** Gobuster  
**Category:** Web Application Fuzzing

---

# Table of Contents

1. Introduction to Fuzzing
2. What Is Fuzzing?
3. Understanding Gobuster Fuzz Mode
4. The FUZZ Keyword
5. How Fuzz Mode Works
6. Fuzz Mode vs. Directory Mode
7. Fuzzing Different Request Components
8. Basic Fuzzing Syntax
9. Understanding HTTP Responses
10. Wordlist Fundamentals
11. Filtering and False Positives
12. Safe Fuzzing Practices
13. Practical Examples
14. Common Mistakes
15. Troubleshooting
16. Professional Fuzzing Workflow
17. Practical Exercises
18. Knowledge Check
19. Summary
20. Final Key Takeaways
21. What's Next?

---

# 1. Introduction to Fuzzing

Fuzzing is an important technique in web application security testing.

It involves supplying different inputs to an application and observing how the application responds.

Gobuster provides a dedicated Fuzz Mode that replaces a special keyword called `FUZZ` with entries from a wordlist.

This makes it possible to test different parts of an HTTP request without manually creating every request.

For example, consider this URL:

```text
https://example.com/search?q=FUZZ
```

Gobuster can replace `FUZZ` with:

```text
admin
test
dashboard
profile
```

The resulting requests become:

```text
https://example.com/search?q=admin
https://example.com/search?q=test
https://example.com/search?q=dashboard
https://example.com/search?q=profile
```

Gobuster then analyzes the HTTP responses.

## 1.1 Learning Objectives

By the end of this lesson, you should be able to:

- Explain the concept of fuzzing.
- Understand Gobuster Fuzz Mode.
- Explain the purpose of the `FUZZ` keyword.
- Understand wordlist-based substitution.
- Identify different fuzzing locations.
- Compare Fuzz Mode with Directory Mode.
- Interpret HTTP responses.
- Recognize false positives.
- Perform basic fuzzing in an authorized environment.

---

# 2. What Is Fuzzing?

Fuzzing is a testing technique that supplies different inputs to a system to observe its behavior.

In web application testing, inputs can include:

- URL paths.
- Query parameters.
- Parameter values.
- HTTP headers.
- Request body values.
- Authentication credentials.

Consider a search application:

```text
https://example.com/search?q=hello
```

The application accepts a parameter named `q`.

What happens if we replace `hello` with other values?

```text
https://example.com/search?q=admin
https://example.com/search?q=dashboard
https://example.com/search?q=internal
```

The application may return different responses.

These differences can reveal useful information about application behavior.

## 2.1 Why Is Fuzzing Useful?

Fuzzing can help security testers:

- Discover application behavior.
- Identify accepted input values.
- Investigate hidden application functionality.
- Test parameter handling.
- Identify unexpected responses.
- Explore API behavior.
- Investigate authentication and validation logic.

Fuzzing does not automatically identify vulnerabilities.

It generates test inputs and helps identify responses that deserve further investigation.

---

# 3. Understanding Gobuster Fuzz Mode

Gobuster supports several enumeration modes.

Fuzz Mode is different because it does not focus exclusively on discovering directories, subdomains, or virtual hosts.

Instead, it replaces a specific keyword in an HTTP request.

Basic syntax:

```bash
gobuster fuzz -u "https://example.com/?q=FUZZ" -w wordlist.txt
```

The wordlist contains candidate values.

Gobuster substitutes each value into the request.

## 3.1 Fuzz Mode Capabilities

Gobuster Fuzz Mode supports substitution in:

| Request Component | Example |
|---|---|
| URL | `/FUZZ` |
| Query parameter | `?id=FUZZ` |
| HTTP header | `X-Test: FUZZ` |
| Request body | `username=FUZZ` |
| Basic authentication | Username or password fields |

The exact request configuration depends on the options used.

## 3.2 Example

Wordlist:

```text
admin
guest
test
developer
```

Command:

```bash
gobuster fuzz \
  -u "https://example.com/search?q=FUZZ" \
  -w wordlist.txt
```

Conceptual requests:

```http
GET /search?q=admin HTTP/1.1
Host: example.com
```

```http
GET /search?q=guest HTTP/1.1
Host: example.com
```

```http
GET /search?q=test HTTP/1.1
Host: example.com
```

```http
GET /search?q=developer HTTP/1.1
Host: example.com
```

Each request is generated from one wordlist entry.

---

# 4. The FUZZ Keyword

The `FUZZ` keyword is the central component of Gobuster Fuzz Mode.

It identifies the position where Gobuster should insert wordlist values.

Example:

```text
https://example.com/FUZZ
```

Here, `FUZZ` represents a URL path segment.

Another example:

```text
https://example.com/search?id=FUZZ
```

Here, `FUZZ` represents a query parameter value.

Another example:

```text
X-Custom-Header: FUZZ
```

Here, `FUZZ` represents an HTTP header value.

## 4.1 Important Rule

You must place the literal keyword `FUZZ` somewhere in a supported request component.

Without a valid substitution location, Gobuster cannot perform the intended fuzzing operation.

## 4.2 Multiple Occurrences

Gobuster replaces occurrences of `FUZZ` in supported request components.

For example:

```text
https://example.com/FUZZ?search=FUZZ
```

A wordlist entry such as:

```text
admin
```

produces the conceptual request:

```text
https://example.com/admin?search=admin
```

Both occurrences use the same wordlist value.

This is not the same as using two independent wordlists for two separate variables.

---

# 5. How Fuzz Mode Works

Gobuster reads the wordlist and processes its entries.

For every entry, it substitutes the value into the configured request.

## 5.1 Execution Flow

<CodeBlock language="mermaid" editable>
flowchart TD
    A["Start Gobuster Fuzz"] --> B["Read Command Configuration"]
    B --> C["Load Wordlist"]
    C --> D["Read Next Word"]
    D --> E["Find FUZZ Keyword"]
    E --> F["Replace FUZZ"]
    F --> G["Build HTTP Request"]
    G --> H["Send Request"]
    H --> I["Receive HTTP Response"]
    I --> J["Analyze Response"]
    J --> K["Apply Exclusion Filters"]
    K --> L["Display or Record Result"]
    L --> M{"More Words?"}
    M -->|Yes| D
    M -->|No| N["Finish"]
</CodeBlock>

## 5.2 Step-by-Step Example

Wordlist:

```text
admin
api
dashboard
profile
```

Target:

```text
https://example.com/FUZZ
```

Gobuster generates:

| Wordlist Entry | Generated URL |
|---|---|
| admin | `/admin` |
| api | `/api` |
| dashboard | `/dashboard` |
| profile | `/profile` |

Each request receives an HTTP response.

Gobuster reports the results according to its response handling and filtering configuration.

---

# 6. Fuzz Mode vs. Directory Mode

Both modes use wordlists, but their objectives differ.

## 6.1 Directory Mode

Directory Mode focuses on discovering directories and files.

Example:

```bash
gobuster dir \
  -u https://example.com \
  -w directories.txt
```

Typical objective:

```text
/admin
/api
/uploads
/backup
```

## 6.2 Fuzz Mode

Fuzz Mode allows you to choose where wordlist values are inserted.

Example:

```bash
gobuster fuzz \
  -u "https://example.com/search?q=FUZZ" \
  -w values.txt
```

Typical objective:

```text
/search?q=admin
/search?q=test
/search?q=developer
```

## 6.3 Comparison

| Feature | Directory Mode | Fuzz Mode |
|---|---|---|
| Main purpose | Directory and file enumeration | Custom request substitution |
| Wordlist | Paths and filenames | Values for a chosen input position |
| URL customization | Target base URL and extensions | Explicit `FUZZ` placement |
| Query parameter testing | Not its primary purpose | Yes |
| Header testing | Not its primary purpose | Yes |
| Request body testing | Not its primary purpose | Yes |
| Custom input locations | Limited | Flexible |
| Main keyword | None | `FUZZ` |

**Remember:** Directory Mode discovers web paths. Fuzz Mode tests values at positions you specify.

---

# 7. Fuzzing Different Request Components

Gobuster Fuzz Mode supports several useful substitution locations.

## 7.1 URL Path Fuzzing

Target:

```text
https://example.com/FUZZ
```

Command:

```bash
gobuster fuzz \
  -u "https://example.com/FUZZ" \
  -w paths.txt
```

Wordlist:

```text
admin
dashboard
profile
settings
```

Generated requests:

```text
https://example.com/admin
https://example.com/dashboard
https://example.com/profile
https://example.com/settings
```

## 7.2 Query Parameter Value Fuzzing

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

Generated requests:

```text
/profile?id=1
/profile?id=2
/profile?id=10
/profile?id=100
```

## 7.3 HTTP Header Fuzzing

Target header:

```http
X-Environment: FUZZ
```

Command:

```bash
gobuster fuzz \
  -u "https://example.com/" \
  -H "X-Environment: FUZZ" \
  -w environments.txt
```

Wordlist:

```text
development
testing
staging
production
```

The header value changes with each request.

## 7.4 Request Body Fuzzing

Consider a test endpoint that accepts form data.

Command:

```bash
gobuster fuzz \
  -u "https://example.com/test" \
  -m POST \
  -B "username=FUZZ" \
  -w usernames.txt
```

The request method is POST, and the body value is replaced.

For JSON requests, provide the appropriate content type:

```bash
gobuster fuzz \
  -u "https://example.com/api/test" \
  -m POST \
  -H "Content-Type: application/json" \
  -B '{"username":"FUZZ"}' \
  -w usernames.txt
```

Use only endpoints and test data within your authorized environment.

---

# 8. Basic Fuzzing Syntax

The general command structure is:

```bash
gobuster fuzz [options]
```

A basic request:

```bash
gobuster fuzz \
  -u "https://example.com/FUZZ" \
  -w wordlist.txt
```

## 8.1 Important Options

| Option | Purpose |
|---|---|
| `-u` | Target URL |
| `-w` | Wordlist |
| `-m` | HTTP method |
| `-H` | Custom HTTP header |
| `-B` | Request body |
| `-c` | Cookies |
| `-U` | Basic authentication username |
| `-P` | Basic authentication password |
| `-r` | Follow redirects |
| `-k` | Skip TLS certificate validation |
| `-b` | Exclude specified status codes |
| `--exclude-length` | Exclude responses with specified lengths |
| `-t` | Concurrent threads |
| `-o` | Output file |

Option names and availability can vary between versions.

Verify your installed release:

```bash
gobuster fuzz --help
```

---

# 9. Understanding HTTP Responses

Fuzzing produces many HTTP responses.

The important task is interpreting their differences.

## 9.1 Common HTTP Status Codes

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

A status code alone does not establish whether a test input is valid.

## 9.2 Example Response Comparison

Imagine these hypothetical responses:

| Input | Status | Content Length |
|---|---:|---:|
| admin | 200 | 2500 |
| guest | 200 | 2500 |
| developer | 403 | 1800 |
| unknown | 404 | 900 |

The `developer` response differs from the others.

That difference may be interesting.

However, you must inspect the response body and application behavior before drawing conclusions.

## 9.3 What Should You Compare?

- Status code.
- Response length.
- Response body.
- Redirect location.
- Response headers.
- Cookies.
- Application behavior.

---

# 10. Wordlist Fundamentals

Fuzzing effectiveness depends heavily on wordlist quality.

A wordlist should contain values relevant to the input being tested.

## 10.1 Path Wordlist

```text
admin
dashboard
profile
settings
uploads
```

## 10.2 Parameter Value Wordlist

```text
1
2
10
100
guest
admin
test
```

## 10.3 Header Value Wordlist

```text
development
testing
staging
production
```

## 10.4 Custom Wordlists

Create a file:

```text
fuzz-values.txt
```

Example:

```text
alpha
beta
gamma
test
demo
development
staging
```

Use it:

```bash
gobuster fuzz \
  -u "https://example.com/search?q=FUZZ" \
  -w fuzz-values.txt
```

## 10.5 Wordlist Selection Principles

- Use relevant values.
- Remove duplicates.
- Avoid unnecessary large lists.
- Match the wordlist to the input type.
- Begin with small test datasets.
- Expand only when necessary.

---

# 11. Filtering and False Positives

Not every response is useful.

A web application may return identical error pages for many inputs.

Filtering helps reduce unnecessary output.

## 11.1 Excluding Status Codes

Example:

```bash
gobuster fuzz \
  -u "https://example.com/FUZZ" \
  -w wordlist.txt \
  -b 404
```

This excludes responses with the specified status code.

## 11.2 Excluding Response Lengths

Example:

```bash
gobuster fuzz \
  -u "https://example.com/FUZZ" \
  -w wordlist.txt \
  --exclude-length 900
```

This excludes responses with the specified content length.

## 11.3 Why Filtering Matters

Imagine an application returning the following response for every invalid value:

```text
Status: 404
Content-Length: 900
```

Filtering this known response may make unusual results easier to identify.

## 11.4 Avoid Over-Filtering

A 403 response may be important.

A 401 response may indicate authentication requirements.

A 302 response may reveal application behavior.

Do not remove potentially useful responses without understanding their meaning.

---

# 12. Safe Fuzzing Practices

Fuzzing can generate a significant number of HTTP requests.

Use it responsibly.

## 12.1 Authorization

Only test:

- Your own applications.
- Local development environments.
- Intentionally vulnerable labs.
- Systems covered by explicit authorization.

## 12.2 Request Volume

Large wordlists and high thread counts can create unnecessary traffic.

Start with:

```bash
-t 5
```

Adjust concurrency according to the test environment and authorization constraints.

## 12.3 Sensitive Inputs

Avoid placing real passwords, API keys, or personal data into wordlists.

Use synthetic test data.

## 12.4 Rate Limiting

Some applications may respond with:

```text
429 Too Many Requests
```

This indicates rate limiting.

Reduce request volume and follow the test environment's rules.

## 12.5 Preserve Evidence

Save relevant output:

```bash
-o fuzz-results.txt
```

Record the command, wordlist, target, and date.

---

# 13. Practical Examples

All targets below are illustrative. Use an authorized local lab or an application you own.

## Example 1 — Basic URL Fuzzing

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w paths.txt
```

**Objective:** Replace the URL path with wordlist entries.

## Example 2 — Query Parameter Value

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/search?id=FUZZ" \
  -w identifiers.txt
```

**Objective:** Test different query parameter values.

## Example 3 — Custom Header

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
  -H "X-Test-Value: FUZZ" \
  -w header-values.txt
```

**Objective:** Test header values.

## Example 4 — POST Request

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/test" \
  -m POST \
  -B "name=FUZZ" \
  -w names.txt
```

**Objective:** Test values in a POST body.

## Example 5 — JSON Request Body

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/test" \
  -m POST \
  -H "Content-Type: application/json" \
  -B '{"name":"FUZZ"}' \
  -w names.txt
```

**Objective:** Test JSON input values.

## Example 6 — Save Results

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w paths.txt \
  -o fuzz-results.txt
```

**Objective:** Save the scan output for later analysis.

---

# 14. Common Mistakes

## Mistake 1 — Forgetting FUZZ

Incorrect:

```bash
gobuster fuzz -u "http://127.0.0.1:8080/" -w wordlist.txt
```

The request does not contain the intended substitution marker.

Correction:

```bash
gobuster fuzz -u "http://127.0.0.1:8080/FUZZ" -w wordlist.txt
```

## Mistake 2 — Using the Wrong Wordlist

A directory wordlist may not be appropriate for numeric identifiers or environment values.

**Correction:** Match the wordlist to the input being tested.

## Mistake 3 — Ignoring Response Differences

Looking only at status codes can hide useful behavior.

**Correction:** Compare response length, body, redirects, and headers.

## Mistake 4 — Excessive Threading

Too many concurrent requests may overload a test application.

**Correction:** Start with conservative concurrency.

## Mistake 5 — Overusing Filters

Aggressive exclusions may hide useful responses.

**Correction:** Run an initial scan with minimal filtering.

## Mistake 6 — Forgetting Shell Quoting

URLs containing `?` or `&` should be quoted.

Correct:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/search?q=FUZZ&mode=test" \
  -w wordlist.txt
```

## Mistake 7 — Assuming a Different Response Means a Vulnerability

A different response is an observation, not proof of a security issue.

**Correction:** Investigate and validate the behavior independently.

---

# 15. Troubleshooting

## 15.1 Gobuster Reports That FUZZ Is Missing

Check:

- Is the keyword spelled correctly?
- Is it included in a supported request component?
- Did shell quoting alter the request?

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w wordlist.txt
```

## 15.2 Every Response Looks Identical

Possible causes:

- The application returns a generic response.
- The tested input is ignored.
- The endpoint requires another parameter.
- The application normalizes input.

Solution:

- Inspect the request.
- Inspect the response body.
- Test a known valid input.
- Compare against an invalid input.

## 15.3 HTTP 400 Responses

Possible causes:

- Incorrect request body.
- Missing content type.
- Invalid parameter format.
- Application-side validation.

Solution:

Check the endpoint's expected request format.

## 15.4 HTTP 429 Responses

Possible cause:

- Rate limiting.

Solution:

- Reduce threads.
- Stop unnecessary requests.
- Respect the application's limits.

## 15.5 TLS Errors

Possible causes:

- Invalid certificate.
- Hostname mismatch.
- Incorrect TLS configuration.

Solution:

Verify the target and certificate configuration. Use `-k` only in an authorized test environment when appropriate.

---

# 16. Professional Fuzzing Workflow

Use this workflow during an authorized application assessment.

## Phase 1 — Define the Target

```text
Application:
Target URL:
Authorized Scope:
Endpoint:
Test Objective:
```

## Phase 2 — Understand the Request

Determine:

- HTTP method.
- URL structure.
- Query parameters.
- Required headers.
- Request body format.
- Authentication requirements.

## Phase 3 — Identify the Fuzzing Position

Example:

```text
http://127.0.0.1:8080/search?id=FUZZ
```

The selected input is the `id` parameter value.

## Phase 4 — Prepare a Wordlist

Create a small, relevant list.

## Phase 5 — Run a Controlled Test

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/search?id=FUZZ" \
  -w identifiers.txt \
  -t 5
```

## Phase 6 — Analyze Responses

Compare:

- Status codes.
- Response lengths.
- Response bodies.
- Redirects.
- Headers.

## Phase 7 — Validate Interesting Inputs

Repeat selected requests manually using `curl`.

## Phase 8 — Document Findings

Record:

- Exact request.
- Input value.
- Response.
- Observed difference.
- Validation result.

---

# 17. Practical Exercises

## Exercise 1 — Understand FUZZ

Explain what happens when Gobuster receives:

```text
http://127.0.0.1:8080/FUZZ
```

with this wordlist:

```text
admin
api
test
```

Write the three generated URLs.

## Exercise 2 — Create a Wordlist

Create:

```text
fuzz-basics.txt
```

Include at least ten values.

Explain why you selected each value.

## Exercise 3 — URL Path Fuzzing

Use an authorized local application:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w fuzz-basics.txt
```

Record the results.

## Exercise 4 — Query Parameter Fuzzing

Use:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/search?q=FUZZ" \
  -w fuzz-basics.txt
```

Compare the responses.

## Exercise 5 — Header Fuzzing

Use:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
  -H "X-Test: FUZZ" \
  -w fuzz-basics.txt
```

Explain where the substituted value appears.

## Exercise 6 — POST Body Fuzzing

Use:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/test" \
  -m POST \
  -B "name=FUZZ" \
  -w fuzz-basics.txt
```

Inspect the HTTP responses.

## Exercise 7 — Compare Directory and Fuzz Modes

Write a short comparison explaining:

1. What Directory Mode discovers.
2. What Fuzz Mode tests.
3. Why their wordlists may differ.
4. When you would choose each mode.

## Exercise 8 — Create a Mini Report

```text
Assessment:
Target:
Endpoint:
HTTP Method:

Fuzzing Position:
Wordlist:
Wordlist Size:
Thread Count:

Interesting Inputs:
HTTP Status Codes:
Response Lengths:
Response Differences:

Manual Validation:
Conclusion:
```

---

# 18. Knowledge Check

**Question 1:** What is the main purpose of Gobuster Fuzz Mode?

A) DNS resolution  
B) Replacing FUZZ with wordlist values  
C) Scanning open ports  
D) Enumerating cloud buckets

**Question 2:** What keyword does Gobuster use for substitution?

A) TEST  
B) INPUT  
C) FUZZ  
D) VALUE

**Question 3:** Which option specifies the target URL?

A) `-u`  
B) `-w`  
C) `-t`  
D) `-o`

**Question 4:** Which option specifies the wordlist?

A) `-m`  
B) `-w`  
C) `-H`  
D) `-r`

**Question 5:** Can Fuzz Mode substitute values in HTTP headers?

A) Yes  
B) No

**Question 6:** Which option specifies the HTTP method?

A) `-m`  
B) `-B`  
C) `-c`  
D) `-k`

**Question 7:** What does `-B` configure in Fuzz Mode?

A) Request body  
B) DNS server  
C) Target IP  
D) Output file

**Question 8:** Does an HTTP 403 response automatically indicate a vulnerability?

A) Yes  
B) No

**Question 9:** Why is wordlist selection important?

A) It determines which candidate values are tested  
B) It changes the HTTP protocol  
C) It disables filtering  
D) It changes the target port

**Question 10:** What should you do after identifying an unusual response?

A) Immediately declare a vulnerability  
B) Ignore it  
C) Validate and investigate it  
D) Increase threads indefinitely

---

# 19. Summary

In this lesson, we introduced Gobuster Fuzz Mode.

We covered:

- The concept of fuzzing.
- Gobuster Fuzz Mode fundamentals.
- The `FUZZ` keyword.
- Wordlist-based substitution.
- URL path fuzzing.
- Query parameter fuzzing.
- HTTP header fuzzing.
- Request body fuzzing.
- Basic command syntax.
- HTTP response analysis.
- Filtering and false positives.
- Safe fuzzing practices.
- Practical workflows.

The central concept is simple:

**Gobuster reads a wordlist, replaces `FUZZ` with each entry, sends the generated HTTP requests, and reports the resulting behavior.**

---

# 20. Final Key Takeaways

✓ Fuzzing tests different inputs against an application.

✓ Gobuster Fuzz Mode uses the `FUZZ` keyword.

✓ The wordlist supplies replacement values.

✓ `FUZZ` can be placed in supported request components.

✓ Fuzz Mode supports URL, header, body, and Basic Authentication substitution.

✓ Directory Mode and Fuzz Mode have different objectives.

✓ HTTP responses must be analyzed carefully.

✓ Filtering should be based on observed application behavior.

✓ Unusual responses require manual validation.

✓ Only test systems within your authorized scope.

---

# 21. What's Next?

In the next lesson, we will study the architecture of Gobuster's fuzzing mechanism in more detail.

You will learn how the `FUZZ` keyword is processed, how substitutions are applied, and how to reason about the generated HTTP requests.

**Next Lesson:** `23_FUZZ_Keyword.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster Fuzz Mode Documentation](https://github.com/OJ/gobuster/blob/master/README.md)
- [Gobuster Fuzz CLI Source Code](https://github.com/OJ/gobuster/tree/master/cli)
- [Gobuster Fuzz Implementation](https://github.com/OJ/gobuster/tree/master/gobusterfuzz)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 9112 — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112)
- [curl Documentation](https://curl.se/docs/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

