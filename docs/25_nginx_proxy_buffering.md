# Nginx Proxy Buffering

When Nginx proxies a request to a backend, data flows in two directions: the **request body** from the client to the backend, and the **response body** from the backend to the client. By default, Nginx **buffers** both — meaning it reads the entire body into memory (and optionally to disk) before forwarding it to the other side, rather than passing data through byte by byte.

Why does this matter? Clients and backends often operate at very different speeds. A mobile client on a slow network might take seconds to receive a response that the backend produced in milliseconds. Without buffering, the backend worker would be tied up waiting for the slow client to finish receiving data. With buffering, Nginx absorbs the response immediately, frees the backend worker, and delivers the data to the client at whatever speed the client can handle.

This is particularly beneficial when Nginx sits in front of application servers like [Gunicorn](12_gunicorn.md) with synchronous workers, where each worker handles only one request at a time. The faster a backend worker is released, the sooner it can serve another request. For more context on where buffering fits among other reverse proxy capabilities, see [Reverse Proxy — Performance Optimization](15_reverse_proxy.md#3-performance-optimization).

<img src="../pics/buffering.png" alt="segment" width="750">

## How It Works

### Response Buffering

With `proxy_buffering on` (the default), Nginx reads the entire backend response into memory buffers. If the response exceeds the buffer capacity, the overflow is written to a temporary file on disk. Once the response is fully received, the backend connection is freed and Nginx delivers the data to the client at whatever speed the client can accept.

With `proxy_buffering off`, Nginx passes each chunk of the backend response to the client as it arrives. The backend connection remains open until the entire response has been transmitted to the client.

| Directive | Description |
|---|---|
| `proxy_buffering on\|off` | Enables or disables response buffering. Default: `on`. |
| `proxy_buffer_size` | Size of the buffer for the **first part** of the response (typically the headers). Default: `4k` or `8k` (platform-dependent). |
| `proxy_buffers` | Number and size of buffers for the response body. Default: `8 4k` or `8 8k`. |
| `proxy_busy_buffers_size` | Maximum size of buffers that can be sending data to the client while Nginx is still reading from the backend. Default: twice `proxy_buffer_size`. |
| `proxy_max_temp_file_size` | Maximum size of temporary files used when the response exceeds buffer capacity. Default: `1024m`. Set to `0` to disable temp files. |

### Request Buffering

With `proxy_request_buffering on` (the default), Nginx reads the entire client request body before forwarding it to the backend. This prevents slow client uploads from tying up a backend worker.

With `proxy_request_buffering off`, Nginx begins forwarding the request body to the backend as soon as it starts arriving. This is useful for large file uploads where you want the backend to begin processing immediately.

| Directive | Description |
|---|---|
| `proxy_request_buffering on\|off` | Enables or disables request body buffering. Default: `on`. |
| `client_body_buffer_size` | Size of the buffer for reading the client request body. Default: `8k` or `16k`. |
| `client_max_body_size` | Maximum allowed size of the client request body. Default: `1m`. Requests exceeding this limit receive a `413 Request Entity Too Large` error. |

### When to Disable Buffering

Buffering should be disabled for responses that are meant to be delivered incrementally:

- **Server-Sent Events (SSE)** — a technique where the server pushes updates to the client over a long-lived HTTP connection (e.g., live notifications, stock tickers).
- **Streaming responses** — the backend generates data progressively over time rather than all at once (e.g., log tailing, real-time feeds).
- **Long-polling** — the client sends a request and the server holds the connection open until new data is available, then responds (e.g., chat applications).

> **Tip:** The backend can also disable buffering on a per-response basis by sending the `X-Accel-Buffering: no` header. When Nginx sees this header, it disables buffering for that specific response — even if `proxy_buffering on` is set in the configuration. This is useful when most responses should be buffered, but specific endpoints (e.g., a streaming API) should not.


## Example

This example sets up Nginx in front of a Flask application that has both a normal endpoint and a streaming endpoint. You can observe how buffering affects the delivery of streaming responses.

> **Note:** For simplicity, this example connects Nginx directly to Flask's built-in development server. In production, Flask should run behind a WSGI application server such as [Gunicorn](12_gunicorn.md) or uWSGI.

### Project Setup

Create a directory for your project:

    $ mkdir nginx-buffering
    $ cd nginx-buffering

Inside this directory, create the following files:

    nginx-buffering/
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
    container_name: nginx-buffering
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

The setup has two services: an Nginx reverse proxy and a Flask backend. Nginx maps port 8080 on the host to port 80 inside the container.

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

from flask import Flask, Response
import socket
import time

app = Flask(__name__)

@app.route('/api/data')
def data():
    return f"Instant response from {socket.gethostname()}\n"

@app.route('/api/stream')
def stream():
    def generate():
        for i in range(5):
            yield f"chunk {i} from {socket.gethostname()}\n"
            time.sleep(1)
    return Response(generate(), mimetype='text/plain')

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

The application has two endpoints:

- `/api/data` — returns a response instantly.
- `/api/stream` — returns five chunks with a 1-second delay between each, simulating a streaming response.

### Nginx Configuration

```nginx
# nginx.conf

server {
    listen 80;

    # Normal endpoint — buffering enabled (default)
    location /api/data {
        proxy_pass http://flask-app:5000;
        proxy_buffer_size 8k;
        proxy_buffers 4 8k;
    }

    # Streaming endpoint — buffering disabled
    location /api/stream {
        proxy_pass http://flask-app:5000;
        proxy_buffering off;
    }
}
```

#### Buffering Directives

| Directive | Description |
|---|---|
| `proxy_buffer_size 8k` | Allocates 8 KB for the first part of the response (headers). |
| `proxy_buffers 4 8k` | Allocates four 8 KB buffers for the response body (32 KB total). |
| `proxy_buffering off` | Disables buffering — data is passed to the client as it arrives from the backend. |

### Running the Example

Build and start the containers:

    $ docker compose up --build -d

### Observing Buffering Behavior

**Normal endpoint** — buffered response:

    $ curl http://localhost:8080/api/data

    Instant response from flask-app

The response is small and arrives instantly. Buffering is transparent here — the behavior is the same whether buffering is on or off, because the response fits in a single buffer and the backend produces it immediately.

**Streaming endpoint** — unbuffered response:

    $ curl --no-buffer http://localhost:8080/api/stream

    chunk 0 from flask-app
    chunk 1 from flask-app
    chunk 2 from flask-app
    chunk 3 from flask-app
    chunk 4 from flask-app

With `proxy_buffering off`, each chunk appears as soon as the backend produces it — roughly one per second. The `--no-buffer` flag prevents curl from buffering output on the client side, so you can see the chunks arriving incrementally.

If you change the streaming location to `proxy_buffering on` and reload Nginx, the same request would deliver all five chunks together after the backend finishes generating them, because Nginx buffers the data before sending it to the client.

> **Note:** The `X-Accel-Buffering: no` header provides an alternative approach. Instead of configuring a separate `location` block, the Flask endpoint can include this header in its response, and Nginx will disable buffering for that specific response automatically.

### Cleanup

Stop and remove the containers:

    $ docker compose down

---

[← Previous: Nginx Content Caching](24_nginx_content_caching.md) | [Next: Nginx Backend Connection Management →](26_nginx_backend_connections.md)
