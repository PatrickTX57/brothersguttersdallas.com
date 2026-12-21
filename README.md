# brothersguttersdallas.com

Static site for Brothers Gutters North Dallas, hosted on Cloudflare (Workers static assets, worker `brothersguttersdallas-com`). Cloudflare Workers Builds deploys every push to `main` with `npx wrangler deploy`, using `wrangler.jsonc`.

- `public/cleaning/` : the cleaning landing page linked from the cleaning estimate confirmation text and email.
- `public/_redirects` : sends the site root to /cleaning for now.

The `preview` branch is for review. `main` is the live site; changes go to `main` only after Patrick approves them.

Live address: https://brothersguttersdallas.com/cleaning
