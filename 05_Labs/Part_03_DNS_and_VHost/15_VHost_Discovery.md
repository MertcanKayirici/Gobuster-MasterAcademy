

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 15 — VHost Discovery

---

## Lab Information

**Lab Number:** 15  
**Category:** DNS and Virtual Host Enumeration  
**Difficulty:** Intermediate–Advanced  
**Estimated Duration:** 60–75 Minutes  
**Tool:** Gobuster  
**Mode:** VHost Mode  
**Lab Type:** Practical Exercise

---

# Table of Contents

1. Lab Objective
2. Understanding Virtual Hosts
3. DNS Enumeration vs VHost Enumeration
4. Prepare the Local Lab Environment
5. Understand the HTTP Host Header
6. Perform Manual VHost Testing
7. Configure Gobuster VHost Mode
8. Analyze VHost Results
9. Troubleshooting
10. Lab Tasks
11. Completion Criteria

---

# 1. Lab Objective

The objective of this lab is to understand virtual host discovery and how Gobuster can identify potential virtual hosts.

By the end of this lab, you should be able to:

- Explain what a virtual host is.
- Understand the HTTP `Host` header.
- Distinguish DNS subdomain enumeration from VHost enumeration.
- Perform manual virtual host testing.
- Configure Gobuster VHost Mode.
- Analyze potential virtual host discoveries.
- Recognize false positives.
- Verify findings manually.

---

# 2. Understanding Virtual Hosts

A virtual host allows a web server to serve multiple websites or applications using the same IP address.

For example, a server may host:

```text
example.com
admin.example.com
dev.example.com
shop.example.com
```

All of these hostnames may point to the same IP address.

The web server uses the requested hostname to determine which website or application should respond.

## 2.1 Example Architecture

```text
                  Client
                    |
                    v
              Web Server
              192.0.2.10
                    |
          +---------+---------+
          |         |         |
          v         v         v
       example   admin      dev
       .com      .example   .example
                 .com       .com
          |         |         |
          v         v         v
        Main     Admin      Development
        Site     Panel      Application
```

The server can host multiple websites without requiring a separate IP address for every hostname.

## 2.2 Why VHost Discovery Matters

Some applications are not publicly linked or easily discoverable through normal navigation.

A server may respond differently when it receives a request with a particular hostname.

VHost enumeration helps identify potential hostnames that the web server recognizes.

However, a candidate hostname returned by a scanner must still be verified.

---

# 3. DNS Enumeration vs VHost Enumeration

DNS enumeration and VHost enumeration investigate different mechanisms.

| Feature | DNS Enumeration | VHost Enumeration |
|---|---|---|
| Main objective | Discover DNS names | Discover virtual host behavior |
| Main mechanism | DNS queries | HTTP requests |
| Relevant protocol | DNS | HTTP/HTTPS |
| Important information | DNS records | HTTP responses |
| Gobuster mode | `dns` | `vhost` |
| Main option | `-d` | `-u` |
| Candidate source | Subdomain wordlist | Hostname wordlist |

## 3.1 DNS Enumeration Example

A DNS query checks whether a hostname resolves:

```bash
dig admin.example.com
```

## 3.2 VHost Enumeration Example

A VHost test sends an HTTP request with a specific hostname:

```bash
curl -i \
  -H "Host: admin.example.com" \
  http://192.0.2.10/
```

The server may return a different response depending on the supplied hostname.

## 3.3 Important Difference

A hostname does not necessarily need to resolve through public DNS for a web server to respond to it when it is supplied in the HTTP `Host` header.

This is one reason VHost enumeration can reveal information that ordinary DNS enumeration does not.

---

# 4. Prepare the Local Lab Environment

This exercise uses a local Flask application to demonstrate virtual host behavior.

Create a directory:

```bash
mkdir -p ~/Gobuster-Lab/Targets/vhost-lab
cd ~/Gobuster-Lab/Targets/vhost-lab
```

Create a Python virtual environment:

```bash
python3 -m venv .venv
```

Activate it:

```bash
source .venv/bin/activate
```

Install Flask:

```bash
pip install flask
```

Create:

```text
app.py
```

Add:

```python
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route("/")
def index():
    host = request.host.split(":")[0].lower()

    if host == "main.academy.test":
        return jsonify({
            "site": "Main Website",
            "host": host
        })

    if host == "admin.academy.test":
        return jsonify({
            "site": "Admin Portal",
            "host": host
        })

    if host == "dev.academy.test":
        return jsonify({
            "site": "Development Application",
            "host": host
        })

    return jsonify({
        "site": "Default Website",
        "host": host
    })

if __name__ == "__main__":
    app.run(
        host="127.0.0.1",
        port=8000,
        debug=False
    )
```

Start the application:

```bash
python app.py
```

The application listens on:

```text
http://127.0.0.1:8000
```

Keep the server running.

Open another terminal for the remaining exercises.

**Important:** This application is a controlled demonstration of `Host` header behavior. It is not a complete production virtual-host configuration.

---

# 5. Understand the HTTP Host Header

The HTTP `Host` header identifies the hostname requested by the client.

Example request:

```http
GET / HTTP/1.1
Host: admin.academy.test
Connection: close
```

The server can use this value to select the appropriate virtual host.

## 5.1 Test the Default Host

```bash
curl -i http://127.0.0.1:8000/
```

Expected result:

```json
{
  "site": "Default Website",
  "host": "127.0.0.1"
}
```

## 5.2 Test the Main Virtual Host

```bash
curl -i \
  -H "Host: main.academy.test" \
  http://127.0.0.1:8000/
```

Expected result:

```json
{
  "site": "Main Website",
  "host": "main.academy.test"
}
```

## 5.3 Test the Admin Virtual Host

```bash
curl -i \
  -H "Host: admin.academy.test" \
  http://127.0.0.1:8000/
```

Expected result:

```json
{
  "site": "Admin Portal",
  "host": "admin.academy.test"
}
```

## 5.4 Test the Development Virtual Host

```bash
curl -i \
  -H "Host: dev.academy.test" \
  http://127.0.0.1:8000/
```

Expected result:

```json
{
  "site": "Development Application",
  "host": "dev.academy.test"
}
```

The server responds differently based on the supplied hostname.

---

# 6. Perform Manual VHost Testing

Before using Gobuster, manually test the hostnames.

## 6.1 Create a Hostname List

Create:

```text
academy-vhosts.txt
```

Add:

```text
main
admin
dev
test
portal
dashboard
api
staging
```

Save it under:

```text
~/Gobuster-Lab/Wordlists/custom/academy-vhosts.txt
```

## 6.2 Test a Candidate Hostname

```bash
curl -i \
  -H "Host: admin.academy.test" \
  http://127.0.0.1:8000/
```

Record:

- HTTP status code.
- Response length.
- Response body.
- Any redirects.
- Differences from the default response.

## 6.3 Test an Unknown Hostname

```bash
curl -i \
  -H "Host: unknown.academy.test" \
  http://127.0.0.1:8000/
```

Compare this response with the known virtual hosts.

The local application returns a default response for unknown names, which provides a useful baseline for this exercise.

---

# 7. Configure Gobuster VHost Mode

Gobuster provides VHost Mode for virtual host discovery.

Inspect the available options:

```bash
gobuster vhost --help
```

Commonly used options include:

| Option | Purpose |
|---|---|
| `vhost` | Select VHost Mode |
| `-u` | Specify the target URL |
| `-w` | Specify the wordlist |
| `-t` | Configure concurrent threads |
| `-o` | Save output |
| `--append-domain` | Append the supplied domain to wordlist entries in supported versions |

Always check your installed Gobuster version before using version-specific options.

## 7.1 Basic VHost Scan

Run:

```bash
gobuster vhost \
  -u http://127.0.0.1:8000 \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-vhosts.txt
```

Observe the output.

The wordlist entries are used as candidate hostnames according to the VHost Mode behavior of your installed version.

## 7.2 Domain Configuration

VHost Mode commonly supports the `--domain` option.

Inspect its syntax:

```bash
gobuster vhost --help
```

For a controlled domain-based lab, configure the target URL and domain according to the installed version's help output.

Example:

```bash
gobuster vhost \
  -u http://127.0.0.1:8000 \
  --domain academy.test \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-vhosts.txt
```

This allows candidate entries to be tested as hostnames under the specified domain in versions supporting this syntax.

## 7.3 Save the Results

```bash
mkdir -p ~/Gobuster-Lab/Results/vhost
```

Example:

```bash
gobuster vhost \
  -u http://127.0.0.1:8000 \
  --domain academy.test \
  -w ~/Gobuster-Lab/Wordlists/custom/academy-vhosts.txt \
  -o ~/Gobuster-Lab/Results/vhost/vhost-scan.txt
```

Review the output:

```bash
cat ~/Gobuster-Lab/Results/vhost/vhost-scan.txt
```

---

# 8. Analyze VHost Results

VHost discovery can produce misleading results when the server responds similarly to every hostname.

This behavior is sometimes called a catch-all or default virtual host response.

## 8.1 Establish a Baseline

Use a random hostname:

```bash
curl -i \
  -H "Host: random-12345.academy.test" \
  http://127.0.0.1:8000/
```

Record:

- Status code.
- Response length.
- Response body.

## 8.2 Compare Candidate Responses

Test known and unknown hostnames:

```bash
curl -s \
  -H "Host: admin.academy.test" \
  http://127.0.0.1:8000/
```

```bash
curl -s \
  -H "Host: random-12345.academy.test" \
  http://127.0.0.1:8000/
```

Compare the responses.

## 8.3 Identify Potential False Positives

A result requires further investigation when:

- Its response matches the default website.
- Its response length is identical to random hostnames.
- It redirects every hostname to the same location.
- The server returns a generic response for unknown hosts.

Do not classify a hostname as a confirmed virtual host solely because Gobuster reports it.

## 8.4 Verify Interesting Findings

For each candidate:

1. Send a manual HTTP request with the candidate `Host` header.
2. Compare the response against the random-host baseline.
3. Inspect response headers.
4. Inspect the response body.
5. Check redirects.
6. Document the evidence.

---

# 9. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| No results | Incorrect target or wordlist | Verify target and file path |
| Too many results | Default host responds to all names | Establish a random-host baseline |
| Candidate not detected | Incorrect hostname format | Inspect VHost Mode syntax |
| Domain option unavailable | Version difference | Check `gobuster vhost --help` |
| Application unavailable | Flask server stopped | Restart `python app.py` |
| Identical responses | Catch-all virtual host behavior | Compare response bodies |
| Unexpected redirects | Default host redirects requests | Inspect `Location` headers |
| DNS resolution failure | Candidate hostname does not resolve | Remember that VHost testing uses HTTP Host headers |

Useful commands:

```bash
gobuster vhost --help
```

```bash
curl -i http://127.0.0.1:8000/
```

```bash
curl -i \
  -H "Host: admin.academy.test" \
  http://127.0.0.1:8000/
```

---

# 10. Lab Tasks

Complete these tasks independently.

## Task 1 — Understand Virtual Hosts

Answer:

1. What is a virtual host?
2. Why can multiple websites share one IP address?
3. What is the purpose of the HTTP `Host` header?
4. How is VHost enumeration different from DNS enumeration?

## Task 2 — Prepare the Local Application

Create and run the Flask application.

Verify that the local server responds.

## Task 3 — Manual Host Header Testing

Test:

- `main.academy.test`
- `admin.academy.test`
- `dev.academy.test`
- `unknown.academy.test`

Record the response body and status code.

## Task 4 — Create a VHost Wordlist

Create `academy-vhosts.txt`.

Include at least eight candidate names.

Explain why you selected them.

## Task 5 — Gobuster VHost Scan

Run a VHost scan against your local application.

Record:

- Gobuster version.
- Command used.
- Wordlist.
- Results.
- Any errors.

## Task 6 — Establish a Baseline

Test at least three random hostnames.

Compare their responses with the known virtual hosts.

Explain how this helps identify false positives.

## Task 7 — Verify Findings

Choose two candidate hostnames.

Verify them manually with `curl`.

Explain whether the results provide evidence of distinct virtual hosts.

## Task 8 — Knowledge Questions

Answer:

1. What does Gobuster VHost Mode investigate?
2. What is the difference between `dns` and `vhost` modes?
3. Why can VHost discovery work when public DNS resolution fails?
4. What is a catch-all virtual host?
5. Why is a random-host baseline useful?
6. Why should response bodies be compared?
7. Does a VHost discovery automatically prove that the application is publicly accessible?
8. Why should findings be manually verified?

---

# 11. Completion Criteria

The lab is complete when:

- [ ] Virtual hosts are understood.
- [ ] DNS and VHost enumeration are distinguished.
- [ ] Local Flask application is running.
- [ ] HTTP Host header is tested manually.
- [ ] VHost wordlist is created.
- [ ] Gobuster VHost Mode is executed.
- [ ] Random-host baseline is established.
- [ ] Potential false positives are investigated.
- [ ] Findings are manually verified.
- [ ] All knowledge questions are answered.

**Next Lab:** `16_DNS_vs_VHost_Assessment.md`

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>05 — Practical Labs</em><br><br>
  Discover • Inspect • Compare • Verify
</p>

