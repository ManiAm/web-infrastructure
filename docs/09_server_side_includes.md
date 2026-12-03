# Server Side Includes (SSI)

The previous sections covered [CGI](06_cgi.md), [FastCGI](07_fastcgi.md), and [SCGI](08_scgi.md) — protocols that forward requests to external application processes for dynamic content generation. Server Side Includes (SSI) takes a different approach: rather than forwarding requests to an external application, the web server itself processes special directives embedded in HTML content before sending the response to the client.

SSI originated in the early 1990s as part of the NCSA HTTPd web server and was subsequently adopted by Apache through its `mod_include` module. It provides a simple way to assemble pages from reusable fragments — such as shared headers, footers, and navigation bars — without writing backend application code.

## How SSI Works

SSI directives are HTML comments with a special syntax that the web server recognizes and processes before sending the page to the client. The most common directive is `include`, which inserts the contents of another resource:

```html
<!--#include virtual="/footer.html" -->
```

When the web server encounters this directive, it makes an *internal subrequest* — a request handled within the server itself — for `/footer.html` and replaces the directive with the response. The client receives a complete HTML page and never sees the directive.

<img src="../pics/SSI.png" alt="segment" width="700">

The `include` directive supports two attributes:

| Attribute  | Description                                                                       |
|------------|-----------------------------------------------------------------------------------|
| `virtual`  | Specifies a URI processed as an internal subrequest (can include dynamic content) |
| `file`     | Specifies a file path relative to the current document's directory (Apache only)  |

The `virtual` attribute is more flexible and is the standard choice. Because it triggers a subrequest, the included content can be a static file or a dynamically generated response — for example, content produced by a FastCGI, SCGI, or proxied HTTP backend. Using a leading `/` (e.g., `/footer.html`) makes the URI relative to the document root, independent of the current page's directory.

Other common SSI directives:

| Directive            | Purpose                                            | Example                                  |
|----------------------|----------------------------------------------------|------------------------------------------|
| `echo`               | Prints the value of an environment or SSI variable | `<!--#echo var="DATE_LOCAL" -->`         |
| `set`                | Sets a variable for use in later directives        | `<!--#set var="title" value="Home" -->`  |
| `if/elif/else/endif` | Conditional content based on variable values       | `<!--#if expr="$title = Home" -->`       |

> **Note:** Conditional expression syntax differs between web servers. The example above uses Nginx syntax. Apache's `mod_include` supports a more extensive expression language. Nginx also supports only one level of conditional nesting.

SSI is supported by both Apache and Nginx, though Nginx supports a subset of directives. For small-scale tasks like shared page fragments, SSI is straightforward and effective. For anything beyond simple inclusion and variable substitution, a full templating engine or application framework is a better fit.

## Example: Nginx with SSI

This example demonstrates SSI's most common use case — including a shared footer across pages. Nginx receives an HTTP request, processes the SSI directive in `index.html`, inserts the contents of `footer.html`, and returns the assembled page.

> **Note:** Nginx does not enable SSI by default. The `ssi on;` directive must be added to the `http`, `server`, or `location` block.

### Project Setup

Create a directory for your project:

    $ mkdir ssi-nginx
    $ cd ssi-nginx

Inside this directory, create the following files:

    ssi-nginx/
    ├── nginx.conf
    ├── index.html
    └── footer.html

### Nginx Configuration

```nginx
# nginx.conf

server {
    listen 80;
    server_name localhost;

    root /usr/share/nginx/html;
    index index.html;

    location / {
        ssi on;
    }
}
```

`ssi on;` enables SSI processing for responses served from this location. Without this, Nginx serves HTML files as-is without interpreting SSI directives. The `text/html` content type is always eligible for SSI processing. To apply SSI to additional content types, use the `ssi_types` directive.

### Application Files

```html
<!-- index.html -->

<html>
<head>
    <title>SSI with Nginx</title>
</head>
<body>
    <h1>Welcome to SSI in Docker</h1>

    <!--#include virtual="/footer.html" -->
</body>
</html>
```

Nginx replaces the `include` directive with the contents of `/footer.html` before sending the assembled page to the client.

```html
<!-- footer.html -->

<footer>
    <p>&copy; 2025 My Website. All rights reserved.</p>
</footer>
```

### Running the Example

Start an Nginx container:

    $ docker run -d \
        --name ssi-nginx \
        -p 127.0.0.1:8080:80 \
        -v "$(pwd)/index.html:/usr/share/nginx/html/index.html:ro" \
        -v "$(pwd)/footer.html:/usr/share/nginx/html/footer.html:ro" \
        -v "$(pwd)/nginx.conf:/etc/nginx/conf.d/default.conf:ro" \
        nginx:1.30.8

Open a browser and visit:

    http://localhost:8080/

You should see the page with the footer dynamically included. The client receives a single assembled HTML page — the SSI directive is not visible in the page source.

### Cleanup

Stop and remove the container:

    $ docker stop ssi-nginx && docker rm ssi-nginx

---

[← Previous: SCGI](08_scgi.md) | [Next: Java Servlets →](10_java_servlets.md)

