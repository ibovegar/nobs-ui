# nobs-ui

`@nobs/ui`: the Nobs FS UI toolkit (theme tokens, `ThemeProvider`, React components). Used by
`../nobs-fs-simtools` and `../nobs-fs-comms`, both MSFS 2024 in-sim panels. Read `README.md`
for the API.

Ships as **TypeScript source**, installed from git by tag (`github:ibovegar/nobs-ui#v<version>`):
no build step. Consumers compile it with Vite + TypeScript, so keep the source compatible with
their settings (`tsconfig.json` mirrors them).

## Rules

- No app, sim or storage knowledge. `ThemeProvider` is controlled, and persistence is the
  host app's job.
- Public API = `src/index.ts` only.
- Relative imports only; dependencies declared in `package.json`.
- Colours live in one file, `theme/themes.ts`: every colour theme as a full palette (its own
  surfaces, lines, text greys and glows) plus the colours all share. `theme/tokens.ts` names
  each colour's role, `cssVars.ts` builds the CSS custom properties for the theme in use. A new
  token goes in all three; a new colour theme is one more palette in `themes.ts` (and in
  `THEME_OPTIONS`).
- Must render in the sim's Coherent browser: flexbox only, **no flexbox `gap`** (space with
  margins or `<Stack gap>`), no CSS grid, no `color-mix()`, no `backdrop-filter`, no `inset`
  shorthand, nothing newer than ES2017 at runtime (the tsconfig `lib` catches it). Pointer
  events need a mouse-event fallback.
- Props are destructured in the body (`const { … } = props`), one CSS Module per component,
  colours only from the theme tokens.

## Stack and workflow

React 19, TypeScript 6, Vitest, Biome, pnpm. Single quotes, no semicolons, 2-space indent,
100 columns. Before finishing: `pnpm test`, `pnpm typecheck`, `pnpm lint`.

Solo developer: commit on `main`; **push only when the user asks.** A release:
`CHANGELOG.md` section, bump `version`, tag `v<version>`, push with tags (when the user says
so: consumers install the tag from GitHub), then bump the tag in both consumers.
