

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 26 — Web Application Assessment

---

## Lab Information

**Lab Number:** 26  
**Category:** Web Application Security Assessment  
**Difficulty:** Advanced  
**Estimated Duration:** 120–150 Minutes  
**Tool:** Gobuster  
**Modes:** Directory, DNS, VHost, Fuzz  
**Lab Type:** Practical Assessment

---

# Table of Contents

1. Lab Objective
2. Understanding Web Application Assessment
3. Assessment Methodology
4. Prepare the Lab Environment
5. Define the Assessment Scope
6. Directory and File Discovery
7. File Extension Enumeration
8. Status Code Analysis
9. Virtual Host Discovery
10. Parameter and Endpoint Fuzzing
11. Authentication-Aware Assessment
12. Analyze and Verify Findings
13. Security Risk Assessment
14. Reporting and Documentation
15. Final Assessment Scenario
16. Knowledge Questions
17. Completion Criteria

---

# 1. Lab Objective

The objective of this lab is to perform a structured web application assessment using Gobuster.

You will combine previously learned techniques into a single assessment workflow.

By the end of this lab, you should be able to:

- Define an authorized web application assessment scope.
- Identify the purpose of different Gobuster modes.
- Discover directories and files.
- Enumerate file extensions.
- Interpret HTTP status codes.
- Identify virtual hosts.
- Perform parameter and endpoint fuzzing.
- Understand authenticated enumeration.
- Verify interesting results manually.
- Evaluate potential security risks.
- Prepare a professional assessment report.

The focus is not on running as many requests as possible.

The focus is on identifying meaningful results and explaining what they demonstrate.

---

# 2. Understanding Web Application Assessment

A web application assessment is a structured process used to identify exposed resources and potential security weaknesses in a web application.

A typical web application may contain:

```text
Web Application
    |
    +-- Public Pages
    |     |
    |     +-- /
    |     +-- /about
    |     +-- /contact
    |
    +-- Application Features
    |     |
    |     +-- /login
    |     +-- /dashboard
    |     +-- /profile
    |
    +-- API Endpoints
    |     |
    |     +-- /api/users
    |     +-- /api/products
    |
    +-- Administrative Features
          |
          +-- /admin
          +-- /management
```

Some resources are intentionally public.

Others should only be accessible to authenticated or authorized users.

Enumeration helps identify resources that require further investigation.

## 2.1 What Can Gobuster Discover?

Gobuster supports several enumeration modes.

| Mode | Purpose |
|---|---|
| `dir` | Directory and file discovery |
| `dns` | DNS subdomain discovery |
| `vhost` | Virtual host discovery |
| `fuzz` | Custom URL, header, and body fuzzing |
| `s3` | Amazon S3 bucket enumeration |
| `gcs` | Google Cloud Storage bucket enumeration |
| `tftp` | TFTP filename enumeration |

For this lab, the primary focus is on web application assessment using `dir`, `vhost`, and `fuzz`.

Gobuster's official documentation describes its mode-based command structure and available capabilities.

Reference: https://github.com/OJ/gobuster

---

# 3. Assessment Methodology

A professional assessment should follow a repeatable methodology.

## 3.1 Assessment Workflow

```text
Define Scope
     |
     v
Identify Application
     |
     v
Directory Enumeration
     |
     v
File Discovery
     |
     v
Status Code Analysis
     |
     v
Virtual Host Discovery
     |
     v
Endpoint and Parameter Fuzzing
     |
     v
Manual Verification
     |
     v
Risk Assessment
     |
     v
Final Report
```

## 3.2 Assessment Phases

| Phase | Objective |
|---|---|
| Preparation | Define targets and restrictions |
| Discovery | Identify exposed paths |
| Enumeration | Search for additional resources |
| Analysis | Interpret HTTP responses |
| Verification | Confirm interesting observations |
| Risk Assessment | Evaluate potential impact |
| Reporting | Document evidence and recommendations |

## 3.3 Important Assessment Principles

Keep these principles in mind:

- A discovered path is not automatically a vulnerability.
- A `403` response does not prove a resource is exploitable.
- A `200` response does not prove that a page is sensitive.
- A hidden endpoint may be intentionally accessible.
- A parameter discovered through fuzzing does not establish an injection vulnerability.
- Authentication requirements must be evaluated separately from resource discovery.

Your job is to collect evidence, not make assumptions.

---

# 4. Prepare the Lab Environment

This lab uses a controlled local web application.

You can use an existing local application or create a small training target.

## 4.1 Create the Lab Structure

Run:

```bash
mkdir -p ~/Gobuster-Lab/Targets/web-assessment
mkdir -p ~/Gobuster-Lab/Wordlists/web
mkdir -p ~/Gobuster-Lab/Results/web-assessment
mkdir -p ~/Gobuster-Lab/Reports/web-assessment
```

## 4.2 Create a Local Training Website

If Python is installed, create a basic static website.

Move into the target directory:

```bash
cd ~/Gobuster-Lab/Targets/web-assessment
```

Create directories:

```bash
mkdir -p about
mkdir -p contact
mkdir -p assets
mkdir -p admin
mkdir -p api
mkdir -p backup
```

Create example files:

```bash
echo "Training Portal Homepage" > index.html
```

```bash
echo "About the Training Portal" > about/index.html
```

```bash
echo "Contact Information" > contact/index.html
```

```bash
echo "Training API Documentation" > api/documentation.txt
```

```bash
echo "Example JavaScript Asset" > assets/app.js
```

```bash
echo "Training Backup Placeholder" > backup/backup.txt
```

These files contain harmless training content.

## 4.3 Start the Local Web Server

Run:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

The local server should be available at:

```text
http://127.0.0.1:8000
```

Keep the terminal running.

Open another terminal and test:

```bash
curl -i http://127.0.0.1:8000/
```

You should receive an HTTP response from the local server.

**Important:** Python's built-in HTTP server is suitable for basic directory enumeration practice. It is not a complete web application and does not reproduce production authentication, routing, or authorization behavior.

## 4.4 Verify Gobuster

Run:

```bash
gobuster version
```

Then:

```bash
gobuster help
```

Inspect the modes used in this lab:

```bash
gobuster dir --help
```

```bash
gobuster vhost --help
```

```bash
gobuster fuzz --help
```

The exact flags can vary between releases.

Use your installed version's help output as the authoritative reference.

---

# 5. Define the Assessment Scope

Before scanning, document the approved target.

For this exercise:

```text
Target:
http://127.0.0.1:8000

Environment:
Local training web server

Allowed Activities:
- Directory enumeration
- File discovery
- Extension enumeration
- HTTP response analysis
- Controlled parameter fuzzing

Excluded Activities:
- Destructive requests
- Unauthorized authentication attempts
- Denial-of-service testing
- Testing external websites
- Accessing unrelated systems
```

## 5.1 Create a Scope Document

Create:

```text
web-assessment-scope.md
```

Use:

```markdown
# Web Application Assessment Scope

## Assessment Information

- Assessment Name:
- Date:
- Assessor:
- Gobuster Version:

## Target Information

- Target URL:
- Target IP:
- Environment:
- Application Type:

## Authorized Activities

- Directory enumeration.
- File discovery.
- Extension enumeration.
- Virtual host testing.
- Controlled fuzzing.
- Manual verification.

## Restrictions

- No destructive testing.
- No denial-of-service testing.
- No unauthorized access.
- No external targets.
- No data modification.

## Assessment Objectives

- Identify exposed resources.
- Analyze HTTP responses.
- Verify interesting findings.
- Document potential security weaknesses.
```

---

# 6. Directory and File Discovery

Directory enumeration is one of Gobuster's primary use cases.

It attempts candidate paths from a wordlist and evaluates the HTTP responses.

## 6.1 Basic Directory Enumeration

The basic syntax is:

```bash
gobuster dir -u URL -w WORDLIST
```

For the local target:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w /usr/share/wordlists/dirb/common.txt
```

If the wordlist is not installed, create a custom one as described below.

## 6.2 Create a Custom Wordlist

Create:

```text
web-basic.txt
```

Add:

```text
about
contact
assets
admin
api
backup
dashboard
login
profile
uploads
downloads
config
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/web/web-basic.txt
```

Run:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/web/web-basic.txt
```

## 6.3 Save Results

Run:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/web/web-basic.txt \
  -o ~/Gobuster-Lab/Results/web-assessment/directory-results.txt
```

Inspect:

```bash
cat ~/Gobuster-Lab/Results/web-assessment/directory-results.txt
```

## 6.4 Interpret Results

Example output format:

```text
/admin
/about
/contact
/api
/assets
```

Your actual output depends on the target and Gobuster version.

For each discovered path, investigate:

- Does the path exist?
- What HTTP status code is returned?
- Is it a directory or file?
- Does the response contain useful information?
- Is authentication required?
- Is the resource intended to be public?

Do not assume that a discovered path is sensitive.

---

# 7. File Extension Enumeration

Applications often use multiple file extensions.

Examples:

```text
.php
.html
.js
.txt
.json
.xml
```

Extension enumeration helps identify files that may not be discovered by directory names alone.

## 7.1 Create an Extension Wordlist

Create:

```text
web-files.txt
```

Add:

```text
index
login
admin
config
backup
dashboard
robots
sitemap
api
```

## 7.2 Use the Extension Option

The `-x` option specifies file extensions in directory mode.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/web/web-files.txt \
  -x html,txt,js,json
```

Gobuster will test combinations of the supplied words and extensions.

For example:

```text
login.html
login.txt
login.js
login.json
```

## 7.3 Save Extension Results

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/web/web-files.txt \
  -x html,txt,js,json \
  -o ~/Gobuster-Lab/Results/web-assessment/extension-results.txt
```

## 7.4 Assessment Questions

Consider:

1. Which extensions are relevant to the application?
2. Are the discovered files expected?
3. Does a file expose internal information?
4. Does the response contain application source code or only rendered content?
5. Is the file intended to be publicly accessible?

A file extension alone does not indicate a vulnerability.

---

# 8. Status Code Analysis

HTTP status codes help explain how a server responds to a request.

Gobuster uses response information to identify interesting paths.

## 8.1 Common HTTP Status Codes

| Status | Meaning | Assessment Consideration |
|---|---|---|
| 200 | OK | Resource returned successfully |
| 201 | Created | Resource creation succeeded |
| 204 | No Content | Request succeeded without response body |
| 301 | Moved Permanently | Permanent redirect |
| 302 | Found | Temporary redirect |
| 307 | Temporary Redirect | Method-preserving redirect |
| 401 | Unauthorized | Authentication required |
| 403 | Forbidden | Access refused |
| 404 | Not Found | Resource not found |
| 405 | Method Not Allowed | HTTP method not supported |
| 500 | Internal Server Error | Server-side error |

## 8.2 Analyze Your Target

Use curl:

```bash
curl -i http://127.0.0.1:8000/admin
```

Test another path:

```bash
curl -i http://127.0.0.1:8000/backup
```

Compare the responses.

Record:

- Status code.
- Response headers.
- Response body.
- Redirect behavior.
- Any unusual server behavior.

## 8.3 Filter Results

Gobuster directory mode supports status code filtering.

Inspect:

```bash
gobuster dir --help
```

A basic example:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/web/web-basic.txt \
  -s 200,301,302
```

The exact status code options depend on your version.

## 8.4 Understand False Positives

Some applications return the same response for many nonexistent paths.

For example, a custom application might return HTTP 200 for every unknown route.

This can create misleading enumeration results.

To investigate:

1. Request a known path.
2. Request a random nonexistent path.
3. Compare status codes.
4. Compare response lengths.
5. Compare response bodies.
6. Identify whether the application uses a fallback page.

A response should be interpreted in context rather than by status code alone.

---

# 9. Virtual Host Discovery

A web server can host multiple applications using the same IP address.

Virtual hosts allow the server to select an application based on the HTTP `Host` header.

Example:

```text
192.0.2.10
    |
    +-- example.local
    |
    +-- admin.example.local
    |
    +-- api.example.local
```

The example IP is documentation-only.

## 9.1 Understand the Host Header

A request may contain:

```http
GET / HTTP/1.1
Host: example.local
```

The server uses the hostname to determine which virtual host should handle the request.

## 9.2 Create a VHost Wordlist

Create:

```text
vhosts.txt
```

Add:

```text
www
admin
api
dev
test
staging
portal
dashboard
internal
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/web/vhosts.txt
```

## 9.3 Understand VHost Syntax

The general syntax is:

```bash
gobuster vhost -u URL -w WORDLIST
```

For example, against a specifically authorized training domain:

```bash
gobuster vhost \
  -u http://training.local \
  -w ~/Gobuster-Lab/Wordlists/web/vhosts.txt \
  --append-domain
```

The `--append-domain` option appends the base domain to candidate names.

For example:

```text
admin.training.local
api.training.local
dev.training.local
```

Inspect your installed version:

```bash
gobuster vhost --help
```

## 9.4 Local VHost Testing

A basic Python HTTP server does not implement a realistic multi-virtual-host application.

For local practice, you can simulate hostname-based requests with a controlled web server or application configured with multiple hostnames.

If using a local hostname, add a mapping to your hosts file only for your own lab.

Linux:

```text
/etc/hosts
```

Windows:

```text
C:\Windows\System32\drivers\etc\hosts
```

Example mapping:

```text
127.0.0.1 training.local
127.0.0.1 admin.training.local
127.0.0.1 api.training.local
```

A hosts-file entry only maps a name to an IP. It does not automatically create a virtual host on the web server.

The server must also be configured to handle the requested hostnames.

## 9.5 VHost Assessment Questions

1. What is the purpose of the HTTP Host header?
2. How does VHost discovery differ from DNS enumeration?
3. Why can multiple applications share one IP address?
4. Why should a discovered virtual host be manually verified?

---

# 10. Parameter and Endpoint Fuzzing

Gobuster Fuzz Mode replaces the `FUZZ` keyword with entries from a wordlist.

It can be used to test URL paths, query parameters, headers, and request bodies.

## 10.1 URL Fuzzing

The basic syntax is:

```bash
gobuster fuzz -u URL -w WORDLIST
```

For a local training endpoint:

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/FUZZ \
  -w ~/Gobuster-Lab/Wordlists/web/web-basic.txt
```

This tests candidate path values.

## 10.2 Parameter Name Fuzzing

Suppose an application has a search endpoint.

Example:

```text
http://127.0.0.1:8000/search?FUZZ=training
```

The wordlist contains candidate parameter names.

Create:

```text
parameters.txt
```

Add:

```text
q
query
search
term
category
page
sort
filter
id
limit
```

Run:

```bash
gobuster fuzz \
  -u 'http://127.0.0.1:8000/search?FUZZ=training' \
  -w ~/Gobuster-Lab/Wordlists/web/parameters.txt
```

The example is a request-shape exercise. The Python static server does not implement a search endpoint, so meaningful application behavior requires a separate local training application.

## 10.3 Header Fuzzing

Gobuster can replace `FUZZ` in a custom HTTP header.

Example:

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/ \
  -H "X-Training-Header: FUZZ" \
  -w ~/Gobuster-Lab/Wordlists/web/web-basic.txt
```

This is useful for controlled experiments involving application-specific headers.

## 10.4 POST Body Fuzzing

Gobuster can also replace `FUZZ` in request body data.

Example:

```bash
gobuster fuzz \
  -u http://127.0.0.1:8000/ \
  -d "training_field=FUZZ" \
  -w ~/Gobuster-Lab/Wordlists/web/web-basic.txt
```

This example demonstrates the command structure.

A static Python server does not implement application form handling. Use a dedicated local training application when testing meaningful POST behavior.

## 10.5 Fuzzing Considerations

Before fuzzing, define:

- The endpoint.
- The HTTP method.
- The replacement location.
- The expected response.
- The wordlist.
- The permitted request rate.

Fuzzing should be controlled and limited to authorized systems.

---

# 11. Authentication-Aware Assessment

Some web application resources are only accessible after authentication.

Gobuster can send custom headers and cookies in supported modes.

However, discovering an authenticated endpoint and verifying authorization are separate activities.

## 11.1 Understand Authentication

Common authentication mechanisms include:

- Session cookies.
- Bearer tokens.
- Basic authentication.
- Application-specific headers.

## 11.2 Example: Cookie-Based Request

A cookie-based request may look like:

```http
Cookie: session=TRAINING_SESSION
```

In directory mode, the `-c` option can be used for cookies where supported.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/web/web-basic.txt \
  -c "session=TRAINING_SESSION"
```

Use only a test session from an application you control.

## 11.3 Example: Authorization Header

An application may use a bearer token.

Example:

```http
Authorization: Bearer TRAINING_TOKEN
```

Gobuster directory mode supports custom headers through `-H`.

Example:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/web/web-basic.txt \
  -H "Authorization: Bearer TRAINING_TOKEN"
```

Replace the placeholder with a test token issued by your own application.

Never place real production secrets in public command histories, screenshots, or GitHub repositories.

## 11.4 Compare Authenticated and Unauthenticated Results

Perform two controlled scans:

1. Without an authentication header or cookie.
2. With an authorized test session.

Compare:

- Discovered resources.
- Status codes.
- Response lengths.
- Redirect behavior.
- Access differences.

A difference may indicate authentication-dependent behavior, but it does not automatically prove an authorization vulnerability.

---

# 12. Analyze and Verify Findings

Enumeration produces leads that require investigation.

## 12.1 Verification Workflow

```text
Interesting Gobuster Result
          |
          v
Repeat the Request
          |
          v
Inspect HTTP Response
          |
          v
Compare Expected Behavior
          |
          v
Check Authentication Requirements
          |
          v
Evaluate Security Impact
          |
          v
Document Evidence
```

## 12.2 Manual Verification

Use curl to inspect responses.

Example:

```bash
curl -i http://127.0.0.1:8000/about/
```

Inspect response headers:

```bash
curl -I http://127.0.0.1:8000/
```

Follow redirects when needed:

```bash
curl -i -L http://127.0.0.1:8000/
```

Compare response lengths:

```bash
curl -s http://127.0.0.1:8000/ | wc -c
```

Use a nonexistent path as a baseline:

```bash
curl -s http://127.0.0.1:8000/random-nonexistent-page | wc -c
```

These checks help distinguish meaningful resources from generic responses.

## 12.3 Create a Finding Record

For each interesting result, record:

| Field | Description |
|---|---|
| Finding ID | Unique identifier |
| Resource | Discovered URL or endpoint |
| Discovery Method | Gobuster mode |
| HTTP Status | Observed response |
| Verification | Manual confirmation |
| Authentication | Required or not required |
| Evidence | Relevant output |
| Risk | Potential security impact |
| Conclusion | Confirmed, unconfirmed, or informational |

## 12.4 Observation vs Vulnerability

Example:

**Observation:** Gobuster discovered `/backup/`.

This alone does not establish a vulnerability.

Further investigation should determine:

- Whether the resource exists.
- Whether it is intentionally public.
- Whether it contains sensitive information.
- Whether access controls work as intended.

Only evidence-supported conclusions should appear in the final report.

---

# 13. Security Risk Assessment

After verification, evaluate the potential impact.

## 13.1 Common Web Application Risks

| Observation | Potential Risk |
|---|---|
| Exposed backup files | Information disclosure |
| Public configuration files | Infrastructure information exposure |
| Accessible administrative interface | Increased attack surface |
| Unprotected sensitive endpoints | Unauthorized information access |
| Debug pages exposed | Information disclosure |
| Development endpoints exposed | Unintended application functionality |
| Sensitive data in static files | Confidentiality impact |

These are possible risks, not automatic findings.

## 13.2 Severity Classification

| Severity | Description |
|---|---|
| Critical | Severe confirmed impact, such as broad compromise of sensitive systems or data |
| High | Significant unauthorized access or sensitive information exposure |
| Medium | Meaningful but limited security impact |
| Low | Limited exposure with relatively low impact |
| Informational | Observation without a confirmed security weakness |

Severity should consider:

- Exploitability.
- Data sensitivity.
- Authentication requirements.
- Business impact.
- Scope of affected resources.
- Available mitigations.

Do not assign a severity based only on an HTTP status code.

---

# 14. Reporting and Documentation

A professional assessment must include methodology, evidence, limitations, and recommendations.

## 14.1 Create the Report

Create:

```text
web-application-assessment-report.md
```

Use:

```markdown
# Web Application Security Assessment Report

## 1. Executive Summary

Summarize the objective, scope, and assessment outcome.

## 2. Assessment Information

- Assessment Date:
- Assessor:
- Gobuster Version:
- Target:
- Authorization Reference:

## 3. Scope

- Approved URLs:
- Approved IP Addresses:
- Allowed Testing:
- Exclusions:

## 4. Methodology

- Directory Enumeration:
- File Extension Enumeration:
- Status Code Analysis:
- Virtual Host Discovery:
- Parameter Fuzzing:
- Authentication-Aware Testing:

## 5. Findings

### Finding 01

- Title:
- Affected Resource:
- Severity:
- Discovery Method:
- Description:
- Evidence:
- Verification:
- Impact:
- Recommendation:

## 6. Informational Observations

Record observations that did not establish a security weakness.

## 7. Limitations

Document unavailable endpoints, incomplete access,
tool limitations, and untested areas.

## 8. Recommendations

Provide practical security improvements.

## 9. Conclusion

Summarize confirmed findings and remaining risks.

## 10. References

- Gobuster Documentation:
- HTTP Documentation:
- Application Documentation:
```

## 14.2 Evidence Guidelines

Evidence should include:

- Relevant command.
- Relevant output.
- Request and response details.
- Date and time.
- Affected resource.
- Verification method.

Redact:

- Passwords.
- API keys.
- Session tokens.
- Personal information.
- Confidential application data.

## 14.3 Recommendations

Depending on confirmed findings, recommendations may include:

- Remove unnecessary public resources.
- Enforce authentication and authorization.
- Restrict administrative endpoints.
- Remove exposed backup files.
- Review file upload and download permissions.
- Avoid exposing debug information.
- Apply appropriate access controls.
- Monitor unusual requests.

---

# 15. Final Assessment Scenario

You are conducting an authorized assessment of a fictional application called `Training Portal`.

Your objective is to identify exposed resources and document the application's observable behavior.

## Phase 1 — Preparation

1. Create the assessment directory structure.
2. Define the target scope.
3. Prepare a directory wordlist.
4. Prepare a file wordlist.
5. Prepare a virtual host wordlist.
6. Prepare a parameter wordlist.
7. Record your Gobuster version.

## Phase 2 — Directory Enumeration

1. Start the local web server.
2. Run basic directory enumeration.
3. Save the results.
4. Review the discovered paths.
5. Identify interesting resources.

## Phase 3 — File Discovery

1. Prepare a file extension list.
2. Run extension enumeration.
3. Compare results.
4. Verify discovered files manually.

## Phase 4 — HTTP Analysis

1. Inspect discovered paths using curl.
2. Record HTTP status codes.
3. Compare response lengths.
4. Test a nonexistent path.
5. Identify generic responses and possible false positives.

## Phase 5 — VHost Assessment

1. Prepare a VHost wordlist.
2. Configure a local web server that supports multiple hostnames, if available.
3. Perform VHost enumeration within the local environment.
4. Verify any interesting hostname manually.

If you do not have a multi-host training server, document the configuration and command without claiming successful discovery.

## Phase 6 — Fuzzing

1. Prepare a parameter wordlist.
2. Identify a controlled local endpoint.
3. Test URL fuzzing.
4. Review header and body fuzzing syntax.
5. Record response differences.

## Phase 7 — Authentication

1. Identify an application with a test authentication mechanism.
2. Perform a baseline unauthenticated assessment.
3. Repeat with an authorized test session.
4. Compare the results.
5. Document any access differences.

The simple Python server from this lab does not provide authentication. Use a separate local training application for this phase.

## Phase 8 — Final Report

Prepare:

- Assessment scope.
- Wordlist inventory.
- Directory results.
- Extension results.
- HTTP analysis.
- VHost observations.
- Fuzzing observations.
- Authentication comparison.
- Verified findings.
- Final report.

## Expected Deliverables

```text
Web-Application-Assessment/
|
+-- Scope/
|     +-- web-assessment-scope.md
|
+-- Wordlists/
|     +-- web-basic.txt
|     +-- web-files.txt
|     +-- vhosts.txt
|     +-- parameters.txt
|
+-- Results/
|     +-- directory-results.txt
|     +-- extension-results.txt
|     +-- vhost-results.txt
|     +-- fuzz-results.txt
|
+-- Evidence/
|     +-- http-analysis.md
|     +-- verification-notes.md
|     +-- authentication-comparison.md
|
+-- Reports/
      +-- web-application-assessment-report.md
```

Do not create fake findings to fill the report. If no vulnerability is confirmed, report the observations and explain the assessment limitations.

---

# 16. Knowledge Questions

Answer independently.

1. What is a web application assessment?
2. What is the purpose of Gobuster Directory Mode?
3. What is the difference between directory and file enumeration?
4. How does extension enumeration work?
5. What does HTTP status code 200 indicate?
6. What is the difference between HTTP 401 and 403?
7. Why can HTTP 200 responses create false positives?
8. What is a virtual host?
9. What is the purpose of the HTTP Host header?
10. What is the difference between DNS enumeration and VHost enumeration?
11. What does the `FUZZ` keyword represent?
12. Where can Gobuster Fuzz Mode replace `FUZZ`?
13. How can custom headers be used during enumeration?
14. What is the difference between authenticated and unauthenticated enumeration?
15. Why should a discovered endpoint be manually verified?
16. Does a discovered administrative endpoint automatically represent a vulnerability?
17. What information should be included in an assessment report?
18. Why is evidence important?
19. How should severity be determined?
20. Why should assessment scope be defined before testing?

---

# 17. Completion Criteria

- [ ] Web application assessment methodology understood.
- [ ] Local training environment prepared.
- [ ] Assessment scope documented.
- [ ] Directory enumeration completed.
- [ ] File extension enumeration completed.
- [ ] HTTP status codes reviewed.
- [ ] False-positive behavior understood.
- [ ] VHost enumeration syntax understood.
- [ ] Local VHost testing environment reviewed.
- [ ] URL fuzzing completed.
- [ ] Parameter fuzzing syntax understood.
- [ ] Header fuzzing syntax reviewed.
- [ ] POST body fuzzing syntax reviewed.
- [ ] Authentication-aware enumeration understood.
- [ ] Manual verification performed.
- [ ] Findings distinguished from observations.
- [ ] Security risks evaluated.
- [ ] Assessment report completed.
- [ ] Knowledge questions answered.

---

# Part 06 — Real World

<em>Lab 26 — Web Application Assessment Completed</em>

You have combined multiple Gobuster techniques into one structured web application assessment.

The next labs will focus on more specialized scenarios:

| Lab | Topic |
|---|---|
| 26 | Web Application Assessment |
| 27 | API Endpoint Discovery |
| 28 | Internal Web Applications |
| 29 | Authentication Assessment |
| 30 | Multi-Mode Enumeration |
| 31 | Full Assessment |

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>06 — Real World</em><br><br>
  Discover • Analyze • Verify • Assess • Report
</p>

