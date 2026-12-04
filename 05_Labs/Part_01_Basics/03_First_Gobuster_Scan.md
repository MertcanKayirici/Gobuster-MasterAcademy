

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 03 — First Gobuster Scan

---

## Lab Information

**Lab Number:** 03  
**Category:** First Scan  
**Difficulty:** Beginner  
**Estimated Duration:** 30–40 Minutes  
**Tool:** Gobuster  
**Mode:** Directory Mode  
**Lab Type:** Practical Exercise

---

# Table of Contents

1. Lab Objective
2. Lab Overview
3. Lab Environment
4. Prepare the Target
5. Create a Wordlist
6. Understand the First Command
7. Execute Your First Scan
8. Analyze the Results
9. Customize the Scan
10. Save Scan Results
11. Troubleshooting
12. Lab Tasks
13. Completion Criteria

---

# 1. Lab Objective

The objective of this lab is to perform your first directory enumeration scan with Gobuster.

By the end of this lab, you should be able to:

- Execute a basic Directory Mode scan.
- Understand the URL and wordlist parameters.
- Interpret discovered paths.
- Recognize HTTP status codes in scan output.
- Save results to a file.
- Explain why a path may or may not appear in the results.

This lab introduces the basic enumeration workflow.

---

# 2. Lab Overview

Gobuster Directory Mode discovers directories and files by testing candidate paths against a web server.

For example, given this target:

```text
http://127.0.0.1:8000
```

Gobuster can test paths such as:

```text
http://127.0.0.1:8000/admin
http://127.0.0.1:8000/api
http://127.0.0.1:8000/assets
```

The candidate paths come from a wordlist.

Gobuster sends HTTP requests and analyzes the server responses.

A simplified workflow:

```text
Wordlist
   |
   v
Gobuster
   |
   v
HTTP Requests
   |
   v
Web Server
   |
   v
HTTP Responses
   |
   v
Enumeration Results
```

---

# 3. Lab Environment

You need:

| Requirement | Description |
|---|---|
| Gobuster | Installed and accessible |
| Python 3 | Local HTTP server |
| Wordlist | Candidate directory names |
| Target | Local test website |
| Terminal | Command execution |

Target URL:

```text
http://127.0.0.1:8000
```

Use the local target from Lab 01. If you have not completed Lab 01, prepare the target using Section 4.

---

# 4. Prepare the Target

We will create a small website with several directories and files.

## 4.1 Create the Directory Structure

Linux / WSL:

```bash
mkdir -p ~/Gobuster-Lab/Targets/local-web/admin
mkdir -p ~/Gobuster-Lab/Targets/local-web/api
mkdir -p ~/Gobuster-Lab/Targets/local-web/assets
mkdir -p ~/Gobuster-Lab/Targets/local-web/uploads
```

Windows PowerShell:

```powershell
$target = "$HOME\Gobuster-Lab\Targets\local-web"

New-Item -ItemType Directory -Force -Path "$target\admin"
New-Item -ItemType Directory -Force -Path "$target\api"
New-Item -ItemType Directory -Force -Path "$target\assets"
New-Item -ItemType Directory -Force -Path "$target\uploads"
```

## 4.2 Create Test Files

Linux / WSL:

```bash
cd ~/Gobuster-Lab/Targets/local-web

echo "Welcome to Gobuster Master Academy" > index.html
echo "Admin test page" > admin/index.html
echo "API status: OK" > api/status.txt
echo "Test stylesheet" > assets/style.css
echo "Sample upload" > uploads/sample.txt
```

Windows PowerShell:

```powershell
Set-Location $target

"Welcome to Gobuster Master Academy" | Set-Content index.html
"Admin test page" | Set-Content admin\index.html
"API status: OK" | Set-Content api\status.txt
"Test stylesheet" | Set-Content assets\style.css
"Sample upload" | Set-Content uploads\sample.txt
```

## 4.3 Start the HTTP Server

Linux / WSL:

```bash
cd ~/Gobuster-Lab/Targets/local-web
python3 -m http.server 8000
```

Windows PowerShell:

```powershell
Set-Location $target
python -m http.server 8000
```

Keep the server terminal open.

## 4.4 Verify the Target

Open another terminal:

```bash
curl -I http://127.0.0.1:8000
```

You should receive an HTTP response.

You can also test a known path:

```bash
curl -I http://127.0.0.1:8000/admin/
```

---

# 5. Create a Wordlist

A wordlist contains candidate paths that Gobuster will test.

Create a small wordlist for this exercise.

Linux / WSL:

```bash
mkdir -p ~/Gobuster-Lab/Wordlists

cat > ~/Gobuster-Lab/Wordlists/first-scan.txt << 'EOF'
admin
api
assets
uploads
backup
dashboard
config
EOF
```

Windows PowerShell:

```powershell
$wordlist = "$HOME\Gobuster-Lab\Wordlists\first-scan.txt"

New-Item -ItemType Directory -Force -Path (Split-Path $wordlist)

@(
    "admin"
    "api"
    "assets"
    "uploads"
    "backup"
    "dashboard"
    "config"
) | Set-Content $wordlist
```

Inspect the wordlist:

Linux / WSL:

```bash
cat ~/Gobuster-Lab/Wordlists/first-scan.txt
```

Windows PowerShell:

```powershell
Get-Content $wordlist
```

Expected entries:

```text
admin
api
assets
uploads
backup
dashboard
config
```

---

# 6. Understand the First Command

Our first Gobuster command:

```bash
gobuster dir -u http://127.0.0.1:8000 -w ~/Gobuster-Lab/Wordlists/first-scan.txt
```

Let's examine each part.

| Component | Meaning |
|---|---|
| `gobuster` | Executes Gobuster |
| `dir` | Selects Directory Mode |
| `-u` | Specifies the target URL |
| `http://127.0.0.1:8000` | Local web server |
| `-w` | Specifies the wordlist |
| Wordlist path | Candidate paths to test |

The command tells Gobuster to test each wordlist entry against the local web server.

For example:

```text
admin
```

Becomes a request for:

```text
http://127.0.0.1:8000/admin
```

Gobuster repeats this process for the remaining entries.

---

# 7. Execute Your First Scan

Run the command:

```bash
gobuster dir -u http://127.0.0.1:8000 -w ~/Gobuster-Lab/Wordlists/first-scan.txt
```

On Windows PowerShell, use the Windows wordlist path:

```powershell
gobuster dir -u http://127.0.0.1:8000 -w "$HOME\Gobuster-Lab\Wordlists\first-scan.txt"
```

Wait for the scan to finish.

Observe:

- The target URL.
- The wordlist path.
- The number of entries processed.
- The discovered paths.
- The HTTP status codes.
- The final scan summary.

Do not focus only on the discovered paths. Learn to understand the complete output.

---

# 8. Analyze the Results

The local Python server should expose several paths.

Expected discoveries may include:

```text
/admin
/api
/assets
/uploads
```

A simplified Gobuster result might look like:

```text
/admin        (Status: 301)
/api          (Status: 301)
/assets       (Status: 301)
/uploads      (Status: 301)
```

The exact output can differ depending on the Gobuster version and server behavior.

## 8.1 Why Are Some Results Missing?

Our wordlist also contains:

```text
backup
dashboard
config
```

These paths do not exist in the test website.

The server may return HTTP 404 responses for them.

Gobuster's default response handling generally filters common not-found responses, so these entries may not appear as discoveries.

## 8.2 Understand the HTTP Status Codes

| Status Code | General Meaning |
|---|---|
| 200 | OK |
| 301 | Moved Permanently |
| 302 | Found / Redirect |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |

A discovered status code does not automatically establish that a resource is vulnerable.

For example:

- `200` indicates a successful HTTP response.
- `301` indicates a redirect.
- `403` indicates access is forbidden.
- `401` indicates authentication is required.

Always investigate findings in the context of the application.

## 8.3 Inspect a Discovered Path

Try:

```bash
curl -I http://127.0.0.1:8000/api/
```

Then:

```bash
curl http://127.0.0.1:8000/api/status.txt
```

Compare the server responses.

This helps you understand the difference between discovering a directory and accessing a specific file inside it.

---

# 9. Customize the Scan

Now we will make small changes to the original command.

## 9.1 Specify the HTTP Method

The default Directory Mode request uses GET.

You can explicitly specify it:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/first-scan.txt \
  -m GET
```

Check the installed version's help output for supported methods and options.

## 9.2 Add File Extensions

Gobuster can test candidate names with specified extensions.

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/first-scan.txt \
  -x txt,html
```

For example, a candidate named `admin` may also be tested as:

```text
admin.txt
admin.html
```

This increases the number of requests.

## 9.3 Increase the Number of Threads

You can configure the number of concurrent workers.

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/first-scan.txt \
  -t 10
```

More threads can increase scanning speed, but they also increase request volume.

Use sensible values, even in controlled environments.

## 9.4 Add a Timeout

You can configure a request timeout:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/first-scan.txt \
  --timeout 10s
```

The timeout value should use a duration format accepted by the installed version.

**Important:** Always confirm the current syntax with:

```bash
gobuster dir --help
```

---

# 10. Save Scan Results

Saving results makes it easier to review and compare scans.

## 10.1 Create a Results Directory

Linux / WSL:

```bash
mkdir -p ~/Gobuster-Lab/Results/directory
```

Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\Gobuster-Lab\Results\directory"
```

## 10.2 Save Output

Linux / WSL:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/first-scan.txt \
  -o ~/Gobuster-Lab/Results/directory/first-scan.txt
```

Windows PowerShell:

```powershell
gobuster dir `
  -u http://127.0.0.1:8000 `
  -w "$HOME\Gobuster-Lab\Wordlists\first-scan.txt" `
  -o "$HOME\Gobuster-Lab\Results\directory\first-scan.txt"
```

## 10.3 Inspect the Output File

Linux / WSL:

```bash
cat ~/Gobuster-Lab/Results/directory/first-scan.txt
```

Windows PowerShell:

```powershell
Get-Content "$HOME\Gobuster-Lab\Results\directory\first-scan.txt"
```

Compare the saved output with the terminal output.

---

# 11. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| Connection refused | Local server is not running | Start the Python server |
| Invalid URL | Incorrect target address | Verify the URL |
| Wordlist not found | Incorrect file path | Check the wordlist location |
| No discoveries | Incorrect target or wordlist | Test a known path manually |
| Unexpected status codes | Server behavior differs | Inspect responses with curl |
| Port already in use | Another process uses port 8000 | Use another port |
| Command option rejected | Version-specific syntax | Check `gobuster dir --help` |

## 11.1 Test the Server

```bash
curl -I http://127.0.0.1:8000
```

## 11.2 Test a Known Directory

```bash
curl -I http://127.0.0.1:8000/admin/
```

## 11.3 Verify the Wordlist

```bash
cat ~/Gobuster-Lab/Wordlists/first-scan.txt
```

If the server responds but Gobuster finds nothing, check the target, wordlist, and response handling.

---

# 12. Lab Tasks

Complete these tasks without copying the expected output.

## Task 1 — Run the Basic Scan

Execute a Directory Mode scan against the local target.

Record:

- Target URL.
- Wordlist path.
- Number of entries.
- Number of discovered paths.

## Task 2 — Explain the Command

Explain the purpose of:

```bash
gobuster dir -u http://127.0.0.1:8000 -w first-scan.txt
```

Describe what `dir`, `-u`, and `-w` do.

## Task 3 — Analyze HTTP Responses

Inspect these paths:

```text
/admin/
/api/
/assets/
/backup/
```

Use `curl` and record their HTTP status codes.

## Task 4 — Test Extensions

Run another scan with:

```bash
-x txt,html
```

Compare the results with your original scan.

## Task 5 — Test Thread Configuration

Run one scan with the default thread count and another with:

```bash
-t 10
```

Compare the execution behavior.

## Task 6 — Save the Results

Save your final scan output to:

```text
Gobuster-Lab/Results/directory/first-scan.txt
```

## Task 7 — Explain Your Findings

Answer these questions:

1. Why does Gobuster use a wordlist?
2. What happens when a candidate path does not exist?
3. Does a 403 response mean the resource is vulnerable?
4. Why might adding extensions reveal additional files?
5. Why should thread counts be configured carefully?

---

# 13. Completion Criteria

The lab is complete when:

- [ ] A local HTTP target is running.
- [ ] A custom wordlist is created.
- [ ] A basic Directory Mode scan executes successfully.
- [ ] Discovered paths are identified.
- [ ] HTTP status codes are understood.
- [ ] An extension-based scan is completed.
- [ ] Thread configuration is tested.
- [ ] Results are saved.
- [ ] All lab questions are answered.

**Next Lab:** `04_Wordlist_Management.md`

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>05 — Practical Labs</em><br><br>
  Discover • Analyze • Understand • Improve
</p>

