

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 06 — Basic Directory Scan

---

## Lab Information

**Lab Number:** 06  
**Category:** Directory Enumeration  
**Difficulty:** Beginner  
**Estimated Duration:** 40–50 Minutes  
**Tool:** Gobuster  
**Mode:** Directory Mode  
**Lab Type:** Practical Exercise

---

# Table of Contents

1. Lab Objective
2. Directory Enumeration Fundamentals
3. Lab Environment
4. Target Reconnaissance
5. Prepare the Wordlist
6. Execute a Basic Directory Scan
7. Understand Scan Output
8. Verify Discovered Paths
9. Explore Nested Directories
10. Save and Document Results
11. Troubleshooting
12. Lab Tasks
13. Completion Criteria

---

# 1. Lab Objective

The objective of this lab is to perform a structured directory enumeration assessment against a controlled web application.

By the end of this lab, you should be able to:

- Explain how Directory Mode works.
- Identify the target and its base URL.
- Select an appropriate wordlist.
- Execute a directory scan.
- Interpret discovered paths and HTTP status codes.
- Verify findings manually.
- Explore nested directories.
- Document enumeration results.

---

# 2. Directory Enumeration Fundamentals

Directory enumeration is the process of testing candidate paths against a web server to identify accessible resources.

Web applications may contain paths that are not directly linked from the homepage.

Examples:

```text
/admin
/api
/assets
/uploads
/dashboard
/reports
```

These resources may be discovered by testing candidate paths from a wordlist.

## 2.1 How Gobuster Works

A simplified Directory Mode workflow:

```text
+----------------------+
|      Wordlist        |
+----------+-----------+
           |
           v
+----------------------+
|      Gobuster        |
|     Directory Mode   |
+----------+-----------+
           |
           v
+----------------------+
|    HTTP Requests     |
+----------+-----------+
           |
           v
+----------------------+
|      Web Server      |
+----------+-----------+
           |
           v
+----------------------+
|    HTTP Responses    |
+----------+-----------+
           |
           v
+----------------------+
|   Result Analysis    |
+----------------------+
```

Gobuster tests candidate paths and reports responses according to its filtering and matching configuration.

## 2.2 Directory Enumeration vs. Browsing

Manual browsing usually follows links provided by the application.

Directory enumeration tests paths that may not be linked anywhere.

For example, a website may not contain a visible link to:

```text
http://127.0.0.1:8000/admin/
```

However, the path may still exist.

Finding a path does not automatically mean that it is accessible to every user or that it contains a vulnerability.

---

# 3. Lab Environment

Use the local website created in Lab 01 and tested in Lab 03.

Target:

```text
http://127.0.0.1:8000
```

Required resources:

| Resource | Purpose |
|---|---|
| Gobuster | Directory enumeration |
| Python 3 | Local web server |
| Wordlist | Candidate paths |
| curl | Manual response verification |
| Terminal | Execute commands |

If your local server is not running, start it again.

Linux / WSL:

```bash
cd ~/Gobuster-Lab/Targets/local-web
python3 -m http.server 8000
```

Windows PowerShell:

```powershell
$target = "$HOME\Gobuster-Lab\Targets\local-web"
Set-Location $target
python -m http.server 8000
```

Keep the server running.

---

# 4. Target Reconnaissance

Before scanning, verify that the target is reachable.

## 4.1 Check the Homepage

```bash
curl -I http://127.0.0.1:8000
```

Observe:

- HTTP status code.
- Server response.
- Response headers.
- Whether the connection succeeds.

## 4.2 Inspect the Website

```bash
curl http://127.0.0.1:8000
```

This displays the homepage content.

## 4.3 Check a Known Directory

```bash
curl -I http://127.0.0.1:8000/admin/
```

The response helps establish how the local server handles an existing directory.

## 4.4 Check a Nonexistent Path

```bash
curl -I http://127.0.0.1:8000/does-not-exist
```

Compare this response with the existing directory response.

This distinction is important because enumeration depends on interpreting server responses correctly.

---

# 5. Prepare the Wordlist

For this exercise, use a focused wordlist.

Linux / WSL:

```bash
cat > ~/Gobuster-Lab/Wordlists/directory/basic-directory.txt << 'EOF'
admin
api
assets
uploads
dashboard
reports
backup
config
images
css
js
EOF
```

Windows PowerShell:

```powershell
$wordlist = "$HOME\Gobuster-Lab\Wordlists\directory\basic-directory.txt"

New-Item -ItemType Directory -Force -Path (Split-Path $wordlist)

@(
    "admin",
    "api",
    "assets",
    "uploads",
    "dashboard",
    "reports",
    "backup",
    "config",
    "images",
    "css",
    "js"
) | Set-Content $wordlist
```

Inspect the file.

Linux / WSL:

```bash
cat ~/Gobuster-Lab/Wordlists/directory/basic-directory.txt
```

Windows PowerShell:

```powershell
Get-Content $wordlist
```

A focused wordlist makes it easier to understand the results of an initial scan.

---

# 6. Execute a Basic Directory Scan

Now execute your scan.

Linux / WSL:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/directory/basic-directory.txt
```

Windows PowerShell:

```powershell
gobuster dir `
  -u http://127.0.0.1:8000 `
  -w "$HOME\Gobuster-Lab\Wordlists\directory\basic-directory.txt"
```

## 6.1 Understand the Parameters

| Parameter | Description |
|---|---|
| `gobuster` | Starts Gobuster |
| `dir` | Selects Directory Mode |
| `-u` | Specifies the target URL |
| `-w` | Specifies the wordlist |

## 6.2 Observe the Scan

While the scan runs, observe:

- The target URL.
- The wordlist being used.
- The number of entries processed.
- Discovered paths.
- HTTP status codes.
- Scan completion information.

Do not stop at simply copying the output. Understand why each result appears.

---

# 7. Understand Scan Output

A simplified result might look like:

```text
/admin        (Status: 301)
/api          (Status: 301)
/assets       (Status: 301)
/uploads      (Status: 301)
```

The exact output depends on the target server and Gobuster version.

## 7.1 Interpret the Results

| Result | Possible Interpretation |
|---|---|
| `/admin` | Candidate admin directory |
| `/api` | Candidate API directory |
| `/assets` | Candidate static resource directory |
| `/uploads` | Candidate upload directory |

These are candidate discoveries, not confirmed security vulnerabilities.

## 7.2 Understand Redirects

A directory path may return a redirect to a URL ending in `/`.

For example:

```text
/admin
```

May redirect to:

```text
/admin/
```

This is common server behavior.

Inspect the response:

```bash
curl -I http://127.0.0.1:8000/admin
```

Then follow the redirect:

```bash
curl -I -L http://127.0.0.1:8000/admin
```

Compare the responses.

## 7.3 Understand Missing Paths

If a candidate does not exist, the server may return:

```text
404 Not Found
```

Gobuster's default behavior filters common not-found responses.

The absence of a result does not prove that a resource can never exist. It means the current request and response handling did not identify it as a finding.

---

# 8. Verify Discovered Paths

Every interesting result should be verified manually.

## 8.1 Verify the Admin Directory

```bash
curl -I http://127.0.0.1:8000/admin/
```

## 8.2 Verify the API Directory

```bash
curl -I http://127.0.0.1:8000/api/
```

## 8.3 Verify an API File

```bash
curl http://127.0.0.1:8000/api/status.txt
```

## 8.4 Verify the Assets Directory

```bash
curl -I http://127.0.0.1:8000/assets/
```

## 8.5 Verify the Uploads Directory

```bash
curl -I http://127.0.0.1:8000/uploads/
```

Record the results.

| Path | Gobuster Finding | Manual Verification | Notes |
|---|---|---|---|
| `/admin/` | | | |
| `/api/` | | | |
| `/assets/` | | | |
| `/uploads/` | | | |

Manual verification helps distinguish real resources from misleading responses.

---

# 9. Explore Nested Directories

Some applications contain resources inside other directories.

For example:

```text
/admin/users
/admin/settings
/api/v1
/api/v2
/assets/images
/assets/css
```

Gobuster does not automatically guarantee recursive discovery of every nested path.

A separate scan can be performed against a discovered directory when the target and scope permit it.

## 9.1 Create a Nested Wordlist

```bash
cat > ~/Gobuster-Lab/Wordlists/directory/nested.txt << 'EOF'
users
settings
status
v1
v2
images
css
EOF
```

## 9.2 Scan a Known Directory

For this exercise, scan the local API directory:

```bash
gobuster dir \
  -u http://127.0.0.1:8000/api/ \
  -w ~/Gobuster-Lab/Wordlists/directory/nested.txt
```

The scan tests candidate paths relative to the `/api/` base URL.

## 9.3 Verify a Nested Finding

If the scan identifies a path, inspect it manually.

For example:

```bash
curl -I http://127.0.0.1:8000/api/status.txt
```

The actual findings depend on the local directory structure.

---

# 10. Save and Document Results

A useful assessment preserves both raw output and analyst observations.

## 10.1 Create a Results Directory

```bash
mkdir -p ~/Gobuster-Lab/Results/directory
```

## 10.2 Save the Scan

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/directory/basic-directory.txt \
  -o ~/Gobuster-Lab/Results/directory/basic-directory-scan.txt
```

## 10.3 Inspect the Results

```bash
cat ~/Gobuster-Lab/Results/directory/basic-directory-scan.txt
```

## 10.4 Create an Assessment Note

Create a file:

```text
Gobuster-Lab/Notes/lab-06-notes.md
```

Suggested content:

```markdown
# Lab 06 — Basic Directory Scan

## Target
http://127.0.0.1:8000

## Tool
Gobuster Directory Mode

## Wordlist
basic-directory.txt

## Findings

| Path | Status Code | Verified | Notes |
|---|---|---|---|
| /admin/ | | | |
| /api/ | | | |
| /assets/ | | | |
| /uploads/ | | | |

## Observations

- 
- 
- 

## Conclusion

Write a short summary of the enumeration results.
```

Fill in the findings using your actual scan output.

---

# 11. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| Connection refused | Local server is not running | Start the Python server |
| Wordlist not found | Incorrect file path | Verify the path |
| No results | Wordlist does not match target | Inspect the wordlist |
| Unexpected redirects | Server directory handling | Inspect with curl |
| HTTP errors | Target configuration issue | Verify server response |
| Nested scan returns nothing | Incorrect base URL or candidates | Verify the target path |
| Results differ between scans | Server state or configuration changed | Repeat controlled tests |

## 11.1 Verify Target Availability

```bash
curl -I http://127.0.0.1:8000
```

## 11.2 Verify the Wordlist

```bash
wc -l ~/Gobuster-Lab/Wordlists/directory/basic-directory.txt
```

## 11.3 Inspect Gobuster Help

```bash
gobuster dir --help
```

Use the help output for your installed release when a parameter behaves differently from the examples.

---

# 12. Lab Tasks

Complete these tasks independently.

## Task 1 — Perform a Basic Scan

Scan the local web server using the provided wordlist.

Record:

- Target URL.
- Wordlist location.
- Total entries.
- Discovered paths.

## Task 2 — Verify Four Paths

Manually verify:

```text
/admin/
/api/
/assets/
/uploads/
```

Record their HTTP status codes.

## Task 3 — Compare Existing and Missing Paths

Inspect:

```text
/admin/
/does-not-exist
```

Explain how the server responds differently.

## Task 4 — Inspect Redirect Behavior

Compare:

```bash
curl -I http://127.0.0.1:8000/admin
```

and:

```bash
curl -I -L http://127.0.0.1:8000/admin
```

Explain what changes.

## Task 5 — Perform a Nested Scan

Scan the `/api/` path using a separate wordlist.

Record any findings.

## Task 6 — Save Your Results

Save the scan output to:

```text
Gobuster-Lab/Results/directory/basic-directory-scan.txt
```

## Task 7 — Write an Assessment Note

Complete the Markdown report from Section 10.

## Task 8 — Knowledge Questions

Answer:

1. What does Directory Mode test?
2. Why does Gobuster use wordlists?
3. What does a 301 response usually indicate?
4. Why should interesting findings be manually verified?
5. Does finding an admin directory mean that it is vulnerable?
6. Why might a nested scan be necessary?
7. What is the difference between a discovered path and a confirmed vulnerability?

---

# 13. Completion Criteria

The lab is complete when:

- [ ] The local target is available.
- [ ] A directory wordlist is prepared.
- [ ] A basic Directory Mode scan is completed.
- [ ] Scan output is interpreted.
- [ ] HTTP responses are manually verified.
- [ ] Redirect behavior is inspected.
- [ ] A nested directory scan is performed.
- [ ] Results are saved.
- [ ] An assessment note is completed.
- [ ] All knowledge questions are answered.

**Next Lab:** `07_File_Extension_Discovery.md`

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>05 — Practical Labs</em><br><br>
  Enumerate • Verify • Analyze • Document
</p>

