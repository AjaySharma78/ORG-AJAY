# PRD: ORG-AJAY Studio

Status: v1 draft · 2026-12-18 · Owner: Ajay Sharma
"ORG-AJAY Studio" is a working name; change it only in `src/lib/brand.ts`.

## 1. Summary

ORG-AJAY Studio is a web platform of small creative tools for developers and writers. Tool #1 is
**Blog Card Studio**, which makes cover images for blog posts, launches, changelogs and social shares.
You can make a card three ways:

- by hand in a visual editor;
- from a one-line prompt (Gemini, Claude or OpenAI);
- from any coding agent, through an MCP server or the REST API.

A card is a layered, parametric background (fluted glass, mesh gradient, grain, grid and more) with
glass UI elements on top: icon tiles, an icon orbit, pills, command chips and text. Cards export as
images, PDF or animations.

**Style reference:** `docs/reference/` holds two screenshots and a screen recording. They stay local
and are gitignored. Learn the *style* from them, never the content:

- ribbed (fluted) glass stripes over multi-stop gradients;
- frosted icon tiles, and a glass circle with orbiting icons;
- a pill with a toggle, and a monospace command pill;
- big white sans-serif titles, with a small brand mark at the top left.

Never copy the brands, logos or names shown in them.

## 2. Goals and non-goals

- **G1** A good-looking card within 60 s of opening the site, with no account.
- **G2** Unlimited variety. Patterns, templates and element types are plugins in registries, so
  adding one is one file plus a test.
- **G3** One card format. Every entry point (editor, AI, REST API, MCP, OG URL) reads and writes the
  same `CardSpec` JSON, so all of them make identical cards.
- **G4** What you see is what you export. The same renderer runs in the browser and on the server.
- **G5** A platform, not one app. A tool registry and a shared shell let tools #2…n plug in.

**Non-goals for v1:** user accounts and teams, payments, free-form vector drawing, collaborative
editing, editing on mobile (mobile gets viewing and AI only), non-Latin scripts and emoji (later), and
public galleries of user cards.

## 3. Users and key jobs

| User | Job | Path |
| --- | --- | --- |
| Blog writer / dev-rel | "Make a cover for my post titled X, with my logo" | editor or AI |
| Indie maker | Launch and integration posts ("A × B", "Connected") | templates |
| Developer in an AI agent (Claude Code, Codex, Gemini CLI, Antigravity, Cursor) | "Make a card for this post/PR" | MCP returns an image URL |
| Site owner | An OG image per post with no manual work | dynamic OG URL |

## 4. Scope: Blog Card Studio

### 4.1 Templates (original designs)

| id | Look |
| --- | --- |
| `spotlight` | Dark base with a diagonal fluted gradient (green→amber). Two large icon tiles joined by "×", and a glass tray holding a row of small tiles. Big two-line title bottom-left, brand top-left. |
| `orbit` | Blue fluted gradient. On the right, a glass circle with a centre tile and up to 8 orbiting tiles. Title bottom-left. |
| `connect` | Warm fluted gradient. Centred title, a glass pill (2 tiles + label + toggle), and a mono command pill below it. |
| `headline` | Mesh gradient with grain. Big title, subtitle, and an author/brand row. |
| `code` | Title plus a glass code window holding a snippet. |
| `quote` | A big quote or number, with attribution. |

A template is a function `(draft, size) → CardSpec`, so it lays itself out for any size.

### 4.2 Backgrounds

- **Patterns in v1:** `solid`, `mesh-gradient`, `fluted-glass`.
- **Pack 2:** `aurora`, `grid`, `dots`, `waves`, `diagonal-stripes`, `radial-burst`, `topo-lines`,
  `halftone`, `noise-gradient`.

Every pattern has:

- parameters with defaults, and auto-generated UI controls for them;
- a seed, so Shuffle gives new variations;
- colours taken from the palette;
- an optional looping animation.

Global effects that work on any pattern: grain, vignette, blur.

### 4.3 Elements (layers)

**Types:** `text`, `brand` (logo + name), `icon` (tile), `iconRow` (tiles in a glass tray), `orbit`,
`pill` (icons + label + toggle), `command` (chip), `image`, `shape`, `code`.

Every element has:

- position, size, rotation, opacity and visibility;
- optional glass: backdrop blur, tint, border, radius, shadow;
- an optional entrance or loop animation.

**Icons** come from three sources:

- Lucide, for generic icons;
- Simple Icons, for brand logos (the user's choice and responsibility);
- uploads: PNG, JPEG or WebP up to 2 MB, plus SVG after sanitising.

### 4.4 Editor

**Editing:**

- The preview updates live.
- Click an element to select it, and drag it to move it.
- Arrow keys nudge the selection. Delete removes it.
- Undo is Ctrl+Z and redo is Ctrl+Shift+Z.
- Shuffle picks a new seed and palette.
- The draft autosaves in the browser.

**Panels:** Templates · Background · Elements · Brand · Animate on the left. The right panel shows
the selected element.

**Size presets:**

| Preset | Size |
| --- | --- |
| OG / blog | 1200×630 |
| X | 1600×900 |
| LinkedIn | 1200×627 |
| dev.to | 1000×420 |
| Hashnode | 1600×840 |
| Medium | 1400×787 |
| YouTube | 1280×720 |
| Square | 1080×1080 |
| Portrait | 1080×1350 |
| Story | 1080×1920 |
| Custom | 200–4096 per side |

**Palettes:** colour presets, plus custom colours.

**Brand kit:** logo, name, colours and font, saved in the browser. One click applies it to any
template.

### 4.5 Export

- **Static:** PNG (1×, 2× or 3×), JPEG, WebP, SVG and PDF; copy PNG to the clipboard.
- **Batch:** a ZIP with every size preset.
- **Animated** (when animation is on): GIF, MP4, WebM.
- **Data:** import and export the card's JSON spec.
- **After saving:** a share link, an HTML `<img>` / `og:image` snippet and a Markdown snippet.

### 4.6 Save and share

Saving uploads the spec and a PNG to Vercel Blob and returns a share page at `/c/{id}`, with the
image, a Remix button and OG tags. It also returns a private edit token, which stays in the browser
under "My cards". There are no accounts in v1.

### 4.7 AI

**Flow:**

1. The user writes a prompt.
2. The model returns 3 variations.
3. The user picks one.
4. The user refines it with follow-ups such as "darker" or "add a GitHub icon".

**Providers:** Google Gemini, Anthropic Claude and OpenAI (GPT/Codex models).

**Output:** the model fills a small `CardDraft` (template, title, subtitle, icons, palette, pattern).
The app then expands the draft into a full `CardSpec`, so the output is always valid.

**Keys:**

- **Default:** bring your own key. It is stored only in the user's browser.
- **Optional:** server keys, used when the owner turns them on.

**v2 extras:** a palette taken from a logo; an AI-generated background image from a Gemini image
model.

### 4.8 For agents: REST API, MCP, skill.md

- **REST API v1:**
  - render a spec or draft to any format;
  - create, read, update and delete cards;
  - list templates, patterns and icons;
  - JSON Schemas.
- **Remote MCP server (Streamable HTTP)** at `/api/mcp`, with these tools:
  - `list_templates`, `list_patterns`, `search_icons`, `get_card_schema`;
  - `create_card`, `update_card`, `render_card`, `get_card`;
  - `generate_card`, only when server AI keys are on.

  The calling agent writes the draft itself, so MCP needs no AI key.
- **`/connect` page:** copy-ready configs for Claude Code, Claude Desktop, Cursor, VS Code, Codex CLI,
  Gemini CLI, Antigravity and Windsurf.
- **`/skill.md` and `/llms.txt`:** these teach any agent to use the API.
- **Dynamic OG URL:** `/api/v1/og?template=headline&title=…` returns a CDN-cached PNG, ready to use
  as a blog's `og:image`.

## 5. Platform shell

- **Landing page:** a tool directory read from `src/tools/registry.ts`. Blog Card Studio is live.
  OG Image, Code Screenshot, Social Banner, Thumbnail and Favicon show "Soon".
- **Shared across tools:**
  - a header;
  - a theme, dark by default;
  - `/connect`;
  - `/my`.

## 6. Phases

| Phase | Contents | Tasks |
| --- | --- | --- |
| P0 Foundation | Scaffold, plus the engine: schema, fonts, patterns, layers, templates, export core | T-001–T-009 |
| P1 Manual editor (MVP) | Shell, editor, panels, export, save/share | T-010–T-017 |
| P2 AI | Providers, BYOK, prompt UI, refine | T-018–T-020 |
| P3 Agents | REST API, MCP, connect page, skill.md | T-021–T-023 |
| P4 Motion and variety | Animation, animated export, pattern pack 2, dynamic OG | T-024–T-027 |
| P5 Ship | Security pass, e2e tests, deploy | T-028–T-029 |
| Later | Accounts (Better Auth + Postgres), cloud brand kits, teams, emoji and non-Latin text, tool #2 | – |

## 7. Non-functional requirements

- **Speed:**
  - the preview updates within 150 ms of an edit (1200×630 card, mid-range laptop);
  - a 2× PNG export takes at most 2 s;
  - server renders take at most 1.5 s at p95.
- **Fidelity:** preview and export show the same pixels. They share one renderer, so only
  anti-aliasing may differ.
- **Browsers:** the latest Chrome, Edge, Firefox and Safari. MP4 and WebM need WebCodecs; without it,
  export falls back to GIF.
- **Accessibility:**
  - every control is reachable by keyboard;
  - inputs have labels;
  - focus is visible;
  - image alt text comes from the title.
- **Security:** SPEC §10 (SSRF-safe image fetch, upload limits, spec limits, edit tokens, keys never
  logged).
- **Cost:** fits a free tier. Storage is Blob only, with no database. AI runs on the user's own keys by
  default, and WAF rate limits cap usage.

## 8. Success metrics

- Median time to first export under 60 s.
- Share of AI drafts that get exported.
- Exports per week, by format.
- MCP and API calls per week.
- Errors per 1,000 renders.

## 9. Decisions (defaults; change them here if you disagree)

- **D1** The name "ORG-AJAY Studio" is a placeholder.
- **D2** No accounts in v1: edit tokens plus browser storage.
- **D3** AI keys default to BYOK. Server keys sit behind `AI_SERVER_KEYS_ENABLED=false`.
- **D4** One Next.js app serves both frontend and backend, on Vercel, with Vercel Blob for files and
  no database in v1.
- **D5** The renderer combines Satori (layout, with text turned into SVG paths), SVG pattern
  generators, and resvg for rasterising (SPEC §4).
- **D6** Reference media stays local (gitignored). Templates and marketing use only original work.

**Open questions:**

- the final name and domain;
- whether the GitHub repo is public;
- usage limits if server AI keys are turned on.
