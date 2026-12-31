# ALCops MCP Server

[![NuGet](https://img.shields.io/nuget/v/ALCops.Mcp?logo=nuget&label=NuGet)](https://www.nuget.org/packages/ALCops.Mcp)
[![NuGet Downloads](https://img.shields.io/nuget/dt/ALCops.Mcp?logo=nuget&label=Downloads)](https://www.nuget.org/packages/ALCops.Mcp)
[![Build](https://img.shields.io/github/actions/workflow/status/ALCops/mcp-server/build-and-release.yml?logo=github&label=Build)](https://github.com/ALCops/mcp-server/actions)
[![License](https://img.shields.io/github/license/ALCops/mcp-server)](LICENSE)

> **Version 1.0 is being built in [ALCops/dotnet-tool](https://github.com/ALCops/dotnet-tool).** Fixes for 0.x still ship from this repository until the first 1.0 alpha is out. Please open new issues in the [new repository](https://github.com/ALCops/dotnet-tool/issues).

An [MCP](https://modelcontextprotocol.io/) server that brings AL **code fixes** to AI assistants, and re-exposes Microsoft's own AL MCP tools alongside them. Lets Claude, Cursor, and other MCP clients compile Business Central AL projects, browse rules, and apply fixes — all without leaving the conversation.

Microsoft's `almcp` covers compiling, diagnostics, symbols, publishing, tests and translations, but has no code-fix capability at all (its LSP mode explicitly advertises `CodeActionProvider = false`) and no way to enumerate rules. Those two gaps are what this server adds; everything else it proxies straight through, so you get one endpoint instead of two.

## Quick Start

```sh
dotnet tool install -g Microsoft.Dynamics.BusinessCentral.Development.Tools
dotnet tool install -g ALCops.Mcp
```

Add to your `.mcp.json` (Claude Code) or `claude_desktop_config.json` (Claude Desktop):

```json
{
  "mcpServers": {
    "alcops": {
      "command": "alcops-mcp"
    }
  }
}
```

## Requirements

- [.NET 10.0](https://dotnet.microsoft.com/download/dotnet/10.0) SDK or Runtime
- BC Development Tools **v18.0 or higher** from the `Microsoft.Dynamics.BusinessCentral.Development.Tools` dotnet tool. Alternatively, point `--devtools-path` or `BCDEVELOPMENTTOOLSPATH` at any directory containing the DevTools DLLs (e.g. the AL VS Code extension's `bin/<platform>` folder).

> **Note:** v16 and earlier are not supported — the BC Development Tools DLLs introduced breaking API changes in v17. `almcp` also first shipped in v17, so on an older toolchain only the native tools below are available.

### Platform support

| OS | How `almcp` is launched | Notes |
|----|-------------------------|-------|
| Windows | Native `almcp.exe` | Ships in the nupkg. |
| Linux | `dotnet almcp.dll` | The nupkg has no extension-less launcher; the server falls back to the dotnet host automatically. |
| macOS | `dotnet almcp.dll` | Same as Linux. |

The native tools (`list_rules`, `get_fixes`, `apply_fix`, `apply_fix_all`) work on every OS regardless of `almcp` availability. `analyze` wraps `al_compile` and therefore needs `almcp`.

## Tools

### Native (this server)

| Tool | Description |
|------|-------------|
| `list_rules` | List analyzer rules with metadata (ID, title, severity, category, cop). |
| `get_fixes` | Get available code fixes for a specific diagnostic at a location. Returns `{ diagnosticId, filePath, line, column, fixes: [{ equivalenceKey, title, providerName }] }`; when nothing matches, the error `NotFound` with a `reason` (see [Errors](#errors)). You need a fix's `equivalenceKey` only when a rule offers several fixes; otherwise `apply_fix` can be called directly. A listed fix can still be refused by `apply_fix` / `apply_fix_all` as `NotFound` with reason `UnsupportedFix` when it adds, removes or renames files or edits a file outside the project. |
| `apply_fix` | Apply a code fix to resolve a diagnostic. `equivalenceKey` is optional: without it the rule's single fix is applied, and a rule with several distinct fixes is the error `Ambiguous` with `candidates`. Returns `{ applied, dryRun, diagnosticId, fixTitle, equivalenceKey, filePath, changes }`: `equivalenceKey` is the key that was applied and `changes` lists every file the fix changes as `{ filePath, diff, truncated }` (see [Previewing a fix](#previewing-a-fix)). With `dryRun: true` nothing is written and `applied` is `false`. Writes the fixed content to disk unless the file changed after the fix was computed (error `Stale`). A fix that edits several files writes all of them or none (`Stale` if any of them changed); a fix that adds, removes or renames files, or edits a file outside the project, is `NotFound` with `reason: UnsupportedFix` and nothing is written; a file that cannot be read, decoded or written is `Faulted` with `reason` `ReadFailed`, `UnsupportedEncoding` or `WriteFailed`. The write is atomic (sibling temp file renamed over the target) and keeps the file's encoding, BOM and line endings. |
| `apply_fix_all` | Apply a code fix to every occurrence of a diagnostic rule across a project or a single file (like VS Code's "Fix all in workspace"). Writes to disk unless `dryRun` is set. `changes` (`{ filePath, diff, truncated }`) describes exactly the files in `filesChanged`: every computed change on a dry run, the written files otherwise, none after a rolled-back batch, except files the rollback could not restore, which stay in `filesChanged`; `conflicts` carry no diff. A rule with several distinct fixes and no `equivalenceKey` is the error `Ambiguous` with `candidates`. Every file the fix changes is written, including side edits to files without an occurrence; a fix that adds, removes or renames files, or edits a file outside the project, is `NotFound` with `reason: UnsupportedFix` and nothing is written. A fix-all whose changes include side edits to files without an occurrence is written all or none: if any file has a phase-1 conflict, nothing is written (`applied: false`, every stale file in `conflicts`, every occurrence in `unfixedDiagnostics`). Zero occurrences is a success (`applied: false`, `diagnosticsFound: 0`), except a rule the project ruleset suppresses (`NotFound` with `reason: SuppressedByRuleset`) or one that no loaded analyzer reports (`NotFound` with `reason: NoAnalyzerForRule`). Files that changed on disk mid-operation are skipped and listed in `conflicts`; the rest are written as one batch — if any write fails, every file already written in that call is restored and nothing from the batch is kept. A batch that fails and is rolled back is a normal (non-`isError`) result with `applied: false`, the failure in `message` and every staged file in `conflicts`, because the per-file outcome is in the body; only argument, lookup and single-file write failures use the error envelope. |
| `analyze` | Compile with all configured analyzers and return structured cop + compiler diagnostics (analyzer, hasFix, filters, summary). Wraps `al_compile` with `onlyErrors: false`; needs `almcp`. |

### Proxied from Microsoft's `almcp`

`al_compile`, `al_build`, `al_getdiagnostics`, `al_addproject`, `al_downloadsymbols`, `al_symbolsearch`, `al_symbolrelations`, `al_getpackagedependencies`, `al_inspectpage`, `al_publish`, `al_run_tests`, `al_searchtranslations`, `al_writetranslation`, `al_auth_login`, `al_auth_logout` — the exact set depends on your installed version.

`almcp` is started in the background, so the native tools are available the moment the server comes up; the `al_*` tools appear once it has loaded your project (the server sends `tools/list_changed`, and hosts that don't support it see them on their next tool listing).

Pass `--no-proxy` to serve only the native tools. Use it when your agent already registers Microsoft's `almcp` itself, so the `al_*` tools don't show up twice.

> **`al_compile` defaults to `onlyErrors: true`.** Nearly every ALCops rule is a *warning*, so pass `options: { onlyErrors: false }` or you will see no cop diagnostics at all. The flag lives inside the `options` object; a top-level `onlyErrors` is ignored. The native `analyze` tool does this for you and adds filtering, sorting and `hasFix` metadata.

### Previewing a fix

Pass `dryRun: true` to `apply_fix` or `apply_fix_all` to see what a fix would change without writing anything. Both tools return the same `changes` on a real write, so the result always shows what was written. Each entry's `diff` is a unified diff of hunks only (`@@ -a,b +c,d @@` headers with ` `, `-` and `+` lines and 3 lines of context, no `---`/`+++` header since `filePath` is beside it); lines are compared without their line endings, so an empty `diff` with the file listed means only line endings changed. A diff longer than 200 KB (200 × 1024 characters) is cut at a line boundary and has `truncated: true`; a truncated diff keeps its original hunk headers, so their counts can exceed the lines shown, and an empty `diff` with `truncated: true` means the first changed line alone exceeds the cap.

### Verifying a fix

After `apply_fix` or `apply_fix_all`, call `analyze` (preferred) or `al_compile` with `options.onlyErrors: false` to confirm the diagnostic is gone. Both await almcp's internal file watcher, which normally sees the write before the compile starts. The watcher gate is not debounced, so on slow file systems or right after a large `apply_fix_all` a second call may be needed. Do **not** use `al_getdiagnostics` for this: it returns cached compilation results rather than re-analyzing, and will report stale (or empty) diagnostics. `al_build` does not await the watcher. Only restarting the server gives a fully fresh almcp workspace.

**Editing between calls:** `get_fixes`, `apply_fix` and `apply_fix_all` re-read `.al` files that changed on disk before every call (only changed files are re-parsed), so you can edit files between `get_fixes` and `apply_fix`, and neither tool will overwrite a file that no longer matches the text its fix was computed from.

**How files are written:** each fixed file is written to a sibling `<file>.al.<id>.alcops.tmp` and then renamed over the original, so a crash or a full disk never leaves a truncated `.al` file. The file's encoding is detected from its byte-order mark and kept: UTF-8 with or without BOM, UTF-16 and UTF-32 come back exactly as they were, and line endings are untouched. Each file is decoded strictly in its detected encoding (UTF-8 when there is no BOM): a file holding bytes that are invalid in that encoding, such as a legacy Windows-1252 file or a stray Windows-1252 byte in a UTF-8 file with BOM, is never re-encoded; the fix is refused with `UnsupportedEncoding` instead. Every entry in `apply_fix_all`'s `conflicts` carries a `kind` (`StaleFile`, `UnsupportedEncoding`, `ReadFailed`, `WriteFailed`, `RolledBack`, `NotWritten`); `apply_fix` reports `StaleFile` as the error `Stale` and the other kinds as `Faulted` with that kind as `reason`. No backup files are created. A stray `*.alcops.tmp` left by an interrupted write is removed the next time the project is loaded or refreshed.

## Errors

Every native tool reports a failure the same way: the MCP result has `isError: true`, and its single text block holds one JSON envelope. A successful result never sets `isError`. The full JSON stays in the text block, so a client that hides error results still has the message.

```json
{ "error": "NotFound", "message": "No LC0020 at C:\\src\\MyPage.al:12:17; re-run analyze and use its line/column.", "reason": "NoDiagnosticAtPosition", "filePath": "C:\\src\\MyPage.al", "diagnosticId": "LC0020" }
```

| Field | Present |
|-------|---------|
| `error` | Always; one of the codes below. |
| `message` | Always; human-readable. |
| `reason` | For `NotFound`, `Unavailable`, and a `Faulted` write. |
| `candidates` | For `Ambiguous` and `NotFound` / `NoFixForEquivalenceKey`: `[{ equivalenceKey, title, providerName }]`. |
| `filePath`, `diagnosticId` | When the error concerns one file or rule. |
| `detail` | For `Faulted` from an exception (its full type name) and `Unavailable` / `AlmcpCallFailed` (the text almcp returned). |

| `error` | Meaning | What to do | `reason` |
|---------|---------|------------|----------|
| `Invalid` | The arguments are unusable as given: unknown `scope`, missing `filePath`, `limit` not positive, a `projectPath` that is not an AL project folder, or (for `analyze` and `list_rules`) not one of the projects the server was started with. | Fix the call. | – |
| `NotFound` | Nothing matched. | `NoDiagnosticAtPosition`: re-run `analyze` and use its line/column. `NoFixForEquivalenceKey`: pick a key from `candidates`. `UnsupportedFix` (the fix adds, removes or renames files, or edits a file outside the project): stop; apply that fix in VS Code or by hand. Otherwise stop; there is nothing to fix. | `NoFixProvider`, `FileNotInProject`, `NoAnalyzerForRule`, `SuppressedByRuleset`, `SuppressedByPragma`, `NoDiagnosticAtPosition`, `NoFixForDiagnostic`, `NoFixForEquivalenceKey`, `UnsupportedFix` |
| `Ambiguous` | `apply_fix` or `apply_fix_all` was called without `equivalenceKey`, and the rule offers several distinct fixes; `candidates` lists them. | Pass one `equivalenceKey` verbatim, or ask the user. | – |
| `Stale` | The file changed or was deleted after the fix was computed; nothing was written. | Re-run the call. | – |
| `Unavailable` | A dependency is down. | Report it; do not retry in a loop. | `NoProxy` (`--no-proxy`), `AlmcpNotFound`, `AlmcpNotReady`, `AlmcpCallFailed` (also covers errors `al_compile` itself reports) |
| `Faulted` | An unexpected exception, or a write that was refused or failed. | Report it, including `message`. | `UnsupportedEncoding`, `ReadFailed`, `WriteFailed` for writes; none for exceptions |

`candidates` holds one entry per distinct `equivalenceKey`: when two providers offer the same key, the first one wins, and that is also the one a key match applies. A key is `""` when the provider sets none; pass it back as is. The proxied `al_*` tools are not covered by this envelope: their errors pass through from `almcp` unchanged.

## Analyzers

**Microsoft cops and third-party analyzers are never bundled.** The server loads exactly what your project configures via `al.codeAnalyzers` in `.vscode/settings.json` — BC's standard cops (`${CodeCop}`, `${UICop}`, `${PerTenantExtensionCop}`, `${AppSourceCop}`) and any third-party analyzer resolve from the DevTools directory. AL-Go's `rulesetFile` and the `custom.ruleset.json` / `app.ruleset.json` conventions are honored too.

This is deliberate: bundling pinned cop DLLs beside whatever `Nav.CodeAnalysis` you have installed is what produced `AD0001` / `MissingMethodException` failures ([#10](https://github.com/ALCops/mcp-server/issues/10)).

### ALCops analyzer provisioning

ALCops' own analyzers (`${analyzerFolder}ALCops.*.dll`) are provisioned automatically at every startup. The server detects the installed DevTools' target framework (e.g. `net10.0`), and on the first start downloads the latest stable [ALCops.Analyzers](https://www.nuget.org/packages/ALCops.Analyzers) NuGet package, extracts the matching `lib/<tfm>/` folder, and caches the DLLs under `~/.alcops/analyzers/<tfm>/<version>/`. On later starts the newest cached version is used immediately so `almcp` launches without waiting on NuGet; a NuGet check and any download run in the background and a newer version is used on the **next** start. Older cached versions are left in place.

Configure with `--alcops-analyzers` or the `ALCOPS_ANALYZERS` environment variable:

| Value | Behaviour |
|-------|-----------|
| `latest` (default) | Newest cached stable release; a newer one is fetched in the background for the next start (the first run downloads before starting). |
| `prerelease` | Highest version including prereleases from cache; a newer one is fetched in the background for the next start (the first run downloads before starting). |
| `<version>` (e.g. `1.2.0`) | Pin to a specific version (no index lookup). |
| `off` | Disable provisioning entirely. |

Set `ALCOPS_ANALYZERS_CACHE` to override the default cache directory (`~/.alcops/analyzers`).

When NuGet is unreachable or slow, the newest previously cached version for the target TFM is used with a warning. When no cache exists, the server starts without ALCops analyzers and logs a message with manual provisioning instructions.

The recommended `al.codeAnalyzers` configuration:

```json
{
  "al.codeAnalyzers": [
    "${CodeCop}",
    "${analyzerFolder}ALCops.LinterCop.dll"
  ]
}
```

The same analyzer, ruleset and `al.packageCachePath` configuration is passed to the child `almcp` at startup, so `al_compile` and `get_fixes` always agree about which rules run, which are suppressed, and where symbols come from.

Browse the ALCops rules reference at [alcops.dev/docs/analyzers](https://alcops.dev/docs/analyzers/).

## BC DevTools Resolution

The DevTools DLLs and `almcp` live in the same directory, so one lookup serves both. On startup the server searches, in order, and logs which one won:

1. `--devtools-path <dir>`
2. `BCDEVELOPMENTTOOLSPATH` environment variable
3. dotnet tool store (`~/.dotnet/tools/.store/…`) — highest version wins

The AL VS Code extension is no longer probed. If you use it as your only DevTools source, point `--devtools-path` at its `bin/<platform>` folder.

If none match, the server exits with the exact install command and a list of what was checked, rather than starting up degraded. The DevTools themselves are never downloaded at runtime — only ALCops' own analyzers are provisioned from NuGet (see [Analyzers](#analyzers) above).

## CLI Options

| Option | Description |
|--------|-------------|
| `--devtools-path <dir>` | Use this BC DevTools directory instead of probing. |
| `--projects <dir>[;<dir>]` | Work on these projects instead of scanning down from the working directory for `app.json`. A directory that is not itself a project is scanned for projects beneath it; entries with none are ignored with a warning. |
| `--no-proxy` | Serve only the native tools; do not start `almcp`. |
| `--alcops-analyzers <mode>` | `latest` (default), `prerelease`, a pinned version, or `off`. See [Analyzers](#analyzers). |

Arguments `almcp` understands — `--codeanalyzers`, `--rulesetpath`, `--settingspath`, `--enablecodeanalysis`, `--enableexternalrulesets`, `--locale`, `--noauth`, `--nolog` and friends — are forwarded to the child process and override anything discovered from your project.

## Contributing

Contributions are welcome! Whether it's a new tool, a bug report, or a pull request — all input helps.

- 🐛 **Report a bug** — File an [Issue](https://github.com/ALCops/mcp-server/issues/new)
- 🔧 **Submit a PR** — Fork the repo, create a branch, and open a pull request

## License

This project is licensed under the [MIT License](LICENSE).
