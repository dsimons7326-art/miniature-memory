# Saber Procurement website

Everything in `public/` is the website. `public/index.html` is the home page: all the text is there, in the same order as on the screen.
`public/style.css` holds the colors, sizes, and layout, and `public/img/` holds the photos and logo.
The UEI, CAGE, and NAICS codes are under "Company Data" in the Capabilities section.

## Making a change

1. Create a branch and edit files in `public/`.
2. Open a pull request into `main`. Cloudflare builds a preview of the branch and links it on the pull request.
3. Merge it. Cloudflare then updates https://saberprocurement.com automatically.

Do not push straight to `main`, because every push to `main` updates the live site.

This repository is public, so never commit passwords, API keys, or private business information.

## Hosting

Cloudflare Workers Builds runs `npx wrangler deploy` on every push to `main`.
The settings are in `wrangler.jsonc`. Keep `name` as it is, because it must match
the Worker name in Cloudflare.

The same build is also at https://saberprocurement.loosendz2736.workers.dev, which `public/_headers`
keeps out of search results.
