# Decisions

Architecture decisions for this repo, one line each, newest at the bottom. Read this before
changing architecture and add a line for each new decision (see `CLAUDE.md`).

| Date | Decision | Why |
|---|---|---|
| (existing) | Two separately packaged products: the VS Code extension in `src/` (LSP-based compactors) and a standalone MCP server in `mcp-server/` (heuristic parser), with no imports between them. | Lets non-VS-Code clients (Claude Code, Cursor, Claude Desktop) get the same skeletons without VS Code. See CONTRIBUTING.md. |
| (existing) | Shared logic is copied into each package rather than shared through a common module (secrets detector, rot score engine, context rot analyzer). The copies currently differ. | Inferred from the tree, not documented upstream. Consequence: a fix to one copy does not reach the other. |
| (existing) | Almost no runtime dependencies; a new one needs discussion. | CONTRIBUTING.md "Style". |
| (existing) | `mcp-server/build/` is committed. | Inferred: lets the server run from a clone without a build step. Not documented upstream. |
| 2026-11-30 | The Vibe Coding Playbook's architecture rules were adapted rather than adopted literally: "feature folder" means a capability folder under `src/` or a module under `mcp-server/src/`; shared code is `src/utils/` and `src/types.ts`; no `/features` or `/shared` tree is created. | The repo is organized by capability across two packages, and CONTRIBUTING.md documents that layout. |
| 2026-11-30 | The playbook's Playwright rule was adapted: end-to-end here means an MCP stdio client test and a VS Code integration test, not a browser test. | There is no web UI to drive. |
