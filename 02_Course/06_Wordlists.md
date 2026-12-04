# Gobuster Master Academy

# Course 06

# Wordlists

---

## Course Information

**Course Number:** 06

**Difficulty:** Beginner to Intermediate

**Estimated Reading Time:** 50–60 Minutes

**Prerequisites:** Courses 01–05

**Tool:** Gobuster

**Category:** Wordlist Management and Enumeration Strategy

---

# Table of Contents

1. Introduction to Wordlists
2. What Is a Wordlist?
3. How Gobuster Uses Wordlists
4. Wordlist Structure
5. Wordlist Categories
6. SecLists
7. Common Directory and File Wordlists
8. DNS Wordlists
9. Technology-Specific Wordlists
10. Selecting the Right Wordlist
11. Creating Custom Wordlists
12. Cleaning and Preparing Wordlists
13. Measuring Wordlist Quality
14. Large Wordlists and Performance
15. Using Wordlists with Gobuster
16. Common Wordlist Mistakes
17. Practical Exercises
18. Summary

---

# 1. Introduction to Wordlists

Wordlists are one of the most important components of enumeration.

Gobuster uses wordlists to generate candidate names and test them against an authorized target.

For example, imagine a web application with these paths:

```text
/admin
/login
/dashboard
/api
/uploads
```

These paths may not be directly linked from the homepage.

A directory enumeration tool can test candidate names from a wordlist to identify accessible resources.

The quality of your results depends heavily on the quality of your wordlist.

A large wordlist is not automatically a good wordlist. A carefully selected list can produce more useful findings with fewer requests.

## Learning Objectives

After completing this lesson, you should be able to:

- Explain what wordlists are.
- Understand how Gobuster processes candidate values.
- Identify common wordlist categories.
- Navigate the SecLists collection.
- Select appropriate directory and DNS wordlists.
- Create custom wordlists.
- Clean and prepare wordlist files.
- Understand the relationship between wordlist size and performance.
- Use wordlists effectively in Gobuster.

---

# 2. What Is a Wordlist?

A wordlist is a text file containing candidate values.

Each line normally represents one candidate.

Example:

```text
admin
login
dashboard
backup
uploads
api
```

Gobuster reads these entries and uses them according to the selected enumeration mode.

For example, in directory mode:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt
```

Gobuster can construct requests such as:

```text
http://127.0.0.1:8080/admin
http://127.0.0.1:8080/login
http://127.0.0.1:8080/dashboard
http://127.0.0.1:8080/backup
```

The actual response determines whether a candidate is reported.

## Why Are Wordlists Important?

Without a candidate list, Gobuster has no names to test.

Wordlists provide the input used during enumeration.

Their quality affects:

- Discovery coverage.
- Number of requests.
- Enumeration duration.
- Network traffic.
- Probability of finding relevant resources.

---

# 3. How Gobuster Uses Wordlists

Gobuster processes wordlist entries through its enumeration workflow.

A simplified process looks like this:

```text
Wordlist File
      |
      v
Read Candidate
      |
      v
Prepare Request
      |
      v
Send Request
      |
      v
Receive Response
      |
      v
Analyze Response
      |
      v
Display or Save Result
```

## Example

Consider this wordlist:

```text
admin
api
backup
config
```

And this command:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt
```

Gobuster tests the candidate paths against the target.

Conceptually, it checks:

| Candidate | Requested Path |
|---|---|
| admin | `/admin` |
| api | `/api` |
| backup | `/backup` |
| config | `/config` |

The server may return different HTTP status codes depending on the resource.

A candidate does not automatically represent a valid directory simply because it appears in the wordlist.

The server response must be interpreted.

---

# 4. Wordlist Structure

Most wordlists are plain-text files.

A basic example:

```text
admin
administrator
login
logout
dashboard
```

## 4.1 One Candidate Per Line

The usual structure is:

```text
candidate1
candidate2
candidate3
```

Gobuster reads the entries as candidate values.

## 4.2 File Encoding

Wordlists should use a compatible text encoding.

UTF-8 is a common choice.

Be careful with files containing:

- Unexpected byte-order marks.
- Invalid characters.
- Unusual line endings.
- Binary content.

These can cause unexpected candidate values or processing problems.

## 4.3 Duplicate Entries

Consider:

```text
admin
login
admin
dashboard
login
```

The list contains duplicate candidates.

Duplicates can result in unnecessary repeated requests.

You can inspect and remove duplicates with standard Linux utilities:

```bash
sort -u wordlist.txt -o wordlist-clean.txt
```

This creates a sorted file with duplicate lines removed.

**Important:** Sorting changes the original order. Do not use this operation if the original order matters for a wordlist offset or another reproducible workflow.

## 4.4 Comments

Do not assume that lines beginning with `#` are ignored.

Gobuster's current upstream README documents that comments in wordlists are no longer ignored.

A line such as:

```text
# common directories
```

may therefore be processed as an entry.

Remove unwanted comment lines before using a wordlist.

---

# 5. Wordlist Categories

Different enumeration tasks require different candidate lists.

Using a directory wordlist for DNS enumeration, for example, is generally not an effective strategy.

Common categories include:

| Category | Purpose |
|---|---|
| Web Content | Directories and files |
| DNS | Subdomain discovery |
| API | API endpoint discovery |
| Technology-Specific | Framework or server-related paths |
| File Names | Common files and extensions |
| Backup Files | Backup and archive naming patterns |
| Custom | Organization-specific candidate names |

## 5.1 Directory Wordlists

These contain common directory names:

```text
admin
assets
backup
config
dashboard
images
uploads
```

They are useful for directory enumeration.

## 5.2 File Wordlists

These contain common file names:

```text
index
login
config
backup
robots
sitemap
```

Gobuster directory mode can also combine a base candidate with extensions.

For example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w files.txt \
  -x php,txt,html
```

The extension option is covered in the directory mode lessons.

## 5.3 DNS Wordlists

DNS wordlists contain possible subdomain labels:

```text
admin
api
dev
mail
staging
test
vpn
```

For example:

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt
```

Gobuster uses the candidate labels to construct DNS names.

## 5.4 API Wordlists

API-focused lists may contain names such as:

```text
api
api-v1
api-v2
users
accounts
auth
health
status
```

These can be useful when assessing an API application.

## 5.5 Technology-Specific Wordlists

Some applications expose paths associated with their underlying technology.

Examples include:

- PHP-related files.
- ASP.NET application paths.
- Java application resources.
- Common CMS paths.
- Framework-specific endpoints.

Technology-specific lists should only be used when there is a reasonable basis for selecting them.

---

# 6. SecLists

<text></text>

**SecLists** is a widely used collection of security testing wordlists.

Official repository:

https://github.com/danielmiessler/SecLists

It contains collections for different security testing tasks.

## 6.1 Why Use SecLists?

SecLists provides organized collections for:

- Web content discovery.
- DNS enumeration.
- Usernames.
- Passwords.
- Fuzzing.
- File extensions.
- Other security testing scenarios.

For this academy, the most relevant directories are:

```text
Discovery/
```

and its subdirectories.

## 6.2 Installing SecLists on Kali Linux

On Kali Linux, you can install the package using:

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

## 6.3 Cloning the Repository

Alternatively, clone the official repository:

```bash
git clone --depth 1 \
  https://github.com/danielmiessler/SecLists.git
```

This creates a local `SecLists` directory.

You can inspect its structure:

```bash
find SecLists/Discovery -maxdepth 2 -type d
```

## 6.4 Important SecLists Directories

```text
SecLists/
└── Discovery/
    ├── DNS/
    ├── Web-Content/
    ├── Web-Content/
    └── ...
```

The directory structure may evolve as the repository changes.

Inspect your installed collection rather than assuming every version has exactly the same files.

---

# 7. Common Directory and File Wordlists

Directory and file enumeration is one of Gobuster's primary use cases.

The following wordlists are commonly encountered in security testing environments.

## 7.1 Dirb Wordlists

Common Kali location:

```text
/usr/share/wordlists/dirb/
```

Example files:

```text
common.txt
big.txt
small.txt
```

Use a common list for an initial, limited discovery pass:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w /usr/share/wordlists/dirb/common.txt
```

## 7.2 DirBuster Wordlists

Common location:

```text
/usr/share/wordlists/dirbuster/
```

Example:

```text
directory-list-2.3-small.txt
directory-list-2.3-medium.txt
```

These lists contain directory and file naming candidates.

## 7.3 SecLists Web Content

Common location:

```text
/usr/share/seclists/Discovery/Web-Content/
```

Examples include:

```text
common.txt
directory-list-2.3-small.txt
directory-list-2.3-medium.txt
directory-list-2.3-big.txt
raft-large-directories.txt
raft-large-files.txt
```

The exact contents and names depend on the installed SecLists version.

## 7.4 Example Command

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w /usr/share/seclists/Discovery/Web-Content/common.txt
```

Always verify the selected path exists before starting enumeration.

---

# 8. DNS Wordlists

DNS enumeration requires candidate subdomain names.

For example, consider:

```text
example.com
```

A DNS wordlist might contain:

```text
admin
api
dev
mail
staging
test
```

Gobuster can test candidate names such as:

```text
admin.example.com
api.example.com
dev.example.com
mail.example.com
staging.example.com
test.example.com
```

## 8.1 SecLists DNS Directory

Common location:

```text
/usr/share/seclists/Discovery/DNS/
```

Example files include:

```text
subdomains-top1million-5000.txt
subdomains-top1million-20000.txt
subdomains-top1million-110000.txt
namelist.txt
```

Verify the exact files available in your installation.

## 8.2 Example DNS Enumeration

Use a domain you own or have explicit permission to assess:

```bash
gobuster dns \
  -do example.com \
  -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt
```

The selected wordlist contains candidate subdomain labels.

## 8.3 Why Does Wordlist Selection Matter?

A DNS-specific wordlist is designed around subdomain naming conventions.

A directory wordlist may contain values that are less relevant to DNS discovery.

Choose a list based on the enumeration objective.

---

# 9. Technology-Specific Wordlists

Technology-specific wordlists focus on naming conventions associated with particular application platforms.

For example, an application may use:

```text
.php
.aspx
.jsp
```

These extensions can help guide the selection of file candidates.

## 9.1 PHP Applications

PHP applications may use paths such as:

```text
index.php
login.php
config.php
admin.php
```

## 9.2 ASP.NET Applications

ASP.NET applications may expose paths such as:

```text
Default.aspx
Login.aspx
Web.config
```

## 9.3 Java Applications

Java-based applications may use:

```text
login.jsp
admin.jsp
WEB-INF
```

These are examples of naming conventions, not guaranteed resources.

## 9.4 CMS Wordlists

Content management systems often use recognizable directory and file structures.

A CMS-specific wordlist can be useful when the technology has already been identified.

**Best Practice:** Do not select a technology-specific wordlist purely at random. Use information gathered during authorized reconnaissance to guide your choice.

---

# 10. Selecting the Right Wordlist

Wordlist selection is a strategic decision.

You should consider:

1. The enumeration objective.
2. The target technology.
3. The expected resource naming conventions.
4. The available time.
5. The permitted request volume.
6. The size of the candidate list.

## 10.1 Quick Discovery

For a short initial pass, use a relatively small and relevant list.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w /usr/share/wordlists/dirb/common.txt
```

## 10.2 Broader Directory Discovery

For a broader assessment:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt
```

## 10.3 DNS Discovery

For subdomain enumeration:

```bash
gobuster dns \
  -do example.com \
  -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt
```

## 10.4 Selection Reference

| Objective | Wordlist Type |
|---|---|
| Initial directory discovery | Common web content |
| Broader directory discovery | Medium directory list |
| File discovery | File-oriented list |
| DNS enumeration | Subdomain list |
| API discovery | API endpoint list |
| Technology-specific testing | Framework-specific list |
| Targeted assessment | Custom wordlist |

## Important Principle

A larger wordlist is not always better.

A list with 100,000 irrelevant candidates may be less useful than a list with 2,000 carefully selected candidates.

---

# 11. Creating Custom Wordlists

Sometimes existing wordlists do not contain the names relevant to your test environment.

In that situation, you can create your own list.

## 11.1 Create a Wordlist Manually

Create a file:

```bash
nano custom-directories.txt
```

Add candidates:

```text
admin
dashboard
api
internal
reports
uploads
```

Save the file.

## 11.2 Use the Wordlist

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w custom-directories.txt
```

## 11.3 Generate a Wordlist with Echo

```bash
echo -e "admin\napi\nlogin\ndashboard" > custom.txt
```

Inspect it:

```bash
cat custom.txt
```

## 11.4 Generate Candidates with printf

```bash
printf '%s\n' \
  admin \
  api \
  login \
  dashboard \
  uploads \
  > custom.txt
```

This method is useful in shell scripts because each supplied value is written as a separate line.

## 11.5 Build a Wordlist from Existing Files

You can combine multiple wordlists:

```bash
cat list1.txt list2.txt > combined.txt
```

Remove duplicate lines:

```bash
sort -u combined.txt -o combined-clean.txt
```

Verify the result:

```bash
wc -l combined-clean.txt
```

---

# 12. Cleaning and Preparing Wordlists

Before using a wordlist, inspect its contents.

Poorly prepared lists can waste requests and create confusing results.

## 12.1 Inspect the First Entries

```bash
head -n 20 wordlist.txt
```

## 12.2 Inspect the Last Entries

```bash
tail -n 20 wordlist.txt
```

## 12.3 Count Entries

```bash
wc -l wordlist.txt
```

This reports the number of newline characters.

For a conventional line-oriented wordlist, it is a useful quick estimate of the number of entries.

## 12.4 Remove Blank Lines

```bash
sed '/^[[:space:]]*$/d' wordlist.txt > clean.txt
```

This removes empty or whitespace-only lines.

## 12.5 Remove Comment Lines

```bash
grep -v '^[[:space:]]*#' wordlist.txt > no-comments.txt
```

This removes lines beginning with `#`, including those with leading whitespace.

## 12.6 Remove Duplicate Entries

```bash
sort -u wordlist.txt -o unique.txt
```

Remember that sorting changes the order.

## 12.7 Inspect File Type

```bash
file wordlist.txt
```

This can help identify unexpected file formats.

## 12.8 Inspect Encoding

```bash
file -i wordlist.txt
```

This provides information about the file's MIME type and character encoding.

## 12.9 Inspect Unusual Characters

```bash
cat -A wordlist.txt | head
```

This can reveal unusual line endings and hidden characters.

---

# 13. Measuring Wordlist Quality

Wordlist quality is more important than raw size.

Consider two hypothetical lists.

**Wordlist A**

```text
admin
api
login
dashboard
uploads
```

**Wordlist B**

```text
random123
unknownabc
somethingxyz
notrelevant
```

Wordlist A may be more useful for a typical web application because its entries represent common application naming conventions.

This does not mean the same list is appropriate for every target.

## 13.1 Relevance

Does the list match the target technology and enumeration objective?

## 13.2 Coverage

Does the list contain a sufficiently broad range of candidate names?

## 13.3 Duplication

Does it contain repeated entries?

## 13.4 Accuracy

Are the entries correctly formatted and free of unwanted characters?

## 13.5 Efficiency

Does the expected discovery value justify the number of requests?

## Quality Checklist

Before using a wordlist:

- [ ] Confirm that it matches the enumeration objective.
- [ ] Check that the file exists.
- [ ] Inspect sample entries.
- [ ] Check for blank lines.
- [ ] Check for unwanted comments.
- [ ] Check for duplicate entries.
- [ ] Confirm that the list is appropriate for the target.
- [ ] Estimate its size.

---

# 14. Large Wordlists and Performance

Large wordlists can significantly increase enumeration duration.

Imagine a wordlist containing:

```text
1,000 entries
10,000 entries
100,000 entries
1,000,000 entries
```

Gobuster must process the candidate entries.

The total duration depends on more than the number of entries.

Factors include:

- Thread count.
- Request delay.
- Network latency.
- Server response time.
- Connection failures.
- Target-side rate limits.
- HTTP timeouts.

## 14.1 Estimate Request Volume

Suppose a wordlist contains 10,000 entries.

If every entry generates one request, the approximate request count is:

```text
10,000 requests
```

If the workflow also tests multiple extensions, the number of requests may increase.

For example, three extensions can produce additional candidate combinations.

The exact number depends on the selected mode and options.

## 14.2 Why Not Always Use the Biggest Wordlist?

A very large list can:

- Take significantly longer to process.
- Generate unnecessary traffic.
- Increase the chance of hitting rate limits.
- Make result analysis more difficult.
- Consume additional resources.

## 14.3 Recommended Strategy

Use a staged approach:

```text
Small Relevant Wordlist
          |
          v
Review Results
          |
          v
Identify Technology
          |
          v
Select Specialized Wordlist
          |
          v
Broader Authorized Enumeration
```

This approach helps avoid unnecessary requests.

---

# 15. Using Wordlists with Gobuster

Let's combine what you have learned.

## Example 1 — Basic Directory Enumeration

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w custom-directories.txt
```

## Example 2 — SecLists Wordlist

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w /usr/share/seclists/Discovery/Web-Content/common.txt
```

## Example 3 — Custom DNS Wordlist

```bash
gobuster dns \
  -do example.com \
  -w custom-subdomains.txt
```

Only use a domain that you own or are authorized to assess.

## Example 4 — Wordlist from Standard Input

Gobuster can receive candidates through a Linux pipe.

```bash
printf '%s\n' admin api login dashboard |
  gobuster dir \
  -u http://127.0.0.1:8080 \
  -w -
```

The `-w -` argument tells Gobuster to read candidates from standard input.

## Example 5 — Combine Wordlists

```bash
cat common.txt custom.txt > combined.txt
```

Remove duplicates:

```bash
sort -u combined.txt -o combined.txt
```

Then run:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w combined.txt
```

## Example 6 — Inspect Before Enumeration

```bash
wc -l combined.txt
head -n 10 combined.txt
file combined.txt
```

This helps you understand what you are about to process.

---

# 16. Common Wordlist Mistakes

## Mistake 1 — Using the Wrong Wordlist

Using a DNS wordlist for directory enumeration may produce poor results.

**Solution:** Match the wordlist category to the enumeration objective.

## Mistake 2 — Using an Extremely Large List Immediately

Large lists can generate unnecessary traffic.

**Solution:** Begin with a relevant smaller list and expand when justified.

## Mistake 3 — Incorrect File Path

Incorrect:

```bash
gobuster dir -u http://127.0.0.1:8080 -w missing.txt
```

**Solution:** Verify the path:

```bash
ls -l missing.txt
```

## Mistake 4 — Ignoring Duplicate Entries

Duplicates can produce repeated requests.

**Solution:**

```bash
sort -u wordlist.txt -o clean.txt
```

## Mistake 5 — Ignoring Encoding Problems

Unexpected characters can affect candidate values.

**Solution:** Inspect the file:

```bash
file -i wordlist.txt
```

## Mistake 6 — Assuming Comments Are Ignored

Gobuster's current documentation notes that lines beginning with `#` are no longer automatically ignored.

**Solution:** Remove unwanted comment lines before execution.

## Mistake 7 — Modifying a Wordlist While Resuming

Changing the order or contents of a wordlist can make a previously recorded offset unreliable.

**Solution:** Preserve the exact wordlist version when using offsets.

## Mistake 8 — Downloading Wordlists from Untrusted Sources

Unknown archives and scripts can introduce security risks.

**Solution:** Prefer established repositories and trusted operating-system package managers.

---

# 17. Practical Exercises

Perform these exercises using a local application or an explicitly authorized testing environment.

## Exercise 1 — Identify Wordlist Categories

Classify the following wordlists:

1. A list containing `admin`, `login`, `uploads`, and `dashboard`.
2. A list containing `dev`, `staging`, `mail`, and `api`.
3. A list containing `index.php`, `login.php`, and `config.php`.
4. A list containing API endpoint names.

Explain which Gobuster mode or workflow each list supports.

## Exercise 2 — Create a Custom Wordlist

Create a file named:

```text
my-wordlist.txt
```

Add at least ten candidate values.

Display its contents:

```bash
cat my-wordlist.txt
```

## Exercise 3 — Inspect a Wordlist

Run:

```bash
wc -l my-wordlist.txt
head -n 5 my-wordlist.txt
tail -n 5 my-wordlist.txt
file my-wordlist.txt
```

Explain what each command tells you.

## Exercise 4 — Remove Duplicates

Create a wordlist with repeated entries.

Then use:

```bash
sort -u duplicate-list.txt -o clean-list.txt
```

Compare both files.

What changed?

## Exercise 5 — Prepare a Wordlist

Create a file containing:

- Normal candidates.
- Duplicate candidates.
- Blank lines.
- Comment lines.

Clean it using:

```bash
sed '/^[[:space:]]*$/d' input.txt |
  grep -v '^[[:space:]]*#' |
  sort -u > prepared.txt
```

Inspect the final result.

## Exercise 6 — Use SecLists

If SecLists is installed, locate:

```text
Discovery/Web-Content/
Discovery/DNS/
```

Identify one suitable wordlist from each directory.

Explain the difference between them.

## Exercise 7 — Build a Gobuster Command

Construct a directory enumeration command that:

- Uses your custom wordlist.
- Targets your local lab.
- Uses five threads.
- Saves results to `results.txt`.

## Exercise 8 — Wordlist Strategy

You have two possible wordlists:

- List A: 2,000 relevant candidates.
- List B: 100,000 unrelated candidates.

Which would you choose for an initial enumeration and why?

Explain why the largest wordlist is not necessarily the best choice.

---

# 18. Summary

Wordlists provide the candidate values used during Gobuster enumeration.

Different tasks require different wordlist categories.

SecLists is a widely used collection containing web content, DNS, and other security testing lists.

You can also create custom wordlists using basic Linux commands.

Before using a list, inspect its contents, remove unwanted entries, check duplicates, and verify that it matches your objective.

Most importantly, choose wordlists based on relevance rather than size.

---

# Final Key Takeaways

✓ A wordlist is a collection of candidate values.

✓ Gobuster processes wordlist entries according to the selected mode.

✓ Directory and DNS enumeration require different candidate lists.

✓ SecLists provides a large collection of security testing wordlists.

✓ Technology-specific wordlists can improve relevance.

✓ Custom wordlists can be created with standard shell commands.

✓ Duplicate and unwanted entries can waste requests.

✓ Wordlist encoding and formatting matter.

✓ Large wordlists can increase execution time and request volume.

✓ A smaller, relevant wordlist can be more effective than a large, unrelated one.

✓ Preserve wordlist contents and ordering when using wordlist offsets.

✓ Always use wordlists responsibly against authorized targets.

---

# What's Next?

In the next lesson, you will learn:

- How Gobuster handles concurrent workers.
- What threads mean.
- How worker concurrency affects enumeration.
- The relationship between threads and request volume.
- Resource consumption.
- Server-side rate limiting.
- Practical concurrency configurations.
- How to select an appropriate thread count.

**Next Lesson:** `07_Threads_and_Concurrency.md`

---

## References

- [Official Gobuster Repository](https://github.com/OJ/gobuster)
- [Gobuster Wordlist Documentation](https://github.com/OJ/gobuster/blob/master/README.md)
- [SecLists Official Repository](https://github.com/danielmiessler/SecLists)
- [SecLists Web Content Wordlists](https://github.com/danielmiessler/SecLists/tree/master/Discovery/Web-Content)
- [SecLists DNS Wordlists](https://github.com/danielmiessler/SecLists/tree/master/Discovery/DNS)
- [FuzzDB Repository](https://github.com/fuzzdb-project/fuzzdb)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Improve
</p>