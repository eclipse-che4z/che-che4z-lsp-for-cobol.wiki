Series: *COBOL Dialect API v2* — Article 1 of 4 · [Overview](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/wiki/COBOL-Dialect-API-v2:-Extending-COBOL-Language-Support-Without-a-Jar)

- **1. Getting Started with the Dialect API v2** *(this article)*
- 2. [Inside `IDocumentProcessingContext`](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/wiki/Inside-IDocumentProcessingContext:-Rewriting-Text,-Resolving-Copybooks,-and-Reporting-Diagnostics)
- 3. [Case Study: Building a Production Dialect](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/wiki/Case-Study:-Building-a-Production-Dialect-(DaCo))
- 4. [Publishing and Versioning Your Dialect Extension](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/wiki/Publishing-and-Versioning-Your-Dialect-Extension)

> This series covers **API v2** only. If you maintain a v1 (jar-based) dialect, see the existing v1 documentation instead.

## What is a "dialect" extension?

Many shops run COBOL preprocessors that add custom statements and keywords on top of standard COBOL — think `COPY MAID` for DaCo, or IDMS's embedded DML. **COBOL Language Support** cannot know about every preprocessor in existence, so it exposes a **Dialect API**: a contract that lets a *separate* VS Code extension teach it how to handle one specific dialect.

A dialect extension is registered as an [`extensionDependencies`](https://code.visualstudio.com/api/references/extension-manifest) of `BroadcomMFD.cobol-language-support` and, once activated, calls back into the main extension to say: "when you see this kind of `COPY` statement, hand the text to me."

## v1 vs v2, in one paragraph

**v1** dialects ship a Java `.jar` that the language server loads and runs in-process. **v2** dialects are pure TypeScript: your extension registers a callback that receives the raw document text and rewrites it directly, with no JVM involvement. This is often called the **"java-free"** dialect API. Everything below is v2.

## Core concepts

The v2 surface is deliberately small — one function to get the API, one function to register, one callback:

```ts
import {
  getV2Api,
  IDocumentProcessingContext,
} from "@code4z/cobol-dialect-api";

const v2Api = await getV2Api(extensionId);
```

`getV2Api` locates the running `BroadcomMFD.cobol-language-support` extension, activates it, and validates that it actually exposes a v2 API of the expected shape. It returns either a `V2Api` object or an `Error` — there's no throwing, so you must check `instanceof Error` at every step.

```ts
const unregister = await v2Api.registerDialect(
  {
    name: "SAMPLE",
    description: "SAMPLE dialect support",
    snippets: vscode.Uri.joinPath(extensionUri, "snippets.json"),
    isCopyStatement: (statement) => {
      const match = /^.*\bCOPY\s+SAMPLE(?:\s+"?'?)(\S+)?$/i.exec(statement);
      return match ? { isCopy: true, prefix: match[1] } : { isCopy: false };
    },
  },
  async (context, programUri, text) => {
    // your dialect logic runs here — see article 2
  },
);
```

Two pieces are worth calling out:

- **`isCopyStatement`** teaches the language server to recognize *your* flavor of `COPY` (e.g. `COPY SAMPLE xxx`, `COPY MAID xxx`) so it knows when to route a statement to your handler instead of treating it as a normal copybook include.
- **The handler** (`V2StartProcessingHandler`) is where the actual preprocessing happens. It receives an `IDocumentProcessingContext` — the toolkit for rewriting text, resolving copybooks, and raising diagnostics, covered in depth in article 2.

`registerDialect` returns a `vscode.Disposable` (or an `Error`). Push it onto `context.subscriptions` so the dialect is cleanly unregistered when your extension deactivates.

## Build a minimal dialect extension

This walks through the same shape as the [`sample-dialect-support`](../../sample-dialect-support) reference extension in this repository — clone that folder directly if you'd rather start from working code than type it out.

### 1. Declare the dependency and the API package

`package.json`:

```jsonc
{
  "activationEvents": ["onLanguage:cobol"],
  "extensionDependencies": ["BroadcomMFD.cobol-language-support"],
  "dependencies": {
    "@code4z/cobol-dialect-api": "^1.0.0"
  }
}
```

`activationEvents` is what makes VS Code call your `activate()` at all when a user opens a COBOL file — without it, nothing below ever runs. `extensionDependencies` then guarantees COBOL Language Support itself is activated first, before your `activate()` executes.

### 2. Register the dialect on activation

`src/extension.ts`:

```ts
import * as vscode from "vscode";
import {
  getV2Api,
  IDocumentProcessingContext,
} from "@code4z/cobol-dialect-api";

const DIALECT_NAME = "SAMPLE";

export async function activate(context: vscode.ExtensionContext) {
  const extensionId = context.extension.id;
  const snippets = vscode.Uri.joinPath(context.extensionUri, "snippets.json");
  const outputChannel = vscode.window.createOutputChannel("SAMPLE Dialect Support");

  const v2Api = await getV2Api(extensionId);
  if (v2Api instanceof Error) {
    vscode.window.showErrorMessage(v2Api.toString());
    return;
  }

  const unregister = await v2Api.registerDialect(
    {
      name: DIALECT_NAME,
      description: "SAMPLE dialect support",
      snippets,
      isCopyStatement: (statement: string) => {
        const match = /^.*\bCOPY\s+SAMPLE(?:\s+"?'?)(\S+)?$/i.exec(statement);
        return match ? { isCopy: true, prefix: match[1] } : { isCopy: false };
      },
    },
    async (
      context: IDocumentProcessingContext,
      programUri: vscode.Uri,
      text: string,
    ) => {
      outputChannel.appendLine(`Processing ${programUri.toString()}`);
      // rewrite dialect-specific syntax here, e.g.:
      // context.replace(range, " PIC X(9)");
    },
  );

  if (unregister instanceof Error) {
    vscode.window.showErrorMessage(unregister.toString());
    return;
  }
  context.subscriptions.push(unregister);
}
```

Every failure path returns an `Error` rather than throwing — treat "extension not installed" and "extension too old for this API" as expected, recoverable states, not exceptions.

### 3. Try it

1. Press `F5` in VS Code to launch an Extension Development Host with both COBOL Language Support and your dialect extension active.
2. Open a `.cbl` file containing `COPY SAMPLE somecopybook.` — your `isCopyStatement` regex should match it, and your handler should fire (watch the output channel you created).
3. Iterate on the handler using `context.replace(...)` to rewrite dialect-specific tokens into standard COBOL that the language server's grammar already understands.

## What's next

This article only touched `replace` as a teaser. Article 2 covers the full `IDocumentProcessingContext` toolkit — `replace` vs. `replaceWithMap`, resolving nested copybooks with `resolveCopybook`, inserting generated lines with `insert`, and surfacing errors with `addDiagnostic` — plus when your handler actually runs and what happens if it throws, which is where most of the real preprocessing work happens.
