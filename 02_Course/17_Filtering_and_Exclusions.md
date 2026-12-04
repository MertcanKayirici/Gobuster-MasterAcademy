# Gobuster Master Academy

# Course 17

# Filtering and Exclusions

---

## Course Information

**Course Number:** 17

**Difficulty:** Intermediate

**Estimated Reading Time:** 35–40 minutes

**Prerequisites:** Command Syntax, Global Flags, HTTP Status Codes, Response Analysis

**Tool:** Gobuster

**Category:** Enumeration Filtering and Result Optimization

---

# Table of Contents

1. Introduction to Filtering
2. Why Filtering Matters
3. HTTP Status Code Filtering
4. Positive Status Code Filtering
5. Negative Status Code Filtering
6. Status Code Ranges
7. Positive and Negative Filters Cannot Be Combined
8. Response Length Filtering
9. Multiple Lengths and Ranges
10. Status Code vs. Response Length Filtering
11. Filtering Wildcard Responses
12. Output Display Options
13. Common Filtering Strategies
14. Filtering Mistakes
15. Practical Filtering Workflow
16. Troubleshooting
17. Practical Exercises
18. Summary
19. Final Key Takeaways
20. What's Next?

---

# 1. Introduction to Filtering

Gobuster can generate a large amount of output during directory and file enumeration.

Not every HTTP response represents an interesting discovery.

For example:

```text
/admin             (Status: 403) [Size: 1250]
/dashboard         (Status: 200) [Size: 5430]
/backup            (Status: 404) [Size: 1250]
/random            (Status: 404) [Size: 1250]
/login             (Status: 200) [Size: 2300]
```

Some results may be useful, while others may be irrelevant.

Filtering allows you to control which responses Gobuster reports.

The objective is to reduce noise while preserving potentially meaningful findings.

## 1.1 What Can You Filter?

Gobuster's directory mode provides filtering options for:

- HTTP status codes.
- HTTP response body lengths.

It also provides output options that control how results are displayed.

These features help make enumeration results easier to analyze.

---

# 2. Why Filtering Matters

Imagine scanning a web application with a wordlist containing 10,000 entries.

The server responds:

- 8,000 times with `404`.
- 1,000 times with `403`.
- 700 times with `200`.
- 300 times with redirects or other responses.

Without appropriate filtering, reviewing the results can become difficult.

Filtering helps you:

1. Reduce irrelevant output.
2. Focus on selected response categories.
3. Identify unusual response behavior.
4. Improve report readability.
5. Investigate potential false positives.

## 2.1 Filtering Is Not Verification

Filtering does not prove that a resource exists.

For example:

```text
/admin (Status: 200)
```

A `200 OK` response may still be a soft 404.

Always combine filtering with response analysis.

---

# 3. HTTP Status Code Filtering

Gobuster supports two primary status-code filtering options in directory mode:

| Option | Description |
|---|---|
| `-s, --status-codes` | Include selected status codes |
| `-b, --status-codes-blacklist` | Exclude selected status codes |

These options control which HTTP responses are considered positive results.

## 3.1 Default Behavior

The current upstream implementation defines a default blacklist of:

```text
404
```

This means that responses with status code `404` are excluded by default.

Other response codes may still be displayed.

Always verify the defaults of your installed version:

```bash
gobuster dir --help
```

---

# 4. Positive Status Code Filtering

Positive filtering specifies which status codes should be included in the output.

The option is:

```text
-s, --status-codes
```

## 4.1 Include Only 200

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -s 200
```

Only responses with status code `200` are included.

## 4.2 Include Multiple Status Codes

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -s 200,301,302
```

This includes:

- `200 OK`
- `301 Moved Permanently`
- `302 Found`

## 4.3 Include Authentication-Related Responses

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -s 200,401,403
```

This can help identify responses that may indicate protected resources.

Remember that a `403` response does not prove that a particular resource exists.

## 4.4 When Should You Use Positive Filtering?

Use positive filtering when you have a specific analysis objective.

Examples:

- Focus on successful responses.
- Investigate redirects.
- Identify authentication-related responses.
- Produce a smaller report for a specific status-code category.

---

# 5. Negative Status Code Filtering

Negative filtering specifies which status codes should be excluded.

The option is:

```text
-b, --status-codes-blacklist
```

## 5.1 Exclude 404

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -b 404
```

Responses with status code `404` are excluded.

This is also the default blacklist in the current upstream implementation.

## 5.2 Exclude Multiple Status Codes

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -b 404,500
```

This excludes:

- `404 Not Found`
- `500 Internal Server Error`

## 5.3 Exclude a Status Code Range

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -b 400-499
```

This excludes the specified range of client-error status codes.

## 5.4 When Should You Use Negative Filtering?

Negative filtering is useful when:

- A specific status code creates too much noise.
- You want to remove known irrelevant responses.
- You want to exclude a response category.
- You are investigating only selected response types.

Be careful when excluding entire ranges. A `401` or `403` response may be important during an authorized assessment.

---

# 6. Status Code Ranges

Gobuster supports comma-separated status codes and ranges.

## 6.1 Range Syntax

```text
START-END
```

Example:

```text
200-299
```

This represents the 2xx success range.

## 6.2 Include a Range

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -s 200-299
```

## 6.3 Combine Codes and Ranges

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -s 200,301,302,400-403
```

This includes the specified individual codes and range.

## 6.4 Exclude a Range

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -b 400-499
```

This excludes the specified client-error range.

## 6.5 Validate Your Syntax

Incorrect:

```text
-s 200 301 302
```

Correct:

```text
-s 200,301,302
```

Separate multiple values with commas.

---

# 7. Positive and Negative Filters Cannot Be Combined

An important implementation detail:

The current upstream Gobuster directory mode does not allow both `--status-codes` and `--status-codes-blacklist` to be set simultaneously.

For example, this is invalid:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -s 200,301 \
  -b 404
```

Gobuster returns a configuration error.

## 7.1 Why?

The positive and negative filters represent two alternative filtering strategies.

Use one approach at a time.

| Objective | Recommended Option |
|---|---|
| Include selected status codes | `-s` |
| Exclude selected status codes | `-b` |

## 7.2 Disable the Default Blacklist When Using Positive Filtering

Because the blacklist has a default value, provide an empty blacklist when configuring positive status codes if required by your installed version.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -s 200,301,302 \
  -b ""
```

Verify the behavior with:

```bash
gobuster dir --help
```

---

# 8. Response Length Filtering

Status codes are not always sufficient for identifying meaningful responses.

A server may return the same error page with a `200 OK` status for every nonexistent path.

Gobuster supports response-length filtering through:

```text
--exclude-length
```

Short alias:

```text
-xl
```

## 8.1 Exclude One Response Length

Suppose a known nonexistent path returns a body length of 1250 bytes.

You can exclude that length:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  --exclude-length 1250
```

Responses with that body length are ignored.

## 8.2 Why Is This Useful?

Consider:

```text
/admin       (Status: 200) [Size: 1250]
/backup      (Status: 200) [Size: 1250]
/dashboard   (Status: 200) [Size: 5430]
/random      (Status: 200) [Size: 1250]
```

If the known nonexistent path also returns a 1250-byte response, those repeated responses may be generic error pages.

Excluding that length can reduce false positives.

## 8.3 Important Limitation

Two different pages can have the same response length.

A real resource may also share the length of a generic error page.

Therefore, length filtering can hide legitimate findings.

Always verify the baseline before applying an exclusion.

---

# 9. Multiple Lengths and Ranges

Gobuster supports multiple response lengths and ranges.

## 9.1 Multiple Lengths

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  --exclude-length 1250,1300,1450
```

This excludes responses with the specified lengths.

## 9.2 Length Range

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  --exclude-length 1200-1300
```

This excludes response lengths within the specified range.

## 9.3 Combine Individual Lengths and Ranges

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  --exclude-length 1000,1200-1300,1500
```

This combines individual values and a range.

## 9.4 Short Option

The short alias is:

```text
-xl
```

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -xl 1250,1300
```

---

# 10. Status Code vs. Response Length Filtering

These filters solve different problems.

| Feature | Status Code Filtering | Response Length Filtering |
|---|---|---|
| Evaluates | HTTP status code | Response body length |
| Main purpose | Select response categories | Exclude repeated response sizes |
| Example | Exclude 404 | Exclude 1250 bytes |
| Can identify soft 404s? | Not reliably | Sometimes |
| Can hide real resources? | Yes | Yes |

## 10.1 Example

Suppose the server returns:

```text
/admin       200  1250 bytes
/backup      200  1250 bytes
/dashboard   200  5430 bytes
/random      200  1250 bytes
```

Status-code filtering cannot distinguish these responses because they all return `200`.

Length filtering may help identify the repeated response pattern.

However, it still cannot prove that `/admin` or `/backup` is nonexistent.

Manual verification remains necessary.

---

# 11. Filtering Wildcard Responses

Wildcard responses occur when the server returns similar responses for paths that do not actually exist.

Gobuster performs prechecks in directory mode to detect certain wildcard behaviors.

## 11.1 Example

Suppose these paths all return the same response:

```text
/random-one
/random-two
/random-three
```

The server returns:

```text
Status: 200
Size: 1250
```

Gobuster may detect that the target behaves like a wildcard response environment.

## 11.2 Recommended Approach

Before changing filters:

1. Request a known nonexistent path.
2. Record the status code.
3. Record the response length.
4. Inspect the response body.
5. Compare the results with discovered paths.

## 11.3 Exclude the Wildcard Status Code

If the wildcard response uses a status code that should not be included, adjust the filtering strategy.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -b 200
```

This excludes all responses with status code `200`.

Only use this if excluding successful responses is appropriate for your investigation.

## 11.4 Exclude the Wildcard Length

If the wildcard response has a consistent body length:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  --exclude-length 1250
```

## 11.5 Continue After a Failed Precheck

Gobuster provides:

```text
--force
```

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  --force
```

This allows execution to continue after certain precheck failures.

It does not automatically fix wildcard behavior or make the results accurate.

Use it only after understanding the warning.

---

# 12. Output Display Options

Gobuster also provides options that change how results are displayed.

These options do not all perform filtering.

It is important to understand the difference.

## 12.1 Hide Status Codes

```text
-n, --no-status
```

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -n
```

This hides status codes in the output.

It does not remove results based on their status codes.

## 12.2 Hide Response Length

```text
--hide-length
```

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  --hide-length
```

This hides response body lengths in the output.

It does not exclude responses by length.

## 12.3 Expanded Output

```text
-e, --expanded
```

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -e
```

This displays full URLs instead of only discovered paths.

## 12.4 Comparison

| Option | Function |
|---|---|
| `-s` | Include selected status codes |
| `-b` | Exclude selected status codes |
| `--exclude-length` | Exclude selected response lengths |
| `-n` | Hide status codes in output |
| `--hide-length` | Hide response lengths in output |
| `-e` | Display full URLs |

Remember:

**Hiding information is not the same as filtering results.**

---

# 13. Common Filtering Strategies

The best filtering configuration depends on the target application.

## 13.1 Strategy A: Focus on Successful Responses

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -s 200 \
  -b ""
```

Useful when you specifically want to inspect successful HTTP responses.

Potential limitation: You may miss redirects and protected resources.

## 13.2 Strategy B: Include Commonly Interesting Responses

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -s 200,204,301,302,307,401,403 \
  -b ""
```

Useful for a broader initial investigation.

## 13.3 Strategy C: Exclude Known Error Responses

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -b 404,500
```

Useful when those responses are not relevant to the current analysis.

## 13.4 Strategy D: Exclude a Known Generic Response

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  --exclude-length 1250
```

Useful when a known generic response repeatedly appears.

## 13.5 Strategy E: Expanded Output with Response Lengths

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -l \
  -e
```

Useful for reviewing full URLs and response lengths together.

These are examples, not universal configurations.

---

# 14. Filtering Mistakes

Incorrect filtering can hide important results.

## 14.1 Excluding 403 Without Investigation

A `403 Forbidden` response may indicate that a resource is restricted.

Removing every 403 response can hide useful information.

## 14.2 Including Only 200

A resource may return:

- `301`
- `302`
- `401`
- `403`

Using only `-s 200` can exclude these responses.

## 14.3 Excluding a Broad Length Range

A real resource may have a response length inside the excluded range.

Use carefully selected lengths rather than arbitrary ranges.

## 14.4 Combining Positive and Negative Status Filters

This configuration is invalid in the current upstream implementation:

```bash
-s 200,301 -b 404
```

Choose one status-code filtering strategy.

## 14.5 Confusing Display Options with Filters

These options do not remove responses:

```text
-n
--hide-length
-e
```

They change how output is presented.

## 14.6 Trusting Filtered Results Without Verification

A filtered result set is not automatically accurate.

Always investigate important discoveries manually.

---

# 15. Practical Filtering Workflow

Use this workflow during an authorized assessment.

## Step 1: Run an Initial Scan

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -l
```

Observe the response patterns.

## Step 2: Establish a Baseline

Request a nonexistent path:

```bash
curl -i \
  http://127.0.0.1:8080/definitely-not-a-real-resource
```

Record its:

- Status code.
- Response length.
- Headers.
- Body.

## Step 3: Identify Noisy Responses

Determine whether the target returns repeated generic responses.

## Step 4: Choose a Filtering Method

For status codes:

```bash
-b 404
```

For selected positive codes:

```bash
-s 200,301,302 -b ""
```

For response lengths:

```bash
--exclude-length 1250
```

## Step 5: Re-run Enumeration

Apply the selected filters.

## Step 6: Compare Results

Check whether important paths have disappeared.

## Step 7: Verify Findings

Use curl or a browser to inspect important paths.

## Step 8: Document Your Configuration

Record the exact filtering options used so the results can be reproduced.

---

# 16. Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| No results displayed | Filters are too restrictive | Review status codes and length exclusions |
| Too many results | Generic responses are being included | Establish a baseline and filter carefully |
| 403 responses disappear | Status code excluded | Review the blacklist |
| Redirects are missing | Positive status list does not include redirect codes | Review the selected status codes |
| Valid pages disappear | Excluded response length matches real resources | Recheck excluded lengths |
| Configuration error | Both positive and negative status filters supplied | Use only one strategy |
| Wildcard precheck fails | Generic response behavior detected | Inspect baseline responses |
| Output lacks status codes | `-n` is enabled | Remove `-n` |
| Output lacks lengths | `--hide-length` is enabled | Remove `--hide-length` |

---

# 17. Practical Exercises

Complete these exercises using an application you own or an authorized lab.

## Exercise 1: Understand Filtering

Answer:

1. What is the purpose of filtering?
2. What is the difference between positive and negative filtering?
3. Why can filtering hide valid resources?
4. Why should you establish a response baseline?

## Exercise 2: Positive Status Filtering

Run:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -s 200 \
  -b ""
```

Answer:

1. What does `-s` specify?
2. Why is the blacklist set to an empty value?
3. Which responses are included?
4. What useful responses might be missed?

## Exercise 3: Negative Status Filtering

Run:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -b 404,500
```

Answer:

1. What does `-b` specify?
2. Which status codes are excluded?
3. Can you exclude a range?
4. Why might excluding 500 be useful in some investigations?

## Exercise 4: Status Code Ranges

Run:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -s 200-299 \
  -b ""
```

Answer:

1. What does `200-299` represent?
2. Can you combine a range with individual status codes?
3. What is the difference between `-s` and `-b`?

## Exercise 5: Response Length Filtering

Run:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  --exclude-length 1250
```

Answer:

1. What does the option exclude?
2. Can multiple lengths be specified?
3. Can a range be specified?
4. Why should you verify the excluded length first?

## Exercise 6: Output Display Options

Run:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -n \
  --hide-length \
  -e
```

Answer:

1. What does `-n` change?
2. What does `--hide-length` change?
3. What does `-e` change?
4. Which of these options actually filters responses?

## Exercise 7: Build a Filtering Strategy

Imagine an authorized target produces these results:

| Path | Status | Length |
|---|---:|---:|
| `/admin` | 403 | 1250 |
| `/dashboard` | 200 | 5430 |
| `/backup` | 200 | 1250 |
| `/login` | 302 | 850 |
| `/random` | 404 | 1250 |
| `/api` | 401 | 980 |

Answer:

1. Which results would you investigate first?
2. Which response appears to match a possible generic error page?
3. Why might you preserve 401 and 403 responses?
4. Would excluding length 1250 be safe?
5. What additional verification would you perform?

## Exercise 8: Create a Filtering Report

Prepare a short report containing:

- Target URL.
- Wordlist used.
- Positive or negative status filter.
- Response-length exclusions.
- Initial result count.
- Filtered result count.
- Potential false positives.
- Important findings preserved.
- Verification results.

---

# 18. Summary

In this lesson, you learned how to control Gobuster's directory enumeration output.

You explored:

- Positive status-code filtering.
- Negative status-code filtering.
- Status-code ranges.
- The interaction between positive and negative filters.
- Response-length exclusions.
- Multiple response lengths and ranges.
- Wildcard response filtering.
- Output display options.
- Common filtering strategies.
- Filtering mistakes.
- A practical filtering workflow.

The key principle is to filter based on observed server behavior rather than arbitrary assumptions.

A good filtering configuration reduces noise without hiding potentially important resources.

---

# 19. Final Key Takeaways

✓ Filtering reduces irrelevant enumeration output.

✓ `-s` includes selected HTTP status codes.

✓ `-b` excludes selected HTTP status codes.

✓ Gobuster supports comma-separated status codes and ranges.

✓ The current upstream directory mode does not allow positive and negative status filters to be set simultaneously.

✓ The default status-code blacklist is `404` in the current upstream implementation.

✓ `--exclude-length` filters responses by body length.

✓ Multiple response lengths and ranges are supported.

✓ Response-length exclusions can hide legitimate resources.

✓ `--force` allows execution to continue after certain precheck failures.

✓ `-n` hides status codes from output.

✓ `--hide-length` hides response lengths from output.

✓ `-e` displays full URLs.

✓ Display options are not the same as filtering options.

✓ Always establish a baseline before applying filters.

✓ Verify important discoveries manually.

---

# 20. What's Next?

In the next lesson, we will explore rate limiting and performance.

You will learn how request speed, concurrency, server limits, and response behavior affect enumeration performance.

**Next Lesson:** `18_Rate_Limiting_and_Performance.md`

---

## References

- [Gobuster – Official GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster – Directory Mode CLI Options](https://github.com/OJ/gobuster/blob/master/cli/dir/dir.go)
- [Gobuster – Directory Enumeration Implementation](https://github.com/OJ/gobuster/blob/master/gobusterdir/gobusterdir.go)
- [RFC 9110 – HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
- [MDN – HTTP Response Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
- [MDN – Content-Length](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Length)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Improve
</p>