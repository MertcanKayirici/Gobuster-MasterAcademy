

# Gobuster Master Academy

# 05 — Practical Labs

# Lab 27 — API Endpoint Discovery

---

## Lab Information

**Lab Number:** 27  
**Category:** API Security Assessment  
**Difficulty:** Advanced  
**Estimated Duration:** 120–150 Minutes  
**Tool:** Gobuster  
**Mode:** Fuzz Mode  
**Lab Type:** Practical Assessment

---

# Table of Contents

1. Lab Objective
2. Understanding REST APIs
3. API Architecture and Endpoint Structure
4. API Discovery Methodology
5. Prepare the Lab Environment
6. Create API Wordlists
7. Discover API Endpoints with Gobuster
8. Discover API Versions
9. Parameter Discovery
10. HTTP Methods and Response Analysis
11. Authentication and Authorization Considerations
12. OpenAPI and Swagger Discovery
13. Analyze and Verify Findings
14. API Security Risks
15. Reporting and Documentation
16. Final Assessment Scenario
17. Knowledge Questions
18. Completion Criteria

---

# 1. Lab Objective

The objective of this lab is to discover and analyze API endpoints using Gobuster.

You will combine wordlist preparation, Fuzz Mode, HTTP response analysis, and manual verification to build an API endpoint inventory.

By the end of this lab, you should be able to:

- Explain REST API architecture.
- Understand API endpoints and resources.
- Identify common API naming conventions.
- Discover API paths using Gobuster.
- Identify API versioning patterns.
- Perform controlled parameter discovery.
- Analyze HTTP methods and status codes.
- Recognize common API documentation paths.
- Understand authentication and authorization requirements.
- Distinguish endpoint discovery from vulnerability verification.
- Prepare an API endpoint inventory.
- Document potential security weaknesses.

The goal is to understand how API discovery fits into a professional security assessment.

---

# 2. Understanding REST APIs

An API (Application Programming Interface) allows different software components to communicate.

A REST API commonly exposes resources through HTTP endpoints.

For example, an application might provide:

```text
GET    /api/users
GET    /api/users/1
POST   /api/users
PUT    /api/users/1
DELETE /api/users/1
```

Each endpoint represents an operation on a resource.

## 2.1 What Is an API Endpoint?

An endpoint is a specific location through which a client interacts with an API.

Example:

```text
https://api.example.com/api/v1/users
```

Breakdown:

| Component | Meaning |
|---|---|
| `https` | Protocol |
| `api.example.com` | Hostname |
| `/api` | API root |
| `/v1` | API version |
| `/users` | Resource |

An endpoint is not defined by its URL alone. The HTTP method, request parameters, authentication requirements, and expected response also matter.

## 2.2 Common API Resources

| Resource | Example Endpoint |
|---|---|
| Users | `/api/users` |
| Products | `/api/products` |
| Orders | `/api/orders` |
| Payments | `/api/payments` |
| Authentication | `/api/auth` |
| Reports | `/api/reports` |
| Notifications | `/api/notifications` |
| Settings | `/api/settings` |

These are naming examples, not guaranteed endpoint paths.

## 2.3 Common HTTP Methods

| Method | Typical Purpose |
|---|---|
| GET | Retrieve a resource |
| POST | Create a resource or perform an operation |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |
| OPTIONS | Discover communication options |

The actual behavior depends on the API implementation.

A discovered path does not tell you which methods are supported.

## 2.4 JSON Responses

REST APIs frequently exchange JSON data.

Example:

```json
{
  "id": 1,
  "username": "training-user",
  "role": "user"
}
```

A typical response might include:

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

When examining API responses, pay attention to:

- Status code.
- Content-Type.
- Response body.
- Response headers.
- Authentication requirements.
- Error messages.

---

# 3. API Architecture and Endpoint Structure

Understanding endpoint structure helps you create better wordlists.

## 3.1 Common API URL Patterns

Consider these examples:

```text
/api/v1/users
/api/v1/products
/api/v1/orders
/api/v2/users
/api/v2/products
/api/auth/login
/api/auth/register
/api/reports
```

Common structural elements include:

- API prefixes.
- Version identifiers.
- Resource names.
- Nested resources.
- Authentication routes.
- Administrative routes.

## 3.2 Nested Resources

Some APIs organize resources hierarchically.

For example:

```text
/api/v1/users/1/orders
/api/v1/users/1/profile
/api/v1/products/10/reviews
```

This can reveal relationships between application resources.

However, identifying a nested endpoint does not establish that the caller can access every object represented by its identifiers.

## 3.3 API Versioning

API versioning allows developers to maintain multiple API interfaces.

Common patterns include:

```text
/api/v1/users
/api/v2/users
```

Versioning can also appear in headers or other parts of the request.

During assessment, record the versions you discover and determine whether they are still intended to be available.

Do not assume that an older API version is automatically vulnerable.

---

# 4. API Discovery Methodology

API endpoint discovery should be systematic.

## 4.1 Assessment Workflow

```text
Define Authorized Scope
          |
          v
Identify API Host
          |
          v
Identify API Root
          |
          v
Prepare Endpoint Wordlists
          |
          v
Discover Candidate Paths
          |
          v
Identify API Versions
          |
          v
Analyze Parameters
          |
          v
Inspect HTTP Methods
          |
          v
Verify Authentication Requirements
          |
          v
Build API Inventory
          |
          v
Prepare Assessment Report
```

## 4.2 Discovery Sources

API endpoints can be identified through:

| Source | Useful Information |
|---|---|
| Application documentation | Intended API routes |
| OpenAPI documents | Endpoint and schema definitions |
| Swagger UI | Interactive API documentation |
| Frontend JavaScript | API URLs used by the application |
| Mobile application configuration | API base URLs |
| Gobuster enumeration | Candidate endpoint paths |
| Application logs | Previously accessed routes, when authorized |

Gobuster is one part of this process. It does not replace API documentation analysis or manual verification.

## 4.3 Assessment Rules

- Test only authorized API hosts.
- Use controlled request rates.
- Avoid destructive HTTP methods.
- Do not modify production data.
- Do not attempt to access unrelated user records.
- Redact credentials and sensitive response data.
- Record unverified observations separately from confirmed findings.

---

# 5. Prepare the Lab Environment

This lab uses a local API training application.

You can run it on your own machine using Python and Flask.

## 5.1 Create the Directory Structure

Run:

```bash
mkdir -p ~/Gobuster-Lab/Targets/api-lab
mkdir -p ~/Gobuster-Lab/Wordlists/api
mkdir -p ~/Gobuster-Lab/Results/api
mkdir -p ~/Gobuster-Lab/Reports/api
```

Move into the target directory:

```bash
cd ~/Gobuster-Lab/Targets/api-lab
```

## 5.2 Install Flask

Create a virtual environment:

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

## 5.3 Create the Training API

Create:

```text
app.py
```

Add the following code:

```python
from flask import Flask, jsonify, request

app = Flask(__name__)

users = [
    {"id": 1, "username": "alice"},
    {"id": 2, "username": "bob"}
]

products = [
    {"id": 1, "name": "Keyboard"},
    {"id": 2, "name": "Mouse"}
]


@app.get("/")
def index():
    return jsonify({
        "application": "Gobuster API Training",
        "status": "running"
    })


@app.get("/api")
def api_root():
    return jsonify({
        "message": "Training API",
        "versions": ["v1", "v2"]
    })


@app.get("/api/v1")
def api_v1():
    return jsonify({
        "version": "v1",
        "resources": ["users", "products", "health"]
    })


@app.get("/api/v2")
def api_v2():
    return jsonify({
        "version": "v2",
        "resources": ["users", "products"]
    })


@app.get("/api/v1/users")
def get_users():
    return jsonify(users)


@app.get("/api/v1/users/<int:user_id>")
def get_user(user_id):
    user = next(
        (item for item in users if item["id"] == user_id),
        None
    )

    if user is None:
        return jsonify({"error": "User not found"}), 404

    return jsonify(user)


@app.get("/api/v1/products")
def get_products():
    return jsonify(products)


@app.get("/api/v1/health")
def health():
    return jsonify({"status": "healthy"})


@app.get("/api/v2/users")
def get_users_v2():
    return jsonify({
        "version": "v2",
        "data": users
    })


@app.get("/api/v2/products")
def get_products_v2():
    return jsonify({
        "version": "v2",
        "data": products
    })


@app.get("/api/search")
def search():
    query = request.args.get("q", "")

    return jsonify({
        "query": query,
        "results": []
    })


@app.get("/health")
def global_health():
    return jsonify({"status": "healthy"})


if __name__ == "__main__":
    app.run(
        host="127.0.0.1",
        port=5000,
        debug=False
    )
```

This application contains harmless, fictional training data.

It does not implement production authentication or authorization. Do not use it to draw conclusions about the security of a real authenticated API.

## 5.4 Start the API

Run:

```bash
python app.py
```

The API should be available at:

```text
http://127.0.0.1:5000
```

Keep the terminal open.

## 5.5 Verify the API

Open another terminal.

Test the root endpoint:

```bash
curl -i http://127.0.0.1:5000/
```

Test the API root:

```bash
curl -i http://127.0.0.1:5000/api
```

Test the user endpoint:

```bash
curl -i http://127.0.0.1:5000/api/v1/users
```

Test the product endpoint:

```bash
curl -i http://127.0.0.1:5000/api/v1/products
```

Inspect a JSON response:

```bash
curl -s http://127.0.0.1:5000/api/v1/users
```

If `jq` is installed:

```bash
curl -s http://127.0.0.1:5000/api/v1/users | jq
```

## 5.6 Verify Gobuster

Run:

```bash
gobuster version
```

Inspect Fuzz Mode:

```bash
gobuster fuzz --help
```

Check the available options before continuing.

---

# 6. Create API Wordlists

A targeted wordlist is often more useful than an enormous generic list.

## 6.1 Basic API Endpoint Wordlist

Create:

```text
api-basic.txt
```

Add:

```text
api
api/v1
api/v2
users
products
orders
auth
login
register
profile
settings
reports
health
status
search
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/api/api-basic.txt
```

## 6.2 API Resource Wordlist

Create:

```text
api-resources.txt
```

Add:

```text
users
products
orders
customers
accounts
payments
transactions
categories
reviews
notifications
reports
settings
roles
permissions
sessions
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/api/api-resources.txt
```

## 6.3 API Version Wordlist

Create:

```text
api-versions.txt
```

Add:

```text
v1
v2
v3
v4
v5
beta
alpha
latest
legacy
internal
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/api/api-versions.txt
```

## 6.4 API Documentation Wordlist

Create:

```text
api-docs.txt
```

Add:

```text
swagger
swagger-ui
swagger-ui.html
swagger.json
openapi.json
openapi.yaml
api-docs
docs
documentation
redoc
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/api/api-docs.txt
```

## 6.5 API Parameter Wordlist

Create:

```text
api-parameters.txt
```

Add:

```text
id
userId
productId
page
limit
offset
sort
order
filter
search
q
query
category
status
version
```

Save it to:

```text
~/Gobuster-Lab/Wordlists/api/api-parameters.txt
```

## 6.6 Inspect the Wordlists

Count entries:

```bash
wc -l ~/Gobuster-Lab/Wordlists/api/*.txt
```

Inspect the basic list:

```bash
cat ~/Gobuster-Lab/Wordlists/api/api-basic.txt
```

Inspect the documentation list:

```bash
cat ~/Gobuster-Lab/Wordlists/api/api-docs.txt
```

## 6.7 Wordlist Strategy

Consider the application's purpose when preparing candidates.

For an e-commerce API, useful resource names may include:

```text
products
orders
cart
checkout
payments
reviews
```

For a user management API:

```text
users
accounts
profiles
roles
permissions
sessions
```

Wordlists should be based on the application context and authorized information.

---

# 7. Discover API Endpoints with Gobuster

Now we can begin the practical enumeration.

Gobuster Fuzz Mode replaces the `FUZZ` keyword with candidate values from a wordlist.

Official Gobuster documentation:

https://github.com/OJ/gobuster

## 7.1 Basic Fuzz Syntax

```bash
gobuster fuzz -u URL -w WORDLIST
```

Example:

```bash
gobuster fuzz \
  -u http://127.0.0.1:5000/api/FUZZ \
  -w ~/Gobuster-Lab/Wordlists/api/api-resources.txt
```

This tests candidate resource paths under `/api`.

For example:

```text
/api/users
/api/products
/api/orders
/api/customers
```

The actual output depends on the target's responses.

## 7.2 Enumerate API Version Paths

Run:

```bash
gobuster fuzz \
  -u http://127.0.0.1:5000/api/FUZZ \
  -w ~/Gobuster-Lab/Wordlists/api/api-versions.txt
```

Review the output.

Compare the results with the known training API structure.

## 7.3 Enumerate Resources Under API v1

Run:

```bash
gobuster fuzz \
  -u http://127.0.0.1:5000/api/v1/FUZZ \
  -w ~/Gobuster-Lab/Wordlists/api/api-resources.txt
```

The training API includes these resources:

```text
users
products
health
```

Your wordlist also contains candidates that are not implemented.

Compare the discovered paths with the source code.

## 7.4 Enumerate Resources Under API v2

Run:

```bash
gobuster fuzz \
  -u http://127.0.0.1:5000/api/v2/FUZZ \
  -w ~/Gobuster-Lab/Wordlists/api/api-resources.txt
```

Compare the results with v1.

Questions:

1. Which resources appear in both versions?
2. Which resources appear in only one version?
3. What could cause an older version to remain available?
4. Why should older API versions be included in an inventory?

## 7.5 Save Enumeration Results

Run:

```bash
gobuster fuzz \
  -u http://127.0.0.1:5000/api/v1/FUZZ \
  -w ~/Gobuster-Lab/Wordlists/api/api-resources.txt \
  -o ~/Gobuster-Lab/Results/api/api-v1-results.txt
```

Inspect:

```bash
cat ~/Gobuster-Lab/Results/api/api-v1-results.txt
```

Repeat for v2:

```bash
gobuster fuzz \
  -u http://127.0.0.1:5000/api/v2/FUZZ \
  -w ~/Gobuster-Lab/Wordlists/api/api-resources.txt \
  -o ~/Gobuster-Lab/Results/api/api-v2-results.txt
```

## 7.6 Analyze the Results

For every interesting result, record:

- Candidate path.
- HTTP status.
- Response length.
- Content type.
- Response body.
- Whether the endpoint is documented.
- Whether the result was manually verified.

Do not assume that every response represents a valid API endpoint.

Some applications return generic responses for unknown paths.

---

# 8. Discover API Versions

API version discovery is an important part of endpoint inventory.

## 8.1 Common Version Patterns

Examples:

```text
/api/v1/
/api/v2/
/api/v3/
```

Other applications may use:

```text
/api/2024/
/api/2025/
/api/beta/
/api/legacy/
```

Versioning conventions vary by application.

## 8.2 Version Enumeration

Run:

```bash
gobuster fuzz \
  -u http://127.0.0.1:5000/api/FUZZ/users \
  -w ~/Gobuster-Lab/Wordlists/api/api-versions.txt
```

This tests candidate version segments.

## 8.3 Compare API Versions

Use curl to inspect the known training endpoints:

```bash
curl -i http://127.0.0.1:5000/api/v1/users
```

```bash
curl -i http://127.0.0.1:5000/api/v2/users
```

Compare:

- Status code.
- Response structure.
- JSON properties.
- Content type.
- Behavior.

The training application intentionally uses different response structures to make version comparison easier.

## 8.4 Version Assessment Notes

Document:

| Version | Endpoint | Status | Observations |
|---|---|---|---|
| v1 | `/api/v1/users` | Record result | Original response |
| v2 | `/api/v2/users` | Record result | Versioned response |
| v3 | `/api/v3/users` | Record result | Verify availability |

Do not classify an old API version as vulnerable without identifying an actual security weakness.

---

# 9. Parameter Discovery

API endpoints frequently accept query parameters.

For example:

```text
/api/search?q=keyboard
```

The parameter is `q`.

Other possible parameters include:

```text
page
limit
sort
filter
category
status
```

## 9.1 Understand Query Parameters

Example URL:

```text
http://127.0.0.1:5000/api/search?q=keyboard
```

Breakdown:

| Component | Meaning |
|---|---|
| `/api/search` | Endpoint |
| `?` | Begins query string |
| `q` | Parameter name |
| `keyboard` | Parameter value |

## 9.2 Parameter Name Fuzzing

Gobuster can replace `FUZZ` inside a query string.

Run:

```bash
gobuster fuzz \
  -u 'http://127.0.0.1:5000/api/search?FUZZ=training' \
  -w ~/Gobuster-Lab/Wordlists/api/api-parameters.txt
```

This tests candidate parameter names.

For example:

```text
/api/search?id=training
/api/search?page=training
/api/search?q=training
```

The local application reads the `q` parameter.

## 9.3 Parameter Value Fuzzing

You can also replace a parameter value.

Example:

```bash
gobuster fuzz \
  -u 'http://127.0.0.1:5000/api/search?q=FUZZ' \
  -w ~/Gobuster-Lab/Wordlists/api/api-resources.txt
```

This tests candidate values for the `q` parameter.

## 9.4 Compare Parameter Responses

Use curl:

```bash
curl -i 'http://127.0.0.1:5000/api/search?q=keyboard'
```

Try another value:

```bash
curl -i 'http://127.0.0.1:5000/api/search?q=mouse'
```

Compare the responses.

The training endpoint echoes the supplied query and returns an empty result list.

This demonstrates request behavior, not a vulnerability.

## 9.5 Parameter Discovery Limitations

Finding a parameter name does not prove:

- The parameter is used internally.
- The parameter accepts every value.
- The parameter affects authorization.
- The parameter can be exploited.
- The parameter exposes sensitive information.

Further verification is necessary.

---

# 10. HTTP Methods and Response Analysis

HTTP methods are important when assessing API behavior.

## 10.1 Inspect Supported Methods

Use an OPTIONS request against the local training endpoint:

```bash
curl -i -X OPTIONS \
  http://127.0.0.1:5000/api/v1/users
```

The response may include an `Allow` header.

Example:

```http
Allow: GET, HEAD, OPTIONS
```

The exact output depends on the server implementation.

## 10.2 Test a Safe GET Request

```bash
curl -i \
  http://127.0.0.1:5000/api/v1/users
```

This retrieves the training user list.

## 10.3 Inspect an Unsupported Method

For the read-only training endpoint, try:

```bash
curl -i -X PUT \
  http://127.0.0.1:5000/api/v1/users
```

The server should reject unsupported operations.

Do not use POST, PUT, PATCH, or DELETE against production resources unless the assessment explicitly authorizes the exact operation and its effects.

## 10.4 Common API Response Codes

| Status | Meaning | Assessment Consideration |
|---|---|---|
| 200 | OK | Request succeeded |
| 201 | Created | Resource created |
| 204 | No Content | Successful request without body |
| 400 | Bad Request | Invalid request |
| 401 | Unauthorized | Authentication missing or invalid |
| 403 | Forbidden | Access denied |
| 404 | Not Found | Resource unavailable or hidden |
| 405 | Method Not Allowed | Method unsupported |
| 415 | Unsupported Media Type | Request content type unsupported |
| 429 | Too Many Requests | Rate limiting |
| 500 | Internal Server Error | Server-side failure |

An API may use different response behavior depending on its security and routing design.

## 10.5 Compare Response Headers

Run:

```bash
curl -I http://127.0.0.1:5000/api/v1/users
```

Inspect:

- Content-Type.
- Server.
- Cache-Control.
- Allow.
- Security-related headers, if present.

Do not assume that a missing header alone establishes a vulnerability. Evaluate it against the application's requirements.

---

# 11. Authentication and Authorization Considerations

API discovery and API access control are separate assessment activities.

## 11.1 Authentication

Authentication answers:

**Who are you?**

Common API authentication mechanisms include:

- Bearer tokens.
- JWT.
- API keys.
- Session cookies.
- OAuth 2.0 access tokens.

Example request header:

```http
Authorization: Bearer TRAINING_TOKEN
```

Never place real tokens in a public report or GitHub repository.

## 11.2 Authorization

Authorization answers:

**What are you allowed to do?**

An authenticated user may still be forbidden from accessing a particular resource.

For example:

```text
GET /api/users/1
GET /api/users/2
```

The API must verify whether the caller is authorized to access the requested user record.

## 11.3 Important API Security Risks

OWASP API Security Top 10:2023 includes risks such as:

- Broken Object Level Authorization.
- Broken Authentication.
- Broken Object Property Level Authorization.
- Unrestricted Resource Consumption.
- Broken Function Level Authorization.
- Unrestricted Access to Sensitive Business Flows.
- Server-Side Request Forgery.
- Security Misconfiguration.
- Improper Inventory Management.
- Unsafe Consumption of APIs.

Reference:

https://owasp.org/API-Security/

These risks are useful assessment categories, but Gobuster endpoint discovery alone cannot establish that any of them is present. <Cite refs={["turn739965search2","turn739965search3"]}/>

## 11.4 Authentication Assessment Notes

When reviewing an API, record:

- Whether authentication is required.
- Which authentication mechanism is used.
- Whether authorization is checked per endpoint.
- Whether access differs between user roles.
- Whether error responses reveal unnecessary details.
- Whether sensitive credentials appear in URLs.

Do not attempt to bypass access controls on systems outside your authorized scope.

---

# 12. OpenAPI and Swagger Discovery

Many APIs publish documentation using OpenAPI and Swagger.

These documents can provide a structured view of the API.

## 12.1 Common Documentation Paths

Examples:

```text
/swagger
/swagger-ui
/swagger-ui.html
/swagger.json
/openapi.json
/openapi.yaml
/api-docs
/docs
/redoc
```

Not every API exposes these paths.

## 12.2 Enumerate Documentation Paths

Run:

```bash
gobuster fuzz \
  -u http://127.0.0.1:5000/FUZZ \
  -w ~/Gobuster-Lab/Wordlists/api/api-docs.txt
```

Review the responses.

## 12.3 Manually Verify a Candidate

Try:

```bash
curl -i http://127.0.0.1:5000/openapi.json
```

The training application does not implement an OpenAPI document.

This request is included to demonstrate how to verify a candidate path.

If you discover documentation in another authorized application, inspect:

- API paths.
- HTTP methods.
- Request parameters.
- Request body schemas.
- Response schemas.
- Authentication requirements.
- Deprecated endpoints.

## 12.4 Why API Documentation Matters

An OpenAPI document can provide a useful API inventory.

It may reveal:

- Undocumented assumptions.
- Deprecated API versions.
- Administrative operations.
- Authentication schemes.
- Resource relationships.
- Sensitive business workflows.

Documentation should be reviewed against the actual deployed API.

An OpenAPI specification does not prove that every documented endpoint is available or implemented correctly.

---

# 13. Analyze and Verify Findings

After enumeration, build a verified API inventory.

## 13.1 Verification Workflow

```text
Gobuster Candidate
        |
        v
Send Manual HTTP Request
        |
        v
Inspect Status and Headers
        |
        v
Inspect JSON Response
        |
        v
Compare Expected Behavior
        |
        v
Review Authentication Requirements
        |
        v
Record Verified Endpoint
```

## 13.2 Manual Verification Examples

Verify API v1:

```bash
curl -i http://127.0.0.1:5000/api/v1
```

Verify users:

```bash
curl -i http://127.0.0.1:5000/api/v1/users
```

Verify an individual training user:

```bash
curl -i http://127.0.0.1:5000/api/v1/users/1
```

Verify products:

```bash
curl -i http://127.0.0.1:5000/api/v1/products
```

Verify health:

```bash
curl -i http://127.0.0.1:5000/api/v1/health
```

Compare the response bodies and status codes.

## 13.3 Create an Endpoint Inventory

Create:

```text
api-endpoint-inventory.md
```

Use:

```markdown
# API Endpoint Inventory

## Application

- Name:
- Base URL:
- Assessment Date:
- Authorization Reference:

## Discovered Endpoints

| Method | Endpoint | Status | Authentication | Verification |
|---|---|---|---|---|
| GET | /api/v1/users | | | |
| GET | /api/v1/products | | | |
| GET | /api/v1/health | | | |
| GET | /api/v2/users | | | |

## API Versions

- Version 1:
- Version 2:
- Other Versions:

## Documentation

- Swagger:
- OpenAPI:
- Other Documentation:

## Parameters

- Endpoint:
- Parameter:
- Observed Behavior:

## Notes

Record false positives, limitations, and unverified observations.
```

## 13.4 Discovery vs Verification

Use these terms consistently:

| Term | Meaning |
|---|---|
| Candidate | A path tested during enumeration |
| Discovered | A response suggests the path may exist |
| Verified | Manual testing confirms the endpoint behavior |
| Authorized | The assessment scope permits the test |
| Vulnerable | Evidence demonstrates a security weakness |

These terms should not be used interchangeably.

---

# 14. API Security Risks

Endpoint discovery can help identify areas requiring additional assessment.

## 14.1 Improper API Inventory Management

An organization may operate:

- Old API versions.
- Deprecated endpoints.
- Unmaintained services.
- Undocumented internal APIs.
- Multiple API hosts.

An incomplete inventory can make security management difficult.

## 14.2 Excessive Information Disclosure

API responses may expose unnecessary information.

Examples include:

- Internal identifiers.
- Debug details.
- Stack traces.
- Sensitive user properties.
- Infrastructure metadata.

## 14.3 Broken Object Level Authorization

An API may use object identifiers in routes.

Example:

```text
/api/users/1
/api/users/2
```

A secure API must check whether the caller is allowed to access the specific object.

Simply discovering an identifier-based endpoint does not establish an authorization weakness.

## 14.4 Excessive Resource Consumption

APIs may be affected by unrestricted resource consumption.

Relevant controls include:

- Rate limiting.
- Request size limits.
- Pagination limits.
- Resource quotas.
- Request validation.

Do not perform load or denial-of-service tests in this lab.

## 14.5 Security Misconfiguration

Examples include:

- Unnecessary debug endpoints.
- Exposed API documentation containing sensitive operational details.
- Insecure transport.
- Excessively permissive CORS configuration.
- Verbose error responses.

Evaluate each observation in the context of the application's design.

---

# 15. Reporting and Documentation

A professional API assessment report should explain the discovered API surface and its verification status.

## 15.1 Create the Report

Create:

```text
api-endpoint-assessment-report.md
```

Use:

```markdown
# API Endpoint Discovery Assessment Report

## 1. Executive Summary

Summarize the assessment objective, scope, and outcome.

## 2. Assessment Information

- Date:
- Assessor:
- Target:
- Gobuster Version:
- Authorization Reference:

## 3. Scope

- Approved API Hosts:
- API Base Paths:
- Allowed Methods:
- Excluded Operations:

## 4. Methodology

- API Resource Discovery:
- Version Discovery:
- Parameter Discovery:
- Documentation Discovery:
- Manual Verification:

## 5. API Inventory

### API Version 1

- Base Path:
- Discovered Endpoints:
- Supported Methods:
- Authentication:

### API Version 2

- Base Path:
- Discovered Endpoints:
- Supported Methods:
- Authentication:

## 6. Findings

### Finding 01

- Title:
- Affected Endpoint:
- Severity:
- Description:
- Evidence:
- Verification:
- Impact:
- Recommendation:

## 7. Informational Observations

Record observations without confirmed security impact.

## 8. Limitations

Document untested endpoints, unavailable documentation,
and access restrictions.

## 9. Recommendations

- Maintain an accurate API inventory.
- Remove obsolete endpoints.
- Enforce endpoint-level authorization.
- Validate JWT claims and authentication tokens.
- Restrict management endpoints.
- Apply appropriate rate limits.
- Avoid unnecessary information disclosure.

## 10. Conclusion

Summarize confirmed findings and remaining uncertainties.

## 11. References

- Gobuster Documentation:
- OWASP API Security:
- OWASP REST Security Cheat Sheet:
```

## 15.2 Evidence Guidelines

For each verified endpoint, record:

- HTTP method.
- Full path.
- Status code.
- Content type.
- Relevant response information.
- Authentication requirements.
- Verification date.

Redact:

- API keys.
- Access tokens.
- Passwords.
- Personal information.
- Confidential response data.

## 15.3 Recommended References

**Gobuster**

https://github.com/OJ/gobuster

**OWASP API Security Project**

https://owasp.org/API-Security/

**OWASP REST Security Cheat Sheet**

https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html

The OWASP REST guidance covers HTTPS, endpoint-level access control, JWT validation, API keys, HTTP methods, error handling, and other REST security considerations. <Cite refs={["turn739965search0","turn739965search2"]}/>

---

# 16. Final Assessment Scenario

You are conducting an authorized API discovery assessment for a fictional company called `Training Portal`.

The application provides multiple API versions.

Your task is to discover the API surface, verify candidate endpoints, and prepare an inventory.

## Phase 1 — Preparation

1. Create the lab directory structure.
2. Start the local Flask application.
3. Verify the API root.
4. Record the Gobuster version.
5. Inspect Fuzz Mode help output.

## Phase 2 — Wordlist Preparation

1. Create the basic API wordlist.
2. Create the resource wordlist.
3. Create the version wordlist.
4. Create the documentation wordlist.
5. Create the parameter wordlist.
6. Count and inspect the entries.

## Phase 3 — Endpoint Discovery

1. Enumerate paths under `/api`.
2. Discover API v1 resources.
3. Discover API v2 resources.
4. Save the results.
5. Compare the discovered paths with the training application's implementation.

## Phase 4 — Version Assessment

1. Test version candidates.
2. Verify v1 manually.
3. Verify v2 manually.
4. Compare response structures.
5. Document differences.

## Phase 5 — Parameter Discovery

1. Fuzz parameter names on the search endpoint.
2. Fuzz parameter values.
3. Compare the response bodies.
4. Record the observed parameter behavior.
5. Explain why a discovered parameter is not automatically a vulnerability.

## Phase 6 — Documentation Discovery

1. Enumerate common Swagger paths.
2. Enumerate OpenAPI candidates.
3. Verify interesting results.
4. Document whether API documentation is available.

## Phase 7 — HTTP Analysis

1. Inspect response headers.
2. Inspect content types.
3. Review HTTP status codes.
4. Test OPTIONS on the local API.
5. Identify unsupported methods without modifying data.

## Phase 8 — Final Documentation

Prepare:

- Assessment scope.
- API wordlists.
- Gobuster results.
- Version comparison.
- Parameter observations.
- Documentation observations.
- Endpoint inventory.
- Final assessment report.

## Expected Deliverables

```text
API-Endpoint-Assessment/
|
+-- Scope/
|     +-- api-assessment-scope.md
|
+-- Wordlists/
|     +-- api-basic.txt
|     +-- api-resources.txt
|     +-- api-versions.txt
|     +-- api-docs.txt
|     +-- api-parameters.txt
|
+-- Results/
|     +-- api-v1-results.txt
|     +-- api-v2-results.txt
|     +-- api-version-results.txt
|     +-- api-parameter-results.txt
|
+-- Evidence/
|     +-- manual-verification.md
|     +-- response-analysis.md
|
+-- Inventory/
|     +-- api-endpoint-inventory.md
|
+-- Reports/
      +-- api-endpoint-assessment-report.md
```

Your report must distinguish between:

- Discovered candidates.
- Manually verified endpoints.
- Unverified observations.
- Confirmed security findings.

Do not invent findings if the assessment does not identify a vulnerability.

---

# 17. Knowledge Questions

Answer these questions independently.

1. What is an API?
2. What is a REST API?
3. What is an API endpoint?
4. What is the difference between an API resource and an endpoint?
5. What is API versioning?
6. Why might an application maintain multiple API versions?
7. What does Gobuster Fuzz Mode do?
8. What does the `FUZZ` keyword represent?
9. How can Gobuster discover API resource paths?
10. How can you test API version candidates?
11. What is the difference between parameter name fuzzing and parameter value fuzzing?
12. What is OpenAPI?
13. What is Swagger UI?
14. Why is API documentation useful during an assessment?
15. What does the HTTP OPTIONS method help you inspect?
16. What is the difference between authentication and authorization?
17. What is Broken Object Level Authorization?
18. Why is endpoint discovery not proof of a vulnerability?
19. Why should API responses be manually verified?
20. What information should an API endpoint inventory contain?
21. Why should deprecated API versions be reviewed?
22. What is the purpose of rate limiting?
23. Why should sensitive tokens never be placed in URL query strings?
24. Why is a complete API inventory important?

---

# 18. Completion Criteria

- [ ] REST API architecture understood.
- [ ] API endpoint structure understood.
- [ ] HTTP methods reviewed.
- [ ] Local Flask training API created.
- [ ] Local API verified with curl.
- [ ] Gobuster Fuzz Mode reviewed.
- [ ] Basic API wordlist created.
- [ ] API resource wordlist created.
- [ ] API version wordlist created.
- [ ] API documentation wordlist created.
- [ ] API parameter wordlist created.
- [ ] API v1 enumeration completed.
- [ ] API v2 enumeration completed.
- [ ] Version differences documented.
- [ ] Parameter name fuzzing completed.
- [ ] Parameter value fuzzing completed.
- [ ] HTTP response analysis completed.
- [ ] API documentation candidates reviewed.
- [ ] Endpoints manually verified.
- [ ] API endpoint inventory created.
- [ ] Security observations documented.
- [ ] Final assessment report completed.
- [ ] Knowledge questions answered.

---

# Part 06 — Real World

<em>Lab 27 — API Endpoint Discovery Completed</em>

You have completed an API endpoint discovery assessment using Gobuster.

The skills covered include:

| Skill | Objective |
|---|---|
| API Discovery | Identify candidate API paths |
| Version Discovery | Identify API versions |
| Resource Enumeration | Discover resource names |
| Parameter Fuzzing | Identify parameter candidates |
| HTTP Analysis | Understand endpoint behavior |
| Documentation Discovery | Identify Swagger and OpenAPI resources |
| Verification | Confirm endpoint behavior |
| Reporting | Build an API inventory |

The next laboratory focuses on internal web applications and how their discovery differs from public-facing web application assessments.

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  <em>06 — Real World</em><br><br>
  Discover • Enumerate • Verify • Document
</p>

