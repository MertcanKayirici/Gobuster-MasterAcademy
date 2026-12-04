

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 06 — Basic Directory Scanning

---

## Course Information

**Course Number:** 06

**Module:** Part 02 — Directory Enumeration

**Difficulty:** Beginner–Intermediate

**Estimated Reading Time:** 30–35 minutes

**Prerequisites:**
- Gobuster installation and setup.
- Basic command-line knowledge.
- Directory Mode fundamentals.
- Basic HTTP knowledge.

**Tool:** Gobuster

**Category:** Practical Directory Scanning

---

# Table of Contents

1. Introduction
2. Understanding the Scanning Process
3. Preparing the Target Environment
4. Selecting a Wordlist
5. Running Your First Scan
6. Understanding Scan Output
7. Configuring Threads
8. Testing File Extensions
9. Saving Scan Results
10. Repeating and Comparing Scans
11. Validating Discovered Resources
12. Practical Scanning Workflow
13. Troubleshooting
14. Common Mistakes
15. Practical Exercises
16. Knowledge Check

---

# 1. Introduction

Directory enumeration becomes useful when you can execute scans, understand their output, and investigate the results.

In this lesson, we will perform basic directory scanning with Gobuster.

You will learn how to:

- Prepare a target.
- Select an appropriate wordlist.
- Execute a basic scan.
- Configure scanning threads.
- Test common file extensions.
- Save results.
- Validate discovered resources.
- Document your findings.

All demonstrations use a local lab target.

---

# 2. Understanding the Scanning Process

A basic directory scan follows a repeatable process.

```text
       Define Assessment Scope
                 |
                 v
          Identify Target
                 |
                 v
          Select Wordlist
                 |
                 v
         Configure Gobuster
                 |
                 v
           Execute Scan
                 |
                 v
          Review Results
                 |
                 v
         Validate Findings
                 |
                 v
         Document Findings
```

Each step contributes to the quality of the assessment.

Running a command without preparing the target and wordlist can produce misleading or incomplete results.

---

# 3. Preparing the Target Environment

Before scanning, prepare a web application that you own or are explicitly authorized to test.

For this lesson, we will use:

```text
http://127.0.0.1:8080
```

This address refers to a service running on your own machine.

## 3.1 Verify Target Availability

Open the target in your browser.

Alternatively, use:

**Linux / WSL:**

```bash
curl -I http://127.0.0.1:8080
```

**Windows PowerShell:**

```powershell
Invoke-WebRequest -Uri http://127.0.0.1:8080 -Method Head
```

A successful response indicates that the server responded to the request.

If the connection fails, check:

- Whether the web server is running.
- Whether the port is correct.
- Whether the application is listening on the expected interface.
- Whether a firewall is blocking the connection.

## 3.2 Understand the Target URL

A target URL consists of several components.

Example:

```text
http://127.0.0.1:8080/admin
```

| Component | Value |
|---|---|
| Scheme | `http` |
| Host | `127.0.0.1` |
| Port | `8080` |
| Path | `/admin` |

For a basic directory scan, provide the base application URL:

```text
http://127.0.0.1:8080
```

Gobuster will construct candidate paths from the wordlist.

---

# 4. Selecting a Wordlist

A wordlist determines which candidate paths Gobuster tests.

For example:

```text
admin
login
dashboard
backup
uploads
api
robots.txt
```

Gobuster combines these entries with the target URL.

## 4.1 Creating a Small Custom Wordlist

Create a file named:

```text
directories.txt
```

Add:

```text
admin
login
dashboard
backup
uploads
api
robots.txt
sitemap.xml
```

This small wordlist is useful for understanding the scanning process.

## 4.2 Linux / WSL

Create the file:

```bash
nano directories.txt
```

Save it and verify:

```bash
cat directories.txt
```

## 4.3 Windows PowerShell

Create the file:

```powershell
@"
admin
login
dashboard
backup
uploads
api
robots.txt
sitemap.xml
"@ | Set-Content directories.txt
```

Verify:

```powershell
Get-Content .\directories.txt
```

## 4.4 Using SecLists

For broader testing, you can use SecLists.

Repository:

https://github.com/danielmiessler/SecLists

A relevant collection is:

```text
Discovery/Web-Content/
```

Example wordlist:

```text
common.txt
```

The exact filename and availability depend on the SecLists version you install.

---

# 5. Running Your First Scan

Now that the target and wordlist are prepared, execute your first scan.

## 5.1 Basic Command

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt
```

## 5.2 Understanding the Command

| Component | Explanation |
|---|---|
| `gobuster` | Starts Gobuster |
| `dir` | Selects directory mode |
| `-u` | Specifies the target URL |
| `-w` | Specifies the wordlist |

## 5.3 Expected Behavior

Gobuster reads each wordlist entry and constructs a candidate URL.

For example:

```text
http://127.0.0.1:8080/admin
http://127.0.0.1:8080/login
http://127.0.0.1:8080/dashboard
http://127.0.0.1:8080/backup
```

The server responds to each request.

Gobuster analyzes the responses and displays results according to its configured filtering behavior.

## 5.4 Example Output

```text
===============================================================
Gobuster
===============================================================

[+] Url:                     http://127.0.0.1:8080
[+] Method:                  GET
[+] Threads:                 10
[+] Wordlist:                directories.txt

===============================================================

/admin          (Status: 403)
/login          (Status: 200)
/dashboard      (Status: 302)
/api            (Status: 200)

===============================================================
Finished
===============================================================
```

This is illustrative output. Your actual results depend on the target application.

---

# 6. Understanding Scan Output

Reading the output correctly is just as important as running the scan.

Consider:

```text
/admin       (Status: 403)
/login       (Status: 200)
/dashboard   (Status: 302)
/backup      (Status: 404)
```

## 6.1 HTTP 200

The server returned a successful response.

Investigate the resource to understand what it contains.

## 6.2 HTTP 301 or 302

The server redirected the request.

Inspect the redirect destination.

## 6.3 HTTP 403

The server denied access.

The response may indicate an access restriction, but it does not independently prove that a resource exists.

## 6.4 HTTP 404

The server reported that the resource was not found.

However, custom application routing can complicate interpretation.

## 6.5 Important Observation

Never classify a resource using only its HTTP status code.

Also consider:

- Response length.
- Redirect destination.
- Response body.
- Application behavior.
- Authentication requirements.

---

# 7. Configuring Threads

Gobuster supports concurrent requests.

The `-t` option controls the number of threads.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -t 5
```

This configures five threads.

## 7.1 Comparing Thread Counts

Example configurations:

```bash
-t 1
```

```bash
-t 5
```

```bash
-t 10
```

A higher thread count can increase request throughput, but it also increases concurrent activity against the target.

## 7.2 Why Not Always Use More Threads?

Excessive concurrency can cause:

- Server overload.
- Connection failures.
- Rate limiting.
- Incomplete results.
- Increased resource consumption.

Start conservatively.

Use settings appropriate to the lab and the authorization conditions.

---

# 8. Testing File Extensions

Web applications may expose resources with different file extensions.

Gobuster supports extension testing with `-x`.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -x php,html,txt
```

For a candidate named `admin`, Gobuster can test variants such as:

```text
/admin
/admin.php
/admin.html
/admin.txt
```

## 8.1 Technology-Based Selection

| Application Technology | Example Extensions |
|---|---|
| PHP | `php` |
| Static website | `html`, `css`, `js` |
| ASP.NET | `aspx`, `ashx` |
| Java web application | `jsp` |
| General web resources | `txt`, `xml`, `json` |

These are examples, not mandatory extension lists.

Choose extensions based on the application.

## 8.2 Avoid Excessive Extensions

Adding many irrelevant extensions increases the number of requests.

Use a focused set.

---

# 9. Saving Scan Results

Scan results should be preserved for analysis and reporting.

Gobuster provides the `-o` option.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -o results.txt
```

## 9.1 Verify the Output File

Linux / WSL:

```bash
cat results.txt
```

Windows PowerShell:

```powershell
Get-Content .\results.txt
```

## 9.2 Organizing Results

A simple project structure:

```text
Gobuster-Lab/
|
+-- wordlists/
|   |
|   +-- directories.txt
|
+-- results/
|   |
|   +-- directory-scan.txt
|
+-- notes/
    |
    +-- findings.md
```

## 9.3 Why Save Results?

Saved output helps you:

- Compare multiple scans.
- Review previous findings.
- Prepare assessment reports.
- Track configuration changes.
- Reproduce testing activities.

---

# 10. Repeating and Comparing Scans

Repeating a scan with controlled configuration changes helps you understand how settings affect results.

For example:

**Scan A — Basic enumeration**

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -t 5 \
  -o scan-a.txt
```

**Scan B — Extension enumeration**

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -x php,html,txt \
  -t 5 \
  -o scan-b.txt
```

Compare:

- Number of requests.
- Number of displayed findings.
- Newly discovered paths.
- Execution time.
- Error messages.

Remember that adding extensions changes the candidate URLs being tested.

---

# 11. Validating Discovered Resources

Enumeration results are candidates that require investigation.

Suppose Gobuster reports:

```text
/admin (Status: 403)
```

You should not immediately conclude that the application has a vulnerable administrative interface.

Instead:

1. Confirm that the path responds consistently.
2. Inspect the HTTP response.
3. Check redirect behavior.
4. Determine whether authentication is required.
5. Review the resource within the authorized scope.
6. Document the evidence.

For a local lab, you can inspect a path using:

```bash
curl -i http://127.0.0.1:8080/admin
```

The `-i` option includes response headers.

You can also inspect a redirect without automatically following it:

```bash
curl -I http://127.0.0.1:8080/dashboard
```

These commands help compare the server's response with Gobuster's findings.

---

# 12. Practical Scanning Workflow

Use this checklist for basic directory enumeration.

## Preparation

- Confirm authorization.
- Verify the target is reachable.
- Identify the base URL.
- Select a relevant wordlist.
- Check Gobuster version.

## Execution

- Select `dir` mode.
- Configure the target URL.
- Configure the wordlist.
- Start with conservative thread settings.
- Add relevant extensions if necessary.
- Save the output.

## Analysis

- Review status codes.
- Inspect interesting paths.
- Investigate redirects.
- Compare response behavior.
- Identify possible false positives.

## Documentation

- Record the target.
- Record the command.
- Record the wordlist.
- Record the configuration.
- Document validated findings.
- Include limitations.

---

# 13. Troubleshooting

## Problem 1 — Connection Refused

Possible causes:

- Web server is not running.
- Incorrect port.
- Incorrect target address.
- Network connectivity problem.

Test:

```bash
curl -I http://127.0.0.1:8080
```

## Problem 2 — Wordlist Not Found

Check:

```bash
ls -l directories.txt
```

On Windows:

```powershell
Test-Path .\directories.txt
```

## Problem 3 — No Results

Possible explanations:

- The wordlist contains irrelevant names.
- The target has no matching resources.
- Responses are filtered.
- The application uses custom routing.
- Authentication is required.

No results do not necessarily mean the application has no hidden resources.

## Problem 4 — Too Many Similar Results

The application may return similar responses for nonexistent paths.

Investigate baseline responses and response characteristics.

## Problem 5 — Scan Is Too Slow

Possible causes:

- Large wordlist.
- High network latency.
- Slow server responses.
- Conservative concurrency.
- Request timeouts.

Review the configuration before increasing threads.

---

# 14. Common Mistakes

**Mistake 1 — Scanning an Unverified Target**

Always confirm that the target is reachable and authorized.

**Mistake 2 — Using an Unrelated Wordlist**

Choose candidate names relevant to the application.

**Mistake 3 — Increasing Threads Without a Reason**

Higher concurrency can increase operational impact.

**Mistake 4 — Ignoring Output Files**

Preserve results so findings can be reviewed and reproduced.

**Mistake 5 — Assuming Every Result Is Real**

Validate paths manually.

**Mistake 6 — Ignoring Redirects**

A redirect may reveal important application behavior.

**Mistake 7 — Confusing Enumeration with Exploitation**

Directory enumeration identifies potential resources. It does not automatically exploit them.

---

# 15. Practical Exercises

## Exercise 1 — Build a Wordlist

Create `directories.txt` containing at least ten candidate paths.

Include:

- Administrative paths.
- Authentication paths.
- API paths.
- Common application resources.

Explain why you selected each category.

## Exercise 2 — Execute a Basic Scan

Using your local lab, execute:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt
```

Record:

- Target.
- Wordlist.
- Number of entries.
- Discovered paths.
- HTTP status codes.

## Exercise 3 — Configure Threads

Execute two scans with different thread counts:

```bash
-t 1
```

```bash
-t 5
```

Compare execution behavior.

Do not increase concurrency beyond what your lab can safely handle.

## Exercise 4 — Test Extensions

Run:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -x html,txt
```

Compare the output with your first scan.

Explain which additional candidate paths were tested.

## Exercise 5 — Save Results

Execute:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -o results.txt
```

Verify that the output file exists and inspect its contents.

## Exercise 6 — Validate a Finding

Choose one discovered path.

Use `curl` or a browser to investigate its response.

Record:

- HTTP status.
- Response headers.
- Redirect behavior.
- Whether authentication is required.
- Your conclusion.

---

# 16. Knowledge Check

1. What is the purpose of Directory Mode?
2. What does the `-u` option configure?
3. What does the `-w` option specify?
4. What does `-t` control?
5. How does the `-x` option change enumeration?
6. How can you save scan results?
7. Why should you verify target availability before scanning?
8. Why can a `200` response be misleading?
9. What is the purpose of manually validating findings?
10. Why should thread counts be selected carefully?

---

# Summary

In this lesson, you performed a practical introduction to basic directory scanning.

You learned how to prepare a target, create and select wordlists, execute Gobuster commands, configure threads, test file extensions, and save results.

You also explored how to validate findings and troubleshoot common scanning problems.

---

# Final Key Takeaways

✓ Verify authorization and target availability before scanning.

✓ Use `gobuster dir` for directory and file enumeration.

✓ Select a relevant wordlist.

✓ Use `-t` to configure concurrency.

✓ Use `-x` to test file extensions.

✓ Use `-o` to preserve scan results.

✓ Analyze HTTP responses instead of relying only on status codes.

✓ Validate discovered paths manually.

✓ Document commands and findings for reproducibility.

---

# What's Next?

In the next lesson, we will examine file extension enumeration in greater detail.

You will learn how Gobuster tests multiple file extensions, how to choose extension lists, and how to interpret the additional results.

**Next Lesson:** `07_Extension_Enumeration.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster Official README](https://github.com/OJ/gobuster/blob/master/README.md)
- [Gobuster Directory Mode Source](https://github.com/OJ/gobuster/tree/master/gobusterdir)
- [SecLists — Web Content Discovery](https://github.com/danielmiessler/SecLists/tree/master/Discovery/Web-Content)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

