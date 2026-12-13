# Nginx Domain Name Routing

Domain name routing allows a single Nginx server to handle requests for multiple domains. When a browser visits `blog.example.com`, it sends a `Host: blog.example.com` header in the HTTP request. Nginx reads this header and matches it against the `server_name` directive in each `server` block to decide where to send the request.

This is called **virtual hosting** — one server, one IP address, multiple websites or applications.

The [Nginx Domain Name Routing](https://github.com/ManiAm/hypertext-transfer-protocol/blob/master/docs/25-nginx-domain-name-routing.md) guide in the HTTP series demonstrates this concept with **static files** — Nginx serves HTML pages directly from disk based on the domain name. This section builds on that foundation: instead of serving static files, Nginx acts as a **reverse proxy** and forwards each domain's requests to a separate Flask backend application. The routing mechanism is the same (`server_name` matching on the `Host` header), but the destination is a backend server instead of a local directory.


## Example

This example sets up Nginx with three Flask backend containers. Each domain — `server1.local`, `server2.local`, and `server3.local` — routes to a different backend application.

### Project Setup

Create a directory for your project:

```bash
mkdir nginx-domain-routing
cd nginx-domain-routing
```

Inside this directory, create the following files:

```text
nginx-domain-routing/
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
    container_name: nginx-domain-routing
    ports:
      - "8080:80"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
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

The setup has four services: an Nginx reverse proxy and three Flask backend applications. The Nginx container depends on `server1`, `server2`, and `server3`, ensuring the backends start first. All four containers are connected to the same bridge network. Nginx maps port 8080 on the host to port 80 inside the container.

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

The `/` endpoint returns the container's hostname (`server1`, `server2`, or `server3`). This makes it easy to verify which backend handled the request.

### Nginx Configuration

```nginx
# nginx.conf

server {
    listen 80;
    server_name server1.local;

    location / {
        proxy_pass http://server1:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}

server {
    listen 80;
    server_name server2.local;

    location / {
        proxy_pass http://server2:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}

server {
    listen 80;
    server_name server3.local;

    location / {
        proxy_pass http://server3:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}

# Default server — catches requests that don't match any server_name
server {
    listen 80 default_server;
    server_name _;

    location / {
        return 404 "Unknown Host\n";
    }
}
```

How it works:

- All four `server` blocks listen on port 80.
- When a request arrives, Nginx reads the `Host` header and finds the `server` block whose `server_name` matches.
- `server1.local` proxies to the `server1` Flask container, `server2.local` proxies to `server2`, and `server3.local` proxies to `server3`.
- The `proxy_set_header` directives forward the original `Host` header and client IP address to the backend.
- The `default_server` block catches any request whose `Host` header doesn't match any domain and returns `404`.

### Running the Example

Build and start the containers:

```bash
docker compose up --build -d
```

### Testing

There are two ways to test domain-based routing. Both work because Nginx only cares about the `Host` header in the HTTP request — not how the domain name was resolved.

#### Approach 1: Using the Host Header Directly

The quickest way to test. Send requests to `localhost` but set the `Host` header manually with `-H`:

```bash
curl -H "Host: server1.local" http://localhost:8080/
```

```text
Served by server1
```

```bash
curl -H "Host: server2.local" http://localhost:8080/
```

```text
Served by server2
```

```bash
curl -H "Host: server3.local" http://localhost:8080/
```

```text
Served by server3
```

This works because curl connects to `localhost:8080` (which reaches Nginx) and sends the specified `Host` header in the request. Nginx reads that header and routes to the matching `server` block. No DNS resolution is needed.

#### Approach 2: Using /etc/hosts

If you want to use the actual domain names in the URL (as a browser would), you need your system to resolve `server1.local`, `server2.local`, and `server3.local` to `127.0.0.1`. Add these lines to `/etc/hosts`:

```text
127.0.0.1 server1.local
127.0.0.1 server2.local
127.0.0.1 server3.local
```

Now you can use the domain names directly:

```bash
curl http://server1.local:8080/
```

```text
Served by server1
```

```bash
curl http://server2.local:8080/
```

```text
Served by server2
```

```bash
curl http://server3.local:8080/
```

```text
Served by server3
```

This is closer to what happens in the real world — DNS resolves the domain to the server's IP, the browser connects to that IP, and sends the domain name in the `Host` header. Nginx then routes based on that header.

#### Default Server (No Match)

A request with no matching `Host` header hits the `default_server` block:

```bash
curl http://localhost:8080/
```

```text
Unknown Host
```

All requests hit the same Nginx instance on the same port. The `Host` header is the only difference.

### Cleanup

Stop and remove the containers:

```bash
docker compose down
```

---

[← Previous: Reverse Proxy](15_reverse_proxy.md) | [Next: Load Balancing →](17_load_balancing.md)
