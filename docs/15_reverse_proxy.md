# Reverse Proxy

A **reverse proxy** (also called a gateway or surrogate) sits between external clients and one or more backend servers. To the client, it appears as a standard web server — clients send HTTP requests to the reverse proxy as though it were the origin server, without any special configuration. The reverse proxy determines where to route each request and returns the response as if it originated from itself.

The term "reverse" reflects its position relative to a **forward proxy**: a forward proxy acts on behalf of **clients** (e.g., enforcing access policies or concealing client identity), while a reverse proxy acts on behalf of **servers** (e.g., load balancing, TLS termination, and caching).

<img src="../pics/proxy.png" alt="Reverse proxy routing client requests to origin servers" width="900">


## Forward vs Reverse Proxy

Both are intermediaries that sit between clients and servers, but they serve opposite sides of the connection:

|                            | **Forward Proxy**                                                                              | **Reverse Proxy**                                        |
|----------------------------|------------------------------------------------------------------------------------------------|----------------------------------------------------------|
| **Acts on behalf of**      | The client                                                                                     | The server                                               |
| **Position**               | In front of clients                                                                            | In front of backend servers                              |
| **Client awareness**       | Clients are typically configured explicitly | No special client configuration required                 |
| **Traffic direction**      | Outbound — clients reaching external servers                                                   | Inbound — external clients reaching backend servers      |
| **Can conceal**            | Client IP address and internal client network                                                  | Backend addresses and internal server infrastructure     |
| **Common use cases**       | Access control, privacy, content filtering, caching                                            | Load balancing, TLS termination, caching, security       |
| **Examples**               | Squid, Privoxy, Tinyproxy                                                                      | Nginx, HAProxy, Caddy, Envoy, Apache HTTPD               |

> **Note:** A proxy is not inherently an anonymity mechanism. A forward proxy may disclose the original client's IP through headers such as `Forwarded` or `X-Forwarded-For`. A reverse proxy may expose backend details through response headers or error messages. Concealment depends on configuration.

> This guide focuses on **reverse proxies** because they are a core part of web server infrastructure. For forward proxies, HTTP tunneling, and SOCKS proxies, see [HTTP Intermediaries](https://github.com/ManiAm/hypertext-transfer-protocol/blob/master/docs/09-http-intermediaries.md).


## Functions of a Reverse Proxy

Because all client traffic passes through it, a reverse proxy is a natural point for traffic management, security enforcement, performance optimization, and observability.

The specific capabilities available depend on the reverse proxy implementation, its enabled modules, and configuration.

<img src="../pics/reverse-proxy-functions.png" alt="segment" width="900">

### 1. Traffic Management

Traffic management determines where incoming requests are sent and how traffic is distributed across backend servers.

| Function | Description |
|---|---|
| **Request Routing** | Directs requests to different backend servers based on the hostname, URL path, HTTP headers, or other request attributes. See [Nginx Domain Name Routing](16_nginx_domain_name_routing.md). |
| **Load Balancing** | Distributes requests across multiple backend servers using algorithms such as round-robin, least connections, or IP hashing. See [Load Balancing](17_load_balancing.md). |
| **Health Checking** | Monitors whether backend servers are available and responsive through periodic probes or by observing request failures. See [Nginx Health Checking and Failover](19_nginx_health_checking.md). |
| **Failover** | Redirects traffic to available backend servers when a server becomes unavailable. See [Nginx Health Checking and Failover](19_nginx_health_checking.md). |
| **Session Persistence** | Ensures that requests from the same client or session are consistently directed to the same backend server, which is necessary when session state is stored locally on the server. See [Nginx Session Persistence](20_nginx_session_persistence.md). |

For example, a reverse proxy can route `/api` requests to an API server, `/images` requests to an image server, and distribute `/shop` requests across multiple shopping application servers.

### 2. Security and Access Control

A reverse proxy provides a centralized point for enforcing security policies before traffic reaches backend servers.

| Function | Description |
|---|---|
| **TLS Termination** | Handles client-side TLS connections, decrypts incoming traffic, and encrypts outgoing responses. Backend communication may use plain HTTP or a separate TLS connection. See [SSL/TLS Termination](22_ssl_termination.md). |
| **Backend Isolation** | Keeps backend servers on private networks so they are not directly accessible from the internet. |
| **Authentication** | Verifies the identity of clients (e.g., checking credentials or tokens) before allowing requests to reach backend servers. |
| **Authorization** | Determines whether an authenticated client has permission to access a particular resource. |
| **Rate Limiting** | Controls the rate of incoming requests to protect backend servers from excessive traffic and abuse. See [Nginx Rate Limiting](21_nginx_rate_limiting.md). |
| **Connection Limiting** | Restricts the number of concurrent connections or requests from a single client or in total. |
| **Web Application Firewall (WAF)** | Inspects HTTP traffic and blocks potentially malicious requests, such as SQL injection and cross-site scripting (XSS) attempts. |
| **IP Filtering and Geo-blocking** | Allows or denies access based on client IP addresses, network ranges, or estimated geographical locations. |

For example, a reverse proxy can terminate HTTPS connections, authenticate users, and rate-limit requests to a login endpoint — all before forwarding legitimate requests to the application server. Centralizing TLS termination also simplifies certificate management and reduces cryptographic processing on backend servers.

> **Note:** Backend isolation requires appropriate network and firewall configuration. A reverse proxy alone does not prevent clients from directly accessing backend servers if those servers are reachable on the network.

### 3. Performance Optimization

A reverse proxy can improve application performance by reducing backend workload, minimizing network traffic, and shielding backend servers from slow clients.

| Function | Description |
|---|---|
| **Caching** | Stores copies of backend responses and serves them directly on subsequent requests when permitted by caching rules, reducing latency and backend load. See [Nginx Content Caching](24_nginx_content_caching.md). |
| **Compression** | Compresses eligible responses using algorithms such as Gzip or Brotli, reducing the amount of data transmitted to clients. |
| **Request Buffering** | Receives and stores the complete request body from the client before forwarding it to the backend, preventing slow client uploads from occupying a backend worker. See [Nginx Proxy Buffering](25_nginx_proxy_buffering.md). |
| **Response Buffering** | Receives and stores the complete response from the backend and delivers it to the client at the client's receiving speed, freeing the backend worker immediately. See [Nginx Proxy Buffering](25_nginx_proxy_buffering.md). |
| **Content Optimization** | Optimizes content on the fly — for example, resizing images or converting them to more efficient formats — when supported by the proxy. |

For example, if thousands of clients request the same cacheable image, the reverse proxy can serve it from its cache instead of repeatedly forwarding the request to the backend server.

> **Note:** Buffering is particularly useful for application servers such as Gunicorn with synchronous workers, where each worker can handle only one request at a time. However, buffering may need to be disabled for applications that require real-time streaming (e.g., server-sent events or WebSocket connections).

### 4. Connection Management

A reverse proxy manages client-side and backend-side connections independently, allowing it to optimize communication on both sides.

| Function | Description |
|---|---|
| **Client Connection Reuse** | Maintains persistent (keep-alive) connections with clients, allowing multiple HTTP requests and responses over a single TCP connection. |
| **Backend Connection Reuse** | Maintains and reuses persistent connections to backend servers, avoiding the overhead of establishing a new connection for every request. See [Nginx Backend Connection Management](26_nginx_backend_connections.md). |
| **Connection Pooling** | Maintains a pool of pre-established backend connections that can be shared across multiple client requests over time. See [Nginx Backend Connection Management](26_nginx_backend_connections.md). |
| **Timeout Management** | Enforces time limits for connection establishment, idle connections, and data transfers to prevent resources from being held indefinitely. |
| **Graceful Connection Draining** | Stops assigning new requests to a backend server while allowing in-flight requests to complete, typically used during maintenance or rolling upgrades. See [Nginx Backend Connection Management](26_nginx_backend_connections.md). |

For example, a reverse proxy can maintain persistent connections with browsers while independently managing a separate pool of connections to backend application servers.

> **Note:** Not all backend servers support persistent connections. Gunicorn's default synchronous workers, for instance, close the connection after sending each response.

### 5. HTTP Message and Protocol Processing

A reverse proxy can inspect and modify HTTP messages as they pass between clients and backend servers. It can also bridge differences between the protocols used on each side.

| Function | Description |
|---|---|
| **Header Manipulation** | Adds, modifies, or removes HTTP request and response headers. |
| **URL Rewriting** | Modifies the request URI before forwarding it to a backend server, allowing the backend's URL structure to differ from what clients see. |
| **URL Redirection** | Returns an HTTP redirect response (e.g., `301` or `302`) instructing the client to request a different URL. |
| **HTTP Version Bridging** | Allows clients and backend servers to use different HTTP versions — for example, accepting HTTP/2 or HTTP/3 from clients while communicating with backends over HTTP/1.1. |
| **Protocol Adaptation** | Translates HTTP requests into application-server protocols such as FastCGI, SCGI, or uWSGI, when supported. |
| **Response Transformation** | Modifies response content, error pages, or other response attributes using configured rules or extensions. |

For example, a reverse proxy can add an `X-Forwarded-For` header to convey the original client IP address and rewrite `/api/users` to `/users` before forwarding the request to the backend.

> **Note:** Forwarding headers such as `X-Forwarded-For` must be handled with appropriate trust rules, because clients can set these headers themselves. If the proxy blindly trusts client-supplied values, it may accept spoofed IP addresses.

### 6. Observability

Because all proxied traffic passes through the reverse proxy, it provides a natural point for monitoring application traffic and diagnosing problems.

| Function | Description |
|---|---|
| **Access Logging** | Records request details such as client IP addresses, requested URLs, HTTP methods, response status codes, and response times. |
| **Error Logging** | Records connection failures, backend communication errors, timeouts, and other operational problems. |
| **Metrics Collection** | Collects statistics such as request rates, response times, error rates, active connections, and cache hit ratios. |
| **Distributed Tracing** | Propagates or generates trace identifiers (e.g., `X-Request-ID`) to track a single request as it flows across multiple services. |
| **Security Monitoring** | Records rejected requests, authentication failures, and suspicious traffic patterns for further analysis. |

For example, administrators can monitor backend response times and HTTP `5xx` error rates to quickly identify overloaded or failing application servers.



## Common Implementations

### General-Purpose Web Servers with Reverse Proxy Support

These are primarily web servers that also provide reverse proxy capabilities:

| Name                            | Year | Description                                                                                                                                                                      |
|---------------------------------|------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Apache HTTPD (mod_proxy)**    | 1995 | One of the earliest and most widely used web servers; supports reverse proxying via `mod_proxy` and `mod_proxy_balancer`.                                                        |
| **NGINX**                       | 2004 | Event-driven, asynchronous reverse proxy and web server; supports HTTP/2, TCP, and UDP; used extensively for web apps, load balancing, and as an API gateway.                    |
| **[Caddy](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy)** | 2015 | Modern Go-based reverse proxy and web server; features automatic HTTPS via Let's Encrypt and simple configuration; suitable for both small-scale and production deployments.      |

> The years indicate the initial public release or open-source introduction of each project, not necessarily when reverse proxy capabilities were added (e.g., 1995 refers to Apache HTTPD itself, not the introduction of `mod_proxy`).

### Dedicated Proxies and Load Balancers

These are primarily designed for proxying, traffic routing, and load balancing rather than general-purpose static file serving:

| Name                            | Year | Description                                                                                                                                                                      |
|---------------------------------|------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **HAProxy**                     | 2001 | High-performance TCP/HTTP (L4/L7) load balancer and proxy; known for reliability, fine-grained control, and consistent hashing; widely used at large scale.                      |
| **Varnish Cache**               | 2006 | High-performance HTTP accelerator focused on caching dynamic and static web content; configurable via its own VCL scripting language.                                            |
| **Apache Traffic Server (ATS)** | 2009 | Originally developed by Inktomi and later maintained by Yahoo; open-sourced in 2009 as a high-speed, extensible caching proxy optimized for CDNs and large-scale content delivery.|
| **Traefik**                     | 2015 | Cloud-native reverse proxy and edge router with built-in service discovery, automatic TLS, and middleware; integrates seamlessly with Docker, Kubernetes, and Consul.             |
| **Envoy Proxy**                 | 2016 | Cloud-native, high-performance L4/L7 proxy supporting gRPC, xDS APIs, observability, and advanced routing; foundation of many service meshes (e.g., Istio, Consul).              |


## Real-World Example

The following diagram shows a typical production request flow. A forward proxy (Squid) is optional and sits on the client side, while Nginx acts as the reverse proxy on the server side.

<img src="../pics/real-world.png" alt="Request flow from browser through forward proxy, Nginx, Gunicorn, to Flask" width="900">

1. **Browser**

    The user enters a URL and the browser sends an HTTP or HTTPS request. If a forward proxy is configured, the request goes through it first; otherwise, it goes directly to Nginx.

2. **Forward Proxy (Squid)** — *optional*

    If present, the forward proxy receives the browser's request. For plaintext HTTP, it may inspect, filter, modify, or cache the request and response. For HTTPS, the browser typically establishes a tunnel using the HTTP CONNECT method, allowing encrypted TLS traffic to pass through without exposing HTTP content — unless TLS interception is explicitly configured. Most users do not use a forward proxy.

3. **Web Server (Nginx)**

    Nginx receives the request and acts as a reverse proxy. It can serve static files (CSS, JavaScript, images) directly from disk, perform TLS termination, caching, and load balancing, and forward dynamic requests to the application server.

4. **Application Server (Gunicorn)**

    Nginx forwards dynamic requests to Gunicorn over a TCP connection or Unix domain socket. Gunicorn manages a pool of worker processes that handle incoming requests. See [Gunicorn](12_gunicorn.md) for details on its architecture and worker types.

5. **Flask Application**

    Each Gunicorn worker loads the Flask application and invokes it through the WSGI interface — an in-process Python function call, not a network connection. Flask executes the application logic and returns the response through WSGI. Gunicorn constructs the HTTP response and sends it back to Nginx, which returns it to the client.

---

[← Previous: WebAssembly Example](14_wasm_example.md) | [Next: Nginx Domain Name Routing →](16_nginx_domain_name_routing.md)
