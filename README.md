# Weller Trichology

One-page site for Weller Trichology: a custom-coded page with a Shopify storefront behind it.

## What is here

- `index.html`: the whole page (markup, styles and script in one file).
- `assets/`: logos, product photos, the portrait and fallback images.

The hair on the page is drawn live in the browser. Nothing needs building: open `index.html`, or serve the folder with any static host.

## Connecting the store

Near the top of the script in `index.html` there is a block called `SHOPIFY SETTINGS`.

- Set `domain` in `WT_STORE` to the store's `myshopify.com` address (leave it empty if the page runs inside the Shopify theme).
- Give each product in `WT_PRODUCTS` its Shopify `variantId`. With those in place, "Check out" sends the bag to Shopify checkout.

Prices are not shown on the page. They appear at Shopify checkout.

## Still placeholder

- Clinic address, telephone and email in the closing section.
- The four steps in the Approach section.
