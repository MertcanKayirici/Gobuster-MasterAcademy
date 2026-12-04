# Gobuster Master Academy

# Course 03

# Gobuster Architecture

---

## Course Information

**Course Number:** 03

**Difficulty:** Intermediate

**Estimated Reading Time:** 45–60 Minutes

**Prerequisites:** Basic Go concepts, command-line knowledge, and familiarity with Gobuster installation

**Tool:** Gobuster

**Category:** Application Architecture and Internal Workflow

---

# Table of Contents

1. Introduction to Gobuster Architecture
2. High-Level Architecture
3. Command-Line Interface (CLI)
4. Mode-Based Architecture
5. Plugin Architecture
6. Core Library
7. Wordlist Processing
8. Worker Pool and Concurrency
9. Request Generation
10. Response Processing
11. Result and Error Handling
12. Output Architecture
13. Execution Lifecycle
14. Architecture in Practice
15. Summary

---

# 1. Introduction to Gobuster Architecture

Understanding Gobuster's architecture helps explain how the application processes commands, reads wordlists, communicates with target services, and produces results.

Gobuster is written in Go and uses a modular, mode-based architecture.

Instead of implementing every enumeration operation in one large component, Gobuster separates its functionality into different modes and shared components.

This design allows different enumeration methods to reuse common functionality while maintaining protocol-specific behavior.

## Why Understand the Architecture?

Understanding the internal structure helps you:

- Understand how Gobuster processes commands.
- Identify the responsibilities of individual components.
- Understand how wordlists are processed.
- Learn how concurrent operations work.
- Understand how requests are generated.
- Interpret result processing.
- Troubleshoot execution problems.
- Use the tool more efficiently.

---

# 2. High-Level Architecture

Gobuster can be understood through several major components.

## Main Components

| Component | Responsibility |
|---|---|
| Command-Line Interface | Receives commands and arguments |
| Command Parser | Processes command-line options |
| Mode Selection | Selects the requested enumeration mode |
| Plugin Interface | Defines common behavior for enumeration modes |
| Mode Implementation | Performs mode-specific operations |
| Core Library | Provides shared execution functionality |
| Wordlist Processor | Reads and distributes candidate values |
| Worker System | Processes multiple candidates concurrently |
| Request Layer | Communicates with target services |
| Result Processor | Evaluates returned information |
| Output System | Displays or saves results |

## Simplified Architecture Diagram

```text
                  USER
                    |
                    v
            COMMAND-LINE INPUT
                    |
                    v
              COMMAND PARSER
                    |
                    v
              MODE SELECTION
                    |
                    v
             PLUGIN INTERFACE
                    |
          +---------+---------+
          |         |         |
          v         v         v
         DIR       DNS      VHOST
          |         |         |
          v         v         v
       HTTP      DNS       HTTP
      LOGIC     LOGIC     LOGIC
          |         |         |
          +---------+---------+
                    |
                    v
             CORE EXECUTION
                    |
                    v
             WORDLIST INPUT
                    |
                    v
              WORKER POOL
                    |
                    v
          REQUEST / QUERY PROCESSING
                    |
                    v
             RESULT PROCESSING
                    |
              +-----+-----+
              |           |
              v           v
           OUTPUT       ERRORS
              |
              v
          USER / FILE
```

This is a conceptual representation of the architecture, not a complete source-code dependency diagram.

---

# 3. Command-Line Interface (CLI)

The Command-Line Interface is the entry point of Gobuster.

It receives the user's command and passes the selected configuration to the appropriate application components.

## Example Command

```bash
gobuster dir -u https://example.com -w wordlist.txt
```

The CLI needs to identify several components:

| Argument | Meaning |
|---|---|
| `gobuster` | Application executable |
| `dir` | Selected enumeration mode |
| `-u` | Target URL |
| `https://example.com` | Target address |
| `-w` | Wordlist option |
| `wordlist.txt` | Wordlist location |

## CLI Responsibilities

The CLI is responsible for:

1. Receiving user input.
2. Identifying the requested command.
3. Parsing global options.
4. Parsing mode-specific options.
5. Validating configuration.
6. Initializing the selected mode.
7. Starting execution.
8. Managing output and error reporting.

## General Help

```bash
gobuster --help
```

## Mode-Specific Help

```bash
gobuster help dir
```

These commands provide information about the CLI and available configuration options.

---

# 4. Mode-Based Architecture

Gobuster uses separate modes for different enumeration tasks.

Each mode has its own configuration and processing logic.

## Available Modes

| Mode | Main Function |
|---|---|
| `dir` | Directory and file enumeration |
| `dns` | DNS subdomain discovery |
| `vhost` | Virtual host discovery |
| `fuzz` | Custom fuzzing |
| `s3` | Amazon S3 bucket enumeration |
| `gcs` | Google Cloud Storage enumeration |
| `tftp` | TFTP file enumeration |

## Why Separate Modes?

Different services require different communication methods.

For example:

- Directory enumeration uses HTTP requests.
- DNS enumeration uses DNS queries.
- Virtual host enumeration uses HTTP requests with candidate hostnames.
- TFTP enumeration communicates with a TFTP service.

Trying to implement all these operations through one shared processing function would make the application harder to maintain.

Gobuster instead separates mode-specific functionality.

## Example: Directory Mode

```bash
gobuster dir -u https://example.com -w wordlist.txt
```

Directory mode:

1. Reads candidate names.
2. Constructs candidate URLs.
3. Sends HTTP requests.
4. Processes HTTP responses.
5. Applies result filtering.
6. Reports matching results.

## Example: DNS Mode

```bash
gobuster dns -do example.com -w subdomains.txt
```

DNS mode:

1. Reads candidate subdomain names.
2. Constructs candidate domain names.
3. Performs DNS lookups.
4. Evaluates DNS responses.
5. Reports discovered names.

The two modes share the general execution concept but use different protocol-specific operations.

---

# 5. Plugin Architecture

Gobuster uses a plugin interface to separate the core execution engine from individual enumeration modes.

In this context, a plugin represents a mode implementation.

It is not necessarily an independently installed third-party extension.

## What Is a Plugin Interface?

A plugin interface defines a common set of methods that different mode implementations must provide.

This allows the core application to interact with different modes through a consistent structure.

The Gobuster source code defines a `GobusterPlugin` interface.

Its responsibilities include:

- Preprocessing.
- Processing individual words.
- Providing configuration information.

## Simplified Conceptual Example

The following example illustrates the idea using Go.

It is not a copy of Gobuster's complete implementation.

```go
type EnumerationPlugin interface {
    PreRun() error
    ProcessWord(word string) error
    GetConfig() interface{}
}
```

Different implementations can satisfy the same interface.

For example:

```go
type DirectoryPlugin struct{}

func (d *DirectoryPlugin) PreRun() error {
    return nil
}

func (d *DirectoryPlugin) ProcessWord(word string) error {
    return nil
}

func (d *DirectoryPlugin) GetConfig() interface{} {
    return nil
}
```

A DNS implementation could provide its own behavior while following the same interface contract.

## Benefits of This Design

| Benefit | Explanation |
|---|---|
| Separation of concerns | Each mode has its own responsibilities |
| Reusability | Shared execution logic can be reused |
| Maintainability | Mode-specific changes remain isolated |
| Consistency | Modes follow a common interface |
| Extensibility | New modes can follow the same architectural pattern |

---

# 6. Core Library

The core library provides functionality shared by different enumeration modes.

Gobuster's core library is located in the `libgobuster` package.

It contains important execution and configuration components.

## Important Responsibilities

- Managing the selected plugin.
- Managing execution options.
- Processing wordlist entries.
- Coordinating concurrent workers.
- Tracking progress.
- Handling results and errors.

## The Gobuster Structure

The central `Gobuster` structure coordinates important parts of execution.

Conceptually, it connects:

```text
Gobuster
   |
   +-- Options
   |
   +-- Plugin
   |
   +-- Progress
   |
   +-- Worker Execution
   |
   +-- Results
```

The exact implementation details are defined in the project's source code.

## Why Is the Core Library Important?

Without shared core functionality, every mode would need to independently implement common operations such as word processing, worker coordination, and progress management.

The core library reduces duplicated functionality.

---

# 7. Wordlist Processing

Wordlists provide the candidate values used during enumeration.

Gobuster processes entries from a wordlist and passes them to the selected mode.

## Example Wordlist

```text
admin
login
dashboard
uploads
backup
api
```

Each entry represents a candidate value.

## Processing Flow

```text
             WORDLIST FILE
                   |
                   v
              FILE READER
                   |
                   v
             WORD EXTRACTION
                   |
                   v
            WORD DISTRIBUTION
                   |
                   v
             WORKER SYSTEM
                   |
                   v
            MODE PROCESSING
```

## Example: Directory Mode

Given this wordlist:

```text
admin
login
dashboard
```

And this target:

```text
https://example.com
```

Gobuster generates candidate URLs:

```text
https://example.com/admin
https://example.com/login
https://example.com/dashboard
```

These candidates are then processed by the directory mode.

## Wordlist Offset

Gobuster supports a wordlist offset option.

This allows execution to skip a specified number of entries at the beginning of a wordlist.

Example:

```bash
gobuster dir -u https://example.com -w wordlist.txt --wordlist-offset 100
```

This is useful when resuming or splitting work.

## Standard Input

Gobuster can also receive wordlist entries through standard input by using `-` as the wordlist value.

Conceptual example:

```bash
cat wordlist.txt | gobuster dir -u https://example.com -w -
```

This allows wordlist data to be supplied through a pipeline rather than read directly from a named file.

---

# 8. Worker Pool and Concurrency

One of Gobuster's important architectural features is concurrent execution.

Gobuster uses goroutines and synchronization mechanisms to process work efficiently.

## What Is Concurrency?

Concurrency means multiple operations can make progress during overlapping periods.

Instead of processing every word sequentially, Gobuster can distribute candidate values across multiple workers.

## Sequential Processing

Imagine a wordlist containing five entries.

A sequential approach processes one candidate at a time.

```text
Worker
  |
  +-- admin
  |
  +-- login
  |
  +-- dashboard
  |
  +-- uploads
  |
  +-- backup
```

## Concurrent Processing

A concurrent approach allows several workers to process candidates.

```text
             WORDLIST
                 |
                 v
           WORK DISTRIBUTION
                 |
       +---------+---------+
       |         |         |
       v         v         v
    Worker 1  Worker 2  Worker 3
       |         |         |
       v         v         v
     admin     login   dashboard
       |         |         |
       +---------+---------+
                 |
                 v
           RESULT PROCESSING
```

The actual scheduling and completion order are controlled by Go's runtime and Gobuster's implementation.

## Thread Configuration

Gobuster exposes a concurrency option through the `--threads` or `-t` flag.

Example:

```bash
gobuster dir -u https://example.com -w wordlist.txt -t 20
```

This configures the number of concurrent workers.

The default value in the current upstream implementation is 10.

## Why Concurrency Matters

Higher concurrency can:

- Reduce total execution time.
- Improve throughput.
- Process larger wordlists more efficiently.

However, higher concurrency can also:

- Increase network traffic.
- Increase resource consumption.
- Trigger rate limiting.
- Cause connection failures.
- Affect target availability.

Concurrency should always be configured according to the environment and authorization scope.

---

# 9. Request Generation

After a candidate word is processed, the selected mode determines how it should be used.

For HTTP-based modes, this commonly involves constructing an HTTP request.

## Directory Mode Example

Command:

```bash
gobuster dir -u https://example.com -w wordlist.txt
```

Wordlist:

```text
admin
login
api
```

Conceptual request targets:

```text
https://example.com/admin
https://example.com/login
https://example.com/api
```

## Request Components

An HTTP request can contain:

| Component | Purpose |
|---|---|
| Method | Defines the HTTP operation |
| URL | Identifies the requested resource |
| Headers | Provides additional request information |
| Cookies | Sends application session information |
| Body | Carries request data when supported |

Gobuster allows users to configure certain request components depending on the selected mode.

## DNS Mode Difference

DNS mode does not construct HTTP requests for every candidate.

Instead, it generates candidate domain names and performs DNS queries.

This demonstrates why request generation must be mode-specific.

---

# 10. Response Processing

After communication with a target service, Gobuster receives a response or an error.

The selected mode evaluates the returned information.

## HTTP Response Processing

In directory mode, the response may contain:

- HTTP status code.
- Response length.
- Redirect information.
- Response headers.
- Other HTTP metadata.

Gobuster uses configured matching and filtering rules to determine which results should be reported.

## Example

Imagine the following illustrative responses:

| Candidate | Status Code | Response Size |
|---|---:|---:|
| `/admin` | 200 | 1540 |
| `/login` | 200 | 980 |
| `/backup` | 403 | 290 |
| `/random` | 404 | 290 |

These responses are not real scan results.

They demonstrate that different paths can produce different responses.

## Why Response Analysis Matters

A response code alone does not always establish whether a resource exists.

For example:

- `200` usually indicates a successful HTTP response.
- `301` indicates a redirect.
- `403` indicates that access is forbidden.
- `404` indicates that the resource was not found.

Applications can also return misleading or customized responses.

Therefore, response analysis must consider multiple indicators.

---

# 11. Result and Error Handling

Gobuster separates successful result processing from error reporting.

This helps keep output organized and makes troubleshooting easier.

## Result Handling

Results are generated by the selected mode and passed to the result-handling components.

Depending on the mode, a result may contain:

- Candidate name.
- URL or hostname.
- Status information.
- Response size.
- Additional protocol-specific details.

## Error Handling

Errors may occur during:

- Wordlist reading.
- DNS resolution.
- Network communication.
- HTTP requests.
- TLS negotiation.
- Target connection.
- Configuration validation.

Gobuster reports errors through its error-handling mechanisms.

## Why Separate Results and Errors?

Consider the following example:

```text
/admin       Status: 200
/login       Status: 200
/backup      Status: 403

Error: connection timeout
```

Successful findings and operational errors represent different information.

Separating them helps users identify what was discovered and what failed during execution.

---

# 12. Output Architecture

Gobuster provides mechanisms for displaying and saving execution information.

## Terminal Output

By default, results are displayed in the terminal.

Example:

```text
/admin       (Status: 200)
/login       (Status: 200)
/backup      (Status: 403)
```

This is illustrative output.

## Output File

The `--output` or `-o` option specifies a file for saving results.

Example:

```bash
gobuster dir -u https://example.com -w wordlist.txt -o results.txt
```

## Quiet Mode

The `--quiet` option reduces nonessential output.

Example:

```bash
gobuster dir -u https://example.com -w wordlist.txt -q
```

## Debug Mode

The `--debug` option provides additional diagnostic information.

Example:

```bash
gobuster dir -u https://example.com -w wordlist.txt --debug
```

Debug output is useful when investigating unexpected behavior.

## Output Flow

```text
             MODE EXECUTION
                   |
                   v
             RESULT CHANNEL
                   |
                   v
             RESULT WORKER
                   |
             +-----+-----+
             |           |
             v           v
          TERMINAL    OUTPUT FILE
```

Gobuster also has separate handling for errors, messages, and progress information.

---

# 13. Execution Lifecycle

The execution lifecycle describes the general sequence of operations from command execution to completion.

## Full Lifecycle

```text
                START
                  |
                  v
          RECEIVE CLI INPUT
                  |
                  v
          PARSE COMMAND OPTIONS
                  |
                  v
           SELECT ENUMERATION MODE
                  |
                  v
           VALIDATE CONFIGURATION
                  |
                  v
          INITIALIZE MODE PLUGIN
                  |
                  v
           PREPROCESSING STAGE
                  |
                  v
            INITIALIZE WORKERS
                  |
                  v
             READ WORDLIST
                  |
                  v
          PROCESS CANDIDATE WORDS
                  |
                  v
          EXECUTE MODE OPERATIONS
                  |
                  v
          PROCESS RESULTS / ERRORS
                  |
                  v
            UPDATE PROGRESS
                  |
                  v
           COMPLETE EXECUTION
                  |
                  v
            CLEAN UP WORKERS
                  |
                  v
                 END
```

## Important Lifecycle Components

**1. Input Processing**

Gobuster receives and parses command-line arguments.

**2. Configuration Validation**

The application checks whether the supplied configuration is valid.

**3. Plugin Initialization**

The selected mode is initialized.

**4. Preprocessing**

The selected mode performs required preparation before processing candidates.

**5. Worker Initialization**

The execution system prepares concurrent processing.

**6. Candidate Processing**

Wordlist entries are distributed for processing.

**7. Result Collection**

Results and errors are collected.

**8. Cleanup**

Workers and execution resources are allowed to finish or shut down appropriately.

This is a simplified explanation of the lifecycle. The exact internal order depends on the selected mode and implementation.

---

# 14. Architecture in Practice

Now connect the architectural concepts to a single command.

Consider this command:

```bash
gobuster dir -u http://192.0.2.10 -w wordlist.txt -t 10
```

The address `192.0.2.10` belongs to a documentation-only IP range. Replace it with a service in your own authorized lab before executing a real scan.

## Step 1 — CLI Receives the Command

Gobuster receives:

- Directory mode.
- Target URL.
- Wordlist path.
- Thread count.

## Step 2 — Command Parsing

The CLI parses the supplied options.

## Step 3 — Mode Selection

Gobuster initializes directory mode.

## Step 4 — Configuration Validation

The application validates the configuration and checks required inputs.

## Step 5 — Wordlist Processing

Gobuster reads candidate entries from `wordlist.txt`.

## Step 6 — Worker Distribution

The configured workers process candidate entries concurrently.

## Step 7 — Request Generation

Directory mode constructs HTTP requests using candidate paths.

## Step 8 — Response Processing

The HTTP responses are evaluated.

## Step 9 — Result Handling

Matching results are passed to the output system.

## Step 10 — Completion

Gobuster finishes processing and reports the final execution status.

## Complete Conceptual Flow

```text
gobuster dir
      |
      v
CLI Parsing
      |
      v
Directory Plugin
      |
      v
Wordlist Reader
      |
      v
Worker Pool
      |
      v
HTTP Request Generation
      |
      v
Target Web Server
      |
      v
HTTP Response
      |
      v
Result Evaluation
      |
      v
Terminal / Output File
```

This is the fundamental workflow you should understand before learning advanced command-line options.

---

# 15. Summary

Gobuster uses a modular architecture built around a shared execution engine and separate enumeration modes.

The CLI receives commands and initializes the selected mode.

The mode implementation handles protocol-specific operations.

The core library provides shared functionality such as wordlist processing, worker coordination, and progress management.

The application then processes responses and sends results to the output system.

Understanding this architecture makes it easier to understand the behavior of Gobuster's command-line options.

---

# Final Key Takeaways

✓ Gobuster is written in Go.

✓ The CLI is the entry point of the application.

✓ Gobuster uses a mode-based architecture.

✓ Each mode handles its own enumeration logic.

✓ The plugin interface provides a common contract for modes.

✓ The `libgobuster` package provides shared execution functionality.

✓ Wordlists supply candidate values.

✓ Goroutines and worker coordination support concurrent processing.

✓ Different modes use different communication mechanisms.

✓ Results and errors are handled separately.

✓ Output can be displayed in the terminal or written to a file.

✓ Understanding the execution lifecycle makes advanced usage easier.

---

# What's Next?

In the next lesson, you will learn:

- Gobuster command syntax.
- Understanding command components.
- Mode selection.
- Global and mode-specific options.
- Short and long flags.
- Required and optional arguments.
- Command construction.
- Reading command help.
- Common syntax mistakes.

**Next Lesson:** `04_Command_Syntax.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster Core Library](https://github.com/OJ/gobuster/tree/master/libgobuster)
- [Gobuster CLI Implementation](https://github.com/OJ/gobuster/tree/master/cli)
- [Gobuster Mode Implementations](https://github.com/OJ/gobuster)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Improve
</p>