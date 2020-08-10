# AARTL

### Overview

Agnostic API Reliability Testing Language (AARTL) is a platform-agnostic declarative domain-specific language for testing HTTP servers using the server’s API, it is implemented in TypeScript as a dependency-free high-performance Node.js application. An AARTL test is a human-readable declaration of the expected response from a server endpoint given one or more requests. [See the features of AARTL in this video](https://vimeo.com/446373349).

### Getting started

1. Ensure that you have Node.js (henceforth Node) installed

    One way to do that is to open a terminal and run `node -v` which will display the version of Node you have installed.
AARTL is tested on Node versions 10 and up.

2. Download this repository

    One way to do that is using git like so: `git clone https://github.com/Ivan-Kouznetsov/aartl.git`. Alternatively, you can simply download the repository as a [zip file](https://github.com/Ivan-Kouznetsov/aartl/archive/master.zip) and extract it. 

3. Open a terminal
4. Go to the directory with AARTL repo

    eg `cd aartl`

5. Install development dependencies 

    `npm ci`

6. Build the project

    `npm run build`

7. To quickly try AARTL, run the test server

    `npm run test-server`

8. In a new terminal window run the example file

    `node dist/aartl.js -f example.aartl --report`

9. Observe the output and open the report file

10. **Optionally** install the Visual Studio Code extension

    From: [https://github.com/Ivan-Kouznetsov/aartl-vscode-extension](https://github.com/Ivan-Kouznetsov/aartl-vscode-extension) 
