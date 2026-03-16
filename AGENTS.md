# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

CesiumJS is a client-side JavaScript library for 3D globes/2D maps using WebGL. It is an npm workspace monorepo with three internal packages: `@cesium/engine`, `@cesium/widgets`, and `@cesium/sandcastle`. No external services, databases, or Docker containers are required.

### Standard commands

See `Documentation/Contributors/BuildGuide/README.md` for full details. Quick reference:

| Task                          | Command                       |
| ----------------------------- | ----------------------------- |
| Install deps                  | `npm install`                 |
| Build                         | `npm run build`               |
| Dev server                    | `npm start` (ports 8080+8081) |
| Lint                          | `npm run eslint`              |
| Unit tests (headless, no GPU) | `npm run test-webgl-stub`     |
| Unit tests (with browser)     | `npm test`                    |
| E2E tests (Chromium)          | `npm run test-e2e`            |
| Prettier check                | `npm run prettier-check`      |

### Non-obvious caveats

- The dev server (`npm start`) listens on **two ports**: 8080 (main) and 8081 (Sandcastle mirror for origin isolation). Both must be free.
- On first `npm start`, Sandcastle is built automatically if `Apps/Sandcastle2/index.html` doesn't exist. This adds ~2-3s to initial startup.
- `npm run build` must be run before `npm start` if you need the `Build/CesiumUnminified/` assets. The dev server does its own incremental build, but pre-built assets are needed for some test pages.
- For headless/no-GPU environments (like Cloud VMs), use `npm run test-webgl-stub` instead of `npm test`. The stub replaces WebGL calls with no-ops, allowing all tests to run without a real GPU.
- The `prepare` script runs `gulp prepare && husky && playwright install --with-deps` on `npm install`. This downloads Playwright browsers (~300MB) automatically.
- Pre-commit hook runs `npx lint-staged` (configured via husky).
- Node.js >= 20.19.0 is required. The project uses npm workspaces (not pnpm/yarn).
- One pre-existing flaky test (`Scene/Cesium3DTileset > verify statistics`) may fail intermittently with "Unhandled promise rejection: undefined thrown" — this is not caused by environment setup.
