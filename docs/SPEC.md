# SPEC: technical design

Read only the sections your task names. If code and this file disagree, fix one of them in the
same commit.

## 1. Stack

- **App:** Next.js (App Router, TypeScript strict, Turbopack), React, Tailwind CSS and shadcn/ui.
  One app serves the UI and the route handlers.
- **Runtime:** any route that renders runs on Node, because resvg and sharp are native. Never Edge.
- **Tooling:** pnpm, Biome (lint + format), Vitest, and Playwright from T-029.
- **Hosting:** Vercel, with Vercel Blob for files. No database in v1.
- **Versions:** T-001 installs the newest stable versions and records them in `docs/PROGRESS.md`.
  They are newer than most models' training data. Before you use an API from memory, read the
  official docs, or the package's README and `.d.ts` in `node_modules`.

## 2. Approved dependencies

| Package | Why |
| --- | --- |
| `zod` (v4) | Schemas for CardSpec, the API and AI output; `z.toJSONSchema` |
| `satori` | Layout and text → SVG. Text becomes paths, so exports need no fonts |
| `@resvg/resvg-js` | Server SVG → PNG |
| `@resvg/resvg-wasm` | Browser SVG → PNG; same engine as the server, so the pixels match |
| `sharp` | Server JPEG, WebP and AVIF |
| `pdf-lib` | PDF export |
| `fflate` | ZIP of multi-size exports |
| `gifenc` | GIF encoding, in the browser and on the server |
| `mediabunny` | MP4/WebM muxing with WebCodecs (successor of mp4-muxer; check its docs) |
| `@vercel/blob` | Storage and client uploads |
| `ai`, `@ai-sdk/google`, `@ai-sdk/anthropic`, `@ai-sdk/openai` | One API over Gemini, Claude and OpenAI |
| `mcp-handler`, `@modelcontextprotocol/sdk` | Remote MCP server inside a Next.js route |
| `zustand` | Editor state |
| `nanoid` | IDs and edit tokens |
| `lucide-static`, `simple-icons` | Icon SVG sources for cards (`lucide-react` for the app's own UI) |
| `@fontsource/{inter,space-grotesk,dm-sans,manrope,instrument-serif,jetbrains-mono}` | OFL fonts as WOFF; Satori can't read WOFF2 |
| `next-themes` | Dark/light mode (the shadcn convention) |
| `dompurify` | Sanitise uploaded SVG in the browser |
| `tsx` (dev) | Run `scripts/*.ts` |
| `@playwright/test` (dev) | E2E smoke tests |

Need anything else? Write the reason in PROGRESS before you add it.

## 3. Contracts (`src/engine/schema.ts`, `src/engine/draft.ts`)

### 3.1 CardSpec

This is the single source of truth. The sketch below shows the shape: names and limits must match
it, and the exact zod lives in code. `=x` marks a default.

```ts
Hex       = /^#([0-9a-f]{6}|[0-9a-f]{8})$/i
IconId    = /^(lucide|simple):[a-z0-9-]+$/                    // "lucide:rocket", "simple:github"
FontId    = 'inter'|'space-grotesk'|'dm-sans'|'manrope'|'instrument-serif'|'jetbrains-mono'
ImageRef  = { kind:'icon', id: IconId, color?: Hex }
          | { kind:'url',  url: https URL }                   // allow-listed host only (§10)
          | { kind:'data', data: data:image/(png|jpeg|webp|svg+xml);base64,… ≤300 KB }
Glass     = { blur 0..60 =24, tint Hex ='#ffffff', tintOpacity 0..1 =0.12,
              borderOpacity 0..1 =0.25, radius 0..999 =24, shadow 0..1 =0.25 }
LayerAnim = { preset: 'fade-in'|'slide-up'|'scale-in'|'float'|'spin'|'pulse',
              delay 0..1 =0, length 0.05..1 =0.3 }           // fractions of animation.duration
LayerBase = { id: string, name?: ≤40, x, y: number (px, may be negative), width, height: 1..4096,
              rotation -180..180 =0, opacity 0..1 =1, visible =true,
              glass: Glass|null =null, animation: LayerAnim|null =null }
Layer = LayerBase & one of (discriminated by `type`):
  text    { text ≤300, font FontId, weight 300..900 step 100, size 8..400, color Hex,
            align 'left'|'center'|'right', lineHeight 0.8..2 =1.1, letterSpacing -0.1..0.5 (em) =-0.02,
            maxLines 1..10 =3 }
  brand   { logo: ImageRef|null, name ≤40, font, weight, size, color }
  icon    { icon: ImageRef, tile 'glass'|'solid'|'none', tileColor Hex, padding 0..0.4 =0.22 }
  iconRow { icons: ImageRef[] ≤12, tileSize 16..400, gap 0..200, tile, tileColor }
  orbit   { center: ImageRef, ring: ImageRef[] ≤12, tileSize, ringRadius 0.3..1 =0.72 (× min(w,h)/2),
            startAngle deg =-90 }
  pill    { icons: ImageRef[] ≤3, label ≤40, toggle 'on'|'off'|'none', font, size, color,
            accent Hex ='#34c759' }
  command { text ≤120, size, color }                          // always jetbrains-mono
  image   { src: ImageRef, fit 'cover'|'contain', radius }
  shape   { shape 'rect'|'circle', fill: Hex|null, radius }
  code    { code ≤1200, language ≤20, size, theme 'dark'|'light' }

CardSpec = {
  version: 1,
  size: { preset: SizePresetId|'custom', width 200..4096 int, height 200..4096 int },
  palette: { background Hex, foreground Hex, accents Hex[1..6] },
  background: { pattern: PatternId, params: Record<string, unknown>,  // parsed by the pattern's schema
                seed int 0..2147483647, effects: { grain 0..1 =0.08, vignette 0..1 =0, blur 0..80 =0 } },
  layers: Layer[] ≤40,                                        // array order = z-order (first = bottom)
  animation: { enabled =false, duration 1000..10000 ms =4000, fps 12|15|24|30|60 =30 },
  meta: { templateId?: string, draft?: CardDraft, title?: string }
}
```

### 3.2 Size presets (`src/engine/sizes.ts`)

| id | size |
| --- | --- |
| `og` | 1200×630 |
| `x` | 1600×900 |
| `linkedin` | 1200×627 |
| `devto` | 1000×420 |
| `hashnode` | 1600×840 |
| `medium` | 1400×787 |
| `youtube` | 1280×720 |
| `square` | 1080×1080 |
| `portrait` | 1080×1350 |
| `story` | 1080×1920 |

**Resizing:**

- If `meta.draft` exists, re-run the template for the new size ("reflow").
- Otherwise scale layer boxes in proportion to the new size.

ZIP export resizes the same way.

### 3.3 CardDraft

AI, MCP and the OG URL all produce a draft. Every field is required or nullable, which keeps it
compatible with OpenAI strict mode.

```ts
CardDraft = {
  templateId: 'spotlight'|'orbit'|'connect'|'headline'|'code'|'quote',
  title: 1..90, subtitle: ≤140|null, brandName: ≤40|null,
  icons: IconId[] ≤8,                    // tiles/orbit/pill icons, in template order
  label: ≤40|null,                       // pill label, e.g. "Connected"
  command: ≤120|null,                    // command chip
  code: ≤1200|null,                      // `code` template
  palette: { background, foreground, accents: Hex[2..5] }|null,
  paletteId: PaletteId|null,             // used when palette is null; both null → template default
  patternId: PatternId|null,             // null → template default
  seed: int|null
}
draftToSpec(draft, size, opts?: { brandLogo?: ImageRef }): CardSpec   // = templates[draft.templateId].build
```

### 3.4 Limits (enforced by zod in every entry point)

- At most 40 layers, and at most 12 icons per layer.
- Text: at most 300 characters; code: at most 1,200.
- Size: 200–4096 per side. Export: `scale ∈ {1,2,3,4}` and each output side ≤ 8192 px.
- `data:` URIs: at most 300 KB each. Request bodies: at most 200 KB.

## 4. Render engine (`src/engine/`)

The engine is pure and isomorphic. It may not use `next/*`, `react-dom`, `fs`, `window` or `fetch`;
all I/O goes through `RenderContext` (§4.5). JSX is allowed, because Satori takes React elements.

### 4.1 Patterns (`src/engine/patterns/`)

```ts
type PatternInput<P> = { width; height; palette; params: P; seed: number; t: number }  // t ∈ [0,1)
type PatternOutput = { defs: string; body: string }   // SVG fragments; prefix every id with `p${seed}-`
interface PatternDef<S extends z.ZodObject> {
  id: PatternId; name: string; tags: string[];
  params: S;            // every field has .default() and min/max, so the UI can draw a control
  animated: boolean;
  render(input: PatternInput<z.infer<S>>): PatternOutput;
}
export const PATTERNS: Record<PatternId, PatternDef>   // registry; adding a pattern = one file + entry + test
```

**Rules:**

- **Deterministic:** output depends only on (params, seed, t, size). Use `createRng(seed)`
  (mulberry32).
- **Seamless loops:** all motion is a function of `sin` / `cos(2πt)`, so the frames at `t=0` and
  `t=1` match.
- **Scale-aware:** derive lengths from width and height, not fixed pixels.
- **Features:** use only the SVG features in §4.4.

**fluted-glass recipe.** Params: `ribWidth`, `ribContrast`, `refraction`, `angle`, `blobCount`,
`flow` (`diagonal|horizontal|radial`) and `shimmer`.

1. Fill a rect with `palette.background`.
2. Add 3–6 large ellipses in the accent colours, at seeded positions along `flow`. Blur them with
   feGaussianBlur, `stdDeviation` ≈ 0.12 × min(w, h).
3. **Ribs:** a `<pattern>` `ribWidth` wide (default 24 px at width 1200; scale with width) containing a
   horizontal linearGradient:
   - from white at α = ribContrast,
   - to transparent,
   - to black at α = 0.8 × ribContrast.

   Fill a rect with that pattern, set `mix-blend-mode: soft-light`, and rotate it by `angle`.
4. **Refraction:** apply feDisplacementMap to the base layer, using the rib gradient as the map, with
   scale = refraction × ribWidth.
5. **Animation:** each ellipse moves on a small circle (radius 0.05 × w) at phase 2πt. The ribs shift
   by ribWidth × shimmer × sin(2πt).

**mesh-gradient:** 4–7 blurred blobs in the palette colours. **solid:** the background colour only.

**Effects** (`src/engine/effects.ts`, apply on top of any pattern):

- **grain:** feTurbulence plus feColorMatrix, laid over the pattern;
- **vignette:** a radialGradient;
- **blur:** feGaussianBlur on the whole background.

### 4.2 Layers (`src/engine/layers/`)

```ts
interface LayerDef<L extends Layer> {
  type: L['type']; label: string; schema: z.ZodObject;
  create(spec: CardSpec): L;                                   // sensible default box
  element(layer: L, assets: ResolvedAssets, frame: LayerFrame): ReactElement;   // Satori subset
}
export const LAYERS: { [K in Layer['type']]: LayerDef<Extract<Layer, { type: K }>> }
```

**Satori subset:**

- **Layout:** flexbox only. Every `div` with more than one child needs `display:flex`. Absolute
  positioning works.
- **Styling that works:** linear and radial gradients, border-radius, box-shadow, opacity, transform.
- **Not supported:** backdrop-filter, `filter`, CSS animations, grid.
- **Images:** data URIs only (we resolve them first).

Glass tint, border and shadow are drawn in Satori. The backdrop blur is drawn by the compositor
(§4.3).

### 4.3 `renderSvg(spec, ctx, { t = 0, static = true })` (`src/engine/render-svg.ts`)

1. Parse the spec and the pattern params. Bad input throws `SpecError`, with the path and a message.
2. `assets = await resolveAssets(spec, ctx)`: the fonts in use, and every ImageRef as a data URI.
   Icons are recoloured.
3. `bg = pattern.render(...)` goes into `<g id="bg">`, then the effects.
4. `frame = animationFrame(spec, t, static)` gives each layer's opacity, translate, scale and
   rotation (§4.7).
5. **Glass backdrops:** for each visible glass layer, in z-order, emit

   ```svg
   <g clip-path="url(#clip-<id>)" transform="…"><use href="#bg" filter="url(#blur-<n>)"/></g>
   ```

   with one blur filter per distinct blur value.
6. `fg = await satori(<Root>…layers…</Root>, { width, height, fonts })`, with a transparent
   background. Each layer sits absolutely at x, y, width, height.
7. Return:

   ```svg
   <svg xmlns="http://www.w3.org/2000/svg" width height viewBox="0 0 w h"><defs>…</defs>{bg}{backdrops}{fg as nested <svg>}</svg>
   ```

**Accepted limitation:** glass blurs only the background, not layers beneath it.

**Caching:** cache fonts and assets in `ctx`, and memoise pattern output by (id, params, seed, size, t).

### 4.4 Allowed SVG

**Elements:** `rect`, `circle`, `ellipse`, `path`, `g`, `use`, `defs`, `linearGradient`,
`radialGradient`, `pattern`, `clipPath`, `mask`, and `image` (data URI only).

**Filter primitives:** feGaussianBlur, feTurbulence, feColorMatrix, feBlend, feComposite, feOffset,
feFlood, feMerge, feDisplacementMap, feDropShadow.

**Properties:** `mix-blend-mode`, `opacity`.

**Forbidden:**

- `foreignObject`;
- `<text>` (Satori turns text into paths);
- `<script>`;
- external `href`s;
- CSS animation in static output.

All allowed features work in both browsers and resvg.

### 4.5 RenderContext (`src/engine/context.ts`)

```ts
interface RenderContext {
  loadFont(id: FontId, weight: number): Promise<ArrayBuffer>;
  loadIcon(id: IconId): Promise<string>;      // raw SVG markup
  resolveUrl(url: string): Promise<string>;   // → data URI (server enforces §10)
  cache: Map<string, unknown>;
}
```

There are two implementations:

- **Browser** (`src/lib/render-context.ts`): fetches `/vendor/fonts/*` and `/api/v1/icons/*`.
- **Server** (`src/server/render-context.ts`): reads from `fs`, and uses a safe fetch.

### 4.6 Fonts (`src/engine/fonts.ts`)

- **Registry:** `FONT_IDS` plus the weights each font supports. Instrument Serif has 400 only.
- **Copying:** `scripts/copy-assets.mjs` runs on postinstall. It copies these into
  `public/vendor/` (gitignored):
  - the latin WOFF files from `@fontsource/*`, as `fonts/{id}-{weight}.woff`;
  - `resvg.wasm`.
- **Server access:** the server reads them with `fs`. `next.config.ts` adds
  `outputFileTracingIncludes: { '/**': ['./public/vendor/**'] }` and
  `serverExternalPackages: ['@resvg/resvg-js', 'sharp']`.

### 4.7 Animation (`src/engine/animation.ts`)

`spec.animation.enabled` turns animation on. `t ∈ [0,1)` spans `duration`.

**Entrance presets** (`fade-in`, `slide-up`, `scale-in`):

- progress `p = easeOutCubic(clamp((t − delay) / length, 0, 1))`;
- the layer holds its end state after `p` reaches 1;
- static renders use `p = 1`.

**Loop presets:**

| Preset | Motion |
| --- | --- |
| `float` | translateY = 0.02·h·sin(2πt) |
| `spin` | for `orbit`, ring angle += 360·t, with icons kept upright; for others, rotation += 360·t |
| `pulse` | scale = 1 + 0.04·sin(2πt) |

Static renders use `t = 0`.

## 5. Export (`src/export/`)

The API is `exportCard(spec, { format, scale })`. Files:

- `browser.ts` and `server.ts` hold the implementations;
- `formats.ts` holds the shared format list and MIME types.

| Format | Browser | Server |
| --- | --- | --- |
| svg | `renderSvg` string | same |
| png | `@resvg/resvg-wasm` (lazy `initWasm('/vendor/resvg.wasm')`) | `@resvg/resvg-js` |
| jpeg / webp | resvg PNG → OffscreenCanvas `convertToBlob` (quality 0.92) | sharp |
| avif | – (API only) | sharp |
| pdf | pdf-lib: page = w×h pt, embedded PNG at 2× | same |
| zip | fflate; one PNG per size preset; file names `{slug}-{preset}.png` | – |
| gif / mp4 / webm | Web Worker: frames from `renderSvg(t)` → resvg → gifenc / WebCodecs + mediabunny | gif only (resvg-js + gifenc) |

## 6. Storage (Vercel Blob; `src/server/storage.ts` is the only module that touches it)

| Path | Content |
| --- | --- |
| `uploads/{random}.{png\|jpg\|webp}` | Client uploads (random suffix) |
| `cards/{id}/spec.json` | `{ spec, editTokenHash, createdAt, updatedAt }` (fixed path, overwrite allowed) |
| `cards/{id}/card.png`, `cards/{id}/card@2x.png` | Stored renders (fixed path, overwrite allowed) |
| `renders/{sha256}.{ext}` | Cache for API and MCP renders |

**Edit tokens:**

- the card `id` is `nanoid(10)`;
- the edit token is `nanoid(32)`, returned once at creation;
- store `sha256(token)` as hex, and check it with `timingSafeEqual`.

**Blob options:** check the current `@vercel/blob` docs for `addRandomSuffix`, `allowOverwrite` and
`cacheControlMaxAge`. Use 60 s for `cards/*`.

**"My cards" list:** browser `localStorage['orgajay.cards.v1']` = `[{ id, editToken, title, updatedAt }]`,
parsed with zod.

**Drafts:** `localStorage['orgajay.draft.v1']` = the current CardSpec.

## 7. HTTP API

**Errors:** every error body is `{ "error": { "code", "message", "details"? } }`.

**Route handlers stay thin:** parse with zod, call a `src/server/*` service, then respond.

| Method and path | Input | Output |
| --- | --- | --- |
| POST `/api/v1/render` | `{ spec \| draft, format, scale? }` | Binary. With `?as=url`: `{ url }`, cached in `renders/` |
| POST `/api/v1/cards` | `{ spec \| draft }` | 201 `{ id, editToken, imageUrl, shareUrl }` |
| GET `/api/v1/cards/:id` | – | `{ id, spec, imageUrl, shareUrl, updatedAt }` |
| PUT `/api/v1/cards/:id` | header `x-edit-token`; `{ spec \| draft }` | Same as GET |
| DELETE `/api/v1/cards/:id` | header `x-edit-token` | 204 |
| GET `/api/v1/cards/:id/image` | `?scale=1\|2` | Redirect to the stored PNG |
| GET `/api/v1/og` | `template, title, subtitle, brand, icons` (comma), `pattern, palette` (comma hex), `w, h` | PNG; `Cache-Control: public, s-maxage=31536000, immutable` |
| GET `/api/v1/catalog` | – | `{ templates, patterns` (params as JSON Schema)`, sizes, fonts, palettes }` |
| GET `/api/v1/schema` | `?name=card\|draft` | JSON Schema |
| GET `/api/v1/icons/search` | `q`, `limit` ≤ 50 | `[{ id, title }]` |
| GET `/api/v1/icons/:set/:name` | `?color=hex` | `image/svg+xml`, cached for 1 year |
| POST `/api/upload` | Vercel Blob `handleUpload` protocol | – |
| POST `/api/ai/generate` | `{ prompt ≤500, provider, model?, mode: 'new'\|'refine', draft? }`; header `x-ai-key`? | `{ drafts, specs }` |
| `/api/mcp` | MCP Streamable HTTP (§9) | – |
| GET `/skill.md`, `/llms.txt` | – | Text |

**Error codes:**

| Code | HTTP | When |
| --- | --- | --- |
| `VALIDATION_FAILED` | 400 | Input fails the schema |
| `AI_KEY_REQUIRED` | 401 | No usable AI key |
| `FORBIDDEN` | 403 | Wrong edit token |
| `NOT_FOUND` | 404 | No such card |
| `PAYLOAD_TOO_LARGE` | 413 | Body over 200 KB |
| `RATE_LIMITED` | 429 | Rate limit hit |
| `RENDER_FAILED` | 500 | Rendering threw |
| `PROVIDER_ERROR` | 502 | The AI provider failed |

## 8. AI (`src/server/ai/`)

**Models** (`models.ts`):

- one entry per provider: `{ google, anthropic, openai }`, each `{ default, options[] }`;
- env `AI_MODEL_GOOGLE` / `AI_MODEL_ANTHROPIC` / `AI_MODEL_OPENAI` overrides the default;
- T-018 sets the constants after checking each provider's current model list. For Anthropic, use
  `claude-sonnet-5-5` as the default and `claude-haiku-5-5` as the cheap option.

**Key resolution:**

1. Use header `x-ai-key` (BYOK). It is never stored, never logged and never echoed.
2. Otherwise, if `AI_SERVER_KEYS_ENABLED=true`, use the env key.
3. Otherwise, return 401 `AI_KEY_REQUIRED`.

**Call:** use AI SDK structured output (whichever API the installed version documents:
`generateObject` or `generateText` + `Output.object`). The schema is
`{ drafts: CardDraft[3] }`. Timeout: 30 s.

**Prompt** (`prompt.ts`):

- the template catalog: id, when to use it, and the fields it reads;
- the pattern and palette catalogs;
- icon rules: `lucide:` for generic icons, and `simple:` only when the user names a brand;
- the title should ideally be at most 60 characters;
- foreground/background contrast must be at least 4.5:1;
- the 3 drafts must differ in template or palette;
- refine mode gets the previous draft plus the instruction, and returns 3 drafts that apply it.

**Post-processing:**

- replace each unknown icon id with the closest search hit, or drop it;
- if contrast is too low, flip the foreground colour;
- run `draftToSpec`.

**Errors:** when a provider rejects the key, return 401 with "<provider> rejected the key". Map 429s
and timeouts too. Never include the key or the full prompt in logs.

## 9. MCP (`src/server/mcp/tools.ts`, route per `mcp-handler` docs)

**Route:** today the route is `src/app/api/[transport]/route.ts` with `basePath: '/api'`, which serves
`/api/mcp`. Use Streamable HTTP only, with no SSE or Redis. Verify the current API before you build
it.

| Tool | Input | Output |
| --- | --- | --- |
| `list_templates` | – | `[{ id, name, description, uses }]` |
| `list_patterns` | – | `[{ id, name, tags, params }]` (params as JSON Schema) |
| `search_icons` | `{ query, limit=20 }` | `[{ id, title }]` |
| `get_card_schema` | `{ name: 'draft'\|'card' }` | JSON Schema |
| `create_card` | `{ draft? , spec?, save=true }` | `{ id, shareUrl, imageUrl, editToken }` plus image content (PNG ≤ 600 px wide) |
| `update_card` | `{ id, editToken, draft?, spec? }` | Same as `create_card` |
| `render_card` | `{ draft?, spec?, format, scale=1 }` | `{ url }` |
| `get_card` | `{ id }` | `{ spec, imageUrl, shareUrl }` |
| `generate_card` | `{ prompt, provider? }` | Registered only when `AI_SERVER_KEYS_ENABLED` |

**Rules:**

- Pass exactly one of `draft` or `spec`; anything else is a tool error (`isError`).
- Tools call the same services as REST. Keep logic out of the route.
- **Auth:** none in v1. Content is public, and editing needs the edit token. Rate limiting is done by
  Vercel WAF.
- **Clients:** remote clients use the URL. stdio-only clients run `npx -y mcp-remote https://<host>/api/mcp`.

## 10. Security checklist (T-028 verifies every item)

1. **`resolveUrl` on the server:**
   - https only;
   - host in `RENDER_ALLOWED_IMAGE_HOSTS` (default: the Blob store host);
   - DNS-resolve the host, and reject private, loopback and link-local IPs;
   - no redirect may leave the allow-list;
   - 5 s timeout and at most 2 MB;
   - content-type must be an image (png, jpeg, webp or svg+xml).
2. **SVG content** (from data URIs or fetched): reject it if it contains `<script`, `on*=`,
   `<foreignObject`, `javascript:`, or an external `href`/`xlink:href`. The browser also runs
   DOMPurify before saving.
3. **Uploads:** the client-upload token allows only png, jpeg and webp, at most 2 MB, under the
   `uploads/` prefix.
4. **Limits:** §3.4 is enforced by zod in the API, MCP, AI output and localStorage.
5. **Edit tokens:** stored as hashes and compared timing-safe. GET never returns them.
6. **Preview:** the SVG is shown through `<img src=blob:>`, never as inline SVG in the DOM.
7. **Secrets:** server-side only, through `src/lib/env.ts`. No secret is ever `NEXT_PUBLIC_*`. BYOK
   keys are never logged or stored.
8. **Rate limits:** Vercel WAF rules (`docs/DEPLOY.md`) on:
   - `/api/v1/render`, `/api/v1/og` and `/api/mcp`;
   - `/api/ai/*`;
   - POST and PUT `/api/v1/cards*`.
9. **Security headers:**
   - CSP: `img-src 'self' data: blob: <blob host>` and `frame-ancestors 'none'`;
   - `X-Content-Type-Options: nosniff`;
   - `Referrer-Policy`.
10. **Logs:** structured, with no PII or keys; prompts cut to 100 characters.

## 11. Folder layout

```
src/
  app/
    page.tsx                         landing + tool directory
    tools/blog-card/page.tsx         editor
    tools/blog-card/templates/page.tsx
    c/[id]/page.tsx                  share page
    my/page.tsx · connect/page.tsx · docs/api/page.tsx
    api/v1/{render,cards,cards/[id],cards/[id]/image,og,catalog,schema,icons/search,icons/[set]/[name]}/route.ts
    api/ai/generate/route.ts · api/upload/route.ts · api/[transport]/route.ts (MCP)
    skill.md/route.ts · llms.txt/route.ts
  engine/        schema.ts draft.ts sizes.ts palettes.ts random.ts fonts.ts context.ts
                 render-svg.ts animation.ts effects.ts glass.ts icons.ts
                 patterns/ layers/ templates/            (pure, isomorphic)
  export/        browser.ts server.ts formats.ts pdf.ts zip.ts gif.ts video.ts worker.ts
  server/        render-context.ts safe-fetch.ts storage.ts icons.ts errors.ts ai/ mcp/   (Node only)
  tools/         registry.ts  blog-card/{store.ts, components/, hooks/}
  components/    ui/ (shadcn) + shared components
  lib/           env.ts brand.ts render-context.ts local-cards.ts utils.ts
scripts/         copy-assets.mjs build-icon-index.mjs render-samples.ts
public/vendor/   generated on postinstall (gitignored)
```

## 12. Environment variables (`src/lib/env.ts`, `.env.example`)

| Variable | Required | Notes |
| --- | --- | --- |
| `NEXT_PUBLIC_APP_URL` | yes | e.g. `http://localhost:3000`; used for share URLs and MCP snippets |
| `BLOB_READ_WRITE_TOKEN` | for save/upload | Set automatically when a Blob store is connected on Vercel |
| `RENDER_ALLOWED_IMAGE_HOSTS` | no | Comma list; default is the Blob store host |
| `AI_SERVER_KEYS_ENABLED` | no | `false` by default |
| `GOOGLE_GENERATIVE_AI_API_KEY`, `ANTHROPIC_API_KEY`, `OPENAI_API_KEY` | no | Server keys; read only when enabled |
| `AI_MODEL_GOOGLE`, `AI_MODEL_ANTHROPIC`, `AI_MODEL_OPENAI` | no | Model overrides |

## 13. Testing

- **Vitest:** `*.test.ts` files sit next to the code. The engine, export, server services, API route
  handlers (call the exported `GET`/`POST` with a `Request`) and MCP tool handlers all have tests.
- **AI tests** use the AI SDK's mock model from `ai/test`.
- **Visual check:** `pnpm samples` (`scripts/render-samples.ts`) renders every template at the `og`,
  `square` and `story` sizes, plus every pattern, to `.samples/*.png`. Open them and look before
  ticking an engine task.
- **E2E:** Playwright smoke tests run with `pnpm e2e` (T-029).

## 14. Deployment (details in `docs/DEPLOY.md`, written in T-029)

1. Import the GitHub repo into Vercel (framework: Next.js).
2. Connect a Blob store.
3. Set the env vars from §12.
4. Add the WAF rate-limit rules from §10.8.
5. Set the domain, then set `NEXT_PUBLIC_APP_URL` to it.
