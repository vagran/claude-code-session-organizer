# Claude Code Session Organizer

VS Code extension (`vagran.claude-code-session-organizer`) that shows every Claude Code session on
the machine: which are running or waiting on you, a content search over all transcripts, and a
read-only Session View (agent tree, timeline, transcript). A hard fork of
[shobhitg/claude-code-session-finder](https://github.com/shobhitg/claude-code-session-finder) at
0.8.0; this fork's history starts at 1.0.0 in [CHANGELOG.md](CHANGELOG.md).

It reads only what Claude Code leaves on disk and in the process table: nothing is installed into
Claude Code, and there is no network access. **Several features depend on Linux** (`/proc`).

- TypeScript (strict, `noUncheckedIndexedAccess`), Node 20, VS Code API `^1.94.0`.
- `module: Node16`: relative imports carry a `.js` extension (`'./core/state.js'`).
- esbuild bundles; vitest for unit tests; `@vscode/test-electron` for a small e2e suite.

## Commands

```sh
npm run build        # esbuild → dist/ (extension.js, webview.js, session.js, css, codicons)
npm test             # check:fixtures, then vitest run
npx vitest run test/live.test.ts   # one file (skips the fixture check)
npm run typecheck    # tsc --noEmit
npm run lint         # eslint src test
npm run try          # package the working tree as a dev build and install it into this VS Code
```

Run `npm test`, `npm run typecheck` and `npm run lint` after every change. All three must pass.

`npm run try` is the only way the extension gets installed (it is not on the Marketplace). The dev
version is `<version>-dev.<UTC timestamp>`, and the status bar shows `dev HH:MM`. A window keeps
the old build until **Developer: Restart Extension Host** or a reload. The add-on logs to the
**Claude Code Sessions** output channel.

e2e: `env -u ELECTRON_RUN_AS_NODE xvfb-run -a npm run test:e2e`. Claude Code's environment sets
`ELECTRON_RUN_AS_NODE`, which makes VS Code fail with a misleading `bad option` error. The e2e run
disables other extensions, so this extension (which depends on `anthropic.claude-code`) does not
activate there. The suite only checks the manifest. Don't try to "fix" that.

## Architecture

```
src/
  core/        pure logic, no `vscode` import (eslint enforces this): testable in plain node
  surfaces/    vscode-aware UI: live-view (sidebar webview host), quickpick, session-view, statusbar
  webview/     browser bundles: main.ts (sidebar) and session/main.ts (Session View) are DOM glue;
               the logic lives in their model.ts files, which node tests cover
  live-host.ts settings → LivenessTracker, focus pause, index refresh; emits a Snapshot to surfaces
  open.ts      the only code that calls Claude Code commands (via core/open-args.ts)
  baton.ts     cross-window hand-off: a single-use file in globalStorage that a window on the target folder claims
  extension.ts wiring
```

The extension host owns all state. Webviews only render full snapshots and post actions back. DOM
code is allowed only under `src/webview/`; review enforces this, not the compiler.

### Live state: how a session's glyph is decided

1. **[core/state.ts](src/core/state.ts) `readTailInfo`**: walks the transcript tail backwards to the
   last conversational record and turns it into a *verdict*. It skips sidecar records,
   sidechain records and `queueTranscriptOnly` records. The verdicts are `turn-ended`,
   `awaiting-tool`, `awaiting-answer`, `awaiting-model`, `interrupted` and `unknown`.
2. **[core/live.ts](src/core/live.ts) `LivenessTracker`**: runs a *sweep* (discover + stat every
   ~10 s) and a *tick* (stat the tracked files, re-read the tail only on change, every ~2 s).
   `refreshTools` asks the process table about the two verdicts the transcript cannot settle.
3. **[core/processes.ts](src/core/processes.ts)**: reads Claude Code's registry at
   `~/.claude/sessions/<pid>.json`. Its `status` field is `idle`, `busy`, or `waiting` (a
   permission prompt). It also reads `/proc` for child processes: a tool command started after the
   `tool_use` record, and Bash tool shells that are background tasks.
4. **`resolveState`** combines the verdict, the quiet time, the thresholds and the process facts
   into `running` (possibly `background`) or `attention` with a reason.

All three inputs are **undocumented Claude Code internals**: the transcript JSONL format, the
session registry, and the extension's commands. Code that reads them checks every field, and
treats a missing or unreadable source as "unknown", never as "nothing". Never read the
`<pid>.<hash>.key` files beside the registry entries: they hold peer tokens. For Claude Code's
own behaviour (command routing, tab handling), read its installed bundle under
`~/.vscode/extensions/anthropic.claude-code-<version>-linux-x64/`. The comment in
[open-args.ts](src/core/open-args.ts) shows the de-minified style used to record what was found.

### Debugging a wrong state

When a session shows the wrong state, look at the same evidence the extension reads:

- **Find the session.** Its transcript is `~/.claude/projects/<cwd with non-alphanumerics → '-'>/<sessionId>.jsonl`.
  A title is the last `custom-title` record, falling back to `ai-title`.
- **Read the transcript tail.** Check the last `user` / `assistant` / `system` record that is not
  a sidechain, plus its `stop_reason`.
- **Check the subagents.** Look in `<sessionId>/subagents/agent-*.jsonl` and its `.meta.json`.
  A `requestShape` of `background` means the agent outlives its parent's turn.
- **Check the registry.** Run `grep -l <sessionId> ~/.claude/sessions/*.json`, then look at
  `status` / `statusUpdatedAt`.
- **Check the process tree.** `pstree -p <pid>` shows whether there are child shells or only
  threads.

Then reproduce the case in `test/live.test.ts` or `test/state.test.ts` before fixing it.

## Conventions

- **Pure core, injected I/O.** Logic takes its file system, clock and process snapshot as
  parameters (see `TrackerDeps`, `ToolRunningIo`), so tests use in-memory fakes. Keep new logic
  in `src/core/` and keep the vscode layer thin.
- **Comments explain *why*.** They are terse and often long-lined; match the density of the file
  you edit. Many comments cite findings and decisions by ID: `F1–F8` and `§` sections of
  [docs/design.md](docs/design.md), `L1–L13` / `D…` of
  [docs/live-sessions/design.md](docs/live-sessions/design.md). Those docs are upstream-era
  design records and partly stale (old names `sessionFinder.*`, "Claude Code Sessions"). The
  code and its tests are authoritative.
- **Tests:** vitest, one `test/<module>.test.ts` per module, with inline JSONL strings or fakes.
  Every behaviour change comes with a test.
- **Fixtures** in `test/fixtures/` are generated and redacted by `scripts/make-fixtures.mjs`.
  Never hand-edit them, and never add an unredacted transcript. `npm run check:fixtures` is the
  leak gate.
- **Webview CSS:** no hex colours. Colour tokens are declared only in `tokens.css`, as aliases of
  `--vscode-*` variables. Honour `prefers-reduced-motion`. `test/webview-css.test.ts` enforces this.
- **Settings and commands** use the `sessionOrganizer.*` prefix. When adding one, update
  `package.json` `contributes`, the README tables, and the e2e manifest test.
- **`activationEvents` stays `["onStartupFinished"]`.** The cross-window hand-off and the status
  bar need it (README, "Why it activates at startup").
- **User-visible behaviour changes** get an entry in the top section of
  [CHANGELOG.md](CHANGELOG.md). Write it in the existing voice: a bold one-line headline, then
  what was wrong and what happens now. Also keep the README's glyph and state tables in sync with
  `resolveState` and `stateLabel`.

## Git

`master` is the main branch (`origin` is `vagran/claude-code-session-organizer`). Fixes are made on
`bug-*` branches and merged in. Commit messages are one short sentence ending with a period.
