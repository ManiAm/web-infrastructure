# Content Delivery Networks (CDNs)

A **Content Delivery Network (CDN)** is a geographically distributed network of servers that delivers web content to users from a nearby location, making websites faster and more reliable.

The previous sections covered how a single [reverse proxy](15_reverse_proxy.md) like Nginx can sit in front of backend servers to handle [TLS termination](22_ssl_termination.md), [load balancing](17_load_balancing.md), [caching](24_nginx_content_caching.md), [compression](https://github.com/ManiAm/hypertext-transfer-protocol/blob/master/docs/23-nginx-response-compression.md), and [static file serving](https://github.com/ManiAm/hypertext-transfer-protocol/blob/master/docs/24-nginx-static-files.md). A CDN applies these same concepts at a global scale — distributing reverse proxy servers across dozens or hundreds of locations worldwide so that content is served from a location close to each user.

## Why CDNs Exist

Without a CDN, requests that require network access generally travel from the user to the origin infrastructure, which may be located far away. A user in Tokyo requesting a page from a server in New York experiences significant network latency — the time it takes for data to travel across the physical distance. As traffic grows, the origin server also becomes a bottleneck, handling every request itself.

A CDN addresses both problems by placing **edge servers** (reverse proxy servers with caching) in many geographic locations. Users are routed to a nearby edge server, which serves cached content directly or fetches it from the origin on the first request.

<img src="../pics/CDN.png" alt="segment" width="900">

## How a CDN Works

Delivering content through a CDN involves three stages: DNS resolution routes the user to a nearby edge server, the edge server handles the connection, and the edge either serves cached content or fetches it from the origin.

### Step 1 — DNS Resolution

Before any HTTP traffic flows, the browser must discover which server to connect to. This is where DNS comes in.

To use a CDN, the website owner updates their DNS settings so that the domain (e.g. `www.example.com`) points to the CDN instead of the origin server. The most common way to do this is by adding a **CNAME record** — a DNS record that aliases one domain name to another — pointing the domain to a CDN-managed hostname. Other methods include alias records, proxied DNS records, or full DNS delegation (handing DNS control to the CDN provider entirely).

When a user's browser looks up `www.example.com`, the following chain occurs:

1. The browser asks a **recursive resolver** (typically the user's ISP or a public resolver like `8.8.8.8`) to look up the domain.

2. The resolver reaches the **authoritative DNS server** for `example.com`, which returns a CNAME pointing to the CDN: `www.example.com → example.cdn-provider.net`.

3. The resolver then queries the **CDN's nameservers**, which return the IP address of a nearby edge server — selected through DNS-based geographic routing or anycast (explained in [Traffic Routing](#traffic-routing) below).

After this process, the browser has the IP address of a CDN edge server and connects to it directly. DNS is not involved in the actual HTTP traffic — it only discovers the address.

### Step 2 — Edge Server

The browser connects to the CDN edge server. The edge server terminates the TLS connection (handling HTTPS) and checks whether it has a cached copy of the requested content.

> **Note:** The connection between the CDN edge and the origin can also be encrypted using TLS, creating two independent TLS connections — one on each side of the CDN edge. This is TLS bridging, as described in [SSL/TLS Termination](22_ssl_termination.md).

### Step 3 — Cache Hit or Miss

The edge server checks whether it already has the requested content cached:

- **Cache hit** — The edge has a fresh copy and serves it directly. The origin server is never contacted.

- **Cache miss** — The edge does not have the content (or it has expired). It fetches the content from the origin server, returns it to the user, and stores a copy for future requests.

If the cached content has expired but might still be valid, the edge can ask the origin to confirm using an HTTP [conditional request](https://github.com/ManiAm/hypertext-transfer-protocol/blob/master/docs/10-http-caching.md#cache-hit-miss-and-revalidation). The origin responds with `304 Not Modified` if the content has not changed, avoiding a full download.

<img src="../pics/cdn-flow.png" alt="segment" width="700">

## What Gets Cached

CDNs do not automatically cache every HTTP response. The origin server includes HTTP headers — such as `Cache-Control`, `Expires`, `Vary`, `ETag`, and `Last-Modified` — that control what gets cached, for how long, and how stale content is revalidated. These headers are covered in detail in [Nginx Content Caching](24_nginx_content_caching.md). CDN-specific caching policies may also apply.

| Content type | Typical caching behavior |
|---|---|
| Images, CSS, JavaScript, fonts | Cached by default |
| Software downloads, static files | Cached by default |
| HTML pages | Depends on configuration (many CDNs do not cache HTML by default) |
| API responses | Depends on configuration |
| Personalized or sensitive content | Generally bypasses shared caching |

Personalized content (such as shopping cart or account pages) must be handled carefully to prevent responses intended for one user from being served to another.

The **cache hit ratio** — the proportion of requests served directly from cache — is a key CDN performance metric. A high cache hit ratio reduces origin load, bandwidth costs, and response latency.

## Key Components

### Points of Presence (PoPs)

A **Point of Presence (PoP)** is a physical location where a CDN operates servers. CDN providers maintain PoPs in cities around the world — major providers operate in hundreds of locations. Each PoP contains edge servers that cache content and handle requests from nearby users.

### Edge Servers

Edge servers are the reverse proxy servers within each PoP. They perform many of the same functions covered earlier in this guide:

| Function | CDN equivalent | Covered in |
|---|---|---|
| Caching | Storing content close to users | [Nginx Content Caching](24_nginx_content_caching.md) |
| TLS termination | Handling HTTPS at the edge | [SSL/TLS Termination](22_ssl_termination.md) |
| Compression | Compressing responses at the edge | [Nginx Response Compression](https://github.com/ManiAm/hypertext-transfer-protocol/blob/master/docs/23-nginx-response-compression.md) |
| Load balancing | Distributing requests across backends | [Load Balancing](17_load_balancing.md) |
| Rate limiting | Protecting backends from excessive traffic | [Nginx Rate Limiting](21_nginx_rate_limiting.md) |
| Security | DDoS mitigation, WAF (Web Application Firewall), bot management | [Reverse Proxy](15_reverse_proxy.md) |

### Origin Server

The **origin server** is the authoritative source of content — the web server or application server where the original files and application logic reside. The CDN fetches content from the origin when it is not available in edge caches. The origin may be a reverse proxy like Nginx, a cloud storage service (like AWS S3), or a load balancer.

### Origin Shield

An **origin shield** is an optional intermediate caching layer between edge servers and the origin. By providing a shared cache and consolidating concurrent requests for the same resource through **request collapsing** (also called request coalescing), an origin shield can significantly reduce origin load. When multiple edge servers request the same uncached resource simultaneously, the shield performs one upstream fetch while the other requests wait for the result.

<img src="../pics/cdn-origin-shield.png" alt="segment" width="650">

## Traffic Routing

When a user visits a CDN-powered website, something needs to decide *which* edge server they connect to. Two common approaches are used:

### DNS-Based Routing

The CDN's DNS server looks at where the request is coming from and returns the IP address of a nearby edge server. To determine the user's location, it considers:

- The location of the user's DNS resolver (the server that looked up the domain).
- The client's approximate IP address, if available through [EDNS Client Subnet](https://datatracker.ietf.org/doc/html/rfc7871).
- Current network performance and server availability.

This approach is widely used but has limitations. The CDN typically sees the resolver's location, not the user's actual location — a user in Paris using a DNS resolver in London may be routed to a London edge server. Also, DNS responses are cached based on their TTL (Time to Live), so routing changes do not take effect immediately.

### Anycast Routing

With anycast, multiple CDN locations around the world all advertise the *same* IP address using BGP (Border Gateway Protocol), the internet's core routing protocol. When a user sends a request, internet routers automatically forward it to the nearest CDN location in network terms (fewest routing hops), which is not always the geographically closest one.

Anycast has two key advantages:

- **Failover** — If a CDN location goes down and withdraws its routes, traffic is automatically redirected to other locations.
- **DDoS absorption** — Attack traffic is spread across many locations instead of hitting a single server.

Cloudflare, for example, uses anycast routing.

> **Note:** Many CDNs combine both approaches — DNS selects a service IP address, and anycast routes traffic to the nearest PoP advertising that address.

## Pull vs. Push CDNs

CDNs differ in how content gets to the edge servers in the first place:

**Pull CDN** — The edge server does not have any content upfront. When the first user requests a resource, the edge fetches it from the origin, caches it, and serves all subsequent requests from cache. This is the most common model (used by Cloudflare, Fastly, and most modern CDNs) because it requires no manual content management — caching happens automatically.

**Push CDN** — The content owner uploads files directly to CDN-managed storage ahead of time. The CDN then distributes and serves this pre-uploaded content through its edge network. This model is useful for large, predictable files such as software updates, game patches, and video content.

<img src="../pics/cdn-pull-push.png" alt="segment" width="600">

| Characteristic | Pull CDN | Push CDN |
|---|---|---|
| **Content source** | Customer-managed origin server | CDN-managed storage |
| **When content reaches edge** | On demand (first user request) | Pre-uploaded by the owner |
| **Typical use case** | Websites and web applications | Large static assets and media |

## CDN Providers

The CDN market includes dedicated CDN providers, cloud platform CDNs, and security-focused edge networks.

| Provider | Type | Notable features |
|---|---|---|
| **Cloudflare** | Edge network + CDN | Free tier, integrated DDoS protection and WAF, anycast routing, Cloudflare Workers (edge compute) |
| **Akamai** | Enterprise CDN | Established enterprise CDN, security, and cloud computing provider |
| **Amazon CloudFront** | Cloud CDN | Deep AWS integration, Lambda@Edge for edge compute, global edge network |
| **Fastly** | Programmable CDN | Rapid cache purging, Fastly Compute (edge compute), developer-focused |
| **Google Cloud CDN** | Cloud CDN | Integrated with Google Cloud, global Google network backbone |
| **Azure Front Door** | Cloud CDN | Integrated with Microsoft Azure, global load balancing, WAF |
| **Bunny CDN** | Dedicated CDN | Cost-effective CDN with usage-based pricing |

> **Note:** Cloudflare leads in website adoption according to W3Techs' reverse proxy usage statistics, while Akamai is a long-established CDN provider with a strong presence in enterprise and media markets. Website adoption, traffic volume, and CDN revenue represent different measures of market presence.

## Beyond Caching: Edge Compute

Modern CDNs have evolved beyond static content caching. **Edge compute** allows developers to run application code directly on edge servers, closer to users. Instead of forwarding every dynamic request to a distant origin server, the edge can execute logic, personalize responses, or handle API requests locally.

Examples include:

- **Cloudflare Workers** — JavaScript/[WebAssembly](14_wasm_example.md) functions running in sandboxed V8 isolates across Cloudflare's global network
- **AWS Lambda@Edge** — Node.js/Python functions executing in distributed AWS locations near CloudFront viewers
- **Fastly Compute** — [WebAssembly](14_wasm_example.md)-based execution environment across Fastly's edge network

Edge compute blurs the line between CDN and application server — the edge is no longer just a cache, but a programmable layer that can generate dynamic responses.

---

[← Previous: Nginx Proxy Manager](27_nginx_proxy_manager.md) | [Next: Web Applications vs Web Services →](29_web_apps_vs_services.md)
