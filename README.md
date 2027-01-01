# Shopify speed and conversion case study

A before-and-after study on a Shopify demo store, showing the fixes small stores usually need and how much they help.

This folder has two parts:

1. **`FIX-GUIDE.md`** — the fixes, with Liquid code.
2. **`CASE-STUDY.md`** — the write-up. Its numbers come only from real Lighthouse runs, and are added as the runs are done.

## How to run the study

1. A Shopify development store runs the free Dawn theme with sample products and large, unoptimised images (3000px+ JPGs).
2. The "slow" setup from the guide is added: a big hero image without `srcset`, a render-blocking script, and images without lazy loading. This theme is **Before**.
3. A copy of the theme, **After**, gets every fix in `FIX-GUIDE.md`.
4. Both are tested with Lighthouse in Chrome DevTools (mobile), three runs each, keeping the middle result.
5. The numbers and screenshots go into `CASE-STUDY.md`.
