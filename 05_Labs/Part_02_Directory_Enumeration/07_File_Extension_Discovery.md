

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 07 — File Extension Discovery

---

## Lab Information

**Lab Number:** 07  
**Category:** Directory Enumeration  
**Difficulty:** Beginner  
**Estimated Duration:** 40–50 Minutes  
**Tool:** Gobuster  
**Mode:** Directory Mode  
**Lab Type:** Practical Exercise

---

# Table of Contents

1. Lab Objective
2. File Extension Discovery Fundamentals
3. Lab Environment
4. Prepare the Target Files
5. Understand the `-x` Option
6. Perform Your First Extension Scan
7. Test Multiple Extensions
8. Combine Directory and Extension Discovery
9. Analyze the Results
10. Verify Discovered Files
11. Save and Document Results
12. Troubleshooting
13. Lab Tasks
14. Completion Criteria

---

# 1. Lab Objective

The objective of this lab is to discover files by testing multiple extensions with Gobuster Directory Mode.

By the end of this lab, you should be able to:

- Explain file extension discovery.
- Understand the purpose of the `-x` option.
- Create a controlled file-discovery environment.
- Test multiple file extensions.
- Combine directory and extension enumeration.
- Interpret discovered file responses.
- Verify findings manually.
- Document discovered files.

---

# 2. File Extension Discovery Fundamentals

Web applications can expose files with different extensions.

Examples:

```text
index.html
config.php
backup.zip
robots.txt
status.json
```

A file may exist even if its name is not linked from the homepage.

Extension discovery tests candidate filenames with one or more specified extensions.

For example, a wordlist containing:

```text
admin
config
backup
```

Can be combined with:

```text
php,txt,bak
```

The resulting candidates include:

```text
admin.php
admin.txt
admin.bak

config.php
config.txt
config.bak

backup.php
backup.txt
backup.bak
```

The purpose is to test more filename possibilities without manually writing every combination into the wordlist.

## 2.1 Why File Extensions Matter

Different extensions may indicate different types of resources.

| Extension | Common Association |
|---|---|
| `.html` | HTML documents |
| `.php` | PHP application files |
| `.txt` | Plain text files |
| `.json` | JSON data |
| `.xml` | XML documents |
| `.bak` | Backup files |
| `.zip` | Compressed archives |
| `.old` | Older file versions |
| `.log` | Log files |
| `.config` | Configuration-related files |

These associations are not guarantees about file contents.

A file extension alone does not prove that a resource is sensitive or vulnerable.

---

# 3. Lab Environment

Use the local Python web server created in previous labs.

Target:

```text
http://127.0.0.1:8000
```

Required resources:

| Resource | Purpose |
|---|---|
| Gobuster | File enumeration |
| Python 3 | Local web server |
| Wordlist | Candidate filenames |
| curl | Manual verification |
| Terminal | Execute commands |

Start the local server if it is not already running.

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

Keep the server running in a separate terminal.

---

# 4. Prepare the Target Files

Create a controlled set of files for this exercise.

The files are harmless training examples.

## 4.1 Create the Directory Structure

Linux / WSL:

```bash
cd ~/Gobuster-Lab/Targets/local-web

mkdir -p documents backups api
```

Windows PowerShell:

```powershell
$target = "$HOME\Gobuster-Lab\Targets\local-web"

New-Item -ItemType Directory -Force -Path "$target\documents"
New-Item -ItemType Directory -Force -Path "$target\backups"
New-Item -ItemType Directory -Force -Path "$target\api"
```

## 4.2 Create Sample Files

Linux / WSL:

```bash
echo "Public training configuration" > config.txt
echo "Training backup file" > backup.bak
echo "Sample application status" > status.json
echo "This is a training document" > documents/guide.txt
echo "Training archive placeholder" > backups/archive.zip
echo '{"status":"ok"}' > api/status.json
```

Windows PowerShell:

```powershell
Set-Content "$target\config.txt" "Public training configuration"
Set-Content "$target\backup.bak" "Training backup file"
Set-Content "$target\status.json" "Sample application status"
Set-Content "$target\documents\guide.txt" "This is a training document"
Set-Content "$target\backups\archive.zip" "Training archive placeholder"
Set-Content "$target\api\status.json" '{"status":"ok"}'
```

These are plain-text training files. The `.zip` file is only a placeholder and is not a valid archive.

## 4.3 Verify the Files

Linux / WSL:

```bash
find ~/Gobuster-Lab/Targets/local-web -type f
```

Windows PowerShell:

```powershell
Get-ChildItem $target -Recurse -File
```

Confirm that the files were created successfully.

---

# 5. Understand the `-x` Option

Gobuster Directory Mode uses the `-x` option to specify file extensions.

Basic syntax:

```bash
gobuster dir -u TARGET -w WORDLIST -x EXTENSIONS
```

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/directory/basic-directory.txt \
  -x txt
```

This tests candidate filenames with the `.txt` extension.

## 5.1 Multiple Extensions

You can provide multiple comma-separated extensions.

Example:

```bash
-x php,txt,json
```

Gobuster tests the wordlist entries with the specified extensions.

## 5.2 Important Distinction

Consider this wordlist:

```text
config
backup
status
```

With:

```bash
-x txt,json,bak
```

Gobuster tests filename candidates such as:

```text
config.txt
config.json
config.bak
backup.txt
backup.json
backup.bak
status.txt
status.json
status.bak
```

If your wordlist already contains extensions, be careful not to create unintended combinations.

For example, an entry named `config.txt` combined with `-x txt` may result in an additional extension combination depending on the tool's behavior.

Use extension-free base names when practicing this technique.

---

# 6. Perform Your First Extension Scan

Create a focused wordlist.

Linux / WSL:

```bash
cat > ~/Gobuster-Lab/Wordlists/directory/file-names.txt << 'EOF'
config
backup
status
guide
archive
index
EOF
```

Windows PowerShell:

```powershell
$fileWordlist = "$HOME\Gobuster-Lab\Wordlists\directory\file-names.txt"

@(
    "config",
    "backup",
    "status",
    "guide",
    "archive",
    "index"
) | Set-Content $fileWordlist
```

Run a scan using the `.txt` extension.

Linux / WSL:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/directory/file-names.txt \
  -x txt
```

Windows PowerShell:

```powershell
gobuster dir `
  -u http://127.0.0.1:8000 `
  -w "$HOME\Gobuster-Lab\Wordlists\directory\file-names.txt" `
  -x txt
```

Observe the output.

You should be able to identify files that match the candidate names and extension.

Exact results depend on the target directory and server responses.

---

# 7. Test Multiple Extensions

Now expand the scan to test multiple extensions.

## 7.1 Test Text and JSON Files

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/directory/file-names.txt \
  -x txt,json
```

Look for findings such as:

```text
/config.txt
/status.json
```

## 7.2 Test Backup Extensions

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/directory/file-names.txt \
  -x bak,old,zip
```

Look for possible backup-related files.

The training environment includes a placeholder `backup.bak` file.

## 7.3 Test a Larger Extension Set

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/directory/file-names.txt \
  -x html,txt,json,xml,bak,old
```

Compare the results with your earlier scans.

Adding extensions increases the number of candidate requests.

For a wordlist of \(N\) entries and \(E\) extensions, extension testing can generate approximately:

\[
N \times E
\]

additional filename candidates, depending on the tool's processing behavior.

Use a focused extension list rather than adding every possible extension.

---

# 8. Combine Directory and Extension Discovery

Directory enumeration and extension discovery can be combined.

For example, the wordlist may contain:

```text
admin
documents
backups
api
```

With:

```bash
-x txt,json
```

Gobuster tests extension combinations for those candidates.

## 8.1 Combined Scan

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/directory/basic-directory.txt \
  -x txt,json
```

This approach can identify files that would not be found by testing only extension-free paths.

## 8.2 Scan a Known Directory

You can also target a specific directory.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8000/documents/ \
  -w ~/Gobuster-Lab/Wordlists/directory/file-names.txt \
  -x txt
```

This tests candidate files relative to `/documents/`.

## 8.3 Scan the API Directory

```bash
gobuster dir \
  -u http://127.0.0.1:8000/api/ \
  -w ~/Gobuster-Lab/Wordlists/directory/file-names.txt \
  -x json,txt
```

Record the discovered paths.

---

# 9. Analyze the Results

A simplified output may look like:

```text
/config.txt       (Status: 200)
/backup.bak       (Status: 200)
/status.json      (Status: 200)
/documents/guide.txt (Status: 200)
/api/status.json  (Status: 200)
```

The actual output depends on the wordlist, target structure, and scan URL.

## 9.1 Interpret HTTP Status Codes

| Status | General Meaning |
|---|---|
| 200 | Request succeeded |
| 301 | Resource redirected permanently |
| 302 | Resource redirected temporarily |
| 401 | Authentication required |
| 403 | Access forbidden |
| 404 | Resource not found |

A status code provides information about the HTTP response. It does not independently establish the security impact of a finding.

## 9.2 Identify Interesting Files

Pay attention to filenames such as:

```text
config
backup
database
debug
status
```

These names may indicate resources worth examining during an authorized assessment.

Do not assume that a file contains sensitive information based only on its name.

## 9.3 Compare Scan Results

Record the findings from each scan.

| Scan | Extensions | Findings |
|---|---|---|
| Scan 1 | `txt` | |
| Scan 2 | `txt,json` | |
| Scan 3 | `bak,old,zip` | |
| Scan 4 | `html,txt,json,xml,bak,old` | |

Consider how changing the extension list affects discovery.

---

# 10. Verify Discovered Files

Always verify interesting findings manually.

## 10.1 Verify Configuration Text

```bash
curl -i http://127.0.0.1:8000/config.txt
```

## 10.2 Verify Backup File

```bash
curl -i http://127.0.0.1:8000/backup.bak
```

## 10.3 Verify JSON File

```bash
curl -i http://127.0.0.1:8000/status.json
```

## 10.4 Verify Nested Document

```bash
curl -i http://127.0.0.1:8000/documents/guide.txt
```

## 10.5 Verify API Resource

```bash
curl -i http://127.0.0.1:8000/api/status.json
```

Observe:

- HTTP status code.
- Response headers.
- Content-Type.
- Response body.
- Whether the file is actually accessible.

A Gobuster result is a discovery candidate. Manual verification establishes what the server actually returned.

---

# 11. Save and Document Results

Create a dedicated output directory if needed.

Linux / WSL:

```bash
mkdir -p ~/Gobuster-Lab/Results/directory
```

Run the extension scan and save its output:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/directory/file-names.txt \
  -x txt,json,bak \
  -o ~/Gobuster-Lab/Results/directory/file-extension-discovery.txt
```

Inspect the output:

```bash
cat ~/Gobuster-Lab/Results/directory/file-extension-discovery.txt
```

Create a report:

```text
Gobuster-Lab/Notes/lab-07-notes.md
```

Suggested structure:

```markdown
# Lab 07 — File Extension Discovery

## Target
http://127.0.0.1:8000

## Wordlist
file-names.txt

## Extensions Tested
txt, json, bak

## Findings

| Path | Status Code | Verified | Content-Type |
|---|---|---|---|
| /config.txt | | | |
| /backup.bak | | | |
| /status.json | | | |

## Observations

- 
- 
- 

## Conclusion

Summarize what you discovered and how extension selection affected the scan.
```

Fill in the report with your actual findings.

---

# 12. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| No files discovered | Incorrect base names | Inspect the wordlist |
| Extension results missing | Extension not included | Review `-x` configuration |
| Unexpected filenames | Wordlist already contains extensions | Use extension-free base names |
| Too many requests | Too many extensions | Reduce the extension list |
| 404 responses | Candidate files do not exist | Verify the target structure |
| Connection refused | Local server is stopped | Start the Python server |
| Nested files missing | Incorrect target base URL | Verify the directory URL |
| Unexpected response codes | Server behavior or filtering | Inspect responses with curl |

## 12.1 Inspect Directory Mode Help

```bash
gobuster dir --help
```

Verify the extension option and its syntax for your installed version.

## 12.2 Check the Target Files

Linux / WSL:

```bash
find ~/Gobuster-Lab/Targets/local-web -type f
```

Windows PowerShell:

```powershell
Get-ChildItem "$HOME\Gobuster-Lab\Targets\local-web" -Recurse -File
```

## 12.3 Verify the Target

```bash
curl -I http://127.0.0.1:8000
```

---

# 13. Lab Tasks

Complete the following tasks independently.

## Task 1 — Create a File Wordlist

Create a wordlist containing at least 10 extension-free candidate filenames.

Save it as:

```text
Gobuster-Lab/Wordlists/directory/my-file-list.txt
```

## Task 2 — Single Extension Scan

Run a scan using:

```text
txt
```

Record all discovered files.

## Task 3 — Multiple Extension Scan

Run a scan using:

```text
txt,json,bak
```

Compare the results with Task 2.

## Task 4 — Backup File Discovery

Test:

```text
bak,old,zip
```

Explain why backup-related extensions may be interesting during an authorized assessment.

## Task 5 — Nested File Discovery

Scan:

```text
http://127.0.0.1:8000/documents/
```

Use the `.txt` extension.

Record the findings.

## Task 6 — API File Discovery

Scan:

```text
http://127.0.0.1:8000/api/
```

Test:

```text
json,txt
```

Record the findings.

## Task 7 — Manual Verification

Verify at least four discovered files using `curl`.

Record:

- HTTP status.
- Content-Type.
- Response body.
- Whether the resource was accessible.

## Task 8 — Compare Extension Sets

Compare these extension sets:

```text
txt
```

```text
txt,json
```

```text
html,txt,json,xml,bak,old
```

Explain how the number of candidates changes.

## Task 9 — Knowledge Questions

Answer:

1. What does the `-x` option do?
2. How can Gobuster test multiple file extensions?
3. Why are backup-related extensions interesting?
4. Why should extension lists be selected carefully?
5. What is the difference between a filename wordlist and an extension list?
6. Why should discovered files be manually verified?
7. Does a 200 response automatically mean that a file is sensitive?

---

# 14. Completion Criteria

The lab is complete when:

- [ ] The local target is running.
- [ ] Training files are created.
- [ ] A filename wordlist is prepared.
- [ ] A single-extension scan is completed.
- [ ] A multiple-extension scan is completed.
- [ ] Directory and extension discovery are combined.
- [ ] Nested directories are tested.
- [ ] Discovered files are manually verified.
- [ ] Scan results are saved.
- [ ] An assessment note is completed.
- [ ] All knowledge questions are answered.

**Next Lab:** `08_Status_Code_Analysis.md`

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>05 — Practical Labs</em><br><br>
  Discover • Extend • Verify • Document
</p>

