

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 08 — Status Code Filtering

---

## Course Information

**Course Number:** 08

**Module:** Part 02 — Directory Enumeration

**Difficulty:** Intermediate

**Estimated Reading Time:** 30–35 minutes

**Prerequisites:**

- Basic HTTP knowledge.
- Directory Mode fundamentals.
- Basic Directory Scanning.
- HTTP Status Codes.

**Tool:** Gobuster

**Category:** HTTP Response Filtering

---

# Table of Contents

1. Introduction
2. Understanding HTTP Status Codes
3. Why Status Code Filtering Matters
4. Gobuster Status Code Options
5. Positive Status Code Filtering
6. Negative Status Code Filtering
7. Default Filtering Behavior
8. Understanding `-s` and `-b`
9. Combining Status Codes with Other Options
10. Soft 404 Responses
11. Practical Filtering Scenarios
12. Troubleshooting
13. Common Mistakes
14. Practical Exercises
15. Knowledge Check

---

# 1. Introduction

During directory enumeration, Gobuster sends HTTP requests and analyzes the responses returned by the target server.

A web server can respond with different HTTP status codes depending on whether a resource exists, requires authentication, redirects the client, or cannot be accessed.

However, a large scan can produce many responses that are not relevant to the current discovery objective.

Status code filtering helps control which responses Gobuster displays.

In this lesson, you will learn how to:

- Understand HTTP status codes during enumeration.
- Filter responses using Gobuster.
- Use positive and negative status code lists.
- Understand default filtering behavior.
- Identify filtering mistakes.
- Recognize misleading responses.
- Build practical filtering configurations.

---

# 2. Understanding HTTP Status Codes

HTTP status codes are three-digit values returned by a server to describe the result of an HTTP request.

They are divided into five major categories.

| Range | Category | Meaning |
|---|---|---|
| 100–199 | Informational | Request processing information |
| 200–299 | Success | Request was successfully handled |
| 300–399 | Redirection | Further action or redirection |
| 400–499 | Client Error | Request could not be fulfilled |
| 500–599 | Server Error | Server encountered an error |

## 2.1 Common Status Codes

| Status Code | Meaning | Enumeration Context |
|---|---|---|
| `200` | OK | Successful response |
| `201` | Created | Resource creation response |
| `204` | No Content | Successful response without body |
| `301` | Moved Permanently | Permanent redirect |
| `302` | Found | Temporary redirect |
| `307` | Temporary Redirect | Redirect preserving request method |
| `308` | Permanent Redirect | Permanent redirect preserving request method |
| `400` | Bad Request | Request rejected |
| `401` | Unauthorized | Authentication required or missing |
| `403` | Forbidden | Access denied |
| `404` | Not Found | Resource not found |
| `405` | Method Not Allowed | HTTP method not supported |
| `429` | Too Many Requests | Rate limiting |
| `500` | Internal Server Error | Server-side error |
| `503` | Service Unavailable | Service temporarily unavailable |

These codes provide useful information, but they do not independently prove that a resource exists or is vulnerable.

## 2.2 Why Status Codes Matter

Consider the following responses:

```text
/admin       403
/login       200
/dashboard   302
/backup      404
```

Each response represents different server behavior.

A tester may want to focus on successful responses, investigate redirects, or examine access-denied resources.

Filtering makes this possible.

---

# 3. Why Status Code Filtering Matters

Imagine a wordlist containing 10,000 entries.

The server returns many responses, including:

```text
200
301
302
403
404
```

Displaying every response can make analysis difficult.

Status code filtering helps reduce unnecessary output.

## 3.1 Filtering Benefits

- Reduces irrelevant output.
- Makes interesting responses easier to identify.
- Helps focus on specific response categories.
- Improves result review.
- Supports repeatable enumeration workflows.

## 3.2 Filtering Limitations

Filtering can also hide useful information.

For example:

- A `403` response may indicate an access restriction worth investigating.
- A `302` response may reveal an authentication flow.
- A `401` response may indicate a protected resource.
- A `404` response may help establish baseline behavior.

Filtering should support investigation, not replace it.

---

# 4. Gobuster Status Code Options

Gobuster Directory Mode provides two important options.

| Option | Purpose |
|---|---|
| `-s` | Specifies positive status codes to include |
| `-b` | Specifies status codes to exclude |

## 4.1 Positive Status Code Filtering

Positive filtering tells Gobuster which status codes should be considered relevant for display.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -s 200,301,302
```

This configuration focuses on responses with the specified status codes.

## 4.2 Negative Status Code Filtering

Negative filtering specifies status codes that should be excluded.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -b 404
```

This excludes responses with status code `404`.

## 4.3 Important Compatibility Rule

In Gobuster Directory Mode, the positive status code list and negative status code list are alternative filtering configurations.

When specifying positive status codes, clear the default blacklist where required:

```bash
-b ""
```

For example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -s 200,301,302 \
  -b ""
```

Always verify the behavior against the installed version:

```bash
gobuster dir --help
```

---

# 5. Positive Status Code Filtering

Positive filtering is useful when you want to focus on specific response codes.

## 5.1 Include HTTP 200

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -s 200 \
  -b ""
```

This configuration focuses on HTTP 200 responses.

## 5.2 Include Successful and Redirect Responses

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -s 200,301,302 \
  -b ""
```

This allows you to review successful responses and common redirects.

## 5.3 Include Access-Control Responses

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -s 200,301,302,401,403 \
  -b ""
```

This configuration also includes authentication and access-denied responses.

It can be useful when investigating protected application resources.

## 5.4 When Should You Use Positive Filtering?

Use it when:

- You have a clear response analysis objective.
- You want to focus on a known set of status codes.
- You understand which responses may be important.
- You have already established the target's normal behavior.

---

# 6. Negative Status Code Filtering

Negative filtering excludes selected responses.

## 6.1 Exclude HTTP 404

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -b 404
```

This is useful when nonexistent paths consistently return HTTP 404.

## 6.2 Exclude Multiple Status Codes

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -b 404,400
```

This excludes both `404` and `400` responses.

## 6.3 When Should You Use Negative Filtering?

Use it when:

- You have identified responses that are not useful.
- You understand the target's baseline behavior.
- You want to reduce repetitive output.
- You need to focus on other response categories.

Do not automatically exclude every error response.

Some error responses can contain useful assessment information.

---

# 7. Default Filtering Behavior

Gobuster Directory Mode has default status code filtering behavior.

In commonly used configurations, the default blacklist excludes HTTP `404`.

This means the scanner normally avoids displaying standard not-found responses.

However, defaults and available options should always be checked against the installed Gobuster version.

Inspect the current configuration:

```bash
gobuster dir --help
```

## 7.1 Why Defaults Matter

Suppose you execute:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt
```

You may see:

```text
/admin       (Status: 403)
/login       (Status: 200)
```

You may not see:

```text
/random      (Status: 404)
```

This does not mean Gobuster failed to send the request.

It may simply mean the response was filtered.

## 7.2 Clear the Default Blacklist

When you want to use a positive status code list, you may need to explicitly clear the default blacklist:

```bash
-b ""
```

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -s 200,403 \
  -b ""
```

---

# 8. Understanding `-s` and `-b`

The two options serve different purposes.

| Feature | `-s` | `-b` |
|---|---|---|
| Filtering type | Positive | Negative |
| Purpose | Include selected codes | Exclude selected codes |
| Example | `-s 200,403` | `-b 404,400` |
| Typical use | Focus on specific responses | Remove known irrelevant responses |

## 8.1 Example Comparison

Imagine the server returns:

```text
/admin       403
/login       200
/dashboard   302
/backup      404
/api         401
```

**Positive filtering:**

```bash
-s 200,403
```

Focuses on:

```text
/admin       403
/login       200
```

**Negative filtering:**

```bash
-b 404
```

Excludes the standard not-found response while retaining other status codes.

## 8.2 Selecting the Right Approach

Ask yourself:

- Do I know which status codes I want to see?
- Do I only want to remove a known irrelevant response?
- Could an excluded response contain useful information?
- Have I checked the target's baseline behavior?

The answers should determine your filtering strategy.

---

# 9. Combining Status Codes with Other Options

Status code filtering can be combined with other Directory Mode options.

## 9.1 Filtering with Extensions

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w files.txt \
  -x php,html,txt \
  -s 200,301,302 \
  -b ""
```

This tests multiple extensions while focusing on selected response codes.

## 9.2 Filtering with Threads

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -b 404 \
  -t 5
```

This excludes HTTP 404 responses and uses five threads.

## 9.3 Filtering with Output Files

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -s 200,403 \
  -b "" \
  -o filtered-results.txt
```

This saves the filtered results.

Remember that the output reflects the filtering configuration used during the scan.

---

# 10. Soft 404 Responses

One of the most important problems in directory enumeration is soft 404 behavior.

A soft 404 occurs when an application returns a response that looks successful even though the requested resource does not exist.

Example:

```text
/admin       200
/login       200
/random123   200
```

All three paths return HTTP 200.

However, the application may be returning the same generic error page for nonexistent paths.

## 10.1 Why This Is a Problem

Gobuster primarily analyzes HTTP responses.

If the application returns identical status codes for existing and nonexistent paths, status code filtering alone cannot distinguish them.

## 10.2 Investigating Soft 404 Behavior

Request a path that is highly unlikely to exist:

```bash
curl -i http://127.0.0.1:8080/this-path-should-not-exist-12345
```

Compare its response with a discovered candidate:

```bash
curl -i http://127.0.0.1:8080/admin
```

Inspect:

- Status code.
- Response length.
- Response body.
- Redirect behavior.
- Content type.

If both responses are effectively identical, the result may be a false positive.

## 10.3 Response Length Filtering

Gobuster provides response length filtering options.

For example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  --exclude-length 1234
```

This excludes responses with the specified body length.

The actual length must be determined from the target's behavior.

Do not copy an arbitrary length value and assume it will work for another application.

---

# 11. Practical Filtering Scenarios

All examples below use the local lab target.

## Scenario A — Focus on Successful Responses

**Objective:** Display HTTP 200 responses.

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -s 200 \
  -b ""
```

## Scenario B — Investigate Redirects

**Objective:** Include successful and redirect responses.

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -s 200,301,302 \
  -b ""
```

## Scenario C — Investigate Protected Resources

**Objective:** Include responses associated with authentication and access restrictions.

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -s 200,401,403 \
  -b ""
```

## Scenario D — Remove Standard Not Found Responses

**Objective:** Exclude HTTP 404.

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -b 404
```

## Scenario E — Save Focused Results

**Objective:** Preserve selected response categories.

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -s 200,301,302,403 \
  -b "" \
  -o selected-results.txt
```

---

# 12. Troubleshooting

## Problem 1 — Invalid Status Code Configuration

Possible causes:

- Incorrect status code format.
- Unsupported configuration.
- Conflicting positive and negative lists.

Inspect:

```bash
gobuster dir --help
```

Verify that your installed version supports the selected configuration.

## Problem 2 — Too Many Results

Possible causes:

- The target returns generic responses.
- Filtering is too broad.
- The application has soft 404 behavior.

Compare responses from known paths and random nonexistent paths.

## Problem 3 — No Results

Possible causes:

- The selected status codes do not match the target responses.
- The wordlist does not contain relevant entries.
- The target is unavailable.
- Filtering excludes the responses you need.

Review the configuration and test a small wordlist.

## Problem 4 — Important Responses Are Missing

Possible causes:

- A status code was excluded.
- The default blacklist is active.
- Positive filtering is too restrictive.

Reconsider the filtering rules and run a controlled comparison.

## Problem 5 — Unexpected HTTP 200 Responses

Investigate possible soft 404 behavior.

Do not assume that every successful response represents an existing resource.

---

# 13. Common Mistakes

## Mistake 1 — Treating HTTP 200 as Proof of Existence

A successful response may contain a generic error page.

## Mistake 2 — Excluding Every Error Code

Responses such as `401`, `403`, and `429` may provide useful information.

## Mistake 3 — Forgetting the Default Blacklist

Positive status code filtering may require clearing the default blacklist.

## Mistake 4 — Confusing `-s` and `-b`

Remember:

- `-s` includes selected status codes.
- `-b` excludes selected status codes.

## Mistake 5 — Ignoring Soft 404 Behavior

A generic response can produce misleading results.

## Mistake 6 — Copying Status Codes Without Context

The useful response categories depend on the application and assessment objective.

## Mistake 7 — Assuming Filtering Changes Server Behavior

Filtering changes which responses Gobuster displays. It does not change how the server processes requests.

---

# 14. Practical Exercises

## Exercise 1 — Identify Status Code Categories

Classify these codes:

```text
200
301
302
401
403
404
429
500
```

For each code, explain why it might matter during directory enumeration.

## Exercise 2 — Positive Filtering

Run:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -s 200,403 \
  -b ""
```

Record which responses are displayed.

## Exercise 3 — Negative Filtering

Run:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -b 404
```

Compare the output with Exercise 2.

## Exercise 4 — Analyze the Difference

Explain:

1. What positive filtering does.
2. What negative filtering does.
3. Why the two configurations produce different output.
4. Which configuration is more appropriate for your objective.

## Exercise 5 — Investigate Soft 404

Request a random nonexistent path:

```bash
curl -i http://127.0.0.1:8080/random-path-12345
```

Compare it with one discovered path.

Explain whether the responses appear meaningfully different.

## Exercise 6 — Create a Reproducible Scan

Create a command that:

- Uses Directory Mode.
- Targets the local lab.
- Uses your custom wordlist.
- Includes status codes `200`, `301`, `302`, and `403`.
- Clears the default blacklist.
- Uses five threads.
- Saves results to `status-filter-results.txt`.

Document the command and explain every option.

---

# 15. Knowledge Check

1. What is HTTP status code filtering?
2. What does the `-s` option do?
3. What does the `-b` option do?
4. What is the difference between positive and negative filtering?
5. Why might you need `-b ""` when using `-s`?
6. What does HTTP 403 indicate?
7. Why can HTTP 200 produce false positives?
8. What is a soft 404?
9. How can response length help identify misleading responses?
10. Why should filtering rules be selected based on the assessment objective?

---

# Summary

In this lesson, you learned how Gobuster uses HTTP status code filtering during directory enumeration.

You explored positive filtering with `-s`, negative filtering with `-b`, default blacklist behavior, and practical filtering configurations.

You also examined soft 404 responses and learned why status codes should always be interpreted in context.

---

# Final Key Takeaways

✓ HTTP status codes describe server response behavior.

✓ Use `-s` to specify positive status code filtering.

✓ Use `-b` to specify status codes to exclude.

✓ Clear the default blacklist with `-b ""` when required by positive filtering.

✓ Do not automatically discard potentially useful error responses.

✓ Investigate soft 404 behavior.

✓ Compare response bodies and lengths when status codes are insufficient.

✓ Validate findings before reporting them.

✓ Always inspect the installed Gobuster version's help output.

---

# What's Next?

In the next lesson, we will examine response length analysis.

You will learn how response body length can help distinguish meaningful resources from generic application responses and how Gobuster can exclude responses with specific lengths.

**Next Lesson:** `09_Response_Length_Analysis.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster Official README](https://github.com/OJ/gobuster/blob/master/README.md)
- [Gobuster Directory Mode Source](https://github.com/OJ/gobuster/tree/master/gobusterdir)
- [MDN — HTTP Response Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

