

# Gobuster Master Academy

# Course 18

# Rate Limiting and Performance

---

## Course Information

**Course Number:** 18

**Difficulty:** Intermediate

**Estimated Reading Time:** 25–30 minutes

**Prerequisites:**  
- Gobuster Installation and Setup
- Gobuster Command Syntax
- Global Flags
- Threads and Concurrency
- Timeout and Delay
- HTTP Status Codes
- Response Analysis
- Filtering and Exclusions

**Tool:** Gobuster

**Category:** Performance Optimization and Responsible Enumeration

---

# Table of Contents

1. Introduction to Rate Limiting
2. Concurrency vs. Request Rate
3. Understanding Gobuster Performance Flags
4. How Threads Affect Performance
5. Understanding Delay
6. HTTP Rate Limiting Responses
7. Identifying Server-Side Throttling
8. Performance Bottlenecks
9. Choosing the Right Configuration
10. Practical Gobuster Examples
11. Performance Monitoring
12. Common Mistakes
13. Professional Performance Workflow
14. Troubleshooting
15. Practical Exercises

---

# 1. Introduction to Rate Limiting

Rate limiting is a mechanism used by servers and security systems to control how many requests a client can send within a specific period.

For example, a web server might enforce a policy such as:

- 10 requests per second per client.
- 100 requests per minute per IP address.
- Temporary restrictions after repeated requests.
- Additional verification when suspicious traffic is detected.

These restrictions help protect services from excessive traffic, automated abuse, and resource exhaustion.

Gobuster can generate a significant number of HTTP requests during directory and file enumeration.

Therefore, understanding request rates is essential for responsible and reliable scanning.

## Why Rate Limiting Matters

Without appropriate performance settings, an enumeration process may:

- Generate excessive traffic.
- Trigger server-side rate limits.
- Receive HTTP 429 responses.
- Cause temporary IP restrictions.
- Increase server resource consumption.
- Produce incomplete or unreliable results.

**Important:** Always obtain authorization and follow the rate limits and testing conditions defined for the target environment.

---

# 2. Concurrency vs. Request Rate

Concurrency and request rate are related concepts, but they are not the same.

## 2.1 Concurrency

Concurrency describes how many requests can be processed simultaneously.

Gobuster controls concurrency through:

```bash
-t, --threads
```

Example:

```bash
gobuster dir -u https://example.com -w wordlist.txt -t 10
```

This configures Gobuster to use 10 concurrent workers.

More workers can increase throughput, but they also increase the potential load on the target.

## 2.2 Request Rate

Request rate describes how many requests are sent within a period.

It is commonly expressed as:

- Requests per second (RPS).
- Requests per minute (RPM).
- Requests per hour.

For example:

| Request Rate | Meaning |
|---|---|
| 1 RPS | 1 request per second |
| 5 RPS | 5 requests per second |
| 60 RPM | 60 requests per minute |
| 600 RPM | 600 requests per minute |

## 2.3 Key Difference

| Concept | Controls |
|---|---|
| Concurrency | Number of simultaneous workers |
| Request rate | Frequency of requests |
| Delay | Waiting time between requests per worker |
| Timeout | Maximum waiting time for an HTTP request |

Increasing the thread count does not guarantee a proportional increase in request rate.

Actual throughput depends on response time, network conditions, server behavior, and configured delays.

---

# 3. Understanding Gobuster Performance Flags

Gobuster provides several options that influence performance.

## 3.1 Thread Count

```bash
-t, --threads
```

Controls the number of concurrent workers.

Default value in the current upstream implementation:

```text
10
```

Example:

```bash
gobuster dir -u https://example.com -w wordlist.txt -t 5
```

## 3.2 Delay

```bash
--delay
```

Controls how long each worker waits between requests.

Example:

```bash
gobuster dir -u https://example.com -w wordlist.txt --delay 500ms
```

Supported duration examples include:

```text
100ms
500ms
1s
1500ms
2s
```

## 3.3 Timeout

```bash
--timeout
```

Controls the HTTP request timeout.

The current upstream default is:

```text
10s
```

Example:

```bash
gobuster dir -u https://example.com -w wordlist.txt --timeout 20s
```

Increasing the timeout does not directly increase the request rate. It allows slower requests more time to complete.

## 3.4 Retry

```bash
--retry
```

Enables retry behavior for request timeouts.

## 3.5 Retry Attempts

```bash
--retry-attempts
```

Controls the number of retry attempts when retry behavior is enabled.

The current upstream default is 3.

Example:

```bash
gobuster dir -u https://example.com -w wordlist.txt \
  --retry \
  --retry-attempts 2
```

Retries can improve reliability when temporary network problems occur, but they can also increase total traffic and scan duration.

---

# 4. How Threads Affect Performance

Threads are one of the most important performance settings in Gobuster.

Consider a wordlist containing 10,000 entries.

Each entry may generate one or more requests, depending on the selected mode and configuration.

## 4.1 Low Thread Count

Example:

```bash
-t 2
```

Characteristics:

- Lower concurrency.
- Reduced simultaneous load.
- Potentially longer scan duration.
- Useful for sensitive or limited environments.

## 4.2 Moderate Thread Count

Example:

```bash
-t 10
```

Characteristics:

- Moderate concurrency.
- Often suitable for controlled lab environments.
- Easier to observe and troubleshoot.

## 4.3 High Thread Count

Example:

```bash
-t 50
```

Characteristics:

- Higher concurrency.
- Potentially faster enumeration.
- Increased resource consumption.
- Greater possibility of triggering server-side protections.

High thread counts are not automatically better.

## 4.4 Performance Comparison

| Threads | Expected Behavior |
|---:|---|
| 2 | Conservative concurrency |
| 5 | Low concurrency |
| 10 | Moderate concurrency |
| 20 | Higher concurrency |
| 50 | High concurrency |

These are example configurations, not universal performance recommendations.

The appropriate value depends on the authorized testing environment.

---

# 5. Understanding Delay

Delay introduces a waiting period between requests handled by each worker.

Example:

```bash
gobuster dir -u https://example.com -w wordlist.txt --delay 1s
```

This configures each worker to wait one second between its requests.

## 5.1 Why Delay Is Important

Delay can help:

- Reduce request frequency.
- Avoid overwhelming a server.
- Respect agreed testing limits.
- Make traffic patterns less aggressive.
- Improve stability in constrained environments.

## 5.2 Delay and Threads Together

Consider:

```bash
gobuster dir -u https://example.com -w wordlist.txt \
  -t 5 \
  --delay 1s
```

This uses five workers, each with a one-second waiting period between requests.

It does not mean that the entire application receives exactly one request per second.

Multiple workers can send requests independently, and network latency also affects actual throughput.

## 5.3 Understanding the Relationship

A simplified conceptual model is:

\[
R \approx \frac{T}{L+D}
\]

Where:

- \(R\) = approximate request throughput.
- \(T\) = number of workers.
- \(L\) = average request duration.
- \(D\) = configured delay.

This is only an approximation. It assumes a simplified worker model and does not account for all network, scheduling, and server-side effects.

---

# 6. HTTP Rate Limiting Responses

HTTP status codes can provide useful evidence that a server is limiting requests.

## 6.1 HTTP 429 — Too Many Requests

The server is indicating that the client has sent too many requests within a particular period.

Example:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 60
Content-Type: application/json
```

The `Retry-After` header may indicate how long the client should wait before making another request.

It can contain either:

- A delay in seconds.
- An HTTP date.

When a 429 response appears during an authorized assessment, stop or reduce the scan according to the agreed testing policy.

## 6.2 HTTP 503 — Service Unavailable

A 503 response indicates that the server is temporarily unable to handle the request.

Possible reasons include:

- Temporary server overload.
- Maintenance.
- Upstream service failure.
- Resource exhaustion.
- Infrastructure-level restrictions.

A 503 response does not automatically prove that rate limiting is active.

## 6.3 Other Potential Indicators

| Status Code | Possible Meaning |
|---|---|
| 403 | Access denied or security policy restriction |
| 429 | Too many requests |
| 503 | Service temporarily unavailable |
| 502 | Bad gateway or upstream failure |
| 504 | Gateway timeout |

Interpret status codes in context. A single response is not enough to identify the exact cause.

---

# 7. Identifying Server-Side Throttling

During an authorized scan, observe changes in the target's responses.

Possible indicators include:

- Increasing numbers of HTTP 429 responses.
- Repeated 503 responses.
- Sudden connection failures.
- Increased response times.
- Temporary access restrictions.
- A changing response body or challenge page.

## 7.1 Examine HTTP Headers

Use curl to inspect the server response:

```bash
curl -i https://example.com/
```

Look for headers such as:

```http
Retry-After: 30
```

Other potentially relevant headers may identify a proxy, CDN, or security gateway.

Do not assume that a particular header proves the presence of a specific security product.

## 7.2 Compare Response Behavior

Compare a normal request with responses observed during your authorized assessment.

Check:

1. Status code.
2. Response headers.
3. Response body.
4. Response time.
5. Whether the behavior persists.

If restrictions appear, pause the scan and coordinate with the system owner.

---

# 8. Performance Bottlenecks

Gobuster performance depends on more than its thread count.

## 8.1 Network Latency

High network latency increases the time required for requests to complete.

Possible causes:

- Geographic distance.
- Network congestion.
- VPN overhead.
- Proxy routing.

## 8.2 DNS Resolution

DNS resolution can introduce additional delays, especially in DNS enumeration workflows.

Check whether the configured resolver is reachable and responding reliably.

## 8.3 Server Response Time

A slow application can limit enumeration throughput even when many workers are configured.

## 8.4 TLS Overhead

HTTPS requests involve TLS communication.

Certificate validation, connection setup, and network conditions can affect request performance.

Do not disable certificate verification merely to improve performance.

## 8.5 Wordlist Size

A larger wordlist generally requires more enumeration work.

For example:

```text
common.txt       → smaller wordlist
medium.txt       → medium wordlist
large.txt        → larger wordlist
```

A larger wordlist is not automatically more useful.

Choose wordlists based on the scope and objective of the assessment.

---

# 9. Choosing the Right Configuration

There is no universally optimal thread count or delay.

Select values based on:

- Authorization conditions.
- Target capacity.
- Network stability.
- Testing window.
- Required coverage.
- Rate limits specified by the system owner.

## 9.1 Conservative Profile

Example for a controlled, low-impact assessment:

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -t 2 \
  --delay 1s \
  --timeout 10s
```

## 9.2 Balanced Profile

Example for a lab environment with sufficient resources:

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -t 10 \
  --delay 200ms \
  --timeout 10s
```

## 9.3 Controlled Lab Profile

Example for an isolated lab where higher concurrency is explicitly permitted:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 20 \
  --delay 100ms \
  --timeout 10s
```

These examples are starting points for experimentation, not guarantees of a particular request rate.

---

# 10. Practical Gobuster Examples

## 10.1 Run a Low-Concurrency Scan

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 2 \
  -o conservative-results.txt
```

Purpose:

- Observe baseline behavior.
- Keep concurrency low.
- Save results for analysis.

## 10.2 Add a Delay

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 5 \
  --delay 500ms \
  -o delayed-results.txt
```

Purpose:

- Introduce a waiting period per worker.
- Compare scan duration and stability.

## 10.3 Configure Timeout and Retries

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 5 \
  --timeout 15s \
  --retry \
  --retry-attempts 2
```

Purpose:

- Allow slower HTTP requests to complete.
- Retry requests that time out.
- Observe the impact on total scan duration.

## 10.4 Save a Controlled Assessment

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 5 \
  --delay 500ms \
  --timeout 10s \
  -o performance-assessment.txt
```

Purpose:

- Use a controlled configuration.
- Preserve results.
- Support later comparison.

---

# 11. Performance Monitoring

A professional assessment should record more than the final scan results.

Track:

| Metric | Why It Matters |
|---|---|
| Wordlist size | Establishes the workload |
| Thread count | Documents concurrency |
| Delay | Documents pacing |
| Timeout | Documents request limits |
| Scan duration | Measures completion time |
| HTTP 429 count | Helps identify rate limiting |
| HTTP 503 count | Helps identify service availability problems |
| Connection errors | Helps identify network instability |
| Discovered paths | Records enumeration results |

## 11.1 Compare Two Runs

Example:

| Metric | Run A | Run B |
|---|---:|---:|
| Threads | 2 | 5 |
| Delay | 0ms | 500ms |
| Wordlist entries | 1,000 | 1,000 |
| Scan duration | Record actual | Record actual |
| HTTP 429 | Record actual | Record actual |
| Connection errors | Record actual | Record actual |

Use the same target, wordlist, and filtering configuration when comparing performance.

Do not compare runs if their testing conditions are substantially different.

---

# 12. Common Mistakes

## Mistake 1: Assuming More Threads Always Means Better Performance

More workers can increase resource usage and server load.

**Better approach:** Increase concurrency only when the environment permits it and measurements justify it.

## Mistake 2: Ignoring HTTP 429

Continuing a scan after receiving repeated 429 responses can violate the agreed testing limits.

**Better approach:** Pause and follow the target owner's rate-limit instructions.

## Mistake 3: Confusing Timeout With Delay

Timeout controls how long an HTTP request can take.

Delay controls the waiting period between requests for each worker.

**Better approach:** Configure them according to their separate purposes.

## Mistake 4: Enabling Retries Without Understanding Their Impact

Retries can generate additional requests and increase scan duration.

**Better approach:** Enable retry behavior only when appropriate for the assessment.

## Mistake 5: Using a Large Wordlist Without a Reason

A huge wordlist can increase scan duration without providing useful additional discoveries.

**Better approach:** Select a relevant wordlist and expand coverage when necessary.

## Mistake 6: Treating Every 503 as Rate Limiting

A 503 response can have several causes.

**Better approach:** Inspect response headers, timing, and infrastructure behavior before drawing conclusions.

---

# 13. Professional Performance Workflow

A disciplined performance workflow should follow these steps:

1. Confirm authorization and testing limits.
2. Identify the target environment and its capacity.
3. Select an appropriate wordlist.
4. Begin with conservative concurrency.
5. Observe response times and status codes.
6. Check for 429, 503, and connection errors.
7. Adjust threads or delay only when permitted.
8. Pause if the target indicates that the request rate is excessive.
9. Record the final configuration and results.
10. Include performance observations in the assessment report.

## Recommended Decision Process

```text
Start Assessment
       |
       v
Confirm Scope and Limits
       |
       v
Select Wordlist and Threads
       |
       v
Run Controlled Enumeration
       |
       v
Observe Responses
       |
       v
Are Rate Limits or Errors Appearing?
       |
   +---+---+
   |       |
  Yes      No
   |       |
   v       v
Pause and  Continue
Review    Monitoring
Limits
   |
   v
Resume Only When Authorized
       |
       v
Document Results
```

---

# 14. Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| HTTP 429 responses | Server rate limiting | Pause and follow the agreed limits |
| HTTP 503 responses | Server overload or service failure | Investigate before continuing |
| Slow scan | High latency or slow server | Review network and target response times |
| Connection timeouts | Network instability or slow responses | Check connectivity and timeout settings |
| High resource usage | Excessive concurrency | Review thread count |
| Inconsistent results | Changing server behavior or filtering | Compare responses and scan conditions |
| Long scan duration | Large wordlist or retries | Review workload and retry configuration |

---

# 15. Practical Exercises

## Exercise 1: Understand Concurrency

Explain the difference between:

```bash
-t 2
```

and:

```bash
-t 20
```

Questions:

1. What does the thread count control?
2. Why can increasing threads increase server load?
3. Does a higher thread count guarantee a faster scan?

## Exercise 2: Understand Delay

Analyze:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 5 \
  --delay 1s
```

Questions:

1. How many workers are configured?
2. What does the one-second delay mean?
3. Does the target receive exactly one request per second?

## Exercise 3: Analyze HTTP 429

You receive the following response:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 60
```

Questions:

1. What does HTTP 429 indicate?
2. What information does `Retry-After` provide?
3. What should you do before continuing the assessment?

## Exercise 4: Analyze HTTP 503

During an assessment, the server begins returning HTTP 503.

Questions:

1. Does this necessarily mean rate limiting?
2. What other causes could explain this response?
3. Which response details would you inspect?

## Exercise 5: Build a Configuration

Create a Gobuster command for an authorized local lab with:

- Directory enumeration.
- A provided wordlist.
- Five threads.
- A 500ms delay.
- A 10-second timeout.
- An output file.

Explain why you selected each option.

## Exercise 6: Performance Comparison

Run two controlled scans against your local lab:

- Run A: 2 threads.
- Run B: 5 threads.

Keep the wordlist and other settings consistent.

Record:

- Scan duration.
- Number of discovered paths.
- HTTP errors.
- Connection errors.

Explain whether the second configuration improved performance without causing instability.

---

# Summary

In this lesson, you learned:

- What rate limiting means.
- The difference between concurrency and request rate.
- How Gobuster threads affect performance.
- How per-worker delay influences request pacing.
- How timeout and retry settings affect scan behavior.
- How to recognize HTTP 429 and 503 responses.
- How to identify performance bottlenecks.
- How to select controlled configurations.
- How to measure and document scan performance.

---

# Final Key Takeaways

✓ Concurrency and request rate are different concepts.

✓ Gobuster uses `-t` to configure worker concurrency.

✓ `--delay` controls the waiting period between requests for each worker.

✓ `--timeout` controls HTTP request timeout.

✓ Retries can increase the total number of requests.

✓ HTTP 429 is an important rate-limiting signal.

✓ HTTP 503 does not automatically indicate rate limiting.

✓ More threads do not always mean better performance.

✓ Professional enumeration requires monitoring, authorization, and documentation.

---

# What's Next?

In the next lesson, we will investigate common Gobuster problems and learn how to diagnose and resolve them systematically.

**Next Lesson:** `19_Troubleshooting.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster Global Options Source Code](https://github.com/OJ/gobuster/blob/master/cli/options.go)
- [Gobuster Official Releases](https://github.com/OJ/gobuster/releases)
- [HTTP Semantics — RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)
- [HTTP Status Code 429 — RFC 6585](https://www.rfc-editor.org/rfc/rfc6585)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Improve
</p>

