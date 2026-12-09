# AgentVerse Portal

A lightweight, **catalog-driven** single-page app that shows every AgentVerse
demo in one place. It opens on a **landing page** that introduces AgentVerse and
lists every demo as a card, and keeps **one tab per demo**, each embedding the
demo's deployed frontend in an iframe. Served by nginx on port **8080** and
deployed as an Azure Container App by the global Terraform in
[`../infra/`](../infra/).

## How it works

```
catalog.json  (metadata, baked in at build)  ─┐
                                               ├─►  app.js renders the landing
config.js     (demo_id → URL, injected at run) ┘    cards + one tab per demo
```

- **`public/catalog.json`** — generated from every demo's `agentverse.yaml` by
  `src/templates/catalog/build_catalog.py`. Baked into the image at build time.
  Copy it in before building: `Copy-Item ../src/catalog.json public/catalog.json`.
- **`config.js`** — written at container start by `docker-entrypoint.sh` from
  the `DEMOS_JSON` env var (`{demo_id: "https://…"}`), which Terraform sets to
  each demo's deployed web URL. Locally it defaults to an empty map.
- The two are linked by `demo_id` (catalog `name` === `DEMOS_JSON` key). A demo
  with metadata but no URL renders a “Not deployed” card/tab; a deployed demo
  with no metadata still gets a minimal card/tab.

The **landing page** (`Home` tab, also reachable by clicking the brand) shows a
short "what is AgentVerse" intro and a card per demo built from the catalog:
title, `tagline`, `description`, a status badge, orchestration/agent/tag chips,
and an **Open demo** button that launches it in place (plus **Open in new tab**
when deployed). Every demo added to the catalog appears here automatically — no
extra step. Deep links are supported via the URL hash (`#home`, `#demo-<id>`).

Each demo tab shows the demo's title, tagline, agents and tags, an **Open in new
tab** button, and the iframe. If the iframe does not load within a few seconds
(embedding blocked by `X-Frame-Options`/CSP, or a sign-in flow), a fallback
prompts the user to open the demo directly.

## Run it locally

```powershell
# 1. Bake the catalog
python ../src/templates/catalog/build_catalog.py --write
Copy-Item ../src/catalog.json public/catalog.json -Force

# 2. (optional) point some tabs at real/placeholder URLs
'window.__DEMOS__ = {"foundryairlines-demo":"https://example.org/"};' | Set-Content public/config.js

# 3. Serve
cd public
python -m http.server 8099
# open http://localhost:8099
```

## Build the image

```bash
docker build -t <acr>.azurecr.io/portal:latest .
```

The global Terraform builds this image with `az acr build` (no local Docker
needed) and injects `DEMOS_JSON` — you normally don't build it by hand.

The portal and Insurance dashboard pin the same patched NGINX 1.30.8 Alpine
base by digest. This includes the fixes for CVE-2026-123633 and CVE-2026-123007.
Update both Dockerfiles when upgrading the base, rebuild both images, and verify
the running NGINX version and revision traffic after deployment. Restarting an
old image does not install a security update. Keep the approved deployment
configuration aligned with the patched images before the next Terraform apply.

## Files

```
portal/
├── Dockerfile              # nginx:alpine serving public/ on :8080
├── nginx.conf              # SPA fallback + no-cache for config.js/catalog.json
├── docker-entrypoint.sh    # writes config.js from DEMOS_JSON at start-up
└── public/
    ├── index.html
    ├── app.js              # merges catalog.json + config.js, renders landing + tabs
    ├── styles.css
    ├── config.js           # local fallback (overwritten in the container)
    └── catalog.json        # generated; baked in at build
```
