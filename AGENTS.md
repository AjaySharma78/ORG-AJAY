# AGENTS.md

These rules apply to every coding agent (Antigravity/Gemini, Claude Code, Codex, Cursor) and to
humans.

**What to read:**

1. this file;
2. `docs/PROGRESS.md`, the handoff log.

| Doc | What it holds |
| --- | --- |
| `docs/PRD.md` | The product |
| `docs/SPEC.md` | Design and contracts |
| `docs/TASKS.md` | The work items |

## The loop: one task per session

1. Read `docs/PROGRESS.md`. If a task is marked in progress there, finish it first.
2. In `docs/TASKS.md`, take the first `[ ]` task whose "Depends" are all `[x]`. Mark it `[~]`.
3. Read the task card and only the SPEC sections it names.
4. Build exactly what the card says. The library versions here are newer than your training data, so
   check the current docs (or the `node_modules` types) before you use an API.
5. Run `pnpm check` and the card's "Done when" items. Fix the code until both pass; never weaken
   the tests.
6. Mark the task `[x]`, add an entry at the top of the PROGRESS log, and update "Current".
7. Commit with the message `T-0NN: <summary>`. Don't push unless the user asks.

**After the loop:**

- **One task per session:** stop after one task unless the user says to continue.
- **Blocked** (missing key, account or decision): mark the task `[!]`, write the reason under
  "Blocked" in PROGRESS, and take the next independent task.
- **Too big:** split it in TASKS.md into T-0NNa, T-0NNb and so on, then do the first part.

## Commands

PowerShell on this PC blocks the `.ps1` shims, so type `pnpm.cmd`.

| Command | What it does |
| --- | --- |
| `pnpm dev` | Dev server |
| `pnpm check` | Lint, typecheck and tests |
| `pnpm build` | Production build |
| `pnpm samples` | Render sample PNGs to `.samples/` |
| `pnpm e2e` | Playwright tests |

## Rules

1. **One contract.** `CardSpec` and `CardDraft` (SPEC §3) are the only card format. The editor, AI,
   API, MCP and OG URL all read and write them. If you change the schema, update SPEC §3 in the same
   commit.
2. **The engine is pure.** `src/engine/` may not import `next/*`, `react-dom`, `fs`, `window` or
   `fetch`; I/O comes in through `RenderContext`. Node-only code goes in `src/server/`.
3. **Make the smallest change that finishes the task.** No speculative options, and no drive-by
   refactors.
4. **No new dependency outside SPEC §2** unless you write the reason in PROGRESS.
5. **TypeScript strict.**
   - No `any`, no `@ts-ignore`, and no non-null `!` without a check.
   - Validate every outside input with zod: request bodies, AI output, uploads, localStorage, and
     query params.
6. **Tests ship with behaviour.** Put Vitest `*.test.ts` files next to the code. Engine changes also
   need a look at `pnpm samples`.
7. **Secrets** live only in env, through `src/lib/env.ts`.
   - Never put them in code, logs or `NEXT_PUBLIC_*`.
   - Users' AI keys (BYOK) are never stored or logged on the server.
8. **Original work only.** Templates, samples and marketing contain no third-party logos or brand
   names. `docs/reference/` is inspiration only (it is gitignored).
9. **Accessible UI.**
   - Every input has a label, and icon-only buttons have `aria-label`.
   - The editor works from the keyboard, and focus is visible.
10. **Naming and comments.**
    - Files are kebab-case; components and types PascalCase; functions camelCase; constants
      SCREAMING_SNAKE_CASE.
    - Comments are one short line each, and only explain *why*.
11. **Formatting** is Biome's job.
