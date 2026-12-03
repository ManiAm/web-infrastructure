# Load Balancing

A **load balancer** distributes incoming client traffic across multiple backend servers. It exposes a single entry point (such as an IP address or hostname) to clients while spreading the workload across a pool of servers behind the scenes.

In a typical HTTP reverse proxy setup, the process works as follows:

1. The client sends a request to the load balancer.
2. The load balancer uses a **load-balancing algorithm** to choose which backend server should handle the request.
3. The chosen backend server processes the request and generates a response.
4. The load balancer forwards the response back to the client.

Clients do not need to know which backend server handles their requests.

<img src="../pics/load_balancing_new.png" alt="Load balancer distributing traffic to three backend servers" width="900">

> For a hands-on example using Nginx, see [Nginx Load Balancing](18_nginx_load_balancing.md).

> **Note:** Not all load balancers forward responses back to the client. In a **Direct Server Return (DSR)** configuration, the backend responds directly to the client, bypassing the load balancer on the return path.


## Benefits

Load balancing provides several key advantages for distributed systems:

| Benefit | Description |
|---|---|
| **Improved Performance** | Distributes traffic across servers, reducing the load on individual systems and improving response times. |
| **High Availability** | Redirects traffic away from failed servers, helping keep the service accessible even when individual backends go down. |
| **Fault Tolerance** | Monitors backend health and automatically removes failed servers from the pool, limiting the impact of individual failures. |
| **Scalability** | Allows backend servers to be added or removed to match changing traffic demands. |
| **Centralized Security** | Provides a single enforcement point for TLS termination, authentication, access control, and DDoS mitigation. |


## Types of Load Balancers

Load balancers operate at different layers of the [OSI model](https://en.wikipedia.org/wiki/OSI_model), a conceptual framework that organizes network communication into seven layers. The layer at which a load balancer operates determines what information it can inspect and how it distributes traffic.

| Layer | Name | Selection Based On | Distribution Granularity | Use Case |
|---|---|---|---|---|
| **Layer 7** | Application Load Balancer | HTTP paths, headers, cookies | Per request | Web apps, APIs, microservices |
| **Layer 4** | Transport Load Balancer | IP addresses, protocol, ports | Per connection or flow | TCP/UDP services |
| **Layer 3** | Network-Layer Load Balancer | IP addresses, protocol, ports (via flow hashing) | Per flow | Network and security appliances |

<img src="../pics/load-balancers.png" alt="segment" width="600">

> **Note:** Terminology varies across vendors. For example, AWS calls its Layer 4 product a "Network Load Balancer."

### Layer 7 — Application Load Balancer

A Layer 7 load balancer operates at the **Application Layer** of the OSI model. It understands application-level protocols such as HTTP and gRPC, and can inspect request details to make routing decisions based on:

- **URL path** — route `/api` requests to one backend pool and `/images` to another
- **HTTP headers** — route based on `Accept-Language`, `User-Agent`, or custom headers
- **Cookies** — direct returning users to the same backend for session persistence
- **Query strings** — route based on request parameters

> **Note:** For HTTPS traffic, the encrypted content must be decrypted before the load balancer can inspect it. This is typically done through [TLS termination](22_ssl_termination.md) at the load balancer.

A key characteristic of Layer 7 load balancing is **request-level distribution**: individual HTTP requests on the same client connection can be sent to different backend servers.

<img src="../pics/load-balancers-l7.png" alt="Layer 7 load balancer distributing requests across servers" width="600">

The diagram above illustrates this: the client sends three HTTP requests (1, 2, 3) over a single TCP connection. The Layer 7 load balancer understands each request individually, so it can route request 1 to Server 1, request 2 to Server 2, and request 3 to Server 3.

**Examples:** Nginx, HAProxy (HTTP mode), Envoy, AWS Application Load Balancer (ALB), Google Cloud HTTP(S) Load Balancer.

### Layer 4 — Transport Load Balancer

A Layer 4 load balancer operates at the **Transport Layer**. It distributes traffic based on network and transport metadata — specifically, source and destination IP addresses, protocol type (TCP or UDP), and port numbers.

Unlike a Layer 7 load balancer, it does not inspect application-level content. This reduces processing overhead and makes Layer 4 load balancing well-suited for high-throughput, low-latency environments.

For **TCP** traffic, the load balancer selects a backend when a connection is established. All subsequent packets on that connection go to the same backend. For **UDP** traffic, backend selection is typically based on flow identifiers (such as source/destination IP and port) with implementation-specific timeouts.

This means Layer 4 load balancing provides **connection-level distribution**: all requests on the same TCP connection are sent to the same backend server — unlike Layer 7, where each request can go to a different backend.

<img src="../pics/load-balancers-l4.png" alt="Layer 4 load balancer directing all requests on one connection to the same server" width="600">

The diagram above illustrates this: the client sends three HTTP requests (1, 2, 3) over a single TCP connection. Because the Layer 4 load balancer selected Server 2 when the connection was established, all three requests go to Server 2.

Because it does not need to understand application-layer protocols, a Layer 4 load balancer can support a wide range of TCP and UDP services, including HTTP, HTTPS, DNS, SMTP, and database connections.

**Examples:** Nginx (stream mode), HAProxy (TCP mode), AWS Network Load Balancer (NLB).

### Layer 3 — Network-Layer Load Balancer

A Layer 3 load balancer operates at the **Network Layer**, distributing IP traffic across multiple backend appliances.

Although it forwards individual IP packets, backend selection is typically performed using **flow-based hashing** — a technique that computes a hash from packet fields (such as IP addresses, protocol, and port numbers) to consistently route packets belonging to the same flow to the same backend. This is important for **stateful appliances** like firewalls that track connection state and need to see all packets in a flow.

Layer 3 load balancers are particularly useful for scaling **network appliances** such as firewalls, intrusion detection systems (IDS), and deep packet inspection systems.

**Example:** AWS Gateway Load Balancer (GWLB), which uses the [GENEVE](https://datatracker.ietf.org/doc/html/rfc8926) encapsulation protocol to transparently forward original IP traffic to backend virtual appliances for inspection. GWLB supports 2-tuple (source/destination IP), 3-tuple (+ protocol), and 5-tuple (+ ports) flow hashing.


## Routing vs. Load Balancing

In many load balancer configurations, traffic handling involves two distinct steps:

1. **Routing** — selecting *which backend group* should handle the traffic
2. **Load balancing** — selecting *which specific server* within that group receives the traffic

Think of it like a hospital: routing decides which **department** a patient goes to (emergency, cardiology, radiology), and load balancing decides which **doctor** in that department sees the patient.

A backend group (also called an **upstream**, **target group**, or **cluster** depending on the tool) is a named pool of servers that serve the same function. For example, you might have one group for your API servers and another for your static file servers.

<img src="../pics/lb-routing.png" alt="segment" width="900">

This two-step pattern applies across all load balancer layers, but the routing criteria differ:

| Layer | Routing Criteria | Example |
|---|---|---|
| **Layer 7** | URL path, HTTP headers, cookies, host name | Route `/api` to the API server pool, `/images` to the CDN pool |
| **Layer 4** | Port number, source IP, TLS SNI (server name) | Route traffic for `api.example.com` (via SNI) to one pool and `app.example.com` to another |
| **Layer 3** | IP addresses, protocol type | Route traffic from different subnets to different appliance pools |

The distinction is most prominent at **Layer 7** because it offers the richest set of routing criteria. At Layer 4, routing decisions are more limited — typically based on port, IP, or TLS server name — but the two-step pattern is the same.

> **Note:** Not all configurations use both steps. A simple setup with a single backend group only performs load balancing — there is nothing to route between.


## Implementations

Load balancers fall into three categories based on deployment model: software-based, hardware-based, and cloud-managed. These categories are not mutually exclusive — for example, cloud-managed load balancers are typically software-based.

### Software Load Balancers

Software load balancers run as applications on standard servers. They are flexible, configurable, and widely used in modern deployments.

| Name | Description |
|---|---|
| **Nginx** | Event-driven web server and reverse proxy with built-in load balancing. See [Nginx Load Balancing](18_nginx_load_balancing.md). |
| **HAProxy** | High-performance TCP/HTTP load balancer known for reliability and fine-grained control. |
| **Traefik** | Cloud-native reverse proxy with automatic service discovery; integrates with Docker and Kubernetes. |
| **Envoy** | High-performance L4/L7 proxy supporting gRPC, advanced routing, and observability; used in service meshes like Istio. |

### Hardware Load Balancers

Hardware load balancers are dedicated physical appliances optimized for high-throughput traffic processing. They are common in enterprise data centers. Some product families are also available as virtual appliances.

| Name | Description |
|---|---|
| **F5 BIG-IP** | Enterprise-grade appliances providing L4–L7 load balancing, TLS offloading, and application security. |
| **NetScaler MPX** | Hardware application delivery controller providing load balancing, caching, and application security. |
| **A10 Thunder ADC** | High-performance appliances for load balancing, TLS acceleration, and DDoS protection. |

### Cloud-Managed Load Balancers

Cloud providers offer managed load balancing services that handle provisioning, scaling, and failover automatically.

| Name | Description |
|---|---|
| **AWS Elastic Load Balancing (ELB)** | Managed service offering Application (L7), Network (L4), Gateway (L3), and legacy Classic load balancers. |
| **Google Cloud Load Balancing** | Software-defined L4 and L7 load balancing with regional, cross-region, and global deployment options. |
| **Azure Load Balancer** | Managed L4 load balancer supporting zone-redundant and cross-region deployments. |
| **Cloudflare Load Balancing** | Global DNS-based and proxy-based load balancing with health monitoring and geographic traffic steering. |


## Load-Balancing Algorithms

Earlier, we saw that load balancers operate at different layers — Layer 7 distributes **per request**, Layer 4 distributes **per connection**, and Layer 3 distributes **per flow**. But regardless of the layer, the load balancer still needs a strategy to decide *which* backend server gets the next request, connection, or flow. That strategy is the **load-balancing algorithm**.

### Static vs. Dynamic Algorithms

Algorithms fall into two categories:

| Category | Behavior | Examples |
|---|---|---|
| **Static** | Uses fixed rules to distribute traffic. Does not consider real-time server state. | Round Robin, IP Hash, Consistent Hashing |
| **Dynamic** | Considers live server metrics (such as active connections or response time) to make routing decisions. | Least Connections, Least Response Time |

Static algorithms are simpler and more predictable. Dynamic algorithms adapt to changing conditions but require the load balancer to track backend state.

### Common Algorithms

The following algorithms are widely supported across load balancers, listed with static algorithms first:

| Algorithm | Category | Description |
|---|---|---|
| **Round Robin** | Static | Selects backend servers sequentially in a rotating order. Simple and effective when servers have similar capacity. |
| **IP Hash** | Static | Hashes the client's IP address to select a backend, ensuring the same client consistently reaches the same server. Common at Layer 4. |
| **Generic Hash** | Static | Like IP Hash, but hashes a user-defined key (such as request URI, cookie, or header) instead of only the client IP. |
| **Consistent Hashing** | Static | An improvement over simple hash-based algorithms. Uses a hash ring to minimize reassignment when servers are added or removed. |
| **Random** | Static | Selects a backend at random. Can be combined with additional selection criteria (e.g., pick two at random, choose the less loaded). |
| **Least Connections** | Dynamic | Selects the backend with the fewest active connections. Helps balance load when requests have varying processing times. |
| **Least Response Time** | Dynamic | Selects the backend with the lowest measured response time. Some implementations also factor in active connection count. Typically available at Layer 7. |

> **Note:** Most algorithms support **server weights**. When weights are configured, the algorithm distributes traffic proportionally — servers with higher weights receive more traffic. For example, Weighted Round Robin gives each server a share of requests proportional to its weight, and Weighted Least Connections selects the server with the lowest connections-to-weight ratio. Weights are useful when backend servers have different capacities.

The following animation illustrates how static and dynamic algorithms distribute requests differently:

<img src="../pics/load_balance_2.gif" alt="Static vs dynamic load balancing" width="500">

### Layer Suitability

Most algorithms are available across layers. However, some are more naturally suited to certain layers:

- **Layer 7** load balancers have access to request-level information, so they can use algorithms like **Least Response Time** that measure how quickly backends process individual requests.

- **Layer 4 and Layer 3** load balancers typically rely on connection or packet metadata, making hash-based algorithms (like **IP Hash** and **Consistent Hashing**) a common choice for maintaining flow affinity.

For Nginx-specific configuration of these algorithms, see [Nginx Load Balancing](18_nginx_load_balancing.md).


## Avoiding a Single Point of Failure

A single load balancer, even if robust, introduces a critical dependency — if it fails, the entire service becomes unreachable. To prevent this, production environments deploy multiple load balancers in a **redundant configuration**. Common high-availability (HA) strategies include:

### Active-Passive

Two or more load balancers are deployed, but only one is active at a time. The standby (passive) node monitors the active node and takes over if it fails — a process called **failover**.

<img src="../pics/HA-active-passive.png" alt="segment" width="250">

Both nodes share a **virtual IP address (VIP)**, which is owned by the active node. If the active node fails, the standby takes ownership of the VIP using a protocol such as **VRRP** (Virtual Router Redundancy Protocol) — a protocol that lets multiple servers share a single IP address, with one server active at a time. Clients continue using the same IP address without reconfiguration. However, existing connections may be interrupted during failover because VRRP does not synchronize TCP connection state between nodes.

**Example:** Nginx + [Keepalived](https://www.keepalived.org/) using VRRP to manage a shared virtual IP. Keepalived can also monitor application processes, interfaces, or scripts to trigger failover.

### Active-Active

Multiple load balancers handle traffic simultaneously. Traffic is distributed across them using techniques such as:

- **DNS-based steering** — DNS resolves to multiple load balancer IP addresses
- **BGP Anycast** — multiple instances share the same IP address, and the network routes clients to the nearest one
- **ECMP** (Equal-Cost Multi-Path routing) — the network distributes traffic across multiple equal-cost paths

If one load balancer fails, traffic is redirected to the remaining healthy instances. Existing connections to the failed instance may be interrupted depending on the detection and recovery mechanisms.

<img src="../pics/HA-active-active.png" alt="segment" width="250">

This approach provides both **redundancy** and **horizontal scalability** — you can add more load balancer instances to handle increased traffic.

### Cloud-Managed HA

Cloud providers offer managed load balancing services with built-in redundancy, health monitoring, and automatic failover. Depending on the service, the load balancer may expose a virtual IP address or a DNS endpoint backed by multiple distributed instances.

The provider manages the underlying infrastructure, while the user configures backend health checks, availability zones, and regional redundancy as needed.

**Examples:** AWS ELB (multi-AZ), Google Cloud Load Balancing, Azure Load Balancer (zone-redundant).

---

[← Previous: Nginx Domain Name Routing](16_nginx_domain_name_routing.md) | [Next: Nginx Load Balancing →](18_nginx_load_balancing.md)
