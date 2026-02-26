# AGENTS.md

## Cursor Cloud specific instructions

### Codebase overview

This is the **"Everyone Can Use English"** monorepo by ZuodaoTech, containing an AI-powered English learning platform called **Enjoy**. The monorepo uses Yarn 4.6.0 workspaces with three packages:

| Package | Path | Technology | Purpose |
|---|---|---|---|
| **Enjoy** | `enjoy/` | Electron + React + Vite + SQLite | Main desktop app for English learning |
| **1000-hours** | `1000-hours/` | VitePress | Documentation site |
| **1000h-portal** | `1000h-portal/` | Nuxt 3 | Landing page portal |

The Enjoy desktop app connects to a remote backend API at `https://enjoy.bot` (not part of this repo).

### Running services

**Enjoy Electron app** (primary product):
- `yarn enjoy:start` compiles Vite bundles and launches Electron via `electron-forge start`.
- On headless Linux (Cursor Cloud VM), Electron requires `--no-sandbox`. Since `electron-forge start` does not pass this flag, use `--enable-logging` which also keeps the process running correctly: `yarn node_modules/.bin/electron-forge start --enable-logging` from the `enjoy/` directory, or run Electron directly after building: `./node_modules/.bin/electron --no-sandbox .vite/build/main.js`.
- The `enjoy:dev` script targets a local backend at `localhost:3000`; use `enjoy:start` for the production API.

**VitePress docs**: `yarn docs:dev` (serves on port 5173).

### Lint

ESLint uses the legacy `.eslintrc.json` config format, but ESLint 9.x is installed. Run with: `cd enjoy && ESLINT_USE_FLAT_CONFIG=false npx eslint --ext .ts,.tsx .`

The codebase has ~330 pre-existing lint warnings/errors; these are not regressions.

### Tests

Playwright e2e tests (`yarn enjoy:test`) require packaging the Electron app first (`yarn run package`), which is a heavy build step. Test specs are in `enjoy/e2e/`.

### Key gotchas

- Native dependencies (sqlite3, bugsnag plugins) are compiled during `yarn install` and require build tools (`python3`, `make`, `gcc`).
- The `download` script fetches dictionary files to `enjoy/lib/dictionaries/` on every `start`/`dev` invocation; these are cached after first download.
- Vite dev server for the renderer picks an available port starting at 5173.
