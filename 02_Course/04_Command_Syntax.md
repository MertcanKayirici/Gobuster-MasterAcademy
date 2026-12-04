# Gobuster Master Academy

# Course 04

# Command Syntax

---

## Course Information

**Course Number:** 04

**Difficulty:** Beginner

**Estimated Reading Time:** 40–50 Minutes

**Prerequisites:** Basic command-line knowledge and familiarity with Gobuster installation

**Tool:** Gobuster

**Category:** Command-Line Fundamentals

---

# Table of Contents

1. Introduction to Gobuster Command Syntax
2. General Command Structure
3. Understanding Command Components
4. Selecting an Enumeration Mode
5. Global Flags and Mode-Specific Flags
6. Short Flags and Long Flags
7. Required and Optional Arguments
8. Understanding Flag Values
9. Reading Command Help
10. Building Your First Commands
11. Command-Line Argument Order
12. Common Syntax Mistakes
13. Practical Exercises
14. Summary

---

# 1. Introduction to Gobuster Command Syntax

Gobuster is a command-line security tool.

To use it effectively, you must understand how its commands are structured and how arguments are passed to the application.

A Gobuster command generally consists of:

- The executable name.
- An enumeration mode.
- Options and flags.
- Values associated with those options.

Each component has a specific responsibility.

Understanding this structure allows you to construct commands without memorizing every possible combination.

## Learning Objectives

After completing this lesson, you should be able to:

- Understand the general Gobuster command structure.
- Identify the selected enumeration mode.
- Distinguish global flags from mode-specific flags.
- Understand short and long flag formats.
- Identify required and optional arguments.
- Read command-line help.
- Construct valid Gobuster commands.
- Recognize common syntax errors.

---

# 2. General Command Structure

The general Gobuster command structure is:

```bash
gobuster <mode> [options]
```

Where:

| Component | Description |
|---|---|
| `gobuster` | Application executable |
| `<mode>` | Enumeration mode |
| `[options]` | Configuration flags and their values |

For example:

```bash
gobuster dir -u https://example.com -w wordlist.txt
```

This command selects directory enumeration mode and supplies a target URL and wordlist.

## Another Example

```bash
gobuster dns -do example.com -w subdomains.txt
```

This command selects DNS enumeration mode.

The important difference is the selected mode and the options required by that mode.

---

# 3. Understanding Command Components

Let's break down a complete command.

```bash
gobuster dir -u https://example.com -w wordlist.txt -t 20 -o results.txt
```

## Component Breakdown

| Component | Value | Purpose |
|---|---|---|
| Executable | `gobuster` | Starts the application |
| Mode | `dir` | Selects directory enumeration |
| Target flag | `-u` | Specifies the target URL |
| Target value | `https://example.com` | Identifies the target |
| Wordlist flag | `-w` | Specifies the wordlist |
| Wordlist value | `wordlist.txt` | Identifies the wordlist file |
| Thread flag | `-t` | Configures concurrency |
| Thread value | `20` | Sets the worker count |
| Output flag | `-o` | Specifies an output file |
| Output value | `results.txt` | Identifies the output destination |

## Understanding the Structure

The command can be represented as:

```text
gobuster
   |
   v
  dir
   |
   +---- -u https://example.com
   |
   +---- -w wordlist.txt
   |
   +---- -t 20
   |
   +---- -o results.txt
```

Each option modifies how the selected mode operates.

---

# 4. Selecting an Enumeration Mode

The mode determines what kind of enumeration Gobuster performs.

A mode is generally the first positional argument after the executable.

## Common Modes

| Mode | Purpose |
|---|---|
| `dir` | Directory and file enumeration |
| `dns` | DNS subdomain enumeration |
| `vhost` | Virtual host enumeration |
| `fuzz` | Fuzzing custom request positions |
| `s3` | Amazon S3 bucket enumeration |
| `gcs` | Google Cloud Storage enumeration |
| `tftp` | TFTP enumeration |

The exact modes available depend on the installed Gobuster version.

## Directory Mode

```bash
gobuster dir -u https://example.com -w wordlist.txt
```

Use this mode when testing web paths on an authorized target.

## DNS Mode

```bash
gobuster dns -do example.com -w subdomains.txt
```

Use this mode when discovering possible subdomains.

## Virtual Host Mode

```bash
gobuster vhost -u https://example.com -w hosts.txt
```

Use this mode to test candidate virtual hostnames.

## Fuzzing Mode

```bash
gobuster fuzz -u https://example.com/FUZZ -w wordlist.txt
```

Use this mode to replace a designated position in a request with candidate values.

## Important

Modes are not interchangeable.

Each mode has its own configuration requirements and behavior.

Always inspect the selected mode's help output before constructing a complex command.

---

# 5. Global Flags and Mode-Specific Flags

Gobuster provides options that apply across the application and options that are specific to individual modes.

## 5.1 Global Flags

Global flags configure behavior shared by the application.

Examples include:

| Flag | Purpose |
|---|---|
| `-h`, `--help` | Display help |
| `-q`, `--quiet` | Reduce nonessential output |
| `-v`, `--verbose` | Enable verbose output |
| `--debug` | Enable debug information |
| `-o`, `--output` | Specify an output file |
| `-t`, `--threads` | Configure concurrent workers |
| `--delay` | Configure a delay between requests |
| `--no-progress` | Disable progress output |

The exact availability and behavior of flags should be checked against the installed version.

## 5.2 Mode-Specific Flags

Mode-specific flags configure an individual enumeration mode.

Examples:

| Mode | Flag | Purpose |
|---|---|---|
| DIR | `-u` | Target URL |
| DIR | `-w` | Wordlist |
| DNS | `-do` | Domain to enumerate |
| DNS | `-r` | Enable DNS recursion |
| VHOST | `-u` | Target URL |
| FUZZ | `-u` | Target URL containing a fuzzing position |

A flag can have different meanings depending on the selected mode.

For example, `-u` is used to specify a URL in HTTP-based modes, while DNS mode uses `-do` to specify the domain.

## 5.3 Why This Distinction Matters

Consider:

```bash
gobuster dir -u https://example.com -w wordlist.txt
```

The `dir` mode determines how the options are interpreted.

A command that is valid for directory enumeration may not be valid for DNS enumeration.

---

# 6. Short Flags and Long Flags

Many Gobuster options have two representations.

- Short form: Usually one or two characters preceded by `-`.
- Long form: A descriptive name preceded by `--`.

## Examples

| Short Form | Long Form |
|---|---|
| `-h` | `--help` |
| `-q` | `--quiet` |
| `-v` | `--verbose` |
| `-t` | `--threads` |
| `-o` | `--output` |
| `-w` | `--wordlist` |

## Short Form Example

```bash
gobuster dir -u https://example.com -w wordlist.txt -t 10
```

## Long Form Example

```bash
gobuster dir --url https://example.com --wordlist wordlist.txt --threads 10
```

Both commands express the same general configuration.

## Why Use Long Flags?

Long flags are often easier to understand when reading complex commands.

For example:

```bash
gobuster dir -u https://example.com -w wordlist.txt -t 20
```

Compared with:

```bash
gobuster dir --url https://example.com --wordlist wordlist.txt --threads 20
```

The second command makes the purpose of each option more explicit.

## Recommendation

Use short flags when writing quick commands.

Use long flags when documenting complex commands or sharing them with other people.

---

# 7. Required and Optional Arguments

Some options are necessary for a mode to execute successfully.

Other options modify behavior but are not mandatory.

## 7.1 Required Arguments

For a basic directory enumeration command, the important inputs include:

- Target URL.
- Wordlist.

Example:

```bash
gobuster dir -u https://example.com -w wordlist.txt
```

Without the required configuration, Gobuster may display an error or help information instead of executing the operation.

## 7.2 Optional Arguments

Optional flags modify execution behavior.

Examples:

```bash
-t 20
-o results.txt
-q
-v
```

A basic command can work without all of these options.

## 7.3 Example Comparison

Basic command:

```bash
gobuster dir -u https://example.com -w wordlist.txt
```

Command with additional configuration:

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -t 20 \
  -o results.txt \
  --no-progress
```

The second command provides additional execution and output configuration.

---

# 8. Understanding Flag Values

A flag can work in different ways depending on its expected value.

Understanding these differences helps prevent command-line errors.

## 8.1 String Values

String options receive text.

Example:

```bash
gobuster dir -u https://example.com -w wordlist.txt
```

Here:

- `https://example.com` is a string.
- `wordlist.txt` is a file path represented as a string.

## 8.2 Integer Values

Some flags require numeric values.

Example:

```bash
gobuster dir -u https://example.com -w wordlist.txt -t 20
```

Here, `20` configures the worker count.

## 8.3 Boolean Flags

Boolean flags enable or disable a behavior.

Example:

```bash
gobuster dir -u https://example.com -w wordlist.txt -q
```

The `-q` flag enables quiet mode.

A boolean flag generally does not require a separate value.

## 8.4 File Path Values

Some options require an existing file or a valid output path.

Example:

```bash
gobuster dir -u https://example.com -w /usr/share/wordlists/dirb/common.txt
```

The specified wordlist must exist and be readable.

---

# 9. Reading Command Help

The help system is one of the most important features for learning Gobuster.

Instead of memorizing every option, you can inspect the available commands whenever necessary.

## 9.1 General Help

```bash
gobuster --help
```

This displays general application usage and available modes.

## 9.2 Mode List

```bash
gobuster help
```

This displays the available command modes.

## 9.3 Directory Mode Help

```bash
gobuster help dir
```

This displays directory-specific options.

## 9.4 DNS Mode Help

```bash
gobuster help dns
```

This displays DNS-specific options.

## 9.5 Virtual Host Mode Help

```bash
gobuster help vhost
```

This displays virtual host-specific options.

## 9.6 Fuzzing Mode Help

```bash
gobuster help fuzz
```

This displays fuzzing-specific options.

## Reading Help Effectively

When examining help output, look for:

1. Usage syntax.
2. Required arguments.
3. Optional flags.
4. Default values.
5. Flag descriptions.
6. Accepted value types.
7. Examples.

This is a skill you will use throughout the academy.

---

# 10. Building Your First Commands

Now let's construct commands step by step.

The examples below use documentation-only IP address `192.0.2.10`.

Replace it with a service in your own authorized lab before running an actual scan.

## Example 1 — Basic Directory Enumeration

```bash
gobuster dir -u http://192.0.2.10 -w wordlist.txt
```

Breakdown:

- `gobuster`: Start the application.
- `dir`: Select directory mode.
- `-u`: Specify the target URL.
- `-w`: Specify the wordlist.

## Example 2 — Configure Threads

```bash
gobuster dir -u http://192.0.2.10 -w wordlist.txt -t 20
```

The command configures 20 concurrent workers.

## Example 3 — Save Results

```bash
gobuster dir -u http://192.0.2.10 -w wordlist.txt -o results.txt
```

The results are written to `results.txt`.

## Example 4 — Quiet Mode

```bash
gobuster dir -u http://192.0.2.10 -w wordlist.txt -q
```

This reduces nonessential terminal output.

## Example 5 — Verbose Mode

```bash
gobuster dir -u http://192.0.2.10 -w wordlist.txt -v
```

This provides more detailed output.

## Example 6 — Combine Multiple Options

```bash
gobuster dir \
  -u http://192.0.2.10 \
  -w wordlist.txt \
  -t 20 \
  -o results.txt \
  -q
```

This command combines:

- Target configuration.
- Wordlist configuration.
- Worker configuration.
- Output configuration.
- Quiet mode.

---

# 11. Command-Line Argument Order

Gobuster commands should follow the expected command structure.

The mode must be identified correctly, and options must be supplied in a format accepted by the selected command.

For example:

```bash
gobuster dir -u https://example.com -w wordlist.txt
```

This is a standard command structure.

## 11.1 Multi-Line Commands

On Linux shells, the backslash (`\`) can split a long command across multiple lines.

Example:

```bash
gobuster dir \
  -u https://example.com \
  -w wordlist.txt \
  -t 10
```

The shell treats this as one command.

## 11.2 Windows PowerShell

PowerShell uses the backtick character for line continuation.

Example:

```powershell
gobuster.exe dir `
  -u https://example.com `
  -w wordlist.txt `
  -t 10
```

Alternatively, place the entire command on one line.

## 11.3 Quoting Values

Paths containing spaces should be quoted.

Example:

```bash
gobuster dir -u https://example.com -w "/home/user/My Wordlists/common.txt"
```

Without quotes, the shell may interpret the path as multiple separate arguments.

---

# 12. Common Syntax Mistakes

Incorrect syntax can prevent Gobuster from executing.

Understanding common mistakes makes troubleshooting easier.

## Mistake 1 — Missing Mode

Incorrect:

```bash
gobuster -u https://example.com -w wordlist.txt
```

Correct:

```bash
gobuster dir -u https://example.com -w wordlist.txt
```

The enumeration mode must be selected.

## Mistake 2 — Missing Target Value

Incorrect:

```bash
gobuster dir -u -w wordlist.txt
```

Correct:

```bash
gobuster dir -u https://example.com -w wordlist.txt
```

The URL flag requires a target value.

## Mistake 3 — Missing Wordlist Value

Incorrect:

```bash
gobuster dir -u https://example.com -w
```

Correct:

```bash
gobuster dir -u https://example.com -w wordlist.txt
```

The wordlist flag requires a file path or supported input source.

## Mistake 4 — Using the Wrong Mode-Specific Flag

Incorrect:

```bash
gobuster dns -u https://example.com -w wordlist.txt
```

Correct:

```bash
gobuster dns -do example.com -w wordlist.txt
```

DNS mode uses its own target configuration.

## Mistake 5 — Invalid Numeric Value

Incorrect:

```bash
gobuster dir -u https://example.com -w wordlist.txt -t twenty
```

Correct:

```bash
gobuster dir -u https://example.com -w wordlist.txt -t 20
```

The thread option expects a numeric value.

## Mistake 6 — Incorrect File Path

Incorrect:

```bash
gobuster dir -u https://example.com -w missing.txt
```

Correct:

```bash
gobuster dir -u https://example.com -w /path/to/existing-wordlist.txt
```

The file must exist and be readable.

## Mistake 7 — Forgetting Quotes Around Paths

Incorrect:

```bash
gobuster dir -u https://example.com -w /home/user/My Wordlists/common.txt
```

Correct:

```bash
gobuster dir -u https://example.com -w "/home/user/My Wordlists/common.txt"
```

The quotes preserve the complete path as one argument.

---

# 13. Practical Exercises

These exercises help reinforce the command syntax concepts.

Use your own authorized lab environment.

## Exercise 1 — Identify Command Components

Analyze:

```bash
gobuster dir -u http://192.0.2.10 -w common.txt -t 15 -o output.txt
```

Identify:

1. Application executable.
2. Enumeration mode.
3. Target flag.
4. Target value.
5. Wordlist flag.
6. Wordlist value.
7. Thread flag.
8. Thread value.
9. Output flag.
10. Output value.

## Exercise 2 — Rewrite Using Long Flags

Rewrite this command using long-form options where supported:

```bash
gobuster dir -u http://192.0.2.10 -w common.txt -t 10 -o results.txt
```

## Exercise 3 — Identify the Error

What is wrong with this command?

```bash
gobuster dns -u example.com -w subdomains.txt
```

Use:

```bash
gobuster help dns
```

to identify the correct target option.

## Exercise 4 — Build a Command

Construct a directory enumeration command that:

- Uses directory mode.
- Targets your local lab web application.
- Uses a custom wordlist.
- Configures 10 workers.
- Saves results to `lab-results.txt`.

## Exercise 5 — Explore Help

Run:

```bash
gobuster --help
gobuster help dir
gobuster help dns
gobuster help vhost
```

Compare the options available in each mode.

## Exercise 6 — Explain the Command

Explain what each component does:

```bash
gobuster dir \
  --url http://192.0.2.10 \
  --wordlist common.txt \
  --threads 10 \
  --output results.txt
```

---

# 14. Summary

Gobuster commands follow a structured format consisting of an executable, an enumeration mode, and configuration options.

The selected mode determines how Gobuster interprets the supplied arguments.

Global flags configure shared application behavior, while mode-specific flags configure individual enumeration operations.

Understanding short and long flags, required arguments, optional arguments, and value types helps prevent syntax errors.

The built-in help system should be used regularly instead of relying entirely on memorized commands.

---

# Final Key Takeaways

✓ Gobuster follows the structure `gobuster <mode> [options]`.

✓ The mode determines the type of enumeration.

✓ Global flags configure shared application behavior.

✓ Mode-specific flags configure individual enumeration modes.

✓ Short flags use a compact format.

✓ Long flags provide more descriptive names.

✓ Some options require string, integer, or file path values.

✓ Boolean flags generally do not require separate values.

✓ The help system is essential for understanding command syntax.

✓ Quoting paths prevents shell argument separation problems.

✓ Always verify mode-specific options before constructing complex commands.

---

# What's Next?

In the next lesson, you will learn:

- Global flag categories.
- Target and request configuration.
- Thread and timeout options.
- Output configuration.
- Verbose and quiet modes.
- Filtering-related global options.
- Understanding default values.
- Combining global flags effectively.

**Next Lesson:** `05_Global_Flags.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster Command-Line Implementation](https://github.com/OJ/gobuster/tree/master/cli)
- [Gobuster Directory Mode](https://github.com/OJ/gobuster/tree/master/gobusterdir)
- [Gobuster DNS Mode](https://github.com/OJ/gobuster/tree/master/gobusterdns)
- [Gobuster Virtual Host Mode](https://github.com/OJ/gobuster/tree/master/gobustervhost)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Improve
</p>