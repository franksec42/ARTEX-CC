# Dependency Graph

Parent document: /CLAUDE.md
Related documents:
- /docs/architecture/REPOSITORY_MAP.md
- /docs/architecture/MODULE_OWNERSHIP.md
- /docs/architecture/CHANGE_BLAST_RADIUS.md
- /docs/integrations/EXTERNAL_INTEGRATIONS.md

Read this when:
- You add an import and want to know if it creates a cycle or an inversion.
- You rename a tool, add a Store method, or add a registration call and need every place that must change with it.

Purpose:
- Show the internal package import graph, the important dependency chains, and coupling that the compiler does not catch.

Scope:
- Includes: Go package imports (from `go list`), external Go dependencies by package, string-keyed and duplicated coupling.
- Excludes: runtime call order (see /docs/architecture/CALL_GRAPH.md), external service behavior (see /docs/integrations/EXTERNAL_INTEGRATIONS.md).

## Internal import graph

Generated from `go list -f '{{.ImportPath}}: {{.Imports}}' ./...` (non-test imports).

```mermaid
flowchart TD
  CMD[cmd/artex-cc]
  EVAL[eval-runner]
  API[api]
  MCP[mcpserver]
  PLG[plugin]
  ST[store]
  TL[tools]
  TRF[traffic]
  RW[traffic/rewrite]
  HVM[traffic/hookvm]
  EVD[evidence]
  RPT[report]
  ING[ingest]
  ENR[enrich]
  ID[identity]
  CFG[config]
  FSP[internal/fsperm]
  WEB[web]
  EGR[egress]

  CMD --> API & MCP & PLG & ST & TL & TRF & EVD & ID & CFG & WEB
  EVAL --> ST & TL & ID
  API --> MCP & ST & TL & TRF & ID
  MCP --> TL & TRF & EVD & ID
  PLG --> TL
  ST --> TL
  TL --> TRF & EVD & RPT & ING & ENR
  TRF --> RW & HVM & FSP
  ID --> CFG
  CFG --> FSP
```

Leaf packages (no internal imports): `evidence`, `report`, `ingest`, `enrich`, `egress`, `traffic/rewrite`, `traffic/hookvm`, `internal/fsperm`, `web`. `egress` has no importer at all.

### External Go dependencies by package

| Package | External deps |
|---|---|
| `mcpserver` | `github.com/mark3labs/mcp-go` v1.6.0 (`mcp`, `server`) |
| `store` | `github.com/jackc/pgx/v5` (+ `stdlib`, `pgconn`), `golang.org/x/net/publicsuffix` |
| `traffic` | `github.com/lqqyt2423/go-mitmproxy` v1.9.5, `modernc.org/sqlite` |
| `cmd/artex-cc` | `pgx/v5/stdlib`, `modernc.org/sqlite` (health checks) |
| `api` | `github.com/google/uuid`, `golang.org/x/crypto/bcrypt` |
| `config` | `github.com/BurntSushi/toml` |
| `eval-runner` | `gopkg.in/yaml.v3` |

## Important chains

| Chain | Why it matters |
|---|---|
| `cmd → store → tools → traffic → go-mitmproxy` | The persistence package transitively links the proxy library. Any binary that imports `store` (including eval-runner) compiles `traffic`. |
| `store → tools` (inversion) | `store` imports `tools` for `tools.Store` and every domain type (`tools.Asset`, `tools.Finding`, `tools.ChangeCursor`, ...; 137 references in `store/*.go`). `tools` can therefore never import `store`. Changing a type in `tools/deps.go` changes the persistence layer. |
| `api → mcpserver → tools` | `api` imports `mcpserver` only for `IdentityHeader` (`api/chat_runner.go:168`), but that pulls the whole MCP stack into `api`. |
| `api → store` | `api` imports `store` for concrete types (`store.Task`, `store.CoverageStats`) used in type assertions (`api/tasks.go:17`, `api/coverage.go:15`). The interface boundary leaks. |
| `identity → config → internal/fsperm` | Identity key location and perms come from `config`. |

## Hidden coupling

The compiler does not catch any of these. Each one fails silently or at runtime.

### 1. `tools.Store` has five implementations that must agree

AGENTS.md says to update three places. The real count of full implementations is five:

| Implementation | File | Must implement every method? |
|---|---|---|
| Interface | `tools/deps.go:14` | n/a |
| Production | `store/store.go:26` (`var _ tools.Store = (*Store)(nil)`) | yes |
| Unit mock | `tools/tools_test.go:11` (`var _ Store = (*mockStore)(nil)` at line 266) | yes |
| Stateful mock | `tools/integration_test.go:34` `statefulMock` | yes |
| API mock | `api/api_test.go:18` `mockStore` (60 methods, passed as `tools.Store` at line 212) | yes |

Mocks in `mcpserver/engagement_test.go:20`, `mcpserver/claim_http_test.go:22`, `plugin/context_test.go:17`, `plugin/register_test.go:168` embed `tools.Store` and compile without changes, but panic with a nil-pointer if a test reaches an unimplemented method.

### 2. Registration sequence is duplicated in three places

The "build a registry for an engagement" sequence is written out three times:

| Site | Calls |
|---|---|
| `cmd/artex-cc/main.go:339-358` | `RegisterAll`, `RegisterEvidenceTools`, `RegisterTrafficTools` (if `--proxy`), then plugins |
| `mcpserver/switch.go:44-51` | `RegisterAll`, `RegisterEvidenceTools`, `RegisterTrafficTools` (no plugins) |
| `mcpserver/catalog.go:23-29` | `RegisterAll(nil…)`, `RegisterEvidenceTools(nil…)`, `RegisterTrafficTools(nil…)` |

A new `Register*Tools` that is not in `RegisterAll` MUST be added to all three, or it disappears after `switch_engagement` and from `artex-cc tools` / the site. `Catalog()` calls every registrar with `nil` store/deps, so a registrar MUST NOT dereference its dependencies at registration time.

### 3. Tool names are string keys in six places outside `tools/`

| Consumer | Location | Failure if a tool is renamed |
|---|---|---|
| SSE event map | `api/events.go:38` `changeEvents` | Falls back to the generic `refresh` event; UI still refreshes but loses toasts and targeted invalidation. |
| Web tool category | `api/tools_api.go:45` `categoryKeywords` (substring match on name) | Tool shows under the wrong category in the web Tools page. It ignores `tools.Tool.Category`. |
| Plugin persistence | `plugin/register.go:121,152,168` call `insert_assets`, `record_fact`, `report_finding` by name via `registry.Lookup` (`plugin/register.go:193`) and parses their JSON output | Plugin structured results stop persisting. Output shape changes break the parser too. |
| Eval scoring | `eval/cmd/eval-runner/coordination.go:724` `workTools`; name switch around lines 441-507 and 605 | Coordination metrics become wrong without any error. |
| Agent prompts | `mcpserver/server.go` `orchestrationGuide` (from line 259); `api/agents.go:76-99`; `api/llm_settings.go:101`; `eval/cmd/eval-runner/instances.go:100-115` | The model is told to call tools that do not exist. |
| Site generator | `site/src/data/tool-returns.json`, `site/src/data/tool-categories.json`, checked by `site/scripts/gen-tools.mjs:19-28` | Site build fails (this one is loud). |
| Web chat permission seeds | `api/intercept.go:72` (`mcp__artex__dismiss_finding`) | Rule stops matching. |

Two of these are already stale:

- `api/agents.go:90`: the "Recon Specialist" preset allows `mcp__artex__insert_asset`. The tool is `insert_assets`. The prompt on line 88 also says `insert_asset`.
- `api/llm_settings.go:101`: the default global system prompt names `insert_asset` and `insert_finding`. Neither exists; the tools are `insert_assets` and `report_finding`.

### 4. MCP server name `artex` is a key in five places

The `mcp__artex__` prefix the web UI and permission rules rely on comes from the server key `artex` in generated MCP configs: `api/mcp_config.go:15` `builtinMCPName`, `cmd/artex-cc/identity.go:177`, `cmd/artex-cc/main.go:635/647` (printed snippets), `eval/cmd/eval-runner/instances.go:181`. Consumers of the prefix: `api/chat_runner.go:271` (`--allowedTools mcp__artex__*`), `api/tools_api.go` `toolCategory`, `api/intercept.go:72-73`, `web/src/components/chat/tools/ArtexToolCard.tsx:6`, `web/src/components/chat/tools/index.tsx:16`, `web/src/pages/Commands.tsx:19`.

### 5. SSE event names are shared between Go and TypeScript

`api/events.go:26-34` defines event names. `web/src/hooks/useSSERefresh.ts:35-49` maps them to React Query keys. No shared schema. Renaming an event silently stops UI refresh for that kind.

### 6. Raw SQL outside `store`

`store.Store` embeds `*sql.DB` (`store/store.go:37`), so anything holding it can query directly:

- `api/findings.go:30` and `api/assets.go:62` assert `a.store.(dbQuerier)` and query `findings` joined to `tasks` with column names hard-coded.
- `api/tasks.go:59,74` and `api/coverage.go:19` assert to `taskGetter` / `coverageStatter` (methods on `store.Store` not on `tools.Store`).
- `cmd/artex-cc/health.go:88-110` queries `schema_migrations` and `tasks`.

A schema change in `store/` can break these without any compile error. With a mock store the assertions fail and the handlers return empty results, so API tests do not catch it.

### 7. Plugin tool names can shadow built-ins

Plugin tools are named `<manifest name>_<tool name>` (`plugin/register.go:33`) with no collision check. They are appended to the same registry after built-ins, and mcp-go `AddTools` overwrites by name (`maps.Copy`, mcp-go v1.6.0 `server/server.go:1119`). A plugin named `graph` with a tool `overview` replaces `graph_overview` for MCP clients, while `registry.Lookup` (first match) still returns the built-in for plugin persistence.

### 8. Process-global state set from `main`

`tools.IntentLease`, `tools.RequireIdentity`, and the owner labeler are package variables (`tools/claim.go:26`) set in `cmd/artex-cc/main.go:319-337`. `api.Handler()` replaces the global slog default (`api/logs.go:201`). Tests and any second server in the same process share them.

### 9. Web engagement does not follow `switch_engagement`

`api.New` binds `taskID`/`explorationID` once (`cmd/artex-cc/main.go:424`), and the change listener filters on the startup exploration (`cmd/artex-cc/main.go:441`). After an MCP client calls `switch_engagement`, the web UI keeps showing the original engagement. Inferred as intended or unhandled; not documented.

## Known gaps / uncertainties
- The import graph excludes test-only imports.
- `go list` output was used for edges; build-tagged files (`transparent_linux.go`, `proc_windows.go`, `procgroup_*.go`) were not checked for extra imports.
- Point 9 behavior was read from wiring only; no test was found that asserts either way.
