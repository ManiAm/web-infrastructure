# Web Applications vs Web Services

The previous sections covered the infrastructure layer — web servers, gateway protocols, application servers, reverse proxies, load balancing, and TLS. These are the building blocks that deliver HTTP requests to application code and return responses to clients. But what exactly do developers build on top of this infrastructure?

Two important types of software built on this infrastructure are **web applications** and **web services**. While web applications are primarily designed for human interaction, web services are primarily designed for programmatic interaction. Modern systems frequently combine both — for example, a web application's front-end often communicates with web service APIs on the back-end.

## Web Applications

A web application is a software application that users access and interact with through a web browser. Its front-end (the user interface) runs in the browser, while its back-end (server-side logic and databases) runs on one or more servers. Unlike traditional desktop applications, web applications typically do not require local installation and can be accessed across different operating systems using a compatible web browser. For example, Microsoft Office as a desktop application requires a separate installer for Windows and macOS, does not support Linux natively, and must be individually updated on every machine. The same Office apps (Word, Excel, PowerPoint) are also available as web applications at office.com — accessible from any operating system through a browser, with no installation required.

Examples include e-commerce sites (Amazon), social media platforms (Facebook), and productivity tools (Google Docs).

A web application typically consists of:

- **Front-end** — The user interface, built with HTML, CSS, and JavaScript, running in the browser.
- **Back-end** — Server-side logic, databases, and APIs that power the application, running on servers.

For more details and hands-on examples, see the [Web Applications](https://github.com/ManiAm/web-applications) repository.

## Web Services

A web service is a software system that exposes data or functionality to other software systems over a network, typically through HTTP-based APIs. Unlike web applications, web services are designed primarily for programmatic interaction rather than direct human interaction. They commonly exchange data in machine-readable formats such as JSON, XML, or Protocol Buffers (Protobuf).

> **Note:** The term **web API** is often used interchangeably with web service. Historically, the term "web service" was closely associated with SOAP-based services described using WSDL (Web Services Description Language). In modern usage, the term has broadened to include RESTful APIs, GraphQL APIs, and other HTTP-based interfaces.

Web services expose functionality that can be consumed by various clients, including web applications, mobile applications, IoT devices, and other backend services.

For more details and hands-on examples, see the [Web Services](https://github.com/ManiAm/web-services) repository.

## Key Difference

A web application serves **users** (through a visual interface), while a web service serves **other applications** (through a programmatic API).

<img src="../pics/web-usage.png" alt="Web applications vs web services" width="600">

| Feature | Web Application | Web Service |
|---|---|---|
| **Primary audience** | Human users | Other software systems |
| **Interface** | Visual user interface | Programmatic API |
| **Technologies** | HTML, CSS, JavaScript | REST, SOAP, GraphQL, gRPC |
| **Typical response format** | HTML, CSS, JavaScript, JSON | JSON, XML, Protobuf |
| **Access method** | Through a web browser | Through programmatic network requests |
| **Examples** | Gmail, Facebook, online banking | Google Maps API, PayPal Payment API, Weather API |

---

[← Previous: Content Delivery Networks (CDNs)](28_cdn.md) | [Next: Web Frameworks →](30_web_frameworks.md)
