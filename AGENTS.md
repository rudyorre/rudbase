# AGENTS.md

Guidance for agents working **in** `rudyorre/rudbase` (`rudbase.com` static switchboard on GitHub Pages behind Cloudflare).

## Rules

- **CSS cache-busting:** Cloudflare proxies GitHub Pages and caches `.css` for 4 hours (`max-age=14400`) while serving fresh `index.html`. Whenever `index.css` changes, bump the query parameter on `./index.css?v=N` in `index.html` (or inline styles into `<style>`).
- **Explicit SVG dimensions:** Always give inline `<svg>` elements explicit HTML `width` and `height` attributes so icons never blow up to full viewport width if CSS is delayed or cached.
- **Visual verification:** Before opening a PR with UI/CSS changes, serve this actual checkout locally (e.g. `python3 -m http.server`) and visually inspect desktop and mobile screenshots — do not rely solely on a standalone scratch mockup or `--dump-dom`.
- **`sites.json` manifest:** Keep valid JSON (`python3 -m json.tool sites.json`). Live `*.rudbase.com` DNS and Cloudflare Access status is synced via `deploy-rudbase`'s `sync-manifest` while preserving curated descriptions and external entries.
