# Web Frameworks

The [previous section](29_web_apps_vs_services.md) distinguished web applications from web services. Both are typically built using **web frameworks** — software frameworks that provide reusable components, abstractions, and conventions for building web applications and web services. They handle common web development tasks so developers can focus on application-specific logic.

Depending on the framework, built-in components or optional extensions provide tools for:

- **Routing** — mapping URLs (like `/users` or `/products/123`) to specific code that handles each request
- **Templating** — generating HTML pages dynamically by inserting data into reusable page layouts
- **Request handling** — processing incoming HTTP requests and producing responses
- **Authentication** — verifying user identity (login, sessions, tokens)
- **Database integration** — connecting to and querying databases

Each programming language typically has its own set of frameworks:

| Language                              | Frameworks (oldest first)                                                        |
|---------------------------------------|----------------------------------------------------------------------------------|
| **Java**                              | Spring MVC (2004), Play (2007), Spring Boot (2014), Micronaut (2018), Quarkus (2019) |
| **Ruby**                              | Ruby on Rails (2004), Sinatra (2007)                                             |
| **PHP**                               | Symfony (2005), CodeIgniter (2006), Yii (2008), Laravel (2011)                   |
| **Python**                            | Django (2005), Pyramid (2008), Bottle (2009), Flask (2010), FastAPI (2018)       |
| **JavaScript / TypeScript (Node.js)** | Express.js (2010), Sails (2012), Koa (2013), Fastify (2016), NestJS (2017)      |
| **Go**                                | Beego (2012), Gin (2014), Echo (2015), Fiber (2020)                              |
| **C# (.NET)**                         | ASP.NET Core (2016)                                                              |
| **Rust**                              | Rocket (2016), Actix Web (2017), Axum (2021)                                     |
| **Swift**                             | Vapor (2016), Hummingbird (2023)                                                 |
| **Kotlin**                            | Javalin (2017), Ktor (2018)                                                      |

> **Note:** Some frameworks are **full-stack** (like Django and Ruby on Rails), providing a broad set of integrated features from database integration to templating out of the box. Others are **micro-frameworks** (like Flask and Sinatra), providing just the essentials and letting developers choose additional libraries as needed.

## Development and Production Servers

Many web frameworks provide convenient commands for starting an HTTP server for local development and testing — no manual server configuration required. However, the underlying HTTP server varies by framework:

- **Development-only servers** — Designed for local development, often providing automatic code reloading and interactive debugging. Examples include Django's development server, Werkzeug (Flask), and PHP's built-in web server. These are not intended for production use.

- **Production-capable servers** — Fully featured servers that can operate in both development and production environments with appropriate configuration. Examples include Uvicorn (FastAPI), Puma (Ruby on Rails), embedded Tomcat (Spring Boot), and Kestrel (ASP.NET Core).

- **Runtime-provided servers** — Some frameworks rely on HTTP server functionality provided by the language runtime. For example, Express.js uses the HTTP server built into Node.js.

Technologies such as Classic ASP and JSP do not provide their own HTTP servers. Classic ASP typically runs within Microsoft IIS, while JSP requires a servlet container such as Apache Tomcat. These are required during both development and production, although development tools can simplify their setup.

| Framework              | Language                | Development Command             | Underlying Server          | Typical Production Deployment        |
|------------------------|-------------------------|---------------------------------|----------------------------|--------------------------------------|
| **Django**             | Python                  | `python manage.py runserver`    | Django dev server          | Gunicorn or Uvicorn                  |
| **Flask**              | Python                  | `flask run`                     | Werkzeug                   | Gunicorn or Waitress                 |
| **FastAPI**            | Python                  | `fastapi dev main.py`          | Uvicorn                    | Uvicorn in production mode           |
| **Ruby on Rails**      | Ruby                    | `bin/rails server`              | Puma                       | Puma                                 |
| **Express.js**         | JavaScript / TypeScript | `node server.js`                | Node.js HTTP server        | Node.js                              |
| **Laravel**            | PHP                     | `php artisan serve`             | PHP dev server             | Nginx + PHP-FPM or Apache + PHP-FPM  |
| **Symfony**            | PHP                     | `symfony server:start`          | Symfony CLI server         | Nginx + PHP-FPM or Apache + PHP-FPM  |
| **Spring Boot**        | Java                    | `mvn spring-boot:run`           | Embedded Tomcat (default)  | Embedded Tomcat                      |
| **ASP.NET Core**       | C#                      | `dotnet run`                    | Kestrel                    | Kestrel                              |
| **Classic ASP**        | VBScript, JScript       | —                               | —                          | IIS                                  |
| **JSP**                | Java                    | —                               | —                          | Tomcat, WildFly, or GlassFish       |

### Production Deployment

In production, development-only servers must be replaced with production-grade alternatives. Frameworks that already use production-capable servers (such as Spring Boot with embedded Tomcat, or ASP.NET Core with Kestrel) can continue using them with production settings — disabling debug mode and automatic reloading.

A reverse proxy such as Nginx or Apache may optionally be placed in front of the application server to provide TLS termination, load balancing, content caching, static file serving, and traffic management — as covered throughout this guide.

---

[← Previous: Web Applications vs Web Services](29_web_apps_vs_services.md) | [Next: Web Server Performance →](31_web_server_performance.md)

