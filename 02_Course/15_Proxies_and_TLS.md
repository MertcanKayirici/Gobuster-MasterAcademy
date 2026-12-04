# Gobuster Master Academy

# Course 15

# Proxies and TLS

---

## Course Information

**Course Number:** 15

**Difficulty:** Intermediate

**Estimated Reading Time:** 30–35 minutes

**Prerequisites:** HTTP Fundamentals, HTTP Headers and Cookies, Authentication

**Tool:** Gobuster

**Category:** Network Communication and Transport Security

---

# Table of Contents

1. Introduction to Proxies and TLS
2. What Is a Proxy?
3. Forward Proxy Architecture
4. HTTP Proxy vs. SOCKS5 Proxy
5. Proxy Configuration in Gobuster
6. Proxy Authentication
7. What Is TLS?
8. HTTPS and the TLS Handshake
9. TLS Certificates
10. Certificate Validation
11. TLS Options in Gobuster
12. Disabling TLS Validation
13. Client Certificate Authentication
14. TLS Renegotiation
15. Proxy and TLS Troubleshooting
16. Security Considerations
17. Practical Exercises
18. Summary
19. Final Key Takeaways
20. What's Next?

---

# 1. Introduction to Proxies and TLS

Gobuster communicates with target systems through HTTP requests.

Depending on the environment, requests may need to pass through a proxy or use HTTPS with TLS encryption.

Two important concepts are:

**Proxy:** An intermediary that forwards network traffic between a client and a destination.

**TLS (Transport Layer Security):** A protocol that protects communication through encryption, authentication, and integrity.

These technologies are useful in:

- Authorized penetration testing.
- Internal network assessments.
- Web application testing.
- Debugging HTTP traffic.
- Testing applications with custom certificates.
- Environments requiring a corporate proxy.

Understanding them helps you control how Gobuster communicates with a target.

---

# 2. What Is a Proxy?

A proxy acts as an intermediary between a client and a destination server.

Instead of connecting directly to the target, the client sends its request through the proxy.

## 2.1 Direct Connection

Without a proxy:

```text
Gobuster
   |
   | HTTP Request
   v
Target Server
   |
   v
HTTP Response
```

Gobuster communicates directly with the target.

## 2.2 Connection Through a Proxy

With a proxy:

```text
Gobuster
   |
   | Request
   v
Proxy Server
   |
   | Forwarded Request
   v
Target Server
   |
   | Response
   v
Proxy Server
   |
   v
Gobuster
```

The proxy receives and forwards requests.

## 2.3 Why Use a Proxy?

Common reasons include:

- Routing traffic through a controlled network gateway.
- Inspecting HTTP requests during authorized testing.
- Accessing internal applications.
- Using an approved proxy infrastructure.
- Recording and analyzing application traffic.

A proxy does not automatically encrypt traffic or make a request anonymous.

Its behavior depends on its configuration and protocol.

---

# 3. Forward Proxy Architecture

A forward proxy operates on behalf of clients.

The client sends traffic to the proxy, which communicates with the destination.

## 3.1 Example

Imagine an internal testing environment:

```text
Gobuster
   |
   v
192.168.1.10:8080
   |
   v
Internal Web Application
```

The address `192.168.1.10:8080` represents the proxy endpoint.

The proxy may apply:

- Access control.
- Request logging.
- Traffic inspection.
- Network routing rules.
- Authentication requirements.

## 3.2 Proxy vs. Reverse Proxy

These two concepts should not be confused.

| Forward Proxy | Reverse Proxy |
|---|---|
| Acts on behalf of clients | Acts on behalf of servers |
| Receives client requests | Receives requests for backend services |
| Controls or forwards outbound traffic | Routes traffic to backend applications |
| Example: corporate proxy | Example: Nginx reverse proxy |

A reverse proxy may also affect what Gobuster discovers because the application may be accessed through a gateway rather than directly.

---

# 4. HTTP Proxy vs. SOCKS5 Proxy

Gobuster supports HTTP, HTTPS, and SOCKS5 proxy URLs.

## 4.1 HTTP Proxy

An HTTP proxy understands HTTP requests.

Example:

```text
http://127.0.0.1:8080
```

Gobuster can use this proxy to forward requests.

## 4.2 HTTPS Proxy

An HTTPS proxy uses TLS to protect the connection between the client and the proxy.

Example:

```text
https://127.0.0.1:8443
```

This is different from accessing an HTTPS destination through an ordinary HTTP proxy.

## 4.3 SOCKS5 Proxy

SOCKS5 operates at a lower networking level than an HTTP proxy.

It can forward different types of network traffic.

Example:

```text
socks5://127.0.0.1:1080
```

## 4.4 Comparison

| Feature | HTTP Proxy | HTTPS Proxy | SOCKS5 |
|---|---|---|---|
| Protocol | HTTP | HTTP over TLS | SOCKS5 |
| TLS to proxy | Not inherently | Yes | Depends on transport setup |
| HTTP awareness | Yes | Yes | No HTTP-specific interpretation |
| Common use | Web traffic forwarding | Protected proxy connection | General network forwarding |

The proxy URL scheme must match the actual proxy service.

---

# 5. Proxy Configuration in Gobuster

Gobuster provides the following option:

```text
--proxy
```

It accepts proxy URLs using supported schemes.

## 5.1 HTTP Proxy

```bash
gobuster dir \
  -u http://example.test \
  -w common.txt \
  --proxy http://127.0.0.1:8080
```

## 5.2 HTTPS Proxy

```bash
gobuster dir \
  -u https://example.test \
  -w common.txt \
  --proxy https://127.0.0.1:8443
```

## 5.3 SOCKS5 Proxy

```bash
gobuster dir \
  -u http://example.test \
  -w common.txt \
  --proxy socks5://127.0.0.1:1080
```

These examples assume that a compatible proxy is running at the specified address.

## 5.4 Verify the Proxy Configuration

Before running a large enumeration, test the proxy independently.

For example, with curl:

```bash
curl \
  --proxy http://127.0.0.1:8080 \
  -I http://example.test
```

If the request succeeds through curl but fails through Gobuster, investigate the Gobuster configuration and the differences between the requests.

---

# 6. Proxy Authentication

Some proxies require authentication before forwarding requests.

A proxy may respond with:

```http
HTTP/1.1 407 Proxy Authentication Required
Proxy-Authenticate: Basic realm="Proxy"
```

This is different from an origin server returning `401 Unauthorized`.

## 6.1 HTTP 407

| Status Code | Meaning |
|---|---|
| 401 Unauthorized | Origin server requires authentication |
| 407 Proxy Authentication Required | Proxy requires authentication |

## 6.2 Proxy Credentials with curl

For a proxy that supports Basic proxy authentication:

```bash
curl \
  --proxy http://127.0.0.1:8080 \
  --proxy-user testuser \
  -I http://example.test
```

curl can prompt for a password when it is omitted.

## 6.3 Proxy Authentication in Gobuster

Gobuster's documented `--proxy` option configures the proxy URL.

Do not assume that Gobuster's `-U` and `-P` options authenticate to the proxy. Those options are for HTTP Basic Authentication with the target server.

If the proxy requires authentication, verify whether your installed Gobuster version supports the required proxy authentication mechanism.

---

# 7. What Is TLS?

TLS stands for Transport Layer Security.

It protects communication between two endpoints.

TLS provides three primary security properties:

1. **Confidentiality:** Protects data from being read by unauthorized parties.
2. **Integrity:** Helps detect unauthorized modification of transmitted data.
3. **Authentication:** Allows endpoints to verify server identity and, when configured, client identity.

TLS is commonly used with HTTP to provide HTTPS.

## 7.1 HTTP vs. HTTPS

| HTTP | HTTPS |
|---|---|
| No TLS protection | Uses TLS |
| Data is not protected by TLS | Data is encrypted in transit |
| No TLS server certificate validation | Server certificate is validated |
| Commonly uses port 80 | Commonly uses port 443 |

Ports are conventions; services can use other ports.

## 7.2 Example

HTTP:

```text
http://example.test
```

HTTPS:

```text
https://example.test
```

When Gobuster accesses an HTTPS URL, its HTTP client establishes a TLS connection before sending the HTTP request.

---

# 8. HTTPS and the TLS Handshake

The TLS handshake establishes the parameters and cryptographic keys used to protect communication.

A simplified TLS 1.3 handshake:

```text
Client                              Server
  |                                   |
  | -------- ClientHello ----------> |
  |                                   |
  | <------- ServerHello ----------- |
  | <------- Encrypted Extensions -- |
  | <------- Certificate ----------- |
  | <------- CertificateVerify ----- |
  | <------- Finished -------------- |
  |                                   |
  | -------- Finished -------------> |
  |                                   |
  | ===== Protected Communication == |
```

This is a simplified representation. The exact messages and their ordering depend on the TLS version and configuration.

## 8.1 ClientHello

The client begins the handshake by sending information such as:

- Supported TLS versions.
- Supported cipher suites.
- Key exchange information.
- Extensions.
- Server Name Indication (SNI), when provided.

## 8.2 Server Certificate

The server presents its certificate chain.

The client uses this information to verify the server's identity.

## 8.3 Session Keys

The handshake establishes cryptographic secrets used to protect subsequent communication.

After successful negotiation, application data is exchanged through the protected TLS connection.

---

# 9. TLS Certificates

A TLS certificate binds an identity, such as a domain name, to a public key.

Certificates are commonly issued by Certificate Authorities (CAs).

## 9.1 Important Certificate Fields

| Field | Description |
|---|---|
| Subject | Identity represented by the certificate |
| Issuer | Entity that issued the certificate |
| Subject Alternative Name | Names the certificate is valid for |
| Not Before | Start of the validity period |
| Not After | End of the validity period |
| Public Key | Public cryptographic key |
| Signature | Cryptographic signature from the issuer |

## 9.2 Certificate Chain

A typical certificate chain contains:

```text
Root CA
   |
   v
Intermediate CA
   |
   v
Server Certificate
```

The client validates the chain against trusted certificate authorities.

## 9.3 Inspect a Certificate with OpenSSL

```bash
openssl s_client \
  -connect example.test:443 \
  -servername example.test
```

This command can help inspect the TLS connection and certificate chain.

To display certificate details:

```bash
openssl s_client \
  -connect example.test:443 \
  -servername example.test </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates
```

Use a domain and server you are authorized to test.

---

# 10. Certificate Validation

Certificate validation is an important part of HTTPS security.

A client should verify that:

- The certificate is trusted.
- The certificate is within its validity period.
- The certificate matches the requested hostname.
- The certificate chain is valid.
- The certificate has not been rejected by relevant validation rules.

## 10.1 Common Certificate Errors

| Error | Possible Cause |
|---|---|
| Unknown authority | Certificate issuer is not trusted |
| Expired certificate | Certificate validity period has ended |
| Hostname mismatch | Certificate does not match the requested hostname |
| Self-signed certificate | Certificate is not trusted by the client |
| Incomplete chain | Required intermediate certificate is missing |

## 10.2 Why Validation Matters

Suppose Gobuster accesses:

```text
https://internal.example.test
```

The server presents a certificate that is not trusted by the local system.

Gobuster may fail the TLS connection before sending its HTTP requests.

This does not necessarily mean the web application is unavailable.

It may indicate a certificate trust problem.

## 10.3 Recommended Approach

For an internal testing environment:

1. Obtain the correct CA certificate from the system administrator.
2. Configure the operating system or testing environment to trust that CA.
3. Verify the certificate chain.
4. Retry the connection without disabling certificate verification.

---

# 11. TLS Options in Gobuster

Gobuster exposes several TLS-related options.

| Option | Description |
|---|---|
| `--no-tls-validation` / `-k` | Skip TLS certificate verification |
| `--client-cert-pem` / `--ccp` | Provide a PEM client certificate |
| `--client-cert-pem-key` / `--ccpk` | Provide the matching PEM private key |
| `--client-cert-p12` / `--ccp12` | Provide a PKCS#12 client certificate file |
| `--client-cert-p12-password` / `--ccp12p` | Provide the PKCS#12 file password |
| `--tls-renegotiation` | Enable TLS renegotiation |

Check the installed version before using these options:

```bash
gobuster dir --help
```

The exact availability of options can vary by release and mode.

## 11.1 Normal HTTPS Enumeration

```bash
gobuster dir \
  -u https://example.test \
  -w common.txt
```

Certificate verification remains enabled by default.

## 11.2 HTTPS Through a Proxy

```bash
gobuster dir \
  -u https://example.test \
  -w common.txt \
  --proxy http://127.0.0.1:8080
```

This routes the HTTPS request through the configured proxy.

---

# 12. Disabling TLS Validation

Gobuster supports:

```text
-k, --no-tls-validation
```

This option skips TLS certificate verification.

## 12.1 Example

```bash
gobuster dir \
  -u https://127.0.0.1:8443 \
  -w common.txt \
  -k
```

This can be useful in a controlled lab with a self-signed certificate.

## 12.2 What Does This Change?

With normal certificate verification:

```text
Gobuster
   |
   v
Validate server certificate
   |
   +---- Valid ----> Continue
   |
   +---- Invalid --> Connection failure
```

With certificate verification disabled:

```text
Gobuster
   |
   v
Skip certificate verification
   |
   v
Continue TLS connection
```

The TLS connection can still be encrypted, but the client no longer verifies the server certificate in the normal way.

## 12.3 Security Warning

Disabling certificate verification weakens server authentication.

It can make the client vulnerable to man-in-the-middle attacks.

Use `-k` only when necessary in an isolated, authorized testing environment.

Do not use it as a permanent fix for certificate errors.

---

# 13. Client Certificate Authentication

Some servers require clients to present a certificate during the TLS handshake.

This is known as mutual TLS (mTLS) when both sides authenticate each other.

## 13.1 Standard TLS vs. Mutual TLS

| Standard HTTPS | Mutual TLS |
|---|---|
| Client validates server certificate | Client validates server certificate |
| Server does not necessarily request a client certificate | Server requests and validates a client certificate |
| Common for public websites | Common in controlled internal systems and APIs |

## 13.2 PEM Certificate and Private Key

Gobuster accepts a PEM certificate and its matching private key.

Example:

```bash
gobuster dir \
  -u https://internal.example.test \
  -w common.txt \
  --client-cert-pem client.crt \
  --client-cert-pem-key client.key
```

The private key must be available in the required format.

## 13.3 PKCS#12 Certificate

A PKCS#12 file can contain a certificate and its associated private key.

Example:

```bash
gobuster dir \
  -u https://internal.example.test \
  -w common.txt \
  --client-cert-p12 client.p12 \
  --client-cert-p12-password YOUR_TEST_PASSWORD
```

## 13.4 PEM and PKCS#12 Comparison

| Format | Required Options |
|---|---|
| PEM certificate and key | `--client-cert-pem`, `--client-cert-pem-key` |
| PKCS#12 | `--client-cert-p12`, optionally `--client-cert-p12-password` |

Gobuster's current implementation does not allow PEM and PKCS#12 certificate inputs to be supplied together.

## 13.5 Protect Private Keys

Private keys are sensitive credentials.

- Do not commit them to Git.
- Restrict filesystem permissions.
- Do not publish them in screenshots.
- Use dedicated test certificates.
- Remove temporary credentials when testing is complete.

---

# 14. TLS Renegotiation

Gobuster provides:

```text
--tls-renegotiation
```

This option enables TLS renegotiation in its TLS client configuration.

TLS renegotiation is a mechanism associated with earlier TLS connection behavior.

It is not the same as starting a completely new TLS connection.

## 14.1 When Is It Relevant?

It may be required by certain legacy environments.

Modern TLS configurations generally avoid relying on renegotiation.

Do not enable it unless the target environment specifically requires it.

## 14.2 Example

```bash
gobuster dir \
  -u https://internal.example.test \
  -w common.txt \
  --tls-renegotiation
```

Always check the TLS requirements of the application before enabling this option.

---

# 15. Proxy and TLS Troubleshooting

Proxy and TLS failures can occur before Gobuster receives an HTTP response.

Use the following table to narrow down the problem.

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Connection refused | Proxy is not running or port is incorrect | Verify proxy address and service |
| Proxy URL invalid | Incorrect URL format | Check scheme, hostname, and port |
| 407 Proxy Authentication Required | Proxy requires credentials | Verify proxy authentication requirements |
| TLS unknown authority | Untrusted certificate chain | Configure the correct CA trust |
| Certificate expired | Certificate is no longer valid | Verify the server certificate |
| Hostname mismatch | Certificate does not match the target | Verify the URL and certificate names |
| TLS handshake failure | Incompatible TLS configuration | Inspect server and client TLS requirements |
| Client certificate rejected | Invalid certificate or key | Verify certificate, private key, and trust |
| Timeout through proxy | Proxy or destination is slow or unreachable | Test connectivity and timeout settings |
| Works without proxy but fails with proxy | Proxy configuration or policy issue | Compare direct and proxied requests |

## 15.1 Test the Proxy with curl

```bash
curl \
  --proxy http://127.0.0.1:8080 \
  -I https://example.test
```

## 15.2 Test HTTPS Without Gobuster

```bash
curl -I https://example.test
```

## 15.3 Inspect TLS with OpenSSL

```bash
openssl s_client \
  -connect example.test:443 \
  -servername example.test
```

## 15.4 Enable Gobuster Debug Output

```bash
gobuster dir \
  -u https://example.test \
  -w common.txt \
  --debug
```

Use debug output to investigate errors.

Be careful not to publish output containing sensitive information.

---

# 16. Security Considerations

Proxy and TLS configuration directly affects the security of testing traffic.

## 16.1 Do Not Treat a Proxy as Encryption

An HTTP proxy does not automatically encrypt traffic between the client and the proxy.

Use an HTTPS proxy or another appropriately protected connection when required.

## 16.2 Preserve TLS Verification

Keep certificate verification enabled whenever possible.

Disabling validation can hide certificate problems and weaken server identity verification.

## 16.3 Protect Proxy Credentials

Proxy credentials should be treated as secrets.

Do not:

- Commit them to GitHub.
- Include them in public documentation.
- Share them in screenshots.
- Store them in unprotected scripts.

## 16.4 Protect Client Certificates

Client certificates and private keys may grant access to internal systems.

Treat private keys as sensitive credentials.

## 16.5 Obtain Permission

Only route traffic through proxies and test TLS configurations in systems where you have permission.

Do not use a proxy to bypass organizational security controls without authorization.

---

# 17. Practical Exercises

Complete these exercises using your own systems or an authorized lab.

## Exercise 1: Understand Proxy Architecture

Answer:

1. What is a forward proxy?
2. How does a proxy differ from a reverse proxy?
3. Does a proxy automatically encrypt HTTP traffic?
4. What is the purpose of a proxy in an internal testing environment?

## Exercise 2: Configure an HTTP Proxy

Run:

```bash
gobuster dir \
  -u http://example.test \
  -w common.txt \
  --proxy http://127.0.0.1:8080
```

Answer:

1. Which option configures the proxy?
2. What does the proxy URL represent?
3. What happens if the proxy is unavailable?

## Exercise 3: Compare Proxy Types

Explain the differences between:

- HTTP proxy.
- HTTPS proxy.
- SOCKS5 proxy.

Provide an example URL for each.

## Exercise 4: Understand TLS

Answer:

1. What does TLS stand for?
2. What are its three main security properties?
3. What is the difference between HTTP and HTTPS?
4. Why does a client validate a server certificate?

## Exercise 5: Inspect a TLS Certificate

Run:

```bash
openssl s_client \
  -connect example.test:443 \
  -servername example.test
```

Answer:

1. What does `-connect` specify?
2. What does `-servername` specify?
3. What is a certificate issuer?
4. What is a certificate chain?

## Exercise 6: Test TLS Validation

In an authorized lab with a self-signed certificate, compare:

```bash
gobuster dir \
  -u https://127.0.0.1:8443 \
  -w common.txt
```

And:

```bash
gobuster dir \
  -u https://127.0.0.1:8443 \
  -w common.txt \
  -k
```

Answer:

1. What changes when `-k` is used?
2. Does `-k` disable TLS encryption?
3. Why is disabling certificate verification risky?
4. What is the preferred solution for a private CA?

## Exercise 7: Understand Mutual TLS

Answer:

1. What is mutual TLS?
2. What does a client certificate prove?
3. What is the difference between PEM and PKCS#12?
4. Why must private keys be protected?

## Exercise 8: Build a Proxy and TLS Report

Prepare a short report containing:

- Target URL.
- Proxy type and endpoint.
- TLS certificate issuer.
- Certificate validity period.
- Certificate verification result.
- Whether client authentication was required.
- Gobuster options used.
- Errors encountered.
- Sensitive values redacted.

---

# 18. Summary

In this lesson, you learned how proxies and TLS affect Gobuster's HTTP communication.

You explored:

- Forward and reverse proxies.
- HTTP, HTTPS, and SOCKS5 proxies.
- Proxy configuration in Gobuster.
- Proxy authentication and HTTP 407.
- TLS and HTTPS.
- The TLS handshake.
- Certificate chains and validation.
- Gobuster's TLS configuration options.
- Disabling certificate validation.
- Client certificate authentication.
- TLS renegotiation.
- Proxy and TLS troubleshooting.
- Security considerations.

The most important principle is to understand the difference between routing traffic through a proxy and protecting traffic with TLS.

They solve different problems and can be used together.

---

# 19. Final Key Takeaways

✓ A proxy acts as an intermediary between a client and a destination.

✓ A forward proxy operates on behalf of clients.

✓ A reverse proxy operates on behalf of servers.

✓ Gobuster supports HTTP, HTTPS, and SOCKS5 proxy URLs.

✓ `--proxy` configures the proxy endpoint.

✓ HTTP 407 indicates that proxy authentication is required.

✓ TLS provides confidentiality, integrity, and authentication.

✓ HTTPS uses TLS to protect HTTP communication.

✓ TLS certificates help verify server identity.

✓ Certificate validation should remain enabled whenever possible.

✓ `-k` or `--no-tls-validation` skips TLS certificate verification.

✓ Gobuster supports PEM and PKCS#12 client certificates.

✓ Mutual TLS can authenticate both the client and server.

✓ Private keys and proxy credentials must be protected.

✓ Proxy routing and TLS encryption are separate concepts.

---

# 20. What's Next?

In the next lesson, we will explore HTTP response analysis.

You will learn how to interpret server responses, compare response behavior, understand response length and content, and identify meaningful differences during Gobuster enumeration.

**Next Lesson:** `16_Response_Analysis.md`

---

## References

- [Gobuster – Official GitHub Repository](https://github.com/OJ/gobuster)
- [Gobuster – HTTP Options](https://github.com/OJ/gobuster/blob/master/cli/options.go)
- [Gobuster – HTTP Client Implementation](https://github.com/OJ/gobuster/blob/master/libgobuster/http.go)
- [RFC 8446 – TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446.html)
- [RFC 9110 – HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
- [Go – net/http Package](https://pkg.go.dev/net/http)
- [OpenSSL – Documentation](https://docs.openssl.org/)
- [MDN – Transport Layer Security (TLS)](https://developer.mozilla.org/en-US/docs/Web/Security/Transport_Layer_Security)

---

<p align="center">
  <strong>GOBUSTER MASTER ACADEMY</strong><br>
  Discover • Enumerate • Analyze • Improve
</p>