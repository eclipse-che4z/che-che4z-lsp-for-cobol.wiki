*A 4-part series on building java-free dialect extensions for COBOL Language Support.*

## Introduction

**COBOL Language Support** provides autocomplete, syntax highlighting, and diagnostics for standard COBOL — but many shops run COBOL preprocessors that layer custom statements and keywords on top of it (Datacom's `COPY MAID`, IDMS's embedded DML, and countless site-specific ones). The extension can't know about every preprocessor in existence, so it exposes a **Dialect API**: a contract that lets a separate VS Code extension teach it how to handle one specific dialect, without forking or patching the main extension.

That API has two generations. **v1** dialects ship a Java `.jar` that runs server-side inside the language server. **v2** — the subject of this series — is **java-free**: your extension registers a plain TypeScript callback that receives the document text directly and rewrites it, with no JVM involved. If you already maintain a v1 dialect, this series won't cover migrating it; it's written for anyone building new dialect support, or evaluating whether to build on v2 going forward.

The series is grounded entirely in real code from this repository — the [`@code4z/cobol-dialect-api`](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/tree/development/clients/cobol-dialect-api) package itself, and three dialect extensions that consume it: [`sample-dialect-support`](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/tree/development/clients/sample-dialect-support) (a minimal reference), [`daco-dialect-support`](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/tree/development/clients/daco-dialect-support) (a production, grammar-based dialect), and [`idms-dialect-support`](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/tree/development/clients/idms-dialect-support) (mentioned only to note that it's still v1, not v2).

## Table of Contents

| # | Article | Covers |
|---|---|---|
| 1 | [Getting Started with the Dialect API v2](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/wiki/Getting-Started-with-the-COBOL-Dialect-API-v2-(Java%E2%80%90Free-Dialects)) | What a dialect extension is, v1 vs. v2 in brief, `getV2Api`/`registerDialect`/`isCopyStatement`, and a full walkthrough matching `sample-dialect-support` |
| 2 | [Inside `IDocumentProcessingContext`](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/wiki/Inside-IDocumentProcessingContext:-Rewriting-Text,-Resolving-Copybooks,-and-Reporting-Diagnostics) | The five methods every v2 dialect is built from: `replace`, `replaceWithMap`, `insert`, `resolveCopybook`, `addDiagnostic` — plus the `Item`/`Token` model, when your handler is actually invoked, and what happens if it throws |
| 3 | [Case Study: Building a Production Dialect](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/wiki/Case-Study:-Building-a-Production-Dialect-(DaCo)) | How DaCo's real, ANTLR4-grammar-based preprocessor composes those five primitives: copybook resolution with suffix validation, implicit-declaration generation, and statement rewriting from a parse tree |
| 4 | [Publishing and Versioning Your Dialect Extension](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/wiki/COBOL-Dialect-API-v2:-Extending-COBOL-Language-Support-Without-a-Jar) | Packaging with esbuild, `extensionDependencies`, the runtime version-compatibility check, and the three version numbers you're actually tracking |

## Summary

By the end of the series:

- You'll know **why v2 exists** — no jar, no JVM, a TypeScript callback that gets the raw document text — and how it differs from v1 in one sentence: v1 processes in Java server-side, v2 processes in your extension client-side.
- You'll be able to **register a dialect** (`getV2Api`, `registerDialect`, `isCopyStatement`) and handle every `Error`-returning failure path the way the reference extensions do, rather than letting them surface as unhandled rejections.
- You'll know the **entire editing surface** a v2 dialect has available — five methods on `IDocumentProcessingContext` — and when to reach for each: `replace` for 1:1 swaps, `replaceWithMap` when generated COBOL needs to stay navigable back to dialect tokens, `insert` for boilerplate with no source counterpart, `resolveCopybook` to reuse the language server's own copybook search, and `addDiagnostic` to report problems at any pipeline stage.
- You'll know **when your handler actually runs** (a language-server-driven LSP request, not a VS Code document-change event), that every edit you issue is batched against the original text rather than a live buffer, and that an uncaught exception in your handler fails analysis for that document outright rather than degrading into a diagnostic.
- You'll have seen those five methods **hold up at production scale** — DaCo's grammar-based preprocessor doesn't need anything beyond them, whether its data comes from a regex match or an ANTLR parse tree.
- You'll know what it takes to **ship and version** your own dialect extension: bundling so the `.vsix` doesn't need `node_modules`, declaring `extensionDependencies` (which only guarantees install order, not compatibility), and why the real compatibility check happens at runtime, not in the manifest.

Start with [article 1](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/wiki/Getting-Started-with-the-COBOL-Dialect-API-v2-(Java%E2%80%90Free-Dialects), or jump straight to [`sample-dialect-support`](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/tree/development/clients/sample-dialect-support) if you'd rather read working code first and come back to the explanations as needed.
