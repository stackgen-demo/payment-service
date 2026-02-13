# AGENTS.md

## Repo purpose
This service is responsible for processing and validating payments through the application.

## Tech stack
- Node.js
- Docker

## Build / test / lint / run (best-effort)

### Bootstrap
- `npm install`

### Build
- (not detected; check README/Makefile/package scripts)

### Test
- (not detected; check README/Makefile/package scripts)

### Lint / format
- (not detected; check README/Makefile/package scripts)

### Run
- `npm run start`

## Project layout (where to look)
- Start with `README.md` and `.github/workflows/`.
- Common conventions (if present): `src/`, `lib/`, `cmd/`, `internal/`, `packages/`.
- Look for build entrypoints: `Makefile`, `package.json`, `go.mod`, `pyproject.toml`.

## CI / workflows
- (none detected)

## Common gotchas
- Some commands above are **best-effort guesses** based on repository signals; prefer README/Makefile/package scripts when they disagree.
- If CI fails, check workflow logs for exact tool versions and required secrets.
