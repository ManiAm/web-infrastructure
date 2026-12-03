# Client-Side Dynamic Documents

Client-side dynamic documents contain code that runs in the user's web browser rather than on the server. When a browser requests such a document, the server returns an HTML page that contains or references executable code — either as source code or compiled bytecode. The browser loads and executes this code locally, enabling real-time interactivity such as animated graphics, form validation, or interfaces that respond immediately to user input without requiring a round trip to the server for every action.

> Client-side and server-side execution are not mutually exclusive. A server-generated HTML page can also contain client-side code.

The following technologies have been used for client-side dynamic content:

| Technology             | Year | Description                                                                                  |
|------------------------|------|----------------------------------------------------------------------------------------------|
| **Java Applets**       | 1995 | Small Java programs executed by a JVM in the browser; no longer supported                    |
| **JavaScript**         | 1995 | Scripting language for real-time DOM manipulation and interactive web content                |
| **WebAssembly (Wasm)** | 2017 | Low-level bytecode format for running compiled languages in the browser at near-native speed |

## Java Applets

A Java applet was a small precompiled Java program stored on a server in bytecode format. It was typically embedded in an HTML page using an `<applet>`, `<object>`, or `<embed>` tag. When the browser loaded the page, a Java Virtual Machine (JVM) — provided by a Java browser plugin — downloaded the referenced bytecode (`.class` files or `.jar` archives) and executed the applet locally. Untrusted applets normally ran within a restricted sandbox environment.

<img src="../pics/java-applet.png" alt="Java applet loaded by a browser" width="300">

Java applets were widely used for interactive features such as animations, real-time charts, and browser-based games. Their usage declined due to security vulnerabilities, performance limitations, and the rise of JavaScript and HTML5. Major browsers removed support for the Java plugin, and Oracle deprecated the Applet API in Java 9 (2017), eventually removing it entirely in Java 26 (2026).

## JavaScript

JavaScript is a high-level scripting language developed by Netscape in 1995 to bring interactivity to web pages. Unlike server-side scripts, which execute on the server and return their generated output to the client, client-side JavaScript is delivered as source code and executed by the browser's JavaScript engine using interpretation and just-in-time (JIT) compilation.

JavaScript allows developers to manipulate the Document Object Model (DOM), respond to user input, fetch data asynchronously, and update page content without reloading — making it the foundation of modern interactive web applications.

<img src="../pics/javascript.png" alt="JavaScript executed in the browser" width="300">

## WebAssembly (Wasm)

WebAssembly (Wasm) is a low-level binary instruction format designed for efficient, portable execution. It enables code written in languages like C, C++, and Rust to run in the browser with potentially near-native performance, making it particularly useful for computationally intensive workloads such as video processing, 3D rendering, and scientific computation.

### Key Characteristics

- **Binary and text formats** — Source code is compiled into a compact binary format (`.wasm`) for efficient transmission and execution. A human-readable text format (`.wat`) is available for debugging and inspection.

- **Browser execution** — Wasm runs within a sandboxed execution environment provided by the browser. All major browsers (Chrome, Firefox, Safari, and Edge) support it without requiring additional plugins.

- **Memory and security** — Wasm supports linear memory, represented as contiguous, bounds-checked arrays of bytes, and executes within a restricted sandbox. It cannot directly access arbitrary host memory or operating system services; interactions with the host environment occur through explicitly provided interfaces. This isolation reduces security risks compared with unrestricted native code execution.

- **JavaScript interoperability** — JavaScript can load and instantiate Wasm modules, invoke their exported functions, and share data through the WebAssembly JavaScript API. Wasm modules can also call imported JavaScript functions to interact with browser APIs, including the DOM.

<img src="../pics/webassembly.png" alt="WebAssembly architecture and browser integration" width="300">

The diagram shows how the web server delivers a `.wasm` file to the browser, where the Wasm engine compiles the bytecode into native machine code and executes it. The bidirectional arrow reflects the JavaScript interoperability described above.

A hands-on example of building and running a WebAssembly application is covered in [WebAssembly Example](14_wasm_example.md).

## Summary

| Feature                 | Java Applets                      | JavaScript                  | WebAssembly                 |
|-------------------------|-----------------------------------|-----------------------------|-----------------------------|
| Delivered format        | Java bytecode                     | Source code                 | Wasm bytecode               |
| File extension          | `.class`, `.jar`                  | `.js`                       | `.wasm`                     |
| Execution environment   | JVM (via browser plugin)          | JavaScript engine           | Wasm runtime                |
| Plugin required         | Yes (historically)                | No                          | No                          |
| Direct DOM access       | No — requires a bridge            | Yes — through browser APIs  | No — requires host interfaces |
| Primary use             | Historical interactive content    | Web interactivity           | Efficient computation       |
| Current status          | Obsolete                          | Active                      | Active                      |

---

[← Previous: Gunicorn](12_gunicorn.md) | [Next: WebAssembly Example →](14_wasm_example.md)

