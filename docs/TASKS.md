# TASKS

**Status markers:** `[ ]` todo · `[~]` in progress · `[x]` done · `[!]` blocked (the reason goes in
PROGRESS).

**Picking a task:** take the first `[ ]` task whose "Depends" are all `[x]`. Tasks in different lanes
can run in parallel in separate agents.

**Splitting:** if a task is too big for one session, split it here into T-0NNa, T-0NNb, …, and do the
first part.

**Every task is done only when:**

- `pnpm check` passes (lint + typecheck + tests);
- its "Done when" items are true;
- PROGRESS has a new entry;
- it is committed as `T-0NN: <summary>`.

(PowerShell on this PC: use `pnpm.cmd`.)

## Index

| ID | Title | Lane | Depends | Status |
| --- | --- | --- | --- | --- |
| T-001 | Scaffold and tooling | setup | – | [ ] |
| T-002 | Reference notes from video and screenshots | design | – | [ ] |
| T-003 | Engine: CardSpec schema and basics | engine | 001 | [ ] |
| T-004 | Engine: fonts, assets, render contexts | engine | 003 | [ ] |
| T-005 | Engine: patterns v1 + effects | engine | 003 | [ ] |
| T-006 | Engine: layers + compositor (`renderSvg`) + samples | engine | 004, 005 | [ ] |
| T-007 | Icons: sources, route, search index | engine | 004 | [ ] |
| T-008 | Orbit and code layers, CardDraft, 6 templates | engine | 006, 007 | [ ] |
| T-009 | Export core (svg/png/jpeg/webp/avif/pdf/zip) | engine | 006 | [ ] |
| T-010 | App shell, landing, tool registry | app | 001 | [ ] |
| T-011 | Editor store: history, persistence, shortcuts | app | 003, 010 | [ ] |
| T-012 | Editor canvas: preview, select, drag, zoom | app | 008, 009, 011 | [ ] |
| T-013 | ZodForm + Background, Palette, Size panels | app | 012 | [ ] |
| T-014 | Elements panel, props, icon picker, uploads, brand kit | app | 013, 007 | [ ] |
| T-015 | Templates panel and gallery, shuffle | app | 012 | [ ] |
| T-016 | Export menu UI | app | 009, 012 | [ ] |
| T-017 | Save, share page, My cards | backend | 016 | [ ] |
| T-018 | AI backend (Gemini, Claude, OpenAI; BYOK) | backend | 008 | [ ] |
| T-019 | AI UI: prompt, variations, refine, key dialog | app | 018, 012 | [ ] |
| T-020 | (optional) AI extras: logo palette, AI background | app | 019 | [ ] |
| T-021 | REST API v1 | backend | 017 | [ ] |
| T-022 | MCP server | backend | 021 | [ ] |
| T-023 | Connect page, skill.md, llms.txt | app | 022 | [ ] |
| T-024 | Animation model + timeline | engine | 012 | [ ] |
| T-025 | Animated export (GIF/MP4/WebM) | engine | 024, 009 | [ ] |
| T-026 | Pattern pack 2 | engine | 005 | [ ] |
| T-027 | Dynamic OG endpoint | backend | 021 | [ ] |
| T-028 | Security and limits pass | backend | 017, 021, 022 | [ ] |
| T-029 | E2E smoke, README, DEPLOY.md, deploy | setup | 017 (+ whatever is done) | [ ] |

**MVP:** T-001 to T-017. After the MVP, do T-018 to T-019 (AI), then T-021 to T-023 (agents), then
the rest.

---

## T-001 Scaffold and tooling

Depends: – · Read: SPEC §1, §2, §11, §12

**Do:**

1. **Scaffold beside the existing files.** The repo already holds docs and agent files, so
   create-next-app would refuse to run in the root. Scaffold into a subfolder instead:
   `pnpm.cmd create next-app@latest .scaffold` with TypeScript, Tailwind, App Router, `src/`, the `@/*`
   alias, pnpm and Biome. Check `--help` for the current flag names.
2. **Move the files up.** Move everything from `.scaffold/` to the root without overwriting anything:
   - merge `.gitignore`, keeping our lines;
   - if the scaffold made `AGENTS.md` or `CLAUDE.md`, append their content to our `AGENTS.md` under
     "## Next.js notes".

   Then delete `.scaffold/`.
3. **TypeScript:** `strict` plus `noUncheckedIndexedAccess`.
4. **shadcn:** run `pnpm.cmd dlx shadcn@latest init`, then add button, input, textarea, label, select,
   slider, switch, tabs, dialog, dropdown-menu, popover, tooltip, separator, scroll-area, sonner.
   Add `next-themes`.
5. **Vitest:** set it up with the `@/` alias, plus one sample test.
6. **Scripts:**

   | Script | Runs |
   | --- | --- |
   | `dev` | `next dev` |
   | `build` | `next build` |
   | `start` | `next start` |
   | `lint` | `biome check .` |
   | `format` | `biome format --write .` |
   | `typecheck` | `tsc --noEmit` |
   | `test` | `vitest run` |
   | `check` | `lint`, then `typecheck`, then `test` |

7. **Brand and env:**
   - `src/lib/brand.ts` holds `APP_NAME = "ORG-AJAY Studio"`;
   - `src/lib/env.ts` validates env with zod, split into server and client parts;
   - `.env.example` lists every variable in SPEC §12.
8. **Versions:** record the installed versions of next, react, typescript, tailwindcss, zod and
   biome in the PROGRESS "Versions" table.

**Done when:**

- `pnpm.cmd check` passes;
- `pnpm.cmd build` passes;
- `pnpm.cmd dev` serves http://localhost:3000.

## T-002 Reference notes (needs a model that can watch video, e.g. Gemini in Antigravity)

Depends: – · No code.

**Do:** watch `docs/reference/recording.mp4` and look at `cards-1.png` and `cards-2.png`. Then write
`docs/reference-notes.md`. Cover each card:

- its layer list;
- colours, as hex estimates;
- the look of the type;
- positions and sizes, as % of the card;
- glass details: blur, opacity, border, radius;
- stripe width and angle;
- every animation: what moves, its duration, easing and loop.

End with ideas for **original** variations. Copy no brands or logos.

**Done when:** the file exists, and T-005, T-008 and T-024 can follow it.

## T-003 Engine: CardSpec schema and basics

Depends: T-001 · Read: SPEC §3, §4 intro

**Files:** `src/engine/{schema,draft-types,sizes,palettes,random,ids,index}.ts` and their tests.

**Do:**

1. Write the zod schemas and types exactly as in SPEC §3.1. Leave CardDraft out for now: put only its
   type placeholder in `draft-types.ts`; the zod comes in T-008.
2. **Presets:** `SIZE_PRESETS` (§3.2), and 12 original palette presets, each
   `{ id, name, background, foreground, accents }`.
3. **Helpers:**
   - `createRng(seed)` (mulberry32);
   - `createId()` (nanoid);
   - `parseCardSpec(input)`, which returns `{ ok, spec } | { ok:false, errors:[{ path, message }] }`;
   - `defaultCardSpec()`;
   - `cardSpecJsonSchema()` (`z.toJSONSchema`).

**Done when:** tests cover:

- valid and invalid specs;
- every limit in §3.4 (41 layers rejected, 301-character text rejected, bad hex rejected);
- defaults filled in;
- JSON Schema generation;
- RNG determinism.

## T-004 Engine: fonts, assets, render contexts

Depends: T-003 · Read: SPEC §4.5, §4.6, §10.1–2

**Do:**

1. Add the `@fontsource/*` packages as regular dependencies.
2. **`scripts/copy-assets.mjs`** (wire it to `postinstall`): copy the latin `.woff` files for weights
   400–800 into `public/vendor/fonts/{id}-{weight}.woff`, and the resvg wasm into
   `public/vendor/resvg.wasm`.
3. **Font registry:** `src/engine/fonts.ts`.
4. **Contexts:**
   - the `RenderContext` type;
   - the browser context, `src/lib/render-context.ts`;
   - the server context, `src/server/render-context.ts`, which reads with `fs`.
5. **`src/server/safe-fetch.ts`:** implement every rule in §10.1 and the SVG checks in §10.2.
6. **`next.config.ts`:** add `outputFileTracingIncludes` and `serverExternalPackages` (§4.6).
7. **Icons:** leave `loadIcon` as a stub that throws `NotImplemented`; T-007 fills it.

**Done when:**

- a test loads a font through the server context;
- safe-fetch tests reject: http, hosts not on the list, private IPs (mock DNS), oversize responses,
  wrong content-types, and SVG with `<script>`.

## T-005 Engine: patterns v1 + effects

Depends: T-003 (use `docs/reference-notes.md` if it exists) · Read: SPEC §4.1, §4.4

**Files:**

- `src/engine/patterns/{types,index,solid,mesh-gradient,fluted-glass}.ts`;
- `src/engine/effects.ts`;
- tests.

**Do:**

1. Implement the registry and the 3 patterns (fluted-glass follows the recipe in §4.1).
2. Implement the effects: grain, vignette, blur.
3. Every param has a default, plus min/max.

**Done when:** tests show, for each pattern:

- default params render at 3 sizes;
- the same seed gives the same output, and a different seed gives different output;
- `t=0` and `t=1` give equal output when animated;
- the output contains no forbidden element (§4.4).

## T-006 Engine: layers + compositor + samples

Depends: T-004, T-005 · Read: SPEC §4.2, §4.3, §13

**Files:**

- `src/engine/layers/{index,text,brand,icon,icon-row,pill,command,image,shape}.tsx`;
- `src/engine/{render-svg,glass,assets}.ts`;
- `scripts/render-samples.ts`;
- tests.

**Do:**

1. Write the LayerDefs and their Satori elements.
2. Resolve assets: every ImageRef becomes a data URI, and icons are recoloured.
3. Build the glass backdrops.
4. Write `renderSvg`, following §4.3 exactly.
5. Add `@resvg/resvg-js` and `tsx`.
6. Add the `pnpm samples` script. It renders fixture specs to `.samples/*.png`.

**Done when:**

- tests show:
  - the root `<svg>` has the spec's width, height and viewBox;
  - hidden layers are absent from the output;
  - a glass layer adds a clipPath and a blur filter;
  - long text wraps within its width and respects `maxLines`;
  - a bad spec throws `SpecError` with a path;
- `pnpm samples` writes PNGs, and you have opened them and they look right.

## T-007 Icons

Depends: T-004 · Read: SPEC §3.1 (IconId), §7 (icons routes)

**Do:**

1. **`src/server/icons.ts`:** load SVG by IconId from `lucide-static` or `simple-icons` (from
   `node_modules`, with a tracing include), and recolour it by setting fill and stroke.
2. **Routes:**
   - GET `/api/v1/icons/[set]/[name]?color=` returns SVG, with immutable caching;
   - GET `/api/v1/icons/search?q=&limit=`.
3. **Search index:** `scripts/build-icon-index.mjs` (run on postinstall) writes
   `public/vendor/icon-index.json` as `[{ id, title, keywords }]`. `searchIcons(q, limit)` scores
   exact match, then prefix, then substring, then keyword.
4. **Browser context:** `loadIcon` fetches through the icons route.

**Done when:** tests show:

- both icon sets load and recolour;
- an unknown id gives a typed error;
- "github" returns `simple:github` first;
- the routes return the right content-type.

## T-008 Orbit and code layers, CardDraft, templates

Depends: T-006, T-007 (+ T-002 notes) · Read: SPEC §3.3, PRD §4.1

**Files:**

- `src/engine/layers/{orbit,code}.tsx`;
- `src/engine/draft.ts` (the CardDraft zod);
- `src/engine/templates/{types,index,spotlight,orbit,connect,headline,code,quote}.ts`;
- tests.

**Do:**

1. Write the 6 templates. Each one:
   - is `build(draft, size, opts)`;
   - uses positions relative to the card's width and height;
   - defaults to `lucide:` icons, never brand logos;
   - has a default pattern and palette.
2. Write `draftToSpec`. It stores `meta.draft` and `meta.templateId`.
3. Add samples for every template at the `og`, `square` and `story` sizes.

**Done when:**

- a test shows every template × every size preset gives a valid spec;
- a test shows no layer box lies more than 10% outside the card;
- you have reviewed the samples, and they match the reference style while staying original.

## T-009 Export core

Depends: T-006 · Read: SPEC §5

**Do:**

1. Write `src/export/{formats,server,browser,pdf,zip}.ts` and `exportCard`.
2. **Browser PNG:** use resvg-wasm, initialised lazily, once.
3. **Server:** use `sharp` for JPEG, WebP and AVIF.
4. **PDF:** use `pdf-lib`.
5. **ZIP:** use `fflate`. Every format follows the reflow rules in §3.2.
6. **Size guard:** each side at most 8192 px.

**Done when:** server tests show:

- PNG dimensions = size × scale;
- JPEG, WebP and AVIF have the right magic bytes;
- the PDF has one page of the right size;
- the ZIP lists one file per preset;
- the size guard throws.

## T-010 App shell, landing, tool registry

Depends: T-001 · Read: PRD §5

**Do:**

1. **Tool registry:** `src/tools/registry.ts`, where each entry is
   `{ id, name, description, href, status: 'live'|'soon', icon }`.
2. **Layout:** root layout with `next-themes` (dark by default), a header (app name, Tools, Connect,
   My cards, GitHub link) and a footer.
3. **Landing page:** a short hero with a sample card image, and the tool grid from the registry.
   Keep the UI neutral so the cards are the hero: one accent colour, no purple gradients, no emoji.
4. **Metadata:** set title and description.

**Done when:**

- `/` renders in light and dark;
- every control can be reached by keyboard;
- tests show the tool grid renders the registry entries.

## T-011 Editor store

Depends: T-003, T-010 · Read: SPEC §3.2, §6 (localStorage)

**Do:** write `src/tools/blog-card/store.ts`, a zustand store holding:

- **state:** the spec and the selected layer id;
- **history:** past and future, capped at 100. Edits within 300 ms on the same field merge into one
  undo step;
- **actions:** `updateSpec`, `updateLayer`, `addLayer(type)`, `removeLayer`, `duplicateLayer`,
  `moveLayer(up|down|top|bottom)`, `select`, `undo`, `redo`, `applyTemplate(draft)`, `shuffle()`,
  `setSize(preset|custom)` (reflow per §3.2), `loadSpec`;
- **persistence:** the draft is saved to localStorage and parsed with zod when loaded. If parsing
  fails, use the default.

Add `use-editor-shortcuts.ts`:

| Shortcut | Action |
| --- | --- |
| Ctrl+Z / Ctrl+Shift+Z | Undo / redo |
| Delete | Delete layer |
| Ctrl+D | Duplicate layer |
| Arrows | Nudge 1 px |
| Shift+arrows | Nudge 10 px |
| Esc | Clear selection |

Shortcuts are ignored while focus is in an input.

**Done when:** tests cover undo/redo, merging edits, reflow in both modes, and recovery from a
corrupt localStorage value.

## T-012 Editor canvas

Depends: T-008, T-009, T-011 · Read: SPEC §4.3, §10.6

**Files:**

- `src/app/tools/blog-card/page.tsx`;
- `src/tools/blog-card/components/{editor-layout,canvas,selection-overlay,toolbar}.tsx`;
- `hooks/use-render.ts`.

**Layout:**

- a toolbar: size, undo, redo, zoom, shuffle, export placeholder, save placeholder;
- a left panel placeholder, the canvas in the centre, and a right panel placeholder.

**Rendering:**

1. Call `renderSvg` with the browser context, debounced 100 ms, so the latest edit wins.
2. Show the result as `<img src={objectURL}>`.
3. If rendering fails, show the error inline and keep the last good image.

**Interaction:**

- fit to screen, and zoom from 25% to 200%;
- an overlay box per layer for click-select and drag-move, with corner handles for resizing;
- snapping to the centre lines and card edges, within 6 px.

**Performance:** if renders average more than 80 ms, move rendering into a Web Worker and note it in
PROGRESS.

**Done when:** in the browser, these all work:

- the default template shows;
- dragging moves a layer;
- undo puts it back;
- resizing works;
- no console errors.

## T-013 ZodForm + Background, Palette, Size panels

Depends: T-012

**ZodForm** (`src/tools/blog-card/components/zod-form.tsx`) draws controls from a zod object:

| Zod field | Control |
| --- | --- |
| number with min/max | slider + number input |
| boolean | switch |
| enum | select |
| Hex string | colour input + hex text |
| string | input |

Every control has a label.

**Panels:**

- **Background:** a pattern grid with live thumbnails (240×126, cached), the param form, a seed
  shuffle button, and the effects.
- **Palette:** presets, editable colours, and shuffle.
- **Size:** the preset select and custom width/height.

**Done when:**

- every pattern is selectable, and changing a param updates the preview;
- ZodForm mapping tests pass.

## T-014 Elements panel, props, icon picker, uploads, brand kit

Depends: T-013, T-007

**Layers list:**

- add a layer by type (menu);
- reorder (buttons, and drag if cheap);
- hide, duplicate, delete, rename.

**Right panel** (properties):

- ZodForm, plus a textarea for text and code;
- the glass section;
- an ImageRef picker dialog with tabs: Lucide, Brands, Upload. It searches the icon index and
  virtualises the grid if needed.

**Uploads:**

- PNG, JPEG and WebP go to Vercel Blob through `/api/upload` (`handleUpload`, at most 2 MB).
- SVG is sanitised with DOMPurify and stored as a data URI.
- With no `BLOB_READ_WRITE_TOKEN`, show a clear message and write a note in PROGRESS.

**Brand kit:** logo, name, colours and font, stored in localStorage, with an "Apply brand" action.

**Done when:**

- you can rebuild the `connect` look starting from a blank card;
- the upload flow works, or its blocker is recorded in PROGRESS.

## T-015 Templates panel and gallery

Depends: T-012

**Do:**

1. **Templates panel:** live thumbnails that use the user's title and brand kit. Clicking one applies
   it; this is undoable, so there is no confirm dialog.
2. **Gallery page:** `/tools/blog-card/templates`, which opens the editor with the chosen template.
3. **Shuffle:** picks a new seed and palette preset, keeping the content.
4. **Empty start:** a blank editor starts from `headline`.

**Done when:** switching templates keeps the title and brand, and undo goes back.

## T-016 Export menu UI

Depends: T-009, T-012

**The menu has:**

- format, scale and file name (a slug of the title);
- Download;
- Copy PNG (`ClipboardItem`);
- All sizes (ZIP);
- JSON export and import, with validation and an error toast;
- progress and error toasts.

Animated formats stay hidden until T-025.

**Done when:** every format downloads and opens in a normal viewer.

## T-017 Save, share page, My cards

Depends: T-016 · Read: SPEC §6, §7 (cards routes)

**Do:**

1. **Storage:** write `src/server/storage.ts`, then the routes POST, GET, PUT and DELETE
   `/api/v1/cards` and GET `/api/v1/cards/[id]/image`. The server renders `card.png` and
   `card@2x.png` when a card is created or updated.
2. **Share page `/c/[id]`:**
   - `generateMetadata` sets `og:image` to `card.png`;
   - a Remix link to `/tools/blog-card?remix=<id>`;
   - copy snippets for HTML `<img>`, `og:image` meta and Markdown.
3. **Editor:** Save stores the id and token in localStorage. Saving again sends PUT.
4. **`/my`:** a list with thumbnail, title, Open, Share and Delete. Delete calls the API and then
   removes the local entry.

**Done when:**

- storage tests pass with Blob mocked;
- the routes return 201, 200, 403 for a wrong token, and 404 for a missing card;
- manually, save leads to the share page, which shows the image.

## T-018 AI backend

Depends: T-008 · Read: SPEC §8, §7 (ai route)

**Do:**

1. Write `src/server/ai/{models,prompt,generate}.ts` and `src/app/api/ai/generate/route.ts`.
2. Check the AI SDK docs for the installed version's structured-output API and its mock model.
3. Set model defaults from each provider's current model list.

**Done when:** tests, using the mock model, show:

- valid drafts become specs;
- an unknown icon gets replaced;
- low contrast gets fixed;
- no key → 401 `AI_KEY_REQUIRED`;
- a provider 401 maps correctly;
- the key never appears in logs (spy on the logger).

## T-019 AI UI

Depends: T-018, T-012

**Do:**

1. **Prompt bar** under the canvas: a textarea, a provider select, a model select and Generate.
2. **Key dialog:** one key per provider, stored in localStorage. It can show, hide and clear keys,
   and explains where the key is stored.
3. **Results:** 3 variation thumbnails. Clicking one applies it (undoable).
4. **Refine:** a "Change…" input that sends `mode:'refine'` with `meta.draft`.
5. **States:** loading skeletons, and errors with actions (for example "Add key").

**Done when:**

- without a key, the "Add key" path works;
- with a real key, generate and refine work manually (note in PROGRESS which provider you tested).

## T-020 (optional) AI extras

Depends: T-019

**Do:**

1. **Palette from logo:** k-means in a canvas in the browser, producing 5 colours and a palette.
2. **`ai-image` background pattern:** a Gemini image model (BYOK Google) generates an image from a
   prompt. It is stored in Blob and rendered as an `<image>`, with optional blur and fluted ribs on
   top.

Check the current Gemini image-model docs first.

**Done when:** both work from small UI entry points, with tests for the k-means helper.

## T-021 REST API v1

Depends: T-017 · Read: SPEC §7

**Do:**

1. Add the routes `render` (with `?as=url` cached in `renders/{sha256}`), `catalog`, `schema` and
   icons search.
2. Return the shared error format, using `src/server/errors.ts`.
3. Enforce the 200 KB body limit.
4. Allow CORS for GET and `render`.
5. Add a `/docs/api` page: a table of the endpoints with curl examples.

**Done when:** route handler tests cover the happy paths, 400, 413 and the cache hit.

## T-022 MCP server

Depends: T-021 · Read: SPEC §9

**Do:**

1. Add `mcp-handler`. Check its README for the current API and route path.
2. Write the tools in `src/server/mcp/tools.ts`. Each tool calls the same services as REST.
3. `create_card` and `update_card` return text JSON plus an image content block (PNG resized to at
   most 600 px wide).

**Done when:**

- unit tests call each tool handler, including the "exactly one of draft/spec" error;
- with `npx @modelcontextprotocol/inspector` against `pnpm dev`, the tools are listed and
  `create_card` returns an image.

## T-023 Connect page, skill.md, llms.txt

Depends: T-022

**`/connect`** shows the endpoint URL and one tab per client, each with a copy button:

- Claude Code (`claude mcp add --transport http …`);
- Claude Desktop (custom connector, or mcp-remote);
- Cursor;
- VS Code;
- Codex CLI;
- Gemini CLI;
- Antigravity;
- Windsurf.

Check every snippet against that client's current docs. The stdio fallback is
`npx -y mcp-remote <url>`.

**`/skill.md`** is markdown for agents. It covers:

- what the service does;
- the tools and REST endpoints;
- the CardDraft fields;
- the template catalog;
- 2 worked examples.

**`/llms.txt`** is a short index linking to `/skill.md`, `/docs/api` and `/api/v1/catalog`.

**Done when:**

- both pages render, and a test checks the headings of `skill.md`;
- manually, Claude Code or Antigravity connects and creates a card (note in PROGRESS which one).

## T-024 Animation model + timeline

Depends: T-012 (+ T-002 notes) · Read: SPEC §4.7

**Do:**

1. **Engine:** `src/engine/animation.ts`. Pass `t` through `renderSvg`. Add loops to fluted-glass and
   mesh-gradient.
2. **Animate panel:**
   - an enable switch, duration and fps;
   - a per-layer preset, delay and length.
3. **Timeline:** play, pause and scrub. The preview runs at 12–15 fps with cached frames.

**Done when:** tests show:

- loops match at `t=0` and `t=1`;
- an entrance preset is hidden at `t=0` and in its end state after delay + length;
- static renders show the end state.

## T-025 Animated export

Depends: T-024, T-009 · Read: SPEC §5

**Do:**

1. **Worker:** `src/export/worker.ts` renders `duration × fps` frames: `renderSvg(t)`, then
   resvg-wasm, then RGBA.
2. **Encoders:**
   - GIF with `gifenc`, using a global palette;
   - MP4 and WebM with WebCodecs + `mediabunny` (check its docs), padded to even dimensions.
3. **Fallback:** without WebCodecs, export GIF.
4. **Progress:** show it, with a Cancel button.
5. **Server GIF:** support format `gif` in `exportCard` for the API and MCP.
6. **UI:** show the animated formats in the export menu once animation is on.

**Done when:**

- a 3 s, 30 fps 1200×630 MP4 plays in the browser and in VLC;
- the GIF loops seamlessly;
- a server GIF test checks the frame count.

## T-026 Pattern pack 2

Depends: T-005 · Read: SPEC §4.1, §4.4

**Do:** add `aurora`, `grid`, `dots`, `waves`, `diagonal-stripes`, `radial-burst`, `topo-lines`,
`halftone` and `noise-gradient`. Each gets params and, where it looks natural, a loop. Add every new
pattern to the samples.

**Done when:** the same tests as T-005 pass for each new pattern, and you have reviewed the samples.

## T-027 Dynamic OG endpoint

Depends: T-021 · Read: SPEC §7 (`og`)

**Do:**

1. Add GET `/api/v1/og`: parse the query into a draft, clamp the values, then render the PNG with
   immutable cache headers.
2. On `/connect`, add snippets for Next.js metadata, Astro, Hugo and plain HTML.

**Done when:** tests cover parsing, clamping, invalid input (400 JSON), and the content-type and cache
headers.

## T-028 Security and limits pass

Depends: T-017, T-021, T-022 · Read: SPEC §10

**Do:**

1. Go through every item in §10. Each one gets a test, or a note in PROGRESS explaining why it can't
   have one.
2. Add the security headers in `next.config.ts`.
3. After `pnpm build`, grep `.next/static` for env var names and key prefixes. There must be none.

**Done when:** every checklist item is covered.

## T-029 E2E, README, DEPLOY.md, deploy

Depends: T-017 (+ whatever else is done)

**Do:**

1. **Playwright smoke tests:**
   - open the editor, change the title, export a PNG, and check the download event;
   - open `/connect`.
2. **README:** what it is, setup, env vars, scripts, and the agent loop.
3. **`docs/DEPLOY.md`:**
   - import the repo into Vercel;
   - connect Blob;
   - set the env vars;
   - add the WAF rate-limit rules (§10.8);
   - set the domain.

Deploying needs the user's Vercel login, so list the steps and ask the user to do them.

**Done when:** `pnpm e2e` and `pnpm build` pass, and the deployed URL is recorded in PROGRESS.

---

## Later (not scheduled)

- Accounts (Better Auth + Neon Postgres): cloud history and brand kits.
- Teams and shared brand kits.
- Emoji and non-Latin text (Satori `loadAdditionalAsset`).
- Text auto-fit.
- Golden-image visual tests.
- A Blob cleanup cron for `renders/`.
- Tool #2: OG Image Studio, Code Screenshot, Social Banner, YouTube Thumbnail, Favicon.
