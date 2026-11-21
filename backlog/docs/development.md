---
id: doc-5
title: "Development and release"
type: guide
---

## Commands

| Command | Does |
| --- | --- |
| `npm run dev` | Vite dev server on the demo page (`src/index.html`, imports `src/snap-carousel.js` directly) |
| `npm run build` | `build:lib`, then the demo site into `docs/` |
| `npm run build:lib` | Library into `dist/`, copy types, print sizes |
| `npm run size` | Minified + gzipped size of every file in `dist/` (`scripts/size.js`) |

- Node 18+ (`engines`, Vite 5). `.nvmrc` says v16 and is stale.
- No tests, no linter (`npm test` exits 0). Check in the browser: a Chromium browser and Firefox or Safari.

## Build outputs

- `dist/` (npm package) and `docs/` (GitHub Pages demo) are committed, and emptied and rebuilt by `npm run build`. Never edit them by hand; rebuild and commit with the source change.
- `vite.config.js`: `--mode library` builds one ES entry per public import path, minified by terser; default mode builds the demo.
- Types are not generated: mirror any public API change in `src/types/`.

## Branches and release

- Work on `develop`; `main` is the release branch.
- `CHANGELOG.md` and `chore(release): x.y.z` commits come from standard-version and Conventional Commits. Don't edit the changelog by hand except for release notes.
- Creating a GitHub release runs `.github/workflows/npm-publish.yml`: `npm ci`, `npm test`, `npm publish` with npm Trusted Publishing (OIDC, Node 24). `prepublishOnly` rebuilds.

## Conventions

- User-visible changes: README (and "Migrating from 1.x" if breaking), usually a demo in `src/index.html`.
- 2-space indent, 4 for JSON (`.editorconfig`).
