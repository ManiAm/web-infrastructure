# Nginx Session Persistence

The load-balancing algorithms covered in [Nginx Load Balancing](18_nginx_load_balancing.md) — Round Robin, Least Connections, Random, and Least Time — distribute requests across backends without tracking which client goes where. Each new request can land on a different server.

This works well for **stateless** applications where any server can handle any request. But some applications store session state locally on the server — for example, login status, shopping cart contents, or form progress. If a user's subsequent requests are routed to different servers, their session data is lost on each hop. **Session persistence** solves this by ensuring the same client consistently reaches the same backend server across multiple requests.

> **Note:** The terms **session persistence**, **session affinity**, and **sticky sessions** are often used interchangeably in practice. Strictly speaking, *session affinity* (like IP Hash) is best-effort — the mapping may change when servers are added or removed. *Session persistence* (like cookie-based sticky sessions) is stronger — it encodes the specific backend identity, so the mapping survives server pool changes. This guide covers both approaches.

> **Tip:** If possible, avoid server-side session state entirely by using a shared session store (such as [Redis](https://redis.io/) or a database). When all backends read from the same store, any server can handle any request — eliminating the need for session persistence and simplifying scaling.


## Approaches

Nginx provides session persistence by reusing the same hash-based algorithms covered in the [load balancing guide](18_nginx_load_balancing.md). The idea is simple: pick something that identifies the client (their IP address, a cookie, etc.), hash it, and always send that hash to the same backend.

There are three options, from simplest to most robust:

### 1. IP Hash — Route by Client IP

```nginx
upstream backend {
    ip_hash;
    server server1:5000;
    server server2:5000;
}
```

The same client IP always reaches the same backend. This is the easiest to set up — no application changes needed. However, if many users share the same IP (e.g., behind a corporate firewall), they all land on the same backend, creating uneven load. For details on how the hashing works, see [IP Hash](18_nginx_load_balancing.md#2-ip-hash).

### 2. Cookie Hash — Route by Session Cookie

```nginx
upstream backend {
    hash $cookie_session;
    server server1:5000;
    server server2:5000;
}
```

Instead of the client IP, Nginx hashes a cookie value. Each user gets their own cookie, so each user maps to a specific backend — even if multiple users share the same IP. The application must set the cookie (e.g., a session ID) in its responses. For details on generic hashing, see [Generic Hash](18_nginx_load_balancing.md#3-generic-hash).

### 3. Cookie Hash with Consistent Hashing (Recommended)

```nginx
upstream backend {
    hash $cookie_session consistent;
    server server1:5000;
    server server2:5000;
}
```

Adding `consistent` uses a [consistent hash ring](18_nginx_load_balancing.md#4-consistent-hash) instead of simple modulo. The key difference: when you add or remove a server, only a small fraction of users are remapped to a different backend — everyone else stays on the same server. Without `consistent`, changing the server pool can reassign most users, breaking their sessions.

This is the **recommended approach** for production — it provides per-user persistence that works correctly behind NAT and survives server pool changes.

> **Note:** Nginx Plus adds `sticky cookie`, `sticky route`, and `sticky learn` directives, which provide more robust session persistence without depending on client IP or application-level cookies. The `sticky cookie` directive was also added to the open-source version in Nginx 1.29.6.


## Example

This example sets up Nginx with three Flask backends to demonstrate session persistence. You will see that without persistence, requests are spread across servers — and with `ip_hash` or `hash`, the same client consistently reaches the same backend.

> **Note:** For simplicity, this example connects Nginx directly to Flask's built-in development server. In production, Flask should run behind a WSGI application server such as [Gunicorn](12_gunicorn.md) or uWSGI.

### Project Setup

Create a directory for your project:

```bash
mkdir nginx-session-persistence
cd nginx-session-persistence
```

Inside this directory, create the following files:

```text
nginx-session-persistence/
├── nginx.conf
├── app.py
├── Dockerfile
└── docker-compose.yml
```

### Docker Compose

```yaml
# docker-compose.yml

services:

  nginx:
    image: nginx:1.30.8
    container_name: nginx-session-persistence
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

The setup defines four services: an Nginx reverse proxy and three Flask backends. All containers share the same bridge network so they can communicate by hostname. Port 8080 on the host is mapped to port 80 inside the Nginx container.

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

### Nginx Configuration

```nginx
# nginx.conf

worker_processes 1;

events {
    worker_connections 1024;
}

http {
    upstream backend {
        ip_hash;
        server server1:5000;
        server server2:5000;
        server server3:5000;
    }

    server {
        listen 80;

        location / {
            proxy_pass http://backend;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }
    }
}
```

The `ip_hash` directive ensures that all requests from the same client IP are routed to the same backend server.

### Running the Example

Build and start the containers:

```bash
docker compose up --build -d
```

### Observing Session Persistence

**With `ip_hash`** — all requests from the same client reach the same backend:

```bash
for i in {1..6}; do curl -s http://localhost:8080; echo; done
```

```text
Served by server1
Served by server1
Served by server1
Served by server1
Served by server1
Served by server1
```

Every request comes from the same client IP (`127.0.0.1`), so Nginx consistently routes them to the same backend.

**Without `ip_hash`** — for comparison, if you remove the `ip_hash` directive from `nginx.conf`, rebuild, and test again, you would see round-robin distribution:

```text
Served by server1
Served by server2
Served by server3
Served by server1
Served by server2
Served by server3
```

### Cookie-Based Persistence

You can also route based on a cookie value using the `hash` directive. Replace the `upstream` block in `nginx.conf` with:

```nginx
upstream backend {
    hash $cookie_session consistent;
    server server1:5000;
    server server2:5000;
    server server3:5000;
}
```

Now different session cookies map to different backends, but the same cookie always maps to the same backend:

```bash
curl -s -b "session=user-alice" http://localhost:8080
```

```text
Served by server1
```

```bash
curl -s -b "session=user-alice" http://localhost:8080
```

```text
Served by server1
```

```bash
curl -s -b "session=user-charlie" http://localhost:8080
```

```text
Served by server3
```

```bash
curl -s -b "session=user-charlie" http://localhost:8080
```

```text
Served by server3
```

Alice's requests consistently go to `server1`, and Charlie's requests consistently go to `server3`. This provides per-session persistence regardless of client IP, which works correctly when multiple users share the same IP address.

> **Note:** The specific server each cookie maps to depends on the consistent hash and the backend IPs assigned by Docker, so the exact server names may differ in your environment. The important thing is that the **same cookie always reaches the same server**.

> **Note:** For cookie-based persistence to work, the application must set the session cookie in its responses. In this simplified example, we pass the cookie manually with `-b` for demonstration purposes.

### Cleanup

Stop and remove the containers:

```bash
docker compose down
```

---

[← Previous: Nginx Health Checking and Failover](19_nginx_health_checking.md) | [Next: Nginx Rate Limiting →](21_nginx_rate_limiting.md)
