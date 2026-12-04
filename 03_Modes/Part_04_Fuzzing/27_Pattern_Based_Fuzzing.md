

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 27 — Pattern-Based Fuzzing

---

## Course Information

**Course Number:** 27

**Module:** Part 04 — Fuzzing  
**Difficulty:** Intermediate–Advanced  
**Estimated Reading Time:** 40–45 minutes  
**Prerequisites:** Fuzz Mode Introduction, FUZZ Keyword, URL Fuzzing, Header Fuzzing, Body and POST Fuzzing  
**Tool:** Gobuster  
**Category:** Pattern-Based Enumeration and Fuzzing

---

# Table of Contents

1. Introduction to Pattern-Based Fuzzing
2. Understanding Gobuster Patterns
3. The `{GOBUSTER}` Placeholder
4. Pattern Files
5. Understanding the `-p` Option
6. How Pattern Expansion Works
7. Prefix Patterns
8. Suffix Patterns
9. Combined Patterns
10. Multiple Pattern Variations
11. Pattern-Based URL Fuzzing
12. Pattern-Based Header Fuzzing
13. Pattern-Based Body Fuzzing
14. Pattern-Based Cloud Enumeration
15. Request Multiplication and Performance
16. Wordlist and Pattern Design
17. Practical Examples
18. Common Mistakes
19. Troubleshooting
20. Professional Pattern-Based Workflow
21. Practical Exercises
22. Knowledge Check
23. Summary
24. Final Key Takeaways
25. What's Next?

---

# 1. Introduction to Pattern-Based Fuzzing

Traditional fuzzing replaces a placeholder with entries from a wordlist.

For example:

```text
FUZZ
```

Wordlist:

```text
admin
backup
portal
```

Generated values:

```text
admin
backup
portal
```

However, sometimes the original wordlist does not contain all the variations you need.

Imagine you have a list of application names:

```text
alpha
beta
gamma
```

You want to test variations such as:

```text
alpha-admin
alpha-backup
alpha-dev

beta-admin
beta-backup
beta-dev

gamma-admin
gamma-backup
gamma-dev
```

Manually creating all these combinations is inefficient.

Gobuster provides a pattern system that can generate variations from existing wordlist entries.

This feature uses:

- A wordlist.
- A pattern file.
- The `{GOBUSTER}` placeholder.
- The global `-p` option.

## 1.1 Learning Objectives

By the end of this lesson, you should be able to:

- Explain Gobuster's pattern system.
- Understand the `{GOBUSTER}` placeholder.
- Create pattern files.
- Use the `-p` option.
- Generate prefix and suffix variations.
- Combine multiple patterns.
- Calculate the expected number of generated candidates.
- Apply patterns to Fuzz Mode.
- Understand request multiplication.
- Design efficient pattern-based workflows.

---

# 2. Understanding Gobuster Patterns

A pattern is a template that transforms a wordlist entry into another value.

Consider this pattern:

```text
{GOBUSTER}-admin
```

If the current wordlist entry is:

```text
portal
```

Gobuster generates:

```text
portal-admin
```

The placeholder is replaced with the current wordlist entry.

## 2.1 Basic Example

Wordlist:

```text
alpha
beta
gamma
```

Pattern file:

```text
{GOBUSTER}-admin
{GOBUSTER}-backup
```

Generated candidates:

```text
alpha-admin
alpha-backup

beta-admin
beta-backup

gamma-admin
gamma-backup
```

Every pattern is applied to every wordlist entry.

## 2.2 Why Use Patterns?

Patterns are useful when:

- Naming conventions are predictable.
- Applications use environment-specific names.
- Resources have common prefixes or suffixes.
- You need to generate variations without maintaining a huge wordlist.
- Cloud resource names follow recognizable conventions.

The goal is to generate targeted candidates rather than blindly expanding every possible combination.

---

# 3. The `{GOBUSTER}` Placeholder

The `{GOBUSTER}` string is a special placeholder used by Gobuster's pattern system.

Gobuster replaces every occurrence of this placeholder with the current wordlist entry.

Example:

```text
PRE-{GOBUSTER}-POST
```

Wordlist:

```text
alpha
beta
```

Generated candidates:

```text
PRE-alpha-POST
PRE-beta-POST
```

## 3.1 Multiple Placeholder Occurrences

A pattern can contain more than one occurrence.

Example:

```text
{GOBUSTER}-{GOBUSTER}-admin
```

Wordlist:

```text
portal
```

Generated candidate:

```text
portal-portal-admin
```

Both occurrences receive the same wordlist entry.

They are not independent substitutions.

## 3.2 Placeholder Without a Pattern

A pattern file can contain:

```text
{GOBUSTER}
```

This produces the original wordlist entry without additional modifications.

This is useful when you want to include both original entries and generated variations.

---

# 4. Pattern Files

A pattern file is a plain-text file containing one pattern per line.

Example filename:

```text
patterns.txt
```

Contents:

```text
{GOBUSTER}
{GOBUSTER}-admin
{GOBUSTER}-backup
{GOBUSTER}-dev
```

Each line represents a separate transformation.

## 4.1 Creating a Pattern File

Linux:

```bash
nano patterns.txt
```

Windows PowerShell:

```powershell
notepad patterns.txt
```

Add:

```text
{GOBUSTER}
{GOBUSTER}-admin
{GOBUSTER}-backup
{GOBUSTER}-dev
```

Save the file.

## 4.2 Pattern File Structure

| Line | Pattern | Purpose |
|---|---|---|
| 1 | `{GOBUSTER}` | Original value |
| 2 | `{GOBUSTER}-admin` | Suffix |
| 3 | `{GOBUSTER}-backup` | Suffix |
| 4 | `{GOBUSTER}-dev` | Suffix |

A pattern file should contain valid, relevant templates.

Avoid unnecessary variations.

---

# 5. Understanding the `-p` Option

Gobuster uses the global `-p` option to specify a pattern file.

Basic syntax:

```bash
gobuster [mode] -w wordlist.txt -p patterns.txt
```

Example with Fuzz Mode:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w wordlist.txt \
  -p patterns.txt
```

## 5.1 Option Breakdown

| Option | Purpose |
|---|---|
| `fuzz` | Selects Fuzz Mode |
| `-u` | Specifies the target URL |
| `-w` | Specifies the original wordlist |
| `-p` | Specifies the pattern file |

The pattern option is global, meaning the pattern system can also be useful in other supported Gobuster modes.

## 5.2 Verify the Option

Check the installed version:

```bash
gobuster help
```

You can also inspect global options:

```bash
gobuster fuzz --help
```

The exact available options may differ between releases.

---

# 6. How Pattern Expansion Works

Understanding the expansion process is important.

Suppose you have:

**Wordlist:**

```text
alpha
beta
```

**Pattern file:**

```text
{GOBUSTER}
{GOBUSTER}-admin
{GOBUSTER}-backup
```

Gobuster applies each pattern to each wordlist entry.

Conceptually:

<CodeBlock language="mermaid" editable>
flowchart TD
    A["Original Wordlist"] --> B["alpha"]
    A --> C["beta"]
    D["Pattern File"] --> E["{GOBUSTER}"]
    D --> F["{GOBUSTER}-admin"]
    D --> G["{GOBUSTER}-backup"]
    B --> H["Apply Every Pattern"]
    C --> H
    E --> H
    F --> H
    G --> H
    H --> I["Generated Candidates"]
    I --> J["Send Requests"]
</CodeBlock>

## 6.1 Expansion Example

For `alpha`:

```text
alpha
alpha-admin
alpha-backup
```

For `beta`:

```text
beta
beta-admin
beta-backup
```

Total candidates:

```text
2 wordlist entries × 3 patterns = 6 candidates
```

## 6.2 Important Behavior

When a pattern file is supplied, Gobuster uses the patterns to generate candidates.

If you want the original wordlist values included, explicitly add:

```text
{GOBUSTER}
```

as a line in the pattern file.

Do not assume that original entries are automatically included alongside custom patterns.

---

# 7. Prefix Patterns

A prefix is text placed before the original wordlist entry.

Example:

```text
admin-{GOBUSTER}
dev-{GOBUSTER}
test-{GOBUSTER}
```

Wordlist:

```text
portal
api
dashboard
```

Generated candidates:

```text
admin-portal
dev-portal
test-portal

admin-api
dev-api
test-api

admin-dashboard
dev-dashboard
test-dashboard
```

## 7.1 When Are Prefixes Useful?

Prefixes may appear in:

- Application resource names.
- Environment identifiers.
- Internal service names.
- Deployment conventions.
- Cloud storage naming conventions.

## 7.2 Prefix Pattern File

```text
admin-{GOBUSTER}
dev-{GOBUSTER}
test-{GOBUSTER}
internal-{GOBUSTER}
```

---

# 8. Suffix Patterns

A suffix is text placed after the original wordlist entry.

Example:

```text
{GOBUSTER}-admin
{GOBUSTER}-dev
{GOBUSTER}-backup
```

Wordlist:

```text
portal
api
dashboard
```

Generated candidates:

```text
portal-admin
portal-dev
portal-backup

api-admin
api-dev
api-backup

dashboard-admin
dashboard-dev
dashboard-backup
```

## 8.1 When Are Suffixes Useful?

Suffixes can represent:

- Environments.
- Application roles.
- Backup resources.
- Service types.
- Deployment versions.

## 8.2 Suffix Pattern File

```text
{GOBUSTER}-admin
{GOBUSTER}-dev
{GOBUSTER}-test
{GOBUSTER}-backup
```

---

# 9. Combined Patterns

Gobuster patterns can include text both before and after the placeholder.

Example:

```text
PRE-{GOBUSTER}-POST
```

Wordlist:

```text
alpha
beta
```

Generated candidates:

```text
PRE-alpha-POST
PRE-beta-POST
```

## 9.1 More Examples

```text
internal-{GOBUSTER}-service
prod-{GOBUSTER}-api
test-{GOBUSTER}-application
```

These patterns generate structured names.

## 9.2 Naming Convention Example

Imagine a test environment uses:

```text
company-service-environment
```

Wordlist:

```text
payment
inventory
authentication
```

Pattern file:

```text
company-{GOBUSTER}-dev
company-{GOBUSTER}-staging
company-{GOBUSTER}-prod
```

Generated candidates:

```text
company-payment-dev
company-payment-staging
company-payment-prod

company-inventory-dev
company-inventory-staging
company-inventory-prod

company-authentication-dev
company-authentication-staging
company-authentication-prod
```

This is more efficient than manually maintaining every combination.

---

# 10. Multiple Pattern Variations

A pattern file can contain many lines.

Example:

```text
{GOBUSTER}
{GOBUSTER}-admin
{GOBUSTER}-backup
{GOBUSTER}-dev
{GOBUSTER}-test
admin-{GOBUSTER}
dev-{GOBUSTER}
test-{GOBUSTER}
```

With a wordlist of 100 entries:

```text
100 × 8 = 800 candidates
```

Without patterns, the original wordlist contains only 100 entries.

## 10.1 Candidate Calculation

Use:

\[
C = W \times P
\]

Where:

- \(C\) = Generated candidates.
- \(W\) = Number of wordlist entries.
- \(P\) = Number of pattern lines.

Example:

\[
C = 250 \times 12 = 3000
\]

The theoretical candidate count is 3,000.

Actual HTTP request counts can differ if errors, retries, or other execution behavior affect the run.

## 10.2 Pattern Count Matters

A large pattern file can multiply the number of requests significantly.

Start with a small, targeted pattern file.

---

# 11. Pattern-Based URL Fuzzing

Patterns can be combined with Gobuster Fuzz Mode.

Example URL:

```text
http://127.0.0.1:8080/FUZZ
```

Wordlist:

```text
portal
api
dashboard
```

Pattern file:

```text
{GOBUSTER}
{GOBUSTER}-admin
{GOBUSTER}-backup
```

Command:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w applications.txt \
  -p patterns.txt
```

Conceptual generated paths:

```text
/portal
/portal-admin
/portal-backup

/api
/api-admin
/api-backup

/dashboard
/dashboard-admin
/dashboard-backup
```

## 11.1 URL Query Parameter Example

Target:

```text
http://127.0.0.1:8080/search?q=FUZZ
```

Command:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/search?q=FUZZ" \
  -w search-terms.txt \
  -p patterns.txt
```

The pattern system generates the candidate values that replace `FUZZ`.

---

# 12. Pattern-Based Header Fuzzing

Patterns can also generate variations used in header fuzzing.

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
  -H "X-Environment: FUZZ" \
  -w environments.txt \
  -p patterns.txt
```

Pattern file:

```text
{GOBUSTER}
{GOBUSTER}-internal
{GOBUSTER}-test
```

Wordlist:

```text
dev
prod
stage
```

Conceptual generated values:

```text
dev
dev-internal
dev-test

prod
prod-internal
prod-test

stage
stage-internal
stage-test
```

The generated value is substituted into the configured header.

---

# 13. Pattern-Based Body Fuzzing

Patterns can be used with request-body fuzzing.

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/search" \
  -m POST \
  -H "Content-Type: application/json" \
  -B '{"query":"FUZZ"}' \
  -w search-terms.txt \
  -p patterns.txt
```

Pattern file:

```text
{GOBUSTER}
{GOBUSTER}-latest
{GOBUSTER}-archive
```

The generated candidate is substituted into the JSON body.

**Important:** Make sure the generated values remain compatible with the expected request format.

For JSON strings, keep the placeholder inside quotation marks.

---

# 14. Pattern-Based Cloud Enumeration

Gobuster's pattern feature is also useful in cloud resource enumeration.

The official documentation describes patterns as useful for generating naming variations, including in S3 mode.

Imagine a test organization uses these naming conventions:

```text
company-application-environment
```

Wordlist:

```text
portal
backup
storage
```

Pattern file:

```text
company-{GOBUSTER}-dev
company-{GOBUSTER}-test
company-{GOBUSTER}-prod
```

Generated names:

```text
company-portal-dev
company-portal-test
company-portal-prod

company-backup-dev
company-backup-test
company-backup-prod

company-storage-dev
company-storage-test
company-storage-prod
```

## 14.1 S3 Example

For an authorized assessment of your own test environment:

```bash
gobuster s3 \
  -w applications.txt \
  -p patterns.txt
```

The generated candidates are used by S3 Mode to test bucket names.

## 14.2 Why Patterns Matter for Cloud Resources

Cloud resource names often follow organizational conventions.

Patterns allow you to test structured variations without creating a separate wordlist for every possible combination.

Only assess resources you own or have permission to test.

---

# 15. Request Multiplication and Performance

Patterns increase the number of generated candidates.

This directly affects the number of requests Gobuster may send.

## 15.1 Basic Calculation

Suppose:

```text
Wordlist entries: 500
Pattern lines: 10
```

Calculation:

\[
500 \times 10 = 5000
\]

The generated candidate count is 5,000.

## 15.2 Larger Example

```text
Wordlist entries: 2,000
Pattern lines: 25
```

Calculation:

\[
2000 \times 25 = 50000
\]

That is 50,000 generated candidates.

## 15.3 Performance Considerations

A larger pattern file can cause:

- More HTTP requests.
- Longer execution time.
- Higher server load.
- Increased network traffic.
- More output to analyze.
- Greater likelihood of rate limiting.

## 15.4 Controlled Execution

Use a conservative thread count:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w applications.txt \
  -p patterns.txt \
  -t 5
```

For an authorized lab, begin with a small test and increase concurrency only when appropriate.

---

# 16. Wordlist and Pattern Design

A good pattern-based workflow requires two carefully designed inputs.

## 16.1 Wordlist Design

The wordlist should contain meaningful base values.

Example:

```text
portal
api
dashboard
payment
inventory
```

## 16.2 Pattern Design

The pattern file should reflect realistic naming conventions.

Example:

```text
{GOBUSTER}
{GOBUSTER}-admin
{GOBUSTER}-backup
{GOBUSTER}-dev
```

## 16.3 Avoid Unnecessary Patterns

Poor pattern file:

```text
{GOBUSTER}-1
{GOBUSTER}-2
{GOBUSTER}-3
{GOBUSTER}-4
{GOBUSTER}-5
{GOBUSTER}-6
{GOBUSTER}-7
{GOBUSTER}-8
{GOBUSTER}-9
{GOBUSTER}-10
```

This may generate many candidates without a meaningful testing hypothesis.

Better pattern file:

```text
{GOBUSTER}
{GOBUSTER}-admin
{GOBUSTER}-backup
{GOBUSTER}-dev
```

The second file is more targeted.

---

# 17. Practical Examples

All examples use illustrative local targets or authorized test resources.

## Example 1 — Create a Wordlist

Create:

```text
applications.txt
```

Contents:

```text
portal
api
dashboard
```

## Example 2 — Create a Pattern File

Create:

```text
patterns.txt
```

Contents:

```text
{GOBUSTER}
{GOBUSTER}-admin
{GOBUSTER}-backup
{GOBUSTER}-dev
```

## Example 3 — Basic Pattern-Based Fuzzing

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w applications.txt \
  -p patterns.txt
```

Expected candidate count:

```text
3 wordlist entries × 4 patterns = 12 candidates
```

## Example 4 — Prefix Patterns

Pattern file:

```text
admin-{GOBUSTER}
dev-{GOBUSTER}
test-{GOBUSTER}
```

Command:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w applications.txt \
  -p patterns.txt
```

## Example 5 — Combined Prefix and Suffix

Pattern file:

```text
internal-{GOBUSTER}-api
external-{GOBUSTER}-api
test-{GOBUSTER}-service
```

Command:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w applications.txt \
  -p patterns.txt
```

## Example 6 — Include Original Entries

Pattern file:

```text
{GOBUSTER}
{GOBUSTER}-admin
{GOBUSTER}-backup
```

This explicitly includes the original wordlist values.

## Example 7 — Pattern-Based Header Fuzzing

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/" \
  -H "X-Environment: FUZZ" \
  -w environments.txt \
  -p patterns.txt
```

## Example 8 — Pattern-Based JSON Body Fuzzing

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/api/search" \
  -m POST \
  -H "Content-Type: application/json" \
  -B '{"query":"FUZZ"}' \
  -w search-terms.txt \
  -p patterns.txt
```

## Example 9 — Pattern-Based S3 Enumeration

```bash
gobuster s3 \
  -w applications.txt \
  -p patterns.txt
```

Use only with authorized assessment scope.

---

# 18. Common Mistakes

## Mistake 1 — Forgetting the Placeholder

Incorrect:

```text
portal-admin
portal-backup
```

These are fixed strings and do not contain a wordlist substitution point.

Correct:

```text
{GOBUSTER}-admin
{GOBUSTER}-backup
```

## Mistake 2 — Using the Wrong Option

Incorrect:

```bash
-p patterns.txt
```

in a context where the pattern file path does not exist.

Correct:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w applications.txt \
  -p patterns.txt
```

Ensure the file exists in the current working directory or specify its full path.

## Mistake 3 — Assuming Original Entries Are Included

When using a pattern file, explicitly add:

```text
{GOBUSTER}
```

if you also want the original entries.

## Mistake 4 — Creating Too Many Patterns

A large pattern file can multiply the number of requests significantly.

Use only patterns justified by your testing objective.

## Mistake 5 — Using the Wrong Placeholder

Correct:

```text
{GOBUSTER}
```

Incorrect:

```text
FUZZ
{WORD}
{INPUT}
```

The pattern system uses `{GOBUSTER}`.

## Mistake 6 — Confusing Pattern Files with Wordlists

A wordlist contains base values.

A pattern file contains transformations.

They serve different purposes.

## Mistake 7 — Ignoring Duplicate Candidates

Different patterns may generate the same result.

Review the pattern design to reduce redundant requests.

---

# 19. Troubleshooting

## 19.1 Gobuster Cannot Find the Pattern File

Check:

```bash
ls -l patterns.txt
```

On Windows PowerShell:

```powershell
Get-Item .\patterns.txt
```

Use the correct file path.

## 19.2 Original Wordlist Entries Are Missing

Add:

```text
{GOBUSTER}
```

to the pattern file.

## 19.3 Generated Candidates Look Incorrect

Check:

- Placeholder spelling.
- Prefix and suffix placement.
- Pattern line contents.
- Wordlist values.

## 19.4 Request Count Is Higher Than Expected

Calculate:

\[
C = W \times P
\]

Remember that retries and other execution behavior may also affect actual network traffic.

## 19.5 Pattern File Produces No Useful Results

Possible causes:

- Patterns do not match the application's naming convention.
- Base wordlist entries are unsuitable.
- Generated candidates are invalid.
- The endpoint does not respond differently to the generated values.

Review the wordlist and pattern assumptions.

---

# 20. Professional Pattern-Based Workflow

## Phase 1 — Define the Objective

```text
Target:
Assessment Scope:
Enumeration Goal:
Naming Convention:
```

## Phase 2 — Prepare Base Wordlist

```text
portal
api
dashboard
payment
inventory
```

## Phase 3 — Identify Naming Conventions

Examples:

```text
application-environment
environment-application
application-role
```

## Phase 4 — Build Pattern File

```text
{GOBUSTER}
{GOBUSTER}-admin
{GOBUSTER}-backup
{GOBUSTER}-dev
admin-{GOBUSTER}
dev-{GOBUSTER}
```

## Phase 5 — Calculate Candidate Count

```text
Wordlist Entries: 5
Pattern Lines: 6
Expected Candidates: 30
```

## Phase 6 — Run a Controlled Test

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8080/FUZZ" \
  -w applications.txt \
  -p patterns.txt \
  -t 5
```

## Phase 7 — Analyze Results

Compare:

- HTTP status codes.
- Response lengths.
- Response bodies.
- Redirects.
- Error behavior.

## Phase 8 — Validate Interesting Results

Manually reproduce selected requests.

## Phase 9 — Document Findings

```text
Assessment:
Target:
Wordlist:
Pattern File:

Wordlist Entries:
Pattern Lines:
Expected Candidates:

Interesting Results:
Manual Validation:
Conclusion:
```

---

# 21. Practical Exercises

## Exercise 1 — Understand the Placeholder

Explain what this pattern generates:

```text
{GOBUSTER}-admin
```

Use:

```text
portal
```

as the wordlist entry.

## Exercise 2 — Create a Pattern File

Create `patterns.txt` with:

```text
{GOBUSTER}
{GOBUSTER}-admin
{GOBUSTER}-backup
```

Explain the purpose of each line.

## Exercise 3 — Prefix Patterns

Create three prefix patterns for:

```text
portal
api
dashboard
```

## Exercise 4 — Combined Patterns

Create a pattern that produces:

```text
internal-portal-api
```

when the wordlist entry is:

```text
portal
```

## Exercise 5 — Candidate Calculation

Given:

```text
Wordlist Entries: 100
Pattern Lines: 8
```

Calculate the expected number of generated candidates.

## Exercise 6 — Original Entries

You want both the original wordlist entries and modified variations.

Which pattern line must be included?

## Exercise 7 — Fuzz Mode Integration

Construct a command using:

```text
Target: http://127.0.0.1:8080/FUZZ
Wordlist: applications.txt
Pattern file: patterns.txt
```

## Exercise 8 — Header Integration

Construct a command that applies patterns to:

```http
X-Environment: FUZZ
```

## Exercise 9 — Body Integration

Construct a POST request that applies patterns to this JSON field:

```json
{
    "query": "FUZZ"
}
```

## Exercise 10 — Mini Assessment

Build a complete pattern-based test plan:

```text
Target:
Objective:
Wordlist:
Pattern File:

Wordlist Count:
Pattern Count:
Expected Candidates:

Command:
Interesting Results:
Manual Validation:
Conclusion:
```

---

# 22. Knowledge Check

**Question 1:** Which option specifies a pattern file?

A) `-w`  
B) `-p`  
C) `-H`  
D) `-o`

**Question 2:** Which placeholder does Gobuster's pattern system use?

A) `FUZZ`  
B) `{WORD}`  
C) `{GOBUSTER}`  
D) `{PATTERN}`

**Question 3:** What does this pattern generate?

```text
{GOBUSTER}-admin
```

A) A fixed value  
B) A suffix variation  
C) A DNS record  
D) An HTTP header

**Question 4:** What is the purpose of a pattern file?

A) Store HTTP responses  
B) Transform wordlist entries into variations  
C) Configure authentication  
D) Define HTTP methods

**Question 5:** If you want original wordlist entries included, what should you add?

A) `FUZZ`  
B) `{WORD}`  
C) `{GOBUSTER}`  
D) `ORIGINAL`

**Question 6:** A wordlist contains 200 entries and the pattern file contains 5 lines. How many candidates are generated theoretically?

A) 205  
B) 500  
C) 1,000  
D) 2,000

**Question 7:** Can a pattern contain both a prefix and a suffix?

A) Yes  
B) No

**Question 8:** Do multiple occurrences of `{GOBUSTER}` in one pattern receive the same current wordlist entry?

A) Yes  
B) No

**Question 9:** Why can a large pattern file be problematic?

A) It disables Gobuster  
B) It increases the number of generated requests  
C) It removes the wordlist  
D) It disables HTTP

**Question 10:** Are patterns useful only in Fuzz Mode?

A) Yes  
B) No

---

# 23. Summary

In this lesson, we explored Gobuster's Pattern-Based Fuzzing system.

We covered:

- Pattern fundamentals.
- The `{GOBUSTER}` placeholder.
- Pattern file creation.
- The global `-p` option.
- Pattern expansion.
- Prefix and suffix patterns.
- Combined patterns.
- Multiple variations.
- URL, header, and body fuzzing integration.
- Cloud resource naming conventions.
- Request multiplication.
- Wordlist and pattern design.
- Practical workflows.

The central concept is:

**Gobuster's pattern system transforms each wordlist entry into multiple candidate values by replacing `{GOBUSTER}` with the current entry in every pattern line.**

---

# 24. Final Key Takeaways

✓ Pattern files contain one transformation per line.

✓ `{GOBUSTER}` is the pattern substitution placeholder.

✓ `-p` specifies the pattern file.

✓ Patterns can create prefixes, suffixes, and combined variations.

✓ Multiple occurrences of `{GOBUSTER}` receive the same wordlist entry.

✓ Add `{GOBUSTER}` to include original wordlist entries.

✓ Pattern files can be combined with supported Gobuster modes.

✓ Candidate count can be estimated using \(C = W \times P\).

✓ Large pattern files can multiply network requests significantly.

✓ Targeted patterns are generally more efficient than unnecessary combinations.

---

# 25. What's Next?

In the next lesson, we will study Advanced Fuzzing.

You will combine URL, header, and body fuzzing concepts, develop more structured test strategies, and learn how to interpret complex application responses.

**Next Lesson:** `28_Advanced_Fuzzing.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster Official README](https://github.com/OJ/gobuster/blob/master/README.md)
- [Gobuster Global Options Implementation](https://github.com/OJ/gobuster/blob/master/cli/options.go)
- [Gobuster v3.8.2 — Go Package Documentation](https://pkg.go.dev/github.com/OJ/gobuster/v3@v3.8.2)
- [Gobuster Debian Manual](https://manpages.debian.org/unstable/gobuster/gobuster.1.en.html)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

