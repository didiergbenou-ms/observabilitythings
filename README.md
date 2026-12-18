# Observability Things

Personal observability blog built with Astro.

## What this repo includes

- Astro blog site
- Markdown-based posts
- Cloudflare deployment config (`cloudflare.config.ts`)

## Local development

```bash
npm install
npm run dev
```

Site runs at `http://localhost:4321`.

## Build for production

```bash
npm run build
npm run preview
```

## Deploy to Cloudflare Workers (recommended)

> Use `cf` commands, not `wrangler deploy`, to avoid legacy auto-config issues.

1. Authenticate once:

```bash
npx cf login
```

2. Build:

```bash
npm run cf:build
```

3. Deploy:

```bash
npm run cf:deploy
```

## Cloudflare Workers Builds settings

If deploying from Cloudflare dashboard CI/CD:

- **Build command:** `npm run build`
- **Deploy command:** `npx cf deploy ./dist`

This project is deployed as static assets from `dist/`.

## Required environment variable for canonical URLs

Set this in your Cloudflare environment:

```bash
SITE_URL=https://your-domain.example
```
