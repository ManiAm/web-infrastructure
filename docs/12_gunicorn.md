# Gunicorn

The [previous section](11_python_gateway.md) introduced WSGI and ASGI — the Python gateway interfaces. This section takes a closer look at Gunicorn's architecture: how it manages processes, the different worker types available, and when to use each one.

[Gunicorn](https://gunicorn.org/) (Green Unicorn) is a widely used Python application server for deploying web applications in production. Originally designed as a WSGI server, Gunicorn also supports ASGI applications through its native ASGI worker. It uses a **pre-fork worker model**: a single master process starts and manages multiple worker processes *before* any HTTP request arrives. Each worker runs a copy of the application and handles requests independently.

## Master Process

The master process does not handle HTTP requests itself. It creates the listening socket and forks workers that accept connections directly from that shared socket.

<img src="../pics/gunicorn_architecture.png" alt="Gunicorn pre-fork architecture" width="600">

Its responsibilities are:

- **Spawning workers** — Creates the configured number of worker processes at startup.

- **Monitoring health** — Monitors worker processes and their heartbeat activity. Workers that crash or remain silent beyond the configured timeout are terminated and replaced automatically.

- **Socket management** — Creates and binds the listening socket (a `host:port` pair or a Unix domain socket). Worker processes inherit the listening socket through `fork()` and accept incoming connections directly — the master process does not act as a request dispatcher.

- **Signal handling** — Responds to Unix signals for operational control. For example, `SIGHUP` reloads the configuration, starts new workers, and gracefully shuts down old workers. `SIGTERM` initiates a graceful shutdown, allowing in-flight requests to complete within the configured graceful timeout.

> **Note:** This pre-fork architecture is the same pattern used by [PHP-FPM](07_fastcgi.md#php-fpm-fastcgi-process-manager): a master creates the socket, forks workers that call `accept()` directly, and the OS kernel dispatches connections. PHP-FPM additionally supports multiple isolated worker pools (each with its own socket and user), while Gunicorn uses a single pool with configurable worker types.

## Worker Types

Workers are responsible for handling HTTP requests. Gunicorn supports several worker types, each suited to different workload characteristics. The worker type is selected with the `--worker-class` option (or `-k` for short).

<img src="../pics/gunicorn_worker_types.png" alt="Gunicorn worker types: sync, gthread, gevent, and ASGI concurrency models" width="750">

### Sync Worker (`sync`)

The default worker type. Each worker process handles **one request at a time**. While a worker is busy processing a request, it cannot accept another — the request must finish before the worker picks up the next one.

To handle multiple requests at the same time, you run multiple worker processes. For example, three workers means up to three requests can be processed simultaneously:

```bash
gunicorn --workers 3 --bind 127.0.0.1:8000 app:app
```

> **Note:** The sync worker does not support HTTP keep-alive — it closes the connection after each response. Placing a buffering reverse proxy (such as Nginx) in front of Gunicorn is recommended to protect sync workers from slow clients.

### Threaded Worker (`gthread`)

Each worker process spawns multiple **threads**, allowing it to handle several requests concurrently within a single process. This is well suited for I/O-bound workloads where requests spend time waiting on database queries, API calls, or file reads.

The following starts three worker processes with two threads each — giving a total of 3 × 2 = 6 concurrent request handlers.

```bash
gunicorn --workers 3 --threads 2 --worker-class gthread --bind 127.0.0.1:8000 app:app
```

Unlike sync workers, threaded workers support HTTP keep-alive. Idle keep-alive connections do not occupy a thread, so the number of open connections can exceed the number of threads.

> **Note:** Threads provide concurrency for I/O-bound work, but Python's Global Interpreter Lock (GIL) limits parallel execution of CPU-bound code within a single process. For CPU-heavy workloads, increasing the number of worker processes is more effective than adding threads.

### Gevent Worker (`gevent`)

The gevent worker uses greenlets — lightweight execution units that enable cooperative multitasking within a worker process. When a greenlet waits for compatible I/O operations, execution switches to another greenlet, allowing a single worker to manage many concurrent connections.

This model is well suited for I/O-bound workloads, long polling, and applications with many simultaneous connections. Blocking libraries that are not gevent-aware may require [monkey patching](https://www.gevent.org/api/gevent.monkey.html) (automatically replacing standard library functions with gevent-compatible, non-blocking versions at startup) or compatible alternatives.

The gevent worker requires the `gevent` library to be installed separately:

```bash
pip install "gunicorn[gevent]"
```

```bash
gunicorn --workers 3 --worker-class gevent \
    --worker-connections 1000 \
    --bind 127.0.0.1:8000 app:app
```

This configuration allows up to 1,000 simultaneous client connections per worker, or 3,000 across the three workers, subject to system and application resource limits.

### ASGI Worker (`asgi`)

The native ASGI worker uses an `asyncio`-based event loop to run asynchronous Python web applications. Unlike the gevent worker, it supports Python's native `async`/`await` programming model and communicates with applications through the [ASGI interface](11_python_gateway.md#asgi-asynchronous-server-gateway-interface).

It is designed for asynchronous web frameworks such as FastAPI, Starlette, and Quart, and supports HTTP keep-alive, WebSocket connections, and ASGI lifespan events. Each worker process runs an event loop that can manage multiple concurrent connections.

```bash
gunicorn --workers 3 --worker-class asgi \
    --bind 127.0.0.1:8000 app:app
```

In this example, `app:app` must refer to an ASGI application rather than a conventional WSGI application.

### Tornado Worker (`tornado`)

Uses [Tornado's](https://www.tornadoweb.org/) event loop for async processing. This worker type is intended for applications already built on the Tornado framework and requires the `tornado` library to be installed.

## Application Loading

By default, each worker loads the application independently after being forked. The `--preload` option changes this behavior: the master process loads the application *before* forking, and workers inherit the initialized state. This can reduce memory consumption through the operating system's copy-on-write mechanism, but means the application code cannot be reloaded without restarting the master process.

> **Note:** Pre-forking (creating worker processes before requests arrive) and preloading (loading the application before forking) are related but distinct concepts. Gunicorn always pre-forks; preloading is optional.

## Common Options

| Option                | Description                                                                     |
|-----------------------|---------------------------------------------------------------------------------|
| `--workers N`         | Number of worker processes (a common starting heuristic is `2 × CPU cores + 1`, adjusted through testing) |
| `--threads N`         | Number of request-handling threads per `gthread` worker                         |
| `--worker-class TYPE` | Worker type: `sync`, `gthread`, `gevent`, `asgi`, `tornado`, or a custom class  |
| `--worker-connections N` | Maximum simultaneous clients per worker (default: 1,000; applies to async workers) |
| `--bind ADDRESS`      | Listening address: TCP (`host:port`) or Unix domain socket                      |
| `--daemon`            | Run Gunicorn as a background daemon process                                     |
| `--reload`            | Restart workers when application code changes (development only)                |
| `--preload`           | Load application code before forking workers                                    |
| `--error-logfile PATH`| Error log destination (alias: `--log-file`)                                     |
| `--access-logfile PATH`| HTTP access log destination (disabled by default)                              |
| `--timeout N`         | Maximum worker silence in seconds before termination and replacement (default: 30) |
| `--graceful-timeout N`| Time allowed for workers to finish during graceful shutdown (default: 30 seconds) |

> **Note:** The `--timeout` measures worker heartbeat silence, not individual request duration. An asynchronous or threaded worker can handle a request lasting longer than 30 seconds without being terminated, provided it continues reporting heartbeat activity.


## Example: Flask with Gunicorn

The following example runs a simple Flask application served by Gunicorn inside a Docker container — a common WSGI deployment pattern.

### Project Setup

Create a directory for your project:

```bash
mkdir flask-gunicorn
cd flask-gunicorn
```

Inside this directory, create the application file:

```text
flask-gunicorn/
└── app.py
```

### Application File

```python
# app.py

from flask import Flask

app = Flask(__name__)

@app.route('/hello')
def hello():
    return '<h1>Hello from Flask via Gunicorn!</h1>'
```

Flask's `app` object is a WSGI callable — Gunicorn invokes it for each incoming request. The `@app.route('/hello')` decorator maps the `/hello` URL to the `hello()` function.

### Running the Example

Start a Python container with the project directory mounted in:

```bash
docker run -dit \
    --name gunicorn \
    -p 127.0.0.1:8080:8000 \
    -v "$(pwd)":/app:ro \
    -w /app \
    python:3.12-slim
```

- `-dit` runs the container in the background with an interactive terminal.
- `-p 127.0.0.1:8080:8000` maps port 8000 inside the container to port 8080 on the host.
- `-v "$(pwd)":/app:ro` mounts the current directory into `/app` in the container (read-only).
- `-w /app` sets the working directory inside the container.

Open a shell inside the running container:

```bash
docker exec -it gunicorn bash
```

Install Flask and Gunicorn:

```bash
pip install flask gunicorn
```

Start Gunicorn with two worker processes:

```bash
gunicorn --workers 2 --bind 0.0.0.0:8000 app:app
```

- `app:app` tells Gunicorn to import the `app` object from the `app` module (`app.py`).
- `--workers 2` launches two worker processes. Each worker independently handles requests.
- `--bind 0.0.0.0:8000` makes Gunicorn listen on port 8000 inside the container.

Open another terminal and visit:

```bash
curl http://localhost:8080/hello
```

You should see:

```html
<h1>Hello from Flask via Gunicorn!</h1>
```

### Cleanup

Stop and remove the container:

```bash
docker stop gunicorn && docker rm gunicorn
```

---

[← Previous: Python Gateway Interfaces](11_python_gateway.md) | [Next: Client-Side Dynamic Documents →](13_client_side_dynamic.md)

