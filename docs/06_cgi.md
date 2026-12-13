# Common Gateway Interface (CGI)

The Common Gateway Interface (CGI) is a standard that defines how a web server delegates request handling to an external program. CGI has been in use since 1993 and was formally documented as [RFC 3875](https://datatracker.ietf.org/doc/html/rfc3875) (CGI Version 1.1) in 2004. It was the first widely adopted method for generating dynamic web content.

CGI is not a programming language. It defines how a web server passes request metadata and request body data to an external program and how the program returns its output. On Unix-like systems, this communication typically uses environment variables, standard input (stdin), and standard output (stdout). Any programming language that supports these mechanisms can be used to implement a CGI program.

The name reflects the standard's design:

- **Common** — provides a language-independent interface usable across different web servers and operating systems
- **Gateway** — acts as a bridge between the web server and external application logic
- **Interface** — defines the variables, conventions, and I/O mechanisms used for communication

## Languages Commonly Used with CGI

Because CGI works with any executable program, many languages have been used to write CGI scripts:

| Language         | Year | CGI Relevance                                                                                           |
|------------------|------|---------------------------------------------------------------------------------------------------------|
| **C**            | 1972 | Used for early CGI programs requiring high performance and low-level system access                      |
| **C++**          | 1985 | Used for compiled CGI applications requiring high performance and object-oriented design                |
| **Perl**         | 1987 | One of the most popular CGI languages of the 1990s, favored for its text-processing capabilities        |
| **Shell Script** | —    | Used for simple CGI programs on Unix-like systems                                                       |
| **Python**       | 1991 | Used for CGI scripts before persistent application servers and modern web frameworks became widespread  |
| **PHP**          | 1995 | Originated as a collection of CGI utilities; commonly deployed today through PHP-FPM or server modules  |
| **Java**         | 1995 | Can be used for CGI, although servlets and application servers became the preferred approach            |
| **Ruby**         | 1995 | Used for CGI and later for framework-based web application development                                  |

## How CGI Works

A web server can be configured to recognize certain URL patterns and execute a program instead of serving a static file. A common convention is to place CGI programs in a `cgi-bin` directory, though web servers such as Apache can configure CGI execution for any location.

For example, when a web server receives a request for:

```text
http://www.example.com/cgi-bin/prog.pl
```

Instead of returning the file `prog.pl`, the server handles the request through the following sequence:

1. The server prepares [environment variables](#common-cgi-environment-variables) containing request metadata (method, URL, query string, headers), sets up I/O pipes, and launches the CGI program as a new process.
2. The server writes the request body, if present, to the program's standard input.
3. The CGI program processes the request and writes its response headers and optional body to standard output.
4. The server reads the program's output, constructs the corresponding HTTP response, and sends it to the client.

In traditional CGI implementations, a new process is launched for each request and terminates after producing its response.

<img src="../pics/web_doc_dynamic_cgi_new.png" alt="CGI request flow" width="750">

## Handling User Input

CGI programs receive input through two mechanisms:

- **Query Strings**

    Parameters can be appended to the URL after a `?` character. For example:

    ```text
    http://www.example.com/cgi-bin/prog.pl?id=23
    ```

    The web server makes the query string available through the `QUERY_STRING` environment variable. Query strings are commonly used with `GET` requests but can also accompany other HTTP methods.

- **Request Body**

    Data can be transmitted in the HTTP request body, commonly with `POST` requests. The CGI program reads this data from standard input, using `CONTENT_LENGTH` to determine its size and `CONTENT_TYPE` to determine its format. HTML form data, JSON documents, and file uploads can all be transmitted through the request body.

### Common CGI Environment Variables

| Variable           | Description                                           |
|--------------------|-------------------------------------------------------|
| `REQUEST_METHOD`   | HTTP request method (e.g., `GET`, `POST`)             |
| `QUERY_STRING`     | Query component of the request URL                    |
| `CONTENT_TYPE`     | Media type of the request body                        |
| `CONTENT_LENGTH`   | Request body length in bytes                          |
| `SCRIPT_NAME`      | URI path identifying the CGI program                  |
| `PATH_INFO`        | Additional path information after the script path     |
| `SERVER_PROTOCOL`  | Request protocol and version (e.g., `HTTP/1.1`)       |
| `REMOTE_ADDR`      | Client network address as seen by the server          |
| `HTTP_USER_AGENT`  | Client's `User-Agent` header, if provided             |
| `HTTP_COOKIE`      | `Cookie` header, if provided                          |

## Generating Output

The browser does not know or care whether a response was generated by a CGI program or served from a static file — it simply expects a valid HTTP response.

A conventional CGI program produces output consisting of response headers — such as `Content-Type` and optionally `Status` — followed by a blank line and an optional response body. The web server interprets this output and constructs the corresponding HTTP response:

| CGI Program Output                             | HTTP Response Constructed by Server                                                     |
|------------------------------------------------|-----------------------------------------------------------------------------------------|
| `Status: 200 OK`                               | `HTTP/1.1 200 OK`                                                                       |
| `Content-Type: text/html`                      | `Content-Type: text/html`                                                               |
| *(blank line)*                                 | `Content-Length: 20`                                                                    |
| `<h1>Hello World</h1>`                         | *(blank line)*                                                                          |
|                                                | `<h1>Hello World</h1>`                                                                  |

The `Status` header tells the server which HTTP status code to use. It is not forwarded to the client — the server translates it into the HTTP status line (`HTTP/1.1 200 OK`). If no `Status` header is specified, the server assumes `200 OK`. The response body can contain HTML, plain text, JSON, XML, images, or other content types.

## Limitations of CGI

While CGI was a pioneering technology, it has several drawbacks that have led to its decline in favor of modern alternatives:

- **Process-per-request overhead** — In traditional CGI implementations, the web server launches a new operating system process for every request. Under high traffic, this consumes significant CPU and memory, limiting both performance and scalability.

- **Repeated application initialization** — Each invocation starts a fresh process, which may need to load a language interpreter, import libraries, read configuration files, and establish database connections before it can handle the request. This startup cost adds latency to every response.

- **No in-process persistence between requests** — Because each process terminates after producing its response, there is no way to retain application state, cached data, or database connections in memory across requests. Persistent state and user sessions must be maintained through external mechanisms such as databases, files, caches, or client-side cookies.

- **Low-level programming interface** — CGI provides basic request and response mechanisms but does not define high-level facilities for routing, form parsing, session management, or application-level authentication. Developers must implement these features or use additional libraries (e.g., Perl's `CGI.pm`). The web server can also handle authentication externally, passing user information through variables such as `REMOTE_USER` and `AUTH_TYPE`.

- **Security risks** — Improper input validation, unsafe command execution, and misconfigured execution permissions can introduce security vulnerabilities. CGI programs must be executed with appropriate privileges and securely handle untrusted input.

CGI is a legacy technology that remains supported by web servers such as Apache but is uncommon in new web application deployments. [FastCGI](07_fastcgi.md) was introduced in 1996 to address CGI's process-creation and application-initialization overhead by allowing persistent application processes to handle multiple requests.

---

[← Previous: Server-Side Dynamic Documents](05_server_side_dynamic.md) | [Next: FastCGI →](07_fastcgi.md)

