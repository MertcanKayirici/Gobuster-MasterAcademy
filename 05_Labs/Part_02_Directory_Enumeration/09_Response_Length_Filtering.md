

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 09 — Response Length Filtering

---

## Lab Information

**Lab Number:** 09  
**Category:** Directory Enumeration  
**Difficulty:** Intermediate  
**Estimated Duration:** 40–50 Minutes  
**Tool:** Gobuster  
**Mode:** Directory Mode  
**Lab Type:** Practical Exercise

---

# Table of Contents

1. Lab Objective
2. Understanding Response Length
3. Prepare the Lab Environment
4. Observe Response Lengths
5. Exclude Response Lengths
6. Investigate False Positives
7. Compare Filtering Strategies
8. Manual Response Verification
9. Troubleshooting
10. Lab Tasks
11. Completion Criteria

---

# 1. Lab Objective

The objective of this lab is to understand how HTTP response length can help identify meaningful results during directory enumeration.

By the end of this lab, you should be able to:

- Explain HTTP response length.
- Identify response length in Gobuster output.
- Use `--exclude-length` where supported.
- Compare responses from existing and nonexistent paths.
- Recognize repeated response patterns.
- Investigate potential false positives.
- Verify filtered results manually.

---

# 2. Understanding Response Length

Response length describes the size of an HTTP response body.

For example, a server may return:

```text
URL: /admin
Status: 200
Length: 1240
```

This indicates that the response body has a reported length of 1240 bytes.

Another request might return:

```text
URL: /random-page
Status: 404
Length: 1240
```

The two responses have the same reported length, even though their requested paths are different.

This can happen when an application returns a standard error page for nonexistent resources.

## 2.1 Why Does Response Length Matter?

Response length can help identify:

- Repeated error pages.
- Generic application responses.
- Similar server responses.
- Potential false positives.
- Responses that differ from the normal baseline.

However, response length is only one piece of evidence.

Two different pages can have identical lengths, and two responses for the same endpoint can have different lengths because of dynamic content.

## 2.2 Example

| Requested Path | Status | Response Length |
|---|---:|---:|
| `/` | 200 | 850 |
| `/admin` | 200 | 1240 |
| `/dashboard` | 200 | 1240 |
| `/missing-page` | 404 | 1240 |

The identical lengths may indicate a shared response template.

They do not prove that the paths return identical content.

---

# 3. Prepare the Lab Environment

Use the local lab environment from previous exercises.

Start the local web server:

```bash
cd ~/Gobuster-Lab/Targets/local-web
python3 -m http.server 8000
```

Keep the server running.

Open another terminal and verify connectivity:

```bash
curl -I http://127.0.0.1:8000
```

Inspect Gobuster's installed version:

```bash
gobuster version
```

Inspect Directory Mode options:

```bash
gobuster dir --help
```

Look for:

```text
--exclude-length
```

This option is available in commonly used Gobuster v3 releases, but its exact behavior and syntax should be confirmed against your installed version.

---

# 4. Observe Response Lengths

Before filtering anything, collect baseline results.

## 4.1 Run a Basic Scan

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt
```

Observe the output.

Gobuster commonly displays information such as:

- Discovered path.
- HTTP status code.
- Response size.
- Redirect destination, when applicable.

## 4.2 Record Response Lengths

Create a table:

| Path | Status Code | Response Length |
|---|---:|---:|
| `/` | | |
| `/admin` | | |
| `/backup` | | |
| `/config` | | |
| `/dashboard` | | |

Use the actual results from your local scan.

Do not fill in values based on assumptions.

## 4.3 Inspect Responses with curl

Request a known path:

```bash
curl -s -o /tmp/gobuster-response.txt \
  -w "HTTP Status: %{http_code}\nDownloaded Bytes: %{size_download}\n" \
  http://127.0.0.1:8000/
```

Request a nonexistent path:

```bash
curl -s -o /tmp/gobuster-missing.txt \
  -w "HTTP Status: %{http_code}\nDownloaded Bytes: %{size_download}\n" \
  http://127.0.0.1:8000/this-path-should-not-exist
```

Compare the results.

**Note:** `curl`'s downloaded byte count and Gobuster's displayed response length may differ because of response handling, compression, or version-specific measurement behavior. Compare equivalent requests and inspect the actual response bodies when necessary.

---

# 5. Exclude Response Lengths

Gobuster provides `--exclude-length` in commonly used v3 releases.

It allows you to exclude responses with specified body lengths.

## 5.1 Exclude One Response Length

Suppose your baseline investigation identifies a repeated response length of `1240`.

You can test:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt \
  --exclude-length 1240
```

This excludes responses matching the specified length.

The value `1240` is an example. Replace it with a length observed in your own environment.

## 5.2 Exclude Multiple Lengths

Some Gobuster v3 releases support comma-separated values.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt \
  --exclude-length 1240,850
```

Verify the accepted syntax in your installed version's help.

## 5.3 Important Consideration

Do not exclude a response length simply because it appears frequently.

A legitimate endpoint may return a response with the same length as a generic error page.

Before filtering:

1. Identify the repeated response length.
2. Inspect representative response bodies.
3. Determine whether the responses share the same content.
4. Apply the filter.
5. Verify that useful results have not been hidden.

---

# 6. Investigate False Positives

A false positive is a result that appears interesting but does not represent the resource or behavior you initially expected.

Response length can help investigate false positives.

## 6.1 Example Scenario

Imagine a web application returns the following responses:

| Requested Path | Status | Length |
|---|---:|---:|
| `/admin` | 200 | 1500 |
| `/dashboard` | 200 | 1500 |
| `/random-one` | 200 | 1500 |
| `/random-two` | 200 | 1500 |

The application may be returning the same fallback page for every unknown route.

This behavior can make many nonexistent paths appear to be valid discoveries.

## 6.2 Investigate a Random Path

Send a request to a path that should not exist:

```bash
curl -i http://127.0.0.1:8000/academy-random-test-123
```

Inspect:

- HTTP status.
- Response headers.
- Response body.
- Redirect behavior.
- Response length.

## 6.3 Compare Response Bodies

Save two responses:

```bash
curl -s http://127.0.0.1:8000/admin \
  -o /tmp/response-admin.html
```

```bash
curl -s http://127.0.0.1:8000/academy-random-test-123 \
  -o /tmp/response-random.html
```

Compare them:

```bash
diff -u /tmp/response-admin.html /tmp/response-random.html
```

If the files are identical, the responses may be generated by the same fallback behavior.

If they differ, investigate the differences.

A matching length alone is not enough to establish that two responses are identical.

---

# 7. Compare Filtering Strategies

Now compare three approaches.

## 7.1 Scan A — No Length Filtering

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt
```

Record the total results.

## 7.2 Scan B — Exclude One Length

Replace `1240` with a length observed in your environment.

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt \
  --exclude-length 1240
```

Record the total results.

## 7.3 Scan C — Exclude Multiple Lengths

If supported by your version:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt \
  --exclude-length 1240,850
```

Record the total results.

## 7.4 Compare the Results

| Scan | Configuration | Result Count | Observations |
|---|---|---:|---|
| A | No length filter | | |
| B | One excluded length | | |
| C | Multiple excluded lengths | | |

Answer:

1. Which scan returned the most results?
2. Which response lengths were excluded?
3. Did filtering remove any potentially useful result?
4. What evidence would you use before excluding a response length?

---

# 8. Manual Response Verification

Automated filtering should not replace manual investigation.

For each interesting result, verify the response independently.

## 8.1 Inspect HTTP Headers

```bash
curl -I http://127.0.0.1:8000/admin
```

## 8.2 Inspect the Full Response

```bash
curl -i http://127.0.0.1:8000/admin
```

## 8.3 Measure the Downloaded Body

```bash
curl -s -o /dev/null \
  -w "Status: %{http_code}\nSize: %{size_download}\n" \
  http://127.0.0.1:8000/admin
```

## 8.4 Compare Two Paths

```bash
curl -s http://127.0.0.1:8000/admin \
  -o /tmp/admin.html
```

```bash
curl -s http://127.0.0.1:8000/academy-random-test-123 \
  -o /tmp/random.html
```

```bash
diff -u /tmp/admin.html /tmp/random.html
```

## 8.5 Investigation Checklist

For each result, record:

- Requested path.
- Status code.
- Response length.
- Response body characteristics.
- Redirect behavior.
- Whether the response differs from a random nonexistent path.
- Whether the result remains meaningful after manual verification.

---

# 9. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| Unknown option | Installed version does not support the option | Inspect `gobuster dir --help` |
| Invalid length format | Incorrect value syntax | Check the installed help |
| Useful results disappear | A legitimate response shares an excluded length | Review the baseline and remove unnecessary filters |
| Many similar results | Generic application response | Compare response bodies |
| Length differs from curl | Different response measurement behavior | Compare equivalent requests and bodies |
| Results change between scans | Dynamic content or server behavior | Repeat requests and inspect response differences |
| No results displayed | Filter excludes all observed lengths | Run without the filter |

Useful commands:

```bash
gobuster version
gobuster dir --help
```

```bash
curl -I http://127.0.0.1:8000
```

```bash
diff -u /tmp/admin.html /tmp/random.html
```

---

# 10. Lab Tasks

Complete these tasks independently.

## Task 1 — Baseline Scan

Run Gobuster without response length filtering.

Record at least five observations or all available results if fewer than five are returned.

## Task 2 — Response Length Analysis

Identify repeated response lengths.

Explain why multiple paths might return responses with the same length.

## Task 3 — Exclude One Length

Use:

```bash
--exclude-length LENGTH
```

Replace `LENGTH` with a value from your baseline results.

Compare the output.

## Task 4 — Exclude Multiple Lengths

If supported by your installed version, exclude two response lengths.

Explain the difference in the resulting output.

## Task 5 — False Positive Investigation

Choose one result and compare it with a random nonexistent path.

Use `curl` and `diff`.

Explain whether the responses appear to share the same content.

## Task 6 — Filtering Decision

Imagine that an application returns the same response length for:

- A real `/admin` endpoint.
- A nonexistent `/random-page` endpoint.

Would you immediately exclude that response length?

Explain your decision.

## Task 7 — Command Design

Write a Gobuster command that:

- Uses the local target.
- Uses your academy wordlist.
- Applies response length filtering.
- Saves output to a file.

Explain every option.

## Task 8 — Knowledge Questions

Answer:

1. What does HTTP response length represent?
2. Why can different paths return identical response lengths?
3. What is the purpose of `--exclude-length`?
4. Why is response length alone insufficient to identify a false positive?
5. How can `curl` help verify a result?
6. Why should baseline measurements be collected before filtering?
7. What is the risk of excluding a legitimate response length?

---

# 11. Completion Criteria

The lab is complete when:

- [ ] Response length is understood.
- [ ] Baseline scan is completed.
- [ ] Response lengths are recorded.
- [ ] `--exclude-length` is tested where supported.
- [ ] Multiple-length filtering is investigated where supported.
- [ ] Potential false positives are examined.
- [ ] Response bodies are compared manually.
- [ ] Filtering strategies are compared.
- [ ] All lab questions are answered.

**Next Lab:** `10_Authenticated_Scanning.md`

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>05 — Practical Labs</em><br><br>
  Measure • Compare • Filter • Verify
</p>

