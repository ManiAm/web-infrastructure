# Nginx Content Caching

Content caching allows a reverse proxy to store backend responses and serve them directly on repeat requests, avoiding unnecessary round trips to the backend. This reduces latency, lowers backend load, and improves scalability.

The [HTTP Caching](https://github.com/ManiAm/hypertext-transfer-protocol/blob/master/docs/10-http-caching.md) guide covers the HTTP caching model — how `Cache-Control` headers, validators like `ETag` and `Last-Modified`, and freshness rules govern caching across the HTTP chain. It includes a section on [server-side caching](https://github.com/ManiAm/hypertext-transfer-protocol/blob/master/docs/10-http-caching.md#server-cache), which describes how a reverse proxy stores and reuses backend responses. This section demonstrates how to configure that capability in Nginx using its `proxy_cache` module.


## How It Works

When proxy caching is enabled, Nginx saves copies of backend responses to disk. On subsequent requests for the same resource, Nginx serves the cached copy directly — without contacting the backend server. This reduces backend load, decreases response latency, and improves overall scalability.

Each cached entry is stored as a file on disk and identified by a **cache key**. Metadata for fast lookups is kept in a shared memory zone — a region of memory that all Nginx worker processes can access.

Nginx respects standard HTTP caching headers (`Cache-Control`, `Expires`, etc.) by default. These headers tell Nginx whether a response is cacheable and for how long. However, this behavior can be overridden through Nginx configuration directives, as shown in the example below.

### Cache Key

Nginx needs a way to look up whether it already has a cached copy for a given request. It does this by computing a **cache key** — a string that uniquely identifies the request. If two requests produce the same key, Nginx treats them as the same resource and serves the same cached response. By default, the key is built from three Nginx variables:

| Variable | Meaning | Example value |
|---|---|---|
| `$scheme` | The protocol | `http` or `https` |
| `$proxy_host` | The upstream server name from `proxy_pass` | `flask-app:5000` |
| `$request_uri` | The full path and query string | `/api/products?page=2` |

So a request to `http://flask-app:5000/api/products?page=2` produces the key `httpflask-app:5000/api/products?page=2`. Any future request that produces the same key will receive the cached response.

This default works well for public content where every visitor sees the same page. However, it can cause incorrect behavior when the backend returns different content based on information that is **not** part of the URL:

- **User-specific content leaking to other users.** The default key does not include cookies or session identifiers. If the backend returns personalized content (e.g., a user dashboard), the first user's response gets cached and then served to every other user who requests the same URL.

- **Virtual host collisions.** The default key uses `$proxy_host` (the upstream name), not the actual domain the client requested. If two different websites — say `site-a.com` and `site-b.com` — both proxy to the same backend, a page cached for one site could be served to visitors of the other.

The general rule is: **if a request attribute changes what the backend returns, it belongs in the cache key**.

You can customize the key with the `proxy_cache_key` directive. For example, adding `$host` separates entries by domain name, and adding `$cookie_sessionid` separates entries by user session. For personalized or authenticated responses, it is usually better to skip caching entirely by having the backend send `Cache-Control: private` or `no-store`.


## What Gets Cached

Proxy caching is most effective for responses that are identical across multiple requests:

- **Static content served through the backend** — images, CSS, JavaScript, and media files that the backend delivers (as opposed to files Nginx serves directly from disk).

- **Infrequently changing API responses** — product listings, blog posts, search results, or other data that remains stable for seconds to minutes.

Nginx does **not** cache the following by default:

- Responses with `Cache-Control: no-store`, `Cache-Control: private`, or an `Authorization` header.
- Responses to request methods other than `GET` and `HEAD`.

> **Note:** These defaults can be overridden with directives like `proxy_ignore_headers` and `proxy_cache_methods`, but doing so requires careful consideration of correctness.


## Example

This example sets up Nginx as a caching reverse proxy in front of a Flask application, so you can observe cache `MISS`, `HIT`, and `EXPIRED` behavior.

<img src="../pics/content_caching.png" alt="segment" width="600">

> **Note:** For simplicity, this example connects Nginx directly to Flask's built-in development server. In production, Flask should run behind a WSGI application server such as [Gunicorn](12_gunicorn.md) or uWSGI. The application server manages worker processes, handles concurrency, and provides the reliability that Flask's development server is not designed for. The caching configuration shown here remains the same regardless of which application server is used.

### Project Setup

Create a directory for your project:

    $ mkdir nginx-caching
    $ cd nginx-caching

Inside this directory, create the following files:

    nginx-caching/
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
    container_name: nginx-caching
    ports:
      - "8080:80"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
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

The setup has two services: an Nginx reverse proxy and a Flask backend application. The Nginx container depends on `flask-app`, ensuring the backend starts first. Both containers are connected to the same bridge network. Nginx maps port 8080 on the host to port 80 inside the container.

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
from datetime import datetime

app = Flask(__name__)

@app.route('/api/time')
def current_time():
    return f"Server time: {datetime.now().strftime('%H:%M:%S')}"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

The `/api/time` endpoint returns the current server time. This makes it easy to verify whether Nginx is serving a cached response — if the timestamp stays the same across multiple requests, the response is being served from cache.

### Nginx Configuration

```nginx
# nginx.conf

proxy_cache_path /var/cache/nginx
                 levels=1:2
                 keys_zone=my_cache:10m
                 max_size=100m
                 inactive=5m
                 use_temp_path=off;

server {
    listen 80;

    location /api/ {
        proxy_pass http://flask-app:5000;

        proxy_cache my_cache;
        proxy_cache_valid 200 10s;
        add_header X-Cache-Status $upstream_cache_status;
    }
}
```

> **Note:** This example uses a 10-second cache duration (`10s`) instead of 10 minutes so you can quickly observe the full `MISS` → `HIT` → `EXPIRED` cycle without waiting.

#### `proxy_cache_path` Parameters

| Parameter | Description |
|---|---|
| `/var/cache/nginx` | Directory where cached files are stored on disk. |
| `levels=1:2` | Subdirectory structure for cache files. `1:2` creates a two-level hierarchy (e.g., `/var/cache/nginx/a/1b/...`) to avoid placing too many files in a single directory. |
| `keys_zone=my_cache:10m` | Defines a shared memory zone named `my_cache` with 10 MB for storing cache keys and metadata. This enables fast lookups without reading from disk. |
| `max_size=100m` | Maximum total size of cached files on disk. When exceeded, Nginx evicts the least recently used entries. |
| `inactive=5m` | Removes cached entries that have not been accessed within 5 minutes, regardless of whether they have expired. |
| `use_temp_path=off` | Writes cached files directly to the cache directory instead of using a temporary path first, reducing unnecessary disk I/O. |

#### Location Directives

| Directive | Description |
|---|---|
| `proxy_cache my_cache` | Enables caching for this location using the `my_cache` zone defined above. |
| `proxy_cache_valid 200 10s` | Caches responses with a `200` status code for 10 seconds. Multiple status codes can be specified (e.g., `proxy_cache_valid 200 302 10m;`). |
| `add_header X-Cache-Status ...` | Adds a response header showing the cache result — `MISS`, `HIT`, `EXPIRED`, etc. Useful for debugging and verification. |

### Running the Example

Build and start the containers:

    $ docker compose up --build -d

### Observing Cache Behavior

The `X-Cache-Status` response header shows whether Nginx served the response from cache or from the backend.

**First request** — cache is empty:

    $ curl -s -D - http://localhost:8080/api/time

    HTTP/1.1 200 OK
    X-Cache-Status: MISS

    Server time: 14:30:05

Nginx forwarded the request to Flask, stored the response on disk, and returned it to the client.

**Second request** — within 10 seconds:

    $ curl -s -D - http://localhost:8080/api/time

    HTTP/1.1 200 OK
    X-Cache-Status: HIT

    Server time: 14:30:05

Nginx served the cached copy directly. Notice the time is identical — Flask was never contacted.

**After 10 seconds** — cache has expired:

    $ sleep 11
    $ curl -s -D - http://localhost:8080/api/time

    HTTP/1.1 200 OK
    X-Cache-Status: EXPIRED

    Server time: 14:30:16

The cached entry expired. Nginx forwarded the request to Flask again and cached the fresh response.

### Cleanup

Stop and remove the containers:

    $ docker compose down

---

[← Previous: Nginx SSL/TLS Setup](23_nginx_ssl_termination.md) | [Next: Nginx Proxy Buffering →](25_nginx_proxy_buffering.md)
