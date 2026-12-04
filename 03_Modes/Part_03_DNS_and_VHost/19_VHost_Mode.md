

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 19 — VHost Mode

---

## Course Information

**Course Number:** 19

**Module:** Part 03 — DNS and VHost  
**Difficulty:** Intermediate  
**Estimated Reading Time:** 35–40 minutes  
**Prerequisites:** HTTP Fundamentals, DNS Mode, Subdomain Enumeration, IP and CNAME Resolution  
**Tool:** Gobuster  
**Category:** Virtual Host Enumeration

---

# Table of Contents

1. Introduction to VHost Enumeration
2. Understanding Virtual Hosting
3. How the HTTP Host Header Works
4. Name-Based Virtual Hosting
5. VHost Mode vs. DNS Mode
6. Understanding Gobuster VHost Mode
7. Basic VHost Enumeration
8. Important VHost Flags
9. Host Header Manipulation
10. Understanding HTTP Responses
11. False Positives and Response Analysis
12. VHost Enumeration with IP Addresses
13. VHost Enumeration with Custom Ports
14. Authentication and Custom Headers
15. Troubleshooting
16. Professional Enumeration Workflow
17. Practical Examples
18. Practical Exercises
19. Knowledge Check
20. Summary
21. Final Key Takeaways
22. What's Next?

---

# 1. Introduction to VHost Enumeration

Web servers can host multiple websites on a single IP address.

For example:

```text
192.0.2.10
    |
    ├── www.example.com
    ├── admin.example.com
    ├── dev.example.com
    └── staging.example.com
```

All these hostnames may point to the same IP address.

However, the web server can serve different applications depending on the hostname requested by the client.

This is called **Virtual Hosting**.

Gobuster VHost Mode helps discover potential virtual hosts by testing different hostnames against a web server.

## 1.1 Why VHost Enumeration Matters

VHost enumeration can help identify:

- Development environments.
- Staging applications.
- Administrative interfaces.
- Internal application portals.
- Alternative website configurations.
- Hostnames that are not publicly listed in DNS.

## 1.2 Learning Objectives

By the end of this lesson, you should understand:

- What virtual hosting is.
- How the HTTP Host header works.
- How name-based virtual hosting operates.
- How Gobuster VHost Mode works.
- How to configure VHost enumeration.
- How to analyze HTTP responses.
- How to identify false positives.
- How to validate discovered virtual hosts.

---

# 2. Understanding Virtual Hosting

Virtual hosting allows a web server to host multiple websites or applications using shared infrastructure.

Instead of requiring a separate IP address for every website, a server can distinguish requests using hostname information.

## 2.1 Example Infrastructure

Imagine a web server with this configuration:

| Hostname | Application |
|---|---|
| www.example.com | Main website |
| admin.example.com | Administration panel |
| dev.example.com | Development application |
| staging.example.com | Staging environment |

All four hostnames may resolve to:

```text
192.0.2.10
```

The web server uses request information to determine which application should respond.

## 2.2 Types of Virtual Hosting

### Name-Based Virtual Hosting

Multiple hostnames share an IP address.

The server uses the hostname provided in the HTTP request.

### IP-Based Virtual Hosting

Different IP addresses are configured for different websites.

The server can distinguish websites based on the destination IP address.

### Port-Based Virtual Hosting

Different applications or websites are served through different ports.

Example:

```text
192.0.2.10:80
192.0.2.10:8080
192.0.2.10:8443
```

Gobuster VHost Mode primarily focuses on discovering hostnames through HTTP requests.

---

# 3. How the HTTP Host Header Works

The HTTP `Host` header identifies the hostname targeted by an HTTP/1.1 request.

Example:

```http
GET / HTTP/1.1
Host: www.example.com
```

The server receives the request and can use the hostname to select the appropriate virtual host.

## 3.1 Different Host Headers

Request 1:

```http
GET / HTTP/1.1
Host: www.example.com
```

Request 2:

```http
GET / HTTP/1.1
Host: admin.example.com
```

Request 3:

```http
GET / HTTP/1.1
Host: dev.example.com
```

Even if all requests reach the same IP address, the server may return different responses.

## 3.2 Request Processing

<CodeBlock language="mermaid" editable>
flowchart TD
    A["HTTP Client"] --> B["Connect to Server IP"]
    B --> C["Send HTTP Request"]
    C --> D["Read Host Header"]
    D --> E{"Matching Virtual Host?"}
    E -->|Yes| F["Serve Matching Website"]
    E -->|No| G["Serve Default Virtual Host"]
    F --> H["Return HTTP Response"]
    G --> H
</CodeBlock>

## 3.3 Why This Matters for Security Testing

A website may not be discoverable through normal DNS enumeration.

However, the web server might still have a virtual host configured for a particular hostname.

Testing candidate hostnames in the HTTP Host header can reveal these configurations.

---

# 4. Name-Based Virtual Hosting

Name-based virtual hosting is one of the most common virtual hosting configurations.

A single web server can host multiple domains using the same IP address.

Example:

```text
                    Web Server
                   192.0.2.10
                       |
          ┌────────────┼────────────┐
          |            |            |
          v            v            v
     www.example   admin.example  dev.example
          |            |            |
          v            v            v
       Website      Admin Panel   Development
```

The server uses the requested hostname to select the corresponding configuration.

## 4.1 Default Virtual Host

A web server may also have a default virtual host.

When the requested hostname does not match a configured virtual host, the server may return the default website.

This creates an important challenge during enumeration.

A response from the server does not automatically mean that the tested hostname exists as a configured virtual host.

You must compare responses carefully.

---

# 5. VHost Mode vs. DNS Mode

VHost and DNS enumeration are related, but they test different things.

| Feature | DNS Mode | VHost Mode |
|---|---|---|
| Primary mechanism | DNS queries | HTTP requests |
| Main objective | Discover resolvable hostnames | Discover virtual host responses |
| Uses wordlists | Yes | Yes |
| Requires DNS resolution | Yes | Not necessarily for each candidate |
| Tests HTTP behavior | No | Yes |
| Uses Host header | No | Yes |
| Can discover hidden web configurations | Indirectly | Yes |

## 5.1 DNS Enumeration Example

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt
```

This tests candidate subdomains through DNS resolution.

## 5.2 VHost Enumeration Example

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt
```

This tests candidate hostnames against the web server.

## 5.3 Important Difference

A hostname can:

- Resolve through DNS but not have a configured virtual host.
- Have a configured virtual host but not be publicly resolvable.
- Resolve to a different IP address.
- Return the same default website as unknown hostnames.

Therefore, DNS and VHost findings should be validated independently.

---

# 6. Understanding Gobuster VHost Mode

Gobuster provides a dedicated mode:

```text
vhost
```

Basic syntax:

```bash
gobuster vhost \
  -u <TARGET_URL> \
  -w <WORDLIST>
```

The tool generates candidate hostnames using the supplied wordlist and tests them against the target web server.

Example:

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt
```

Conceptually, Gobuster tests requests containing different Host header values.

For example:

```http
Host: admin.example.com
```

```http
Host: dev.example.com
```

```http
Host: staging.example.com
```

The server's responses are then analyzed to identify potentially interesting results.

---

# 7. Basic VHost Enumeration

## 7.1 Basic Command

```bash
gobuster vhost \
  -u http://example.com \
  -w vhosts.txt
```

## 7.2 Target an IP Address

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt
```

## 7.3 Specify a Wordlist

```bash
gobuster vhost \
  -u http://example.com \
  -w /usr/share/wordlists/dirb/common.txt
```

## 7.4 Use a Custom Wordlist

```text
admin
api
dev
development
staging
test
portal
internal
dashboard
```

Save this content as:

```text
vhosts.txt
```

Then execute:

```bash
gobuster vhost \
  -u http://example.com \
  -w vhosts.txt
```

## 7.5 Understanding the Results

An illustrative output might look like:

```text
Found: admin.example.com Status: 200
Found: dev.example.com Status: 200
Found: staging.example.com Status: 403
```

These results indicate candidate virtual hosts that produced responses meeting the tool's detection criteria.

They are not automatically proof that the applications are accessible or vulnerable.

---

# 8. Important VHost Flags

Gobuster VHost Mode uses several options that control request behavior and response analysis.

| Flag | Description |
|---|---|
| `-u` | Target URL |
| `-w` | Wordlist |
| `-t` | Number of concurrent threads |
| `-o` | Output file |
| `-s` | Status codes to include |
| `-b` | Status codes to exclude |
| `-a` | User-Agent |
| `-H` | Custom HTTP header |
| `-c` | Cookies |
| `-k` | Skip TLS certificate verification |
| `-r` | Follow redirects |
| `-v` | Verbose output |
| `--timeout` | Request timeout |
| `--delay` | Delay between requests |

Always check the installed version:

```bash
gobuster vhost --help
```

## 8.1 Thread Configuration

```bash
gobuster vhost \
  -u http://example.com \
  -w vhosts.txt \
  -t 10
```

Higher thread counts increase concurrency.

However, they may also increase server load and trigger rate limits.

## 8.2 Output File

```bash
gobuster vhost \
  -u http://example.com \
  -w vhosts.txt \
  -o vhost-results.txt
```

## 8.3 Verbose Output

```bash
gobuster vhost \
  -u http://example.com \
  -w vhosts.txt \
  -v
```

Verbose output can provide additional information when investigating unexpected results.

## 8.4 Custom User-Agent

```bash
gobuster vhost \
  -u http://example.com \
  -w vhosts.txt \
  -a "Mozilla/5.0"
```

## 8.5 Custom HTTP Header

```bash
gobuster vhost \
  -u http://example.com \
  -w vhosts.txt \
  -H "X-Testing: authorized-assessment"
```

Only send headers that are appropriate for your authorized test environment.

---

# 9. Host Header Manipulation

The Host header is central to VHost enumeration.

Gobuster generates candidate hostnames and tests them against the target.

## 9.1 Manual Host Header Testing

You can understand the underlying behavior using `curl`.

Example:

```bash
curl -i \
  -H "Host: admin.example.com" \
  http://192.0.2.10/
```

This connects to the specified IP address while sending:

```http
Host: admin.example.com
```

## 9.2 Compare Different Hostnames

```bash
curl -i \
  -H "Host: www.example.com" \
  http://192.0.2.10/
```

```bash
curl -i \
  -H "Host: admin.example.com" \
  http://192.0.2.10/
```

```bash
curl -i \
  -H "Host: dev.example.com" \
  http://192.0.2.10/
```

Compare:

- HTTP status code.
- Response headers.
- Response body.
- Page title.
- Redirect location.
- Content length.

## 9.3 Host Header and HTTPS

HTTPS introduces an additional consideration: TLS Server Name Indication (SNI).

For HTTPS connections, the client may send the intended hostname during the TLS handshake.

The HTTP Host header is sent later, after the TLS connection is established.

Therefore, changing only the HTTP Host header does not necessarily reproduce a normal HTTPS connection to another hostname.

For manual HTTPS testing, `curl --resolve` can help:

```bash
curl -i \
  --resolve admin.example.com:443:192.0.2.10 \
  https://admin.example.com/
```

This directs the hostname to the specified IP address while preserving the hostname in the URL and TLS connection.

---

# 10. Understanding HTTP Responses

VHost enumeration depends on analyzing server responses.

Different HTTP responses may indicate different server behaviors.

## 10.1 HTTP 200 OK

```text
200 OK
```

The server returned a successful HTTP response.

However, a 200 response alone does not prove that a valid virtual host exists.

The default virtual host may return 200 for every unknown hostname.

## 10.2 HTTP 301 and 302

```text
301 Moved Permanently
302 Found
```

The server redirected the request.

Inspect the `Location` header.

## 10.3 HTTP 403 Forbidden

```text
403 Forbidden
```

The server understood the request but refused to fulfill it.

A 403 response may still be interesting because the hostname could correspond to a configured but restricted application.

## 10.4 HTTP 404 Not Found

```text
404 Not Found
```

The requested resource was not found.

A 404 response does not necessarily mean that the virtual host is invalid.

## 10.5 Response Analysis Table

| Status | Possible Interpretation |
|---|---|
| 200 | Successful response |
| 301 | Permanent redirect |
| 302 | Temporary redirect |
| 403 | Access denied |
| 404 | Resource not found |
| 500 | Server-side error |

Always investigate the response content and behavior rather than relying only on status codes.

---

# 11. False Positives and Response Analysis

One of the biggest challenges in VHost enumeration is identifying false positives.

## 11.1 What Is a False Positive?

A false positive occurs when a result appears interesting but does not represent a genuine discovery.

For example, imagine the default virtual host returns:

```text
Status: 200
Content-Length: 5000
```

for every unknown hostname.

Gobuster may encounter many responses with identical characteristics.

Those responses may not represent real virtual hosts.

## 11.2 Baseline Comparison

Before enumeration, send a request using a deliberately nonexistent hostname.

Example:

```bash
curl -i \
  -H "Host: random-987654.example.com" \
  http://192.0.2.10/
```

Record:

- Status code.
- Content length.
- Page title.
- Response headers.
- Redirect behavior.

This provides a baseline for comparison.

## 11.3 Compare Candidate Responses

Test a candidate:

```bash
curl -i \
  -H "Host: admin.example.com" \
  http://192.0.2.10/
```

Compare it with the baseline.

A meaningful difference may include:

- Different page content.
- Different response status.
- Different redirect.
- Different application title.
- Different cookies.
- Different server headers.

## 11.4 Do Not Trust One Indicator

A different status code is useful evidence, but not conclusive by itself.

Likewise, a different response size does not independently prove a valid virtual host.

Use multiple indicators.

---

# 12. VHost Enumeration with IP Addresses

VHost enumeration can target an IP address directly.

Example:

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt
```

This is useful when:

- The server IP is already known.
- DNS records are incomplete.
- You want to test candidate hostnames against one server.
- You are investigating name-based virtual hosting.

## 12.1 Important Consideration

The target URL determines where Gobuster sends requests.

The candidate hostnames are used to test the server's virtual host configuration.

This does not mean that the candidate hostnames must resolve publicly through DNS.

---

# 13. VHost Enumeration with Custom Ports

Web applications may run on non-standard ports.

Examples:

```text
http://192.0.2.10:8080
http://192.0.2.10:8000
https://192.0.2.10:8443
```

Gobuster can target a URL containing a port.

Example:

```bash
gobuster vhost \
  -u http://192.0.2.10:8080 \
  -w vhosts.txt
```

## 13.1 Why Custom Ports Matter

Different services may use different ports.

A virtual host configured on port 8080 may behave differently from the same hostname on port 80.

Do not assume that virtual hosting is configured identically across every port.

---

# 14. Authentication and Custom Headers

Some virtual hosts require authentication or additional request headers.

Gobuster supports common HTTP request customization options.

## 14.1 Cookies

Example:

```bash
gobuster vhost \
  -u https://example.com \
  -w vhosts.txt \
  -c "session=AUTHORIZED_SESSION_VALUE"
```

## 14.2 Basic Authentication

Example:

```bash
gobuster vhost \
  -u https://example.com \
  -w vhosts.txt \
  -U testuser \
  -P testpassword
```

Use only credentials belonging to an authorized test account.

## 14.3 Custom Headers

```bash
gobuster vhost \
  -u https://example.com \
  -w vhosts.txt \
  -H "X-Environment: testing"
```

## 14.4 Verify Before Using

Available flags and behavior may vary between Gobuster versions.

Check:

```bash
gobuster vhost --help
```

---

# 15. Troubleshooting

## 15.1 No Results

Possible causes:

- Incorrect target URL.
- Incorrect protocol.
- Inappropriate wordlist.
- No matching virtual hosts.
- Server configuration does not use name-based virtual hosting.
- Responses are filtered or indistinguishable.

Recommended checks:

```bash
curl -i http://TARGET/
```

Then manually test a known hostname.

## 15.2 Too Many Results

Possible causes:

- Default virtual host returns the same response for unknown names.
- Wildcard-like server behavior.
- Reverse proxy configuration.
- Generic redirect responses.

Recommended approach:

1. Establish a baseline.
2. Compare response bodies.
3. Inspect redirects.
4. Compare response headers.
5. Validate candidates manually.

## 15.3 Connection Refused

Possible causes:

- Target service is not running.
- Incorrect port.
- Firewall restrictions.
- Network routing problems.

Test:

```bash
curl -I http://192.0.2.10
```

## 15.4 TLS Certificate Errors

For authorized testing environments, Gobuster provides:

```bash
-k
```

Example:

```bash
gobuster vhost \
  -u https://192.0.2.10 \
  -w vhosts.txt \
  -k
```

This skips TLS certificate verification.

It does not make the connection secure or validate the server's identity.

## 15.5 Redirect Problems

Use:

```bash
-r
```

when following redirects is appropriate.

Inspect the redirect destination before interpreting the result.

---

# 16. Professional Enumeration Workflow

Use a controlled approach when performing VHost enumeration.

## Phase 1 — Identify the Target

Record:

```text
Target URL:
Target IP:
Target Port:
Protocol:
Authorization:
Gobuster Version:
```

## Phase 2 — Establish a Baseline

Send a request with an invalid hostname.

```bash
curl -i \
  -H "Host: random-987654.example.com" \
  http://192.0.2.10/
```

Record the response.

## Phase 3 — Select a Wordlist

Use relevant hostname candidates:

```text
admin
api
dev
development
staging
test
portal
internal
dashboard
```

## Phase 4 — Run Gobuster

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt \
  -t 10 \
  -o vhost-results.txt
```

## Phase 5 — Analyze Responses

Review:

- Status codes.
- Response lengths.
- Redirects.
- Page titles.
- Headers.
- Cookies.

## Phase 6 — Validate Candidates

Use `curl` to test interesting hostnames manually.

## Phase 7 — Correlate with DNS

Check whether discovered hostnames resolve through DNS.

A VHost discovery and a DNS discovery are different types of evidence.

## Phase 8 — Document Findings

Record:

- Candidate hostname.
- Target IP.
- Target port.
- HTTP response.
- Baseline comparison.
- Validation result.
- Notes.

---

# 17. Practical Examples

All addresses and domains below are illustrative documentation values. Perform testing only against authorized infrastructure.

## Example 1 — Basic VHost Enumeration

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt
```

**Objective:** Test candidate virtual hosts against an IP address.

## Example 2 — Custom Thread Count

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt \
  -t 10
```

**Objective:** Configure concurrent requests.

## Example 3 — Save Results

```bash
gobuster vhost \
  -u http://192.0.2.10 \
  -w vhosts.txt \
  -o vhost-results.txt
```

**Objective:** Save enumeration output.

## Example 4 — HTTPS Enumeration

```bash
gobuster vhost \
  -u https://192.0.2.10 \
  -w vhosts.txt \
  -k
```

**Objective:** Test HTTPS while skipping certificate verification in an authorized lab.

## Example 5 — Custom Port

```bash
gobuster vhost \
  -u http://192.0.2.10:8080 \
  -w vhosts.txt
```

**Objective:** Test a web service on a non-standard port.

## Example 6 — Manual Host Header Validation

```bash
curl -i \
  -H "Host: admin.example.com" \
  http://192.0.2.10/
```

**Objective:** Verify the server's response to a candidate hostname.

---

# 18. Practical Exercises

## Exercise 1 — Understand Virtual Hosting

Explain:

1. What is virtual hosting?
2. Why can multiple websites share one IP?
3. What role does the HTTP Host header play?

## Exercise 2 — Compare Host Headers

Using an authorized test server, send:

```bash
curl -i -H "Host: www.example.com" http://TARGET/
```

Then:

```bash
curl -i -H "Host: admin.example.com" http://TARGET/
```

Compare the responses.

## Exercise 3 — Create a VHost Wordlist

Create a file named:

```text
vhosts.txt
```

Add:

```text
admin
api
dev
staging
test
portal
dashboard
internal
```

Explain why each candidate might be useful.

## Exercise 4 — Run Gobuster

```bash
gobuster vhost \
  -u http://YOUR_AUTHORIZED_TARGET \
  -w vhosts.txt \
  -o results.txt
```

Document the output.

## Exercise 5 — Identify False Positives

1. Send a request with a random hostname.
2. Record the baseline response.
3. Compare candidate responses.
4. Identify which responses are genuinely different.
5. Explain why status codes alone are insufficient.

## Exercise 6 — Prepare a VHost Report

Use:

```text
Assessment:
Target:
Target IP:
Target Port:
Authorization:
Gobuster Version:
Wordlist:

Baseline Status:
Baseline Response Length:
Baseline Redirect:

Candidate Hostname:
HTTP Status:
Response Length:
Redirect:
Page Title:
Header Differences:

Manual Validation:
DNS Validation:
Conclusion:
```

---

# 19. Knowledge Check

**Question 1:** What is virtual hosting?

A) Hosting multiple websites using shared server infrastructure  
B) Encrypting DNS queries  
C) Scanning network ports  
D) Creating DNS wordlists

**Question 2:** Which HTTP header identifies the requested hostname in HTTP/1.1?

A) User-Agent  
B) Host  
C) Cookie  
D) Accept

**Question 3:** Which Gobuster mode discovers virtual hosts?

A) DNS  
B) Dir  
C) VHost  
D) Fuzz

**Question 4:** Which command starts basic VHost enumeration?

A) `gobuster dns`  
B) `gobuster vhost`  
C) `gobuster dir`  
D) `gobuster s3`

**Question 5:** Can two hostnames share the same IP address?

A) Yes  
B) No

**Question 6:** Does a 200 response automatically prove a valid virtual host?

A) Yes  
B) No

**Question 7:** Why is baseline comparison important?

A) To identify generic responses and potential false positives  
B) To increase DNS TTL  
C) To change the server IP  
D) To generate passwords

**Question 8:** What does the `-k` option do?

A) Changes the HTTP method  
B) Skips TLS certificate verification  
C) Enables DNS wildcard detection  
D) Changes the target port

**Question 9:** Does VHost enumeration require every candidate hostname to resolve through public DNS?

A) Yes  
B) No

**Question 10:** What is SNI used for?

A) Providing hostname information during the TLS handshake  
B) Changing DNS wordlists  
C) Filtering HTTP status codes  
D) Resolving IPv4 addresses

---

# 20. Summary

In this lesson, we explored Gobuster VHost Mode and virtual hosting.

We covered:

- Virtual hosting fundamentals.
- Name-based, IP-based, and port-based hosting.
- HTTP Host headers.
- VHost and DNS differences.
- Gobuster VHost syntax.
- Important command-line options.
- Manual Host header testing.
- HTTP response analysis.
- False-positive identification.
- IP and custom-port targeting.
- Authentication and custom headers.
- Troubleshooting.
- Professional enumeration workflows.

The most important principle is that VHost enumeration is based on HTTP behavior, not simply DNS resolution.

---

# 21. Final Key Takeaways

✓ Virtual hosting allows multiple websites to share server infrastructure.

✓ The HTTP Host header identifies the requested hostname in HTTP/1.1.

✓ Gobuster VHost Mode tests candidate hostnames against a web server.

✓ DNS Mode and VHost Mode perform different tasks.

✓ Candidate hostnames do not necessarily need public DNS resolution.

✓ A 200 response does not automatically prove a valid virtual host.

✓ Baseline comparison helps identify false positives.

✓ HTTPS introduces the additional SNI consideration.

✓ Custom ports can host different virtual host configurations.

✓ Always validate interesting results manually.

---

# 22. What's Next?

In the next lesson, we will study **VHost vs. DNS**.

You will compare both techniques in detail, understand their strengths and limitations, and learn when to choose each method during a professional security assessment.

**Next Lesson:** `20_VHost_vs_DNS.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster VHost Mode Source Code](https://github.com/OJ/gobuster/tree/master/gobustervhost)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 9112 — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112)
- [RFC 6066 — TLS Extensions and Server Name Indication](https://www.rfc-editor.org/rfc/rfc6066)
- [Apache Name-Based Virtual Host Support](https://httpd.apache.org/docs/current/vhosts/name-based.html)
- [Nginx Server Names](https://nginx.org/en/docs/http/server_names.html)
- [curl Documentation](https://curl.se/docs/)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

