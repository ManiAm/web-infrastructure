# Web Servers

When you enter a URL in your browser and press Enter, the browser sends an HTTP request to a web server, which processes the request and returns an HTTP response. The [Hypertext Transfer Protocol](https://github.com/ManiAm/hypertext-transfer-protocol) series covers the **protocol** side of this communication — how HTTP messages are structured, transmitted, and interpreted. This series focuses on the **infrastructure** side — the software, interfaces, and architecture responsible for receiving, processing, and responding to those requests.

A **web server** is software that listens for incoming HTTP requests from clients (typically web browsers) and returns HTTP responses. These responses may contain HTML pages, images, JavaScript files, JSON data, or other types of content.

In its simplest form, a web server retrieves files from the local filesystem and serves them directly to clients. However, modern web servers often do much more. They can sit in front of backend application servers and act as a **reverse proxy** — an intermediary that receives client requests and forwards them to the appropriate backend server. The backend processes the request, and the web server relays the response back to the client. This architecture allows backend servers to operate without being directly exposed to clients (covered in detail in [Reverse Proxy](15_reverse_proxy.md)).

In this role, a web server can take on several additional responsibilities:

- **Load balancing** — distributing incoming requests across multiple backend servers to improve performance, scalability, and availability.

- **TLS termination** — establishing and managing secure HTTPS connections with clients, offloading TLS processing from backend servers. Communication with backend servers can use either HTTP or HTTPS.

- **Caching** — storing copies of eligible HTTP responses and reusing them when appropriate, reducing response times and the workload on backend servers.

Modern web server software such as Nginx can perform all these functions simultaneously — serving static content, forwarding requests, balancing traffic, terminating TLS, and caching responses.

Throughout this series, we will explore each of these responsibilities and examine how web servers work, how they interact with application servers, and how these components fit together in modern web infrastructure.

## Production Web Servers

The table below lists widely used production web servers, ordered by year of introduction.

| Name                   | Year | License                                     | Description                                                                                 |
|------------------------|------|---------------------------------------------|---------------------------------------------------------------------------------------------|
| **Apache HTTP Server** | 1995 | Open-source (Apache License 2.0)            | Highly extensible, module-based architecture with `.htaccess` support for per-directory configuration. Supports process-based (prefork), threaded (worker), and event-driven (event) Multi-Processing Modules (MPMs). |
| **Microsoft IIS**      | 1995 | Proprietary                                 | Tightly integrated with the Windows ecosystem; common in enterprise .NET environments.      |
| **LiteSpeed**          | 2003 | Enterprise: Proprietary; OpenLiteSpeed: GPLv3 | Event-driven architecture with built-in caching. Enterprise edition is a drop-in Apache replacement; OpenLiteSpeed is the free open-source variant. |
| **Nginx**              | 2004 | Open-source (2-clause BSD)                  | Event-driven, asynchronous architecture designed for high concurrency and low memory usage.  |
| **OpenResty**          | 2009 | Open-source (2-clause BSD)                  | Nginx distribution bundled with LuaJIT (a high-performance Lua compiler), enabling scripting directly inside the request lifecycle. Originally prototyped in 2007 at Yahoo! China; rewritten around Nginx and Lua in 2009 at Taobao. |
| **Cloudflare Server**  | 2010 | Proprietary                                 | Managed edge infrastructure providing reverse proxying, CDN (Content Delivery Network) delivery, DDoS (Distributed Denial-of-Service) mitigation, and global traffic management. Originally Nginx-based; core components have since been rewritten in Rust (Pingora). |
| **Caddy**              | 2015 | Open-source (Apache License 2.0)            | Automatic HTTPS via Let's Encrypt out of the box; simple JSON/Caddyfile configuration.      |

> **Note:** Google Web Server (GWS) is a proprietary, internal HTTP server powering Google services. It is not publicly available and its exact introduction date is undisclosed; it has been observable in HTTP response headers since at least 2007.

> **What does "event-driven" mean?** Traditional web servers dedicate a process or thread to each active connection, consuming more memory as traffic grows. Event-driven servers use a small pool of worker processes, each running an **event loop** — a mechanism that monitors all open connections and processes them as data becomes available, rather than idling while waiting. This approach uses significantly less memory and scales better under high concurrency (many clients connected at the same time). For a deeper look, see [Nginx Process Architecture](https://github.com/ManiAm/hypertext-transfer-protocol/blob/master/docs/20-nginx-getting-started.md#nginx-process-architecture).

The chart below shows how web server usage share has shifted over the past decade, based on [W3Techs](https://w3techs.com/technologies/history_overview/web_server/ms/y) survey data.

<img src="../pics/web-server-trends-new.png" alt="Web server usage share trends (2014–2025)" width="650">

**Key takeaways:**

- **Apache** dominated the web server landscape for nearly two decades, holding ~59% usage share in January 2015. Its share has steadily declined to ~28% by January 2025 as the industry adopted newer alternatives.

- **Nginx** grew rapidly from ~23% in 2015, peaking at ~41% in January 2019 and first overtaking Apache in May 2021. As of January 2025, Nginx holds ~34%.

- **Cloudflare Server** has seen strong growth since W3Techs began tracking it in 2020, climbing to ~23% by January 2025 as more sites adopt Cloudflare's CDN and edge network.

- **LiteSpeed** has gained steady traction, reaching ~14% — popular among hosting providers as a high-performance Apache-compatible alternative.

- **Microsoft IIS** has gradually declined from ~13% to ~4%, reflecting the broader industry shift toward Linux-based infrastructure.

- **Caddy**, a modern web server with automatic HTTPS, has emerged in the chart at ~1%.

The overall trend reflects growing adoption of event-driven architectures and distributed edge infrastructure. However, Apache's decline is not solely architectural — modern Apache supports event-driven connection handling through its `event` MPM. The shift is also driven by the rise of CDN and edge platforms like Cloudflare, as well as purpose-built reverse proxies.

---

[Next: Application Servers →](02_application_servers.md)

