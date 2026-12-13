# FastCGI

FastCGI is a binary protocol introduced in 1996 that defines how a web server communicates with long-running application processes. It was designed to address the core limitation of [CGI](06_cgi.md) — the overhead of launching a new process for every request.

With CGI, each request requires the server to create a process, initialize the application, handle the request, and discard the process. FastCGI eliminates this cycle by keeping application processes alive across multiple requests:

- **Persistent worker processes** — Application processes remain alive across multiple requests. Each process can handle many requests over its lifetime, avoiding the per-request cost of process creation and application initialization. A process manager may maintain, scale, or recycle a pool of workers as needed.

- **Socket-based communication** — The web server communicates with FastCGI workers over a TCP or Unix domain socket, rather than launching a program directly. This decouples the web server from the application and allows workers to run on the same machine or on a separate host.

- **In-process persistence** — Workers can reuse initialized resources such as loaded libraries, persistent database connections, and caches across requests. The extent of persistence depends on the application runtime and its request lifecycle.

The key differences between CGI and FastCGI:

| Feature                      | CGI                    | FastCGI |
|------------------------------|------------------------|---------|
| Introduced                   | 1993                   | 1996 |
| Process lifetime             | Typically one request  | Multiple requests |
| Process creation             | Per request            | Independent of individual requests |
| Communication                | Environment variables and standard I/O | Binary protocol over sockets |
| Application initialization   | Typically per request  | Runtime can be reused |
| Remote application execution | Not directly supported | Supported over TCP |
| Process management           | Typically web server   | Typically an external process manager (e.g., PHP-FPM) |

FastCGI is language-independent and can be used by any programming language with an implementation of the FastCGI protocol — including PHP, Python, Perl, Ruby, C/C++, and Java. One of the most widely used FastCGI implementations is **PHP-FPM** (FastCGI Process Manager), a common way to run PHP behind Nginx and Apache.

## The FastCGI Protocol

Unlike CGI, which uses operating system environment variables and standard I/O, FastCGI encodes equivalent information into binary protocol records transmitted over a socket connection.

Every record begins with an 8-byte header:

| Field            | Size    | Description                                              |
|------------------|---------|----------------------------------------------------------|
| Version          | 1 byte  | Protocol version (always `1`)                            |
| Type             | 1 byte  | Record type (e.g., `FCGI_STDOUT`)                        |
| Request ID       | 2 bytes | Identifies which request this record belongs to          |
| Content Length   | 2 bytes | Length of the record's payload in bytes (up to 65,535)   |
| Padding Length   | 1 byte  | Number of padding bytes following the payload            |
| Reserved         | 1 byte  | Reserved for future use                                  |

The header is followed by the payload and then any padding bytes.

<img src="../pics/fastcgi-record.png" alt="FastCGI record structure showing the 8-byte header followed by payload and padding" width="650">

The **Type** field identifies what the record carries. The protocol defines the following record types:

| Record Type          | Purpose                                    |
|----------------------|--------------------------------------------|
| `FCGI_BEGIN_REQUEST` | Initiates a new request                    |
| `FCGI_PARAMS`        | Carries CGI-style name-value parameters    |
| `FCGI_STDIN`         | Carries the request body                   |
| `FCGI_STDOUT`        | Carries response headers and content       |
| `FCGI_STDERR`        | Carries diagnostic and error output        |
| `FCGI_END_REQUEST`   | Indicates request completion and status    |

A logical data stream — such as the request body or response output — may span multiple records of the same type. An empty record (content length of zero) signals the end of that stream. The request ID field allows a single connection to carry records for different requests, enabling multiplexing. However, many implementations (including PHP-FPM) handle one request per connection per worker.

<img src="../pics/fastcgi.png" alt="FastCGI protocol flow" width="750">

## PHP-FPM (FastCGI Process Manager)

PHP-FPM is a FastCGI process manager for PHP. A web server such as Nginx or Apache does not interpret PHP itself — it forwards PHP requests to PHP-FPM over the FastCGI protocol and receives the generated response.

PHP-FPM runs as a standalone service with two types of processes:

- **Master process** — Starts once and runs in the background. It creates a listening socket (e.g., TCP port 9000 or a Unix socket), then forks worker processes. The master monitors workers — replacing crashed ones, killing stuck ones, and recycling them after a configured number of requests — but it never handles requests itself.

- **Worker processes** — The processes that actually execute PHP scripts. Each worker inherits the master's listening socket and blocks on `accept()`, waiting for a connection. When a web server connects to the socket, the operating system kernel delivers the connection to an idle worker. That worker reads the FastCGI records, executes the PHP script, writes the response, and then returns to waiting for the next connection.

Nginx does not know how many workers exist or which one will handle a given request — it simply connects to the socket address (e.g., `php-fpm:9000`), and an available worker picks up the connection directly. The master process is not in the request path.

The master process manages the worker pool in one of three modes:

| Mode         | Behavior |
|--------------|----------|
| **static**   | Maintains a fixed number of worker processes |
| **dynamic**  | Adjusts the number of workers based on demand (default) |
| **ondemand** | Starts workers only when requests arrive, terminating idle workers after a timeout |

### Request Flow

When Nginx is paired with PHP-FPM, a PHP request is handled through the following sequence:

1. Nginx receives an HTTP request for a PHP page.
2. Nginx forwards the request to a PHP-FPM worker process over the FastCGI protocol.
3. The PHP-FPM worker executes the PHP script and returns the response to Nginx.
4. Nginx sends the HTTP response to the client.

<img src="../pics/php-fpm.png" alt="Nginx and PHP-FPM request flow" width="550">

### Project Setup

Create a directory for your project:

```bash
mkdir nginx-php-fpm
cd nginx-php-fpm
```

Inside this directory, create the following structure. Configuration files are kept outside the `public/` document root so they are never exposed to clients:

```text
nginx-php-fpm/
├── nginx.conf              # Nginx configuration (private)
├── docker-compose.yml      # Docker Compose file (private)
└── public/                 # Document root
    ├── index.php
    └── index.html
```

### Docker Compose

```yaml
# docker-compose.yml

services:
  nginx:
    image: nginx:1.30.8
    container_name: nginx
    ports:
      - "127.0.0.1:8080:80"
    volumes:
      - ./public:/var/www/html:ro
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - php-fpm
    networks:
      - php_network

  php-fpm:
    image: php:8.4-fpm
    container_name: php-fpm
    volumes:
      - ./public:/var/www/html:ro
    networks:
      - php_network

networks:
  php_network:
    driver: bridge
```

This sets up two containers connected through a custom bridge network (`php_network`):

- **nginx** — Serves web requests on port 8080 (bound to localhost). The `public/` directory is mounted read-only as the document root, and `nginx.conf` is mounted as the site configuration.

- **php-fpm** — Runs PHP-FPM on port 9000 (accessible only within the Docker network). The same `public/` directory is mounted so that PHP files are accessible to both containers.

The `:ro` flag makes both bind mounts read-only inside the containers, preventing any process from modifying your files. Note that `depends_on` guarantees container startup order but not application readiness.

### Application Files

The example includes two files to demonstrate how Nginx handles each type differently: `.php` files are forwarded to PHP-FPM for execution, while `.html` files are served directly by Nginx as static content.

```php
<?php
// public/index.php
phpinfo();
?>
```

> **Note:** `phpinfo()` is useful for verifying your setup but should not be exposed in production, as it reveals detailed runtime and configuration information.

```html
<!-- public/index.html -->

<!DOCTYPE html>
<html>
  <head>
    <title>Welcome!</title>
  </head>
  <body>
    <h1>Hello, World!</h1>
    <p>This is a simple Nginx web server.</p>
  </body>
</html>
```

### Nginx Configuration

The configuration defines two location blocks: one for general requests (served directly by Nginx) and one for `.php` requests (forwarded to PHP-FPM):

```nginx
# nginx.conf

server {
    listen 80;
    server_name localhost;

    root /var/www/html;
    index index.php index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        try_files $uri =404;

        include fastcgi_params;
        fastcgi_pass php-fpm:9000;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
}
```

Key directives in the PHP location block:

- `location ~ \.php$` — The `~` enables regular expression matching. `\.php$` matches any URI ending in `.php`, directing matching requests to PHP-FPM.

- `try_files $uri =404;` — Verifies that the requested PHP file exists before forwarding it to PHP-FPM. Without this, a request for a non-existent `.php` URI would still be sent to PHP-FPM.

- `include fastcgi_params;` — Includes the default FastCGI parameter mappings, which pass request metadata (method, headers, query string, etc.) to PHP-FPM. Nginx also passes HTTP request headers as FastCGI parameters by default (e.g., `HTTP_HOST`, `HTTP_USER_AGENT`), controlled by the `fastcgi_pass_request_headers` directive.

- `fastcgi_pass php-fpm:9000;` — Forwards PHP requests to the PHP-FPM container on port 9000. `php-fpm` is the Docker Compose service name. For a local (non-Docker) setup, this would typically be `127.0.0.1:9000` or a Unix socket path.

- `fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;` — Sets the full filesystem path of the requested PHP file. `$document_root` resolves to the `root` directive (`/var/www/html`), and `$fastcgi_script_name` is the requested script (e.g., `/index.php`).


### Running the Example

Start the containers:

```bash
docker compose up -d
```

Verify that PHP-FPM is running:

```bash
docker logs php-fpm
```

```text
[26-Feb-2025 02:44:03] NOTICE: fpm is running, pid 1
[26-Feb-2025 02:44:03] NOTICE: ready to handle connections
```

Open a browser and visit:

| URL                                | Expected Result |
|------------------------------------|-----------------|
| `http://localhost:8080/index.html` | The static HTML page |
| `http://localhost:8080/index.php`  | PHP info page, confirming PHP-FPM is working with Nginx |
| `http://localhost:8080`            | PHP info page (`index.php` is listed first in the `index` directive) |

Stop the containers:

```bash
docker compose down
```

To also remove the downloaded images:

```bash
docker compose down --rmi all
```

## Passing URL Parameters

The previous example used `phpinfo()` to verify the setup. Now, let's replace it with a script that demonstrates how a PHP application receives user input — by reading parameters from the URL query string.

Update `public/index.php`:

```php
<?php
$name = htmlspecialchars($_GET['name'] ?? 'Guest', ENT_QUOTES, 'UTF-8');
$age  = htmlspecialchars($_GET['age'] ?? 'Unknown', ENT_QUOTES, 'UTF-8');

echo "Hello, $name! You are $age years old.";
?>
```

`htmlspecialchars()` escapes characters that have special meaning in HTML, preventing reflected cross-site scripting (XSS) when user-controlled input is inserted into the response.

Open the following URL:

```text
http://localhost:8080/index.php?name=John&age=30
```

Expected output:

```text
Hello, John! You are 30 years old.
```


## PHP-FPM in Context

PHP-FPM is a FastCGI implementation that manages a pool of PHP worker processes — Nginx forwards PHP requests to it over the FastCGI protocol, and a worker interprets the PHP code and returns the response.

This is not the only way to run PHP. The table below shows how PHP-FPM fits among the alternatives:

| Method | How PHP is executed | Used with |
|--------|-------------------|-----------|
| **CGI** (`php-cgi`) | The web server launches a new PHP process for every request | Apache (legacy) |
| **PHP-FPM** (FastCGI) | Nginx forwards requests to a separate PHP-FPM service over a socket | Nginx, Apache |
| **mod_php** (Apache module) | PHP runs as a module inside the Apache process — no external service needed | Apache only |
| **Reverse proxy** | Nginx forwards HTTP requests to a PHP application server (e.g., Laravel Octane, FrankenPHP) that keeps PHP in memory and serves HTTP directly | Nginx, Apache |
| **Built-in server** | PHP includes its own HTTP server (`php -S localhost:8000`) for development | None (PHP is the server) |

Nginx cannot run PHP internally — unlike Apache, it has no PHP module. It always needs an external process to handle PHP. PHP-FPM via FastCGI is the standard approach because it is mature, widely supported, and works with any PHP application without code changes.

---

[← Previous: Common Gateway Interface (CGI)](06_cgi.md) | [Next: SCGI →](08_scgi.md)

