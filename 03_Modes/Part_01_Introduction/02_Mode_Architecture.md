

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 02 — Mode Architecture

---

## Course Information

**Course Number:** 02

**Module:** Part 01 — Introduction

**Difficulty:** Beginner–Intermediate

**Estimated Reading Time:** 25–30 minutes

**Prerequisites:**
- Introduction to Gobuster Modes.
- Basic command-line knowledge.
- Basic Go programming concepts are helpful but not required.

**Tool:** Gobuster

**Category:** Architecture and Internal Design

---

# Table of Contents

1. Introduction to Mode Architecture
2. Understanding the Mode-Based Design
3. High-Level Application Architecture
4. Command-Line Execution Flow
5. Mode Initialization
6. Configuration and Options
7. Wordlist Processing
8. Worker-Based Execution
9. Result Processing
10. Mode-Specific Execution Differences
11. Architecture Example
12. Practical Exercises

---

# 1. Introduction to Mode Architecture

Gobuster is designed around a mode-based architecture.

Instead of implementing every enumeration technique inside one large execution function, Gobuster separates its functionality into specialized modes.

Each mode handles a particular discovery task.

For example:

- Directory enumeration.
- DNS enumeration.
- Virtual host enumeration.
- Fuzzing.
- Cloud storage enumeration.
- TFTP enumeration.

This separation makes the application easier to maintain and allows different enumeration techniques to use their own configuration and processing logic.

Understanding this architecture helps explain why two Gobuster commands can look similar while performing completely different operations.

---

# 2. Understanding the Mode-Based Design

A mode can be considered a specialized execution component.

The user selects a mode through the command line.

Example:

```bash
gobuster dir -u http://127.0.0.1:8080 -w wordlist.txt
```

In this command:

- `gobuster` starts the application.
- `dir` selects directory enumeration.
- `-u` configures the target URL.
- `-w` provides the input wordlist.

The application uses the selected mode to determine which configuration and execution logic should be used.

Conceptually:

```text
                 Gobuster
                    |
             Command-Line Input
                    |
              Mode Selection
                    |
          +---------+---------+
          |         |         |
         DIR       DNS       VHOST
          |         |         |
       Directory  Subdomain  Virtual Host
       Scanning   Discovery  Discovery
```

This is a conceptual representation, not a complete source-code dependency diagram.

---

# 3. High-Level Application Architecture

Gobuster can be understood through several logical stages.

## 3.1 Command-Line Interface

The CLI receives user input.

Example:

```bash
gobuster dns -do example.com -w subdomains.txt
```

The CLI identifies:

- The selected mode.
- The supplied arguments.
- The configuration values.
- The requested operation.

## 3.2 Configuration

The selected mode needs configuration before execution.

Depending on the mode, this may include:

- Target URL or domain.
- Wordlist path.
- Thread count.
- Timeout.
- HTTP headers.
- Authentication settings.
- Resolver configuration.
- Filtering options.

Not every configuration option is available in every mode.

## 3.3 Mode-Specific Logic

After configuration, Gobuster uses the implementation associated with the selected mode.

Examples:

| Mode | Main Responsibility |
|---|---|
| `dir` | Test URL paths |
| `dns` | Test DNS names |
| `vhost` | Test HTTP virtual hosts |
| `fuzz` | Replace fuzzing markers |
| `s3` | Check candidate S3 buckets |
| `gcs` | Check candidate GCS buckets |
| `tftp` | Test candidate TFTP filenames |

## 3.4 Execution and Output

The selected mode performs its work and processes the results.

The application can then:

- Display findings.
- Report errors.
- Apply supported filters.
- Write output to a file.

---

# 4. Command-Line Execution Flow

Let's examine the lifecycle of a typical Gobuster command.

Example:

```bash
gobuster dir -u http://127.0.0.1:8080 -w wordlist.txt -t 10
```

A simplified execution flow looks like this:

```text
User Command
     |
     v
Application Startup
     |
     v
Parse Command-Line Arguments
     |
     v
Identify Selected Mode
     |
     v
Validate Configuration
     |
     v
Initialize Mode
     |
     v
Load Input Wordlist
     |
     v
Execute Enumeration
     |
     v
Process Results
     |
     v
Display or Save Output
     |
     v
Application Exit
```

This is a conceptual workflow. Exact internal function calls and ordering depend on the Gobuster version.

## 4.1 Application Startup

Gobuster starts when the user executes:

```bash
gobuster
```

The application entry point initializes the command-line interface.

## 4.2 Argument Parsing

Gobuster reads the supplied arguments.

For example:

```bash
gobuster dir -u http://127.0.0.1:8080 -w wordlist.txt
```

The parser identifies the mode and its options.

## 4.3 Validation

Before enumeration begins, the application checks whether the supplied configuration is acceptable.

Examples of potential problems:

- Missing required target.
- Missing wordlist.
- Invalid URL.
- Invalid numeric option.
- Unsupported option combination.

## 4.4 Initialization

The selected mode prepares the components required for its operation.

For directory mode, this involves preparing the HTTP-related configuration.

For DNS mode, the required DNS configuration is different.

## 4.5 Execution

The application processes candidate inputs and performs the corresponding operations.

## 4.6 Output

Results and relevant errors are reported to the user.

---

# 5. Mode Initialization

Each mode has different initialization requirements.

Consider directory mode:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt
```

Directory mode needs to prepare for HTTP requests.

DNS mode:

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt
```

DNS mode needs to prepare for DNS queries.

These differences explain why Gobuster does not use exactly the same configuration for every mode.

## 5.1 Why Initialization Matters

Initialization is responsible for preparing the selected functionality before the main enumeration process.

A configuration error discovered during initialization can prevent the scan from starting.

For example:

- An invalid target URL can prevent HTTP-based enumeration.
- An invalid DNS configuration can prevent DNS queries.
- An unavailable input file can prevent wordlist processing.

---

# 6. Configuration and Options

Gobuster uses command-line options to configure its behavior.

Some options are shared across multiple modes, while others are specific to individual modes.

## 6.1 Shared Configuration Examples

Common configuration categories include:

| Configuration | Purpose |
|---|---|
| Wordlist | Supplies candidate values |
| Threads | Controls concurrent workers |
| Timeout | Limits operation duration |
| Delay | Controls spacing between requests |
| Output | Saves results |
| Verbose | Provides additional diagnostic information |

Availability and exact flag names depend on the mode and installed version.

## 6.2 Mode-Specific Configuration

Examples:

**Directory mode:**

```bash
gobuster dir --help
```

Look for options related to:

- Extensions.
- HTTP status codes.
- Response lengths.
- Cookies.
- Headers.

**DNS mode:**

```bash
gobuster dns --help
```

Look for options related to:

- Target domain.
- DNS resolvers.
- DNS wildcard handling.

**Fuzz mode:**

```bash
gobuster fuzz --help
```

Look for options related to:

- Fuzzing markers.
- Request headers.
- Request bodies.
- Pattern-based input generation.

The important lesson is to inspect the help output for the selected mode rather than assuming that every flag is globally supported.

---

# 7. Wordlist Processing

Wordlists provide candidate values for enumeration.

For example:

```text
admin
backup
dev
api
uploads
```

Gobuster processes these entries according to the selected mode.

## 7.1 Directory Mode

A wordlist entry becomes a potential URL path.

```text
admin
```

Potential request:

```text
http://127.0.0.1:8080/admin
```

## 7.2 DNS Mode

A wordlist entry becomes a potential subdomain label.

```text
dev
```

Potential DNS name:

```text
dev.example.com
```

## 7.3 Fuzz Mode

A wordlist entry replaces the `FUZZ` marker.

Template:

```text
/search?category=FUZZ
```

Candidate:

```text
books
```

Resulting URL:

```text
/search?category=books
```

## 7.4 Why Wordlist Processing Matters

The same wordlist can produce different results depending on the selected mode.

This is why wordlist selection should be based on the discovery objective.

---

# 8. Worker-Based Execution

Gobuster supports concurrent execution through worker threads.

The number of workers is controlled through the thread option:

```bash
-t 10
```

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 10
```

With multiple workers, Gobuster can process multiple candidate entries concurrently.

## 8.1 Conceptual Worker Model

```text
              Wordlist
                 |
                 v
          Candidate Queue
                 |
       +---------+---------+
       |         |         |
       v         v         v
    Worker 1  Worker 2  Worker 3
       |         |         |
       v         v         v
    Request   Request   Request
       |         |         |
       +---------+---------+
                 |
                 v
          Result Processing
```

This diagram illustrates the general idea of concurrent work, not the exact implementation of every mode.

## 8.2 Why Concurrency Is Useful

Concurrency can:

- Reduce total execution time.
- Process larger wordlists more efficiently.
- Improve throughput when the target can handle parallel requests.

However, more threads do not always mean better performance.

Excessive concurrency can cause:

- Server overload.
- Rate limiting.
- Connection failures.
- Incomplete or unreliable results.

## 8.3 Thread Configuration

Example with a conservative thread count:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 5
```

Example with a higher thread count:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w wordlist.txt \
  -t 20
```

Use higher concurrency only when the environment and authorization permit it.

---

# 9. Result Processing

Enumeration does not end when a request or query is completed.

The result must be interpreted.

For example, a directory enumeration operation can receive different HTTP responses:

| HTTP Status | General Meaning |
|---|---|
| 200 | Successful response |
| 301 | Permanent redirect |
| 302 | Temporary redirect |
| 401 | Authentication required |
| 403 | Access forbidden |
| 404 | Resource not found |
| 500 | Internal server error |

Gobuster can use supported filtering options to help distinguish interesting responses from expected or irrelevant results.

However, a response should never be interpreted without context.

For example:

- A `403` response does not prove that a resource contains sensitive data.
- A `200` response does not prove that the endpoint is useful.
- A redirect does not automatically indicate a security issue.

Result analysis is a separate skill from enumeration.

---

# 10. Mode-Specific Execution Differences

Although Gobuster provides a shared command-line experience, its modes interact with different services.

| Mode | Target Interaction | Main Discovery Result |
|---|---|---|
| `dir` | HTTP requests | Paths and files |
| `dns` | DNS queries | Resolvable candidate names |
| `vhost` | HTTP requests with hostnames | Potential virtual hosts |
| `fuzz` | Configured HTTP requests | Responses to candidate inputs |
| `s3` | S3-related requests | Candidate bucket information |
| `gcs` | GCS-related requests | Candidate bucket information |
| `tftp` | TFTP operations | Candidate files |

## 10.1 HTTP-Based Modes

The following modes are centered on HTTP interactions:

- `dir`
- `vhost`
- `fuzz`

They can share some HTTP configuration concepts, but their discovery objectives differ.

## 10.2 DNS-Based Enumeration

The `dns` mode works with DNS resolution.

It does not simply request web pages from candidate hostnames.

## 10.3 Cloud Storage Enumeration

The `s3` and `gcs` modes focus on cloud storage bucket discovery.

Finding a candidate bucket does not prove that its contents are publicly accessible.

## 10.4 TFTP Enumeration

The `tftp` mode works with the Trivial File Transfer Protocol.

Its interaction model is different from ordinary HTTP-based enumeration.

---

# 11. Architecture Example

Let's combine the concepts into one hypothetical assessment.

You have authorization to assess a local web application and its associated lab infrastructure.

Your objectives are:

1. Discover application directories.
2. Identify possible subdomains in a controlled DNS lab.
3. Test virtual host behavior.
4. Test a search parameter using controlled input values.

Each objective requires a different mode.

```text
             Authorized Assessment
                     |
          +----------+----------+
          |          |          |
          v          v          v
        Web       DNS Lab    Web Server
      Application   Domain
          |          |          |
          v          v          v
         DIR        DNS        VHOST
          |          |          |
          +----------+----------+
                     |
                     v
              Fuzzing Tests
                     |
                     v
               FUZZ Mode
```

Example commands using local or reserved example targets:

**Directory enumeration:**

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt
```

**DNS enumeration:**

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt
```

Only use `example.com` for a syntax demonstration. Perform actual enumeration against a domain you are authorized to test.

**Virtual host enumeration:**

```bash
gobuster vhost \
  -u http://127.0.0.1:8080 \
  -w vhosts.txt
```

**Parameter fuzzing:**

```bash
gobuster fuzz \
  -u http://127.0.0.1:8080/search?category=FUZZ \
  -w values.txt
```

The commands demonstrate mode selection and basic structure. They are not a complete assessment workflow.

---

# 12. Practical Exercises

## Exercise 1: Explain the Architecture

Describe the following stages in your own words:

1. Application startup.
2. Argument parsing.
3. Mode selection.
4. Configuration validation.
5. Mode initialization.
6. Wordlist processing.
7. Enumeration.
8. Result processing.

## Exercise 2: Analyze a Command

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w directories.txt \
  -t 10
```

Answer:

1. Which mode is selected?
2. What is the target?
3. What does the wordlist contain?
4. What does `-t 10` configure?
5. Which component determines how candidate entries are interpreted?

## Exercise 3: Compare Execution Models

Explain why these commands require different mode-specific logic:

```bash
gobuster dir -u http://127.0.0.1:8080 -w paths.txt
```

```bash
gobuster dns -do example.com -w subdomains.txt
```

Your explanation should include the difference between HTTP requests and DNS queries.

## Exercise 4: Worker Architecture

Answer:

1. What is a worker?
2. Why does Gobuster support concurrent execution?
3. What can happen if too many threads are used?
4. Why should thread counts be selected according to the target environment?

## Exercise 5: Result Interpretation

A directory scan returns these results:

```text
/admin       (Status: 403)
/login       (Status: 200)
/backup      (Status: 404)
/dashboard   (Status: 302)
```

Explain:

1. Which paths returned successful HTTP responses?
2. Which path requires further investigation because of its access restriction?
3. What does the redirect suggest?
4. Why should none of these results automatically be considered a vulnerability?

---

# Summary

In this lesson, you explored Gobuster's high-level mode architecture.

You learned how the application receives commands, selects a mode, validates configuration, initializes the required functionality, processes candidate inputs, executes enumeration, and handles results.

You also explored the role of concurrency, wordlists, and mode-specific execution logic.

---

# Final Key Takeaways

✓ Gobuster uses specialized modes for different enumeration objectives.

✓ The selected mode determines the relevant execution logic.

✓ Command-line options configure the selected mode.

✓ Configuration validation helps prevent invalid execution.

✓ Wordlist entries are interpreted according to the mode.

✓ Worker-based concurrency improves throughput but must be controlled.

✓ Different modes interact with different protocols and services.

✓ Results require interpretation and validation.

---

# What's Next?

In the next lesson, we will learn how to select the correct Gobuster mode for a specific assessment objective.

We will compare common scenarios and develop a practical decision-making process.

**Next Lesson:** `03_Mode_Selection.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster Source Code](https://github.com/OJ/gobuster/tree/master)
- [Gobuster Main Application](https://github.com/OJ/gobuster/blob/master/main.go)
- [Go Documentation](https://go.dev/doc/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

