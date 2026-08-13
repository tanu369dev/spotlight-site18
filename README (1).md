# Spotlight — Agency Website

A single-file, dependency-free static site (`index.html`) for the Spotlight media marketing agency. Dark theatrical theme with a cursor-tracked "spotlight beam" as the signature interaction, mobile-responsive down to small phones, and SEO/schema markup baked in.

## Deploy to Vercel

**Option A — Vercel CLI (fastest)**
```
npm i -g vercel
cd spotlight-agency
vercel
```
Follow the prompts (link/create a project). Running `vercel --prod` promotes it to your production URL.

**Option B — Drag and drop**
1. Go to vercel.com → **Add New… → Project**
2. Choose "Deploy" and drag the whole `spotlight-agency` folder in
3. No build command / output directory needed — it's static HTML

**Option C — Git**
1. Push this folder to a GitHub repo
2. Import the repo in Vercel — framework preset: **Other**, no build step required

## What's inside
- `index.html` — entire site (HTML + CSS + JS in one file, no build step)
- `vercel.json` — minimal static hosting config (clean URLs)

## To customize before launch
1. **Logo** — currently a text wordmark (`SPOTLIGHT` + neon dot) in the `.logo` class. Replace with your image logo by swapping the `<a class="logo">` markup for an `<img>` tag once you have the file.
2. **Contact details** — update the `mailto:` and `tel:` links in the CTA and footer.
3. **Testimonials** — the two client quotes are placeholders; swap in real ones before launch.
4. **Social links** — the footer Instagram/LinkedIn/TikTok links are `#` placeholders.
5. **Colors** — all colors are CSS variables at the top of the `<style>` block (`--void`, `--spot`, `--pop`, etc.) — change once, updates everywhere.

## Notes
- No external JS frameworks or build tooling — just static HTML/CSS/vanilla JS, so it deploys instantly on Vercel with zero configuration.
- Respects `prefers-reduced-motion`, has visible keyboard focus states, and the mobile menu traps scroll while open.
- Google Fonts (Anton, Space Grotesk, JetBrains Mono) load from a CDN — no local font files needed.
