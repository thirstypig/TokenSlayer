# Setup plan: testing, module isolation, logging

Plans only. Nothing here has been executed. Written 2026-11-30 during the Vibe Coding Playbook
setup.

## 1. Testing plan

**Today:** `node:test` unit tests in both packages. Extension: 14 files in `test/` with a
`vscode` API mock. MCP server: 3 files in `mcp-server/test/` (181 passing on `main` as of
2026-11-30), plus the signal-preservation eval in `mcp-server/eval/`. `npm run test:e2e` points
at a file that does not exist. No Playwright, and Playwright is the wrong tool: there is no web
app (the dashboard is a VS Code webview).

**Install:**
- MCP server: no new dependency. `@modelcontextprotocol/sdk` already ships a client; write an
  end-to-end test that spawns `build/index.js` over stdio and calls tools for real.
- Extension: `@vscode/test-electron` (dev dependency) plus a `test/runTest.ts`, which also
  makes the existing `test:e2e` script real. Heavier: downloads a VS Code build in CI.

**First flows to cover end to end, in priority order:**
1. **MCP `analyze_files` on a TypeScript file** returns a skeleton containing every declared
   symbol, including the shapes the heuristic parser has dropped before (arrow-function class
   properties). This is the product's core promise and the documented failure mode.
2. **MCP `expand_node`** returns the full body for a symbol named in a skeleton.
3. **MCP secrets path:** analyzing a file with a planted fake key redacts or flags it and never
   echoes the value.
4. **MCP server stays protocol-clean:** across a full session, nothing but JSON-RPC appears on
   stdout.
5. **Extension "Preview Skeleton"** on a TypeScript file opens the preview with the expected
   symbols (needs the VS Code integration harness).

## 2. Module isolation plan

**Today:** organized by capability (`src/compaction`, `src/health`, `src/usage`, ...) and by
package (`src/` vs `mcp-server/src/`). That already matches "one folder per feature" closely.
The real isolation problem is the **copies of shared logic across the two packages**, which
have drifted apart.

**Steps, lowest risk first:**
1. Write down, per duplicated module (secrets detector, rot score engine, context rot
   analyzer), how the two copies differ and which behavior is intended. No code change.
2. Add a parity test that runs the same fixtures through both copies and fails on any
   unexplained difference. Risk: low; it only reads.
3. Optionally, move the shared logic into one package-neutral folder that both builds compile
   (the extension bundles with esbuild; the server compiles with `tsc` as ES modules). Risk:
   medium. Module format and build output paths differ between the packages, and
   `mcp-server/build/` is committed, so a broken path ships to anyone running from a clone.
4. Leave `src/compaction/` as is: one file per language behind `CompactorFactory` is already
   the "new feature, new module" shape.

**What could break:** the MCP server's committed build if source paths move; the extension
bundle if esbuild entry points change; upstream merges, since this is a fork and large moves
make pulling from `ajvikram/TokenSlayer` conflict-heavy. Prefer step 2 over step 3 for that
reason.

## 3. Logging plan

**Today:** the extension has a leveled `Logger` (`src/utils/logger.ts`) writing to the
"TokenSlayer" output channel. The MCP server uses a few `console.error` calls (stderr), which
is correct for a stdio server. There is no backend and no telemetry, and none is proposed.

**Plan:**
- Extension: use the existing `Logger` in every new feature: one Info line per user command
  (which command, file language, timing), Warn when a compactor falls back, Error with the
  stack on failures. Never log file contents or anything the secrets detector matched.
- MCP server: add a tiny stderr logger with a level from an environment variable (default
  warn), and log tool calls (tool name, language, input and output token counts, duration) and
  parser fallbacks. stderr only; stdout belongs to the protocol.
- Log parser fallbacks specifically: a shape the heuristic parser could not handle should
  leave a trace, because today it is silently dropped.
