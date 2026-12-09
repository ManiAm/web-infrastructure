# Web Server Performance

Throughout this guide, we have examined the components of web infrastructure — from [web servers](01_web_servers.md) and [application servers](02_application_servers.md), through [gateway protocols](06_cgi.md) and [reverse proxies](15_reverse_proxy.md), to [load balancing](17_load_balancing.md), [TLS](22_ssl_termination.md), and [caching](24_nginx_content_caching.md). Each of these components affects how many requests a web server can handle and how quickly it can respond.

## Performance Metrics

Before examining what affects performance, it helps to define how performance is measured:

| Metric | Description |
|---|---|
| **Request throughput** | Number of requests processed per unit of time (requests/sec) |
| **Latency** | Time required to complete a single request (ms) |
| **Tail latency** | Response time at higher percentiles (e.g., p95 means 95% of requests were faster than this value) (ms) |
| **Concurrent connections** | Number of connections open simultaneously |
| **Error rate** | Percentage of requests that fail |

Throughput and latency describe different aspects of performance — a server may handle many requests per second (high throughput) while individual requests still take a long time (high latency), or vice versa. As load increases, throughput typically grows until the system approaches saturation (the point where resources are fully utilized), at which point latency rises sharply and throughput may even decline.

## Factors Affecting Performance

The performance of a web server depends on four main areas:

- **Hardware resources** — CPU, RAM, storage I/O, and network bandwidth
- **Server architecture and configuration** — connection handling, caching, compression, and TLS
- **Workload characteristics** — static versus dynamic content, response size, and request complexity
- **Backend dependencies** — application servers, databases, and external services

### Hardware Resources

**CPU** determines how quickly the server can perform computational tasks, such as processing HTTP requests, compressing responses, performing TLS encryption and decryption, and executing application code. CPU-intensive workloads can limit the number of requests processed per second.

**RAM** (Random Access Memory) stores running processes, connection state, buffers, and frequently accessed data. The operating system also uses available memory as a page cache, reducing the need for slower storage reads. Sufficient RAM allows the server to maintain more concurrent connections and cache more data in memory.

**Storage I/O** determines how quickly the server can read and write data to persistent storage. It affects serving uncached static files, writing access logs, managing disk-based caches, and buffering large requests or responses. SSDs (Solid-State Drives) and NVMe (Non-Volatile Memory Express) storage reduce I/O latency and improve throughput compared with traditional hard disk drives.

**Network bandwidth** determines the maximum rate at which data can be transferred between the server and other systems. When network capacity is saturated, responses take longer to reach clients, packets may be lost, and requests may eventually time out — regardless of how quickly the server processes them.

### Server Architecture and Configuration

Even with strong hardware, server architecture and configuration determine how efficiently those resources are used.

**Connection handling model** — Traditional blocking architectures dedicate a process or thread to each active connection or request, potentially consuming substantial memory and scheduling resources as concurrency increases. Event-driven servers like Nginx use non-blocking I/O (processing other work while waiting for data instead of idling) and event loops, allowing each worker process to manage many concurrent connections efficiently. This is particularly beneficial for workloads involving numerous idle or slow connections. For a deeper look at Nginx's process architecture, see [Nginx Process Architecture](https://github.com/ManiAm/hypertext-transfer-protocol/blob/master/docs/20-nginx-getting-started.md#nginx-process-architecture).

**Caching** — Storing previously generated responses so they can be reused without repeating the work. This reduces CPU and database load. For example, [Nginx content caching](24_nginx_content_caching.md) can serve cached responses directly without forwarding requests to backend servers.

**Compression** — Reducing the size of responses before sending them to clients. Common algorithms include Gzip and Brotli, with Brotli generally achieving higher compression ratios for text-based content. Compression reduces bandwidth consumption and can improve page load times, particularly for HTML, CSS, and JavaScript. However, runtime compression consumes CPU resources, creating a trade-off between processing overhead and network efficiency. For a hands-on walkthrough, see [Nginx Response Compression](https://github.com/ManiAm/hypertext-transfer-protocol/blob/master/docs/23-nginx-response-compression.md).

**Load balancing** — Distributing incoming requests across multiple backend servers, as covered in [Load Balancing](17_load_balancing.md) and [Nginx Load Balancing](18_nginx_load_balancing.md). This reduces the likelihood of individual servers becoming overloaded and allows the system to scale horizontally (adding more servers rather than upgrading a single one). Overall scalability, however, may still be limited by shared resources such as databases and network infrastructure.

### Workload Characteristics

The type of content being served has a major impact on performance, as introduced in [Web Content](03_web_content.md).

**[Static content](04_static_documents.md)** (images, CSS, JavaScript files, fonts) requires minimal processing — the server retrieves the file from disk or cache and sends it directly. This is fast and allows a single server to handle a large volume of requests.

**[Dynamic content](05_server_side_dynamic.md)** requires application code to execute at request time to generate a response. This may involve computations, database queries, external service calls, or personalized content generation. Dynamic content generally introduces additional processing and I/O overhead compared with serving equivalent static content, though the actual cost depends on the complexity of the application logic and its backend dependencies.

Servers that primarily serve static content can typically handle higher traffic than those generating dynamic responses for every request. This is one reason why [reverse proxy architectures](15_reverse_proxy.md) are common — a web server like Nginx handles static files and caching at the front, while backend application servers focus on dynamic processing.

### Backend Dependencies

In modern web architectures, the perceived performance of a web server is closely tied to the performance of its backend dependencies:

- **Application servers** — The efficiency of application code, worker configuration, and concurrency model determines how quickly dynamic requests can be processed.

- **Databases** — Query efficiency, indexing, connection pooling (reusing database connections instead of creating new ones for each request), and database load directly affect the response time of requests that require data access.

- **External services** — Requests that depend on third-party APIs or other network services may experience additional latency and failures.

Even a highly optimized web server cannot eliminate delays caused by slow backend systems. End-to-end performance depends on identifying and addressing bottlenecks throughout the entire request-processing chain.

<img src="../pics/bottleneck.png" alt="segment" width="600">

---

[← Previous: Web Frameworks](30_web_frameworks.md)
