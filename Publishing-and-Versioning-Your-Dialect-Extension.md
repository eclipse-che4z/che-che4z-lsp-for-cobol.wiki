Series: *COBOL Dialect API v2* — Article 4 of 4 · [Overview](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/wiki/COBOL-Dialect-API-v2:-Extending-COBOL-Language-Support-Without-a-Jar)

- 1. [Getting Started with the Dialect API v2](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/wiki/Getting-Started-with-the-COBOL-Dialect-API-v2-(Java%E2%80%90Free-Dialects))
- 2. [Inside `IDocumentProcessingContext`](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/wiki/Inside-IDocumentProcessingContext:-Rewriting-Text,-Resolving-Copybooks,-and-Reporting-Diagnostics)
- 3. [Case Study: Building a Production Dialect](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/wiki/Case-Study:-Building-a-Production-Dialect-(DaCo))
- **4. Publishing and Versioning Your Dialect Extension** *(this article)*

Your dialect extension is a normal VS Code extension that happens to depend on another extension's runtime API. That dependency shapes three things covered here: what actually has to ship inside your `.vsix`, how your extension declares and survives version drift against the main extension, and what to track across the three independent version numbers involved.

## `@code4z/cobol-dialect-api` is a published npm package

Unlike the main COBOL Language Support extension (which is only distributed as a `.vsix`), `@code4z/cobol-dialect-api` is published to the public npm registry — install it like any other dependency:

```bash
npm install @code4z/cobol-dialect-api
```

Inside this monorepo, `sample-dialect-support`, `idms-dialect-support`, and `daco-dialect-support` instead depend on it via a local path (`"@code4z/cobol-dialect-api": "file:../cobol-dialect-api"`) purely so their CI can build and test against the in-repo source without a publish round-trip first. As an external dialect author, you don't need that — pin a version range against the npm registry release the normal way.

## What ships in the `.vsix`

Dialect extensions in this repo bundle with **esbuild** rather than shipping `node_modules`:

```jsonc
"scripts": {
  "vscode:prepublish": "npm run build",
  "build": "esbuild src/extension.ts --bundle --sourcemap --target=node16.17.1,chrome108 --outdir=dist --external:vscode --format=cjs",
  "package": "vsce package --no-dependencies"
}
```

`--external:vscode` excludes only the `vscode` module (which is injected by the extension host at runtime); everything else, including `@code4z/cobol-dialect-api`, gets bundled straight into `dist/extension.js`. `vsce package --no-dependencies` then skips `node_modules` entirely when building the `.vsix`, since there's nothing left in it that the bundle needs. If you set up packaging from scratch, this combination (bundle everything except `vscode`, package with `--no-dependencies`) is the one to copy — it keeps your `.vsix` small and avoids shipping a `node_modules` tree that includes dev-only tooling.

## Declaring the dependency on the main extension

Your `package.json` needs `extensionDependencies`, which VS Code Marketplace uses to guarantee the main extension is installed (and activated first) alongside yours:

```json
"extensionDependencies": [
  "BroadcomMFD.cobol-language-support"
]
```

Two things worth knowing:

- **VS Code doesn't support version ranges here** — `extensionDependencies` is a list of extension IDs, not `id@range`. You cannot declare "requires COBOL Language Support >= 2.5" at the manifest level; version compatibility has to be checked at runtime instead (next section).
- **Dialects can depend on other dialects.** `daco-dialect-support` lists both the main extension and `BroadcomMFD.cobol-language-support-for-idms` — if your dialect's copybooks or statements assume another dialect is also active, declare it the same way.

Also set `engines.vscode` to the VS Code API version your code actually needs (the dialects in this repo currently target `^1.74.0`) — this gates installability on old VS Code versions, independent of the COBOL Language Support compatibility check.

## The runtime version check, and why it matters more than the manifest

Because `extensionDependencies` can't express "I need API v2, and I need it to look like *this*," `getV2Api`/`getV1Api` do that validation themselves, every time, in layers:

```ts
const main = vscode.extensions.getExtension<unknown>(MainExtensionId);
if (main === undefined) {
  return new Error(`Cannot find COBOL Language Support extension ${MainExtensionId}`);
}
const api = await main.activate();
if (typeof api !== "object" || api === null || !("version" in api) || typeof api.version !== "string") {
  return new Error(`Update to the latest version of COBOL Language Support to use API features.`);
}
if (!("v2" in api)) {
  return new Error(`Update to the latest version of COBOL Language Support to use API features.`);
}
const v2 = api.v2;
if (!isV2Api(v2)) {
  return new Error(`The v2 API of COBOL Language Support (${main.id}) version ${main.packageJSON.version} does not match the expected signature.`);
}
```

Each layer distinguishes a different failure mode:

1. **Not installed at all** — `getExtension` returns `undefined`.
2. **Installed, but too old to expose an API object shaped as expected** — the `version`/`v2` presence checks.
3. **Installed and exposes a `v2`, but the shape doesn't match what this copy of `@code4z/cobol-dialect-api` expects** — `isV2Api` checks that `registerDialect` exists and takes exactly 3 arguments, a structural check against accidental incompatible changes.

Every one of these returns an `Error` value rather than throwing. **Do the same in your own `activate()`** — check `instanceof Error` after every `getV2Api`/`registerDialect` call and surface it with `vscode.window.showErrorMessage`, exactly as the sample dialect does. A user without COBOL Language Support installed, or running an old version of it, should see a clear message — not an unhandled rejection in the extension host log.

## Three version numbers, tracked independently

There isn't one "the version" to reason about — there are three, and they move independently:

| Version | Where it lives | What it gates |
|---|---|---|
| COBOL Language Support's own release | `cobol-lsp-vscode-extension/package.json` (`version`) | The Marketplace release the user has installed — what `main.packageJSON.version` reports in the error message above |
| `@code4z/cobol-dialect-api` | This package's `package.json` (currently `1.0.0` on npm) | The shape of the TypeScript interfaces (`V2Api`, `IDocumentProcessingContext`, `Item`/`Token`, ...) you compile your dialect against |
| Your dialect extension | Your own `package.json` | What users install from the Marketplace for your dialect specifically |

The runtime check in the previous section is what actually connects the first two at runtime — the npm package version tells you which interfaces you *coded against*, but only the live `isV2Api`/`isV1Api` structural check tells you whether the *installed* main extension still honors them. Bump your dialect extension's own version whenever you change dialect-specific behavior, independent of whether the API package changed at all.

## Testing against the API before you publish

Bundle-and-package doesn't validate that your `registerDialect` call still matches what the main extension expects — that only shows up by actually activating both extensions together. This repo's CI does exactly that for its own dialects: it builds the main extension's `.vsix`, builds each dialect's `.vsix`, and runs integration tests (`test:integration`) with both installed in the same Extension Development Host. Replicate the same shape for your own dialect — install a released COBOL Language Support `.vsix` alongside your unpackaged extension (`F5`, as in article 1) and exercise the registration path before every release, rather than trusting that "it compiled" means "it activates."

## Summary

- Depend on the published `@code4z/cobol-dialect-api` npm package; the `file:` dependency you'll see in this repo is a monorepo convenience, not a distribution model to copy.
- Bundle with esbuild (`--external:vscode`) and package with `vsce package --no-dependencies` to keep the `.vsix` lean.
- `extensionDependencies` guarantees install/activation order, not version compatibility — that check happens at runtime in `getV1Api`/`getV2Api`, and your own `activate()` should treat every `Error` return from them as an expected, user-facing condition.
- Track your dialect extension's own version independently of the API package version — they answer different questions.

This closes the v2 series. See the [overview](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/wiki/COBOL-Dialect-API-v2:-Extending-COBOL-Language-Support-Without-a-Jar) for the full series summary, or go straight to the [`sample-dialect-support`](https://github.com/eclipse-che4z/che-che4z-lsp-for-cobol/tree/development/clients/sample-dialect-support) source to start building.
