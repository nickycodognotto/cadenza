# Architecture (draft)

Status: draft. Nothing is implemented yet. Open questions are listed under "A decidir".

```
UI (React Flow) <-> WebSocket <-> Server <-> Scheduler -> Agent runner (claude)
                                     ^                         |
                                     +------ hook events <-----+
```

## Components

- **Scheduler:** reads the graph, starts a block when all its inputs have finished, and enforces the concurrency limit.
- **Worktree manager:** one `git worktree` per Dev; cleanup when the Dev finishes.
- **Agent runner:** how Claude Code is launched: headless mode `claude -p` with stream-json output vs. the official Agent SDK.
- **Hooks:** every tool call and lifecycle event goes to the server and shows up in the block's chat.
- **Conversation links:** a message relay between two agents, through the server.

## Constraint

Cadenza drives **only the official Claude Code** (the `claude` CLI in headless mode, or the official Agent SDK).
No extraction or reuse of subscription OAuth tokens, no bypass patches. Check Anthropic's current terms on
using the Agent SDK / `claude -p` with subscription plans before distributing.

## A decidir

1. Runner: `claude -p` (stream-json) or Agent SDK? How do we resume a session so the user can "talk" to a Dev mid-run?
2. How do conversation links work: does an agent only receive messages between turns? How do we wake an idle agent?
3. Headless permissions: which tools are allowed by default (`allowedTools`, permission mode), and how are approval requests shown in the UI?
4. Format and location of graph and state persistence (files in `.cadenza/` in the user's repo? SQLite?).
5. Spec Kit integration: automatic `specify init`? How do we read `specs/` and split tasks per Dev? An approval gate on specs before the Devs start.
6. Merge and conflict strategy when specs touch the same files (the Architect should split by area).
7. Tests -> Dev loop: how many rounds before asking for human help?
8. Security: agents run with the user's permissions. Do we need a sandbox, an allowlist of folders, cost/time limits?
9. Cross-platform: Windows paths, `git worktree`, embedded terminal (node-pty), installer signing and notarization.
10. Electron vs. Tauri; monorepo (pnpm workspaces) or single package.
11. Telemetry: none by default.
12. Check Anthropic's current terms on using Claude Code / the Agent SDK in third-party apps before the first public release.
