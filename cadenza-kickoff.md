# Cadenza — briefing inicial para o Claude Code

Você (Claude Code) está começando o projeto **Cadenza** numa pasta vazia, dentro de `/projetos`. Leia este arquivo inteiro antes de agir. Ele contém: o contexto, as decisões já tomadas, o `README.md` que deve ser criado, a descrição do mock de interface, e a lista de tarefas desta sessão.

Regras de conduta para esta sessão:

- **Não implemente o app ainda.** Esta sessão é de estrutura, repositório, memória (Obsidian) e arquitetura.
- Antes de qualquer ação que escreva fora da pasta do projeto (Obsidian, GitHub), diga o que vai fazer e espere confirmação.
- Não faça `git push`, não crie repositório remoto e não altere notas existentes do Obsidian sem confirmação explícita.
- Não invente fatos. Onde faltar informação, pergunte ou marque como "a decidir".
- Responda em português. Código, nomes de arquivos e identificadores em inglês.

---

## 1. O que é o Cadenza

App desktop open source (macOS, Windows e Linux) para orquestrar vários agentes de programação rodando o **Claude Code** em paralelo. O usuário descreve uma feature; um agente **Arquiteto** gera specs com o **Spec Kit**; vários agentes **Dev** implementam as specs ao mesmo tempo, cada um numa git worktree; agentes de **Testes** e **Review** validam; tudo é visto e controlado num **canvas** com zoom, onde os blocos são ligados entre si.

Diferenciais pretendidos:

- Canvas infinito com zoom/pan e qualquer número de blocos (não só 3).
- **Dois tipos de ligação**: *fluxo* (a saída de um bloco alimenta o próximo) e *conversa* (dois agentes trocam mensagens entre si).
- Os blocos **Dev são chats**: mostram em tempo real o que o agente está fazendo e aceitam mensagens do usuário.
- Roda local, usando o Claude Code que o usuário já tem instalado e autenticado.

Referências estudadas (para posicionamento, não para copiar): Morphy (proprietário, usa chave de API), Maestro (vários projetos com esse nome; um deles é AGPL), OpenAI Symphony (spec/orquestrador baseado em issue tracker, Apache-2.0), Spec Kitty (kanban + worktrees + specs), ChatML, Kanban da Cline, Hermes Agent (Nous Research).

## 2. Decisões já tomadas

| Tema | Decisão |
| --- | --- |
| Nome | **Cadenza** (verificar disponibilidade no GitHub e no npm) |
| Licença | **MIT** |
| Plataformas | macOS, Windows, Linux |
| Núcleo | TypeScript (scheduler, gerenciador de worktrees, runner de agentes) |
| UI | React + React Flow (canvas com zoom, minimapa, arestas) |
| Shell desktop | Electron na v1 (Tauri pode ser avaliado depois) |
| Specs | Spec Kit (`github/spec-kit`, MIT). Nomes dos comandos configuráveis (já mudaram entre versões) |
| Paralelismo | Uma `git worktree` por Dev, com limite configurável de agentes simultâneos |
| Eventos | Hooks do Claude Code -> servidor local -> WebSocket -> UI |
| Releases | GitHub Actions gerando instaladores para os 3 sistemas |

**Restrição importante:** o Cadenza deve controlar **somente o Claude Code oficial** (CLI `claude`, modo headless, ou o Agent SDK oficial). Não implemente extração/reuso de tokens OAuth da assinatura nem "patches de bypass": a Anthropic proíbe isso em apps de terceiros. Antes de distribuir, conferir os termos atuais da Anthropic sobre uso de Agent SDK/`claude -p` com planos de assinatura.

## 3. Tarefas desta sessão (nesta ordem)

### Tarefa A — Estrutura do repositório

Na pasta atual (que deve se chamar `cadenza`), crie:

```
cadenza/
├── README.md              (conteúdo exato da seção 4)
├── LICENSE                (MIT, "Copyright (c) 2026 Cadenza contributors")
├── CLAUDE.md              (convenções do projeto, curto: stack, regras, como rodar)
├── package.json           (name cadenza, version 0.0.1, license MIT, private true)
├── .gitignore             (node_modules, dist, .worktrees, .env, .DS_Store)
├── .claude/agents/        (architect.md, dev.md, tester.md, reviewer.md — um prompt curto para cada)
├── docs/
│   ├── ARCHITECTURE.md    (rascunho: veja seção 6)
│   ├── DESIGN.md          (descrição do mock: seção 5)
│   ├── DECISIONS.md       (log de decisões, formato ADR curto, com as da seção 2)
│   └── design/            (vazio por enquanto; o usuário colocará prints do mock aqui)
└── src/{core,server,ui}/  (vazias, com .gitkeep)
```

Depois: `git init -b main` e um primeiro commit.

### Tarefa B — Ligar ao GitHub

O usuário vai criar (ou já criou) um repositório vazio chamado `cadenza`.

1. Pergunte se prefere que você crie com `gh repo create cadenza --public --source=. ` (se `gh auth status` estiver autenticado) ou se ele passa a URL de um repositório que já criou.
2. Configure o `origin`. Mostre `git remote -v` e **peça confirmação antes do primeiro `git push -u origin main`**.

### Tarefa C — Segundo cérebro (Obsidian)

O usuário mantém um segundo cérebro em Obsidian. Objetivo: criar nele um espaço dedicado ao Cadenza e reaproveitar o que já existir de útil.

1. **Encontre o vault.** Procure uma pasta com `.obsidian/` (comece por `~/Documents`, `~/Obsidian`, `~/vaults`, iCloud/Dropbox). Se houver mais de um candidato ou nenhum, **pergunte o caminho**. Se houver MCP/CLI do Obsidian configurado, pode usá-lo.
2. **Leitura (somente leitura).** Mapeie a estrutura de pastas, os templates, as convenções (idioma, nomes de arquivo, frontmatter, tags, uso de `[[wikilinks]]`, notas diárias, MOCs/índices). Busque notas relacionadas a: Claude Code, agentes de IA, orquestração, Spec Kit, MCP, git worktree, Hermes, Morphy, projetos de software, preferências de stack, licenças, ideias de produto.
3. **Relatório antes de escrever.** Mostre ao usuário: (a) estrutura do vault em poucas linhas, (b) a lista de notas existentes que são úteis ao Cadenza (com caminho e uma linha de por que), (c) onde pretende criar o espaço e o que vai criar. **Espere o "ok".**
4. **Criação.** Crie uma pasta `Cadenza/` (ou o equivalente que seguir a convenção do vault) com, no mínimo:
   - `Cadenza — Índice` (MOC): links para todas as notas abaixo e para as notas existentes relevantes (`[[wikilinks]]`)
   - `Visão e escopo` (o que é, para quem, o que não é)
   - `Arquitetura` (resumo e link para `docs/ARCHITECTURE.md` do repo)
   - `Decisões` (ADRs; espelhar `docs/DECISIONS.md`)
   - `Pesquisa e concorrentes` (a lista de referências da seção 1, com o que cada um tem de útil e de diferente)
   - `Design e mock` (paleta, blocos, interações da seção 5)
   - `Roadmap e backlog`
   - `Diário de desenvolvimento` (uma entrada por sessão, com data)
   Siga o frontmatter, as tags e o idioma que o vault já usa. Se existir template de projeto, use-o.
5. **Não** altere nem apague notas existentes. Se quiser acrescentar um link do Cadenza num índice existente, proponha a edição e espere confirmação.
6. Não copie para o vault nada que pareça segredo (chaves, tokens, senhas).

### Tarefa D — Fechamento da sessão

Ao terminar, entregue um resumo curto: o que foi criado (repo e vault), o que ficou pendente, e **as 5 perguntas de arquitetura mais importantes** que o usuário precisa responder em seguida (use a lista da seção 6 como base). Registre esta sessão no `Diário de desenvolvimento` do vault (depois da confirmação da Tarefa C).

## 4. Conteúdo exato do `README.md`

Crie o arquivo `README.md` com exatamente o texto entre os marcadores abaixo (sem os marcadores):

<!-- INÍCIO README -->
````markdown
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
````
<!-- FIM README -->

## 5. O mock da interface (conteúdo para `docs/DESIGN.md` e para a nota "Design e mock")

O mock é um protótipo clicável (link privado do usuário, que você não consegue abrir: https://claude.ai/artifact/YbRjB4Nf6Uowfnd5bK8AH5). O usuário pode exportar prints e colocá-los em `docs/design/`. Documente o que segue em `docs/DESIGN.md`.

**Janela (1440×910, tema escuro)**

- **Barra superior:** logo (três barras ascendentes: violeta, verde-água, âmbar) + "Cadenza"; breadcrumb `meu-app / Login + pedidos`; indicador `3/3 agentes ativos`; botões **Pausar tudo** e **Executar fluxo**.
- **Barra lateral esquerda:** Projeto (nome e caminho), Fluxos (ativo/parado, "+ Novo fluxo"), biblioteca de Agentes para arrastar ao canvas: Arquiteto, Dev (chat), Testes, Review, Chat.
- **Canvas central:** fundo de pontos, zoom de 40% a 140% (botões −, +, ajustar à tela), minimapa no canto inferior direito.
- **Barra de status:** Claude Code conectado, limite de 3 agentes simultâneos, número de worktrees, Spec Kit instalado.

**Paleta e tipografia**

| Uso | Cor |
| --- | --- |
| Fundo da aplicação | `#0E0F13` |
| Painéis | `#13151B` |
| Cartões/blocos | `#171A21` |
| Bordas | `#262A33` |
| Texto | `#E6E8EE` (secundário `#8B91A0`) |
| Arquiteto | `#8B7CFF` (violeta) |
| Dev | `#2DD4BF` (verde-água) |
| Testes | `#F5B14C` (âmbar) |
| Review | `#4ADE80` (verde) |
| Pedido/Chat/na fila | `#9AA3B5` (cinza) |
| Aresta de conversa | `#F472B6` (rosa) |

Fontes: Inter (interface) e JetBrains Mono (ações e logs).

**Grafo do exemplo:** `Pedido → Arquiteto → 4 blocos Dev → 2 blocos Testes → Review`. Dev 1 e Dev 2 alimentam `Testes 01 e 02`; Dev 3 e Dev 4 alimentam `Testes 03 e 04`; os dois blocos de Testes alimentam o `Review final`. Dev 1 e Dev 2 têm uma **ligação de conversa** (tracejada rosa, bidirecional, com o rótulo "conversam").

**Blocos compactos (190×108):** rótulo do tipo colorido, status à direita (Concluído, Rodando, Na fila, Aguardando), título, tarefa atual em até 2 linhas, barra de progresso. O bloco selecionado ganha borda e brilho na cor do tipo.

**Bloco Dev = chat (290×190):**

- Cabeçalho: `DEV`, título da spec (ex.: "Spec 01 · Auth") e status com progresso ("Rodando · 62%").
- Lista de mensagens (as mais recentes aparecem embaixo; as antigas saem por cima), com 5 tipos:
  - fala do agente (balão cinza-escuro);
  - **ação/ferramenta** em fonte mono (ex.: `Edit src/auth/session.ts`, `Bash npm test -- auth (12 passed)`);
  - **mensagem de outro agente** (rosa), ex.: Dev 2 pedindo o tipo `Session` ao Dev 1;
  - **mensagem do usuário** (violeta, alinhada à direita);
  - mensagem de sistema (cinza, sem balão), ex.: "Na fila: aguardando uma vaga (limite de 3)".
- Cursor piscando na última mensagem enquanto o agente está rodando (desligar com `prefers-reduced-motion`).
- Rodapé: campo "Mensagem para Dev N…" e botão de enviar.

**Arestas:** curvas Bézier do meio da lateral direita de um bloco ao meio da lateral esquerda do próximo, com seta; cor segue o tipo do bloco de origem. Conversa: tracejada, rosa, setas nas duas pontas.

**Comportamento do mock:** clicar num bloco compacto o seleciona; botões de zoom funcionam. **Ainda não existe no mock:** arrastar blocos, criar ligações, pan, painel de detalhes, histórico completo do chat, configurações.

## 6. Rascunho de `docs/ARCHITECTURE.md` e perguntas em aberto

Escreva o `docs/ARCHITECTURE.md` com este diagrama e estas seções, e liste as perguntas como "A decidir":

```
UI (React Flow) <-> WebSocket <-> Server <-> Scheduler -> Agent runner (claude)
                                     ^                         |
                                     +------ hook events <-----+
```

- **Scheduler:** lê o grafo, inicia um bloco quando suas entradas terminam, respeita o limite de simultaneidade.
- **Gerenciador de worktrees:** uma `git worktree` por Dev; limpeza ao concluir.
- **Agent runner:** como disparar o Claude Code (modo headless `claude -p` com saída em stream-json vs. Agent SDK oficial).
- **Hooks:** cada chamada de ferramenta e evento de ciclo de vida vai para o servidor e aparece no chat do bloco.
- **Ligações de conversa:** relé de mensagens entre dois agentes passando pelo servidor.

**A decidir (levantar com o usuário):**

1. Runner: `claude -p` (stream-json) ou Agent SDK? Como retomar uma sessão para o usuário "conversar" com um Dev no meio da execução?
2. Como funciona a ligação de conversa: o agente só recebe mensagens entre turnos? Como acordar um agente ocioso?
3. Permissões em modo headless: quais ferramentas liberar por padrão (`allowedTools`, modo de permissão) e como mostrar pedidos de aprovação na UI?
4. Formato e local de persistência do grafo e do estado (arquivos em `.cadenza/` no repo do usuário? SQLite?).
5. Integração com Spec Kit: `specify init` automático? Como ler `specs/` e dividir tarefas por Dev? Gate de aprovação das specs antes de soltar os Devs.
6. Estratégia de merge e conflitos quando specs tocam os mesmos arquivos (o Arquiteto deve separar por área).
7. Ciclo Testes -> Dev: quantas voltas antes de pedir ajuda humana?
8. Segurança: agentes rodam com as permissões do usuário; precisa de sandbox, lista de pastas permitidas, limites de custo/tempo?
9. Compatibilidade entre sistemas: caminhos no Windows, `git worktree`, terminal embutido (node-pty), assinatura e notarização dos instaladores.
10. Electron vs. Tauri; monorepo (pnpm workspaces) ou pacote único.
11. Telemetria: nenhuma por padrão.
12. Conferir os termos atuais da Anthropic sobre uso do Claude Code/Agent SDK em apps de terceiros antes da primeira release pública.
