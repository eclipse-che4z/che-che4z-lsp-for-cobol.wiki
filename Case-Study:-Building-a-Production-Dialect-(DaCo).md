Series: *COBOL Dialect API v2* — Article 3 of 4 · [Overview](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/wiki/COBOL-Dialect-API-v2:-Extending-COBOL-Language-Support-Without-a-Jar)

- 1. [Getting Started with the Dialect API v2](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/wiki/Getting-Started-with-the-COBOL-Dialect-API-v2-(Java%E2%80%90Free-Dialects))
- 2. [Inside `IDocumentProcessingContext`](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/wiki/Inside-IDocumentProcessingContext:-Rewriting-Text,-Resolving-Copybooks,-and-Reporting-Diagnostics)
- **3. Case Study: Building a Production Dialect** *(this article)*
- 4. [Publishing and Versioning Your Dialect Extension](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/wiki/Publishing-and-Versioning-Your-Dialect-Extension)

Articles 1 and 2 built and inspected a small, regex-based dialect. This article walks through [`daco-dialect-support`](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/tree/development/clients/daco-dialect-support), a real dialect shipped for Datacom's `COPY MAID` preprocessor, to show how the same five `IDocumentProcessingContext` primitives scale up to a grammar-based, production-grade preprocessor.

> DaCo also ships a legacy V1 (jar-based) implementation behind a settings toggle (`SettingsService.getApiVersion()`). This article covers **only its V2 code path** — the `v2Api()` branch in `extension.ts` and the engine code it calls.

## From regex to grammar

The sample dialect from articles 1–2 recognized statements with hand-written regular expressions. That works for a handful of simple statement shapes, but DaCo's dialect has a real grammar, so it parses with **ANTLR4** instead: `ProgramLexer`/`ProgramParser` for the overall program structure, `StatementsLexer`/`StatementsParser` for individual dialect statements, and `CopybookContentLexer`/`CopybookContentParser` for copybook bodies. Visitors (`ProgramVisitor`, `StatementsVisitor`, `CopybookContentVisitor`) walk the parse trees and produce plain descriptor objects (`CopybookDescriptor`, `StatementDescriptor`, `VariableDescriptor`).

This is the important structural point: **the Dialect API doesn't care how you got your data.** Whether tokens come from a regex match (`SAMPLE`) or an ANTLR parse tree (`DaCo`), they end up flowing through the exact same `replace` / `replaceWithMap` / `insert` / `resolveCopybook` / `addDiagnostic` calls from article 2. A grammar buys you correctness and maintainability as statement complexity grows — it doesn't change the API surface you write against.

## The orchestration: `DaCoPreprocessor.execute`

Everything starts from one method that runs, in order, for every document:

```ts
public async execute(
  context: IDocumentProcessingContext,
  _programUri: vscode.Uri,
  text: string,
) {
  text = this.cleanup(context, text);
  const programInfo = await this.copybookPreprocessor.execute(context, text);
  const variables = programInfo.accumulator.generateDescriptors();

  processCopyFrom(context, variables, this.messageService);
  generatePredefinedVariables(
    context, variables, programInfo.dataDivisionExists,
    programInfo.linkageSectionNameEnd, programInfo.workingStorageNameEnd,
    programInfo.procedureDivisionNameStart,
  );
  generatePredefinedSections(
    context, programInfo.sections, programInfo.procedureDivisionNameEnd,
  );

  const statementDescriptors = this.collectStatementsDescriptors(context, text);
  this.processStatements(statementDescriptors, context);
}
```

Five distinct passes, each contributing its own edits through the same `context`: strip Datacom-specific markup, resolve copybooks, generate implicit boilerplate the program didn't declare, then rewrite the actual dialect statements. Let's take the two passes that best show off the API primitives: copybook resolution and statement rewriting.

## Deep dive: copybook resolution with suffix validation

DaCo copybooks are referenced with a name and a *usage suffix* (e.g. a `WRK` suffix means "the working-storage variant of this copybook"). `CopybookPreprocessor.processCopybooks` validates the suffix before ever calling `resolveCopybook`:

```ts
this.validateMissingSuffix(context, descriptor.suffix, descriptor.statementRange);
this.validateInvalidSuffix(context, descriptor.suffix, descriptor.suffixRange);

const hasWrkSuffix = descriptor.suffix?.toUpperCase() === WRK_SUFFIX;
let copybookName = descriptor.name;
if (hasWrkSuffix) {
  parentNameSuffix = extractSuffix(descriptor.parentName);
} else {
  copybookName = descriptor.name + (descriptor.suffix ? `_${descriptor.suffix}` : "");
}

const copybook = await context.resolveCopybook(
  copybookName,
  descriptor.statementRange,
  descriptor.nameRange,
);

if (!copybook) {
  context.addDiagnostic(
    new vscode.Diagnostic(descriptor.nameRange, this.messageService.get("copybook.not_found", descriptor.name)),
  );
  context.replace(descriptor.statementRange, "");
  continue;
}

// Recurse using the copybook's own context — see article 2.
const variables = this.insertCopybookContent(context, copybook, descriptor.level, parentNameSuffix);
```

`validateMissingSuffix` and `validateInvalidSuffix` each raise a `vscode.DiagnosticSeverity.Warning` diagnostic without blocking resolution — a missing or malformed suffix is a code-quality warning, not a fatal error, so DaCo still attempts resolution afterward. Only an actual resolution failure escalates to replacing the statement text. This is a pattern worth copying: **validate and warn early, but only tear out text when the dialect truly can't proceed.**

## Deep dive: generating implicit declarations

Datacom programs are allowed to *omit* certain sections and variables and rely on Datacom to supply them implicitly. Since the language server only sees what's actually in the text, DaCo has to materialize that implicit content itself using `insert` (introduced in article 2):

```ts
export function generatePredefinedSections(
  context: IDocumentProcessingContext,
  sections: string[],
  procedureDivisionLine?: number,
) {
  if (!procedureDivisionLine || procedureDivisionLine < 0) return;

  const predefinedSection = new Set(SettingsService.getPredefinedSections());
  sections.forEach((existing) => predefinedSection.delete(existing));
  if (predefinedSection.size === 0) return;

  let text = "";
  for (const section of predefinedSection) {
    text += `       ${section} SECTION.\n           STOP RUN.\n`;
  }
  context.insert(procedureDivisionLine, text, IMPLICIT_DACO_SECTIONS);
}
```

Two details generalize beyond DaCo:

- It diffs against what's **already present** (`sections`, gathered by the parser) before generating anything — idempotent, and it never duplicates a section the program declared itself.
- `SettingsService.getPredefinedSections()` makes the *set* of implicit sections user-configurable, because "which sections Datacom supplies implicitly" is a site-specific convention, not a language constant. If your dialect has similarly configurable conventions, route them through VS Code settings rather than hard-coding them.

`generatePredefinedVariables` follows the same shape for implicit `WORKING-STORAGE`/`LINKAGE` variables, including small heuristics like detecting Datacom's `TBF`/`TBL` table-naming convention to generate the matching control variables (`RCUxxx-Bn`, `TBOxxx-Xn`, etc.) — worth reading directly in [`predefined.ts`](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/tree/development/clients/daco-dialect-support/src/predefined.ts) if your dialect has similar table/naming conventions to mirror.

## Deep dive: rewriting statements from a parse tree

`processStatements` is where parsed statements become COBOL, via the same `replace`/`replaceWithMap` split from article 2 — the difference is that `Item`/`Token` trees are now built by recursively walking parser output instead of indexing into a regex match:

```ts
private processStatements(descriptors: StatementDescriptor[], context: IDocumentProcessingContext) {
  descriptors.forEach((descriptor) => {
    if (descriptor.children.length > 0) {
      context.replaceWithMap(
        descriptor.range,
        descriptor.statementRange,
        this.traverseChildren(descriptor.children),
        descriptor.filler,
      );
    } else {
      context.replace(descriptor.statementRange, descriptor.filler);
    }
    descriptor.diagnostics.forEach((d) =>
      context.addDiagnostic(new vscode.Diagnostic(descriptor.statementRange, this.messageService.get(d.template), d.severity)),
    );
  });
}

private traverseChildren(children: StatementDescriptor[]): Item[] {
  const items: Item[] = [];
  let index = 0;
  children.forEach((child) => {
    if (child.type === "VARIABLE") {
      const tokens: Token[] = [];
      const name = `VAR_${index++}`;
      if (child.children.length > 0) {
        this.createTokens(tokens, name, child.children);
      }
      items.push({ type: "VARIABLE", tokens });
    }
  });
  return items;
}
```

A statement with no children is a direct `replace`. A statement with children — e.g. a dialect statement that references one or more variable operands — becomes a `replaceWithMap` whose `Item[]` is built by recursively descending into nested `VARIABLE_USAGE` children, so a variable that itself has qualifiers gets a chain of tokens rather than a single flat one. The recursion terminates naturally at parse-tree leaves; token names (`VAR_0`, `VAR_0_USG_1`, ...) are generated rather than hand-labeled, since there's no fixed statement shape to name positions against the way the `SAMPLE` dialect could (`VAR1`, `GR1`, ...).

The takeaway: **`replaceWithMap`'s `Item`/`Token` model has no depth limit and no requirement that tokens map 1:1 to a fixed template.** It's equally suited to a hand-rolled regex with five named groups and a grammar-driven visitor producing an arbitrarily deep tree — pick whichever matches your dialect's actual complexity.

## Diagnostics from parsing itself

Independent of statement rewriting, both parsing passes surface lexer/parser errors and visitor-collected diagnostics straight to the context:

```ts
addParsingErrors(context, [...lexerErrors.errors, ...parserErrors.errors]);
// ...
visitor.diagnostics.forEach((d) => context.addDiagnostic(d));
```

Treat `addDiagnostic` as available at every layer of your pipeline — parsing, resolution, and generation alike — not just as a final validation step. DaCo raises diagnostics from all three.

## What this case study reinforces

- The API surface from article 2 (five methods) is genuinely sufficient for a real, multi-pass, grammar-based preprocessor — DaCo doesn't reach for anything outside it.
- Validate and warn before you attempt resolution; only replace/strip text when resolution actually fails.
- Route dialect-specific conventions (implicit sections, table-naming patterns) through settings rather than constants, since they're shop-specific, not language-specific.
- `Item`/`Token` trees can be built however fits your statement's actual structure — fixed-shape regex captures or recursive visitor output both work.

## What's next

Article 4 covers what it takes to ship a dialect extension like this one: `package.json` requirements, versioning against the main extension's API, and marketplace publishing.
