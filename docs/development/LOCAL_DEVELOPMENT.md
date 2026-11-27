# Local Development

Parent document: /CLAUDE.md
Related documents:
- /docs/operations/RUNBOOK.md
- /docs/development/TESTING_STRATEGY.md
- /docs/development/SAFE_CHANGE_ZONES.md
- /CONTRIBUTING.md
- /AGENTS.md

Read this when:
- You set up a checkout to build, test, or hack on ARTEX.
- You run the web UI against a local server.
- A local build or test fails for environment reasons.

Purpose:
- Give the developer setup order, make targets, dev env vars, and the pitfalls the code actually causes.

Scope:
- Includes: prerequisites, setup order, Makefile targets, web UI dev loop, dev/test env vars, the repo `.mcp.json`, pitfalls.
- Excludes: operator setup, flags and env reference, Docker all-in-one (see /docs/operations/RUNBOOK.md); test inventory (see /docs/development/TESTING_STRATEGY.md); contribution workflow and code style (see /CONTRIBUTING.md and /AGENTS.md).

## Prerequisites

| Tool | Version | Why | Source |
|---|---|---|---|
| Go | `go 1.26.11` | Build and test | `go.mod:3`; CI uses `1.26.x` (`.github/workflows/ci.yml`) |
| PostgreSQL | 16 (CI and compose image) | `serve`, `init`, store tests | `docker-compose.yml`, `ci.yml` `store-tests` |
| Node.js + npm | 20 in CI for `web/`; 22 in the Docker frontend stage; `site/` needs `>=22.23.4` | Web UI build and tests, docs site | `ci.yml`, `Dockerfile:7`, `site/package.json:7-9` |
| golangci-lint | v1.64.8 | `make golangci-lint`, `make ci` | `ci.yml`, `.golangci.yml` |
| Docker + compose | any recent | PG, e2e and screenshot scripts, eval targets | `scripts/`, `eval/docker-compose.yml` |
| `claude` CLI | any | Only for web chat and the eval runner | `api/chat_runner.go`, `eval/cmd/eval-runner` |

Use Node 22 if you work on both `web/` and `site/`.

## Setup order

1. Clone and enter the repo.
2. Start PostgreSQL. **The root `docker-compose.yml` does not publish the postgres port to the host** (only `artex` publishes 9400 and 8788). `docker compose up -d postgres` alone gives you a database your host cannot reach. Use one of:
   - a local PostgreSQL: `createdb ccartex`, or
   - a throwaway container: `docker run -d --name artex-pg -e POSTGRES_PASSWORD=dev -p 127.0.0.1:5432:5432 postgres:16-alpine`.
3. Export the DSN: `export ARTEX_PG='postgres://postgres:dev@localhost:5432/postgres?sslmode=disable'` (adapt to your DB).
4. Create a data directory **outside the repo** and initialize it:
   `go run ./cmd/artex-cc init --pg "$ARTEX_PG" --data ~/artex-dev --goal "Local dev"`.
5. Build: `make build` (web UI then Go binary) or `go build ./cmd/artex-cc` (Go only; see the placeholder note below).
6. Verify: `go test ./...`, then `make ci` before pushing.
7. Optional: `make hooks` installs a pre-commit hook that runs `make pre-commit`.

Operator-level setup (MCP client config, proxy CA trust, Docker all-in-one) is in /docs/operations/RUNBOOK.md.

## Makefile targets

| Target | Runs | Notes |
|---|---|---|
| `all`, `build` | `make web`, then `go build -o artex-cc ./cmd/artex-cc` | Default target. |
| `web` | `npm ci` (when `package.json`/lock changed), `npm run build` in `web/` | Output `web/dist/`, embedded by `web/embed.go`. |
| `install` | `go install ./cmd/artex-cc` | Does **not** build the web UI first. |
| `site`, `site-dev` | Astro build / dev server in `site/` | Docs site only. |
| `dev` | Prints two commands | See pitfall on `--listen :9400` below. |
| `test` | `go test ./...` | Store tests skip without `ARTEX_TEST_PG`. |
| `lint` | `npx tsc -b --noEmit` in `web/` | Type-check only. Does not run `oxlint`. |
| `fmt` / `fmt-check` | `gofmt -s -w .` / list unformatted files | |
| `vet` | `go vet ./...` | |
| `golangci-lint` | `golangci-lint run ./...` | Linters and gosec exclusions in `.golangci.yml`. |
| `ci` | `fmt-check vet golangci-lint test` | Matches the Go side of CI. Does not run web tests or store tests. |
| `pre-commit` | `fmt-check vet lint` | Used by the hook. |
| `hooks` | Writes `.git/hooks/pre-commit` | Overwrites any existing hook. |
| `coverage` | `go test -coverprofile` + HTML report | Writes `coverage.out`, `coverage.html`. |
| `clean` | Removes `web/dist`, `site/dist`, `./artex-cc` | **Deletes the tracked `web/dist/index.html` placeholder.** Restore it with `git checkout web/dist/index.html` or rebuild with `make web`. |

## Web UI development

Scripts in `web/package.json`:

| Script | Purpose |
|---|---|
| `npm run dev` | Vite dev server on :5173. Proxies `/api` to `http://localhost:9400` (`web/vite.config.ts`). |
| `npm run build` | `tsc -b && vite build` into `web/dist/`. |
| `npm run build:demo` / `preview:demo` | Static demo build into `web/dist-demo/` with base `/demo/`. |
| `npm run lint` | `oxlint`. Not run by `make` or CI. |
| `npm test` / `test:watch` | Vitest (jsdom). Not run by CI. |
| `npm run test:e2e` | Playwright against Vite (`web/playwright.config.ts`) or `E2E_BASE_URL`. |
| `npm run test:e2e:demo` | Playwright against the demo build. |

Dev loop:
1. Terminal 1: `go run ./cmd/artex-cc serve --web --pg "$ARTEX_PG" --data ~/artex-dev --listen localhost:9400`.
2. Terminal 2: `cd web && npm ci && npm run dev`, then open http://localhost:5173.
3. The Go server serves `/api` and `/mcp`. Vite serves the UI and only proxies `/api`.

`web/scripts/check-embed.sh` fails when `web/dist/assets/*.js` is missing. It must run from the repo root. Nothing in the Makefile or CI calls it; run it by hand before building a release binary to confirm the real UI is embedded.

## Environment variables for development and tests

| Variable | Used by | Purpose |
|---|---|---|
| `ARTEX_PG` | `serve`, `init`, `.mcp.json` | DSN. `--pg` overrides. |
| `ARTEX_TEST_PG` | `store/*_test.go`, `api/hints_test.go`, some `cmd/artex-cc` tests | Enables DB tests. Use a **dedicated throwaway database**: tests share one store and do not clean up. |
| `ARTEX_TEST_SERVE_ARGS`, `ARTEX_TEST_INIT_ARGS` | `cmd/artex-cc/require_identity_test.go`, `main_cov_test.go` | Internal: tests re-exec the test binary as `serve`/`init` subprocesses. Do not set by hand. |
| `E2E_BASE_URL`, `E2E_PASSWORD`, `E2E_SETUP_TOKEN` | `web/playwright.config.ts`, `web/e2e/login.setup.ts` | Set by `scripts/web-e2e/run.sh`. |
| `E2E_PORT`, `E2E_PROJECT`, `KEEP` | `scripts/web-e2e/run.sh`, `scripts/web-screenshots/run.sh` | Port (default 19410), compose project, keep stack up. |
| `ARTEX_CREDENTIAL_KEY` | `serve` | Optional in dev. Without it credentials are plaintext. See /docs/security/SECURITY_MODEL.md. |
| `ARTEX_MCP_TOKEN`, `ARTEX_AUTH`, `ARTEX_LISTEN`, `ARTEX_CLAUDE_BIN`, `ARTEX_PLUGIN_DIR`, `ARTEX_REQUIRE_IDENTITY`, `ARTEX_INTENT_LEASE` | `serve` | Full reference in /docs/operations/RUNBOOK.md. |

`ARTEX_NOISE_PROFILE` and `ARTEX_TARGET_USER_AGENT` are read only by the `egress` package, which nothing imports. Setting them has no effect.

## The repo `.mcp.json`

```json
{"mcpServers":{"artex":{"command":"go","args":["run","./cmd/artex-cc","serve","--stdio","--pg","${ARTEX_PG}"],"env":{}}}}
```

What this means for a Claude Code session opened in the repo:
- Every session start runs `go run`, so it compiles the server from your working tree. A broken build means no `artex` tools.
- `--data` is not passed, so it defaults to the **current directory, the repo root**. `serve` needs `.artex.json` there or it exits with "failed to load engagement config".
- If you run `init` in the repo root to satisfy it, `init` writes `.artex.json`, `.perms-tightened` and the proxy CA under `traffic/_ca/` (`cmd/artex-cc/main.go` `cmdInit`), and `serve` then adds `owner-label.key` and, depending on mode, `identity.key`, `evidence/` and more `traffic/` data in the checkout. `.gitignore` covers `.artex.json`, `owner-label.key` and `*.key`, but **not** `.perms-tightened`, `traffic/`, `evidence/`, `mcp-config.json` or `auth.json`. Check `git status` before committing.
- No `--proxy`, so the eleven `traffic_*` tools and `bind_finding_traffic` are absent.
- `ARTEX_PG` must be in the environment of the Claude Code process.

Prefer a personal MCP config that adds `--data ~/artex-dev` (and `--proxy localhost:8788` if needed) over editing the shared `.mcp.json`.

## Common pitfalls

| Symptom | Cause | Fix |
|---|---|---|
| `go build` works but the web UI is a blank or placeholder page | `web/dist/` holds only the tracked `index.html` placeholder | `make web`, then rebuild. Check with `sh web/scripts/check-embed.sh`. |
| `go build` fails with `pattern all:dist: no matching files found` | `make clean` deleted `web/dist/index.html` | `git checkout web/dist/index.html` or `make web`. |
| `make dev`'s printed server command asks for a setup token | It uses `--listen :9400`, which is not loopback, so `--auth` is forced and the server binds all interfaces | Use `--listen localhost:9400` in dev, or copy the setup token from stderr. |
| `--listen 0.0.0.0:9400` exits at startup without `--web` | Non-loopback `/mcp` needs `ARTEX_MCP_TOKEN` (`cmd/artex-cc/main.go:146`) | Set the token or listen on localhost. |
| Requests return 421 "host not allowed" | Loopback socket with a non-loopback `Host` (`main.go:201`) | Use `localhost` or `127.0.0.1` in the URL. |
| REST writes return 403 "cross-origin request refused" | `Origin` host differs from `Host` (`api/security.go:41`) | Use the Vite proxy or the same origin. Do not add CORS. |
| `--require-identity` refuses to start | Combined with `--stdio` | Use HTTP transport. |
| Store tests silently skip | `ARTEX_TEST_PG` unset | Export it. `go test ./...` passes without it. |
| Store tests fail on a second run or interfere | Shared DB, no cleanup between runs | Drop and recreate the test database. |
| "migration NNNN is applied but missing from this binary" | Your DB was migrated by a newer branch | Use a separate database per branch, or recreate it. |
| "checksum changed" on startup | A migration file under `store/migrations/` was edited after it ran | Never edit applied migrations. Revert the edit and add a new one. |
| Web chat says `claude` not found | `claude` not on `PATH` | Install it or pass `--claude-bin`. |
| `--proxy :8788` is reachable from the LAN | `:port` binds all interfaces | Use `--proxy localhost:8788`. |
| Plugins run unexpectedly at startup | Every executable in `~/.artex/plugins` runs with `--manifest` | Use `--no-plugins` or `--plugin-dir` pointing at an empty dir. |

## Known gaps / uncertainties
- The minimum Node version for `web/` is not pinned (`web/package.json` has no `engines`). Node 20 is what CI uses; Vite 8 may require a newer 20.x or 22.
- The behavior of `sameOriginWrites` behind the Vite dev proxy (which may rewrite `Host`) was not tested; inferred to pass because Vite keeps the original `Host` by default.
- `make hooks` overwrites existing hooks without a prompt.
