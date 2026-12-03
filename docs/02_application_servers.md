# Application Servers

An **application server** is software that provides the execution environment for the server-side logic of a web application. It handles tasks such as user authentication, database queries, business logic, and session management. When a request requires application-specific processing, the application server executes the appropriate code — written in a language such as Java, Python, Ruby, JavaScript, or C# — and returns the result, typically as HTML or JSON.

While a web server primarily handles HTTP communication and infrastructure-related responsibilities, an application server focuses on **executing application logic and generating dynamic content**. In a common production architecture, the two work together: the web server acts as the entry point for incoming client requests, serves static content directly when appropriate, and forwards requests that require application logic to the application server.

<img src="../pics/application-servers.png" alt="Typical architecture with a web server in front of application servers" width="900">

This separation of responsibilities provides several benefits:

- **Performance** — the web server efficiently handles client connections and static content delivery, allowing application servers to dedicate their resources to executing application logic.

- **Scalability** — multiple application server instances can be deployed behind the web server, which distributes incoming requests among them as traffic grows.

- **Security** — application servers can remain within a private network without being directly exposed to the Internet.

- **Maintainability** — web servers and application servers can be configured, updated, and scaled independently.

> **Note:** Many application-serving technologies, such as Node.js and Kestrel, have built-in HTTP server capabilities and can communicate directly with clients. A dedicated web server or reverse proxy is therefore not strictly required. However, placing one in front of application servers is a common production architecture because it provides centralized capabilities such as TLS termination, load balancing, caching, and traffic management.

The following tables list widely used application servers and server-side runtimes, grouped by category and ordered chronologically by their year of introduction.

## Java Servlet Containers

A **servlet container** (also called a web container) is a lightweight Java server that implements the Servlet and JSP (JavaServer Pages) specifications — the core building blocks for Java web applications. Unlike full enterprise application servers, servlet containers focus on handling HTTP requests and responses without bundling the entire Jakarta EE platform.

| Name              | Year | License                                        | Description                                                                   |
|-------------------|------|------------------------------------------------|-------------------------------------------------------------------------------|
| **Jetty**         | 1995 | Open-source (EPL-2.0 / Apache-2.0)            | Embeddable servlet container suited for microservices. Originally developed at Mort Bay Consulting. |
| **Apache Tomcat** | 1999 | Open-source (Apache License 2.0)               | Lightweight servlet container; default embedded container for Spring Boot's servlet web starter. Originated as Sun's Java Servlet reference implementation, donated to the Apache Software Foundation in 1999. |
| **Resin**         | 1999 | Open-source and commercial editions            | High-performance servlet container by Caucho Technology. Also supports PHP through Quercus, a Java-based PHP engine added in 2006. |

Servlets and Apache Tomcat are covered in detail in [Java Servlets](10_java_servlets.md).

## Java Enterprise Application Servers

An **enterprise application server** provides the full Jakarta EE (formerly Java EE) platform — a comprehensive set of APIs and services for building large-scale business applications. Beyond servlets, these servers include support for technologies like Enterprise JavaBeans (EJB), Java Persistence (JPA), messaging (JMS), and distributed transactions (JTA).

| Name                | Year | License                                                     | Description                                                                   |
|---------------------|------|-------------------------------------------------------------|-------------------------------------------------------------------------------|
| **Oracle WebLogic** | 1997 | Proprietary                                                 | Enterprise-focused; first shipped as WebLogic Tengah. Acquired by BEA Systems (1998), then Oracle (2008). |
| **IBM WebSphere**   | 1998 | Proprietary                                                 | Enterprise-grade; widely used in banking and finance. First released in June 1998 as a Java Servlet engine. |
| **WildFly (JBoss)** | 1999 | Open-source (Apache License 2.0)                            | Full Jakarta EE application server. Started as JBoss AS in 1999; renamed WildFly in 2013. License changed from LGPL to Apache 2.0 in WildFly 30 (2023). |
| **GlassFish**       | 2005 | Open-source (EPL-2.0 / GPL-2.0 w/ Classpath Exception)     | Jakarta EE reference implementation. Launched as an open-source project by Sun Microsystems in 2005; now maintained by the Eclipse Foundation. |
| **Payara Server**   | 2014 | Open-source (CDDL 1.1 / GPL-2.0 w/ Classpath Exception)    | GlassFish fork created in 2014 after Oracle ended commercial GlassFish support. Offers commercial support and production hardening. |

## Python Application Servers (WSGI & ASGI)

Python uses two gateway interface standards that define how an application server communicates with a Python application. **WSGI** (Web Server Gateway Interface) is the original standard for synchronous frameworks like Flask and Django. **ASGI** (Asynchronous Server Gateway Interface) extends WSGI with support for asynchronous connections such as WebSockets, long-polling, and HTTP/2. In production, these servers typically run behind a web server like Nginx, which handles static files, TLS, and load balancing.

| Name           | Year | License                      | Interface | Description                                                                       |
|----------------|------|------------------------------|-----------|-----------------------------------------------------------------------------------|
| **Gunicorn**   | 2010 | Open-source (MIT License)    | WSGI      | Pre-fork worker model (spawns worker processes in advance to handle requests) ported from Ruby's Unicorn; commonly paired with Flask and Django. |
| **Daphne**     | 2016 | Open-source (BSD License)    | ASGI      | HTTP and WebSocket protocol server for Django Channels. Developed alongside the original ASGI specification. |
| **Uvicorn**    | 2017 | Open-source (BSD 3-Clause)   | ASGI      | High-performance ASGI server with optional `uvloop` acceleration; commonly used with FastAPI and Starlette. |
| **Hypercorn**  | 2018 | Open-source (MIT License)    | ASGI      | ASGI server with HTTP/2 and HTTP/3 support; works with asyncio, trio, and curio event loops. Originally part of the Quart framework before being spun out as a standalone server. |

WSGI and ASGI are covered in detail in [Python Gateway Interfaces](11_python_gateway.md).

## Other Runtimes and Embedded Servers

Some application servers fall outside the Java and Python ecosystems. These include language runtimes with built-in HTTP capabilities and framework-specific servers that handle both the application logic and HTTP serving in a single process.

| Name              | Year | License                      | Language   | Description                                                                       |
|-------------------|------|------------------------------|------------|-----------------------------------------------------------------------------------|
| **Node.js**       | 2009 | Open-source (MIT License)    | JavaScript | Event-driven JavaScript runtime with built-in HTTP server capabilities. Created by Ryan Dahl; not a traditional application server, but widely used to build HTTP services via frameworks like Express and Fastify. |
| **Puma**          | 2011 | Open-source (BSD 3-Clause)   | Ruby       | Default application server for Ruby on Rails. Multi-threaded with optional clustered worker mode. Derived from Mongrel by Evan Phoenix. |
| **Kestrel (.NET)**| 2016 | Open-source (MIT License)    | C#         | Built-in cross-platform HTTP server for ASP.NET Core. Can run standalone or behind a reverse proxy. Released as part of ASP.NET Core 1.0. |

> **Note:** These categories describe primary roles and are not mutually exclusive. For example, Jetty can be extended to support enterprise features, and Tomcat supports several Jakarta EE APIs beyond servlets.

---

[← Previous: Web Servers](01_web_servers.md) | [Next: Web Content →](03_web_content.md)

