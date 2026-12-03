# Nginx Proxy Manager

[Nginx Proxy Manager](https://nginxproxymanager.com/) (NPM) is a web-based GUI for managing Nginx as a reverse proxy. Instead of editing `nginx.conf` files by hand — as covered in the previous guides — NPM provides a point-and-click interface for configuring proxy hosts, SSL certificates, and access control.

This is useful for teams or individuals who want the capabilities of Nginx (reverse proxying, SSL termination, domain-based routing) without writing configuration files manually.

> **Note:** Under the hood, NPM still runs Nginx. The GUI generates and manages the Nginx configuration automatically.

## Example

This example sets up NPM with three Flask backends, so you can configure domain-based routing through the web interface.

### Project Setup

Create a directory for your project:

    $ mkdir nginx-proxy-manager
    $ cd nginx-proxy-manager

Inside this directory, create the following files:

    nginx-proxy-manager/
    ├── app.py
    ├── Dockerfile
    └── docker-compose.yml

### Docker Compose

```yaml
# docker-compose.yml

services:

  npm:
    image: 'jc21/nginx-proxy-manager:latest'
    container_name: nginx-proxy-manager
    restart: unless-stopped
    ports:
      - "8080:80"
      - "443:443"
      - "81:81"
    volumes:
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt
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

The setup has four containers: NPM and three Flask backends, all on the same bridge network. NPM exposes three ports:

| Port | Purpose |
|---|---|
| `8080:80` | HTTP — where proxied requests are served |
| `443:443` | HTTPS — for SSL-terminated traffic |
| `81:81` | Admin UI — the NPM web interface |

The two volume mounts provide persistent storage:

- `./data` — stores NPM configuration and proxy host settings
- `./letsencrypt` — stores SSL certificates (used if you configure Let's Encrypt)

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

### Dockerfile

```dockerfile
# Dockerfile

FROM python:3.9

WORKDIR /app

COPY app.py .

RUN pip install flask

CMD ["python", "app.py"]
```

### Running the Example

Build and start the containers:

    $ docker compose up --build -d

### Accessing the Admin UI

Open the NPM dashboard in your browser:

    http://localhost:81

On first visit, NPM displays a setup wizard where you create your admin account by entering a name, email address, and password.

<img src="../pics/npm.jpg" alt="Nginx Proxy Manager dashboard" width="900">

### Host Types

Under the **Hosts** menu, NPM supports four host types:

| Host Type | Description | Use Case |
|---|---|---|
| **Proxy Hosts** | Routes traffic from a domain to a backend service (reverse proxy). | Hosting multiple web services behind a single IP. |
| **Redirection Hosts** | Redirects one domain to another (301 or 302). | Forwarding old domains to new ones, or enforcing HTTPS. |
| **Streams** | Configures TCP/UDP proxying for non-HTTP traffic. | Proxying databases, SSH, or other network services. |
| **404 Hosts** | Returns a custom error page for unrecognized domains. | Prevents exposing backend services when no proxy host matches. |

### Configuring Proxy Hosts

Add a proxy host for each backend server. Here is an example for `server1`:

<img src="../pics/npm_host.jpg" alt="NPM proxy host configuration for server1.local" width="500">

The key fields are:

- **Domain Names** — the hostname that clients will use (e.g., `server1.local`)
- **Forward Hostname / IP** — the backend container name (e.g., `server1`)
- **Forward Port** — the port the backend listens on (e.g., `5000`)

Repeat this for `server2.local → server2:5000` and `server3.local → server3:5000`.

### Setting Up Local DNS

For domain-based routing to work on your machine, the domain names need to resolve to `localhost`. Add these entries to your hosts file (`/etc/hosts` on Linux/macOS, `C:\Windows\System32\drivers\etc\hosts` on Windows):

    127.0.0.1 server1.local
    127.0.0.1 server2.local
    127.0.0.1 server3.local

This tells your operating system to route requests for these domains to your local machine, where NPM listens on port 8080.

### Testing

After configuring the proxy hosts and DNS entries, test that each domain routes to the correct backend:

    $ curl http://server1.local:8080
    Served by server1

    $ curl http://server2.local:8080
    Served by server2

    $ curl http://server3.local:8080
    Served by server3

### Load Balancing

NPM can perform basic load balancing using round-robin — you can configure multiple upstream servers for a single proxy host, and Nginx distributes requests across them. If a backend becomes unreachable, Nginx stops sending requests to it automatically (passive health checking).

However, NPM does not support active health checks (probing backends before sending traffic) or the advanced load-balancing algorithms covered in [Nginx Load Balancing](18_nginx_load_balancing.md). For those, you need to configure Nginx directly.

### SSL Certificates

NPM can automatically obtain and renew free SSL certificates from [Let's Encrypt](https://letsencrypt.org/) through its web interface — no command-line certificate management required. You can configure SSL per proxy host under the **SSL** tab when adding or editing a host.

For the concepts behind SSL/TLS termination, see [SSL/TLS Termination](22_ssl_termination.md).

### Cleanup

Stop and remove the containers:

    $ docker compose down

---

[← Previous: Nginx Backend Connection Management](26_nginx_backend_connections.md) | [Next: Web Applications vs Web Services →](28_web_apps_vs_services.md)
