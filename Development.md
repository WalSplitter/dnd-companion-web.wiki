How to build, run and extend the app. Bugs and feature ideas go to [Issues](https://github.com/WalSplitter/dnd-companion-web/issues).

## Setup

Requires [Node.js](https://nodejs.org) 22.12+.

```bash
git clone https://github.com/WalSplitter/dnd-companion-web.git
cd dnd-companion-web
npm install
npm run dev              # http://localhost:5173
npm run dev -- --host    # also reachable from a phone in the same network
```

| Script | What it does |
| --- | --- |
| `npm run dev` | start the dev server |
| `npm run build` | type-check and build for production |
| `npm run preview` | serve the production build |
| `npm run test` / `test:watch` | run the tests (Vitest), once or on every change |
| `npm run lint` | lint (oxlint) |

**Tech stack:** React 19, TypeScript 7, Vite 8, Tailwind CSS 4, React Router, zustand, js-yaml, Vitest, oxlint.

**CI and deployment:** every push to `develop` and every pull request runs lint, tests and a build ([`ci.yml`](https://github.com/WalSplitter/dnd-companion-web/blob/main/.github/workflows/ci.yml)). Every push to `main` runs them again and redeploys the app to GitHub Pages ([`deploy.yml`](https://github.com/WalSplitter/dnd-companion-web/blob/main/.github/workflows/deploy.yml)). Dependabot opens weekly update pull requests against `develop`: minor and patch updates grouped, each major update on its own.

**Adding a dependency:** check its license first (`npm view <package> license`). MIT, ISC, BSD, Apache-2.0 and, for fonts, the SIL Open Font License are fine; copyleft licenses (GPL, LGPL, AGPL, MPL) need a decision first. That includes libraries compiled into a package's WebAssembly: ONNX Runtime's contains Eigen (MPL-2.0), which was accepted with its notices. After `npm run build`, the package must show up in `dist/third-party-licenses.txt` (see [Licenses and security](#licenses-and-security)).

## Architecture

```
src/
├── vault/        data layer, no React: raw frontmatter -> adapters -> normalised Vault, wikilink
│   │              index, ruleset detection
│   ├── adapters/  one detect()/normalize() pair per format (native, legacy, Endeavour items)
│   ├── github/    GitHub repository as a vault source: REST client, loader, blob cache, commit sync
│   └── writeback/ surgical YAML patching, so edits keep the note's formatting
├── rules/        game rules shared by every view: derived stats, exhaustion, HP/RP pools, fate
├── store/        zustand stores: vault (load, recent vaults, optimistic edits + rollback) and error
│                  log; `canEdit` for whether the sheet on screen may be edited
├── features/     character-list (incl. chronicle), character-sheet, inventory (slot grid), spells,
│                  journal, campaign (DM campaign log), skill-tree (talent board), vault-access
│                  (open/sync controls, GitHub dialog), token-generator, living-portrait (scenes,
│                  effects, cut-out worker with ONNX Runtime)
├── owlbear/      Owlbear Rodeo extension: panel, live values in the room, token links, Clash sync
├── components/   shared UI building blocks; obsidian/ renders note bodies and wikilink previews
├── dice/         dice notation parser, roll button and roll log
├── i18n/         English / German dictionaries
├── layout/       app frame widths for very wide screens (`useShellWidth`, `WIDE_QUERY`)
├── utils/        small helpers without a home of their own (text folding for search, localStorage
│                  access via readStored / writeStored)
├── pwa/          service worker (offline cache) and update notice
├── theme/        theme tokens, topic themes and switcher
├── routes/       start page, vault layout (breadcrumbs, deep-link restore), character list and sheet,
│                  game table (Owlbear only)
└── sample-vault/ bundled demo vault (notes + portraits), opened from the start page
```

Every format goes through the same pipeline: `buildVault()` in `src/vault/parseFrontmatter.ts` parses each file's frontmatter, then hands it to the first adapter whose shape matches. Adapters share the defensive field readers in `src/vault/frontmatterFields.ts` and the pure wikilink string helpers in `src/vault/wikilinkSyntax.ts`. The rest of the app (derived stats, sheet UI, inventory, spells) is format-agnostic.

Edits go through one `VaultWriter` interface (`src/vault/writeback/persist.ts`): a local folder writes files through their handles, a GitHub vault queues the edits and commits them (`src/vault/github/githubSync.ts`). Besides patching frontmatter, a writer can `create` a note (used for the journal); creating a note that exists keeps it as it is.

Adapters look notes up through `findRawFileByName` and `backlinksTo` (`src/vault/rawFile.ts`), which index the parsed file list once instead of scanning it per lookup. Wikilinks inside running text are handled by `WIKILINKS_RE` / `linksToText` in `wikilinkSyntax.ts`, pipe tables by `parsePipeTables` in `adapters/markdownTable.ts`; class progressions for the skill tree are read in `adapters/classProgression.ts`.

**Very wide screens:** below 1900px the app looks the same on every screen. From 1900px (the `wide` variant in `index.css`, `WIDE_QUERY` in `src/layout/shell.ts`) pages may widen the app's frame with `useShellWidth` (widths in `src/styles/panorama.css`) and lay their cards out side by side: the sheet's tabs, the party page, the start page's banners. From 3360px the `ultra` variant adds a little more. A layout that differs by more than a few classes keeps one component tree with keyed columns, so crossing the breakpoint doesn't reset state such as a typed search.

**Adding another format:** add a `detect()` + `normalize()` pair under `src/vault/adapters/` that maps the new shape onto `CharacterFrontmatter` (or its own parallel collection if merging would change behaviour for an already supported vault) and wire it into `buildVault()`. The formats supported today are described in [[Vault Formats]]; the original analysis behind the Endeavour support lives in [`docs/inventory-vault-alignment.md`](https://github.com/WalSplitter/dnd-companion-web/blob/main/docs/inventory-vault-alignment.md).

## Testing the Owlbear Rodeo extension locally

With `npm run dev` running, add `http://localhost:5173/owlbear-manifest.json` as a custom extension in Owlbear Rodeo (Chrome or Edge; some browsers block `localhost` inside other sites). The manifest is generated by the Vite config, with paths matching the base the app is served under. The dev server allows Owlbear's origin, which the toolbar icon needs. Owlbear reads the manifest only when the extension is added, so after changing it, remove the extension and add it again.

The extension has three pages: the app itself as the panel, `owlbear-action.html` behind the toolbar button, and `owlbear-background.html`, which runs unseen for everyone in the room and keeps Clash in sync. A second browser profile or a private window can join the room as a player. More in [[Owlbear Rodeo#testing-a-development-build]].

## Production build and self-hosting

For regular use at the table rather than development, build once and serve the static bundle:

```bash
npm run build
npm run preview    # http://localhost:4173
```

The production build registers a service worker (`sw.js`, emitted by a Vite plugin in `vite.config.ts` from `src/pwa/sw.js`) that precaches every file of the build, so the app opens offline. The exception is the living portrait's cut-out worker and ONNX Runtime's WebAssembly (about 29 MB): they load only when someone makes a cut-out. Each build gets a new version hash; open tabs show an update notice instead of reloading. The dev server and Owlbear Rodeo don't register it.

The build does not reload on code changes; rerun the commands after pulling updates. Any static file server works for `dist/` as long as it falls back to `index.html` for unknown paths (the app uses client-side routing), e.g. `npx serve -s dist`. Opening `dist/index.html` directly from disk does not work.

## Licenses and security

The minified bundle drops all license comments, so the build writes them out separately: `third-party-licenses.json` (for the **Licenses** dialog in the footer) and `third-party-licenses.txt`, both next to `index.html`. Vite's `build.license` collects the packages imported from JavaScript; the `thirdPartyLicenses` plugin in `vite.config.ts` adds those that stylesheets under `src/` pull in with `@import` (Tailwind and the fonts). The dev server serves both files too, listing every runtime dependency.

Vite's collection doesn't see what a **web worker** bundles, and some packages ship no LICENSE file. Those texts live in [`licenses/`](https://github.com/WalSplitter/dnd-companion-web/tree/main/licenses) and are added by the same plugin (`extraLicenses`): ONNX Runtime Web with its ThirdPartyNotices (the libraries compiled into its WebAssembly), and the BiRefNet model the cut-out downloads. When updating `onnxruntime-web`, update those files from the ONNX Runtime repository at the new version's tag.

The built `index.html` carries a Content-Security-Policy as a `<meta>` tag (`contentSecurityPolicy` in `vite.config.ts`; GitHub Pages can't send headers). Scripts may come only from the app itself (plus `'wasm-unsafe-eval'`, so ONNX Runtime can compile its WebAssembly), network requests only from the app, the GitHub API and Hugging Face (`huggingface.co`, `*.hf.co`, where the cut-out model is downloaded), images from anywhere (portraits are often external links). A new external service the app talks to must be added to `connect-src` there. The dev server runs without it, since it injects inline scripts.

---

Back to [[Home]]
