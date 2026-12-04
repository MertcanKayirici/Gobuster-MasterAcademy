

# Gobuster Master Academy

# 04 — Reference

# Reference 07 — TFTP Mode Flags

---

## Reference Information

**Reference Number:** 07

**Category:** Network File Transfer Enumeration  
**Difficulty:** Intermediate  
**Estimated Reading Time:** 15–20 minutes  
**Tool:** Gobuster  
**Mode:** TFTP Mode  
**Reference Type:** Technical Reference

---

# Table of Contents

1. Introduction to TFTP Mode
2. Understanding TFTP
3. TFTP Mode Syntax
4. Server Configuration
5. Timeout Configuration
6. Wordlist Configuration
7. Thread and Delay Configuration
8. Output and Progress Options
9. Pattern Options
10. Practical Command Examples
11. Understanding TFTP Responses
12. Common Mistakes
13. Security Considerations
14. Quick Reference Table
15. References

---

# 1. Introduction to TFTP Mode

Gobuster's TFTP Mode is designed to discover files on TFTP servers by testing candidate filenames from a wordlist.

TFTP stands for **Trivial File Transfer Protocol**.

Unlike HTTP-based enumeration modes, TFTP Mode communicates with a TFTP server rather than a web server.

Common use cases include:

- Discovering accessible files.
- Identifying configuration files.
- Finding firmware images.
- Investigating network device file services.
- Enumerating files in authorized lab environments.

Gobuster does not provide a general directory-listing operation for TFTP. It tests candidate filenames supplied through a wordlist.

---

# 2. Understanding TFTP

## 2.1 What Is TFTP?

TFTP is a lightweight file transfer protocol commonly used in network environments.

It is often associated with:

- Network device bootstrapping.
- Firmware transfers.
- Configuration distribution.
- PXE-related environments.
- Embedded systems.

TFTP commonly operates over UDP port `69`.

## 2.2 TFTP vs FTP

| Feature | TFTP | FTP |
|---|---|---|
| Full name | Trivial File Transfer Protocol | File Transfer Protocol |
| Transport | UDP | TCP |
| Default port | 69 | 21 |
| Authentication | No built-in authentication | Supports authentication |
| Complexity | Lightweight | More feature-rich |
| Directory listing | No standard listing operation | Supports directory listing |
| Typical use | Simple file transfers | General file transfer |

**Important:** TFTP does not provide the same authentication and security features as modern secure file transfer protocols.

## 2.3 How Gobuster Uses TFTP

Gobuster takes candidate filenames from a wordlist and sends requests to the specified TFTP server.

Conceptual workflow:

```text
Wordlist
   |
   v
Gobuster TFTP Mode
   |
   v
TFTP Server
   |
   v
Request candidate filename
   |
   v
Analyze server response
   |
   v
Report discovered files
```

A successful file request indicates that the server responded positively to the requested filename. It does not automatically mean the file has been downloaded or analyzed.

---

# 3. TFTP Mode Syntax

The general command structure is:

```bash
gobuster tftp -s <SERVER> -w <WORDLIST>
```

Example:

```bash
gobuster tftp -s 192.0.2.10 -w filenames.txt
```

Parameters:

- `tftp`: Selects TFTP Mode.
- `-s`: Specifies the target TFTP server.
- `-w`: Specifies the wordlist.

Use a server you own or have explicit authorization to assess.

---

# 4. Server Configuration

## 4.1 `-s, --server`

Specifies the target TFTP server.

**Syntax:**

```bash
-s <SERVER>
```

**Example:**

```bash
gobuster tftp -s 192.0.2.10 -w filenames.txt
```

The server can be specified using a hostname or IP address.

Example with a hostname:

```bash
gobuster tftp -s tftp.example.com -w filenames.txt
```

**Important:**

- Ensure the server is reachable.
- Confirm that the TFTP service is running.
- Verify network access to UDP port 69.
- Use the correct server address.

---

# 5. Timeout Configuration

## 5.1 `--timeout, --to`

Controls how long Gobuster waits for a TFTP request to receive a response.

**Default:** `1s`

**Syntax:**

```bash
--timeout <DURATION>
```

**Example:**

```bash
gobuster tftp -s 192.0.2.10 \
  -w filenames.txt \
  --timeout 3s
```

A longer timeout can help when the server or network responds slowly.

However, excessive timeout values can increase the total enumeration duration.

**Practical considerations:**

- Start with the default timeout.
- Increase it if the network is slow.
- Avoid assuming that a timeout proves a file does not exist.
- Investigate packet loss and firewall behavior.

---

# 6. Wordlist Configuration

## 6.1 `-w, --wordlist`

Specifies the file containing candidate filenames.

**Syntax:**

```bash
-w <WORDLIST>
```

**Example:**

```bash
gobuster tftp -s 192.0.2.10 -w filenames.txt
```

Example wordlist:

```text
config.txt
network.cfg
backup.cfg
firmware.bin
boot.img
pxelinux.0
```

Each entry is tested as a candidate filename.

## 6.2 Standard Input

Gobuster supports `-` as a wordlist value to read entries from standard input.

**Example:**

```bash
cat filenames.txt | gobuster tftp -s 192.0.2.10 -w -
```

This is useful when filenames are generated dynamically or piped from another command.

## 6.3 Choosing a Wordlist

TFTP enumeration depends heavily on filename accuracy.

Useful filename categories in an authorized assessment may include:

| Category | Example Names |
|---|---|
| Configuration | `config.txt`, `device.cfg` |
| Backup | `backup.cfg`, `backup.tar` |
| Firmware | `firmware.bin`, `image.bin` |
| Boot files | `pxelinux.0`, `boot.img` |
| Network configuration | `network.cfg`, `startup-config` |
| Documentation | `readme.txt`, `version.txt` |

A wordlist containing only web directories is unlikely to be useful for TFTP enumeration.

---

# 7. Thread and Delay Configuration

## 7.1 `-t, --threads`

Controls the number of concurrent workers.

**Default:** `10`

**Syntax:**

```bash
-t <NUMBER>
```

**Example:**

```bash
gobuster tftp -s 192.0.2.10 \
  -w filenames.txt \
  -t 5
```

A lower thread count can help reduce network load and avoid overwhelming a limited TFTP service.

## 7.2 `-d, --delay`

Sets the delay between requests handled by each thread.

**Default:** `0s`

**Syntax:**

```bash
-d <DURATION>
```

**Example:**

```bash
gobuster tftp -s 192.0.2.10 \
  -w filenames.txt \
  -d 500ms
```

This introduces a delay between requests.

**Best Practice:**

Use conservative concurrency and delay settings when testing shared or production infrastructure.

---

# 8. Output and Progress Options

## 8.1 `-o, --output`

Specifies an output file.

**Syntax:**

```bash
-o <FILE>
```

**Example:**

```bash
gobuster tftp -s 192.0.2.10 \
  -w filenames.txt \
  -o tftp-results.txt
```

This saves the results for later analysis.

## 8.2 `-q, --quiet`

Suppresses the banner and additional output.

**Example:**

```bash
gobuster tftp -s 192.0.2.10 \
  -w filenames.txt \
  -q
```

## 8.3 `-z, --no-progress`

Disables progress output.

**Example:**

```bash
gobuster tftp -s 192.0.2.10 \
  -w filenames.txt \
  -z
```

## 8.4 `--no-error`

Suppresses error messages.

**Example:**

```bash
gobuster tftp -s 192.0.2.10 \
  -w filenames.txt \
  --no-error
```

Use this option carefully. Error messages can provide useful diagnostic information.

## 8.5 `--no-color`

Disables colored output.

**Example:**

```bash
gobuster tftp -s 192.0.2.10 \
  -w filenames.txt \
  --no-color
```

## 8.6 `--debug`

Enables additional diagnostic output.

**Example:**

```bash
gobuster tftp -s 192.0.2.10 \
  -w filenames.txt \
  --debug
```

Useful when investigating unexpected behavior.

---

# 9. Pattern Options

TFTP Mode also supports Gobuster's pattern functionality.

## 9.1 `-p, --pattern`

Specifies a file containing replacement patterns.

Patterns use the `{GOBUSTER}` placeholder, which is replaced with the current wordlist entry.

**Example pattern file:**

```text
{GOBUSTER}.txt
backup-{GOBUSTER}.cfg
{GOBUSTER}.bin
```

Run:

```bash
gobuster tftp -s 192.0.2.10 \
  -w names.txt \
  -p patterns.txt
```

If the wordlist contains:

```text
config
firmware
```

The patterns generate candidate filenames such as:

```text
config.txt
backup-config.cfg
config.bin
firmware.txt
backup-firmware.cfg
firmware.bin
```

**Important:**

- Pattern expansion increases the number of requests.
- Large pattern files can significantly increase enumeration time.
- Use patterns relevant to the target environment.

## 9.2 `--discover-pattern`

Specifies a pattern file applied to successful guesses.

**Syntax:**

```bash
--discover-pattern <FILE>
```

**Example:**

```bash
gobuster tftp -s 192.0.2.10 \
  -w filenames.txt \
  --discover-pattern discovered-patterns.txt
```

This option is intended for discovering additional candidate filenames based on successful results.

It is different from the general `--pattern` option, which applies patterns to wordlist entries.

---

# 10. Practical Command Examples

All examples below are intended for authorized test environments.

## 10.1 Basic TFTP Enumeration

```bash
gobuster tftp -s 192.0.2.10 -w filenames.txt
```

Purpose:

- Connects to the specified TFTP server.
- Tests candidate filenames.
- Reports successful discoveries.

## 10.2 Enumeration with a Custom Timeout

```bash
gobuster tftp -s 192.0.2.10 \
  -w filenames.txt \
  --timeout 3s
```

Purpose:

- Increases the request timeout.
- Helps investigate slow network responses.

## 10.3 Enumeration with Fewer Threads

```bash
gobuster tftp -s 192.0.2.10 \
  -w filenames.txt \
  -t 5
```

Purpose:

- Reduces concurrent requests.
- Helps control network load.

## 10.4 Enumeration with a Request Delay

```bash
gobuster tftp -s 192.0.2.10 \
  -w filenames.txt \
  -d 500ms
```

Purpose:

- Adds a delay between requests.
- Helps reduce request frequency.

## 10.5 Save Results

```bash
gobuster tftp -s 192.0.2.10 \
  -w filenames.txt \
  -o tftp-results.txt
```

Purpose:

- Saves the results.
- Makes later review easier.

## 10.6 Use Pattern Expansion

```bash
gobuster tftp -s 192.0.2.10 \
  -w names.txt \
  -p patterns.txt
```

Purpose:

- Generates additional filename candidates.
- Tests multiple naming conventions.

## 10.7 Read Wordlist from Standard Input

```bash
cat filenames.txt | gobuster tftp \
  -s 192.0.2.10 \
  -w -
```

Purpose:

- Reads candidates from standard input.
- Supports command pipelines.

## 10.8 Enable Debug Output

```bash
gobuster tftp -s 192.0.2.10 \
  -w filenames.txt \
  --debug
```

Purpose:

- Provides additional diagnostic information.
- Helps troubleshoot request behavior.

---

# 11. Understanding TFTP Responses

TFTP uses protocol-specific error codes.

These responses help explain why a requested file could not be accessed.

| Error Code | Meaning |
|---|---|
| 0 | Not defined |
| 1 | File not found |
| 2 | Access violation |
| 3 | Disk full or allocation exceeded |
| 4 | Illegal TFTP operation |
| 5 | Unknown transfer ID |
| 6 | File already exists |
| 7 | No such user |

## 11.1 File Not Found

The requested filename does not exist at the specified location, according to the server response.

## 11.2 Access Violation

The server refused the requested operation.

This can happen even when a file exists.

## 11.3 Timeout

A timeout means Gobuster did not receive a response within the configured period.

Possible causes include:

- Firewall filtering.
- Network packet loss.
- Server unavailability.
- Incorrect server address.
- Service configuration issues.

A timeout should not automatically be interpreted as a missing file.

## 11.4 Successful Response

A successful response indicates that the server accepted the file request.

Investigate the result according to the authorization and scope of the assessment.

---

# 12. Common Mistakes

## 12.1 Using the Wrong Server Option

Incorrect:

```bash
gobuster tftp -u 192.0.2.10 -w filenames.txt
```

Correct:

```bash
gobuster tftp -s 192.0.2.10 -w filenames.txt
```

TFTP Mode uses `-s` for the server address.

## 12.2 Using a Directory Wordlist

A directory wordlist designed for HTTP applications may not contain relevant TFTP filenames.

Use filenames appropriate to the target environment.

## 12.3 Assuming TFTP Supports Directory Listing

TFTP does not provide a standard directory-listing operation.

Gobuster tests candidate filenames rather than retrieving a complete directory tree.

## 12.4 Setting Too Many Threads

High concurrency can cause:

- Increased network traffic.
- Packet loss.
- Server instability.
- Unreliable responses.

Use reasonable thread counts.

## 12.5 Misinterpreting Timeouts

A timeout is not definitive evidence that a file is absent.

Check connectivity, UDP filtering, and server availability.

## 12.6 Ignoring Filename Extensions

TFTP filenames frequently include extensions such as:

```text
.cfg
.txt
.bin
.img
.tar
```

A wordlist without relevant extensions may miss valid filenames.

---

# 13. Security Considerations

## 13.1 TFTP Has Limited Security

Traditional TFTP does not provide built-in encryption or authentication.

Data may be transferred without confidentiality protection.

## 13.2 Sensitive Files

Misconfigured TFTP servers may expose:

- Network device configurations.
- Firmware images.
- Backup files.
- Boot configuration files.
- Internal documentation.

Treat discovered filenames as potentially sensitive information.

## 13.3 Authorization

Only test TFTP servers that you own or have explicit permission to assess.

Do not retrieve, modify, or redistribute sensitive files without authorization.

## 13.4 Network Segmentation

TFTP services should generally be restricted to the network segments and devices that require them.

Unnecessary exposure can increase the attack surface.

---

# 14. Quick Reference Table

| Option | Purpose | Default |
|---|---|---|
| `tftp` | Select TFTP Mode | — |
| `-s, --server` | Target TFTP server | — |
| `-w, --wordlist` | Candidate filename list | — |
| `--timeout, --to` | TFTP timeout | `1s` |
| `-t, --threads` | Concurrent workers | `10` |
| `-d, --delay` | Delay between requests | `0s` |
| `-o, --output` | Output file | stdout |
| `-q, --quiet` | Suppress banner and noise | `false` |
| `-z, --no-progress` | Disable progress output | `false` |
| `--no-error` | Suppress errors | `false` |
| `-p, --pattern` | Apply filename patterns | — |
| `--discover-pattern` | Apply patterns to successful guesses | — |
| `--no-color` | Disable colored output | `false` |
| `--debug` | Enable debug output | `false` |

**Verify the installed version:**

```bash
gobuster tftp --help
```

---

# 15. References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Official Gobuster README](https://github.com/OJ/gobuster/blob/master/README.md)
- [Gobuster TFTP CLI Source](https://github.com/OJ/gobuster/tree/master/cli/tftp)
- [Gobuster TFTP Package Documentation](https://pkg.go.dev/github.com/OJ/gobuster/v3/cli/tftp)
- [RFC 1350 — The TFTP Protocol](https://www.rfc-editor.org/rfc/rfc1350)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>04 — Reference</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

