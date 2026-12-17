# thomasbsellsnwa.com

Website for **Thomas Burkholder, REALTOR® · Gibson Real Estate**, serving buyers, sellers and people relocating to Northwest Arkansas (Benton and Washington counties).

Arkansas license # SA00096415 · Gibson Real Estate, 106 Parkwood St, Suite A, Lowell, AR 72745 · Equal Housing Opportunity

## What's here

A static site (plain HTML, CSS and a little JavaScript) with no build step.

| Path | What it is |
|---|---|
| `index.html` | Home page |
| `about.html` | About Thomas |
| `buying-a-home.html`, `selling-a-home.html`, `home-value.html`, `relocating-to-northwest-arkansas.html` | Service pages |
| `bentonville.html` … `farmington.html` | 11 town guides |
| `privacy.html`, `terms.html` | Privacy policy, terms, disclaimers and accessibility statement |
| `_headers`, `_redirects` | Netlify security headers and redirects from the old site's URLs |
| `sitemap.xml`, `robots.txt`, `llms.txt`, `.well-known/security.txt` | Search engine, AI crawler and security files |
| `fonts/` | Self-hosted Inter and Archivo Black (with their licenses) |

The contact form posts to Formspree.

## Deploying on Netlify

1. In Netlify, choose **Add new site → Import an existing project → GitHub** and pick this repo.
2. Leave the build command empty and set the publish directory to `/` (the repo root).
3. Add the custom domain `www.thomasbsellsnwa.com`, then update DNS at Squarespace Domains.

Every push to the main branch then redeploys the site automatically.

## Copyright

© 2026 Thomas Burkholder. All rights reserved.

This repository is public so it can be viewed and deployed. The text, photos and branding are **not** open source and may not be copied or reused without permission. Photos of Thomas Burkholder are used with the photographer's permission. The fonts are included under their own licenses (SIL Open Font License); see `fonts/`.
