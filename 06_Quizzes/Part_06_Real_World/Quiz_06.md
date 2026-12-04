

# Gobuster Master Academy

# 06 — Quizzes

# Quiz 06 — Real-World Assessment

**Labs Covered:** 26–31  
**Difficulty:** Advanced  
**Total Questions:** 25  
**Total Points:** 100  
**Passing Score:** 70

---

## Exam Instructions

- Answer all 25 questions.
- Each question is worth 4 points.
- Select the most accurate answer for multiple-choice questions.
- Explain your reasoning in scenario-based questions.
- Use only the fictional training scope and local applications provided by the academy.
- Do not perform password guessing, unauthorized login attempts, destructive actions, or testing outside the approved scope.
- Verify Gobuster syntax against your installed version.
- Distinguish discovered candidates, verified observations, and confirmed security findings.

### Training Scope

| Resource | Authorized Target |
|---|---|
| Local Web Application | `http://127.0.0.1:8000` |
| Local Authentication Application | `http://127.0.0.1:8001` |
| DNS Training Domain | `example.test` |
| Cloud Storage | Approved training resources only |
| TFTP | Local training service only |

### Scoring

| Score | Result |
|---|---|
| 90–100 | Excellent |
| 80–89 | Very Good |
| 70–79 | Passed |
| 0–69 | Needs Improvement |

---

# Section 1 — Web Application Assessment

**Questions 1–5 | 20 Points**

### Question 1

What is the primary objective of a web application assessment using Gobuster?

A. Automatically exploit every discovered endpoint.  
B. Identify potential web resources, analyze responses, verify observations, and document findings.  
C. Replace manual testing with automated scanning.  
D. Perform unrestricted network discovery.

### Question 2

Why should an assessment scope be defined before enumeration?

A. To increase the number of requests.  
B. To identify authorized targets, permitted activities, and testing restrictions.  
C. To guarantee that every endpoint will be discovered.  
D. To disable HTTP authentication.

### Question 3

Which Gobuster mode is appropriate for discovering directories and files on the local web application?

A. DNS Mode  
B. TFTP Mode  
C. Directory Mode  
D. GCS Mode

### Question 4

A directory scan returns HTTP 200 for `/admin`, `/backup`, and `/random-invalid`.

What is the most appropriate next step?

A. Report all three as confirmed vulnerabilities.  
B. Compare response bodies, lengths, redirects, and application behavior.  
C. Assume the server is compromised.  
D. Ignore the random-invalid response.

### Question 5

Which statement correctly distinguishes an observation from a vulnerability?

A. Every HTTP 403 response is a vulnerability.  
B. Every discovered administrative path is a vulnerability.  
C. An observation requires analysis and evidence before it can be classified as a security finding.  
D. A scanner output is always sufficient proof.

---

# Section 2 — API Endpoint Discovery

**Questions 6–10 | 20 Points**

### Question 6

What is an API endpoint?

A. A DNS resolver.  
B. A specific URL through which an API exposes a resource or operation.  
C. A local filesystem directory.  
D. A TFTP filename.

### Question 7

Which endpoint is an example of a versioned REST API resource?

A. `/api/v1/users`  
B. `/etc/passwd`  
C. `/robots.txt`  
D. `/dns/resolve`

### Question 8

Why should API endpoint enumeration include version patterns such as `v1` and `v2`?

A. API versions always have identical behavior.  
B. Different API versions may expose different resources, behavior, or documentation.  
C. Version numbers determine DNS records.  
D. Gobuster requires a version number for every URL.

### Question 9

Which HTTP method is commonly used to retrieve a resource without requesting a state change?

A. DELETE  
B. GET  
C. POST  
D. PATCH

### Question 10

You discover `/api/v1/users` and receive JSON containing user information.

What should you do next?

A. Assume every user record is publicly accessible by design.  
B. Record the endpoint, inspect the response, and assess access controls within the authorized scope.  
C. Attempt to modify every user record.  
D. Publish the returned information in your report without reviewing its sensitivity.

---

# Section 3 — Internal Web Applications

**Questions 11–15 | 20 Points**

### Question 11

Which IPv4 range is reserved for private network use?

A. `8.8.8.0/24`  
B. `172.16.0.0/12`  
C. `1.1.1.0/24`  
D. `203.0.113.0/24`

### Question 12

Which address is used by the internal training application in Lab 28?

A. `127.0.0.1:8000`  
B. `127.0.0.1:8001`  
C. `1.1.1.1:53`  
D. `192.0.2.1:443`

### Question 13

What is the purpose of the operating system's hosts file?

A. Store HTTP response bodies.  
B. Map hostnames to IP addresses locally.  
C. Configure Gobuster wordlists.  
D. Store authentication passwords for every website.

### Question 14

Why does Lab 28 explicitly explain that its local application does not implement true multi-host virtual hosting?

A. Because Gobuster cannot run on localhost.  
B. Because a local application responding to different paths does not automatically demonstrate hostname-based VHost routing.  
C. Because HTTP does not support hostnames.  
D. Because DNS and HTTP are identical.

### Question 15

After adding temporary training hostnames to the hosts file, what should you do when the lab is complete?

A. Leave every entry permanently.  
B. Remove or restore the temporary entries and verify the original configuration.  
C. Replace the system DNS resolver.  
D. Delete unrelated hosts file entries.

---

# Section 4 — Authentication Assessment

**Questions 16–20 | 20 Points**

### Question 16

What is the difference between authentication and authorization?

A. Authentication identifies a user; authorization determines what the user is allowed to access.  
B. Authentication and authorization are identical.  
C. Authorization always occurs before a request is received.  
D. Authentication only applies to DNS.

### Question 17

Which session cookie is used by the local authentication training application in Lab 29?

A. `academy_session`  
B. `session_id`  
C. `auth_token`  
D. `session_key`

### Question 18

Which credentials are defined for the Lab 29 local training account?

A. `academy / lab-password`  
B. `student / LabOnly-2026`  
C. `admin / password123`  
D. `root / toor`

### Question 19

What does the `HttpOnly` cookie attribute do?

A. Prevents all possible session theft.  
B. Prevents ordinary browser JavaScript from accessing the cookie through `document.cookie`.  
C. Encrypts the cookie value.  
D. Automatically expires the session after one minute.

### Question 20

Why should authenticated and unauthenticated enumeration results be compared?

A. To identify differences in accessible resources and response behavior between the two states.  
B. To discover user passwords.  
C. To disable authorization checks.  
D. To automatically classify all protected resources as vulnerable.

---

# Section 5 — Multi-Mode Assessment and Result Correlation

**Questions 21–25 | 20 Points**

### Question 21

What is the main advantage of using multiple Gobuster modes in one assessment?

A. Every mode performs the same task.  
B. Different modes investigate different resource types and can provide complementary evidence.  
C. Multiple modes eliminate the need for manual verification.  
D. Multiple modes automatically confirm vulnerabilities.

### Question 22

Which statement correctly describes result correlation?

A. Combining all output files into one folder without reviewing them.  
B. Comparing related findings across discovery methods to understand how resources and services relate.  
C. Deleting duplicate results without checking them.  
D. Treating every scan result as independent proof.

### Question 23

Which information should be included in an assessment metadata record?

A. Assessment scope, date, tool version, target, wordlist, and command information.  
B. Only the final HTTP status code.  
C. Only the target's hostname.  
D. Production credentials and session tokens.

### Question 24

Which confidence classification is most appropriate for a candidate that appears in scanner output but has not been manually verified?

A. Confirmed finding  
B. Unverified candidate  
C. Critical vulnerability  
D. Remediated issue

### Question 25 — Final Scenario

You are conducting the academy's fictional full assessment.

Your observations:

| Assessment Area | Observation |
|---|---|
| Directory Enumeration | `/dashboard` returns a distinct response |
| API Discovery | `/api/v1/users` returns JSON |
| Internal Application | `/hr` responds on the local training application |
| VHost Assessment | A candidate hostname returns the default response |
| Fuzzing | One parameter produces a different response length |
| Authentication | `/dashboard` returns 401 without a session and 200 with the approved training session |
| Cloud Storage | One approved test object is anonymously retrievable |
| TFTP | `config.cfg` is discovered |

Answer all parts:

1. Which observations require manual verification before becoming confirmed findings?
2. Does the API response containing user data automatically prove a vulnerability? Explain.
3. Why should the VHost candidate returning the default response remain unverified?
4. What does the 401-to-200 authentication difference demonstrate?
5. What additional evidence is required before classifying the anonymously retrievable cloud object as a security issue?
6. How should the TFTP discovery be documented?
7. How would you organize and correlate all these results in a final report?
8. Name three actions that are explicitly outside the training scope.

---

# Practical Challenge — Full Real-World Assessment Simulation

**Included in Question 25's practical evaluation.**

Complete this challenge using Labs 26–31.

## Task A — Planning and Scope

1. Create an assessment directory.
2. Define the fictional training scope.
3. Record authorized targets and restrictions.
4. Record the Gobuster version.
5. Inventory the required wordlists.
6. Create an assessment metadata file.

## Task B — Web Application Assessment

1. Start the local web application on port 8000.
2. Verify connectivity using `curl`.
3. Perform directory enumeration.
4. Perform file extension discovery.
5. Analyze HTTP status codes.
6. Compare discovered paths with an invalid-path baseline.
7. Save and organize results.

## Task C — API Endpoint Discovery

1. Start the training API on port 5000.
2. Verify `/`, `/api`, and known API endpoints.
3. Create API endpoint and resource wordlists.
4. Discover API endpoint candidates using Fuzz Mode.
5. Investigate version patterns.
6. Inspect API documentation candidates.
7. Compare HTTP methods and response headers.
8. Build an API endpoint inventory.
9. Record limitations and unverified candidates.

## Task D — Internal Web Application Assessment

1. Start the local internal application.
2. Verify local connectivity.
3. Perform internal directory enumeration.
4. Inspect `robots.txt`.
5. Compare valid and invalid paths.
6. Review the local hosts file.
7. Add only the controlled training hostnames if required.
8. Verify hostname resolution.
9. Restore the hosts file after testing.
10. Document the VHost limitation accurately.

## Task E — Authentication Assessment

1. Start the authentication application on port 8001.
2. Test the unauthenticated dashboard.
3. Authenticate using the approved local training account.
4. Save the session cookie in a local cookie jar.
5. Verify the authenticated dashboard.
6. Perform authenticated directory enumeration using the cookie header.
7. Compare authenticated and unauthenticated results.
8. Inspect cookie attributes.
9. Test logout.
10. Remove temporary cookie files after completion.

**Security restriction:** Do not perform password guessing or attempt access with credentials other than the provided local training account.

## Task F — Multi-Mode Correlation

Organize the results from:

- Directory enumeration
- DNS enumeration
- VHost enumeration
- Fuzzing
- Cloud storage enumeration
- TFTP enumeration
- Authentication assessment

Create a consolidated inventory.

For each candidate, record:

- Discovery method
- Candidate resource
- Initial observation
- Manual verification
- Evidence location
- Confidence level
- Assessment limitation

## Task G — Final Assessment Report

Prepare a consolidated report containing:

1. Executive summary
2. Assessment scope
3. Rules of engagement
4. Environment and tool versions
5. Methodology
6. Wordlist inventory
7. Directory findings
8. API endpoint inventory
9. Internal application observations
10. Authentication comparison
11. DNS and VHost observations
12. Fuzzing observations
13. Cloud storage assessment
14. TFTP assessment
15. Result correlation
16. False-positive analysis
17. Confirmed findings
18. Unverified candidates
19. Limitations
20. Recommendations
21. Conclusion

### Practical Evaluation Rubric

| Evaluation Area | Points |
|---|---:|
| Scope and planning | 10 |
| Environment verification | 5 |
| Web application assessment | 15 |
| API endpoint discovery | 10 |
| Internal application assessment | 10 |
| Authentication assessment | 10 |
| Multi-mode result correlation | 15 |
| Manual verification | 15 |
| Final report quality | 10 |
| **Total** | **100** |

---

# Completion Checklist

- [ ] I can define an assessment scope.
- [ ] I can plan a web application assessment.
- [ ] I can enumerate web directories and files.
- [ ] I can discover API endpoint candidates.
- [ ] I understand API versioning and resource patterns.
- [ ] I can assess a local internal web application.
- [ ] I understand the role of the hosts file.
- [ ] I can distinguish authentication from authorization.
- [ ] I can compare authenticated and unauthenticated results.
- [ ] I understand session cookies and their security attributes.
- [ ] I can use multiple Gobuster modes in one assessment.
- [ ] I can correlate findings from different modes.
- [ ] I can identify false positives.
- [ ] I can classify verified and unverified results.
- [ ] I can produce a professional assessment report.
- [ ] I can explain my methodology without relying on AI to interpret every result.

**End of Quiz 06 — Real-World Assessment**

