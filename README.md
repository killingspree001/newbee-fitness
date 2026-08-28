# Newbee Fitness

A custom Shopify theme for a beginner fitness and supplements store. Written from scratch in Liquid, CSS and vanilla JavaScript. No page builder, no purchased template, no framework.

**Live store:** https://newbee-fitness.myshopify.com (password protected while it sits on a development plan)

## What it is

A full storefront, not a landing page. Homepage, product page, collection page, cart, search, content pages and 404 are all built and working end to end, from browsing a product through to Shopify checkout.

The look is a supplement retailer: light grey ground, purple accent, dark plum panels, bold condensed uppercase headings, white product cards with strikethrough pricing and star ratings.

## Built with

- Liquid, Shopify's templating language
- Plain CSS with custom properties for the whole design system, no Tailwind or Bootstrap
- Vanilla JavaScript, no jQuery and no build step
- Archivo, self hosted as a variable font so there is no third party request blocking first paint
- Shopify section groups and JSON templates, so the client can rearrange the homepage without touching code

## Sections

Every one is editable in the Shopify theme editor with its own schema.

| Section | What it does |
| --- | --- |
| `hero` | Headline, athlete image and a featured product panel with carousel arrows |
| `categories` | Dark panel with a horizontal category chip scroller |
| `featured-collection` | Product grid or rail with tab links, reused four times across the site |
| `promo-band` | Bundle offer panel with was and now pricing |
| `why-us` | Split image and icon list |
| `mosaic` | Photo grid wrapped around a customer count card |
| `testimonials` | Review cards with star ratings |
| `main-product` | Variant chips, quantity, add to cart, subscription options, accordions |
| `main-collection` | Paginated product grid |
| `main-cart` | Line items, quantity updates, order note, totals |

## Notes worth calling out

**Subscription ready.** The product form reads `product.selling_plan_groups` and renders purchase options when a subscriptions app is installed. It renders nothing when there is none, so it degrades cleanly.

**No JavaScript needed to buy.** Variant selection uses radio inputs styled as chips, so the product form works with JavaScript disabled. JavaScript is used only for the mobile menu.

**Accessibility.** Semantic landmarks, a skip link, visible focus rings, `prefers-reduced-motion` honoured, real labels on every input, and the mobile menu built on a native `<dialog>`.

**Performance.** Fonts self hosted and preloaded, images lazy loaded below the fold with explicit dimensions to avoid layout shift, and the whole asset directory is around 1.2 MB including all photography.

**Translated.** All interface copy goes through locale files rather than being hardcoded, so the theme can be translated without editing templates.

## Running it locally

```bash
git clone https://github.com/killingspree001/newbee-fitness
cd newbee-fitness

# hot reloading local server against the real store data
shopify theme dev -e dev

# deploy to the published theme
shopify theme push -e live
```

The store and theme IDs live in `shopify.theme.toml`, so neither command needs any flags.

## Photography

Stock photography from Shopify Burst, which is free for commercial use with no attribution required. Product copy, prices and reviews are written placeholder content for demonstration.
