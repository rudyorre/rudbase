# rudbase.com

Minimalist switchboard index and client-side reachability directory for `*.rudbase.com` and [rudyorre.com](https://rudyorre.com) deployments.

## Architecture

- **Zero backend / static hosting**: Works on GitHub Pages, Vercel, Cloudflare Pages, or any static host (currently served with custom domain [`CNAME`](./CNAME) `rudbase.com`).
- **Dynamic JSON manifest**: Loads [`sites.json`](./sites.json) on startup so adding, removing, or hiding slots never requires editing HTML.
- **Startup client probes**: On load (or when pressing `R`), the browser probes each active slot via `fetch(url, { mode: 'no-cors', cache: 'no-store' })` to measure handshake reachability and round-trip latency from the visitor's connection.
- **Keyboard navigation**:
  - `0` — Open operator site (`https://rudyorre.com`)
  - `1`–`9` — Jump directly to the corresponding switchboard slot
  - `R` — Re-run reachability probes
  - `T` — Toggle light/dark theme

## Adding or Editing a Slot

Edit [`sites.json`](./sites.json) directly, or sync live `*.rudbase.com` Cloudflare DNS & Access routes into it via `deploy-rudbase`:

```bash
python3 ~/agents/skills/deploy-rudbase/scripts/rudbase_deploy.py sync-manifest --manifest ./sites.json
```

Set `"fixedStatus": "standby"` for planned/in-dev subdomains, `"private": true` for Cloudflare Access–gated routes, or `"hidden": true` to track a subdomain without displaying it publicly.
