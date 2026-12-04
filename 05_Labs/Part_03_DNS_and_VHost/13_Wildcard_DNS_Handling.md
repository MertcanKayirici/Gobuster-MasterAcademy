

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 13 — Wildcard DNS Handling

---

## Lab Information

**Lab Number:** 13  
**Category:** DNS Enumeration  
**Difficulty:** Intermediate–Advanced  
**Estimated Duration:** 50–60 Minutes  
**Tool:** Gobuster  
**Mode:** DNS Mode  
**Lab Type:** Practical Exercise

---

# Table of Contents

1. Lab Objective
2. Understanding Wildcard DNS
3. Why Wildcard DNS Matters
4. Detect Wildcard DNS Behavior
5. Random Subdomain Testing
6. Gobuster Wildcard Detection
7. Understanding the `--wildcard` Option
8. Analyze DNS Responses
9. Troubleshooting
10. Lab Tasks
11. Completion Criteria

---

# 1. Lab Objective

The objective of this lab is to understand wildcard DNS behavior and its impact on subdomain enumeration.

By the end of this lab, you should be able to:

- Explain wildcard DNS.
- Understand why wildcard DNS can produce misleading results.
- Test random subdomain names.
- Recognize suspicious DNS resolution patterns.
- Understand Gobuster's wildcard detection behavior.
- Explain the purpose and limitations of `--wildcard`.
- Distinguish DNS resolution from the existence of a real application.
- Document potential false positives.

---

# 2. Understanding Wildcard DNS

Normally, a DNS server returns an answer for a hostname that exists in its DNS configuration.

However, some DNS zones use wildcard records.

A wildcard DNS record can cause otherwise undefined subdomains to resolve to a configured destination.

For example, consider:

```text
example.com
```

A normal DNS configuration might contain:

```text
www.example.com
api.example.com
mail.example.com
```

A wildcard configuration may also cause arbitrary names to resolve:

```text
random-one.example.com
random-two.example.com
anything.example.com
```

These names may resolve even when they were never individually configured.

## 2.1 Normal DNS Behavior

```text
www.example.com  -> 192.0.2.10
api.example.com  -> 192.0.2.20
unknown.example.com -> NXDOMAIN
```

`NXDOMAIN` means that the queried domain name does not exist according to the DNS response.

## 2.2 Wildcard DNS Behavior

```text
www.example.com       -> 192.0.2.10
api.example.com       -> 192.0.2.20
random-one.example.com -> 192.0.2.30
random-two.example.com -> 192.0.2.30
```

The random names may resolve because of wildcard DNS configuration.

The important distinction:

**A DNS response does not automatically prove that a real subdomain or application exists.**

---

# 3. Why Wildcard DNS Matters

Gobuster DNS Mode uses wordlists to generate candidate subdomains.

Imagine this wordlist:

```text
admin
dev
test
backup
random
portal
```

Gobuster generates:

```text
admin.example.com
dev.example.com
test.example.com
backup.example.com
random.example.com
portal.example.com
```

If wildcard DNS is configured, many or all candidates may resolve.

This can produce misleading output.

## 3.1 Potential Impact

| Problem | Explanation |
|---|---|
| False positives | Random names may resolve |
| Noisy results | Many candidates appear valid |
| Misleading findings | DNS resolution may be mistaken for a real service |
| Difficult analysis | Genuine subdomains become harder to identify |
| Wasted investigation | Time is spent checking irrelevant names |

## 3.2 Example

Consider these results:

```text
Found: admin.example.com
Found: dev.example.com
Found: random.example.com
Found: backup.example.com
Found: test.example.com
```

Do not immediately conclude that all five subdomains are real services.

First, investigate whether the DNS zone has wildcard behavior.

---

# 4. Detect Wildcard DNS Behavior

Before starting a DNS enumeration assessment, perform baseline checks.

Use a domain that you own or have explicit authorization to test.

## 4.1 Query the Main Domain

```bash
dig YOUR-AUTHORIZED-DOMAIN
```

Inspect the DNS response.

## 4.2 Query a Random Subdomain

Generate a random label:

```bash
openssl rand -hex 8
```

Example output:

```text
a1b2c3d4e5f67890
```

Use it as a candidate hostname:

```bash
dig a1b2c3d4e5f67890.YOUR-AUTHORIZED-DOMAIN
```

Repeat with another random value.

```bash
openssl rand -hex 8
```

Query the generated hostname again.

## 4.3 Compare the Results

Record:

- DNS response status.
- Returned IP addresses.
- CNAME records, if present.
- Differences between random names.
- Whether random names consistently resolve.

Use this table:

| Query | DNS Status | Returned Address | Observation |
|---|---|---|---|
| Known hostname | | | |
| Random hostname 1 | | | |
| Random hostname 2 | | | |
| Random hostname 3 | | | |

If multiple random names resolve similarly, wildcard DNS may be present.

This is an indication, not definitive proof. DNS behavior can be affected by other configurations, including recursive resolver behavior and DNS policies.

---

# 5. Random Subdomain Testing

Random subdomain testing helps establish a baseline before enumeration.

## 5.1 Generate Multiple Random Names

Run:

```bash
for i in 1 2 3 4 5
do
  LABEL=$(openssl rand -hex 6)
  echo "$LABEL.YOUR-AUTHORIZED-DOMAIN"
done
```

This generates five random candidate names.

## 5.2 Resolve a Random Name

Example:

```bash
dig random-label.YOUR-AUTHORIZED-DOMAIN
```

Look at:

- `status`
- `ANSWER SECTION`
- `A` records
- `AAAA` records
- `CNAME` records

## 5.3 Understand the Difference

| Result | Meaning |
|---|---|
| `NOERROR` with an answer | DNS returned an answer |
| `NXDOMAIN` | Queried name does not exist |
| `SERVFAIL` | DNS server could not complete the query |
| Timeout | No response arrived within the allowed time |

`NOERROR` alone does not guarantee that the hostname has a useful address. Inspect the answer section.

---

# 6. Gobuster Wildcard Detection

Gobuster DNS Mode includes wildcard detection behavior.

When Gobuster detects wildcard DNS, it may stop the scan and report that wildcard DNS was detected.

This is intended to prevent misleading enumeration results.

## 6.1 Run a Normal DNS Scan

Against an authorized target:

```bash
gobuster dns \
  -d YOUR-AUTHORIZED-DOMAIN \
  -w ~/Gobuster-Lab/Wordlists/dns/academy-subdomains.txt
```

Observe whether Gobuster reports wildcard DNS behavior.

Record the message and scan behavior.

## 6.2 Inspect the DNS Help

```bash
gobuster dns --help
```

Find the wildcard option.

In commonly used Gobuster v3 releases, it is:

```bash
--wildcard
```

Always verify the installed version's help output.

---

# 7. Understanding the `--wildcard` Option

The `--wildcard` option allows Gobuster to continue when wildcard DNS is detected.

Example:

```bash
gobuster dns \
  -d YOUR-AUTHORIZED-DOMAIN \
  -w ~/Gobuster-Lab/Wordlists/dns/academy-subdomains.txt \
  --wildcard
```

## 7.1 Important Behavior

`--wildcard` does not:

- Remove false positives.
- Identify genuine subdomains automatically.
- Disable wildcard DNS.
- Guarantee accurate enumeration.
- Replace manual DNS verification.

It allows the scan to continue despite wildcard detection.

The results may therefore contain names that resolve only because of wildcard DNS.

## 7.2 When Should It Be Used?

Use it only when:

1. You understand the target's wildcard DNS behavior.
2. You have an authorized assessment scope.
3. You have a plan to verify returned names.
4. You can distinguish meaningful DNS records from wildcard responses.

Do not enable it automatically just because Gobuster reports wildcard DNS.

---

# 8. Analyze DNS Responses

After enumeration, compare discovered names with the random baseline.

## 8.1 Example Comparison

Suppose the random baseline returns:

```text
random-one.example.com -> 192.0.2.30
random-two.example.com -> 192.0.2.30
random-three.example.com -> 192.0.2.30
```

Gobuster discovers:

```text
admin.example.com -> 192.0.2.30
dev.example.com -> 192.0.2.30
backup.example.com -> 192.0.2.30
```

The matching address pattern may indicate that the discovered names are being resolved through wildcard DNS.

However, identical IP addresses are not conclusive evidence of false positives. Multiple genuine subdomains can legitimately share an IP address.

## 8.2 Verification Checklist

For each interesting result:

1. Query the hostname independently.
2. Inspect its DNS record type.
3. Compare the answer with random baseline names.
4. Check whether the hostname is within the assessment scope.
5. Investigate the associated service only when authorized.
6. Document uncertainty instead of claiming an unverified discovery.

## 8.3 Findings Classification

Use the following classification:

| Classification | Meaning |
|---|---|
| Verified | Independently confirmed and supported by additional evidence |
| Potential | DNS response exists, but significance is unclear |
| Wildcard-related | Appears consistent with wildcard DNS behavior |
| Unresolved | Could not be independently verified |
| Out of Scope | Not permitted by the assessment scope |

---

# 9. Troubleshooting

| Problem | Possible Cause | Suggested Action |
|---|---|---|
| Gobuster stops early | Wildcard DNS detected | Investigate random-name resolution |
| Too many DNS results | Wildcard configuration | Compare candidate answers with baseline |
| Random names resolve | Wildcard DNS or another DNS policy | Repeat tests and inspect records |
| Different IP addresses | Load balancing or DNS policy | Compare multiple queries |
| `SERVFAIL` | DNS server issue | Check resolver health |
| Timeout | Network or resolver delay | Verify DNS connectivity |
| `--wildcard` unavailable | Version-specific option | Inspect `gobuster dns --help` |
| Results remain ambiguous | Shared infrastructure | Use additional authorized verification |

Useful commands:

```bash
gobuster dns --help
```

```bash
dig random-label.YOUR-AUTHORIZED-DOMAIN
```

```bash
nslookup random-label.YOUR-AUTHORIZED-DOMAIN
```

---

# 10. Lab Tasks

Complete these tasks independently.

## Task 1 — Explain Wildcard DNS

Answer:

1. What is wildcard DNS?
2. Why can random subdomains resolve?
3. How can wildcard DNS affect enumeration?
4. Why is DNS resolution not proof of an application?

## Task 2 — Inspect Gobuster

Run:

```bash
gobuster dns --help
```

Find the wildcard option.

Explain its purpose in your own words.

## Task 3 — Generate Random Names

Generate at least five random labels.

Use them only against a domain you own or are authorized to test.

Record their DNS responses.

## Task 4 — Compare DNS Responses

Complete:

| Query | Status | Address | Possible Wildcard Behavior |
|---|---|---|---|
| Known hostname | | | |
| Random hostname 1 | | | |
| Random hostname 2 | | | |
| Random hostname 3 | | | |
| Random hostname 4 | | | |
| Random hostname 5 | | | |

Explain any patterns you observe.

## Task 5 — Normal Gobuster Scan

Perform a DNS scan without `--wildcard`.

Record:

- Target.
- Wordlist.
- Gobuster output.
- Wildcard detection message, if any.

## Task 6 — Wildcard Option

If your authorized lab target exhibits wildcard behavior and your installed version supports it, perform a second scan using:

```bash
--wildcard
```

Compare the output with the normal scan.

Do not interpret every returned name as a genuine discovery.

## Task 7 — Findings Classification

Classify your results as:

- Verified
- Potential
- Wildcard-related
- Unresolved
- Out of Scope

Explain the evidence supporting each classification.

## Task 8 — Knowledge Questions

Answer:

1. What does Gobuster detect when it reports wildcard DNS?
2. What happens when wildcard DNS is detected?
3. What does `--wildcard` change?
4. Does `--wildcard` filter false positives?
5. Why should random labels be tested?
6. Why might multiple genuine subdomains share an IP address?
7. What is the difference between `NXDOMAIN` and `SERVFAIL`?
8. Why should DNS findings be independently verified?

---

# 11. Completion Criteria

The lab is complete when:

- [ ] Wildcard DNS behavior is understood.
- [ ] Random subdomain labels are generated.
- [ ] DNS responses are inspected.
- [ ] Gobuster wildcard detection is tested where applicable.
- [ ] The `--wildcard` option is understood.
- [ ] Normal and wildcard-enabled scans are compared where applicable.
- [ ] Potential false positives are investigated.
- [ ] Findings are classified.
- [ ] All knowledge questions are answered.

**Next Lab:** `14_Custom_Resolver.md`

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>05 — Practical Labs</em><br><br>
  Detect • Compare • Validate • Classify
</p>

