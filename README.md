# E1DAL → DevWave Redirect

A static brand-transition page that gracefully redirects visitors from the old E1DAL domain to [DevWave.sa](https://devwave.sa).

## What it does

- Displays a bilingual (Arabic / English) brand announcement
- Auto-detects the visitor's browser language and shows the appropriate language
- Counts down 10 seconds, then automatically redirects to `https://devwave.sa`
- Provides an immediate CTA button for users who don't want to wait

## Stack

Pure HTML / CSS / JS — no frameworks, no build step.

## Deployment

Hosted on Cloudflare Pages, serving the `public/` directory as static files.

```bash
wrangler pages deploy public --project-name=e1dal-redirect
```
