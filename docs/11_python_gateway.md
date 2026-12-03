# Python Gateway Interfaces

The previous sections covered gateway protocols ([CGI](06_cgi.md), [FastCGI](07_fastcgi.md), [SCGI](08_scgi.md)) that define how a web server communicates with application processes over sockets or standard I/O, and [Java Servlets](10_java_servlets.md) where the application runs inside a servlet container. 

Python takes a different approach: rather than defining a network protocol, Python gateway interfaces define a standardized **callable** (a function or callable object) that a compatible server invokes directly within the Python runtime. The two standards are:

- **WSGI** (Web Server Gateway Interface) — the synchronous standard, introduced in [PEP 333](https://peps.python.org/pep-0333/) (2003) and updated in [PEP 3333](https://peps.python.org/pep-3333/) (2010).

- **ASGI** (Asynchronous Server Gateway Interface) — the async successor, [introduced in 2016](https://asgi.readthedocs.io/en/latest/) to support WebSockets, HTTP/2, and long-lived connections.

Both are actively used. WSGI remains the standard for synchronous Python applications, while ASGI is adopted for asynchronous workloads.

## WSGI (Web Server Gateway Interface)

WSGI defines a simple contract: the application must be a callable that accepts two arguments and returns an iterable of byte strings:

```python
def application(environ, start_response):
    start_response('200 OK', [('Content-Type', 'text/html')])
    return [b'<h1>Hello from WSGI!</h1>']
```

- `environ` — A dictionary containing CGI-style environment variables (request method, path, headers, etc.) plus WSGI-specific keys.
- `start_response` — A callback the application calls to set the HTTP status and response headers.
- The return value is an iterable (such as a list) of byte strings forming the response body.

The diagram shows how a WSGI request flows. The browser sends an HTTP request to the WSGI server (step 1). The server converts the request into a Python dictionary (`environ`) and passes it, along with a `start_response` callback, to the application callable (step 2). The application calls `start_response` to set the status code and headers (step 3), then returns the response body as an iterable of byte strings (step 4). The WSGI server converts this back into an HTTP response and sends it to the browser.

<img src="../pics/WSGI.png" alt="WSGI request flow" width="800">

This is the low-level interface that a WSGI server calls. In practice, web frameworks such as Flask and Django implement this interface internally — the developer writes route handlers, and the framework produces the WSGI callable.

WSGI defines a synchronous request-response interface but does not prescribe a concurrency model. A synchronous worker typically handles one request at a time, while concurrency can be achieved through multiple worker processes, threads, or greenlets (lightweight coroutines that allow concurrent execution within a single thread).

Common WSGI servers:

| Server       | Description                                                                                        |
|--------------|----------------------------------------------------------------------------------------------------|
| **mod_wsgi** | Apache module that runs WSGI applications inside Apache worker processes or separate daemon processes |
| **uWSGI**    | Feature-rich application server supporting WSGI, multiple languages, and protocols                 |
| **Gunicorn** | Pre-fork worker architecture with multiple concurrency models                                      |

## ASGI (Asynchronous Server Gateway Interface)

ASGI extends the WSGI model to support asynchronous operations. In the modern ASGI 3.0 interface, the application is an asynchronous callable that accepts three arguments:

```python
async def application(scope, receive, send):
    assert scope['type'] == 'http'

    await send({
        'type': 'http.response.start',
        'status': 200,
        'headers': [[b'content-type', b'text/html']],
    })
    await send({
        'type': 'http.response.body',
        'body': b'<h1>Hello from ASGI!</h1>',
    })
```

- `scope` — A dictionary containing protocol-specific information. For HTTP, the scope represents a single request; for WebSockets, it represents the lifetime of the connection. The `type` key identifies the protocol (`'http'`, `'websocket'`, or `'lifespan'`).
- `receive` — An async callable the application awaits to receive incoming messages (e.g., the request body).
- `send` — An async callable the application awaits to send response messages.

Because ASGI uses Python's `async`/`await` syntax, a single worker running an event loop (a loop that waits for and dispatches I/O events) can handle many concurrent connections while waiting for non-blocking I/O, such as database queries or external API calls. This makes ASGI particularly well suited for WebSockets, HTTP/2, and long-lived connections that would otherwise block a synchronous worker.

The diagram shows the ASGI request flow. The browser sends an HTTP request to the ASGI server. The server creates a `scope` dictionary describing the connection and provides `receive` and `send` callables. The application awaits `receive` to read incoming messages (such as the request body) and awaits `send` to emit response messages (status, headers, and body).

<img src="../pics/ASGI.png" alt="ASGI request flow" width="850">

> ASGI's concurrency advantage applies primarily to I/O-bound workloads. It does not automatically improve CPU-bound performance. Using blocking libraries inside an async application can stall the event loop.

Common ASGI servers:

| Server        | Description                                                                                                      |
|---------------|------------------------------------------------------------------------------------------------------------------|
| **Daphne**    | Developed alongside the ASGI specification; supports HTTP and WebSockets                                         |
| **Uvicorn**   | High-performance ASGI server using `asyncio` with optional `uvloop` acceleration                                 |
| **Hypercorn** | Supports `asyncio`, `uvloop`, and `trio`; supports HTTP/2 and optional HTTP/3                                    |
| **Gunicorn**  | Pre-fork server with a native ASGI worker; can also use Uvicorn's worker class (`uvicorn.workers.UvicornWorker`) |

## WSGI vs ASGI

| Feature                      | WSGI                                            | ASGI                                                     |
|------------------------------|-------------------------------------------------|----------------------------------------------------------|
| Introduced                   | 2003 (PEP 333)                                  | 2016                                                     |
| Interface model              | Synchronous                                     | Asynchronous                                             |
| Communication model          | Request-response                                | Event/message-based                                      |
| Concurrency                  | Processes, threads, or greenlets                | Concurrent async tasks; multiple processes also possible |
| WebSocket support            | No native support                               | Yes                                                      |
| HTTP streaming               | Yes                                             | Yes                                                      |
| HTTP/2 support               | Server or reverse-proxy dependent               | Supported by specification; server-dependent             |
| Application lifecycle events | No standardized interface                       | Yes (`lifespan` scope)                                   |
| Callable signature           | `application(environ, start_response)`          | `async application(scope, receive, send)`                |
| Common servers               | Gunicorn, uWSGI, mod_wsgi                       | Uvicorn, Daphne, Hypercorn, Gunicorn                     |
| Common web frameworks        | Flask, Django                                   | FastAPI, Starlette, Django (3.0+)                        |

## Production Deployment

The diagrams above show the browser connecting directly to the WSGI or ASGI server. In production, a **reverse proxy** such as Nginx or Apache is placed in front of the application server. Gunicorn's own documentation states: *"We strongly recommend running Gunicorn behind a proxy server."*

<img src="../pics/production.png" alt="Production deployment with a reverse proxy" width="800">

The reverse proxy is the only process that listens on a public port. Its responsibilities include:

- **TLS termination** — Decrypts HTTPS traffic so the application server receives plain HTTP.
- **Static file serving** — Delivers images, CSS, and JavaScript directly without involving the application server.
- **Client buffering** — Absorbs slow client connections so application workers are freed quickly.
- **Request forwarding** — Passes requests to the application server, which binds only to localhost or a Unix socket (never exposed to the public internet).

Reverse proxies are covered in detail in [Reverse Proxy](15_reverse_proxy.md).

---

[← Previous: Java Servlets](10_java_servlets.md) | [Next: Gunicorn →](12_gunicorn.md)

