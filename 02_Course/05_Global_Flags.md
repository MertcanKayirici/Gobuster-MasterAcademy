# Gobuster Master Academy

# Course 05

# Global Flags

---

## Course Information

**Course Number:** 05

**Difficulty:** Beginner

**Estimated Reading Time:** 45–55 Minutes

**Prerequisites:** Courses 01–04

**Tool:** Gobuster

**Category:** Command-Line Configuration

---

# Table of Contents

1. Introduction to Global Flags
2. What Are Global Flags?
3. Wordlist Flag
4. Threads Flag
5. Delay Flag
6. Wordlist Offset Flag
7. Output Flag
8. Quiet Flag
9. No Progress Flag
10. No Error Flag
11. Pattern Flags
12. No Color Flag
13. Debug Flag
14. Combining Global Flags
15. Understanding Default Values
16. Common Global Flag Mistakes
17. Practical Exercises
18. Summary

---

# 1. Introduction to Global Flags

Gobuster provides a collection of global flags that control behavior shared across its enumeration modes.

These flags help configure:

- Wordlist input.
- Concurrent execution.
- Request delays.
- Output destinations.
- Terminal messages.
- Error visibility.
- Pattern processing.
- Debug information.

Understanding global flags is essential because you will use many of them throughout the academy.

## Learning Objectives

After completing this lesson, you should be able to:

- Explain the purpose of global flags.
- Configure wordlist input.
- Control concurrent workers.
- Introduce delays between requests.
- Resume enumeration from a wordlist position.
- Save results to a file.
- Customize terminal output.
- Understand pattern-related options.
- Use debug mode to investigate problems.
- Combine multiple global flags in practical commands.

---

# 2. What Are Global Flags?

Global flags are options available across Gobuster's enumeration modes.

They configure behavior that is not limited to one particular enumeration mode.

For example:

```bash
gobuster dir -u http://192.0.2.10 -w wordlist.txt -t 20
```

The `-t` option configures the number of concurrent workers.

It is a global option rather than a directory-specific filtering option.

## Global Flag Reference

The following table reflects the global options defined in the current upstream CLI implementation.

| Short Flag | Long Flag | Purpose |
|---|---|---|
| `-w` | `--wordlist` | Wordlist input |
| `-d` | `--delay` | Delay between requests per thread |
| `-t` | `--threads` | Number of concurrent threads |
| `-wo` | `--wordlist-offset` | Resume from a wordlist position |
| `-o` | `--output` | Save results to a file |
| `-q` | `--quiet` | Reduce terminal messages |
| `-np` | `--no-progress` | Disable progress display |
| `-ne` | `--no-error` | Suppress error output |
| `-p` | `--pattern` | Load replacement patterns |
| `-pd` | `--discover-pattern` | Load patterns for successful guesses |
| `-nc` | `--no-color` | Disable colored output |
| — | `--debug` | Enable debug output |

**Important:** This is the global flag list, not the complete list of Gobuster options. HTTP and individual mode options are covered in later lessons.

---

# 3. Wordlist Flag

The wordlist flag specifies the input file Gobuster uses to generate candidate values.

It is one of the most important options in Gobuster.

## Syntax

Short form:

```bash
-w wordlist.txt
```

Long form:

```bash
--wordlist wordlist.txt
```

## Example

```bash
gobuster dir -u http://192.0.2.10 -w common.txt
```

Gobuster reads candidate values from `common.txt` and uses them during directory enumeration.

## Absolute Path

You can provide a complete file path:

```bash
gobuster dir -u http://192.0.2.10 \
  -w /usr/share/wordlists/dirb/common.txt
```

## Relative Path

You can also use a relative path:

```bash
gobuster dir -u http://192.0.2.10 -w ./wordlists/custom.txt
```

The path is interpreted relative to the current working directory.

## Using Standard Input

Gobuster also supports reading a wordlist from standard input.

Use `-` as the wordlist value:

```bash
cat wordlist.txt | gobuster dir -u http://192.0.2.10 -w -
```

Here:

- `cat wordlist.txt` writes the file contents to standard output.
- The pipe (`|`) sends that output to Gobuster.
- `-w -` tells Gobuster to read the wordlist from standard input.

This is useful when another command generates or processes the candidate list.

## Important Details

- The wordlist option is required.
- The file must exist and be readable when using a file path.
- `-` represents standard input.
- Wordlist offset cannot be used with standard input.

---

# 4. Threads Flag

The threads flag controls the number of concurrent workers.

More threads can increase enumeration speed, but they can also increase resource usage and request volume.

## Syntax

Short form:

```bash
-t 20
```

Long form:

```bash
--threads 20
```

## Default Value

The current upstream global configuration defines:

```text
Default threads: 10
```

If you do not specify a thread count, Gobuster uses the default.

## Example 1 — Default Threads

```bash
gobuster dir -u http://192.0.2.10 -w common.txt
```

No explicit thread value is supplied.

## Example 2 — Ten Threads

```bash
gobuster dir -u http://192.0.2.10 -w common.txt -t 10
```

## Example 3 — Twenty Threads

```bash
gobuster dir -u http://192.0.2.10 -w common.txt -t 20
```

## Example 4 — Lower Concurrency

```bash
gobuster dir -u http://192.0.2.10 -w common.txt -t 5
```

This uses fewer concurrent workers.

## Understanding Thread Count

| Thread Count | General Effect |
|---|---|
| 1 | Very low concurrency |
| 5 | Low concurrency |
| 10 | Current default |
| 20 | Higher concurrency |
| 50 | High concurrency |

These values are examples, not universal performance recommendations.

Actual performance depends on:

- Target response time.
- Network conditions.
- Available system resources.
- Server capacity.
- Rate limits.
- The number of candidates.

**Important:** Increasing thread count does not guarantee better performance. Excessive concurrency can overload a service or cause requests to be rejected.

Always use appropriate limits when testing authorized systems.

---

# 5. Delay Flag

The delay flag configures how long each worker waits between requests.

It is useful when you need to reduce request frequency.

## Syntax

Short form:

```bash
-d 1500ms
```

Long form:

```bash
--delay 1500ms
```

The value uses a duration format.

Examples include:

```text
500ms
1s
1500ms
2s
```

## Example 1 — No Explicit Delay

```bash
gobuster dir -u http://192.0.2.10 -w common.txt
```

No delay is explicitly configured.

## Example 2 — One-Second Delay

```bash
gobuster dir -u http://192.0.2.10 \
  -w common.txt \
  --delay 1s
```

Each worker waits for the configured interval between requests.

## Example 3 — 1500 Milliseconds

```bash
gobuster dir -u http://192.0.2.10 \
  -w common.txt \
  -d 1500ms
```

This configures a delay of 1.5 seconds.

## Delay and Threads Together

Consider:

```bash
gobuster dir -u http://192.0.2.10 \
  -w common.txt \
  -t 5 \
  -d 1s
```

This configuration uses:

- Five concurrent workers.
- A one-second delay between requests for each worker.

The delay is applied per thread, not as one global pause between every request.

## When Should You Use Delay?

Use a delay when:

- Testing systems with strict request limits.
- Working with slower services.
- Reducing request frequency.
- Following an agreed testing rate.
- Investigating server instability under load.

---

# 6. Wordlist Offset Flag

The wordlist offset flag allows Gobuster to skip a specified number of entries before processing the wordlist.

This can help resume an enumeration workflow from a known position.

## Syntax

Short form:

```bash
-wo 100
```

Long form:

```bash
--wordlist-offset 100
```

## Example

```bash
gobuster dir -u http://192.0.2.10 \
  -w common.txt \
  --wordlist-offset 100
```

Gobuster skips the first 100 entries and begins from the next position.

## Another Example

```bash
gobuster dir -u http://192.0.2.10 \
  -w common.txt \
  -wo 500
```

This skips the first 500 entries.

## Why Is This Useful?

Imagine a wordlist containing 10,000 entries.

You have already processed the first 2,000 entries and want to continue from a known position.

You can use:

```bash
gobuster dir -u http://192.0.2.10 \
  -w common.txt \
  -wo 2000
```

This avoids processing the initial portion again.

## Important Limitations

- The default offset is `0`.
- Negative offsets are invalid.
- Wordlist offset is not supported when reading from standard input.
- An offset is a position in the wordlist, not a guarantee that previously discovered results will be preserved.

Keep your wordlist unchanged when resuming from a previously recorded position.

---

# 7. Output Flag

The output flag specifies where Gobuster writes its results.

Without an output file, results are normally displayed in the terminal.

## Syntax

Short form:

```bash
-o results.txt
```

Long form:

```bash
--output results.txt
```

## Example 1 — Save Results

```bash
gobuster dir -u http://192.0.2.10 \
  -w common.txt \
  -o results.txt
```

Results are written to `results.txt`.

## Example 2 — Use an Absolute Path

```bash
gobuster dir -u http://192.0.2.10 \
  -w common.txt \
  -o /home/user/gobuster-results/scan.txt
```

## Example 3 — Save Results in a Project Directory

```bash
mkdir -p ~/gobuster-lab/results
```

Then:

```bash
gobuster dir -u http://192.0.2.10 \
  -w common.txt \
  -o ~/gobuster-lab/results/directory-scan.txt
```

## Why Save Results?

Saving results is useful for:

- Reviewing findings later.
- Comparing different wordlists.
- Maintaining assessment records.
- Sharing authorized testing results.
- Building reports.
- Keeping a reproducible testing history.

## Important

Gobuster creates the output file when it starts writing results.

Do not assume that specifying an output path automatically creates missing parent directories.

Create the destination directory first.

---

# 8. Quiet Flag

The quiet flag reduces nonessential terminal output.

It is useful when you want a cleaner command-line interface.

## Syntax

Short form:

```bash
-q
```

Long form:

```bash
--quiet
```

## Example

```bash
gobuster dir -u http://192.0.2.10 \
  -w common.txt \
  -q
```

Quiet mode suppresses the banner and other nonessential messages.

## Quiet Mode with Output

```bash
gobuster dir -u http://192.0.2.10 \
  -w common.txt \
  -q \
  -o results.txt
```

This combines reduced terminal output with file-based result storage.

## Quiet Mode Is Not the Same as No Progress

These options control different aspects of output.

| Flag | Purpose |
|---|---|
| `-q` | Suppress the banner and other nonessential output |
| `-np` | Disable progress display |

You can use them together.

---

# 9. No Progress Flag

The no-progress flag disables the progress display.

## Syntax

Short form:

```bash
-np
```

Long form:

```bash
--no-progress
```

## Example

```bash
gobuster dir -u http://192.0.2.10 \
  -w common.txt \
  --no-progress
```

## When Is It Useful?

Use this option when:

- Running Gobuster in scripts.
- Redirecting terminal output.
- Capturing logs.
- Working in environments where progress updates are unnecessary.
- Keeping terminal output easier to read.

## Combining Quiet and No Progress

```bash
gobuster dir -u http://192.0.2.10 \
  -w common.txt \
  -q \
  -np
```

This suppresses nonessential output and disables the progress display.

---

# 10. No Error Flag

The no-error flag suppresses error output.

## Syntax

Short form:

```bash
-ne
```

Long form:

```bash
--no-error
```

## Example

```bash
gobuster dir -u http://192.0.2.10 \
  -w common.txt \
  --no-error
```

This prevents Gobuster from displaying its normal error messages through the error output channel.

## Why Would You Use It?

It may be useful when:

- Running controlled automated workflows.
- Reducing repetitive error messages.
- Keeping terminal output concise.

## Important Warning

Suppressing errors can hide information that would otherwise help you diagnose a problem.

During learning and troubleshooting, it is usually better to keep error output visible.

**Recommendation:** Do not enable `--no-error` by default while learning Gobuster.

---

# 11. Pattern Flags

Gobuster provides two global pattern-related options.

They allow you to supply replacement patterns through files.

These options are useful in workflows where candidate generation requires additional transformations.

## 11.1 Pattern Flag

Short form:

```bash
-p patterns.txt
```

Long form:

```bash
--pattern patterns.txt
```

This specifies a file containing replacement patterns.

Example:

```bash
gobuster dir -u http://192.0.2.10 \
  -w common.txt \
  --pattern patterns.txt
```

## 11.2 Discover Pattern Flag

Short form:

```bash
-pd discover-patterns.txt
```

Long form:

```bash
--discover-pattern discover-patterns.txt
```

This specifies a file containing replacement patterns applied to successful guesses.

Example:

```bash
gobuster dir -u http://192.0.2.10 \
  -w common.txt \
  --discover-pattern discover-patterns.txt
```

## 11.3 Pattern Files

Pattern files contain the transformation patterns Gobuster reads.

For example, a simple pattern file might contain:

```text
{GOBUSTER}
{GOBUSTER}1
{GOBUSTER}2026
```

The exact behavior depends on the pattern format supported by the installed version.

Consult the official documentation and source before relying on a custom pattern format.

## 11.4 When Are Pattern Options Useful?

They can help when:

- Testing predictable naming variations.
- Expanding candidate values.
- Investigating common naming conventions.
- Automating additional candidate generation.

These are advanced features and will be revisited when studying practical enumeration workflows.

---

# 12. No Color Flag

The no-color flag disables colored output.

## Syntax

Short form:

```bash
-nc
```

Long form:

```bash
--no-color
```

## Example

```bash
gobuster dir -u http://192.0.2.10 \
  -w common.txt \
  --no-color
```

## Why Disable Colors?

Colored output is useful when reading results interactively.

However, color codes can be undesirable in:

- Some log files.
- Certain terminal environments.
- Automated output processing.
- Plain-text reports.

Use `--no-color` when you need plain terminal output.

---

# 13. Debug Flag

The debug flag enables additional diagnostic information.

## Syntax

```bash
--debug
```

Unlike many global options, the current global implementation does not define a short alias for this flag.

## Example

```bash
gobuster dir -u http://192.0.2.10 \
  -w common.txt \
  --debug
```

## When Should You Use Debug Mode?

Debug mode can help investigate:

- Unexpected execution behavior.
- Request-related problems.
- Configuration issues.
- Internal diagnostic messages.

## Debug vs Quiet

These options have different purposes.

| Option | Purpose |
|---|---|
| `--quiet` | Reduce nonessential output |
| `--debug` | Enable diagnostic output |

When troubleshooting, prefer debug information over suppressing messages.

## Important Version Note

Do not assume that `-v` or `--verbose` is a current global Gobuster flag.

The current upstream global options define `--debug` instead.

Always verify the available flags with:

```bash
gobuster --help
```

---

# 14. Combining Global Flags

The real advantage of global flags becomes clear when you combine them.

Let's examine several configurations.

## Example 1 — Basic Configuration

```bash
gobuster dir -u http://192.0.2.10 \
  -w common.txt \
  -t 10
```

Configuration:

- Directory mode.
- Wordlist input.
- Ten concurrent workers.

## Example 2 — Controlled Request Frequency

```bash
gobuster dir -u http://192.0.2.10 \
  -w common.txt \
  -t 5 \
  --delay 1s
```

Configuration:

- Five concurrent workers.
- One-second delay per worker between requests.

## Example 3 — Save Results

```bash
gobuster dir -u http://192.0.2.10 \
  -w common.txt \
  -t 10 \
  -o results.txt
```

Configuration:

- Ten concurrent workers.
- Results saved to a file.

## Example 4 — Clean Terminal Output

```bash
gobuster dir -u http://192.0.2.10 \
  -w common.txt \
  -q \
  -np \
  -nc
```

Configuration:

- Quiet output.
- No progress display.
- No terminal colors.

## Example 5 — Debug Configuration

```bash
gobuster dir -u http://192.0.2.10 \
  -w common.txt \
  -t 5 \
  --debug
```

Configuration:

- Five concurrent workers.
- Debug output enabled.

## Example 6 — Advanced Combined Configuration

```bash
gobuster dir -u http://192.0.2.10 \
  -w common.txt \
  -t 5 \
  -d 500ms \
  -o results.txt \
  -np \
  -nc
```

This configuration combines:

- Wordlist input.
- Concurrency control.
- Request delay.
- File-based output.
- Disabled progress display.
- Plain terminal output.

Choose options based on the requirements of your authorized test environment.

---

# 15. Understanding Default Values

Not every global option requires an explicit value.

Gobuster provides defaults for several settings.

The current upstream global configuration includes:

| Option | Default or Behavior |
|---|---|
| `--wordlist` | Required |
| `--threads` | 10 |
| `--wordlist-offset` | 0 |
| `--output` | Standard output |
| `--quiet` | Disabled |
| `--no-progress` | Disabled |
| `--no-error` | Disabled |
| `--no-color` | Disabled |
| `--debug` | Disabled |
| `--delay` | No explicit delay configured |
| `--pattern` | Not configured |
| `--discover-pattern` | Not configured |

## Why Defaults Matter

Consider these two commands:

```bash
gobuster dir -u http://192.0.2.10 -w common.txt
```

```bash
gobuster dir -u http://192.0.2.10 -w common.txt -t 10
```

They use the same thread count because ten is the configured default.

Specifying defaults explicitly can still make commands easier to understand and reproduce.

---

# 16. Common Global Flag Mistakes

## Mistake 1 — Forgetting the Wordlist

Incorrect:

```bash
gobuster dir -u http://192.0.2.10
```

Correct:

```bash
gobuster dir -u http://192.0.2.10 -w common.txt
```

The wordlist option is required.

## Mistake 2 — Invalid Thread Value

Incorrect:

```bash
gobuster dir -u http://192.0.2.10 -w common.txt -t fast
```

Correct:

```bash
gobuster dir -u http://192.0.2.10 -w common.txt -t 10
```

The thread count must be an integer.

## Mistake 3 — Invalid Duration

Incorrect:

```bash
gobuster dir -u http://192.0.2.10 -w common.txt -d slowly
```

Correct:

```bash
gobuster dir -u http://192.0.2.10 -w common.txt -d 1s
```

The delay must use a valid duration value.

## Mistake 4 — Negative Wordlist Offset

Incorrect:

```bash
gobuster dir -u http://192.0.2.10 -w common.txt -wo -10
```

Correct:

```bash
gobuster dir -u http://192.0.2.10 -w common.txt -wo 100
```

The offset must be zero or greater.

## Mistake 5 — Using Wordlist Offset with Standard Input

Incorrect:

```bash
cat common.txt | gobuster dir -u http://192.0.2.10 -w - -wo 100
```

The current implementation does not support wordlist offsets when reading from standard input.

Use a regular wordlist file if you need an offset.

## Mistake 6 — Confusing Quiet and No Progress

These options are not identical:

```bash
-q
```

```bash
-np
```

Quiet mode reduces nonessential output, while no-progress disables progress display.

## Mistake 7 — Suppressing Errors During Troubleshooting

Using:

```bash
-ne
```

can hide useful diagnostic information.

Keep error output enabled while investigating unexpected behavior.

---

# 17. Practical Exercises

Use an authorized local lab environment for all practical testing.

## Exercise 1 — Identify Global Flags

Identify the purpose of each option:

```bash
-w
-t
-d
-wo
-o
-q
-np
-ne
-nc
--debug
```

## Exercise 2 — Configure Threads

Write a command that:

- Uses directory mode.
- Reads `common.txt`.
- Uses 15 concurrent workers.
- Targets your authorized lab application.

## Exercise 3 — Configure Delay

Modify your previous command to introduce a 500-millisecond delay per worker.

## Exercise 4 — Save Results

Modify the command to save its results to:

```text
results/scan.txt
```

Create the directory if necessary.

## Exercise 5 — Configure Terminal Output

Construct a command that:

- Uses quiet mode.
- Disables progress.
- Disables color output.
- Saves results to a file.

## Exercise 6 — Understand Wordlist Offset

A wordlist contains 5,000 entries.

You want to skip the first 1,000 entries.

Which flag should you use?

Write the command.

## Exercise 7 — Debug Configuration

Create a command that enables debug output and uses five concurrent workers.

Explain why debug mode can be more useful than suppressing errors when troubleshooting.

## Exercise 8 — Standard Input

Write a command that reads a wordlist through a Linux pipe.

Explain what `-w -` means.

---

# 18. Summary

Global flags control shared Gobuster behavior.

They allow you to configure wordlist input, concurrency, delays, output destinations, terminal presentation, and diagnostic information.

The most frequently used global options include:

- `-w`: Wordlist.
- `-t`: Threads.
- `-d`: Delay.
- `-o`: Output.
- `-q`: Quiet.
- `-np`: No progress.
- `--debug`: Debug output.

Advanced options such as wordlist offsets and pattern files provide additional flexibility.

Understanding these flags allows you to create more controlled, reproducible, and readable enumeration commands.

---

# Final Key Takeaways

✓ Global flags configure behavior shared across Gobuster modes.

✓ A wordlist is required.

✓ The default thread count is 10.

✓ Delay is configured per worker.

✓ Wordlist offset allows you to skip an initial number of entries.

✓ `-w -` reads candidate values from standard input.

✓ Output can be redirected to a file with `-o`.

✓ Quiet mode and no-progress mode serve different purposes.

✓ No-error mode suppresses useful diagnostic information.

✓ Pattern flags support additional candidate transformations.

✓ `--no-color` disables colored output.

✓ `--debug` enables diagnostic output.

✓ Always verify the flags supported by your installed Gobuster version.

---

# What's Next?

In the next lesson, you will learn:

- What wordlists are.
- How Gobuster processes wordlist entries.
- Common wordlist formats.
- Popular security wordlist collections.
- SecLists directory structure.
- Creating custom wordlists.
- Selecting wordlists for different enumeration modes.
- Wordlist quality and efficiency.
- Managing large wordlists.

**Next Lesson:** `06_Wordlists.md`

---

## References

- [Official Gobuster Repository](https://github.com/OJ/gobuster)
- [Gobuster Global CLI Options](https://github.com/OJ/gobuster/blob/master/cli/options.go)
- [Gobuster CLI Implementation](https://github.com/OJ/gobuster/tree/master/cli)
- [Gobuster Releases](https://github.com/OJ/gobuster/releases)
- [SecLists Wordlist Collection](https://github.com/danielmiessler/SecLists)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Improve
</p>