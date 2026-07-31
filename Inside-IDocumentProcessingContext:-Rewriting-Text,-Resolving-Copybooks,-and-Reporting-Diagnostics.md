Series: *COBOL Dialect API v2* — Article 2 of 4 · [Overview](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/wiki/COBOL-Dialect-API-v2:-Extending-COBOL-Language-Support-Without-a-Jar)

- 1. [Getting Started with the Dialect API v2](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/wiki/Getting-Started-with-the-COBOL-Dialect-API-v2-(Java%E2%80%90Free-Dialects))
- **2. Inside `IDocumentProcessingContext`** *(this article)*
- 3. [Case Study: Building a Production Dialect](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/wiki/Case-Study:-Building-a-Production-Dialect-(DaCo))
- 4. [Publishing and Versioning Your Dialect Extension](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/wiki/Publishing-and-Versioning-Your-Dialect-Extension)

Article 1 registered a dialect and stubbed out a handler. This article covers the object that handler actually receives — `IDocumentProcessingContext` — and the five methods it exposes: `replace`, `replaceWithMap`, `insert`, `resolveCopybook`, and `addDiagnostic`. Every non-trivial **V2** dialect — `SAMPLE` and `DaCo` in this repo, and any dialect you build — is written entirely out of these five calls. (IDMS is not an example here: it's still a V1, jar-based dialect and never touches this object — see article 3.)

## When does your handler actually run?

Nothing so far has said what actually triggers `V2StartProcessingHandler` — and it isn't tied to VS Code's own document-change events in your extension. The language server sends a custom LSP request, `dialect/process`, to the client whenever its own analysis reaches a document tagged with your dialect. The client's [`DialectService`](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/blob/development/clients/cobol-lsp-vscode-extension/src/dialect/DialectService.ts) looks up your registered handler by dialect name, builds a fresh `IDocumentProcessingContext`, awaits your handler, and serializes the resulting edits back to the server:

```ts
languageClientService.addRequestHandler(
  "dialect/process",
  async (dialectName: string, programUri: vscode.Uri, text: string) => {
    const handler = this.handlers.get(dialectName);
    if (handler) {
      const context: Context = new Context(this, dialectName, programUri, programUri);
      try {
        await handler(context, programUri, text);
      } catch (e) {
        this.outputChannel?.appendLine(`Dialect ${dialectName} processing fails. Cause: ${JSON.stringify(e)}`);
        throw e;
      }
      return this.serializeResults(programUri, context);
    }
    // ...
  },
);
```

Your handler runs on the server's schedule, not yours — and that also determines what happens if it throws: the exception is logged and **re-thrown**, failing that `dialect/process` request for the document. An uncaught exception doesn't degrade gracefully into a diagnostic; it fails analysis for that document outright. Wrap your handler body in `try`/`catch` and prefer `addDiagnostic` for anything you can anticipate — reserve uncaught exceptions for genuine bugs you'd want surfaced loudly during development, not for expected failure cases like a missing copybook.

## One context per document

Your `V2StartProcessingHandler` is called once for the main program. If your dialect resolves a nested copybook (via `resolveCopybook`, below), you get back a **new** `IDocumentProcessingContext` scoped to that copybook's text — mutations you make through it apply to the copybook, not the parent program. Recursing into copybooks means recursing with the *returned* context, not reusing the outer one.

## Edits are batched against a text snapshot

None of `replace`, `replaceWithMap`, or `insert` mutate a live buffer as you call them — each just appends to an internal list of edits (`this.replacements.push(...)`, and so on) that's only applied once your handler returns and its results are serialized back to the language server. That means every `range`/`line` you pass during a single handler invocation is always relative to the **original** text your handler received — never to a buffer that's shifting as your own earlier calls take effect.

One consequence follows directly from that: if two calls — two `replace`s, or a `replace` and a `replaceWithMap` — target **overlapping ranges**, the result is unexpected behavior, not something to rely on. Compute non-overlapping ranges up front from your parse (as DaCo does — see article 3) rather than issuing corrective or overlapping edits against the same span.

## `replace` — direct text substitution

```ts
replace(range: vscode.Range, text: string): void;
```

The simplest edit: swap whatever is at `range` for `text`. Use it when there's a clean 1:1 mapping between the dialect syntax and its COBOL equivalent, or when you just need to delete a statement outright. From the DaCo dialect's copybook resolution logic:

```ts
// Statement can't be resolved as a normal copybook — remove it from the merged source.
if (descriptor instanceof CopybookDescriptorPD) {
  context.replace(descriptor.nameRange, "");
  continue;
}
```

## `replaceWithMap` — token-aware rewriting

```ts
replaceWithMap(
  range: vscode.Range,
  statementRange: vscode.Range,
  tokenItems: Item[],
  replacementMap: string,
): void;
```

Real dialect statements often expand into *multiple* generated COBOL lines built from *multiple* captured tokens — and you still want hover/go-to-definition on the generated code to point back at the original dialect tokens. `replaceWithMap` carries that mapping alongside the replacement.

- `tokenItems: Item[]` — each `Item` is `{ tokens: Token[], type?: "VARIABLE" | "PROCEDURE" }`, and each `Token` is `{ name: string, range: vscode.Range }`, where `range` points at the token's location in the **original** dialect source.
- `replacementMap: string` — a template for the generated COBOL, with `{tokenName}` placeholders that get resolved against the `tokenItems` you supplied.

The `SAMPLE` dialect's `PROC var1 OF gr1 BY var2 OF gr2 DO sec1 WITH par1 AND par2 FROM sec2, proc` statement expands to three COBOL statements this way:

```ts
const items: Item[] = [
  createItemFromParams(line, result.params, [0, 1]), // VAR1 OF GR1
  createItemFromParams(line, result.params, [2, 3]), // VAR2 OF GR2
  createItemFromParams(line, result.params, [5, 4]), // PAR1 OF SEC1
  createItemFromParams(line, result.params, [6, 7]), // PAR2 OF SEC2
  createItemFromParams(line, result.params, [8]),    // PROC
];

const replacementMap =
  `       MOVE {VAR1} OF {GR1} TO {VAR2} OF {GR2}.\n` +
  `       PERFORM {PAR1} OF {SEC1} THRU {PAR2} OF {SEC2}.\n` +
  `       PERFORM {PROC}.`;

context.replaceWithMap(range, statementRange, items, replacementMap);
```

Each `{VAR1}`, `{GR1}`, etc. in the template resolves against the token of the same name, and the token's original `range` is preserved for navigation. `statementRange` is the span of the *whole* dialect statement (used for diagnostics/mapping bookkeeping), while `range` is the specific span being replaced.

Tag an `Item` with `type: "VARIABLE"` or `"PROCEDURE"` when the generated token refers to a data name or a procedure/paragraph name respectively — the language server uses this to link the token into its symbol index (definitions, references) rather than treating it as opaque text.

## `insert` — adding text that doesn't exist in the source

```ts
insert(line: number, text: string, source: string): void;
```

Some dialects need to inject boilerplate that has no corresponding statement in the original file at all — for example, DaCo's implicit `WORKING-STORAGE`/`LINKAGE` variables and predefined sections:

```ts
export const IMPLICIT_DACO_SECTIONS = "implicit:///implicitDaCo/SECTIONS.cpy";

export function generatePredefinedSections(
  context: IDocumentProcessingContext,
  sections: string[],
  procedureDivisionLine?: number,
) {
  // ... build `text` containing one SECTION per missing predefined section ...
  context.insert(procedureDivisionLine, text, IMPLICIT_DACO_SECTIONS);
}
```

`line` is where the generated text is inserted; `source` is a synthetic identifier (often an `implicit://` URI, as above) that shows up when the language server reports where a symbol came from — since there's no real file backing this text, `source` is what lets diagnostics and navigation still point somewhere meaningful.

## `resolveCopybook` — pulling in nested copybooks

```ts
resolveCopybook(
  copybookName: string,
  statementRange: vscode.Range,
  nameRange: vscode.Range,
): Promise<{ context: IDocumentProcessingContext; uri: vscode.Uri; text: string } | undefined>;
```

Call this whenever your dialect's own `COPY` variant needs to pull in another file — it reuses the language server's existing copybook search (local folders, mainframe datasets, USS, Endevor — whatever the user configured) instead of you reimplementing resolution. It returns `undefined` if the copybook couldn't be found, in which case you should both replace the failed statement and raise a diagnostic:

```ts
const copybook = await context.resolveCopybook(
  copybookName,
  descriptor.statementRange,
  descriptor.nameRange,
);

if (!copybook) {
  context.addDiagnostic(
    new vscode.Diagnostic(descriptor.nameRange, messageService.get("copybook.not_found", descriptor.name)),
  );
  context.replace(descriptor.statementRange, "");
  return;
}

// Recurse using the copybook's own context, not the parent's:
await processDocument(copybook.context, copybook.uri, copybook.text);
```

`statementRange` and `nameRange` matter for more than diagnostics placement — they're also what the language server uses to wire up "go to definition" from the `COPY`-equivalent statement to the resolved file.

## `addDiagnostic` — surfacing problems

```ts
addDiagnostic(diagnostic: vscode.Diagnostic): void;
```

Plain `vscode.Diagnostic` objects — construct them the same way you would for any VS Code extension, including severity:

```ts
context.addDiagnostic(
  new vscode.Diagnostic(
    suffixRange,
    "Invalid layout usage suffix",
    vscode.DiagnosticSeverity.Warning,
  ),
);
```

The API also exports a shared diagnostic code for the most common case:

```ts
import { CODE_MISSING_COPYBOOK } from "@code4z/cobol-dialect-api";

const diagnostic = new vscode.Diagnostic(nameRange, "Copybook not found");
diagnostic.code = CODE_MISSING_COPYBOOK;
context.addDiagnostic(diagnostic);
```

Setting `diagnostic.code` to `CODE_MISSING_COPYBOOK` for missing-copybook cases (rather than a dialect-specific string) lets any tooling that already matches on that code — quick fixes, problem-matchers, telemetry — recognize your diagnostic the same way it recognizes the language server's own.

## Method cheat sheet

| Method | Use it to... |
|---|---|
| `replace(range, text)` | Swap or delete a span of text 1:1 |
| `replaceWithMap(range, statementRange, items, map)` | Expand one dialect statement into several COBOL statements while keeping generated tokens navigable back to their source |
| `insert(line, text, source)` | Inject generated text with no source counterpart (implicit sections/variables) |
| `resolveCopybook(name, statementRange, nameRange)` | Pull in a nested copybook using the language server's existing resolution logic |
| `addDiagnostic(diagnostic)` | Report an error/warning at a specific range |

## What's next

Article 3 walks through a production dialect end-to-end, showing how these five primitives compose into a real preprocessor: statement extraction, predefined-section generation, and copybook resolution working together.
