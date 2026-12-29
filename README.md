# Saber Procurement website

Everything in `public/` is the website. `public/index.html` is the home page.

## Making a change

1. Create a branch and edit files in `public/`.
2. Open a pull request into `main`.
3. Merge it. Cloudflare then deploys `main` automatically.

This repository is public, so never commit passwords, API keys, or private business information.

## Hosting

Cloudflare Workers Builds runs `npx wrangler deploy` on every push to `main`.
The settings are in `wrangler.jsonc`. Keep `name` as it is, because it must match
the Worker name in Cloudflare.
