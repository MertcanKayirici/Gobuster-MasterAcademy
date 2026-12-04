

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 28 — Advanced Fuzzing

---

## Course Information

**Course Number:** 28

**Module:** Part 04 — Fuzzing  
**Difficulty:** Advanced  
**Estimated Reading Time:** 50–60 minutes  
**Prerequisites:** Fuzz Mode Introduction, FUZZ Keyword, URL Fuzzing, Header Fuzzing, Body and POST Fuzzing, Pattern-Based Fuzzing  
**Tool:** Gobuster  
**Category:** Advanced Web Application Fuzzing

---

# Table of Contents

1. Introduction to Advanced Fuzzing
2. Understanding the Fuzzing Workflow
3. Combining URL, Header, and Body Fuzzing
4. Advanced URL Fuzzing
5. Advanced Header Fuzzing
6. Advanced Request Body Fuzzing
7. HTTP Method Testing
8. Authentication-Aware Fuzzing
9. Host Header Fuzzing
10. Response Analysis
11. Filtering and False Positive Reduction
12. Baseline Comparison
13. Pattern-Based Advanced Workflows
14. Request Management and Performance
15. Debugging Advanced Fuzzing
16. Practical Scenarios
17. Professional Assessment Workflow
18. Common Mistakes
19. Troubleshooting
20. Practical Exercises
21. Knowledge Check
22. Summary
23. Final Key Takeaways
24. What's Next?

---

# 1. Introduction to Advanced Fuzzing

Basic fuzzing replaces a single placeholder with values from a wordlist.

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w wordlist.txt
```

This is useful for discovering paths and testing individual input locations.

However, real-world web applications contain multiple input locations:

- URL paths
- Query parameters
- HTTP headers
- Request bodies
- Authentication credentials
- Host headers

Advanced fuzzing involves designing structured tests for these input locations and interpreting the resulting application behavior.

## 1.1 Learning Objectives

By the end of this lesson, you should be able to:

- Design advanced Fuzz Mode commands.
- Combine URL, header, and body testing.
- Test different HTTP methods.
- Understand authentication-aware fuzzing.
- Perform Host header testing.
- Establish response baselines.
- Identify unusual application responses.
- Reduce false positives.
- Control request volume.
- Build professional fuzzing workflows.

## 1.2 Important Limitation

Gobuster Fuzz Mode uses a single wordlist substitution stream.

The `FUZZ` keyword can be used in supported request locations, but this does not provide independent wordlist variables like some specialized fuzzing tools.

For example, placing `FUZZ` in both a URL and a header uses the same candidate value in both locations.

When a test requires independent payloads, complex matching rules, or multiple independent variables, consider a purpose-built web fuzzer.

---

# 2. Understanding the Fuzzing Workflow

Advanced fuzzing should follow a repeatable process.

<CodeBlock language="mermaid" editable>
flowchart TD
    A["Define Assessment Scope"] --> B["Understand Application"]
    B --> C["Identify Input Locations"]
    C --> D["Select Wordlist"]
    D --> E["Build Fuzzing Command"]
    E --> F["Establish Baseline"]
    F --> G["Execute Controlled Tests"]
    G --> H["Analyze Responses"]
    H --> I{"Interesting Result?"}
    I -->|No| J["Refine Test Strategy"]
    J --> G
    I -->|Yes| K["Manual Validation"]
    K --> L["Document Findings"]
</CodeBlock>

## 2.1 Define the Target

For this lesson, we will use a local training application:

```text
http://127.0.0.1:8080
```

Example endpoint:

```text
http://127.0.0.1:8080/api/search
```

## 2.2 Identify Input Locations

Suppose the application accepts:

```http
GET /api/search?q=FUZZ HTTP/1.1
Host: 127.0.0.1:8080
X-Environment: FUZZ
```

It may also accept a POST request:

```http
POST /api/search HTTP/1.1
Content-Type: application/json

{
  "query": "FUZZ"
}
```

Each location represents a different testing opportunity.

---

# 3. Combining URL, Header, and Body Fuzzing

Gobuster can substitute the same candidate in multiple supported request locations.

Consider this command:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/search?q=FUZZ" \
  -H "X-Test-Value: FUZZ" \
  -w values.txt
```

For a wordlist entry:

```text
admin
```

The conceptual request contains:

```http
GET /search?q=admin HTTP/1.1
Host: 127.0.0.1:8080
X-Test-Value: admin
```

Both locations receive the same candidate.

## 3.1 When Is This Useful?

This approach is useful when an application expects the same value in multiple locations.

Examples:

- A query value repeated in a custom header.
- A test identifier used in multiple request fields.
- A value that must be consistent across URL and request metadata.

## 3.2 Important Distinction

This is not equivalent to independently fuzzing two parameters.

For example, you cannot use one wordlist for the URL and a separate wordlist for the header through two independent `FUZZ` variables in a single Gobuster run.

For independent testing, perform separate runs with appropriately designed wordlists.

---

# 4. Advanced URL Fuzzing

URL fuzzing is not limited to directory names.

You can test different URL structures and input locations.

## 4.1 Path Segment Fuzzing

Target:

```text
http://127.0.0.1:8080/FUZZ
```

Command:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w paths.txt
```

Example wordlist:

```text
admin
api
dashboard
internal
```

## 4.2 Nested Path Fuzzing

Target:

```text
http://127.0.0.1:8080/api/FUZZ/settings
```

Command:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/FUZZ/settings" \
  -w resources.txt
```

This tests candidate values in the middle of a path.

## 4.3 Query Parameter Name Fuzzing

Target:

```text
http://127.0.0.1:8080/search?FUZZ=test
```

Command:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/search?FUZZ=test" \
  -w parameter-names.txt
```

Example wordlist:

```text
q
query
id
category
page
```

## 4.4 Query Parameter Value Fuzzing

Target:

```text
http://127.0.0.1:8080/search?id=FUZZ
```

Command:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/search?id=FUZZ" \
  -w identifiers.txt
```

## 4.5 File Extension Testing

Target:

```text
http://127.0.0.1:8080/FUZZ
```

Wordlist:

```text
config.php
backup.zip
robots.txt
settings.json
```

Command:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w files.txt
```

This tests complete filename candidates rather than generating extensions automatically.

---

# 5. Advanced Header Fuzzing

HTTP headers provide additional request information.

Applications may use headers for:

- Authentication.
- Content negotiation.
- Client identification.
- Proxy information.
- Application-specific behavior.
- Host routing.

## 5.1 Custom Header Value Fuzzing

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
  -H "X-Environment: FUZZ" \
  -w environments.txt
```

Wordlist:

```text
development
staging
production
internal
```

## 5.2 Multiple Static Headers

You can provide multiple headers using repeated `-H` options.

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
  -H "X-Environment: staging" \
  -H "X-Assessment: authorized" \
  -H "X-Test-Value: FUZZ" \
  -w values.txt
```

Only the header containing `FUZZ` receives the candidate substitution.

The other headers remain static.

## 5.3 Host Header Fuzzing

The Host header is particularly important because web servers can host multiple applications on one IP address.

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
  -H "Host: FUZZ.example.test" \
  -w subdomains.txt
```

This tests candidate Host header values.

Use this only within an authorized scope.

## 5.4 Header Name Versus Header Value

A header has two components:

```http
Header-Name: Header-Value
```

Example:

```http
X-Environment: staging
```

Gobuster's header fuzzing supports substitution in configured header data. The exact behavior should be verified against the installed release and its local help or implementation.

Do not assume that every arbitrary header-name transformation is accepted by the HTTP client or server.

---

# 6. Advanced Request Body Fuzzing

Request-body fuzzing tests values submitted to an application.

It is especially useful for APIs and forms.

## 6.1 Form Data

Example request:

```http
POST /login HTTP/1.1
Content-Type: application/x-www-form-urlencoded

username=admin&password=FUZZ
```

Gobuster command:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/login" \
  -m POST \
  -B "username=admin&password=FUZZ" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -w test-values.txt
```

## 6.2 JSON Body

Example:

```json
{
  "username": "admin",
  "password": "FUZZ"
}
```

Command:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/login" \
  -m POST \
  -B '{"username":"admin","password":"FUZZ"}' \
  -H "Content-Type: application/json" \
  -w test-values.txt
```

## 6.3 JSON Field Testing

You can place `FUZZ` in a different JSON field.

Example:

```json
{
  "role": "FUZZ",
  "active": true
}
```

Command:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/users" \
  -m POST \
  -B '{"role":"FUZZ","active":true}' \
  -H "Content-Type: application/json" \
  -w roles.txt
```

## 6.4 Important Request-Body Option

In current Gobuster releases, the Fuzz Mode request-body option is `-B`.

Do not confuse it with `-d`, which is used for the global request delay option in current CLI versions.

Always verify your installed release:

```bash
gobuster fuzz --help
```

---

# 7. HTTP Method Testing

Different HTTP methods can produce different application behavior.

Common methods include:

| Method | Typical Purpose |
|---|---|
| GET | Retrieve a resource |
| POST | Submit data |
| PUT | Create or replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |
| OPTIONS | Discover communication options |
| HEAD | Retrieve response headers without the response body |

Gobuster Fuzz Mode allows the HTTP method to be specified with `-m`.

## 7.1 GET Request

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/items?id=FUZZ" \
  -m GET \
  -w identifiers.txt
```

## 7.2 POST Request

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/items" \
  -m POST \
  -B '{"id":"FUZZ"}' \
  -H "Content-Type: application/json" \
  -w identifiers.txt
```

## 7.3 OPTIONS Request

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/FUZZ" \
  -m OPTIONS \
  -w endpoints.txt
```

## 7.4 Why Method Testing Matters

An endpoint may behave differently depending on the HTTP method.

For example:

```text
GET /api/users
POST /api/users
PUT /api/users
```

These requests may reach different application handlers.

Only test methods that are within the authorized assessment scope.

---

# 8. Authentication-Aware Fuzzing

Some endpoints require authentication.

Gobuster supports HTTP Basic Authentication through username and password options.

## 8.1 Basic Authentication

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/users?id=FUZZ" \
  -U "test-user" \
  -P "test-password" \
  -w identifiers.txt
```

The credentials remain static while the wordlist candidate is substituted into the URL.

## 8.2 Cookie-Based Authentication

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/account?id=FUZZ" \
  -c "session=test-session-value" \
  -w identifiers.txt
```

Use a valid session cookie from your own authorized test environment.

## 8.3 Bearer Token Header

Gobuster supports custom headers, so a static bearer token can be supplied:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/users?id=FUZZ" \
  -H "Authorization: Bearer YOUR_TEST_TOKEN" \
  -w identifiers.txt
```

## 8.4 Authentication Considerations

Authentication can change response behavior.

Compare:

- Unauthenticated response.
- Authenticated response.
- Expired-session response.
- Invalid-token response.

Do not interpret every HTTP 200 response as successful authentication. Applications may return login pages or error messages with HTTP 200.

---

# 9. Host Header Fuzzing

Host header fuzzing tests how an application responds to different requested hostnames.

Example:

```bash
gobuster fuzz \
  -u "http://192.0.2.10/" \
  -H "Host: FUZZ.example.test" \
  -w hosts.txt
```

Example wordlist:

```text
admin
api
dev
internal
staging
```

Conceptual requests:

```http
GET / HTTP/1.1
Host: admin.example.test
```

```http
GET / HTTP/1.1
Host: api.example.test
```

```http
GET / HTTP/1.1
Host: dev.example.test
```

## 9.1 What Are You Looking For?

Potential indicators include:

- Different HTTP status codes.
- Different response lengths.
- Different page titles.
- Different redirects.
- Different application content.

## 9.2 Host Header Fuzzing vs VHost Mode

These techniques are related but not identical.

| Feature | Fuzz Mode | VHost Mode |
|---|---|---|
| Main purpose | General input substitution | Virtual host discovery |
| Input control | URL, headers, body | Hostname candidates |
| Request design | Custom request structure | VHost-specific workflow |
| Use case | Flexible application testing | Host-based routing discovery |

Choose the mode that best matches the assessment objective.

---

# 10. Response Analysis

A fuzzing result is not automatically a finding.

You need to understand how the application responds.

## 10.1 HTTP Status Codes

Common responses:

| Status | Meaning |
|---|---|
| 200 | Successful request |
| 201 | Resource created |
| 301 | Permanent redirect |
| 302 | Temporary redirect |
| 400 | Bad request |
| 401 | Authentication required |
| 403 | Forbidden |
| 404 | Resource not found |
| 429 | Too many requests |
| 500 | Internal server error |

## 10.2 Response Length

Response length can help identify unusual behavior.

Example:

| Candidate | Status | Length |
|---|---:|---:|
| admin | 200 | 1520 |
| dashboard | 200 | 1520 |
| internal | 403 | 820 |
| api | 200 | 2450 |

The `api` response is worth investigating because its length differs from the baseline.

However, response length alone does not prove that a resource exists.

## 10.3 Redirect Analysis

A response may redirect to:

```text
/login
```

or:

```text
/dashboard
```

A redirect may indicate:

- Authentication requirements.
- Canonical URL behavior.
- Application routing.
- A resource-specific response.

Use redirect-following options only when they support your test objective.

## 10.4 Error Analysis

A server error may reveal an unusual code path, but it can also result from malformed input or application instability.

Validate interesting responses manually.

---

# 11. Filtering and False Positive Reduction

Large fuzzing runs can generate noisy results.

Filtering helps reduce irrelevant output.

## 11.1 Excluding Status Codes

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w paths.txt \
  -b 404
```

This excludes the specified negative status code.

## 11.2 Excluding Response Lengths

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w paths.txt \
  --exclude-length 1520
```

This excludes responses with the specified content length.

## 11.3 Excluding Multiple Lengths

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w paths.txt \
  --exclude-length 0,1520,2048
```

Check the installed version's help for supported filtering syntax.

## 11.4 Why Filtering Matters

A web application may return the same custom error page for every invalid path.

For example:

```text
/random-one → 200
/random-two → 200
/random-three → 200
```

All three responses may be identical.

Without baseline analysis, these responses could be mistaken for valid resources.

---

# 12. Baseline Comparison

A baseline is the normal response you expect from the target.

It helps distinguish expected behavior from unusual behavior.

## 12.1 Establish a Baseline

Request a deliberately nonexistent resource in your local lab:

```text
http://127.0.0.1:8080/this-resource-should-not-exist
```

Record:

```text
Status Code:
Response Length:
Redirect:
Content Type:
Response Behavior:
```

## 12.2 Compare Candidate Responses

Example:

| Request | Status | Length | Interpretation |
|---|---:|---:|---|
| Random path | 200 | 1520 | Baseline |
| admin | 200 | 1520 | Similar to baseline |
| api | 200 | 2450 | Investigate |
| internal | 403 | 820 | Investigate |

The `api` and `internal` responses are different from the baseline.

They should be manually validated.

## 12.3 A Better Analysis Strategy

Compare multiple characteristics:

1. Status code.
2. Response length.
3. Redirect destination.
4. Content type.
5. Page title or response body.
6. Authentication behavior.

The more independent indicators you examine, the more reliable your interpretation becomes.

---

# 13. Pattern-Based Advanced Workflows

Patterns can expand candidate values before fuzzing.

Example pattern file:

```text
{GOBUSTER}
{GOBUSTER}-admin
{GOBUSTER}-dev
admin-{GOBUSTER}
```

Command:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w applications.txt \
  -p patterns.txt
```

## 13.1 Pattern Expansion and Fuzz Substitution

These are two separate operations:

- `{GOBUSTER}` transforms wordlist entries using a pattern file.
- `FUZZ` marks the request location where Gobuster substitutes the generated candidate.

Example:

```text
Wordlist entry: portal
Pattern: {GOBUSTER}-admin
Generated candidate: portal-admin
URL: http://127.0.0.1:8080/FUZZ
Final URL: http://127.0.0.1:8080/portal-admin
```

## 13.2 Candidate Count

If a wordlist contains 100 entries and a pattern file contains 5 lines:

\[
100 \times 5 = 500
\]

The theoretical candidate count is 500.

Avoid creating large pattern files without a clear reason.

---

# 14. Request Management and Performance

Advanced fuzzing can generate significant traffic.

The number of requests depends on:

- Wordlist size.
- Pattern count.
- Number of test runs.
- Thread count.
- Network latency.
- Server response time.
- Retries and errors.

## 14.1 Thread Control

Gobuster uses `-t` to configure concurrency.

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w paths.txt \
  -t 5
```

A smaller thread count is often appropriate when testing a fragile application.

## 14.2 Request Delay

Gobuster's global `-d` option specifies a delay between requests per thread.

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w paths.txt \
  -t 3 \
  -d 500ms
```

The delay is expressed as a Go duration.

## 14.3 Controlled Execution

A professional approach:

1. Start with a small wordlist.
2. Use a low thread count.
3. Observe server behavior.
4. Check for rate limiting.
5. Adjust the delay when appropriate.
6. Expand the test only when necessary.

Do not increase concurrency simply to finish faster.

---

# 15. Debugging Advanced Fuzzing

When results look unexpected, inspect the request configuration.

## 15.1 Enable Debug Output

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w paths.txt \
  --debug
```

Debug output can help inspect request behavior and diagnose problems.

## 15.2 Verify the Installed Version

```bash
gobuster version
```

## 15.3 Inspect Fuzz Mode Help

```bash
gobuster fuzz --help
```

## 15.4 Common Debugging Questions

- Is `FUZZ` present in the intended request location?
- Does the wordlist contain the expected values?
- Is the HTTP method correct?
- Is the request body valid?
- Is the Content-Type header appropriate?
- Is authentication configured correctly?
- Is the server returning a custom error response?
- Is the target reachable?

---

# 16. Practical Scenarios

All examples below use local or explicitly authorized targets.

## Scenario 1 — API Query Testing

Target:

```text
http://127.0.0.1:8080/api/search?id=FUZZ
```

Wordlist:

```text
1
2
10
100
admin
test
```

Command:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/search?id=FUZZ" \
  -w identifiers.txt
```

Objective:

Identify differences in application responses for different identifiers.

## Scenario 2 — Environment Header Testing

Command:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
  -H "X-Environment: FUZZ" \
  -w environments.txt
```

Objective:

Observe whether the application behaves differently for different environment values.

## Scenario 3 — JSON API Testing

Command:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/search" \
  -m POST \
  -H "Content-Type: application/json" \
  -B '{"query":"FUZZ"}' \
  -w search-terms.txt
```

Objective:

Observe how the API handles different query values.

## Scenario 4 — Authenticated Endpoint Testing

Command:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/profile?id=FUZZ" \
  -c "session=YOUR_TEST_SESSION" \
  -w identifiers.txt
```

Objective:

Compare responses from an authenticated session.

## Scenario 5 — Host Header Testing

Command:

```bash
gobuster fuzz \
  -u "http://192.0.2.10/" \
  -H "Host: FUZZ.example.test" \
  -w subdomains.txt
```

Objective:

Investigate host-based application routing.

## Scenario 6 — Combined URL and Header Testing

Command:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/search?q=FUZZ" \
  -H "X-Test-Value: FUZZ" \
  -w values.txt
```

Objective:

Test whether the same candidate value produces consistent behavior across two request locations.

---

# 17. Professional Assessment Workflow

A professional fuzzing assessment should be reproducible.

## Phase 1 — Scope Definition

```text
Target:
Authorized Scope:
Assessment Objective:
Allowed HTTP Methods:
Testing Restrictions:
```

## Phase 2 — Application Reconnaissance

Identify:

- Main endpoints.
- Authentication requirements.
- Input locations.
- Expected request formats.
- Normal application responses.

## Phase 3 — Wordlist Selection

Choose a wordlist based on the input location.

Examples:

```text
paths.txt
parameters.txt
identifiers.txt
environments.txt
search-terms.txt
```

## Phase 4 — Request Design

Document:

```text
HTTP Method:
Target URL:
Headers:
Cookies:
Authentication:
Request Body:
Fuzz Location:
```

## Phase 5 — Baseline Collection

Record normal and invalid-input responses.

## Phase 6 — Controlled Fuzzing

Begin with a small candidate set.

## Phase 7 — Response Analysis

Compare:

- Status codes.
- Response lengths.
- Redirects.
- Content types.
- Response bodies.

## Phase 8 — Manual Validation

Reproduce interesting results independently.

## Phase 9 — Reporting

Document:

```text
Finding:
Target:
Request:
Input:
Observed Response:
Baseline:
Difference:
Manual Validation:
Impact:
Evidence:
Conclusion:
```

---

# 18. Common Mistakes

## Mistake 1 — Assuming Multiple FUZZ Markers Are Independent

Multiple `FUZZ` markers use the same candidate value.

They are not separate wordlist variables.

## Mistake 2 — Using the Wrong Request-Body Option

For current Gobuster releases, use:

```bash
-B '{"query":"FUZZ"}'
```

Do not confuse it with the global delay option `-d`.

## Mistake 3 — Forgetting Content-Type

When sending JSON, specify:

```http
Content-Type: application/json
```

Otherwise, the application may not interpret the body as intended.

## Mistake 4 — Ignoring Baseline Responses

A response that looks successful may be the application's generic error page.

Always establish a baseline.

## Mistake 5 — Treating HTTP 200 as Proof of Success

HTTP 200 only indicates that the server returned a successful HTTP response.

It does not guarantee that the requested resource exists or that the application accepted the input.

## Mistake 6 — Using Excessive Threads

High concurrency can create unnecessary load and trigger rate limiting.

Start conservatively.

## Mistake 7 — Ignoring Authentication

A protected endpoint may return the same unauthorized response for every candidate.

Confirm authentication before interpreting results.

## Mistake 8 — Using an Inappropriate Wordlist

A wordlist should match the input being tested.

A directory wordlist is not necessarily suitable for testing numeric identifiers or application roles.

---

# 19. Troubleshooting

## 19.1 No Interesting Results

Possible causes:

- Incorrect endpoint.
- Wrong fuzzing location.
- Unsuitable wordlist.
- Missing authentication.
- Incorrect HTTP method.
- Generic application responses.

Review the request design before changing the wordlist.

## 19.2 Every Response Looks Identical

Possible causes:

- Custom 404 handling.
- Application fallback routing.
- Authentication redirects.
- Generic API error responses.

Compare the results against a baseline.

## 19.3 JSON Requests Fail

Check:

- JSON syntax.
- Quotation marks.
- Content-Type.
- Request method.
- Endpoint requirements.

## 19.4 Host Header Tests Fail

Check:

- Target IP.
- Port.
- DNS or routing configuration.
- Host header format.
- Whether the server supports virtual hosting.

## 19.5 Too Many Requests

Reduce:

- Wordlist size.
- Pattern count.
- Thread count.

Increase the delay when necessary.

## 19.6 Command Options Do Not Work

Inspect the installed release:

```bash
gobuster version
gobuster fuzz --help
```

CLI options can change between releases.

---

# 20. Practical Exercises

## Exercise 1 — URL Fuzzing

Construct a command that tests:

```text
http://127.0.0.1:8080/api/FUZZ
```

using:

```text
endpoints.txt
```

## Exercise 2 — Query Parameter Names

Construct a command that tests parameter names in:

```text
http://127.0.0.1:8080/search?FUZZ=test
```

## Exercise 3 — Header Fuzzing

Construct a command that tests:

```http
X-Environment: FUZZ
```

using:

```text
environments.txt
```

## Exercise 4 — JSON Body Fuzzing

Construct a POST command for:

```json
{
  "role": "FUZZ"
}
```

## Exercise 5 — Authentication

Construct a command that sends a static bearer token in the Authorization header while fuzzing an identifier in the URL.

## Exercise 6 — HTTP Methods

Write separate commands to test an authorized endpoint using:

- GET
- POST
- OPTIONS

Explain why separate tests may be useful.

## Exercise 7 — Baseline Analysis

Given:

| Candidate | Status | Length |
|---|---:|---:|
| Random | 200 | 1200 |
| Admin | 200 | 1200 |
| API | 200 | 2400 |
| Internal | 403 | 850 |

Which results should be investigated further, and why?

## Exercise 8 — Performance

You have:

```text
Wordlist: 5,000 entries
Patterns: 4
Threads: 50
```

Calculate the theoretical candidate count.

Explain why the thread count should be selected carefully.

## Exercise 9 — Combined Fuzzing

Construct a command that uses the same candidate in:

- URL query parameter.
- Custom HTTP header.

Explain why this is not independent two-variable fuzzing.

## Exercise 10 — Mini Assessment

Prepare a complete test plan:

```text
Target:
Scope:
Objective:

HTTP Method:
URL:
Headers:
Authentication:
Request Body:

Wordlist:
Pattern File:

Baseline:
Expected Behavior:
Observed Behavior:

Interesting Results:
Manual Validation:
Conclusion:
```

---

# 21. Knowledge Check

**Question 1:** What is the primary purpose of advanced fuzzing?

A) Only discover directories  
B) Test multiple application input locations systematically  
C) Replace DNS enumeration  
D) Generate screenshots

**Question 2:** Can Gobuster use `FUZZ` in URL, headers, and request body?

A) Yes  
B) No

**Question 3:** What happens when the same candidate is used in multiple `FUZZ` locations?

A) Each location gets a different random value  
B) The same candidate is substituted into each location  
C) Gobuster ignores the second marker  
D) The request is automatically split

**Question 4:** Which option specifies the HTTP method?

A) `-m`  
B) `-p`  
C) `-t`  
D) `-o`

**Question 5:** Which option specifies the request body in current Gobuster Fuzz Mode?

A) `-d`  
B) `-B`  
C) `-H`  
D) `-c`

**Question 6:** What is the purpose of a baseline?

A) Increase thread count  
B) Establish normal response behavior for comparison  
C) Generate a wordlist  
D) Change the HTTP method

**Question 7:** Does HTTP 200 guarantee that a resource exists?

A) Yes  
B) No

**Question 8:** What does `-H` specify?

A) HTTP headers  
B) HTTP method  
C) Wordlist  
D) Output file

**Question 9:** Why should concurrency be controlled?

A) To reduce unnecessary load and rate limiting  
B) To disable authentication  
C) To change response codes  
D) To generate more patterns

**Question 10:** What should happen after an interesting response is discovered?

A) Immediately report it as a vulnerability  
B) Manually validate and document it  
C) Ignore the baseline  
D) Increase threads automatically

---

# 22. Summary

In this lesson, we explored advanced Gobuster Fuzz Mode workflows.

We covered:

- Advanced fuzzing methodology.
- Multiple request input locations.
- URL path and query testing.
- Header fuzzing.
- Request-body fuzzing.
- HTTP method testing.
- Basic authentication and cookies.
- Host header fuzzing.
- Response analysis.
- Filtering and false positive reduction.
- Baseline comparison.
- Pattern-based workflows.
- Request management.
- Debugging and troubleshooting.
- Professional assessment methodology.

The central principle is:

**Advanced fuzzing is not simply about generating more requests. It is about designing meaningful tests, understanding application behavior, and validating unusual responses.**

---

# 23. Final Key Takeaways

✓ Gobuster Fuzz Mode supports substitution in URLs, headers, and request bodies.

✓ Multiple `FUZZ` markers use the same candidate value.

✓ Independent variables require separate test strategies or a more specialized tool.

✓ `-m` specifies the HTTP method.

✓ `-B` specifies the request body in current Fuzz Mode.

✓ `-H` supplies custom HTTP headers.

✓ Authentication can change application responses.

✓ Host header fuzzing can investigate virtual host routing.

✓ Baseline comparison helps reduce false positives.

✓ HTTP status codes and response lengths should be interpreted together.

✓ Thread count and request delay should be controlled.

✓ Interesting responses must be manually validated.

---

# 24. What's Next?

Part 04 — Fuzzing is now complete.

You have studied:

1. Fuzz Mode Introduction
2. FUZZ Keyword
3. URL Fuzzing
4. Header Fuzzing
5. Body and POST Fuzzing
6. Pattern-Based Fuzzing
7. Advanced Fuzzing

In the next part, we will explore cloud storage and TFTP enumeration.

You will learn how Gobuster interacts with Amazon S3, Google Cloud Storage, and TFTP services.

**Next Lesson:** `29_S3_Mode.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Official Gobuster README — Fuzz Mode](https://github.com/OJ/gobuster/blob/master/README.md)
- [Gobuster HTTP Client Implementation](https://github.com/OJ/gobuster/blob/master/libgobuster/http.go)
- [Gobuster Global Options](https://github.com/OJ/gobuster/blob/master/cli/options.go)
- [Gobuster Releases](https://github.com/OJ/gobuster/releases)
- [Kali Linux Gobuster Documentation](https://www.kali.org/tools/gobuster/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

