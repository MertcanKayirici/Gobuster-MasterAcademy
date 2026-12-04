

# Gobuster Master Academy

# Course 19

# Troubleshooting

---

## Course Information

**Course Number:** 19

**Difficulty:** Intermediate

**Estimated Reading Time:** 30–35 minutes

**Prerequisites:**
- Gobuster Installation and Setup
- Gobuster Architecture
- Command Syntax and Global Flags
- Wordlists
- Timeout and Delay
- Output and Reporting
- HTTP Fundamentals
- HTTP Status Codes
- HTTP Headers and Cookies
- Response Analysis
- Filtering and Exclusions
- Rate Limiting and Performance

**Tool:** Gobuster

**Category:** Troubleshooting and Diagnostics

---

# Table of Contents

1. Introduction to Troubleshooting
2. Understanding Gobuster Error Messages
3. Installation and Execution Problems
4. Wordlist Problems
5. URL and Connection Errors
6. DNS Resolution Problems
7. HTTP and TLS Errors
8. Authentication and Authorization Problems
9. Wildcard Detection Problems
10. Filtering and False Results
11. Timeout and Performance Problems
12. Debugging with Gobuster
13. A Systematic Troubleshooting Workflow
14. Common Mistakes
15. Practical Exercises

---

# 1. Introduction to Troubleshooting

Troubleshooting is the process of identifying, analyzing, and resolving problems.

During enumeration, Gobuster may encounter problems related to:

- Installation and execution.
- Invalid command-line arguments.
- Missing wordlists.
- Network connectivity.
- DNS resolution.
- HTTP responses.
- TLS certificates.
- Authentication.
- Wildcard responses.
- Filtering configuration.
- Performance limitations.

A professional operator should not immediately change random flags when an error occurs.

Instead, investigate the problem systematically.

## Why Troubleshooting Matters

Incorrect configuration can produce:

- Incomplete enumeration.
- Missing discoveries.
- False positives.
- False negatives.
- Unnecessary network traffic.
- Misleading assessment reports.

The objective is not simply to make Gobuster run.

The objective is to understand why a problem occurs and resolve it without compromising the reliability of the assessment.

---

# 2. Understanding Gobuster Error Messages

Gobuster provides error messages that help identify problems.

Consider:

```text
Error: the server returns a status code that matches the
provided options for non-existing urls.
```

This indicates that Gobuster detected a response pattern that may make normal directory enumeration unreliable.

Another example:

```text
Error: wordlist file does not exist
```

This indicates that Gobuster cannot locate the specified wordlist.

## 2.1 Error Categories

| Category | Typical Problem |
|---|---|
| Installation | Gobuster command unavailable |
| Configuration | Invalid or missing argument |
| Filesystem | Wordlist cannot be opened |
| Network | Connection refused |
| DNS | Name resolution failure |
| HTTP | Unexpected server response |
| TLS | Certificate verification failure |
| Authentication | Access denied |
| Performance | Timeout or unstable responses |

## 2.2 First Diagnostic Steps

Whenever an error occurs, collect basic information:

```bash
gobuster version
```

Check general help:

```bash
gobuster help
```

Check mode-specific help:

```bash
gobuster dir --help
```

Inspect the target:

```bash
curl -I https://example.com
```

These commands help separate installation, configuration, and connectivity problems.

---

# 3. Installation and Execution Problems

## 3.1 Gobuster Command Not Found

Example:

```text
gobuster: command not found
```

Possible causes:

- Gobuster is not installed.
- The binary directory is not included in PATH.
- The installation failed.
- The terminal session has not loaded updated environment variables.

Check the installation:

```bash
which gobuster
```

Check Go installation:

```bash
go version
```

Check the Go binary directory:

```bash
go env GOPATH
```

If Gobuster was installed through Go, check:

```bash
ls "$(go env GOPATH)/bin"
```

If the binary exists but the command is unavailable, add the appropriate directory to PATH.

For Bash:

```bash
export PATH="$PATH:$(go env GOPATH)/bin"
```

To make the change persistent, add the line to your shell configuration file.

## 3.2 Permission Denied

Example:

```text
bash: ./gobuster: Permission denied
```

Check file permissions:

```bash
ls -l gobuster
```

If the binary is not executable:

```bash
chmod +x gobuster
```

Then execute:

```bash
./gobuster version
```

Only modify permissions on files you trust.

## 3.3 Incompatible Binary

A binary built for a different operating system or processor architecture may not execute correctly.

Check the binary:

```bash
file gobuster
```

Check system architecture:

```bash
uname -m
```

Use a Gobuster release that matches your operating system and architecture.

---

# 4. Wordlist Problems

Wordlist problems are among the most common causes of failed enumeration.

## 4.1 Wordlist Does Not Exist

Example:

```text
Error: wordlist file does not exist
```

Check the path:

```bash
ls -l /usr/share/wordlists/dirb/common.txt
```

Check your current directory:

```bash
pwd
```

Use an absolute path when possible:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w /usr/share/wordlists/dirb/common.txt
```

## 4.2 Permission Problems

Example:

```text
permission denied
```

Check whether the current user can read the file:

```bash
test -r wordlist.txt && echo "Readable" || echo "Not readable"
```

Do not solve every permission problem by running Gobuster as root.

First identify the actual filesystem permission issue.

## 4.3 Empty Wordlist

Check the number of lines:

```bash
wc -l wordlist.txt
```

Inspect the contents:

```bash
head wordlist.txt
```

If the file is empty, obtain a valid wordlist from a trusted source.

## 4.4 Incorrect Wordlist Format

A wordlist should contain the entries intended for enumeration.

Inspect unusual formatting:

```bash
cat -A wordlist.txt | head
```

This can reveal:

- Unexpected control characters.
- Windows-style line endings.
- Empty lines.
- Unexpected whitespace.

Remember that current Gobuster versions do not automatically ignore lines beginning with `#` as comments. Such lines may be treated as wordlist entries.

---

# 5. URL and Connection Errors

## 5.1 Connection Refused

Example:

```text
Connection refused
```

This commonly means that the connection could not be established because the destination rejected it.

Possible causes:

- The web server is not running.
- The port is incorrect.
- A firewall is rejecting connections.
- The target service is unavailable.

Test the target:

```bash
curl -v http://127.0.0.1:8080
```

Check whether a local service is listening:

```bash
ss -tuln
```

## 5.2 Connection Timeout

Example:

```text
context deadline exceeded
```

Possible causes:

- Network instability.
- Slow server responses.
- Firewall restrictions.
- Incorrect routing.
- An unreachable target.

Test connectivity:

```bash
curl -v --connect-timeout 5 https://example.com
```

For an authorized assessment, review the timeout configuration:

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  --timeout 20s
```

Increasing the timeout does not repair an unreachable service. It only allows more time for requests to complete.

## 5.3 Incorrect URL Format

A malformed URL may cause Gobuster to fail before enumeration begins.

Incorrect:

```bash
gobuster dir -u example.com -w wordlist.txt
```

Correct:

```bash
gobuster dir -u https://example.com -w wordlist.txt
```

Check:

- Protocol.
- Hostname.
- Port.
- URL path.
- Special characters.

## 5.4 Wrong Port

If the service runs on a non-standard port, specify it:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt
```

Do not assume every web application uses ports 80 or 443.

---

# 6. DNS Resolution Problems

DNS problems can prevent Gobuster from resolving a hostname.

## 6.1 DNS Lookup Failure

Example:

```text
no such host
```

Possible causes:

- Incorrect domain name.
- DNS server unavailable.
- DNS configuration problem.
- Network restrictions.
- Temporary resolver failure.

Test DNS resolution:

```bash
nslookup example.com
```

Or:

```bash
dig example.com
```

## 6.2 Test a Specific DNS Resolver

For DNS enumeration, Gobuster supports a custom resolver:

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  -r 8.8.8.8:53
```

If DNS requests are failing, compare results using an authorized and reachable resolver.

Note that custom DNS resolver support has platform-specific limitations. In the current implementation, custom resolver configuration is not supported on Windows.

## 6.3 DNS Wildcard Detection

A DNS wildcard can cause many nonexistent subdomains to resolve.

Example:

```text
random123.example.com
random456.example.com
random789.example.com
```

If these random names resolve to the same destination, wildcard DNS may be configured.

Gobuster can report a wildcard detection error.

The `--wildcard` option allows DNS enumeration to continue despite wildcard detection:

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --wildcard
```

Use this option only when you understand how wildcard responses affect result reliability.

---

# 7. HTTP and TLS Errors

## 7.1 HTTP 403 Forbidden

Example:

```http
HTTP/1.1 403 Forbidden
```

Possible explanations:

- Access is denied.
- Authentication is required.
- A security policy blocks the request.
- The server intentionally restricts the resource.

A 403 response does not necessarily mean that the resource does not exist.

For an authorized assessment, inspect the response and consider whether the status code should be included in the results.

Example:

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -s 200,301,302,403
```

## 7.2 HTTP 404 Not Found

A 404 response generally indicates that the requested resource was not found.

However, some applications return 404 for:

- Unauthorized resources.
- Unknown application routes.
- Custom error pages.
- Hidden resources.

Always interpret status codes in application context.

## 7.3 TLS Certificate Errors

Example:

```text
x509: certificate signed by unknown authority
```

Possible causes:

- Self-signed certificate.
- Missing certificate authority.
- Incorrect certificate chain.
- Certificate hostname mismatch.
- Expired certificate.

Inspect the certificate:

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com
```

For a controlled lab using a self-signed certificate, Gobuster provides:

```bash
-k
```

Example:

```bash
gobuster dir \
  -u https://127.0.0.1:8443 \
  -w wordlist.txt \
  -k
```

**Security note:** `-k` disables TLS certificate verification. Use it only when the assessment explicitly requires it, such as an isolated lab. It is not a general solution for production certificate problems.

## 7.4 HTTP Redirects

A redirect may send the request to another URL.

Inspect it with:

```bash
curl -I https://example.com
```

Look for:

```http
Location: https://www.example.com/
```

Verify that the URL used by Gobuster is the intended target.

---

# 8. Authentication and Authorization Problems

Some applications require authentication before exposing their resources.

Gobuster may receive:

- HTTP 401 Unauthorized.
- HTTP 403 Forbidden.
- Redirects to login pages.
- Application-specific error responses.

## 8.1 Basic Authentication

If the assessment explicitly provides authorized Basic Authentication credentials:

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -U username \
  -P password
```

## 8.2 Custom Authorization Header

For an authorized API or application:

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -H "Authorization: Bearer YOUR_AUTHORIZED_TOKEN"
```

Do not place real credentials in public command histories, screenshots, or reports.

## 8.3 Cookie-Based Authentication

Example:

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -c "session=YOUR_AUTHORIZED_SESSION"
```

Check whether:

- The session is valid.
- The cookie has expired.
- The application requires additional headers.
- The user has permission to access the requested resources.

---

# 9. Wildcard Detection Problems

Wildcard detection is particularly important in directory enumeration.

Some applications return a similar response for nonexistent paths.

For example:

```text
/random-path-12345
/random-path-67890
/random-path-99999
```

All three might return:

```http
HTTP/1.1 200 OK
```

If Gobuster treats every response as a discovered resource, the results can become unreliable.

## 9.1 Understand the Precheck

Gobuster performs a precheck to identify how the target responds to a random path.

This helps detect situations where nonexistent paths produce responses that resemble valid resources.

## 9.2 Common Error

Example:

```text
Error: the server returns a status code that matches
the provided options for non-existing urls.
```

Possible causes:

- Soft 404 behavior.
- Custom error pages.
- Wildcard routing.
- Application fallback routes.

## 9.3 Investigate the Response

Use curl:

```bash
curl -i https://example.com/random-path-12345
```

Then inspect another random path:

```bash
curl -i https://example.com/random-path-67890
```

Compare:

- Status codes.
- Response lengths.
- Response bodies.
- Headers.
- Redirect behavior.

## 9.4 Force Option

Gobuster directory mode provides:

```bash
--force
```

This allows execution to continue if the directory precheck encounters an error.

Example:

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  --force
```

This option does not fix wildcard behavior.

It simply permits execution to continue. Results must still be interpreted carefully.

---

# 10. Filtering and False Results

Filtering errors can make valid discoveries disappear or make nonexistent paths appear valid.

## 10.1 Incorrect Status Code Filter

Example:

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -s 200
```

This only displays responses matching the selected status code.

Potential problem:

A valid directory returning HTTP 301 may not appear in the results.

Review the filter:

```bash
gobuster dir --help
```

## 10.2 Default Status Code Blacklist

Gobuster directory mode uses a default status code blacklist that includes 404.

When configuring a positive status code list with `-s`, clear the default blacklist if required:

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -s 200,301,302 \
  -b ""
```

The positive status list and negative status blacklist are mutually exclusive in the current directory mode configuration.

## 10.3 Incorrect Response Length Filtering

Example:

```bash
--exclude-length 500
```

This excludes responses with the specified content length.

If the excluded length matches a valid resource, that resource will disappear from the output.

Compare response lengths before applying exclusions.

## 10.4 False Positives

A false positive occurs when Gobuster reports a resource that is not actually a valid discovery.

Possible causes:

- Soft 404 responses.
- Wildcard behavior.
- Generic application responses.
- Incorrect filtering.

## 10.5 False Negatives

A false negative occurs when a valid resource is not displayed.

Possible causes:

- Incorrect status code filters.
- Incorrect response length exclusions.
- Wrong wordlist.
- Authentication requirements.
- Redirect behavior.

Always verify important discoveries independently.

---

# 11. Timeout and Performance Problems

## 11.1 Scan Is Too Slow

Possible causes:

- Large wordlist.
- High network latency.
- Slow server.
- Excessive delay.
- Low concurrency.
- DNS resolution delays.

Investigate:

```bash
gobuster dir --help
```

Review the thread count and delay:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 5 \
  --delay 200ms
```

Only adjust performance settings within the authorized testing limits.

## 11.2 Too Many Timeouts

Possible causes:

- Unstable network.
- Slow target.
- Incorrect timeout configuration.
- Service overload.

Example:

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  --timeout 20s
```

Increasing the timeout can help with slow responses, but investigate the underlying network or service issue as well.

## 11.3 Connection Errors During Scanning

Check:

1. Is the target still available?
2. Does curl work?
3. Are DNS responses stable?
4. Is a proxy configured?
5. Are network restrictions present?
6. Is the target enforcing request limits?

If the server returns HTTP 429 or repeated service errors, pause and follow the agreed assessment limits.

---

# 12. Debugging with Gobuster

Debug mode provides additional diagnostic information.

Use:

```bash
--debug
```

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --debug
```

Debug output can help investigate:

- HTTP request behavior.
- Connection failures.
- Unexpected responses.
- Internal execution problems.

## 12.1 Debug vs. Normal Output

| Mode | Purpose |
|---|---|
| Normal | Standard enumeration output |
| Verbose (`-v`) | Additional result information where supported |
| Debug (`--debug`) | Diagnostic logging |

Current Gobuster versions use `--debug`; the older verbose option was replaced at the global CLI level in the 3.7 release.

Do not assume that every historical command or tutorial applies to your installed version.

## 12.2 Check the Installed Version

```bash
gobuster version
```

Compare the installed version with the official repository and release notes.

---

# 13. A Systematic Troubleshooting Workflow

Use the following workflow whenever Gobuster fails.

## Step 1: Identify the Error

Record the complete error message.

Do not rely on a partial screenshot or a vague description.

## Step 2: Check Gobuster

```bash
gobuster version
```

## Step 3: Validate the Command

```bash
gobuster dir --help
```

Check every flag and its value.

## Step 4: Validate the Wordlist

```bash
ls -l wordlist.txt
wc -l wordlist.txt
```

## Step 5: Test the Target Independently

```bash
curl -v http://127.0.0.1:8080
```

## Step 6: Investigate DNS and TLS

For DNS:

```bash
dig example.com
```

For TLS:

```bash
openssl s_client -connect example.com:443 -servername example.com
```

## Step 7: Run a Small Controlled Test

Use a small wordlist in an authorized environment.

This helps determine whether the problem is related to the target, configuration, or wordlist.

## Step 8: Enable Debugging

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  --debug
```

## Step 9: Apply One Change at a Time

Avoid changing five flags simultaneously.

Change one setting, repeat the test, and observe the difference.

## Step 10: Document the Resolution

Record:

- Original error.
- Root cause.
- Diagnostic commands.
- Corrected configuration.
- Final result.

---

# 14. Common Mistakes

## Mistake 1: Changing Flags Without Understanding the Error

**Problem:** Random configuration changes make troubleshooting harder.

**Better approach:** Identify the error category first.

## Mistake 2: Using Root for Every Problem

**Problem:** Running everything as root can introduce unnecessary security risks.

**Better approach:** Inspect permissions and environment configuration.

## Mistake 3: Ignoring the Wordlist Path

**Problem:** Gobuster cannot enumerate entries from a missing or unreadable file.

**Better approach:** Verify the file before execution.

## Mistake 4: Assuming HTTP 403 Means the Resource Does Not Exist

**Problem:** Access restrictions can hide valid resources.

**Better approach:** Interpret the response in context.

## Mistake 5: Disabling TLS Verification Without Investigation

**Problem:** Certificate problems may indicate a real configuration issue.

**Better approach:** Inspect the certificate first and use `-k` only when justified in a controlled environment.

## Mistake 6: Using `--force` as a Universal Fix

**Problem:** Continuing after a failed precheck does not make results reliable.

**Better approach:** Investigate wildcard or soft 404 behavior.

## Mistake 7: Ignoring Debug Output

**Problem:** Important diagnostic information may be overlooked.

**Better approach:** Use debug mode when normal output is insufficient.

## Mistake 8: Ignoring Tool Version Differences

**Problem:** Older tutorials may contain flags that have changed or disappeared.

**Better approach:** Check the installed version and its help output.

---

# 15. Practical Exercises

## Exercise 1: Command Not Found

You execute:

```bash
gobuster version
```

The terminal returns:

```text
gobuster: command not found
```

Answer:

1. What are the possible causes?
2. Which commands would you use to investigate?
3. How would you verify that Gobuster is installed?

## Exercise 2: Missing Wordlist

You execute:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w /wordlists/common.txt
```

The terminal reports that the file does not exist.

Answer:

1. How do you verify the file path?
2. Why is an absolute path useful?
3. How do you inspect the wordlist?

## Exercise 3: Connection Refused

Gobuster reports:

```text
connection refused
```

Answer:

1. What does this error indicate?
2. How would you check whether the target service is running?
3. Which command can inspect listening ports?

## Exercise 4: TLS Certificate Error

You receive:

```text
x509: certificate signed by unknown authority
```

Answer:

1. What is the likely cause?
2. How can you inspect the certificate?
3. What does Gobuster's `-k` option do?
4. Why should certificate verification not be disabled without a reason?

## Exercise 5: Wildcard Response

Gobuster reports that the server responds similarly to nonexistent paths.

Answer:

1. What is a soft 404?
2. How would you compare two random paths?
3. What does `--force` do?
4. Why can forcing execution produce unreliable results?

## Exercise 6: Filtering Problem

A valid directory returns HTTP 301, but your command only includes:

```bash
-s 200
```

Answer:

1. Why might the directory be missing?
2. How would you modify the status code filter?
3. What is the difference between `-s` and `-b`?

## Exercise 7: Performance Problem

Your scan is experiencing repeated timeouts.

Answer:

1. Name at least three possible causes.
2. Which diagnostic commands would you use?
3. Why is increasing the timeout not always the correct solution?

## Exercise 8: Complete Troubleshooting Scenario

You run:

```bash
gobuster dir \
  -u https://127.0.0.1:8443 \
  -w wordlist.txt \
  -t 20
```

The scan fails with a certificate error.

Create a troubleshooting plan that:

1. Checks the target.
2. Inspects the certificate.
3. Verifies the wordlist.
4. Explains when `-k` is appropriate.
5. Runs a controlled test.
6. Documents the final configuration.

---

# Summary

In this lesson, you learned how to diagnose and resolve common Gobuster problems.

You covered:

- Installation and PATH issues.
- Binary permissions and compatibility.
- Missing or invalid wordlists.
- Connection refused and timeout errors.
- DNS resolution and wildcard detection.
- HTTP and TLS problems.
- Authentication and authorization.
- Soft 404 and filtering problems.
- Performance issues.
- Debug mode.
- A systematic troubleshooting workflow.

---

# Final Key Takeaways

✓ Read the complete error message before changing configuration.

✓ Verify Gobuster's version and available flags.

✓ Check wordlist paths and permissions.

✓ Test network connectivity independently.

✓ Investigate DNS and TLS failures separately.

✓ Understand the difference between HTTP 401, 403, 404, 429, and 503.

✓ Treat wildcard responses and soft 404 behavior carefully.

✓ Use `--debug` when normal output is insufficient.

✓ Do not treat `--force` as a universal solution.

✓ Change one configuration setting at a time.

✓ Document the root cause and resolution.

---

# What's Next?

In the final course lesson, we will combine everything learned so far into professional Gobuster workflows.

You will learn how to plan an assessment, select the appropriate mode, choose wordlists, configure scans, validate discoveries, and produce professional reports.

**Next Lesson:** `20_Professional_Workflows.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Official Gobuster README and Troubleshooting](https://github.com/OJ/gobuster/blob/master/README.md)
- [Gobuster Official Releases](https://github.com/OJ/gobuster/releases)
- [Go Documentation](https://go.dev/doc/)
- [curl Documentation](https://curl.se/docs/)
- [OpenSSL Documentation](https://docs.openssl.org/)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Improve
</p>

