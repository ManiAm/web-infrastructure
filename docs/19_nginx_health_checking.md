# Nginx Health Checking and Failover

When a backend server crashes or becomes unresponsive, Nginx needs to detect the problem and stop sending traffic to it. This guide explains how Nginx detects failures, removes unhealthy servers, retries requests, and recovers servers once they come back. For load-balancing algorithms and upstream configuration, see [Nginx Load Balancing](18_nginx_load_balancing.md).


## Default Behavior

A common beginner question is: "If I set up load balancing with the basic config from the [previous guide](18_nginx_load_balancing.md), what happens when a backend server goes down? Does Nginx keep sending traffic to it?"

The answer is **no** — Nginx has built-in failure detection that is **always on by default**, even with no explicit health check configuration. Consider the basic config from the previous guide:

```nginx
upstream backend_servers {
    server server1:5000;
    server server2:5000;
    server server3:5000;
}
```

Even though no health check parameters are specified, Nginx applies these defaults to every server:

- `max_fails=1` — a single failed request marks the server as unavailable
- `fail_timeout=10s` — the server stays out of rotation for 10 seconds

This means if `server2` crashes, the first request that hits it will fail. Nginx marks `server2` as unavailable and stops sending traffic to it for 10 seconds. That first failed request is not lost — Nginx automatically retries it on another healthy server (see [Request Retry](#request-retry)), so the client typically does not see an error. After 10 seconds, Nginx gives `server2` another chance by routing a real client request to it — if it responds, it goes back into rotation; if not, the timer resets.

This built-in behavior is called **passive health checking**. The rest of this guide explains how it works in detail, how to tune it, and what additional failover features are available.


## Passive Health Checks

Passive health checking means Nginx learns about backend failures by observing what happens to real client requests — it does **not** send separate probe requests in the background (that would be [active health checking](#active-health-checks-nginx-plus), which requires NGINX Plus).

### How It Works

Two `upstream` parameters control passive health checking:

| Parameter      | Description |
|----------------|---|
| `max_fails`    | Number of unsuccessful attempts within the `fail_timeout` window before Nginx marks the server as unavailable. Default: `1`. |
| `fail_timeout` | Serves two purposes: (1) the time window in which `max_fails` failures must occur, and (2) how long the server stays out of rotation after being marked unavailable. Default: `10s`. |

```nginx
upstream backend {
    server server1:5000 max_fails=3 fail_timeout=15s;
    server server2:5000 max_fails=3 fail_timeout=15s;
}
```

With this configuration, Nginx marks a server as unavailable if 3 unsuccessful attempts occur within a 15-second window. The server then stays out of rotation for 15 seconds before Nginx gives it another chance.

<img src="../pics/passive.png" alt="segment" width="700">

### What Counts as a Failure

Not every error response counts as a failure for `max_fails`. The rules are determined by the [`proxy_next_upstream`](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_next_upstream) directive:

| Upstream Response | Counts as a Failure? |
|---|---|
| **Connection error** (server unreachable, connection refused) | Always |
| **Timeout** (connection or read timeout exceeded) | Always |
| **Invalid header** (empty or malformed response) | Always |
| **HTTP 500, 502, 503, 504, 429** | Only if explicitly listed in `proxy_next_upstream` |
| **HTTP 403, 404** | Never |

By default, `proxy_next_upstream` is set to `error timeout`, which means only connection errors and timeouts trigger the failure counter. A backend that returns HTTP 500 to every request will **not** be marked as unavailable unless you explicitly add `http_500`:

```nginx
proxy_next_upstream error timeout http_500 http_502 http_503 http_504;
```

> **Note:** `proxy_next_upstream` controls two things: (1) whether Nginx retries the current request on another server, and (2) what counts as a failure for `max_fails`. See [Request Retry](#request-retry) below.

### How Recovery Works

After `fail_timeout` expires, Nginx does **not** send a dedicated probe to the server. Instead, it routes the next real client request to the recovered server as a test. If the server responds successfully, it is marked as healthy and returns to normal rotation. If it fails again, the timer resets for another `fail_timeout` period.

This means recovery speed depends on traffic volume — if no client requests arrive, there is nothing to test the server with.

## Request Retry

When a request to a backend fails, Nginx does two things: (1) it increments the failure counter for `max_fails`, and (2) it can automatically retry the request on the **next** available server — so the client may never see the error.

This retry behavior is controlled by the same `proxy_next_upstream` directive discussed above. With its default value of `error timeout`, if Nginx cannot connect to a backend or the connection times out, it transparently retries the request on another server. The client only receives an error if **all** servers fail.

You can extend this to retry on HTTP error responses:

```nginx
proxy_next_upstream error timeout http_502 http_503;
```

Two additional directives limit how aggressively Nginx retries:

| Directive | Description | Default |
|---|---|---|
| `proxy_next_upstream_tries` | Maximum number of servers to try (including the first). `0` means no limit. | `0` |
| `proxy_next_upstream_timeout` | Maximum total time for all retry attempts. `0` means no limit. | `0` |

```nginx
location / {
    proxy_pass http://backend;
    proxy_next_upstream error timeout http_502;
    proxy_next_upstream_tries 3;
    proxy_next_upstream_timeout 10s;
}
```

> **Important:** Nginx can only retry a request if it has not yet started sending the response body to the client. If a timeout occurs mid-transfer, the error cannot be recovered.

> **Note:** By default, Nginx does not retry requests with non-idempotent HTTP methods (`POST`, `LOCK`, `PATCH`) after the request has been sent to a backend. Add `non_idempotent` to `proxy_next_upstream` to enable retries for these methods, but use this with caution — it can cause duplicate side effects.


## Backup Servers

A server marked with the `backup` parameter only receives traffic when **all** primary servers are unavailable. This provides a last-resort safety net.

```nginx
upstream backend {
    server server1:5000 max_fails=2 fail_timeout=10s;
    server server2:5000 max_fails=2 fail_timeout=10s;
    server server3:5000 backup;
}
```

In this configuration, `server3` sits idle during normal operation. If both `server1` and `server2` are marked as unavailable, Nginx automatically routes all traffic to `server3`.

> **Note:** The `backup` parameter cannot be used with `hash`, `ip_hash`, or `random` load-balancing methods. It works with Round Robin and Least Connections.


## Example

This hands-on example sets up Nginx with two primary Flask backends and one backup server, so you can observe passive health checking, failover, and recovery in action.

<img src="../pics/backup.png" alt="segment" width="650">

> **Note:** For simplicity, this example connects Nginx directly to Flask's built-in development server. In production, Flask should run behind a WSGI application server such as [Gunicorn](12_gunicorn.md) or uWSGI.

### Project Setup

Create a directory for your project:

    $ mkdir nginx-health-check
    $ cd nginx-health-check

Inside this directory, create the following files:

    nginx-health-check/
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
    container_name: nginx-health-check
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

The setup defines four services: an Nginx reverse proxy, two primary Flask backends (`server1`, `server2`), and one backup (`server3`). All containers share the same bridge network so they can communicate by hostname. Port 8080 on the host is mapped to port 80 inside the Nginx container.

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
    upstream backend {
        server server1:5000 max_fails=2 fail_timeout=10s;
        server server2:5000 max_fails=2 fail_timeout=10s;
        server server3:5000 backup;
    }

    server {
        listen 80;

        location / {
            proxy_pass http://backend;
            proxy_connect_timeout 2s;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }
    }
}
```

> **Note:** This example uses `worker_processes 1` and provides a complete `nginx.conf` (mounted to `/etc/nginx/nginx.conf`) so that round-robin distribution is clearly visible. With multiple workers, each worker maintains its own round-robin counter and keepalive connection pool, which can cause sequential requests to cluster on a single backend. The `proxy_connect_timeout 2s` setting ensures Nginx detects unreachable backends quickly instead of waiting the default 60 seconds.

#### Upstream Parameters

| Parameter | Description |
|---|---|
| `max_fails=2` | Nginx marks the server as unavailable after 2 unsuccessful attempts within the `fail_timeout` window. |
| `fail_timeout=10s` | Serves as both the failure counting window and the unavailability period. After being marked unavailable, the server is retried after 10 seconds. |
| `backup` | The server receives traffic only when all primary servers are unavailable. |

### Running the Example

Build and start the containers:

    $ docker compose up --build -d

### Observing Health Check Behavior

**Normal operation** — all servers healthy:

    $ for i in {1..6}; do curl -s http://localhost:8080; echo; done

    Served by server1
    Served by server2
    Served by server1
    Served by server2
    Served by server1
    Served by server2

Nginx distributes requests between the two primary servers using round-robin. The backup server (`server3`) is idle.

**Simulate a failure** — stop `server2`:

    $ docker stop server2

    $ for i in {1..6}; do curl -s http://localhost:8080; echo; done

    Served by server1
    Served by server1
    Served by server1
    Served by server1
    Served by server1
    Served by server1

After `server2` becomes unreachable and Nginx counts the required 2 failures (`max_fails=2`), all traffic goes to `server1`. Note that the first 1–2 requests to `server2` will fail, but Nginx retries them on `server1` (via `proxy_next_upstream`), so the client may not see any errors.

**Both primary servers down** — backup takes over:

    $ docker stop server1

    $ for i in {1..6}; do curl -s http://localhost:8080; echo; done

    Served by server3
    Served by server3
    Served by server3
    Served by server3
    Served by server3
    Served by server3

With both primary servers down, Nginx activates the backup server.

**Recovery** — restart the primary servers:

    $ docker start server1 server2

Wait for `fail_timeout` (10 seconds) to elapse, then test again:

    $ sleep 12
    $ for i in {1..6}; do curl -s http://localhost:8080; echo; done

    Served by server1
    Served by server2
    Served by server1
    Served by server2
    Served by server1
    Served by server2

After `fail_timeout` (10 seconds) expires, Nginx routes the next real client request to each recovered server as a test. Once they respond successfully, they are added back to the rotation and the backup server returns to standby.

### Cleanup

Stop and remove the containers:

    $ docker compose down


## Active Health Checks (NGINX Plus)

Everything above — passive health checks, request retry, backup servers, and the hands-on example — uses the open-source edition of Nginx. This section covers an NGINX Plus feature for reference.

The main limitation of passive health checking is that Nginx only discovers a failure when a real client request hits a bad server. Even though Nginx retries the request on another server, the initial attempt still adds latency. **Active health checks** solve this by sending probe requests to each backend on a schedule, independent of client traffic. This detects failures proactively and avoids routing even a single client request to a server that is already down.

```nginx
upstream backend {
    zone backend_zone 64k;
    server server1.example.com;
    server server2.example.com;
    server server3.example.com;

    health_check interval=5 fails=2 passes=2;
}
```

| Parameter | Description |
|---|---|
| `interval=5` | Send a health check probe every 5 seconds |
| `fails=2` | Mark as down after 2 consecutive failed probes |
| `passes=2` | Mark as up after 2 consecutive successful probes |

> **Note:** Active health checks are not available in the open-source edition. For open-source Nginx, you can use external monitoring tools or scripts to detect and handle unhealthy servers.

---

[← Previous: Load Balancing with Nginx](18_nginx_load_balancing.md) | [Next: Nginx Session Persistence →](20_nginx_session_persistence.md)
