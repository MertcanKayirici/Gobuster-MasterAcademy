

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 09 — Response Length Analysis

---

## Course Information

**Course Number:** 09

**Module:** Part 02 — Directory Enumeration

**Difficulty:** Intermediate

**Estimated Reading Time:** 30–35 minutes

**Prerequisites:**

- Basic HTTP knowledge.
- Directory Mode fundamentals.
- Basic Directory Scanning.
- HTTP Status Code Filtering.

**Tool:** Gobuster

**Category:** HTTP Response Analysis

---

# Table of Contents

1. Introduction
2. Understanding HTTP Response Length
3. Why Response Length Matters
4. Response Length in Gobuster
5. The `-l` Option
6. The `--exclude-length` Option
7. Identifying Soft 404 Responses
8. Comparing HTTP Responses
9. Combining Length and Status Code Filtering
10. Practical Analysis Scenarios
11. Limitations of Response Length Analysis
12. Troubleshooting
13. Common Mistakes
14. Practical Exercises
15. Knowledge Check

---

# 1. Introduction

During directory enumeration, Gobuster analyzes HTTP responses to identify potentially interesting resources.

However, HTTP status codes alone are not always sufficient.

Consider the following responses:

```text
/admin       (Status: 200)
/login       (Status: 200)
/random      (Status: 200)
```

All three paths return HTTP 200.

Does this mean all three resources exist?

Not necessarily.

Some applications return the same generic error page for every nonexistent path. This behavior can create misleading enumeration results.

Response length analysis provides another way to compare HTTP responses.

In this lesson, you will learn how to:

- Understand HTTP response body length.
- Display response lengths in Gobuster.
- Exclude responses with specific lengths.
- Identify possible soft 404 behavior.
- Compare candidate resources.
- Combine response length and status code filtering.
- Understand the limitations of length-based analysis.

---

# 2. Understanding HTTP Response Length

An HTTP response contains several components.

A simplified response looks like this:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1250

<html>
  <body>
    <h1>Welcome</h1>
  </body>
</html>
```

Important components include:

| Component | Description |
|---|---|
| Status Line | Contains the HTTP status code |
| Headers | Provide response metadata |
| Body | Contains the response content |

Response length analysis focuses on the size of the response body.

For example:

```text
/admin       1250 bytes
/login       1850 bytes
/random      1250 bytes
```

The matching lengths of `/admin` and `/random` may indicate similar response behavior.

However, matching lengths do not prove that the responses contain identical content.

---

# 3. Why Response Length Matters

Response length can help identify patterns that are difficult to recognize through status codes alone.

## 3.1 Detecting Generic Error Pages

Imagine an application that returns the following responses:

```text
/random1     Status: 200
/random2     Status: 200
/random3     Status: 200
```

Each response contains the same generic page.

The server may be using HTTP 200 even when the requested resource does not exist.

This is a possible soft 404 behavior.

If the responses have similar lengths, that can provide an additional clue.

## 3.2 Distinguishing Different Responses

Example:

| Path | Status | Body Length |
|---|---:|---:|
| `/admin` | 200 | 1450 |
| `/login` | 200 | 2100 |
| `/dashboard` | 302 | 0 |
| `/random123` | 200 | 1450 |

The `/random123` response has the same length as `/admin`.

This does not automatically mean both responses are identical.

It does suggest that they should be compared more closely.

## 3.3 Benefits

Response length analysis can help:

- Identify repeated response patterns.
- Detect possible generic error pages.
- Reduce repetitive results.
- Compare candidate resources.
- Improve manual validation.

---

# 4. Response Length in Gobuster

Gobuster Directory Mode provides options for working with response lengths.

The two important options are:

| Option | Purpose |
|---|---|
| `-l` | Display response body length in results |
| `--exclude-length` | Exclude responses with specified body lengths |

These options support different tasks.

- `-l` helps you observe response lengths.
- `--exclude-length` helps remove responses matching known lengths.

Always verify available options with your installed version:

```bash
gobuster dir --help
```

---

# 5. The `-l` Option

The `-l` option includes response body length in Gobuster's output.

## 5.1 Basic Syntax

```bash
gobuster dir \
  -u TARGET_URL \
  -w WORDLIST \
  -l
```

## 5.2 Example

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -l
```

Illustrative output:

```text
/admin       (Status: 200) [Size: 1450]
/login       (Status: 200) [Size: 2100]
/dashboard   (Status: 302) [Size: 0]
/random      (Status: 200) [Size: 1450]
```

The displayed size helps you compare responses.

## 5.3 Interpreting the Output

Consider:

```text
/admin       [Size: 1450]
/random      [Size: 1450]
```

Possible explanations:

- Both responses contain the same generic page.
- Both pages have different content with equal lengths.
- The application uses a shared response template.
- Dynamic content happens to produce equal-sized responses.

The next step is to inspect the actual response bodies.

## 5.4 When Should You Use `-l`?

Use it when:

- You suspect soft 404 behavior.
- Many paths return the same status code.
- You want to compare candidate responses.
- You need additional information during result analysis.

---

# 6. The `--exclude-length` Option

The `--exclude-length` option excludes responses with specified body lengths.

It can help reduce repetitive output when you have identified a generic response length.

## 6.1 Basic Syntax

```bash
gobuster dir \
  -u TARGET_URL \
  -w WORDLIST \
  --exclude-length LENGTH
```

## 6.2 Example

Suppose your baseline testing indicates that nonexistent paths consistently return a body length of 1450 bytes.

You can exclude that length:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  --exclude-length 1450
```

Responses matching that configured length are excluded from the results.

## 6.3 Excluding Multiple Lengths

You can specify multiple lengths:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  --exclude-length 1450,1600,1800
```

This can be useful when the application returns multiple known generic response sizes.

## 6.4 Excluding a Length Range

Gobuster also supports length ranges in its exclusion configuration.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  --exclude-length 1400-1500
```

This excludes responses whose body lengths fall within the specified range.

Check the installed version's help output to confirm the accepted syntax.

## 6.5 Important Warning

Do not exclude response lengths without first understanding what they represent.

A legitimate application page may have the same length as a generic error page.

Excluding a length can therefore hide valid findings.

---

# 7. Identifying Soft 404 Responses

Soft 404 behavior is one of the main reasons response length analysis is useful.

## 7.1 What Is a Soft 404?

A soft 404 occurs when an application returns a response that appears successful even though the requested resource does not exist.

Example:

```text
/admin       200
/login       200
/random123   200
```

The server may be returning the same fallback page for every unknown path.

## 7.2 Establishing a Baseline

Before filtering results, request a random path that should not exist.

```bash
curl -i http://127.0.0.1:8080/random-path-12345
```

Record:

- Status code.
- Content type.
- Response body.
- Response length.
- Redirect behavior.

Then compare it with a candidate path:

```bash
curl -i http://127.0.0.1:8080/admin
```

## 7.3 Comparing Response Lengths

Example baseline:

```text
Random path:
Status: 200
Length: 1450
```

Candidate response:

```text
/admin:
Status: 200
Length: 1450
```

This is a reason to investigate further.

It is not sufficient evidence to classify `/admin` as nonexistent.

## 7.4 Compare Response Bodies

Response length is only a numerical measurement.

Two responses can have the same length but completely different content.

For a more reliable comparison, inspect the response body:

```bash
curl -s http://127.0.0.1:8080/admin
```

Compare it with:

```bash
curl -s http://127.0.0.1:8080/random-path-12345
```

Look for:

- Generic error messages.
- Shared page templates.
- Identical content.
- Different application functionality.
- Redirect or authentication messages.

---

# 8. Comparing HTTP Responses

Response comparison is an important manual validation technique.

## 8.1 Inspect Response Headers

```bash
curl -i http://127.0.0.1:8080/admin
```

The `-i` option displays response headers and the body.

## 8.2 Display Only Headers

```bash
curl -I http://127.0.0.1:8080/admin
```

This sends a HEAD request.

Remember that some applications handle HEAD requests differently from GET requests.

For an accurate comparison with Gobuster's GET-based enumeration, inspect the GET response as well.

## 8.3 Save Response Bodies

Save a candidate response:

```bash
curl -s http://127.0.0.1:8080/admin -o admin-response.html
```

Save a baseline response:

```bash
curl -s http://127.0.0.1:8080/random-path-12345 -o baseline-response.html
```

Compare the files:

```bash
diff -u baseline-response.html admin-response.html
```

This can reveal whether the responses contain meaningful differences.

## 8.4 Calculate Body Size

On Linux / WSL:

```bash
wc -c admin-response.html
```

On Windows PowerShell:

```powershell
(Get-Item .\admin-response.html).Length
```

These commands help measure the saved response body.

The exact value may differ from other tools if compression, transfer encoding, or response processing changes how the body is represented.

---

# 9. Combining Length and Status Code Filtering

Response length analysis can be combined with status code filtering.

## 9.1 Display Response Lengths

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -l \
  -b 404
```

This displays response lengths while excluding HTTP 404 responses.

## 9.2 Focus on Selected Status Codes

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -s 200,403 \
  -b "" \
  -l
```

This focuses on HTTP 200 and 403 responses while displaying response lengths.

## 9.3 Exclude a Known Generic Response Length

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  --exclude-length 1450 \
  -l
```

This excludes responses with the specified length while retaining length information for displayed results.

Use a length obtained from baseline testing rather than an arbitrary value.

---

# 10. Practical Analysis Scenarios

All examples use an authorized local lab.

## Scenario A — Identify Repeated Response Lengths

Run:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -l
```

Record:

- Paths.
- Status codes.
- Response lengths.

Look for repeated lengths.

Investigate whether they represent generic application responses.

## Scenario B — Establish a Soft 404 Baseline

Request an unlikely path:

```bash
curl -i http://127.0.0.1:8080/not-a-real-resource-98765
```

Record the response characteristics.

Compare them with a discovered candidate.

## Scenario C — Exclude a Known Generic Length

If the baseline response length is consistently 1450 bytes:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  --exclude-length 1450
```

Compare the results with the original scan.

## Scenario D — Preserve Evidence

Run:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -l \
  -o response-analysis.txt
```

Save the output for later comparison.

---

# 11. Limitations of Response Length Analysis

Response length analysis is useful, but it has important limitations.

## 11.1 Equal Length Does Not Mean Equal Content

Two different pages can contain the same number of bytes.

Therefore, matching lengths do not prove identical responses.

## 11.2 Dynamic Content

Some applications generate content dynamically.

Examples include:

- Timestamps.
- Session identifiers.
- User-specific messages.
- Randomized content.
- Dynamic advertisements.

These can change response length between requests.

## 11.3 Compression

HTTP compression can change the amount of data transferred.

Be careful when comparing measurements from different tools or request configurations.

## 11.4 Authentication

An authenticated request may produce a different response from an unauthenticated request.

## 11.5 Application Routing

Some applications route unknown paths to a common page.

This can create identical or similar responses even when the requested resources are unrelated.

## 11.6 Filtering Can Hide Valid Resources

If a valid page happens to have the same length as a generic response, excluding that length can hide it.

Always preserve the original scan output before applying additional filters.

---

# 12. Troubleshooting

## Problem 1 — Response Lengths Are Identical

Possible explanations:

- Generic application response.
- Shared page template.
- Identical response content.
- Coincidentally equal body sizes.

Compare the actual response bodies.

## Problem 2 — No Results After Excluding Lengths

Possible causes:

- The excluded length matches most target responses.
- The target returns generic pages.
- The configured length is too broad.
- The application has dynamic behavior.

Repeat the scan without the exclusion and compare.

## Problem 3 — Response Length Changes Between Requests

Possible causes:

- Dynamic content.
- Session-specific responses.
- Changing application state.
- Compression differences.

Capture multiple baseline responses before choosing an exclusion value.

## Problem 4 — `--exclude-length` Is Rejected

Check:

```bash
gobuster dir --help
```

Confirm that the installed version supports the syntax you are using.

## Problem 5 — Filtering Hides Interesting Results

Review the original output.

Remove the length exclusion and inspect the hidden candidates manually.

---

# 13. Common Mistakes

## Mistake 1 — Treating Equal Length as Identical Content

Length is a measurement, not a content comparison.

## Mistake 2 — Excluding Lengths Without Baseline Testing

Always establish the application's normal response behavior first.

## Mistake 3 — Ignoring Dynamic Responses

Repeated requests may produce different lengths.

## Mistake 4 — Using HEAD Requests as the Only Evidence

HEAD and GET may be handled differently by the application.

## Mistake 5 — Deleting Original Results

Preserve the unfiltered scan output.

## Mistake 6 — Assuming Soft 404 Is Always HTTP 200

Applications can use different status codes and response patterns.

## Mistake 7 — Reporting Findings Based Only on Response Size

Validate candidate resources using multiple response characteristics.

---

# 14. Practical Exercises

## Exercise 1 — Enable Response Length Display

Run:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -l
```

Record the response lengths.

## Exercise 2 — Establish a Baseline

Request three different random paths:

```bash
curl -i http://127.0.0.1:8080/random-a-123
```

```bash
curl -i http://127.0.0.1:8080/random-b-456
```

```bash
curl -i http://127.0.0.1:8080/random-c-789
```

Compare their:

- Status codes.
- Response lengths.
- Response bodies.

## Exercise 3 — Compare a Candidate

Choose one candidate discovered by Gobuster.

Compare its response with the random-path baseline.

Explain whether the responses appear similar or different.

## Exercise 4 — Use Length Exclusion

If you identify a consistent generic response length, test:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  --exclude-length LENGTH
```

Replace `LENGTH` with the measured value.

Compare the filtered results with your original scan.

## Exercise 5 — Preserve Original Evidence

Run a scan with `-l` and save the output:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -l \
  -o original-results.txt
```

Create a separate output for your filtered scan.

Explain why keeping both files is useful.

## Exercise 6 — Write a Response Analysis Report

Document:

- Target URL.
- Wordlist.
- Baseline response.
- Candidate response.
- Status codes.
- Response lengths.
- Body comparison.
- Filtering configuration.
- Final conclusion.

---

# 15. Knowledge Check

1. What is HTTP response length?
2. Why is response length useful during directory enumeration?
3. What does the `-l` option do?
4. What does `--exclude-length` do?
5. What is a soft 404 response?
6. Why can two different pages have the same response length?
7. Why should you establish a baseline before excluding response lengths?
8. How can dynamic content affect response length?
9. Why should you compare response bodies?
10. Why should original scan results be preserved?

---

# Summary

In this lesson, you learned how to use response length analysis during Gobuster Directory Mode scans.

You explored the `-l` and `--exclude-length` options, examined soft 404 behavior, compared HTTP response bodies, and combined length analysis with status code filtering.

Most importantly, you learned that response length is a useful indicator, but not definitive proof that a resource exists or does not exist.

---

# Final Key Takeaways

✓ Use `-l` to display response body lengths.

✓ Use `--exclude-length` to exclude known response lengths.

✓ Establish a baseline before applying length exclusions.

✓ Investigate repeated response lengths.

✓ Compare response bodies, not just numerical sizes.

✓ Consider dynamic content and compression.

✓ Preserve original scan results.

✓ Validate every meaningful candidate before reporting it.

---

# What's Next?

In the next lesson, we will explore authentication and cookies in Gobuster Directory Mode.

You will learn how authentication affects enumeration, how to provide cookies, and how to investigate resources that require an authenticated session.

**Next Lesson:** `10_Authentication_and_Cookies.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster Official README](https://github.com/OJ/gobuster/blob/master/README.md)
- [Gobuster Directory Mode Source](https://github.com/OJ/gobuster/tree/master/gobusterdir)
- [MDN — HTTP Messages](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Messages)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

