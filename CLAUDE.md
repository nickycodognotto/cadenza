# Cadenza — project conventions

Desktop app (macOS, Windows, Linux) that orchestrates parallel Claude Code agents on a zoomable canvas.
Status: design stage. No app code yet.

## Stack
- TypeScript everywhere. `src/core` (scheduler, worktree manager, agent runner), `src/server` (local server + WebSocket), `src/ui` (React + React Flow).
- Electron shell (v1). Spec Kit (`github/spec-kit`) for specs.
- Docs: `docs/ARCHITECTURE.md`, `docs/DESIGN.md` (UI mock), `docs/DECISIONS.md` (ADRs).

## Rules
- Drive only the official Claude Code (`claude` CLI headless or the official Agent SDK). Never extract or reuse OAuth tokens, never add auth bypasses.
- No API keys stored. No telemetry by default.
- Spec Kit command names must be configurable.
- One git worktree per Dev agent, under `.worktrees/`; respect the concurrency limit.
- Code, file names and identifiers in English. Conversation and Obsidian notes in Portuguese.
- Record every architecture decision in `docs/DECISIONS.md`.

## How to run
Not runnable yet (no code). Will be documented here when the first package lands.
