

# Gobuster Master Academy

# 04 — Reference

# Reference 01 — Global Flags

---

## Reference Information

**Reference Number:** 01

**Category:** Global Command-Line Options  
**Difficulty:** Beginner–Intermediate  
**Estimated Reading Time:** 20–25 minutes  
**Tool:** Gobuster  
**Applies To:** Multiple Gobuster Modes  
**Reference Type:** Command-Line Reference

---

# Table of Contents

1. Introduction
2. What Are Global Flags?
3. Global Flags Overview
4. Wordlist Flag
5. Threads Flag
6. Delay Flag
7. Output Flag
8. Quiet Flag
9. No Progress Flag
10. No Error Flag
11. No Color Flag
12. Debug Flag
13. Pattern Flag
14. Discover Pattern Flag
15. Wordlist Offset Flag
16. Timeout Considerations
17. Combining Global Flags
18. Practical Command Examples
19. Common Mistakes
20. Quick Reference Table
21. Verification Commands
22. References

---

# 1. Introduction

Gobuster provides global command-line flags that control common aspects of enumeration.

These options can configure:

- Wordlist input.
- Request concurrency.
- Request delays.
- Output management.
- Terminal display.
- Error visibility.
- Pattern-based enumeration.
- Debugging.

Global flags are separate from mode-specific flags.

For example:

```bash
gobuster dir -u https://example.com -w wordlist.txt -t 20
```

In this command:

- `dir` selects Directory Mode.
- `-u` specifies the target URL.
- `-w` specifies the wordlist.
- `-t` configures the number of concurrent threads.

Understanding global flags makes command construction more predictable.

---

# 2. What Are Global Flags?

Global flags are options shared by multiple Gobuster modes.

They are defined in Gobuster's common CLI configuration.

For example:

```bash
gobuster dns -d example.com -w subdomains.txt -t 20
```

```bash
gobuster s3 -w bucket-names.txt -t 10
```

Both commands use the global `-w` and `-t` options.

However, not every global option has meaningful behavior in every mode.

Always inspect the selected mode's help output.

---

# 3. Global Flags Overview

The following table summarizes the common global flags in current Gobuster source.

| Short Flag | Long Flag | Purpose |
|---|---|---|
| `-w` | `--wordlist` | Specify wordlist |
| `-t` | `--threads` | Configure concurrency |
| `-d` | `--delay` | Set delay between requests per thread |
| `-o` | `--output` | Save results to a file |
| `-q` | `--quiet` | Reduce terminal output |
| `-np` | `--no-progress` | Disable progress display |
| `-ne` | `--no-error` | Suppress error messages |
| `-nc` | `--no-color` | Disable colored output |
| — | `--debug` | Enable debug output |
| `-p` | `--pattern` | Specify a pattern file |
| `-pd` | `--discover-pattern` | Specify discovery patterns |
| `-wo` | `--wordlist-offset` | Resume from a wordlist position |

Additional options may exist in individual modes.

**Version note:** Flag availability and behavior can change between Gobuster releases. The installed binary's help output is the final reference for your environment.

---

# 4. Wordlist Flag

**Short:** `-w`

**Long:** `--wordlist`

**Purpose:** Specifies the wordlist used for enumeration.

## Syntax

```bash
-w <wordlist-path>
```

## Example

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt
```

## Absolute Path Example

Linux:

```bash
gobuster dir \
  -u https://example.com \
  -w /usr/share/wordlists/dirb/common.txt
```

Windows:

```powershell
gobuster dir -u https://example.com -w "C:\Wordlists\common.txt"
```

## Standard Input

Gobuster also supports reading a wordlist from standard input by specifying `-`:

```bash
cat wordlist.txt | gobuster dir \
  -u https://example.com \
  -w -
```

## Important Notes

- The wordlist must be accessible to the Gobuster process.
- Large wordlists can significantly increase execution time.
- Wordlist quality directly affects enumeration results.
- Different modes require different candidate lists.

---

# 5. Threads Flag

**Short:** `-t`

**Long:** `--threads`

**Purpose:** Controls the number of concurrent workers.

## Syntax

```bash
-t <number>
```

## Default Value

```text
10
```

## Example

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -t 20
```

This configures 20 concurrent threads.

## Thread Considerations

| Threads | Typical Consideration |
|---:|---|
| 1 | Sequential execution |
| 5 | Conservative concurrency |
| 10 | Default setting |
| 20 | Moderate concurrency |
| 50 | Higher concurrency |
| 100 | Potentially heavy traffic |

These are illustrative configurations, not universal performance recommendations.

## Important Notes

Increasing threads does not guarantee faster enumeration.

High concurrency can cause:

- Server overload.
- Rate limiting.
- Connection failures.
- Increased resource consumption.
- Unreliable responses.

Start with conservative settings and adjust according to the authorized environment.

---

# 6. Delay Flag

**Short:** `-d`

**Long:** `--delay`

**Purpose:** Specifies how long each thread waits between requests.

## Syntax

```bash
-d <duration>
```

## Examples

```bash
-d 500ms
```

```bash
-d 1s
```

```bash
-d 1500ms
```

## Full Example

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -t 10 \
  --delay 500ms
```

## Important Notes

- Delay is configured per thread.
- It is not a guaranteed global interval between all requests.
- More threads can still generate substantial traffic.
- Delay and thread count should be considered together.

## Thread and Delay Comparison

| Threads | Delay | Expected Behavior |
|---:|---|---|
| 1 | 0ms | Sequential, no configured delay |
| 5 | 500ms | Conservative concurrency |
| 10 | 1s | Slower request generation |
| 20 | 100ms | Higher potential request rate |

Actual request rates depend on response times, scheduling, and network behavior.

---

# 7. Output Flag

**Short:** `-o`

**Long:** `--output`

**Purpose:** Writes Gobuster results to a file.

## Syntax

```bash
-o <filename>
```

## Example

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -o results.txt
```

## Recommended Naming Convention

```text
results/
    directory-results.txt
    dns-results.txt
    vhost-results.txt
    fuzz-results.txt
    s3-results.txt
    gcs-results.txt
    tftp-results.txt
```

## Why Output Files Matter

Output files help with:

- Evidence preservation.
- Reproducibility.
- Documentation.
- Comparison between scans.
- Post-processing.
- Reporting.

## Important Notes

Choose a unique filename for each assessment or scan.

Do not assume output files contain every terminal message or all debugging information. Review the actual output format for your installed version.

---

# 8. Quiet Flag

**Short:** `-q`

**Long:** `--quiet`

**Purpose:** Suppresses the startup banner and other nonessential terminal output.

## Example

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -q
```

## Typical Use Cases

- Automated scripts.
- Cleaner terminal output.
- Reduced visual clutter.
- Processing enumeration results.

## Important Notes

Quiet mode changes presentation, not the underlying enumeration objective.

It should not be confused with suppressing errors.

---

# 9. No Progress Flag

**Short:** `-np`

**Long:** `--no-progress`

**Purpose:** Disables the progress display.

## Example

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  --no-progress
```

## Typical Use Cases

- CI/CD pipelines.
- Log collection.
- Non-interactive environments.
- Cleaner terminal output.

## Important Notes

Disabling progress does not stop enumeration.

It only changes the progress information displayed during execution.

---

# 10. No Error Flag

**Short:** `-ne`

**Long:** `--no-error`

**Purpose:** Suppresses error messages in the normal output.

## Example

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  --no-error
```

## When to Use It

This option can be useful when:

- You want cleaner output.
- Errors are being handled separately.
- You are running a controlled automation workflow.

## Caution

Suppressing errors can hide useful troubleshooting information.

During initial testing, keep error messages visible.

---

# 11. No Color Flag

**Short:** `-nc`

**Long:** `--no-color`

**Purpose:** Disables colored terminal output.

## Example

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  --no-color
```

## Typical Use Cases

- Plain-text logs.
- CI/CD environments.
- Terminal compatibility.
- Easier text processing.

---

# 12. Debug Flag

**Long:** `--debug`

**Purpose:** Enables additional diagnostic output.

## Example

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  --debug
```

## When to Use It

Debug mode can help investigate:

- Unexpected errors.
- Request failures.
- Configuration problems.
- Unexpected execution behavior.

## Recommended Practice

Start with normal output.

Enable debug mode when troubleshooting requires additional details.

Avoid sharing debug logs publicly without reviewing them for sensitive information.

---

# 13. Pattern Flag

**Short:** `-p`

**Long:** `--pattern`

**Purpose:** Specifies a file containing replacement patterns.

Patterns use the `{GOBUSTER}` placeholder.

## Example Pattern File

```text
{GOBUSTER}
admin-{GOBUSTER}
{GOBUSTER}-backup
```

Save the file as:

```text
patterns.txt
```

## Example Command

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -p patterns.txt
```

## How It Works

Gobuster uses the patterns to generate candidate values from wordlist entries.

For example, given:

```text
admin
```

The pattern file can generate:

```text
admin
admin-admin
admin-backup
```

## Important Notes

Pattern expansion can increase the number of candidates significantly.

Use carefully designed patterns and inspect the resulting request volume.

---

# 14. Discover Pattern Flag

**Short:** `-pd`

**Long:** `--discover-pattern`

**Purpose:** Specifies a pattern file applied to successful guesses for further discovery.

## Syntax

```bash
-pd <pattern-file>
```

## Example

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -pd discover-patterns.txt
```

## Important Notes

This option is distinct from the general `-p` pattern option.

- `-p` supplies replacement patterns for candidate generation.
- `-pd` supplies patterns used for discovery after successful guesses.

Check the selected mode's help and the current implementation before building an automation workflow around this behavior.

---

# 15. Wordlist Offset Flag

**Short:** `-wo`

**Long:** `--wordlist-offset`

**Purpose:** Starts processing from a specified position in the wordlist.

## Syntax

```bash
-wo <number>
```

## Example

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  --wordlist-offset 100
```

## Why It Matters

Wordlist offsets can help when:

- Continuing a controlled enumeration workflow.
- Processing a large wordlist in segments.
- Repeating a specific portion of a candidate list.

## Important Notes

An offset is a position in the wordlist processing sequence, not a guarantee that a previous scan can be perfectly resumed.

For reliable continuation, preserve:

- The original wordlist.
- Its ordering.
- The Gobuster version.
- The exact command.
- The offset used.

---

# 16. Timeout Considerations

Gobuster exposes timeout settings in relevant modes, but timeout is not necessarily a global flag.

For example, Directory Mode provides:

```bash
--timeout 10s
```

DNS Mode has its own timeout behavior.

Always inspect the relevant mode:

```bash
gobuster dir --help
gobuster dns --help
gobuster fuzz --help
```

## Example

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  --timeout 15s
```

## Important Distinction

| Option | Purpose |
|---|---|
| `--delay` | Wait between requests per thread |
| `--timeout` | Limit how long an operation can wait |

Delay and timeout solve different problems.

---

# 17. Combining Global Flags

Global flags can be combined to create a controlled enumeration configuration.

## Example 1 — Basic Configuration

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -t 10
```

## Example 2 — Save Output

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -t 10 \
  -o results.txt
```

## Example 3 — Controlled Request Generation

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -t 5 \
  --delay 500ms
```

## Example 4 — Clean Terminal Output

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -q \
  -np \
  -nc
```

## Example 5 — Troubleshooting

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  --debug
```

---

# 18. Practical Command Examples

The following commands are examples for authorized targets and lab environments.

## Directory Mode

```bash
gobuster dir \
  -u https://lab.example.com \
  -w common.txt \
  -t 10 \
  -d 500ms \
  -o directory-results.txt
```

## DNS Mode

```bash
gobuster dns \
  -d example.com \
  -w subdomains.txt \
  -t 10 \
  -o dns-results.txt
```

## Virtual Host Mode

```bash
gobuster vhost \
  -u https://example.com \
  -w vhosts.txt \
  -t 10 \
  -o vhost-results.txt
```

## Fuzz Mode

```bash
gobuster fuzz \
  -u https://lab.example.com/search?query=FUZZ \
  -w values.txt \
  -t 10 \
  -o fuzz-results.txt
```

## S3 Mode

```bash
gobuster s3 \
  -w bucket-names.txt \
  -t 10 \
  -o s3-results.txt
```

## GCS Mode

```bash
gobuster gcs \
  -w bucket-names.txt \
  -t 10 \
  -o gcs-results.txt
```

## TFTP Mode

```bash
gobuster tftp \
  -s 192.0.2.10 \
  -w filenames.txt \
  -t 5 \
  -o tftp-results.txt
```

---

# 19. Common Mistakes

## Mistake 1 — Using a Nonexistent Flag

Flag names can change between versions.

**Solution:**

```bash
gobuster --help
```

## Mistake 2 — Confusing Global and Mode-Specific Flags

Not every option is available in every mode.

**Solution:**

```bash
gobuster MODE --help
```

## Mistake 3 — Increasing Threads Without Considering the Target

High concurrency can reduce reliability.

**Solution:**

Start conservatively.

## Mistake 4 — Suppressing Errors Too Early

This can make troubleshooting difficult.

**Solution:**

Keep errors visible during initial testing.

## Mistake 5 — Overwriting Previous Results

Reusing output filenames can cause confusion.

**Solution:**

Use unique result filenames.

## Mistake 6 — Assuming Delay Is a Global Rate Limit

Delay is applied per thread.

**Solution:**

Consider both concurrency and delay.

## Mistake 7 — Confusing Pattern Flags

`-p` and `-pd` have different purposes.

**Solution:**

Read the option descriptions carefully.

---

# 20. Quick Reference Table

| Flag | Long Option | Description |
|---|---|---|
| `-w` | `--wordlist` | Wordlist path or `-` for standard input |
| `-t` | `--threads` | Concurrent threads |
| `-d` | `--delay` | Delay between requests per thread |
| `-o` | `--output` | Output file |
| `-q` | `--quiet` | Suppress banner and extra output |
| `-np` | `--no-progress` | Disable progress display |
| `-ne` | `--no-error` | Suppress error messages |
| `-nc` | `--no-color` | Disable colors |
| — | `--debug` | Debug output |
| `-p` | `--pattern` | Pattern file |
| `-pd` | `--discover-pattern` | Discovery pattern file |
| `-wo` | `--wordlist-offset` | Wordlist starting offset |

---

# 21. Verification Commands

Use these commands to inspect your installed Gobuster version.

## Version

```bash
gobuster version
```

## General Help

```bash
gobuster --help
```

## Directory Mode

```bash
gobuster dir --help
```

## DNS Mode

```bash
gobuster dns --help
```

## VHost Mode

```bash
gobuster vhost --help
```

## Fuzz Mode

```bash
gobuster fuzz --help
```

## S3 Mode

```bash
gobuster s3 --help
```

## GCS Mode

```bash
gobuster gcs --help
```

## TFTP Mode

```bash
gobuster tftp --help
```

**Professional rule:** Never rely exclusively on an old cheatsheet. Verify the actual flags supported by the binary you are using.

---

# 22. References

- [Official Gobuster Repository](https://github.com/OJ/gobuster)
- [Gobuster Global CLI Options](https://github.com/OJ/gobuster/blob/master/cli/options.go)
- [Gobuster Releases](https://github.com/OJ/gobuster/releases)
- [Gobuster Documentation](https://github.com/OJ/gobuster/blob/master/README.md)
- [Gobuster Man Page](https://manpages.debian.org/unstable/gobuster/gobuster.1.en.html)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>04 — Reference</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

