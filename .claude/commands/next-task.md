---
description: Do the next task from docs/TASKS.md and log it in docs/PROGRESS.md
---

1. Read `AGENTS.md`, then `docs/PROGRESS.md`.
2. In `docs/TASKS.md`, pick the first `[ ]` task whose dependencies are all `[x]`, and mark it `[~]`.
3. Read that task card and the SPEC sections it names.
4. Implement it. Check the current library docs before you use any API.
5. Run `pnpm.cmd check` and the card's "Done when" checks, and fix anything that fails.
6. Mark the task `[x]`, then add a log entry and update "Current" in `docs/PROGRESS.md`.
7. Commit with the message `T-0NN: <summary>`. Don't push.
