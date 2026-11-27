# Deployment

Parent document: /CLAUDE.md
Related documents:
- /docs/operations/RUNBOOK.md
- /docs/architecture/SERVICE_TOPOLOGY.md
- /docs/security/TRUST_BOUNDARIES.md
- /docs/development/TESTING_STRATEGY.md
- /docs/integrations/EXTERNAL_INTEGRATIONS.md

Read this when:
- You change the Dockerfile, compose file, entrypoint, goreleaser config, or a GitHub workflow.
- You cut a release or debug a failed release, cask install, or site deploy.
- You need to know where ARTEX runs and what infrastructure it assumes.

Purpose:
- Describe every build, packaging, release and deploy artifact in the repo, the runtime topology they produce, and the infrastructure assumptions behind them.

Scope:
- Includes: `Dockerfile`, `docker-compose.yml`, `docker-entrypoint.sh`, `.dockerignore`, `.goreleaser.yaml`, `.github/workflows/{ci,release,homebrew-cask,site}.yml`, `codecov.yml`, `Makefile` build targets, environments, topology.
- Excludes: day-to-day operation (see /docs/operations/RUNBOOK.md), test strategy detail (see /docs/development/TESTING_STRATEGY.md), process interaction detail (see /docs/architecture/SERVICE_TOPOLOGY.md).

## Environments

There is no hosted ARTEX service. Every runtime environment is operator-owned.

| Environment | What runs | Owner |
|---|---|---|
| Operator workstation (primary) | `artex-cc` binary spawned by Claude Code over stdio, or `serve --web` on localhost; PostgreSQL local or Docker | User |
| Docker Compose | `postgres:16-alpine` + ARTEX image (`--web --proxy`) + Claude Code CLI inside the image | User |
| GitHub Actions | CI, release, cask verification, docs site build | Repo |
| GitHub Pages | Static docs site `https://artex-cc.com` with the web UI demo under `/demo/` | Repo |
| GitHub Releases + `SREsAreHumanToo/homebrew-tap` | Binaries, `.deb`, checksums, Homebrew cask | Repo |
| Eval harness | Multi-instance `claude` + ARTEX runs, see /docs/development/TESTING_STRATEGY.md and `eval/README.md` | Maintainers |

No staging environment exists. There is no container registry publish: the image is built locally by `docker compose up` (`build: .`).

## Runtime topology

```mermaid
flowchart LR
  subgraph Host["Operator host"]
    CC["Claude Code CLI"]
    Tools["Pentest tools (curl, nmap, ...)"]
  end
  subgraph Compose["docker compose"]
    PG[("postgres:16-alpine<br/>volume pgdata")]
    subgraph Artex["artex container (root)"]
      Srv["artex-cc serve --web --proxy :8788<br/>--listen :9400"]
      Chat["claude CLI (web chat)"]
      PT["bundled nmap/nuclei/ffuf/impacket"]
      Data[("volume data → /app/data")]
    end
  end
  Browser["Browser"] -->|"127.0.0.1:9400 /, /api"| Srv
  CC -->|"HTTP /mcp + bearer"| Srv
  Tools -->|"127.0.0.1:8788 proxy"| Srv
  Srv --> PG
  Srv --> Data
  Srv -->|spawn| Chat
  Chat -->|"127.0.0.1:9400/mcp"| Srv
  Chat -->|HTTPS| Anthropic["Anthropic API"]
  Srv -->|"proxied + enrich"| Targets["Targets"]
  PT --> Targets
```

The binary-only topology (no Docker) is the same minus the container: Claude Code spawns `artex-cc serve --stdio` per session, all sessions share one PostgreSQL. Detail: /docs/architecture/SERVICE_TOPOLOGY.md.

## Dockerfile

Three stages (`Dockerfile`):

| Stage | Base | Does |
|---|---|---|
| `frontend` | `node:22-alpine` on `$BUILDPLATFORM` | `npm ci` + `npm run build` in `web/` → `web/dist` |
| `build` | `golang:1.26-alpine` on `$BUILDPLATFORM` | Copies `web/dist`, `CGO_ENABLED=0 go build -trimpath -ldflags "-s -w -X main.version=${ARTEX_VERSION}"` for `TARGETOS/TARGETARCH`. Only `version` is stamped; `commit` and `buildDate` stay `unknown`. |
| runtime | `alpine:3.21` | `ca-certificates nodejs npm`, `npm install -g @anthropic-ai/claude-code@latest`; optional pentest layer; `/app/artex-cc`, entrypoint, LICENSE, NOTICE |

Pentest layer (`ARG PENTEST_TOOLS=1`, set `0` to skip): nmap + scripts, openldap-clients, samba-client, curl, wget, john, netcat, socat, openssh-client, bind-tools, `pip install impacket bloodhound`, `gem install evil-winrm`, nuclei `v3.3.7`, ffuf `v2.1.0` downloaded from GitHub releases.

Properties and risks:
- `VOLUME /app/data`, `EXPOSE 9400 8788`, `ENTRYPOINT /app/docker-entrypoint.sh`.
- No `USER` line: the server, the `claude` CLI, and every shell command the model runs through `capture_command_output` run as root in the container.
- Unpinned inputs: `@anthropic-ai/claude-code@latest`, `pip` and `gem` packages without versions, `alpine:3.21` and `node`/`golang` tags without digests. Builds are not reproducible.
- nuclei and ffuf archives are downloaded without checksum verification.
- No `HEALTHCHECK`.

## docker-compose.yml

| Service | Config |
|---|---|
| `postgres` | `postgres:16-alpine`; user/password/db default `ccartex` (`POSTGRES_*` overrides); volume `pgdata`; `pg_isready` healthcheck every 5 s, 10 retries; `restart: unless-stopped`. No port published. |
| `artex` | `build: .`; waits for `postgres` healthy; `ARTEX_PG` defaults to `postgres://ccartex:ccartex@postgres:5432/ccartex?sslmode=disable` (override from host env for an external DB); `ARTEX_GOAL`; ports `127.0.0.1:9400:9400` and `127.0.0.1:8788:8788`; volumes `data:/app/data` and `${HOME}/.claude:/root/.claude`; `restart: unless-stopped`. |

Notes:
- Ports bind to host loopback only. Inside the container `serve` listens on `:9400`, which is non-loopback, so web login is mandatory and a setup token is printed on first start.
- The `${HOME}/.claude` mount gives the container read-write access to the host user's Claude Code credentials, settings and history. The web chat uses them to call Anthropic.
- Default database password `ccartex` is weak; it is reachable only on the compose network.
- `ARTEX_CREDENTIAL_KEY` is not passed through by default. Add it under `environment:` to encrypt credentials.

## docker-entrypoint.sh

1. Requires `ARTEX_PG` (`${ARTEX_PG:?}`).
2. If `/app/data/.artex.json` is missing: run `artex-cc init --pg ... --data /app/data --goal "${ARTEX_GOAL}"` up to 30 times, 1 s apart, stderr discarded. Exit 1 if it never succeeds.
3. `exec artex-cc serve --listen :9400 --pg "$PG_DSN" --data /app/data --proxy "${ARTEX_PROXY:-:8788}" --web "$@"`. Extra `docker run` args append flags (for example `--debug`).

Every start regenerates `/app/data/mcp-config.json` with a new bearer token (`api.WriteMCPConfig`).

## .dockerignore

Excludes `.git`, `.env*`, `.cc-artex.json`, `data/`, `traffic/_ca/`, `dist/`, `vendor/`, test and profile outputs. A local data directory named anything other than `data/` at the repo root would be copied into the build context.

## Release pipeline

```mermaid
flowchart LR
  Tag["git tag v*"] --> Rel["release.yml<br/>goreleaser release --clean"]
  Rel --> GH["GitHub Release<br/>archives, .deb, checksums.txt"]
  Rel --> Tap["homebrew-tap Casks/artex-cc.rb<br/>(HOMEBREW_TAP_GITHUB_TOKEN)"]
  Rel -->|workflow_run success| Cask["homebrew-cask.yml<br/>install on macOS arm, macOS intel, Linux"]
```

### release.yml

Trigger: push of a tag matching `v*`. Permissions: `contents: write`. Steps: checkout with full history, Go 1.26.x, `goreleaser/goreleaser-action@v6` with `version: latest`, `release --clean`. Secrets: `GITHUB_TOKEN`, `HOMEBREW_TAP_GITHUB_TOKEN`. No tests run in this workflow; a tag on a red commit still releases.

### .goreleaser.yaml

| Section | Setting |
|---|---|
| `before.hooks` | `go mod tidy`; `cd web && npm ci && npm run build` (embeds the web UI) |
| `builds` | `./cmd/artex-cc`, `CGO_ENABLED=0`, linux/darwin/windows × amd64/arm64, `-trimpath`, ldflags set `main.version`, `main.commit`, `main.buildDate` |
| `archives` | tar.gz (zip for darwin and windows) with LICENSE, NOTICE, README.md, CHANGELOG.md |
| `checksum` | `checksums.txt`, sha256 |
| `release` | `SREsAreHumanToo/ARTEX-CC`, not draft, `prerelease: auto` |
| `nfpms` | `.deb` only, `/usr/bin/artex-cc`, AGPL-3.0-only |
| `homebrew_casks` | `SREsAreHumanToo/homebrew-tap`, `Casks/` directory; post-install removes `com.apple.quarantine` on macOS |

Not present: code signing, notarization, SBOM, provenance attestation, Docker image publishing. The macOS binary is unsigned; the cask strips quarantine instead.

### homebrew-cask.yml

Triggers: `workflow_run` of `Release` (completed, success only), manual dispatch, and PRs touching the workflow. Matrix `macos-latest`, `macos-15-intel`, `ubuntu-latest`. Waits up to 20 × 15 s for the tap to reach the tag version, installs the cask, asserts quarantine was removed (macOS), runs `artex-cc version`, `tools`, `completion zsh`, then uninstalls and asserts nothing is left. It verifies the published artifact, after release; it cannot block a bad release.

## CI (ci.yml)

Triggers: push to `main`, PRs to `main`.

| Job | Does | Gate |
|---|---|---|
| `lint` | `golangci-lint` v1.64.8 (`.golangci.yml`) | Fails CI |
| `build-and-test` | `gofmt -s -l` must be empty; `go build ./...`; `go vet ./...`; `go test -coverprofile ... ./...`; Codecov upload (flag `unit`, `fail_ci_if_error: false`); Node 20 `npm ci && npx tsc -b --noEmit` in `web/` | Fails on any step except Codecov |
| `govulncheck` | `golang/govulncheck-action@v1` on `./...` | Fails CI |
| `cross-compile` | `go build` + `go vet` for darwin/amd64, darwin/arm64, windows/amd64, windows/arm64, linux/arm64 with `CGO_ENABLED=0` | Fails CI |
| `store-tests` | Service `postgres:16`; `ARTEX_TEST_PG=postgres://artex:artex@localhost:5432/artex_test?sslmode=disable go test ./store/...`; Codecov flag `store` | Fails CI |

`codecov.yml`: project status `auto` with 2 % threshold, patch target 80 %; ignores `cmd/`, `eval/`, `web/`, `docs/`, `scripts/`.

Not covered by CI: web UI unit tests (only type-check), Docker image build, goreleaser dry run, end-to-end tests with a real `claude` CLI, the eval harness. Tests outside `./store/...` that read `ARTEX_TEST_PG` (`cmd/artex-cc/main_cov_test.go`, `api/hints_test.go`) never get it in CI, because only `store-tests` sets it and it runs `./store/...` only (inferred: they skip when unset).

## Docs site (site.yml)

Triggers: PRs and pushes to `main` touching `site/**`, `docs/**`, `web/**`, `CHANGELOG.md`, `SECURITY.md`, `tools/**`, `mcpserver/**`, `cmd/artex-cc/**`, or the workflow; manual dispatch.

Build job:
1. Go 1.26.x and Node from `site/.nvmrc` (22).
2. `cd site && npm ci && npm run build`. `prebuild` runs `sync-media` and `gen-tools`, which executes `go run ./cmd/artex-cc tools --json` to generate the tool reference pages. A tool catalog change therefore changes the site.
3. `cd web && npm ci && npm run build:demo`, copied to `site/dist/demo/`.
4. `lychee` link check over `site/dist/**/*.html`; fails only on PRs. GitHub blob/tree links to `main` are remapped to local files, so links into this repo (including `/docs/...`) are checked against the checkout.
5. On non-PR events, upload the Pages artifact.

Deploy job (non-PR): `actions/deploy-pages@v4` to the `github-pages` environment. Concurrency group `pages` serializes deploys; PR builds cancel in progress.

The site is Astro + Starlight (`site/astro.config.mjs`), `site: https://artex-cc.com`, and loads the Cloudflare Web Analytics beacon (`site/src/analytics.mjs`).

## Infrastructure assumptions

- PostgreSQL 16 is what compose and CI use. Older versions are untested. The schema relies on `make_interval`, advisory locks, `LISTEN/NOTIFY`, and array operators.
- One PostgreSQL database MAY serve many `serve` processes. Each process opens up to 32 connections plus one dedicated LISTEN connection when `--web` (`store/store.go:56`, `store/notify.go`). Size `max_connections` accordingly.
- The data directory MUST be on a local filesystem that supports hard links (`os.Link` in `config/labelkey.go`) and SQLite WAL. Network filesystems are unsupported (inferred from WAL requirements).
- The `serve` host MUST have outbound access to targets. The web chat host MUST reach the Anthropic API through the `claude` CLI.
- Time must be roughly synchronized between processes and PostgreSQL: claim leases compare `claim_expires_at` with PG `now()` and the Go process clock (`store/exploration.go:31` `claimLive`, `store/exploration.go:126` `ClaimIntent`).
- Single-node only. No HA, replication, or horizontal scaling story exists.

## Known gaps / uncertainties
- No published container image; users build locally, so image contents vary by build date.
- `release.yml` does not depend on CI success; branch protection settings that might enforce this are not visible in the repo.
- Whether lychee checks `/docs/...` absolute links inside Markdown under `docs/` depends on whether those files are rendered into `site/dist`; not verified.
- Network-filesystem and pre-16 PostgreSQL behavior are inferred, not tested.
- `commit` and `buildDate` are `unknown` in Docker builds because only `main.version` is stamped.
