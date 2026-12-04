

# Gobuster Master Academy

# 06 — Quizzes

# Answer Key — Quiz 06: Real-World Assessment

**Labs Covered:** 26–31  
**Total Questions:** 25  
**Total Points:** 100  
**Correct Answer:** 4 Points Each

---

# Section 1 — Web Application Assessment

### Question 1

**Correct Answer: B — Identify potential web resources, analyze responses, verify observations, and document findings.**

Gobuster supports resource discovery. A proper assessment also requires manual verification, analysis, and documentation.

### Question 2

**Correct Answer: B — Identify authorized targets, permitted activities, and testing restrictions.**

Defining scope prevents unauthorized testing and establishes clear assessment boundaries.

### Question 3

**Correct Answer: C — Directory Mode**

Directory Mode discovers potential paths and files on a web server.

### Question 4

**Correct Answer: B — Compare response bodies, lengths, redirects, and application behavior.**

A server may return HTTP 200 for nonexistent resources. An invalid-path baseline helps identify this behavior.

### Question 5

**Correct Answer: C — An observation requires analysis and evidence before it can be classified as a security finding.**

A discovered path is not automatically a vulnerability. Its security impact must be established.

---

# Section 2 — API Endpoint Discovery

### Question 6

**Correct Answer: B — A specific URL through which an API exposes a resource or operation.**

For example:

```text
/api/v1/users
/api/v1/products
/api/v1/orders
```

These endpoints expose different API resources.

### Question 7

**Correct Answer: A — `/api/v1/users`**

This is a common versioned API resource pattern.

### Question 8

**Correct Answer: B — Different API versions may expose different resources, behavior, or documentation.**

Version enumeration helps identify differences between API versions.

An older version may expose functionality that is absent or changed in a newer version. This requires verification.

### Question 9

**Correct Answer: B — GET**

GET is commonly used to retrieve a resource.

Other methods have different purposes:

| Method | Common Purpose |
|---|---|
| GET | Retrieve |
| POST | Submit or create |
| PUT | Replace |
| PATCH | Partially modify |
| DELETE | Delete |

### Question 10

**Correct Answer: B — Record the endpoint, inspect the response, and assess access controls within the authorized scope.**

The presence of user information in a response does not automatically prove improper disclosure. Its sensitivity, intended audience, and authorization requirements must be evaluated.

---

# Section 3 — Internal Web Applications

### Question 11

**Correct Answer: B — `172.16.0.0/12`**

The three private IPv4 ranges are:

| Range | CIDR |
|---|---|
| `10.0.0.0 – 10.255.255.255` | `10.0.0.0/8` |
| `172.16.0.0 – 172.31.255.255` | `172.16.0.0/12` |
| `192.168.0.0 – 192.168.255.255` | `192.168.0.0/16` |

### Question 12

**Correct Answer: A — `127.0.0.1:8000`**

Lab 28 uses this address for its local internal training application.

### Question 13

**Correct Answer: B — Map hostnames to IP addresses locally.**

The hosts file provides local hostname resolution without requiring a DNS query for each mapping.

### Question 14

**Correct Answer: B — A local application responding to different paths does not automatically demonstrate hostname-based VHost routing.**

VHost discovery requires testing how a web server responds to different Host header values.

The Lab 28 limitation must be documented accurately.

### Question 15

**Correct Answer: B — Remove or restore the temporary entries and verify the original configuration.**

Temporary training changes should be cleaned up after the exercise.

---

# Section 4 — Authentication Assessment

### Question 16

**Correct Answer: A — Authentication identifies a user; authorization determines what the user is allowed to access.**

Authentication answers:

*Who are you?*

Authorization answers:

*What are you allowed to access?*

### Question 17

**Correct Answer: B — `session_id`**

The local Lab 29 application uses the `session_id` cookie to identify the authenticated session.

### Question 18

**Correct Answer: B — `student / LabOnly-2026`**

These are the fictional credentials defined in the local authentication training application.

They must not be reused outside the lab.

### Question 19

**Correct Answer: B — Prevents ordinary browser JavaScript from accessing the cookie through `document.cookie`.**

HttpOnly reduces certain client-side session exposure risks.

It does not prevent every possible form of session theft.

### Question 20

**Correct Answer: A — Identify differences in accessible resources and response behavior.**

Comparing both states helps determine whether authentication changes resource visibility and access behavior.

A different response is an observation that requires interpretation.

---

# Section 5 — Multi-Mode Assessment and Result Correlation

### Question 21

**Correct Answer: B — Different modes investigate different resource types and provide complementary evidence.**

Gobuster modes have distinct purposes:

| Mode | Assessment Purpose |
|---|---|
| Directory | Discover web paths and files |
| DNS | Discover potential subdomains |
| VHost | Investigate hostname-based web routing |
| Fuzz | Test candidate values in request locations |
| S3 | Discover potential S3 buckets |
| GCS | Discover potential GCS buckets |
| TFTP | Discover potential TFTP files |

### Question 22

**Correct Answer: B — Comparing related findings across discovery methods.**

Correlation helps build a more complete picture of the assessed environment.

For example, a hostname candidate, a web path, and an API endpoint may relate to the same application. Their relationship must be verified rather than assumed.

### Question 23

**Correct Answer: A — Scope, date, tool version, target, wordlist, and command information.**

Assessment metadata makes the results reproducible and easier to review.

Never store production credentials or session tokens in assessment metadata.

### Question 24

**Correct Answer: B — Unverified candidate**

A scanner result that has not been manually verified should remain an unverified candidate.

### Question 25 — Final Scenario

**Expected analysis:**

**1. Which observations require manual verification?**

All observations should be reviewed before being classified as confirmed findings:

- `/dashboard` response.
- API endpoint and returned JSON.
- Internal `/hr` path.
- VHost candidate.
- Fuzzed parameter.
- Authentication behavior.
- Cloud object access.
- TFTP filename.

The verification method differs depending on the resource type.

**2. Does the API response automatically prove a vulnerability?**

No.

The response must be assessed for:

- Information sensitivity.
- Intended accessibility.
- Authentication requirements.
- Authorization requirements.
- Whether the data is appropriate for the requesting user.

An endpoint returning JSON is not automatically a security issue.

**3. Why should the VHost candidate remain unverified?**

It returns the default response.

There is no demonstrated difference between the candidate hostname and the server's default behavior.

A random-host baseline and manual Host header comparison are necessary.

**4. What does the 401-to-200 difference demonstrate?**

It demonstrates that the local application responds differently depending on the authentication state.

The unauthenticated request is rejected, while the request with the approved session is accepted.

This is evidence of an authentication-dependent access behavior. It does not independently prove that authorization is correctly implemented for every resource.

**5. What additional cloud evidence is required?**

A strong answer should include:

- The exact approved test object.
- Evidence that anonymous retrieval succeeded.
- The effective access configuration.
- Whether other objects are accessible.
- Whether the object contains sensitive or non-sensitive training data.
- The intended access policy.
- Any relevant public-access restrictions.

**6. How should the TFTP discovery be documented?**

Record:

- Filename.
- TFTP server address.
- Discovery method.
- Whether the file was manually verified.
- Whether retrieval was authorized and successful.
- File classification, if inspected.
- Access restrictions.
- Any limitations.

Do not claim sensitive data exposure from the filename alone.

**7. How should results be organized and correlated?**

Use a consolidated inventory with fields such as:

| Field | Description |
|---|---|
| Finding ID | Unique identifier |
| Resource | Discovered path, hostname, endpoint, bucket, or file |
| Discovery Mode | Gobuster mode used |
| Initial Observation | Original scan result |
| Verification | Manual verification result |
| Evidence | Supporting evidence location |
| Confidence | Unverified, supported, or confirmed |
| Impact | Security relevance |
| Recommendation | Suggested remediation, if applicable |

Group related findings by application or service and preserve the original scan outputs.

**8. Three actions outside the training scope**

Any three of the following are acceptable:

- Password guessing.
- Unauthorized login attempts.
- Accessing confidential files.
- Modifying or deleting remote resources.
- Denial-of-service testing.
- Scanning unrelated network ranges.
- Exposing credentials or session tokens in reports.

**Scoring:** Award points for each correctly reasoned part. Full credit requires clear distinctions between discovery, verification, and security impact.

---

# Practical Challenge — Evaluation Guidance

The practical challenge is assessed separately from the 25-question score.

## Task A — Planning and Scope

A successful submission should demonstrate:

- Defined targets.
- Explicit restrictions.
- Gobuster version information.
- Wordlist inventory.
- Assessment metadata.
- Reproducible methodology.

## Task B — Web Application Assessment

A successful submission should demonstrate:

- Local application verification.
- Directory enumeration.
- Extension enumeration.
- HTTP status analysis.
- Invalid-path baseline comparison.
- Saved scan results.
- Manual verification.

## Task C — API Endpoint Discovery

A successful submission should demonstrate:

- Local API startup and verification.
- API endpoint wordlists.
- Version pattern investigation.
- Endpoint discovery.
- Documentation candidate investigation.
- HTTP method and response analysis.
- Endpoint inventory.

## Task D — Internal Web Application Assessment

A successful submission should demonstrate:

- Local connectivity verification.
- Internal directory enumeration.
- `robots.txt` inspection.
- Hosts file understanding.
- Controlled hostname resolution.
- Cleanup of temporary hosts file changes.
- Accurate documentation of VHost limitations.

## Task E — Authentication Assessment

A successful submission should demonstrate:

- Unauthenticated baseline testing.
- Approved training login.
- Session cookie handling.
- Authenticated resource enumeration.
- Comparison of authentication states.
- Cookie attribute inspection.
- Logout verification.
- Secure cleanup of temporary session files.

## Task F — Multi-Mode Correlation

A successful submission should demonstrate:

- Organized output from different Gobuster modes.
- Consolidated inventory.
- Cross-mode comparisons.
- False-positive identification.
- Manual verification.
- Confidence classification.

## Task G — Final Assessment Report

A successful report should contain:

1. Executive summary.
2. Scope and rules of engagement.
3. Environment details.
4. Methodology.
5. Results from each assessment phase.
6. Evidence.
7. Confirmed findings.
8. Unverified candidates.
9. False-positive analysis.
10. Limitations.
11. Recommendations.
12. Conclusion.

---

# Final Score Sheet

| Section | Questions | Maximum Points |
|---|---:|---:|
| Web Application Assessment | 1–5 | 20 |
| API Endpoint Discovery | 6–10 | 20 |
| Internal Web Applications | 11–15 | 20 |
| Authentication Assessment | 16–20 | 20 |
| Multi-Mode Assessment | 21–25 | 20 |
| **Total** | **25** | **100** |

## Performance Levels

| Score | Assessment |
|---|---|
| 90–100 | Excellent |
| 80–89 | Very Good |
| 70–79 | Passed |
| 60–69 | Developing |
| 0–59 | Requires Additional Practice |

---

# Learning Outcome

After completing Labs 26–31 and this quiz, you should be able to:

- Plan an authorized web application assessment.
- Enumerate directories, files, and API endpoints.
- Understand internal web application discovery.
- Analyze authentication and session behavior.
- Compare authenticated and unauthenticated results.
- Use multiple Gobuster modes in a structured workflow.
- Correlate results from different discovery techniques.
- Identify and document false positives.
- Classify findings based on verification and evidence.
- Produce a professional technical assessment report.

## Independent Performance Requirement

Before considering Part 06 complete, you should be able to explain independently:

1. Why you selected each Gobuster mode.
2. What each command does.
3. What the output means.
4. Which findings you manually verified.
5. Which findings remain uncertain.
6. What limitations affected the assessment.
7. Why each reported security finding matters.

**Running commands without understanding their results is not sufficient.**

**End of Answer Key — Quiz 06**

