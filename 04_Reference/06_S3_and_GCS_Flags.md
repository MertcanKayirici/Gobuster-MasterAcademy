

# Gobuster Master Academy

# 04 — Reference

# Reference 06 — S3 and GCS Flags

---

## Reference Information

**Reference Number:** 06

**Category:** Cloud Storage Enumeration  
**Difficulty:** Intermediate  
**Estimated Reading Time:** 20–25 minutes  
**Tool:** Gobuster  
**Modes:** S3 and GCS  
**Reference Type:** Technical Reference

---

# Table of Contents

1. Introduction to Cloud Storage Enumeration
2. S3 Mode
3. GCS Mode
4. Shared Mode Options
5. Basic HTTP Options
6. Global Flags
7. Practical Command Examples
8. Understanding Bucket Responses
9. Common Mistakes
10. Security and Operational Considerations
11. Quick Reference Table
12. References

---

# 1. Introduction to Cloud Storage Enumeration

Gobuster provides two modes for discovering cloud storage buckets:

- **S3 Mode:** Enumerates candidate Amazon S3 bucket names.
- **GCS Mode:** Enumerates candidate Google Cloud Storage bucket names.

Both modes use wordlists to generate candidate bucket names and check their availability or accessibility through the respective cloud storage services.

## 1.1 Amazon S3

<escape>Amazon Simple Storage Service (S3)</escape> is an object storage service provided by Amazon Web Services (AWS).

S3 stores data in containers called buckets.

Example:

```text
AWS Account
 ├── company-backups
 ├── application-assets
 ├── public-documents
 └── development-files
```

A bucket can contain objects such as:

- Images
- Documents
- Backups
- Application assets
- Logs
- Data exports

## 1.2 Google Cloud Storage

<escape>Google Cloud Storage (GCS)</escape> is Google's object storage service.

It organizes objects into buckets.

Example:

```text
Google Cloud Project
 ├── company-data
 ├── website-assets
 ├── backup-storage
 └── application-uploads
```

## 1.3 S3 vs GCS

| Feature | S3 | GCS |
|---|---|---|
| Provider | Amazon Web Services | Google Cloud |
| Storage unit | Bucket | Bucket |
| Gobuster mode | `s3` | `gcs` |
| Input | Wordlist | Wordlist |
| Main purpose | Bucket enumeration | Bucket enumeration |
| File listing | Supported when accessible | Supported when accessible |

---

# 2. S3 Mode

S3 Mode checks candidate Amazon S3 bucket names.

## 2.1 Basic Syntax

```bash
gobuster s3 -w <WORDLIST>
```

Example:

```bash
gobuster s3 -w bucket-names.txt
```

Gobuster reads candidate names from the wordlist and checks them against Amazon S3.

## 2.2 `-m, --max-files`

Controls the maximum number of files to list when listing discovered buckets.

**Default:** `5`

**Syntax:**

```bash
-m <NUMBER>
```

**Example:**

```bash
gobuster s3 -w bucket-names.txt -m 10
```

This sets the maximum number of files to list to 10.

**Important:**

- This option controls the displayed file listing limit.
- It does not change the number of candidate bucket names.
- It does not grant access to private bucket objects.
- File listing depends on the permissions and accessibility of the bucket.

## 2.3 `-s, --show-files`

Controls whether Gobuster displays files from discovered buckets.

**Default:** `true`

**Example:**

```bash
gobuster s3 -w bucket-names.txt --show-files
```

To disable file listing, use the Boolean flag's false value:

```bash
gobuster s3 -w bucket-names.txt --show-files=false
```

This can help keep output focused on bucket discovery rather than file listings.

---

# 3. GCS Mode

GCS Mode checks candidate Google Cloud Storage bucket names.

## 3.1 Basic Syntax

```bash
gobuster gcs -w <WORDLIST>
```

Example:

```bash
gobuster gcs -w bucket-names.txt
```

Gobuster uses the wordlist to generate candidate bucket names and checks them against Google Cloud Storage.

## 3.2 `-m, --max-files`

Controls the maximum number of files to list when listing discovered buckets.

**Default:** `5`

**Syntax:**

```bash
-m <NUMBER>
```

**Example:**

```bash
gobuster gcs -w bucket-names.txt -m 10
```

The configured number limits the file listing output.

## 3.3 `-s, --show-files`

Controls whether files from discovered buckets are displayed.

**Default:** `true`

**Example:**

```bash
gobuster gcs -w bucket-names.txt --show-files
```

Disable file listing:

```bash
gobuster gcs -w bucket-names.txt --show-files=false
```

---

# 4. Shared Mode Options

S3 and GCS share the same specialized mode options in the current upstream CLI implementation.

| Flag | Description | Default |
|---|---|---|
| `-m, --max-files` | Maximum number of files to list | `5` |
| `-s, --show-files` | Display files from discovered buckets | `true` |

These options are available in both modes.

**Example — S3:**

```bash
gobuster s3 -w buckets.txt -m 10 --show-files=false
```

**Example — GCS:**

```bash
gobuster gcs -w buckets.txt -m 10 --show-files=false
```

---

# 5. Basic HTTP Options

Both modes also register Gobuster's shared HTTP options.

These options configure HTTP behavior when communicating with the cloud storage services.

## 5.1 `-a, --useragent`

Sets a custom User-Agent value.

**Example:**

```bash
gobuster s3 -w buckets.txt -a "GobusterAcademy"
```

## 5.2 `--random-agent`

Uses a randomly selected User-Agent string.

**Example:**

```bash
gobuster gcs -w buckets.txt --random-agent
```

Use this option only when it serves a legitimate testing requirement.

## 5.3 `-k, --no-tls-validation`

Skips TLS certificate verification.

**Example:**

```bash
gobuster s3 -w buckets.txt -k
```

Disabling TLS validation reduces connection security. Avoid using it unless necessary in a controlled environment.

## 5.4 `--proxy`

Configures an HTTP or HTTPS proxy.

**Syntax:**

```bash
--proxy <URL>
```

**Example:**

```bash
gobuster gcs -w buckets.txt --proxy http://127.0.0.1:8080
```

This can be useful for authorized traffic inspection.

## 5.5 `--timeout`

Sets the HTTP request timeout.

**Example:**

```bash
gobuster s3 -w buckets.txt --timeout 15s
```

Increasing the timeout may help with slow connections but can increase the overall scan duration.

## 5.6 `--retry`

Enables retry behavior when requests time out.

**Example:**

```bash
gobuster gcs -w buckets.txt --retry
```

## 5.7 `--retry-attempts`

Specifies the number of retry attempts after a request timeout.

**Default:** `3`

**Example:**

```bash
gobuster s3 -w buckets.txt --retry --retry-attempts 5
```

Retry settings can help with temporary network failures. They do not guarantee that a bucket will be reachable.

---

# 6. Global Flags

S3 and GCS also support shared Gobuster global options.

| Flag | Description |
|---|---|
| `-w, --wordlist` | Path to the wordlist |
| `-t, --threads` | Number of concurrent threads |
| `-d, --delay` | Delay between requests |
| `-o, --output` | Output file |
| `-q, --quiet` | Suppress banner and additional noise |
| `-z, --no-progress` | Disable progress display |
| `--no-color` | Disable colored output |
| `--no-error` | Suppress error messages |
| `-p, --pattern` | Apply wordlist replacement patterns |
| `--debug` | Enable debug logging |

**Example:**

```bash
gobuster s3 -w buckets.txt -t 10 -o s3-results.txt
```

**Important:** The exact global option aliases and defaults should be checked against the installed Gobuster version.

---

# 7. Practical Command Examples

All examples are intended for authorized cloud security assessments and controlled environments.

## 7.1 Basic S3 Enumeration

```bash
gobuster s3 -w bucket-names.txt
```

Purpose:

- Reads candidate bucket names.
- Checks candidates against Amazon S3.
- Reports relevant results.

## 7.2 S3 Enumeration with File Listing Disabled

```bash
gobuster s3 -w bucket-names.txt --show-files=false
```

Purpose:

- Focuses on bucket discovery.
- Prevents file listing output.

## 7.3 S3 Enumeration with a Custom File Limit

```bash
gobuster s3 -w bucket-names.txt -m 20
```

Purpose:

- Sets the maximum number of files to list to 20.

## 7.4 S3 Enumeration with Debug Output

```bash
gobuster s3 -w bucket-names.txt --debug
```

Purpose:

- Provides additional diagnostic information.
- Helps investigate unexpected behavior.

## 7.5 Basic GCS Enumeration

```bash
gobuster gcs -w bucket-names.txt
```

Purpose:

- Reads candidate bucket names.
- Checks candidates against Google Cloud Storage.

## 7.6 GCS Enumeration without File Listing

```bash
gobuster gcs -w bucket-names.txt --show-files=false
```

Purpose:

- Focuses on bucket discovery.
- Keeps output more concise.

## 7.7 GCS Enumeration with a Custom File Limit

```bash
gobuster gcs -w bucket-names.txt -m 15
```

Purpose:

- Sets the maximum number of files to list to 15.

## 7.8 Save GCS Results

```bash
gobuster gcs -w bucket-names.txt -o gcs-results.txt
```

Purpose:

- Saves output for later analysis.
- Supports documentation and comparison.

## 7.9 Control Request Concurrency

```bash
gobuster s3 -w bucket-names.txt -t 5
```

Purpose:

- Limits concurrent requests.
- Helps control request volume.

---

# 8. Understanding Bucket Responses

Finding a bucket name and accessing its contents are different operations.

A bucket can exist without allowing anonymous users to list or download its objects.

## 8.1 Bucket Existence

A response may indicate that a candidate bucket exists.

However, the response must be interpreted using the service's behavior and Gobuster's output.

## 8.2 Public Listing Access

A bucket may permit anonymous listing.

This can expose:

- Object names.
- File structure.
- Application assets.
- Backup filenames.
- Potentially sensitive metadata.

## 8.3 Private Bucket

A bucket may exist but deny anonymous access.

This does not mean the bucket is missing.

## 8.4 Example Access Scenarios

| Scenario | Meaning |
|---|---|
| Bucket exists and listing is allowed | Objects may be listed |
| Bucket exists but listing is denied | Bucket is not anonymously listable |
| Bucket does not exist | Candidate name is unavailable |
| Request fails | Network, service, or request issue may exist |

**Important:** Do not treat every error response as proof that a bucket does not exist.

---

# 9. Common Mistakes

## 9.1 Using the Wrong Mode

Incorrect:

```bash
gobuster dir -w bucket-names.txt
```

Correct:

```bash
gobuster s3 -w bucket-names.txt
```

For Google Cloud Storage:

```bash
gobuster gcs -w bucket-names.txt
```

## 9.2 Using an Unrelated Wordlist

A wordlist containing ordinary directory names may not be useful for cloud bucket discovery.

Use candidate names relevant to the authorized organization or test environment.

## 9.3 Assuming Bucket Discovery Means Public Access

Discovering a bucket does not prove that its contents are publicly accessible.

Always distinguish:

- Bucket existence.
- Bucket listing permissions.
- Object download permissions.

## 9.4 Misunderstanding `--max-files`

This option does not control how many buckets Gobuster discovers.

It controls the maximum number of files listed from discovered buckets.

## 9.5 Assuming `--show-files=false` Hides All Bucket Information

This option disables file listing. It does not disable bucket enumeration itself.

## 9.6 Ignoring Rate and Network Errors

Repeated requests can fail due to:

- Network instability.
- Service throttling.
- Timeouts.
- Proxy configuration.
- Temporary service errors.

Do not interpret transient errors as definitive bucket status.

---

# 10. Security and Operational Considerations

## 10.1 Bucket Names Can Be Globally Visible

Cloud storage bucket names are identifiers used by their respective services.

Use organization-specific naming patterns only within an authorized assessment.

## 10.2 Sensitive Data Exposure

Misconfigured storage can expose:

- Database backups.
- Application configuration files.
- Log archives.
- Internal documents.
- Exported user data.
- Deployment artifacts.

Do not download or redistribute sensitive information without explicit authorization.

## 10.3 Minimize Unnecessary Requests

Use a relevant wordlist and reasonable concurrency.

A larger wordlist is not automatically better.

## 10.4 Document Findings

For each confirmed finding, record:

- Cloud provider.
- Candidate bucket name.
- Evidence of bucket existence.
- Whether anonymous listing is possible.
- Whether object access is possible.
- Timestamp of the test.
- Authorization scope.

Avoid storing sensitive object contents in reports.

---

# 11. Quick Reference Table

| Option | S3 | GCS | Purpose |
|---|---|---|---|
| `s3` | Yes | No | Amazon S3 mode |
| `gcs` | No | Yes | Google Cloud Storage mode |
| `-w` | Yes | Yes | Wordlist |
| `-m` | Yes | Yes | Maximum files to list |
| `--max-files` | Yes | Yes | Maximum files to list |
| `-s` | Yes | Yes | Show files |
| `--show-files` | Yes | Yes | Show files |
| `--random-agent` | Yes | Yes | Random User-Agent |
| `-a` | Yes | Yes | Custom User-Agent |
| `-k` | Yes | Yes | Skip TLS validation |
| `--proxy` | Yes | Yes | HTTP proxy |
| `--timeout` | Yes | Yes | Request timeout |
| `--retry` | Yes | Yes | Retry after timeout |
| `--retry-attempts` | Yes | Yes | Retry count |
| `-t` | Yes | Yes | Thread count |
| `-d` | Yes | Yes | Request delay |
| `-o` | Yes | Yes | Output file |
| `--debug` | Yes | Yes | Debug output |

---

# 12. References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Official Gobuster README](https://github.com/OJ/gobuster/blob/master/README.md)
- [S3 CLI Implementation](https://github.com/OJ/gobuster/blob/master/cli/s3/s3.go)
- [GCS CLI Implementation](https://github.com/OJ/gobuster/blob/master/cli/gcs/gcs.go)
- [Amazon S3 Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Google Cloud Storage Documentation](https://cloud.google.com/storage/docs)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>04 — Reference</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

