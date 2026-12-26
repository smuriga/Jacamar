# Contributing to Jacamar

Thank you for helping improve **Jacamar**! We welcome bug reports, documentation edits, UI polish, heuristic improvements, and Go/SQLite optimizations.

By contributing to this project, you agree that your contributions will be licensed under the **GNU Affero General Public License v3.0 (`AGPL-3.0-only`)** and certify the [Developer Certificate of Origin (DCO)](https://developercertificate.org/) by signing off your commits (`git commit -s`).

## Code of Conduct

Participation in Jacamar is governed by our [Code of Conduct](CODE_OF_CONDUCT.md). Please read it before opening issues or PRs.

## Local Development Setup

### Main application (Node.js + React)

The primary development path is the Node/TypeScript Express server (`server.ts`) and React frontend (`src/`). Use **Node.js 24 LTS** and npm to match CI. Node.js 22.12 or later in the 22.x line also meets the current Vite and `node:sqlite` requirements, but Node 24 is the tested CI version.

```bash
git clone https://github.com/vishwajeetbedse/Jacamar.git
cd Jacamar
npm ci
cp .env.example .env
npm run dev
# Open http://localhost:3000
```

Leave `GITHUB_TOKEN` empty to start in setup mode and opt into Demo Data; no token is needed for that mode. For live GitHub queries, set a public read-only GitHub personal access token (no private repository scopes) in `.env`. Never commit `.env`. See [README](README.md#configuration) for other configuration options.

Run the Node checks before opening a PR:

```bash
npm run lint       # TypeScript type checking (tsc --noEmit)
npm test           # Node/TypeScript unit tests
npm run build      # Vite production frontend bundle (dist/)
npm audit --audit-level=low  # Dependency audit used by CI
```

There is no separate Node formatter script; follow the existing code style. Other available scripts:

- `npm start`: runs the Express server with Node. To smoke-test the complete built app, run `NODE_ENV=production npm start` after building and open `http://localhost:3000` (set `NODE_ENV=production` in your shell first on Windows).
- `npm run preview`: previews the built frontend with Vite; it does not replace the Express API server.
- `npm run clean`: removes generated `dist/` and `server.js` output (uses the Unix `rm` command).

### Optional Go server

The early Go server (`cmd/server/`, `internal/`, and `web/`) is a separate implementation, not a prerequisite for running the primary Node app. To develop it, install **Go 1.26.12** (the toolchain pinned in `go.mod` and CI).

From the repository root:

```bash
go mod download
go run ./cmd/server
# Open http://localhost:8080
```

Set `GITHUB_TOKEN` in your shell for live GitHub searches; it is optional for Demo Data. Use a different `JACAMAR_DB` file if running both servers locally.

Run the Go checks before opening a PR affecting that implementation:

```bash
test -f LICENSE
test -z "$(gofmt -l .)"    # Check formatting (format changed Go files with gofmt -w)
go vet ./...
go test -race -cover ./...
go build ./...
go run golang.org/x/vuln/cmd/govulncheck@v1.1.4 ./...
```

CI runs both the Node and Go jobs. Run the checks for the area you changed locally, and both sets for shared changes.

## Project Conventions

- **Architecture:** Keep MVP dependencies minimal. Avoid adding external services (Redis, Postgres, etc.) to the default path.
- **UI Theme:** Follow the **Bento / Grid Creme design tokens** (`:root` variables). Do not hardcode random colors or drop contrast below WCAG 2.1 AA.
- **Security:** Never interpolate untrusted GitHub strings directly into HTML without escaping. Never log `GITHUB_TOKEN` or user cookies.
- **SPDX Headers:** Add `SPDX-FileCopyrightText` and `SPDX-License-Identifier: AGPL-3.0-only` to new source files.
- **Commits:** Use [Conventional Commits](https://www.conventionalcommits.org/) with DCO sign-off:
  ```bash
  git commit -s -m "feat(score): detect stale claim comments older than 30 days"
  ```
- **Branch Naming:** `feat/...`, `fix/...`, `docs/...`, `refactor/...`, `test/...`.

## Adding Heuristics or Changing Scoring Weights

1. Add sanitized fixture JSON under `testdata/github/` demonstrating the edge case.
2. Write table-driven unit tests in `internal/score/score_test.go`.
3. Update `docs/scoring-methodology.md` in the same PR so documentation matches behavior.

## Pull Request Checklist

- [ ] Linked to an existing issue (or briefly explained why for tiny fixes).
- [ ] Commits are signed off (`Signed-off-by:`).
- [ ] Relevant Node checks (`npm run lint`, `npm test`, `npm run build`, and dependency audit) pass.
- [ ] Relevant Go checks (format, vet, race tests, build, and vulnerability scan) pass.
- [ ] No new dependencies with AGPL-3.0-incompatible licenses.
- [ ] Documentation / `docs/` updated if behavior, env vars, or scoring changed.
- [ ] UI changes tested at desktop (`1280px+`) and mobile (`390px`) widths, keyboard nav still works.

## Review Process

Maintainers aim to give first feedback within **5 business days**. Small, focused PRs get reviewed and merged fastest.
