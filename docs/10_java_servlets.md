# Java Servlets

The previous sections covered gateway protocols ([CGI](06_cgi.md), [FastCGI](07_fastcgi.md), [SCGI](08_scgi.md)) where the web server communicates with a separate application process, and [SSI](09_server_side_includes.md) where the web server itself processes directives in HTML. Java Servlets take a different approach: the application runs inside a **servlet container** such as Apache Tomcat.

A servlet container is a Java program that listens for HTTP requests, decides which servlet should handle each request, and calls that servlet's code directly. The servlet — a Java class written by the developer — produces the HTTP response. Because the container and the servlet run in the same Java process, there is no need for a separate web server or a socket-based gateway protocol.

Servlets were introduced in 1996 and remain a foundation of modern Java web development — the Jakarta Servlet specification is actively maintained, and frameworks such as Spring MVC are built on top of the servlet API.

## How Servlets Work

A servlet container manages each servlet through a defined lifecycle:

1. **Loading** — When the container starts (or when a servlet is first requested), it loads the servlet class and creates a single instance.

2. **Initialization** — The container calls the servlet's `init()` method once. The servlet can set up shared resources such as database connections or configuration data.

3. **Request handling** — For each matching HTTP request, the container calls the servlet's `service()` method, which dispatches to the appropriate handler (`doGet()` for GET requests, `doPost()` for POST requests, etc.). Each request is handled on its own thread from a thread pool, so a single servlet instance can serve many requests at the same time.

4. **Destruction** — When the container shuts down or the servlet is removed, it calls `destroy()`, allowing the servlet to release resources.

Unlike CGI, which creates a new process per request, a servlet is instantiated once and reused. And unlike FastCGI and SCGI, the container communicates with the servlet through direct Java method calls within the same process rather than over a socket.

> **Note:** Because multiple threads can execute methods on the same servlet instance at the same time, servlets should avoid storing request-specific data in instance variables. Use local variables inside method bodies instead.

<img src="../pics/java_servlet_new.png" alt="FastCGI/SCGI versus Java Servlet architecture" width="900">

> **Note:** As the diagram shows, a servlet container like Tomcat includes a built-in HTTP server, so clients can connect to it directly. However, in production it is common to place a [reverse proxy](15_reverse_proxy.md) such as Nginx or Apache in front of Tomcat. The reverse proxy handles TLS termination, static file serving, caching, and load balancing across multiple Tomcat instances — while Tomcat remains on a private network, away from direct internet exposure. This is the same web server / application server separation described in [Application Servers](02_application_servers.md).

### Deployment

Servlets are packaged as a **WAR** (Web Application Archive) file — a ZIP-based archive containing compiled Java classes, libraries, static resources, and an optional configuration file called `web.xml`. When a WAR file is placed in Tomcat's deployment directory, Tomcat automatically extracts it and makes the application available.

## Example: Apache Tomcat with a Simple Servlet

[Apache Tomcat](https://tomcat.apache.org/) is one of the most widely used servlet containers. In this example, we create a simple servlet on the host, compile it with Maven in a Docker container, and deploy the resulting WAR file to Tomcat.

This example uses **Tomcat 10.1**, which implements Jakarta Servlet 6.0 and uses the `jakarta.servlet` package namespace. Earlier versions of Tomcat (9.0 and below) use the legacy `javax.servlet` namespace.

The diagram below shows the overall flow. We write the project files on the host, use a Maven Docker container to compile and package them into a WAR file, then mount that WAR into a Tomcat Docker container. The browser sends requests to Tomcat, which routes them to our servlet.

<img src="../pics/java_servlet_diagram.png" alt="Build and deployment flow" width="750">

### Project Setup

Create a directory for your project:

    $ mkdir servlet-example
    $ cd servlet-example

Inside this directory, create the following structure:

    servlet-example/
    ├── pom.xml
    └── src/
        └── main/
            ├── java/
            │   └── com/
            │       └── example/
            │           └── HelloServlet.java
            └── webapp/
                └── WEB-INF/
                    └── web.xml

Create the directories:

    $ mkdir -p src/main/java/com/example
    $ mkdir -p src/main/webapp/WEB-INF

### Application Files

The servlet class extends `HttpServlet` and overrides `doGet()` to handle GET requests:

```java
// src/main/java/com/example/HelloServlet.java

package com.example;

import java.io.IOException;
import java.io.PrintWriter;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;

public class HelloServlet extends HttpServlet {
    @Override
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        response.setContentType("text/html;charset=UTF-8");
        PrintWriter out = response.getWriter();
        out.println("<h1>Hello from Java Servlet!</h1>");
    }
}
```

The deployment descriptor (`web.xml`) maps the servlet class to a URL pattern:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- src/main/webapp/WEB-INF/web.xml -->

<web-app xmlns="https://jakarta.ee/xml/ns/jakartaee"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="https://jakarta.ee/xml/ns/jakartaee
                             https://jakarta.ee/xml/ns/jakartaee/web-app_6_0.xsd"
         version="6.0">

    <servlet>
        <servlet-name>HelloServlet</servlet-name>
        <servlet-class>com.example.HelloServlet</servlet-class>
    </servlet>

    <servlet-mapping>
        <servlet-name>HelloServlet</servlet-name>
        <url-pattern>/hello</url-pattern>
    </servlet-mapping>
</web-app>
```

The `<servlet>` element registers the class under a name, and `<servlet-mapping>` associates that name with a URL pattern. When a request matches `/hello`, the container routes it to `HelloServlet`.

> **Note:** Modern servlets (Servlet 3.0+) can use the `@WebServlet("/hello")` annotation on the class instead of `web.xml` to define URL mappings. This example uses `web.xml` to make the mapping explicit.

### Maven Configuration

The `pom.xml` file defines the project build:

```xml
<!-- pom.xml -->

<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>servlet-example</artifactId>
    <version>1.0</version>
    <packaging>war</packaging>

    <properties>
        <maven.compiler.release>11</maven.compiler.release>
    </properties>

    <dependencies>
        <dependency>
            <groupId>jakarta.servlet</groupId>
            <artifactId>jakarta.servlet-api</artifactId>
            <version>6.0.0</version>
            <scope>provided</scope>
        </dependency>
    </dependencies>

    <build>
        <finalName>hello-app</finalName>
    </build>
</project>
```

Key elements:

- `<packaging>war</packaging>` — Tells Maven to produce a WAR file instead of the default JAR.

- `<scope>provided</scope>` — The servlet API dependency is marked as `provided` because Tomcat already includes this library at runtime. It is needed only for compilation.

- `<finalName>hello-app</finalName>` — Sets the WAR filename to `hello-app.war`. Tomcat uses this name as the application's context path (`/hello-app`).

### Building the WAR

Use a Maven Docker container to compile the project and package it as a WAR file:

    $ docker run --rm \
        -v "$(pwd)":/app \
        -w /app \
        maven:3.9-eclipse-temurin-11 \
        mvn package

This downloads dependencies, compiles the servlet, and produces `target/hello-app.war`.

### Running the Example

Start a Tomcat container with the WAR file mounted into its deployment directory:

    $ docker run -d \
        --name tomcat \
        -p 127.0.0.1:8080:8080 \
        -v "$(pwd)/target/hello-app.war:/usr/local/tomcat/webapps/hello-app.war:ro" \
        tomcat:10.1

Tomcat automatically detects and deploys the WAR file. Open a browser and visit:

    http://localhost:8080/hello-app/hello

The URL has two parts: `/hello-app` is the application context path (derived from the WAR filename) and `/hello` is the servlet's URL pattern defined in `web.xml`.

You should see:

    Hello from Java Servlet!

### Cleanup

Stop and remove the container:

    $ docker stop tomcat && docker rm tomcat

To also remove the downloaded Maven and Tomcat images:

    $ docker rmi maven:3.9-eclipse-temurin-11 tomcat:10.1

---

[← Previous: Server Side Includes (SSI)](09_server_side_includes.md) | [Next: Python Gateway Interfaces →](11_python_gateway.md)

