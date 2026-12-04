# Gobuster Master Academy

# Course 11

# HTTP Fundamentals

---

## Course Information

**Course Number:** 11

**Difficulty:** Beginner

**Estimated Reading Time:** 25–30 minutes

**Prerequisites:** Introduction to Gobuster, Command Syntax, Debugging and Verbose Output

**Tool:** Gobuster

**Category:** HTTP Protocol and Web Fundamentals

---

# Table of Contents

1. Introduction to HTTP
2. How HTTP Works
3. HTTP Request Structure
4. HTTP Response Structure
5. HTTP Methods
6. HTTP Versions
7. HTTP and HTTPS
8. Stateless Communication
9. URLs and Web Resources
10. HTTP in Gobuster
11. Practical HTTP Analysis
12. Common Misconceptions
13. Practical Exercises
14. Summary
15. Final Key Takeaways
16. What's Next?

---

# 1. Introduction to HTTP

HTTP stands for **Hypertext Transfer Protocol**.

It is an application-layer protocol that defines how clients and servers communicate over a network.

HTTP is fundamental to web applications, APIs, websites, and web enumeration tools such as Gobuster.

Whenever you open a website, your browser communicates with a web server using HTTP or HTTPS.

For example:

```text
Browser → HTTP Request → Web Server
Browser ← HTTP Response ← Web Server
```

The client sends a request, and the server returns a response.

## 1.1 What Is HTTP Used For?

HTTP supports communication involving:

- HTML documents.
- Images and multimedia.
- JavaScript and CSS files.
- API responses.
- Authentication information.
- Form submissions.
- Other web resources.

Gobuster uses HTTP communication in modes such as:

- Directory and file enumeration.
- Virtual host enumeration.
- DNS enumeration through DNS queries rather than HTTP.
- Other HTTP-based discovery operations.

Understanding HTTP is especially important when working with Gobuster's web enumeration modes.

## 1.2 HTTP Is an Application-Layer Protocol

Network communication is commonly described using layers.

A simplified view:

```text
Application Layer     HTTP / HTTPS
Transport Layer       TCP
Internet Layer        IP
Network Access        Ethernet / Wi-Fi
```

Each layer has a different responsibility.

| Layer | Responsibility |
|---|---|
| Application | Defines web communication |
| Transport | Provides transport between endpoints |
| Internet | Handles IP addressing and routing |
| Network Access | Transfers data across the local network |

HTTP itself does not perform IP routing or establish TCP connections.

These responsibilities belong to lower networking layers.

---

# 2. How HTTP Works

HTTP follows a client-server communication model.

## 2.1 The Client

A client initiates a request.

Examples include:

- Web browsers.
- Mobile applications.
- API clients.
- Command-line tools.
- Gobuster.

## 2.2 The Server

A server receives requests and returns responses.

Examples include applications running with:

- Apache HTTP Server.
- Nginx.
- Microsoft IIS.
- ASP.NET Core.
- Node.js web servers.

## 2.3 The Request-Response Cycle

A typical HTTP communication follows this sequence:

```text
1. Client identifies the target.
             |
             v
2. Connection is established.
             |
             v
3. Client sends an HTTP request.
             |
             v
4. Server processes the request.
             |
             v
5. Server generates an HTTP response.
             |
             v
6. Client processes the response.
```

For example, when requesting:

```text
http://example.test/
```

The browser might send:

```http
GET / HTTP/1.1
Host: example.test
Accept: text/html
User-Agent: Mozilla/5.0
```

The server might respond:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 125

<html>
<body>
<h1>Welcome</h1>
</body>
</html>
```

The browser receives the response and processes the HTML document.

## 2.4 HTTP Is Not the Same as a Web Browser

HTTP is a communication protocol.

A browser is an application that uses HTTP to retrieve and display web resources.

Gobuster also communicates using HTTP, but its purpose is different: it automates requests to discover resources.

---

# 3. HTTP Request Structure

An HTTP request communicates what the client wants from the server.

An HTTP/1.1 request can be represented using the following structure:

```http
GET /admin HTTP/1.1
Host: example.test
User-Agent: gobuster
Accept: */*

```

Let's examine its components.

## 3.1 Request Line

```http
GET /admin HTTP/1.1
```

The request line contains three components:

| Component | Example | Meaning |
|---|---|---|
| Method | GET | Requested operation |
| Request Target | /admin | Resource being requested |
| HTTP Version | HTTP/1.1 | Protocol version |

## 3.2 Request Headers

Headers provide additional information about a request.

Example:

```http
Host: example.test
User-Agent: gobuster
Accept: */*
```

Common request headers include:

| Header | Purpose |
|---|---|
| Host | Identifies the target host |
| User-Agent | Identifies the client software |
| Accept | Describes acceptable response media types |
| Authorization | Carries authentication credentials |
| Cookie | Sends stored cookies |
| Content-Type | Describes the request body format |
| Content-Length | Indicates the size of the request content |

Headers can influence how the server processes a request.

## 3.3 Request Body

Some HTTP requests contain a body.

For example:

```http
POST /login HTTP/1.1
Host: example.test
Content-Type: application/x-www-form-urlencoded
Content-Length: 29

username=admin&password=test
```

The body contains the submitted form data.

Not every HTTP request needs a body.

A typical GET request retrieves a resource and generally does not require request content.

## 3.4 Why Request Structure Matters for Gobuster

Gobuster generates HTTP requests for candidate paths.

For example, given a wordlist containing:

```text
admin
login
uploads
backup
```

Gobuster may request:

```text
GET /admin
GET /login
GET /uploads
GET /backup
```

Each request is processed by the target server.

The responses help Gobuster identify potentially interesting resources.

---

# 4. HTTP Response Structure

An HTTP response is the server's answer to a request.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 125
Server: nginx

<html>
<body>
<h1>Welcome</h1>
</body>
</html>
```

A response contains several components.

## 4.1 Status Line

```http
HTTP/1.1 200 OK
```

It contains:

- HTTP version.
- Status code.
- Optional reason phrase.

The status code indicates the result of the request.

## 4.2 Response Headers

Example:

```http
Content-Type: text/html
Content-Length: 125
Server: nginx
```

Common response headers include:

| Header | Purpose |
|---|---|
| Content-Type | Describes the response media type |
| Content-Length | Indicates the response content size |
| Server | May identify server software |
| Location | Identifies a redirection target |
| Set-Cookie | Requests that the client store a cookie |
| Cache-Control | Defines caching behavior |
| Content-Encoding | Describes content encoding |

Server headers are not always reliable indicators of the actual server software.

## 4.3 Response Body

The response body contains the returned content when present.

Examples:

- HTML documents.
- JSON data.
- Images.
- Error pages.
- File contents.

A response does not always contain a body.

For example, responses to HEAD requests do not include response content.

## 4.4 Why Responses Matter

Gobuster uses response information to evaluate enumeration results.

Depending on the mode and configuration, relevant information may include:

- HTTP status code.
- Response size.
- Response length.
- Response characteristics.

A status code alone does not always establish whether a resource is genuinely interesting.

Response analysis is therefore an important part of web enumeration.

---

# 5. HTTP Methods

HTTP methods define the intended operation of a request.

Different methods have different semantics.

## 5.1 GET

GET requests a representation of a resource.

Example:

```http
GET /index.html HTTP/1.1
Host: example.test
```

Common uses:

- Retrieving web pages.
- Reading API resources.
- Downloading files.

GET is the most familiar method in basic web browsing.

## 5.2 HEAD

HEAD requests information similar to GET but without transferring the response body.

Example:

```http
HEAD /admin HTTP/1.1
Host: example.test
```

It is useful when you need response headers without downloading the complete content.

## 5.3 POST

POST submits content for server-side processing.

Example:

```http
POST /login HTTP/1.1
Host: example.test
Content-Type: application/json

{"username":"admin","password":"test"}
```

Common uses:

- Form submissions.
- Authentication requests.
- Creating resources through APIs.

## 5.4 PUT

PUT requests that the target resource be created or replaced with the supplied representation, according to the method's semantics.

Example:

```http
PUT /api/users/10 HTTP/1.1
Host: example.test
Content-Type: application/json

{"username":"developer"}
```

## 5.5 DELETE

DELETE requests removal of the target resource.

Example:

```http
DELETE /api/users/10 HTTP/1.1
Host: example.test
```

## 5.6 OPTIONS

OPTIONS requests information about the communication options available for a target resource.

Example:

```http
OPTIONS / HTTP/1.1
Host: example.test
```

A server may return an `Allow` header describing supported methods.

## 5.7 PATCH

PATCH requests partial modification of a resource.

Example:

```http
PATCH /api/users/10 HTTP/1.1
Host: example.test
Content-Type: application/json

{"username":"new-name"}
```

## 5.8 Method Comparison

| Method | Primary Purpose |
|---|---|
| GET | Retrieve a resource |
| HEAD | Retrieve metadata without response content |
| POST | Process submitted content |
| PUT | Replace a resource representation |
| DELETE | Remove a resource |
| OPTIONS | Discover communication options |
| PATCH | Partially modify a resource |
| CONNECT | Establish a tunnel |
| TRACE | Perform a message loop-back test |

**Important:** HTTP methods have defined semantics, but a particular server may restrict or implement them differently.

For security testing, never send state-changing requests to systems without explicit authorization.

---

# 6. HTTP Versions

HTTP has evolved over time.

The main versions used today are HTTP/1.1, HTTP/2, and HTTP/3.

## 6.1 HTTP/1.0

HTTP/1.0 introduced a widely used version of HTTP communication.

Its original connection behavior generally used a separate TCP connection for each request-response exchange.

## 6.2 HTTP/1.1

HTTP/1.1 introduced improvements including persistent connections.

Example:

```http
GET / HTTP/1.1
Host: example.test
Connection: keep-alive
```

Multiple requests can reuse a connection when supported and appropriate.

## 6.3 HTTP/2

HTTP/2 introduced a binary framing layer.

Important features include:

- Multiplexing.
- Header compression.
- More efficient connection usage.
- Concurrent request and response streams.

HTTP/2 retains the core HTTP semantics while changing how messages are transported.

## 6.4 HTTP/3

HTTP/3 uses QUIC instead of TCP as its transport.

QUIC operates over UDP and provides secure, multiplexed communication.

## 6.5 Comparison

| Feature | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Message format | Text-based | Binary framing | Binary framing |
| Transport | TCP | TCP | QUIC over UDP |
| Multiplexing | Limited | Supported | Supported |
| Header compression | No built-in HPACK | HPACK | QPACK |
| TLS | Optional | Typically required in browsers | Integrated through QUIC |

The HTTP version affects transport and message framing, but the fundamental request-response model remains.

---

# 7. HTTP and HTTPS

HTTP and HTTPS use the same fundamental application-level semantics.

The main difference is transport security.

## 7.1 HTTP

Example:

```text
http://example.test
```

Traditional HTTP does not provide encryption by itself.

Network observers may be able to inspect transmitted content.

## 7.2 HTTPS

Example:

```text
https://example.test
```

HTTPS uses HTTP over a secure connection established with TLS.

TLS provides:

- Encryption.
- Integrity protection.
- Server authentication through certificate validation.

## 7.3 HTTP vs. HTTPS

| Feature | HTTP | HTTPS |
|---|---|---|
| Encryption | No built-in encryption | TLS encryption |
| Integrity protection | No built-in protection | Provided by TLS |
| Server authentication | No TLS certificate validation | TLS certificate validation |
| Default port | 80 | 443 |

These are conventional default ports; deployments can use other ports.

## 7.4 Why HTTPS Matters for Enumeration

When using Gobuster against an HTTPS target, TLS configuration can affect communication.

Possible problems include:

- Expired certificates.
- Self-signed certificates.
- Hostname mismatches.
- Untrusted certificate authorities.
- TLS handshake failures.

A TLS connection error is different from an HTTP status response.

For example:

```text
TLS certificate verification failed
```

is not the same as:

```http
HTTP/1.1 403 Forbidden
```

The first indicates a problem establishing or validating the secure connection. The second is an HTTP response from a server.

---

# 8. Stateless Communication

HTTP is fundamentally a stateless protocol.

This means that each request is independent at the protocol level.

The server does not automatically remember previous requests simply because the same client sent them.

## 8.1 Example

Consider these two requests:

```http
GET / HTTP/1.1
Host: example.test
```

```http
GET /profile HTTP/1.1
Host: example.test
```

At the HTTP protocol level, the second request does not automatically inherit application state from the first.

## 8.2 Sessions and Cookies

Web applications often need to maintain user sessions.

Cookies can help associate multiple requests with the same session.

Example response:

```http
HTTP/1.1 200 OK
Set-Cookie: sessionid=abc123; HttpOnly; Secure
```

The client may later send:

```http
GET /profile HTTP/1.1
Host: example.test
Cookie: sessionid=abc123
```

The application can use the cookie to identify the session.

## 8.3 Why This Matters for Gobuster

Some resources are only accessible to authenticated users.

Without the required authentication context, Gobuster may receive:

- `401 Unauthorized`.
- `403 Forbidden`.
- A redirect to a login page.
- An application-specific error page.

Authentication headers and cookies can therefore affect enumeration results.

Never expose real session cookies or credentials in public reports.

---

# 9. URLs and Web Resources

A URL identifies a resource and provides information about how to access it.

Consider:

```text
https://example.test:8443/admin/dashboard?id=10#settings
```

Its components are:

| Component | Value | Meaning |
|---|---|---|
| Scheme | https | Communication scheme |
| Host | example.test | Target hostname |
| Port | 8443 | Target port |
| Path | /admin/dashboard | Resource path |
| Query | id=10 | Additional parameters |
| Fragment | settings | Client-side fragment |

## 9.1 Scheme

The scheme specifies how the resource is accessed.

Common examples:

```text
http
https
```

## 9.2 Host

The host identifies the target server.

Examples:

```text
example.test
127.0.0.1
localhost
```

## 9.3 Port

The port identifies the network service endpoint.

Common defaults:

| Scheme | Default Port |
|---|---|
| HTTP | 80 |
| HTTPS | 443 |

## 9.4 Path

The path identifies a resource on the server.

Examples:

```text
/
/admin
/login
/uploads
/api/users
```

Gobuster's directory mode focuses on discovering paths and files.

## 9.5 Query Parameters

Query parameters provide additional information to an application.

Example:

```text
/search?q=gobuster&page=2
```

The query contains:

```text
q=gobuster
page=2
```

Query parameters are not the same as URL paths.

## 9.6 URL Fragments

A fragment begins with `#`.

Example:

```text
https://example.test/document#section2
```

Fragments are generally processed by the client and are not sent as part of the HTTP request target.

---

# 10. HTTP in Gobuster

Now let's connect HTTP fundamentals to Gobuster.

Gobuster is an enumeration tool that generates candidate requests and analyzes responses.

## 10.1 Directory Enumeration

Suppose your wordlist contains:

```text
admin
login
backup
uploads
```

You run:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt
```

Gobuster generates requests corresponding to candidate paths.

Conceptually:

```http
GET /admin HTTP/1.1
Host: 127.0.0.1:8080
```

```http
GET /login HTTP/1.1
Host: 127.0.0.1:8080
```

```http
GET /backup HTTP/1.1
Host: 127.0.0.1:8080
```

The server responds to each request.

Gobuster evaluates the responses according to the selected mode and configuration.

## 10.2 Understanding a Result

Example:

```text
/admin (Status: 301) [Size: 0]
```

This indicates that Gobuster received an HTTP response with status code `301` for the tested path.

It does not automatically mean that the final destination is accessible.

You should investigate the redirect and its `Location` header.

## 10.3 Understanding False Positives

Consider a web server that returns the same custom error page for every nonexistent path.

Requests to:

```text
/random-one
/random-two
/random-three
```

might all return:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1500
```

A `200 OK` response does not prove that the requested resource exists.

The application may be returning a fallback page.

This is why response analysis and filtering are important.

## 10.4 HTTP Knowledge Improves Enumeration

Understanding HTTP helps you interpret:

- Redirects.
- Authentication responses.
- Forbidden resources.
- Server errors.
- Custom error pages.
- Cookies.
- Headers.
- TLS problems.
- Response sizes.

Gobuster can identify candidate resources, but interpreting the results requires an understanding of web communication.

---

# 11. Practical HTTP Analysis

You can inspect HTTP behavior using common command-line tools.

## 11.1 Inspect Response Headers with curl

```bash
curl -I http://127.0.0.1:8080
```

The `-I` option sends a HEAD request and displays response headers.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Server: nginx
```

## 11.2 Display Request and Response Details

```bash
curl -v http://127.0.0.1:8080
```

The verbose option displays additional connection and HTTP communication details.

This is useful when investigating connection problems.

## 11.3 Send a GET Request

```bash
curl -X GET http://127.0.0.1:8080
```

## 11.4 Send a HEAD Request

```bash
curl -X HEAD http://127.0.0.1:8080
```

Alternatively:

```bash
curl -I http://127.0.0.1:8080
```

The second form is generally more convenient.

## 11.5 Inspect a Specific Path

```bash
curl -i http://127.0.0.1:8080/admin
```

The `-i` option includes response headers in the output.

These commands are useful for understanding how a web server responds before performing Gobuster enumeration.

---

# 12. Common Misconceptions

| Misconception | Correct Understanding |
|---|---|
| HTTP and HTTPS are completely different protocols | HTTPS uses HTTP over TLS |
| Every HTTP request has a body | Request bodies are optional |
| Every HTTP response has a body | Some responses have no content |
| `200 OK` always means a real resource exists | Applications can return fallback pages |
| `404` always means the server is unavailable | It indicates that the target resource was not found according to the server |
| HTTP remembers every previous request | HTTP is stateless at its core |
| A browser is HTTP | A browser is an application that uses HTTP |
| A TLS error is an HTTP status code | TLS errors occur at the secure connection layer |
| HTTP/2 is simply faster HTTP/1.1 | HTTP/2 also changes message framing and connection behavior |

---

# 13. Practical Exercises

Complete these exercises using a local web application or an authorized lab.

## Exercise 1: Understand an HTTP Request

Analyze the following request:

```http
GET /admin HTTP/1.1
Host: localhost:8080
User-Agent: gobuster
Accept: */*
```

Answer:

1. What is the HTTP method?
2. What is the requested path?
3. Which HTTP version is used?
4. What does the Host header identify?
5. What is the purpose of User-Agent?

## Exercise 2: Analyze an HTTP Response

Analyze:

```http
HTTP/1.1 302 Found
Location: /login
Content-Type: text/html
Content-Length: 0
```

Answer:

1. What does status code 302 indicate?
2. Which header identifies the redirect destination?
3. Does this response contain a body?
4. What should you investigate next?

## Exercise 3: Identify HTTP Methods

Match each operation to its appropriate method.

| Operation | Method |
|---|---|
| Retrieve a webpage | ? |
| Submit a login form | ? |
| Retrieve headers without response content | ? |
| Partially update a resource | ? |
| Request deletion of a resource | ? |

## Exercise 4: Inspect a Local Web Server

Run:

```bash
curl -I http://127.0.0.1:8080
```

Then:

```bash
curl -v http://127.0.0.1:8080
```

Answer:

1. What status code did you receive?
2. Which response headers were returned?
3. Did the server identify its software?
4. What additional information did verbose output provide?

## Exercise 5: Connect HTTP to Gobuster

Create a wordlist:

```text
admin
login
uploads
backup
```

Run:

```bash
gobuster dir \
  -u http://127.0.0.1:8080 \
  -w common.txt
```

Answer:

1. How many candidate paths were tested?
2. What HTTP status codes appeared?
3. Did any paths redirect?
4. Were any results potentially false positives?
5. How could you manually verify an interesting result?

---

# 14. Summary

In this lesson, you learned the fundamentals of HTTP and its relationship with Gobuster.

You explored:

- HTTP as an application-layer protocol.
- The client-server communication model.
- HTTP requests and responses.
- Request methods.
- HTTP versions.
- HTTP versus HTTPS.
- Stateless communication and cookies.
- URL structure.
- HTTP response analysis in Gobuster.
- Practical inspection with curl.

HTTP knowledge is essential for understanding what happens behind every web enumeration request.

---

# 15. Final Key Takeaways

✓ HTTP is an application-layer request-response protocol.

✓ Clients send requests, and servers return responses.

✓ Requests contain methods, targets, versions, and optional headers and content.

✓ Responses contain status codes, headers, and optional content.

✓ GET and HEAD are fundamental HTTP methods.

✓ HTTPS protects HTTP communication using TLS.

✓ HTTP is stateless at its core.

✓ Cookies can help maintain application sessions.

✓ A `200 OK` response does not always indicate a real resource.

✓ Gobuster relies on HTTP responses to identify potentially interesting web resources.

---

# 16. What's Next?

In the next lesson, we will explore HTTP status codes in greater detail.

You will learn how to interpret response categories, understand common status codes, and use this knowledge to analyze Gobuster enumeration results more accurately.

**Next Lesson:** `12_HTTP_Status_Codes.md`

---

## References

- [MDN Web Docs – Overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview)
- [MDN Web Docs – HTTP Reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference)
- [MDN Web Docs – HTTP Request Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods)
- [RFC 9110 – HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
- [RFC 9112 – HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112.html)
- [RFC 9113 – HTTP/2](https://www.rfc-editor.org/rfc/rfc9113.html)
- [RFC 9114 – HTTP/3](https://www.rfc-editor.org/rfc/rfc9114.html)
- [curl Documentation](https://curl.se/docs/)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Improve
</p>