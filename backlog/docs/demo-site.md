---
id: doc-6
title: "Demo site"
type: guide
---

The demo and documentation page, published at https://corentingautier.dev/snap-carousel/. Source: `src/index.html` and `src/main.scss`; `npm run build` writes it to `docs/` (never edit `docs/` by hand).

## Styling

- It uses the shared design system of corentingautier.dev: `https://corentingautier.dev/design-system/ds.css` is linked before `main.scss`, and `lines.js` draws the two section rules. Tokens, reset, grid, header, type, chips, rows, lists, prose and footer come from there. Dark only.
- `main.scss` keeps only this site's pieces: hero and Ko-fi block, `.example` blocks, highlight.js colours (no theme stylesheet is loaded), the carousel buttons and dots (`::part()` and native versions, through mixins) and the demo cards.
- Layout: each section is a `.section.grid` opened by a `.sec-head`. An `.example` reuses the twelve columns: `.example__head` (title, intro) left, `.example__body.prose` (code, notes) on the column 7 axis, the demo carousel full width below. `.example--plain` has no title of its own and continues the section intro.
- The options reference is a grid of small framed cards (`.options`): the option name in mono, its type as a chip, the description and the default.
- Code samples on the page quote the demo's CSS (custom navigation, styled carousel): keep them in sync with `main.scss` when its tokens or colours change.
