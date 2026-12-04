

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 25 — HTTP Header Fuzzing

---

## Course Information

**Course Number:** 25

**Module:** Part 04 — Fuzzing  
**Difficulty:** Intermediate  
**Estimated Reading Time:** 40–45 minutes  
**Prerequisites:** Fuzz Mode Introduction, FUZZ Keyword, URL Fuzzing, HTTP Fundamentals, HTTP Headers and Cookies  
**Tool:** Gobuster  
**Category:** HTTP Header Fuzzing

---

# Table of Contents

1. Introduction to HTTP Header Fuzzing
2. Understanding HTTP Headers
3. How Gobuster Fuzzes Headers
4. Header Value Fuzzing
5. Header Name Fuzzing
6. Common Headers to Test
7. Custom Application Headers
8. Host Header Testing
9. Forwarding Headers
10. Authentication-Related Headers
11. Multiple Custom Headers
12. Response Analysis
13. Filtering and False Positives
14. Wordlist Selection
15. Practical Examples
16. Common Mistakes
17. Troubleshooting
18. Professional Header Fuzzing Workflow
19. Practical Exercises
20. Knowledge Check
21. Summary
22. Final Key Takeaways
23. What's Next?

---

# 1. Introduction to HTTP Header Fuzzing

HTTP headers provide additional information about an HTTP request or response.

They can communicate information such as:

- Accepted content types.
- Authentication credentials.
- User-Agent information.
- Cookies.
- Host information.
- Application-specific metadata.

Some applications also use custom headers to control routing, behavior, or access to internal functionality.

Gobuster Fuzz Mode allows you to replace `FUZZ` inside HTTP headers.

For example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
  -H "X-Environment: FUZZ" \
  -w environments.txt
```

Gobuster substitutes each wordlist entry into the header value.

This allows you to observe how the application responds to different header values.

## 1.1 Learning Objectives

By the end of this lesson, you should be able to:

- Explain HTTP header structure.
- Understand header value fuzzing.
- Understand header name fuzzing.
- Configure custom headers using `-H`.
- Test application-specific headers.
- Understand Host and forwarding headers.
- Analyze responses to header changes.
- Identify false positives.
- Build a controlled header fuzzing workflow.

---

# 2. Understanding HTTP Headers

HTTP headers are fields included in HTTP requests and responses.

A typical HTTP request looks like this:

```http
GET /dashboard HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: text/html
Cookie: session=abc123
```

Each header provides information to the server.

## 2.1 Header Structure

The general structure is:

```text
Header-Name: Header-Value
```

Examples:

```http
Host: example.com
Accept: application/json
User-Agent: Gobuster
X-Custom-Header: test
```

The header name identifies the field.

The header value contains its associated data.

## 2.2 Common HTTP Headers

| Header | Purpose |
|---|---|
| `Host` | Identifies the target host |
| `User-Agent` | Identifies the client |
| `Accept` | Describes acceptable response formats |
| `Content-Type` | Describes request body format |
| `Authorization` | Carries authentication information |
| `Cookie` | Sends cookies to the server |
| `Referer` | Indicates the referring URL |
| `Origin` | Identifies the request origin |
| `X-Forwarded-For` | Commonly carries original client IP information through proxies |
| `X-Request-ID` | Commonly identifies a request |
| `X-Custom-*` | Often used for application-specific headers |

Not every application uses every header.

---

# 3. How Gobuster Fuzzes Headers

Gobuster Fuzz Mode supports substitution in HTTP headers.

The `-H` option specifies a custom header.

Basic syntax:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
  -H "X-Test: FUZZ" \
  -w wordlist.txt
```

The placeholder is replaced with each wordlist entry.

## 3.1 Example

Wordlist:

```text
development
testing
staging
production
```

Configured header:

```http
X-Environment: FUZZ
```

Generated headers:

```http
X-Environment: development
```

```http
X-Environment: testing
```

```http
X-Environment: staging
```

```http
X-Environment: production
```

Each value is sent in a separate request.

## 3.2 Substitution Flow

<CodeBlock language="mermaid" editable>
flowchart TD
    A["Start Gobuster Fuzz"] --> B["Configure Target URL"]
    B --> C["Configure Custom Header"]
    C --> D["Load Wordlist"]
    D --> E["Read Wordlist Entry"]
    E --> F["Replace FUZZ in Header"]
    F --> G["Build HTTP Request"]
    G --> H["Send Request"]
    H --> I["Receive HTTP Response"]
    I --> J["Analyze Response"]
    J --> K{"More Entries?"}
    K -->|Yes| E
    K -->|No| L["Finish"]
</CodeBlock>

## 3.3 Important Detail

Gobuster replaces the keyword before sending the request.

The application receives the resulting header value, not the literal `FUZZ` keyword.

---

# 4. Header Value Fuzzing

Header value fuzzing changes the value while keeping the header name constant.

Example:

```http
X-Environment: FUZZ
```

Command:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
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

## 4.1 Why Test Header Values?

Applications may use custom header values to:

- Select application environments.
- Identify client types.
- Control internal routing.
- Enable diagnostic behavior.
- Provide additional application metadata.

The application may ignore the header entirely.

A response difference is an observation that requires validation.

## 4.2 Example: Custom Application Header

Imagine a test application that reads:

```http
X-Application-Mode: FUZZ
```

Wordlist:

```text
standard
debug
maintenance
readonly
```

Command:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
  -H "X-Application-Mode: FUZZ" \
  -w application-modes.txt
```

The objective is to observe whether the application responds differently to these values.

---

# 5. Header Name Fuzzing

Header name fuzzing changes the header name while keeping the value constant.

Example:

```http
FUZZ: test
```

Command:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
  -H "FUZZ: test" \
  -w header-names.txt
```

Wordlist:

```text
X-Debug
X-Environment
X-Request-ID
X-Custom
```

Conceptual generated headers:

```http
X-Debug: test
```

```http
X-Environment: test
```

```http
X-Request-ID: test
```

```http
X-Custom: test
```

## 5.1 Why Test Header Names?

Applications sometimes recognize custom headers that are not documented publicly.

Testing candidate header names can help identify:

- Custom application interfaces.
- Internal metadata handling.
- Diagnostic features.
- Proxy-related behavior.
- API-specific request handling.

## 5.2 Header Name Requirements

HTTP header names must follow HTTP field-name syntax.

For example:

Valid:

```text
X-Debug
X-Request-ID
X-Environment
```

Invalid or unsuitable:

```text
Header Name
Header:Name
```

Use realistic candidate names in your wordlist.

---

# 6. Common Headers to Test

Different headers have different purposes.

The following examples are useful for understanding header testing.

## 6.1 User-Agent

Identifies the client software.

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
  -H "User-Agent: FUZZ" \
  -w user-agents.txt
```

Possible values:

```text
Gobuster
Mozilla/5.0
TestClient
CustomScanner
```

**Objective:** Observe whether the application behaves differently for different client identifiers.

## 6.2 Accept

Describes acceptable response media types.

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/" \
  -H "Accept: FUZZ" \
  -w accept-types.txt
```

Possible values:

```text
application/json
text/html
application/xml
*/*
```

**Objective:** Observe content negotiation behavior.

## 6.3 Origin

Identifies the origin associated with a request.

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/" \
  -H "Origin: FUZZ" \
  -w origins.txt
```

**Objective:** Investigate how the application responds to different Origin values.

Do not assume that a changed CORS response proves a security vulnerability.

## 6.4 Referer

Identifies the referring resource.

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
  -H "Referer: FUZZ" \
  -w referers.txt
```

**Objective:** Observe whether application behavior depends on the Referer header.

## 6.5 X-Forwarded-For

A commonly used forwarding header.

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
  -H "X-Forwarded-For: FUZZ" \
  -w test-addresses.txt
```

Possible test values:

```text
192.0.2.10
198.51.100.20
203.0.113.30
```

These are documentation-only IP ranges.

**Objective:** Observe how the application or proxy handles forwarded client-address information.

The header should not be assumed to be trusted or authoritative.

---

# 7. Custom Application Headers

Many applications define their own headers.

Examples:

```http
X-Application-Mode: production
X-Request-ID: 12345
X-Client-Type: mobile
X-Environment: staging
```

These are not necessarily standard HTTP headers.

They are application-specific fields.

## 7.1 Testing a Known Custom Header

If you know an application uses:

```http
X-Client-Type
```

you can test its values.

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
  -H "X-Client-Type: FUZZ" \
  -w client-types.txt
```

## 7.2 Testing Candidate Custom Headers

If you want to test candidate header names:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
  -H "FUZZ: test" \
  -w custom-header-names.txt
```

## 7.3 Professional Considerations

A custom header may be:

- Ignored by the application.
- Processed by middleware.
- Consumed by a reverse proxy.
- Used by an API gateway.
- Interpreted by application code.

Identify which component is responsible before making security conclusions.

---

# 8. Host Header Testing

The `Host` header identifies the target host in HTTP/1.1 requests.

Example:

```http
GET / HTTP/1.1
Host: example.com
```

It can influence virtual-host routing.

## 8.1 Host Header Value Fuzzing

Conceptual configuration:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
  -H "Host: FUZZ" \
  -w hostnames.txt
```

Wordlist:

```text
app.example.test
admin.example.test
api.example.test
internal.example.test
```

This can help investigate how a test server routes requests based on the Host header.

## 8.2 Important Distinction

Host header fuzzing is not the same as DNS enumeration.

| Technique | What Changes? |
|---|---|
| DNS Enumeration | DNS query name |
| VHost Enumeration | Host value used in HTTP requests |
| Host Header Fuzzing | Explicit HTTP header value |

## 8.3 HTTPS and SNI

For HTTPS, the hostname may also be used during the TLS handshake through Server Name Indication (SNI).

Changing only the HTTP Host header does not necessarily change the SNI hostname.

This distinction matters when testing HTTPS virtual-host configurations.

---

# 9. Forwarding Headers

Applications deployed behind proxies may receive forwarding-related headers.

Common examples include:

```http
Forwarded: for=192.0.2.10
X-Forwarded-For: 192.0.2.10
X-Forwarded-Host: example.com
X-Forwarded-Proto: https
```

These headers may communicate information about the original client request.

## 9.1 Testing X-Forwarded-Host

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
  -H "X-Forwarded-Host: FUZZ" \
  -w hostnames.txt
```

## 9.2 Testing X-Forwarded-Proto

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
  -H "X-Forwarded-Proto: FUZZ" \
  -w protocols.txt
```

Wordlist:

```text
http
https
```

## 9.3 Important Security Note

Forwarding headers are only trustworthy when the application's proxy architecture validates and controls them appropriately.

A client-supplied header does not automatically represent the real network origin.

Test these behaviors only in an authorized environment.

---

# 10. Authentication-Related Headers

HTTP authentication may use the `Authorization` header.

For example:

```http
Authorization: Bearer example-token
```

Gobuster can substitute values in custom header fields.

## 10.1 Bearer Token Value Testing

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/profile" \
  -H "Authorization: Bearer FUZZ" \
  -w test-tokens.txt
```

Use synthetic test tokens in a dedicated lab.

## 10.2 Custom Authentication Headers

Some applications use headers such as:

```http
X-API-Key: test-key
```

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/profile" \
  -H "X-API-Key: FUZZ" \
  -w test-api-keys.txt
```

## 10.3 Important Considerations

- Use dedicated test credentials.
- Never place real production secrets in wordlists.
- Avoid uncontrolled authentication attempts.
- Respect account lockout policies.
- Protect output files containing sensitive test material.

Gobuster's `-U` and `-P` options are specifically for Basic Authentication. They should not be confused with arbitrary Authorization header testing.

---

# 11. Multiple Custom Headers

Gobuster supports multiple custom headers using repeated `-H` options.

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/" \
  -H "X-Environment: FUZZ" \
  -H "Accept: application/json" \
  -w environments.txt
```

In this example:

- `X-Environment` changes with each wordlist entry.
- `Accept` remains constant.

## 11.1 Multiple Header Substitution Positions

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/" \
  -H "X-Environment: FUZZ" \
  -H "X-Client-Type: FUZZ" \
  -w values.txt
```

Both occurrences receive the same current wordlist entry.

For example, with:

```text
staging
```

the conceptual headers become:

```http
X-Environment: staging
X-Client-Type: staging
```

They do not use independent wordlists.

## 11.2 Header Configuration Rules

- Use one `-H` for each custom header.
- Use the `Name: Value` format.
- Quote header arguments.
- Place `FUZZ` in the intended field.
- Verify the resulting request.

---

# 12. Response Analysis

Header fuzzing is useful only when you can interpret the resulting responses.

A changed response does not automatically indicate a vulnerability.

## 12.1 Compare Status Codes

Example:

| Header Value | Status |
|---|---:|
| development | 200 |
| testing | 200 |
| staging | 403 |
| production | 200 |

The staging response is different.

Investigate why.

## 12.2 Compare Response Lengths

Example:

| Header Value | Status | Length |
|---|---:|---:|
| standard | 200 | 1500 |
| debug | 200 | 2200 |
| maintenance | 503 | 900 |
| readonly | 200 | 1500 |

Response length can help identify behavioral differences.

## 12.3 Inspect Response Headers

Compare:

- `Location`
- `Content-Type`
- `Set-Cookie`
- `Cache-Control`
- `Access-Control-Allow-Origin`
- Application-specific response headers

## 12.4 Inspect Response Bodies

A response difference may be caused by:

- A different application page.
- A generic error response.
- Authentication middleware.
- Reverse-proxy behavior.
- Content negotiation.
- Application routing.

Always investigate the actual response.

---

# 13. Filtering and False Positives

Applications may return identical responses for different header values.

Filtering helps reduce unnecessary output.

## 13.1 Excluding Status Codes

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
  -H "X-Environment: FUZZ" \
  -w environments.txt \
  -b 404
```

This excludes the specified HTTP status code.

## 13.2 Excluding Response Lengths

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
  -H "X-Environment: FUZZ" \
  -w environments.txt \
  --exclude-length 1200
```

This excludes responses with the specified content length.

## 13.3 Baseline Testing

Send a request without the custom header:

```bash
curl -i "http://127.0.0.1:8080/"
```

Then compare it with a request containing a test value:

```bash
curl -i \
  -H "X-Environment: staging" \
  "http://127.0.0.1:8080/"
```

Compare:

- Status code.
- Response length.
- Response body.
- Response headers.

A baseline helps distinguish normal behavior from unusual behavior.

---

# 14. Wordlist Selection

Header fuzzing requires wordlists that match the header component being tested.

## 14.1 Header Name Wordlist

Example:

```text
X-Debug
X-Environment
X-Client-Type
X-Request-ID
X-Forwarded-Host
X-Forwarded-Proto
```

## 14.2 Environment Values

```text
development
testing
staging
production
```

## 14.3 Content Negotiation Values

```text
application/json
text/html
application/xml
*/*
```

## 14.4 Client Type Values

```text
web
mobile
desktop
api
```

## 14.5 Documentation IP Addresses

For controlled forwarding-header tests:

```text
192.0.2.10
198.51.100.20
203.0.113.30
```

These addresses are reserved for documentation and examples.

## 14.6 Wordlist Quality

A good header wordlist should be:

- Relevant to the application.
- Free of unnecessary duplicates.
- Properly formatted.
- Small enough for controlled testing.
- Designed around a specific test objective.

---

# 15. Practical Examples

All examples below use illustrative local targets. Test only systems you own or have explicit authorization to assess.

## Example 1 — Fuzz Header Values

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
  -H "X-Environment: FUZZ" \
  -w environments.txt
```

**Objective:** Test custom header values.

## Example 2 — Fuzz Header Names

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
  -H "FUZZ: test" \
  -w header-names.txt
```

**Objective:** Test candidate custom header names.

## Example 3 — Fuzz User-Agent

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
  -H "User-Agent: FUZZ" \
  -w user-agents.txt
```

**Objective:** Observe application behavior for different User-Agent values.

## Example 4 — Fuzz Accept Header

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/" \
  -H "Accept: FUZZ" \
  -w accept-types.txt
```

**Objective:** Test content negotiation behavior.

## Example 5 — Fuzz Origin Header

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/" \
  -H "Origin: FUZZ" \
  -w origins.txt
```

**Objective:** Observe how the application handles different origins.

## Example 6 — Fuzz Host Header

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
  -H "Host: FUZZ" \
  -w hostnames.txt
```

**Objective:** Investigate Host-based routing in a controlled environment.

## Example 7 — Fuzz Forwarding Header

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
  -H "X-Forwarded-For: FUZZ" \
  -w test-addresses.txt
```

**Objective:** Observe forwarding-header handling.

## Example 8 — Multiple Headers

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/" \
  -H "X-Environment: FUZZ" \
  -H "Accept: application/json" \
  -w environments.txt
```

**Objective:** Change one header while keeping another constant.

## Example 9 — Save Results

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
  -H "X-Environment: FUZZ" \
  -w environments.txt \
  -o header-fuzz-results.txt
```

**Objective:** Preserve the results for later analysis.

---

# 16. Common Mistakes

## Mistake 1 — Incorrect Header Syntax

Incorrect:

```text
X-Environment FUZZ
```

Correct:

```text
X-Environment: FUZZ
```

## Mistake 2 — Forgetting Quotation Marks

Incorrect:

```bash
-H X-Environment: FUZZ
```

Correct:

```bash
-H "X-Environment: FUZZ"
```

## Mistake 3 — Confusing Header Names and Values

Header value fuzzing:

```text
X-Environment: FUZZ
```

Header name fuzzing:

```text
FUZZ: staging
```

These test different things.

## Mistake 4 — Using Invalid Header Names

HTTP header names must follow valid field-name syntax.

Use realistic candidate names.

## Mistake 5 — Assuming Forwarding Headers Are Trusted

A server may ignore or overwrite client-supplied forwarding headers.

Validate the actual application and proxy behavior.

## Mistake 6 — Ignoring Baseline Responses

A response may be identical to the application's normal behavior.

Always compare against a baseline.

## Mistake 7 — Using Production Secrets

Do not store real credentials or API keys in wordlists.

Use synthetic test data.

## Mistake 8 — Assuming HTTPS Host Header Changes SNI

The HTTP Host header and TLS SNI are separate mechanisms.

Changing one does not necessarily change the other.

---

# 17. Troubleshooting

## 17.1 Gobuster Does Not Accept the Header

Check:

- Header syntax.
- Quotation marks.
- `-H` option placement.
- Installed Gobuster version.

Inspect:

```bash
gobuster fuzz --help
```

## 17.2 Header Appears to Have No Effect

Possible causes:

- The application ignores the header.
- Middleware removes it.
- A reverse proxy changes it.
- The header is not used by the tested endpoint.

Solution:

Compare responses and inspect the server-side application behavior where possible.

## 17.3 Invalid Header Errors

Possible causes:

- Invalid field name.
- Invalid characters.
- Incorrect formatting.
- Unexpected substitution values.

Solution:

Review the wordlist and generated request.

## 17.4 Every Response Looks Identical

Possible causes:

- Header is ignored.
- Application returns a generic response.
- The tested endpoint does not use that header.

Solution:

Use a known test case and inspect the response body.

## 17.5 Unexpected Host Behavior

Possible causes:

- Reverse-proxy routing.
- TLS SNI mismatch.
- Default virtual host behavior.
- Host validation.

Solution:

Separate HTTP Host behavior from DNS and TLS behavior.

---

# 18. Professional Header Fuzzing Workflow

A structured assessment should define exactly which header is being tested.

## Phase 1 — Understand the Application

Record:

```text
Application:
Target:
Endpoint:
HTTP Method:
Authentication:
```

## Phase 2 — Identify the Header

```text
Header Name:
Header Value:
Header Purpose:
Expected Behavior:
```

## Phase 3 — Define the Test Objective

Example:

```text
Objective: Determine whether the application responds differently to custom environment header values.
```

## Phase 4 — Prepare the Wordlist

```text
development
testing
staging
production
```

## Phase 5 — Establish a Baseline

```bash
curl -i "http://127.0.0.1:8080/"
```

## Phase 6 — Run Gobuster

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
  -H "X-Environment: FUZZ" \
  -w environments.txt \
  -t 5
```

## Phase 7 — Analyze Responses

Compare:

- Status codes.
- Response lengths.
- Response headers.
- Response bodies.
- Redirect behavior.

## Phase 8 — Validate Interesting Results

Repeat selected requests manually using `curl`.

## Phase 9 — Document Findings

```text
Finding:
Header:
Test Value:
HTTP Status:
Response Length:
Response Difference:
Manual Validation:
Conclusion:
```

---

# 19. Practical Exercises

## Exercise 1 — Understand Header Structure

Explain the purpose of each component:

```http
X-Environment: staging
```

Identify:

1. Header name.
2. Header value.
3. Separator.

## Exercise 2 — Header Value Fuzzing

Create:

```text
environments.txt
```

Include:

```text
development
testing
staging
production
```

Construct a command that tests:

```http
X-Environment: FUZZ
```

## Exercise 3 — Header Name Fuzzing

Create:

```text
header-names.txt
```

Include at least eight candidate header names.

Construct a command that tests them using:

```http
FUZZ: test
```

## Exercise 4 — User-Agent Fuzzing

Create a wordlist containing four different client identifiers.

Construct a Gobuster command that changes the User-Agent header.

Explain what remains constant.

## Exercise 5 — Accept Header Testing

Create a wordlist containing:

```text
application/json
text/html
application/xml
*/*
```

Construct a command that tests these values.

Explain content negotiation.

## Exercise 6 — Host Header Testing

Construct a command that substitutes candidate hostnames into:

```http
Host: FUZZ
```

Explain the difference between Host header testing and DNS enumeration.

## Exercise 7 — Multiple Headers

Construct a command with:

```http
X-Environment: FUZZ
Accept: application/json
```

Explain which header changes and which remains constant.

## Exercise 8 — Baseline Comparison

Run:

```bash
curl -i "http://127.0.0.1:8080/"
```

Then:

```bash
curl -i \
  -H "X-Environment: staging" \
  "http://127.0.0.1:8080/"
```

Compare the responses.

## Exercise 9 — Build a Mini Assessment

```text
Assessment:
Target:
Endpoint:
HTTP Method:

Header Name:
Header Value:
Wordlist:

Baseline Status:
Baseline Length:

Interesting Results:
Response Differences:
Manual Validation:
Conclusion:
```

---

# 20. Knowledge Check

**Question 1:** Which option specifies a custom HTTP header?

A) `-u`  
B) `-H`  
C) `-w`  
D) `-o`

**Question 2:** What does this configuration test?

```text
X-Environment: FUZZ
```

A) Header names  
B) Header values  
C) URL paths  
D) DNS records

**Question 3:** What does this configuration test?

```text
FUZZ: test
```

A) Header names  
B) Header values  
C) HTTP methods  
D) Response lengths

**Question 4:** What is the correct HTTP header format?

A) `Header Value`  
B) `Header=Value`  
C) `Header: Value`  
D) `Header/Value`

**Question 5:** What is the purpose of the Host header?

A) Identifies the requested host  
B) Defines the request body  
C) Controls TLS encryption  
D) Stores cookies

**Question 6:** Does changing the HTTP Host header necessarily change TLS SNI?

A) Yes  
B) No

**Question 7:** What is `X-Forwarded-For` commonly used for?

A) Carrying original client-address information through proxies  
B) Defining response content type  
C) Storing passwords  
D) Defining the HTTP method

**Question 8:** Why establish a baseline?

A) To increase the wordlist size  
B) To compare normal and modified responses  
C) To disable HTTP headers  
D) To bypass authentication

**Question 9:** Can Gobuster use multiple `-H` options?

A) Yes  
B) No

**Question 10:** Does an unusual response automatically prove a vulnerability?

A) Yes  
B) No

---

# 21. Summary

In this lesson, we explored HTTP Header Fuzzing with Gobuster.

We covered:

- HTTP header fundamentals.
- Header value substitution.
- Header name substitution.
- Common HTTP headers.
- Custom application headers.
- Host header testing.
- Forwarding headers.
- Authentication-related headers.
- Multiple custom headers.
- Response analysis.
- Filtering and false positives.
- Wordlist selection.
- Practical workflows.

The central concept is:

**Gobuster Header Fuzzing allows you to systematically test different HTTP header names and values by placing `FUZZ` in the appropriate header field.**

---

# 22. Final Key Takeaways

✓ HTTP headers provide metadata about requests and responses.

✓ `-H` specifies custom HTTP headers.

✓ `X-Environment: FUZZ` tests header values.

✓ `FUZZ: test` tests header names.

✓ Multiple custom headers can be configured using repeated `-H` options.

✓ Host header testing is different from DNS enumeration.

✓ HTTP Host and TLS SNI are separate mechanisms.

✓ Forwarding headers must not automatically be trusted.

✓ Compare responses against a baseline.

✓ Validate interesting behavior manually.

✓ Use synthetic credentials and authorized test environments.

---

# 23. What's Next?

In the next lesson, we will study Body and POST Fuzzing.

You will learn how to substitute values inside HTTP request bodies, work with form data and JSON, and understand how POST requests behave during fuzzing.

**Next Lesson:** `26_Body_and_POST_Fuzzing.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster Fuzz Mode Documentation](https://github.com/OJ/gobuster/blob/master/README.md)
- [Gobuster HTTP Client Implementation](https://github.com/OJ/gobuster/blob/master/libgobuster/http.go)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 9112 — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112)
- [RFC 9113 — HTTP/2](https://www.rfc-editor.org/rfc/rfc9113)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

