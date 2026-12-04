

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 35 — Result Processing

---

## Lab Information

**Lab Number:** 35  
**Category:** Automation  
**Difficulty:** Advanced  
**Estimated Duration:** 150–210 Minutes  
**Tool:** Gobuster  
**Languages:** Python  
**Environment:** Linux / Ubuntu / WSL

---

# Table of Contents

1. Lab Objective
2. Understanding Gobuster Output
3. Prepare the Environment
4. Exercise 1 — Inspect Raw Results
5. Exercise 2 — Read and Normalize Output
6. Exercise 3 — Parse HTTP Status Codes
7. Exercise 4 — Filter and Classify Results
8. Exercise 5 — Detect Duplicate Records
9. Exercise 6 — Export Results to JSON
10. Exercise 7 — Export Results to CSV
11. Exercise 8 — Compare Multiple Scan Results
12. Exercise 9 — Generate Statistical Reports
13. Exercise 10 — Result Quality and False Positives
14. Final Project — Gobuster Result Analyzer
15. Troubleshooting
16. Knowledge Questions
17. Evaluation Rubric
18. Completion Checklist

---

# 1. Lab Objective

In this laboratory, you will learn how to process Gobuster output and transform raw scan data into structured information.

You will build a Python-based result processing system.

Your application will:

- Read Gobuster output files.
- Normalize raw text.
- Extract paths and HTTP status codes.
- Extract response sizes when available.
- Classify results.
- Filter records.
- Identify duplicate entries.
- Export JSON and CSV files.
- Compare multiple scan results.
- Generate statistical summaries.
- Preserve unrecognized output.
- Identify potential false positives.

## Learning Outcomes

By the end of this laboratory, you should understand:

1. Text processing.
2. String normalization.
3. Regular expressions.
4. Structured records.
5. HTTP status classification.
6. Filtering and sorting.
7. Duplicate detection.
8. JSON serialization.
9. CSV generation.
10. Result comparison.
11. Statistical analysis.
12. False-positive management.

---

# 2. Understanding Gobuster Output

Gobuster produces output that must be interpreted in context.

A directory enumeration result may look similar to:

```text
/admin                (Status: 200) [Size: 512]
/dashboard            (Status: 302) [Size: 0]
/login                (Status: 200) [Size: 1024]
/missing              (Status: 404) [Size: 162]
```

These are illustrative records, not guaranteed output from your training application.

## 2.1 Important Fields

| Field | Meaning |
|---|---|
| Path | Discovered resource path |
| Status | HTTP response status |
| Size | Response size when reported |
| Raw Line | Original Gobuster output |
| Target | Target associated with the result |
| Scan ID | Identifier for the scan |

## 2.2 Why Process Results?

Raw output is useful for manual inspection.

However, structured data makes it easier to:

- Compare scans.
- Identify changes.
- Generate reports.
- Filter interesting responses.
- Build dashboards.
- Integrate with other tools.

## 2.3 Important Distinction

A discovered path is not automatically a vulnerability.

For example:

- HTTP 200 does not prove sensitive information exposure.
- HTTP 403 does not prove an exploitable authorization flaw.
- HTTP 301 or 302 may indicate a redirect.
- HTTP 404 may be useful for understanding filtering behavior.
- Response size alone does not establish whether a resource is meaningful.

Every important result should be manually verified.

---

# 3. Prepare the Environment

## 3.1 Create the Project Directory

```bash
mkdir -p ~/Gobuster-Lab/Result-Processing
cd ~/Gobuster-Lab/Result-Processing
```

Create:

```bash
mkdir -p scripts
mkdir -p input
mkdir -p output/json
mkdir -p output/csv
mkdir -p output/reports
mkdir -p logs
```

## 3.2 Verify Python

```bash
python3 --version
```

## 3.3 Prepare a Sample Result File

Create:

```text
input/sample-results.txt
```

Add:

```text
/admin                (Status: 200) [Size: 512]
/dashboard            (Status: 302) [Size: 0]
/login                (Status: 200) [Size: 1024]
/missing              (Status: 404) [Size: 162]
/forbidden            (Status: 403) [Size: 256]
/robots.txt           (Status: 200) [Size: 128]
/health               (Status: 200) [Size: 64]
```

These records are synthetic examples designed for parser development.

## 3.4 Understand the Input

Your parser must be able to process:

- Valid result lines.
- Empty lines.
- Whitespace.
- Unexpected formatting.
- Duplicate records.
- Incomplete records.
- Unknown output lines.

Never assume that every line is a valid finding.

---

# 4. Exercise 1 — Inspect Raw Results

Before writing a parser, inspect the data.

## 4.1 Display the File

```bash
cat input/sample-results.txt
```

## 4.2 Count Lines

```bash
wc -l input/sample-results.txt
```

## 4.3 Inspect Unique Lines

```bash
sort input/sample-results.txt | uniq
```

## 4.4 Identify Status Codes

```bash
grep -oE 'Status: [0-9]+' input/sample-results.txt
```

## 4.5 Inspect Response Sizes

```bash
grep -oE 'Size: [0-9]+' input/sample-results.txt
```

## Exercise Task

Answer:

1. How many lines are in the file?
2. How many unique paths exist?
3. Which status codes appear?
4. Which path has the largest response size?
5. Are there any duplicate records?

Record your answers before proceeding.

---

# 5. Exercise 2 — Read and Normalize Output

Normalization makes input easier to process.

Create:

```text
scripts/normalize.py
```

Add:

```python
from pathlib import Path


input_file = Path("input/sample-results.txt")

content = input_file.read_text(encoding="utf-8")

lines = content.splitlines()

normalized_lines = []

for line in lines:

    cleaned = line.strip()

    if not cleaned:
        continue

    normalized_lines.append(cleaned)


for line in normalized_lines:
    print(line)
```

Execute:

```bash
python scripts/normalize.py
```

## 5.1 Why Normalize?

Consider these lines:

```text
/admin (Status: 200) [Size: 512]
```

```text
    /admin (Status: 200) [Size: 512]
```

```text
/admin (Status: 200) [Size: 512]
```

They contain the same information but have different whitespace.

Normalization removes unnecessary differences.

## Exercise Task

Modify your script to:

- Remove empty lines.
- Count removed empty lines.
- Preserve original line numbers.
- Save normalized output to `output/normalized.txt`.

---

# 6. Exercise 3 — Parse HTTP Status Codes

Regular expressions help extract structured values from text.

## 6.1 Understand the Pattern

Example:

```python
import re

line = "/admin (Status: 200) [Size: 512]"

status_match = re.search(
    r"Status:\s*(\d+)",
    line
)

if status_match:
    status = int(status_match.group(1))
    print(status)
```

Output:

```text
200
```

## 6.2 Extract the Path

```python
path_match = re.match(r"^(\S+)", line)

if path_match:
    path = path_match.group(1)
    print(path)
```

## 6.3 Extract Response Size

```python
size_match = re.search(
    r"Size:\s*(\d+)",
    line
)

if size_match:
    size = int(size_match.group(1))
    print(size)
```

## 6.4 Create a Reusable Parser

Create:

```text
scripts/parser.py
```

Add:

```python
import re


def parse_line(line):

    path_match = re.match(r"^(\S+)", line)
    status_match = re.search(
        r"Status:\s*(\d+)",
        line
    )
    size_match = re.search(
        r"Size:\s*(\d+)",
        line
    )

    if not path_match or not status_match:
        return None

    return {
        "path": path_match.group(1),
        "status": int(status_match.group(1)),
        "size": (
            int(size_match.group(1))
            if size_match
            else None
        ),
        "raw": line
    }


sample = "/admin (Status: 200) [Size: 512]"

print(parse_line(sample))
```

Expected structure:

```python
{
    "path": "/admin",
    "status": 200,
    "size": 512,
    "raw": "/admin (Status: 200) [Size: 512]"
}
```

## 6.5 Handle Unrecognized Lines

A parser should not crash when it encounters unexpected input.

Example:

```python
result = parse_line("Unexpected output")

if result is None:
    print("[UNPARSED] Line could not be recognized.")
```

## Exercise Task

Test your parser with:

```text
/admin (Status: 200) [Size: 512]
/dashboard (Status: 302) [Size: 0]
/health (Status: 200)
/invalid
```

Verify that:

- Valid records are parsed.
- Missing sizes are represented as `None`.
- Unrecognized records are preserved separately.

---

# 7. Exercise 4 — Filter and Classify Results

Not every status code has the same meaning.

Your analyzer should classify records without making unsupported security conclusions.

## 7.1 Define Status Categories

| Status Range | General Classification |
|---|---|
| 1xx | Informational |
| 2xx | Successful response |
| 3xx | Redirection |
| 4xx | Client error |
| 5xx | Server error |

## 7.2 Implement Classification

```python
def classify_status(status):

    if 100 <= status <= 199:
        return "informational"

    if 200 <= status <= 299:
        return "success"

    if 300 <= status <= 399:
        return "redirect"

    if 400 <= status <= 499:
        return "client_error"

    if 500 <= status <= 599:
        return "server_error"

    return "unknown"
```

Test:

```python
for status in [200, 301, 403, 404, 500]:
    print(status, classify_status(status))
```

## 7.3 Filter Successful Responses

```python
successful = [
    item
    for item in records
    if 200 <= item["status"] <= 299
]
```

## 7.4 Filter Redirects

```python
redirects = [
    item
    for item in records
    if 300 <= item["status"] <= 399
]
```

## 7.5 Filter Client Errors

```python
client_errors = [
    item
    for item in records
    if 400 <= item["status"] <= 499
]
```

## Exercise Task

Build a filter that accepts a status code as an argument.

Example:

```bash
python scripts/analyze.py --status 200
```

Your program should display only matching records.

Do not treat filtering as vulnerability detection.

---

# 8. Exercise 5 — Detect Duplicate Records

Repeated records can make analysis confusing.

Duplicates may appear because:

- The same word appears more than once in a wordlist.
- Multiple scans are merged.
- Results are imported repeatedly.
- Different tools produce overlapping output.

## 8.1 Detect Duplicate Paths

```python
seen_paths = set()
unique_records = []

for record in records:

    path = record["path"]

    if path in seen_paths:
        continue

    seen_paths.add(path)
    unique_records.append(record)
```

## 8.2 Understand Deduplication

There are different definitions of a duplicate.

**Path duplicate:** Two records have the same path.

**Exact duplicate:** Two records have identical path, status, and size.

**Scan duplicate:** The same result appears in multiple executions.

Do not automatically merge records from different targets.

A path discovered on one target is not necessarily equivalent to the same path on another target.

## Exercise Task

Implement two deduplication methods:

1. Deduplicate by path within a single target.
2. Deduplicate by path, status, and size.

Display how many records were removed by each method.

---

# 9. Exercise 6 — Export Results to JSON

JSON is useful for structured data exchange.

## 9.1 Create a Result Collection

```python
records = [
    {
        "path": "/admin",
        "status": 200,
        "size": 512
    },
    {
        "path": "/dashboard",
        "status": 302,
        "size": 0
    }
]
```

## 9.2 Export JSON

```python
import json
from pathlib import Path


Path("output/json").mkdir(
    parents=True,
    exist_ok=True
)

with open(
    "output/json/results.json",
    "w",
    encoding="utf-8"
) as file:

    json.dump(
        records,
        file,
        indent=4
    )
```

## 9.3 Inspect JSON

```bash
python -m json.tool output/json/results.json
```

## 9.4 Recommended JSON Structure

```json
{
    "assessment": "Gobuster Result Processing",
    "tool": "Gobuster",
    "target": "http://127.0.0.1:8000",
    "mode": "dir",
    "total_records": 2,
    "findings": [
        {
            "path": "/admin",
            "status": 200,
            "size": 512,
            "classification": "success"
        },
        {
            "path": "/dashboard",
            "status": 302,
            "size": 0,
            "classification": "redirect"
        }
    ]
}
```

These records are illustrative.

## Exercise Task

Extend your JSON export to include:

- Assessment ID.
- Target.
- Scan timestamp.
- Gobuster version.
- Wordlist identifier.
- Parsed records.
- Unparsed lines.
- Parser statistics.

Never include passwords, session cookies, or authorization tokens.

---

# 10. Exercise 7 — Export Results to CSV

CSV is useful for spreadsheets and tabular analysis.

## 10.1 Import csv

```python
import csv
```

## 10.2 Write Records

```python
import csv


with open(
    "output/csv/results.csv",
    "w",
    newline="",
    encoding="utf-8"
) as file:

    fieldnames = [
        "path",
        "status",
        "size"
    ]

    writer = csv.DictWriter(
        file,
        fieldnames=fieldnames
    )

    writer.writeheader()
    writer.writerows(records)
```

## 10.3 Inspect CSV

```bash
cat output/csv/results.csv
```

Expected structure:

```csv
path,status,size
/admin,200,512
/dashboard,302,0
```

## 10.4 JSON vs CSV

| JSON | CSV |
|---|---|
| Supports nested structures | Primarily tabular |
| Useful for APIs | Useful for spreadsheets |
| Preserves structured metadata | Simple to inspect |
| Supports complex records | Easier for basic filtering |

## Exercise Task

Create separate CSV exports for:

- All records.
- Successful responses.
- Redirects.
- Client errors.

---

# 11. Exercise 8 — Compare Multiple Scan Results

Comparing scans can help identify changes over time.

For example:

**First scan**

```text
/admin
/login
/health
```

**Second scan**

```text
/admin
/login
/health
/reports
```

The second scan contains a newly observed path.

## 11.1 Create Two Sample Files

Create:

```text
input/scan_before.txt
```

```text
/admin (Status: 200) [Size: 512]
/login (Status: 200) [Size: 1024]
/health (Status: 200) [Size: 64]
```

Create:

```text
input/scan_after.txt
```

```text
/admin (Status: 200) [Size: 512]
/login (Status: 200) [Size: 1024]
/health (Status: 200) [Size: 64]
/reports (Status: 302) [Size: 0]
```

## 11.2 Compare Path Sets

```python
before_paths = {
    "/admin",
    "/login",
    "/health"
}

after_paths = {
    "/admin",
    "/login",
    "/health",
    "/reports"
}

added = after_paths - before_paths
removed = before_paths - after_paths

print("Added:", added)
print("Removed:", removed)
```

## 11.3 Compare Status Changes

A path may remain present but return a different status.

For example:

```text
/admin (Status: 200)
/admin (Status: 403)
```

This should be recorded as a changed observation.

It does not necessarily mean that the resource became more or less secure.

## 11.4 Exercise Task

Build a comparison module that identifies:

- Newly observed paths.
- Paths no longer observed.
- Paths with changed status codes.
- Paths with changed response sizes.

Always compare scans against the same target and equivalent scanning configuration.

Otherwise, differences may simply reflect different test conditions.

---

# 12. Exercise 9 — Generate Statistical Reports

A useful analyzer should summarize the dataset.

## 12.1 Count Records

```python
total_records = len(records)

print(f"Total records: {total_records}")
```

## 12.2 Count Status Codes

```python
from collections import Counter


status_counts = Counter(
    item["status"]
    for item in records
)

for status, count in sorted(status_counts.items()):
    print(f"HTTP {status}: {count}")
```

## 12.3 Calculate Average Response Size

```python
sizes = [
    item["size"]
    for item in records
    if item["size"] is not None
]

if sizes:
    average_size = sum(sizes) / len(sizes)
    print(f"Average size: {average_size:.2f}")
```

## 12.4 Generate a Summary

```python
summary = {
    "total_records": len(records),
    "status_distribution": dict(status_counts),
    "average_response_size": (
        sum(sizes) / len(sizes)
        if sizes
        else None
    )
}

print(summary)
```

## Exercise Task

Generate a report containing:

- Total parsed records.
- Total unparsed lines.
- Unique paths.
- Status code distribution.
- Average response size.
- Largest response.
- Smallest response.
- Duplicate count.

Remember that response size is a descriptive metric, not a direct indicator of security risk.

---

# 13. Exercise 10 — Result Quality and False Positives

A parser can extract information correctly while the underlying scan results remain misleading.

This is why result quality matters.

## 13.1 Understand False Positives

A false positive occurs when a tool or analysis process reports something that appears meaningful but does not represent the expected resource.

Potential causes include:

- Custom 404 pages.
- Redirect behavior.
- Authentication redirects.
- Generic application responses.
- Wildcard behavior.
- Response-size similarities.
- Misconfigured reverse proxies.

## 13.2 Manual Verification

Suppose Gobuster reports:

```text
/admin (Status: 200)
```

Verify manually:

```bash
curl -i http://127.0.0.1:8000/admin
```

Inspect:

- HTTP status.
- Response headers.
- Response body.
- Redirect destination.
- Authentication requirements.
- Whether the resource is genuinely distinct.

## 13.3 Compare Baseline Responses

Request a deliberately nonexistent path:

```bash
curl -i http://127.0.0.1:8000/this-path-should-not-exist
```

Compare it with a discovered path.

If the responses are nearly identical, investigate whether the application returns a generic response for unknown paths.

## 13.4 Confidence Classification

Use a simple confidence model:

| Confidence | Meaning |
|---|---|
| Low | Raw tool output only |
| Medium | Response manually inspected |
| High | Resource behavior independently verified |

Confidence is not the same as severity.

A high-confidence observation is not necessarily a high-risk vulnerability.

## Exercise Task

Select three results from your local training application.

For each result:

1. Inspect the original Gobuster output.
2. Send a manual HTTP request.
3. Compare it with a nonexistent path.
4. Record the actual response.
5. Assign a confidence level.
6. Explain why you assigned that level.

---

# 14. Final Project — Gobuster Result Analyzer

Now combine the previous exercises into one application.

## 14.1 Project Requirements

Your analyzer must:

1. Accept an input file.
2. Accept target metadata.
3. Read raw Gobuster output.
4. Normalize lines.
5. Parse recognizable records.
6. Preserve unparsed lines.
7. Extract paths.
8. Extract status codes.
9. Extract response sizes when available.
10. Classify HTTP responses.
11. Detect duplicates.
12. Filter results.
13. Export JSON.
14. Export CSV.
15. Compare two scan results.
16. Generate statistical summaries.
17. Generate a Markdown report.

## 14.2 Suggested Project Structure

```text
Result-Processing/
|
+-- scripts/
|   +-- normalize.py
|   +-- parser.py
|   +-- filters.py
|   +-- deduplicator.py
|   +-- exporter.py
|   +-- comparison.py
|   +-- statistics.py
|   +-- report_generator.py
|   +-- analyzer.py
|
+-- input/
|   +-- sample-results.txt
|   +-- scan_before.txt
|   +-- scan_after.txt
|
+-- output/
|   +-- json/
|   +-- csv/
|   +-- reports/
|
+-- logs/
|
+-- README.md
```

## 14.3 Example Execution

Your program should support a command similar to:

```bash
python scripts/analyzer.py \
    --input input/sample-results.txt \
    --target http://127.0.0.1:8000 \
    --format json
```

For CSV:

```bash
python scripts/analyzer.py \
    --input input/sample-results.txt \
    --target http://127.0.0.1:8000 \
    --format csv
```

The implementation should validate the input file and retain the original raw data.

## 14.4 Final Challenge

Build the analyzer without copying the previous exercises directly into one large script.

Separate the parser, exporter, comparison logic, and report generator.

Test the application with:

**Scenario A — Normal output**

All lines follow the expected sample format.

**Scenario B — Missing size**

Some records do not contain response sizes.

**Scenario C — Unrecognized output**

The file contains unexpected lines.

**Scenario D — Duplicate records**

The same path appears multiple times.

**Scenario E — Different scan results**

Two files contain different paths and status codes.

**Scenario F — Empty input**

The input file exists but contains no records.

Document the expected and actual behavior for every scenario.

---

# 15. Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| No parsed records | Regex does not match output | Inspect raw lines |
| Missing response sizes | Size field unavailable | Preserve `None` |
| JSON encoding error | Invalid data structure | Validate records |
| CSV columns missing | Incorrect field names | Inspect field definitions |
| Duplicate results | Repeated input | Apply deduplication |
| Incorrect comparison | Different targets or configurations | Verify scan metadata |
| False positives | Generic response behavior | Compare baseline responses |
| Empty report | No valid records | Include parser statistics |
| Unicode errors | Encoding mismatch | Use UTF-8 |
| Invalid status code | Malformed input | Validate extracted values |

## Useful Diagnostic Commands

```bash
python --version
```

```bash
cat input/sample-results.txt
```

```bash
python -m json.tool output/json/results.json
```

```bash
wc -l input/sample-results.txt
```

```bash
grep -oE 'Status: [0-9]+' input/sample-results.txt
```

---

# 16. Knowledge Questions

Answer independently.

1. Why is result processing important?
2. What is raw output?
3. What is normalization?
4. What does `splitlines()` do?
5. What is a regular expression?
6. How can you extract an HTTP status code?
7. Why should a parser return a structured object?
8. What is an unparsed line?
9. What is HTTP status classification?
10. What is the difference between 2xx and 3xx responses?
11. Does HTTP 403 automatically indicate a vulnerability?
12. What is deduplication?
13. What is the difference between a path duplicate and an exact duplicate?
14. Why should target identity be preserved?
15. What is JSON serialization?
16. When is CSV useful?
17. How can you compare two scan results?
18. What is a newly observed path?
19. Why should scan configurations match during comparison?
20. What is a statistical summary?
21. How can response size be analyzed?
22. What is a false positive?
23. Why should a nonexistent path be tested?
24. What is manual verification?
25. What is the difference between confidence and severity?
26. Why should raw output be retained?
27. How can structured results support a dashboard?
28. Why should unrecognized lines not be silently discarded?
29. What is the purpose of parser testing?
30. How would you improve the analyzer for a larger assessment?

---

# 17. Evaluation Rubric

| Category | Points |
|---|---:|
| Raw output inspection | 5 |
| Normalization | 10 |
| Parsing | 15 |
| HTTP classification | 10 |
| Filtering | 5 |
| Deduplication | 5 |
| JSON export | 10 |
| CSV export | 5 |
| Scan comparison | 10 |
| Statistical reporting | 10 |
| False-positive analysis | 5 |
| Final project architecture | 10 |
| **Total** | **100** |

## Assessment Levels

| Score | Level |
|---|---|
| 90–100 | Excellent |
| 80–89 | Very Good |
| 70–79 | Good |
| 60–69 | Developing |
| Below 60 | Requires Additional Practice |

---

# 18. Completion Checklist

- [ ] Raw output inspected.
- [ ] Input normalization implemented.
- [ ] Regular expressions understood.
- [ ] Path extraction implemented.
- [ ] Status extraction implemented.
- [ ] Response size extraction implemented.
- [ ] Unparsed lines preserved.
- [ ] HTTP classification implemented.
- [ ] Filtering implemented.
- [ ] Duplicate detection implemented.
- [ ] JSON export implemented.
- [ ] CSV export implemented.
- [ ] Scan comparison implemented.
- [ ] Statistical report generated.
- [ ] False-positive verification performed.
- [ ] Final analyzer completed.
- [ ] Knowledge questions answered.

---

# Part 07 — Automation

**Lab 35 — Result Processing**

You have learned how to transform Gobuster's raw output into structured data.

You can now process results, compare scans, generate reports, and distinguish raw tool observations from manually verified findings.

The next laboratory is the final practical challenge of Gobuster Master Academy.

You will combine the knowledge from the previous laboratories into a complete assessment project.

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>Result Processing — Transform Raw Output into Actionable Intelligence</em>
</p>

