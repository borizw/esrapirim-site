# esrapirim.com

Static portfolio site for Esra Pirim.

- `public/index.html`: the whole site (one page, no build step)
- `public/img/`: photos, resized for the web (2000px long edge, JPEG q80)
- `wrangler.jsonc`: Cloudflare Workers config that serves `public/` as static assets

Deploys to Cloudflare automatically on every push to `main`.
