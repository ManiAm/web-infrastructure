# Web Infrastructure

A guide to web server architecture — how servers, gateway interfaces, reverse proxies, and load balancers work together to deliver web applications and web services.

> **Looking for the HTTP protocol itself?** This project focuses on the *infrastructure* that sits behind HTTP — the servers, interfaces, and patterns that process requests and generate responses. For the protocol layer (methods, headers, status codes, caching, cookies, etc.), see [Hypertext Transfer Protocol](https://github.com/ManiAm/hypertext-transfer-protocol).

## Fundamentals

| # | Topic | Description |
|----|-------|-------------|
| 01 | [Web Servers](docs/01_web_servers.md) | Production web servers and their roles in modern infrastructure |
| 02 | [Application Servers](docs/02_application_servers.md) | Application servers, servlet containers, WSGI/ASGI servers, and server-side runtimes |

## Web Content

| # | Topic | Description |
|----|-------|-------------|
| 03 | [Web Content](docs/03_web_content.md) | Categories of web content — static, server-side dynamic, and client-side dynamic |
| 04 | [Static Web Documents](docs/04_static_documents.md) | Serving fixed-content files — HTML, CSS, images, and more |
| 05 | [Server-Side Dynamic Documents](docs/05_server_side_dynamic.md) | Technologies for generating web content on the server in real time |

## Gateway Interfaces and Protocols

| # | Topic | Description |
|----|-------|-------------|
| 06 | [Common Gateway Interface (CGI)](docs/06_cgi.md) | How CGI works, handling user input, generating output, and its limitations |
| 07 | [FastCGI](docs/07_fastcgi.md) | Persistent worker processes, PHP-FPM, URL parameters, routing, and embedded PHP |
| 08 | [SCGI](docs/08_scgi.md) | Simple CGI protocol with Fossil as an SCGI backend |
| 09 | [Server Side Includes (SSI)](docs/09_server_side_includes.md) | Embedding dynamic content in static HTML pages |

## Application Servers and Frameworks

| # | Topic | Description |
|----|-------|-------------|
| 10 | [Java Servlets](docs/10_java_servlets.md) | Server-side Java programs in Apache Tomcat — building, packaging, and deploying a WAR file |
| 11 | [Python Gateway Interfaces](docs/11_python_gateway.md) | WSGI and ASGI standards, Gunicorn, Uvicorn, Daphne, and Hypercorn |
| 12 | [Gunicorn](docs/12_gunicorn.md) | Pre-fork worker model, worker types (sync, threaded, async), and common options |

## Client-Side Dynamic

| # | Topic | Description |
|----|-------|-------------|
| 13 | [Client-Side Dynamic Documents](docs/13_client_side_dynamic.md) | Java Applets, JavaScript, and WebAssembly for in-browser dynamic content |
| 14 | [WebAssembly Example](docs/14_wasm_example.md) | Building and running a C++ WebAssembly application with Emscripten |

## Reverse Proxy

| # | Topic | Description |
|----|-------|-------------|
| 15 | [Reverse Proxy](docs/15_reverse_proxy.md) | Reverse proxy concepts, core functions, security, and production architecture |

### Traffic Management

| # | Topic | Description |
|----|-------|-------------|
| 16 | [Nginx Domain Name Routing](docs/16_nginx_domain_name_routing.md) | Routing requests to different backends based on the Host header |
| 17 | [Load Balancing](docs/17_load_balancing.md) | Concepts, implementations, L3/L4/L7 types, and high-availability strategies |
| 18 | [Load Balancing with Nginx](docs/18_nginx_load_balancing.md) | Algorithms, affinity, server weights, health checks, keepalive, and hands-on example |
| 19 | [Nginx Health Checking and Failover](docs/19_nginx_health_checking.md) | Passive health checks, `max_fails`, `fail_timeout`, and backup server failover |
| 20 | [Nginx Session Persistence](docs/20_nginx_session_persistence.md) | Routing the same client to the same backend with `ip_hash` and `hash` directives |

### Security and Access Control

| # | Topic | Description |
|----|-------|-------------|
| 21 | [Nginx Rate Limiting](docs/21_nginx_rate_limiting.md) | Controlling request rates with the leaky bucket algorithm, burst, and nodelay |
| 22 | [SSL/TLS Termination](docs/22_ssl_termination.md) | TLS termination strategies, capability comparison, and Nginx implementation |
| 23 | [Nginx SSL/TLS Setup](docs/23_nginx_ssl_termination.md) | Hands-on TLS termination with self-signed certificates and Docker Compose |

### Performance Optimization

| # | Topic | Description |
|----|-------|-------------|
| 24 | [Nginx Content Caching](docs/24_nginx_content_caching.md) | Proxy caching with Nginx — cache zones, expiration, and cache status headers |
| 25 | [Nginx Proxy Buffering](docs/25_nginx_proxy_buffering.md) | Request and response buffering between clients and backend servers |

### Connection Management

| # | Topic | Description |
|----|-------|-------------|
| 26 | [Nginx Backend Connection Management](docs/26_nginx_backend_connections.md) | Keepalive connection pooling, connection reuse, and graceful connection draining |

### Tools

| # | Topic | Description |
|----|-------|-------------|
| 27 | [Nginx Proxy Manager](docs/27_nginx_proxy_manager.md) | Web-based GUI for managing Nginx reverse proxy, SSL, and access control |

### Content Delivery

| # | Topic | Description |
|----|-------|-------------|
| 28 | [Content Delivery Networks (CDNs)](docs/28_cdn.md) | How CDNs distribute content globally — edge servers, PoPs, routing, caching, and edge compute |

## What Runs on Top

| # | Topic | Description |
|----|-------|-------------|
| 29 | [Web Applications vs Web Services](docs/29_web_apps_vs_services.md) | The two categories of software built on web infrastructure — user-facing apps and programmatic APIs |
| 30 | [Web Frameworks](docs/30_web_frameworks.md) | Frameworks by language, development and production servers, and deployment architectures |

## Performance

| # | Topic | Description |
|----|-------|-------------|
| 31 | [Web Server Performance](docs/31_web_server_performance.md) | Performance metrics, hardware resources, server configuration, workload characteristics, and backend dependencies |
