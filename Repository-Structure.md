The COBOL Language Support VS Code Extension implements the LSP protocol to provide language support functionality. The COBOL LS Extension therefore contains 2 parts: "Client" and "Server". The "Client" is the part that is visible in VS Code and acts as a VS Code Extension, but most of the logic is situated in the "Server" part, which does the actual code analysis and provides results to the "Client" side of the Extension via the LSP protocol.

Repository  
|--[.github](https://github.com/eclipse/che-che4z-lsp-for-cobol/tree/development/.github) (GitHub properties)     
|--[clients](https://github.com/eclipse/che-che4z-lsp-for-cobol/tree/development/clients) (Client part)  
|--[docs/images](https://github.com/eclipse/che-che4z-lsp-for-cobol/tree/development/docs/images) (Images)  
|--[release](https://github.com/eclipse/che-che4z-lsp-for-cobol/tree/development/release) (Release process properties)   
|--[server](https://github.com/eclipse/che-che4z-lsp-for-cobol/tree/development/server) (Server part)  
|--[tests](https://github.com/eclipse/che-che4z-lsp-for-cobol/tree/development/tests) (Integration tests)  

# Server Part
**The server part is written in Java using the maven project structure:**

[server](https://github.com/eclipse/che-che4z-lsp-for-cobol/tree/development/server)  
|--[common](https://github.com/eclipse/che-che4z-lsp-for-cobol/tree/development/server/common)  
|--[dialect-daco](https://github.com/eclipse/che-che4z-lsp-for-cobol/tree/development/server/dialect-daco)  
|--[dialect-idms](https://github.com/eclipse/che-che4z-lsp-for-cobol/tree/development/server/dialect-idms)  
|--[engine](https://github.com/eclipse/che-che4z-lsp-for-cobol/tree/development/server/engine)  
|--[test](https://github.com/eclipse/che-che4z-lsp-for-cobol/tree/development/server/test)  

Let's move deeper into java modules for the server side

## `common` Module
Common module contains interfaces, data models, utility classes, and other structures needed for engine and dialects modules such as:
* `Copybook` infrastructure models and interfaces
* `Dialects` processing models and interfaces
* Error models
* `Mapping` infrastructure
* Abstract Syntax Tree (`AST`) nodes models
* `AST Processors` infrastructure (performing checks, changing `AST`, etc.)
* `Symbolic Table` classes and models
* Utility classes

## `dialect-daco` Module
This module contains all the necessary implementations for `DaCo` dialect processing:
* `Antlr4` files for lexer and parser 
* Dialect-specific `AST` nodes
* Dialect-specific `AST processors`
* Implementation of the **`CobolDialect`** interface

## `dialect-idms` Module
This module contains all the necessary implementations for `IDMS` dialect processing:
* `Antlr4` files for lexer and parser 
* Dialect-specific `AST` nodes
* Dialect-specific `AST processors`
* Implementation of the **`CobolDialect`** interface

## `engine` Module
The engine module contains the main logic for COBOL language processing such as:
* Infrastructure for `client-server` communications
* `Copybook` storage and cache
* `Preprocessor` analysis
* `Dialect` analysis
* `Copybook resolving` infrastructure
* Building `AST`
* Apply checks for `AST` and collect `errors`
* Adjusting, filtering, and prioritizing `errors`
* Prepare analysis results

## `test` Module
The test module contains an engine for testing called the `Use Case Engine`.
  
This test engine is only for testing purposes and does not contain any analysis logic.  
For more information, see [How-to-Create-Tests-Using-Use-Case-Engine](https://github.com/eclipse/che-che4z-lsp-for-cobol/wiki/How-to-Create-Tests-Using-Use-Case-Engine).

# Client Part

The client part contains 3 VS Code Extension Surfaces (clients):

[clients](https://github.com/eclipse/che-che4z-lsp-for-cobol/tree/development/clients)  
|--[cobol-lsp-vscode-extension](https://github.com/eclipse/che-che4z-lsp-for-cobol/tree/development/clients/cobol-lsp-vscode-extension) (COBOL LS Support Extension Surface)  
|--[daco-dialect-support](https://github.com/eclipse/che-che4z-lsp-for-cobol/tree/development/clients/daco-dialect-support) (DaCo Dialect Support Extension Surface)  
|--[idms-dialect-support](https://github.com/eclipse/che-che4z-lsp-for-cobol/tree/development/clients/idms-dialect-support) (Idms Dialect Support Extension Surface)  

## COBOL LS Support Surface

This module contains the main `COBOL LS` extension logic:
* `Client-server` communication from a `client` perspective
* Infrastructure for registering `dialects`
* `Copybook` infrastructure for the client part
* `Settings` and `configurations` providers
* Integration with other `Broadcom` extensions

## `DaCo Dialect Support` Surface
This module provides `DaCo Dialect` registration logic and a surface for `DaCo Dialect Support` VS Code Extension

## `Idms Dialect Support` Surface
This module provides `Idms Dialect` registration logic and a surface for `Idms Dialect Support` VS Code Extension
