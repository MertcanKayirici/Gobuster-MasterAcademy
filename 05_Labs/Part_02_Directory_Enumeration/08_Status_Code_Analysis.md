

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 08 — Status Code Analysis

---

## Lab Information

**Lab Number:** 08  
**Category:** Directory Enumeration  
**Difficulty:** Intermediate  
**Estimated Duration:** 40–50 Minutes  
**Tool:** Gobuster  
**Mode:** Directory Mode  
**Lab Type:** Practical Exercise

---

# Table of Contents

1. Lab Objective
2. Understanding HTTP Status Codes
3. Prepare the Lab Environment
4. Observe Default Status Code Behavior
5. Status Code Allowlisting
6. Status Code Blacklisting
7. Compare Allowlist and Blacklist
8. Analyze Redirect Responses
9. Verify Findings Manually
10. Troubleshooting
11. Lab Tasks
12. Completion Criteria

---

# 1. Lab Objective

The objective of this lab is to understand how HTTP status codes affect directory enumeration results.

By the end of this lab, you should be able to:

- Explain common HTTP response status codes.
- Inspect Gobuster's default status code behavior.
- Use `-s` to select status codes.
- Use `-b` to exclude status codes.
- Understand the difference between allowlisting and blacklisting.
- Analyze redirect responses.
- Verify findings with manual HTTP requests.
- Avoid treating status codes as proof of vulnerabilities.

---

# 2. Understanding HTTP Status Codes

HTTP status codes describe the result of an HTTP request.

They are grouped into five categories:

| Range | Category | Description |
|---|---|---|
| 1xx | Informational | Request processing information |
| 2xx | Success | Request was successfully handled |
| 3xx | Redirection | Further action or redirection is required |
| 4xx | Client Error | Request could not be fulfilled |
| 5xx | Server Error | Server encountered an error |

## 2.1 Common Status Codes

| Code | Meaning | Enumeration Context |
|---|---|---|
| `200` | OK | Resource returned successfully |
| `201` | Created | Resource was created |
| `301` | Moved Permanently | Permanent redirect |
| `302` | Found | Temporary redirect |
| `307` | Temporary Redirect | Redirect preserving the request method |
| `308` | Permanent Redirect | Permanent redirect preserving the request method |
| `400` | Bad Request | Server rejected the request |
| `401` | Unauthorized | Authentication is required or missing |
| `403` | Forbidden | Access is refused |
| `404` | Not Found | Resource was not found |
| `405` | Method Not Allowed | HTTP method is unsupported |
| `429` | Too Many Requests | Request rate was limited |
| `500` | Internal Server Error | Server encountered an error |
| `502` | Bad Gateway | Invalid upstream response |
| `503` | Service Unavailable | Service is temporarily unavailable |

**Important:** A status code alone does not prove that a resource is sensitive, vulnerable, or accessible.

For example:

- `200` does not automatically mean the endpoint contains useful information.
- `403` does not prove that a directory exists.
- `401` does not identify which credentials are required.
- `404` may be intentionally returned for several different conditions.

Always investigate the actual response.

---

# 3. Prepare the Lab Environment

Use the local web server created in the previous labs.

Start the server:

```bash
cd ~/Gobuster-Lab/Targets/local-web
python3 -m http.server 8000
```

Keep this terminal open.

In another terminal, verify connectivity:

```bash
curl -I http://127.0.0.1:8000
```

Inspect the installed Gobuster version and Directory Mode options:

```bash
gobuster version
gobuster dir --help
```

Find the status code options in the help output.

Common Gobuster v3 options include:

| Option | Purpose |
|---|---|
| `-s` | Status codes to include |
| `-b` | Status codes to exclude |

**Version note:** The exact defaults and option behavior can differ between releases. Use your installed `gobuster dir --help` as the source of truth.

---

# 4. Observe Default Status Code Behavior

First, execute a basic scan without specifying a status code filter.

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt
```

Observe:

- Which status codes appear?
- Are successful responses displayed?
- Are missing resources displayed?
- Does Gobuster report a default status code configuration?

Record your observations.

| Observation | Result |
|---|---|
| Gobuster version | |
| Default status code behavior | |
| Displayed response codes | |
| Scan result count | |

Do not assume that every Gobuster release uses the same default behavior.

---

# 5. Status Code Allowlisting

Allowlisting means selecting the status codes that should be included in the results.

In Gobuster Directory Mode, `-s` is commonly used for this purpose.

## 5.1 Include Only HTTP 200

Execute:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt \
  -s 200
```

This configuration requests that Gobuster display responses with status code `200`.

Observe the output.

## 5.2 Include Multiple Status Codes

You can specify multiple status codes using comma-separated values.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt \
  -s 200,204,301,302
```

The selected codes are:

- `200` — OK
- `204` — No Content
- `301` — Moved Permanently
- `302` — Found

Your local server may not return every selected code. That is expected.

## 5.3 Why Use an Allowlist?

An allowlist is useful when:

- You want to focus on specific response types.
- You want to exclude unrelated status codes.
- You need consistent result categories.
- You are comparing multiple scans.

Remember that excluding a status code from output does not prove that the corresponding resource does not exist.

---

# 6. Status Code Blacklisting

Blacklisting means excluding selected status codes from the results.

In Gobuster Directory Mode, `-b` is commonly used for this purpose.

## 6.1 Exclude HTTP 404

Execute:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt \
  -b 404
```

This configuration excludes responses with status code `404`.

## 6.2 Exclude Multiple Status Codes

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt \
  -b 404,400
```

This excludes:

- `404`
- `400`

Observe the difference between this scan and the allowlist scan.

## 6.3 Understand the Default Blacklist

Some Gobuster versions use `404` as the default status code blacklist.

When a custom allowlist is supplied with `-s`, it commonly replaces the blacklist configuration.

Do not assume that `-s` and `-b` can always be combined.

Check the installed version's help and error messages. If the version treats them as mutually exclusive, use one filtering strategy per scan.

---

# 7. Compare Allowlist and Blacklist

Now compare the two filtering approaches.

| Feature | Allowlist (`-s`) | Blacklist (`-b`) |
|---|---|---|
| Behavior | Includes selected codes | Excludes selected codes |
| Main purpose | Focus on specific responses | Remove unwanted responses |
| Example | `-s 200,301` | `-b 404,400` |
| Result | Only selected codes are displayed | All non-excluded codes may be displayed |

## 7.1 Practical Comparison

Run these scans separately.

**Scan A — Allowlist**

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt \
  -s 200
```

**Scan B — Blacklist**

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt \
  -b 404
```

Record the results:

| Scan | Filter | Number of Results | Observations |
|---|---|---:|---|
| A | `-s 200` | | |
| B | `-b 404` | | |

Answer:

1. Which scan returned more results?
2. Why did the result counts differ?
3. Which approach would you choose when looking only for successful responses?
4. Which approach would you choose when excluding known missing-resource responses?

---

# 8. Analyze Redirect Responses

Redirect responses are important during directory enumeration.

A discovered path may return:

- `301` — Permanent redirect.
- `302` — Temporary redirect.
- `307` — Temporary redirect preserving the request method.
- `308` — Permanent redirect preserving the request method.

## 8.1 Create a Redirect Test

Stop the Python server with `Ctrl+C`.

Create a directory:

```bash
mkdir -p ~/Gobuster-Lab/Targets/local-web/redirect-test
```

Start the server again:

```bash
cd ~/Gobuster-Lab/Targets/local-web
python3 -m http.server 8000
```

Request the directory without a trailing slash:

```bash
curl -I http://127.0.0.1:8000/redirect-test
```

Then request it with a trailing slash:

```bash
curl -I http://127.0.0.1:8000/redirect-test/
```

Depending on the server, the first request may return a redirect to the trailing-slash URL.

## 8.2 Follow Redirects Manually

Use:

```bash
curl -IL http://127.0.0.1:8000/redirect-test
```

Inspect:

- Initial response code.
- `Location` header.
- Final response code.
- Redirect destination.

## 8.3 Gobuster Redirect Handling

Gobuster Directory Mode commonly provides `-r` to follow redirects.

Check your installed help before using it.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt \
  -r
```

Compare the results with a scan that does not follow redirects.

Do not assume that following redirects always produces better findings. It changes how responses are interpreted and may lead to a different result set.

---

# 9. Verify Findings Manually

Gobuster output should be treated as an investigation starting point.

For every interesting result, verify the response manually.

## 9.1 Check Response Headers

```bash
curl -I http://127.0.0.1:8000/redirect-test
```

## 9.2 Inspect the Response Body

```bash
curl -i http://127.0.0.1:8000/redirect-test/
```

## 9.3 Follow Redirects

```bash
curl -IL http://127.0.0.1:8000/redirect-test
```

## 9.4 What Should You Verify?

For each result, record:

- Requested URL.
- HTTP status code.
- Response headers.
- Redirect destination, if present.
- Whether the resource can be accessed.
- Whether the response is consistent across repeated requests.

A `403` response is not proof of a security vulnerability. A `200` response is not proof that sensitive information is exposed.

Your conclusions must be based on the actual response content and application behavior.

---

# 10. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| Unknown status code option | Version-specific syntax | Inspect `gobuster dir --help` |
| Conflicting status filters | Allowlist and blacklist used together | Use the supported filtering strategy |
| No results displayed | Selected codes do not match responses | Inspect responses with `curl` |
| Too many results | Broad status code selection | Narrow the allowlist |
| Redirects are confusing | Redirect destination not inspected | Use `curl -IL` |
| Unexpected `403` responses | Server access rules | Verify manually |
| Results differ between scans | Different filter configurations | Compare command options |
| Scan reports wildcard behavior | Similar responses for nonexistent paths | Investigate response consistency |

Useful commands:

```bash
gobuster version
gobuster dir --help
```

```bash
curl -I http://127.0.0.1:8000
```

```bash
curl -IL http://127.0.0.1:8000/redirect-test
```

---

# 11. Lab Tasks

Complete these tasks independently.

## Task 1 — Status Code Identification

Explain the meaning of:

```text
200
301
302
401
403
404
500
```

## Task 2 — Default Behavior

Run Gobuster without a custom status filter.

Document the default behavior of your installed version.

## Task 3 — Allowlist

Run a scan using:

```bash
-s 200
```

Explain which responses are included.

## Task 4 — Multiple Status Codes

Run a scan using:

```bash
-s 200,301,302
```

Compare the output with Task 3.

## Task 5 — Blacklist

Run a scan using:

```bash
-b 404
```

Explain how the results differ from the allowlist.

## Task 6 — Redirect Investigation

Use `curl -I` and `curl -IL` to investigate the redirect test directory.

Document the initial and final response codes.

## Task 7 — Manual Verification

Choose three results from your Gobuster output.

For each result:

1. Send a manual HTTP request.
2. Record the response status.
3. Inspect the headers.
4. Inspect the response body when appropriate.
5. Explain whether the result is meaningful.

## Task 8 — Command Design

Write two separate commands:

- One that includes only selected status codes.
- One that excludes selected status codes.

Explain why you chose each filtering strategy.

## Task 9 — Knowledge Questions

Answer:

1. What is the difference between an HTTP status code and a Gobuster filter?
2. What does `-s` do?
3. What does `-b` do?
4. Why can a `403` response still require investigation?
5. Why should redirects be inspected manually?
6. Why is a status code alone insufficient to establish a vulnerability?

---

# 12. Completion Criteria

The lab is complete when:

- [ ] Common HTTP status codes are understood.
- [ ] Default status code behavior is documented.
- [ ] An allowlist scan is completed.
- [ ] A blacklist scan is completed.
- [ ] Multiple status codes are tested.
- [ ] Redirect responses are investigated.
- [ ] Manual verification is performed.
- [ ] Results from different filters are compared.
- [ ] All lab questions are answered.

**Next Lab:** `09_Response_Length_Filtering.md`

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>05 — Practical Labs</em><br><br>
  Observe • Filter • Compare • Verify
</p>

