# AGENTS.md

Typed TypeScript client (`@vibexp/api-client`) for the VibeXP REST API, generated at build/publish time from the OpenAPI specification in [`vibexp/vibexp`](https://github.com/vibexp/vibexp) (`backend/openapi.yaml`).

## Layout

- `src/index.ts` — Main entrypoint (`openapi-fetch` client factory + `openapi-typescript` types).
- `src/axios-entry.ts` — `./axios` entrypoint (re-exports the `@hey-api/openapi-ts` axios SDK; `axios` is intentionally not a runtime dependency).
- `smoke/smoke.ts` — TypeScript smoke test that type-checks both entrypoints against generated output.
- `package.json`, `package-lock.json` — Package manifest, scripts, and lockfile.
- `tsconfig.json`, `tsconfig.smoke.json` — TypeScript build and smoke-check configs.
- `.github/workflows/ci.yml` — Checks out `vibexp/vibexp`, runs `npm ci` and `npm run smoke`, plus a non-blocking SonarCloud scan.
- `.github/workflows/publish.yml` — Release/dispatch workflow that regenerates, runs `npm run smoke`, and publishes to npm via OIDC Trusted Publishing.

Generated files (`dist/`, `src/schema.ts`, `src/axios/`, `openapi.bundled.yaml`) are gitignored and never committed.

## Setup, Build & Checks

Requires Node.js 22+.

```bash
npm ci

# Generate, compile, and type-check smoke/ against a local backend spec:
VIBEXP_SPEC=/path/to/vibexp/backend/openapi.yaml npm run smoke

# Or clone vibexp/vibexp into spec-src/ and run:
npm run smoke

# Clean generated artifacts
npm run clean
```

## Git Hooks

Install pre-commit and pre-push hooks once after cloning:

```bash
pre-commit install --install-hooks
```

- **Commit stage (`pre-commit`)**: merge/case conflict checks, large-file guard, private-key detection, YAML/JSON syntax checks, `actionlint`, `.env` file block, and direct-commit guard on `main`.
- **Push stage (`pre-push`)**: `npm run smoke` (runs when `VIBEXP_SPEC` or `spec-src/backend/openapi.yaml` is present).

Keep `.pre-commit-config.yaml` in sync with `.github/workflows/ci.yml`.

## Conventions & Gotchas

- **Use `npm ci` in CI** to respect `package-lock.json`.
- **Do not add `axios` to `dependencies`** — it is a `devDependency` only so fetch-only consumers do not pull it in.
- **Pin GitHub Actions by full commit SHA** in `.github/workflows/*.yml`.
