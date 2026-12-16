# coda-uma — Portfolio

Live portfolio site: https://coda-uma.github.io/portfolio/
Sample starter site: https://coda-uma.github.io/portfolio/sample-site.html
Pricing link (redirects to #services, has its own share card): https://coda-uma.github.io/portfolio/pricing.html

Single static pages, no build step:

- `index.html` — portfolio, services + pricing, process, FAQ, contact
- `sample-site.html` — demo one-page starter site for Maple Street Cafe, used as a client-facing sample
- `pricing.html` — share-card landing link that redirects to `index.html#services`
- `assets/` — share cards (`og-portfolio-v2.png`, `og-maple-cafe-v2.png`, `og-pricing-v2.png`), PlaySignal share image and carousel slide previews

Social thumbnails are rendered from the HTML sources in the `linkedin-thumbnail` project and copied into `assets/` as `og-*.png`.

## Updating
1. Edit `index.html`, `sample-site.html` or `pricing.html`.
2. Contact email: codaanduma@gmail.com (in `#contact`).
3. Commit and push to `main` — GitHub Pages redeploys automatically.
