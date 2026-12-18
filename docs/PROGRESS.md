# PROGRESS and handoff log

This file is how Claude, Antigravity and any other agent hand work to each other.

- Put the newest entry at the top.
- Add one entry per task, at most 10 lines.
- Always update "Current".

## Current

- Next task: **T-001**. T-002 can run at the same time; it needs a model that can watch video.
- In progress: –
- Blocked: –

## Versions (filled in by T-001)

| package | version |
| --- | --- |
| next | |
| react | |
| typescript | |
| tailwindcss | |
| zod | |
| @biomejs/biome | |

## Gotchas

- Windows PowerShell blocks the `.ps1` shims, so use `pnpm.cmd` (and `claude.cmd`).
- `docs/reference/` is gitignored. It holds third-party media, for inspiration only.

## Log

### 2026-12-18 · Claude (planning)

- Created the repo folder, ran `git init` (branch `main`), and set `origin` to
  https://github.com/AjaySharma78/ORG-AJAY.git.
- Wrote PRD, SPEC, TASKS and AGENTS, plus the pointer files for Antigravity, Gemini and Claude.
- Copied the reference media to `docs/reference/` (local only).
- Next: T-001.
