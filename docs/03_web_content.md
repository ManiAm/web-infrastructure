# Web Content

The [World Wide Web](https://github.com/ManiAm/hypertext-transfer-protocol/blob/master/docs/01-world-wide-web.md) (commonly called "the web") is a system of interlinked documents accessed over the Internet. Each document contains **hypertext** — text with embedded **hyperlinks** that allow users to navigate between related resources with a single click. Early web documents were limited to text. Over time, the concept expanded to **hypermedia**, where resources also include images, audio, video, and other multimedia content.

A **web page** is an HTML document that a browser retrieves and renders. A web page may reference additional **web resources** — images, stylesheets, scripts, fonts, and data files — that the browser fetches alongside the HTML. Together, these make up the content that a web server delivers to clients.

<img src="../pics/web-page.png" alt="A browser requesting a web page and its associated resources from a web server" width="400">

## Content Categories

Web content can be grouped into three categories based on **when** and **where** it is produced:

- **[Static](04_static_documents.md)** — Pre-built files stored on the server and delivered as-is, without any processing (e.g., a plain HTML page or an image).

- **Dynamic** — Content that is produced at runtime rather than served from a pre-existing file.

  - **[Server-Side Dynamic](05_server_side_dynamic.md)** — Produced by an application server (or backend application) in response to a client request and delivered to the client through the web server (e.g., a search results page built from a database query).

  - **[Client-Side Dynamic](13_client_side_dynamic.md)** — Produced by scripts (typically JavaScript) that run in the browser and create or modify page content after it loads. The browser then renders the updated content on screen (e.g., interactive forms or real-time dashboards).

<img src="../pics/web-document.png" alt="Overview of static, server-side dynamic, and client-side dynamic content" width="1000">

Understanding the difference between these approaches is important — it directly affects performance, scalability, and application architecture, even though the distinction may not be visible when simply browsing a website.

> **Note:** These categories are not mutually exclusive. Modern web applications frequently combine all three within a single page. For example, a user visiting a dashboard page might trigger the following sequence: the web server serves static resources (CSS, images), the application server generates the HTML and embedded JavaScript for that user's session, and the browser then executes the JavaScript to update charts and tables in real time — without additional page reloads.

---

[← Previous: Application Servers](02_application_servers.md) | [Next: Static Web Documents →](04_static_documents.md)
