

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 04 — Wordlist Management

---

## Lab Information

**Lab Number:** 04  
**Category:** Wordlist Management  
**Difficulty:** Beginner  
**Estimated Duration:** 35–45 Minutes  
**Tool:** Gobuster  
**Mode:** Directory / DNS / VHost  
**Lab Type:** Practical Exercise

---

# Table of Contents

1. Lab Objective
2. Wordlist Fundamentals
3. Wordlist Directory Structure
4. Finding Wordlists
5. Creating Custom Wordlists
6. Inspecting Wordlists
7. Cleaning and Filtering
8. Removing Duplicates
9. Sorting Wordlists
10. Wordlist Selection Strategy
11. Using Wordlists with Gobuster
12. Performance and Efficiency
13. Troubleshooting
14. Lab Tasks
15. Completion Criteria

---

# 1. Lab Objective

The objective of this lab is to understand how wordlists affect enumeration quality and efficiency.

By the end of this lab, you should be able to:

- Explain what a wordlist is.
- Identify different wordlist categories.
- Create custom wordlists.
- Inspect wordlist contents.
- Remove duplicate and unwanted entries.
- Sort and filter wordlists.
- Select an appropriate wordlist for a target.
- Use different wordlists with Gobuster.

---

# 2. Wordlist Fundamentals

A wordlist is a text file containing candidate values that a security tool tests against a target.

In Gobuster, wordlists provide candidate paths, filenames, subdomains, virtual hosts, and other values depending on the selected mode.

Example:

```text
admin
dashboard
api
backup
uploads
assets
```

During Directory Mode enumeration, Gobuster uses these entries to construct HTTP requests.

For example:

```text
admin
```

May produce:

```text
http://127.0.0.1:8000/admin
```

## 2.1 Common Wordlist Categories

| Category | Purpose | Example Entries |
|---|---|---|
| Directory | Discover directories | admin, assets, uploads |
| File | Discover files | config.php, backup.zip |
| Subdomain | Discover subdomains | dev, staging, api |
| Extension | Test file extensions | php, html, txt |
| Virtual Host | Test hostnames | admin, portal, internal |
| API | Discover API paths | api, v1, users |

Different enumeration modes require different candidate values.

A directory wordlist is not automatically suitable for DNS enumeration.

## 2.2 Wordlist Quality

A larger wordlist is not always better.

Consider two wordlists:

**Wordlist A**

```text
admin
api
assets
backup
```

**Wordlist B**

```text
admin
api
assets
backup
random123
unknown987
testxyz
```

Wordlist B contains more entries, but the additional entries may not improve the assessment.

A useful wordlist should be:

- Relevant to the target.
- Free from unnecessary duplicates.
- Appropriate for the selected mode.
- Reasonable in size.
- Maintained and documented.

---

# 3. Wordlist Directory Structure

Create a dedicated directory for wordlists.

Linux / WSL:

```bash
mkdir -p ~/Gobuster-Lab/Wordlists/{directory,dns,vhost,files,custom}
```

Windows PowerShell:

```powershell
$base = "$HOME\Gobuster-Lab\Wordlists"

@(
    "directory",
    "dns",
    "vhost",
    "files",
    "custom"
) | ForEach-Object {
    New-Item -ItemType Directory -Force -Path "$base\$_"
}
```

Recommended structure:

```text
Wordlists/
│
├── directory/
│   └── common-directories.txt
│
├── dns/
│   └── common-subdomains.txt
│
├── vhost/
│   └── common-vhosts.txt
│
├── files/
│   └── common-files.txt
│
└── custom/
    └── academy-custom.txt
```

Organizing wordlists by purpose makes it easier to select the correct file for each exercise.

---

# 4. Finding Wordlists

There are several sources of wordlists.

## 4.1 SecLists

<https://github.com/danielmiessler/SecLists>

SecLists is a widely used collection of security testing wordlists.

It includes categories for:

- Discovery
- Password testing
- Usernames
- Web content
- DNS
- Fuzzing
- Other security testing scenarios

For this academy, focus on the discovery-related collections.

## 4.2 Download SecLists

If Git is installed:

```bash
git clone --depth 1 https://github.com/danielmiessler/SecLists.git
```

Inspect the repository:

```bash
ls SecLists
```

You can use individual wordlists without copying the entire collection into every lab.

## 4.3 Existing System Wordlists

Some Linux security distributions include wordlists in preinstalled locations.

For example, Kali Linux commonly uses:

```text
/usr/share/wordlists/
```

Check the directory:

```bash
ls /usr/share/wordlists/
```

The available files depend on your distribution and installed packages.

**Important:** Always verify the source and contents of a downloaded wordlist before using it.

---

# 5. Creating Custom Wordlists

Custom wordlists are useful when you know something about the application being tested.

For this lab, we will create a small wordlist for our local website.

## 5.1 Create a Custom Directory Wordlist

Linux / WSL:

```bash
cat > ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt << 'EOF'
admin
api
assets
uploads
dashboard
reports
backup
EOF
```

Windows PowerShell:

```powershell
$customWordlist = "$HOME\Gobuster-Lab\Wordlists\custom\academy-custom.txt"

@(
    "admin",
    "api",
    "assets",
    "uploads",
    "dashboard",
    "reports",
    "backup"
) | Set-Content $customWordlist
```

## 5.2 Create a File Wordlist

Linux / WSL:

```bash
cat > ~/Gobuster-Lab/Wordlists/files/common-files.txt << 'EOF'
index.html
robots.txt
sitemap.xml
config.php
backup.zip
status.txt
EOF
```

Windows PowerShell:

```powershell
@(
    "index.html",
    "robots.txt",
    "sitemap.xml",
    "config.php",
    "backup.zip",
    "status.txt"
) | Set-Content "$base\files\common-files.txt"
```

## 5.3 Create a DNS Wordlist

Linux / WSL:

```bash
cat > ~/Gobuster-Lab/Wordlists/dns/common-subdomains.txt << 'EOF'
www
api
dev
staging
test
mail
vpn
EOF
```

Windows PowerShell:

```powershell
@(
    "www",
    "api",
    "dev",
    "staging",
    "test",
    "mail",
    "vpn"
) | Set-Content "$base\dns\common-subdomains.txt"
```

These files are small training examples, not comprehensive production wordlists.

---

# 6. Inspecting Wordlists

Before using a wordlist, inspect its contents.

## 6.1 Display the Contents

Linux / WSL:

```bash
cat ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt
```

Windows PowerShell:

```powershell
Get-Content $customWordlist
```

## 6.2 Count Entries

Linux / WSL:

```bash
wc -l ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt
```

Windows PowerShell:

```powershell
(Get-Content $customWordlist).Count
```

## 6.3 Display the First Entries

Linux / WSL:

```bash
head -n 5 ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt
```

Windows PowerShell:

```powershell
Get-Content $customWordlist | Select-Object -First 5
```

## 6.4 Display the Last Entries

Linux / WSL:

```bash
tail -n 5 ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt
```

Windows PowerShell:

```powershell
Get-Content $customWordlist | Select-Object -Last 5
```

## 6.5 Inspect File Size

Linux / WSL:

```bash
du -h ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt
```

Windows PowerShell:

```powershell
Get-Item $customWordlist | Select-Object Name, Length
```

These checks help you understand the size and structure of your input before scanning.

---

# 7. Cleaning and Filtering

Wordlists downloaded from different sources may contain:

- Empty lines.
- Duplicate entries.
- Unnecessary whitespace.
- Invalid characters.
- Entries irrelevant to the assessment.

Cleaning a wordlist can reduce unnecessary requests.

## 7.1 Remove Empty Lines

Linux / WSL:

```bash
sed '/^[[:space:]]*$/d' input.txt > cleaned.txt
```

Windows PowerShell:

```powershell
Get-Content input.txt |
    Where-Object { $_.Trim().Length -gt 0 } |
    Set-Content cleaned.txt
```

## 7.2 Remove Leading and Trailing Whitespace

Linux / WSL:

```bash
sed 's/^[[:space:]]*//; s/[[:space:]]*$//' input.txt > trimmed.txt
```

Windows PowerShell:

```powershell
Get-Content input.txt |
    ForEach-Object { $_.Trim() } |
    Set-Content trimmed.txt
```

## 7.3 Filter by Keyword

Suppose you want entries containing the word `admin`.

Linux / WSL:

```bash
grep -i 'admin' input.txt
```

Windows PowerShell:

```powershell
Select-String -Path input.txt -Pattern "admin"
```

## 7.4 Filter by Extension

To identify entries ending with `.php`:

Linux / WSL:

```bash
grep -i '\.php$' input.txt
```

Windows PowerShell:

```powershell
Get-Content input.txt | Where-Object { $_ -match '\.php$' }
```

Filtering is useful when you want to understand or extract a specific subset of a larger wordlist.

---

# 8. Removing Duplicates

Duplicate entries can cause unnecessary repeated requests.

## 8.1 Linux / WSL

Create a deduplicated wordlist:

```bash
sort -u input.txt > unique.txt
```

This sorts the entries and removes duplicates.

## 8.2 Windows PowerShell

```powershell
Get-Content input.txt |
    Sort-Object -Unique |
    Set-Content unique.txt
```

## 8.3 Verify Duplicate Removal

Linux / WSL:

```bash
sort input.txt | uniq -d
```

Windows PowerShell:

```powershell
Get-Content input.txt |
    Group-Object |
    Where-Object { $_.Count -gt 1 }
```

If no duplicate groups are returned, there are no repeated entries.

**Note:** Sorting changes the original entry order. If order matters to your workflow, preserve a separate original copy.

---

# 9. Sorting Wordlists

Sorting can make wordlists easier to inspect and compare.

## 9.1 Alphabetical Sorting

Linux / WSL:

```bash
sort input.txt > sorted.txt
```

Windows PowerShell:

```powershell
Get-Content input.txt |
    Sort-Object |
    Set-Content sorted.txt
```

## 9.2 Case-Insensitive Sorting

Linux / WSL:

```bash
sort -f input.txt > sorted.txt
```

Windows PowerShell:

```powershell
Get-Content input.txt |
    Sort-Object -Unique |
    Set-Content sorted.txt
```

## 9.3 Compare Wordlists

Linux / WSL:

```bash
diff original.txt cleaned.txt
```

Windows PowerShell:

```powershell
Compare-Object `
    (Get-Content original.txt) `
    (Get-Content cleaned.txt)
```

This helps identify differences after processing.

---

# 10. Wordlist Selection Strategy

Selecting the right wordlist is an important part of enumeration.

Consider the following factors:

| Factor | Question |
|---|---|
| Target type | Is the target a website, API, or DNS service? |
| Enumeration mode | Which Gobuster mode will be used? |
| Scope | Which paths or resources are authorized? |
| Size | Is the wordlist unnecessarily large? |
| Relevance | Does the list match the target technology? |
| Quality | Does it contain duplicates or invalid entries? |

## 10.1 Small Wordlists

Useful for:

- Initial testing.
- Local labs.
- Basic enumeration.
- Verifying that a target responds correctly.

## 10.2 Medium Wordlists

Useful for:

- More detailed discovery.
- Broader directory enumeration.
- Testing a larger set of common paths.

## 10.3 Large Wordlists

Useful when:

- The assessment scope justifies broader discovery.
- The target can handle the request volume.
- You have enough time and resources.
- The wordlist is relevant to the assessment.

Large wordlists can produce substantial request traffic.

Do not use them indiscriminately.

---

# 11. Using Wordlists with Gobuster

Now use the wordlists created in this lab.

## 11.1 Directory Mode

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt
```

## 11.2 File Discovery with Extensions

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt \
  -x txt,html
```

## 11.3 DNS Mode

DNS enumeration requires a domain and DNS environment that you own or are explicitly authorized to test.

Example command structure:

```bash
gobuster dns \
  -d example.test \
  -w ~/Gobuster-Lab/Wordlists/dns/common-subdomains.txt
```

`example.test` is a reserved example domain. It is not a real DNS lab target.

Use a controlled DNS environment for actual exercises.

## 11.4 VHost Mode

VHost enumeration requires an authorized web server that responds to different hostnames.

Example command structure:

```bash
gobuster vhost \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/vhost/common-vhosts.txt
```

This is a command-structure example. A basic Python HTTP server does not provide a realistic multi-vhost testing environment.

Check the installed Gobuster version's help before executing mode-specific commands.

---

# 12. Performance and Efficiency

The wordlist directly influences the number of requests Gobuster sends.

For a simplified example:

- Wordlist A contains 100 entries.
- Wordlist B contains 10,000 entries.

Wordlist B requires substantially more candidate requests.

Actual request counts can also increase because of:

- Multiple file extensions.
- Redirect handling.
- Additional candidate combinations.
- Retries and network behavior.

A practical workflow:

1. Start with a small relevant wordlist.
2. Verify that the target responds correctly.
3. Review initial findings.
4. Select a more suitable wordlist if needed.
5. Increase scope gradually.
6. Save and document results.

The goal is not to generate the highest number of requests. The goal is to obtain useful findings efficiently.

---

# 13. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| Wordlist not found | Incorrect path | Verify the full path |
| Empty output file | Filtering removed all entries | Inspect the source file |
| Duplicate results | Repeated wordlist entries | Deduplicate the list |
| Unexpected characters | Encoding or formatting issue | Inspect file contents |
| Permission denied | Insufficient file permissions | Check directory permissions |
| Very slow scan | Wordlist is too large | Use a smaller relevant list |
| No discoveries | Wordlist does not match target | Review target and entries |
| DNS results unavailable | Invalid or uncontrolled DNS target | Use an authorized DNS lab |

## 13.1 Verify Encoding

Linux / WSL:

```bash
file input.txt
```

Windows PowerShell:

```powershell
Get-Content input.txt -Encoding UTF8
```

## 13.2 Inspect Line Endings

Linux / WSL:

```bash
cat -A input.txt
```

This can help reveal hidden characters and line-ending differences.

## 13.3 Check File Permissions

Linux / WSL:

```bash
ls -l input.txt
```

A wordlist used for reading does not normally need executable permissions.

---

# 14. Lab Tasks

Complete the following tasks independently.

## Task 1 — Create a Custom Wordlist

Create a wordlist containing at least 15 candidate directory names.

Save it as:

```text
Gobuster-Lab/Wordlists/custom/my-wordlist.txt
```

## Task 2 — Inspect the Wordlist

Record:

- Total line count.
- File size.
- First five entries.
- Last five entries.

## Task 3 — Add Duplicate Entries

Add at least three duplicate entries to a copy of your wordlist.

Save it as:

```text
wordlist-with-duplicates.txt
```

## Task 4 — Remove Duplicates

Create a clean version using `sort -u` or PowerShell `Sort-Object -Unique`.

Record the line count before and after processing.

## Task 5 — Remove Empty Lines

Create a test file containing empty lines and whitespace.

Clean it using the methods in Section 7.

## Task 6 — Filter Entries

Extract entries containing the word `admin`.

Then extract entries ending in `.txt`.

## Task 7 — Run Gobuster

Use your custom wordlist against the local web server.

Save the output to:

```text
Gobuster-Lab/Results/directory/wordlist-management.txt
```

## Task 8 — Compare Wordlists

Run one scan with the original wordlist and another with the cleaned wordlist.

Compare:

- Number of entries.
- Scan duration.
- Discovered paths.
- Duplicate requests avoided.

## Task 9 — Explain Your Decisions

Answer these questions:

1. Why is a larger wordlist not always better?
2. Why should wordlists be selected according to the enumeration mode?
3. What problems can duplicate entries cause?
4. Why should original wordlists be preserved?
5. When would you create a custom wordlist instead of using a general-purpose list?

---

# 15. Completion Criteria

The lab is complete when:

- [ ] Wordlist categories are understood.
- [ ] A dedicated wordlist structure is created.
- [ ] Custom directory, file, and DNS wordlists are created.
- [ ] Wordlist contents are inspected.
- [ ] Empty lines are removed.
- [ ] Duplicate entries are removed.
- [ ] Wordlists are sorted and filtered.
- [ ] A custom wordlist is used with Gobuster.
- [ ] Scan results are saved.
- [ ] All lab questions are answered.

**Next Lab:** `05_Global_Options.md`

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>05 — Practical Labs</em><br><br>
  Select • Organize • Optimize • Enumerate
</p>

