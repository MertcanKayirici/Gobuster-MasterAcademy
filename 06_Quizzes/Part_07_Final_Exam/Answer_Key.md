# Gobuster Master Academy

## Part 07 — Final Exam
### Answer Key and Evaluation Guide

This file contains the answer guidance for all six topic assessments and the Real-World Final Exam. Answers are model responses; equivalent technically correct explanations are acceptable. Practical answers must be supported by evidence from the authorized lab.

**Scoring for each assessment:** 20 questions × 5 points = 100 points.  
**Passing score:** 70/100.  
**Practical tasks:** Required completion evidence; practical completion is a pass/fail requirement and is not added as a second 100-point score.

---

# 01 — Fundamentals

### Q1
**B.** Gobuster discovers directories, files, DNS subdomains, virtual hosts, and other resources through its supported enumeration modes.

### Q2
**A.** Directory enumeration tests candidate web paths to discover resources that may not be linked from the visible site.

### Q3
**B.** A wordlist supplies candidate names or values for Gobuster to test.

### Q4
**B.** Gobuster is an enumeration/content-discovery tool, not a complete vulnerability scanner. A discovered resource needs verification.

### Q5
**B.** Authorization defines which systems, services, and activities are approved for testing.

### Q6
**A.** `gobuster version` displays the installed version.

### Q7
**A.** Flags and behavior can change between versions, so commands must match the installed release.

### Q8
**B.** Check `gobuster version` and the relevant mode help, for example `gobuster dir --help`.

### Q9
**A.** `gobuster --help` displays general help and available modes.

### Q10
**B.** An isolated lab reduces unintended effects on external systems and keeps exercises controlled.

### Q11
**B.** `dir` is the directory and file enumeration mode.

### Q12
**A.** `-u` specifies the target URL.

### Q13
**B.** `-w` specifies the wordlist path.

### Q14
**A.** `-o` specifies the output file path.

### Q15
**B.** Manually verify relevant results and interpret status, content, redirects, and application behavior. Discovery alone is not proof of a vulnerability.

### Q16
**B.** Consider relevance, size, quality, duplication, and suitability for the target technology.

### Q17
**A.** An unnecessarily large wordlist increases run time and request volume and may add noise.

### Q18
**A.** The thread option controls the number of concurrent workers.

### Q19
**B.** Excessive concurrency can consume resources, trigger rate limits, and place unnecessary load on the target.

### Q20
A suitable sequence is:

```bash
gobuster version
gobuster --help
gobuster dir --help
test -f wordlists/common.txt
gobuster dir -u http://127.0.0.1:8000 -w wordlists/common.txt -t 10 -o fundamentals-results.txt
```

The `test` command is a shell check that the wordlist exists. `version` records the installed release; the help commands confirm supported syntax; `dir` selects directory enumeration; `-u` sets the authorized local target; `-w` selects candidates; `-t` sets conservative concurrency; and `-o` saves results. Verify every relevant result manually.

---

# 02 — Directory Enumeration

### Q1
Directory enumeration tests candidate paths against a web server to identify directories and files that may not be linked publicly.

### Q2
A directory is a path that may contain further resources; a file is a specific resource, often with a filename and extension. A response alone does not always establish which it is.

### Q3
Use `dir`.

### Q4
```bash
gobuster dir -u http://127.0.0.1:8000 -w wordlists/common.txt
```

### Q5
Responses may be redirects, custom error pages, wildcard responses, access-denied pages, or false positives. Manual checks establish what the endpoint actually returns.

### Q6
`-x` tests candidate filenames with specified extensions. Example:
```bash
gobuster dir -u http://127.0.0.1:8000 -w wordlists/common.txt -x php,html,txt
```

### Q7
- `200`: successful HTTP response.
- `301`: permanent redirect.
- `302`: temporary redirect.
- `403`: request was understood but access was refused.
- `404`: resource was not found.
Interpret each in the context of the application.

### Q8
`-s` specifies the HTTP status codes to include in results.

### Q9
`-b` specifies status codes to exclude from results.

### Q10
Option interactions and defaults can vary by version. In particular, allowlist and blacklist settings may conflict; inspect `gobuster dir --help` for the installed release.

### Q11
`--exclude-length` filters responses with specified body lengths. It can reduce repeated noise but does not prove that excluded responses are invalid.

### Q12
If nonexistent paths consistently return the same length, excluding that length can reduce noise. First confirm the behavior with random nonexistent paths and ensure legitimate endpoints are not being filtered.

### Q13
Different content can have the same length, and dynamic pages can vary in length. Compare status, headers, body content, redirects, and repeatability.

### Q14
A status-code-only filter treats both responses alike even if their bodies differ. Compare response content and behavior, not only status.

### Q15
HTTP Basic Authentication is an HTTP authentication scheme in which the client sends a username/password credential pair in the Authorization header. It must be protected by HTTPS outside a controlled local lab.

### Q16
```bash
gobuster dir -u http://127.0.0.1:8000 -w wordlists/common.txt -U academy -P 'lab-password'
```
Use only the supplied authorized training credentials. Confirm the installed version's authentication flags with local help.

### Q17
`-c` supplies cookies to include with HTTP requests, for example a lab session cookie. Do not expose real session values in reports.

### Q18
Use `-H` with a header value, for example:
```bash
gobuster dir -u http://127.0.0.1:8000 -w wordlists/common.txt -H 'X-Academy-Test: value'
```

### Q19
Example (replace the response length and status selection with values established in the lab):
```bash
gobuster dir -u http://127.0.0.1:8000 -w wordlists/common.txt -x php,html,txt -s 200,301,302,403 --exclude-length 1234 -o directory-results.txt
```
Explain each flag and validate `-s`, `-b`, and `--exclude-length` against `gobuster dir --help`. Do not combine incompatible allowlist/blacklist settings.

### Q20
Re-request each path using an approved method; compare status, headers, body, redirects, and a random nonexistent path. Record evidence and redact sensitive content. Report only verified, in-scope observations; do not download or disclose confidential files.

---

# 03 — DNS and VHost Enumeration

### Q1
DNS is the distributed naming system that maps domain names to records such as IP addresses. It helps identify hosts and services relevant to an authorized assessment.

### Q2
- `A`: maps a name to an IPv4 address.
- `AAAA`: maps a name to an IPv6 address.
- `CNAME`: aliases one DNS name to another canonical name.

### Q3
A subdomain is a name below a parent domain, such as `dev.example.test` under `example.test`.

### Q4
Use Gobuster `dns` mode.

### Q5
For current Gobuster 3.7+ syntax:
```bash
gobuster dns -do example.test -w wordlists/common.txt
```
`-do` specifies the target domain; `-w` selects candidate subdomain labels. Check local DNS help for the installed release.

### Q6
Wildcard DNS is a DNS configuration that causes otherwise undefined names beneath a domain to resolve according to a wildcard record.

### Q7
Random or nonexistent labels may resolve too, making ordinary candidate results appear valid when they are not distinct configured subdomains.

### Q8
Query one or more randomly generated, highly unlikely names and compare their answers with candidate results. Repeat if necessary and record resolver, response, and timing.

### Q9
A custom resolver directs queries to a chosen DNS server, which is useful for a controlled lab or when a particular resolver view is required.

### Q10
A recursive resolver obtains answers on behalf of clients, potentially querying other DNS servers and caching results. An authoritative server provides the definitive records for a zone.

### Q11
A virtual host is a web-server configuration that serves different sites or applications based on the requested hostname.

### Q12
The HTTP `Host` header identifies the hostname requested by the client; a web server can use it to select the matching virtual-host configuration.

### Q13
Use `vhost` mode.

### Q14
In Gobuster's `vhost` mode, candidate names are taken from the wordlist; `FUZZ` is the placeholder used by the separate `fuzz` mode, not a required VHost command token. VHost wordlists commonly contain hostname labels or names.

### Q15
For a wordlist containing hostname prefixes:
```bash
gobuster vhost -u http://example.test --append-domain -w wordlists/common.txt
```
Ensure `example.test` resolves to the authorized local web server (for example, through the lab's DNS or hosts configuration). Use the syntax supported by the installed version.

### Q16
DNS enumeration queries DNS to discover names that resolve. VHost enumeration sends HTTP requests with candidate hostnames to see whether the web server routes them differently.

### Q17
Yes. A virtual host may be configured on a server and respond to a `Host` header even if public DNS has no record for that name.

### Q18
Yes. A DNS name can resolve to a server that has no matching virtual-host configuration; the server may return a default site or error.

### Q19
Example commands:
```bash
gobuster dns -do example.test -w wordlists/common.txt
gobuster dns -do example.test -w wordlists/common.txt -r 127.0.0.1:53
gobuster vhost -u http://example.test --append-domain -w wordlists/common.txt
```
Use the resolver address and port actually supplied by the lab; `-r` is the custom resolver option in current upstream examples. Establish a random-name wildcard baseline, verify DNS answers independently, ensure the web hostname maps to the authorized server, and manually compare VHost responses. Check local help before use.

### Q20
`dev.example.test` has a DNS answer through the configured resolver. `admin.example.test` not resolving there does not prove the hostname is absent from the web server's VHost configuration. A distinct response to `Host: admin.example.test` suggests a VHost may be configured. Random names resolving to one address suggest wildcard DNS. Repeat queries, compare default and candidate Host-header responses, check the resolver and local host mappings, and document the evidence and uncertainty separately.

---

# 04 — Fuzzing

### Q1
Fuzzing substitutes candidate values into a chosen request location. Directory mode tests path candidates; fuzz mode can test URL paths, parameters, headers, and request bodies.

### Q2
`FUZZ` marks the location where Gobuster inserts each wordlist candidate.

### Q3
Use `fuzz` mode.

### Q4
A baseline shows normal application behavior and helps distinguish meaningful differences from generic error or wildcard responses.

### Q5
Fuzzing generates repeated requests and may affect availability, data, or other users. Authorization and scope limit testing to approved systems.

### Q6
```bash
gobuster fuzz -u http://127.0.0.1:8000/FUZZ -w wordlists/common.txt
```

### Q7
Parameter-name fuzzing tests names, such as `?FUZZ=test`; parameter-value fuzzing tests values of an existing parameter, such as `?id=FUZZ`.

### Q8
`http://127.0.0.1:8000/search?FUZZ=test`

### Q9
`http://127.0.0.1:8000/search?id=FUZZ`

### Q10
An arbitrary public endpoint is outside the controlled scope and may be affected by unexpected request volume or payloads. Use the designated lab.

### Q11
Use `-H` with a header containing `FUZZ`.

### Q12
```bash
gobuster fuzz -u http://127.0.0.1:8000/ -w wordlists/common.txt -H 'X-Forwarded-For: FUZZ'
```

### Q13
`-m` selects the HTTP method, such as `GET` or `POST`.

### Q14
`-B` supplies the request body in current Gobuster fuzz mode. Confirm with `gobuster fuzz --help`.

### Q15
Verify that the substituted body remains valid JSON, uses the expected content type, and is interpreted as intended by the application. Compare responses against a baseline and avoid destructive values.

### Q16
Pattern-based fuzzing combines each base word with transformations defined in a pattern file to generate candidate values.

### Q17
`-p` specifies the pattern file.

### Q18
`{GOBUSTER}` is replaced by the original wordlist entry when applying a pattern.

### Q19
Six candidates: 2 base words × 3 patterns = 6 combinations.

### Q20
A suitable controlled plan uses:
```bash
gobuster fuzz -u http://127.0.0.1:8000/FUZZ -w wordlists/common.txt
gobuster fuzz -u 'http://127.0.0.1:8000/search?FUZZ=test' -w wordlists/parameters.txt
gobuster fuzz -u 'http://127.0.0.1:8000/search?id=FUZZ' -w wordlists/values.txt
gobuster fuzz -u http://127.0.0.1:8000/ -w wordlists/common.txt -H 'X-Forwarded-For: FUZZ'
gobuster fuzz -u http://127.0.0.1:8000/search -w wordlists/common.txt -m POST -B 'query=FUZZ'
```
For pattern-based fuzzing, prepare a pattern file and use `-p patterns.txt` with the appropriate fuzz command. Establish baselines first, keep request rates conservative, compare status/length/content/headers, manually verify anomalies, and use only harmless lab values. Check `gobuster fuzz --help` for exact syntax.

---

# 05 — Cloud Storage and TFTP

### Q1
Cloud object storage stores data as objects with associated metadata in a provider-managed storage service. It is accessed through service APIs rather than a mounted hierarchical filesystem in the traditional sense.

### Q2
An S3 bucket is a container/namespace for objects. Objects are stored within the bucket and identified by keys.

### Q3
Gobuster S3 mode tests candidate bucket names to identify buckets that may exist.

### Q4
```bash
gobuster s3 -w wordlists/common.txt
```
Use only an approved training wordlist and explicitly authorized resource scope.

### Q5
Google Cloud Storage is Google's managed object-storage service. Gobuster GCS mode tests candidate bucket names.

### Q6
```bash
gobuster gcs -w wordlists/common.txt
```

### Q7
Bucket discovery indicates that a bucket name may exist. It does not establish permission to list objects, read objects, write, or delete.

### Q8
Amazon S3 Block Public Access provides account- and bucket-level controls intended to block public access settings and policies.

### Q9
Public Access Prevention helps prevent public access to GCS resources. Uniform Bucket-Level Access centralizes access control at the bucket level rather than relying on per-object ACLs.

### Q10
Existence and access authorization are separate. A bucket may exist while object listing and retrieval are denied by policy or permissions.

### Q11
TFTP (Trivial File Transfer Protocol) is a lightweight file-transfer protocol often used in simple or managed network environments.

### Q12
TFTP uses UDP and commonly uses port 69 for initial requests.

### Q13
RRQ requests a file for reading; WRQ requests a file transfer for writing.

### Q14
Standard TFTP does not provide username/password authentication. Access control therefore depends heavily on server configuration and network restrictions.

### Q15
```bash
gobuster tftp -s 127.0.0.1 -w wordlists/tftp-files.txt
```
Use only the local training service and confirm the `-s` target-server syntax in `gobuster tftp --help`.

### Q16
A server may allow a file to exist without allowing it to be listed or retrieved. Write and delete permissions are separate and can have more serious impact; they must not be tested destructively without explicit authorization.

### Q17
Cloud enumeration can generate requests to third-party infrastructure and may expose information outside the approved engagement. Restrict it to named, approved training resources.

### Q18
Unrestricted TFTP access may expose configuration files, backups, firmware, or other sensitive information. Write access may allow unauthorized file placement or modification.

### Q19
Use the approved wordlist and run:
```bash
gobuster s3 -w wordlists/approved-bucket-names.txt
gobuster gcs -w wordlists/approved-bucket-names.txt
```
Record candidate names and response evidence. Verify permissions only through explicitly approved, non-destructive checks; do not retrieve confidential objects. Distinguish existence from listing and object access.

### Q20
Confirm the local service and scope, create a small controlled filename wordlist, then run:
```bash
gobuster tftp -s 127.0.0.1 -w wordlists/tftp-files.txt
```
Record candidates and verify only within the lab using permitted read-only checks. Do not upload, overwrite, or delete. Note that standard TFTP has no username/password authentication and that server-side restrictions determine actual access.

---

# 06 — Real-World Assessment

### Q1
Establish written authorization, target scope, allowed methods, time window, rate limits, contacts, and prohibited actions before testing.

### Q2
Scope prevents accidental testing of unrelated systems and defines which results are valid for the assessment.

### Q3
Directory enumeration can reveal application paths, files, administrative routes, API locations, and other resources for subsequent authorized verification.

### Q4
```bash
gobuster dir -u http://127.0.0.1:8000 -w wordlists/common.txt
```
`dir` selects directory mode, `-u` sets the local target, and `-w` supplies candidate paths.

### Q5
APIs often use resource-oriented routes, version prefixes, and action names that differ from common website directories. An API-specific wordlist can therefore be more relevant.

### Q6
Examples in a controlled lab include `/api`, `/api/v1`, `/api/v1/users`, `/api/v1/health`, and `/api/v1/products`. These are candidate paths, not claims that the endpoints exist.

### Q7
HTTP 200 only indicates a successful HTTP response. It does not prove sensitive data exposure, broken authorization, or any other vulnerability; inspect the response and verify the security impact safely.

### Q8
Confirm internal scope and routing, use approved DNS/hosts mappings, avoid unrelated network ranges, account for authentication and TLS, and use conservative request rates.

### Q9
DNS resolution, local hosts-file mappings, and HTTP virtual-host routing are separate mechanisms. One can succeed while another does not; test and record each independently.

### Q10
Authentication verifies identity; authorization determines what an authenticated identity is permitted to do.

### Q11
Basic Authentication sends credentials in the HTTP Authorization header on requests. Cookie-based sessions send a session cookie that the server maps to session state. Use HTTPS outside a local lab and redact both credentials and cookie values.

### Q12
`-c` supplies cookies with Directory-mode HTTP requests, commonly to use an authorized authenticated session.

### Q13
They are secrets that can allow account or session impersonation. Public reports should redact them and include only the minimum evidence needed.

### Q14
Directory discovers web paths; DNS finds resolvable hostnames; VHost tests hostname-based web routing; fuzzing tests candidate values in requests. Combining them provides complementary views of an authorized application.

### Q15
Choose based on the objective, target protocol/service, scope, available evidence, wordlist quality, authentication requirements, and the behavior of the installed Gobuster version.

### Q16
Correlation can show relationships between hostnames, web paths, API routes, and application behavior. It also helps identify duplicates and false positives.

### Q17
A suitable plan:
- Web app: `dir` against `http://127.0.0.1:8000`.
- Authentication app: `dir` with only the supplied authorized authentication method.
- API: `dir` or `fuzz` against `http://127.0.0.1:5000` using API-oriented paths/parameters.
- DNS: `dns` against `example.test`.
- VHost: `vhost` against the approved web server with `example.test` configured to resolve to it.
- TFTP: `tftp` against the local training service with a controlled filename list.
- Cloud: `s3`/`gcs` only for named approved training resources.
Example commands must be adapted to the actual lab wordlists and local help. Preserve output, record versions, establish baselines, and manually verify findings. Do not infer that a service is available if it is not.

### Q18
For HTTP 200 paths, compare content and baseline responses without exposing sensitive data. For API 403, record access denial but do not claim a vulnerability. For a VHost, repeat requests with the candidate Host header and compare to the default site. For a bucket, distinguish existence from permissions. For TFTP, verify only approved read-only behavior. Record unverified observations as such and state service or permission limitations.

### Q19
High thread counts can increase target load, trigger rate limits, distort results, and affect other users. Start conservatively, monitor response times/errors, and increase only within written authorization and lab capacity.

### Q20
A professional report should include:
1. Executive summary — concise overall outcome.
2. Scope and authorization — approved targets, boundaries, and dates.
3. Environment — tool versions, hosts, and lab setup.
4. Methodology — modes, wordlists, and test approach.
5. Commands/configuration — reproducible commands with secrets removed.
6. Evidence — redacted outputs and manual verification records.
7. Confirmed findings — only findings supported by evidence.
8. False positives/unverified observations — items not confirmed.
9. Limitations — unavailable services, access restrictions, and tests not performed.
10. Recommendations — practical remediation steps.
11. Conclusion — concise assessment result and residual uncertainty.

---

# Practical Examination — Evaluation Guide

The practical work is a required completion gate. It is evaluated as **Pass / Needs Revision** and does not create a second 100-point score.

A practical submission passes when it contains:
- Evidence that the environment and Gobuster version were checked.
- Correct, version-appropriate commands for the applicable modes.
- Output files or clearly documented unavailable services.
- Manual verification and baseline comparisons.
- Redaction of credentials, tokens, and sensitive data.
- A structured report distinguishing confirmed findings from assumptions.
- Compliance with the authorized scope and safety rules.

## Critical Assessment Failures

The practical submission must be marked **Needs Revision** if it includes:
- Testing systems without authorization.
- Destructive actions against remote resources.
- Exposed credentials or session tokens.
- Unverified observations reported as confirmed vulnerabilities.
- Testing outside the defined scope.

---

**End of Part 07 Answer Key**

*An effective Gobuster operator understands the purpose of every request, interprets the response correctly, verifies the result, and documents the evidence responsibly.*
