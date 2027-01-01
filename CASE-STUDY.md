# Case study: making a slow Shopify store fast

**Store:** Kumbhvale Candle Co. (a demo store with a made-up brand)
**Theme:** Dawn, with common slow-store problems added on purpose
**My role:** performance audit and theme fixes
**Status:** in progress. Measurements are being added.

## The problem

The home page sent full-size product photos to phones, loaded a slider script before anything else, and shifted around while images loaded. On mobile it felt slow, and the Add to cart button disappeared as soon as you scrolled.

## What I changed

1. Responsive images with `srcset`, so phones get files sized for their screen.
2. Hero image loads first; everything below the fold loads lazily.
3. Deferred the slider script, then replaced it with CSS scroll-snap.
4. Reserved image space with `aspect-ratio` to stop layout jumps.
5. Font display set to swap.
6. Added a sticky add-to-cart bar on product pages.

## Results (mobile, Lighthouse)

Measured on the demo store with Lighthouse, mobile, middle of three runs.

| Metric | Before | After |
|---|---|---|
| Performance score | | |
| Largest Contentful Paint | | |
| Total Blocking Time | | |
| Cumulative Layout Shift | | |
| Home page weight | | |

_Add before and after screenshots here._

## What this means for a store owner

A faster mobile page keeps more visitors on the site long enough to buy. These fixes need no new apps and no monthly fees.
