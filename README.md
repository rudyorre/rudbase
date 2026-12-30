# rudbase.com

Minimalist terminal-style site directory and client-side reachability index for `*.rudbase.com` and [rudyorre.com](https://rudyorre.com) deployments.

## Architecture

- **Zero backend / static hosting**: Works on GitHub Pages, Vercel, Cloudflare Pages, or any static host (currently served with custom domain [`CNAME`](./CNAME) `rudbase.com`).
- **Dynamic JSON manifest**: Loads [`sites.json`](./sites.json) on startup so adding, removing, or hiding endpoints never requires editing HTML.
- **Ghostty-inspired scrollable terminal**: Runs `rudbase ping --all` on startup via browser `fetch(url, { mode: 'no-cors', cache: 'no-store' })` probes, keeps prior command outputs in a scrollable history buffer, and renders clickable URLs.
- **Interactive commands**:
  - `ping` — Re-probe all live endpoints and append updated latencies
  - `ls [--all | --live | --dev | --rudbase]` — Filter endpoints in scrollback
  - `open <name>` — Open a matching endpoint in a new tab
  - `whoami` — Operator & hosting info
  - `help` — Show available commands
  - `clear` (`Ctrl+L`) — Clear scrollback history
- **Keyboard shortcuts** (when prompt is unfocused): `R` re-pings, `T` toggles theme, `/` focuses the prompt.
- **Responsive mobile layout**: Omits secondary metadata (`provider`, `src`) and the free-text prompt on narrow screens, keeping clickable URLs, latencies, scrollback, and one-tap quick command chips.

## Adding or Editing an Endpoint

Edit [`sites.json`](./sites.json) directly, or sync live `*.rudbase.com` Cloudflare DNS & Access routes into it via `deploy-rudbase`:

```bash
python3 ~/agents/skills/deploy-rudbase/scripts/rudbase_deploy.py sync-manifest --manifest ./sites.json
```

Set `"fixedStatus": "standby"` for planned/in-dev subdomains, `"private": true` for Cloudflare Access–gated routes, or `"hidden": true` to track a subdomain without displaying it publicly.
