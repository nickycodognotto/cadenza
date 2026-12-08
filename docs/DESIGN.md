# Design — UI mock

The reference is a clickable prototype (the user's private Claude artifact "Cadenza — mock da aplicação":
https://claude.ai/artifact/YbRjB4Nf6Uowfnd5bK8AH5). A copy of its source is in `docs/design/mock.dc.html`
(artifact-runtime markup, not runnable standalone). Screenshots go in `docs/design/`.
UI strings in the mock are in Portuguese and are quoted as-is below.

## Window (1440×910, dark theme)

- **Top bar:** logo (three ascending bars: violet, teal, amber) + "Cadenza"; breadcrumb `meu-app / Login + pedidos`;
  indicator `3/3 agentes ativos`; buttons **Pausar tudo** and **Executar fluxo** (primary, violet).
- **Left sidebar:** Project (name and path, e.g. `~/projetos/meu-app`); Flows (active/stopped, e.g. "Login + pedidos · ativo",
  "Refactor billing · parado", "+ Novo fluxo"); Agent library to drag onto the canvas: Arquiteto, Dev (chat), Testes, Review, Chat,
  each with a one-line description.
- **Central canvas:** dotted background (24 px grid), zoom from 40% to 140% in 10% steps (buttons −, +, fit to screen; default 90%),
  minimap in the bottom-right corner.
- **Status bar:** Claude Code connected, limit of 3 simultaneous agents, number of worktrees, Spec Kit installed.

## Palette and typography

| Use | Color |
| --- | --- |
| App background | `#0E0F13` |
| Panels | `#13151B` |
| Cards/blocks | `#171A21` |
| Borders | `#262A33` |
| Text | `#E6E8EE` (secondary `#8B91A0`) |
| Architect | `#8B7CFF` (violet) |
| Dev | `#2DD4BF` (teal) |
| Tests | `#F5B14C` (amber) |
| Review | `#4ADE80` (green) |
| Request/Chat/queued | `#9AA3B5` (gray) |
| Conversation edge | `#F472B6` (pink) |

Fonts: Inter (interface) and JetBrains Mono (actions and logs).

## Example graph

`Pedido → Arquiteto → 4 Dev blocks → 2 Tests blocks → Review`.
Dev 1 and Dev 2 feed `Testes 01 e 02`; Dev 3 and Dev 4 feed `Testes 03 e 04`; both Tests blocks feed `Review final`.
Dev 1 and Dev 2 have a **conversation link** (dashed pink, bidirectional, labelled "conversam").

## Compact blocks (190×108)

Colored type label, status on the right (Concluído, Rodando, Na fila, Aguardando), title, current task in up to 2 lines,
progress bar. The selected block gets a border and glow in its type color.

## Dev block = chat (290×190)

- Header: `DEV`, spec title (e.g. "Spec 01 · Auth") and status with progress ("Rodando · 62%").
- Message list (newest at the bottom; older ones scroll out the top), 5 kinds:
  - agent speech (dark gray bubble);
  - **action/tool** in mono font (e.g. `Edit src/auth/session.ts`, `Bash npm test -- auth (12 passed)`);
  - **message from another agent** (pink), e.g. Dev 2 asking Dev 1 for the `Session` type;
  - **user message** (violet, right-aligned);
  - system message (gray, no bubble), e.g. "Na fila: aguardando uma vaga (limite de 3)".
- Blinking caret on the last message while the agent is running (disabled under `prefers-reduced-motion`).
- Footer: input "Mensagem para Dev N…" and a send button.

## Edges

Bézier curves from the middle of a block's right side to the middle of the next block's left side, with an arrowhead;
color follows the source block's type. Conversation: dashed, pink, arrowheads at both ends.

## Mock behaviour

Clicking a compact block selects it; zoom buttons work.
**Not in the mock yet:** dragging blocks, creating links, pan, details panel, full chat history, settings.

## Details observed in the mock source (2026-12-08)

- `Pedido → Arquiteto` edge uses a darker gray `#5B6272` (not the type gray `#9AA3B5`).
- A queued Dev (Dev 4) is drawn in the gray queued color, not teal; running Devs get a dark-teal border `#1F4D49`.
- Message colors: speech `#1C2029` bg; tool `#0E0F13` bg / `#8FD0C4` text; peer `#2A1D2B` bg / `#F9A8D4` text;
  user `#2B2750` bg / `#DDD8FF` text; system transparent / `#8B91A0`.
- Interactive targets are at least 44 px (top bar buttons, zoom controls).
