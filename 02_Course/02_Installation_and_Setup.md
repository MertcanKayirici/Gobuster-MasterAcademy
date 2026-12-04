# Gobuster Master Academy

# Course 02

# Installation and Setup

---

## Course Information

**Course Number:** 02

**Difficulty:** Beginner

**Estimated Reading Time:** 45–60 Minutes

**Prerequisites:** Basic command-line knowledge

**Tool:** Gobuster

**Category:** Installation and Environment Configuration

---

# Table of Contents

1. Installation Overview
2. System Requirements
3. Installing Gobuster on Kali Linux
4. Installing Gobuster on Debian and Ubuntu
5. Installing Gobuster with Go
6. Installing from Precompiled Binaries
7. Installing with Docker
8. Installing on Windows
9. Verifying the Installation
10. Understanding the Gobuster Environment
11. Wordlist Setup
12. Updating Gobuster
13. Uninstalling Gobuster
14. Common Installation Problems
15. Initial Configuration and Lab Preparation
16. Summary

---

# 1. Installation Overview

Before using Gobuster, you need a working installation and a properly configured environment.

Gobuster is written in Go and can be installed through several methods.

The appropriate method depends on your operating system, existing development tools, and preferred workflow.

## Available Installation Methods

| Method | Description | Recommended For |
|---|---|---|
| APT | Install through the Linux package manager | Kali, Debian, Ubuntu |
| Go Install | Compile and install using Go | Developers and security learners |
| Binary Release | Download a precompiled executable | Users who want a ready-to-run binary |
| Docker | Run Gobuster inside a container | Isolated environments |
| Homebrew | Install through Homebrew | macOS and supported Linux systems |

## Which Method Should You Choose?

For this academy:

- **Kali Linux:** APT is the easiest starting point.
- **Ubuntu / Debian:** APT or Go installation.
- **Windows:** Precompiled binary or WSL.
- **macOS:** Homebrew or Go installation.
- **Docker:** Useful when you want an isolated runtime.

We will examine each method.

---

# 2. System Requirements

Gobuster does not require particularly powerful hardware.

Its primary requirements are related to the operating system, executable availability, and network connectivity.

## 2.1 Operating System

Gobuster can run on supported operating systems, including:

- Linux
- Windows
- macOS

Precompiled binaries are available for multiple operating systems and processor architectures.

## 2.2 Go Requirement

When installing Gobuster through Go or building it from source, Go must be installed.

The current upstream installation instructions require:

**Go 1.24 or newer.**

Check the installed version:

```bash
go version
```

Example:

```text
go version go1.24.0 linux/amd64
```

The version shown above is an example.

If Go is not installed or your version is too old, install a compatible release before continuing.

## 2.3 Basic Requirements

| Requirement | Purpose |
|---|---|
| Supported OS | Runs Gobuster |
| Terminal | Executes commands |
| Network connectivity | Communicates with target services |
| Wordlist | Supplies candidate values |
| Go 1.24+ | Required for the current Go installation method |
| Sufficient permissions | Allows installation and execution |

---

# 3. Installing Gobuster on Kali Linux

Kali Linux provides Gobuster through its package repositories.

This is one of the simplest installation methods.

## Step 1 — Update Package Information

Open your terminal:

```bash
sudo apt update
```

This refreshes the package information available to APT.

## Step 2 — Install Gobuster

Run:

```bash
sudo apt install gobuster
```

Confirm the installation when prompted.

## Step 3 — Verify the Installation

Run:

```bash
gobuster version
```

You can also inspect the help output:

```bash
gobuster --help
```

## Step 4 — Check Available Commands

Run:

```bash
gobuster help
```

You should see the available enumeration modes.

Examples include:

```text
dir
dns
vhost
fuzz
tftp
s3
gcs
```

The exact output depends on the installed version.

## Kali Installation Summary

```bash
sudo apt update
sudo apt install gobuster

gobuster version
gobuster help
```

<text color="secondary" size="sm">Note: The Kali package version may not always match the newest upstream release.</text>

---

# 4. Installing Gobuster on Debian and Ubuntu

Gobuster can also be installed on Debian-based distributions using APT when the package is available in the configured repositories.

## Step 1 — Update the Package Index

```bash
sudo apt update
```

## Step 2 — Install Gobuster

```bash
sudo apt install gobuster
```

## Step 3 — Verify

```bash
gobuster version
```

## If the Package Is Unavailable

The package may not be available in your configured repositories.

You can use the Go installation method instead.

Before installing additional repositories or downloading third-party packages, verify their source and authenticity.

---

# 5. Installing Gobuster with Go

Installing Gobuster through Go is the recommended upstream installation method.

This method retrieves the Gobuster module and builds its executable.

## Step 1 — Install Go

Install Go using the official installation instructions:

https://go.dev/doc/install

After installation, open a new terminal and verify:

```bash
go version
```

Make sure the version meets the current Gobuster requirement.

## Step 2 — Install Gobuster

Run:

```bash
go install github.com/OJ/gobuster/v3@latest
```

This command:

- Downloads the Gobuster module.
- Resolves its dependencies.
- Builds the executable.
- Installs the executable into Go's binary directory.

## Step 3 — Find the Go Binary Directory

Run:

```bash
go env GOPATH
```

The default Linux Go workspace is commonly:

```text
/home/username/go
```

The executable is normally installed inside:

```text
/home/username/go/bin
```

The exact location depends on your Go configuration.

## Step 4 — Add Go's Binary Directory to PATH

For Bash users:

```bash
echo 'export PATH="$PATH:$(go env GOPATH)/bin"' >> ~/.bashrc
```

Reload the shell configuration:

```bash
source ~/.bashrc
```

For Zsh users, update `~/.zshrc` instead:

```bash
echo 'export PATH="$PATH:$(go env GOPATH)/bin"' >> ~/.zshrc
```

Then run:

```bash
source ~/.zshrc
```

## Step 5 — Verify Gobuster

```bash
gobuster version
```

If the command works, the executable is available through your PATH.

## Complete Go Installation

```bash
go version

go install github.com/OJ/gobuster/v3@latest

echo 'export PATH="$PATH:$(go env GOPATH)/bin"' >> ~/.bashrc

source ~/.bashrc

gobuster version
```

**Important:** The Go installation method can install a newer version than your Linux distribution's package repository.

Official source:

https://github.com/OJ/gobuster

---

# 6. Installing from Precompiled Binaries

If you do not want to install Go or compile Gobuster, you can use a precompiled binary.

The official GitHub Releases page provides downloadable builds.

## Step 1 — Open the Releases Page

https://github.com/OJ/gobuster/releases

Select the release appropriate for your operating system and architecture.

## Step 2 — Choose the Correct Binary

Consider:

- Operating system.
- CPU architecture.
- Release version.

For example:

| Environment | Typical Architecture |
|---|---|
| Modern Windows PC | Windows AMD64 |
| Modern Linux PC | Linux AMD64 |
| ARM-based Linux | Linux ARM64 |
| Apple Silicon Mac | Darwin ARM64 |
| Intel Mac | Darwin AMD64 |

Always check the release asset names and available architectures.

## Step 3 — Extract the Archive

On Linux, an archive can commonly be extracted using:

```bash
unzip gobuster-linux-amd64.zip
```

The filename above is illustrative. Use the actual downloaded filename.

## Step 4 — Make the Binary Executable

On Linux:

```bash
chmod +x gobuster
```

## Step 5 — Test the Binary

```bash
./gobuster version
```

If you want to execute Gobuster from any directory, place the binary in a directory included in your PATH.

For example:

```bash
sudo install -m 755 gobuster /usr/local/bin/gobuster
```

Then:

```bash
gobuster version
```

**Security note:** Download executable files only from the official project release page. Verify release checksums or signatures when the project provides them.

---

# 7. Installing with Docker

Docker provides another way to run Gobuster without installing its executable directly on the host operating system.

The official project publishes a container image.

## Step 1 — Verify Docker

```bash
docker --version
```

Make sure the Docker service is available.

## Step 2 — Download the Image

```bash
docker pull ghcr.io/oj/gobuster:latest
```

This downloads the latest published image.

## Step 3 — Display Gobuster Help

```bash
docker run --rm ghcr.io/oj/gobuster:latest --help
```

The `--rm` option removes the temporary container after execution.

## Step 4 — Run a Directory Enumeration Example

For a controlled lab target:

```bash
docker run --rm ghcr.io/oj/gobuster:latest \
  dir \
  -u http://192.0.2.10 \
  -w /wordlists/common.txt
```

This command demonstrates the structure, but the wordlist must exist inside the container.

A local wordlist is not automatically available inside Docker.

## Step 5 — Mount a Local Wordlist

Use a bind mount:

```bash
docker run --rm \
  -v "$(pwd)/wordlists:/wordlists:ro" \
  ghcr.io/oj/gobuster:latest \
  dir \
  -u http://192.0.2.10 \
  -w /wordlists/common.txt
```

Explanation:

| Component | Purpose |
|---|---|
| `docker run` | Starts a container |
| `--rm` | Removes the container after execution |
| `-v` | Mounts a host directory |
| `:ro` | Mounts the directory as read-only |
| `ghcr.io/oj/gobuster:latest` | Official Gobuster image |
| `dir` | Selects directory mode |
| `-u` | Specifies the target |
| `-w` | Specifies the container-side wordlist path |

**Important:** Docker does not automatically share the host filesystem with the container. Files must be mounted or otherwise made available explicitly.

Official image:

https://github.com/OJ/gobuster/pkgs/container/gobuster

---

# 8. Installing on Windows

Gobuster can run natively on Windows using a precompiled Windows executable.

Alternatively, Windows users can run Gobuster through WSL.

## Method A — Windows Binary

### Step 1 — Download the Release

Open:

https://github.com/OJ/gobuster/releases

Download the Windows binary that matches your system architecture.

### Step 2 — Extract the Archive

Extract the downloaded archive.

You should find an executable similar to:

```text
gobuster.exe
```

### Step 3 — Open PowerShell

Navigate to the directory containing the executable:

```powershell
cd C:\Tools\Gobuster
```

### Step 4 — Verify

```powershell
.\gobuster.exe version
```

Display the help menu:

```powershell
.\gobuster.exe --help
```

### Step 5 — Configure PATH (Optional)

You can add the Gobuster directory to your Windows PATH environment variable.

After updating PATH, open a new terminal.

You should then be able to execute:

```powershell
gobuster version
```

## Method B — Windows Subsystem for Linux

If WSL Ubuntu is installed, you can install Gobuster inside the Linux environment.

Open your WSL terminal:

```bash
sudo apt update
sudo apt install gobuster
```

Verify:

```bash
gobuster version
```

You can also use the Go installation method inside WSL.

**Important:** A Windows executable and a Linux executable are different binaries. Install the version that matches the environment in which you intend to run Gobuster.

---

# 9. Verifying the Installation

After installation, verify that Gobuster is working correctly.

## 9.1 Check the Version

```bash
gobuster version
```

This displays the installed version.

## 9.2 Display General Help

```bash
gobuster --help
```

This displays the application's general usage information.

## 9.3 Display Available Modes

```bash
gobuster help
```

Review the available commands.

## 9.4 Check Directory Mode

```bash
gobuster help dir
```

This displays directory-mode options.

## 9.5 Check DNS Mode

```bash
gobuster help dns
```

## 9.6 Check Virtual Host Mode

```bash
gobuster help vhost
```

## Verification Checklist

| Check | Expected Result |
|---|---|
| `gobuster version` | Version information |
| `gobuster --help` | General help |
| `gobuster help` | Available modes |
| `gobuster help dir` | Directory-mode help |
| `gobuster help dns` | DNS-mode help |
| `gobuster help vhost` | Virtual host-mode help |

If these commands work, the basic installation is ready.

---

# 10. Understanding the Gobuster Environment

Understanding where Gobuster is installed helps prevent common execution problems.

## 10.1 Executable Location

Find the executable:

```bash
which gobuster
```

This displays the path of the executable selected by your shell.

Another useful command is:

```bash
command -v gobuster
```

## 10.2 Inspect PATH

Run:

```bash
echo "$PATH"
```

PATH contains directories that the shell searches when executing commands.

If Gobuster exists but its directory is not included in PATH, the shell may not recognize the command.

## 10.3 Check Go Environment

If you installed Gobuster with Go:

```bash
go env GOPATH
go env GOBIN
go env GOMODCACHE
```

These commands display important Go environment paths.

## 10.4 Multiple Gobuster Installations

You may accidentally have more than one Gobuster installation.

For example:

- APT installation.
- Go installation.
- Manually downloaded binary.

Check:

```bash
which -a gobuster
```

This helps identify multiple executables available through PATH.

If different versions are installed, verify which one is being executed before troubleshooting.

---

# 11. Wordlist Setup

Gobuster requires a wordlist for most enumeration operations.

A correctly installed application may still fail to run a scan if the specified wordlist does not exist.

## 11.1 Check Available Wordlists

On Kali Linux, wordlists may be available under:

```text
/usr/share/wordlists/
```

List the directory:

```bash
ls /usr/share/wordlists/
```

## 11.2 Check the DIRB Wordlist Directory

A commonly used location is:

```text
/usr/share/wordlists/dirb/
```

Inspect it:

```bash
ls /usr/share/wordlists/dirb/
```

If the directory exists, you may find:

```text
common.txt
```

## 11.3 Check a Wordlist File

Use:

```bash
ls -l /usr/share/wordlists/dirb/common.txt
```

If the file exists, you can reference it in a Gobuster command.

## 11.4 Install SecLists

SecLists is a widely used collection of security testing wordlists.

On Kali Linux, it can be installed through APT:

```bash
sudo apt install seclists
```

A commonly used directory is:

```text
/usr/share/seclists/
```

Inspect its contents:

```bash
ls /usr/share/seclists/
```

## 11.5 Create a Custom Wordlist

You can create a simple wordlist for a local lab:

```bash
mkdir -p ~/gobuster-lab/wordlists
```

Create a file:

```bash
nano ~/gobuster-lab/wordlists/custom.txt
```

Add:

```text
admin
login
dashboard
uploads
backup
api
```

Save the file.

Check its contents:

```bash
cat ~/gobuster-lab/wordlists/custom.txt
```

Verify that the file is accessible:

```bash
test -r ~/gobuster-lab/wordlists/custom.txt && echo "Wordlist is readable"
```

---

# 12. Updating Gobuster

Keeping Gobuster updated helps ensure that you have access to newer features, fixes, and improvements.

The update procedure depends on the installation method.

## 12.1 Update Through APT

For Kali, Debian, or Ubuntu:

```bash
sudo apt update
sudo apt upgrade gobuster
```

The available version depends on your configured repositories.

## 12.2 Update Through Go

If you installed Gobuster using Go:

```bash
go install github.com/OJ/gobuster/v3@latest
```

This installs the latest version available from the module source.

Verify:

```bash
gobuster version
```

## 12.3 Update Through Docker

Pull the latest image:

```bash
docker pull ghcr.io/oj/gobuster:latest
```

The next container execution will use the newly downloaded image.

## 12.4 Update a Binary Release

Download the newer binary from:

https://github.com/OJ/gobuster/releases

Replace the old executable after verifying the new release.

---

# 13. Uninstalling Gobuster

The uninstall procedure also depends on the installation method.

## 13.1 Remove an APT Installation

```bash
sudo apt remove gobuster
```

To remove its package configuration files as well:

```bash
sudo apt purge gobuster
```

## 13.2 Remove a Go Installation

Find the Go binary directory:

```bash
go env GOBIN
go env GOPATH
```

If `GOBIN` is empty, the default binary directory is generally:

```text
$(go env GOPATH)/bin
```

Remove the executable:

```bash
rm "$(go env GOPATH)/bin/gobuster"
```

If you configured a custom `GOBIN`, use that location instead.

## 13.3 Remove a Manual Binary

Delete the executable from the directory where you installed it.

For example:

```bash
sudo rm /usr/local/bin/gobuster
```

Only execute this command if that is the location of your manually installed Gobuster binary.

## 13.4 Remove the Docker Image

List downloaded images:

```bash
docker images
```

Remove the Gobuster image:

```bash
docker rmi ghcr.io/oj/gobuster:latest
```

Docker may prevent removal if containers or other references still depend on the image.

---

# 14. Common Installation Problems

Installation problems can occur because of PATH configuration, outdated Go versions, missing permissions, or incorrect binaries.

## 14.1 `gobuster: command not found`

**Possible cause:**

The executable directory is not included in PATH.

**Solution:**

Check the executable location:

```bash
go env GOPATH
```

Add the Go binary directory to PATH:

```bash
export PATH="$PATH:$(go env GOPATH)/bin"
```

Test:

```bash
gobuster version
```

If this works, add the PATH configuration to your shell startup file.

## 14.2 Go Version Is Too Old

**Possible cause:**

The installed Go version does not meet the current Gobuster requirements.

Check:

```bash
go version
```

**Solution:**

Install a compatible Go release using:

https://go.dev/doc/install

Then retry:

```bash
go install github.com/OJ/gobuster/v3@latest
```

## 14.3 Permission Denied

**Possible cause:**

The executable does not have permission to run.

Check:

```bash
ls -l gobuster
```

If appropriate, add executable permission:

```bash
chmod +x gobuster
```

## 14.4 Wordlist Not Found

**Possible cause:**

The specified wordlist path is incorrect or the file does not exist.

Check:

```bash
ls -l /path/to/wordlist.txt
```

Use the actual path to your wordlist.

## 14.5 Docker Cannot Find the Wordlist

**Possible cause:**

The wordlist exists on the host but is not mounted into the container.

**Solution:**

Mount the directory:

```bash
docker run --rm \
  -v "$(pwd)/wordlists:/wordlists:ro" \
  ghcr.io/oj/gobuster:latest \
  dir -u http://192.0.2.10 -w /wordlists/common.txt
```

## 14.6 Different Version Than Expected

**Possible cause:**

Multiple Gobuster installations exist.

Check:

```bash
which -a gobuster
```

Then inspect each executable and verify which version your shell uses.

## 14.7 Installation Fails During Go Download

**Possible causes:**

- Internet connectivity problems.
- Go module proxy issues.
- An incompatible Go version.
- Temporary repository availability problems.

Check:

```bash
go version
go env GOPROXY
```

Retry the installation after confirming network connectivity and Go compatibility.

---

# 15. Initial Configuration and Lab Preparation

Before starting practical enumeration exercises, prepare a consistent working environment.

## 15.1 Create a Project Directory

```bash
mkdir -p ~/gobuster-lab
```

Create additional directories:

```bash
mkdir -p ~/gobuster-lab/wordlists
mkdir -p ~/gobuster-lab/results
mkdir -p ~/gobuster-lab/notes
```

Your structure should look like this:

```text
gobuster-lab/
│
├── wordlists/
│   └── custom.txt
│
├── results/
│
└── notes/
```

## 15.2 Prepare a Custom Wordlist

```bash
nano ~/gobuster-lab/wordlists/custom.txt
```

Add:

```text
admin
login
dashboard
uploads
backup
api
```

## 15.3 Verify the Environment

Run:

```bash
gobuster version
```

Then:

```bash
gobuster help
```

Check the wordlist:

```bash
cat ~/gobuster-lab/wordlists/custom.txt
```

## 15.4 Prepare a Legal Practice Target

Use a local web application or an intentionally vulnerable training environment that you control.

For this academy, the documentation-only address `192.0.2.10` is used in example commands.

It is not a real practice target.

Before performing an actual scan, replace it with the address of your own authorized lab service.

## 15.5 Initial Lab Checklist

- [ ] Gobuster installed.
- [ ] Version verified.
- [ ] Help menu reviewed.
- [ ] Required enumeration modes identified.
- [ ] Wordlist directory created.
- [ ] Custom wordlist prepared.
- [ ] Results directory created.
- [ ] Authorized lab target prepared.

---

# 16. Summary

Gobuster can be installed through several methods, including APT, Go, precompiled binaries, and Docker.

The best installation method depends on your operating system and workflow.

For this academy, it is important to understand not only how to install Gobuster but also how to verify its executable, configure PATH, manage wordlists, and troubleshoot common problems.

A correctly configured environment makes the practical lessons easier to follow.

---

# Final Key Takeaways

✓ Gobuster is written in Go.

✓ The current upstream Go installation instructions require Go 1.24 or newer.

✓ Kali Linux provides Gobuster through APT.

✓ `go install` is the recommended upstream installation method.

✓ Precompiled binaries are available through GitHub Releases.

✓ Docker provides an isolated execution environment.

✓ PATH configuration determines whether the shell can find the executable.

✓ Most enumeration operations require an appropriate wordlist.

✓ Different installation methods may provide different versions.

✓ Always verify the installation before beginning practical exercises.

---

# What's Next?

In the next lesson, you will learn:

- Gobuster's internal architecture.
- Main application components.
- Mode-based architecture.
- Wordlist processing.
- Concurrent execution.
- Request generation.
- Response processing.
- Result filtering.
- Output handling.

**Next Lesson:** `03_Gobuster_Architecture.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Official Gobuster Releases](https://github.com/OJ/gobuster/releases)
- [Official Go Installation Documentation](https://go.dev/doc/install)
- [Kali Linux Gobuster Package](https://www.kali.org/tools/gobuster/)
- [Official Gobuster Container Images](https://github.com/OJ/gobuster/pkgs/container/gobuster)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Improve
</p>