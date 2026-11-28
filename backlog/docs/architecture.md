---
id: doc-3
title: "Architecture"
type: specification
---

## Files

| File | Role |
| --- | --- |
| `src/base-carousel.js` | `BaseCarousel`: config, breakpoints, pages, scroll tracking, autoplay, sync, ARIA. No side effects. |
| `src/snap-carousel.js` | Main entry: `SnapCarousel`, registers `<snap-carousel>`, picks native or JS controls |
| `src/features/controls.js`, `nav.js`, `pager.js` | UI features, loaded on demand |
| `src/template.html` | Shadow DOM markup |
| `src/host.css` | Shadow root styles: host grid, slotted scroller, parts placement |
| `src/style.css` | Document styles: slides and native pseudo-elements |
| `src/types/**/*.d.ts` | Hand-maintained types, copied to `dist/types/` |
| `src/index.html`, `src/main.scss` | Demo page, see [Demo site](/documentation/6/demo-site) |

## Public entries

| Import | Content |
| --- | --- |
| `snap-carousel.js` | Registers `<snap-carousel>`, features lazy-loaded |
| `snap-carousel.js/base` | `createCarousel(...mixins)`, registers nothing |
| `snap-carousel.js/features/*` | `controls`, `nav`, `pager` |

Each maps to an entry in `vite.config.js` (library mode) and to `exports` in `package.json`.

## Core and features

- A feature is a function `carousel => void` that calls `carousel.registerHook(type, callback)`.
- It uses only the public surface: `settings`, `state`, `elements`, `states`, `getSlotElements()`, `goTo()`, `isLtr()`.
- Each feature file exports the plugin (`nav`) for `carousel.use()` and a mixin (`NavFeature`) for `createCarousel()`.
- `use()` on a ready carousel runs the feature's `init` at once: this is what makes lazy loading work.

Hooks, in order:

1. `setup`: attributes (re)read, before the breakpoint is resolved.
2. `init`: pages recomputed (first connection, breakpoint change, scroller children change). Features rebuild their DOM here, so it must be idempotent.
3. `updateState`: current page changed.

## Configuration flow

- `defaultConfig` is the single list of options. `observedAttributes` derives from it: kebab-case, `data-` variants, and a JSON `options` attribute replacing individual ones.
- Values go through `JSON.parse` with a string fallback; an empty attribute means `true`.
- `settings` layers: `default` → `origin` (+ attributes) → `current` (+ widest matching `responsive` entry, via `matchMedia`). Always read `settings.current`.
- Sizes reach CSS as host custom properties: `--sc-perpage`, `--sc-gap`, `--sc-padding`, `--sc-behavior`, `--sc-prev-label`, `--sc-next-label`. The `--sc-` prefix keeps page variables from leaking in.
- New option: add it to `defaultConfig`, `CarouselOptions` in `src/types/base-carousel.d.ts`, and the README table.

## Scroll and state

- Position comes from `getBoundingClientRect()` relative to the scroller and its scroll-padding, never from the sign of `scrollLeft`. RTL and vertical need no special case.
- `goTo()` updates index and UI first, then blocks UI updates during the smooth scroll so crossed pages don't flicker; `scrollend` releases it.
- `scrollend` is polyfilled (`scrollyfills`, dynamic import) only where missing: the one chunk in `dist/chunks/`.
- Events: `scrollstart`, `scrollupdate`, `scrollend`, with the state as `detail`.
- Accessibility: host exposed as a `region` with "carousel" role description through `ElementInternals`; only the active dot is tabbable, arrow keys move between dots.

## Two stylesheets

- `host.css` is adopted into each shadow root.
- `style.css` is adopted once into the document, because shadow CSS can't reach the slides or native pseudo-elements. It selects through light-DOM markers the JS sets: `snpc-s` on the scroller, `data-index` on slides, anchor and page markers. Native rules sit in `:where()` so page styles win.
- CSS is imported with `?inline`, the template with `?raw` (whitespace stripped by a plugin in `vite.config.js`).
