

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 02 — Installation and Verification

---

## Lab Information

**Lab Number:** 02

**Category:** Installation and Configuration  
**Difficulty:** Beginner  
**Estimated Duration:** 25–35 Minutes  
**Tool:** Gobuster  
**Mode:** Multiple Modes  
**Lab Type:** Installation and Verification

---

# Table of Contents

1. Lab Objective
2. Installation Overview
3. Prerequisites
4. Linux Installation
5. Windows Installation
6. WSL Installation
7. Building from Source
8. Installation Verification
9. Version and Help Verification
10. Basic Functionality Test
11. Troubleshooting
12. Lab Tasks
13. Completion Criteria

---

# 1. Lab Objective

The objective of this lab is to install Gobuster and verify that it works correctly in your testing environment.

By the end of this lab, you should be able to:

- Install Gobuster using an appropriate method.
- Identify the installed version.
- Verify that the executable is accessible.
- Inspect available commands and options.
- Execute basic Gobuster functionality.
- Troubleshoot common installation problems.

---

# 2. Installation Overview

Gobuster is an open-source command-line tool written in Go.

There are several ways to install it:

| Method | Platform | Description |
|---|---|---|
| Go installation | Linux / Windows / macOS | Install using Go tooling |
| Precompiled binary | Linux / Windows / macOS | Download an official release |
| Package manager | Supported distributions | Install through available packages |
| Build from source | Linux / Windows / macOS | Compile the source code |

**Recommendation:** Use the official Gobuster repository and release information when choosing an installation method.

Official repository:

https://github.com/OJ/gobuster

Official releases:

https://github.com/OJ/gobuster/releases

---

# 3. Prerequisites

Before installation, verify the following:

- A supported operating system.
- Terminal or PowerShell access.
- Internet connectivity for downloading installation files.
- Appropriate permissions to install software.
- Go installed if using the Go installation method.

Check whether Go is available:

```bash
go version
```

If Go is installed, the command should display its version.

If the command is unavailable, install Go using the official instructions:

https://go.dev/doc/install

---

# 4. Linux Installation

There are multiple ways to install Gobuster on Linux.

## 4.1 Installation Using Go

Install Gobuster using the Go toolchain:

```bash
go install github.com/OJ/gobuster/v3@latest
```

This downloads the Gobuster source and builds the executable.

Go normally places installed executables in its configured binary directory.

Check the Go binary directory:

```bash
go env GOBIN
```

If this value is empty, the default location is generally:

```text
$HOME/go/bin
```

Check whether Gobuster exists:

```bash
ls -l ~/go/bin/gobuster
```

## 4.2 Configure PATH

If Gobuster is installed but the terminal cannot find it, add the Go binary directory to PATH.

For Bash:

```bash
echo 'export PATH="$PATH:$(go env GOPATH)/bin"' >> ~/.bashrc
```

Reload the shell configuration:

```bash
source ~/.bashrc
```

Check the executable:

```bash
which gobuster
```

## 4.3 Installation Using a Package Manager

Some Linux distributions provide Gobuster through their package repositories.

On Debian-based systems:

```bash
sudo apt update
sudo apt install gobuster
```

Verify:

```bash
gobuster version
```

**Version note:** Distribution repositories may contain an older release. Compare the installed version with the official release information.

---

# 5. Windows Installation

Gobuster can be installed and executed directly on Windows.

## 5.1 Install Go

Download Go from:

https://go.dev/dl/

Install the Windows version and restart PowerShell if necessary.

Verify:

```powershell
go version
```

## 5.2 Install Gobuster Using Go

Run:

```powershell
go install github.com/OJ/gobuster/v3@latest
```

Go installs the executable in its configured binary directory.

Check the Go environment:

```powershell
go env GOPATH
```

The default Go binary directory is usually:

```text
%USERPROFILE%\go\bin
```

## 5.3 Add Gobuster to PATH

If Gobuster cannot be executed directly, add the Go binary directory to the Windows user PATH.

Example PowerShell command:

```powershell
$goBin = Join-Path (go env GOPATH) "bin"
$userPath = [Environment]::GetEnvironmentVariable("Path", "User")

if (($userPath -split ';') -notcontains $goBin) {
    [Environment]::SetEnvironmentVariable(
        "Path",
        "$userPath;$goBin",
        "User"
    )
}
```

Open a new PowerShell session.

Verify:

```powershell
Get-Command gobuster
```

## 5.4 Verify Installation

```powershell
gobuster version
```

If the command is unavailable, check whether the executable exists:

```powershell
Get-ChildItem "$env:USERPROFILE\go\bin"
```

You can also execute it using its full path:

```powershell
& "$env:USERPROFILE\go\bin\gobuster.exe" version
```

---

# 6. WSL Installation

WSL provides a Linux environment within Windows.

The installation procedure is similar to a normal Linux installation.

## 6.1 Open WSL

From Windows PowerShell:

```powershell
wsl
```

Check the Linux distribution:

```bash
cat /etc/os-release
```

## 6.2 Install Go

On Ubuntu:

```bash
sudo apt update
sudo apt install golang-go
```

Verify:

```bash
go version
```

For the latest Go version, use the official Go installation instructions if the distribution package is outdated.

## 6.3 Install Gobuster

```bash
go install github.com/OJ/gobuster/v3@latest
```

## 6.4 Configure PATH

```bash
echo 'export PATH="$PATH:$(go env GOPATH)/bin"' >> ~/.bashrc
```

Reload:

```bash
source ~/.bashrc
```

Verify:

```bash
gobuster version
```

## 6.5 Windows and WSL Executable Differences

Windows and WSL have separate executable environments.

A Gobuster executable installed in Windows is not automatically available as a native Linux executable inside WSL.

Similarly, a Linux executable installed in WSL is not a Windows `.exe` file.

Choose one environment and keep its installation, wordlists, and results organized consistently.

---

# 7. Building from Source

Building from source is useful when you want to inspect the code or compile a specific version.

## 7.1 Clone the Repository

```bash
git clone https://github.com/OJ/gobuster.git
```

Enter the repository:

```bash
cd gobuster
```

## 7.2 Inspect the Project

```bash
ls
```

Review the project documentation:

```bash
cat README.md
```

## 7.3 Build the Application

Use the repository's documented build procedure.

For a Go project, a typical build command is:

```bash
go build
```

The exact build procedure may depend on the repository version and its directory structure.

## 7.4 Verify the Generated Binary

If the build succeeds, inspect the generated executable.

Linux:

```bash
ls -l
```

Windows PowerShell:

```powershell
Get-ChildItem
```

Execute the binary from its generated location.

**Important:** Building from source and installing with `go install` are different workflows. Follow the official repository instructions for the release you are using.

---

# 8. Installation Verification

After installation, verify that the executable is accessible.

## 8.1 Check Executable Location

Linux:

```bash
which gobuster
```

Windows PowerShell:

```powershell
Get-Command gobuster
```

## 8.2 Check Version

```bash
gobuster version
```

Record the displayed version.

## 8.3 Check General Help

```bash
gobuster --help
```

The help output should display the available commands and general usage information.

## 8.4 Check Directory Mode

```bash
gobuster dir --help
```

Verify that Directory Mode options are displayed.

## 8.5 Check DNS Mode

```bash
gobuster dns --help
```

Verify that DNS Mode options are displayed.

## 8.6 Check VHost Mode

```bash
gobuster vhost --help
```

Verify that VHost Mode options are displayed.

## 8.7 Check Fuzz Mode

```bash
gobuster fuzz --help
```

Verify that Fuzz Mode options are displayed.

Other modes can be checked using the same pattern.

---

# 9. Version and Help Verification

Gobuster releases may introduce changes to:

- Command-line flags.
- Default values.
- Mode behavior.
- Output formatting.
- Dependencies.
- Error handling.

For this reason, do not assume that a command from an older tutorial will work with every release.

Create an installation record:

```text
Gobuster Installation Record

Operating System:
Installation Method:
Gobuster Version:
Go Version:
Executable Location:
Installation Date:
```

Compare the installed release with:

https://github.com/OJ/gobuster/releases

Use the help output from your installed version as the primary reference for available command-line options.

---

# 10. Basic Functionality Test

Now verify that Gobuster can execute an actual enumeration command.

Use the local web server created in Lab 01.

## 10.1 Create a Test Wordlist

Linux:

```bash
mkdir -p ~/Gobuster-Lab/Wordlists
```

Create a small wordlist:

```bash
cat > ~/Gobuster-Lab/Wordlists/basic.txt << 'EOF'
admin
assets
api
missing
EOF
```

## 10.2 Start the Local Target

If the Python web server from Lab 01 is not running:

```bash
cd ~/Gobuster-Lab/Targets/local-web
```

Start the server from the directory containing your test website:

```bash
python3 -m http.server 8000
```

Keep this terminal open.

## 10.3 Execute the First Scan

Open another terminal:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/basic.txt
```

## 10.4 Expected Behavior

Gobuster should:

1. Connect to the local HTTP server.
2. Read candidate paths from the wordlist.
3. Send HTTP requests.
4. Analyze the responses.
5. Display results that match its configured detection criteria.

Because the local Python server serves files and directories, results may include paths such as:

```text
/admin
/assets
/api
```

The exact output depends on your directory structure and Gobuster version.

## 10.5 Save the Results

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/basic.txt \
  -o ~/Gobuster-Lab/Results/installation-test.txt
```

Verify the output file:

```bash
cat ~/Gobuster-Lab/Results/installation-test.txt
```

---

# 11. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| `go: command not found` | Go is not installed or PATH is incorrect | Verify Go installation |
| `gobuster: command not found` | Go binary directory is missing from PATH | Configure PATH |
| `permission denied` | Executable permission is missing | Inspect file permissions |
| Installation fails | Network or Go module issue | Check connectivity and Go configuration |
| Old Gobuster version | Package repository contains an older release | Compare official releases |
| Help command fails | Incorrect executable or installation | Reinstall or inspect binary |
| Local target unavailable | Python server is not running | Start the local server |
| Wordlist not found | Incorrect path | Verify the file location |
| No results displayed | Wordlist or target mismatch | Verify the test environment |

## 11.1 Verify Go Environment

```bash
go env GOPATH
go env GOBIN
go env GOMODCACHE
```

These commands help identify Go installation and executable locations.

## 11.2 Verify PATH

Linux:

```bash
echo "$PATH"
```

Windows PowerShell:

```powershell
$env:Path
```

## 11.3 Recheck the Installation

```bash
gobuster version
gobuster --help
```

If these commands work, the installation is accessible.

---

# 12. Lab Tasks

Complete the following tasks.

## Task 1 — Identify Installation Method

Document how Gobuster was installed:

- Go installation
- Precompiled binary
- Package manager
- Build from source

## Task 2 — Verify the Executable

Run:

```bash
gobuster version
```

Record the output.

## Task 3 — Inspect Available Modes

Run:

```bash
gobuster --help
```

Identify the available enumeration modes.

## Task 4 — Inspect Mode-Specific Help

Run:

```bash
gobuster dir --help
gobuster dns --help
gobuster vhost --help
gobuster fuzz --help
```

Identify at least three options from each mode.

## Task 5 — Perform a Local Test

Run a basic Directory Mode scan against your local web server.

## Task 6 — Save Results

Use the output option to save the scan results.

## Task 7 — Record Installation Details

Complete:

```text
Operating System:
Gobuster Version:
Go Version:
Installation Method:
Executable Location:
Primary Terminal:
Installation Status:
```

---

# 13. Completion Criteria

The lab is complete when:

- [ ] Gobuster is installed.
- [ ] The executable is accessible.
- [ ] The version command works.
- [ ] General help is accessible.
- [ ] Mode-specific help is accessible.
- [ ] A local test scan executes successfully.
- [ ] Scan output can be saved.
- [ ] Installation details are documented.

**Next Lab:** `03_First_Gobuster_Scan.md`

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>05 — Practical Labs</em><br><br>
  Install • Configure • Verify • Practice
</p>

