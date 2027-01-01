# Fix guide

## 1. Serve the right image size

Problem: one huge image sent to every device.

```liquid
{{ section.settings.image | img_url: 'master' | img_tag }}
```

Fix: responsive `srcset` so phones download a small file.

```liquid
{{
  section.settings.image
  | image_url: width: 2400
  | image_tag: widths: '600, 900, 1200, 1600, 2000, 2400', sizes: '100vw'
}}
```

## 2. Load the hero first, everything else later

The largest image above the fold decides Largest Contentful Paint (LCP).

```liquid
{{ hero_image | image_url: width: 2400 | image_tag: loading: 'eager', fetchpriority: 'high', sizes: '100vw' }}
```

Every image below the fold gets `loading: 'lazy'`.

## 3. Stop scripts blocking the page

Problem:

```liquid
<script src="{{ 'slider.js' | asset_url }}"></script>
```

Fix:

```liquid
<script src="{{ 'slider.js' | asset_url }}" defer></script>
```

Remove whole libraries where a few lines of CSS do the job (for example, replace a jQuery slider with CSS scroll-snap).

## 4. Reserve space for images

Give image containers an `aspect-ratio` so the page doesn't jump while loading. This lowers Cumulative Layout Shift (CLS).

```css
.card__media { aspect-ratio: 4 / 5; overflow: hidden; }
.card__media img { width: 100%; height: 100%; object-fit: cover; }
```

## 5. Fonts

Use the theme's font picker or `font_face` with `font_display: 'swap'`, and preload only the one font used above the fold.

```liquid
{{ settings.type_header_font | font_face: font_display: 'swap' }}
```

## 6. Audit apps

Uninstalled apps often leave script tags in `theme.liquid`. Search for old app snippets and remove them. Each third-party script adds blocking time.

## 7. Conversion fixes

- Sticky add-to-cart on mobile product pages (see the `kv-sticky-atc` section in the section pack).
- Show price, delivery estimate and returns policy near the Add to cart button.
- Keep the primary button high-contrast and at least 44px tall.
