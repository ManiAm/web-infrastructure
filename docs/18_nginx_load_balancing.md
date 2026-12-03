# Nginx Load Balancing

This guide covers how to configure load balancing in Nginx. For the general concepts behind load balancing — types, benefits, and algorithms — see [Load Balancing](17_load_balancing.md).


## NGINX Open Source vs. NGINX Plus

NGINX is available in two editions:

- **NGINX Open Source** (free) — provides core load-balancing algorithms: Round Robin, IP Hash, Generic Hash (with optional consistent hashing), Least Connections, Random, and Least Time (added in 1.31.0).

- **NGINX Plus** (commercial) — adds advanced features including active health checks, cookie-based sticky sessions, the `random two least_time` variant, real-time monitoring, and dynamic reconfiguration without restarts.

The examples in this guide use the open-source edition unless noted otherwise.


## Algorithm Overview

The following algorithms are available in open-source Nginx:

| Algorithm             | Directive              | Category | Use Case |
|-----------------------|------------------------|----------|----------|
| **Round Robin**       | *(default)*            | Static   | Even distribution across servers of similar capacity |
| **IP Hash**           | `ip_hash`              | Static   | Client-IP-based session affinity |
| **Generic Hash**      | `hash $key`            | Static   | Custom key-based routing (URI, cookie, header) |
| **Consistent Hash**   | `hash $key consistent` | Static   | Same as Generic Hash, but resilient to server pool changes |
| **Random**            | `random`               | Static   | Distributed environments with multiple load balancers |
| **Least Connections** | `least_conn`           | Dynamic  | Backends with varying request processing times |
| **Least Time**        | `least_time`           | Dynamic  | Route to the fastest-responding backend |

> **Note:** Cookie-based sticky sessions are a session affinity mechanism available in NGINX Plus. For details on session persistence configuration, see [Nginx Session Persistence](20_nginx_session_persistence.md).


## Algorithm Configuration

### Static Algorithms

Static algorithms use fixed rules to distribute traffic without considering real-time server state.

#### 1. Round Robin

Distributes requests sequentially across backend servers in a cyclic order. No directive is needed — this is the default when no algorithm is specified.

```nginx
upstream backend {
    server server1;
    server server2;
    server server3;
}
```

With three servers, requests are distributed: server1 → server2 → server3 → server1 → …

#### 2. IP Hash

Routes each client to the same backend based on a hash of the client's IP address. This provides a simple form of [session persistence](20_nginx_session_persistence.md) — as long as the server pool does not change, the same client always reaches the same backend.

```nginx
upstream backend {
    ip_hash;
    server server1;
    server server2;
    server server3;
}
```

**How it works:** For IPv4, Nginx hashes the first three octets of the client's IP address and maps the result to a backend using modulo:

```
server_index = hash(first_three_octets) % number_of_servers
```

For example, with client IP `192.168.1.25` and 3 servers, the hash of `192.168.1` might produce:

```
server_index = hash_value % 3 = 2  →  request goes to server3 (index 2)
```

As long as the server count stays the same, the same client IP always maps to the same backend.

**Limitations:**

- **NAT and shared IPs.** Since Nginx hashes only the first three octets, all clients on the same `/24` subnet — or behind the same NAT gateway (e.g., a corporate firewall) — map to the same backend. This can create uneven load distribution.

- **Server changes break mapping.** If a server is removed, the total server count changes, which shifts the modulo mapping and can reassign many clients to different backends.

To avoid the server-change problem, the [Nginx documentation](https://nginx.org/en/docs/http/ngx_http_upstream_module.html#ip_hash) recommends marking servers as `down` instead of removing them:

```nginx
upstream backend {
    ip_hash;
    server server1;
    server server2 down;
    server server3;
}
```

For a more resilient approach that handles server pool changes gracefully, see [Consistent Hash](#4-consistent-hash) below.

#### 3. Generic Hash

Selects a backend based on a hash of a user-defined key. The key can be any combination of Nginx variables — such as client IP, request URI, cookie, or header.

```nginx
upstream backend {
    hash $request_uri;
    server server1;
    server server2;
    server server3;
}
```

Common hash keys:

| Key | Variable | Use Case |
|---|---|---|
| Client IP | `$remote_addr` | Session affinity by IP (similar to `ip_hash` but supports consistent hashing) |
| Request URI | `$request_uri` | Cache-friendly routing — the same URL always reaches the same backend |
| Cookie value | `$cookie_sessionid` | Session affinity by application session ID |
| Custom header | `$http_x_session_id` | Session affinity using a custom header |

By default, Generic Hash uses simple modulo to map the hash to a server — the same approach as IP Hash. This means adding or removing a server can remap most keys to different backends. For a solution to this problem, see [Consistent Hash](#4-consistent-hash) below.

#### 4. Consistent Hash

Both IP Hash and Generic Hash use simple modulo by default — the hash value is divided by the number of servers, and the remainder determines which server handles the request. This works well as long as the server count stays the same. But if you add or remove a server, the remainder changes for most keys, and clients get reassigned to different backends. This breaks session persistence and invalidates caches.

Consistent hashing solves this problem. Instead of dividing by the server count, imagine the servers arranged around a circle ([hash ring](https://en.wikipedia.org/wiki/Consistent_hashing)). Each incoming key is also placed on the circle, and it goes to the nearest server clockwise. When a server is added or removed, only the keys nearest to that server move — everyone else stays on the same backend.

```nginx
upstream backend {
    hash $request_uri consistent;
    server server1;
    server server2;
    server server3;
}
```

Adding the `consistent` parameter to the `hash` directive enables this behavior. It works with any hash key and is the recommended choice for production environments where the server pool may change.

> **Note:** `consistent` is a parameter of the `hash` directive — it is not available with `ip_hash`. If you need consistent hashing by client IP, use `hash $remote_addr consistent` instead of `ip_hash`.

#### 5. Random

Selects a backend at random. When the optional `two` parameter is specified, Nginx first picks two servers at random, then chooses the better one based on a specified criterion — a technique known as the **power of two choices**.

```nginx
upstream backend {
    random two least_conn;
    server server1;
    server server2;
    server server3;
}
```

Selection criteria for the `two` parameter:

| Criterion | Description | Availability |
|---|---|---|
| `least_conn` | Picks the server with fewer active connections | Open Source (since 1.15.1) |
| `least_time=header` | Picks the server with the lower header response time | NGINX Plus only |
| `least_time=last_byte` | Picks the server with the lower full response time | NGINX Plus only |

> **Note:** The `random` directive and `random two least_conn` have been available in open-source Nginx since version 1.15.1. The `least_time` criterion for the `two` parameter remains NGINX Plus only, even though the standalone `least_time` directive was added to the open-source edition in 1.31.0.

### Dynamic Algorithms

Dynamic algorithms consider live server metrics to make routing decisions.

#### 1. Least Connections

Sends each new request to the backend with the fewest active connections. This is especially useful when requests have varying processing times, since it prevents slow requests from piling up on a single server.

```nginx
upstream backend {
    least_conn;
    server server1;
    server server2;
    server server3;
}
```

**How Nginx tracks connections:**

Nginx maintains an internal connection counter for each backend server. When a request is forwarded to a backend, the counter is incremented; when the response completes, it is decremented. When a new request arrives, `least_conn` compares these counters across all backends and picks the one with the lowest value. If multiple servers are tied, it falls back to weighted round-robin among them.

**Per-worker caveat:**

By default, each Nginx [worker process](https://github.com/ManiAm/hypertext-transfer-protocol/blob/main/docs/20-nginx-getting-started.md#nginx-process-architecture) maintains its own connection counters. This means worker 1 only sees the connections it handles, not those handled by worker 2. Under high traffic this usually balances out naturally, but for more accurate counting, add a `zone` directive to store counters in shared memory accessible to all workers:

```nginx
upstream backend {
    zone backend_zone 64k;
    least_conn;
    server server1;
    server server2;
    server server3;
}
```

#### 2. Least Time

Selects the backend with the lowest average response time and fewest active connections.

> **Note:** Prior to version 1.31.0, this directive was available only in NGINX Plus.

```nginx
upstream backend {
    least_time header;
    server server1;
    server server2;
    server server3;
}
```

The parameter after `least_time` specifies what is measured:

| Parameter | Measures |
|---|---|
| `header` | Time to receive the response header |
| `last_byte` | Time to receive the full response body |

**How Nginx tracks response times:**

Nginx maintains a running average response time for each backend using an **Exponentially Weighted Moving Average (EWMA)**. After every completed response, the average is updated with the formula `avg = new_value × 0.05 + avg × 0.95` — meaning each new measurement gets 5% weight while the prior average retains 95%. This ensures the average adapts to changing conditions without being thrown off by a single slow response. The first response from a backend initializes the average directly.

**How the best server is selected:**

When a new request arrives, Nginx computes an estimated processing time for each backend: `ETA = avg_response_time × (1 + active_connections)`. The reasoning is that a server with 3 active connections will take roughly 4× its average response time to finish a new request, since the new request effectively queues behind the existing ones. Response times are rounded up to 20 ms buckets, so servers within 20 ms of each other are treated as equally fast and ties are broken by weighted round-robin. If a server's average exceeds 5,000 ms, it is capped — at that point, `least_time` effectively falls back to `least_conn` behavior.

**Per-worker caveat:**

Like `least_conn`, response time averages and connection counters are per-worker by default. Add a `zone` directive to store them in shared memory for more accurate selection across workers:

```nginx
upstream backend {
    zone backend_zone 64k;
    least_time header;
    server server1;
    server server2;
    server server3;
}
```


## Server Weights

Weights control the proportion of traffic each server receives. A higher weight means more traffic. The default weight is `1`.

Weights can be combined with Round Robin, Least Connections, and Random:

### Weighted Round Robin

```nginx
upstream backend {
    server server1 weight=3;
    server server2 weight=2;
    server server3 weight=1;
}
```

Out of every 6 requests: `server1` receives 3 (50%), `server2` receives 2 (33%), and `server3` receives 1 (17%).

### Weighted Least Connections

```nginx
upstream backend {
    least_conn;
    server server1 weight=3;
    server server2 weight=2;
    server server3 weight=1;
}
```

When two servers have the same number of active connections, the server with the higher weight is preferred.

### Weighted Random

```nginx
upstream backend {
    random two least_conn;
    server server1 weight=3;
    server server2 weight=2;
    server server3 weight=1;
}
```

Higher-weighted servers are selected more frequently during the random selection.


## Example

This hands-on example sets up a load-balanced environment using Nginx and three Flask backend servers, so you can observe round-robin distribution in action.

<img src="../pics/nginx-rr-example.png" alt="segment" width="650">

> **Note:** For simplicity, this example connects Nginx directly to Flask's built-in development server. In production, Flask should run behind a WSGI application server such as [Gunicorn](12_gunicorn.md) or uWSGI.

### Project Setup

Create a directory for your project:

    $ mkdir nginx-load-balance
    $ cd nginx-load-balance

Inside this directory, create the following files:

    nginx-load-balance/
    ├── nginx.conf
    ├── app.py
    ├── Dockerfile
    └── docker-compose.yml

### Docker Compose

```yaml
# docker-compose.yml

services:

  nginx:
    image: nginx:1.30.8
    container_name: nginx-load-balancer
    ports:
      - "8080:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - server1
      - server2
      - server3
    networks:
      - my_network

  server1:
    build: .
    container_name: server1
    hostname: server1
    networks:
      - my_network

  server2:
    build: .
    container_name: server2
    hostname: server2
    networks:
      - my_network

  server3:
    build: .
    container_name: server3
    hostname: server3
    networks:
      - my_network

networks:
  my_network:
    driver: bridge
```

The setup defines four services: an Nginx reverse proxy and three Flask backends. The `depends_on` entries ensure the backends start before Nginx. All containers share the same bridge network so they can communicate by hostname. Port 8080 on the host is mapped to port 80 inside the Nginx container.

### Dockerfile

```dockerfile
# Dockerfile

FROM python:3.9

WORKDIR /app

COPY app.py .

RUN pip install flask

CMD ["python", "app.py"]
```

### Application File

```python
# app.py

from flask import Flask
import socket

app = Flask(__name__)

@app.route('/')
def home():
    return f"Served by {socket.gethostname()}"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

The `/` endpoint returns the container's hostname, making it easy to see which backend handled each request.

### Nginx Configuration

```nginx
# nginx.conf

worker_processes 1;

events {
    worker_connections 1024;
}

http {
    upstream backend_servers {
        server server1:5000;
        server server2:5000;
        server server3:5000;
    }

    server {
        listen 80;

        location / {
            proxy_pass http://backend_servers;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }
    }
}
```

> **Note:** This example uses `worker_processes 1` and provides a complete `nginx.conf` (mounted to `/etc/nginx/nginx.conf`) so that round-robin distribution is clearly visible. With multiple workers, each worker maintains its own round-robin counter and upstream keepalive connection pool (enabled by default since Nginx 1.29.7), which can cause sequential requests to cluster on a single backend. Production deployments typically use `worker_processes auto` to match the number of CPU cores.

The `upstream` block defines three backend servers. Because no algorithm directive is specified, Nginx uses **round-robin** by default — distributing requests sequentially across all three servers.

> **Note:** Even with this basic configuration, Nginx has built-in failure detection: if a backend goes down, Nginx automatically stops sending traffic to it. See [Nginx Health Checking and Failover](19_nginx_health_checking.md) for details.

### Running the Example

Build and start the containers:

    $ docker compose up --build -d

### Observing Load Balancing

Send multiple requests in a loop:

    $ for i in {1..10}; do curl -s http://localhost:8080; echo; done

    Served by server1
    Served by server2
    Served by server3
    Served by server1
    Served by server2
    Served by server3
    Served by server1
    Served by server2
    Served by server3
    Served by server1

Nginx distributes requests across the three backends in round-robin order — each server receives roughly the same number of requests.

### Cleanup

Stop and remove the containers:

    $ docker compose down

---

[← Previous: Load Balancing](17_load_balancing.md) | [Next: Nginx Health Checking and Failover →](19_nginx_health_checking.md)
