# Nginx SSL/TLS Setup

This guide walks through setting up TLS termination with Nginx — the most common strategy where Nginx handles all TLS processing and backends receive plain HTTP. For an overview of TLS termination strategies (termination, bridging, and passthrough), see [SSL/TLS Termination](22_ssl_termination.md).

## Advantages

- **Centralized certificate management** — TLS certificates are configured in one place (the proxy) rather than on every backend server. This makes renewal and rotation simpler.

- **Performance offloading** — TLS handshakes and encryption/decryption are CPU-intensive. Offloading this work to the proxy frees backend servers to focus on application logic.

- **Simplified backends** — Backends just serve plain HTTP — no TLS configuration or certificate files needed.

- **Content inspection** — Because the proxy decrypts traffic, it can inspect, cache, compress, or modify HTTP content. This is not possible with TLS passthrough, where the proxy never sees the decrypted data.

## Trade-offs

- **Unencrypted internal traffic** — Traffic between the proxy and backend servers travels in plaintext. This is often acceptable when the proxy and backends are on the same host (communicating over a loopback interface) or on an appropriately secured private network. However, it does expose internal traffic to potential interception and may not satisfy security or compliance requirements. Use [TLS bridging](22_ssl_termination.md) when encryption is required on both network segments.

- **Single point of failure** — The proxy manages client-facing TLS credentials and processes all decrypted traffic, making it a critical component. If a single proxy instance goes down, all HTTPS traffic is affected. Running redundant proxy instances with load balancing mitigates this risk.

## Example

This example sets up Nginx with a self-signed TLS certificate in front of a Flask backend, so you can observe HTTPS termination in action — clients connect over HTTPS while the backend receives plain HTTP.

> **Note:** Self-signed certificates are for development and testing only. Browsers will show a security warning because the certificate is not issued by a trusted Certificate Authority (CA). For production, use certificates from a CA such as [Let's Encrypt](https://letsencrypt.org/).

> **Note:** For simplicity, this example connects Nginx directly to Flask's built-in development server. In production, Flask should run behind a WSGI application server such as [Gunicorn](12_gunicorn.md) or uWSGI.

### Project Setup

Create a directory for your project:

    $ mkdir nginx-ssl-termination
    $ cd nginx-ssl-termination

Inside this directory, create the following files:

    nginx-ssl-termination/
    ├── nginx.conf
    ├── server.crt
    ├── server.key
    ├── app.py
    ├── Dockerfile
    └── docker-compose.yml

### Self-Signed Certificate

Generate a self-signed certificate and private key:

    $ openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
        -keyout server.key -out server.crt \
        -subj "/CN=localhost"

This creates two files:

| File | Purpose |
|---|---|
| `server.crt` | The TLS certificate (public). Sent to clients during the TLS handshake. |
| `server.key` | The private key. Used by Nginx to decrypt traffic. Must be kept secure. |

### Docker Compose

```yaml
# docker-compose.yml

services:

  nginx:
    image: nginx:1.30.8
    container_name: nginx-ssl-termination
    ports:
      - "8443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
      - ./server.crt:/etc/nginx/ssl/server.crt:ro
      - ./server.key:/etc/nginx/ssl/server.key:ro
    depends_on:
      - flask-app
    networks:
      - my_network

  flask-app:
    build: .
    container_name: flask-app
    hostname: flask-app
    networks:
      - my_network

networks:
  my_network:
    driver: bridge
```

The setup has two services: an Nginx reverse proxy and a Flask backend. Nginx listens on port 443 (mapped to host port 8443) for HTTPS connections. The certificate and key files are mounted as read-only volumes. Both containers are connected to the same bridge network.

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

from flask import Flask, request

app = Flask(__name__)

@app.route('/')
def home():
    return (
        f"Backend received: {request.scheme} request\n"
        f"X-Forwarded-Proto: {request.headers.get('X-Forwarded-Proto', 'not set')}\n"
    )

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

The `/` endpoint reports the protocol it received (`http`) and the `X-Forwarded-Proto` header that Nginx sets. This lets you verify that the backend receives plain HTTP even though the client connected over HTTPS.

### Nginx Configuration

```nginx
# nginx.conf

server {
    listen 443 ssl;

    ssl_certificate     /etc/nginx/ssl/server.crt;
    ssl_certificate_key /etc/nginx/ssl/server.key;

    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_ciphers         HIGH:!aNULL:!MD5;

    location / {
        proxy_pass http://flask-app:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

How it works:

| Directive | Description |
|---|---|
| `listen 443 ssl` | Tells Nginx to listen on port 443 and enable SSL/TLS for this server block. |
| `ssl_certificate` | Path to the TLS certificate file. |
| `ssl_certificate_key` | Path to the private key file. |
| `ssl_protocols TLSv1.2 TLSv1.3` | Restricts TLS to version 1.2 and 1.3 only. Older versions (SSLv3, TLSv1.0, TLSv1.1) have known vulnerabilities. |
| `ssl_ciphers HIGH:!aNULL:!MD5` | Uses strong cipher suites and excludes weak ones (no anonymous authentication, no MD5). |
| `proxy_pass http://...` | Forwards the decrypted request to the Flask backend over plain HTTP — this is the termination. |
| `X-Forwarded-Proto $scheme` | Tells the backend that the original client request used HTTPS, so the application can generate correct URLs and enforce HTTPS policies. |

### Running the Example

Build and start the containers:

    $ docker compose up --build -d

### Observing SSL Termination

Send an HTTPS request using curl. The `-k` flag tells curl to accept the self-signed certificate:

    $ curl -k https://localhost:8443/

    Backend received: http request
    X-Forwarded-Proto: https

This confirms SSL termination is working:

- The **client** connected to Nginx over **HTTPS** (port 8443).
- **Nginx** decrypted the TLS traffic and forwarded it over **plain HTTP** to Flask.
- The **backend** received an `http` request, but the `X-Forwarded-Proto: https` header tells it the original client connection was encrypted.

You can also verify the TLS certificate details:

    $ curl -kv https://localhost:8443/ 2>&1 | grep -E "subject:|issuer:|expire"

    *  subject: CN=localhost
    *  issuer: CN=localhost
    *  expire date: ...

### HTTP to HTTPS Redirect (Optional)

In production, you typically want to redirect HTTP requests to HTTPS. Add a second server block to handle port 80:

```nginx
server {
    listen 80;
    return 301 https://$host$request_uri;
}
```

This returns a `301 Moved Permanently` redirect, instructing clients to retry the request using HTTPS.

### Cleanup

Stop and remove the containers:

    $ docker compose down

---

[← Previous: SSL/TLS Termination](22_ssl_termination.md) | [Next: Nginx Content Caching →](24_nginx_content_caching.md)
