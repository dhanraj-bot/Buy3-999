# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A **Shopify Online Store 2.0 theme** — a customized build of the FoxEcom **"Sleek"** theme (v1.9.0, see `config/settings_schema.json` → `theme_info`). It is the storefront for an India-based store ("buy3@999"), so prices/currency default to **INR (₹)** and several India-specific apps are wired in (see Integrations below).

This is **not** a Node/JS application — there is no build step, no `package.json`, no test runner, and no git repo here. It is plain Liquid + vendored CSS/JS that Shopify serves directly. Standard Shopify directory layout applies: `layout/`, `templates/`, `sections/`, `snippets/`, `assets/`, `config/`, `locales/`.

## Working with the theme (commands)

There is no local build/lint/test tooling committed. Develop against a Shopify store with the Shopify CLI:

```bash
shopify theme dev          # live local preview with hot reload against the connected store
shopify theme check        # Liquid/theme linter (Theme Check) — run before pushing
shopify theme push         # upload to a (dev/unpublished) theme — NEVER push straight to live without confirmation
shopify theme pull         # pull theme settings/templates edited in the admin back down
shopify theme push --only sections/main-product.liquid   # push a single file
shopify theme push --theme <THEME_ID>                    # target a specific theme by id
```

There is no committed `shopify.theme.toml` or `.shopifyignore`, so the store/theme must be selected at login (`shopify theme dev` will prompt) or passed via flags.

## Critical gotcha: minified vs. source assets

`layout/theme.liquid` loads **minified** bundles for the core JS/CSS, but **unminified** files for the custom layer:

- Loaded minified: `vendor.min.js`, `theme.min.js`, `vendor.css`, `theme.css` (and `header.min.js` where referenced)
- Loaded as-is: `custom.js`, `basic.js`, `custom.css`, `basic.css`, section-specific `section-*.css` / `component-*.css`

**Consequence:** editing `assets/theme.js` or `assets/header.js` has *no effect on the storefront* — the page runs `theme.min.js` / `header.min.js`. You must edit the `.min.js` (or regenerate it from source) for core changes to take. Prefer putting bespoke logic in **`custom.js`** / **`basic.js`**, which are loaded directly and safe to edit. Confirm which file a page actually loads before editing.

## JavaScript architecture

Vanilla JS, **no framework**. Two patterns dominate:

1. **Web Components everywhere.** ~60+ custom elements are registered via `customElements.define(...)` across `assets/` (e.g. `product-form`, `cart-drawer`, `cart-items`, `predictive-search`, `facet-form`, `quantity-input`, `menu-drawer`, `slideshow-component`). To find the behavior behind a markup tag like `<product-form>`, grep `assets/*.js` for `customElements.define('product-form'`. Section-specific behavior usually lives in a matching `assets/<feature>.js` and is included via the section's own `{{ '...js' | asset_url }}` script tag, not globally.

2. **Global `FoxTheme` namespace + pub/sub.** `assets/theme.js` defines `window.FoxTheme` with `FoxTheme.config`, `FoxTheme.a11y` (focus trap helpers), `FoxTheme.DOMready`, and `FoxTheme.pubsub`. Cross-component communication goes through `FoxTheme.pubsub.subscribe/publish` with named events in `FoxTheme.pubsub.PUB_SUB_EVENTS`:
   `cartUpdate`, `quantityUpdate`, `quantityRules`, `quantityBoundries`, `variantChange`, `cartError`, `facetUpdate`, `optionValueSelectionChange`.
   When you mutate the cart, publish `cartUpdate` so the drawer/count/free-shipping-goal components stay in sync; when you add cart-reading code, prefer subscribing over polling.

`assets/cart-api.js` is referenced by name in custom code as `window.CartDataManager` (a cached `/cart.js` accessor) but the committed file is **empty** — treat `CartDataManager` as optional and always keep the `fetch('/cart.js')` fallback that `custom.js` uses.

## Liquid / template structure

- **OS 2.0 JSON templates** (`templates/*.json`) compose a page from sections. They are **auto-generated / editor-owned** — each carries a header warning that the Shopify admin theme editor may overwrite them. Change layout and section settings through the theme editor when possible; hand-edits here can be clobbered on the next admin save or `theme pull`.
- A few templates are still classic Liquid: `templates/gift_card.liquid`, `templates/page.wallet-faq.liquid`, `templates/robots.txt.liquid`.
- **Alternate templates** drive merchandising variants — e.g. `collection.banner-top` / `collection.banner-right` / `collection.banner-as-background`, and `product.1-column` / `product.2-columns` / `product.grid-mix` / `product.thumbnail-carousel` / `product.tracksuit`. These map to the same `main-*` section with different settings.
- **Sections vs snippets:** `sections/main-*.liquid` are the page bodies (`main-product`, `main-cart`, `main-collection-product-grid`, etc.); `header-group.json` / `footer-group.json` / `overlay-group.json` define grouped sections. ~180 reusable `snippets/` hold the partials.
- **Asset loading is per-section:** sections inline their own `section-<name>.css` / `component-<name>.css` and feature JS, so deleting/renaming an asset means editing the referencing section, not just the layout.

## Integrations baked into the theme

These are wired directly into Liquid (mostly via `layout/theme.liquid` and dedicated snippets), so changes to checkout/PDP behavior may originate here rather than in theme logic:

- **GoKwik** — one-click checkout & buy-now. Snippets: `gokwik.liquid`, `gokwik-buy-now.liquid`, `gokwik-checkout.liquid`, `gokwik-offer-widget.liquid` (rendered from `theme.liquid` head). This replaces parts of the native Shopify checkout/cart flow.
- **ClickPost EDD** — estimated delivery date on PDP/cart. `assets/clickpost-edd.js`, snippets `clickpost-EDD.liquid` / `clickpost-EDD-mobile.liquid`; cutoff time comes from `settings.edd_cut_off_time` (default `16:00`, exposed as `window.CLICKPOST_EDD_CUTOFF`).
- **Nector** loyalty + **Wallet** — pages `page.nector-membership.json`, `page.wallet.json`, `page.wallet-faq.liquid`.
- **WhatMore** shoppable videos — `page.whatmore-videos.json`.
- **Notify-me / back-in-stock** — `notify-me-button.liquid`, `notify-me-button-custom-event.liquid`, `assets/notify-me-button.js`.
- **Analytics** — Google Analytics (gtag `G-47TJZPYRHP`) and New Relic browser agent (`nr-loader-spa`) are injected in `theme.liquid`.

## Localization & RTL

- `locales/` holds 50+ storefront translations; `en.default.json` is the active default and `*.schema.json` files translate the theme-editor settings UI. Add user-facing strings as translation keys (`'group.key' | t`) rather than hardcoding.
- RTL is supported: `theme.liquid` computes `enable_rtl` from `settings.enable_rtl` + a comma-list `settings.language_support_rtl` of ISO codes, sets `dir="rtl"`, and conditionally loads `assets/rtl.css`.

## Conventions to follow

- Match the FoxEcom/Sleek style already in a file: `FoxTheme.*` helpers, pub/sub for cross-component state, Web Components for interactive UI, BEM-ish CSS classes, and Liquid `{%- liquid -%}` blocks for logic.
- Money/quantities assume **INR**; don't hardcode `$` or USD formatting — use Shopify money filters / the existing currency helpers in `custom.js`.
- When adding a section asset, register its CSS/JS in the section file itself (the per-section loading pattern), not globally in `theme.liquid`, unless it must run site-wide.
