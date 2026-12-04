

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 36 — Final Project: Complete Gobuster Security Assessment

---

## 1. Project Overview

This final project combines the techniques covered throughout the Gobuster Master Academy into a structured security assessment.

You will work as a security analyst conducting an authorized content discovery assessment against a controlled local training environment.

The objective is not simply to execute Gobuster commands. You must make assessment decisions, select appropriate wordlists, interpret results, identify false positives, verify findings manually, automate repetitive tasks, and produce a professional report.

By completing this project, you should be able to plan and execute a controlled Gobuster assessment independently.

### Project Objectives

By the end of this lab, you should be able to:

- Define an assessment scope and authorization boundaries.
- Validate the target environment before scanning.
- Select appropriate Gobuster modes.
- Perform directory and file enumeration.
- Conduct authenticated content discovery.
- Understand DNS enumeration and wildcard DNS behavior.
- Explain virtual-host discovery methodology.
- Perform controlled URL and parameter fuzzing.
- Understand cloud storage and TFTP enumeration requirements.
- Automate scans using Bash and Python.
- Process and compare scan results.
- Identify false positives and verify findings.
- Produce a reproducible security assessment report.

---

## 2. Authorization and Scope

Before executing any assessment, define exactly which systems are authorized.

For this project, the primary targets are local training applications created in previous labs.

### Authorized targets

| Target | Purpose |
|---|---|
| `http://127.0.0.1:8000` | Web application assessment |
| `http://127.0.0.1:8001` | Authentication assessment |

The second application is optional if you have not completed or retained the authentication lab environment.

### Out of scope

The following activities are prohibited in this project:

- Scanning public websites without explicit authorization.
- Scanning production systems.
- Enumerating third-party cloud storage.
- Scanning your home or office network.
- Testing random DNS servers or TFTP servers.
- Performing exploitation or destructive testing.
- Attempting stealth or security-control evasion.

**Important:** Gobuster is a content discovery tool. It is not a port scanner or a vulnerability scanner. A discovered path does not automatically indicate a security vulnerability.

### Scope definition

Create a file named `scope.md`:

```markdown
# Assessment Scope

## Authorized Targets

- http://127.0.0.1:8000
- http://127.0.0.1:8001

## Authorized Activities

- Directory enumeration
- File discovery
- Authenticated content discovery
- Controlled fuzzing
- Result analysis

## Restrictions

- No public targets
- No production systems
- No destructive requests
- No exploitation
- No unauthorized cloud or TFTP enumeration

## Assessment Type

Local training environment
```

---

## 3. Project Structure

Create a dedicated project directory:

```bash
mkdir -p gobuster-final-project
cd gobuster-final-project
```

Create the following structure:

```text
gobuster-final-project/
│
├── scope.md
│
├── config/
│   ├── targets.txt
│   └── wordlists.txt
│
├── wordlists/
│
├── scans/
│   ├── directory/
│   ├── authenticated/
│   ├── dns/
│   ├── vhost/
│   └── fuzzing/
│
├── automation/
│   ├── batch_scan.sh
│   └── result_processor.py
│
├── evidence/
│
├── reports/
│   ├── assessment-report.md
│   └── findings.md
│
└── README.md
```

Create the directories:

```bash
mkdir -p config wordlists
mkdir -p scans/{directory,authenticated,dns,vhost,fuzzing}
mkdir -p automation evidence reports
```

Create the target inventory:

```bash
cat > config/targets.txt << 'EOF'
http://127.0.0.1:8000
http://127.0.0.1:8001
EOF
```

Only include the second target if you have the corresponding local training application.

---

## 4. Environment Validation

Before scanning, verify your Gobuster installation:

```bash
gobuster version
```

Inspect the available commands:

```bash
gobuster help
```

Review the options for each mode you intend to use:

```bash
gobuster dir --help
gobuster dns --help
gobuster vhost --help
gobuster fuzz --help
gobuster s3 --help
gobuster gcs --help
gobuster tftp --help
```

Options can vary between Gobuster releases. Always use the help output from your installed version as the source of truth.

Check the local training applications:

```bash
curl -i http://127.0.0.1:8000/
```

If the authentication application is running:

```bash
curl -i http://127.0.0.1:8001/
```

If an application is unavailable, record that fact instead of silently treating it as a successful target.

### Environment checklist

- [ ] Gobuster is installed.
- [ ] Gobuster version is recorded.
- [ ] Required modes are available.
- [ ] Wordlists are available.
- [ ] Local training applications are running.
- [ ] Scope has been documented.
- [ ] Output directories exist.

---

## 5. Wordlist Preparation

Wordlist selection affects the quality and efficiency of an enumeration assessment.

Do not automatically use the largest available wordlist.

Select a wordlist appropriate to the application and assessment objective.

Example:

```bash
cp /path/to/your/directory-wordlist.txt wordlists/directories.txt
```

Inspect its contents:

```bash
head -n 20 wordlists/directories.txt
```

Count the entries:

```bash
wc -l wordlists/directories.txt
```

Remove duplicate entries:

```bash
sort -u wordlists/directories.txt > wordlists/directories-clean.txt
```

Create a smaller targeted wordlist:

```bash
cat > wordlists/custom.txt << 'EOF'
admin
dashboard
login
logout
api
health
reports
inventory
robots.txt
internal-docs
EOF
```

### Wordlist assessment

Document:

- Wordlist filename.
- Original number of entries.
- Number of unique entries.
- Reason for selecting it.
- Any custom entries added.

---

## 6. Directory and File Enumeration

The first practical assessment focuses on the web application running on port 8000.

Run a basic directory enumeration:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w wordlists/custom.txt \
  -t 10 \
  -o scans/directory/basic-scan.txt
```

Inspect the results:

```bash
cat scans/directory/basic-scan.txt
```

### File extension discovery

Test common application extensions:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w wordlists/custom.txt \
  -x php,html,txt,json \
  -t 10 \
  -o scans/directory/extensions.txt
```

### Status code analysis

Identify the HTTP status codes returned by the application.

Pay particular attention to:

- `200` — Successful response.
- `301` and `302` — Redirects.
- `401` — Authentication required.
- `403` — Access forbidden.
- `404` — Resource not found.
- `500` — Server error.

A status code must be interpreted in context. A `403` response may indicate access restrictions, but it does not independently prove a vulnerability.

### Manual verification

For each interesting discovery, perform a manual request:

```bash
curl -i http://127.0.0.1:8000/dashboard
```

Check whether the result is:

- A real application endpoint.
- A redirect.
- A generic error page.
- A false positive.
- An endpoint that requires authentication.

Record the evidence in `findings.md`.

---

## 7. Authenticated Content Discovery

This section uses the optional authentication application from Lab 29.

The training application uses:

- Username: `student`
- Password: `LabOnly-2026`
- Base URL: `http://127.0.0.1:8001`

These credentials are for the local training application only.

Never reuse them on another system.

### Obtain a training session

Submit the login form using the application's expected parameters:

```bash
curl -i \
  -c cookies.txt \
  -d "username=student&password=LabOnly-2026" \
  http://127.0.0.1:8001/login
```

Inspect the response and cookie file:

```bash
cat cookies.txt
```

Check whether the authenticated session works:

```bash
curl -i \
  -b cookies.txt \
  http://127.0.0.1:8001/dashboard
```

### Run authenticated enumeration

Inspect the installed version's cookie support:

```bash
gobuster dir --help
```

If your version supports the `-c` cookie option, use the training session:

```bash
gobuster dir \
  -u http://127.0.0.1:8001 \
  -w wordlists/custom.txt \
  -c "session_id=YOUR_SESSION_VALUE" \
  -t 5 \
  -o scans/authenticated/authenticated-scan.txt
```

Replace `YOUR_SESSION_VALUE` with the actual session value from your local cookie file.

Do not commit `cookies.txt` or real session values to Git.

### Compare authenticated and unauthenticated results

Run a second scan without the session cookie:

```bash
gobuster dir \
  -u http://127.0.0.1:8001 \
  -w wordlists/custom.txt \
  -t 5 \
  -o scans/authenticated/unauthenticated-scan.txt
```

Compare both outputs.

Questions:

1. Which paths are accessible without authentication?
2. Which paths behave differently after login?
3. Does the application return `401`, `403`, or a redirect?
4. Can you distinguish an authentication restriction from a nonexistent path?

### Session invalidation

Log out of the training application:

```bash
curl -i \
  -b cookies.txt \
  http://127.0.0.1:8001/logout
```

Test the previous session again:

```bash
curl -i \
  -b cookies.txt \
  http://127.0.0.1:8001/dashboard
```

Record whether the session is invalidated.

---

## 8. DNS Enumeration Methodology

DNS enumeration discovers possible subdomains by testing candidate names against a DNS server.

In this final project, DNS enumeration is a methodology exercise unless you have a dedicated local or explicitly authorized DNS training environment.

Inspect the command:

```bash
gobuster dns --help
```

An example command for an explicitly authorized DNS training domain is:

```bash
gobuster dns \
  -d training.example \
  -w wordlists/subdomains.txt \
  -t 5 \
  -o scans/dns/dns-results.txt
```

`training.example` is an illustrative placeholder, not a real assessment target.

### Wildcard DNS handling

A wildcard DNS record can cause random subdomain names to resolve to the same destination.

This can produce misleading results.

To assess wildcard behavior:

1. Query a known candidate name.
2. Query a randomly generated hostname.
3. Compare the DNS responses.
4. Determine whether the domain uses wildcard behavior.
5. Record the limitations in your report.

### Custom resolver

Inspect resolver support:

```bash
gobuster dns --help
```

If a dedicated training DNS server is available, use its explicitly authorized address with the resolver option supported by your version.

Do not use random public or third-party DNS infrastructure as a substitute for an authorized test environment.

### DNS assessment questions

- What is DNS enumeration?
- What is wildcard DNS?
- Why can wildcard DNS create false positives?
- Why should resolver selection be documented?

If no training DNS server is available, mark this section as **Methodology Reviewed — Not Executed**.

---

## 9. Virtual Host Discovery

Virtual-host discovery tests whether a web server responds differently to different HTTP Host values.

Inspect the installed command:

```bash
gobuster vhost --help
```

An illustrative command for an authorized virtual-host training target:

```bash
gobuster vhost \
  -u https://training.example \
  --append-domain \
  -w wordlists/vhosts.txt \
  -t 5 \
  -o scans/vhost/vhost-results.txt
```

Do not execute this against an unrelated public domain.

### Baseline comparison

A meaningful VHost assessment requires a baseline.

Compare:

- The normal hostname response.
- A random nonexistent hostname response.
- Candidate hostname responses.

Consider:

- HTTP status code.
- Response length.
- Redirect behavior.
- Server response differences.

A different response is a lead that requires verification, not proof of a hidden application.

**Training environment limitation:** The Python application from Lab 28 does not implement genuine virtual-host routing. The optional hostnames mapped in `/etc/hosts` do not, by themselves, demonstrate VHost discovery.

If you added temporary entries such as `intranet.lab`, `hr.lab`, or `dev.lab`, remove them after the exercise if they are no longer needed.

Mark this section as not executed unless you have a dedicated virtual-host training server.

---

## 10. Controlled Fuzzing

Fuzzing uses a wordlist to test values at a designated position in a URL or request.

The `FUZZ` marker identifies the position to replace.

Inspect:

```bash
gobuster fuzz --help
```

### URL path fuzzing

Use only a local endpoint that is designed to receive test values.

Example:

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/FUZZ \
  -w wordlists/custom.txt \
  -t 5 \
  -o scans/fuzzing/path-fuzzing.txt
```

### Query parameter fuzzing

Example:

```bash
gobuster fuzz \
  -u "http://127.0.0.1:8000/?FUZZ=test" \
  -w wordlists/custom.txt \
  -t 5 \
  -o scans/fuzzing/parameter-fuzzing.txt
```

The application may not implement meaningful behavior for every tested parameter. Do not interpret arbitrary response differences as confirmed findings.

### Header fuzzing

If supported by your installed version, use a controlled local endpoint and the appropriate header placement syntax documented in its help output.

### POST body fuzzing

Use only non-destructive test values and an endpoint designed for testing.

Do not send destructive payloads, attempt command execution, or modify application data as part of this assessment.

### Fuzzing assessment

For each test, document:

- FUZZ location.
- Wordlist.
- Number of requests.
- Interesting response patterns.
- Baseline response.
- Manual verification outcome.

---

## 11. Cloud Storage and TFTP Assessment

Gobuster includes modes for cloud storage and TFTP.

These modes must only be used with resources you own or have explicit permission to assess.

### Amazon S3

Inspect:

```bash
gobuster s3 --help
```

General syntax:

```bash
gobuster s3 -w wordlists/bucket-names.txt
```

### Google Cloud Storage

Inspect:

```bash
gobuster gcs --help
```

General syntax:

```bash
gobuster gcs -w wordlists/bucket-names.txt
```

### TFTP

Inspect:

```bash
gobuster tftp --help
```

General syntax:

```bash
gobuster tftp \
  -s AUTHORIZED_TFTP_SERVER \
  -w wordlists/tftp-files.txt
```

Replace the server placeholder only with a dedicated authorized training service.

### Assessment requirement

If no dedicated cloud or TFTP training resource exists, do not execute these commands.

Instead, document:

- The purpose of each mode.
- The required target information.
- The authorization requirements.
- The limitations of the available environment.

Mark the result as **Not Executed — No Authorized Training Resource Available**.

---

## 12. Bash Automation

Create `automation/batch_scan.sh`.

The script should:

1. Read the authorized target inventory.
2. Validate that each target is within the project's local scope.
3. Execute a controlled directory scan.
4. Save a separate output file for each target.
5. Continue when one target fails.
6. Record timestamps and exit codes.

Example foundation:

```bash
#!/usr/bin/env bash

set -u

BASE_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
TARGET_FILE="$BASE_DIR/config/targets.txt"
WORDLIST="$BASE_DIR/wordlists/custom.txt"
OUTPUT_DIR="$BASE_DIR/scans/directory"

mkdir -p "$OUTPUT_DIR"

if [[ ! -f "$TARGET_FILE" ]]; then
    echo "Target inventory not found."
    exit 1
fi

if [[ ! -f "$WORDLIST" ]]; then
    echo "Wordlist not found."
    exit 1
fi

while IFS= read -r target; do

    [[ -z "$target" ]] && continue

    case "$target" in
        http://127.0.0.1:*|http://localhost:*)
            ;;
        *)
            echo "Out-of-scope target rejected: $target"
            continue
            ;;
    esac

    safe_name="$(printf '%s' "$target" | tr -c 'a-zA-Z0-9._-' '_')"

    echo "Scanning: $target"

    gobuster dir \
        -u "$target" \
        -w "$WORDLIST" \
        -t 5 \
        -o "$OUTPUT_DIR/$safe_name.txt"

    exit_code=$?

    echo "Target: $target | Exit code: $exit_code"

done < "$TARGET_FILE"

echo "Batch assessment completed."
```

Make it executable:

```bash
chmod +x automation/batch_scan.sh
```

Run:

```bash
./automation/batch_scan.sh
```

This is a starter implementation. Review the target validation carefully before expanding it. Do not remove the scope restriction merely to make additional targets work.

---

## 13. Python Result Processing

Create `automation/result_processor.py`.

The objective is to process scan outputs and create a structured summary.

Your implementation should:

- Read scan output files.
- Extract discovered paths.
- Extract status codes when available.
- Count findings by status.
- Deduplicate entries.
- Export structured JSON.
- Generate a concise Markdown summary.
- Handle missing or malformed files without terminating the entire process.

Suggested structure:

```python
from pathlib import Path
import json
import re
from collections import Counter

BASE_DIR = Path(__file__).resolve().parent.parent
SCAN_DIR = BASE_DIR / "scans"
REPORT_DIR = BASE_DIR / "reports"

REPORT_DIR.mkdir(parents=True, exist_ok=True)

results = []

pattern = re.compile(
    r"(?P<path>/\S+)\s+\(Status:\s*(?P<status>\d+)\)"
)

for file_path in SCAN_DIR.rglob("*.txt"):

    try:
        content = file_path.read_text(
            encoding="utf-8",
            errors="replace"
        )
    except OSError as error:
        print(f"Could not read {file_path}: {error}")
        continue

    for line in content.splitlines():

        match = pattern.search(line)

        if not match:
            continue

        results.append({
            "source": str(file_path.relative_to(BASE_DIR)),
            "path": match.group("path"),
            "status": int(match.group("status"))
        })

unique_results = {
    (
        item["source"],
        item["path"],
        item["status"]
    ): item
    for item in results
}

final_results = list(unique_results.values())

with (REPORT_DIR / "results.json").open("w") as file:
    json.dump(final_results, file, indent=4)

status_counts = Counter(
    item["status"] for item in final_results
)

print("Total unique findings:", len(final_results))
print("Status distribution:", dict(status_counts))
```

**Important:** Gobuster output formatting can differ between modes and versions. This example parser handles one illustrative directory-output pattern. Inspect your actual output and adapt the parser rather than assuming every result follows this exact format.

### Additional tasks

Extend the program to:

1. Export a CSV file.
2. Generate a Markdown report.
3. Compare two scan outputs.
4. Identify newly discovered paths.
5. Identify paths that disappeared between scans.
6. Report unparsed lines separately.
7. Preserve the source scan filename for every finding.

---

## 14. Manual Verification and False Positive Analysis

Automated discovery produces candidates, not confirmed security findings.

Every interesting result must be manually reviewed.

Create `reports/findings.md`.

Use this structure:

```markdown
# Findings

## Finding 01

### Title
Discovered endpoint

### Target
http://127.0.0.1:8000

### Path
/dashboard

### HTTP Status
200

### Discovery Method
Gobuster directory enumeration

### Manual Verification
Pending

### Security Impact
Not determined

### Evidence
See evidence/finding-01.txt

### Conclusion
Requires further contextual assessment.
```

### Verification process

For each candidate:

1. Reproduce the request using `curl`.
2. Record the HTTP status.
3. Inspect redirects.
4. Compare the response with a known nonexistent path.
5. Determine whether the response contains meaningful application content.
6. Identify whether authentication is required.
7. Record the final verification decision.

### Finding classifications

Use these labels:

| Classification | Meaning |
|---|---|
| Confirmed endpoint | The resource exists and was manually verified |
| False positive | The response does not represent a real discovered resource |
| Requires review | More context is needed |
| Restricted resource | Access is limited by authentication or authorization |
| Informational | The observation has no demonstrated security impact |

Do not assign a vulnerability severity solely because a path was discovered.

---

## 15. Final Assessment Report

Create:

`reports/assessment-report.md`

Use the following professional report template.

```markdown
# Gobuster Security Assessment Report

## 1. Executive Summary

Briefly describe the assessment and its main results.

## 2. Assessment Scope

List all authorized targets and excluded systems.

## 3. Environment

- Operating System:
- Gobuster Version:
- Assessment Date:
- Wordlists:
- Training Applications:

## 4. Methodology

Describe the Gobuster modes and techniques used.

## 5. Results

Summarize discovered endpoints and response patterns.

## 6. Authentication Assessment

Describe the differences between authenticated
and unauthenticated enumeration.

## 7. DNS and Virtual Host Assessment

Document executed tests or explain why they
were not executed.

## 8. Fuzzing Assessment

Document the tested FUZZ locations and observations.

## 9. Cloud Storage and TFTP

Document executed tests or mark them as
not executed due to scope limitations.

## 10. Automation

Describe the Bash and Python automation.

## 11. Findings

List manually verified observations.

## 12. False Positives and Limitations

Describe misleading responses and environmental limitations.

## 13. Recommendations

Provide practical recommendations based on
verified observations.

## 14. Evidence

Reference saved command outputs and supporting evidence.

## 15. Conclusion

Summarize the assessment outcome.
```

### Evidence requirements

Store evidence using descriptive filenames:

```text
evidence/
├── environment-version.txt
├── directory-scan.txt
├── extension-scan.txt
├── authenticated-scan.txt
├── unauthenticated-scan.txt
├── manual-verification.txt
└── automation-summary.txt
```

Do not store credentials, session cookies, or secrets in evidence files.

---

## 16. Cleanup

A professional assessment includes cleanup.

Stop the local training applications when finished.

Remove temporary session data:

```bash
rm -f cookies.txt
```

If you used temporary `/etc/hosts` entries in earlier labs, remove only the entries you added for this training exercise.

Check your Git working tree:

```bash
git status
```

Ensure that:

- No passwords are committed.
- No session cookies are committed.
- No secrets are present in configuration files.
- Only intended evidence is included.
- No out-of-scope target data is retained.

---

## 17. Final Project Assessment

Evaluate your work using this rubric.

| Category | Points |
|---|---:|
| Scope and authorization | 10 |
| Environment and wordlist preparation | 10 |
| Directory and file enumeration | 15 |
| Authentication assessment | 10 |
| DNS and VHost methodology | 10 |
| Fuzzing | 10 |
| Automation | 15 |
| Result processing and verification | 10 |
| Professional reporting | 10 |
| **Total** | **100** |

### Performance levels

| Score | Assessment |
|---|---|
| 90–100 | Excellent |
| 80–89 | Strong |
| 70–79 | Competent |
| 60–69 | Needs improvement |
| Below 60 | Repeat the relevant sections |

A section marked not executed because the required authorized service is unavailable should be evaluated based on the quality of its methodology documentation, not on fabricated results.

---

## 18. Final Knowledge Assessment

Answer these questions without copying the explanations from earlier labs.

1. What is Gobuster primarily designed to do?
2. What is the difference between directory enumeration and DNS enumeration?
3. Why is wordlist selection important?
4. How can wildcard DNS affect enumeration results?
5. What is the purpose of the `FUZZ` marker?
6. How does authenticated enumeration differ from unauthenticated enumeration?
7. Why should you compare a VHost candidate against a baseline?
8. Why can an HTTP 403 response be interesting?
9. Why does a discovered endpoint not automatically represent a vulnerability?
10. What is the purpose of result normalization?
11. Why should automation enforce an explicit target scope?
12. Why should scan outputs be manually verified?
13. What information belongs in a professional assessment report?
14. Why should session cookies never be committed to Git?
15. What limitations should be documented when a Gobuster mode cannot be executed?

---

## 19. Final Completion Checklist

### Preparation

- [ ] Defined authorization and scope.
- [ ] Created the project directory structure.
- [ ] Verified Gobuster installation.
- [ ] Selected and prepared wordlists.
- [ ] Validated local training applications.

### Enumeration

- [ ] Completed directory enumeration.
- [ ] Tested file extensions.
- [ ] Analyzed HTTP status codes.
- [ ] Completed authenticated enumeration where available.
- [ ] Reviewed DNS enumeration methodology.
- [ ] Reviewed VHost discovery methodology.
- [ ] Completed controlled fuzzing where supported.
- [ ] Documented cloud and TFTP mode limitations.

### Automation and Analysis

- [ ] Created a Bash batch scanner.
- [ ] Implemented Python result processing.
- [ ] Exported structured results.
- [ ] Compared scan outputs.
- [ ] Investigated false positives.
- [ ] Manually verified interesting endpoints.

### Reporting

- [ ] Created findings documentation.
- [ ] Created the final assessment report.
- [ ] Saved relevant evidence.
- [ ] Documented limitations.
- [ ] Completed cleanup.
- [ ] Checked that no credentials or secrets were committed.

---

## 20. Academy Completion

**Congratulations!**

You have reached the final practical laboratory of Gobuster Master Academy.

Throughout this academy, you have worked with:

- Installation and configuration.
- Directory and file enumeration.
- DNS and virtual-host discovery.
- URL, parameter, header, and POST body fuzzing.
- Cloud storage and TFTP enumeration methodology.
- Web application and API assessments.
- Authentication-related content discovery.
- Multi-mode enumeration.
- Bash and Python automation.
- Batch scanning and result processing.
- Manual verification and professional reporting.

### Final objective

The most important outcome is not memorizing Gobuster commands.

It is developing the ability to:

1. Understand the assessment objective.
2. Choose the appropriate enumeration method.
3. Configure the tool correctly.
4. Interpret its output critically.
5. Verify discoveries independently.
6. Document evidence accurately.
7. Respect authorization boundaries.

A security professional must understand both what a tool can discover and what its results cannot prove.

**Gobuster Master Academy — 36/36 Labs Completed.**

