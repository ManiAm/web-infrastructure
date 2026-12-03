# Nginx Backend Connection Management

By default, Nginx opens a new TCP connection to the backend for every proxied request and closes it after the response is received. Under high traffic, this creates significant overhead — each new connection requires a TCP handshake (a back-and-forth exchange to establish the connection), and the constant open/close cycle wastes resources on both Nginx and the backend.

The `keepalive` directive solves this by letting Nginx maintain a pool of persistent connections to backend servers. Instead of opening a fresh connection for every request, Nginx reuses connections that are already established, eliminating the per-request handshake overhead.

This guide covers keepalive directives, configuration, and a hands-on example with graceful connection draining. For more context on where connection management fits among other reverse proxy capabilities, see [Reverse Proxy — Connection Management](15_reverse_proxy.md#4-connection-management). For load-balancing algorithms and upstream configuration, see [Nginx Load Balancing](18_nginx_load_balancing.md).


## How It Works

### Connection Reuse with Keepalive

When the `keepalive` directive is set in an `upstream` block, Nginx maintains a pool of idle connections to the backend. After a request completes, instead of closing the connection, Nginx returns it to the pool. The next request to that backend reuses the existing connection rather than opening a new one.

For keepalive to work, two additional directives are required in the `location` block:

- `proxy_http_version 1.1` — Backend connections must use HTTP/1.1 (the default HTTP/1.0 closes connections after each response).
- `proxy_set_header Connection ""` — Removes the default `Connection: close` header so the connection stays open.

| Directive | Context | Description |
|---|---|---|
| `keepalive N` | `upstream` | Maximum number of idle keepalive connections to backend servers preserved per Nginx worker process. This is **not** a limit on total connections — it controls how many idle connections are kept alive in the pool. |
| `keepalive_time` | `upstream` | Maximum **total lifetime** of a keepalive connection, regardless of whether it is active or idle. After this time, the connection is closed once the current request completes. Default: `1h`. |
| `keepalive_timeout` | `upstream` | Maximum **idle time** — how long an unused connection can sit in the pool before being closed. Default: `60s`. |
| `keepalive_requests` | `upstream` | Maximum number of requests that can be served through a single keepalive connection before it is closed. Default: `1000`. |

### How the Pool Works

Nginx runs multiple **worker processes** to handle requests in parallel (the number is set by the `worker_processes` directive). Each worker maintains its own independent connection pool. If `keepalive 16` is set and Nginx has 4 workers, up to 64 idle connections can be maintained in total (16 per worker). When a request arrives:

1. Nginx checks the pool for an idle connection to the target backend.
2. If one exists, it is reused — no TCP handshake needed.
3. If the pool is empty, a new connection is opened.
4. After the response is received, the connection returns to the pool if the pool is not full; otherwise, it is closed.

### Graceful Connection Draining

When a backend server needs to be taken out of rotation for maintenance or an upgrade, you want existing requests to finish before the server is removed — this is called **connection draining**.

**Nginx open-source approach:**

1. Mark the server as `down` in the upstream block:

    ```nginx
    upstream backend {
        server server1:5000;
        server server2:5000 down;
        server server3:5000;
    }
    ```

2. Reload Nginx:

    ```
    $ nginx -s reload
    ```

    During reload, Nginx spawns new worker processes with the updated configuration (which excludes `server2` from the rotation) while old worker processes continue serving in-flight requests until they complete. This provides a graceful transition — no requests are dropped.

> **Note:** Nginx Plus provides a `drain` parameter that stops new sessions from being assigned to a server while letting existing sessions complete, without requiring a configuration change or reload. This can be managed dynamically via the Nginx Plus API.


## Example

This example sets up Nginx with three Flask backends running behind [Gunicorn](12_gunicorn.md) and demonstrates connection reuse using the `keepalive` directive. The Nginx access log includes upstream connection timing so you can observe the difference.

> **Note:** This example uses Gunicorn rather than Flask's built-in development server because the dev server sends `Connection: close` on every response, which prevents backend keepalive from working. Gunicorn with `--keep-alive` properly maintains persistent connections.

### Project Setup

Create a directory for your project:

    $ mkdir nginx-backend-connections
    $ cd nginx-backend-connections

Inside this directory, create the following files:

    nginx-backend-connections/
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
    container_name: nginx-backend-connections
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

The setup has four services: an Nginx reverse proxy and three Flask backends. All containers are connected to the same bridge network. Nginx maps port 8080 on the host to port 80 inside the container.

### Dockerfile

```dockerfile
# Dockerfile

FROM python:3.9

WORKDIR /app

COPY app.py .

RUN pip install flask gunicorn

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--keep-alive", "30", "--worker-class", "gthread", "--threads", "4", "app:app"]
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

### Nginx Configuration

```nginx
# nginx.conf

worker_processes 1;

events {
    worker_connections 1024;
}

http {
    log_format upstream_log '$remote_addr [$time_local] "$request" $status '
                            'upstream=$upstream_addr '
                            'connect=$upstream_connect_time '
                            'response=$upstream_response_time';

    upstream backend {
        server server1:5000;
        server server2:5000;
        server server3:5000;

        keepalive 16;
    }

    server {
        listen 80;

        access_log /var/log/nginx/access.log upstream_log;

        location / {
            proxy_pass http://backend;
            proxy_http_version 1.1;
            proxy_set_header Connection "";
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }

        location /nginx_status {
            stub_status;
        }
    }
}
```

#### Why `worker_processes 1`?

This example uses a single Nginx worker so that the round-robin distribution and connection reuse patterns are clearly visible. With multiple workers, each worker maintains its own round-robin counter and keepalive pool, which makes the output harder to follow in a demo. In production, `worker_processes auto` is typical.

#### Upstream Directives

| Directive | Description |
|---|---|
| `keepalive 16` | Maintains up to 16 idle backend connections per Nginx worker process. |

#### Location Directives

| Directive | Description |
|---|---|
| `proxy_http_version 1.1` | Uses HTTP/1.1 for backend connections, which supports persistent connections. The default HTTP/1.0 closes connections after each response. |
| `proxy_set_header Connection ""` | Clears the `Connection` header to prevent Nginx from sending `Connection: close` to the backend. |
| `stub_status` | Exposes basic Nginx connection metrics at `/nginx_status`. |

#### Custom Log Format

The `upstream_log` format records `$upstream_connect_time` (time spent establishing the backend connection) and `$upstream_response_time` (total time waiting for the backend response). Reused connections show a connect time of `0.000`, while new connections show a small positive value.

### Running the Example

Build and start the containers:

    $ docker compose up --build -d

### Observing Connection Reuse

**Send multiple requests:**

    $ for i in {1..10}; do curl -s http://localhost:8080; echo; done

**Check the Nginx access log:**

    $ docker logs nginx-backend-connections

    172.20.0.1 [...] "GET / HTTP/1.1" 200 upstream=172.20.0.3:5000 connect=0.001 response=0.004
    172.20.0.1 [...] "GET / HTTP/1.1" 200 upstream=172.20.0.4:5000 connect=0.001 response=0.003
    172.20.0.1 [...] "GET / HTTP/1.1" 200 upstream=172.20.0.5:5000 connect=0.001 response=0.003
    172.20.0.1 [...] "GET / HTTP/1.1" 200 upstream=172.20.0.3:5000 connect=0.000 response=0.002
    172.20.0.1 [...] "GET / HTTP/1.1" 200 upstream=172.20.0.4:5000 connect=0.000 response=0.002
    ...

The first request to each backend shows a small connect time (a new TCP connection was established). Subsequent requests to the same backend show `connect=0.000`, indicating the connection was reused from the keepalive pool.

**Check connection metrics:**

    $ curl -s http://localhost:8080/nginx_status

    Active connections: 1
    server accepts handled requests
     11 11 11
    Reading: 0 Writing: 1 Waiting: 0

> **Note:** The `stub_status` module tracks **client-side** connections (between clients and Nginx), not backend keepalive connections. The `Waiting` count shows idle client connections, so it is `0` after the curl requests finish. Backend keepalive connections are managed internally — you can verify they exist by checking that subsequent requests show `connect=0.000` in the access log.

### Cleanup

Stop and remove the containers:

    $ docker compose down

---

[← Previous: Nginx Proxy Buffering](25_nginx_proxy_buffering.md) | [Next: Nginx Proxy Manager →](27_nginx_proxy_manager.md)
