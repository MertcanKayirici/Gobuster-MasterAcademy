

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 33 — TFTP Mode

---

## Course Information

**Course Number:** 33

**Module:** Part 05 — Cloud and TFTP  
**Difficulty:** Intermediate  
**Estimated Reading Time:** 35–45 minutes  
**Prerequisites:** Command Syntax, Wordlists, Output and Reporting  
**Tool:** Gobuster  
**Category:** TFTP File Enumeration

---

# Table of Contents

1. Introduction to TFTP Mode
2. Understanding TFTP
3. TFTP Architecture
4. TFTP vs FTP
5. Understanding TFTP Communication
6. TFTP and UDP
7. How Gobuster TFTP Mode Works
8. Installation and Verification
9. TFTP Mode Syntax
10. Understanding TFTP Options
11. Basic TFTP Enumeration
12. Wordlist Preparation
13. Understanding TFTP Responses
14. Common TFTP File Targets
15. Security Risks of TFTP
16. Practical Scenarios
17. Professional Enumeration Workflow
18. Common Mistakes
19. Troubleshooting
20. Practical Exercises
21. Knowledge Check
22. Summary
23. Final Key Takeaways
24. What's Next?

---

# 1. Introduction to TFTP Mode

Gobuster supports several enumeration techniques.

Most modes focus on web applications, DNS, or cloud storage.

TFTP Mode is different.

It focuses on discovering files available through a **Trivial File Transfer Protocol (TFTP)** server.

TFTP is a lightweight file transfer protocol that is commonly associated with:

- Network device configuration.
- Firmware distribution.
- PXE network boot environments.
- Embedded systems.
- Network infrastructure.

During an authorized security assessment, an improperly configured TFTP server may expose files that should not be publicly accessible.

Gobuster TFTP Mode helps identify candidate filenames by requesting them from a specified TFTP server.

## 1.1 Learning Objectives

By the end of this lesson, you should be able to:

- Explain TFTP.
- Understand its client-server architecture.
- Describe TFTP communication.
- Distinguish TFTP from FTP.
- Understand UDP-based file transfer.
- Explain Gobuster TFTP Mode.
- Configure the TFTP target.
- Prepare filename wordlists.
- Interpret TFTP responses.
- Identify common TFTP security risks.

## 1.2 Authorization

Only enumerate TFTP servers that you own or have explicit permission to test.

Do not retrieve sensitive configuration files, firmware, backups, or other data without authorization.

---

# 2. Understanding TFTP

TFTP stands for **Trivial File Transfer Protocol**.

It is a simple file transfer protocol designed to provide basic file transfer functionality.

TFTP is defined in RFC 1350.

Unlike FTP, TFTP does not provide a traditional interactive session with commands for navigating directories or managing users.

Its design is intentionally lightweight.

## 2.1 Common Characteristics

TFTP generally uses:

- UDP for transport.
- Port 69 for initial requests.
- Read and write request operations.
- Data packets.
- Acknowledgment packets.
- Error packets.

TFTP does not provide built-in user authentication or encryption.

This makes its deployment security particularly important.

## 2.2 Common Use Cases

TFTP is frequently associated with:

| Use Case | Description |
|---|---|
| PXE Boot | Network-based operating system boot |
| Network Devices | Configuration transfer |
| Firmware | Device firmware distribution |
| Embedded Systems | Lightweight file transfer |
| Infrastructure | Automated provisioning |

## 2.3 Why TFTP Matters in Security

An exposed TFTP server may unintentionally make important files accessible.

Potentially sensitive files include:

- Router configurations.
- Switch configurations.
- Firmware images.
- Boot configuration files.
- Network provisioning files.
- Backup files.

The risk depends on the server configuration and the permissions of individual operations.

---

# 3. TFTP Architecture

TFTP uses a client-server communication model.

```text
+------------------+
|   TFTP Client    |
+------------------+
         |
         | RRQ / WRQ
         | UDP Port 69
         |
         v
+------------------+
|   TFTP Server    |
+------------------+
         |
         | DATA / ACK
         | Transfer TID
         |
         v
+------------------+
|   File Transfer  |
+------------------+
```

## 3.1 TFTP Client

The client initiates a transfer request.

It may request:

- Reading a file.
- Writing a file.

## 3.2 TFTP Server

The server processes the request.

Depending on its configuration, it may:

- Return file data.
- Accept a file upload.
- Reject the request.
- Return an error.

## 3.3 Transfer Identifier

TFTP uses transfer identifiers (TIDs), represented by UDP port numbers.

The initial request is sent to the server's well-known TFTP port.

The server generally responds from a dynamically selected transfer port.

Subsequent packets use the transfer identifiers established for that transfer.

This is important when analyzing TFTP traffic.

---

# 4. TFTP vs FTP

TFTP and FTP are both file transfer protocols, but their functionality is different.

| Feature | TFTP | FTP |
|---|---|---|
| Full Name | Trivial File Transfer Protocol | File Transfer Protocol |
| Transport | UDP | TCP |
| Default Port | 69 | 21 control |
| Authentication | No built-in authentication | Supports authentication |
| Encryption | No built-in encryption | Traditional FTP is unencrypted |
| Directory Navigation | No standard interactive navigation | Supported |
| Complexity | Lightweight | More feature-rich |
| Common Use | Boot and device provisioning | General file transfer |

## 4.1 Important Distinction

TFTP does not provide a standard directory listing operation.

A client needs to know or guess the filename it wants to request.

This is why Gobuster TFTP Mode relies on wordlists.

## 4.2 TFTP Is Not SFTP

TFTP should not be confused with SFTP.

SFTP is an SSH-based file transfer protocol.

They have different architectures, security properties, and authentication mechanisms.

---

# 5. Understanding TFTP Communication

TFTP uses a small set of protocol operations.

## 5.1 RRQ — Read Request

RRQ requests a file from the server.

Conceptually:

```text
Client ---- RRQ ----> Server
Client <--- DATA ----- Server
Client ---- ACK -----> Server
Client <--- DATA ----- Server
```

The exchange continues until the transfer completes.

## 5.2 WRQ — Write Request

WRQ requests permission to upload a file.

Conceptually:

```text
Client ---- WRQ ----> Server
Client <--- ACK ----- Server
Client ---- DATA ---> Server
Client <--- ACK ----- Server
```

The server's configuration determines whether writing is allowed.

## 5.3 DATA

DATA packets carry file contents.

Traditional TFTP uses blocks of data with block numbers.

## 5.4 ACK

ACK packets acknowledge received data blocks.

## 5.5 ERROR

ERROR packets communicate protocol or server-side errors.

Examples include:

- File not found.
- Access violation.
- Disk full.
- Illegal operation.
- Unknown transfer identifier.

---

# 6. TFTP and UDP

TFTP uses UDP instead of TCP.

## 6.1 UDP Characteristics

UDP is connectionless.

It does not establish a TCP-style connection before sending application data.

UDP does not provide TCP's built-in retransmission and ordered delivery mechanisms.

TFTP implements its own acknowledgment and retransmission behavior.

## 6.2 Default Port

TFTP normally uses UDP port 69 for initial requests.

However, the entire transfer does not remain on port 69.

The server uses a transfer identifier for subsequent communication.

## 6.3 Firewall Considerations

A firewall that permits UDP port 69 does not necessarily guarantee that a complete transfer can occur.

The server's transfer-port behavior and network policy also matter.

## 6.4 Security Assessment

When reviewing a TFTP deployment, consider:

- Whether UDP port 69 is exposed.
- Whether the service is reachable from untrusted networks.
- Whether file reads are restricted.
- Whether file writes are restricted.
- Whether network segmentation is appropriate.

---

# 7. How Gobuster TFTP Mode Works

Gobuster TFTP Mode performs filename enumeration.

It takes:

1. A target TFTP server.
2. A wordlist containing candidate filenames.
3. Optional execution settings.

It then tests the candidate filenames against the server.

Conceptual workflow:

```text
Filename Wordlist
        |
        v
Candidate Filename
        |
        v
TFTP Read Request
        |
        v
Target TFTP Server
        |
        v
Response Analysis
        |
        v
Potential File Discovery
```

## 7.1 Example Wordlist

```text
config.txt
backup.cfg
firmware.bin
startup-config
pxelinux.0
```

## 7.2 What Does Gobuster Test?

Gobuster uses candidate names to determine which file requests produce results consistent with successful file discovery.

It does not automatically provide:

- A complete server directory listing.
- A full filesystem inventory.
- A complete permission audit.
- A vulnerability assessment of the server.

## 7.3 Important Limitation

TFTP has no standard directory listing command.

Gobuster cannot discover arbitrary filenames that are not represented by its candidate generation process.

Wordlist quality is therefore essential.

---

# 8. Installation and Verification

Gobuster must be installed with TFTP Mode support.

## 8.1 Check Version

```bash
gobuster version
```

## 8.2 Check Available Modes

```bash
gobuster help
```

Look for:

```text
tftp
```

## 8.3 Inspect TFTP Help

```bash
gobuster tftp --help
```

The official Gobuster documentation provides the basic usage:

```bash
gobuster tftp -s 10.0.0.1 -w wordlist.txt
```

The target address is illustrative.

## 8.4 Version Compatibility

Gobuster options can change between releases.

Always inspect the local help output before using an unfamiliar option.

---

# 9. TFTP Mode Syntax

The general command structure is:

```bash
gobuster tftp -s TARGET -w WORDLIST
```

Example using an authorized lab server:

```bash
gobuster tftp \
  -s 192.0.2.10 \
  -w tftp-files.txt
```

`192.0.2.10` is an example address reserved for documentation.

## 9.1 Command Breakdown

| Component | Purpose |
|---|---|
| `gobuster` | Starts Gobuster |
| `tftp` | Selects TFTP Mode |
| `-s` | Specifies the TFTP server |
| `-w` | Specifies the filename wordlist |

## 9.2 Save Output

```bash
gobuster tftp \
  -s 192.0.2.10 \
  -w tftp-files.txt \
  -o tftp-results.txt
```

## 9.3 Debug Output

```bash
gobuster tftp \
  -s 192.0.2.10 \
  -w tftp-files.txt \
  --debug
```

Debug output can help investigate unexpected behavior.

Use it carefully because verbose diagnostic information may contain operational details.

---

# 10. Understanding TFTP Options

Gobuster TFTP Mode uses global options and mode-specific options.

The following options are documented in Gobuster 3.8.2.

| Option | Description |
|---|---|
| `-s`, `--server` | Target TFTP server |
| `--timeout` | TFTP timeout |
| `-w`, `--wordlist` | Filename wordlist |
| `-d`, `--delay` | Delay between requests per thread |
| `-t`, `--threads` | Concurrent workers |
| `-wo`, `--wordlist-offset` | Skip a specified number of wordlist entries |
| `-o`, `--output` | Output file |
| `-q`, `--quiet` | Reduce banner and other output |
| `-np`, `--no-progress` | Disable progress display |
| `-ne`, `--no-error` | Suppress error output |
| `-p`, `--pattern` | Replacement pattern file |
| `-pd`, `--discover-pattern` | Patterns applied to successful guesses |
| `-nc`, `--no-color` | Disable color |
| `--debug` | Enable debug output |

Defaults and exact option availability should be confirmed using your installed release.

## 10.1 Server

```bash
-s 192.0.2.10
```

Specifies the target TFTP server.

## 10.2 Timeout

```bash
--timeout 3s
```

Controls how long Gobuster waits for a TFTP operation before timing out.

## 10.3 Threads

```bash
-t 5
```

Controls the number of concurrent workers.

## 10.4 Delay

```bash
-d 500ms
```

Introduces a delay between requests handled by each thread.

## 10.5 Output

```bash
-o results.txt
```

Saves results to a file.

---

# 11. Basic TFTP Enumeration

The first practical step is preparing a filename wordlist.

## 11.1 Create a Wordlist

```bash
nano tftp-files.txt
```

Example:

```text
config.txt
backup.cfg
startup-config
running-config
firmware.bin
pxelinux.0
boot.cfg
network.conf
```

These are illustrative candidate names.

## 11.2 Run Gobuster

```bash
gobuster tftp \
  -s 192.0.2.10 \
  -w tftp-files.txt
```

Use only a TFTP server that is part of your authorized lab.

## 11.3 Save Results

```bash
gobuster tftp \
  -s 192.0.2.10 \
  -w tftp-files.txt \
  -o tftp-results.txt
```

## 11.4 Inspect Results

```bash
cat tftp-results.txt
```

Or:

```bash
less tftp-results.txt
```

## 11.5 What Are We Looking For?

The objective is to identify candidate filenames that the server responds to as available resources.

A successful discovery does not automatically establish that the file contains sensitive information.

Content sensitivity requires a separate, authorized review.

---

# 12. Wordlist Preparation

TFTP enumeration depends heavily on filename candidates.

A generic directory wordlist may not be appropriate.

## 12.1 Network Configuration Files

Examples:

```text
config.txt
network.conf
startup-config
running-config
backup.cfg
```

## 12.2 Boot Files

Examples:

```text
pxelinux.0
boot.cfg
grub.cfg
boot.img
initrd.img
```

## 12.3 Firmware Files

Examples:

```text
firmware.bin
update.img
device-firmware.bin
```

## 12.4 Backup Files

Examples:

```text
backup.tar
backup.zip
config.bak
network-backup.cfg
```

## 12.5 Application Files

Examples:

```text
application.cfg
settings.ini
server.conf
```

## 12.6 Organize Wordlists

For a professional assessment:

```text
wordlists/
    network-config.txt
    boot-files.txt
    firmware-files.txt
    backup-files.txt
    general-files.txt
```

## 12.7 Remove Duplicates

```bash
sort -u tftp-files.txt -o tftp-files.txt
```

Count entries:

```bash
wc -l tftp-files.txt
```

---

# 13. Understanding TFTP Responses

TFTP responses are defined by protocol operations and error codes.

## 13.1 Successful Data Transfer

A successful read operation indicates that the requested file was available for transfer.

It does not prove that the file is safe to access or that the service is correctly secured.

## 13.2 Error Code 1 — File Not Found

The requested file was not found.

## 13.3 Error Code 2 — Access Violation

The server refused the requested operation because of access restrictions.

## 13.4 Error Code 3 — Disk Full or Allocation Exceeded

The server could not complete the operation because of storage limitations.

## 13.5 Error Code 4 — Illegal TFTP Operation

The server received an invalid or unsupported operation.

## 13.6 Error Code 5 — Unknown Transfer ID

The server received a packet with an unexpected transfer identifier.

## 13.7 Error Code 6 — File Already Exists

The requested write operation encountered an existing file.

## 13.8 Error Code 7 — No Such User

This error code is defined by the protocol, although implementations may vary in how they use it.

## 13.9 Response Interpretation Table

| Response | Meaning |
|---|---|
| Successful DATA exchange | Requested file transfer succeeded |
| ERROR 1 | File not found |
| ERROR 2 | Access violation |
| ERROR 3 | Storage allocation problem |
| ERROR 4 | Illegal operation |
| ERROR 5 | Unknown transfer ID |
| ERROR 6 | File already exists |
| ERROR 7 | No such user |

Not every server exposes identical error behavior.

Do not assume that every timeout means a file is missing.

---

# 14. Common TFTP File Targets

During authorized assessments, certain file categories deserve attention.

## 14.1 Network Device Configuration

Potential files:

```text
startup-config
running-config
router.cfg
switch.cfg
```

These files may contain:

- Network topology information.
- Interface configurations.
- Internal IP addresses.
- Device settings.
- Credentials or credential references.

## 14.2 PXE Boot Files

Potential files:

```text
pxelinux.0
boot.cfg
grub.cfg
```

These may reveal boot infrastructure details.

## 14.3 Firmware

Potential files:

```text
firmware.bin
update.img
```

Firmware files may contain implementation details or embedded configuration information.

## 14.4 Backup Files

Potential files:

```text
backup.tar
config.bak
system-backup.zip
```

Backups may contain sensitive operational data.

## 14.5 Important Note

A filename is only a candidate.

Do not report a sensitive data exposure without evidence that the relevant data is actually accessible and sensitive.

---

# 15. Security Risks of TFTP

TFTP is lightweight, but insecure deployment can create significant risks.

## 15.1 Missing Authentication

TFTP does not provide built-in user authentication.

Access restrictions must be implemented through server configuration and surrounding infrastructure.

## 15.2 Unencrypted Transfers

Traditional TFTP does not provide encryption.

Data may be observable by parties able to monitor the relevant network traffic.

## 15.3 Unrestricted File Reads

An exposed server may permit users to retrieve files they should not access.

## 15.4 Unrestricted File Writes

If writes are enabled without appropriate restrictions, unauthorized users may upload files.

Potential consequences include:

- File replacement.
- Unauthorized firmware placement.
- Boot infrastructure manipulation.
- Storage abuse.

## 15.5 Sensitive Configuration Exposure

Configuration files may reveal internal infrastructure information.

## 15.6 Network Exposure

A TFTP service exposed beyond its intended network can increase attack surface.

## 15.7 Recommended Controls

- Restrict access to trusted network segments.
- Disable write operations unless required.
- Restrict the server's accessible directory.
- Apply file-level permissions.
- Avoid storing secrets in TFTP-accessible files.
- Monitor access attempts.
- Use secure alternatives when appropriate.
- Review firewall rules.

---

# 16. Practical Scenarios

All scenarios use documentation-only addresses or illustrative filenames. Use an authorized lab server for execution.

## Scenario 1 — Basic Filename Enumeration

Create:

```text
tftp-files.txt
```

Contents:

```text
config.txt
backup.cfg
firmware.bin
pxelinux.0
```

Command:

```bash
gobuster tftp \
  -s 192.0.2.10 \
  -w tftp-files.txt
```

Objective:

Understand basic TFTP filename enumeration.

## Scenario 2 — Custom Timeout

```bash
gobuster tftp \
  -s 192.0.2.10 \
  -w tftp-files.txt \
  --timeout 3s
```

Objective:

Understand timeout configuration.

## Scenario 3 — Controlled Concurrency

```bash
gobuster tftp \
  -s 192.0.2.10 \
  -w tftp-files.txt \
  -t 5
```

Objective:

Understand concurrent enumeration.

## Scenario 4 — Add a Delay

```bash
gobuster tftp \
  -s 192.0.2.10 \
  -w tftp-files.txt \
  -t 5 \
  -d 500ms
```

Objective:

Understand request pacing.

## Scenario 5 — Save Results

```bash
gobuster tftp \
  -s 192.0.2.10 \
  -w tftp-files.txt \
  -o tftp-results.txt
```

Objective:

Create a persistent assessment record.

## Scenario 6 — Debugging

```bash
gobuster tftp \
  -s 192.0.2.10 \
  -w tftp-files.txt \
  --debug
```

Objective:

Understand diagnostic output.

---

# 17. Professional Enumeration Workflow

## Phase 1 — Authorization

Confirm:

- Target server.
- Approved IP address.
- Permitted testing operations.
- Testing window.
- Data handling requirements.

## Phase 2 — Service Identification

Confirm that the target is an authorized TFTP service.

Do not assume that UDP port 69 exposure alone proves that a working TFTP service is available.

## Phase 3 — Wordlist Preparation

Prepare relevant filename candidates.

Remove duplicates and organize candidates by file category.

## Phase 4 — Tool Verification

```bash
gobuster version
gobuster tftp --help
```

## Phase 5 — Controlled Enumeration

Start with a small wordlist and conservative concurrency.

```bash
gobuster tftp \
  -s 192.0.2.10 \
  -w tftp-files.txt \
  -t 5 \
  -o tftp-results.txt
```

## Phase 6 — Result Analysis

Classify results as:

- Successful file discovery.
- File not found.
- Access denied.
- Timeout.
- Protocol error.
- Uncertain result.

## Phase 7 — Authorized Validation

Only inspect file contents when explicitly permitted.

Do not attempt unauthorized writes or modifications.

## Phase 8 — Reporting

Record:

- Target.
- Tool version.
- Wordlist.
- Command.
- Discovered filename.
- Response evidence.
- Access permissions.
- Security impact.
- Recommendation.

---

# 18. Common Mistakes

## Mistake 1 — Confusing TFTP with FTP

TFTP uses UDP and has a different protocol architecture.

## Mistake 2 — Assuming Port 69 Handles the Entire Transfer

The server uses transfer identifiers for subsequent communication.

## Mistake 3 — Using Directory Wordlists Without Adaptation

TFTP requires candidate filenames, not merely directory names.

## Mistake 4 — Assuming a Timeout Means File Not Found

Network failures, firewall rules, packet loss, and server behavior can all cause timeouts.

## Mistake 5 — Ignoring Access Violations

An access violation is different from a missing file.

## Mistake 6 — Using Excessive Threads

High concurrency can produce unreliable results or unnecessary traffic.

## Mistake 7 — Assuming TFTP Provides Directory Listing

TFTP has no standard directory listing operation.

## Mistake 8 — Treating Every Discovered File as a Vulnerability

A finding requires evidence of an actual security weakness.

---

# 19. Troubleshooting

## Problem 1 — TFTP Mode Is Not Available

Check:

```bash
gobuster help
```

Verify that the installed version supports TFTP Mode.

## Problem 2 — Server Cannot Be Reached

Check:

- Target address.
- Network connectivity.
- Firewall configuration.
- UDP traffic handling.
- Server availability.

## Problem 3 — All Requests Time Out

Investigate:

- Whether the TFTP service is running.
- Whether the initial request reaches the server.
- Whether transfer traffic is permitted.
- Whether the timeout is appropriate.

## Problem 4 — Access Violation

The server may restrict read access.

Do not attempt to bypass restrictions without explicit authorization.

## Problem 5 — No Files Found

Review:

- Candidate filenames.
- File extensions.
- Wordlist quality.
- Server file naming conventions.
- Server response behavior.

## Problem 6 — Unexpected Transfer Errors

Inspect debug output and, if authorized, analyze network traffic with Wireshark.

---

# 20. Practical Exercises

## Exercise 1 — TFTP Fundamentals

Explain:

- What TFTP stands for.
- Which transport protocol it uses.
- Its default port.
- Why it does not provide standard directory listing.

## Exercise 2 — TFTP vs FTP

Identify at least four differences between TFTP and FTP.

## Exercise 3 — Protocol Operations

Explain:

- RRQ.
- WRQ.
- DATA.
- ACK.
- ERROR.

## Exercise 4 — Basic Gobuster Command

Write a command that:

- Uses TFTP Mode.
- Targets an authorized server.
- Reads `tftp-files.txt`.

## Exercise 5 — Timeout and Threads

Write a command that uses:

```text
Timeout: 3 seconds
Threads: 5
Delay: 500 milliseconds
```

## Exercise 6 — Output Management

Modify the command to save results into:

```text
tftp-results.txt
```

## Exercise 7 — Response Analysis

Explain the difference between:

- File not found.
- Access violation.
- Timeout.
- Successful transfer.

## Exercise 8 — Security Analysis

Explain why unrestricted TFTP read and write access can be dangerous.

## Exercise 9 — Professional Reporting

Create a report containing:

```text
Target:
Authorization:
Gobuster Version:
Wordlist:
Command:
Discovered Filename:
Observed Response:
Access Status:
Impact:
Recommendation:
```

---

# 21. Knowledge Check

**Question 1:** What does TFTP stand for?

A) Trivial File Transfer Protocol  
B) Transfer File Transmission Process  
C) Trusted File Transfer Protocol  
D) Temporary File Transport Protocol

**Question 2:** Which transport protocol does TFTP use?

A) TCP  
B) UDP  
C) ICMP  
D) HTTP

**Question 3:** What is the default TFTP port?

A) 21  
B) 22  
C) 69  
D) 443

**Question 4:** Which Gobuster mode performs TFTP enumeration?

A) `dir`  
B) `dns`  
C) `gcs`  
D) `tftp`

**Question 5:** Which option specifies the TFTP server?

A) `-u`  
B) `-s`  
C) `-x`  
D) `-H`

**Question 6:** What does RRQ mean?

A) Read Request  
B) Remote Request Queue  
C) Read Response Query  
D) Request Recovery Queue

**Question 7:** Does TFTP provide a standard directory listing operation?

A) Yes  
B) No

**Question 8:** What does TFTP ERROR code 1 indicate?

A) Access violation  
B) File not found  
C) Disk full  
D) Illegal operation

**Question 9:** Does TFTP provide built-in encryption?

A) Yes  
B) No

**Question 10:** Why is wordlist quality important in TFTP enumeration?

A) TFTP does not provide standard directory listing  
B) TFTP uses SQL queries  
C) TFTP requires HTTP headers  
D) TFTP uses DNS records

---

# 22. Summary

In this lesson, we explored Gobuster TFTP Mode.

We covered:

- TFTP architecture.
- UDP-based communication.
- TFTP vs FTP.
- RRQ and WRQ operations.
- DATA, ACK, and ERROR packets.
- Gobuster TFTP syntax.
- Global and TFTP-specific options.
- Filename wordlist preparation.
- Response interpretation.
- Common security risks.
- Professional enumeration workflows.

The central principle:

**TFTP enumeration is filename-based discovery. The quality of candidate filenames and the interpretation of protocol responses determine the usefulness of the results.**

---

# 23. Final Key Takeaways

✓ TFTP stands for Trivial File Transfer Protocol.

✓ TFTP uses UDP.

✓ Its initial requests normally use UDP port 69.

✓ Subsequent transfer packets use transfer identifiers.

✓ TFTP does not provide standard directory listing.

✓ Gobuster TFTP Mode tests candidate filenames.

✓ The `-s` option specifies the target server.

✓ The `-w` option specifies the wordlist.

✓ RRQ requests file retrieval.

✓ WRQ requests file upload.

✓ TFTP does not provide built-in authentication or encryption.

✓ Exposed configuration and firmware files can create security risks.

✓ All enumeration must remain within authorized scope.

---

# 24. What's Next?

In the next lesson, we will move from TFTP fundamentals to practical file discovery.

We will explore filename wordlists, file categories, candidate generation, response analysis, and professional TFTP enumeration workflows.

**Next Lesson:** `34_TFTP_File_Enumeration.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster Releases](https://github.com/OJ/gobuster/releases)
- [Gobuster TFTP Source Code](https://github.com/OJ/gobuster/tree/master/gobustertftp)
- [RFC 1350 — The TFTP Protocol](https://www.rfc-editor.org/rfc/rfc1350)
- [RFC 2347 — TFTP Option Extension](https://www.rfc-editor.org/rfc/rfc2347)
- [RFC 2348 — TFTP Blocksize Option](https://www.rfc-editor.org/rfc/rfc2348)
- [RFC 2349 — TFTP Timeout Interval and Transfer Size Options](https://www.rfc-editor.org/rfc/rfc2349)
- [Wireshark Documentation](https://www.wireshark.org/docs/)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

