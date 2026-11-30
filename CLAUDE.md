# CLAUDE.md — TokenSlayer (thirstypig fork)

This repo is a fork of `ajvikram/TokenSlayer`. `origin` is the upstream repo and `fork` is
`thirstypig/TokenSlayer`. Push branches to `fork`, never to `origin`, and open PRs against
`thirstypig/TokenSlayer` unless the owner explicitly asks for an upstream PR. This file is the
owner's working agreement; leave it out of any change offered upstream.

`CONTRIBUTING.md` is the upstream project's contributor guide and stays authoritative for how
code is built, tested and laid out. Where a rule below conflicts with it, a note says which wins.

## Status handoff

At the end of every session where anything changed (code, decisions, or plans), update STATUS.md: bump Last updated, rewrite the TL;DR, move finished items to Shipped recently, and refresh In progress / Next up / Needs Jimmy. Commit it with the session's other changes and push. Never put secrets, API keys, env values, passwords, or client/patient personal details in STATUS.md. Assume this file is public.

# Vibe Coding Playbook (added 2026-11-30)

## Project
- Two products in one repo, both TypeScript:
  - **VS Code extension** in `src/` (compiles with `tsc` to `out/`, bundles with esbuild to
    `dist/`). Organized by capability: `compaction/` (per-language LSP compactors),
    `extraction/`, `cache/`, `graph/`, `health/`, `usage/`, `tools/`, `copilot/`, `chat/`,
    `server/` (local HTTP API on :4733), `views/`, and `utils/`.
  - **Standalone MCP server** in `mcp-server/` (its own `package.json`, ES modules, `tsc` to
    `mcp-server/build/`, which is committed). Heuristic parser in `mcp-server/src/parser.ts`.
- Plus `standalone/tokenslayer.js`, a single-file build.
- Install: `npm install` at the root and `(cd mcp-server && npm install)`.
- Run the extension: open the repo in VS Code and press F5 (Extension Development Host).
- Build the MCP server: `(cd mcp-server && npm run build)`.
- Run the tests (all three must pass, per CONTRIBUTING.md):
  - `npm test` — extension unit tests (`node:test` with a `vscode` mock; compiles first).
  - `(cd mcp-server && npm test)` — MCP server unit tests.
  - `(cd mcp-server && npm run eval)` — signal-preservation eval; must exit 0.
- `npm run test:e2e` points at `out/test/runTest.js`, which does not exist in the repo, and
  `@vscode/test-electron` is not a dependency. Treat it as not working. No Playwright.

## Communication rules
- End every task with a summary of 5 lines or fewer: what changed, what was tested and how,
  what is NOT tested, risks, and decisions needed from me.
- Don't dump long logs or full files unless I ask.
- When you need my input, ALWAYS use the AskUserQuestion tool. Never ask open-ended questions in chat.
- Before any non-trivial change, state your assumptions in one line. Ask first if a wrong guess
  would waste real time.
- Start bigger tasks in plan mode.

## Testing rules
- Before building a feature, turn each acceptance criterion in the spec into a test, and show me
  the test list first.
- Tests must fail before the feature exists and pass after it's built.
- Never edit a test just to make it pass without telling me why.
- Every feature needs a Playwright end-to-end test for its main user flow.
  - Adapted for this stack: there is no web app to drive, so Playwright is the wrong tool.
    The end-to-end equivalent is (a) for the MCP server, spawn `mcp-server/build/index.js` over
    stdio and call the tool through a real MCP client; (b) for the extension, a VS Code
    integration test. Neither harness exists yet; see `docs/setup-plan.md`. Until one does, say
    plainly that the main flow has no end-to-end test.
- Run the full test suite and show me the results before saying a task is done. "Full" means
  all three commands in Project above.
- A parser change needs a test for the declaration shape it handles, and a check that a shape
  it used to handle still renders. The heuristic parser drops shapes silently; a missing symbol
  looks exactly like an absent one.

## Architecture rules
Adapted for this repo (two packages, capability folders, no `/features` tree):
- Each feature lives in its own folder with its own logic and tests: a capability folder under
  `src/` for the extension (e.g. `src/health/`, `src/usage/`), or a module under
  `mcp-server/src/` for the server. Tests live in `test/` and `mcp-server/test/`, one file per
  feature, as they do now.
- Never import from another feature's internals, only from its public surface. There are no
  index files today; the public surface is what a module exports and other folders already use.
  Don't reach for a non-exported helper; export it deliberately or move it to shared code.
- Shared code goes in `src/utils/` and `src/types.ts` for the extension. The extension and the
  MCP server are separate packages and do not import each other. Logic both need has a
  separate copy in each (the secrets detector, the rot score engine, the context rot analyzer),
  and the copies already differ, so a fix to one must be checked against the other.
- Ask me before changing anything outside the current feature.
  - Registering a new compactor necessarily touches shared files (`src/compaction/compactor.ts`,
    `src/extension.ts`); that is the documented path in CONTRIBUTING.md and doesn't need asking.
- New features get a new module, not more code added to an existing one.
  - CONTRIBUTING.md takes precedence for one case: a new language on the MCP side is added as a
    `process<Lang>()` function in `mcp-server/src/parser.ts` (or by extending `processCLike()`),
    not a new file.

## Workflow rules
- Commit after every working step with a clear message. Work on a branch and open a PR to
  `thirstypig/TokenSlayer`; never commit straight to `main`.
- Before finishing, list the files you touched and what else could be affected.
- Never put secrets in code. Use `.env`, and make sure it's in `.gitignore` (it is: `.env`,
  `.env.*`, `*.pem`, `*.key`). Test fixtures that look like keys must stay obviously fake
  (e.g. AWS's documented `...EXAMPLE` key).
- Add logging to new features: `src/utils/logger.ts` (the "TokenSlayer" output channel) in the
  extension; `console.error` (stderr) in the MCP server. Never write logs to stdout in the MCP
  server: stdout is the protocol channel and a stray line corrupts it.
- No new external runtime dependencies without asking (CONTRIBUTING.md).
- If a change adds user-visible behavior, update `CHANGELOG.md` `[Unreleased]`; if it adds a
  command, setting or MCP tool, update `README.md` (CONTRIBUTING.md checklist).
- Read `docs/decisions.md` before changing architecture, and add a line for each new decision.

## Second-opinion review
- When I ask for a review, review as if you didn't write the code. Report only bugs, security
  holes, or data-loss risks, each tied to a spec requirement or a failing test. No style nitpicks.
- External reviewers (like Codex) are read-only. Only Claude Code edits code.

## Lessons learned
- 2026-11-30: Asked an open-ended question in chat instead of using AskUserQuestion. Every question goes through the tool.
