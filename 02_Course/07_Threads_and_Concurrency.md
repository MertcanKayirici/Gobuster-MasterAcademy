# Gobuster Master Academy

# Course 07

# Threads and Concurrency

---

## Course Information

**Course Number:** 07

**Difficulty:** Beginner to Intermediate

**Estimated Reading Time:** 45–55 Minutes

**Prerequisites:** Courses 01–06

**Tool:** Gobuster

**Category:** Performance and Concurrency Management

---

# Table of Contents

1. Introduction to Concurrency
2. What Is a Thread?
3. Sequential vs Concurrent Execution
4. How Gobuster Uses Threads
5. Understanding the Threads Flag
6. Default Thread Configuration
7. Thread Count and Performance
8. Threads and Wordlist Size
9. Threads and Network Latency
10. Threads and Server Resources
11. Threads and Rate Limiting
12. Choosing an Appropriate Thread Count
13. Practical Thread Configurations
14. Monitoring Resource Usage
15. Common Concurrency Problems
16. Troubleshooting
17. Practical Exercises
18. Summary

---

# 1. Introduction to Concurrency

Gobuster is designed to perform enumeration efficiently.

Imagine a wordlist containing 1,000 candidate directories.

Gobuster needs to send requests for these candidates and analyze the responses.

There are two general ways to perform this work:

- Sequential execution: Process one request at a time.
- Concurrent execution: Process multiple requests at the same time.

Concurrency allows Gobuster to process multiple candidates without waiting for every previous request to finish.

This is one of the reasons Gobuster can enumerate large wordlists efficiently.

## Learning Objectives

After completing this lesson, you should be able to:

- Explain threads and concurrency.
- Understand sequential and concurrent execution.
- Explain how Gobuster uses worker concurrency.
- Configure thread counts.
- Understand performance trade-offs.
- Recognize resource limitations.
- Understand how concurrency interacts with delays and rate limits.
- Choose appropriate thread counts for authorized testing.
- Troubleshoot concurrency-related problems.

---

# 2. What Is a Thread?

A thread is an execution unit within a process.

A program can use multiple threads to perform different tasks concurrently.

For example, imagine an application processing 100 requests.

With one worker, requests are processed one after another.

With multiple workers, several requests can be in progress at the same time.

## Simple Illustration

```text
One Worker:

Request 1
   |
Request 2
   |
Request 3
   |
Request 4
```

Multiple workers:

```text
Worker 1: Request 1 ---- Request 4

Worker 2: Request 2 ---- Request 5

Worker 3: Request 3 ---- Request 6
```

The second example allows multiple requests to be handled concurrently.

## Why Are Threads Useful?

Network requests frequently involve waiting.

For example:

1. Gobuster sends a request.
2. The server receives it.
3. The server processes it.
4. The server sends a response.
5. Gobuster analyzes the response.

While one worker waits for a response, another worker can work on a different candidate.

This helps improve throughput.

---

# 3. Sequential vs Concurrent Execution

Let's compare two approaches.

## 3.1 Sequential Execution

In sequential execution, requests are processed one at a time.

```text
Request 1 → Response 1
                 |
Request 2 → Response 2
                 |
Request 3 → Response 3
                 |
Request 4 → Response 4
```

Advantages:

- Simple execution model.
- Lower simultaneous request volume.
- Easier to control request frequency.

Disadvantages:

- Network waiting time can reduce throughput.
- Large wordlists may take longer to process.

## 3.2 Concurrent Execution

With concurrent execution, multiple requests can be in progress.

```text
             ┌── Request 1
             |
Worker Pool ─┼── Request 2
             |
             ├── Request 3
             |
             └── Request 4
```

Advantages:

- Better utilization during network waiting.
- Potentially higher throughput.
- More efficient processing of large candidate lists.

Disadvantages:

- Greater simultaneous request volume.
- Increased resource usage.
- Higher risk of triggering server-side limits.
- More complicated performance behavior.

## Comparison

| Characteristic | Sequential | Concurrent |
|---|---|---|
| Requests in progress | Usually one | Multiple |
| Throughput | Usually lower | Potentially higher |
| Resource usage | Lower | Potentially higher |
| Request coordination | Simpler | More complex |
| Large wordlists | Slower in many cases | Often more efficient |

Concurrency does not automatically guarantee faster execution.

Actual performance depends on the target, network, system, and configuration.

---

# 4. How Gobuster Uses Threads

Gobuster uses concurrent workers to process candidate entries.

A simplified architecture:

```text
             Wordlist
                |
                v
         Candidate Reader
                |
                v
           Work Queue
                |
       ┌────────┼────────┐
       |        |        |
       v        v        v
    Worker 1 Worker 2 Worker 3
       |        |        |
       v        v        v
    Request  Request  Request
       |        |        |
       └────────┼────────┘
                |
                v
         Response Analysis
                |
                v
           Result Output
```

## 4.1 Candidate Reader

The wordlist provides candidate values.

For example:

```text
admin
api
backup
login
```

## 4.2 Work Distribution

Candidates are distributed for processing.

## 4.3 Concurrent Workers

Workers process their assigned candidates.

The number of concurrent workers is controlled by the thread configuration.

## 4.4 Request Processing

Depending on the selected mode, each worker performs the relevant operation.

For directory enumeration, this normally involves HTTP requests.

For DNS enumeration, it involves DNS lookups.

## 4.5 Result Handling

Responses are processed and relevant results are displayed or saved.

**Important:** This is a conceptual architecture. It explains the concurrency workflow rather than documenting every internal implementation detail.

---

# 5. Understanding the Threads Flag

Gobuster uses the `--threads` option to configure concurrent workers.

Short form:

```bash
-t
```

Long form:

```bash
--threads
```

## Syntax

```bash
gobuster dir -u http://127.0.0.1:8080 -w wordlist.txt -t 10
```

This configures ten concurrent workers.

## Example 1 — One Thread

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 1
```

This uses one worker.

## Example 2 — Five Threads

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 5
```

This uses five workers.

## Example 3 — Ten Threads

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 10
```

This uses the default thread count explicitly.

## Example 4 — Twenty Threads

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 20
```

This configures twenty workers.

---

# 6. Default Thread Configuration

The current upstream Gobuster global configuration defines:

```text
Default threads: 10
```

If you do not specify `-t`, Gobuster uses ten threads.

For example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt
```

And:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 10
```

Both use the same default concurrency setting.

## Inspect Your Installed Version

Use:

```bash
gobuster dir --help
```

Look for:

```text
-t, --threads int
```

The help output is the best way to verify the options and defaults supported by your installed binary.

---

# 7. Thread Count and Performance

Thread count influences how many workers can process candidates concurrently.

Consider these configurations:

| Threads | General Configuration |
|---|---|
| 1 | Single worker |
| 5 | Low concurrency |
| 10 | Default concurrency |
| 20 | Increased concurrency |
| 50 | High concurrency |
| 100 | Very high concurrency |

These are illustrative configurations, not universal recommendations.

## 7.1 Does Increasing Threads Always Increase Speed?

No.

Imagine a target server that can efficiently process only a limited number of requests at once.

Increasing the worker count beyond that capacity may cause:

- Longer response times.
- Connection failures.
- Rate limiting.
- Server resource pressure.
- Reduced overall throughput.

## 7.2 Diminishing Returns

Performance improvements often become smaller as concurrency increases.

For example:

```text
Threads:  1 → 5 → 10 → 20 → 40
```

The increase from one to five threads may provide a noticeable improvement.

The increase from twenty to forty may provide little improvement or even reduce performance.

This is known as diminishing returns.

## 7.3 The Optimal Thread Count

The optimal value depends on:

- Target capacity.
- Network conditions.
- Response time.
- Client resources.
- Rate limits.
- Testing requirements.

There is no universally optimal thread count.

---

# 8. Threads and Wordlist Size

Thread count and wordlist size work together.

Consider three wordlists:

| Wordlist | Entries |
|---|---:|
| Small | 1,000 |
| Medium | 10,000 |
| Large | 100,000 |

A larger wordlist generally requires more work.

However, the total execution time is not determined by wordlist size alone.

It also depends on request latency, concurrency, retries, delays, and server behavior.

## Example

Suppose you are testing a local application with 1,000 candidates.

Command:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w small.txt \
  -t 5
```

For a larger list:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w large.txt \
  -t 10
```

The second command uses a larger wordlist and more workers.

It does not follow that it will be exactly twice as fast or take a predictable amount of time.

---

# 9. Threads and Network Latency

Network latency is the time required for data to travel between systems and for a response to become available.

Imagine a request takes 500 milliseconds to receive a response.

With one worker, that worker must wait for the response before processing its next candidate.

With multiple workers, other requests can be in progress during that waiting period.

This is why concurrency is particularly useful for network-oriented tools.

## Example

```text
Single Worker:

Request 1 ───── Waiting ───── Response
Request 2 ───── Waiting ───── Response
Request 3 ───── Waiting ───── Response
```

```text
Multiple Workers:

Worker 1: Request 1 ─ Waiting ─ Response

Worker 2: Request 2 ─ Waiting ─ Response

Worker 3: Request 3 ─ Waiting ─ Response
```

## Important

High latency does not automatically mean you should increase threads indefinitely.

More concurrency can increase network pressure and cause additional failures.

---

# 10. Threads and Server Resources

Concurrency affects both the client and the target.

## 10.1 Client-Side Resources

Gobuster runs on your system.

Higher concurrency may increase:

- CPU activity.
- Memory usage.
- Open network connections.
- Network traffic.
- Operating-system resource consumption.

## 10.2 Server-Side Resources

The target may need to process multiple requests.

Higher concurrency may increase:

- CPU utilization.
- Memory consumption.
- Connection count.
- Application worker usage.
- Database activity.

## 10.3 Why This Matters

A test environment may have limited resources.

For example, a small local virtual machine may not handle a large number of concurrent requests efficiently.

Use a configuration that respects the capacity of the environment.

---

# 11. Threads and Rate Limiting

Rate limiting restricts how frequently a client can send requests.

Servers may use rate limiting to:

- Protect application resources.
- Prevent excessive traffic.
- Control automated clients.
- Reduce abuse.
- Maintain service availability.

## Example

A service may temporarily reject requests when it receives too many within a short period.

Possible responses include:

```text
HTTP 429 Too Many Requests
```

The server may also use connection resets, temporary blocks, or other mechanisms.

## Thread Count Is Not the Same as Request Rate

This distinction is important.

**Threads** describe concurrent workers.

**Request rate** describes how many requests are sent over a period of time.

Increasing thread count can increase request rate, but the relationship depends on response times and delay configuration.

## Example

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 5 \
  -d 1s
```

This configures:

- Five workers.
- A one-second delay between requests for each worker.

The delay is per worker, not a single global pause between every request.

## Responsible Testing

If you encounter rate limiting:

1. Stop or reduce the test workload.
2. Review the authorized testing limits.
3. Lower concurrency if appropriate.
4. Introduce a suitable delay.
5. Coordinate with the system owner.

Do not attempt to bypass an organization's testing restrictions.

---

# 12. Choosing an Appropriate Thread Count

Thread selection should be based on the testing environment.

## 12.1 Local Lab

For a small local application, begin with a modest number of workers.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 5
```

## 12.2 Controlled Test Environment

For a test environment with known capacity, use the approved concurrency configuration.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 10
```

## 12.3 Restricted Environment

If the environment requires lower request volume:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 2 \
  -d 1s
```

## 12.4 Selection Reference

| Environment | Starting Point |
|---|---|
| Small local lab | 1–5 threads |
| Normal controlled lab | 5–10 threads |
| Capacity-tested environment | Follow approved limits |
| Rate-limited environment | Lower concurrency and suitable delay |

These are starting examples, not fixed performance rules.

---

# 13. Practical Thread Configurations

Let's compare several commands.

## Example 1 — Single Worker

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 1
```

Use this to understand single-worker execution.

## Example 2 — Five Workers

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 5
```

A modest concurrency configuration.

## Example 3 — Ten Workers

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 10
```

Uses the default thread count explicitly.

## Example 4 — Controlled Concurrency and Delay

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 5 \
  -d 500ms
```

Uses five workers with a 500-millisecond per-worker delay.

## Example 5 — Save Results

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 5 \
  -o results.txt
```

Results are saved to a file.

---

# 14. Monitoring Resource Usage

You can monitor your system while Gobuster is running.

## 14.1 Linux — top

```bash
top
```

Displays running processes and resource usage.

## 14.2 Linux — htop

```bash
htop
```

Provides an interactive process monitor.

Install it if necessary:

```bash
sudo apt install htop
```

## 14.3 Process Information

Find Gobuster:

```bash
pgrep -a gobuster
```

## 14.4 Network Connections

You can inspect network connections using:

```bash
ss -tan
```

This displays TCP socket information.

## 14.5 Windows

On Windows, you can use:

- Task Manager.
- Resource Monitor.
- Performance Monitor.

If Gobuster runs inside WSL, monitor the Linux process from within WSL and observe overall resource usage from Windows as well.

## What Should You Observe?

During a controlled test, observe:

- CPU usage.
- Memory consumption.
- Network activity.
- Connection behavior.
- Target response times.
- Error frequency.

Do not focus only on speed. Stability and result quality matter too.

---

# 15. Common Concurrency Problems

## Problem 1 — Target Becomes Slow

Possible cause:

- Too many concurrent requests.
- Insufficient server resources.
- Network congestion.

Solution:

Reduce concurrency and review the target's capacity.

## Problem 2 — Connection Errors

Possible causes:

- Network instability.
- Server-side connection limits.
- Temporary service failures.
- Excessive request volume.

Solution:

Inspect error output and verify network connectivity.

## Problem 3 — HTTP 429 Responses

Possible cause:

- The server is applying rate limits.

Solution:

Stop or reduce the test workload and follow the agreed testing limits.

## Problem 4 — Increasing Threads Does Not Improve Speed

Possible causes:

- The target is already saturated.
- Network latency is dominant.
- Client resources are limited.
- The server is rate limiting requests.

Solution:

Compare performance using controlled configurations.

## Problem 5 — System Resource Usage Increases

Possible cause:

- Higher concurrency.
- More simultaneous network connections.
- Additional processing overhead.

Solution:

Reduce the thread count and monitor resource consumption.

---

# 16. Troubleshooting

Use this checklist when concurrency behaves unexpectedly.

| Symptom | Possible Explanation | First Action |
|---|---|---|
| Slow enumeration | High latency | Check network conditions |
| Repeated connection failures | Target or network instability | Reduce workload |
| HTTP 429 | Rate limiting | Respect the limit |
| High CPU usage | Increased processing load | Reduce threads |
| High memory usage | Resource pressure | Monitor and reduce workload |
| No speed improvement | Bottleneck elsewhere | Compare controlled tests |
| Target becomes unresponsive | Excessive request pressure | Stop the test and investigate |

## Diagnostic Approach

Change one variable at a time.

For example:

1. Run with one thread.
2. Record execution time and errors.
3. Run with five threads.
4. Compare the results.
5. Run with ten threads only if permitted.
6. Compare resource usage and response behavior.

This makes it easier to understand the effect of concurrency.

---

# 17. Practical Exercises

Use a local application or an authorized lab environment.

## Exercise 1 — Identify Thread Configuration

What does this command configure?

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 5
```

Explain the purpose of `-t 5`.

## Exercise 2 — Compare Sequential and Concurrent Execution

Run a controlled test with:

```bash
-t 1
```

Then repeat with:

```bash
-t 5
```

Compare:

- Execution time.
- CPU usage.
- Network activity.
- Error count.

Do not assume that the second configuration must always be faster.

## Exercise 3 — Use the Default

Run Gobuster without specifying `-t`.

Then inspect the help output:

```bash
gobuster dir --help
```

What is the default thread count in the current upstream configuration?

## Exercise 4 — Introduce a Delay

Create a command using:

```bash
-t 5
-d 500ms
```

Explain how the delay interacts with the worker count.

## Exercise 5 — Investigate Rate Limiting

In a controlled local lab, observe how the application behaves under different approved request loads.

Identify whether it returns any rate-limit responses.

Explain why increasing threads is not always a good solution.

## Exercise 6 — Monitor Resources

Run:

```bash
htop
```

Start a small Gobuster enumeration.

Observe resource usage while the command is running.

Record your findings.

## Exercise 7 — Choose a Configuration

You have a small local test application and a wordlist containing 5,000 entries.

Choose a starting thread count and explain your decision.

## Exercise 8 — Diagnose a Problem

A Gobuster scan becomes slower after increasing the thread count from 10 to 50.

List at least three possible explanations.

Describe how you would investigate the problem without immediately increasing concurrency again.

---

# 18. Summary

Concurrency allows Gobuster to process multiple candidates simultaneously.

The `-t` or `--threads` option controls the number of concurrent workers.

The current upstream default is ten threads.

Increasing the thread count can improve throughput, but excessive concurrency can cause resource pressure, connection failures, and rate limiting.

The best configuration depends on the target, network, system resources, and testing restrictions.

A controlled approach is more reliable than simply choosing the largest thread count.

---

# Final Key Takeaways

✓ A thread is an execution unit within a process.

✓ Concurrency allows multiple tasks to be in progress.

✓ Gobuster uses concurrent workers to process candidates.

✓ The `-t` flag controls the worker count.

✓ The current upstream default is 10 threads.

✓ More threads do not always mean better performance.

✓ Network latency can influence the benefits of concurrency.

✓ High concurrency can increase client and server resource usage.

✓ Threads and request rate are related but not identical.

✓ Delay is configured per worker.

✓ HTTP 429 may indicate rate limiting.

✓ Monitor performance, stability, and errors together.

✓ Always follow the approved testing limits.

---

# What's Next?

In the next lesson, you will learn:

- How request delays work.
- Duration formats.
- The relationship between delay and concurrency.
- Per-worker delay behavior.
- How to reduce request frequency.
- Delay configuration examples.
- Common delay-related mistakes.
- Practical performance considerations.

**Next Lesson:** `08_Timeout_and_Delay.md`

---

## References

- [Official Gobuster Repository](https://github.com/OJ/gobuster)
- [Gobuster Global Options](https://github.com/OJ/gobuster/blob/master/cli/options.go)
- [Gobuster Core Library](https://github.com/OJ/gobuster/tree/master/libgobuster)
- [Go Documentation — Concurrency](https://go.dev/tour/concurrency/1)
- [Go Documentation — Goroutines](https://go.dev/tour/concurrency/1)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Improve
</p>