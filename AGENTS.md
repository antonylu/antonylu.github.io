# AGENTS.md

Guidance for AI coding agents working in `antonylu.github.io`.

## 1. Architecture & Hosting Model

- **Zero-build static site** deployed directly to GitHub Pages from the `master` branch.
- **No build pipeline**: Do NOT add `package.json`, `node_modules`, Vite, Webpack, or framework build steps to the root repository unless explicitly requested.
- **Jekyll**: `_config.yml` (`jekyll-theme-leap-day`) only affects standalone Markdown files (e.g., `MARKDOWN.MD` → `MARKDOWN.html`). Root `index.html` overrides Jekyll's index.
- **Existing sections (do not break relative links)**:
  - `index.html` + `style.css`: Main portal entry.
  - `demo/`: POS UI prototypes (`demo/index.html`, `demo/pos/pos1.html`–`pos3.html`), built as self-contained HTML using Tailwind Play CDN.
  - `mermaidjs/`: Static GitBook documentation export.
  - `excel2markdown/`: Hosted via a separate GitHub repo at `antonylu.github.io/excel2markdown/` (not present locally in this repo).

## 2. Building Web Mini-Tools (`tools/`)

All new AI-generated web mini-tools must live under `tools/<tool-slug>/index.html` (use lowercase `kebab-case` for `<tool-slug>`).

### Self-Contained Rule
- Keep each tool **self-contained in a single `index.html`** (or keep all tool-specific assets inside `tools/<tool-slug>/`).
- Do not couple tools to shared JS bundlers or cross-tool dependencies.
- Load external libraries via browser-native ESM (`https://esm.sh/...`) or reliable CDNs (e.g., `https://cdn.tailwindcss.com`). Prefer Vanilla JS / Web APIs for simple utilities.

### Required `<head>` Metadata
Include these tags in every tool's `index.html` so tooling/scripts can auto-index `tools.json`:
```html
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tool Name</title>
<meta name="description" content="Concise one-line description of what this tool does.">
<meta name="tool-tags" content="utility, converter">
```

### UI / UX Conventions
- **Responsive**: Must work cleanly on both desktop and mobile (including iPhone Safari).
- **Navigation**: Include a non-intrusive link back to the portal home (`href="../../"` or `href="/"`).
- **State Persistence**: Use `localStorage` with a namespaced key prefix (`tool:<tool-slug>:<key>`) to avoid collisions across tools on the same origin.
- **Offline / Error Resilience**: Handle invalid user input gracefully in the UI; avoid silent failures.

### Directory Registry (`tools.json`)
When `tools.json` is present at the repo root, register new tools (both local `tools/<slug>/` and external sub-path repos) using this schema:
```json
{
  "slug": "tool-slug",
  "title": "Tool Name",
  "description": "Concise one-line description.",
  "path": "tools/tool-slug/",
  "tags": ["utility", "ai"]
}
```

## 3. Security & API Keys

- This is a **public static repository**. **NEVER** hardcode API keys, tokens, or secrets in HTML, JS, or config files.
- If a tool calls an external LLM or paid API, use one of:
  1. **BYOK (Bring Your Own Key)**: Prompt the user for their key in the UI and store it only in `localStorage` / `sessionStorage`.
  2. **Client-side AI**: Browser-native AI (`window.ai`) or WebGPU/WASM models (`Transformers.js`, `WebLLM`).
  3. **External Serverless Proxy**: Call an external worker/proxy endpoint (e.g., Cloudflare Workers) where secrets live in server environment variables.

## 4. Verification

Because there is no build or test runner:
- Serve the repo locally with a static HTTP server (e.g., `python -m http.server`) rather than `file://` when testing `fetch()`, ES modules, or root-relative paths.
- Verify there are no console errors, broken relative links, or mobile overflow issues before finishing.
