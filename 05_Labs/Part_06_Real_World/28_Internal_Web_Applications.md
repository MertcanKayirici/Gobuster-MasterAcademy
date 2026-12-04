

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 28 — Internal Web Applications

---

## Lab Information

**Lab Number:** 28  
**Category:** Internal Network Web Application Assessment  
**Difficulty:** Advanced  
**Estimated Duration:** 120–150 Minutes  
**Tool:** Gobuster  
**Modes:** Directory Mode, VHost Mode, DNS Mode  
**Lab Type:** Practical Assessment

---

# Table of Contents

1. Lab Objective
2. Understanding Internal Web Applications
3. Internal Network Architecture
4. Internal Web Application Discovery
5. Prepare the Lab Environment
6. Configure a Local Internal Web Application
7. Internal Directory Enumeration
8. Virtual Host Discovery
9. Internal DNS and Hostname Resolution
10. Response Analysis
11. Common Internal Web Application Risks
12. Troubleshooting
13. Assessment Documentation
14. Final Assessment Scenario
15. Knowledge Questions
16. Completion Criteria

---

# 1. Lab Objective

The objective of this lab is to understand how internal web applications are discovered and assessed using Gobuster.

Unlike public-facing web applications, internal applications may only be accessible from specific network segments.

By the end of this lab, you should be able to:

- Explain what an internal web application is.
- Understand intranet architecture.
- Identify common internal application types.
- Understand private IP addressing.
- Understand internal DNS and hostname resolution.
- Perform directory enumeration against a local internal application.
- Understand virtual host discovery.
- Identify differences between public and internal web applications.
- Analyze HTTP responses.
- Document internal application discovery results.
- Understand the security risks associated with exposed internal services.

This lab focuses on controlled discovery and documentation, not exploitation.

---

# 2. Understanding Internal Web Applications

An internal web application is a web-based service designed to be accessed from a restricted network.

Unlike public websites, these applications are generally intended for employees, administrators, developers, or other authorized users.

Examples include:

- Internal employee portals.
- Human resources systems.
- Inventory management systems.
- Internal dashboards.
- Development environments.
- Monitoring platforms.
- Internal documentation systems.
- Administrative interfaces.

## 2.1 Public vs Internal Web Applications

| Feature | Public Web Application | Internal Web Application |
|---|---|---|
| Accessibility | Public internet | Restricted network |
| Users | General users | Authorized internal users |
| Network | Public-facing infrastructure | Private network |
| DNS | Public DNS | Internal DNS or hosts |
| Authentication | Often required | Often required |
| Exposure | Internet-facing | Network-dependent |
| Security concerns | Public attack surface | Internal attack surface |

An internal application is not automatically secure just because it is not publicly accessible.

## 2.2 Common Internal Application Names

Internal services may use hostnames such as:

```text
intranet.local
portal.internal
hr.internal
dev.internal
staging.internal
admin.internal
monitoring.internal
```

These are illustrative names for training.

Real environments may use different internal naming conventions.

## 2.3 Why Internal Applications Matter

Internal applications may contain sensitive business information.

Examples:

- Employee records.
- Internal reports.
- Development credentials.
- Infrastructure information.
- Operational dashboards.
- Application configuration.
- Business documentation.

A security assessment should identify which services exist, who can access them, and whether their exposure is appropriate.

---

# 3. Internal Network Architecture

Understanding the network environment helps you interpret discovery results.

## 3.1 Private IPv4 Address Ranges

Private IPv4 addresses are commonly used in internal networks.

| Range | CIDR |
|---|---|
| `10.0.0.0` – `10.255.255.255` | `10.0.0.0/8` |
| `172.16.0.0` – `172.31.255.255` | `172.16.0.0/12` |
| `192.168.0.0` – `192.168.255.255` | `192.168.0.0/16` |

These ranges are not directly routable over the public internet.

However, private addressing does not guarantee that a service is protected from unauthorized access.

## 3.2 Example Internal Network

```text
                 Internal Network
                        |
          +-------------+-------------+
          |             |             |
          v             v             v
      Web Server    Application    Monitoring
      10.10.0.10    10.10.0.20     10.10.0.30
          |             |             |
          v             v             v
       Intranet       HR Portal      Dashboard
```

This is a conceptual network diagram.

It does not represent a real network.

## 3.3 Internal Network Segmentation

Organizations often separate systems into network segments.

Examples:

- User network.
- Server network.
- Management network.
- Development network.
- Production network.

Network segmentation helps limit unnecessary communication between systems.

During an authorized assessment, always respect the agreed network scope.

## 3.4 Internal DNS

Internal DNS allows systems to resolve internal hostnames.

For example:

```text
intranet.internal  -> 10.10.0.10
hr.internal        -> 10.10.0.20
dev.internal       -> 10.10.0.30
```

Internal DNS records may not be available through public DNS servers.

This is one reason internal web application discovery differs from public web enumeration.

---

# 4. Internal Web Application Discovery

Internal application discovery can involve several techniques.

## 4.1 Discovery Workflow

```text
Confirm Authorized Network Scope
              |
              v
Identify Accessible Web Services
              |
              v
Identify Hostnames
              |
              v
Resolve Internal DNS
              |
              v
Inspect HTTP Responses
              |
              v
Enumerate Directories
              |
              v
Check Virtual Hosts
              |
              v
Verify Candidate Applications
              |
              v
Document Results
```

## 4.2 Common Discovery Methods

| Method | Purpose |
|---|---|
| DNS enumeration | Identify internal hostnames |
| Directory enumeration | Discover paths |
| VHost enumeration | Identify hostname-based applications |
| HTTP header inspection | Understand server responses |
| Manual browsing | Verify application behavior |
| Documentation review | Identify intended services |

## 4.3 Gobuster Modes Used in This Lab

| Mode | Purpose |
|---|---|
| `dir` | Discover directories and files |
| `vhost` | Discover virtual hosts |
| `dns` | Discover DNS subdomains |

Each mode has a different purpose.

Do not confuse directory enumeration with hostname discovery.

---

# 5. Prepare the Lab Environment

This lab uses a local application to simulate an internal web service.

The application will bind to the loopback interface by default.

It will not be exposed to your local network.

## 5.1 Create the Lab Structure

Run:

```bash
mkdir -p ~/Gobuster-Lab/Targets/internal-web
mkdir -p ~/Gobuster-Lab/Wordlists/internal
mkdir -p ~/Gobuster-Lab/Results/internal
mkdir -p ~/Gobuster-Lab/Reports/internal
```

Move into the target directory:

```bash
cd ~/Gobuster-Lab/Targets/internal-web
```

## 5.2 Verify Network Configuration

Display your network interfaces:

```bash
ip addr
```

Display routing information:

```bash
ip route
```

Inspect the loopback interface:

```bash
ip addr show lo
```

The loopback address is:

```text
127.0.0.1
```

This address refers to your own machine.

## 5.3 Verify Local Connectivity

Run:

```bash
ping -c 3 127.0.0.1
```

Check whether port 8000 is already in use:

```bash
ss -ltnp | grep ':8000'
```

If another service is using the port, choose a different port for the lab.

---

# 6. Configure a Local Internal Web Application

We will create a simple Python web application with several internal-style paths.

## 6.1 Create the Application

Create:

```text
app.py
```

Add:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer
from urllib.parse import urlparse


class InternalAppHandler(BaseHTTPRequestHandler):

    def do_GET(self):
        path = urlparse(self.path).path

        routes = {
            "/": (
                200,
                "Internal Portal",
                "text/plain"
            ),
            "/dashboard": (
                200,
                "Internal Dashboard",
                "text/plain"
            ),
            "/hr": (
                200,
                "Human Resources Portal",
                "text/plain"
            ),
            "/inventory": (
                200,
                "Inventory Management",
                "text/plain"
            ),
            "/reports": (
                200,
                "Internal Reports",
                "text/plain"
            ),
            "/health": (
                200,
                '{"status":"healthy"}',
                "application/json"
            ),
            "/robots.txt": (
                200,
                "User-agent: *\nDisallow: /internal-docs\n",
                "text/plain"
            ),
            "/internal-docs": (
                200,
                "Training documentation endpoint",
                "text/plain"
            )
        }

        if path in routes:
            status, body, content_type = routes[path]

            self.send_response(status)
            self.send_header("Content-Type", content_type)
            self.send_header("Content-Length", str(len(body.encode())))
            self.end_headers()
            self.wfile.write(body.encode())
        else:
            body = "Not Found"

            self.send_response(404)
            self.send_header("Content-Type", "text/plain")
            self.send_header("Content-Length", str(len(body)))
            self.end_headers()
            self.wfile.write(body.encode())

    def log_message(self, format, *args):
        print("[HTTP]", format % args)


if __name__ == "__main__":
    server = HTTPServer(
        ("127.0.0.1", 8000),
        InternalAppHandler
    )

    print("Internal training application running on port 8000")

    server.serve_forever()
```

This is a deliberately simple training server.

It does not implement real authentication, virtual hosting, or production application behavior.

## 6.2 Start the Application

Run:

```bash
python3 app.py
```

Expected message:

```text
Internal training application running on port 8000
```

Keep this terminal open.

## 6.3 Verify the Application

Open another terminal.

Test the root:

```bash
curl -i http://127.0.0.1:8000/
```

Test the dashboard:

```bash
curl -i http://127.0.0.1:8000/dashboard
```

Test the HR portal:

```bash
curl -i http://127.0.0.1:8000/hr
```

Test the health endpoint:

```bash
curl -i http://127.0.0.1:8000/health
```

Test a nonexistent path:

```bash
curl -i http://127.0.0.1:8000/nonexistent
```

Record the differences between valid and nonexistent paths.

---

# 7. Internal Directory Enumeration

Directory enumeration helps identify paths exposed by an internal web application.

## 7.1 Create an Internal Wordlist

Create:

```text
internal-directories.txt
```

Add:

```text
dashboard
admin
hr
inventory
reports
monitoring
health
status
internal-docs
documentation
api
backup
config
robots.txt
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/internal/internal-directories.txt
```

## 7.2 Basic Directory Enumeration

Run:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/internal/internal-directories.txt
```

Observe:

- Discovered paths.
- HTTP status codes.
- Response lengths.
- Request failures.
- Execution time.

## 7.3 Save the Results

Run:

```bash
gobuster dir \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/internal/internal-directories.txt \
  -o ~/Gobuster-Lab/Results/internal/directory-results.txt
```

Inspect:

```bash
cat ~/Gobuster-Lab/Results/internal/directory-results.txt
```

## 7.4 Analyze Important Paths

The training application contains:

```text
/dashboard
/hr
/inventory
/reports
/health
/robots.txt
/internal-docs
```

Compare the actual output with this known route list.

Some paths in the wordlist do not exist.

Identify:

- Confirmed paths.
- Missing paths.
- Unexpected responses.
- Paths that require additional manual verification.

## 7.5 Inspect robots.txt

Run:

```bash
curl -i http://127.0.0.1:8000/robots.txt
```

The training application returns:

```text
User-agent: *
Disallow: /internal-docs
```

A robots.txt entry is not an access control mechanism.

A path listed in robots.txt may still be accessible.

Do not assume that a disallowed path is confidential or vulnerable.

## 7.6 Compare Status Codes

Run:

```bash
curl -i http://127.0.0.1:8000/internal-docs
```

Compare with:

```bash
curl -i http://127.0.0.1:8000/not-a-real-path
```

Explain why manually checking a discovered path is important.

---

# 8. Virtual Host Discovery

A virtual host allows one web server to serve multiple websites or applications using different hostnames.

For example:

```text
intranet.internal
hr.internal
dev.internal
```

All three names could resolve to the same IP address while serving different applications.

## 8.1 Understand the Host Header

An HTTP request can contain a Host header:

```http
GET / HTTP/1.1
Host: intranet.internal
```

The server may use this hostname to decide which application should respond.

This is different from discovering directories.

## 8.2 Important Lab Limitation

The Python server created in Section 6 does not implement virtual-host routing.

It returns the same route behavior regardless of the Host header.

Therefore, Gobuster VHost Mode against this server cannot demonstrate meaningful virtual-host discovery.

We will use a controlled local name-resolution exercise to understand the hostname concept, then use VHost Mode syntax in a separate authorized environment.

## 8.3 Inspect VHost Mode

Run:

```bash
gobuster vhost --help
```

Review the options supported by your installed version.

## 8.4 Understand VHost Syntax

A typical Gobuster VHost command is:

```bash
gobuster vhost \
  -u https://example.com \
  --append-domain \
  -w vhosts.txt
```

This is a syntax example only.

Do not run it against an unrelated production domain.

For an authorized assessment, replace the example host with the explicitly approved target and use a wordlist appropriate to the agreed scope.

## 8.5 Prepare a VHost Wordlist

Create:

```text
internal-vhosts.txt
```

Add:

```text
intranet
portal
hr
admin
dev
staging
monitoring
inventory
reports
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/internal/internal-vhosts.txt
```

Inspect it:

```bash
cat ~/Gobuster-Lab/Wordlists/internal/internal-vhosts.txt
```

## 8.6 Understand VHost Results

During a properly configured VHost assessment, compare:

- HTTP status.
- Response length.
- Redirect behavior.
- Page title.
- Server response.
- Hostname resolution.
- Application identity.

A different status code does not automatically prove that a virtual host exists.

The target may return a default page for unknown Host headers.

---

# 9. Internal DNS and Hostname Resolution

Internal DNS is frequently used to resolve application hostnames.

## 9.1 Understand the Hosts File

Linux commonly uses:

```text
/etc/hosts
```

Inspect it:

```bash
cat /etc/hosts
```

A hosts file can contain static hostname mappings.

For example:

```text
127.0.0.1 intranet.lab
127.0.0.1 hr.lab
127.0.0.1 dev.lab
```

These entries are only local examples.

## 9.2 Add Controlled Lab Hostnames

If you want to practice local hostname resolution, back up the hosts file first:

```bash
sudo cp /etc/hosts /etc/hosts.gobuster-lab.backup
```

Edit it:

```bash
sudo nano /etc/hosts
```

Add:

```text
127.0.0.1 intranet.lab
127.0.0.1 hr.lab
127.0.0.1 dev.lab
```

Save the file.

## 9.3 Verify Hostname Resolution

Run:

```bash
getent hosts intranet.lab
```

Run:

```bash
getent hosts hr.lab
```

Run:

```bash
getent hosts dev.lab
```

Each hostname should resolve to the loopback address.

## 9.4 Test the Application Through a Hostname

Run:

```bash
curl -i http://intranet.lab:8000/
```

Then:

```bash
curl -i http://hr.lab:8000/hr
```

The same local application will respond because the training server does not implement separate virtual hosts.

This exercise demonstrates hostname resolution, not virtual-host isolation.

## 9.5 Restore the Hosts File

When finished, remove the three lab entries.

Alternatively, restore the backup:

```bash
sudo cp /etc/hosts.gobuster-lab.backup /etc/hosts
```

Only do this if you have not made other changes to the hosts file since creating the backup.

---

# 10. Response Analysis

Internal applications can produce responses that differ from public-facing websites.

A professional assessment should analyze these responses rather than relying only on status codes.

## 10.1 Inspect Response Headers

Run:

```bash
curl -I http://127.0.0.1:8000/dashboard
```

Inspect:

- Server.
- Content-Type.
- Content-Length.
- Cache-Control.
- Redirect headers.

## 10.2 Compare Valid and Invalid Paths

Run:

```bash
curl -i http://127.0.0.1:8000/hr
```

Then:

```bash
curl -i http://127.0.0.1:8000/unknown
```

Compare:

- Status code.
- Response body.
- Response length.
- Content type.

## 10.3 Understand False Positives

A false positive occurs when a tool reports a candidate that is not actually a valid resource.

Possible causes include:

- Custom 404 pages.
- Redirects.
- Generic application responses.
- Wildcard routing.
- Reverse proxy behavior.
- Default virtual hosts.

Manual verification helps reduce incorrect conclusions.

## 10.4 Record Findings

For each candidate, document:

| Field | Description |
|---|---|
| Path | Candidate URL path |
| Status | HTTP response status |
| Content Type | Response content type |
| Length | Response size |
| Verification | Manual verification result |
| Notes | Additional observations |

---

# 11. Common Internal Web Application Risks

Internal applications can have security weaknesses even when they are not directly exposed to the internet.

## 11.1 Weak Access Controls

An internal application may trust network location instead of implementing appropriate user authentication and authorization.

Network location should not be the only security control.

## 11.2 Exposed Administrative Interfaces

Examples:

```text
/admin
/management
/console
/monitoring
```

These paths may provide access to sensitive operations.

Their discovery does not establish that access is possible or unauthorized.

## 11.3 Development and Staging Applications

Development and staging environments may contain:

- Debugging features.
- Test data.
- Incomplete access controls.
- Temporary configuration.
- Verbose error messages.

They should be included in authorized asset inventories.

## 11.4 Information Disclosure

Internal pages may expose:

- Hostnames.
- Internal IP addresses.
- Application versions.
- Configuration details.
- Development metadata.

Sensitive information should be handled carefully.

## 11.5 Insufficient Network Segmentation

If an internal application is reachable from network segments that do not require access, its exposure may exceed operational requirements.

Network access should follow least-privilege principles.

---

# 12. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| Connection refused | Application is not running | Start `app.py` |
| Connection timeout | Network or firewall issue | Verify local connectivity |
| Port already in use | Another service uses port 8000 | Select another port |
| No paths discovered | Incorrect URL or wordlist | Verify target and list |
| Unexpected status codes | Application routing behavior | Inspect responses manually |
| False positives | Generic 404 behavior | Compare response bodies |
| Hostname not resolving | Incorrect hosts entry | Inspect `/etc/hosts` |
| VHost results unclear | Target lacks virtual-host routing | Use a controlled VHost-capable lab |
| Gobuster option rejected | Version differences | Inspect mode-specific help |
| Slow enumeration | Request timeout or concurrency | Review thread count and timeout |

Useful commands:

```bash
gobuster version
```

```bash
gobuster dir --help
```

```bash
gobuster vhost --help
```

```bash
gobuster dns --help
```

```bash
ss -ltnp
```

```bash
ip route
```

```bash
getent hosts intranet.lab
```

---

# 13. Assessment Documentation

Create:

```text
internal-web-assessment.md
```

Use the following structure:

```markdown
# Internal Web Application Assessment

## 1. Assessment Information

- Date:
- Assessor:
- Gobuster Version:
- Authorized Scope:

## 2. Network Information

- Target:
- IP Address:
- Network Segment:
- Hostname:

## 3. Application Information

- Application Name:
- Application Type:
- Base URL:
- Authentication Requirements:

## 4. Directory Enumeration

- Wordlist:
- Command:
- Output File:
- Discovered Paths:

## 5. Virtual Host Assessment

- Target:
- Wordlist:
- Command:
- Candidate Hostnames:
- Verification Results:

## 6. DNS and Hostname Resolution

- Hostname:
- Resolved Address:
- Resolution Method:

## 7. Response Analysis

- Status Codes:
- Response Lengths:
- Content Types:
- Redirect Behavior:
- False Positives:

## 8. Security Observations

- Access Control:
- Administrative Interfaces:
- Information Disclosure:
- Network Exposure:

## 9. Limitations

Document untested services and unverified assumptions.

## 10. Conclusion

Summarize confirmed observations and recommendations.
```

Do not include real internal credentials or sensitive employee information.

---

# 14. Final Assessment Scenario

You are conducting an authorized assessment of a fictional internal portal.

Your task is to identify the application's exposed paths and document its hostname and response behavior.

## Phase 1 — Environment

1. Create the lab directories.
2. Start the local application.
3. Verify the root endpoint.
4. Inspect your network interfaces.
5. Confirm that the service listens only on loopback.

## Phase 2 — Directory Enumeration

1. Create the internal directory wordlist.
2. Run Gobuster Directory Mode.
3. Save the results.
4. Verify interesting paths manually.
5. Compare valid and invalid responses.

## Phase 3 — Hostname Resolution

1. Inspect `/etc/hosts`.
2. Add the controlled lab hostnames.
3. Verify hostname resolution.
4. Test the application through a hostname.
5. Restore the hosts file.

## Phase 4 — VHost Understanding

1. Inspect Gobuster VHost Mode help.
2. Review the VHost command syntax.
3. Explain the role of the Host header.
4. Explain why the current training server cannot demonstrate genuine VHost discovery.
5. Document what additional server configuration a realistic VHost lab requires.

## Phase 5 — Security Review

1. Identify administrative-style paths in the wordlist.
2. Inspect robots.txt.
3. Review response headers.
4. Compare valid and invalid paths.
5. Document potential exposure without assuming a vulnerability.

## Phase 6 — Reporting

Create:

- Directory enumeration results.
- Hostname resolution notes.
- VHost assessment notes.
- Response analysis.
- Internal application inventory.
- Final assessment report.

## Expected Deliverables

```text
Internal-Web-Assessment/
|
+-- Wordlists/
|     +-- internal-directories.txt
|     +-- internal-vhosts.txt
|
+-- Results/
|     +-- directory-results.txt
|
+-- Evidence/
|     +-- response-analysis.md
|     +-- hostname-resolution.md
|     +-- vhost-assessment.md
|
+-- Reports/
      +-- internal-web-assessment.md
```

---

# 15. Knowledge Questions

Answer these questions independently.

1. What is an internal web application?
2. What is an intranet?
3. What is the difference between public and internal applications?
4. What are private IPv4 address ranges?
5. What is internal DNS?
6. What is the purpose of `/etc/hosts`?
7. What does Gobuster Directory Mode discover?
8. What does Gobuster VHost Mode discover?
9. What is a virtual host?
10. What is the HTTP Host header?
11. Can multiple hostnames resolve to the same IP address?
12. What is the difference between DNS discovery and directory enumeration?
13. Why is a robots.txt entry not an access control mechanism?
14. What is a false positive?
15. Why should response bodies be compared?
16. Why should internal applications use authentication and authorization?
17. Why are development and staging environments important during assessments?
18. What is network segmentation?
19. Why should administrative interfaces be restricted?
20. Why must an internal assessment remain within its authorized scope?

---

# 16. Completion Criteria

- [ ] Internal web applications understood.
- [ ] Public and internal application differences understood.
- [ ] Private IPv4 ranges reviewed.
- [ ] Internal DNS understood.
- [ ] Local training application created.
- [ ] Local application verified.
- [ ] Internal directory wordlist created.
- [ ] Gobuster Directory Mode executed.
- [ ] Results saved.
- [ ] Discovered paths manually verified.
- [ ] robots.txt inspected.
- [ ] Response headers reviewed.
- [ ] False positives understood.
- [ ] Hosts file inspected.
- [ ] Controlled hostnames configured.
- [ ] Hostname resolution verified.
- [ ] Hosts file restored.
- [ ] VHost Mode help reviewed.
- [ ] VHost limitations understood.
- [ ] Internal security risks reviewed.
- [ ] Assessment report completed.
- [ ] Knowledge questions answered.

---

# Part 06 — Real World

<em>Lab 28 — Internal Web Applications Completed</em>

You have completed an internal web application discovery exercise.

You practiced:

| Skill | Objective |
|---|---|
| Internal Network Basics | Understand private addressing |
| Directory Enumeration | Discover application paths |
| Hostname Resolution | Work with internal hostnames |
| VHost Concepts | Understand hostname-based routing |
| HTTP Analysis | Interpret server responses |
| False Positive Analysis | Verify candidate paths |
| Reporting | Document internal application exposure |

The next laboratory focuses on authentication-related assessments and the importance of identifying protected application resources without attempting unauthorized access.

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>06 — Real World</em><br><br>
  Discover • Enumerate • Verify • Document
</p>

