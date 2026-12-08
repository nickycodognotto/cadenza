# Cadenza

Open-source desktop orchestrator for AI coding agents. Drag agents onto a zoomable
canvas, wire them together, and let a team of Claude Code sessions turn one prompt
into reviewed, tested code.

> Status: early design stage. The UI mock is the current reference (see `docs/DESIGN.md`).

## The flow

1. **Prompt**: you describe a feature.
2. **Architect**: runs [Spec Kit](https://github.com/github/spec-kit) and produces specs, a plan and tasks. You approve.
3. **Devs (parallel)**: one agent per spec, each in its own git worktree, up to a configurable limit. Each Dev is a live chat you can talk to.
4. **Tests**: validates each spec's acceptance criteria. Failures go back to the dev.
5. **Review**: final review, then merge.

## Canvas

- Infinite grid with zoom and pan, any number of blocks.
- Block types: Prompt, Architect, Dev (chat), Tests, Review, Chat.
- Two kinds of links: **flow** (output feeds the next block) and **conversation** (two agents exchange messages).
- Live status, current task and activity on every block.

## Design principles

- Runs locally on macOS, Windows and Linux.
- Drives the official Claude Code CLI you already have. No API keys stored, no auth tricks.
- Concurrency limit and a "pause all" button, because every running agent uses your plan's quota.
- Spec Kit command names are configurable (they have changed between versions).

## Architecture (planned)

| Layer | Choice |
| --- | --- |
| Core | TypeScript: scheduler, worktree manager, agent runner (`claude -p`) |
| Events | Claude Code hooks -> local server -> WebSocket |
| UI | React + React Flow canvas |
| Shell | Electron (Tauri possible later) |
| Releases | GitHub Actions builds for macOS, Windows, Linux |

See `docs/ARCHITECTURE.md`.

## License

MIT. See `LICENSE`.
