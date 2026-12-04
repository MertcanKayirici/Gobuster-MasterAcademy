

# Gobuster Master Academy

# 04 — Reference

Technical Reference Library

---

## Overview

The Reference section provides a structured technical reference for Gobuster.

It covers command-line flags, enumeration modes, HTTP behavior, wordlists, file extensions, response filtering, practical commands, and troubleshooting.

These documents are designed to complement the practical lessons in the academy.

Use this section whenever you need to:

- Understand a specific Gobuster option.
- Review mode-specific functionality.
- Select appropriate wordlists.
- Interpret HTTP responses.
- Configure enumeration commands.
- Troubleshoot common errors.

---

## Reference Index

| # | Reference | Description | Difficulty |
|---|---|---|---|
| 01 | [Global Flags](01_Global_Flags.md) | Common command-line options and global configuration | Beginner |
| 02 | [Directory Mode Flags](02_Directory_Mode_Flags.md) | Directory enumeration options and HTTP settings | Beginner |
| 03 | [DNS Mode Flags](03_DNS_Mode_Flags.md) | DNS enumeration options and resolver configuration | Beginner |
| 04 | [VHost Mode Flags](04_VHost_Mode_Flags.md) | Virtual host enumeration options | Intermediate |
| 05 | [Fuzz Mode Flags](05_Fuzz_Mode_Flags.md) | URL fuzzing options and request configuration | Intermediate |
| 06 | [S3 and GCS Flags](06_S3_and_GCS_Flags.md) | Cloud storage bucket enumeration options | Intermediate |
| 07 | [TFTP Mode Flags](07_TFTP_Mode_Flags.md) | TFTP filename enumeration options | Intermediate |
| 08 | [HTTP Status Codes](08_HTTP_Status_Codes.md) | HTTP response codes and their interpretation | Beginner |
| 09 | [Common Wordlists](09_Common_Wordlists.md) | Wordlist sources, categories, and selection strategies | Beginner |
| 10 | [File Extensions](10_File_Extensions.md) | Common file extensions and extension enumeration | Beginner |
| 11 | [HTTP Headers](11_HTTP_Headers.md) | Custom headers, User-Agent, cookies, and authentication | Intermediate |
| 12 | [Response Filtering](12_Response_Filtering.md) | Status-code filtering, response lengths, and false positives | Intermediate |
| 13 | [Command Examples](13_Command_Examples.md) | Practical commands across Gobuster modes | Beginner–Intermediate |
| 14 | [Common Errors](14_Common_Errors.md) | Common problems, error messages, and troubleshooting | Beginner–Intermediate |

---

## Learning Categories

### 1. Command-Line Configuration

Understand how Gobuster commands are structured and how options affect enumeration.

- Global Flags
- Directory Mode Flags
- DNS Mode Flags
- VHost Mode Flags
- Fuzz Mode Flags
- S3 and GCS Flags
- TFTP Mode Flags

### 2. Enumeration Fundamentals

Understand the data and behavior behind content discovery.

- HTTP Status Codes
- Common Wordlists
- File Extensions
- HTTP Headers

### 3. Result Analysis

Learn how to interpret and improve enumeration results.

- Response Filtering
- Command Examples
- Common Errors

---

## Recommended Reading Order

For beginners, the following sequence is recommended:

1. Global Flags
2. Directory Mode Flags
3. HTTP Status Codes
4. Common Wordlists
5. File Extensions
6. HTTP Headers
7. Response Filtering
8. Command Examples
9. Common Errors

After understanding the fundamentals, review the DNS, VHost, Fuzz, S3/GCS, and TFTP references.

---

## Practical Usage

The Reference Library should be used alongside the practical lessons.

Recommended workflow:

1. Read the relevant lesson.
2. Review the corresponding technical reference.
3. Check the installed Gobuster version.
4. Verify available options using the mode-specific help command.
5. Practice in an authorized lab.
6. Record observations and important commands.

### Checking Gobuster Help

General help:

```bash
gobuster --help
```

Directory Mode:

```bash
gobuster dir --help
```

DNS Mode:

```bash
gobuster dns --help
```

VHost Mode:

```bash
gobuster vhost --help
```

Fuzz Mode:

```bash
gobuster fuzz --help
```

**Version Compatibility:** Always verify command syntax and option availability against the installed Gobuster release. Documentation and command-line behavior may differ between versions.

---

## Important Notes

- All practical examples are intended for authorized environments.
- Do not assume that an HTTP response proves a resource is vulnerable.
- Validate interesting results manually.
- Select wordlists according to the assessment objective.
- Avoid unnecessary request volume.
- Protect credentials, cookies, tokens, and sensitive scan output.
- Treat reference documents as technical guidance, not a substitute for practical verification.

---

## Official Resources

- [Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster Releases](https://github.com/OJ/gobuster/releases)
- [Gobuster Documentation](https://github.com/OJ/gobuster#readme)
- [SecLists](https://github.com/danielmiessler/SecLists)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

## Academy Navigation

| Section | Description |
|---|---|
| 01 — Introduction | Tool fundamentals and academy orientation |
| 02 — Fundamentals | Core concepts and foundational knowledge |
| 03 — Modes | Practical lessons for Gobuster modes |
| 04 — Reference | Technical documentation and command reference |

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>04 — Reference Library</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

