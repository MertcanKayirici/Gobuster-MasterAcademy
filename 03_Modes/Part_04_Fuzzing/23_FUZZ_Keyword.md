

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 23 — Understanding the FUZZ Keyword

---

## Course Information

**Course Number:** 23

**Module:** Part 04 — Fuzzing  
**Difficulty:** Intermediate  
**Estimated Reading Time:** 35–40 minutes  
**Prerequisites:** Fuzz Mode Introduction, Command Syntax, HTTP Fundamentals, HTTP Headers and Cookies  
**Tool:** Gobuster  
**Category:** Web Application Fuzzing

---

# Table of Contents

1. Introduction
2. What Is the FUZZ Keyword?
3. How FUZZ Replacement Works
4. FUZZ Placement in URLs
5. Fuzzing Query Parameter Names
6. Fuzzing Query Parameter Values
7. Fuzzing HTTP Headers
8. Fuzzing Request Bodies
9. Fuzzing Basic Authentication
10. Multiple FUZZ Occurrences
11. Understanding Wordlist Substitution
12. Special Characters and URL Encoding
13. Common FUZZ Configuration Mistakes
14. Practical Examples
15. Troubleshooting
16. Professional Testing Workflow
17. Practical Exercises
18. Knowledge Check
19. Summary
20. Final Key Takeaways
21. What's Next?

---

# 1. Introduction

The `FUZZ` keyword is the foundation of Gobuster's Fuzz Mode.

It tells Gobuster where to insert values from a wordlist when generating HTTP requests.

Understanding this mechanism is essential because the location of the keyword determines what you are testing.

Consider these examples:

```text
https://example.com/FUZZ
https://example.com/search?id=FUZZ
https://example.com/search?FUZZ=test
```

Although they use the same wordlist mechanism, each command tests a different part of the application.

This lesson focuses on understanding the substitution process rather than simply memorizing commands.

## 1.1 Learning Objectives

By the end of this lesson, you should be able to:

- Explain how `FUZZ` works.
- Identify supported substitution locations.
- Distinguish parameter-name fuzzing from parameter-value fuzzing.
- Fuzz URL paths and query strings.
- Fuzz HTTP headers and request bodies.
- Understand Basic Authentication fuzzing.
- Explain how multiple occurrences are replaced.
- Recognize substitution-related errors.
- Build accurate fuzzing requests.

---

# 2. What Is the FUZZ Keyword?

`FUZZ` is a special placeholder recognized by Gobuster's Fuzz Mode.

Gobuster replaces this placeholder with entries from the supplied wordlist.

Example:

```text
FUZZ
```

Wordlist:

```text
admin
guest
developer
test
```

Substitution:

| Original Placeholder | Wordlist Value | Result |
|---|---|---|
| FUZZ | admin | admin |
| FUZZ | guest | guest |
| FUZZ | developer | developer |
| FUZZ | test | test |

The keyword is not a parameter name or a value understood by the web application.

It is a marker used by Gobuster before sending the HTTP request.

## 2.1 Important Characteristics

- The keyword must be written as `FUZZ`.
- It is case-sensitive.
- It identifies the substitution position.
- Wordlist entries are inserted into supported request components.
- Every occurrence is replaced using the current wordlist entry.

For example:

```text
fuzz
Fuzz
FuZz
FUZZ
```

Only the final example is the intended keyword.

---

# 3. How FUZZ Replacement Works

Gobuster processes wordlist entries and substitutes the current entry into the configured request.

Consider:

```text
URL: https://example.com/search?id=FUZZ
```

Wordlist:

```text
10
20
30
```

Conceptual substitution:

**Iteration 1**

```text
https://example.com/search?id=10
```

**Iteration 2**

```text
https://example.com/search?id=20
```

**Iteration 3**

```text
https://example.com/search?id=30
```

Each generated request is sent to the target.

## 3.1 Replacement Process

<CodeBlock language="mermaid" editable>
flowchart TD
    A["Start Fuzz Mode"] --> B["Load Request Configuration"]
    B --> C["Load Wordlist"]
    C --> D["Read Current Entry"]
    D --> E["Locate FUZZ Occurrences"]
    E --> F["Replace Supported Occurrences"]
    F --> G["Build HTTP Request"]
    G --> H["Send Request"]
    H --> I["Analyze Response"]
    I --> J{"More Entries?"}
    J -->|Yes| D
    J -->|No| K["Finish"]
</CodeBlock>

## 3.2 Replacement Is Not Application-Side Processing

Consider:

```text
https://example.com/search?id=FUZZ
```

Gobuster replaces `FUZZ` before sending the request.

The server receives:

```text
GET /search?id=admin HTTP/1.1
Host: example.com
```

The server does not need to understand the word `FUZZ`.

It receives the substituted value.

---

# 4. FUZZ Placement in URLs

One of the most important skills in Fuzz Mode is choosing the correct location for the keyword.

Different positions test different application behavior.

## 4.1 Path Segment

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
settings
profile
```

Generated paths:

```text
/admin
/dashboard
/settings
/profile
```

**Purpose:** Test different URL path values.

## 4.2 Nested Path

```text
https://example.com/api/FUZZ
```

Command:

```bash
gobuster fuzz \
  -u "https://example.com/api/FUZZ" \
  -w endpoints.txt
```

Generated paths:

```text
/api/users
/api/products
/api/orders
/api/settings
```

**Purpose:** Explore candidate API endpoint names.

## 4.3 File Extension Position

```text
https://example.com/backup.FUZZ
```

Command:

```bash
gobuster fuzz \
  -u "https://example.com/backup.FUZZ" \
  -w extensions.txt
```

Wordlist:

```text
zip
bak
old
txt
```

Generated paths:

```text
/backup.zip
/backup.bak
/backup.old
/backup.txt
```

**Purpose:** Test candidate file extensions.

## 4.4 Partial Path Position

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

**Purpose:** Test versioned API paths.

---

# 5. Fuzzing Query Parameter Names

Fuzzing parameter names is different from fuzzing parameter values.

Consider:

```text
https://example.com/search?FUZZ=test
```

Here, the placeholder represents the parameter name.

Wordlist:

```text
q
query
search
term
```

Generated URLs:

```text
https://example.com/search?q=test
https://example.com/search?query=test
https://example.com/search?search=test
https://example.com/search?term=test
```

Command:

```bash
gobuster fuzz \
  -u "https://example.com/search?FUZZ=test" \
  -w parameters.txt
```

## 5.1 Why Is This Useful?

Applications sometimes accept parameters that are not immediately visible in their interfaces.

Testing candidate parameter names can help identify:

- Additional application functionality.
- Optional request parameters.
- Alternative search fields.
- Debug or development parameters.
- API configuration parameters.

A response difference is only a lead for further investigation, not proof that a parameter is sensitive or vulnerable.

---

# 6. Fuzzing Query Parameter Values

Parameter-value fuzzing tests the value supplied to an existing parameter.

Example:

```text
https://example.com/profile?id=FUZZ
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

Command:

```bash
gobuster fuzz \
  -u "https://example.com/profile?id=FUZZ" \
  -w identifiers.txt
```

## 6.1 Parameter Name vs. Parameter Value

| Testing Type | URL | What Changes? |
|---|---|---|
| Parameter name | `?FUZZ=test` | Parameter name |
| Parameter value | `?id=FUZZ` | Parameter value |

This distinction is important when designing a test.

## 6.2 Multiple Query Parameters

Example:

```text
https://example.com/search?category=books&sort=FUZZ
```

The wordlist changes only the `sort` value.

Possible entries:

```text
name
date
price
rating
```

Generated requests:

```text
/search?category=books&sort=name
/search?category=books&sort=date
/search?category=books&sort=price
/search?category=books&sort=rating
```

---

# 7. Fuzzing HTTP Headers

Gobuster can replace `FUZZ` in HTTP header names and values.

## 7.1 Header Value Fuzzing

Example:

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

Generated header:

```http
X-Environment: development
```

Then:

```http
X-Environment: testing
```

And so on.

## 7.2 Header Name Fuzzing

The keyword can also be used in the header name.

Conceptual configuration:

```text
FUZZ: test
```

A wordlist containing:

```text
X-Debug
X-Environment
X-Custom
```

produces candidate headers such as:

```http
X-Debug: test
X-Environment: test
X-Custom: test
```

Use this only against an authorized test application.

## 7.3 Why Test Headers?

Headers can influence how an application processes a request.

Testing header values and names may help investigate:

- Custom application behavior.
- Reverse-proxy configuration.
- Environment-specific handling.
- API request processing.
- Header-based routing.

Do not assume that an accepted header changes application authorization or security controls.

---

# 8. Fuzzing Request Bodies

Gobuster can replace `FUZZ` in the request body.

This is useful when an application receives input through POST or another HTTP method.

## 8.1 Form Data

Example:

```bash
gobuster fuzz \
  -u "https://example.com/test" \
  -m POST \
  -B "username=FUZZ" \
  -w usernames.txt
```

Wordlist:

```text
admin
guest
developer
test
```

Generated body:

```text
username=admin
```

```text
username=guest
```

```text
username=developer
```

## 8.2 Multiple Form Fields

Example:

```bash
gobuster fuzz \
  -u "https://example.com/test" \
  -m POST \
  -B "category=books&sort=FUZZ" \
  -w sort-options.txt
```

Only the `sort` value changes.

## 8.3 JSON Body

Example:

```bash
gobuster fuzz \
  -u "https://example.com/api/test" \
  -m POST \
  -H "Content-Type: application/json" \
  -B '{"username":"admin","role":"FUZZ"}' \
  -w roles.txt
```

Generated JSON body:

```json
{
  "username": "admin",
  "role": "user"
}
```

The next request might contain:

```json
{
  "username": "admin",
  "role": "guest"
}
```

**Important:** The server must accept the supplied content type and body format. Gobuster does not automatically correct malformed JSON.

---

# 9. Fuzzing Basic Authentication

Gobuster also supports substitution in Basic Authentication credentials.

Basic Authentication generally uses a username and password.

## 9.1 Password Fuzzing

Example:

```bash
gobuster fuzz \
  -u "https://example.com/protected" \
  -U "testuser" \
  -P "FUZZ" \
  -w passwords.txt
```

The username remains constant.

The password changes with each wordlist entry.

## 9.2 Username Fuzzing

Example:

```bash
gobuster fuzz \
  -u "https://example.com/protected" \
  -U "FUZZ" \
  -P "testpassword" \
  -w usernames.txt
```

The password remains constant.

The username changes with each wordlist entry.

## 9.3 Authentication Testing Considerations

- Use dedicated test accounts.
- Avoid production credentials.
- Respect account lockout policies.
- Avoid high-volume authentication attempts.
- Follow the authorized assessment scope.

Basic Authentication substitution should not be confused with form-based login testing.

---

# 10. Multiple FUZZ Occurrences

Gobuster replaces every supported occurrence of `FUZZ` using the same current wordlist entry.

Consider:

```text
https://example.com/FUZZ?search=FUZZ
```

Wordlist:

```text
admin
test
```

First generated request:

```text
https://example.com/admin?search=admin
```

Second generated request:

```text
https://example.com/test?search=test
```

## 10.1 Important Limitation

Multiple occurrences do not represent independent variables.

For example, the following does not mean:

- First FUZZ uses a username wordlist.
- Second FUZZ uses a password wordlist.

Both positions receive the same current wordlist value.

## 10.2 Example

Configuration:

```text
URL: https://example.com/FUZZ?name=FUZZ
```

Current wordlist entry:

```text
developer
```

Result:

```text
https://example.com/developer?name=developer
```

This behavior is useful when the same candidate value must appear in multiple request locations.

For independent values, a more specialized fuzzing workflow may be required.

---

# 11. Understanding Wordlist Substitution

A wordlist is the source of candidate values.

Gobuster processes its entries and applies them to the configured placeholder.

## 11.1 One Wordlist

```text
admin
guest
test
```

Command:

```bash
gobuster fuzz \
  -u "https://example.com/FUZZ" \
  -w values.txt
```

Each entry produces a substitution.

## 11.2 Empty Lines and Duplicates

Poorly maintained wordlists may contain:

- Duplicate entries.
- Empty lines.
- Unrelated values.
- Incorrect formatting.

Clean your wordlist before testing.

Linux example:

```bash
sort -u values.txt > values-clean.txt
```

This sorts entries and removes duplicates.

## 11.3 Wordlist Patterns

Gobuster's pattern functionality is separate from the literal `FUZZ` keyword.

It uses a pattern file with the `{GOBUSTER}` placeholder.

Example pattern file:

```text
dev-{GOBUSTER}
test-{GOBUSTER}
api-{GOBUSTER}
```

With a wordlist entry:

```text
admin
```

The patterns can generate:

```text
dev-admin
test-admin
api-admin
```

Pattern-based expansion can significantly increase the number of requests.

Check your installed version's help:

```bash
gobuster fuzz --help
```

---

# 12. Special Characters and URL Encoding

Not every wordlist value is safe to insert directly into a URL.

Consider these characters:

```text
&
?
#
=
/
%
```

They have special meanings in URL syntax.

Example:

```text
https://example.com/search?q=FUZZ
```

If the replacement value contains `&`, it may change how the query string is interpreted.

## 12.1 URL Encoding

URL encoding represents certain characters using percent-encoded sequences.

Examples:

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

## 12.2 Important Consideration

Do not assume Gobuster automatically URL-encodes every replacement value in the way your application requires.

If special characters matter to the test:

1. Inspect the generated request.
2. Check the encoding.
3. Verify how the server interprets the value.
4. Compare the result with a manually constructed request.

Use the appropriate encoding for the application and test objective.

---

# 13. Common FUZZ Configuration Mistakes

## Mistake 1 — Incorrect Capitalization

Incorrect:

```text
https://example.com/fuzz
```

Correct:

```text
https://example.com/FUZZ
```

The recognized keyword is case-sensitive.

## Mistake 2 — Forgetting the Placeholder

Incorrect:

```bash
gobuster fuzz \
  -u "https://example.com/search?id=10" \
  -w values.txt
```

Correct:

```bash
gobuster fuzz \
  -u "https://example.com/search?id=FUZZ" \
  -w values.txt
```

## Mistake 3 — Confusing Parameter Names and Values

Parameter name:

```text
?FUZZ=test
```

Parameter value:

```text
?id=FUZZ
```

Choose the correct position for your objective.

## Mistake 4 — Using Two Independent Wordlists Conceptually

Incorrect assumption:

```text
https://example.com/FUZZ?password=FUZZ
```

This does not independently enumerate usernames and passwords.

Both positions receive the same current entry.

## Mistake 5 — Incorrect JSON Formatting

Incorrect body:

```text
{"username":"admin","role":FUZZ}
```

If the replacement is a string, the resulting JSON may be invalid.

Better:

```text
{"username":"admin","role":"FUZZ"}
```

## Mistake 6 — Ignoring Header Formatting

Incorrect:

```text
X-Environment FUZZ
```

Correct:

```text
X-Environment: FUZZ
```

HTTP headers require the appropriate name-value structure.

## Mistake 7 — Ignoring Special Characters

A replacement value containing URL-reserved characters may alter the request structure.

Validate encoding before interpreting the response.

---

# 14. Practical Examples

All examples use illustrative targets. Run them only in an authorized lab.

## Example 1 — Fuzz a Path

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w paths.txt
```

**Objective:** Replace the URL path.

## Example 2 — Fuzz Parameter Names

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/search?FUZZ=test" \
  -w parameters.txt
```

**Objective:** Test candidate query parameter names.

## Example 3 — Fuzz Parameter Values

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/profile?id=FUZZ" \
  -w identifiers.txt
```

**Objective:** Test candidate parameter values.

## Example 4 — Fuzz Header Values

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
  -H "X-Environment: FUZZ" \
  -w environments.txt
```

**Objective:** Change the value of a custom header.

## Example 5 — Fuzz Header Names

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
  -H "FUZZ: test" \
  -w header-names.txt
```

**Objective:** Test candidate header names.

## Example 6 — Fuzz a POST Body

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/test" \
  -m POST \
  -B "name=FUZZ" \
  -w names.txt
```

**Objective:** Substitute values in form-style request data.

## Example 7 — Fuzz Basic Authentication Passwords

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/protected" \
  -U "testuser" \
  -P "FUZZ" \
  -w test-passwords.txt
```

**Objective:** Test credentials against a dedicated lab account.

## Example 8 — Multiple Occurrences

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ?name=FUZZ" \
  -w values.txt
```

**Objective:** Understand how one wordlist entry is applied to multiple positions.

---

# 15. Troubleshooting

## 15.1 Gobuster Does Not Recognize FUZZ

Check:

- Keyword capitalization.
- Whether the marker is present.
- Whether it appears in a supported request component.
- Whether your Gobuster version supports the expected functionality.

Inspect:

```bash
gobuster fuzz --help
```

## 15.2 Unexpected Request Results

Use debug output where available:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w values.txt \
  --debug
```

Inspect the generated request and verify the substituted value.

## 15.3 Invalid JSON Responses

Check:

- Quotation marks.
- Braces.
- Commas.
- Content-Type header.
- Data types expected by the endpoint.

## 15.4 Header Errors

Check the header format:

```text
Header-Name: Header-Value
```

If testing header names, ensure each replacement produces a valid header name.

## 15.5 Unexpected Query Behavior

Check:

- URL quoting.
- Special characters.
- Percent encoding.
- Query separators.
- Whether the application expects another parameter.

---

# 16. Professional Testing Workflow

A professional tester should define exactly what is being changed.

## Phase 1 — Identify the Input

Example:

```text
Endpoint: /profile
Parameter: id
Input Type: Numeric identifier
```

## Phase 2 — Define the Objective

```text
Objective: Observe application responses for candidate IDs.
```

## Phase 3 — Select the Placeholder Location

```text
https://example.com/profile?id=FUZZ
```

## Phase 4 — Prepare the Wordlist

```text
1
2
3
10
20
```

## Phase 5 — Validate the Request

Before starting, confirm:

- Correct HTTP method.
- Correct target endpoint.
- Correct parameter.
- Correct content type, if applicable.
- Correct placeholder position.

## Phase 6 — Run the Test

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/profile?id=FUZZ" \
  -w identifiers.txt \
  -t 5
```

## Phase 7 — Analyze Responses

Record:

- Input value.
- HTTP status.
- Response length.
- Response content.
- Redirect behavior.
- Relevant differences.

## Phase 8 — Validate Findings

Use a manual HTTP client such as `curl` to repeat interesting requests.

## Phase 9 — Document Results

Keep the test objective and observed behavior separate from conclusions.

---

# 17. Practical Exercises

## Exercise 1 — Identify the Placeholder

For each URL, explain what is being fuzzed.

```text
https://example.com/FUZZ
```

```text
https://example.com/search?FUZZ=test
```

```text
https://example.com/profile?id=FUZZ
```

## Exercise 2 — Generate Requests

Given this URL:

```text
https://example.com/api/FUZZ
```

And this wordlist:

```text
users
products
orders
```

Write the three generated URLs.

## Exercise 3 — Parameter Names

Create a wordlist containing:

```text
q
search
query
term
```

Construct a Gobuster command that tests these as query parameter names.

## Exercise 4 — Parameter Values

Create a command that tests these values:

```text
1
10
100
1000
```

Target:

```text
http://127.0.0.1:8080/profile?id=FUZZ
```

## Exercise 5 — Header Fuzzing

Create a command that substitutes values into:

```text
X-Environment: FUZZ
```

Explain what changes between requests.

## Exercise 6 — Request Body

Given:

```json
{
  "username": "admin",
  "role": "FUZZ"
}
```

Explain how Gobuster substitutes a wordlist entry of `guest`.

## Exercise 7 — Multiple Occurrences

Given:

```text
http://127.0.0.1:8080/FUZZ?name=FUZZ
```

And:

```text
admin
test
```

Write the resulting requests.

Explain why the two positions do not use independent values.

## Exercise 8 — Find the Mistake

Identify the problem in this command:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/search?id=fuzz" \
  -w values.txt
```

Write the corrected command.

## Exercise 9 — Build a Test Plan

Create a small test plan containing:

```text
Target:
Endpoint:
HTTP Method:
Input Component:
FUZZ Position:
Wordlist:
Expected Behavior:
Observed Behavior:
Validation:
```

---

# 18. Knowledge Check

**Question 1:** What is the exact substitution keyword?

A) `fuzz`  
B) `Fuzz`  
C) `FUZZ`  
D) `INPUT`

**Question 2:** What does this URL test?

```text
https://example.com/search?FUZZ=test
```

A) Parameter values  
B) Parameter names  
C) DNS records  
D) HTTP methods

**Question 3:** What does this URL test?

```text
https://example.com/search?id=FUZZ
```

A) Parameter values  
B) Parameter names  
C) Header names  
D) Cookies

**Question 4:** Can Gobuster substitute values in HTTP headers?

A) Yes  
B) No

**Question 5:** Can Gobuster substitute values in request bodies?

A) Yes  
B) No

**Question 6:** What happens when a URL contains two `FUZZ` occurrences?

A) Only the first occurrence changes  
B) Both occurrences receive the same current wordlist entry  
C) Gobuster generates two independent wordlists  
D) The request is always rejected

**Question 7:** Which option configures the request body?

A) `-B`  
B) `-H`  
C) `-U`  
D) `-r`

**Question 8:** Which option configures the Basic Authentication password?

A) `-P`  
B) `-w`  
C) `-m`  
D) `-c`

**Question 9:** What is the purpose of URL encoding?

A) Increase thread count  
B) Represent special characters safely in URLs  
C) Change the HTTP method  
D) Disable authentication

**Question 10:** What should you do when a substitution produces an unexpected request?

A) Ignore it  
B) Increase threads  
C) Inspect the generated request and validate its format  
D) Assume the target is vulnerable

---

# 19. Summary

In this lesson, we examined the `FUZZ` keyword in detail.

We covered:

- The substitution mechanism.
- URL path fuzzing.
- Query parameter-name fuzzing.
- Query parameter-value fuzzing.
- HTTP header names and values.
- Request body substitution.
- Basic Authentication substitution.
- Multiple keyword occurrences.
- Wordlist behavior.
- Special characters and URL encoding.
- Common configuration mistakes.
- Practical testing workflows.

The most important concept is:

**The position of `FUZZ` determines which part of the request Gobuster changes.**

---

# 20. Final Key Takeaways

✓ `FUZZ` is a case-sensitive substitution keyword.

✓ Gobuster replaces it with wordlist entries.

✓ It can appear in supported URL components.

✓ Parameter-name fuzzing differs from parameter-value fuzzing.

✓ HTTP header names and values can be tested.

✓ Request body values can be substituted.

✓ Basic Authentication credentials support substitution.

✓ Multiple occurrences receive the same current wordlist entry.

✓ Special characters require careful encoding and validation.

✓ Always inspect generated requests and validate interesting responses.

---

# 21. What's Next?

In the next lesson, we will focus specifically on URL Fuzzing.

You will learn how to test:

- URL path segments.
- Nested paths.
- File extensions.
- Query strings.
- API routes.
- URL structures.

We will move from understanding the placeholder to designing practical URL fuzzing operations.

**Next Lesson:** `24_URL_Fuzzing.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster Fuzz Mode Source Code](https://github.com/OJ/gobuster/tree/master/gobusterfuzz)
- [Gobuster Fuzz CLI Source Code](https://github.com/OJ/gobuster/blob/master/cli/cmd/fuzz.go)
- [Gobuster HTTP Client Implementation](https://github.com/OJ/gobuster/blob/master/libgobuster/http.go)
- [RFC 3986 — Uniform Resource Identifier](https://www.rfc-editor.org/rfc/rfc3986)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

