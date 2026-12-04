

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 11 — Advanced Directory Scan

---

## Lab Information

**Lab Number:** 11  
**Category:** Advanced Directory Enumeration  
**Difficulty:** Intermediate–Advanced  
**Estimated Duration:** 60–75 Minutes  
**Tool:** Gobuster  
**Mode:** Directory Mode  
**Lab Type:** Practical Exercise

---

# Table of Contents

1. Lab Objective
2. Advanced Directory Enumeration Overview
3. Prepare the Lab Environment
4. Build an Advanced Wordlist
5. Configure Scan Parameters
6. Combine Status Code and Length Filtering
7. Combine File Extension Discovery
8. Perform Authenticated Enumeration
9. Save and Analyze Results
10. Build a Complete Assessment Command
11. Troubleshooting
12. Lab Tasks
13. Completion Criteria

---

# 1. Lab Objective

The objective of this lab is to combine the Directory Mode techniques covered in previous exercises.

By the end of this lab, you should be able to:

- Prepare a structured directory enumeration assessment.
- Select an appropriate wordlist.
- Configure threads and timeout values.
- Discover directories and files with extensions.
- Apply status code filtering.
- Apply response length filtering.
- Configure authentication where required.
- Save and compare scan results.
- Explain the reasoning behind your command configuration.

This lab focuses on combining techniques rather than introducing a large number of new options.

---

# 2. Advanced Directory Enumeration Overview

A basic directory scan uses a target URL and a wordlist.

An advanced scan may also require:

- Multiple file extensions.
- Authentication information.
- Custom HTTP headers.
- Response filtering.
- Output management.
- Appropriate concurrency.
- Manual verification.

## 2.1 Assessment Workflow

```text
+-------------------------+
| Identify Authorized     |
| Target                  |
+------------+------------+
             |
             v
+-------------------------+
| Inspect Target          |
+------------+------------+
             |
             v
+-------------------------+
| Select Wordlist         |
+------------+------------+
             |
             v
+-------------------------+
| Configure Scan          |
+------------+------------+
             |
             v
+-------------------------+
| Execute Enumeration     |
+------------+------------+
             |
             v
+-------------------------+
| Analyze Responses       |
+------------+------------+
             |
             v
+-------------------------+
| Verify Findings         |
+------------+------------+
             |
             v
+-------------------------+
| Document Results        |
+-------------------------+
```

## 2.2 Important Principle

An advanced command is not necessarily a better command.

Every option should have a clear purpose.

For example:

- Use `-x` when file extension discovery is relevant.
- Use `-s` when you need a specific set of response codes.
- Use `--exclude-length` when a measured response pattern justifies it.
- Use authentication options only when authorized credentials are available.

Do not add filters simply to make the output shorter.

---

# 3. Prepare the Lab Environment

Use the local lab environment created in previous exercises.

Check the target:

```bash
curl -I http://127.0.0.1:8000
```

Check Gobuster:

```bash
gobuster version
```

Inspect Directory Mode:

```bash
gobuster dir --help
```

Confirm that your wordlist exists:

```bash
ls -lh ~/Gobuster-Lab/Wordlists/custom/academy-custom.txt
```

Create a results directory:

```bash
mkdir -p ~/Gobuster-Lab/Results/advanced
```

The results directory will contain the output from this exercise.

---

# 4. Build an Advanced Wordlist

An advanced scan requires a wordlist that matches the assessment objective.

Create:

```text
academy-advanced.txt
```

Add:

```text
admin
administrator
dashboard
backup
backups
config
configuration
uploads
images
assets
api
api-docs
docs
login
logout
register
profile
users
settings
reports
database
logs
robots.txt
sitemap.xml
```

Save the file under:

```text
~/Gobuster-Lab/Wordlists/custom/academy-advanced.txt
```

Inspect the wordlist:

```bash
cat ~/Gobuster-Lab/Wordlists/custom/academy-advanced.txt
```

Count its entries:

```bash
wc -l ~/Gobuster-Lab/Wordlists/custom/academy-advanced.txt
```

Remove duplicate entries if necessary.

```bash
sort -u \
  ~/Gobuster-Lab/Wordlists/custom/academy-advanced.txt \
  -o ~/Gobuster-Lab/Wordlists/custom/academy-advanced.txt
```

## 4.1 Wordlist Selection Considerations

Before selecting a wordlist, consider:

| Factor | Question |
|---|---|
| Target type | Is it a website, API, or application? |
| Application technology | Are there known file naming conventions? |
| Scope | Which paths are relevant to the assessment? |
| Size | Is the wordlist unnecessarily large? |
| Quality | Does it contain duplicates or irrelevant entries? |

A smaller, relevant wordlist can be more useful than a large, unfocused one.

---

# 5. Configure Scan Parameters

Before executing the advanced scan, select appropriate configuration values.

## 5.1 Thread Configuration

Example:

```bash
-t 10
```

This configures 10 concurrent threads in versions supporting this option.

Use conservative values when working with systems that have limited capacity.

## 5.2 Timeout Configuration

Example:

```bash
--timeout 10s
```

This configures the request timeout.

The value should reflect the target's response behavior and the assessment requirements.

## 5.3 Output Configuration

Example:

```bash
-o ~/Gobuster-Lab/Results/advanced/directory-scan.txt
```

This saves the scan output.

## 5.4 Configuration Summary

| Option | Example | Purpose |
|---|---|---|
| `-t` | `10` | Concurrent threads |
| `--timeout` | `10s` | Request timeout |
| `-o` | File path | Save output |
| `-x` | `php,txt` | Test file extensions |
| `-s` | `200,301,302` | Include selected status codes |
| `--exclude-length` | `1240` | Exclude a measured response length |

Verify each option against your installed version before executing the command.

---

# 6. Combine Status Code and Length Filtering

Filtering should be based on observed target behavior.

## 6.1 Inspect Baseline Responses

First, execute a scan without custom filters:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-advanced.txt \
  -o ~/Gobuster-Lab/Results/advanced/baseline.txt
```

Record:

- Response codes.
- Response lengths.
- Number of findings.
- Unexpected response patterns.

## 6.2 Apply Status Code Filtering

If the assessment requires only successful responses, use an allowlist.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-advanced.txt \
  -s 200
```

This focuses the output on responses with status code `200`.

## 6.3 Apply Response Length Filtering

Only use a length filter after investigating the baseline.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-advanced.txt \
  --exclude-length 1240
```

Replace `1240` with a response length observed in your own environment.

## 6.4 Important Filtering Rule

Do not assume that status code filtering and response length filtering are interchangeable.

They answer different questions:

- Status code filtering focuses on HTTP response categories.
- Response length filtering focuses on response body size.

A legitimate endpoint may share a status code or response length with unrelated resources.

Always verify interesting findings manually.

---

# 7. Combine File Extension Discovery

Directory Mode can test additional file extensions using `-x` in commonly used Gobuster v3 releases.

## 7.1 Select Extensions

For this exercise, use:

```text
php,txt,html,bak
```

These are example extensions for a local training environment.

## 7.2 Execute Extension Discovery

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-advanced.txt \
  -x php,txt,html,bak
```

Observe which paths are returned.

## 7.3 Combine Extensions with Output Management

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-advanced.txt \
  -x php,txt,html \
  -t 10 \
  --timeout 10s \
  -o ~/Gobuster-Lab/Results/advanced/extension-scan.txt
```

## 7.4 Analyze the Results

Ask yourself:

1. Which extensions generated findings?
2. Were the findings accessible?
3. Did any response redirect to another path?
4. Did different extensions produce identical responses?
5. Which findings require manual verification?

Do not assume that a discovered backup-looking filename contains sensitive information. Inspect only within the authorized lab.

---

# 8. Perform Authenticated Enumeration

Some applications require authentication before revealing their resources.

Use the local authentication application from Lab 10 if it is still available.

## 8.1 Basic Authentication

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-advanced.txt \
  -U academy \
  -P lab-password
```

## 8.2 Cookie Authentication

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-advanced.txt \
  -c "academy_session=valid-lab-session"
```

## 8.3 Custom Header Authentication

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-advanced.txt \
  -H "X-Academy-Token: valid-lab-token"
```

These are separate authentication examples.

Do not combine authentication mechanisms unless the application explicitly requires them.

## 8.4 Authentication Verification

Before starting a scan, verify the authentication mechanism with `curl`.

For Basic Authentication:

```bash
curl -i -u academy:lab-password \
  http://127.0.0.1:8000/basic-area
```

For cookie authentication:

```bash
curl -i \
  -H "Cookie: academy_session=valid-lab-session" \
  http://127.0.0.1:8000/cookie-area
```

For custom headers:

```bash
curl -i \
  -H "X-Academy-Token: valid-lab-token" \
  http://127.0.0.1:8000/header-area
```

Do not continue with a complex scan until you know that the authentication data works.

---

# 9. Save and Analyze Results

A professional assessment should preserve its results.

## 9.1 Organize Output Files

Use the following structure:

```text
Gobuster-Lab/
└── Results/
    └── advanced/
        ├── baseline.txt
        ├── extension-scan.txt
        ├── authenticated-scan.txt
        └── assessment-notes.md
```

## 9.2 Inspect Saved Results

```bash
cat ~/Gobuster-Lab/Results/advanced/baseline.txt
```

Inspect the extension scan:

```bash
cat ~/Gobuster-Lab/Results/advanced/extension-scan.txt
```

## 9.3 Create Assessment Notes

Create:

```text
assessment-notes.md
```

Use this template:

```markdown
# Directory Enumeration Assessment

## Target

- URL:
- Environment:
- Authorization:

## Tool Information

- Gobuster version:
- Operating system:

## Scan Configuration

- Wordlist:
- Threads:
- Timeout:
- Extensions:
- Status code filter:
- Response length filter:
- Authentication:

## Findings

| Path | Status | Length | Verification |
|---|---|---|---|
| | | | |

## Observations

- 

## False Positive Investigation

- 

## Conclusion

- 
```

Document actual observations rather than inventing findings.

---

# 10. Build a Complete Assessment Command

Now combine the techniques into a single Directory Mode command.

## 10.1 General Advanced Scan

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-advanced.txt \
  -x php,txt,html \
  -t 10 \
  --timeout 10s \
  -o ~/Gobuster-Lab/Results/advanced/final-scan.txt
```

This command combines:

- Target selection.
- Custom wordlist.
- File extension discovery.
- Thread configuration.
- Request timeout.
- Output management.

## 10.2 Advanced Scan with Status Filtering

If your assessment requires only HTTP `200` responses:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-advanced.txt \
  -x php,txt,html \
  -s 200 \
  -t 10 \
  --timeout 10s \
  -o ~/Gobuster-Lab/Results/advanced/status-filtered.txt
```

## 10.3 Authentication Variant

For an application using Basic Authentication:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-advanced.txt \
  -U academy \
  -P lab-password \
  -t 10 \
  --timeout 10s \
  -o ~/Gobuster-Lab/Results/advanced/authenticated-scan.txt
```

These are separate command configurations. Choose the one that matches the target.

## 10.4 Explain Your Command

You should be able to explain every option without looking at the documentation.

| Option | Your Explanation |
|---|---|
| `dir` | |
| `-u` | |
| `-w` | |
| `-x` | |
| `-s` | |
| `-t` | |
| `--timeout` | |
| `-o` | |
| `-U` | |
| `-P` | |

If you cannot explain an option, revisit the relevant earlier lab.

---

# 11. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| No results | Incorrect target or wordlist | Verify connectivity and file path |
| Too many results | Generic responses | Investigate status codes and response lengths |
| Useful results missing | Overly restrictive filters | Repeat baseline scan |
| Authentication fails | Invalid credentials or header | Verify with curl |
| Extension scan is slow | Too many extensions | Select relevant extensions |
| Unknown option | Version-specific syntax | Inspect local help |
| Output file missing | Incorrect path | Create the parent directory |
| Timeout errors | Slow or unavailable target | Verify connectivity and adjust timeout |
| Inconsistent results | Dynamic responses | Repeat and compare requests |

Useful diagnostic commands:

```bash
gobuster version
gobuster dir --help
```

```bash
curl -I http://127.0.0.1:8000
```

```bash
ls -lah ~/Gobuster-Lab/Results/advanced
```

---

# 12. Lab Tasks

Complete these tasks independently.

## Task 1 — Advanced Wordlist

Create `academy-advanced.txt`.

Include at least 20 relevant paths.

Explain why you selected those entries.

## Task 2 — Baseline Scan

Run a scan without custom response filters.

Record:

- Number of results.
- Status codes.
- Response lengths.
- Interesting paths.

## Task 3 — Extension Discovery

Test at least three file extensions.

Explain which extensions produced useful results.

## Task 4 — Status Code Filtering

Run a separate scan with:

```bash
-s 200
```

Compare it with your baseline scan.

## Task 5 — Response Length Filtering

Identify a repeated response length.

Investigate its response body before using:

```bash
--exclude-length LENGTH
```

Explain whether the filter improved the output.

## Task 6 — Authenticated Enumeration

Choose one authentication method from Lab 10.

Verify it with `curl`, then configure Gobuster.

Explain how the results differ from an unauthenticated scan.

## Task 7 — Result Documentation

Create `assessment-notes.md`.

Document your configuration, findings, verification, and conclusions.

## Task 8 — Independent Command Design

Write your own advanced Gobuster command.

Requirements:

- Use the local lab target.
- Use a custom wordlist.
- Include at least two additional configuration options.
- Save the results to a file.
- Explain every option.

Do not copy the example command directly.

## Task 9 — Knowledge Questions

Answer:

1. What makes an enumeration command advanced?
2. Why should a baseline scan be performed before filtering?
3. What is the difference between status code and response length filtering?
4. When should file extensions be included?
5. Why should authentication be verified before scanning?
6. Why should results be saved?
7. How can excessive filtering hide useful findings?
8. Why is manual verification necessary?
9. How do you decide whether a wordlist is appropriate?
10. What makes an assessment report useful?

---

# 13. Completion Criteria

The lab is complete when:

- [ ] Advanced wordlist is created.
- [ ] Baseline scan is completed.
- [ ] Thread and timeout settings are configured.
- [ ] File extension discovery is tested.
- [ ] Status code filtering is tested.
- [ ] Response length filtering is investigated.
- [ ] Authenticated enumeration is performed.
- [ ] Results are saved and reviewed.
- [ ] Assessment notes are created.
- [ ] An independent advanced command is designed.
- [ ] All knowledge questions are answered.

**Section Completed:** Part 02 — Directory Enumeration

**Next Section:** `Part_03_DNS_and_VHost/12_DNS_Subdomain_Discovery.md`

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>05 — Practical Labs</em><br><br>
  Combine • Enumerate • Analyze • Report
</p>

