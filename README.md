# Myrtlewick: Website

A one-page site for Myrtlewick, which provides Solo and self-directed 401(k) plan support from an
office in Charlotte, North Carolina. It's static with no dependencies, built with Node and hosted on
**Cloudflare** (Workers static assets via `wrangler.jsonc`, or Pages).

## Quick start

```bash
node build.mjs          # builds ./dist; checks internal links; lists missing info
STRICT=1 node build.mjs # pre-launch check (fails while placeholders remain)
```

## Deploy to Cloudflare

**Workers (current setup):** Workers & Pages → Create → Import a repository → this repo.
Build command `npm run build`, deploy command `npx wrangler deploy`. `wrangler.jsonc` serves `./dist`.
Every push to the branch redeploys automatically.

**Pages (alternative):** Build command `node build.mjs`, output directory `dist`.

Security headers and redirects live in `src/static/_headers` and `src/static/_redirects`, which
are copied into `dist/` and applied by Cloudflare. After the first deploy, set `site.url` in
`site.config.mjs` to the live address (or custom domain) so canonicals, the sitemap and the form's
thank-you redirect are correct.

## Contact form (n8n)

The meeting form posts to an **n8n Webhook**, and the n8n workflow routes each submission
(email, sheet, CRM) and redirects the visitor to `/thank-you/`. Put the webhook's production URL
in `form.webhookUrl` in `site.config.mjs`. Until then the form shows a "not connected yet" notice
and won't send. Setup steps: `docs/N8N-FORM-SETUP.md`.

## Office

**[street address — to be provided], Charlotte, NC** (storefront office). Phone: **(980) 385-4370**.

## Structure

The homepage (`/`) holds every section, each reachable from the menu and the sticky section bar:
Services · How it works · Who does what · 401(k) basics · FAQ · About · Visit & contact (meeting form).
`/privacy-policy/`, `/terms/` and `/disclosures/` are separate pages under North Carolina law,
plus `/thank-you/` and `404.html`.

## Design

- **Palette:** plum-black `#271C29`, myrtle rose `#B83E6E` (buttons, white text), myrtle pink `#E46A9A`, blush `#F6B4CC`, leaf green `#5E7F50`, linen `#FBF8F7`
- **Type:** Gelasio (display) and Figtree (text), both self-hosted
- **Logo:** a rounded diamond badge with a crepe-myrtle bloom cluster on its branching stem (`src/brand.mjs`)
- **Hero:** slow-zoom photo of the uptown Charlotte skyline at dusk

See `docs/` for the launch checklist, media sources, Search Console and Google Business Profile steps.
