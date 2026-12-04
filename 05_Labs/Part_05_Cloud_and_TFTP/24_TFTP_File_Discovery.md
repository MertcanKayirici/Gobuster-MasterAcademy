

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 24 — TFTP File Discovery

---

## Lab Information

**Lab Number:** 24  
**Category:** Network File Service Enumeration  
**Difficulty:** Intermediate–Advanced  
**Estimated Duration:** 90–120 Minutes  
**Tool:** Gobuster  
**Mode:** TFTP Mode  
**Lab Type:** Practical Exercise

---

# Table of Contents

1. Lab Objective
2. Understanding TFTP
3. Understanding TFTP Operations
4. TFTP Security Considerations
5. Prepare the Lab Environment
6. Create TFTP Filename Wordlists
7. Understand Gobuster TFTP Mode
8. Execute TFTP Enumeration
9. Analyze and Verify Results
10. Troubleshooting
11. Lab Tasks
12. Completion Criteria

---

# 1. Lab Objective

The objective of this lab is to understand the Trivial File Transfer Protocol (TFTP) and use Gobuster to discover candidate filenames on an authorized TFTP server.

By the end of this lab, you should be able to:

- Explain the TFTP protocol.
- Understand the difference between TFTP and FTP.
- Understand TFTP communication over UDP.
- Identify common TFTP use cases.
- Understand TFTP read and write operations.
- Create custom filename wordlists.
- Configure Gobuster TFTP Mode.
- Execute filename enumeration.
- Interpret enumeration results.
- Understand common TFTP security risks.
- Document findings responsibly.

---

# 2. Understanding TFTP

TFTP stands for **Trivial File Transfer Protocol**.

It is a simple file transfer protocol designed for transferring files between network devices.

Unlike FTP, TFTP does not provide a comprehensive authentication and session-management system.

Common use cases include:

- Network device configuration transfers.
- Firmware distribution.
- PXE network boot environments.
- Embedded devices.
- Network equipment maintenance.
- Lightweight file transfers.

## 2.1 TFTP and FTP

Although their names are similar, TFTP and FTP are different protocols.

| Feature | FTP | TFTP |
|---|---|---|
| Full name | File Transfer Protocol | Trivial File Transfer Protocol |
| Transport | TCP | UDP |
| Default port | 21 for control | 69 for initial requests |
| Authentication | Supports authentication | No built-in authentication |
| Directory operations | Supported | No standard directory listing |
| Complexity | More feature-rich | Lightweight |
| Typical usage | General file transfer | Simple network file transfer |

## 2.2 TFTP Communication

TFTP uses UDP.

Its initial requests are sent to UDP port 69.

After a request is received, the server and client communicate using transfer-specific UDP ports.

Simplified communication:

```text
Client
   |
   | RRQ / WRQ
   | UDP Port 69
   |
   v
TFTP Server
   |
   | DATA / ACK
   | Transfer-specific UDP ports
   |
   v
File Transfer
```

The initial request is not necessarily followed by all communication taking place on port 69.

## 2.3 Why TFTP Is Important in Security Assessments

TFTP servers may be deployed in environments where simplicity and compatibility are more important than advanced access controls.

An improperly configured server may expose:

- Network configuration files.
- Firmware images.
- Device backups.
- Boot files.
- Scripts.
- Internal documentation.

These resources can reveal information about an organization's infrastructure.

---

# 3. Understanding TFTP Operations

TFTP uses a small set of request and response message types.

## 3.1 Read Request (RRQ)

RRQ stands for Read Request.

A client uses RRQ to request a file from the TFTP server.

Conceptual example:

```text
Client -> Server: RRQ config.cfg
```

The server may return the requested file if access is permitted and the file exists.

## 3.2 Write Request (WRQ)

WRQ stands for Write Request.

A client uses WRQ to request permission to upload a file.

Conceptual example:

```text
Client -> Server: WRQ upload.bin
```

Whether the upload succeeds depends on server configuration and permissions.

Do not test write access by uploading files to systems without explicit authorization.

## 3.3 DATA and ACK

During a transfer, TFTP uses:

- DATA messages to transfer file blocks.
- ACK messages to acknowledge received blocks.

The transfer continues until completion.

## 3.4 ERROR

An ERROR message communicates a problem during the transfer.

Possible reasons include:

- File not found.
- Access violation.
- Disk full.
- Illegal operation.
- Unknown transfer identifier.

These responses can help explain why a candidate file was not retrieved.

## 3.5 Common TFTP Error Codes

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

A response should always be interpreted in its context.

---

# 4. TFTP Security Considerations

TFTP's simplicity creates security considerations.

## 4.1 No Built-In Authentication

TFTP does not provide its own standard username and password authentication mechanism.

Access control must be implemented through server configuration and network controls.

## 4.2 Exposed Configuration Files

A TFTP server may contain files such as:

```text
router.cfg
switch.cfg
firewall.cfg
network-backup.cfg
```

These files may contain sensitive infrastructure information.

## 4.3 Unauthorized File Uploads

If write access is incorrectly enabled, an attacker may be able to upload unauthorized files.

Potential consequences include:

- Unauthorized file placement.
- Configuration tampering.
- Firmware manipulation.
- Storage abuse.

## 4.4 Network Segmentation

TFTP services should generally be restricted to the networks and devices that require them.

Recommended controls include:

- Restricting UDP port 69 access.
- Limiting allowed client networks.
- Separating management networks.
- Restricting read and write permissions.
- Monitoring file transfer activity.
- Removing unnecessary TFTP services.

---

# 5. Prepare the Lab Environment

We will use a controlled local TFTP environment.

The server will run on a private lab network or local virtual environment.

Do not expose this training service to the public internet.

## 5.1 Create the Lab Directory

```bash
mkdir -p ~/Gobuster-Lab/Targets/tftp-lab
mkdir -p ~/Gobuster-Lab/Wordlists/custom
mkdir -p ~/Gobuster-Lab/Results/tftp
```

## 5.2 Install a TFTP Server

On Debian or Ubuntu, one possible implementation is `tftpd-hpa`.

Update package information:

```bash
sudo apt update
```

Install the server:

```bash
sudo apt install tftpd-hpa
```

Check its service status:

```bash
sudo systemctl status tftpd-hpa
```

The service name and configuration paths may differ across distributions.

## 5.3 Inspect the Server Configuration

A common configuration file is:

```text
/etc/default/tftpd-hpa
```

Inspect it:

```bash
sudo cat /etc/default/tftpd-hpa
```

A typical configuration may resemble:

```text
TFTP_USERNAME="tftp"
TFTP_DIRECTORY="/srv/tftp"
TFTP_ADDRESS=":69"
TFTP_OPTIONS="--secure"
```

The exact options depend on the installed server implementation.

## 5.4 Prepare a Controlled TFTP Directory

Create the directory:

```bash
sudo mkdir -p /srv/tftp
```

Create a few harmless training files:

```bash
echo "TFTP training configuration" | sudo tee /srv/tftp/config.cfg
```

```bash
echo "Network lab documentation" | sudo tee /srv/tftp/readme.txt
```

```bash
echo "Firmware training placeholder" | sudo tee /srv/tftp/firmware.bin
```

```bash
echo "Sample device backup" | sudo tee /srv/tftp/device-backup.cfg
```

Verify the files:

```bash
sudo ls -l /srv/tftp
```

Ensure the TFTP service account has the necessary read permissions.

For example, if the service runs as `tftp`:

```bash
sudo chown -R tftp:tftp /srv/tftp
```

Use the account and permissions appropriate for your distribution.

## 5.5 Restart the Service

```bash
sudo systemctl restart tftpd-hpa
```

Check the status:

```bash
sudo systemctl status tftpd-hpa
```

## 5.6 Verify the Server

Inspect UDP port 69:

```bash
sudo ss -lunp | grep ':69'
```

This can help confirm that a service is listening on the expected port.

A listening socket alone does not prove that file transfers are working.

Test the service using a TFTP client if one is available.

---

# 6. Create TFTP Filename Wordlists

Gobuster TFTP Mode tests candidate filenames from a wordlist.

The quality of the wordlist directly affects the usefulness of the assessment.

## 6.1 Create a Basic Filename Wordlist

Create:

```text
tftp-basic.txt
```

Add:

```text
config.cfg
readme.txt
firmware.bin
device-backup.cfg
network.cfg
router.cfg
switch.cfg
backup.cfg
boot.bin
pxelinux.0
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/custom/tftp-basic.txt
```

## 6.2 Create a Network Device Wordlist

Create:

```text
tftp-network.txt
```

Add:

```text
router.cfg
switch.cfg
firewall.cfg
running-config
startup-config
device-config.txt
network-backup.cfg
vlan-config.cfg
interface-config.cfg
system-config.cfg
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/custom/tftp-network.txt
```

## 6.3 Create a PXE and Boot Wordlist

Create:

```text
tftp-boot.txt
```

Add:

```text
pxelinux.0
undionly.kpxe
boot.img
boot.bin
initrd.img
vmlinuz
grub.cfg
default
menu.cfg
startup.nsh
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/custom/tftp-boot.txt
```

These are example filenames for training, not guaranteed names on every TFTP server.

## 6.4 Inspect the Wordlists

```bash
cat ~/Gobuster-Lab/Wordlists/custom/tftp-basic.txt
```

```bash
cat ~/Gobuster-Lab/Wordlists/custom/tftp-network.txt
```

```bash
cat ~/Gobuster-Lab/Wordlists/custom/tftp-boot.txt
```

Count the entries:

```bash
wc -l ~/Gobuster-Lab/Wordlists/custom/tftp-basic.txt
```

```bash
wc -l ~/Gobuster-Lab/Wordlists/custom/tftp-network.txt
```

```bash
wc -l ~/Gobuster-Lab/Wordlists/custom/tftp-boot.txt
```

## 6.5 Wordlist Strategy

Different environments require different filename candidates.

For example:

| Environment | Useful Candidate Categories |
|---|---|
| Network equipment | Configuration and backup files |
| PXE boot | Bootloader and initialization files |
| Embedded devices | Firmware and device configuration |
| General TFTP | Readme, documentation and sample files |

Avoid using unnecessarily large wordlists when a small, targeted list is sufficient.

---

# 7. Understand Gobuster TFTP Mode

Gobuster includes a dedicated TFTP Mode for discovering files on TFTP servers.

The official Gobuster README documents this basic command:

```bash
gobuster tftp -s 10.0.0.1 -w wordlist.txt
```

The `-s` option specifies the TFTP server.

The `-w` option specifies the filename wordlist.

## 7.1 Inspect TFTP Mode Help

Run:

```bash
gobuster tftp --help
```

Review the available options.

## 7.2 Important Options

| Option | Purpose |
|---|---|
| `tftp` | Select TFTP enumeration mode |
| `-s` | Specify the TFTP server |
| `-w` | Specify the wordlist |
| `-t` | Configure concurrent threads |
| `--to` | Configure request timeout |
| `-d` | Configure delay between requests |
| `-o` | Save results |
| `-p` | Apply replacement patterns |
| `--pd` | Apply discovery patterns |
| `--debug` | Enable debug output |

The exact aliases and available flags may differ by version.

Always use:

```bash
gobuster tftp --help
```

as the authoritative reference for your installed version.

## 7.3 Basic Syntax

```text
gobuster tftp -s SERVER -w WORDLIST
```

Example using a local TFTP server:

```bash
gobuster tftp \
  -s 127.0.0.1 \
  -w ~/Gobuster-Lab/Wordlists/custom/tftp-basic.txt
```

This command tests the candidate filenames against the local training server.

---

# 8. Execute TFTP Enumeration

All exercises in this section are intended for the controlled local lab.

## 8.1 Basic Enumeration

Run:

```bash
gobuster tftp \
  -s 127.0.0.1 \
  -w ~/Gobuster-Lab/Wordlists/custom/tftp-basic.txt
```

Observe:

- Discovered filenames.
- Failed requests.
- Timeout behavior.
- Execution time.

Compare the results with the files you created in `/srv/tftp`.

## 8.2 Network Configuration Enumeration

Run:

```bash
gobuster tftp \
  -s 127.0.0.1 \
  -w ~/Gobuster-Lab/Wordlists/custom/tftp-network.txt
```

This exercise tests common network configuration filename candidates.

## 8.3 PXE and Boot Enumeration

Run:

```bash
gobuster tftp \
  -s 127.0.0.1 \
  -w ~/Gobuster-Lab/Wordlists/custom/tftp-boot.txt
```

Review the output.

The lab contains only a small set of training files, so many candidates will not be found.

## 8.4 Configure the Timeout

Inspect the available timeout option:

```bash
gobuster tftp --help
```

If your installed version supports `--to`, run:

```bash
gobuster tftp \
  -s 127.0.0.1 \
  -w ~/Gobuster-Lab/Wordlists/custom/tftp-basic.txt \
  --to 2s
```

A longer timeout may help with slow or unreliable test environments, but it also increases the duration of unsuccessful requests.

## 8.5 Adjust Thread Count

Run a small controlled test:

```bash
gobuster tftp \
  -s 127.0.0.1 \
  -w ~/Gobuster-Lab/Wordlists/custom/tftp-basic.txt \
  -t 5
```

Compare it with the default configuration.

More threads do not always improve performance. Network conditions and server limits matter.

## 8.6 Save Results

Run:

```bash
gobuster tftp \
  -s 127.0.0.1 \
  -w ~/Gobuster-Lab/Wordlists/custom/tftp-basic.txt \
  -o ~/Gobuster-Lab/Results/tftp/tftp-basic-results.txt
```

Inspect the results:

```bash
cat ~/Gobuster-Lab/Results/tftp/tftp-basic-results.txt
```

## 8.7 Enable Debug Output

Run:

```bash
gobuster tftp \
  -s 127.0.0.1 \
  -w ~/Gobuster-Lab/Wordlists/custom/tftp-basic.txt \
  --debug
```

Use debug output to investigate unexpected responses and request failures.

---

# 9. Analyze and Verify Results

Enumeration results should be verified before they are reported as findings.

## 9.1 Compare Results with the Lab Files

The controlled server contains:

```text
config.cfg
readme.txt
firmware.bin
device-backup.cfg
```

Compare the Gobuster output with this known file list.

Identify:

- Correctly discovered files.
- Candidates that were not found.
- Unexpected errors.
- Possible permission restrictions.

## 9.2 Verify a Discovered File

If a TFTP client is installed, you can retrieve a known training file from your local server.

For example:

```bash
tftp 127.0.0.1
```

At the client prompt:

```text
get readme.txt
```

Then:

```text
quit
```

Verify the downloaded file:

```bash
cat readme.txt
```

The client syntax can vary across implementations.

Perform this only against your own lab server or an explicitly authorized target.

## 9.3 Distinguish File Discovery from File Retrieval

A useful assessment should distinguish:

1. A filename candidate was tested.
2. The server responded in a way Gobuster considered interesting.
3. The file was independently retrieved.
4. The file contents were reviewed.
5. The sensitivity of the file was assessed.

These are different levels of evidence.

## 9.4 Analyze Potentially Sensitive Files

If an authorized assessment discovers a configuration file, consider whether it contains:

- Internal IP addresses.
- Device names.
- Network topology information.
- SNMP community strings.
- Credentials.
- Internal hostnames.
- Management interface information.

Do not publish sensitive contents in reports or screenshots.

Redact secrets and unnecessary infrastructure details.

---

# 10. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| Connection timeout | Server unavailable or UDP traffic blocked | Verify service and firewall |
| No files discovered | Incorrect filenames or server directory | Inspect the TFTP root |
| Access violation | Server read permissions restricted | Review server configuration |
| File not found | Candidate does not exist | Verify the filename |
| TFTP mode unavailable | Incorrect Gobuster installation | Check `gobuster version` |
| Unknown option | Version-specific CLI differences | Inspect `gobuster tftp --help` |
| Slow enumeration | Timeout or network delay | Review timeout and concurrency |
| Service not listening | TFTP service stopped | Restart and inspect service status |
| Permission errors | Incorrect filesystem permissions | Review service account access |

Useful commands:

```bash
gobuster version
```

```bash
gobuster tftp --help
```

```bash
sudo systemctl status tftpd-hpa
```

```bash
sudo ss -lunp | grep ':69'
```

```bash
sudo ls -l /srv/tftp
```

```bash
cat ~/Gobuster-Lab/Results/tftp/tftp-basic-results.txt
```

---

# 11. Lab Tasks

Complete these tasks independently.

## Task 1 — Understand TFTP

Answer:

1. What does TFTP stand for?
2. Which transport protocol does TFTP use?
3. What is the default initial request port?
4. What is the difference between TFTP and FTP?
5. Why is TFTP considered a lightweight protocol?

## Task 2 — Understand TFTP Operations

Explain:

- RRQ.
- WRQ.
- DATA.
- ACK.
- ERROR.

Describe how a basic read operation works.

## Task 3 — Prepare the Local Server

Install and configure the TFTP server.

Create at least four harmless training files.

Verify that the server is running.

## Task 4 — Create Filename Wordlists

Create:

- `tftp-basic.txt`
- `tftp-network.txt`
- `tftp-boot.txt`

Include at least ten candidates in each wordlist.

Explain why different environments require different filename candidates.

## Task 5 — Execute Basic Enumeration

Run Gobuster against your local server.

Record:

- Server address.
- Wordlist.
- Gobuster version.
- Command.
- Discovered filenames.

## Task 6 — Compare Wordlists

Run the network and boot wordlists.

Compare their results.

Explain which wordlist was more relevant to the training server and why.

## Task 7 — Verify a Discovered File

Use a TFTP client to retrieve a known training file.

Compare its contents with the original file on the server.

## Task 8 — Investigate Access Restrictions

Review the TFTP server configuration.

Explain:

1. How read permissions are controlled.
2. Why unrestricted write access is dangerous.
3. Why the TFTP service should be network-restricted.
4. Why sensitive configuration files should not be exposed.

Do not test unauthorized write operations.

## Task 9 — Assessment Notes

Create:

```text
tftp-file-discovery-assessment.md
```

Use this structure:

```markdown
# TFTP File Discovery Assessment

## 1. Assessment Information

- Date:
- Gobuster Version:
- Server:
- Scope:
- Authorization:

## 2. Server Configuration

- TFTP Implementation:
- Service Status:
- TFTP Root:
- Network Restrictions:

## 3. Wordlist Information

- Wordlist:
- Number of Entries:
- Filename Categories:

## 4. Enumeration

- Command:
- Output File:
- Discovered Filenames:

## 5. Manual Verification

- Tested File:
- Retrieval Result:
- Content Verification:

## 6. Security Observations

- Potentially Sensitive Files:
- Access Restrictions:
- Unverified Assumptions:

## 7. Conclusion

Summarize confirmed observations and remaining uncertainties.
```

## Task 10 — Knowledge Questions

1. What does Gobuster TFTP Mode discover?
2. What does `-s` specify?
3. What does `-w` specify?
4. Why does TFTP use UDP?
5. What is an RRQ?
6. What is a WRQ?
7. What is the purpose of an ACK message?
8. Why is unrestricted TFTP access dangerous?
9. Does discovering a filename prove that its contents are sensitive?
10. Why should discovered files be manually verified?
11. Why should TFTP servers be restricted to trusted networks?
12. What is the difference between file discovery and file retrieval?

---

# 12. Completion Criteria

- [ ] TFTP protocol understood.
- [ ] FTP and TFTP differences understood.
- [ ] UDP communication understood.
- [ ] RRQ and WRQ understood.
- [ ] DATA, ACK and ERROR messages understood.
- [ ] Local TFTP server installed.
- [ ] Training files created.
- [ ] TFTP filename wordlists created.
- [ ] Gobuster TFTP Mode inspected.
- [ ] Basic enumeration completed.
- [ ] Network filename enumeration completed.
- [ ] Boot filename enumeration completed.
- [ ] Timeout and thread options reviewed.
- [ ] Results saved.
- [ ] A discovered file manually retrieved.
- [ ] Security observations documented.
- [ ] Assessment notes completed.
- [ ] Knowledge questions answered.

**Next Lab:** `25_Cloud_Storage_Assessment.md`

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>05 — Practical Labs</em><br><br>
  Discover • Transfer • Verify • Secure
</p>

