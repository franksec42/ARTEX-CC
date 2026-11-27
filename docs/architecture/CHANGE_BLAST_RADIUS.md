# Change Blast Radius

Parent document: /CLAUDE.md
Related documents:
- /docs/architecture/DEPENDENCY_GRAPH.md
- /docs/architecture/REPOSITORY_MAP.md
- /docs/architecture/DATA_CONTRACTS.md
- /docs/development/SAFE_CHANGE_ZONES.md
- /docs/development/TESTING_STRATEGY.md

Read this when:
- You are planning a change and need to know how far it reaches and what can break silently.
- You are reviewing a PR that touches `tools/`, `store/`, `mcpserver/`, or `api/`.

Purpose:
- Rank modules by change impact and list direct effects, indirect effects, schema risk, and integration risk for each.

Scope:
- Includes: per-module impact, ranked table, change-type checklist.
- Excludes: which areas are safe to edit and mandatory pre-merge checks (see /docs/development/SAFE_CHANGE_ZONES.md), test commands (see /docs/development/TESTING_STRATEGY.md), coupling detail (see /docs/architecture/DEPENDENCY_GRAPH.md).

## Ranking

Score is a judgment from fan-in, persistence impact, and how much breaks silently. 5 = highest.

| Rank | Module | Impact | Silent-break risk | Why |
|---|---|---|---|---|
| 1 | `tools/deps.go` (`tools.Store` + domain types) | 5 | Medium | Imported by `store`, `api`, `plugin`, `mcpserver`, eval-runner. Five full implementations must change together. Types are the JSON output the model and UI read. |
| 2 | `store/schema.sql`, `store/migrations/` | 5 | High | Every tool and web page reads these tables. Raw SQL in `api` and `cmd/health` bypasses the interface. Bad migrations block startup for every process on the DB. No downgrade path. |
| 3 | Tool names, schemas, output JSON (`tools/*_tools.go`) | 5 | High | Public contract with the model, plus string-keyed consumers in `api`, `plugin`, eval-runner, prompts, web, site. |
| 4 | `mcpserver` (`handler.go`, `server.go`, `identity.go`, `switch.go`) | 4 | Medium | Every MCP call. The orchestration guide text steers every agent. Identity middleware gates claims. |
| 5 | `cmd/artex-cc/main.go` `cmdServe` | 4 | Medium | Startup order, auth wrapping, registration, background goroutines. Mistakes expose `/mcp` or drop tools. |
| 6 | `store` query logic (`exploration.go`, `findings.go`, `changes.go`, `scope.go`) | 4 | High | Claims, dedupe, scope decisions, change feed. Wrong SQL gives wrong answers, not errors. |
| 7 | `api/chat_runner.go`, `api/agents.go`, `api/llm_settings.go` | 3 | High | Controls how `claude` is launched (flags, tool allowlist, env, prompts). Errors show up as agent behavior, not failures. |
| 8 | `traffic` | 3 | Medium | All captured traffic; SQLite schema migrated in code. Only active with `--proxy`. |
| 9 | `api` REST + `api/events.go` + `web/src` | 3 | Medium | UI only, but event names and JSON shapes are shared with TypeScript by convention. |
| 10 | `identity`, `config` | 3 | Low | Key/token format change revokes all tokens or breaks `.artex.json` load. Loud failures. |
| 11 | `plugin` | 2 | Medium | Third-party executables depend on manifest and invocation JSON. |
| 12 | `evidence`, `report`, `ingest`, `enrich` | 2 | Low | Leaf packages behind one tool category each. |
| 13 | `traffic/rewrite`, `traffic/hookvm` | 2 | Medium | Only active when rules/hooks are set. `hookvm` validator is a security boundary. |
| 14 | `eval/`, `site/`, `scripts/`, `examples/` | 1 | Low | No runtime effect on `artex-cc serve`. Site build fails loudly on tool drift. |
| 15 | `egress` | 1 | Low | Not imported anywhere in this repo. |

## Per-module detail

### `tools.Store` interface and domain types (`tools/deps.go`)

- Direct: `store` (implements), `tools/tools_test.go` `mockStore`, `tools/integration_test.go` `statefulMock`, `api/api_test.go` `mockStore` (all must compile).
- Indirect: `api` handlers and React pages that render these types as JSON; eval-runner scoring (`coordination.go` reads `tools.Edge`, findings).
- Schema risk: adding a field usually needs a column and a migration.
- Integration risk: JSON field renames change what the model sees in tool output and what the web UI parses.
- MUST: update all five implementations (DEPENDENCY_GRAPH "Hidden coupling" 1). AGENTS.md lists three.

### Schema and migrations (`store/`)

- Direct: `store` queries; `store.Open` on every `serve`, `init`, eval-runner start.
- Indirect: raw SQL in `api/findings.go:34`, `api/assets.go:69`, `cmd/artex-cc/health.go:88-110`. These are not compiled against the schema.
- Schema risk (blunt):
  - Editing a shipped migration file stops every server: "checksum changed" (`store/store.go:301`).
  - A new migration ships one-way. Older binaries refuse the DB: "applied but missing from this binary" (`store/store.go:296`). Shared DBs MUST upgrade all `artex-cc` processes together.
  - `schema.sql` re-runs whenever its checksum changes (`store/store.go` `applySchema`), so every statement MUST be idempotent. Its DDL takes table locks; the code comment warns it can deadlock with live traffic from another process.
  - Migrations run under a PostgreSQL advisory lock (`store/store.go:34`, `withSchemaMigrationLock`), so concurrent starts serialize rather than race.
- Integration risk: eval-runner and any second server on the same DB.

### Tool contract (`tools/*_tools.go`)

- Direct: MCP clients (the model), `mcpserver.Catalog`, `artex-cc tools`.
- Indirect, silent: `api/events.go` event map, `api/tools_api.go` categories, `plugin/register.go` persistence by name, eval-runner `workTools`, prompts in `mcpserver/server.go`, `api/agents.go`, `api/llm_settings.go`, `eval/cmd/eval-runner/instances.go`.
- Indirect, loud: `site/scripts/gen-tools.mjs` build check.
- Integration risk: renaming a tool breaks running agents mid-engagement and any saved prompts or skills users wrote. Two prompts already reference nonexistent tools (`insert_asset`, `insert_finding` in `api/agents.go:88-90`, `api/llm_settings.go:101`).
- Changing `ReadOnly` changes whether the call triggers change notifications (`mcpserver/handler.go:54`).
- A new registrar MUST tolerate `nil` dependencies, because `mcpserver.Catalog` calls it with `nil` (`mcpserver/catalog.go:24-29`).

### `mcpserver`

- Direct: every tool call goes through `makeHandlerWithNotifier`.
- Indirect: web SSE and cross-process `LISTEN` consumers depend on the notifier being called for mutating tools.
- `orchestrationGuide` (`server.go` from line 259) is the main agent instruction text. Wording changes alter multi-agent coordination behavior. Treat edits as prompt changes (see /docs/ai/PROMPTS.md).
- `IdentityMiddleware` returns 400, not 401/403, on purpose (comment at `identity.go:40-45`). Changing the status code breaks Claude Code clients.
- `switch.go` MUST stay in sync with registration in `cmd/artex-cc/main.go`. It already omits plugins (they stay registered on the mcp-go server from startup and resolve the active engagement through `srv.ActiveRegistry`, `cmd/artex-cc/main.go:385`).

### `cmd/artex-cc` `cmdServe`

- Direct: startup and shutdown.
- Risk points:
  - Auth wrapping order. `listenMiddleware` relies on `ServeHTTP` wrapping order so bearer auth runs first (`main.go:187-195`). Reordering exposes `/mcp` without auth on non-loopback listeners.
  - `mcpListenToken` (`main.go:146`) refuses non-loopback `--listen` without `ARTEX_MCP_TOKEN`. Loosening it exposes every tool, including `capture_command_output`, to the network.
  - Registration calls here must mirror `mcpserver/switch.go` and `mcpserver/catalog.go`.
  - The change listener only starts with `--web` (`main.go:440-445`).

### `store` query logic

- Direct: tool results.
- Silent risk: claim leases, dedupe (`FindPotentialDuplicates`), scope matching (`IsInScope`), and change feed ordering (`ListChanges` cursor) return wrong data rather than errors. Multi-agent runs depend on these being exact.
- Requires `ARTEX_TEST_PG` to test; `go test ./...` without it skips store tests (see [/AGENTS.md](../../AGENTS.md)).

### `api` chat runner and AI settings

- Direct: `claude` child processes.
- Risk: the child inherits the server's full environment (`api/chat_runner.go:317`), which can include `ARTEX_PG`, `ARTEX_CREDENTIAL_KEY`, and `ARTEX_MCP_TOKEN`. Any change that widens the child's tool access (for example Bash) widens access to those secrets. See /docs/security/SECURITY_MODEL.md.
- `--allowedTools mcp__artex__*` is hard-coded (`chat_runner.go:271`). Agent preset `AllowedTools` and intercept rules are not applied by Go code (inferred).

### `traffic`

- Direct: traffic tools, `api/traffic.go`, `bind_finding_traffic`, plugins (receive proxy URL and CA path).
- Schema risk: the SQLite index is migrated in code (`traffic.go` `initIndex`, `ensureExchangeRewritesHookColumns`). Old capture directories must keep opening.
- Integration risk: go-mitmproxy upgrade changes TLS interception behavior.

### `api` REST, SSE, `web/src`

- Direct: browser UI.
- Silent risk: event names (`api/events.go:26-34`) vs `web/src/hooks/useSSERefresh.ts:35-49`; JSON shapes vs `web/src/lib/types.ts`. No generated client.
- `web/dist` must exist for `go build` (`web/embed.go` `//go:embed all:dist`).

## Change-type checklist

| Change | Also touch |
|---|---|
| New Store method | `tools/deps.go`, `store/*.go`, `tools/tools_test.go`, `tools/integration_test.go`, `api/api_test.go` |
| New column/table | `store/migrations/NNNN_*.sql` (append only), `store/schema.sql` if used for fresh installs, raw SQL in `api/` if affected |
| Rename/remove tool | `api/events.go`, `api/tools_api.go`, `plugin/register.go`, `eval/cmd/eval-runner/coordination.go`, prompts (`mcpserver/server.go`, `api/agents.go`, `api/llm_settings.go`, `eval/cmd/eval-runner/instances.go`), `site/src/data/*.json`, site docs, `web/src/demo/fixtures` |
| New tool category registrar outside `RegisterAll` | `cmd/artex-cc/main.go`, `mcpserver/switch.go`, `mcpserver/catalog.go`, `site/src/data/tool-categories.json` if new category |
| New SSE event | `api/events.go`, `web/src/hooks/useSSERefresh.ts` |
| New flag/env | `cmd/artex-cc/main.go`, `cmd/artex-cc/completion.go`, /docs/operations/RUNBOOK.md, site `configuration.md` |

## Known gaps / uncertainties
- Ranks are a judgment, not measured from incident data.
- Whether `schema.sql` is fully idempotent was not verified statement by statement.
- Prompt-reference staleness was checked only for literal tool names in Go source, not in `site/` or skills.
