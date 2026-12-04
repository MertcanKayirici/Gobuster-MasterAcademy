

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 05 — Global Options

---

## Lab Information

**Lab Number:** 05  
**Category:** Global Configuration  
**Difficulty:** Beginner  
**Estimated Duration:** 35–45 Minutes  
**Tool:** Gobuster  
**Mode:** Multiple Modes  
**Lab Type:** Practical Exercise

---

# Table of Contents

1. Lab Objective
2. Global Options Overview
3. Inspect Global Help
4. Thread Configuration
5. Timeout Configuration
6. User-Agent Configuration
7. Proxy Configuration
8. Output Management
9. Quiet and Verbose Output
10. Combining Global Options
11. Troubleshooting
12. Lab Tasks
13. Completion Criteria

---

# 1. Lab Objective

The objective of this lab is to understand and configure Gobuster's common command-line options.

By the end of this lab, you should be able to:

- Identify commonly used global options.
- Configure concurrent workers.
- Adjust request timeouts.
- Customize the User-Agent header.
- Route requests through an authorized proxy.
- Save scan output.
- Control terminal output.
- Combine multiple options in one command.

---

# 2. Global Options Overview

Global options are command-line parameters that affect the execution of Gobuster.

They are not limited to one enumeration mode.

Depending on the installed version, common options include:

| Option | Purpose |
|---|---|
| `-t` | Number of concurrent threads |
| `--timeout` | HTTP request timeout |
| `-o` | Output file |
| `-q` | Quiet output |
| `-v` | Verbose output |
| `-z` | Do not display progress |
| `-p` | Proxy configuration |
| `-a` | User-Agent header |
| `-h` | Display help |

**Important:** Gobuster options can differ between releases and modes. Always verify the available options with your installed version.

---

# 3. Inspect Global Help

Before changing configuration, inspect the available options.

Run:

```bash
gobuster --help
```

Inspect Directory Mode:

```bash
gobuster dir --help
```

Look for:

- Thread configuration.
- Timeout.
- Output file.
- Proxy.
- User-Agent.
- Quiet mode.
- Verbose mode.

Create a note containing the options available in your installed version.

---

# 4. Thread Configuration

Threads determine how many concurrent workers Gobuster uses.

## 4.1 Default Thread Configuration

Execute a basic scan:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt
```

Observe the scan behavior.

## 4.2 Configure Threads

Use `-t` to specify the number of threads:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt \
  -t 10
```

This configures Gobuster to use 10 concurrent threads.

## 4.3 Compare Thread Counts

Run separate scans with different values:

```bash
-t 5
```

```bash
-t 10
```

```bash
-t 20
```

Record:

| Threads | Duration | Observations |
|---:|---|---|
| 5 | | |
| 10 | | |
| 20 | | |

Do not assume that increasing threads always improves performance.

Factors affecting scan speed include:

- Target response time.
- Network latency.
- Server capacity.
- Wordlist size.
- Rate limiting.
- Local system resources.

**Safety note:** Use conservative thread counts when testing systems outside your local lab. Only increase request volume when it is explicitly permitted.

---

# 5. Timeout Configuration

Timeout defines how long Gobuster waits for a request before treating it as timed out.

## 5.1 Configure Timeout

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt \
  --timeout 10s
```

The example uses a 10-second timeout.

## 5.2 Compare Timeout Values

Test the following values against your local server:

```bash
--timeout 2s
```

```bash
--timeout 5s
```

```bash
--timeout 10s
```

Record your observations.

| Timeout | Result | Observation |
|---|---|---|
| 2 seconds | | |
| 5 seconds | | |
| 10 seconds | | |

A short timeout may cause slow responses to be treated as failures.

A very long timeout can increase the time spent waiting for unresponsive targets.

## 5.3 Understand Timeout Errors

Timeout errors may occur because of:

- Network delays.
- An unresponsive server.
- Firewall behavior.
- Target overload.
- Incorrect network configuration.

A timeout does not automatically mean that the target is offline.

---

# 6. User-Agent Configuration

The User-Agent is an HTTP request header that identifies the client software or browser.

Gobuster allows you to customize this header through the `-a` option in versions that support it.

## 6.1 Inspect the Default User-Agent

Start a local HTTP server:

```bash
cd ~/Gobuster-Lab/Targets/local-web
python3 -m http.server 8000
```

Run Gobuster from another terminal:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt
```

Inspect the server logs.

The Python server may display request information, including the User-Agent header.

## 6.2 Set a Custom User-Agent

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt \
  -a "Gobuster-Master-Academy-Lab"
```

Inspect the server logs again.

Compare the request headers.

## 6.3 Why Does User-Agent Matter?

Some applications:

- Log User-Agent values.
- Apply different behavior to different clients.
- Use User-Agent values in security monitoring.
- Apply filtering based on request headers.

Changing a User-Agent does not guarantee that a request will be accepted or bypass security controls.

Use custom headers only for authorized testing.

---

# 7. Proxy Configuration

A proxy forwards requests through another network endpoint.

Gobuster supports proxy configuration in versions that expose the `-p` option.

## 7.1 Proxy Overview

A simplified request flow:

```text
+-------------+
|  Gobuster   |
+------+------+
       |
       v
+-------------+
|    Proxy    |
+------+------+
       |
       v
+-------------+
| Target Web  |
|   Server    |
+-------------+
```

A proxy can help with:

- Inspecting HTTP requests.
- Debugging request behavior.
- Testing through an approved network route.
- Observing server responses.

## 7.2 Example Proxy Configuration

Suppose an authorized local proxy listens on port 8080.

Example command:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt \
  -p http://127.0.0.1:8080
```

This is an example configuration. It requires an actual proxy listening at that address.

## 7.3 Verify Proxy Availability

Linux / WSL:

```bash
curl -I -x http://127.0.0.1:8080 http://127.0.0.1:8000
```

If no proxy is listening, the connection will fail.

Do not assume that a proxy is installed simply because the command supports one.

## 7.4 Proxy Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| Connection refused | Proxy is not running | Start the proxy |
| Proxy connection timeout | Proxy is unreachable | Verify address and port |
| Invalid proxy URL | Incorrect URL format | Check proxy syntax |
| Target unavailable | Proxy cannot reach target | Verify routing and target access |

---

# 8. Output Management

Gobuster can save scan results to a file.

This is useful for:

- Documentation.
- Comparing scans.
- Preparing reports.
- Reviewing findings later.
- Automating result processing.

## 8.1 Save Output

```bash
mkdir -p ~/Gobuster-Lab/Results/directory
```

Execute:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt \
  -o ~/Gobuster-Lab/Results/directory/global-options.txt
```

## 8.2 Inspect the Output

```bash
cat ~/Gobuster-Lab/Results/directory/global-options.txt
```

## 8.3 Verify the File

```bash
ls -lh ~/Gobuster-Lab/Results/directory/global-options.txt
```

Check:

- Whether the file exists.
- Whether it contains results.
- Whether the output matches your expectations.

---

# 9. Quiet and Verbose Output

Gobuster provides options for controlling terminal output.

Their exact behavior should be checked against the installed version.

## 9.1 Quiet Mode

The `-q` option suppresses certain informational output.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt \
  -q
```

Use this when you want less terminal output.

## 9.2 Verbose Mode

The `-v` option enables additional diagnostic information where supported.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt \
  -v
```

Verbose output can help when troubleshooting.

## 9.3 Suppress Progress Output

Some versions provide `-z` to suppress progress information.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt \
  -z
```

Check `gobuster dir --help` before using this option.

## 9.4 Compare Output Modes

| Mode | Purpose |
|---|---|
| Default | Standard scan output |
| Quiet | Reduce informational output |
| Verbose | Display additional diagnostic details |
| No progress | Suppress progress display |

Quiet and verbose options serve different purposes. They should not be treated as interchangeable.

---

# 10. Combining Global Options

Now combine several options in one command.

## 10.1 Combined Scan

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt \
  -t 10 \
  --timeout 10s \
  -a "Gobuster-Master-Academy-Lab" \
  -o ~/Gobuster-Lab/Results/directory/combined-options.txt
```

This command configures:

| Option | Configuration |
|---|---|
| Target | Local web server |
| Wordlist | Custom academy wordlist |
| Threads | 10 |
| Timeout | 10 seconds |
| User-Agent | Custom value |
| Output | Combined results file |

## 10.2 Verify the Result

```bash
cat ~/Gobuster-Lab/Results/directory/combined-options.txt
```

Confirm that the scan completed and the output file was created.

## 10.3 Important Configuration Principle

Do not add every available option to every scan.

Choose options according to:

- Assessment requirements.
- Target behavior.
- Network conditions.
- Desired output.
- Authorization constraints.

A simple, correctly configured scan is often more useful than a complicated command with unnecessary options.

---

# 11. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| Unknown option | Option unavailable in installed version | Inspect mode help |
| Timeout errors | Target is slow or unreachable | Verify target and adjust timeout |
| Slow scan | Low concurrency or slow responses | Review thread configuration |
| Proxy connection failure | Proxy unavailable | Verify proxy service |
| Empty output file | No findings or output issue | Inspect terminal output |
| Too much terminal output | Verbose or progress output | Review output options |
| Custom User-Agent not visible | Server logging limitations | Inspect requests through an approved proxy |

Useful diagnostic commands:

```bash
gobuster version
gobuster --help
gobuster dir --help
```

Check the local target:

```bash
curl -I http://127.0.0.1:8000
```

Check the output directory:

```bash
ls -lah ~/Gobuster-Lab/Results/directory
```

---

# 12. Lab Tasks

Complete these tasks independently.

## Task 1 — Inspect Global Options

Run:

```bash
gobuster --help
```

Identify at least five global options available in your installed version.

## Task 2 — Thread Comparison

Execute scans using:

```text
5 threads
10 threads
20 threads
```

Record the duration and observations.

## Task 3 — Timeout Comparison

Test:

```text
2s
5s
10s
```

Explain how timeout configuration affects request handling.

## Task 4 — Custom User-Agent

Set:

```text
Gobuster-Master-Academy-Lab
```

Inspect the local server logs and verify the request header if it is exposed.

## Task 5 — Output Management

Save scan results to:

```text
Gobuster-Lab/Results/directory/global-options.txt
```

Verify the file contents.

## Task 6 — Quiet and Verbose Modes

Run one scan with quiet mode and another with verbose mode, if supported.

Compare their outputs.

## Task 7 — Proxy Configuration

Research the proxy option in your installed version's help.

If you have a local authorized proxy, test the connection.

Do not configure a proxy against an unknown endpoint.

## Task 8 — Combined Command

Create a command combining:

- Target URL.
- Wordlist.
- Thread count.
- Timeout.
- Output file.

Explain the purpose of every option.

## Task 9 — Knowledge Questions

Answer:

1. What is the purpose of thread configuration?
2. What happens when a request exceeds its timeout?
3. What information does a User-Agent provide?
4. Why might you route traffic through a proxy?
5. What is the difference between quiet and verbose output?
6. Why should unnecessary options be avoided?

---

# 13. Completion Criteria

The lab is complete when:

- [ ] Global options are understood.
- [ ] Installed version help is inspected.
- [ ] Thread configuration is tested.
- [ ] Timeout configuration is tested.
- [ ] Custom User-Agent is configured.
- [ ] Proxy functionality is understood.
- [ ] Output is saved to a file.
- [ ] Quiet and verbose modes are compared where supported.
- [ ] Multiple options are combined in one scan.
- [ ] All lab questions are answered.

**Next Section:** `Part_02_Directory_Enumeration/06_Basic_Directory_Scan.md`

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>05 — Practical Labs</em><br><br>
  Configure • Control • Optimize • Execute
</p>

