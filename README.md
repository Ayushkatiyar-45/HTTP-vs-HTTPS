# 🌐 HTTP vs HTTPS – Complete Guide

<p align="center">
  <img src="https://img.shields.io/badge/Computer%20Networks-HTTP%20%26%20HTTPS-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Protocol-HTTP%2FHTTPS-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Security-TLS-red?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Level-Beginner%20to%20Advanced-orange?style=for-the-badge" />
</p>

<p align="center">
  <b>Understanding how browsers and web servers communicate securely over the internet.</b>
</p>

---

## 📚 Table of Contents

1. [Introduction](#-introduction)
2. [What is HTTP?](#-what-is-http)
3. [How HTTP Works](#-how-http-works)
4. [What is HTTPS?](#-what-is-https)
5. [How HTTPS Works](#-how-https-works)
6. [TLS Handshake](#-tls-handshake)
7. [HTTP vs HTTPS Comparison](#-http-vs-https-comparison)
8. [Real-World Example](#-real-world-example)
9. [HTTP Request and Response](#-http-request-and-response)
10. [HTTP Methods](#-http-methods)
11. [HTTP Status Codes](#-http-status-codes)
12. [SSL vs TLS](#-ssl-vs-tls)
13. [Man-in-the-Middle Attack](#-man-in-the-middle-attack)
14. [Network Architecture](#-network-architecture)
15. [Advantages of HTTPS](#-advantages-of-https)
16. [Animated Demonstration](#-animated-demonstration)
17. [Important Interview Questions](#-important-interview-questions)
18. [Conclusion](#-conclusion)

---

## 🌍 Introduction

HTTP and HTTPS are communication protocols used to exchange information between a web browser (client) and a web server.

Whenever we visit websites such as Google, YouTube, Amazon, or Instagram, our browser communicates with web servers using these protocols.

The main difference:

- **HTTP:** Transfers information without TLS encryption.
- **HTTPS:** Transfers information securely using TLS (Transport Layer Security).

HTTPS is the secure version of HTTP.

### 🔍 Basic Architecture

```mermaid
flowchart TD
    A["👤 User"] --> B["🌐 Web Browser"]
    B --> C["📨 HTTP / HTTPS Request"]
    C --> D["🖥️ Web Server"]
    D --> E["⚙️ Process Request"]
    E --> F["📦 HTTP Response"]
    F --> B
    B --> G["📄 Display Webpage"]

    style A fill:#dbeafe,stroke:#2563eb,color:#000
    style B fill:#dbeafe,stroke:#2563eb,color:#000
    style D fill:#dcfce7,stroke:#16a34a,color:#000
    style G fill:#dcfce7,stroke:#16a34a,color:#000
```

---

## 📡 What is HTTP?

**HTTP stands for HyperText Transfer Protocol.**

HTTP is an application-layer protocol that defines how clients and servers communicate over a network.

It allows a browser to request resources from a server and receive responses.

### Example

```text
http://example.com
```

When you enter this URL:

1. The browser sends an HTTP request.
2. The web server receives the request.
3. The server processes the request.
4. The server sends an HTTP response.
5. The browser displays the webpage.

### ⚠️ Important Characteristics of HTTP

- Data is not encrypted by HTTP itself.
- Information can potentially be intercepted.
- Data can potentially be modified during transmission.
- Default port number is **80**.
- It is not suitable for transmitting sensitive information over untrusted networks.

### HTTP Communication Flow

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Browser
    participant Server

    User->>Browser: Enter http://example.com
    Browser->>Server: HTTP Request
    Server->>Server: Process Request
    Server-->>Browser: HTTP Response
    Browser-->>User: Display Webpage
```

---

## 🔄 How HTTP Works

Let's understand HTTP with an example.

Suppose you open:

```text
http://example.com
```

### Step 1: Client Request

The browser sends a request to the web server.

```http
GET /index.html HTTP/1.1
Host: example.com
```

### Step 2: Server Processing

The server receives the request and locates the requested resource.

### Step 3: Server Response

The server returns the requested webpage.

```http
HTTP/1.1 200 OK
Content-Type: text/html

<h1>Hello World!</h1>
```

### Step 4: Browser Rendering

The browser processes the HTML and displays the webpage.

**Problem:** HTTP does not provide encryption or TLS-based protection for the information being transmitted.

---

## 🔐 What is HTTPS?

**HTTPS stands for HyperText Transfer Protocol Secure.**

HTTPS is HTTP communication protected using TLS (Transport Layer Security).

It provides three major security features:

| Security Feature | Explanation |
|---|---|
| 🔒 Encryption | Prevents unauthorized people from reading transmitted data |
| 🪪 Authentication | Helps verify the identity of the website |
| 🛡️ Integrity | Detects unauthorized modifications to transmitted data |

### Example

```text
https://example.com
```

HTTPS protects communication between the browser and web server.

### Important Characteristics of HTTPS

- Uses TLS encryption.
- Provides server authentication through digital certificates.
- Protects data integrity.
- Default port number is **443**.
- Recommended for modern websites and applications.

### HTTPS Communication Flow

```mermaid
flowchart TD
    A["👤 User"] --> B["🌐 Browser"]
    B --> C["🤝 TLS Handshake"]
    C --> D["🪪 Certificate Verification"]
    D --> E["🔑 Establish Session Keys"]
    E --> F["🔒 Secure TLS Connection"]
    F --> G["📨 Encrypted HTTP Request"]
    G --> H["🖥️ Web Server"]
    H --> I["📦 Encrypted HTTP Response"]
    I --> B
    B --> J["📄 Display Webpage"]

    style C fill:#dbeafe,stroke:#2563eb,color:#000
    style F fill:#dcfce7,stroke:#16a34a,color:#000
    style H fill:#fef3c7,stroke:#d97706,color:#000
```

---

## ⚙️ How HTTPS Works

Suppose you visit:

```text
https://example.com
```

The following steps take place.

### Step 1: Browser Initiates Connection

The browser connects to the web server and begins the TLS handshake.

### Step 2: TLS Negotiation

The browser and server negotiate the TLS version and cryptographic algorithms.

### Step 3: Server Sends Digital Certificate

The server provides a digital certificate containing its identity information.

The certificate is generally issued by a trusted Certificate Authority (CA).

### Step 4: Certificate Verification

The browser checks:

- Whether the certificate is trusted.
- Whether the certificate is valid.
- Whether the domain name matches.
- Whether the certificate has expired or been revoked, where revocation checking is available.

### Step 5: Session Key Establishment

The browser and server establish shared session keys using cryptographic key exchange.

### Step 6: Encrypted Communication

HTTP requests and responses are transmitted through the secure TLS connection.

### Step 7: Server Decryption

The server decrypts the received data using the established session keys and processes the request.

---

## 🤝 TLS Handshake

TLS stands for **Transport Layer Security**.

It is the security protocol that protects HTTPS communication.

The TLS handshake establishes the secure connection between the client and server.

### TLS 1.3 Handshake Diagram

```mermaid
sequenceDiagram
    autonumber
    participant C as 🌐 Client / Browser
    participant S as 🖥️ Server

    C->>S: ClientHello + Supported TLS Versions + Key Share
    S->>C: ServerHello + Server Key Share
    Note over C,S: Both derive shared handshake secrets
    S->>C: Encrypted Extensions + Certificate
    S->>C: CertificateVerify + Finished
    Note over C: Verify server certificate and Finished
    C->>S: Finished
    Note over C,S: Secure communication established
    C->>S: 🔒 Encrypted HTTP Request
    S->>C: 🔒 Encrypted HTTP Response
```

### TLS Handshake Components

| Component | Purpose |
|---|---|
| ClientHello | Initiates TLS negotiation |
| ServerHello | Selects TLS parameters and provides key share |
| Certificate | Identifies the server |
| CertificateVerify | Proves possession of the certificate's private key |
| Finished | Verifies handshake integrity |
| Session Keys | Protect subsequent communication |

**Note:** This is a simplified TLS 1.3 handshake. TLS 1.2 has a different handshake structure.

---

## ⚖️ HTTP vs HTTPS Comparison

| Feature | HTTP | HTTPS |
|---|---|---|
| Full Form | HyperText Transfer Protocol | HyperText Transfer Protocol Secure |
| Security | No TLS protection | TLS protection |
| Encryption | No transport encryption | Encrypted |
| Authentication | No TLS authentication | Server authentication |
| Data Integrity | No TLS integrity protection | Yes |
| Default Port | 80 | 443 |
| URL | http:// | https:// |
| Certificate | Not required | Required for authenticated HTTPS |
| Data Privacy | Not protected by TLS | Protected by TLS |
| Usage | Legacy or limited scenarios | Modern websites |

### Easy Way to Remember

```text
HTTP  = Communication without TLS protection

HTTPS = HTTP + TLS Security
```

---

## 💡 Real-World Example

Imagine sending a letter to your friend.

### 📩 HTTP – Open Letter

Anyone who can intercept and read the letter may understand its contents.

### 🔒 HTTPS – Locked Box

The contents are protected from people who intercept the communication.

### Online Shopping Example

Suppose you purchase a product online.

You enter:

```text
Name: John
Email: john@example.com
Password: mypassword123
```

With HTTP:

- Information travels without TLS encryption.
- An attacker who intercepts the traffic may read or modify the information.

With HTTPS:

- The browser encrypts the communication.
- The encrypted data travels over the network.
- The server decrypts and processes the information.
- Network attackers cannot normally read the protected contents.

**Important:** HTTPS protects data in transit. It does not automatically protect against malware, phishing, compromised servers, or insecure application code.

---

## 📨 HTTP Request and Response

HTTP communication consists of two important messages.

### 1. HTTP Request

An HTTP request is a message sent from the client to the server.

Example:

```http
GET /index.html HTTP/1.1
Host: example.com
User-Agent: Chrome
Accept: text/html
```

### Request Components

| Component | Meaning |
|---|---|
| GET | HTTP method |
| /index.html | Requested resource |
| HTTP/1.1 | HTTP version |
| Host | Website domain |
| User-Agent | Client information |
| Accept | Accepted response formats |

### 2. HTTP Response

An HTTP response is a message returned by the server.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html

<html>
<body>
<h1>Hello World!</h1>
</body>
</html>
```

### Response Components

| Component | Meaning |
|---|---|
| HTTP/1.1 | HTTP version |
| 200 OK | Status code |
| Content-Type | Response content type |
| Response Body | Actual returned content |

---

## 🔧 HTTP Methods

HTTP methods describe the action a client wants to perform.

| Method | Purpose | Example |
|---|---|---|
| GET | Retrieve data | Get user details |
| POST | Submit data | Create an account |
| PUT | Replace a resource | Update user details |
| PATCH | Partially update a resource | Change username |
| DELETE | Delete a resource | Delete an account |

### Example API Requests

```http
GET /users/101
```

Retrieves user information.

```http
POST /users
```

Creates a new user.

```http
PUT /users/101
```

Replaces user information.

```http
DELETE /users/101
```

Deletes the user.

These methods work with both HTTP and HTTPS.

---

## 📊 HTTP Status Codes

Status codes indicate the result of an HTTP request.

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 301 | Moved Permanently |
| 302 | Found |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |

### Status Code Categories

```mermaid
flowchart TD
    A["HTTP Status Codes"] --> B["1xx Informational"]
    A --> C["2xx Success"]
    A --> D["3xx Redirection"]
    A --> E["4xx Client Error"]
    A --> F["5xx Server Error"]

    style B fill:#dbeafe,stroke:#2563eb,color:#000
    style C fill:#dcfce7,stroke:#16a34a,color:#000
    style D fill:#fef3c7,stroke:#d97706,color:#000
    style E fill:#fee2e2,stroke:#dc2626,color:#000
    style F fill:#f3e8ff,stroke:#9333ea,color:#000
```

---

## 🔑 SSL vs TLS

SSL stands for Secure Sockets Layer.

TLS stands for Transport Layer Security.

Both are cryptographic protocols designed to secure network communication, but TLS is the modern successor to SSL.

| Feature | SSL | TLS |
|---|---|---|
| Full Form | Secure Sockets Layer | Transport Layer Security |
| Status | Deprecated | Modern standard |
| Security | Outdated and insecure | Strong modern security |
| Usage | Should not be used | Used by HTTPS |
| Versions | SSL 2.0, SSL 3.0 | TLS 1.0 to TLS 1.3 |

### Evolution

```mermaid
flowchart LR
    A["SSL 2.0"] --> B["SSL 3.0"]
    B --> C["TLS 1.0"]
    C --> D["TLS 1.1"]
    D --> E["TLS 1.2"]
    E --> F["TLS 1.3"]

    style A fill:#fee2e2,stroke:#dc2626,color:#000
    style B fill:#fee2e2,stroke:#dc2626,color:#000
    style E fill:#dcfce7,stroke:#16a34a,color:#000
    style F fill:#bbf7d0,stroke:#15803d,color:#000
```

**Remember:** Modern HTTPS uses TLS, not SSL.

---

## 🚨 Man-in-the-Middle Attack

A Man-in-the-Middle (MITM) attack occurs when an attacker intercepts or interferes with communication between two parties.

### HTTP Attack Scenario

Imagine you are connected to public Wi-Fi at an airport.

You open an HTTP website and enter your login credentials.

An attacker who can intercept the network traffic may:

1. Capture the communication.
2. Read sensitive information.
3. Modify the information.
4. Redirect you to a malicious website.

### Attack Architecture

```mermaid
flowchart LR
    A["👤 User"] -->|"HTTP Request"| B["⚠️ Attacker"]
    B -->|"Forward Request"| C["🖥️ Server"]
    C -->|"HTTP Response"| B
    B -->|"Modified Response"| A

    style A fill:#dbeafe,stroke:#2563eb,color:#000
    style B fill:#fee2e2,stroke:#dc2626,color:#000
    style C fill:#dcfce7,stroke:#16a34a,color:#000
```

### How HTTPS Helps

HTTPS uses TLS encryption and authentication to protect communication.

An attacker may still observe some connection metadata, but cannot normally read or modify properly protected TLS application data without detection.

---

## 🧩 Network Architecture

Understanding the relationship between HTTP, HTTPS, TLS, TCP, QUIC and IP is important when studying computer networks.

### Simplified Network Stack

```mermaid
flowchart TD
    A["Application Layer"] --> B["Transport Layer"]
    B --> C["Internet Layer"]
    C --> D["Network Access Layer"]

    A --- A1["HTTP / HTTPS / DNS"]
    B --- B1["TCP / QUIC"]
    C --- C1["IP (IPv4 / IPv6)"]
    D --- D1["Ethernet / Wi-Fi"]

    style A fill:#dbeafe,stroke:#2563eb,color:#000
    style B fill:#dcfce7,stroke:#16a34a,color:#000
    style C fill:#fef3c7,stroke:#d97706,color:#000
    style D fill:#f3e8ff,stroke:#9333ea,color:#000
```

### Role of Each Protocol

| Protocol | Function |
|---|---|
| HTTP | Defines web communication |
| HTTPS | HTTP protected using TLS |
| TLS | Provides encryption and authentication |
| TCP | Reliable transport for HTTP/1.1 and HTTP/2 |
| QUIC | Transport protocol used by HTTP/3 |
| IP | Routes packets between networks |
| Ethernet/Wi-Fi | Provides network access |

**Important:** HTTP/3 uses QUIC over UDP and integrates TLS 1.3 security into its connection establishment. HTTP/1.1 and HTTP/2 commonly use TCP.

---

## 🚀 Advantages of HTTPS

### 1. 🔒 Data Encryption

Protects sensitive information from being read by network attackers.

### 2. 🪪 Authentication

Helps browsers verify the identity of the website.

### 3. 🛡️ Data Integrity

Helps prevent undetected modifications to information during transmission.

### 4. 🔍 SEO Benefits

HTTPS is a lightweight Google Search ranking signal.

### 5. 🌐 Browser Compatibility

Many modern browser capabilities require a secure context.

### 6. 💳 Secure Transactions

Essential for protecting communication involving login credentials, personal information and payment systems.

---

## 🎬 Animated Demonstration

Want to make this README more interactive and visually attractive?

Add an animated GIF showing the HTTP vs HTTPS communication process.

### Suggested Animation Concept

```text
HTTP:

Browser  ───────────────> Server
         Plain Text

HTTPS:

Browser  ── TLS Handshake ──> Server
         🔒 Encrypted Data
```

### Add Your GIF

Create an `assets` folder in your repository and save your animation as:

```text
assets/http-vs-https.gif
```

Then embed it in the README:

```html
<p align="center">
  <img
    src="assets/http-vs-https.gif"
    width="700"
    alt="Animated HTTP vs HTTPS communication"
  />
</p>
```

**Note:** GitHub README files support animated GIFs. CSS and JavaScript animations are not reliably supported in README content, so a GIF is a practical choice.

---

## 🎯 Important Interview Questions

**1. What is HTTP?**

HTTP is an application-layer protocol used for communication between web clients and servers.

**2. What is HTTPS?**

HTTPS is HTTP communication secured using TLS.

**3. What is the default port number of HTTP?**

Port 80.

**4. What is the default port number of HTTPS?**

Port 443.

**5. What is the main difference between HTTP and HTTPS?**

HTTP does not provide TLS protection, whereas HTTPS provides encryption, authentication and integrity through TLS.

**6. What is TLS?**

TLS is a cryptographic protocol that secures communication over a network.

**7. What is a digital certificate?**

A digital certificate is an electronic document used to associate a public key with an identity, such as a website domain.

**8. What is a Certificate Authority?**

A Certificate Authority (CA) is an organization trusted to issue and digitally sign certificates.

**9. What is a Man-in-the-Middle attack?**

It is an attack in which an attacker intercepts or interferes with communication between two parties.

**10. Does HTTPS guarantee that a website is safe?**

No. HTTPS secures the connection but does not guarantee that the website itself is trustworthy.

**11. Can HTTP and HTTPS use the same HTTP methods?**

Yes. GET, POST, PUT, PATCH and DELETE can all be used with both.

**12. What is the difference between SSL and TLS?**

TLS is the modern successor to SSL. SSL is deprecated and should not be used.

**13. Which version of TLS is used by modern HTTPS connections?**

TLS 1.2 and TLS 1.3 are commonly supported, with TLS 1.3 being the newer version.

**14. What is the purpose of the TLS handshake?**

It negotiates security parameters, authenticates the server and establishes keys for secure communication.

**15. Does HTTPS use TCP?**

HTTP/1.1 and HTTP/2 commonly use TCP. HTTP/3 uses QUIC over UDP.

---

## 📝 Conclusion

HTTP and HTTPS are fundamental protocols used in modern web communication.

HTTP enables communication between browsers and servers, while HTTPS adds an important security layer using TLS.

### Key Takeaways

| Concept | Remember |
|---|---|
| HTTP | Web communication protocol |
| HTTPS | HTTP + TLS security |
| TLS | Encryption and authentication |
| Port 80 | Default HTTP port |
| Port 443 | Default HTTPS port |
| Certificate | Helps verify website identity |
| CA | Trusted certificate issuer |
| MITM | Man-in-the-Middle attack |

**Final Formula:**

```text
HTTP + TLS = HTTPS
```

🔐 Always prefer HTTPS when accessing websites, especially when handling sensitive information.

---

## 📖 Additional Learning Resources

- [MDN – HTTP Overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)
- [MDN – HTTPS](https://developer.mozilla.org/en-US/docs/Glossary/HTTPS)
- [Cloudflare – What is HTTPS?](https://www.cloudflare.com/learning/ssl/what-is-https/)
- [RFC 9110 – HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 8446 – TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)

---

<p align="center">
  <b>⭐ If you found this guide helpful, consider giving this repository a star!</b>
</p>

<p align="center">
  Author: Ayush katiyar
</p>
