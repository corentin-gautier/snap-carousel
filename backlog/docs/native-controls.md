---
id: doc-4
title: "Native and JS controls"
type: specification
---

## The choice

On every `init` (so per breakpoint), `SnapCarousel#chooseFeatures` runs before any feature and decides, for `controls` and `nav`:

| Version | Drawn by | Code loaded |
| --- | --- | --- |
| Native | Browser, `::scroll-button()` and `::scroll-marker` | None |
| JS | Feature in `src/features/` | Dynamic `import()`, then `use()` |

Native is used only when all hold:

- `CSS.supports('scroll-marker-group: after')` (Chrome and Edge 135+).
- Nothing slotted in the feature's custom slots (`prev-buttons`, `next-buttons`, `before-prev`, `after-next`, `prev-icon`, `next-icon`, `pagination`).
- Controls only: no `loop` (native buttons stop at the ends) and `perPage >= floor(displayed)` (native buttons move by a whole view).

The pager is always JS.

## Signalling

- Native: custom states `native-controls` / `native-nav` on the host, matched in `style.css` with `:state()`.
- The option is then set to `false` in `settings.current`, so an already loaded JS feature stays hidden.

## Maintenance rule

Any change to the look, content, order or labels of buttons and dots is made twice and must stay equivalent:

- JS: feature file + `template.html` + `host.css`.
- Native: rules in `style.css`.

Test both in a Chromium browser and in Firefox or Safari.

## Known differences for users

- Native dots are links, not buttons (need `box-sizing` and `text-decoration` to match).
- `::scroll-marker-group` has size containment: its height must be set (default `1.25rem`).
- Unstyled native dots are page numbers in plain text; unstyled JS dots are default buttons.
- A rule mixing `::part()` and native selectors is dropped by browsers that don't know one of them: keep separate rules. `src/main.scss` shows the mixin pattern.
