# tagcto.com

One-page "domain for sale" landing page. Pure static HTML, no build step.

## Deployment

Hosted via GitHub Pages from this repo (`main` branch, root). `CNAME` file points the custom domain at Pages.

**DNS still needed at the registrar/DNS host for tagcto.com** — point the apex domain at GitHub Pages:

- `A` records for `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
- Optional `CNAME` for `www` → `tenacityit.github.io`

Until that DNS is updated, the page is live at `https://tenacityit.github.io/tagcto/`.

## Form

Formspree endpoint `xyegjbea` (project "TAGCTO.COM for sale", form "Domain Offer"), sends to pablo@tenacity.it.
