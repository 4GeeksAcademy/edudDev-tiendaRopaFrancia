# Maison Élodie Online Store

A static, five-page online store for the fictional brand **Maison Élodie**, built with hand-authored HTML and Tailwind CSS. This project fulfills the 4Geeks Academy collaborative assignment: linked pages, shared layout, responsive mobile-first design, Schema.org structured data, and GitHub Pages deployment readiness.

## Quick start

1. Clone the repository and open the project folder.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Build the CSS:
   ```bash
   npm run build
   ```
4. Open `index.html` in a browser, or serve the folder locally:
   ```bash
   npx serve .
   ```

## Technology stack

| Layer | Choice |
|-------|--------|
| Markup | Semantic HTML5 (`header`, `nav`, `main`, `section`, `article`, `footer`) |
| Styling | Tailwind CSS v3.4.4 via CLI with custom brand tokens |
| Fonts | Google Fonts: Playfair Display (headings) + Inter (body) |
| Images | Local SVG wordmark plus optimized local WebP stock fashion photography |
| Interactivity | CSS-only (`details` account menu, `peer-checked` checkout steps) |
| Build | `npm run build` generates `output.css` |

## Brand tokens

| Token | Value | Usage |
|-------|-------|-------|
| Burgundy | `#8B2F3C` | Primary buttons, accents, prices |
| Gold | `#C8A96A` | Highlights, CTAs, shipping label |
| Charcoal | `#1F2933` | Text, footer background |
| Ivory | `#F7F1E8` | Page background, contrast text |

## Pages

| Page | File | Purpose |
|------|------|---------|
| Home | `index.html` | Hero banner, New Arrivals, Best Sellers |
| Catalog | `catalog.html` | Category/size filter bar, 20-product responsive grid |
| Product Detail | `product.html` | Two-column layout, size selector, Add to Cart, Product JSON-LD |
| Cart | `cart.html` | Sample cart items, order summary, link to checkout |
| Checkout | `checkout.html` | CSS-only 3-step flow: Personal Details → Shipping Address → Card Payment |

## 4Geeks assignment checklist

- [x] Five linked HTML pages (Home, Catalog, Product, Cart, Checkout)
- [x] Shared navbar and footer present and consistent on every page
- [x] Responsive mobile-first layout (single → 2-3 → 4 columns)
- [x] No JavaScript frameworks; only HTML + Tailwind CSS
- [x] Semantic HTML and unique `<title>` / `<meta name="description">` on every page
- [x] Schema.org JSON-LD: Organization on all pages; Product on product page; BreadcrumbList on catalog, product, cart, and checkout
- [ ] Deployed to GitHub Pages with public URL *(pending user authorization)*
- [ ] PageSpeed Insights score ≥ 80 on home page *(pending deployment)*
- [ ] Minimum 5 feature branches merged via PRs to `main` *(pending PR creation/merge)*
- [ ] Conventional commits across the history *(pending final merge)*

## Git / PR workflow checklist

- [x] Feature branches created:
  - `feature/project-scaffold`
  - `feature/home-page`
  - `feature/catalog-product`
  - `feature/cart-checkout`
  - `feature/docs-polish`
- [ ] Pull requests opened for each feature branch *(pending authorization)*
- [ ] PRs merged to `main` with conventional commit messages *(pending authorization)*

Planned commit types used across branches: `feat`, `style`, `docs`, `chore`.

## Local verification performed

- `npm run build` completes successfully and regenerates `output.css`.
- All five pages pass a static cross-page link audit: every page links to Home, Catalog, Cart, and Checkout via the navbar; every footer links back to Home; all local assets resolve.
- Product card images use optimized local WebP stock fashion photos under `assets/images/products/`, `w-full` / `max-w-full`, `loading="lazy"`, and descriptive `alt` text.
- The shared navbar now includes a responsive search field and an account menu on every page; the shared footer now includes the assignment-required Categories, Legal, and Contact groups.
- Body text renders at the browser default 16 px; no framework dependencies are present in `package.json`.
- Responsive behavior at 375 px, 768 px, and 1440 px has been statically validated through mobile-first Tailwind classes; a browser-render pass is recommended before final submission.

## PageSpeed evidence placeholder

> **Status:** Deployment not yet authorized; no public URL exists.

Once the site is deployed to GitHub Pages, run PageSpeed Insights on the home page and replace the placeholder below with a screenshot or report link showing a score of **80 or higher**.

```markdown
![PageSpeed Insights score ≥ 80](docs/pagespeed-home.png)
**URL:** {deployment URL}/
**Date:** YYYY-MM-DD
**Score:** XX/100
```

### How to capture evidence

1. Push `main` to GitHub and enable GitHub Pages in repository settings.
2. Wait for the deployment to propagate.
3. Visit [Google PageSpeed Insights](https://pagespeed.web.dev/).
4. Enter the deployed home-page URL and run the Mobile analysis.
5. Screenshot the score card and save it to `docs/pagespeed-home.png`.
6. Update this section with the screenshot and score.

## Deployment note

GitHub Pages deployment is pending and must be enabled by the repository owner after the final branch is merged. Because opening a public deployment, creating pull requests, and pushing to remote require explicit authorization, those steps are intentionally left pending. No commit, push, PR, or screenshot was created during this apply batch.

The Schema.org JSON-LD blocks use deployment-neutral root-relative paths (for example, `"url": "/"` and `"logo": "/assets/images/logo.svg"`) to avoid claiming a public deployment before one exists. After the site is deployed to GitHub Pages, validate the structured data against the real public URL and replace root-relative JSON-LD URLs with the absolute deployment URL before final submission.

## Asset and license notes

This student project code is intended for educational use. Product images are local optimized stock fashion photos used for the prototype; keep their source/license notes with the project if replacing or redistributing them. Add a formal `LICENSE` file only after the repository owner chooses the final code and asset licensing terms.
