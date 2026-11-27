# Repository Map

Parent document: /CLAUDE.md
Related documents:
- /docs/architecture/SYSTEM_OVERVIEW.md
- /docs/architecture/MODULE_OWNERSHIP.md
- /docs/architecture/DEPENDENCY_GRAPH.md
- /docs/architecture/CHANGE_BLAST_RADIUS.md
- /docs/development/LOCAL_DEVELOPMENT.md

Read this when:
- You need to find which directory holds some behavior.
- You are about to change a package and want to know what depends on it and where to start reading.

Purpose:
- One row per major directory: what it does, how it relates, what breaks if it changes, first file to read.

Scope:
- Includes: every Go package, `web/`, `site/`, `eval/`, `scripts/`, `examples/`.
- Excludes: contributor rules (build/test commands, Store-interface rule, tool registration rule): see [/AGENTS.md](../../AGENTS.md). Import edges and hidden coupling: see /docs/architecture/DEPENDENCY_GRAPH.md. Ranked change impact: see /docs/architecture/CHANGE_BLAST_RADIUS.md.

## Top-level layout

```
cmd/artex-cc/        CLI entry point and server wiring
mcpserver/           MCP protocol adapter (stdio, streamable HTTP), sessions, identity middleware
tools/               All built-in MCP tools + tools.Store interface + shared domain types
store/               PostgreSQL implementation of tools.Store, schema, migrations, LISTEN/NOTIFY
traffic/             Recording MITM proxy, SOCKS5, transparent mode, replay, HAR, SQLite index
  traffic/rewrite/   Rule-based request/response rewriting engine
  traffic/hookvm/    Restricted Go-expression evaluator for rewrite hooks
evidence/            File-based evidence store
report/              Markdown report generation and quality analysis
ingest/              Scanner output parsers
enrich/              DNS / HTTP enrichment
egress/              Outbound request governor (not imported by any package here)
identity/            Signed client identity tokens
config/              .artex.json, data-dir prep, identity and label keys
plugin/              Executable plugin discovery and invocation
internal/fsperm/     Owner-only file permission tightening
api/                 Web REST API, SSE hub, auth, chat runner (spawns claude)
web/                 Go embed of web/dist + React/Vite source in web/src
site/                Astro docs/marketing site (artex-cc.com)
eval/                Eval harness: eval-runner, scenarios, vulnapp, winforge
scripts/             Web e2e and screenshot harnesses
examples/            Example plugin
docs/                Plans and these architecture docs
```

## Package table

| Path | What it does | Relates to | What breaks if it changes | Start reading |
|---|---|---|---|---|
| `cmd/artex-cc` | Subcommands `serve`, `init`, `health`, `tools`, `identity`, `completion`, `version` (`main.go:46`). `cmdServe` wires config → store → registry → evidence → traffic → plugins → api → mcpserver → transport. Also bearer auth, DNS-rebinding guard, CA generation (`cert.go`). | Imports almost every package. | Startup order, flag/env semantics, auth wrapping of `/mcp`. Registration done here (traffic, evidence, plugins) is duplicated in `mcpserver/switch.go` and `mcpserver/catalog.go`. | `main.go` `cmdServe` (line 220) |
| `mcpserver` | Wraps `tools.Registry` in mcp-go. Converts each tool (`handler.go` `convertTool`), runs it, calls the change notifier for non-read-only tools. Adds `list_sessions`, `switch_engagement`, the orchestration-guide resource (`server.go:214`), identity middleware (`identity.go`), HTTP/stdio transports, `Catalog()`. | Imports `tools`, `traffic`, `evidence`, `identity`. Used by `cmd`, `api` (for `IdentityHeader`). | Every MCP client. The orchestration guide text (`server.go` `orchestrationGuide`) is the agent's operating manual; edits change agent behavior. | `server.go` `New`, `handler.go` |
| `tools` | All built-in tools grouped by category files; `Store` interface and domain types (`deps.go`); registry (`tool.go`); `RegisterAll` (`register.go`); claim lease and identity policy globals (`claim.go`). | Imports `enrich`, `evidence`, `ingest`, `report`, `traffic`. Imported by nearly everything, including `store`. | Tool names, schemas, and output JSON are a public contract with the model, the web UI, `api/events.go`, plugins, eval-runner, and the site generator. | `tool.go`, `deps.go`, then one category file |
| `store` | PostgreSQL adapter. `Open` creates the DB if missing, takes an advisory lock, applies `schema.sql` and embedded migrations (`store.go:49`). Implements `tools.Store`. Credential AES-GCM (`crypto.go`). Change publish/listen (`notify.go`). | Imports `tools` (types), pgx, publicsuffix. Used by `cmd`, `api` (type assertions), eval-runner. | Schema and query semantics for every tool. `Store` embeds `*sql.DB`, so `api` runs raw SQL through it. | `store.go`, `migrations/`, `exploration.go` |
| `store/migrations` | `0001`…`0008` SQL files, embedded and checksummed. | Applied by `store.Open`. | Editing an applied migration makes `store.Open` fail with "checksum changed" (`store/store.go:301`). An older binary on a newer DB fails with "applied but missing from this binary" (`store/store.go:296`): no downgrade. Out-of-order additions are refused (`store/store.go:309`). | Highest-numbered file |
| `traffic` | Recording proxy on `go-mitmproxy`. Captures flows to `traffic/_index/index.sqlite` and blobs. SOCKS5, raw TCP/UDP, transparent mode (Linux), replay, HAR export, archive, upstream proxy. | Imports `rewrite`, `hookvm`, `internal/fsperm`. Used by `tools`, `mcpserver`, `api`, `cmd`. | Traffic tools, web traffic pages, `bind_finding_traffic`. The SQLite schema is migrated in code (`traffic.go` `initIndex`, `ensureExchangeRewritesHookColumns`). | `traffic.go` `Open`, `record` |
| `traffic/rewrite` | Compiles and applies rewrite rules to flows; produces trace lines. | Used by `traffic`. | Every proxied request when rules are set. | `engine.go` |
| `traffic/hookvm` | Evaluates restricted Go expressions (`go/parser`) for tamper hooks; validates that hooks avoid I/O, time, randomness, goroutines. | Used by `traffic`. | Hook safety. A loosened validator lets hook code reach the host. | `validate.go`, `eval.go` |
| `evidence` | Writes evidence files under `<data>/evidence/<engagement>/` with sanitized names (`evidence.go:49`). | Used by `tools`, `mcpserver`, `cmd`. | Evidence tools, report attachments. | `evidence.go` |
| `report` | Builds the Markdown report and quality analysis from findings and target changes. | Used by `tools/report_tools.go`. | `generate_report` output. | `report.go` |
| `ingest` | Parses nmap, nuclei, httpx, ffuf, masscan output into assets/findings. | Used by `tools/ingest_tools.go`. | `ingest_*` tools. | `types.go`, then one parser |
| `enrich` | DNS lookups and HTTP probing. | Used by `tools/enrich_tools.go`. | `enrich_*` tools. Makes real outbound requests. | `enrich.go` |
| `egress` | Rate/concurrency governor with noise profiles. | No importer in this repo. | Nothing at runtime today (verified by grep). | `egress.go` header comment |
| `identity` | HMAC-signed identity tokens: issue, verify, rotate (`identity.go` `NewSigner`, `Verify`). | Imports `config` (key file). Used by `mcpserver`, `api`, `cmd`, eval-runner. | `X-Artex-Identity` verification, `--require-identity`, web chat claims. | `identity.go` |
| `config` | Load/save `.artex.json` (`config.go`), prepare data dir perms (`datadir.go`), identity key and owner label key (`identitykey.go`, `labelkey.go`). | Imports `internal/fsperm`, TOML. | `serve` fails with "failed to load engagement config" if `.artex.json` shape changes. | `config.go` |
| `plugin` | Discovers executables (`discovery.go`), runs them with JSON on stdin (`exec.go`), registers `<plugin>_<tool>` tools, persists structured results by calling `insert_assets` / `record_fact` / `report_finding` by name (`register.go`). | Imports `tools`. | Plugin contract; see site doc `site/src/content/docs/docs/plugins.md`. | `register.go`, `types.go` |
| `internal/fsperm` | Tightens permissions on files older versions left world-readable. | Used by `config`, `traffic`. | File-permission hardening. | `fsperm.go` |
| `api` | REST API under `/api/` (69 routes), auth (`auth.go`), same-origin write guard (`security.go`), SSE hub (`hub.go`, `events.go`), chat store and runner that spawns `claude` (`chat_runner.go`), agent presets, LLM settings, intercept rules, skills, workspace, logs. | Imports `tools`, `store` (types for type assertions), `traffic`, `identity`, `mcpserver`. | The React UI. The chat runner's CLI flags. | `api.go` `Handler`, `chat_runner.go` `Start` |
| `web` | `embed.go` embeds `web/dist` (`//go:embed all:dist`) and serves it as an SPA. `web/src` is the React app (pages in `web/src/pages`, API clients in `web/src/lib/api`, SSE invalidation in `web/src/hooks/useSSERefresh.ts`). | Go side imports nothing. TS side calls `/api/*`. | `go build` needs `web/dist` to exist (only `index.html` is committed). SSE event names must match `api/events.go`. | `embed.go`, `web/src/App.tsx` |
| `site` | Astro site. `site/scripts/gen-tools.mjs` runs `go run ./cmd/artex-cc tools --json` and fails if `site/src/data/tool-returns.json` names an unknown tool or a category is missing from `tool-categories.json`. | Depends on the tool catalog. | Renaming a tool or category breaks the site build. | `site/src/content/docs/docs/architecture.mdx`, `scripts/gen-tools.mjs` |
| `eval/cmd/eval-runner` | Starts `artex-cc serve`, issues identity tokens, launches N `claude` instances (`instances.go:339`, with `--dangerously-skip-permissions`), parses transcripts, scores via `store.Store` (`main.go:165`, `coordination.go`). | Imports `identity`, `store`, `tools`, yaml. | Eval scoring. Hard-codes tool names (`coordination.go:724` `workTools`, switch on tool names around line 441). | `eval/README.md`, `main.go` |
| `eval/scenarios` | YAML scenarios (dvwa, juice-shop, vulnapp, AD, winforge). | Read by eval-runner. | Eval runs. | any `.yml` |
| `eval/vulnapp`, `eval/winforge` | Deliberately vulnerable targets (vulnapp is its own Go module). | Targets for eval. | Eval baselines only. | `eval/vulnapp/main.go` |
| `scripts/web-e2e`, `scripts/web-screenshots` | Docker-compose harnesses that seed data and drive the web UI. | Use the REST API and fixtures. | E2E/screenshot jobs only. | `run.sh` in each |
| `examples/plugins` | `httpprobe.py` sample plugin. | Follows `plugin` manifest/invocation contract. | Docs examples. | `httpprobe.py` |
| `docs/` | Plans (`EVAL_PLAN.md`, `HTB_TEST_PLAN.md`, `MULTI_AGENT_EVAL_PLAN.md`, `CLIENT_IDENTITY_PLAN.md` historical) and these docs. | None at runtime. | Nothing at runtime. | /docs/architecture/SYSTEM_OVERVIEW.md |

## Where to start, by task

| Task | Read first |
|---|---|
| Add or change a tool | [/AGENTS.md](../../AGENTS.md) "Tool registration", then `tools/tool.go`, the category file, and the coupling list in /docs/architecture/DEPENDENCY_GRAPH.md |
| Add a Store method | [/AGENTS.md](../../AGENTS.md) "Key interfaces", then /docs/architecture/DEPENDENCY_GRAPH.md (more than three implementations exist) |
| Add a DB column/table | `store/schema.sql`, `store/migrations/`, /docs/architecture/DATA_CONTRACTS.md |
| Change startup or flags | `cmd/artex-cc/main.go` `cmdServe`, /docs/operations/RUNBOOK.md |
| Change web chat | `api/chat_runner.go`, /docs/ai/LLM_ARCHITECTURE.md |
| Change proxy capture | `traffic/traffic.go` `record`, `recordViews` |

## Known gaps / uncertainties
- `egress/` purpose in this repo is unclear: documented as a governor for WebFetch/http tools/enrich, but `enrich` does not import it.
- `scripts/` subdirectory contents were listed, not read in full.
