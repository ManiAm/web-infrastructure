# Server-Side Dynamic Web Documents

A server-side dynamic web document is one whose content is produced on the server at request time, rather than being served from a pre-existing file.

In most cases, the web server forwards the request to an application server (or backend application), which executes the necessary logic — querying a database, reading session data, or processing input parameters — and produces the content. The web server then delivers the response to the client. In simpler cases, the web server itself can handle certain dynamic elements directly, such as [Server-Side Includes (SSI)](09_server_side_includes.md).

Because the response is built at request time, its content can vary based on user input, session state, database records, or other data sources. This enables personalized and real-time features such as search results, user dashboards, and shopping carts. To reduce repeated processing, dynamically generated responses can also be cached.

Over the years, many technologies have been developed to produce server-side dynamic content. They operate at different architectural layers and are grouped below by how they connect the web server to application logic.

## Gateway Interfaces and Protocols

These define how a web server communicates with external application processes to generate dynamic responses:

| Technology                                                       | Year | Description                                                                                              | Use Case                                                   |
|------------------------------------------------------------------|------|----------------------------------------------------------------------------------------------------------|------------------------------------------------------------|
| **[CGI (Common Gateway Interface)](06_cgi.md)**                  | 1993 | Interface for executing external programs to handle web requests, launching a new process per request     | Early dynamic web applications (Perl, C, Python)           |
| **[FastCGI](07_fastcgi.md)**                                     | 1996 | Improves on CGI by reusing persistent application processes to handle multiple requests                   | High-performance web applications across multiple languages |
| **[SCGI (Simple Common Gateway Interface)](08_scgi.md)**         | 2001 | Simpler alternative to FastCGI that uses persistent processes with one connection per request             | Lightweight backend request handling                       |

CGI is legacy — still supported by Apache but rarely used for new projects due to its process-per-request overhead. FastCGI remains widely used, primarily through **PHP-FPM**, the standard way to run PHP behind Nginx and Apache. SCGI is niche; both Nginx and Apache support it, but most new deployments choose FastCGI or an HTTP reverse proxy instead.

## Server APIs and Directives

These run application logic within the web server itself or inside a managed container:

| Technology                                                                   | Year | Description                                                                    | Use Case                                                                   |
|------------------------------------------------------------------------------|------|--------------------------------------------------------------------------------|----------------------------------------------------------------------------|
| **[SSI (Server-Side Includes)](09_server_side_includes.md)**                 | 1994 | Server-side directives processed within HTML files to insert dynamic content   | Shared headers, footers, and simple dynamic snippets in HTML templates     |
| **ISAPI (Internet Server Application Programming Interface)**                | 1996 | Microsoft-specific API for extending IIS through in-process DLLs               | High-performance IIS extensions (C/C++)                                    |
| **[Java Servlets](10_java_servlets.md)**                                     | 1996 | Java API for processing web requests within a servlet container                | Java web applications (Tomcat, Jetty)                                      |

SSI is supported by Apache and Nginx but has largely been superseded by static site generators and application templates. ISAPI is still supported in IIS, although native IIS modules provide a more modern extension mechanism. Java Servlets remain a **foundation of modern Java web development** — the Jakarta Servlet specification is actively maintained, and servlet-based frameworks such as Spring MVC power a large share of Java web applications.

## Python Gateway Interfaces

Python-specific interfaces that standardize how Python web servers invoke application code. Unlike FastCGI and SCGI, these define callable interfaces rather than network communication protocols:

| Technology                                                               | Year | Description                                                                                              | Use Case                                                     |
|--------------------------------------------------------------------------|------|----------------------------------------------------------------------------------------------------------|--------------------------------------------------------------|
| **[WSGI (Web Server Gateway Interface)](11_python_gateway.md)**          | 2003 | Standard synchronous interface between Python web servers and applications                                | Python web frameworks (Flask, Django)                        |
| **[ASGI (Asynchronous Server Gateway Interface)](11_python_gateway.md)** | 2016 | Successor to WSGI, supporting both synchronous and asynchronous Python applications (HTTP, WebSockets)   | Async Python web applications (Django, FastAPI, Starlette)   |

Both are actively used. WSGI remains the standard for synchronous Python applications — Flask and Django deployments are commonly served by Gunicorn or uWSGI. ASGI is growing rapidly for async workloads; FastAPI and Starlette are ASGI-native, and Django supports both interfaces. ASGI's concurrency advantage applies primarily to I/O-bound workloads; it does not automatically improve CPU-bound performance.

## Runtimes with Built-in HTTP Support

Execution environments with built-in HTTP capabilities that can run independently or behind a reverse proxy, without requiring a separate gateway protocol:

| Technology                           | Year | Description                                                                                                                                 | Use Case                                                         |
|--------------------------------------|------|---------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|
| **[Node.js](https://nodejs.org/)**   | 2009 | JavaScript runtime built on Google's V8 engine, featuring event-driven architecture, non-blocking I/O, and built-in HTTP server capabilities | Web applications, REST APIs, and real-time services (Express.js) |

Node.js remains the most widely used server-side JavaScript runtime. It ranked first in the web frameworks and technologies category of the 2026 Stack Overflow Developer Survey (46.4%). In the State of JavaScript 2025 survey, approximately 90% of respondents to the runtime question reported using Node.js, while Bun reached approximately 21%.

> **Note:** Many modern application servers — including those built with Node.js, Python (Gunicorn, Uvicorn), and Java (Spring Boot) — can also communicate with a frontend web server over standard HTTP via [reverse proxying](15_reverse_proxy.md), which is covered later in this guide.

---

[← Previous: Static Web Documents](04_static_documents.md) | [Next: Common Gateway Interface (CGI) →](06_cgi.md)

