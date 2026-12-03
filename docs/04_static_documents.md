# Static Web Documents

Static documents are pre-existing files stored on a web server. Their content is prepared in advance rather than generated dynamically in response to a client request. When a client requests a static document, the web server serves the existing file without dynamically generating its content. The browser then renders, processes, or downloads the resource depending on its content type.

<img src="../pics/web_doc_static.png" alt="Static document request flow" width="400">

These documents can range from simple text-based pages to complex multimedia-rich designs. Regardless of the visitor or the number of times the page is accessed, the content remains unchanged unless the underlying file is modified or replaced, either manually or through an automated deployment process.

Static web pages are commonly used for informational sites, company landing pages, documentation, legal notices, and other content that does not require server-side generation for each request. Their simplicity generally reduces server-side processing overhead and makes them easier to cache, distribute through CDNs, and serve efficiently.

> For how browsers cache static files and how to control caching with HTTP headers like `Cache-Control` and `ETag`, see [Nginx Static Files and Caching Headers](https://github.com/ManiAm/hypertext-transfer-protocol/blob/master/docs/24-nginx-static-files.md).

Examples of static content files:

- HTML files (`index.html`, `about.html`) — Structure and content of web pages.
- CSS files (`styles.css`) — Styling, layouts, colors, fonts, and responsiveness.
- Images (`.jpg`, `.png`, `.gif`, `.svg`, `.webp`) — Photos, icons, and graphics.
- Videos (`.mp4`, `.webm`) — Embedded media content.
- Fonts (`.ttf`, `.woff`, `.woff2`) — Custom typefaces for text rendering.
- Data files (`.json`, `.xml`, `.csv`) — Structured and machine-readable data.
- Documents (`.pdf`, `.txt`) — Viewable or downloadable documents.

## Nginx Example

On the host machine, create a directory to store website static files:

    $ cd ~
    $ mkdir nginx-static-doc
    $ cd nginx-static-doc/

Inside this directory, create the following structure. Note that the publicly accessible files are kept in a separate `www/` directory, while `nginx.conf` stays outside the document root so it is never exposed to clients:

    nginx-static-doc/
    │── nginx.conf                 # Nginx configuration (private)
    │── www/                       # Public document root
    │   │── index.html             # Main HTML file
    │   │── static/                # Folder for styles
    │   │   └── css/
    │   │       └── styles.css
    │   │── assets/                # Folder for assets
    │       │── images/
    │       │   └── car.jpg
    │       │── fonts/
    │       │   └── font.ttf
    │       │── data/
    │           └── inventory.xml

The `nginx.conf` configures Nginx to serve files from the document root:

```nginx
# nginx.conf

server {
    listen       80;
    server_name  localhost;

    root   /usr/share/nginx/html;
    index  index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    # Block hidden files and directories (e.g., .git, .env, .htaccess)
    location ~ /\. {
        return 403;
    }
}
```

The `try_files` directive checks whether the requested file or directory exists and returns `404 Not Found` otherwise. The `location ~ /\.` block uses a regular expression to block access to any hidden files or directories (names starting with `.`), returning `403 Forbidden`.

```html
<!-- index.html -->

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Static Site</title>
<link rel="stylesheet" href="static/css/styles.css">
</head>
<body>
<h1>Welcome to My Static Site</h1>
<p>This is a simple static website.</p>
<img src="assets/images/car.jpg" alt="Car Image">
</body>
</html>
```

```css
/* static/css/styles.css */

body {
font-family: Arial, sans-serif;
text-align: center;
margin: 20px;
}

h1 {
color: blue;
}

img {
width: 300px;
height: auto;
}
```

```xml
<?xml version="1.0" encoding="UTF-8"?>

<!-- assets/data/inventory.xml -->

<inventory>
<item>
    <name>Car</name>
    <price>20000</price>
    <quantity>10</quantity>
</item>
</inventory>
```

Start the `my-nginx` container, mounting only the `www/` directory as the document root and the config file as read-only bind mounts:

    $ docker run --name my-nginx \
        -v "$(pwd)/www:/usr/share/nginx/html:ro" \
        -v "$(pwd)/nginx.conf:/etc/nginx/conf.d/default.conf:ro" \
        -d -p 8080:80 \
        nginx:1.30.8

The `:ro` flag makes both bind mounts read-only inside the container, preventing any process from modifying your files.

Now, open a browser and visit:

| URL | Serves |
|-----|--------|
| http://localhost:8080/ | `index.html` (the main page) |
| http://localhost:8080/static/css/styles.css | The stylesheet |
| http://localhost:8080/assets/data/inventory.xml | The XML data file |
| http://localhost:8080/assets/images/car.jpg | The image |
---

[← Previous: Web Content](03_web_content.md) | [Next: Server-Side Dynamic Documents →](05_server_side_dynamic.md)

