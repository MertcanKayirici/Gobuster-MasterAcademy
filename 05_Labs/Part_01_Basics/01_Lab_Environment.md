

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 01 — Lab Environment

---

## Lab Information

**Lab Number:** 01  
**Category:** Environment Setup  
**Difficulty:** Beginner  
**Estimated Duration:** 20–30 Minutes  
**Tool:** Gobuster  
**Mode:** Multiple Modes  
**Lab Type:** Environment Preparation

---

# Table of Contents

1. Lab Objective
2. Lab Overview
3. Lab Requirements
4. Supported Environments
5. Lab Architecture
6. Target Environment
7. Network Preparation
8. Workspace Preparation
9. Safety and Authorization
10. Verification Checklist
11. Lab Tasks
12. Expected Results
13. Troubleshooting
14. Completion Criteria

---

# 1. Lab Objective

The objective of this lab is to prepare a controlled environment for completing the practical exercises in Gobuster Master Academy.

By the end of this lab, you should understand:

- What tools and resources are required.
- How to prepare a testing environment.
- How to organize wordlists and scan results.
- How to identify your target environment.
- How to perform testing without affecting unauthorized systems.

This lab focuses on preparation rather than enumeration.

---

# 2. Lab Overview

Gobuster interacts with network services to discover directories, files, subdomains, virtual hosts, and other resources.

For practical exercises, you need:

1. A working operating system.
2. A functional Gobuster installation.
3. Appropriate wordlists.
4. A controlled target environment.
5. Network connectivity between the testing machine and target.
6. A workspace for storing results.

The academy uses a progressive learning approach.

You will begin with basic configuration and gradually move toward more advanced enumeration scenarios.

---

# 3. Lab Requirements

## 3.1 Hardware Requirements

Recommended minimum configuration:

| Component | Recommendation |
|---|---|
| CPU | Dual-core processor |
| RAM | 4 GB |
| Storage | 10 GB available |
| Network | Working network connection |
| Operating System | Windows or Linux |

A virtual machine may require additional memory and storage.

## 3.2 Software Requirements

| Software | Purpose |
|---|---|
| Gobuster | Enumeration tool |
| Git | Repository and wordlist management |
| Terminal | Command execution |
| curl | HTTP response inspection |
| Python 3 | Optional automation exercises |
| Browser | Web application inspection |
| Docker | Optional isolated lab environments |

---

# 4. Supported Environments

Gobuster can be used on different operating systems.

## 4.1 Linux

Recommended environments:

- Ubuntu
- Debian
- Kali Linux
- Parrot Security OS

Linux is suitable for command-line-based security testing.

## 4.2 Windows

Gobuster can also be used directly from Windows.

Recommended tools:

- Windows Terminal
- PowerShell
- Git for Windows

Example:

```powershell
gobuster --help
```

## 4.3 Windows Subsystem for Linux (WSL)

WSL allows Linux command-line tools to run within Windows.

It is useful for users who want a Linux-based workflow without installing a separate operating system.

Check the WSL environment:

```powershell
wsl --status
```

Inside the Linux distribution:

```bash
uname -a
```

**Recommendation:** Use one primary environment throughout the academy to keep commands and file paths consistent.

---

# 5. Lab Architecture

The academy uses a simple testing architecture.

```text
+----------------------------+
|       Testing Machine      |
|                            |
|  Gobuster                  |
|  Wordlists                 |
|  Terminal                  |
|  Result Files              |
+-------------+--------------+
              |
              | Authorized Requests
              |
+-------------v--------------+
|       Lab Target           |
|                            |
|  Web Server                |
|  DNS Service               |
|  Virtual Hosts             |
|  Test Applications         |
+----------------------------+
```

The testing machine sends requests to the target environment.

Gobuster processes the responses and displays or saves relevant findings.

The target should be a local lab, intentionally vulnerable application, or another environment for which you have explicit authorization.

---

# 6. Target Environment

You need a target system for practical exercises.

Recommended options include:

## 6.1 Local Web Server

A local web server is useful for basic directory enumeration.

Example target:

```text
http://127.0.0.1:8000
```

You can create a simple test directory using Python:

```bash
mkdir -p gobuster-lab/site/admin
mkdir -p gobuster-lab/site/assets
mkdir -p gobuster-lab/site/api

echo "Welcome to the Gobuster Lab" > gobuster-lab/site/index.html
echo "Admin test page" > gobuster-lab/site/admin/index.html
echo "API test endpoint" > gobuster-lab/site/api/status.txt
```

Start the server:

```bash
cd gobuster-lab/site
python3 -m http.server 8000
```

Test connectivity:

```bash
curl -I http://127.0.0.1:8000
```

This provides a basic local target for the first directory enumeration exercises.

**Limitation:** Python's built-in HTTP server is a simple static file server. It does not reproduce every behavior of a production web application.

## 6.2 Intentionally Vulnerable Applications

For more advanced exercises, you can use isolated security training applications.

Examples:

- [OWASP Juice Shop](https://github.com/juice-shop/juice-shop)
- [DVWA](https://github.com/digininja/DVWA)
- [OWASP WebGoat](https://github.com/WebGoat/WebGoat)

Run these applications only in a controlled environment.

Do not expose intentionally vulnerable services to public networks.

## 6.3 DNS Lab Environment

DNS exercises require a domain or DNS environment that you control.

For local testing, you can use:

- A local DNS server.
- A controlled test domain.
- An isolated virtual network.

Public DNS enumeration should only be performed within an authorized scope.

## 6.4 Cloud Storage Lab Environment

S3 and GCS exercises should use:

- Test bucket names.
- Resources owned by you.
- Explicitly authorized cloud environments.

Do not enumerate unrelated organizations' cloud resources.

## 6.5 TFTP Lab Environment

TFTP exercises require a controlled TFTP server.

Use an isolated lab network and test files created specifically for the exercise.

---

# 7. Network Preparation

Before starting an enumeration exercise, verify network connectivity.

## 7.1 Check Local Connectivity

```bash
ping 127.0.0.1
```

## 7.2 Check Web Server Connectivity

```bash
curl -I http://127.0.0.1:8000
```

Expected result:

A valid HTTP response from the local server.

## 7.3 Check DNS Resolution

```bash
nslookup localhost
```

Or:

```bash
dig localhost
```

The exact response depends on the operating system and DNS configuration.

## 7.4 Check Listening Ports

Linux:

```bash
ss -lnt
```

Windows PowerShell:

```powershell
Get-NetTCPConnection -State Listen
```

These commands help identify services listening on local ports.

---

# 8. Workspace Preparation

Create a dedicated workspace for the academy.

Recommended structure:

```text
Gobuster-Lab/
│
├── Wordlists/
│   ├── directories.txt
│   ├── files.txt
│   └── subdomains.txt
│
├── Targets/
│   └── local-web/
│
├── Results/
│   ├── directory/
│   ├── dns/
│   ├── vhost/
│   ├── fuzz/
│   └── cloud/
│
├── Notes/
│
└── Reports/
```

Create the directories on Linux:

```bash
mkdir -p Gobuster-Lab/{Wordlists,Targets/ local-web,Results/{directory,dns,vhost,fuzz,cloud},Notes,Reports}
```

If your shell does not support the brace expansion used above, create the directories individually.

Example:

```bash
mkdir -p Gobuster-Lab/Wordlists
mkdir -p Gobuster-Lab/Targets/local-web
mkdir -p Gobuster-Lab/Results/directory
mkdir -p Gobuster-Lab/Results/dns
mkdir -p Gobuster-Lab/Results/vhost
mkdir -p Gobuster-Lab/Results/fuzz
mkdir -p Gobuster-Lab/Results/cloud
mkdir -p Gobuster-Lab/Notes
mkdir -p Gobuster-Lab/Reports
```

Keep scan output organized by mode.

---

# 9. Safety and Authorization

All academy exercises must follow these principles:

- Only test systems you own or have explicit permission to assess.
- Use isolated lab environments whenever possible.
- Do not perform high-volume scans against production systems without approval.
- Do not attempt to access sensitive information outside the testing scope.
- Do not modify or delete target data.
- Keep credentials and authentication tokens private.
- Stop testing if the target becomes unstable.

Enumeration is a testing activity, not permission to access every discovered resource.

---

# 10. Verification Checklist

Before continuing, verify that your environment is ready.

| Requirement | Verification |
|---|---|
| Operating system available | Terminal opens successfully |
| Gobuster installed | `gobuster version` |
| Gobuster help works | `gobuster --help` |
| Git installed | `git --version` |
| Python available | `python3 --version` |
| curl available | `curl --version` |
| Wordlist directory created | Directory exists |
| Results directory created | Directory exists |
| Local target available | HTTP response received |
| Authorized testing scope defined | Target is controlled or approved |

---

# 11. Lab Tasks

Complete the following tasks before moving to the next lab.

## Task 1 — Identify Your Environment

Determine which environment you will use:

- Windows
- Linux
- WSL
- Virtual Machine

Record your operating system and version.

## Task 2 — Verify Required Tools

Run:

```bash
gobuster version
git --version
python3 --version
curl --version
```

Record any missing tools.

## Task 3 — Prepare Your Workspace

Create the directory structure described in Section 8.

## Task 4 — Start a Local Web Server

Create the test website and start the Python HTTP server.

## Task 5 — Verify Connectivity

Run:

```bash
curl -I http://127.0.0.1:8000
```

Confirm that the server responds.

## Task 6 — Record Your Configuration

Create a note containing:

```text
Operating System:
Gobuster Version:
Git Version:
Python Version:
Primary Terminal:
Wordlist Location:
Results Location:
Lab Target:
```

Do not include passwords, API keys, or other secrets.

---

# 12. Expected Results

After completing this lab, you should have:

- A working command-line environment.
- Gobuster installed and accessible.
- A dedicated academy workspace.
- A local web server for testing.
- Basic network connectivity verified.
- A record of your lab configuration.

You should not need to perform any external enumeration during this lab.

---

# 13. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| Gobuster command not found | Missing installation or PATH entry | Verify installation |
| Python command not found | Python unavailable or different executable name | Check `python --version` |
| curl command not found | curl is not installed | Install or enable curl |
| Local server unavailable | Server not started | Start the Python server |
| Port already in use | Another process uses port 8000 | Select another available port |
| Permission denied | Insufficient file permissions | Check directory permissions |
| Wordlist missing | Incorrect path | Verify the file location |
| Connection refused | Target service is not listening | Check server status |

If port 8000 is already occupied, start the server on another port:

```bash
python3 -m http.server 8080
```

Then test:

```bash
curl -I http://127.0.0.1:8080
```

---

# 14. Completion Criteria

The lab is complete when:

- [ ] Your operating system is identified.
- [ ] Gobuster is installed and accessible.
- [ ] Required utilities are available.
- [ ] The workspace is created.
- [ ] A local test server is running.
- [ ] HTTP connectivity is verified.
- [ ] Your environment details are documented.
- [ ] You understand the authorization requirements.

**Next Lab:** `02_Installation_and_Verification.md`

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>05 — Practical Labs</em><br><br>
  Prepare • Practice • Verify • Improve
</p>

