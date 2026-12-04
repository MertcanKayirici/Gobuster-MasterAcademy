

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 21 — Advanced VHost Enumeration

---

## Course Information

**Course Number:** 21

**Module:** Part 03 — DNS and VHost  
**Difficulty:** Advanced  
**Estimated Reading Time:** 40–45 minutes  
**Prerequisites:** VHost Mode, VHost vs. DNS, HTTP Fundamentals, HTTP Status Codes, Response Analysis, Filtering and Exclusions  
**Tool:** Gobuster  
**Category:** Advanced Virtual Host Enumeration

---

# Table of Contents

1. Introduction to Advanced VHost Enumeration
2. Review of VHost Enumeration
3. Advanced VHost Configuration
4. Domain Appending
5. Hostname-Based Filtering
6. Status Code Filtering
7. Response Length Filtering
8. Baseline and False Positive Analysis
9. Advanced Wordlist Strategies
10. HTTP and HTTPS Considerations
11. Custom Headers and Authentication
12. Threading and Performance
13. Output and Reporting
14. Manual Validation
15. Common Problems
16. Professional Enumeration Workflow
17. Practical Examples
18. Practical Exercises
19. Knowledge Check
20. Summary
21. Final Key Takeaways
22. What's Next?

---

# 1. Introduction to Advanced VHost Enumeration

Basic VHost enumeration tests candidate hostnames against a web server.

Advanced VHost enumeration focuses on improving the accuracy, efficiency, and reliability of those tests.

A professional assessment should not simply collect HTTP responses.

It should determine:

- Which responses are genuinely different.
- Which hostnames are potentially configured.
- Which results are false positives.
- Which candidates require manual verification.
- Which results can be supported by reproducible evidence.

## 1.1 Learning Objectives

By the end of this lesson, you should understand:

- Advanced Gobuster VHost options.
- Domain appending behavior.
- Hostname-based response filtering.
- Status code and response length filtering.
- Baseline comparison.
- Wordlist optimization.
- HTTPS and SNI considerations.
- Request customization.
- Performance tuning.
- Manual validation.
- Professional reporting.

---

# 2. Review of VHost Enumeration

Virtual hosting allows a web server to host multiple websites or applications.

The server may use the HTTP Host header to determine which application should respond.

Example:

```http
GET / HTTP/1.1
Host: admin.example.com
```

Gobuster VHost Mode tests candidate hostnames against a target.

Basic syntax:

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt
```

The candidate hostname may be derived from a wordlist entry or constructed using domain-related options.

## 2.1 Why Advanced Configuration Matters

Consider this result:

```text
admin.example.com → 200
dev.example.com → 200
test.example.com → 200
random.example.com → 200
```

All four hostnames return the same status code.

Does this mean four valid virtual hosts exist?

Not necessarily.

They might all receive the same default virtual host response.

Advanced enumeration helps reduce this uncertainty.

---

# 3. Advanced VHost Configuration

Before running a scan, inspect the available options:

```bash
gobuster vhost --help
```

Current VHost implementations provide options for domain construction and response filtering.

Important options include:

| Option | Purpose |
|---|---|
| `-u` | Target URL |
| `-w` | Wordlist |
| `-t` | Concurrent threads |
| `-o` | Output file |
| `-H` | Custom HTTP header |
| `-a` | User-Agent |
| `-c` | Cookies |
| `-k` | Skip TLS certificate verification |
| `-r` | Follow redirects |
| `--append-domain` | Append the configured domain to wordlist entries |
| `--domain` | Configure the base domain |
| `--exclude-length` | Exclude responses by content length |
| `--exclude-status` | Exclude responses by HTTP status |
| `--exclude-hostname-length` | Exclude responses based on hostname-related response length behavior |

Exact availability and behavior depend on the installed Gobuster release.

Always use the local help output as the final reference.

---

# 4. Domain Appending

One of the most useful VHost features is domain appending.

Suppose your wordlist contains:

```text
admin
api
dev
staging
portal
```

You want to test:

```text
admin.example.com
api.example.com
dev.example.com
staging.example.com
portal.example.com
```

You can configure domain appending.

## 4.1 Example Command

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt \
  --append-domain \
  --domain example.com
```

## 4.2 How It Works

<CodeBlock language="mermaid" editable>
flowchart TD
    A["Read Wordlist"] --> B["admin"]
    B --> C["Append Base Domain"]
    C --> D["admin.example.com"]
    D --> E["Send HTTP Request"]
    E --> F["Analyze Response"]
</CodeBlock>

## 4.3 Without Domain Appending

A wordlist can contain fully qualified hostnames:

```text
admin.example.com
api.example.com
dev.example.com
```

Then:

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w full-hostnames.txt
```

## 4.4 Important Consideration

Do not combine a wordlist of fully qualified hostnames with domain appending unless the resulting hostname construction is intentional.

For example, appending `example.com` to an already qualified hostname could produce an incorrect candidate.

---

# 5. Hostname-Based Filtering

VHost enumeration may produce generic responses that change according to the requested hostname.

For example, a server might return:

```text
Unknown host: admin.example.com
```

and:

```text
Unknown host: dev.example.com
```

The response length changes because the hostname itself changes.

This can complicate response comparison.

Gobuster provides hostname-related exclusion functionality in supported versions.

## 5.1 Excluding Hostname-Dependent Responses

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt \
  --append-domain \
  --domain example.com \
  --exclude-hostname-length
```

This option is intended to help account for response-length behavior influenced by the candidate hostname.

Check the installed version's help and implementation before relying on its exact filtering behavior.

## 5.2 Why This Matters

Imagine these responses:

```text
Unknown host: admin.example.com
Unknown host: dev.example.com
Unknown host: staging.example.com
```

Their content may be structurally identical even though their lengths differ slightly.

A hostname-aware exclusion strategy can help reduce this kind of noise.

---

# 6. Status Code Filtering

HTTP status codes provide useful information about server behavior.

Examples:

| Status | Meaning |
|---|---|
| 200 | OK |
| 301 | Moved Permanently |
| 302 | Found |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |

## 6.1 Exclude Status Codes

Gobuster provides:

```bash
--exclude-status
```

Example:

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt \
  --exclude-status 404
```

This excludes responses with the specified status code.

## 6.2 Why Exclude 404?

Some web servers return 404 for unknown hostnames.

Excluding those responses can make interesting results easier to review.

However, a 404 response can also be associated with a configured virtual host.

Do not automatically discard it without considering the application behavior.

## 6.3 Important Warning

A 403 response may be a useful discovery.

A 401 response may indicate an authentication-protected application.

A 302 response may reveal an interesting redirect.

Filtering should support investigation, not hide important evidence.

---

# 7. Response Length Filtering

Response length can help distinguish virtual host responses from default responses.

Consider this baseline:

```text
Status: 200
Content-Length: 5120
```

Candidate results:

```text
admin.example.com → 5120
dev.example.com → 5120
staging.example.com → 8300
```

The different response length may indicate different content.

However, response length alone is not proof of a valid virtual host.

## 7.1 Exclude Response Lengths

Gobuster provides:

```bash
--exclude-length
```

Example:

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt \
  --exclude-length 5120
```

This excludes responses matching the configured length.

## 7.2 Multiple Length Values

The installed version may support multiple values.

Check:

```bash
gobuster vhost --help
```

Do not assume that separators or accepted input formats are identical across versions.

## 7.3 When to Use Length Filtering

Use it when:

- You have established a reliable baseline.
- Unknown hostnames produce consistent responses.
- Response lengths are useful for distinguishing candidates.
- You have verified that the filter does not hide relevant results.

## 7.4 When Not to Use It

Avoid blindly filtering lengths when:

- The application returns dynamic content.
- Responses contain timestamps.
- Responses include reflected hostnames.
- Different applications produce similar lengths.
- The baseline is unstable.

---

# 8. Baseline and False Positive Analysis

Baseline comparison is one of the most important parts of advanced VHost enumeration.

A baseline represents how the server responds to a hostname that is expected not to exist.

## 8.1 Generate a Baseline

```bash
curl -i \
  -H "Host: random-987654.example.com" \
  http://192.0.2.10/
```

Record:

```text
Status:
Content-Length:
Page Title:
Redirect:
Server Header:
Cookies:
Response Body:
```

## 8.2 Test a Candidate

```bash
curl -i \
  -H "Host: admin.example.com" \
  http://192.0.2.10/
```

Compare it with the baseline.

## 8.3 Compare Multiple Indicators

| Indicator | Baseline | Candidate |
|---|---|---|
| Status code | 200 | 403 |
| Content length | 5120 | 2800 |
| Page title | Default page | Admin Portal |
| Redirect | None | `/login` |
| Cookies | None | Session cookie |

This hypothetical example contains several differences that justify further investigation.

## 8.4 Establish More Than One Baseline

If the server behaves inconsistently, test multiple random hostnames.

Example:

```bash
curl -i \
  -H "Host: random-111.example.com" \
  http://192.0.2.10/
```

```bash
curl -i \
  -H "Host: random-222.example.com" \
  http://192.0.2.10/
```

Compare the responses.

This helps identify generic behavior and unstable application responses.

---

# 9. Advanced Wordlist Strategies

Wordlist quality strongly affects enumeration results.

A large wordlist is not automatically better.

The objective is to test relevant candidates efficiently.

## 9.1 Categorize Hostname Candidates

### Administrative Names

```text
admin
administrator
management
dashboard
control
```

### Development Names

```text
dev
development
test
testing
qa
staging
```

### Application Names

```text
api
app
portal
service
gateway
```

### Infrastructure Names

```text
internal
intranet
vpn
mail
files
```

## 9.2 Build a Custom Wordlist

Create:

```text
vhosts-custom.txt
```

Example:

```text
admin
api
app
dashboard
dev
development
internal
management
portal
qa
staging
test
testing
```

## 9.3 Avoid Unnecessary Duplication

Do not include:

```text
admin
admin
admin
```

Duplicate entries waste requests.

## 9.4 Use Contextual Wordlists

A financial application might use names such as:

```text
payments
billing
finance
accounts
```

A development environment might use:

```text
dev
build
ci
qa
staging
```

Choose candidates based on authorized scope and available context.

---

# 10. HTTP and HTTPS Considerations

VHost enumeration over HTTP and HTTPS can behave differently.

## 10.1 HTTP Example

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt \
  --append-domain \
  --domain example.com
```

## 10.2 HTTPS Example

```bash
gobuster vhost \
  -u https://192.0.2.10 \
  -w vhosts.txt \
  --append-domain \
  --domain example.com \
  -k
```

The `-k` option skips certificate verification.

Use it only when appropriate for the authorized testing environment.

## 10.3 Understanding SNI

SNI stands for Server Name Indication.

It allows a client to indicate the intended hostname during the TLS handshake.

The HTTP Host header is sent after the TLS connection has been established.

These are related but distinct mechanisms.

Changing the HTTP Host header does not necessarily change the SNI hostname.

## 10.4 Manual HTTPS Validation

Use:

```bash
curl --resolve admin.example.com:443:192.0.2.10 \
  https://admin.example.com/
```

This allows the hostname to remain in the URL while directing the connection to the specified IP address.

It is useful when validating hostname-specific HTTPS behavior.

---

# 11. Custom Headers and Authentication

Some applications require additional headers or authentication.

Gobuster supports common request customization options.

## 11.1 Custom Header

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt \
  -H "X-Assessment: authorized-testing"
```

## 11.2 Custom User-Agent

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt \
  -a "Mozilla/5.0"
```

## 11.3 Cookies

```bash
gobuster vhost \
  -u https://192.0.2.10 \
  -w vhosts.txt \
  -c "session=AUTHORIZED_SESSION_VALUE" \
  -k
```

## 11.4 Basic Authentication

```bash
gobuster vhost \
  -u https://192.0.2.10 \
  -w vhosts.txt \
  -U testuser \
  -P testpassword \
  -k
```

Use only authorized test credentials.

## 11.5 Verify the Installed Version

```bash
gobuster vhost --help
```

Check the exact names and availability of request customization options.

---

# 12. Threading and Performance

VHost enumeration sends HTTP requests.

Thread configuration affects how many requests can be processed concurrently.

## 12.1 Configure Threads

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt \
  -t 10
```

## 12.2 Higher Thread Counts

Increasing threads may:

- Reduce total scan time.
- Increase concurrent connections.
- Increase server load.
- Trigger rate limiting.
- Cause unstable responses.

## 12.3 Use Conservative Settings

For an authorized lab:

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt \
  -t 5
```

Start conservatively and increase concurrency only when appropriate.

## 12.4 Timeout and Delay

Gobuster also provides global request timing controls.

Check:

```bash
gobuster vhost --help
```

Options such as `--timeout` and `--delay` can help adapt scanning behavior to the target environment.

---

# 13. Output and Reporting

Save results to a file:

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt \
  --append-domain \
  --domain example.com \
  -o vhost-results.txt
```

## 13.1 Why Save Results?

Saved output helps you:

- Compare multiple runs.
- Review candidate hostnames.
- Document assessment evidence.
- Share results with authorized team members.
- Reproduce findings.

## 13.2 Record the Configuration

A professional report should include:

```text
Target URL:
Target IP:
Target Port:
Protocol:
Gobuster Version:
Wordlist:
Thread Count:
Domain Configuration:
Filtering Options:
Scan Date:
```

## 13.3 Separate Candidates from Confirmed Results

Do not label every Gobuster result as a confirmed virtual host.

Use categories such as:

```text
Candidate:
Manually Validated:
Unconfirmed:
False Positive:
```

---

# 14. Manual Validation

Gobuster automates candidate testing.

Manual validation determines whether the results are meaningful.

## 14.1 Validate a Candidate

```bash
curl -i \
  -H "Host: admin.example.com" \
  http://192.0.2.10/
```

## 14.2 Inspect Headers

```bash
curl -I \
  -H "Host: admin.example.com" \
  http://192.0.2.10/
```

## 14.3 Inspect Response Content

```bash
curl -s \
  -H "Host: admin.example.com" \
  http://192.0.2.10/
```

## 14.4 Compare Against the Baseline

```bash
curl -s \
  -H "Host: random-987654.example.com" \
  http://192.0.2.10/
```

Compare:

- Status codes.
- Content.
- Page titles.
- Redirects.
- Cookies.
- Headers.
- Application-specific behavior.

A candidate becomes more credible when independent checks confirm a consistent hostname-specific response.

---

# 15. Common Problems

## 15.1 Too Many Results

**Possible cause:** Generic default virtual host responses.

**Solution:** Establish a baseline and evaluate response differences.

## 15.2 No Results

**Possible causes:**

- Incorrect target URL.
- Incorrect domain configuration.
- Poor wordlist.
- No name-based virtual hosts.
- Wrong protocol or port.

**Solution:** Validate the target manually and inspect the local help output.

## 15.3 Incorrect Hostname Construction

**Possible cause:** Using fully qualified hostnames with domain appending enabled.

**Solution:** Use short labels with `--append-domain` or full hostnames without it.

## 15.4 HTTPS Certificate Errors

**Possible cause:** The target certificate does not match the IP address.

**Solution:** Understand the SNI and certificate behavior. Use `-k` only when appropriate for authorized testing.

## 15.5 Filtering Hides Interesting Results

**Possible cause:** Excluding status codes or response lengths too aggressively.

**Solution:** Run an initial scan without aggressive exclusions, establish a baseline, then refine filtering.

---

# 16. Professional Enumeration Workflow

Use the following process during an authorized assessment.

## Phase 1 — Define Scope

```text
Target:
Authorized IP:
Allowed Ports:
Allowed Protocols:
Assessment Restrictions:
```

## Phase 2 — Inspect the Target

```bash
curl -i http://192.0.2.10/
```

Understand the default response.

## Phase 3 — Establish Baseline

```bash
curl -i \
  -H "Host: random-987654.example.com" \
  http://192.0.2.10/
```

Record the response.

## Phase 4 — Prepare Wordlist

Create a contextual wordlist containing relevant hostname labels.

## Phase 5 — Run Initial Enumeration

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt \
  --append-domain \
  --domain example.com \
  -t 5 \
  -o initial-results.txt
```

## Phase 6 — Analyze Results

Review:

- Status codes.
- Response lengths.
- Hostname-dependent responses.
- Redirects.
- Application content.

## Phase 7 — Refine Filtering

Use appropriate exclusion options only after understanding the baseline.

## Phase 8 — Validate Candidates

Use `curl` and HTTPS-aware validation when necessary.

## Phase 9 — Correlate with DNS

Inspect candidate hostnames using:

```bash
dig admin.example.com A
dig admin.example.com AAAA
dig admin.example.com CNAME
```

## Phase 10 — Document Findings

Separate DNS evidence, HTTP evidence, and manually validated results.

---

# 17. Practical Examples

All IP addresses and domains are illustrative documentation values. Execute scans only against systems you own or have explicit authorization to assess.

## Example 1 — Domain Appending

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt \
  --append-domain \
  --domain example.com
```

**Objective:** Construct candidate hostnames from short wordlist entries.

## Example 2 — Exclude a Status Code

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt \
  --exclude-status 404
```

**Objective:** Exclude responses with a specified status code.

## Example 3 — Exclude a Known Response Length

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt \
  --exclude-length 5120
```

**Objective:** Filter a known baseline response length.

## Example 4 — Hostname-Related Filtering

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt \
  --append-domain \
  --domain example.com \
  --exclude-hostname-length
```

**Objective:** Reduce hostname-dependent response-length noise.

## Example 5 — HTTPS Enumeration

```bash
gobuster vhost \
  -u https://192.0.2.10 \
  -w vhosts.txt \
  --append-domain \
  --domain example.com \
  -k
```

**Objective:** Test candidate virtual hosts over HTTPS.

## Example 6 — Save Results

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt \
  --append-domain \
  --domain example.com \
  -o advanced-vhost-results.txt
```

**Objective:** Preserve scan output for analysis.

---

# 18. Practical Exercises

## Exercise 1 — Inspect VHost Options

Run:

```bash
gobuster vhost --help
```

Identify:

- Domain appending options.
- Status filtering options.
- Length filtering options.
- Hostname-related filtering options.
- Request customization options.

Compare your installed version with the official repository.

## Exercise 2 — Create a Custom Wordlist

Create:

```text
advanced-vhosts.txt
```

Include at least 15 relevant hostname candidates.

Group them into:

- Administrative.
- Development.
- Application.
- Infrastructure.

## Exercise 3 — Establish a Baseline

Send requests using at least two random hostnames.

Record:

- Status.
- Content length.
- Page title.
- Redirect.
- Response content.

Explain whether the responses are consistent.

## Exercise 4 — Run Advanced Enumeration

Against an authorized lab:

```bash
gobuster vhost \
  -u http://YOUR_LAB_IP \
  -w advanced-vhosts.txt \
  --append-domain \
  --domain YOUR_LAB_DOMAIN \
  -t 5 \
  -o advanced-results.txt
```

Review the results.

## Exercise 5 — Test Filtering

Run a baseline scan first.

Then experiment with:

```bash
--exclude-status
--exclude-length
--exclude-hostname-length
```

Explain how each filtering choice changes the output.

## Exercise 6 — Validate Candidates

Select interesting candidates.

Use:

```bash
curl -i \
  -H "Host: CANDIDATE.YOUR_LAB_DOMAIN" \
  http://YOUR_LAB_IP/
```

Compare each response against your baseline.

## Exercise 7 — Create a Professional Report

Use:

```text
Assessment:
Target:
Authorization:
Gobuster Version:

Target URL:
Target IP:
Target Port:
Protocol:

Wordlist:
Domain Configuration:
Thread Count:
Filtering Options:

Baseline Status:
Baseline Length:
Baseline Redirect:

Candidate Hostname:
Status:
Response Length:
Redirect:
Application Content:

Manual Validation:
DNS Validation:
Final Classification:

Conclusion:
```

---

# 19. Knowledge Check

**Question 1:** What is the primary objective of advanced VHost enumeration?

A) Improve discovery accuracy and result validation  
B) Replace DNS  
C) Scan database ports  
D) Generate passwords

**Question 2:** What does `--append-domain` do?

A) Appends a configured domain to wordlist entries  
B) Changes the target IP  
C) Enables HTTPS  
D) Changes the User-Agent

**Question 3:** What does `--domain` configure?

A) The base domain used for hostname construction  
B) The DNS resolver  
C) The HTTP method  
D) The target port

**Question 4:** What is a baseline response?

A) A reference response from an unknown or invalid hostname  
B) A successful login response  
C) A DNS zone transfer  
D) A list of open ports

**Question 5:** Why is response length filtering useful?

A) It can help exclude known generic responses  
B) It identifies passwords  
C) It changes the server IP  
D) It resolves CNAME records

**Question 6:** Does a 403 response always indicate a false positive?

A) Yes  
B) No

**Question 7:** Why should aggressive filtering be avoided initially?

A) It may hide relevant findings  
B) It increases DNS TTL  
C) It disables HTTP  
D) It changes the wordlist

**Question 8:** What does SNI provide?

A) Hostname information during the TLS handshake  
B) An IPv4 address  
C) A DNS wordlist  
D) An HTTP response code

**Question 9:** What is the purpose of manual validation?

A) Confirm whether a candidate represents meaningful server behavior  
B) Increase thread count  
C) Replace the target URL  
D) Generate random domains

**Question 10:** What should a professional report distinguish?

A) Candidate results and manually validated findings  
B) Only successful HTTP responses  
C) Only status code 200  
D) Only DNS records

---

# 20. Summary

In this lesson, we explored advanced Gobuster VHost enumeration.

We covered:

- Advanced VHost configuration.
- Domain appending.
- Hostname-related filtering.
- HTTP status code filtering.
- Response length filtering.
- Baseline comparison.
- False-positive reduction.
- Wordlist strategies.
- HTTP and HTTPS behavior.
- SNI considerations.
- Custom headers and authentication.
- Threading and performance.
- Output management.
- Manual validation.
- Professional workflows.

The most important principle is that advanced enumeration is not about generating more results.

It is about producing more reliable findings.

---

# 21. Final Key Takeaways

✓ Understand the target before scanning.

✓ Use `--append-domain` and `--domain` intentionally.

✓ Establish a baseline before applying filters.

✓ Use status code filtering carefully.

✓ Use response length filtering only when the baseline is reliable.

✓ Understand hostname-dependent response behavior.

✓ Consider HTTPS and SNI differences.

✓ Select relevant wordlists.

✓ Validate interesting candidates manually.

✓ Separate unconfirmed candidates from verified findings.

✓ Document the exact configuration used during enumeration.

---

# 22. What's Next?

You have now completed **Part 03 — DNS and VHost**.

The next module introduces a different Gobuster capability: **Fuzzing**.

In Part 04, you will learn how the `FUZZ` keyword works, how to test URL paths and parameters, and how to use Gobuster's fuzzing capabilities in controlled environments.

**Next Lesson:** `22_Fuzz_Mode_Introduction.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster VHost CLI Source Code](https://github.com/OJ/gobuster/blob/master/cli/vhost/vhost.go)
- [Gobuster VHost Implementation](https://github.com/OJ/gobuster/blob/master/gobustervhost/gobustervhost.go)
- [Gobuster DNS Implementation](https://github.com/OJ/gobuster/tree/master/gobusterdns)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 9112 — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112)
- [RFC 6066 — TLS Extensions and Server Name Indication](https://www.rfc-editor.org/rfc/rfc6066)
- [Apache Name-Based Virtual Hosting](https://httpd.apache.org/docs/current/vhosts/name-based.html)
- [Nginx Server Names](https://nginx.org/en/docs/http/server_names.html)
- [curl Documentation](https://curl.se/docs/)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

