# STATUS — TokenSlayer (thirstypig fork)
Last updated: 2026-11-30
TL;DR: This is your fork of someone else's open-source tool; it is in daily use as your Claude Code file-summary server, and your one upstream contribution, a parser test, has waited on the maintainer since September. Next is your review of the playbook PR on the fork.

## What it is
A tool that cuts AI token use by showing a file's outline (function signatures, classes, types) instead of the whole file. The original author is ajvikram; this fork (thirstypig/TokenSlayer) exists so you can work on it and offer changes back. It is two products: a VS Code extension and a standalone MCP server that Claude Code, Cursor and Claude Desktop can use.

## Stack & hosting
- TypeScript throughout. The VS Code extension lives in `src/`; the MCP server in `mcp-server/` (its own package, with its compiled build committed).
- Nothing is hosted. Your Claude Code runs the MCP server straight from the local clone's committed build. The extension is published by the upstream author, not from this fork.
- Versions on this fork's main: extension 1.5.0, MCP server 1.3.0 (both 2026-06-13, the upstream's last release).
- Tests: Node's built-in test runner in both packages, plus a signal-preservation eval for the server. No working end-to-end tests.

## URLs
- Fork: https://github.com/thirstypig/TokenSlayer
- Upstream: https://github.com/ajvikram/TokenSlayer
- Production site: none

## Shipped recently
- 2026-06-13: Upstream 1.5.0 (pulled in by forking): context rot score with a per-turn trend view; low-yield detection for bundled or minified files in the MCP server. Fork main has not moved since; upstream main has not either.

## In progress
- Playbook PR #1 on the fork (`setup/playbook`): adds CLAUDE.md with the playbook rules adapted to this repo, docs/decisions.md, a spec template and docs/setup-plan.md. No code changed. Awaiting your review.
- Upstream PR #22 (opened 2026-09-10): tests that cover TypeScript declaration shapes and flag a known gap, where an arrow-function class property loses its parameters in the outline. Upstream CI is waiting for the maintainer to approve a first-time contributor's run. Local result: 188 pass, 0 fail, 1 deliberate to-do.

## Open issues / blockers
- The MCP parser silently drops some code shapes (today: arrow-function class properties), so a missing symbol looks the same as one that does not exist.
- The secrets detector, rot score engine and context rot analyzer each exist twice (once per package) and the copies already differ, so a fix to one does not reach the other.
- `npm run test:e2e` points at a file that does not exist; there is no end-to-end harness.
- Upstream PR #22 is blocked on the maintainer; nothing on our side can unblock it.

## Next up
- Write down how the duplicated modules differ, then add a test that runs the same inputs through both copies.
- Add an end-to-end test that starts the MCP server and calls `analyze_files` on a TypeScript file through a real MCP client.
- Add a small stderr logger to the MCP server so dropped parser shapes leave a trace.

## Recent decisions
- 2026-11-30: Playbook architecture rules adapted to the existing capability folders across two packages. Why: CONTRIBUTING.md documents that layout, and a `/features` tree would make pulling from upstream conflict-heavy.
- 2026-11-30: "End-to-end test" here means an MCP client test or a VS Code integration test, not Playwright. Why: there is no web page to drive.
- 2026-11-30: CLAUDE.md is the owner's working agreement and stays out of anything offered upstream. Why: it describes your workflow, not the upstream project's.

## Needs Jimmy
- Review and merge fork PR #1. Before merging: the root `npm test` and the eval were not run for it (root dependencies were not installed); only the MCP server's tests were.
- Decide whether to nudge the upstream maintainer about PR #22 or keep waiting.
