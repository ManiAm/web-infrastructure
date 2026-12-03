# SSL/TLS Termination

When a client connects to a website over HTTPS, the connection is encrypted using a protocol called **TLS** (Transport Layer Security). Someone has to handle the encryption and decryption — and that's what **SSL/TLS termination** is about.

**SSL/TLS termination** is the process of ending ("terminating") a TLS connection at a specific network point and decrypting the traffic there. In a reverse proxy architecture, the proxy is typically this termination point: it performs the TLS handshake with clients, decrypts incoming requests, and encrypts outgoing responses. Behind the proxy, communication with backend servers can use either plain HTTP or a separate HTTPS connection.

This separates encryption (handled by the proxy) from application logic (handled by the backend). Backend servers no longer need to manage certificates or spend CPU on encryption — the proxy handles it all in one place.

> **Note:** Although the term "SSL termination" is widely used (including in Nginx's own configuration directives like `ssl_certificate`), **SSL** is an older, obsolete protocol. Modern HTTPS uses its successor, **TLS**. This guide uses both terms interchangeably, following industry convention.

## TLS Strategies

There are three common strategies for handling TLS in a reverse proxy architecture:

| Strategy | Client → Proxy | Proxy → Backend | Description |
|---|---|---|---|
| **TLS Termination** | HTTPS (encrypted) | HTTP (plaintext) | The proxy terminates TLS and forwards plaintext HTTP to the backend. Simplifies backend configuration and centralizes TLS processing. |
| **TLS Bridging** | HTTPS (encrypted) | HTTPS (re-encrypted) | The proxy terminates the client TLS connection and establishes a separate TLS connection to the backend. Provides encryption on both network segments while retaining HTTP-level visibility. |
| **TLS Passthrough** | HTTPS (encrypted) | HTTPS (passed through) | The proxy forwards the TLS byte stream without decrypting it. The backend terminates TLS directly. The proxy has no visibility into the encrypted HTTP content. |

<img src="../pics/tls-termination.png" alt="TLS termination, bridging, and passthrough strategies" width="800">

> **Note:** TLS bridging involves two independent TLS connections (client ↔ proxy, proxy ↔ backend), so traffic is decrypted inside the proxy. It is not cryptographically end-to-end encrypted between client and backend — true client-to-backend TLS encryption is provided only by TLS passthrough.

The strategies differ in what the proxy can do with the traffic:

| Capability | Termination | Bridging | Passthrough |
|---|---|---|---|
| Proxy operation | Layer 7 (HTTP-aware) | Layer 7 (HTTP-aware) | Typically Layer 4 (TCP-only) |
| TLS termination at proxy | Yes | Yes | No |
| HTTP header inspection | Yes | Yes | No |
| URL-based routing | Yes | Yes | No |
| HTTP caching | Yes | Yes | No |
| SNI-based routing (route by hostname from TLS handshake) | Yes | Yes | Yes |
| TLS processing at backend | No | Yes | Yes |
| Client-facing certificate location | Proxy | Proxy | Backend |
| Encryption on both segments | No | Yes | Yes |
| Client-to-backend TLS connection | No | No | Yes |

With TLS passthrough, Nginx can still inspect certain unencrypted TLS ClientHello information — such as the Server Name Indication (SNI) and advertised ALPN (Application-Layer Protocol Negotiation) protocols — using its [`ngx_stream_ssl_preread_module`](https://nginx.org/en/docs/stream/ngx_stream_ssl_preread_module.html), without terminating TLS. This allows TCP-level load balancing and routing based on TLS handshake metadata.

### Nginx Implementation

Each strategy maps to a different Nginx context and configuration:

| Strategy | Nginx Context | Key Configuration |
|---|---|---|
| TLS Termination | `http` | `listen 443 ssl;` + `proxy_pass http://backend;` |
| TLS Bridging | `http` | `listen 443 ssl;` + `proxy_pass https://backend;` |
| TLS Passthrough | `stream` | `listen 443;` + `proxy_pass backend:443;` (optionally with `ssl_preread on;`) |

> **Note:** When Nginx connects to a backend using HTTPS (TLS bridging), backend certificate verification is **disabled by default** (`proxy_ssl_verify off`). To establish an authenticated TLS connection with the backend, enable verification explicitly with `proxy_ssl_verify on` and configure trusted CA certificates with `proxy_ssl_trusted_certificate`. Without verification, the upstream connection is encrypted but vulnerable to server impersonation.

For a hands-on guide to setting up TLS termination with Nginx, see [Nginx SSL/TLS Setup](23_nginx_ssl_termination.md).

---

[← Previous: Nginx Rate Limiting](21_nginx_rate_limiting.md) | [Next: Nginx SSL/TLS Setup →](23_nginx_ssl_termination.md)
