# ORG-AJAY Studio

ORG-AJAY Studio is a platform of creative tools for developers and writers. Tool #1, **Blog Card
Studio**, makes blog and social cover cards in three ways:

- by hand, in a visual editor;
- with AI (Gemini, Claude or OpenAI);
- from any coding agent, through MCP or the REST API.

Cards export as PNG, JPEG, WebP, SVG, PDF, GIF or MP4.

**Status:** planning is done and the build has not started. Code is written task by task, following
`docs/TASKS.md`.

| Doc | What it holds |
| --- | --- |
| `docs/PRD.md` | What we're building, and why |
| `docs/SPEC.md` | How it's built: contracts, renderer, API, MCP, security |
| `docs/TASKS.md` | Ordered tasks T-001…T-029 |
| `docs/PROGRESS.md` | Handoff log between agents |
| `AGENTS.md` | Rules and the one-task-per-session loop for coding agents |

The stack is Next.js (frontend and backend in one app), Vercel Blob, the Vercel AI SDK, an MCP server
through `mcp-handler`, and a renderer built from Satori and resvg.
