# Chrome Design

Manifest V3 Chrome extension for commenting and drawing on a live page, exported as one HTML handoff.
Default branch: `main`. `README.md` explains the product.

## Commands (pnpm 12, Node 26)
- `pnpm install --frozen-lockfile`
- `pnpm check`: types, lint (oxlint, Biome, unused CSS), unit tests, build
- `pnpm test:e2e`: builds `dist-e2e/` and runs Playwright with the extension. Run `pnpm e2e:install` first.
- `pnpm build` (to `dist/`, load unpacked) · `pnpm demo` · `pnpm demo:build` · `pnpm zip`
- `pnpm audit`

## Where things live
- `src/background/`: service worker (screenshots, asset fetch, voice link)
- `src/content/`: the in-page toolbar, overlays and import
- `src/capture/`: page snapshot and sanitizing · `src/export/`: the handoff file
- `src/walkthrough/`, `bridge/`: walkthroughs and the native-messaging voice bridge
- `.github/workflows/demo.yml`: every push to `main` publishes the demo to GitHub Pages

## Gotchas
- The snapshot and handoff embed untrusted page content: use the helpers in `src/shared/escape.ts`
  and `src/capture/sanitize.ts`.
- A handoff opened by the user is someone else's file: validate before reading fields.
- Keep `innerText` where it is used to name elements (`textContent` includes hidden text).
- The GitHub remote must be named `origin`. It was `public` once, so coding jobs built from a stale local `main`.
