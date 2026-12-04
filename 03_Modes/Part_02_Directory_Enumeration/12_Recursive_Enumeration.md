

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 12 — Recursive Enumeration

---

## Course Information

**Course Number:** 12

**Module:** Part 02 — Directory Enumeration  
**Difficulty:** Intermediate  
**Estimated Reading Time:** 30–35 minutes  
**Prerequisites:** Directory Mode, Basic Directory Scanning, Extension Enumeration, Status Code Filtering, Custom Headers  
**Tool:** Gobuster  
**Category:** Recursive Web Enumeration

---

# Table of Contents

1. Introduction to Recursive Enumeration
2. Understanding Directory Hierarchy
3. How Recursive Enumeration Works
4. Recursive Scanning in Gobuster
5. The `-r` Flag: Redirects vs. Recursion
6. Understanding Recursion Depth
7. Recursive Enumeration Workflow
8. Combining Recursion with Other Options
9. Analyzing Recursive Results
10. Common Challenges
11. Troubleshooting
12. Practical Examples
13. Practical Exercises
14. Knowledge Check
15. Summary
16. Final Key Takeaways
17. What's Next?

---

# 1. Introduction to Recursive Enumeration

Traditional directory enumeration tests a wordlist against a single base URL.

For example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt
```

This may discover paths such as:

```text
/admin
/api
/uploads
/dashboard
```

However, discovering a directory does not automatically reveal everything inside it.

Consider this structure:

```text
/
├── admin/
│   ├── users/
│   ├── settings/
│   └── logs/
├── api/
│   ├── v1/
│   └── v2/
└── uploads/
    ├── images/
    └── documents/
```

A scan against the root directory may discover:

```text
/admin
/api
/uploads
```

But additional enumeration is needed to investigate their contents.

This is where recursive enumeration becomes useful.

## 1.1 What Is Recursive Enumeration?

Recursive enumeration is the process of repeating directory discovery inside directories that have already been discovered.

Instead of testing only:

```text
http://127.0.0.1:8080/
```

the process also investigates paths such as:

```text
http://127.0.0.1:8080/admin/
http://127.0.0.1:8080/api/
http://127.0.0.1:8080/uploads/
```

The goal is to discover deeper application structures.

---

# 2. Understanding Directory Hierarchy

Before using recursion, understand how web paths are organized.

## 2.1 Root-Level Paths

Root-level paths are located directly under the base URL.

Examples:

```text
/admin
/api
/login
/uploads
```

## 2.2 Nested Paths

Nested paths exist inside other directories.

Examples:

```text
/admin/users
/admin/settings
/api/v1
/api/v2
```

## 2.3 Deeply Nested Paths

Some applications have several levels of directory hierarchy.

Example:

```text
/api/v1/users/profile
/admin/settings/security/password
/uploads/images/products
```

A recursive approach can help investigate these deeper structures.

## 2.4 Directory Tree Example

<CodeBlock language="text" editable>
Website
│
├── admin/
│   ├── users/
│   │   ├── profile/
│   │   └── permissions/
│   ├── settings/
│   └── logs/
│
├── api/
│   ├── v1/
│   │   ├── users/
│   │   └── products/
│   └── v2/
│
└── uploads/
    ├── images/
    └── documents/
</CodeBlock>

Each discovered directory may contain additional paths worth investigating.

---

# 3. How Recursive Enumeration Works

Recursive enumeration can be understood as a repeated discovery process.

A simplified workflow:

1. Start scanning the base URL.
2. Discover a directory.
3. Add the discovered directory to the enumeration queue.
4. Scan that directory using the selected wordlist.
5. Discover additional directories.
6. Repeat until the configured stopping condition is reached.

## 3.1 Example Workflow

<CodeBlock language="mermaid" editable>
flowchart TD
    A["Start: Root URL"] --> B["Scan Root Directory"]
    B --> C{"Directory Found?"}
    C -->|No| D["Continue Wordlist"]
    C -->|Yes| E["Record Discovered Directory"]
    E --> F["Queue Directory for Further Scanning"]
    F --> G["Scan Discovered Directory"]
    G --> H{"More Directories Found?"}
    H -->|Yes| F
    H -->|No| I["Finish Enumeration"]
    D --> I
</CodeBlock>

This illustrates the general recursive concept. Actual tool behavior depends on the scanner's implementation and configuration.

---

# 4. Recursive Scanning in Gobuster

An important distinction:

**Gobuster Directory Mode does not provide a general automatic recursive-directory scanning option equivalent to the recursive modes found in some other directory scanners.**

Gobuster's `-r` flag in Directory Mode means following HTTP redirects. It does not enable recursive directory enumeration.

Therefore, do not assume this command enables recursion:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -r
```

Here, `-r` controls redirect behavior.

## 4.1 Manual Recursive Enumeration

A practical way to perform recursive discovery with Gobuster is to run additional scans against discovered directories.

First scan the root:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt
```

Suppose the results contain:

```text
/admin
/api
/uploads
```

Next, scan the discovered directory:

```bash
gobuster dir \
  -u http://127.0.0.1:8080/admin/ \
  -w wordlist.txt
```

Then investigate another discovered path:

```bash
gobuster dir \
  -u http://127.0.0.1:8080/api/ \
  -w wordlist.txt
```

Finally:

```bash
gobuster dir \
  -u http://127.0.0.1:8080/uploads/ \
  -w wordlist.txt
```

This is manual recursive enumeration: each discovered directory becomes the target of another scan.

---

# 5. The `-r` Flag: Redirects vs. Recursion

This distinction is important because the two concepts are easy to confuse.

Gobuster Directory Mode uses:

```text
-r
```

to follow redirects.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -r
```

Suppose a discovered path responds with:

```http
HTTP/1.1 301 Moved Permanently
Location: /admin/
```

With redirect following enabled, Gobuster follows the redirect when processing the request.

This does not mean it automatically starts scanning every discovered directory.

| Feature | Purpose |
|---|---|
| `-r` | Follow HTTP redirects |
| Manual recursive workflow | Run additional scans against discovered directories |
| Recursive scanning | Repeatedly discover nested paths |

**Remember:** Redirect following and recursive enumeration are different operations.

---

# 6. Understanding Recursion Depth

Recursion depth describes how many directory levels are investigated.

Although Gobuster Directory Mode does not provide a built-in general recursive depth setting, understanding depth is useful when organizing manual scans.

Consider:

```text
/
└── admin/
    └── users/
        └── profile/
```

## 6.1 Depth 0

Only the root directory is scanned.

```text
/
```

## 6.2 Depth 1

The root and its directly discovered directories are scanned.

```text
/
└── admin/
```

## 6.3 Depth 2

The root, first-level directories, and their discovered subdirectories are scanned.

```text
/
└── admin/
    └── users/
```

## 6.4 Depth 3

The investigation continues one level deeper.

```text
/
└── admin/
    └── users/
        └── profile/
```

## 6.5 Why Depth Matters

Deeper enumeration can reveal more paths, but it also increases:

- Number of HTTP requests.
- Scan duration.
- Server load.
- Output volume.
- Analysis complexity.

A good workflow investigates useful directories rather than blindly scanning every possible path.

---

# 7. Recursive Enumeration Workflow

A structured workflow makes manual recursion easier to manage.

## Step 1 — Scan the Root

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 5 \
  -o root-results.txt
```

## Step 2 — Review Discovered Directories

Example:

```text
/admin
/api
/uploads
```

Record the paths that should be investigated further.

## Step 3 — Scan the First Directory

```bash
gobuster dir \
  -u http://127.0.0.1:8080/admin/ \
  -w wordlist.txt \
  -t 5 \
  -o admin-results.txt
```

## Step 4 — Scan Additional Directories

```bash
gobuster dir \
  -u http://127.0.0.1:8080/api/ \
  -w wordlist.txt \
  -t 5 \
  -o api-results.txt
```

```bash
gobuster dir \
  -u http://127.0.0.1:8080/uploads/ \
  -w wordlist.txt \
  -t 5 \
  -o uploads-results.txt
```

## Step 5 — Continue with Nested Findings

If the `/admin/` scan discovers:

```text
/users
/settings
/logs
```

You can investigate:

```bash
gobuster dir \
  -u http://127.0.0.1:8080/admin/users/ \
  -w wordlist.txt
```

Continue only where the results justify further enumeration.

---

# 8. Combining Recursion with Other Options

Manual recursive enumeration supports the same Directory Mode options used in normal scans.

## 8.1 Recursive Workflow with Extensions

```bash
gobuster dir \
  -u http://127.0.0.1:8080/admin/ \
  -w wordlist.txt \
  -x php,html,txt
```

This checks the selected extensions under the specified directory.

## 8.2 Recursive Workflow with Custom Headers

```bash
gobuster dir \
  -u http://127.0.0.1:8080/admin/ \
  -w wordlist.txt \
  -H "User-Agent: GobusterAcademy/1.0"
```

Useful when the application expects a specific request header.

## 8.3 Recursive Workflow with Cookies

```bash
gobuster dir \
  -u http://127.0.0.1:8080/admin/ \
  -w wordlist.txt \
  -c "session=YOUR_TEST_SESSION"
```

Useful for authorized testing of authenticated application areas.

## 8.4 Recursive Workflow with Output Files

```bash
gobuster dir \
  -u http://127.0.0.1:8080/admin/ \
  -w wordlist.txt \
  -o admin-recursive-results.txt
```

Separate output files help keep results organized.

## 8.5 Recursive Workflow with Controlled Threads

```bash
gobuster dir \
  -u http://127.0.0.1:8080/admin/ \
  -w wordlist.txt \
  -t 5
```

Using a conservative thread count can help reduce unnecessary load.

---

# 9. Analyzing Recursive Results

Recursive enumeration produces results from different URL levels.

You should organize them by their base path.

Example:

```text
Root:
  /admin
  /api
  /uploads

Admin:
  /admin/users
  /admin/settings

API:
  /api/v1
  /api/v2

Uploads:
  /uploads/images
  /uploads/documents
```

## 9.1 Build a Directory Tree

A directory tree helps visualize the discovered structure.

<CodeBlock language="text" editable>
/
├── admin/
│   ├── users/
│   └── settings/
│
├── api/
│   ├── v1/
│   └── v2/
│
└── uploads/
    ├── images/
    └── documents/
</CodeBlock>

## 9.2 Validate Interesting Findings

Do not assume every result represents a real directory.

Check:

- HTTP status code.
- Redirect destination.
- Response length.
- Whether the path returns a consistent response.
- Whether a random nonexistent path returns a similar response.

This is especially important when an application uses custom error pages or soft-404 responses.

## 9.3 Maintain a Results Log

A simple table can help:

| Base Path | Discovered Path | Status | Follow-up |
|---|---|---|---|
| `/` | `/admin` | 301 | Investigate |
| `/admin/` | `/users` | 200 | Validate |
| `/api/` | `/v1` | 200 | Investigate |
| `/uploads/` | `/images` | 403 | Record and validate |

The values above are illustrative, not actual scan results.

---

# 10. Common Challenges

## 10.1 Too Many Discovered Directories

Large applications may contain many directories.

Scanning all of them repeatedly can create unnecessary traffic.

**Recommended approach:**

- Prioritize interesting paths.
- Use appropriate wordlists.
- Keep thread counts controlled.
- Organize output files.
- Avoid repeating identical scans without a reason.

## 10.2 Duplicate Results

Different scans may discover the same paths.

For example:

```text
/admin/users
/admin/users/
```

These may represent the same resource.

Normalize and validate paths before including them in a final report.

## 10.3 Redirects

A directory may redirect to a normalized path.

Example:

```http
HTTP/1.1 301 Moved Permanently
Location: /admin/
```

Understand whether the redirect is expected before interpreting the result.

## 10.4 Authentication Requirements

A discovered directory may require an authenticated session.

Use authorized test credentials or cookies when appropriate.

A `403` response does not prove that the directory is nonexistent.

## 10.5 Soft-404 Responses

Some applications return the same response for existing and nonexistent paths.

Compare response behavior against a random path before treating a result as a real discovery.

---

# 11. Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Nested scan returns no results | Incorrect base URL | Verify the directory URL |
| Unexpected 301 or 302 | Redirect behavior | Inspect the Location header |
| 403 responses | Access restrictions | Record and validate the response |
| Too many results | Broad wordlist | Use a more appropriate wordlist |
| Duplicate paths | Repeated scans or path normalization | Organize and deduplicate findings |
| Scan takes too long | Large wordlist or excessive scope | Reduce scope and use suitable settings |
| Similar responses everywhere | Soft-404 behavior | Test a random nonexistent path |

---

# 12. Practical Examples

Use a local lab or an environment where you have explicit authorization.

## Example 1 — Root Enumeration

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 5 \
  -o root.txt
```

**Objective:** Discover root-level directories.

## Example 2 — Investigate a Discovered Directory

```bash
gobuster dir \
  -u http://127.0.0.1:8080/admin/ \
  -w wordlist.txt \
  -t 5 \
  -o admin.txt
```

**Objective:** Investigate paths inside `/admin/`.

## Example 3 — Investigate an API Directory

```bash
gobuster dir \
  -u http://127.0.0.1:8080/api/ \
  -w wordlist.txt \
  -x json,txt \
  -t 5 \
  -o api.txt
```

**Objective:** Search for additional API-related resources.

## Example 4 — Continue into a Nested Directory

Suppose the previous scan discovers:

```text
/api/v1/
```

Run:

```bash
gobuster dir \
  -u http://127.0.0.1:8080/api/v1/ \
  -w wordlist.txt \
  -t 5 \
  -o api-v1.txt
```

**Objective:** Investigate a deeper application level.

---

# 13. Practical Exercises

## Exercise 1 — Root-Level Discovery

Run a basic Directory Mode scan.

Tasks:

1. Identify all discovered directories.
2. Separate files from directories.
3. Record status codes.
4. Create a simple directory tree.

## Exercise 2 — Manual Recursive Enumeration

Choose one discovered directory.

Tasks:

1. Run a new Gobuster scan against it.
2. Record nested findings.
3. Continue one more level if useful.
4. Save each scan to a separate file.

## Exercise 3 — Compare Scan Levels

Compare these targets:

```text
http://127.0.0.1:8080/
http://127.0.0.1:8080/admin/
http://127.0.0.1:8080/api/
```

Explain how the results differ.

## Exercise 4 — Redirect Analysis

Find a path that returns a redirect in your lab.

Tasks:

1. Inspect its response.
2. Identify the `Location` header.
3. Repeat the scan with and without `-r`.
4. Explain the difference between redirect following and recursive enumeration.

## Exercise 5 — Build a Final Directory Tree

Combine all findings into a single tree.

Your report should contain:

- Base URL.
- Scan date.
- Wordlist used.
- Thread count.
- Discovered directories.
- HTTP status codes.
- Nested paths.
- Validation notes.

---

# 14. Knowledge Check

**Question 1:** What is recursive enumeration?

A) Scanning only the root URL  
B) Repeating directory discovery inside discovered directories  
C) Scanning DNS records  
D) Changing HTTP headers

**Question 2:** What does Gobuster's `-r` option do in Directory Mode?

A) Enables general recursive directory enumeration  
B) Follows HTTP redirects  
C) Changes the User-Agent  
D) Enables DNS resolution

**Question 3:** Does Gobuster Directory Mode provide a general automatic recursive directory scanning option?

A) Yes, enabled by default  
B) Yes, through `-r`  
C) No, additional scans can be performed manually  
D) Only when using HTTPS

**Question 4:** What does recursion depth describe?

A) Number of HTTP headers  
B) Number of directory levels investigated  
C) Number of DNS servers  
D) Number of response codes

**Question 5:** Why should recursive scans use controlled thread counts?

A) To change the target IP  
B) To reduce unnecessary server load  
C) To disable redirects  
D) To remove authentication

**Question 6:** What should you do before treating a discovered path as valid?

A) Assume every result is real  
B) Validate its response behavior  
C) Ignore its status code  
D) Change the DNS resolver

---

# 15. Summary

In this lesson, we explored recursive directory enumeration and how it can be performed with Gobuster.

We covered:

- Directory hierarchy.
- Recursive enumeration concepts.
- Gobuster's Directory Mode limitations.
- Manual recursive scanning.
- The difference between `-r` and recursion.
- Recursion depth.
- Organizing nested scan results.
- Combining Directory Mode options.
- Redirects, authentication, and soft-404 challenges.
- Practical exercises and reporting.

The most important technical distinction is that Gobuster's `-r` follows HTTP redirects; it does not automatically perform recursive directory discovery.

A structured manual workflow allows you to investigate nested directories while controlling scope and scan volume.

---

# 16. Final Key Takeaways

✓ Recursive enumeration investigates discovered directories.

✓ Nested paths may contain additional application resources.

✓ Gobuster Directory Mode does not provide a general automatic recursive scanning option.

✓ Manual recursive enumeration can be performed through successive scans.

✓ `-r` means following redirects, not recursive scanning.

✓ Recursion depth describes how many directory levels are investigated.

✓ Separate output files help organize results.

✓ Validate findings before treating them as real resources.

✓ Use controlled thread counts and authorized testing environments.

---

# 17. What's Next?

In the next lesson, we will explore **Advanced Directory Enumeration**.

You will combine the Directory Mode techniques covered so far into more structured workflows, including wordlist selection, extensions, filtering, authentication, custom headers, and result analysis.

**Next Lesson:** `13_Advanced_Directory_Enumeration.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster Directory Mode Source Code](https://github.com/OJ/gobuster/blob/master/cli/dir/dir.go)
- [Gobuster Releases](https://github.com/OJ/gobuster/releases)
- [SecLists — Web Content Discovery](https://github.com/danielmiessler/SecLists/tree/master/Discovery/Web-Content)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

