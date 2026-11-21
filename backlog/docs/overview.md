---
id: doc-2
title: "Overview"
type: readme
---

## What it is

- A `<snap-carousel>` custom element: slides scroll with native CSS scroll snap; the element adds buttons, dots, pager, autoplay, loop and sync.
- Plain JavaScript (ES2022, private fields), no dependencies, hand-written `.d.ts` types.
- Published on npm as `snap-carousel.js` (current version in `package.json`), MIT.

## For whom

- Sites where carousels are set up through a CMS UI: every option is an HTML attribute, no CSS or JS needed to configure one.
- Developers who want a small carousel: ~4.6 kB gzipped core, features downloaded only when a carousel uses them.

## Features

| Feature | Attribute | Notes |
| --- | --- | --- |
| Prev/next buttons | `controls` | Native in Chrome/Edge 135+ when possible, JS otherwise |
| Dots | `nav` | Same native/JS choice |
| Pager ("1 / 6") | `pager` | Always JS |
| Loop | `loop` | CSS-based, no cloned slides; forces JS buttons |
| Autoplay | `autoplay="ms"` | Pauses on hover, focus and off screen |
| Responsive settings | `responsive` (JSON) | Widest matching breakpoint wins |
| Sync | `sync="selector"` | Drives other carousels |
| Vertical | `vertical` | Same code path as horizontal |

Full option table: README, "Configuration Options".

## Constraints

- **Bytes matter.** A carousel never downloads code for a feature it doesn't use. Check `npm run size` after any change in `src/`.
- **Attributes only for configuration.** CSS is for visual styling only.
- **No visual styles shipped** for buttons and dots, only layout. Users style them with `::part()` (JS) and native pseudo-elements.
- Browsers: latest Chrome, Firefox, Safari, Edge. Needs custom elements, constructable stylesheets, `ElementInternals`, media query range syntax.

## 2.x vs 1.x

2.0 dropped the UMD build and preset classes, moved features to their own entries and made default buttons native in Chromium. Breaking changes: README, "Migrating from 1.x".
