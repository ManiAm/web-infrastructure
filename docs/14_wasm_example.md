# WebAssembly Example: C++ in the Browser

This example walks through compiling a simple C++ function into WebAssembly and running it in a browser. It uses [Emscripten](https://emscripten.org/), a toolchain that compiles C and C++ code into WebAssembly and generates the JavaScript glue code needed to load it.

<img src="../pics/wasm_c.webp" alt="C++ to WebAssembly compilation workflow" width="600">

## Project Setup

On the host machine, create a working directory and start an interactive Ubuntu container:

    $ cd ~
    $ mkdir wasm_dir && cd wasm_dir
    $ docker run -it --rm -v "$(pwd)":/workspace -p 8080:8080 ubuntu bash

- `-v` mounts the host directory into the container so files persist after the container exits.
- `-p 8080:8080` maps port 8080 from the container to the host so the browser can reach the test server.

## Install Emscripten

Inside the container, install the packages required to build Emscripten and compile C++:

    $ apt update
    $ apt install -y git build-essential python3 curl nano

Clone and activate the Emscripten SDK:

    $ cd /workspace
    $ git clone https://github.com/emscripten-core/emsdk.git
    $ cd emsdk
    $ ./emsdk install latest
    $ ./emsdk activate latest
    $ source ./emsdk_env.sh

## Write the C++ Source

Create a file called `main.cpp`:

    $ cd /workspace
    $ nano main.cpp

```cpp
// main.cpp
#include <emscripten.h>

extern "C" {
EMSCRIPTEN_KEEPALIVE
int add(int a, int b) {
    return a + b;
}
}
```

- `extern "C"` disables C++ name mangling so the function can be called by name from JavaScript.
- `EMSCRIPTEN_KEEPALIVE` prevents the compiler from removing the function as unused during optimization.

## Compile to WebAssembly

    $ emcc main.cpp -o main.js -sEXPORTED_FUNCTIONS=_add -sMODULARIZE -sEXPORT_ES6=1

| Flag                        | Purpose |
|-----------------------------|---------|
| `-o main.js`                | Output a JavaScript loader (also generates `main.wasm`) |
| `-sEXPORTED_FUNCTIONS=_add` | Export the `add` function (C names are prefixed with `_`) |
| `-sMODULARIZE`              | Wrap the loader in a factory function for on-demand initialization |
| `-sEXPORT_ES6=1`            | Generate an ES6 module so it can be used with `import` syntax |

This produces two files:

- **`main.wasm`** — the compiled WebAssembly binary.
- **`main.js`** — a JavaScript loader that fetches and instantiates the `.wasm` binary.

## Create the HTML Page

    $ nano index.html

```html
<!DOCTYPE html>
<html>

<head>
<title>WASM Demo</title>
</head>

<body>
<h1>WASM Example</h1>
<p>Check the console for output.</p>
<script type="module">
    import createModule from './main.js';

    createModule().then((Module) => {
        const result = Module._add(10, 20);
        console.log("10 + 20 =", result);
    });
</script>
</body>

</html>
```

The script loads the WebAssembly module and calls the exported `_add` function.

## Run and Test

Start a Python HTTP server inside the container:

    $ cd /workspace
    $ python3 -m http.server 8080

This command blocks the terminal — the server runs until you stop it with `Ctrl+C`.

Open your browser and navigate to:

    http://localhost:8080/index.html

Open the browser's developer console (`F12` → Console tab) to see the output:

    10 + 20 = 30

<img src="../pics/wasm_cpp.jpg" alt="Browser console showing WebAssembly add function result" width="600">

---

[← Previous: Client-Side Dynamic Documents](13_client_side_dynamic.md) | [Next: Reverse Proxy →](15_reverse_proxy.md)

