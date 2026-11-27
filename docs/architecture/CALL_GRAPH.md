# Call Graph

Parent document: /CLAUDE.md
Related documents:
- /docs/architecture/RUNTIME_FLOWS.md
- /docs/architecture/DEPENDENCY_GRAPH.md
- /docs/architecture/SERVICE_TOPOLOGY.md
- /docs/ai/LLM_ARCHITECTURE.md

Read this when:
- You need to know which functions run, in what order, from an entry point to the database or a child process.
- You are debugging where a request stops.

Purpose:
- Give the important runtime call paths from each entry point, with function names and file:line.

Scope:
- Includes: `serve` startup, MCP tool dispatch, change notification, web REST handlers, web chat runner, proxy capture, `init`, `tools`, `health`, eval-runner.
- Excludes: narrative step-by-step flows with failure handling (see /docs/architecture/RUNTIME_FLOWS.md), payload shapes (see /docs/architecture/DATA_CONTRACTS.md).

## Entry points

`cmd/artex-cc/main.go:42` `main` dispatches on `os.Args[1]`:

| Subcommand | Function | File |
|---|---|---|
| `serve` | `cmdServe` | `cmd/artex-cc/main.go:220` |
| `init` | `cmdInit` | `cmd/artex-cc/main.go:511` |
| `health` | `cmdHealth` → `runHealthChecks` | `cmd/artex-cc/health.go:30,54` |
| `tools` | `cmdTools` → `mcpserver.Catalog` | `cmd/artex-cc/tools.go:15`, `mcpserver/catalog.go:22` |
| `identity` | `cmdIdentity` | `cmd/artex-cc/identity.go` |
| `completion`, `version` | `cmdCompletion`, `cmdVersion` | `completion.go`, `main.go:716` |

Second binary: `eval/cmd/eval-runner/main.go` (see the last section).

## 1. `serve` startup

```mermaid
flowchart TD
  A[cmdServe main.go:220] --> B[flag + env resolution<br/>mcpListenToken, requireIdentity]
  B --> C[config.LoadEngagement main.go:288]
  C --> D[config.PrepareDataDir]
  D --> E[store.Open main.go:297]
  E --> E1[ensureDatabase]
  E --> E2[withSchemaMigrationLock<br/>applySchema + applyMigrations]
  E --> F[SetCredentialKey / BackfillAssetURLs]
  F --> G[tools globals: IntentLease,<br/>RequireIdentity, OwnerLabeler]
  G --> H[tools.NewRegistry + RegisterAll main.go:340]
  H --> I[evidence.NewStore + RegisterEvidenceTools]
  I --> J{--proxy?}
  J -- yes --> K[traffic.Open + go t.Start<br/>RegisterTrafficTools main.go:348-358]
  J -- no --> L
  K --> L{plugins enabled?}
  L -- yes --> M[plugin.DiscoverAndRegister main.go:387]
  L -- no --> N
  M --> N{--web?}
  N -- yes --> O[WriteMCPConfig, NewRunner,<br/>api.New main.go:403-425]
  N -- no --> P
  O --> P[mcpserver.New main.go:439<br/>with notifier]
  P --> Q{transport}
  Q -- stdio --> R[srv.ServeStdio]
  Q -- web --> S[go store.ListenChanges<br/>http.Server: /mcp /api/ /]
  Q -- listen --> T[srv.ServeHTTP<br/>identity + bearer + host guard]
```

Shutdown: `ctx` cancel (SIGINT/SIGTERM) → `httpServer.Shutdown` + `runner.StopAll` (web) → `shutdown` (`main.go:494`) → `t.Shutdown`, `t.Close`, `s.Close`.

## 2. MCP tool call dispatch

```mermaid
flowchart TD
  A[Client: tools/call] --> B{transport}
  B -- HTTP --> C[bearerAuth main.go:162]
  C --> D[IdentityMiddleware<br/>mcpserver/identity.go:46]
  D --> E[mcp-go StreamableHTTP]
  B -- stdio --> E2[mcp-go stdio]
  E --> F[makeHandlerWithNotifier<br/>mcpserver/handler.go:38]
  E2 --> F
  F --> G[tools.WithSessionID]
  G --> H[Tool.Run in tools/*_tools.go]
  H --> I[tools.Store method]
  I --> J[store.Store SQL -> PostgreSQL]
  H --> K[traffic / evidence / enrich /<br/>ingest / report]
  F --> L{!ReadOnly && success?}
  L -- yes --> M[notifier main.go:427]
  M --> N[api.NotifyChange<br/>if --web]
  M --> O[store.PublishChange<br/>pg_notify artex_changes]
```

Notes:
- Tool errors become `mcp.NewToolResultError`; the handler never returns a Go error to mcp-go (`mcpserver/handler.go:48-53`).
- The notifier runs inline, after the tool returns, with a 2 s timeout on `PublishChange`. A slow PostgreSQL adds up to 2 s to each mutating call.
- Plugin tools follow the same path; their `Run` is `plugin.makeHandler` (`plugin/register.go:54`) → `plugin.Exec` (subprocess) → `persistResults` → `registry.Lookup("insert_assets" | "record_fact" | "report_finding").Run`. Those nested calls do not trigger the notifier; the outer plugin tool does (as `refresh`).
- `switch_engagement` (`mcpserver/switch.go:24`) → `store.GetEngagement` → new registry → `s.addTool` for each tool under `engMu`.

## 3. Cross-process change fan-out (`--web` only)

```mermaid
flowchart LR
  A[Other artex-cc process<br/>notifier] --> B[(PostgreSQL<br/>NOTIFY artex_changes)]
  B --> C[store.ListenChanges<br/>store/notify.go:107]
  C --> D[Change.Relevant<br/>origin + exploration filter]
  D --> E[api.NotifyChange<br/>api/events.go]
  E --> F[250 ms batch<br/>flushChanges]
  F --> G[Hub.Publish]
  G --> H[SSE /api/events]
  H --> I[useSSERefresh.ts<br/>invalidate queries]
```

## 4. Web REST request

```mermaid
flowchart TD
  A[Browser /api/...] --> B[loopbackHostOnly main.go:201]
  B --> C[api.SecurityHeaders]
  C --> D[ServeMux webHandler main.go:212]
  D --> E[sameOriginWrites<br/>api/security.go]
  E --> F[authMiddleware<br/>api/auth.go]
  F --> G[resource handler<br/>e.g. api/findings.go]
  G --> H[tools.Store methods]
  G --> I[type assertions: dbQuerier,<br/>taskGetter, coverageStatter]
  I --> J[raw SQL on store.DB]
  G --> K[traffic.Traffic reads]
  G --> L[FileStore JSON files]
```

Write endpoints that change engagement data (for example `POST /api/findings/{id}/dismiss`) call the store directly and do not go through MCP tools.

## 5. Web chat runner

```mermaid
flowchart TD
  A[POST /api/conversations/id/messages<br/>api/chat.go:146] --> B{process running?}
  B -- no --> C[Runner.Start<br/>api/chat_runner.go:212]
  C --> D[conversationMCPConfig<br/>per-conversation identity token]
  D --> E[exec.CommandContext claude -p<br/>stream-json, --mcp-config,<br/>--allowedTools mcp__artex__*<br/>chat_runner.go:315]
  E --> F[go pump chat_runner.go:349]
  B -- yes --> G[Runner.Send: write JSON line to stdin]
  C --> G
  F --> H[handleLine -> emit -> ChatStore.AppendEvent]
  H --> I[Hub.Publish conversation topic]
  I --> J[SSE /api/conversations/id/stream]
  E -. MCP over HTTP with bearer +<br/>X-Artex-Identity .-> K[/mcp on same server/]
```

The child runs with `cmd.Dir = dataDir` and the parent's full environment plus overrides (`api/chat_runner.go:316-317`). CLI flags and prompt assembly: /docs/ai/LLM_ARCHITECTURE.md.

## 6. Proxy capture

```mermaid
flowchart TD
  A[Client traffic -> :proxy port] --> B[go-mitmproxy<br/>traffic.Open traffic.go:321]
  B --> C[rewrite engine / hookvm<br/>rewrite_flow.go, rewrite_hooks.go]
  C --> D[upstream: direct or<br/>SetUpstreamProxy]
  D --> E[sink addon -> Traffic.record<br/>traffic.go:706]
  E --> F[recordViews traffic.go:753]
  F --> G[spill bodies to blobs<br/>traffic.go:903]
  F --> H[(SQLite _index/index.sqlite)]
  I[traffic_* tools / api/traffic.go] --> H
  I --> G
```

SOCKS5 (`traffic/socks5.go`, `socks5_udp.go`), raw TCP/UDP (`raw_tcp.go`, `raw_udp.go`) and transparent mode (`transparent.go`, Linux only) feed the same store. Traffic capture does not touch PostgreSQL; `bind_finding_traffic` links a snapshot id into PostgreSQL (`tools.Store.BindFindingTraffic`).

## 7. Other entry points

| Entry | Path |
|---|---|
| `init` | `cmdInit` → `store.Open` → `config.PrepareDataDir` → `generateCA` (`cert.go:16`) → `store.CreateEngagement` (`store/store.go:90`) → `config.SaveEngagement` → `printMCPSnippets`. On save failure it calls `DeleteEngagement` to roll back. |
| `tools` | `cmdTools` → `mcpserver.Catalog` → registrars with `nil` deps → JSON/text. Used by `site/scripts/gen-tools.mjs` and eval-runner (`coordination.go:1282`). |
| `health` | `runHealthChecks` → `sql.Open("pgx")` → `SELECT` on `schema_migrations`, `tasks` → `checkTrafficDB` (SQLite). |
| eval-runner | `main` → `store.Open` (`main.go:165`) → start `artex-cc serve --listen` (`instances.go:401`) → `identity.NewSigner` (`instances.go:206`) → N × `claude` (`instances.go:339`) → `score` / `scoreRun` reading the DB through `store.Store`. |

## Known gaps / uncertainties
- mcp-go internals between the transport and `makeHandlerWithNotifier` are summarized, not traced.
- `cmdIdentity` subcommands were not traced.
- The proxy hook order (rewrite before or after upstream response) is summarized from file names; see `traffic/rewrite_flow.go` for exact order.
