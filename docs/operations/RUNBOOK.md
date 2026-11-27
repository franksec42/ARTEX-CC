# Runbook

Parent document: /CLAUDE.md
Related documents:
- /docs/operations/DEPLOYMENT.md
- /docs/operations/OBSERVABILITY.md
- /docs/operations/FAILURE_MODES.md
- /docs/security/SECURITY_MODEL.md
- /docs/development/LOCAL_DEVELOPMENT.md

Read this when:
- You install, start, stop, upgrade, back up or restore an ARTEX server.
- You need the exact meaning of a `serve` flag or environment variable.
- An operator-facing error (`failed to open store`, `invalid credential key`, missing traffic tools) appears.

Purpose:
- Operator procedures for `artex-cc`: install, init, serve modes, configuration, maintenance, and common issues.

Scope:
- Includes: install paths, `init`, `serve` transports, flags and env vars, start/stop, backups, upgrades and migrations, export/import, common issues, shell completion.
- Excludes: failure analysis (see /docs/operations/FAILURE_MODES.md), logs and health (see /docs/operations/OBSERVABILITY.md), image and release pipeline (see /docs/operations/DEPLOYMENT.md), auth and secrets design (see /docs/security/SECURITY_MODEL.md), dev setup (see /docs/development/LOCAL_DEVELOPMENT.md).

User-facing reference lives on the docs site: [configuration](/site/src/content/docs/docs/configuration.md) and [troubleshooting](/site/src/content/docs/docs/troubleshooting.md). This runbook links there rather than repeating it.

## Install

| Path | Command | Notes |
|---|---|---|
| Homebrew (macOS, Linux) | `brew install --cask sresarehumantoo/tap/artex-cc` | Cask published by goreleaser (`.goreleaser.yaml` `homebrew_casks`). Post-install step strips `com.apple.quarantine` on macOS. Includes the web UI. |
| Release archive / `.deb` | Download from GitHub Releases | `checksums.txt` (sha256) ships with each release. Includes the web UI. |
| Docker Compose | `docker compose up` | PostgreSQL 16 + ARTEX in one stack. Always runs `--web` and `--proxy`. See [Docker all-in-one](#docker-all-in-one). |
| Source | `go install github.com/SREsAreHumanToo/ARTEX-CC/cmd/artex-cc@latest` | Go 1.26+. No built web UI assets: `serve --web` shows a blank page. |

Runtime prerequisites:
- PostgreSQL reachable by DSN. `store.Open` tries to `CREATE DATABASE` the DSN's database through the `postgres` maintenance DB if it does not exist (`store/store.go` `ensureDatabase`); errors there are ignored and the later ping reports the real problem.
- `claude` CLI on `PATH` (or `--claude-bin`) only for the web UI chat. The MCP server itself never calls an LLM.

## Quick setup

```sh
# 1. Start PostgreSQL (pick one)
createdb ccartex                       # local PostgreSQL
# or a container. The root docker-compose.yml does NOT publish the postgres
# port to the host, so `docker compose up -d postgres` alone is unreachable
# from a host-run artex-cc. Use a container with a published port instead:
#   docker run -d --name artex-pg -e POSTGRES_PASSWORD=dev -p 127.0.0.1:5432:5432 postgres:16-alpine
#   (then DSN postgres://postgres:dev@localhost:5432/postgres?sslmode=disable)

# 2. Initialize an engagement
artex-cc init --pg "postgres://localhost/ccartex" --goal "Pentest example.com"

# 3. Add MCP config (the init command prints this too)
```

Add to `~/.claude.json` (or project `.mcp.json`):

```json
{
  "mcpServers": {
    "artex": {
      "command": "artex-cc",
      "args": [
        "serve", "--stdio",
        "--pg", "postgres://localhost/ccartex",
        "--proxy", ":8788"
      ]
    }
  }
}
```

Without `--proxy`, traffic capture tools are not registered.

What `init` does (`cmd/artex-cc/main.go` `cmdInit`):
1. Opens the store (applies `store/schema.sql` and embedded migrations).
2. Creates the data directory 0711 if missing (`config.PrepareDataDir`).
3. Generates a 2048-bit RSA CA at `<data>/traffic/_ca/mitmproxy-ca.pem` (key) and `mitmproxy-ca-cert.pem` (cert), unless the key exists (`cmd/artex-cc/cert.go` `generateCA`). Failure is a warning, not fatal.
4. Creates a task + exploration in PostgreSQL and writes `<data>/.artex.json` (0600) with `task_id`, `exploration_id`, `goal`, `description`. If the file write fails, the engagement row is deleted.
5. Prints OS trust commands for the CA and MCP config snippets with the DSN password masked as `***` (`printMCPSnippets`).

`init` flags: `--pg`, `--goal`, `--description`, `--data` (default `.`), `--dry-run`, `--format text|json`, `--version`.

Each `init` creates a new engagement. Running it again in the same `--data` overwrites `.artex.json` and points `serve` at the new engagement; the old engagement stays in PostgreSQL and is reachable with `switch_engagement`.

### Docker all-in-one

`docker compose up` starts PostgreSQL and ARTEX together. Use `http://localhost:9400/mcp` (type `http`) as the MCP endpoint with the bearer token from `/app/data/mcp-config.json` in the container (regenerated on every start), or the Docker stdio config from the [getting started](https://artex-cc.com/docs/getting-started/#docker) page.

Read the token:

```sh
docker compose exec artex cat /app/data/mcp-config.json
```

Because the container listens on `:9400` (not loopback), web UI login is forced on. The first start prints a one-time setup token to stderr (`docker compose logs artex`). Details: /docs/operations/DEPLOYMENT.md.

## Start a pentest

After setup, open Claude Code and ask:

> Pentest example.com, starting with reconnaissance.

Claude calls `graph_overview` to orient, then drives the engagement: inserting assets, planning intents, testing surfaces, recording findings, and tracking coverage. If you stop and resume later, `graph_overview` brings it back up to speed.

## Hands-free mode

```
/loop 5m Continue the pentest: call graph_overview, assess progress, dispatch subagents for open intents, prove goals when evidence exists.
```

Claude runs autonomously on a 5-minute loop. You can steer it with `add_hint` or walk away and review findings later. Agent-side behavior (intents, claims, subagents): /docs/ai/AGENT_WORKFLOWS.md.

## Serve modes

| Mode | Command | `/mcp` auth | Notes |
|---|---|---|---|
| stdio | `serve --stdio --pg DSN` | none (process pipe) | Default for Claude Code. One client per process. `--require-identity` is rejected. |
| HTTP (default) | `serve --pg DSN` | none on loopback; `ARTEX_MCP_TOKEN` bearer required for non-loopback `--listen` | Listens on `localhost:9400`. Identity middleware + DNS-rebinding Host check (`loopbackHostOnly`, 421). |
| HTTP + web UI | `serve --web --pg DSN` | generated 32-byte bearer token, written to `<data>/mcp-config.json` every start | Serves `/` (React UI), `/api/` (REST), `/mcp`. Password login forced on non-loopback listeners. `ARTEX_MCP_TOKEN` is ignored. |
| + recording proxy | add `--proxy :8788` to any mode | n/a | Opens `<data>/traffic`, starts go-mitmproxy, registers `traffic_*` tools and `bind_finding_traffic`. |

Startup order (`cmd/artex-cc/main.go` `cmdServe`): resolve listen/token/identity flags → init logging → require DSN → load `.artex.json` → `PrepareDataDir` → `store.Open` (schema + migrations under advisory lock 7337741001) → credential key → `BackfillAssetURLs` → `ARTEX_INTENT_LEASE` → owner-label key → register tools → open traffic proxy → discover plugins → web API (token, mcp-config.json, identity signer, runner) → serve. Full flow: /docs/architecture/RUNTIME_FLOWS.md.

A missing `.artex.json` is **not** an error: `config.LoadEngagement` returns an empty config and `serve` starts with task ID 0. Tools then report `requires a task context`. A present but unreadable or invalid file exits with `failed to load engagement config`.

## Flags and environment variables

All `serve` flags, verified against `cmd/artex-cc/main.go:221-235`.

| Flag | Purpose |
|------|---------|
| `--proxy :8788` | Start the recording MITM proxy for traffic capture |
| `--data ./pentest` | Set the directory for traffic, evidence, and config (default `.`) |
| `--debug` | Enable debug-level logging (verbose) |
| `--pg DSN` | PostgreSQL connection string (or set `ARTEX_PG` env var) |
| `--stdio` | Use the stdio transport instead of HTTP |
| `--listen localhost:9400` | HTTP listen address, the default transport (or `ARTEX_LISTEN`; a non-loopback address needs `ARTEX_MCP_TOKEN` unless `--web` is set) |
| `--web` | Serve the web UI and REST API alongside `/mcp`, which then uses a generated bearer token written to `mcp-config.json` in the data directory |
| `--auth` | Require password login for the web UI (or `ARTEX_AUTH`); always on when `--web` listens on a non-loopback address |
| `--require-identity` | Refuse intent claims from callers without a verified `X-Artex-Identity` header (or `ARTEX_REQUIRE_IDENTITY`; HTTP only, rejected with `--stdio`) |
| `--claude-bin PATH` | Path to the `claude` CLI the web UI runner launches (or `ARTEX_CLAUDE_BIN`, default `claude`) |
| `--plugin-dir DIR` | Plugin directory (or `ARTEX_PLUGIN_DIR`, default `~/.artex/plugins`) |
| `--no-plugins` | Disable plugin loading |
| `--timeout 30` | Graceful shutdown timeout in seconds |
| `--version` | Print version and exit |
| `ARTEX_INTENT_LEASE` | Env var: how long a `start_intent` claim stays exclusive before another session may take it over, in whole minutes (for example `45m`; default `30m`) |

Environment-only variables:

| Variable | Read at | Effect |
|---|---|---|
| `ARTEX_MCP_TOKEN` | `main.go:258` | Bearer token for `/mcp` on HTTP without `--web`. Required for non-loopback `--listen`. Hostnames other than `localhost` count as non-loopback (no DNS resolution). |
| `ARTEX_CREDENTIAL_KEY` | `main.go:303` | Hex 32-byte AES-256-GCM key. See [Credential encryption](#credential-encryption). |
| `ARTEX_INTENT_LEASE` | `main.go:319` | Go duration, whole minutes, ≥ 1m (`tools.ParseIntentLease`). Invalid value exits. |
| `ARTEX_REQUIRE_IDENTITY` | `main.go:265` | Boolean. A non-boolean value is a startup error, not "off". |
| `ARTEX_AUTH` | `main.go:404` | Boolean via `strconv.ParseBool`; an unparsable value means off. |
| `ARTEX_GOAL`, `ARTEX_PROXY` | `docker-entrypoint.sh` | Docker only: first-run goal (default `Pentest engagement`) and proxy address (default `:8788`). |
| `ARTEX_NOISE_PROFILE`, `ARTEX_TARGET_USER_AGENT` | `egress/egress.go` | Read by the `egress` package, which no other package imports on this branch. Setting them has no effect today. |

Precedence: a flag wins over its env var. Full user table: [configuration.md#environment-variables](/site/src/content/docs/docs/configuration.md).

## Credential encryption

Set `ARTEX_CREDENTIAL_KEY` (hex-encoded 32-byte AES-256-GCM key) to encrypt stored credentials. Without it, credentials are stored in plaintext and the server logs a warning.

```sh
export ARTEX_CREDENTIAL_KEY=$(openssl rand -hex 32)
```

Operational rules:
- The key MUST be set before the first `serve` after an upgrade that runs a backfill: `BackfillAssetURLs` saves stripped URL userinfo as credentials, encrypted only if the key is loaded (`store/backfill.go`).
- The key MUST be stored durably outside the data directory. A lost key makes `enc:`-prefixed passwords unrecoverable.
- There is no key rotation command. Changing the key breaks `ListCredentials` for every old row (`decrypt credential N` error, `store/credentials.go:82-86`). Recovery: /docs/operations/FAILURE_MODES.md.
- Encryption covers only the password column. Design: /docs/security/SECURITY_MODEL.md.

## Proxy CA trust

The `init` command generates a CA certificate at `traffic/_ca/mitmproxy-ca-cert.pem` and prints OS-specific trust instructions. Without trusting the CA, HTTPS interception through the recording proxy will fail with TLS errors.

Commands `init` prints (`main.go:611-613`):

| OS | Command |
|---|---|
| Linux | `sudo cp <cert> /usr/local/share/ca-certificates/artex.crt && sudo update-ca-certificates` |
| macOS | `sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain <cert>` |
| Windows | `certutil -addstore Root <cert>` |

Per-tool alternative: `curl --cacert <data>/traffic/_ca/mitmproxy-ca-cert.pem`. The CA private key is chmod 0600 by `traffic.Open`. Trusting it system-wide lets anyone holding that key intercept your TLS; remove trust after the engagement.

## Start, stop, restart

| Action | stdio | HTTP / `--web` | Docker |
|---|---|---|---|
| Start | MCP client spawns the process | `artex-cc serve ...` (foreground) | `docker compose up -d` |
| Stop | Client closes stdin or sends SIGTERM | SIGINT / SIGTERM | `docker compose stop` |
| Restart | Restart the MCP client / `/mcp` reconnect | Stop + start | `docker compose restart artex` |

Shutdown (`main.go` `shutdown`): on SIGINT/SIGTERM the HTTP server drains for `--timeout` seconds; `--web` also stops every running `claude` chat process (`runner.StopAll`, 5 s grace each, then process-group kill). Then the proxy shuts down, the traffic index closes, and the store closes.

Restart effects to plan for:
- `--web` regenerates the `/mcp` bearer token. Every external HTTP client using the old token gets 401 until reconfigured. The web chat picks up the new file.
- stdio claim holders get a new random session ID (`mcpserver/handler.go:22`). Intents the old process held stay `running` until their lease lapses (default 30 min), unless the client claimed with a stable `owner`.
- Chat conversations resume with `claude --resume` and a freshly minted `chat/<id>` identity, so they keep their claims.

Multiple processes MAY share one database and one data directory (for example a stdio server per Claude session plus one `--web` server). Only one process can bind a given `--proxy` port; give others `127.0.0.1:0`.

## Backups

State lives in two places. Back up both, at the same time, with the server stopped or quiesced.

| Item | Location | Why it matters |
|---|---|---|
| PostgreSQL database | DSN | All engagements, graph, findings, assets, credentials, coverage, scope, activity. Use `pg_dump -Fc`. |
| `.artex.json` | `<data>/` | Binds `serve` to a task/exploration. Recreatable by hand from the DB IDs. |
| `identity.key` | `<data>/` | Signs `X-Artex-Identity` tokens. Losing it revokes every issued token. |
| `owner-label.key` | `<data>/` | Hashes claim holder labels. Losing it changes labels shown to agents; claims still work. |
| `traffic/` | `<data>/traffic/` | `_index/index.sqlite` (WAL mode: copy `-wal`/`-shm` too, or stop the server), `_blobs/` (bodies > 256 KiB), `_ca/` (proxy CA key + cert). |
| `evidence/` | `<data>/evidence/<task_id>/` | Evidence files + `.meta.json` sidecars. Not in PostgreSQL. |
| `mcp-config.json` | `<data>/` | Regenerated every `--web` start. Backup optional. Contains a live bearer token. |
| Web UI state | `<data>/auth.json`, `conversations/`, `settings/`, `agents/`, `skills/`, `workspace/`, `mcp_servers.json`, `approvals.json`, `intercept_rules.json`, `chat-mcp/` | Login hash and session key, chat history, settings. |
| Credential key | wherever you keep `ARTEX_CREDENTIAL_KEY` | Without it encrypted credentials in the dump are useless. |

Backups contain plaintext secrets (CA key, bearer token, identity key, possibly plaintext credentials). Store them encrypted. Docker: the `pgdata` and `data` named volumes hold all of the above.

## Upgrades and migrations

1. Read the `### Upgrade notes` sections in [CHANGELOG.md](/CHANGELOG.md) for every version you skip.
2. Back up PostgreSQL and the data directory.
3. Load `ARTEX_CREDENTIAL_KEY` as usual.
4. Replace the binary (or `brew upgrade --cask artex-cc`, or rebuild the image).
5. Start one `serve` or run `artex-cc health --pg DSN` and confirm `migrated (vN)`.

Migration mechanics (`store/store.go`):
- `schema.sql` is re-executed whenever its SHA-256 differs from `schema_state.checksum`. Its DDL can deadlock with live traffic from another process on the same database (comment at `store.go:163-165`). Stop other servers before the first start of a new version.
- Migrations `store/migrations/NNNN_slug.sql` are embedded, sorted, checksummed, and applied once each, each in its own transaction, under a PostgreSQL advisory lock.
- `serve` refuses to start if an applied migration is missing from the binary (downgrade), renamed, has a different checksum, or if a new migration is numbered below the highest applied one.
- One-time data backfills run after migrations and record themselves in `store_backfills` (today: `asset_url_normalize`). A failing backfill makes `serve` exit.
- First start in a data directory used by an older version tightens file modes once and writes `.perms-tightened`. Run `init` and `serve` as the same user.

Downgrade is not supported once a newer migration has been applied. Restore the pre-upgrade database dump instead.

## Engagement export and import

Via MCP tools (`tools/export_tools.go`), not a CLI subcommand:

| Tool | Input | Output |
|---|---|---|
| `export_engagement` | `task_id` (default current), `format` `json`\|`csv` | JSON: assets, nodes, edges, constraints, findings, credentials, coverage, scope, companies. CSV: assets, findings, nodes. |
| `import_engagement` | `data` (the JSON string) | New `task_id`, `exploration_id`. Always creates a new engagement. |

Rules:
- Export decrypts credentials with the loaded key and emits them in plaintext (`store/export.go:375`). Treat the export as a secret.
- Import re-encrypts with the key loaded on the importing server.
- Export does not include traffic, evidence files, chat history, or web UI state. Copy `traffic/` and `evidence/` separately if needed.
- After import, `switch_engagement` with the new `task_id`, or write it into `.artex.json`, to work on it.

Engagement switching without restart: `switch_engagement` tool (`mcpserver/switch.go`).

## Identity token operations

```sh
artex-cc identity issue  --data DIR --name agent-1 --ttl 7d --format token|header|claude-json
artex-cc identity rotate --data DIR     # replaces identity.key; every issued token stops verifying
artex-cc identity show   --data DIR [token]
```

TTL default 7 d, max 30 d (`identity/identity.go`). Running servers reload `identity.key` within about 1 s of a change. Design: /docs/security/SECURITY_MODEL.md.

## Common issues

**PostgreSQL not running:** `artex-cc serve` exits with "failed to open store". Start PostgreSQL (see Quick setup: `docker compose up -d postgres` only helps the `artex` container, not a host-run binary). Check with `artex-cc health --pg DSN`.

**No engagement config:** "failed to load engagement config" means `.artex.json` in the data directory exists but could not be read or parsed. The usual cause is running `serve` as a different user than `init` (the file is 0600). A *missing* `.artex.json` does not fail startup; tools instead report `requires a task context`. Run `artex-cc init` first, or point `--data` at the directory where you ran init.

**Credential key invalid:** "invalid credential key" means `ARTEX_CREDENTIAL_KEY` is set but not valid hex or not 32 bytes. Unset it to skip encryption, or generate a valid key: `openssl rand -hex 32`.

**Proxy CA not trusted:** HTTPS traffic through the proxy fails with certificate errors. Trust the CA cert (see `artex-cc init` output for the command).

**Traffic tools missing:** The eleven `traffic_*` tools (`traffic_blob`, `traffic_clear`, `traffic_get`, `traffic_har_export`, `traffic_hosts`, `traffic_messages`, `traffic_patterns`, `traffic_replay`, `traffic_search`, `traffic_stats`, `traffic_timeline`) and `bind_finding_traffic` only appear when `--proxy` is set on `serve`.

**`--listen ... is not a loopback address, so /mcp needs a bearer token`:** set `ARTEX_MCP_TOKEN` or listen on localhost.

**`--require-identity ... needs an HTTP transport`:** unset it for stdio.

**`401` on `/mcp` after restart with `--web`:** the token was regenerated. Re-read `mcp-config.json`.

**`421 host not allowed`:** a request on a loopback socket carried a non-loopback `Host`. Use `localhost`/`127.0.0.1`.

**`migration NNNN ... checksum changed` / `is applied but missing from this binary`:** see /docs/operations/FAILURE_MODES.md.

More: [troubleshooting.md](/site/src/content/docs/docs/troubleshooting.md).

## Shell completion

```sh
eval "$(artex-cc completion zsh)"    # or bash/fish
```

## Other subcommands

| Command | Purpose |
|---|---|
| `artex-cc health [--pg] [--data] [--format json] [--timeout 5s]` | PG ping, schema version, engagement count, traffic index. See /docs/operations/OBSERVABILITY.md. |
| `artex-cc tools [--json]` | Print the MCP tool catalog (used by the docs site build). |
| `artex-cc version [--json]` | Version, commit, build date, Go version, OS/arch. |

## Known gaps / uncertainties
- No CLI command exports or imports an engagement; it requires an MCP client calling `export_engagement` / `import_engagement`.
- No supported credential-key rotation procedure exists in code. A manual re-encrypt (export with old key, import with new key) is inferred from `store/export.go`, not documented upstream, and creates a new task ID.
- `ARTEX_NOISE_PROFILE` and `ARTEX_TARGET_USER_AGENT` are parsed by `egress/` but `egress` is not imported anywhere on this branch; the "noise_profile setting" its comment mentions does not exist in `api/`.
- Hot backup consistency between PostgreSQL and `traffic/index.sqlite` is not guaranteed; there is no snapshot tooling.
- The Docker image does not set a non-root user; everything in `/app/data` is owned by root (inferred from `Dockerfile`, no `USER` line).
