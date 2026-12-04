

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 17 — Custom DNS Resolvers

---

## Course Information

**Course Number:** 17

**Module:** Part 03 — DNS and VHost  
**Difficulty:** Intermediate  
**Estimated Reading Time:** 35–40 minutes  
**Prerequisites:** DNS Fundamentals, DNS Mode, Subdomain Enumeration, DNS Wildcard Detection  
**Tool:** Gobuster  
**Category:** DNS Configuration and Network Communication

---

# Table of Contents

1. Introduction to Custom DNS Resolvers
2. Understanding DNS Resolvers
3. How DNS Resolution Works
4. Default Resolver vs. Custom Resolver
5. Gobuster Custom Resolver Configuration
6. The `--resolver` Flag
7. DNS Protocols: UDP and TCP
8. The `--protocol` Flag
9. Custom Resolver Examples
10. DNS Timeout Configuration
11. Resolver Selection and Performance
12. Comparing DNS Resolvers
13. Custom DNS Resolver Limitations
14. Troubleshooting
15. Professional Enumeration Workflow
16. Practical Examples
17. Practical Exercises
18. Knowledge Check
19. Summary
20. Final Key Takeaways
21. What's Next?

---

# 1. Introduction to Custom DNS Resolvers

DNS resolution is essential to subdomain enumeration.

When Gobuster DNS Mode tests a candidate hostname, it needs a DNS resolver to determine whether that hostname can be resolved.

By default, Gobuster uses the operating system's DNS resolution mechanism.

However, there are situations where you may want to specify a particular DNS server.

This is where custom DNS resolvers become useful.

## 1.1 What Is a Custom DNS Resolver?

A custom DNS resolver is a DNS server explicitly selected for DNS queries instead of relying on the default system resolver.

Examples of public DNS resolvers include:

| Provider | IPv4 Address |
|---|---|
| Google Public DNS | 8.8.8.8 |
| Google Public DNS | 8.8.4.4 |
| Cloudflare DNS | 1.1.1.1 |
| Cloudflare DNS | 1.0.0.1 |
| Quad9 | 9.9.9.9 |

These are examples of publicly available DNS resolvers.

A custom resolver can also be an internal DNS server or a DNS server operated by an organization.

## 1.2 Why Use a Custom Resolver?

A custom resolver can help you:

- Select a specific DNS server.
- Compare DNS responses.
- Investigate resolver-specific behavior.
- Troubleshoot DNS resolution problems.
- Test DNS behavior through different network paths.
- Use an organization's authorized internal DNS infrastructure.

## 1.3 Learning Objectives

By the end of this lesson, you should understand:

- What DNS resolvers do.
- How system DNS resolution differs from custom resolution.
- How to configure Gobuster's `--resolver` option.
- How UDP and TCP affect DNS queries.
- How to configure DNS timeouts.
- How to compare resolver responses.
- How to troubleshoot resolver-related errors.

---

# 2. Understanding DNS Resolvers

A DNS resolver receives DNS queries and helps determine the requested domain's DNS information.

For example, when a client requests:

```text
api.example.com
```

The resolver attempts to obtain the relevant DNS response.

## 2.1 Common DNS Resolver Types

### Recursive Resolver

A recursive resolver handles DNS resolution on behalf of a client.

It may use cached information or contact other DNS servers to obtain the requested answer.

### Authoritative DNS Server

An authoritative DNS server provides DNS information for the zones it manages.

For example, an organization's authoritative DNS server may manage:

```text
example.com
```

### Local DNS Resolver

An operating system or local network may use a configured DNS resolver.

The configured resolver might belong to:

- An internet service provider.
- A router.
- A corporate network.
- A local DNS service.
- A VPN environment.

## 2.2 Resolver Responsibilities

A DNS resolver may:

1. Receive a DNS query.
2. Check its cache.
3. Perform additional DNS lookups if necessary.
4. Obtain the relevant answer.
5. Return the response to the client.

Not every resolver operates in exactly the same way.

---

# 3. How DNS Resolution Works

Consider the following query:

```text
api.example.com
```

A simplified resolution process:

<CodeBlock language="mermaid" editable>
flowchart TD
    A["Gobuster DNS Mode"] --> B["DNS Query"]
    B --> C["Selected DNS Resolver"]
    C --> D{"Cached Answer Available?"}
    D -->|Yes| E["Return Cached Answer"]
    D -->|No| F["Perform DNS Resolution"]
    F --> G["Obtain DNS Response"]
    G --> H["Return Answer to Gobuster"]
    E --> H
    H --> I["Analyze Result"]
</CodeBlock>

The actual resolution path depends on the resolver configuration and DNS infrastructure.

## 3.1 Default Resolution

When Gobuster does not receive a custom resolver configuration, it uses the system's normal DNS resolution mechanism.

For example:

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt
```

## 3.2 Custom Resolution

When a custom resolver is supplied, Gobuster directs DNS queries to the specified DNS server.

Example:

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --resolver 1.1.1.1:53
```

This selects Cloudflare's IPv4 DNS resolver on port 53.

---

# 4. Default Resolver vs. Custom Resolver

Understanding the difference helps determine when custom configuration is useful.

| Feature | Default Resolver | Custom Resolver |
|---|---|---|
| DNS server selection | System configuration | Explicitly specified |
| Configuration | Usually automatic | Manual |
| Resolver comparison | Requires system changes or other tools | Easier to repeat |
| Internal DNS | Depends on system configuration | Can specify an authorized internal server |
| Troubleshooting | Uses normal system path | Allows controlled comparisons |

## 4.1 Example Scenario

Suppose your system uses:

```text
192.168.1.1
```

as its DNS resolver.

You want to compare its response with Cloudflare.

Default resolution:

```bash
dig api.example.com
```

Custom resolution:

```bash
dig @1.1.1.1 api.example.com
```

Gobuster custom resolution:

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --resolver 1.1.1.1:53
```

This allows you to investigate whether different resolvers return different answers.

---

# 5. Gobuster Custom Resolver Configuration

Gobuster DNS Mode provides the `--resolver` option.

Current DNS Mode syntax:

```bash
gobuster dns \
  -do <DOMAIN> \
  -w <WORDLIST> \
  --resolver <DNS_SERVER>
```

The resolver format supports:

```text
server.com
```

or:

```text
server.com:port
```

An IP address can also be used.

Example:

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --resolver 8.8.8.8:53
```

## 5.1 Check DNS Mode Help

Always verify the installed version:

```bash
gobuster dns --help
```

Look for:

```text
--resolver
--protocol
--timeout
```

This prevents confusion between different Gobuster versions.

---

# 6. The `--resolver` Flag

The `--resolver` option specifies the DNS server Gobuster should use.

## 6.1 Basic Usage

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --resolver 1.1.1.1
```

## 6.2 Specify the DNS Port

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --resolver 1.1.1.1:53
```

DNS commonly uses port 53 for both UDP and TCP.

## 6.3 Use a Hostname

The option also supports a DNS server hostname.

Example:

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --resolver dns.google
```

Whether a resolver hostname can itself be resolved depends on the available system DNS configuration.

For reproducible testing, using a known resolver IP address can avoid that additional dependency.

## 6.4 Use an Internal Resolver

In an authorized corporate or laboratory environment:

```bash
gobuster dns \
  -do example.internal \
  -w internal-subdomains.txt \
  --resolver 10.10.10.53:53
```

The address is an illustrative private-network address.

Internal DNS testing must remain within the permitted network and assessment scope.

---

# 7. DNS Protocols: UDP and TCP

DNS can use different transport protocols.

Gobuster DNS Mode supports:

- UDP
- TCP

Understanding the difference is important when troubleshooting DNS communication.

## 7.1 UDP

UDP stands for User Datagram Protocol.

It is commonly used for DNS queries because it has relatively low communication overhead.

Characteristics:

- Connectionless.
- Low overhead.
- Commonly used for standard DNS queries.
- Does not establish a TCP-style connection before sending data.

## 7.2 TCP

TCP stands for Transmission Control Protocol.

TCP provides a connection-oriented communication mechanism.

Characteristics:

- Connection establishment.
- Ordered data delivery.
- Retransmission mechanisms.
- Additional communication overhead.

DNS can use TCP when required by the DNS exchange or network configuration.

## 7.3 UDP vs. TCP

| Feature | UDP | TCP |
|---|---|---|
| Connection-oriented | No | Yes |
| Typical overhead | Lower | Higher |
| Reliability mechanisms | Limited at transport layer | Built-in |
| DNS support | Yes | Yes |
| Gobuster default | Yes | No |

## 7.4 When Is TCP Useful?

TCP can be useful when:

- UDP DNS traffic is blocked.
- The DNS server requires TCP.
- You need to investigate transport-specific behavior.
- Your network environment has UDP-related problems.

TCP is not automatically faster or more reliable for every DNS enumeration task.

---

# 8. The `--protocol` Flag

Gobuster provides the `--protocol` option for selecting the transport protocol used with a custom resolver.

Supported values:

```text
udp
tcp
```

The default is:

```text
udp
```

## 8.1 UDP Example

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --resolver 1.1.1.1:53 \
  --protocol udp
```

## 8.2 TCP Example

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --resolver 1.1.1.1:53 \
  --protocol tcp
```

## 8.3 Important Configuration Rule

The current Gobuster DNS implementation requires a custom resolver when selecting a non-default protocol.

This configuration is valid:

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --resolver 1.1.1.1:53 \
  --protocol tcp
```

This configuration is not valid:

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --protocol tcp
```

The second command does not specify a custom resolver.

## 8.4 Invalid Protocol

Only these values are accepted:

```text
udp
tcp
```

For example:

```bash
--protocol http
```

is invalid.

---

# 9. Custom Resolver Examples

## Example 1 — Cloudflare DNS

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --resolver 1.1.1.1:53
```

## Example 2 — Google Public DNS

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --resolver 8.8.8.8:53
```

## Example 3 — TCP Resolver

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --resolver 8.8.8.8:53 \
  --protocol tcp
```

## Example 4 — Custom Resolver with Output

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --resolver 1.1.1.1:53 \
  -o cloudflare-results.txt
```

## Example 5 — Custom Resolver with Controlled Threads

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --resolver 1.1.1.1:53 \
  -t 5 \
  --delay 200ms
```

---

# 10. DNS Timeout Configuration

A DNS timeout determines how long Gobuster waits for a DNS resolver operation before treating it as timed out.

Gobuster DNS Mode provides:

```text
--timeout
```

The default timeout is:

```text
1s
```

## 10.1 Basic Timeout

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --resolver 1.1.1.1:53 \
  --timeout 2s
```

## 10.2 Longer Timeout

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --resolver 1.1.1.1:53 \
  --timeout 5s
```

## 10.3 Why Does Timeout Matter?

A short timeout may cause queries to fail when:

- Network latency is high.
- The DNS resolver is overloaded.
- The DNS server is temporarily unavailable.
- Network filtering delays communication.

A longer timeout can provide more time for a response.

However, increasing the timeout also means that unresolved queries can take longer to process.

## 10.4 Choosing a Timeout

| Environment | Starting Point |
|---|---|
| Stable local lab | 1–2 seconds |
| Normal network | 2 seconds |
| High-latency network | 3–5 seconds |
| Unstable resolver | Investigate before increasing indefinitely |

These are practical starting points, not universal performance guarantees.

---

# 11. Resolver Selection and Performance

Choosing a resolver affects how DNS enumeration behaves.

## 11.1 Resolver Availability

A resolver must be reachable from your machine.

Test basic connectivity and DNS resolution before starting a large enumeration.

Example:

```bash
dig @1.1.1.1 example.com
```

## 11.2 Resolver Caching

Recursive resolvers may cache DNS responses.

This means two resolvers may temporarily return different answers.

Possible reasons include:

- Different cache states.
- Different TTL expiration times.
- DNS propagation.
- Different DNS infrastructure.
- Geographic DNS responses.

## 11.3 Thread Count and Resolver Load

Gobuster supports concurrent DNS requests.

Example:

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --resolver 1.1.1.1:53 \
  -t 10
```

Increasing threads may increase the number of concurrent DNS queries.

However, more threads do not guarantee better performance.

Consider:

- Resolver capacity.
- Network conditions.
- DNS rate limits.
- Timeout behavior.
- Testing authorization.

## 11.4 Controlled Enumeration

Start with a moderate thread count.

```bash
-t 5
```

Observe the results before increasing concurrency.

---

# 12. Comparing DNS Resolvers

Comparing resolver responses can help identify DNS differences.

## 12.1 Compare Cloudflare and Google

Cloudflare:

```bash
dig @1.1.1.1 api.example.com A
```

Google:

```bash
dig @8.8.8.8 api.example.com A
```

System default:

```bash
dig api.example.com A
```

## 12.2 Comparison Table

| Resolver | Address | Result |
|---|---|---|
| System | System-configured | Record A |
| Cloudflare | 1.1.1.1 | Record B |
| Google | 8.8.8.8 | Record C |

The table is illustrative.

If responses differ, investigate the cause rather than immediately classifying one resolver as incorrect.

## 12.3 Compare with Gobuster

Run the same controlled wordlist against different resolvers.

Cloudflare:

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --resolver 1.1.1.1:53 \
  -o cloudflare.txt
```

Google:

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --resolver 8.8.8.8:53 \
  -o google.txt
```

Compare the output files.

On Linux or WSL:

```bash
diff -u cloudflare.txt google.txt
```

Remember that differences may result from DNS caching, filtering, or network behavior.

---

# 13. Custom DNS Resolver Limitations

Understanding limitations prevents configuration errors.

## 13.1 Windows Limitation

The current official Gobuster DNS CLI implementation explicitly rejects custom resolver configuration when running on Windows.

The error message indicates that a custom resolver cannot currently be set on Windows.

This is an implementation limitation, not a general limitation of DNS.

## 13.2 WSL Consideration

WSL runs a Linux environment.

Therefore, the Windows-specific check does not apply in the same way when Gobuster runs inside WSL.

You can test the configuration inside Ubuntu WSL:

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --resolver 1.1.1.1:53
```

Make sure your WSL environment has network connectivity to the selected resolver.

## 13.3 Resolver Reachability

A syntactically valid resolver address does not guarantee that the server is reachable.

Possible problems:

- Firewall restrictions.
- Network routing.
- VPN configuration.
- Blocked UDP traffic.
- Blocked TCP traffic.
- Incorrect port.

## 13.4 Public Resolver Restrictions

Public DNS resolvers are not guaranteed to provide identical answers or support every internal DNS use case.

For private internal domains, an authorized internal resolver may be required.

---

# 14. Troubleshooting

## 14.1 Custom Resolver Is Not Supported

Possible cause:

Gobuster is running natively on Windows.

Recommended approach:

- Use the system resolver on Windows.
- Run Gobuster inside WSL or another supported Linux environment when custom resolver configuration is needed.

## 14.2 Connection Timeout

Possible causes:

- DNS server is unreachable.
- Firewall blocks DNS traffic.
- Incorrect port.
- Network latency.
- Resolver service unavailable.

Test:

```bash
dig @1.1.1.1 example.com
```

## 14.3 Invalid Protocol

Incorrect:

```bash
--protocol http
```

Correct:

```bash
--protocol udp
```

or:

```bash
--protocol tcp
```

## 14.4 TCP Does Not Work

Check:

- Whether the resolver supports TCP DNS.
- Whether TCP port 53 is reachable.
- Whether the firewall permits the connection.
- Whether the resolver address is correct.

## 14.5 Different Results from Different Resolvers

Possible explanations:

- DNS cache differences.
- TTL expiration.
- GeoDNS.
- Load balancing.
- Different resolver policies.

Compare the same record type and query at approximately the same time.

---

# 15. Professional Enumeration Workflow

Use the following workflow for controlled DNS enumeration.

## Phase 1 — Identify the Environment

Record:

```text
Operating System:
Gobuster Version:
Network:
DNS Configuration:
Target Domain:
Authorization:
```

## Phase 2 — Test the Default Resolver

```bash
dig example.com
```

## Phase 3 — Test a Custom Resolver

```bash
dig @1.1.1.1 example.com
```

## Phase 4 — Check Gobuster Configuration

```bash
gobuster dns --help
```

## Phase 5 — Run a Controlled Enumeration

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --resolver 1.1.1.1:53 \
  --protocol udp \
  --timeout 2s \
  -t 5 \
  -o dns-results.txt
```

## Phase 6 — Compare Resolver Results

Use the same:

- Target domain.
- Wordlist.
- Thread count.
- Timeout.
- Scan scope.

Change only the resolver when comparing results.

## Phase 7 — Validate Findings

Use:

```bash
dig
nslookup
host
```

## Phase 8 — Document the Results

Record:

- Resolver address.
- Protocol.
- Timeout.
- Gobuster version.
- Wordlist.
- Discovered names.
- Differences between resolvers.
- Validation results.

---

# 16. Practical Examples

All examples use documentation-only domains. Perform enumeration only against authorized targets.

## Example 1 — Basic Custom Resolver

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --resolver 1.1.1.1:53
```

**Objective:** Configure Cloudflare as the custom DNS resolver.

## Example 2 — Google DNS over UDP

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --resolver 8.8.8.8:53 \
  --protocol udp
```

**Objective:** Use Google Public DNS with UDP.

## Example 3 — Google DNS over TCP

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --resolver 8.8.8.8:53 \
  --protocol tcp
```

**Objective:** Compare TCP-based DNS communication.

## Example 4 — Custom Resolver with Timeout

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --resolver 1.1.1.1:53 \
  --timeout 3s
```

**Objective:** Increase the DNS timeout.

## Example 5 — Controlled Enumeration

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --resolver 1.1.1.1:53 \
  --protocol udp \
  --timeout 2s \
  -t 5 \
  --delay 200ms \
  -o controlled-results.txt
```

**Objective:** Combine custom DNS configuration with controlled concurrency and output reporting.

---

# 17. Practical Exercises

## Exercise 1 — Identify Your System Resolver

On Linux or WSL, inspect:

```bash
cat /etc/resolv.conf
```

Record the configured nameserver.

Explain what role it plays in your system's DNS resolution.

## Exercise 2 — Test Public Resolvers

Run:

```bash
dig @1.1.1.1 example.com
dig @8.8.8.8 example.com
```

Compare:

- Answer section.
- Response time.
- TTL.
- Status.

Explain any differences.

## Exercise 3 — Configure Gobuster

Run:

```bash
gobuster dns \
  -do YOUR_AUTHORIZED_DOMAIN \
  -w subdomains.txt \
  --resolver 1.1.1.1:53
```

Record the result.

## Exercise 4 — Compare UDP and TCP

Run the same controlled enumeration twice.

First:

```bash
gobuster dns \
  -do YOUR_AUTHORIZED_DOMAIN \
  -w subdomains.txt \
  --resolver 1.1.1.1:53 \
  --protocol udp
```

Then:

```bash
gobuster dns \
  -do YOUR_AUTHORIZED_DOMAIN \
  -w subdomains.txt \
  --resolver 1.1.1.1:53 \
  --protocol tcp
```

Compare:

- Execution time.
- DNS errors.
- Discovered names.
- Response consistency.

## Exercise 5 — Investigate Timeout Behavior

Run with:

```bash
--timeout 1s
```

Then repeat with:

```bash
--timeout 3s
```

Explain how timeout configuration affects the enumeration process.

## Exercise 6 — Prepare a Resolver Comparison Report

Use:

```text
Assessment:
Target:
Authorization:
Operating System:
Gobuster Version:

Default Resolver:
Custom Resolver:
DNS Protocol:
DNS Timeout:

UDP Results:
TCP Results:

Response Differences:
Discovered Subdomains:
Validation:

Conclusion:
```

---

# 18. Knowledge Check

**Question 1:** What is a DNS resolver?

A) A tool for scanning HTTP directories  
B) A server that handles DNS queries  
C) A password database  
D) A TCP port scanner

**Question 2:** Which Gobuster option specifies a custom DNS server?

A) `--domain`  
B) `--resolver`  
C) `--timeout`  
D) `--wildcard`

**Question 3:** What is the default protocol in Gobuster DNS Mode?

A) HTTP  
B) TCP  
C) UDP  
D) FTP

**Question 4:** Which protocols are supported by the current DNS Mode implementation?

A) UDP and TCP  
B) HTTP and HTTPS  
C) FTP and SSH  
D) ICMP and ARP

**Question 5:** What is the default DNS timeout?

A) 100ms  
B) 1 second  
C) 10 seconds  
D) 60 seconds

**Question 6:** What happens when you specify TCP without a custom resolver?

A) Gobuster automatically selects Google DNS  
B) The configuration is rejected  
C) Gobuster switches to HTTP  
D) The wordlist is ignored

**Question 7:** Why might two DNS resolvers return different answers?

A) Different cache states or DNS policies  
B) Different wordlist sizes  
C) Different HTTP methods  
D) Different file permissions

**Question 8:** What is a common DNS port?

A) 21  
B) 22  
C) 53  
D) 443

**Question 9:** Does a custom resolver guarantee faster enumeration?

A) Yes  
B) No

**Question 10:** What is the current Gobuster custom-resolver limitation on native Windows?

A) DNS Mode is completely unavailable  
B) Custom DNS resolver configuration is explicitly rejected  
C) Wordlists cannot be loaded  
D) Only TCP is supported

---

# 19. Summary

In this lesson, we explored custom DNS resolver configuration in Gobuster.

We covered:

- DNS resolver fundamentals.
- Recursive and authoritative DNS servers.
- Default and custom DNS resolution.
- The `--resolver` option.
- UDP and TCP.
- The `--protocol` option.
- DNS timeout configuration.
- Resolver comparison.
- Network and operating system limitations.
- Troubleshooting.
- Professional enumeration workflows.

A custom DNS resolver gives you more control over where DNS queries are sent.

However, changing resolvers does not automatically improve enumeration accuracy or performance. Resolver behavior, network conditions, caching, and DNS configuration all matter.

---

# 20. Final Key Takeaways

✓ DNS resolvers handle DNS queries.

✓ Gobuster uses the system resolver by default.

✓ `--resolver` specifies a custom DNS server.

✓ The resolver can be specified as a hostname or IP address, optionally with a port.

✓ Gobuster DNS Mode supports UDP and TCP.

✓ UDP is the default protocol.

✓ TCP requires a custom resolver configuration in the current implementation.

✓ The default DNS timeout is 1 second.

✓ Custom resolver configuration is currently rejected on native Windows.

✓ WSL provides a Linux environment where this Windows-specific restriction does not apply.

✓ Different resolvers may return different responses.

✓ Always compare results using controlled testing conditions.

---

# 21. What's Next?

In the next lesson, we will study **IP and CNAME Resolution**.

You will learn how DNS records connect hostnames to IP addresses, how CNAME relationships work, and how to interpret DNS resolution results during enumeration.

**Next Lesson:** `18_IP_and_CNAME_Resolution.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster DNS CLI Source Code](https://github.com/OJ/gobuster/blob/master/cli/dns/dns.go)
- [Gobuster DNS Implementation](https://github.com/OJ/gobuster/tree/master/gobusterdns)
- [Google Public DNS Documentation](https://developers.google.com/speed/public-dns)
- [Cloudflare DNS Documentation](https://developers.cloudflare.com/1.1.1.1/)
- [Quad9 DNS Documentation](https://quad9.net/)
- [RFC 1035 — Domain Names Implementation](https://www.rfc-editor.org/rfc/rfc1035)
- [RFC 7766 — DNS Transport over TCP](https://www.rfc-editor.org/rfc/rfc7766)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

