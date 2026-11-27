# External Integrations

Parent document: /CLAUDE.md
Related documents:
- /docs/architecture/DATA_CONTRACTS.md
- /docs/architecture/SERVICE_TOPOLOGY.md
- /docs/ai/LLM_ARCHITECTURE.md
- /docs/security/TRUST_BOUNDARIES.md
- /docs/operations/DEPLOYMENT.md

Read this when:
- You upgrade a dependency (pgx, mcp-go, go-mitmproxy, sqlite, claude CLI) or a scanner version.
- You add a scanner format, a plugin, or a new outbound call.
- You need to know what breaks if an external system changes its contract.

Purpose:
- One entry per external system ARTEX talks to or depends on: purpose, contract, failure behavior, and contract risk.

Scope:
- Includes: PostgreSQL, SQLite traffic index, go-mitmproxy, mcp-go and MCP clients, claude CLI / Anthropic, scanner output formats, DNS/HTTP/TLS enrichment, the egress governor, plugins, targets, GitHub / Codecov / Homebrew / goreleaser, the docs site and its third parties.
- Excludes: exact schemas (see /docs/architecture/DATA_CONTRACTS.md), claude CLI flags and prompts (see /docs/ai/LLM_ARCHITECTURE.md), trust analysis (see /docs/security/TRUST_BOUNDARIES.md), pipeline mechanics (see /docs/operations/DEPLOYMENT.md).

## Inventory

| Integration | Direction | Library / interface | Version pin | Required? |
|---|---|---|---|---|
| PostgreSQL | out | `github.com/jackc/pgx/v5` (stdlib driver + one raw `pgx.Conn`) | v5.13.0 (`go.mod`) | Yes |
| SQLite traffic index | local file | `modernc.org/sqlite` (pure Go) | v1.62.0 | With `--proxy` |
| MITM proxy engine | in (clients) / out (targets) | `github.com/lqqyt2423/go-mitmproxy` | v1.9.5 | With `--proxy` |
| MCP protocol | in | `github.com/mark3labs/mcp-go` | v1.6.0 | Yes |
| MCP clients | in | Claude Code, Cursor, Cline, etc. over stdio or streamable HTTP | n/a | Yes |
| claude CLI → Anthropic API | out (subprocess) | `exec` of `claude` | Docker: `@anthropic-ai/claude-code@latest`; host: whatever is installed | Web chat and eval only |
| Scanner outputs | in (text from the model) | `ingest/` parsers | none | Optional |
| DNS / HTTP / TLS enrichment | out | Go `net`, `net/http`, `crypto/tls` (`enrich/`) | stdlib | Optional |
| Egress governor | (internal) | `egress/` | n/a | Not wired |
| Plugins | out (subprocess) | JSON over stdin/stdout (`plugin/`) | none | Optional |
| Targets | out | proxy, enrich, `capture_command_output`, plugins | n/a | Engagement |
| TOML / YAML / bcrypt / publicsuffix / uuid | library | `BurntSushi/toml` v1.6.0, `yaml.v3` v3.0.1, `x/crypto` v0.59.0, `x/net` v0.63.0, `google/uuid` v1.6.0 | `go.mod` | Yes |
| GitHub Actions, Releases, Pages | CI/CD | workflows | action tags (`@v7`, `@v6`, `@v4`) | Repo |
| Codecov | CI | `codecov/codecov-action@v5` | tag | Repo, non-blocking |
| Homebrew tap | release | goreleaser `homebrew_casks` | `goreleaser-action@v6`, `version: latest` | Repo |
| Cloudflare Web Analytics | docs site | beacon script | n/a | Site only |

## PostgreSQL

- Purpose: system of record for every engagement: tasks, explorations, graph nodes and edges, findings, assets, credentials, coverage, scope, companies, activity, target change journal.
- Contract:
  - DSN from `--pg` / `ARTEX_PG`. `store.Open` (`store/store.go:49`) first tries `CREATE DATABASE` through the `postgres` DB (`ensureDatabase`, errors ignored), then pings.
  - Pool: `database/sql` with `pgx/v5/stdlib`, 32 max open/idle, 30 min lifetime, 5 min idle time.
  - Schema: `store/schema.sql` (re-run when its checksum changes) plus append-only migrations `store/migrations/0001..0008`, all under `pg_advisory_lock(7337741001)`. Tables `schema_state`, `schema_migrations`, `store_backfills` track state.
  - Features used: advisory locks, `LISTEN/NOTIFY`, `FOR UPDATE` CTE claims with `make_interval`, `now()` lease clocks, array columns (`task_ids`), `ANY($1)`.
  - Change bus: `pg_notify('artex_changes', json)` per successful mutating tool call; a dedicated `pgx.Connect` connection LISTENs in `--web` processes (`store/notify.go`). Payload < 8000 bytes.
- Failure: startup exits on ping, lock, schema, migration, or backfill error. Runtime errors surface as tool error results. LISTEN reconnects with backoff. See /docs/operations/OPERATIONAL_FAILURE_GRAPH.md.
- Contract risk:
  - Only PostgreSQL 16 is exercised (compose, CI). Behavior on older or managed variants (no `CREATE DATABASE` rights, poolers) is untested. PgBouncer in transaction mode breaks `LISTEN` and session advisory locks (inferred from PG semantics).
  - The `store` package imports `tools` for its types (`var _ tools.Store = (*Store)(nil)`), so schema-facing types live in the tool layer. A tool type change is a persistence change. See /docs/architecture/DEPENDENCY_GRAPH.md.
  - `schema.sql` re-execution can deadlock with live sessions (`store/store.go:163`).
  - pgx v5 major upgrade would touch both the stdlib path and the raw LISTEN connection.

## SQLite traffic index

- Purpose: local store of captured HTTP exchanges, full-text index, and metadata for `traffic_*` tools.
- Contract: `<data>/traffic/_index/index.sqlite`, opened with `_pragma=busy_timeout(5000)` and `journal_mode(WAL)` (`traffic/traffic.go:351-355`). Bodies ≤ 256 KiB inline, larger ones content-addressed under `_blobs/`. `auto_vacuum=incremental` only on new files. A trigram FTS index; if unavailable, body search is disabled with a Warn. `artex-cc health --data` reads it read-only.
- Failure: open/init errors are fatal with `--proxy`; write errors drop the exchange and log Error.
- Contract risk: modernc.org/sqlite is a transpiled SQLite; FTS5 trigram availability depends on its build. Multiple `serve` processes sharing one data directory share the file through WAL; network filesystems are unsafe. Old indexes never shrink until compacted.

## go-mitmproxy

- Purpose: recording MITM proxy on `--proxy ADDR` that captures traffic from the agent's tools.
- Contract (`traffic/traffic.go:365-401`):
  - `mproxy.NewProxy{Addr, SslInsecure: true, CaRootPath: <data>/traffic/_ca}`. It reads or creates `mitmproxy-ca.pem` / `mitmproxy-ca-cert.pem` there; ARTEX's `init` pre-generates a compatible pair (`cmd/artex-cc/cert.go`) and chmods the key 0600 after open.
  - `SetUpstreamProxy` returns nil (direct dial) unless an egress proxy is set, overriding `HTTP_PROXY` from the environment.
  - `SetShouldInterceptRule`: MITM everything except hosts in passthrough after a failed MITM.
  - Addon `sink` records each flow. ARTEX also implements SOCKS5, raw TCP/UDP and transparent (Linux) capture around it (`traffic/socks5.go`, `raw_tcp.go`, `transparent_linux.go`).
- Failure: `Start()` errors (port conflict) are logged, not fatal. MITM handshake failures fall back to passthrough (unrecorded).
- Contract risk:
  - `SslInsecure: true` means upstream certificates are never verified. Intended for pentesting, but a network attacker between ARTEX and the target is invisible.
  - ARTEX depends on go-mitmproxy's CA file names and on it not exposing its listener (port 0 is resolved by ARTEX first). A rename or listener change upstream breaks CA trust or `ProxyAddr`.
  - go-mitmproxy writes the CA key world-readable by default; ARTEX's chmod is the only mitigation. A future version that rewrites the key on open would reopen that exposure.
  - Pulls in `sirupsen/logrus` and `gorilla/websocket` (indirect); its logs bypass slog.

## mcp-go and MCP clients

- Purpose: MCP server implementation; clients (Claude Code first, others per `site/src/content/docs/docs/mcp-clients.md`) call ARTEX tools.
- Contract:
  - Transports: stdio (`ServeStdio`) and streamable HTTP at `/mcp` (`server.NewStreamableHTTPServer`, `mcpserver/transport_http.go`). Tool capabilities with `listChanged=false` (`mcpserver/server.go:98`).
  - Tools are converted with raw JSON Schema and a `readOnlyHint` annotation (`mcpserver/handler.go` `convertTool`).
  - Auth for HTTP: bearer (`ARTEX_MCP_TOKEN` or generated with `--web`), optional `X-Artex-Identity` signed token (`identity/`), and the DNS-rebinding Host check.
  - A `pentest guide` resource with engagement context (`mcpserver/server.go:218`).
  - Code anticipates MCP HTTP protocol `2026-07-28`, where clients have no session; claims then need `owner` or an identity token (`tools/claim.go:48`).
- Failure: malformed arguments produce `invalid arguments` error results. Session loss on restart drops claim ownership unless identity or `owner` is used.
- Contract risk:
  - mcp-go is pre-1.x-stable in practice; session ID format is matched by regex in `mcpserver/redact_log.go:13`. A format change silently disables session-ID redaction in logs.
  - `switch_engagement` re-adds every tool at runtime with `listChanged=false`; clients that cache the tool list keep stale descriptions (inferred).
  - Plugin tools share the namespace with built-ins; a colliding name overrides a built-in if mcp-go replaces on `AddTool` (inferred).

## claude CLI and the Anthropic API (indirect)

- Purpose: the LLM. ARTEX never calls Anthropic itself. Two integrations launch `claude`:
  1. Web chat runner (`api/chat_runner.go`): `claude -p --output-format stream-json --input-format stream-json --mcp-config <file> --strict-mcp-config --allowedTools mcp__artex__*`, plus optional `--model`, `--agent`, `--resume`, `--effort`, `--system-prompt`, `--append-system-prompt`. Working directory = data dir. Environment = server environment plus runner additions. Max 5 concurrent conversations.
  2. Eval runner (`eval/cmd/eval-runner`), which launches `claude` with `--dangerously-skip-permissions`.
- Contract: newline-delimited stream-json on stdout, parsed by `parseClaudeLine` (`api/chat_runner.go:561`) for session ID, assistant text, tool use, and `result` usage (tokens, `cost_usd`, `duration_ms`, `num_turns`). Lines up to 16 MiB. Unparseable lines are skipped at Debug.
- Failure: missing binary → 503; non-zero exit → stderr shown as a chat error event; no retry.
- Contract risk (high):
  - The stream-json schema belongs to Claude Code and is unversioned from ARTEX's side. Docker installs `@latest` on every build. A field rename silently zeroes usage tracking or drops messages.
  - Flag set (`--strict-mcp-config`, `--allowedTools`, `--effort`, `--agent`) must exist in the installed CLI version; an older CLI fails at start.
  - `--allowedTools mcp__artex__*` assumes the server name `artex` (`builtinMCPName`, `api/mcp_config.go:15`).
  - Authentication is whatever the `claude` CLI holds for the server's user (host `~/.claude`, mounted read-write in Docker). Model choice, cost, and data residency follow that account.
  - Detail: /docs/ai/LLM_ARCHITECTURE.md.

## Scanner output formats (`ingest/`)

The model passes scanner output as a string to `ingest_scanner_output` (`scanner`: `nmap`, `nuclei`, `httpx`, `ffuf`) or `ingest_masscan` (`format`: `xml`, `json`) (`tools/ingest_tools.go`). ARTEX never runs the scanners itself.

| Scanner | Accepted format | Fields read | Bad input behavior | Source |
|---|---|---|---|---|
| nmap | XML (`<nmaprun>`) or greppable (`-oG`, lines starting `Host:`) | address/addrtype, hostnames, port protocol/portid/state, service name/product/version | XML error returned; greppable non-`Host:` lines skipped | `ingest/nmap.go` |
| nuclei | JSONL | `template-id`, `info.{name,severity,description,tags[]}`, `host`, `matched-at`, `extracted-results`, `matcher-name` | Unparseable lines skipped silently | `ingest/nuclei.go` |
| httpx | JSONL | `url`, `status_code`, `content_length`, `title`, `tech[]`, `webserver`, `host`, `port` (string), `scheme` | Unparseable lines skipped silently | `ingest/httpx.go` |
| ffuf | single JSON (`-of json`) | `results[].{status,length,url}`, `config.{url,method}` | Parse error or `no results found` returned | `ingest/ffuf.go` |
| masscan | XML (nmap-compatible) or JSON list | `ip`, `ports[].{port,proto,status,service.name}` | Error returned | `ingest/masscan.go` |

- No version detection. The Docker image ships nuclei 3.3.7 and ffuf 2.1.0; formats from those versions are the de facto contract (inferred).
- Contract risk: a field type change (for example httpx `port` as number, or nuclei `tags` as a comma string as in older nuclei) makes `json.Unmarshal` fail and the line is skipped with no error, so ingest reports zero results. Ingest does not scope-check imported hosts.

## DNS / HTTP / TLS enrichment (`enrich/`)

- Purpose: `enrich_domain`, `enrich_ip`, `enrich_service` tools (`tools/enrich_tools.go`) gather DNS records, reverse DNS, an HTTP fingerprint, and TLS certificate facts.
- Contract: system resolver (`net.DefaultResolver`); HTTP client with 5 s dial, 5 s TLS handshake, 10 s total, `InsecureSkipVerify: true`, up to 5 redirects, User-Agent `Mozilla/5.0 (compatible; enricher/1.0)` (`enrich/enrich.go:167-196`). The input host is scope-checked with `store.IsInScope` before probing.
- Failure: probe errors become facts (`HTTP probe failed: ...`), not tool errors.
- Contract risk: requests go direct, not through the recording proxy and not through `egress/`, so they are neither recorded nor paced. Redirect targets are followed without a scope check; an in-scope host can redirect the probe to an out-of-scope host (up to 5 hops). DNS uses the host resolver, so results depend on the operator's network.

## Egress governor (`egress/`)

- Purpose (per its package comment): noise profiles (`off`, `quiet`, `balanced`, `aggressive`) for per-host token buckets, jitter, concurrency caps, 429/503 backoff, GET coalescing and caching; env `ARTEX_NOISE_PROFILE`, `ARTEX_TARGET_USER_AGENT`; a proxy pacing marker for shell commands.
- Contract: none in effect. No package imports `github.com/SREsAreHumanToo/ARTEX-CC/egress` on this branch (verified by grep). The "noise_profile setting", "WebFetch" and "http custom tools" it names do not exist in this repo.
- Risk: operators and docs may assume rate limiting exists. It does not. All target traffic from ARTEX code is unthrottled.

## Plugins

- Purpose: extend the tool catalog with external executables. User guide: `site/src/content/docs/docs/plugins.md`.
- Contract (`plugin/`):
  - Discovery at startup only: every non-directory file with any execute bit in `--plugin-dir` (default `~/.artex/plugins`) runs with `--manifest` (10 s timeout). Stdout MUST be a `Manifest` JSON `{name, description, version, tools:[{name, description, schema}]}`; `name` required.
  - Tools register as `<manifest.name>_<tool.name>`.
  - Invocation: the binary runs with no args, stdin = `{tool, input, config:{engagement:{id, exploration_id, name}, in_scope[], data_dir, proxy:{url, ca_cert}}}`; stdout = `{content:[{text}], is_error, assets[], facts[], findings[]}`, size-capped; 5 min timeout. Results persist through the active registry's `insert_assets`, `record_fact`, `report_finding` within 1 min.
  - Plugins inherit the server's environment (inferred: `cmd.Env` unset in `plugin/exec.go`).
- Failure: manifest failures skip that plugin; invocation failures become tool errors. `--no-plugins` disables all.
- Contract risk: no signature, ownership, or permission check on plugin files. Anyone who can write the plugin directory gets code execution as the server user at next start, with access to `ARTEX_PG` and `ARTEX_CREDENTIAL_KEY` in the environment. Schema is a plain JSON Schema passed through to MCP clients. Exact schemas: /docs/architecture/DATA_CONTRACTS.md.

## Targets

- Reached by: the recording proxy (client tools route through it), `traffic_replay` (scope-checked, `tools/traffic_tools.go:293`), `enrich_*`, `capture_command_output` (`sh -c` with a regex scope check, see /docs/ai/MODEL_GUARDRAILS.md), plugins, and the `claude` agent's own Bash tools outside ARTEX.
- Contract risk: target responses flow back to the model verbatim through `traffic_*` tools. That is an indirect prompt injection channel. See /docs/security/TRUST_BOUNDARIES.md.

## GitHub, Codecov, Homebrew, goreleaser

| System | Used for | Contract | Risk |
|---|---|---|---|
| GitHub Actions | CI, release, cask check, site | `.github/workflows/*.yml`, actions pinned by major tag, not SHA | A compromised or retagged action runs with `contents: write` (release) or Pages deploy rights. |
| GitHub Releases | Binaries, `.deb`, `checksums.txt` | goreleaser `release` section | Unsigned artifacts; checksum file is in the same release. |
| Homebrew tap `SREsAreHumanToo/homebrew-tap` | `brew install --cask` | goreleaser writes `Casks/artex-cc.rb` with `HOMEBREW_TAP_GITHUB_TOKEN` | Token leak lets an attacker change the cask. Cask removes macOS quarantine. |
| goreleaser | Build + publish | `goreleaser-action@v6` with `version: latest` | Unpinned goreleaser version; config is `version: 2` and can break on a major release. |
| Codecov | Coverage reports | `CODECOV_TOKEN`, `fail_ci_if_error: false` | Outage never fails CI; coverage gate is advisory on Codecov's side (`codecov.yml`). |
| govulncheck, golangci-lint | CI gates | `golang/govulncheck-action@v1`, `golangci-lint` v1.64.8 | New advisories can fail CI without code changes. |

Detail: /docs/operations/DEPLOYMENT.md.

## Docs site

- Astro + Starlight (`site/`), deployed to GitHub Pages at `https://artex-cc.com`. Build runs `go run ./cmd/artex-cc tools --json` to generate tool pages (`site/scripts/gen-tools.mjs`), builds the web UI demo, and link-checks with lychee.
- Third parties loaded by visitors: Cloudflare Web Analytics beacon (`site/src/analytics.mjs`).
- Contract risk: a broken `tools --json` output (or a `cmd/artex-cc` compile error) breaks the site build. External link rot fails PR builds only.

## Known gaps / uncertainties
- Exact mcp-go behavior on duplicate `AddTool` names and on runtime tool re-registration is inferred, not verified.
- Scanner version compatibility is inferred from the Docker-bundled versions; no fixtures pin specific scanner versions (not audited in `ingest/*_test.go`).
- PgBouncer / managed PostgreSQL compatibility is inferred from PostgreSQL semantics, not tested.
- Plugin environment inheritance is inferred from Go `exec` defaults.
- `mcp_servers.json` (web UI "MCP servers" CRUD in `api/mcp_config.go`) is stored but the chat runner passes `--strict-mcp-config` with only the built-in `artex` server; whether those entries are used anywhere is not traced.
