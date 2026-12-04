# Gobuster Master Academy

# Course 08

# Timeout and Delay

---

## Course Information

**Course Number:** 08

**Difficulty:** Intermediate

**Estimated Reading Time:** 50–60 Minutes

**Prerequisites:** Courses 01–07

**Tool:** Gobuster

**Category:** Request Timing and Network Reliability

---

# Table of Contents

1. Introduction to Timeout and Delay
2. What Is a Timeout?
3. What Is a Delay?
4. Timeout vs Delay
5. Understanding the Timeout Flag
6. Understanding the Delay Flag
7. Duration Formats
8. Timeout and Concurrent Workers
9. Retry on Timeout
10. Retry Attempts
11. How Timeout and Delay Affect Performance
12. Common Timeout Scenarios
13. Practical Configurations
14. Troubleshooting
15. Common Mistakes
16. Practical Exercises
17. Summary

---

# 1. Introduction to Timeout and Delay

Gobuster communicates with remote services during enumeration.

Every request requires time.

Sometimes a server responds quickly. Sometimes it responds slowly. In other situations, a connection may fail or a response may never arrive.

Gobuster provides timing options to control these situations.

Two important concepts are:

- **Timeout:** How long Gobuster waits for an operation before treating it as timed out.
- **Delay:** How long each worker waits between requests.

These options serve different purposes.

Understanding the distinction is essential for building reliable enumeration workflows.

## Learning Objectives

After completing this lesson, you should be able to:

- Explain timeout behavior.
- Explain delay behavior.
- Distinguish timeout from delay.
- Configure HTTP timeouts.
- Configure per-worker delays.
- Understand retry behavior.
- Configure retry attempts.
- Recognize timeout-related errors.
- Understand the impact of timing options on performance.
- Troubleshoot slow or unreliable connections.

---

# 2. What Is a Timeout?

A timeout is a maximum waiting period for an operation.

In Gobuster's HTTP configuration, the timeout determines how long an HTTP operation can take before it is treated as timed out.

Consider this situation:

1. Gobuster sends an HTTP request.
2. The server receives the request.
3. The server begins processing it.
4. Gobuster waits for the response.
5. The configured timeout is reached.

If the operation has not completed within the configured time, a timeout can occur.

## Example

Imagine the configured timeout is five seconds.

```text
Request Sent
     |
     v
Waiting for Response
     |
     v
5 Seconds Elapsed
     |
     v
Timeout
```

A timeout does not necessarily mean that the server is offline.

Possible explanations include:

- Slow server processing.
- Network congestion.
- Connection problems.
- Firewall interference.
- An unavailable service.
- A response that takes longer than the configured limit.

---

# 3. What Is a Delay?

A delay controls how long a worker waits between requests.

Gobuster supports the global `--delay` option.

Short form:

```bash
-d
```

Long form:

```bash
--delay
```

## Example

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -d 1s
```

This configures a one-second delay between requests for each worker.

## Why Use Delay?

Delay is useful when:

- Working with systems that have request-rate restrictions.
- Reducing request frequency.
- Testing slower services.
- Following an agreed testing policy.
- Reducing unnecessary pressure on a server.

## Important

Delay does not specify how long Gobuster waits for a response.

It specifies the waiting interval between requests for each worker.

---

# 4. Timeout vs Delay

This is the most important distinction in this lesson.

| Characteristic | Timeout | Delay |
|---|---|---|
| Purpose | Limits operation waiting time | Controls time between requests |
| Controls | Waiting for an operation to complete | Request scheduling |
| Flag | `--timeout` | `--delay` |
| Short form | `-to` | `-d` |
| Example | `--timeout 10s` | `--delay 1s` |
| Main concern | Network reliability | Request frequency |

## Visual Comparison

**Timeout**

```text
Request Sent
     |
     v
Wait for Response
     |
     v
Timeout Limit Reached
     |
     v
Operation Times Out
```

**Delay**

```text
Request 1
     |
     v
Wait for Response
     |
     v
Delay Interval
     |
     v
Request 2
```

## Example: Using Both

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --timeout 15s \
  --delay 1s
```

Configuration:

- HTTP timeout: 15 seconds.
- Per-worker delay: 1 second.

These settings control different parts of the request workflow.

---

# 5. Understanding the Timeout Flag

Gobuster exposes the HTTP timeout option through its shared HTTP configuration.

## Syntax

Short form:

```bash
--timeout 10s
```

Long form:

```bash
--timeout 10s
```

Short alias:

```bash
--timeout 10s
```

The actual short alias is `-to`.

## Default Value

The current upstream shared HTTP configuration defines:

```text
HTTP timeout: 10 seconds
```

## Example 1 — Default Timeout

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt
```

No explicit timeout is supplied.

## Example 2 — Five-Second Timeout

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --timeout 5s
```

## Example 3 — Fifteen-Second Timeout

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --timeout 15s
```

## Example 4 — Thirty-Second Timeout

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --timeout 30s
```

## When Should You Increase Timeout?

Consider increasing the timeout when:

- The authorized target responds slowly.
- The network has high latency.
- The service requires longer processing time.
- You observe legitimate requests timing out.

Increasing timeout does not fix every connection problem.

It only changes the configured waiting limit.

---

# 6. Understanding the Delay Flag

The delay option controls the waiting interval between requests for each worker.

## Syntax

Short form:

```bash
-d 500ms
```

Long form:

```bash
--delay 500ms
```

## Example 1 — 500 Milliseconds

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -d 500ms
```

## Example 2 — One Second

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --delay 1s
```

## Example 3 — Two Seconds

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --delay 2s
```

## How Delay Works with Multiple Workers

Suppose you configure:

```bash
-t 3
-d 1s
```

There are three concurrent workers.

Each worker observes its own one-second delay between requests.

Conceptually:

```text
Worker 1:
Request → Wait 1s → Request

Worker 2:
Request → Wait 1s → Request

Worker 3:
Request → Wait 1s → Request
```

This does not mean that the entire program sends only one request every second.

Multiple workers can operate concurrently.

---

# 7. Duration Formats

Gobuster uses Go duration formats for its timeout and delay options.

Common duration units include:

| Unit | Meaning | Example |
|---|---|---|
| `ns` | Nanoseconds | `500ns` |
| `us` | Microseconds | `500us` |
| `ms` | Milliseconds | `500ms` |
| `s` | Seconds | `5s` |
| `m` | Minutes | `2m` |
| `h` | Hours | `1h` |

## Examples

```bash
--timeout 5s
```

Five seconds.

```bash
--timeout 1500ms
```

One and a half seconds.

```bash
--delay 500ms
```

Half a second.

```bash
--delay 2s
```

Two seconds.

## Invalid Duration Example

```bash
--timeout five-seconds
```

This is not a valid Go duration expression.

Use:

```bash
--timeout 5s
```

## Practical Tip

Use explicit units.

Prefer:

```bash
--delay 1s
```

Instead of relying on ambiguous values.

---

# 8. Timeout and Concurrent Workers

Timeout and concurrency influence each other during enumeration.

Consider:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 5 \
  --timeout 10s
```

This configuration uses:

- Five concurrent workers.
- A ten-second HTTP timeout.

Each worker can process requests concurrently.

If a request takes too long, the configured timeout can cause it to fail.

## Why Does This Matter?

Imagine that multiple requests are waiting for a slow server.

If the timeout is too short, valid but slow responses may fail.

If the timeout is unnecessarily long, workers may remain occupied while waiting for unresponsive operations.

## Configuration Considerations

| Situation | Consideration |
|---|---|
| Fast local service | Shorter timeout may be sufficient |
| Slow authorized service | A longer timeout may be appropriate |
| Unstable network | Investigate connectivity before changing values |
| High concurrency | Monitor connection behavior |
| Rate-limited service | Use approved delay and concurrency limits |

Do not increase timeout automatically whenever a scan is slow.

First determine whether the issue is latency, rate limiting, connectivity, or server availability.

---

# 9. Retry on Timeout

Gobuster's shared HTTP options include a retry setting.

This option controls whether Gobuster should retry after a request timeout.

## Retry Flag

```bash
--retry
```

This enables retry behavior for request timeouts.

## Example

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --timeout 10s \
  --retry
```

## Why Are Retries Useful?

A timeout can happen because of temporary network conditions.

Retrying may allow a request to succeed when the original failure was temporary.

However, retries can also increase total execution time and request volume.

## Important

Retrying is not a general solution for:

- Incorrect target addresses.
- Persistent network failures.
- Unavailable services.
- Invalid configurations.
- Server-side restrictions.

Use retries only when they make sense for the authorized testing environment.

---

# 10. Retry Attempts

Gobuster provides a retry-attempts option.

Short form:

```bash
-ra
```

Long form:

```bash
--retry-attempts
```

## Default Value

The current upstream shared HTTP configuration defines:

```text
Retry attempts: 3
```

## Example 1 — Default Attempts

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --retry
```

Retry behavior is enabled, using the configured default retry-attempt count.

## Example 2 — Five Retry Attempts

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --retry \
  --retry-attempts 5
```

## Example 3 — One Retry Attempt

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --retry \
  --retry-attempts 1
```

## Important Distinction

The retry-attempt setting configures the retry count.

It does not independently enable retry behavior.

Use `--retry` when you want timeout retries enabled.

## Retry and Delay Are Different

| Option | Purpose |
|---|---|
| `--retry` | Enables timeout retries |
| `--retry-attempts` | Configures the retry count |
| `--timeout` | Configures the HTTP timeout |
| `--delay` | Configures the per-worker request delay |

---

# 11. How Timeout and Delay Affect Performance

Timing options influence enumeration duration.

Consider a wordlist containing 1,000 candidates.

The actual execution time depends on:

- Number of workers.
- Server response time.
- Network latency.
- Timeout configuration.
- Delay configuration.
- Retry behavior.
- Connection failures.

## 11.1 Long Timeout

A longer timeout can allow slow requests to complete.

However, it can also cause workers to wait longer for unresponsive operations.

## 11.2 Short Timeout

A shorter timeout can reduce waiting on unresponsive operations.

However, it may cause valid slow responses to fail.

## 11.3 Long Delay

A longer delay reduces request frequency per worker.

This can be useful when following strict request-rate limits.

However, it increases the time required to process a wordlist.

## 11.4 Retry Behavior

Retries can recover from temporary timeouts.

But repeated retries increase the amount of work.

## Performance Summary

| Configuration | Potential Effect |
|---|---|
| Longer timeout | More time for slow responses |
| Shorter timeout | Less waiting on timed-out operations |
| Longer delay | Lower request frequency |
| More retries | More opportunities for temporary recovery |
| Higher concurrency | More simultaneous work |

There is no universally optimal timing configuration.

Choose values based on the service and approved testing limits.

---

# 12. Common Timeout Scenarios

## Scenario 1 — Server Responds Slowly

Possible cause:

- Application processing takes longer than expected.

First action:

- Measure normal response times.
- Check service health.
- Adjust timeout only if justified.

## Scenario 2 — Connection Timeout

Possible causes:

- Network connectivity issues.
- Firewall restrictions.
- Unavailable target.
- Incorrect network configuration.

First action:

- Verify that the target is reachable.

## Scenario 3 — Intermittent Timeouts

Possible causes:

- Temporary network congestion.
- Unstable service.
- Resource pressure.

First action:

- Inspect error frequency.
- Check whether failures are consistent or intermittent.
- Consider retry behavior if appropriate.

## Scenario 4 — HTTP 429

This is an HTTP response indicating that the client has sent too many requests within a given period.

It is not the same as a network timeout.

First action:

- Respect the server's rate limit.
- Reduce the approved request workload.
- Coordinate with the system owner.

## Scenario 5 — Connection Refused

A connection refusal usually indicates that the destination actively rejected the connection.

Possible explanations include:

- No service listening on the target port.
- Incorrect port.
- Firewall rejection.

Increasing the timeout is not normally the solution.

---

# 13. Practical Configurations

The following examples use a local lab target.

## Example 1 — Default Timing

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt
```

Uses the configured defaults.

## Example 2 — Explicit HTTP Timeout

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --timeout 15s
```

Sets the HTTP timeout to fifteen seconds.

## Example 3 — Controlled Delay

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --delay 1s
```

Sets a one-second delay per worker.

## Example 4 — Timeout and Delay Together

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --timeout 15s \
  --delay 1s
```

Configures both timing options.

## Example 5 — Enable Retry

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --timeout 10s \
  --retry
```

Enables retries after request timeouts.

## Example 6 — Configure Retry Attempts

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --timeout 10s \
  --retry \
  --retry-attempts 5
```

Enables retry behavior and configures five retry attempts.

## Example 7 — Combined Configuration

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 5 \
  --timeout 15s \
  --delay 500ms \
  --retry \
  --retry-attempts 3 \
  -o results.txt
```

Configuration:

- Five concurrent workers.
- Fifteen-second HTTP timeout.
- 500-millisecond delay per worker.
- Timeout retry enabled.
- Three configured retry attempts.
- Results saved to a file.

---

# 14. Troubleshooting

Use this table when Gobuster encounters timing problems.

| Symptom | Possible Cause | Suggested Action |
|---|---|---|
| Requests time out | Timeout too short or network problem | Investigate response time and connectivity |
| Slow enumeration | Long delay or slow server | Review timing configuration |
| Repeated failures | Target instability | Check service health |
| HTTP 429 | Rate limiting | Respect request limits |
| Connection refused | Service unavailable or wrong port | Verify host and port |
| Some requests succeed, others fail | Intermittent connectivity | Inspect error patterns |
| Long execution after failures | Long timeout or retries | Review timeout and retry settings |

## Diagnostic Workflow

Follow this sequence:

1. Verify the target address.
2. Confirm that the service is reachable.
3. Check the application's response time.
4. Inspect Gobuster's error messages.
5. Review timeout configuration.
6. Review delay and thread settings.
7. Enable retry only when appropriate.
8. Repeat the test in a controlled environment.

## Verify HTTP Timeout Options

Run:

```bash
gobuster dir --help
```

Look for:

```text
--timeout duration
--retry
--retry-attempts int
```

## Verify Global Delay

Look for:

```text
-d, --delay duration
```

Available aliases and options can differ between Gobuster versions.

---

# 15. Common Mistakes

## Mistake 1 — Confusing Timeout with Delay

Incorrect assumption:

```text
Timeout = Time between requests
```

Correct:

```text
Timeout = Maximum configured HTTP operation waiting time
Delay   = Waiting interval between requests per worker
```

## Mistake 2 — Increasing Timeout Without Investigation

A longer timeout does not fix an incorrect target address or an unavailable service.

Investigate connectivity first.

## Mistake 3 — Setting an Invalid Duration

Incorrect:

```bash
--timeout 10seconds
```

Correct:

```bash
--timeout 10s
```

## Mistake 4 — Assuming Delay Is Global

A one-second delay is applied per worker.

It does not mean that the entire program sends exactly one request every second.

## Mistake 5 — Enabling Retry Without Understanding the Impact

Retries can increase execution time and request volume.

Use them deliberately.

## Mistake 6 — Treating HTTP 429 as a Timeout

HTTP 429 is a server response.

A timeout is a failure to complete an operation within the configured waiting limit.

These are different conditions.

## Mistake 7 — Suppressing Errors During Troubleshooting

Using `--no-error` can hide useful information.

Keep errors visible when diagnosing problems.

---

# 16. Practical Exercises

Perform these exercises in a local lab or an authorized testing environment.

## Exercise 1 — Explain Timeout

What does the following option configure?

```bash
--timeout 20s
```

Explain what happens if an HTTP operation does not complete within the configured timeout.

## Exercise 2 — Explain Delay

What does this option configure?

```bash
--delay 1s
```

Does it apply globally or per worker?

## Exercise 3 — Identify the Difference

Explain the difference between:

```bash
--timeout 10s
```

and:

```bash
--delay 10s
```

## Exercise 4 — Configure Both

Create a Gobuster command that uses:

- Your custom wordlist.
- Five threads.
- A fifteen-second HTTP timeout.
- A one-second delay.

## Exercise 5 — Enable Retry

Modify your previous command to enable timeout retries.

Use five retry attempts.

## Exercise 6 — Diagnose a Timeout

A request repeatedly times out.

List at least three possible explanations.

Describe what you would investigate before increasing the timeout.

## Exercise 7 — Analyze HTTP 429

Your application responds with HTTP 429.

Explain:

1. What the response means.
2. Why it is different from a timeout.
3. What you should do during an authorized assessment.

## Exercise 8 — Duration Conversion

Convert these values into seconds:

| Duration | Seconds |
|---|---:|
| `500ms` | ? |
| `1500ms` | ? |
| `2s` | ? |
| `30s` | ? |
| `1m` | ? |

## Exercise 9 — Configuration Analysis

Analyze this command:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 5 \
  --timeout 20s \
  --delay 500ms \
  --retry \
  --retry-attempts 3
```

Identify the purpose of every timing-related option.

---

# 17. Summary

Timeout and delay are two separate timing controls.

Timeout defines the maximum configured waiting period for an HTTP operation.

Delay defines the waiting interval between requests for each worker.

Gobuster also supports timeout retry behavior and a configurable retry-attempt count.

These settings influence reliability, request frequency, and total execution time.

A reliable configuration should be based on observed network behavior and the authorized testing requirements.

---

# Final Key Takeaways

✓ Timeout and delay are different concepts.

✓ `--timeout` configures the HTTP timeout.

✓ The current upstream shared HTTP default is 10 seconds.

✓ `--delay` configures the waiting interval between requests per worker.

✓ Duration values use formats such as `500ms`, `5s`, and `2m`.

✓ `--retry` enables retry behavior after request timeouts.

✓ `--retry-attempts` configures the retry count.

✓ The current upstream retry-attempt default is 3.

✓ Retries can increase total execution time and request volume.

✓ HTTP 429 is not a timeout.

✓ Increasing timeout does not solve every network problem.

✓ Always investigate the cause of timing failures before changing configuration.

---

# What's Next?

In the next lesson, you will learn:

- How Gobuster displays results.
- How to save enumeration output.
- Output file management.
- Organizing scan results.
- Preserving assessment evidence.
- Building reproducible workflows.
- Practical reporting techniques.

**Next Lesson:** `09_Output_and_Reporting.md`

---

## References

- [Official Gobuster Repository](https://github.com/OJ/gobuster)
- [Gobuster HTTP Options](https://github.com/OJ/gobuster/blob/master/cli/options.go)
- [Gobuster HTTP Configuration](https://github.com/OJ/gobuster/blob/master/libgobuster/options_http.go)
- [Gobuster DNS Mode](https://github.com/OJ/gobuster/blob/master/cli/dns/dns.go)
- [Go Documentation — time Package](https://pkg.go.dev/time)
- [MDN — HTTP 429 Too Many Requests](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/429)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Improve
</p>