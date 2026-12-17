# coda-uma — Portfolio

Live portfolio site: https://coda-uma.github.io/portfolio/
Services & pricing: https://coda-uma.github.io/portfolio/services.html
Sample starter site: https://coda-uma.github.io/portfolio/sample-site.html
Pricing link (redirects to `services.html`, has its own share card): https://coda-uma.github.io/portfolio/pricing.html

Static pages, no build step:

- `index.html` — work-first portfolio: hero, selected work (PlaySignal featured, Maple Street Cafe sample build), about, how I build, contact CTA. Pricing lives on its own page; weekend projects stay on GitHub.
- `services.html` — packages, process, FAQ and contact
- `sample-site.html` — demo one-page starter site for Maple Street Cafe
- `pricing.html` — share-card landing link that redirects to `services.html` (old `index.html#services` links also forward there)
- `assets/site.css` — shared stylesheet for `index.html` and `services.html`
- `assets/fonts/` — self-hosted Space Grotesk, Manrope and JetBrains Mono (SIL Open Font License)
- `assets/work-playsignal.jpg`, `assets/work-maple.jpg` — live screenshots used in the work cards
- `assets/avatar.jpg` — CD monogram used as the brand mark and about card image
- `assets/carousel-1..3.jpg` — PlaySignal carousel slide previews
- `assets/og-portfolio-v3.png` — portfolio share card (source: `linkedin-thumbnail/portfolio-v3.html`)
- `assets/og-pricing-v2.png`, `assets/og-maple-cafe-v2.png`, `assets/playsignal-card.png`, `assets/og-portfolio-v2.png` — other share cards and previews

## Updating
1. Edit `index.html`, `services.html` or `sample-site.html`; shared styles live in `assets/site.css`.
2. Contact email: codaanduma@gmail.com (in the CTA and header button).
3. Commit and push to `main` — GitHub Pages redeploys automatically.
