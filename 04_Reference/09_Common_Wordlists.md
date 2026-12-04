

# Gobuster Master Academy

# 04 — Reference

# Reference 09 — Common Wordlists

---

## Reference Information

**Reference Number:** 09

**Category:** Wordlist Selection and Management  
**Difficulty:** Beginner–Intermediate  
**Estimated Reading Time:** 20–25 minutes  
**Tool:** Gobuster  
**Modes:** Directory, DNS, VHost, Fuzz, S3, GCS  
**Reference Type:** Technical Reference

---

# Table of Contents

1. Introduction to Wordlists
2. How Wordlists Work
3. Directory and File Discovery Wordlists
4. DNS Wordlists
5. Virtual Host Wordlists
6. Fuzzing Wordlists
7. Cloud Storage Wordlists
8. Common Wordlist Sources
9. Installing and Managing Wordlists
10. Selecting the Right Wordlist
11. Creating Custom Wordlists
12. Wordlist Optimization
13. Common Mistakes
14. Practical Command Examples
15. Quick Reference Table
16. References

---

# 1. Introduction to Wordlists

A wordlist is a text file containing candidate values that a security testing tool uses during enumeration or fuzzing.

Gobuster reads these entries and uses them to generate requests or perform lookups against a target.

For example, a directory wordlist might contain:

```text
admin
backup
dashboard
config
uploads
api
```

Gobuster can use these entries to test paths such as:

```text
https://example.com/admin
https://example.com/backup
https://example.com/dashboard
https://example.com/config
https://example.com/uploads
https://example.com/api
```

The quality and relevance of a wordlist directly influence enumeration results.

## 1.1 Why Wordlists Matter

A suitable wordlist helps:

- Discover directories and files.
- Identify possible DNS subdomains.
- Investigate virtual hosts.
- Test application parameters.
- Discover cloud storage bucket names.
- Reduce unnecessary requests.
- Improve enumeration efficiency.

A larger wordlist is not automatically better.

A small, relevant wordlist can be more effective than a massive collection of unrelated entries.

---

# 2. How Wordlists Work

Gobuster processes a wordlist entry by entry.

Consider this file:

```text
admin
login
api
backup
```

A basic Directory Mode command:

```bash
gobuster dir -u https://example.com -w wordlist.txt
```

Conceptually, Gobuster tests:

```text
https://example.com/admin
https://example.com/login
https://example.com/api
https://example.com/backup
```

## 2.1 One Entry per Line

A typical wordlist uses one candidate per line.

Example:

```text
admin
administrator
dashboard
uploads
```

## 2.2 Wordlist Size

Wordlist size is commonly measured by the number of entries or lines.

For example:

```bash
wc -l wordlist.txt
```

Possible output:

```text
5000 wordlist.txt
```

This indicates that the file contains 5,000 newline-delimited entries.

## 2.3 Wordlist Format

Gobuster generally expects a readable text wordlist.

Check a file before using it:

```bash
file wordlist.txt
```

Inspect the first entries:

```bash
head wordlist.txt
```

Inspect the last entries:

```bash
tail wordlist.txt
```

## 2.4 Duplicate Entries

Duplicate entries can cause unnecessary repeated requests.

Count unique lines:

```bash
sort -u wordlist.txt | wc -l
```

Create a deduplicated version:

```bash
sort -u wordlist.txt -o wordlist-clean.txt
```

Preserve the original file if entry order matters.

---

# 3. Directory and File Discovery Wordlists

Directory and file wordlists are primarily used with Gobuster Directory Mode.

They contain candidate paths, filenames, and application resources.

## 3.1 Common Directory Entries

Example:

```text
admin
api
assets
backup
config
dashboard
images
login
uploads
```

These entries can help discover common application paths.

## 3.2 Common File Entries

Example:

```text
index
login
config
backup
database
robots
sitemap
```

File extensions can be added with Gobuster's extension option.

Example:

```bash
gobuster dir -u https://example.com \
  -w wordlist.txt \
  -x php,html,txt
```

This allows Gobuster to test candidate names with the configured extensions.

## 3.3 Common Directory Wordlists

| Wordlist | General Purpose |
|---|---|
| `common.txt` | Small, common path collection |
| `big.txt` | Broader directory and file discovery |
| `directory-list-2.3-small.txt` | Smaller DirBuster collection |
| `directory-list-2.3-medium.txt` | Medium-sized DirBuster collection |
| `directory-list-2.3-big.txt` | Large DirBuster collection |
| `raft-small-directories.txt` | Small RAFT directory collection |
| `raft-medium-directories.txt` | Medium RAFT directory collection |
| `raft-large-directories.txt` | Large RAFT directory collection |
| `raft-medium-files.txt` | Medium RAFT file collection |

**Important:** File names, locations, contents, and sizes can change between repository versions. Verify the actual files in your installed collection.

## 3.4 Choosing a Directory Wordlist

A practical starting strategy:

1. Begin with a small list.
2. Analyze the results.
3. Use a medium list if additional coverage is needed.
4. Use a larger list when the assessment scope justifies it.
5. Add technology-specific extensions when supported by evidence.

---

# 4. DNS Wordlists

DNS wordlists contain candidate subdomain names.

They are used with Gobuster DNS Mode.

Example entries:

```text
www
mail
admin
api
dev
staging
test
vpn
```

Gobuster combines these entries with the target domain.

Example:

```bash
gobuster dns -do example.com -w subdomains.txt
```

Conceptual candidates:

```text
www.example.com
mail.example.com
admin.example.com
api.example.com
dev.example.com
staging.example.com
```

## 4.1 Common DNS Wordlists

| Wordlist | General Purpose |
|---|---|
| `subdomains-top1million-5000.txt` | Smaller subdomain collection |
| `subdomains-top1million-110000.txt` | Larger subdomain collection |
| `dns-Jhaddix.txt` | DNS enumeration collection |
| `combined_subdomains.txt` | Combined DNS candidates, if present in the collection |

The exact filenames available depend on the SecLists version.

## 4.2 DNS Wordlist Selection

Choose a list based on:

- Target size.
- Assessment scope.
- Expected naming conventions.
- Available time.
- DNS request constraints.

Do not assume that every candidate resolves to a valid or accessible service.

---

# 5. Virtual Host Wordlists

Virtual host wordlists contain candidate hostnames or application names.

They are used with Gobuster VHost Mode.

Example:

```text
admin
dev
staging
internal
api
portal
```

A VHost test may use these candidates in the HTTP Host header.

Example:

```bash
gobuster vhost -u https://example.com -w vhosts.txt
```

Conceptual Host header values:

```http
Host: admin.example.com
Host: dev.example.com
Host: staging.example.com
Host: internal.example.com
```

## 5.1 DNS vs VHost Wordlists

These wordlists can contain similar entries, but the tests are different.

| Feature | DNS Mode | VHost Mode |
|---|---|---|
| Main purpose | Discover DNS names | Investigate virtual hosts |
| Main mechanism | DNS resolution | HTTP Host header |
| Input examples | `admin`, `dev` | `admin`, `dev` |
| Result | DNS-related information | HTTP response behavior |

A hostname discovered through VHost testing does not automatically prove that a corresponding public DNS record exists.

---

# 6. Fuzzing Wordlists

Fuzzing wordlists contain candidate values used to replace the `FUZZ` marker.

They can include:

- Parameter names.
- Parameter values.
- API endpoint names.
- Header values.
- Application-specific identifiers.
- Other test inputs.

Example parameter-name list:

```text
id
name
page
search
category
debug
token
```

Example value list:

```text
admin
guest
test
1
100
development
```

Example Gobuster command:

```bash
gobuster fuzz \
  -u 'https://example.com/search?FUZZ=test' \
  -w parameters.txt
```

## 6.1 Parameter Wordlists

Parameter wordlists are useful for testing candidate parameter names.

Example:

```text
id
user
username
role
sort
filter
page
limit
```

## 6.2 API Endpoint Wordlists

API endpoint lists can contain candidate routes.

Example:

```text
api
api/v1
api/v2
users
accounts
products
health
status
```

## 6.3 Technology-Specific Lists

Some collections include specialized wordlists for frameworks, servers, and application technologies.

Use these only when the target technology is supported by evidence.

---

# 7. Cloud Storage Wordlists

Cloud storage wordlists contain candidate bucket names.

They are used with Gobuster S3 and GCS modes.

Example:

```text
company
company-backup
company-assets
company-data
company-storage
```

S3 example:

```bash
gobuster s3 -w bucket-names.txt
```

GCS example:

```bash
gobuster gcs -w bucket-names.txt
```

## 7.1 Naming Patterns

Potential bucket names may follow patterns such as:

```text
<organization>
<organization>-backup
<organization>-assets
<organization>-dev
<organization>-production
```

These are naming examples, not evidence that a bucket exists.

## 7.2 Build Relevant Lists

When performing an authorized assessment, use only organization names and naming conventions that are within the approved scope.

Avoid indiscriminate enumeration of unrelated organizations.

---

# 8. Common Wordlist Sources

Several public repositories provide wordlists for security assessments.

## 8.1 SecLists

**Repository:** [SecLists](https://github.com/danielmiessler/SecLists)

SecLists is a widely used collection of security testing wordlists.

Its contents include:

- Web content discovery lists.
- DNS discovery lists.
- Usernames.
- Passwords.
- Fuzzing payloads.
- Sensitive file patterns.
- Other security testing resources.

Useful directory:

```text
SecLists/
└── Discovery/
    ├── DNS/
    └── Web-Content/
```

Useful web content location:

```text
SecLists/Discovery/Web-Content/
```

The official repository README documents the purpose of individual collections.

## 8.2 FuzzDB

**Repository:** [FuzzDB](https://github.com/fuzzdb-project/fuzzdb)

FuzzDB contains patterns and payload collections for application security testing.

It includes resources useful for:

- Application discovery.
- Input testing.
- Common paths.
- Error behavior investigation.
- Security testing patterns.

## 8.3 DirBuster Wordlists

DirBuster wordlists are commonly used for directory and file discovery.

Examples include:

```text
directory-list-2.3-small.txt
directory-list-2.3-medium.txt
directory-list-2.3-big.txt
```

These lists are also available through SecLists in its web content discovery collection.

## 8.4 Other Collections

Additional sources include:

- [Assetnote Wordlists](https://wordlists.assetnote.io/)
- [OneListForAll](https://github.com/six2dez/OneListForAll)

Evaluate the source, update history, relevance, and licensing before using or redistributing wordlists.

---

# 9. Installing and Managing Wordlists

## 9.1 Install SecLists on Kali Linux

```bash
sudo apt update
sudo apt install seclists
```

A common installation location is:

```text
/usr/share/seclists/
```

Verify the directory:

```bash
ls /usr/share/seclists/
```

## 9.2 Clone SecLists with Git

```bash
git clone --depth 1 https://github.com/danielmiessler/SecLists.git
```

This downloads the repository without its complete Git history.

## 9.3 Update an Existing Clone

Navigate to the repository:

```bash
cd SecLists
```

Pull the latest changes:

```bash
git pull
```

## 9.4 Find Wordlists

Search for a specific filename:

```bash
find /usr/share/seclists -name "common.txt"
```

Search for directory lists:

```bash
find /usr/share/seclists/Discovery/Web-Content \
  -type f
```

## 9.5 Inspect Wordlist Contents

```bash
head -n 20 wordlist.txt
```

Count entries:

```bash
wc -l wordlist.txt
```

Check file size:

```bash
du -h wordlist.txt
```

These commands help verify that the selected wordlist is available and readable.

---

# 10. Selecting the Right Wordlist

Wordlist selection should be based on the task, not simply on file size.

## 10.1 Selection by Gobuster Mode

| Gobuster Mode | Recommended Wordlist Type |
|---|---|
| Directory | Directory and file names |
| DNS | Subdomain candidates |
| VHost | Hostname candidates |
| Fuzz | Parameter names or candidate values |
| S3 | Candidate bucket names |
| GCS | Candidate bucket names |

## 10.2 Selection by Assessment Size

| Assessment Stage | Suggested Approach |
|---|---|
| Initial discovery | Small, relevant list |
| Broader enumeration | Medium-sized list |
| Deep assessment | Larger specialized list |
| Technology-specific testing | Relevant specialized list |

## 10.3 Selection by Technology

Examples:

| Technology | Possible Discovery Focus |
|---|---|
| PHP | PHP files and common application paths |
| ASP.NET | ASP.NET-related paths and extensions |
| Java | Application and deployment paths |
| Node.js | API routes and application resources |
| Python | Framework-specific paths |
| General web server | Common directories and files |

Technology-specific wordlists should be selected only when the technology is reasonably identified.

## 10.4 Selection by Target Context

Useful contextual information includes:

- Application type.
- Known framework.
- Publicly documented routes.
- Existing URL structure.
- Authorized assessment objectives.

A contextual wordlist can reduce unnecessary requests and improve the relevance of results.

---

# 11. Creating Custom Wordlists

Custom wordlists allow testers to focus on known naming patterns.

## 11.1 Create a Simple Wordlist

```bash
nano custom-wordlist.txt
```

Add entries:

```text
admin
dashboard
internal
backup
api
```

Save the file.

## 11.2 Generate a Wordlist from Known Terms

Create a file containing approved project-specific terms:

```bash
cat > project-terms.txt << 'EOF'
portal
inventory
reports
development
staging
EOF
```

Use it with Gobuster:

```bash
gobuster dir -u https://example.com \
  -w project-terms.txt
```

## 11.3 Combine Wordlists

Combine two lists:

```bash
cat list1.txt list2.txt > combined.txt
```

Remove duplicate entries:

```bash
sort -u combined.txt -o combined-clean.txt
```

## 11.4 Filter Empty Lines

```bash
sed '/^[[:space:]]*$/d' combined-clean.txt > final-wordlist.txt
```

This removes lines containing only whitespace.

## 11.5 Preserve Case When Necessary

Some web applications use case-sensitive paths.

For example:

```text
Admin
admin
ADMIN
```

These may behave differently depending on the server and application.

Do not automatically convert every wordlist to lowercase unless the testing context supports that decision.

---

# 12. Wordlist Optimization

A well-maintained wordlist can improve scan efficiency.

## 12.1 Remove Duplicates

```bash
sort -u input.txt -o output.txt
```

## 12.2 Remove Empty Lines

```bash
sed '/^[[:space:]]*$/d' input.txt > output.txt
```

## 12.3 Count Entries

```bash
wc -l input.txt
```

## 12.4 Split Large Wordlists

Split a large list into smaller files:

```bash
split -l 10000 large-wordlist.txt part-
```

This creates files containing up to 10,000 lines each.

## 12.5 Sort Entries

```bash
sort input.txt -o sorted.txt
```

Sorting is useful for organization and duplicate removal.

However, sorting changes the original order. Preserve the original file if entry ordering is important.

## 12.6 Avoid Unnecessary Combinations

Combining many unrelated lists can create:

- Duplicate entries.
- Excessive request volume.
- Longer scans.
- More difficult result analysis.

Build a list around the actual assessment objective.

---

# 13. Common Mistakes

## 13.1 Using a DNS List for Directory Enumeration

Incorrect:

```bash
gobuster dir -u https://example.com \
  -w subdomains.txt
```

This uses a list designed for a different discovery task.

Select directory and file candidates for Directory Mode.

## 13.2 Using a Directory List for DNS Enumeration

Incorrect:

```bash
gobuster dns -do example.com \
  -w directory-list.txt
```

Use a subdomain-focused wordlist instead.

## 13.3 Starting with an Extremely Large List

A massive list can produce unnecessary requests and make result analysis more difficult.

Start with a smaller relevant list.

## 13.4 Ignoring Duplicate Entries

Duplicates can waste requests and scan time.

Clean lists when appropriate.

## 13.5 Using Untrusted Wordlist Sources

Downloaded wordlists should be inspected before use.

Consider:

- Repository reputation.
- File contents.
- Update history.
- Licensing.
- Unexpected scripts or executable files.

A wordlist should be treated as data, not executed as a program.

## 13.6 Ignoring Wordlist Paths

A correct filename does not guarantee that the file exists at the specified location.

Verify the path:

```bash
ls -l /path/to/wordlist.txt
```

## 13.7 Assuming a Wordlist Guarantees Discovery

A wordlist contains candidates, not confirmed resources.

A scan with no results does not prove that the target has no additional paths or subdomains.

---

# 14. Practical Command Examples

All examples are intended for authorized testing environments.

## 14.1 Basic Directory Enumeration

```bash
gobuster dir \
  -u https://example.com \
  -w /usr/share/seclists/Discovery/Web-Content/common.txt
```

Purpose:

- Uses a common web content wordlist.
- Performs initial directory discovery.

## 14.2 Directory Enumeration with a Medium List

```bash
gobuster dir \
  -u https://example.com \
  -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt
```

Purpose:

- Uses a broader directory-focused collection.

## 14.3 File Discovery with Extensions

```bash
gobuster dir \
  -u https://example.com \
  -w /usr/share/seclists/Discovery/Web-Content/common.txt \
  -x php,html,txt
```

Purpose:

- Tests candidate paths with selected file extensions.

## 14.4 DNS Enumeration

```bash
gobuster dns \
  -do example.com \
  -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt
```

Purpose:

- Uses a subdomain-focused wordlist.

## 14.5 VHost Enumeration

```bash
gobuster vhost \
  -u https://example.com \
  -w vhosts.txt
```

Purpose:

- Tests candidate virtual host names.

## 14.6 Fuzzing Parameter Names

```bash
gobuster fuzz \
  -u 'https://example.com/search?FUZZ=test' \
  -w parameters.txt
```

Purpose:

- Tests candidate HTTP parameter names.

## 14.7 S3 Bucket Enumeration

```bash
gobuster s3 -w bucket-names.txt
```

Purpose:

- Tests candidate S3 bucket names.

## 14.8 GCS Bucket Enumeration

```bash
gobuster gcs -w bucket-names.txt
```

Purpose:

- Tests candidate Google Cloud Storage bucket names.

---

# 15. Quick Reference Table

| Wordlist Type | Main Purpose | Gobuster Mode |
|---|---|---|
| Directory list | Discover directories | `dir` |
| File list | Discover files | `dir` |
| DNS list | Discover subdomains | `dns` |
| VHost list | Investigate virtual hosts | `vhost` |
| Parameter list | Test parameter names | `fuzz` |
| Value list | Test candidate values | `fuzz` |
| Bucket list | Discover candidate S3 buckets | `s3` |
| Bucket list | Discover candidate GCS buckets | `gcs` |

## Useful Linux Commands

| Command | Purpose |
|---|---|
| `head` | Display first lines |
| `tail` | Display last lines |
| `wc -l` | Count lines |
| `sort` | Sort entries |
| `sort -u` | Sort and remove duplicates |
| `sed` | Filter or transform text |
| `split` | Divide large files |
| `find` | Search for files |
| `file` | Identify file type |
| `du -h` | Display file size |

## Recommended Sources

| Source | Main Focus |
|---|---|
| SecLists | General security wordlists |
| FuzzDB | Application testing patterns |
| DirBuster lists | Directory and file discovery |
| Assetnote | Curated security wordlists |
| OneListForAll | Combined enumeration lists |

---

# 16. References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster README — Wordlist Recommendations](https://github.com/OJ/gobuster/blob/master/README.md)
- [SecLists GitHub Repository](https://github.com/danielmiessler/SecLists)
- [SecLists — Web Content Discovery](https://github.com/danielmiessler/SecLists/tree/master/Discovery/Web-Content)
- [SecLists — DNS Discovery](https://github.com/danielmiessler/SecLists/tree/master/Discovery/DNS)
- [FuzzDB GitHub Repository](https://github.com/fuzzdb-project/fuzzdb)
- [Assetnote Wordlists](https://wordlists.assetnote.io/)
- [OneListForAll](https://github.com/six2dez/OneListForAll)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>04 — Reference</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

