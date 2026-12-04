

# Gobuster Master Academy

# 03 — Gobuster Modes

# Lesson 16 — DNS Wildcard Detection

---

## Course Information

**Course Number:** 16

**Module:** Part 03 — DNS and VHost  
**Difficulty:** Intermediate  
**Estimated Reading Time:** 30–35 minutes  
**Prerequisites:** DNS Mode, Subdomain Enumeration, DNS Fundamentals  
**Tool:** Gobuster  
**Category:** DNS Analysis and False Positive Detection

---

# Table of Contents

1. Introduction to DNS Wildcards
2. Understanding Wildcard DNS
3. How Wildcard DNS Works
4. Why Wildcard DNS Matters
5. Understanding False Positives
6. Detecting Wildcard DNS Manually
7. Gobuster Wildcard Detection
8. The `--wildcard` Flag
9. Analyzing DNS Responses
10. Wildcard DNS and Different Record Types
11. Common Wildcard Configurations
12. Advanced Validation Techniques
13. Troubleshooting
14. Professional Detection Workflow
15. Practical Examples
16. Practical Exercises
17. Knowledge Check
18. Summary
19. Final Key Takeaways
20. What's Next?

---

# 1. Introduction to DNS Wildcards

DNS wildcard records allow DNS servers to return responses for names that have not been explicitly configured.

Consider the following domain:

```text
example.com
```

Imagine that the DNS configuration contains a wildcard record.

Instead of creating individual records for every possible subdomain, the DNS configuration may provide a response for otherwise undefined names.

For example:

```text
random123.example.com
unknown456.example.com
test789.example.com
```

These names may all resolve to the same IP address.

This behavior is known as wildcard DNS.

## 1.1 Why Security Professionals Need to Understand It

Wildcard DNS can affect the reliability of subdomain enumeration.

A security tester may discover hundreds of names, but some of those names might resolve only because of a wildcard record.

Without validation, these results may be incorrectly interpreted as independently configured subdomains.

## 1.2 Lesson Objective

By the end of this lesson, you should be able to:

- Explain wildcard DNS.
- Recognize wildcard DNS behavior.
- Understand how wildcard records affect Gobuster.
- Identify potential false positives.
- Use Gobuster's wildcard handling option.
- Validate DNS responses independently.
- Document wildcard-related findings.

---

# 2. Understanding Wildcard DNS

A wildcard DNS record uses an asterisk (`*`) as a label in a DNS record.

Example:

```text
*.example.com
```

A simplified DNS zone might contain:

```text
example.com          A       192.0.2.10
*.example.com        A       192.0.2.20
```

The wildcard record may provide an address for otherwise undefined names beneath the domain.

Illustrative results:

| Query | Possible Response |
|---|---|
| example.com | 192.0.2.10 |
| www.example.com | 192.0.2.20 |
| random.example.com | 192.0.2.20 |
| unknown.example.com | 192.0.2.20 |

The exact response depends on the DNS zone and DNS resolution rules.

## 2.1 Wildcard Is Not a Literal Subdomain

The record:

```text
*.example.com
```

does not mean that a real hostname named `*.example.com` exists.

The asterisk is a special wildcard label in the DNS zone.

It can influence queries for names that do not have a more specific matching record.

## 2.2 Explicit Records and Wildcard Records

Consider:

```text
*.example.com       A       192.0.2.20
api.example.com     A       192.0.2.30
```

The explicitly configured `api.example.com` record can provide a different answer from the wildcard.

Illustrative results:

```text
api.example.com       → 192.0.2.30
random.example.com    → 192.0.2.20
```

This distinction is important during validation.

---

# 3. How Wildcard DNS Works

A wildcard record can act as a fallback for names that do not have a more specific DNS record.

Simplified example:

```text
*.example.com
      |
      v
192.0.2.20
```

A DNS query for:

```text
anything.example.com
```

may receive:

```text
192.0.2.20
```

## 3.1 Simplified Resolution Flow

<CodeBlock language="mermaid" editable>
flowchart TD
    A["DNS Query"] --> B["Requested Hostname"]
    B --> C{"Specific DNS Record Exists?"}
    C -->|Yes| D["Return Specific Record"]
    C -->|No| E{"Applicable Wildcard Exists?"}
    E -->|Yes| F["Return Wildcard-Derived Answer"]
    E -->|No| G["Normal Negative DNS Response"]
</CodeBlock>

This is a simplified conceptual model. Actual wildcard processing follows DNS rules involving the closest encloser, existing names, and DNS record types.

## 3.2 Important DNS Behavior

Wildcard processing is not simply a rule that replaces every asterisk with any possible string.

DNS wildcard behavior depends on the structure of the DNS zone.

For advanced reference:

[RFC 4592 — The Role of Wildcards in the Domain Name System](https://www.rfc-editor.org/rfc/rfc4592)

---

# 4. Why Wildcard DNS Matters

Gobuster DNS Mode uses candidate names from a wordlist.

For example:

```text
www
api
admin
dev
staging
random
```

Gobuster generates:

```text
www.example.com
api.example.com
admin.example.com
dev.example.com
staging.example.com
random.example.com
```

If wildcard DNS causes arbitrary names to resolve, many candidates may appear to be valid.

## 4.1 Example Without Wildcard DNS

Illustrative results:

```text
Found: www.example.com
Found: api.example.com
Found: mail.example.com
```

These names may have independently configured DNS records.

## 4.2 Example With Wildcard DNS

Illustrative results:

```text
Found: www.example.com
Found: api.example.com
Found: admin.example.com
Found: dev.example.com
Found: random.example.com
Found: unknown.example.com
```

If all names resolve to the same wildcard-derived answer, the output may contain misleading discoveries.

## 4.3 The Main Problem

A DNS response does not always mean that the queried hostname was explicitly configured.

You must distinguish between:

- Explicitly configured DNS records.
- Wildcard-derived DNS answers.
- Other DNS resolution behavior.

---

# 5. Understanding False Positives

A false positive occurs when a result appears to represent a meaningful discovery but does not actually support that conclusion.

In wildcard DNS enumeration, a common false-positive scenario is:

1. Gobuster tests a candidate hostname.
2. The DNS resolver returns an answer.
3. Gobuster reports the candidate.
4. The tester assumes the hostname has an independent DNS configuration.
5. The assumption turns out to be incorrect.

## 5.1 Example

Suppose a wordlist contains:

```text
admin
dev
random
backup
test
```

The following names all resolve to the same IP:

```text
admin.example.com
dev.example.com
random.example.com
backup.example.com
test.example.com
```

This does not prove that all five names have individual DNS records.

## 5.2 False Positive vs. Confirmed Discovery

| Observation | Interpretation |
|---|---|
| Hostname resolves | DNS response exists |
| Random hostname also resolves | Possible wildcard behavior |
| Candidate returns same wildcard-derived answer | Possible false positive |
| Explicit DNS record is independently confirmed | Stronger evidence of a configured hostname |
| HTTP service responds | Application-level service may exist |

Remember: DNS evidence and HTTP evidence are different.

---

# 6. Detecting Wildcard DNS Manually

Before relying on automated output, understand how to test wildcard behavior manually.

## 6.1 Query a Known Hostname

```bash
dig www.example.com
```

Record the returned address.

## 6.2 Query a Random Hostname

```bash
dig random123456.example.com
```

The name should be sufficiently unpredictable that it is unlikely to be an existing explicitly configured hostname.

## 6.3 Query Another Random Hostname

```bash
dig unknown987654.example.com
```

Compare the responses.

## 6.4 Compare the Results

Illustrative output:

```text
www.example.com          192.0.2.20
random123456.example.com 192.0.2.20
unknown987654.example.com 192.0.2.20
```

This may indicate wildcard behavior.

However, identical IP addresses alone do not conclusively prove that a wildcard record is responsible.

Other possibilities include:

- Multiple hostnames intentionally sharing an IP.
- DNS load balancing.
- Shared hosting.
- Resolver caching.
- CDN infrastructure.

## 6.5 Query Different Record Types

Check A records:

```bash
dig random123456.example.com A
```

Check AAAA records:

```bash
dig random123456.example.com AAAA
```

Check CNAME records:

```bash
dig random123456.example.com CNAME
```

Compare the results with known hostnames and the domain's DNS configuration when available.

---

# 7. Gobuster Wildcard Detection

Gobuster DNS Mode includes wildcard detection.

The tool can test DNS behavior and identify situations where wildcard responses may affect enumeration.

This helps the tester understand whether discovered results require additional validation.

## 7.1 Basic Command

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt
```

Gobuster performs DNS enumeration using the supplied wordlist.

## 7.2 Wildcard Detection Behavior

When Gobuster detects wildcard DNS, it may stop enumeration and report the condition rather than continuing with potentially misleading results.

The exact output depends on the installed version and DNS response behavior.

## 7.3 Why Early Detection Is Useful

It prevents the tester from blindly treating every resolved candidate as a meaningful discovery.

It also encourages additional analysis before interpreting results.

---

# 8. The `--wildcard` Flag

Gobuster provides the `--wildcard` option.

It allows DNS enumeration to continue when wildcard DNS is detected.

## 8.1 Basic Usage

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --wildcard
```

Short option:

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  -wc
```

## 8.2 What Does It Do?

The option tells Gobuster to continue despite wildcard detection.

It does not:

- Remove wildcard-derived results.
- Prove that discovered names are valid applications.
- Automatically identify every false positive.
- Disable wildcard DNS.
- Guarantee accurate subdomain discovery.

## 8.3 Important Warning

Do not interpret the use of `--wildcard` as a validation mechanism.

It changes how Gobuster handles wildcard detection; it does not make wildcard-derived results trustworthy.

## 8.4 When Should You Use It?

Use it when:

- You understand that wildcard DNS exists.
- You need to continue a controlled enumeration.
- You plan to validate results independently.
- You can distinguish wildcard behavior from explicit records.

Avoid using it blindly.

---

# 9. Analyzing DNS Responses

DNS responses provide more information than a simple resolved/not-resolved result.

You should inspect relevant DNS response details.

## 9.1 A Records

An A record maps a hostname to an IPv4 address.

Example:

```bash
dig api.example.com A
```

Illustrative response:

```text
api.example.com. 300 IN A 192.0.2.30
```

## 9.2 AAAA Records

An AAAA record maps a hostname to an IPv6 address.

```bash
dig api.example.com AAAA
```

## 9.3 CNAME Records

A CNAME record identifies an alias to another hostname.

```bash
dig api.example.com CNAME
```

## 9.4 TTL

TTL stands for Time to Live.

It indicates how long a DNS response may be cached.

Example:

```text
api.example.com. 300 IN A 192.0.2.30
```

Here, `300` is the TTL in seconds.

Different resolver caches and DNS changes may affect the responses observed during testing.

## 9.5 Response Comparison

When investigating possible wildcard behavior, compare:

| Field | Why It Matters |
|---|---|
| Query name | Identifies the tested hostname |
| Record type | Shows what information was requested |
| Answer | Shows the returned DNS data |
| TTL | Helps interpret caching |
| CNAME target | Reveals alias relationships |
| Resolver | Identifies the DNS server used |

---

# 10. Wildcard DNS and Different Record Types

Wildcard behavior may affect different DNS record types.

It is important not to assume that checking only A records provides a complete picture.

## 10.1 IPv4

Example:

```text
*.example.com A 192.0.2.20
```

Unconfigured names may receive an IPv4 address.

## 10.2 IPv6

Example:

```text
*.example.com AAAA 2001:db8::20
```

Unconfigured names may receive an IPv6 address.

## 10.3 CNAME

Example:

```text
*.example.com CNAME hosting.example.net
```

Wildcard-derived names may point to another hostname.

## 10.4 Important Distinction

A wildcard record for one record type does not automatically mean every possible DNS record type will behave identically.

Always query the record type relevant to your investigation.

---

# 11. Common Wildcard Configurations

## 11.1 Wildcard A Record

```text
*.example.com A 192.0.2.20
```

Possible behavior:

```text
random.example.com → 192.0.2.20
```

## 11.2 Wildcard CNAME Record

```text
*.example.com CNAME hosting.example.net
```

Possible behavior:

```text
random.example.com → hosting.example.net
```

## 11.3 Wildcard Behind a CDN

An organization may configure wildcard DNS that points to a CDN or reverse proxy.

Example:

```text
*.example.com → CDN endpoint
```

Multiple hostnames may then resolve to shared infrastructure.

This makes IP-only comparison less conclusive.

## 11.4 Shared Hosting

Different hostnames can intentionally share the same IP address.

Therefore:

**Same IP does not automatically mean wildcard DNS.**

You need additional DNS evidence.

---

# 12. Advanced Validation Techniques

A more reliable validation process combines multiple observations.

## 12.1 Use Multiple Random Names

Example:

```bash
dig random-a-12345.example.com A
dig random-b-67890.example.com A
dig random-c-24680.example.com A
```

Compare their responses.

## 12.2 Compare Against Known Names

```bash
dig www.example.com A
dig random-a-12345.example.com A
```

Check whether the answers are consistent.

## 12.3 Query Different Resolvers

If authorized and appropriate, compare answers from different DNS resolvers.

Example:

```bash
dig @1.1.1.1 random-a-12345.example.com A
```

Another example:

```bash
dig @8.8.8.8 random-a-12345.example.com A
```

Different resolvers may have different cache states.

Do not assume that a difference automatically means wildcard DNS is absent.

## 12.4 Inspect Authoritative DNS

Where the assessment scope and available access permit it, inspect the authoritative DNS configuration.

This can provide stronger evidence about whether wildcard records are explicitly configured.

## 12.5 Combine Evidence

A reliable conclusion should consider:

- Multiple random queries.
- Known hostname responses.
- DNS record types.
- CNAME relationships.
- TTL behavior.
- Resolver differences.
- Authoritative zone information, if available.

---

# 13. Troubleshooting

## 13.1 Gobuster Stops Because of Wildcard DNS

Possible cause:

Gobuster detected wildcard behavior.

Recommended actions:

1. Confirm the target domain.
2. Test random names with `dig`.
3. Compare the returned answers.
4. Determine whether wildcard behavior is present.
5. Use `--wildcard` only when continued enumeration is justified.
6. Validate discovered names separately.

## 13.2 Too Many Results

Possible causes:

- Wildcard DNS.
- Shared infrastructure.
- A broad wordlist.
- DNS behavior that resolves arbitrary names.

Recommended actions:

- Compare random names.
- Inspect record types.
- Review CNAME responses.
- Validate candidates individually.

## 13.3 Different IP Addresses

Possible causes:

- DNS load balancing.
- Geographic DNS responses.
- Multiple DNS records.
- CDN behavior.
- Different resolver caches.

Do not automatically classify different answers as separate services.

## 13.4 Inconsistent Results

Check:

- Resolver configuration.
- TTL values.
- DNS caching.
- Network connectivity.
- Whether the authoritative DNS configuration has changed.

Record the time and resolver for reproducibility.

---

# 14. Professional Detection Workflow

Use this workflow when investigating wildcard DNS in an authorized environment.

## Step 1 — Define the Target

```text
Target: example.com
Authorization: Confirmed
Purpose: DNS enumeration
```

## Step 2 — Test Known Hostnames

```bash
dig www.example.com A
```

## Step 3 — Test Random Hostnames

```bash
dig random-a-12345.example.com A
dig random-b-67890.example.com A
```

## Step 4 — Compare DNS Responses

Record:

- Answer values.
- Record types.
- TTL.
- Resolver.

## Step 5 — Run Gobuster

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt
```

## Step 6 — Handle Wildcard Detection

If wildcard DNS is detected, investigate before continuing.

When justified:

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --wildcard
```

## Step 7 — Validate Discoveries

Use:

```bash
dig
nslookup
host
```

## Step 8 — Document the Conclusion

Classify the result as:

- Wildcard behavior confirmed.
- Wildcard behavior suspected.
- No wildcard behavior observed.
- Inconclusive.

Avoid claiming certainty when the evidence is insufficient.

---

# 15. Practical Examples

All examples use documentation-only addresses and placeholder domains. Perform testing only against infrastructure you own or have permission to assess.

## Example 1 — Check a Known Hostname

```bash
dig www.example.com A
```

**Objective:** Establish a baseline DNS response.

## Example 2 — Check a Random Hostname

```bash
dig random-12345.example.com A
```

**Objective:** Determine whether an arbitrary candidate receives a DNS response.

## Example 3 — Compare Multiple Random Names

```bash
dig random-a-12345.example.com A
dig random-b-67890.example.com A
dig random-c-24680.example.com A
```

**Objective:** Identify repeated DNS response patterns.

## Example 4 — Run Gobuster Normally

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt
```

**Objective:** Observe Gobuster's wildcard detection behavior.

## Example 5 — Continue with Wildcard Handling

```bash
gobuster dns \
  -do example.com \
  -w subdomains.txt \
  --wildcard \
  -o wildcard-results.txt
```

**Objective:** Continue enumeration while preserving the need for manual validation.

## Example 6 — Inspect CNAME Behavior

```bash
dig random-12345.example.com CNAME
```

**Objective:** Check whether the queried name returns a CNAME response.

---

# 16. Practical Exercises

## Exercise 1 — Understand Wildcard DNS

Explain the difference between:

```text
api.example.com
*.example.com
```

Describe the role of each.

## Exercise 2 — Compare DNS Responses

Using a domain you control:

1. Query a known hostname.
2. Query three random hostnames.
3. Record the answers.
4. Compare the results.
5. Explain what the observations suggest.

## Exercise 3 — Gobuster Wildcard Detection

Run:

```bash
gobuster dns \
  -do YOUR_AUTHORIZED_DOMAIN \
  -w subdomains.txt
```

Record:

- Whether wildcard DNS was detected.
- Whether enumeration continued.
- What message Gobuster displayed.

## Exercise 4 — Test the Wildcard Flag

Run:

```bash
gobuster dns \
  -do YOUR_AUTHORIZED_DOMAIN \
  -w subdomains.txt \
  --wildcard
```

Compare the behavior with the previous exercise.

Explain what changed and what did not change.

## Exercise 5 — Validate DNS Records

Choose one candidate and inspect:

```bash
dig hostname.example.com A
dig hostname.example.com AAAA
dig hostname.example.com CNAME
```

Explain the differences between the responses.

## Exercise 6 — Write a Wildcard Analysis Report

Use this structure:

```text
Assessment:
Target Domain:
Authorization:
Gobuster Version:
Wordlist:

Known Hostname:
Random Hostname 1:
Random Hostname 2:
Random Hostname 3:

DNS Resolver:
Record Types:
TTL Observations:

Gobuster Wildcard Detection:
Wildcard Flag Used:
Validation Results:

Conclusion:
```

Your conclusion must distinguish between confirmed, suspected, and inconclusive findings.

---

# 17. Knowledge Check

**Question 1:** What is wildcard DNS?

A) A DNS record that can provide answers for otherwise undefined names  
B) A method of encrypting DNS traffic  
C) A technique for scanning TCP ports  
D) An HTTP authentication mechanism

**Question 2:** Which symbol is used in a wildcard DNS label?

A) `#`  
B) `*`  
C) `@`  
D) `%`

**Question 3:** Why can wildcard DNS affect Gobuster?

A) It disables wordlists  
B) It can make arbitrary candidate names resolve  
C) It changes HTTP status codes  
D) It disables DNS queries

**Question 4:** What is the purpose of Gobuster's `--wildcard` option?

A) Delete wildcard records  
B) Continue enumeration despite wildcard detection  
C) Generate a new wordlist  
D) Resolve only IPv6 addresses

**Question 5:** Does `--wildcard` automatically remove false positives?

A) Yes  
B) No

**Question 6:** Which command can query an A record?

A) `dig example.com A`  
B) `curl example.com A`  
C) `gobuster dir -a`  
D) `ping --wildcard`

**Question 7:** Does the same IP address conclusively prove wildcard DNS?

A) Yes  
B) No

**Question 8:** What does TTL describe?

A) DNS response caching duration  
B) HTTP request size  
C) Number of Gobuster threads  
D) Number of wordlist entries

**Question 9:** What is a reliable wildcard validation approach?

A) Check only one hostname  
B) Compare known and multiple random hostnames  
C) Ignore DNS responses  
D) Use only the largest wordlist

**Question 10:** What should a professional report do when evidence is inconclusive?

A) Claim wildcard DNS is confirmed  
B) Hide the uncertainty  
C) Clearly document the uncertainty  
D) Delete the results

---

# 18. Summary

In this lesson, we explored wildcard DNS and its impact on subdomain enumeration.

We covered:

- Wildcard DNS fundamentals.
- Wildcard records.
- DNS resolution behavior.
- False positives.
- Manual wildcard detection.
- Gobuster wildcard detection.
- The `--wildcard` option.
- A, AAAA, and CNAME records.
- TTL and resolver behavior.
- Advanced validation techniques.
- Professional reporting.

The most important lesson is that a successful DNS response does not necessarily prove that a hostname has an independent DNS configuration.

Always validate the evidence before classifying a discovery.

---

# 19. Final Key Takeaways

✓ Wildcard DNS can provide responses for otherwise undefined names.

✓ Wildcard records use the `*` label.

✓ Wildcard DNS can create misleading enumeration results.

✓ Gobuster includes wildcard detection in DNS Mode.

✓ `--wildcard` allows enumeration to continue despite wildcard detection.

✓ The wildcard option does not automatically remove false positives.

✓ Compare known hostnames with multiple random candidates.

✓ Inspect A, AAAA, and CNAME responses where relevant.

✓ TTL and resolver differences can affect observed DNS answers.

✓ Document uncertainty instead of making unsupported conclusions.

---

# 20. What's Next?

In the next lesson, we will explore **Custom DNS Resolvers**.

You will learn how to configure DNS resolvers in Gobuster, understand resolver selection, and investigate how DNS server behavior affects enumeration.

**Next Lesson:** `17_Custom_DNS_Resolvers.md`

---

## References

- [Official Gobuster GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster DNS Mode Source Code](https://github.com/OJ/gobuster/blob/master/cli/dns/dns.go)
- [RFC 1034 — Domain Names](https://www.rfc-editor.org/rfc/rfc1034)
- [RFC 1035 — Domain Names Implementation](https://www.rfc-editor.org/rfc/rfc1035)
- [RFC 4592 — The Role of Wildcards in the Domain Name System](https://www.rfc-editor.org/rfc/rfc4592)
- [ISC BIND 9 Documentation](https://bind9.readthedocs.io/)
- [Google Public DNS Documentation](https://developers.google.com/speed/public-dns)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>03 — Gobuster Modes</em><br><br>
  Discover • Enumerate • Analyze • Improve
</p>

