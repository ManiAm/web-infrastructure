# SCGI (Simple Common Gateway Interface)

In [CGI](06_cgi.md), the web server creates a new process for every request — the process handles one request and exits. [FastCGI](07_fastcgi.md) solved this by introducing persistent application processes that stay alive and handle many requests over their lifetime.

SCGI, introduced in 2001, follows the same persistent-process model as FastCGI — the web server communicates with long-running backend applications over sockets instead of spawning a new process per request. The key difference is that SCGI uses a much simpler wire format and supports fewer features.

## How SCGI Differs from FastCGI

### Request Format

FastCGI transmits all data in **binary records**, each beginning with an 8-byte header that specifies the record type, a request ID, and content length. A logical data stream (such as the request body or response output) may span multiple records. This record layer enables features like multiplexing and separate stdout/stderr streams, but adds implementation complexity (See [The FastCGI Protocol](07_fastcgi.md#the-fastcgi-protocol) for details).

SCGI takes a simpler approach. The request consists of a **netstring-encoded header block** followed by the **raw request body**. A netstring is a length-prefixed encoding format: the byte length of the data appears first, followed by a colon (`:`), the data itself, and a trailing comma (`,`). There are no record types, no request IDs, and no padding.

<img src="../pics/scgi-format.png" alt="SCGI request wire format" width="700">

The header block contains CGI-style key-value pairs separated by NUL bytes (`\0`). Here is an example request with four headers and a POST body (from the [SCGI specification](https://github.com/nascheme/scgi/blob/main/doc/protocol.txt)):

```text
"70:"
    "CONTENT_LENGTH" <00> "27" <00>
    "SCGI" <00> "1" <00>
    "REQUEST_METHOD" <00> "POST" <00>
    "REQUEST_URI" <00> "/deepthought" <00>
","
"What is the answer to life?"
```

In this example, `<00>` represents a NUL byte (the separator between keys and values). The `70` before the colon is the byte length of the entire header block (everything between `":"` and `","`). The rules for the header block are:

- The first header must be `CONTENT_LENGTH` — the size of the request body in bytes, always present even if `"0"`.
- An `SCGI` header with value `"1"` must also be present.
- Duplicate header names are not allowed.
- Standard CGI environment variables (`REQUEST_METHOD`, `REQUEST_URI`, etc.) are passed as additional headers.

### Response Format

FastCGI wraps the response in `FCGI_STDOUT` and `FCGI_STDERR` records, terminated by an `FCGI_END_REQUEST` record.

SCGI has **no record framing on the response side**. The SCGI specification does not formally define the response format, but implementations typically return a CGI-style response — a `Status` header, other headers, a blank line, and the body — written directly to the connection. In the example below, `<0d 0a>` represents a carriage return and line feed (the standard HTTP line ending):

```text
"Status: 200 OK" <0d 0a>
"Content-Type: text/plain" <0d 0a>
"" <0d 0a>
"42"
```

The backend closes the connection to signal that the response is complete.

### Connection Model

FastCGI connections can optionally be **reused** for sequential requests (`FCGI_KEEP_CONN`) or carry multiple **concurrent** requests through multiplexing (`FCGI_MPXS_CONNS`), although many implementations do not use multiplexing.

SCGI uses **one connection per request** — the web server opens a new connection, the backend sends its response, and the backend closes the connection.

### Summary

| Feature | FastCGI | SCGI |
|---------|---------|------|
| Introduced | 1996 | 2001 |
| Request format | Binary records with typed framing | Netstring-encoded headers + raw body |
| Response format | Binary records (`FCGI_STDOUT`, `FCGI_STDERR`) | Raw CGI-style output (no record framing) |
| Connection reuse | Supported | Not supported |
| Request multiplexing | Optionally supported | Not supported |
| Separate error stream | Yes (`FCGI_STDERR`) | No |
| Application roles | Responder, Authorizer, Filter | Responder only (no roles concept) |
| Ecosystem support | Widely supported (PHP-FPM, etc.) | Niche |
| Nginx directive | `fastcgi_pass` | `scgi_pass` |

Both Nginx and Apache support SCGI, but most deployments choose FastCGI or an HTTP reverse proxy instead. SCGI is primarily found in applications that include built-in SCGI support, such as Fossil.

## Example: Nginx with Fossil as an SCGI Backend

[Fossil](https://fossil-scm.org/) is a distributed version control system with a built-in web interface. It supports SCGI natively, making it a practical example of an SCGI backend. In this setup, Nginx receives HTTP requests and forwards matching URLs to Fossil's SCGI server.

> **Note:** Although SCGI supports persistent application workers, it does not prescribe how the backend manages its processes. Fossil maintains a persistent listening process but forks a child process to handle each incoming SCGI request. This example demonstrates SCGI's socket-based communication rather than persistent request-processing workers.

### Project Setup

Create a directory for your project:

```bash
mkdir nginx-scgi
cd nginx-scgi
```

Inside this directory, create the Nginx configuration file:

```text
nginx-scgi/
└── nginx.conf
```

### Nginx Configuration

```nginx
# nginx.conf

server {
    listen 80;

    location /code/ {
        include scgi_params;
        scgi_param SCRIPT_NAME "/code";
        scgi_pass 127.0.0.1:9000;
    }
}
```

Key directives:

- `include scgi_params;` — Includes the standard SCGI parameter mappings, which pass request metadata such as the request method, URI, query string, and server information to the backend. Nginx also forwards HTTP request headers by default (controlled by the `scgi_pass_request_headers` directive). This is analogous to `fastcgi_params` in a FastCGI setup.

- `scgi_param SCRIPT_NAME "/code";` — Sets the `SCRIPT_NAME` parameter to `/code`, telling the backend application which URL prefix it is mounted under.

- `scgi_pass 127.0.0.1:9000;` — Forwards requests to the SCGI backend listening on port 9000. Uses an explicit IPv4 address to avoid potential IPv6 resolution issues. This is analogous to `fastcgi_pass` in a FastCGI setup.

### Running the Example

Start an Nginx container:

```bash
docker run -d \
    --name nginx \
    -p 127.0.0.1:8080:80 \
    -v $(pwd)/nginx.conf:/etc/nginx/conf.d/default.conf:ro \
    nginx:1.30.8
```

In this example, Fossil runs inside the same Nginx container for simplicity. Open an interactive shell:

```bash
docker exec -it nginx bash
```

Install Fossil inside the container:

```bash
apt-get update && apt-get install -y fossil
```

Create a new Fossil repository:

```bash
fossil init --admin-user admin /var/www/html/myrepo.fossil
```

Start the Fossil server in SCGI mode:

```bash
fossil server /var/www/html/myrepo.fossil --scgi --localhost --port 9000
```

The `--scgi` flag switches Fossil from its default standalone HTTP server mode into SCGI mode, where it listens for SCGI connections on port 9000. Nginx forwards any request under `/code/` to this port. This command runs in the foreground — keep the terminal open while testing.

Open a second terminal and visit:

```text
http://localhost:8080/code/
```

You should see the Fossil web interface for the repository.

### Cleanup

Press `Ctrl+C` in the Fossil terminal to stop the server, then exit the container shell. In the host terminal, stop and remove the container:

```bash
docker stop nginx && docker rm nginx
```

---

[← Previous: FastCGI](07_fastcgi.md) | [Next: Server Side Includes (SSI) →](09_server_side_includes.md)

