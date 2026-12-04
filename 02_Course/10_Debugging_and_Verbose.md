# Gobuster Master Academy

# Course 10

# Debugging and Verbose Output

---

## Course Information

**Course Number:** 10

**Difficulty:** Beginner – Intermediate

**Estimated Reading Time:** 20–25 minutes

**Prerequisites:** Command Syntax, Global Flags, Output and Reporting

**Tool:** Gobuster

**Category:** Debugging, Diagnostics and Troubleshooting

---

# Table of Contents

1. Introduction to Debugging
2. Understanding Gobuster Output Levels
3. The Debug Flag
4. Verbose vs. Debug
5. Understanding HTTP Request Debugging
6. Debugging Common Errors
7. A Systematic Debugging Workflow
8. Practical Examples
9. Debugging Best Practices
10. Common Mistakes
11. Practical Exercises
12. Summary
13. Final Key Takeaways
14. What's Next?

---

# 1. Introduction to Debugging

Debugging is the process of identifying, understanding, and resolving problems that occur while a program is running.

In Gobuster, debugging helps you understand why an enumeration task is not behaving as expected.

For example:

- Gobuster cannot connect to the target.
- A request repeatedly times out.
- A wordlist cannot be loaded.
- A command-line option is invalid.
- TLS certificate validation fails.
- HTTP requests are not producing the expected results.

Without debugging, you may only see a short error message.

With debugging enabled, you can obtain additional diagnostic information.

## 1.1 Why Debugging Matters

Consider this command:

```bash
gobuster dir -u http://127.0.0.1:8080 -w common.txt
```

Suppose Gobuster returns:

```text
Error: connection refused
```

This tells you that the connection failed, but it does not immediately explain why.

Possible causes include:

- The web server is not running.
- The target port is incorrect.
- The service is listening on another interface.
- A firewall is blocking the connection.
- The target is temporarily unavailable.

Debugging helps narrow down these possibilities.

---

# 2. Understanding Gobuster Output Levels

Gobuster produces different types of output.

Understanding the distinction between them is important when diagnosing problems.

## 2.1 Normal Output

Normal output displays discovered results and relevant execution information.

Example:

```text
===============================================================
Gobuster
===============================================================
/admin                (Status: 301) [Size: 0]
/login                (Status: 200) [Size: 1520]
/robots.txt           (Status: 200) [Size: 240]
```

This is the information you normally use during enumeration.

## 2.2 Error Output

Errors indicate that something prevented an operation from completing successfully.

Example:

```text
Error: unable to connect to the target
```

Errors may be caused by configuration, connectivity, permissions, or server-side behavior.

## 2.3 Debug Output

Debug output provides additional internal diagnostic information.

Depending on the operation, it can help reveal:

- HTTP request details.
- Connection problems.
- Internal execution errors.
- Configuration-related information.
- Additional details about failed operations.

Debug output is particularly useful when normal output does not explain the problem.

---

# 3. The Debug Flag

Modern Gobuster versions provide the `--debug` global option.

```bash
--debug
```

This option enables debug output.

## 3.1 Basic Usage

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  --debug
```

This runs directory enumeration with debugging enabled.

## 3.2 Verify the Available Options

Before using a flag, verify that it exists in your installed version.

```bash
gobuster --help
```

You can also inspect mode-specific options:

```bash
gobuster dir --help
```

Look for the debug option in the global options.

## 3.3 Debug Is a Global Option

The debug option is not specific to directory enumeration.

It is a global Gobuster option and can be used with supported modes.

Examples:

```bash
gobuster dir -u http://127.0.0.1:8080 -w common.txt --debug
```

```bash
gobuster dns -d example.test -w subdomains.txt --debug
```

```bash
gobuster vhost -u http://example.test -w hosts.txt --debug
```

Use these examples only against systems you own or are explicitly authorized to test.

---

# 4. Verbose vs. Debug

Older Gobuster versions used a `--verbose` option.

However, this behavior changed in Gobuster 3.7.

The project removed the verbose flag and introduced the debug flag instead.

## 4.1 Historical Behavior

Older documentation and tutorials may contain commands such as:

```bash
gobuster dir -u http://example.test -w common.txt --verbose
```

This command should not be assumed to work with current Gobuster releases.

## 4.2 Current Behavior

For modern versions, use:

```bash
gobuster dir -u http://example.test -w common.txt --debug
```

## 4.3 Important Version Difference

| Feature | Older Versions | Gobuster 3.7+ |
|---|---|---|
| Verbose flag | Available | Removed |
| Debug flag | Not the replacement in older releases | Available |
| HTTP request logging | Version-dependent | Supported with debug enabled |

Always check the installed version before following an older tutorial.

```bash
gobuster version
```

**Important:** The Gobuster 3.7 release notes explicitly document the removal of `verbose` and the introduction of `debug`.

---

# 5. Understanding HTTP Request Debugging

One of the most useful aspects of debug mode is its ability to expose HTTP request details.

When debug logging is enabled, Gobuster can log outgoing HTTP requests.

For example, a diagnostic request may contain information similar to:

```http
GET /admin HTTP/1.1
Host: 127.0.0.1:8080
User-Agent: gobuster
```

The exact output depends on the Gobuster version, mode, and request configuration.

## 5.1 What Can You Learn?

Request debugging can help you investigate:

- Whether the expected HTTP method is being used.
- Which host is being requested.
- Whether custom headers are applied.
- Whether the requested path is correct.
- Whether a request is being constructed as expected.

## 5.2 Debugging Custom Headers

Suppose you are testing a local application that requires a custom header.

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -H "X-Test: Academy" \
  --debug
```

Debug output can help you inspect the outgoing request and verify that the header is included.

## 5.3 Security Considerations

Debug logs may contain sensitive information.

Depending on the configuration, diagnostic output can expose:

- Cookies.
- Authorization headers.
- Custom authentication headers.
- Internal hostnames.
- Target URLs.
- Other request metadata.

Never publish raw debug logs without reviewing them.

Remove or redact credentials, session tokens, private hostnames, and other sensitive information before sharing diagnostic output.

---

# 6. Debugging Common Errors

Understanding common error categories makes troubleshooting more systematic.

## 6.1 Connection Refused

Example:

```text
connection refused
```

Possible causes:

- The target service is not running.
- The port is incorrect.
- The service is not listening on the expected interface.

Useful checks:

```bash
curl -I http://127.0.0.1:8080
```

```bash
ss -lnt
```

The first command checks the HTTP endpoint. The second displays listening TCP sockets on Linux.

## 6.2 Connection Timeout

Example:

```text
context deadline exceeded
```

Possible causes:

- The target is not responding.
- Network connectivity is unstable.
- A firewall is dropping packets.
- The configured timeout is insufficient.

Do not immediately increase the timeout.

First verify that the target is reachable and that the service is behaving as expected.

## 6.3 DNS Resolution Errors

Example:

```text
no such host
```

Possible causes:

- The hostname is incorrect.
- DNS resolution is unavailable.
- The local DNS configuration is incorrect.
- The hostname is not registered in the expected DNS environment.

Useful checks:

```bash
nslookup example.test
```

```bash
getent hosts example.test
```

For a local lab, verify that the hostname is configured correctly.

## 6.4 TLS Certificate Errors

Example:

```text
invalid certificate
```

Possible causes:

- The certificate is self-signed.
- The certificate has expired.
- The certificate hostname does not match the requested hostname.
- The local certificate trust configuration is incomplete.

Useful check:

```bash
curl -v https://example.test
```

Inspect the certificate and trust configuration before changing TLS verification behavior.

## 6.5 Wordlist Errors

Example:

```text
wordlist file does not exist
```

Check the file:

```bash
ls -l common.txt
```

Check the current directory:

```bash
pwd
```

Use an absolute path when necessary:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w /home/user/wordlists/common.txt
```

## 6.6 Invalid Flag Errors

Example:

```text
flag provided but not defined
```

Possible causes:

- An unsupported option was used.
- The command was copied from an older tutorial.
- The option belongs to another Gobuster mode.
- The installed version uses different syntax.

Check:

```bash
gobuster --help
```

And:

```bash
gobuster dir --help
```

---

# 7. A Systematic Debugging Workflow

A structured workflow prevents unnecessary configuration changes.

Use the following process when Gobuster behaves unexpectedly.

## Step 1: Check the Version

```bash
gobuster version
```

Confirm which version is installed.

## Step 2: Verify the Command

```bash
gobuster dir --help
```

Check the available flags and their expected values.

## Step 3: Verify the Target

```bash
curl -I http://127.0.0.1:8080
```

Confirm that the target is reachable.

## Step 4: Verify the Wordlist

```bash
ls -lh common.txt
```

Confirm that the file exists and is readable.

## Step 5: Run a Minimal Command

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt
```

Start with the smallest configuration that reproduces the problem.

## Step 6: Enable Debugging

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  --debug
```

Inspect the additional diagnostic information.

## Step 7: Isolate the Cause

Change one variable at a time.

For example:

- Test another wordlist.
- Verify the port.
- Check the HTTP response with curl.
- Review custom headers.
- Investigate DNS or TLS configuration.

Avoid changing multiple settings simultaneously because it becomes harder to identify the actual cause.

---

# 8. Practical Examples

The following examples assume a local test application running at `127.0.0.1:8080`.

## Example 1: Basic Debugging

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  --debug
```

**Objective:** Enable debug output during directory enumeration.

## Example 2: Debugging with an Output File

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  --debug \
  -o results.txt
```

**Objective:** Save enumeration results to a file while enabling debug output.

Remember that debug diagnostics and result output are not interchangeable. Review the terminal output and the output file separately.

## Example 3: Debugging with Quiet Mode

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  --debug \
  --quiet
```

**Objective:** Observe how quiet mode affects informational output.

**Important:** Quiet mode is not a substitute for debugging. It suppresses the banner and other informational noise; do not assume it provides a clean or complete diagnostic log.

## Example 4: Debugging a Custom HTTP Header

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt \
  -H "X-Test: Academy" \
  --debug
```

**Objective:** Inspect request construction when using a custom header.

Do not use real credentials in shared examples or public logs.

---

# 9. Debugging Best Practices

Professional troubleshooting should be repeatable and evidence-based.

## 9.1 Start with the Simplest Command

Avoid starting with a command containing many optional flags.

First confirm that basic enumeration works.

## 9.2 Change One Variable at a Time

If you change the timeout, thread count, wordlist, and headers simultaneously, you may not know which change fixed the issue.

Make controlled changes.

## 9.3 Keep Diagnostic Logs Organized

Use descriptive filenames:

```text
debug_2026-12-04.txt
```

Keep diagnostic logs separate from final enumeration reports.

## 9.4 Protect Sensitive Information

Before sharing logs:

- Review HTTP headers.
- Remove session cookies.
- Redact authentication values.
- Remove private target information when necessary.

## 9.5 Verify Before Making Conclusions

A timeout does not automatically mean the server is offline.

A `403` response does not automatically mean the resource does not exist.

A TLS error does not automatically mean the target is malicious.

Interpret the evidence before deciding what happened.

---

# 10. Common Mistakes

| Mistake | Why It Is a Problem | Better Approach |
|---|---|---|
| Using `--verbose` on modern versions | The flag was removed in Gobuster 3.7 | Use `--debug` |
| Debugging without checking the version | Older tutorials may use outdated syntax | Run `gobuster version` |
| Increasing timeout immediately | May hide the actual connectivity problem | Verify connectivity first |
| Sharing raw debug logs | Logs may contain sensitive request data | Redact before sharing |
| Changing many flags together | Makes the root cause difficult to identify | Change one variable at a time |
| Treating HTTP status codes as connection errors | HTTP responses and transport failures are different | Analyze them separately |
| Assuming quiet mode disables debugging | Quiet and debug serve different purposes | Understand each option independently |

---

# 11. Practical Exercises

Complete these exercises in your own local lab.

## Exercise 1: Identify the Debug Flag

Run:

```bash
gobuster --help
```

**Questions:**

1. Which flag enables debug output?
2. Is the flag global or mode-specific?
3. Is `--verbose` available in your installed version?

## Exercise 2: Compare Normal and Debug Output

Run the following commands against your local test application:

```bash
gobuster dir -u http://127.0.0.1:8080 -w common.txt
```

Then:

```bash
gobuster dir -u http://127.0.0.1:8080 -w common.txt --debug
```

**Questions:**

1. What additional information appears?
2. Can you identify outgoing HTTP request details?
3. Does the discovered result set necessarily change?

## Exercise 3: Diagnose a Missing Wordlist

Run:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w missing.txt \
  --debug
```

**Questions:**

1. What error do you receive?
2. Is this a network problem?
3. How would you verify the wordlist path?

## Exercise 4: Diagnose a Connection Failure

Run Gobuster against an unused local port:

```bash
gobuster dir \
  -u http://127.0.0.1:65530 \
  -w common.txt \
  --debug
```

**Questions:**

1. What type of error appears?
2. How is this different from an HTTP `404` response?
3. Which system command could help verify listening ports?

## Exercise 5: Build a Debugging Report

Create a short report containing:

- Gobuster version.
- Command used.
- Error message.
- Debug observations.
- Root cause.
- Resolution.
- Any sensitive information that was redacted.

---

# 12. Summary

In this lesson, you learned how to use debugging features in Gobuster.

You explored:

- Normal output, error output, and debug output.
- The current `--debug` flag.
- The removal of `--verbose` in Gobuster 3.7.
- HTTP request debugging.
- Common connection, DNS, TLS, and wordlist errors.
- A systematic debugging workflow.
- Safe handling of diagnostic logs.

Debugging is not simply about displaying more information. It is about using evidence to understand what the tool is doing and why something is failing.

---

# 13. Final Key Takeaways

✓ Use `gobuster version` before following older tutorials.

✓ Use `--debug` on modern Gobuster versions.

✓ Remember that `--verbose` was removed in Gobuster 3.7.

✓ Debug output can expose HTTP request information.

✓ Check connectivity, DNS, TLS, and wordlist paths independently.

✓ Change one configuration variable at a time.

✓ Protect sensitive information in diagnostic logs.

✓ Distinguish HTTP responses from connection and transport errors.

---

# 14. What's Next?

In the next lesson, we will explore the fundamentals of HTTP.

You will learn how HTTP requests and responses work, how methods and headers are structured, and why understanding HTTP is essential for effective web enumeration.

**Next Lesson:** `11_HTTP_Fundamentals.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster Releases](https://github.com/OJ/gobuster/releases)
- [Gobuster Global Options](https://github.com/OJ/gobuster/blob/master/cli/options.go)
- [Gobuster HTTP Implementation](https://github.com/OJ/gobuster/blob/master/libgobuster/http.go)
- [Gobuster CLI Implementation](https://github.com/OJ/gobuster/blob/master/cli/gobuster.go)
- [Go Documentation](https://go.dev/doc/)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Improve
</p>