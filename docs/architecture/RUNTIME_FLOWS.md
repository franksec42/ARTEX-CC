# Runtime Flows

Parent document: /CLAUDE.md
Related documents:
- /docs/architecture/SYSTEM_OVERVIEW.md
- /docs/architecture/CALL_GRAPH.md
- /docs/architecture/DATA_CONTRACTS.md
- /docs/architecture/DATA_LINEAGE.md
- /docs/architecture/SERVICE_TOPOLOGY.md
- /docs/architecture/RUNTIME_DEPENDENCY_TREE.md
- /docs/ai/LLM_ARCHITECTURE.md
- /docs/ai/AGENT_WORKFLOWS.md

Read this when:
- You change `cmd/artex-cc/main.go`, a transport, the tool handler wrapper, claims, the proxy, the web chat runner, ingest, report or export code.
- You debug "what happens, in what order" for startup, a tool call or a chat turn.
- You need the exact function that owns a step before editing it.

Purpose:
- Step-by-step runtime flows with `file:function` references and sequence diagrams.

Scope:
- Includes: `init`, `serve` startup, change propagation, MCP tool call (stdio and HTTP), intent claim/lease, proxy capture, replay, web chat, scanner ingest, plugin call, report, export/import, shutdown.
- Excludes: table/payload shapes (see /docs/architecture/DATA_CONTRACTS.md), entity lineage (see /docs/architecture/DATA_LINEAGE.md), claude CLI flags and prompts (see /docs/ai/LLM_ARCHITECTURE.md, /docs/ai/PROMPTS.md), operator commands (see /docs/operations/RUNBOOK.md).

## Flow index

| # | Flow | Entry point | Main owner |
|---|---|---|---|
| 1 | Engagement init | `artex-cc init` | `cmd/artex-cc/main.go:cmdInit` |
| 2 | Server startup | `artex-cc serve` | `cmd/artex-cc/main.go:cmdServe` |
| 3 | Cross-process change propagation | any mutating tool | `store/notify.go` |
| 4 | MCP tool call | MCP `tools/call` | `mcpserver/handler.go:makeHandlerWithNotifier` |
| 5 | Intent claim and lease | `start_intent` | `tools/claim.go`, `store/exploration.go:ClaimIntent` |
| 6 | Proxy capture | HTTP(S) through `--proxy` | `traffic/traffic.go`, `traffic/rewrite_flow.go` |
| 7 | Traffic replay | `traffic_replay` tool | `tools/traffic_tools.go`, `traffic/replay.go:Replay` |
| 8 | Web chat turn | `POST /api/conversations/{id}/messages` | `api/chat.go`, `api/chat_runner.go` |
| 9 | Scanner ingest | `ingest_scanner_output`, `ingest_masscan` | `tools/ingest_tools.go`, `ingest/` |
| 10 | Plugin tool call | `<plugin>_<tool>` | `plugin/register.go`, `plugin/exec.go` |
| 11 | Report generation | `generate_report` | `tools/report_tools.go`, `report/report.go:Markdown` |
| 12 | Export / import | `export_engagement`, `import_engagement` | `tools/export_tools.go`, `store/export.go` |
| 13 | Shutdown | SIGINT/SIGTERM | `cmd/artex-cc/main.go:shutdown` |

## 1. Engagement init

`cmd/artex-cc/main.go:cmdInit` (line 511).

1. Parse flags `--pg`, `--goal`, `--description`, `--data` (default `.`), `--dry-run`, `--format text|json`.
2. `resolvePG` takes `--pg`, else `ARTEX_PG`. Empty aborts with exit 1.
3. `--dry-run` goes to `cmdInitDryRun` (line 666): it only stats files and prints planned actions. It does not touch PostgreSQL.
4. `store.Open` (`store/store.go:49`): best-effort `ensureDatabase` (creates the database through the `postgres` admin DB; errors are discarded), ping, then schema + migrations under a PG advisory lock. Failure exits 1.
5. `config.PrepareDataDir` (`config/datadir.go:49`): creates the data dir `0711` if missing; tightens ARTEX-owned paths once and writes `.perms-tightened`.
6. `generateCA` (`cmd/artex-cc/cert.go:16`): writes `traffic/_ca/mitmproxy-ca.pem` (key) and `mitmproxy-ca-cert.pem` if the key is absent. Failure only warns.
7. `Store.CreateEngagement` (`store/store.go:90`): inserts `explorations`, then `tasks`, then a root `fact` node with state `origin`.
8. `config.SaveEngagement` writes `.artex.json` (`0600`). On failure it calls `DeleteEngagement` to roll back the DB rows and exits 1.
9. Print IDs, CA trust commands, and MCP config snippets. `printMCPSnippets` redacts the DSN password via `store.RedactDSN`.

```mermaid
sequenceDiagram
    participant Op as Operator
    participant Init as cmdInit
    participant PG as PostgreSQL
    participant FS as Data dir
    Op->>Init: artex-cc init --pg --goal
    Init->>PG: ensureDatabase (best effort)
    Init->>PG: ping, advisory lock, schema.sql, migrations
    Init->>FS: PrepareDataDir (0711, tighten once)
    Init->>FS: generateCA traffic/_ca (warn on fail)
    Init->>PG: CreateEngagement (exploration, task, root node)
    Init->>FS: SaveEngagement .artex.json (0600)
    alt save failed
        Init->>PG: DeleteEngagement
    end
    Init-->>Op: IDs, CA trust steps, MCP snippets
```

## 2. Server startup

`cmd/artex-cc/main.go:cmdServe` (line 220). Order matters: each step below runs only if every earlier step succeeded. Abort conditions are listed in /docs/architecture/RUNTIME_DEPENDENCY_TREE.md.

| Step | Code | Effect |
|---|---|---|
| 1 | flag parse; `ARTEX_CLAUDE_BIN`, `ARTEX_LISTEN` fallbacks (243-253) | Default listen `localhost:9400`. |
| 2 | `mcpListenToken` (146) | Only for plain HTTP (not `--stdio`, not `--web`). Non-loopback address without `ARTEX_MCP_TOKEN` exits 1. |
| 3 | `requireIdentity` (105) | Bad `ARTEX_REQUIRE_IDENTITY` value or `--require-identity` with `--stdio` exits 1. |
| 4 | `initLogging` (154) | slog text handler on stderr. |
| 5 | `resolvePG` (273) | No DSN exits 1. |
| 6 | `signal.NotifyContext` (285) | SIGINT/SIGTERM cancel `ctx`. |
| 7 | `config.LoadEngagement` (288) | Reads `.artex.json`. A missing file returns a zero config, not an error. Only a read error or bad JSON exits 1. |
| 8 | `config.PrepareDataDir` (293) | Failure only warns. |
| 9 | `store.Open` (297) | Ping, advisory lock `7337741001`, `applySchema` (runs `schema.sql` only when its SHA-256 differs from `schema_state`), `applyMigrations`. |
| 10 | `ARTEX_CREDENTIAL_KEY` (303-312) | `store.ParseCredentialKey`; invalid exits 1; unset warns. |
| 11 | `Store.BackfillAssetURLs` (314, `store/backfill.go:29`) | One-time backfill recorded in `store_backfills`; needs the credential key already set. Failure exits 1. |
| 12 | `ARTEX_INTENT_LEASE` (319) | `tools.ParseIntentLease` sets the global `tools.IntentLease`; invalid exits 1. |
| 13 | identity flag (328) | Sets the global `tools.RequireIdentity`. |
| 14 | `config.OwnerLabelKey` (333) | Loads/creates `owner-label.key`, installs `tools.SetOwnerLabeler`. Failure warns; labels then differ per process. |
| 15 | `tools.RegisterAll` + `RegisterEvidenceTools` (339-343) | Built-in tools bound to `.artex.json` task/exploration IDs. |
| 16 | `traffic.Open` (348) if `--proxy` | Opens SQLite index, creates go-mitmproxy instance, chmods CA key 0600. Failure exits 1. `t.Start()` runs in a goroutine; a later listen failure is only logged. Registers 11 `traffic_*` tools + `bind_finding_traffic`. |
| 17 | plugins (364-391) unless `--no-plugins` | `plugin.DiscoverAndRegister` runs each executable with `--manifest`. Failure warns. |
| 18 | `--web` block (403-425) | Random 32-byte `/mcp` bearer token; `api.WriteMCPConfig` writes `mcp-config.json`; `identity.NewSigner`; `api.NewRunner`; `api.New`. Any failure exits 1. |
| 19 | notifier (426-437) | `mcpserver.WithNotifier`: `restAPI.NotifyChange` + `Store.PublishChange`. |
| 20 | `mcpserver.New` (439) | Adds every tool, `list_sessions`; adds the `artex://engagement` resource and `switch_engagement` only when `explorationID > 0`. |
| 21 | `store.ListenChanges` goroutine (442) | Only with `--web`. |
| 22 | transport (446-489) | stdio, web (`/mcp`, `/api/`, `/`), or plain HTTP `/mcp`. |

```mermaid
sequenceDiagram
    participant Main as cmdServe
    participant Cfg as config
    participant Store as store.Open
    participant PG as PostgreSQL
    participant Tr as traffic.Open
    participant Pl as plugin.Discover
    participant Srv as mcpserver.New
    participant Net as Transport
    Main->>Main: flags, token, identity checks
    Main->>Cfg: LoadEngagement(.artex.json)
    Main->>Cfg: PrepareDataDir
    Main->>Store: Open(dsn)
    Store->>PG: ping, advisory lock, schema, migrations
    Main->>PG: BackfillAssetURLs (once)
    Main->>Cfg: OwnerLabelKey
    Main->>Main: RegisterAll + evidence tools
    opt --proxy
        Main->>Tr: Open SQLite + mitm proxy
        Tr-->>Main: go t.Start()
    end
    opt plugins enabled
        Main->>Pl: run each executable --manifest
    end
    opt --web
        Main->>Cfg: write mcp-config.json, identity.key
    end
    Main->>Srv: New(registry, notifier)
    opt --web
        Main->>PG: go ListenChanges (LISTEN artex_changes)
    end
    Main->>Net: ServeStdio / web mux / ServeHTTP
```

Transport wiring:

| Mode | Handler chain (outermost first) | Code |
|---|---|---|
| `--stdio` | mcp-go stdio server on stdin/stdout | `mcpserver/transport_stdio.go:ServeStdio` |
| `--web` | `loopbackHostOnly` → `api.SecurityHeaders` → mux: `/mcp` = `bearerAuth` → `IdentityMiddleware` → StreamableHTTP; `/api/` = `sameOriginWrites` → `authMiddleware` → REST mux; `/` = embedded SPA | `main.go:webHandler`, `webMCPHandler`, `api/api.go:Handler` |
| plain HTTP | `api.SecurityHeaders` → `loopbackHostOnly` → `bearerAuth` (if token) → `IdentityMiddleware` → StreamableHTTP on `/mcp` only | `main.go:listenMiddleware`, `mcpserver/transport_http.go:Serve` |

`Serve` wraps middleware in slice order, so the last-appended wrapper runs first (`main.go:187-195` comment).

## 3. Cross-process change propagation

Several `artex-cc serve` processes MAY share one database (for example one stdio server per Claude Code session plus one `--web` server). They learn about each other's writes through PostgreSQL `NOTIFY`.

1. A mutating tool (`Tool.ReadOnly == false`) succeeds in `makeHandlerWithNotifier` (`mcpserver/handler.go:38`).
2. The notifier (`main.go:427`) calls `restAPI.NotifyChange(name)` (web only) and then `Store.PublishChange` with a 2-second timeout, synchronously, on the tool-call goroutine.
3. `PublishChange` (`store/notify.go:95`) runs `SELECT pg_notify('artex_changes', <json>)`. Payload over 7999 bytes is refused.
4. In a `--web` process, `ListenChanges` (`store/notify.go:107`) holds a dedicated pgx connection with `LISTEN artex_changes`, reconnecting with 1s→30s backoff.
5. `Change.Relevant` drops this process's own notifications (random `origin`) and changes for other explorations.
6. Relevant changes call `restAPI.NotifyChange(tool)`, which coalesces events for 250 ms (`api/events.go:changeWindow`) and broadcasts one SSE event per kind.

```mermaid
sequenceDiagram
    participant C as MCP client
    participant S1 as serve (stdio)
    participant PG as PostgreSQL
    participant S2 as serve --web
    participant B as Browser
    C->>S1: tools/call record_fact
    S1->>PG: INSERT (tool write)
    S1->>PG: pg_notify artex_changes (2s timeout)
    S1-->>C: result
    PG-->>S2: NOTIFY payload
    S2->>S2: Relevant? origin != self, exploration matches
    S2->>S2: NotifyChange (250 ms batch)
    S2-->>B: SSE data {"type":"graph_changed"}
    B->>S2: GET /api/... refetch
```

Notes:
- Only processes with `--web` listen. Stdio/plain-HTTP processes publish but never consume.
- `ListenChanges` filters on the exploration ID from `.artex.json`, not on `ActiveEngagement()`. After `switch_engagement` the web process still listens for the startup exploration (`main.go:441`).
- REST writes (`POST /api/hints`, `POST /api/constraints`, `POST /api/findings/{id}/dismiss`) call `a.Broadcast` locally but never `PublishChange`. Other processes do not hear them.
- Proxy captures never emit an event. Only `traffic_replay` and `traffic_clear` produce `traffic_changed`.

## 4. MCP tool call

### 4a. stdio

1. Claude Code spawns `artex-cc serve --stdio ...` and talks JSON-RPC on stdin/stdout (`mcpserver/transport_stdio.go`).
2. mcp-go's session ID is the constant `stdio`; `sessionKey` replaces it with a per-process `stdio-<8 hex>` (`mcpserver/handler.go:22`) so separate stdio servers on one DB hold distinct claims.
3. No identity header exists on stdio. Claims belong to the session or to an explicit `owner` argument.

### 4b. HTTP (`--listen` or `--web`)

1. Request hits `/mcp`. `loopbackHostOnly` returns 421 when a loopback-bound request carries a non-loopback `Host`.
2. `bearerAuth` (`main.go:162`) compares `Authorization: Bearer <token>` in constant time; mismatch is 401. Plain HTTP only checks when `ARTEX_MCP_TOKEN` is set; `--web` always checks.
3. `IdentityMiddleware` (`mcpserver/identity.go:46`):
   - `X-Artex-Conversation` present: 400 (retired header).
   - `X-Artex-Identity` absent: pass through anonymous.
   - Present but empty, repeated or invalid: 400 with a reason; logged as `identity rejected`.
   - Valid: `identities.touch(name)` and `tools.WithIdentity(ctx, name)`.
4. mcp-go StreamableHTTP dispatches the call.

### 4c. Common handler path

`makeHandlerWithNotifier` (`mcpserver/handler.go:38`):

1. Log `tool called`.
2. Put the session key on the context (`tools.WithSessionID`).
3. Re-marshal arguments to `json.RawMessage`.
4. `Tool.Run(ctx, raw)`. A Go error or `Result.IsError` becomes an MCP error result (`isError: true`), never a JSON-RPC error.
5. On success of a non-read-only tool, call the notifier (flow 3).
6. Return `Result.Content` as one text content block.

```mermaid
sequenceDiagram
    participant CC as Claude Code
    participant MW as HTTP middleware
    participant H as makeHandlerWithNotifier
    participant T as tools.Tool.Run
    participant PG as PostgreSQL
    CC->>MW: POST /mcp tools/call (+Bearer, +X-Artex-Identity)
    MW->>MW: Host check, bearer, identity verify
    MW->>H: ctx with identity
    H->>H: WithSessionID
    H->>T: Run(ctx, args)
    T->>PG: validate, scope check, write
    T-->>H: Result{Content, IsError}
    alt mutating and ok
        H->>PG: pg_notify (2s)
    end
    H-->>CC: text result or isError
```

## 5. Intent claim and lease

Agent-facing rules live in /docs/ai/AGENT_WORKFLOWS.md. This is the mechanism.

1. `start_intent` (`tools/intent_tools.go:makeStartIntent`) resolves the holder with `tools.ClaimOwner` (`tools/claim.go:110`):
   - `CheckIdentity` refuses when `RequireIdentity` is on and no verified identity exists.
   - Holder precedence: `id:<name>[/owner:<o>]` → `<session>[/owner:<o>]` → `owner:<o>` → error `ErrNoClaimOwner`.
2. `Store.ClaimIntent` (`store/exploration.go:126`) runs one `UPDATE ... FROM (SELECT ... FOR UPDATE)`. It succeeds when the intent is `open`, `running` with no live claim, or already held by the same holder (renewal). It sets `state='running'`, `owner`, `claim_expires_at = now() + lease`.
3. On no row: a second query distinguishes "not found", "not an intent", `ClaimConflictError` (live claim by another holder), or wrong state.
4. Renewal: `record_fact`, `report_finding`, `record_coverage` with `intent_id` call `renewHeldIntents` (`tools/claim.go:217`) → `Store.RenewIntentClaims` (`store/exploration.go:176`). It only extends claims with less than half a lease left. Failures are logged, never returned.
5. `complete_intent` / `cancel_intent` claim first if the intent is open, then `UpdateNodeFields` clears `owner` and `claim_expires_at`.
6. Expiry is passive. No sweeper runs. An expired `running` intent is reported as `claim_expired` and becomes claimable on the next `ClaimIntent`.
7. Labels shown to agents come from `tools.OwnerLabel` (HMAC with `owner-label.key`), never raw session IDs.

```mermaid
sequenceDiagram
    participant A as Agent
    participant T as start_intent
    participant CO as ClaimOwner
    participant PG as exploration_nodes
    A->>T: start_intent(node_id, owner?)
    T->>CO: identity / session / owner
    alt RequireIdentity and no identity
        CO-->>A: refused
    end
    T->>PG: UPDATE ... WHERE open OR expired OR same owner
    alt row updated
        PG-->>A: claimed (expires_at, renewed)
    else no row
        T->>PG: SELECT kind, state, owner
        PG-->>A: ClaimConflictError / not open
    end
```

## 6. Proxy capture

Enabled only with `--proxy ADDR`.

1. `traffic.Open` (`traffic/traffic.go:321`) creates `traffic/`, `_ca` (0755), `_index` and `_blobs` (0700); resolves port `0`; opens `_index/index.sqlite` with WAL and `busy_timeout(5000)`; `initIndex` applies the schema; builds a go-mitmproxy proxy with `SslInsecure: true` and `CaRootPath=_ca`; chmods the CA key to 0600.
2. Upstream: direct dial by default (env proxies ignored). `SetUpstreamProxy` exists but has no production caller.
3. Interception: every host is MITM'd unless `maybePassthrough` marked it as un-interceptable; those hosts tunnel and are not recorded.
4. The `sink` addon (`traffic/rewrite_flow.go:Request`, `Response`, `StreamResponseModifier`) applies rewrite rules and tamper hooks when set, then records. Rule and hook sets have no production setter in this binary, so they are normally empty.
5. `recordViews` (`traffic/traffic.go:753`) writes, in one SQLite transaction: `exchanges` row, `exchange_bodies`, `blob_refs`, rewrite trace rows, and the FTS5 `ex_fts` index. Bodies over the inline limit go to `_blobs/sha256/<2>/<hash>.bin` (`spillAt`, line 909).
6. WebSocket/SSE frames go to `stream_messages`.
7. The proxy does not check engagement scope. It records whatever the client sends through it.

```mermaid
sequenceDiagram
    participant Tool as Agent tool (curl, plugin)
    participant P as mitm proxy :8788
    participant Sink as sink addon
    participant Tgt as Target
    participant DB as index.sqlite
    participant Blob as _blobs/sha256
    Tool->>P: CONNECT / HTTP request
    P->>Sink: Request (rewrite rules if any)
    P->>Tgt: forwarded request (no upstream TLS verify)
    Tgt-->>P: response
    P->>Sink: Response
    Sink->>Blob: spill large bodies (content addressed)
    Sink->>DB: tx: exchanges, bodies, blob_refs, ex_fts
    P-->>Tool: response
```

## 7. Traffic replay

1. `traffic_replay` (`tools/traffic_tools.go`, around line 282) loads the stored raw request with `Traffic.Get`.
2. It scope-checks the replay target URL (original or `modify_url`) with `Store.IsInScope`. Out of scope is refused.
3. It applies `modify_method`, `modify_url`, `modify_headers`, `modify_body`.
4. `Traffic.Replay` (`traffic/replay.go:172`) validates method, absolute http(s) URL, no userinfo, body ≤ 8 MiB, ≤ 200 headers, then sends through the local proxy. With `apply_rules` false it attaches a single-use `X-Artex-Replay-Nonce`, which the proxy strips and uses to bypass rewrite rules.
5. The proxy sink records the exchange like any other. `Replay` never calls `record` itself. Passthrough hosts answer but are not recorded (`recorded: false`).
6. The tool returns status, duration, `recorded`, and up to 32 KiB of raw response.

The doc comment at `traffic/replay.go:24` says replay is "driven only by an operator (POST /api/traffic/replay)". No such REST route is registered. The only caller is the MCP tool.

## 8. Web chat turn

Requires `--web`. LLM-side details (flags, effort, prompts, stream-json schema) live in /docs/ai/LLM_ARCHITECTURE.md.

1. Browser `POST /api/conversations` → `ChatStore.Create` writes `conversations/<id>/meta.json`.
2. Browser opens `GET /api/conversations/{id}/stream` (SSE, topic `chat:<id>`, honours `Last-Event-ID` backfill) and `GET /api/events` (global topic).
3. Browser `POST /api/conversations/{id}/messages` → `handleSendMessage` (`api/chat.go:146`):
   1. Body ≤ 1 MiB, non-empty `message`.
   2. `runner.Available()` (`exec.LookPath`) or 503.
   3. If not running: `Runner.Start` (`api/chat_runner.go:212`). Capacity (default 5, `max_conversations` setting) exceeded → 429.
   4. First message renames the conversation and broadcasts `conversation_updated`.
   5. Append a `user` event to `events.jsonl`, publish on `chat:<id>`.
   6. `Runner.Send` writes one stream-json `user` line to the child's stdin. Returns 202.
4. `Runner.Start`:
   1. Reads LLM settings (`settings/llm.json`).
   2. `conversationMCPConfig` (line 151) mints an identity token `chat/<id>` (7-day TTL) and writes `chat-mcp/<id>.json` (0600) containing the `/mcp` URL `http://127.0.0.1:<port>/mcp`, the bearer token and `X-Artex-Identity`.
   3. Execs `claude -p --output-format stream-json --input-format stream-json --mcp-config <file> --strict-mcp-config --allowedTools mcp__artex__* ...` in the data dir, own process group, full parent environment plus settings env.
   4. `pump` goroutine reads stdout lines (16 MiB max line).
5. The claude child calls back into this same server's `/mcp` over loopback HTTP (flow 4b) with its own identity.
6. `handleLine` → `parseClaudeLine`: `system/init` stores `session_id` for `--resume`; assistant/user blocks become `text`, `thinking`, `tool_use`, `tool_result`; `result` marks turn done → status `idle`.
7. `emitChatEvent` appends each event to `events.jsonl` (seq assigned under lock) and publishes on `chat:<id>`.
8. On exit: delete the per-conversation MCP config; emit stderr (≤ 8 KiB) as an `error` event unless stopped; publish `conversation_status stopped`.

```mermaid
sequenceDiagram
    participant B as Browser
    participant API as api (REST/SSE)
    participant R as Runner
    participant CL as claude CLI child
    participant MCP as /mcp (same process)
    participant FS as conversations/<id>
    B->>API: POST /api/conversations/{id}/messages
    API->>R: Start (if not running)
    R->>FS: chat-mcp/<id>.json (bearer + identity)
    R->>CL: exec claude -p stream-json
    API->>FS: append user event
    API->>R: Send (stdin JSON line)
    API-->>B: 202
    CL->>MCP: tools/call (Bearer, X-Artex-Identity chat/<id>)
    MCP-->>CL: tool result
    CL-->>R: stdout stream-json lines
    R->>FS: append events.jsonl
    R-->>B: SSE chat:<id> (id: seq)
    R-->>B: SSE conversation_status
```

## 9. Scanner ingest

`tools/ingest_tools.go`.

| Tool | Parsers | Writes |
|---|---|---|
| `ingest_scanner_output` | `ingest.ParseNmap`, `ParseNuclei`, `ParseHttpx`, `ParseFfuf` | `Store.InsertAsset` per asset; `Store.AddFinding` per finding with `worker = "scanner:<name>"` |
| `ingest_masscan` | `ingest.ParseMasscanXML`, `ParseMasscanJSON` | `Store.InsertAsset` per asset |

Steps: unmarshal → validate scanner enum and non-empty output → parse in memory → loop insert, collecting per-item errors → return `assets_created`, `findings_created`, `errors`.

Risk: ingest calls `Store.InsertAsset` directly. It does NOT call `Store.IsInScope`, unlike `insert_assets` (`tools/asset_tools.go:104`). Scanner output for out-of-scope hosts lands in the asset table.

## 10. Plugin tool call

1. Startup: `plugin.Discover` (`plugin/discovery.go:26`) lists non-directory files with any execute bit, runs each with `--manifest` (10 s timeout), registers `<manifest.name>_<tool.name>` tools (`plugin/register.go:31`). Plugin tools are never `ReadOnly`.
2. Call: `makeHandler` (`plugin/register.go:54`) builds `PluginConfig` per call from the active engagement (`plugin/context.go:EngagementContext`: goal, scope rules, data dir, proxy URL and CA path).
3. `plugin.Exec` (`plugin/exec.go:61`) runs the binary with the invocation JSON on stdin, 5-minute timeout, capped stdout, inherited environment.
4. On success, `persistResults` (`plugin/register.go:104`) replays `assets`, `facts`, `findings` through the registry's `insert_assets`, `record_fact`, `report_finding` one item at a time (≤ 500 items, 1-minute budget). Scope checks apply because the same tools run.
5. The outer plugin tool triggers the notifier once; the inner tool calls do not.

## 11. Report generation

`generate_report` (`tools/report_tools.go:15`), read-only:

1. `Store.Root` → goal.
2. `Store.ListFindingsForReport(explorationID)`.
3. `Store.ListAssets(taskID, limit 10000)`.
4. `Store.ListTargetChanges(explorationID, false)`.
5. `report.Markdown(in)` (`report/report.go:31`) renders Markdown, including unrestored target changes.
6. Returned as text to the caller. Nothing is written to disk.

`report.FindingsMarkdown`, `SingleFindingMarkdown`, `FindingsCSV` exist but have no production caller.

## 12. Export / import

| Step | Export (`export_engagement`, read-only) | Import (`import_engagement`, mutating) |
|---|---|---|
| Entry | `tools/export_tools.go:makeExportEngagement` | `tools/export_tools.go:makeImportEngagement` |
| Store | `store/export.go:14 ExportEngagementData` | `store/export.go:525 ImportEngagementData` |
| Input | optional `task_id`, `format` json/csv | `data`: export JSON as a string |
| Process | reads task, nodes, edges, constraints, assets, findings, credentials (decrypted), coverage, scope, companies, target changes | one transaction: new exploration, companies upsert by `nkey`, then remapped rows; credentials re-encrypted when a key is set |
| Output | JSON object `version: 1`, or CSV tables for assets/findings/nodes | new `task_id`, `exploration_id` |

Not exported: traffic exchanges, evidence files, `finding_traffic_bindings`, activity, coverage history, intercept data, chat conversations. Version check is `version < 1` only.

## 13. Shutdown

1. SIGINT/SIGTERM cancel `ctx`.
2. stdio: `ServeStdio` returns. Plain HTTP: `streamable.Shutdown`. Web: `httpServer.Shutdown` with `--timeout` seconds, then `runner.StopAll` (SIGINT to each claude process group, kill after 5 s).
3. `shutdown` (`main.go:494`): `Traffic.Shutdown` + `Traffic.Close`, then `Store.Close`.
4. `ListenChanges` exits on `ctx` cancel.

## Known gaps / uncertainties

- The common-issues text in /CLAUDE.md says "failed to load engagement config" means `.artex.json` is missing. Code disagrees: `config.LoadEngagement` returns a zero config for a missing file (`config/config.go:38-46`). Serve then binds tools to task 0 / exploration 0 and omits `switch_engagement` and the engagement resource (`mcpserver/server.go:108`). The real failure modes are unreadable file or bad JSON.
- `ensureDatabase` errors are discarded (`store/store.go:50`). A failed `CREATE DATABASE` shows up later as a ping failure.
- The notifier's `PublishChange` runs synchronously with a 2 s timeout. A slow PostgreSQL adds up to 2 s to every mutating tool call (inferred from `main.go:432`).
- `switch_engagement` changes MCP tools but not the REST API (`api.New` takes fixed IDs) or the change listener filter. The web UI keeps showing the startup engagement (inferred).
- The `traffic.Open` goroutine `t.Start()` failure (for example port in use) is logged but does not stop serve. Traffic tools stay registered against a proxy that is not listening (inferred from `main.go:353-357`).
- `ProveGoal` validates node kinds in the tool layer but not that both nodes belong to the active exploration (inferred from `tools/exploration_tools.go` and `store/exploration.go:223`).
- Exact stream-json parsing branches beyond those listed are in `api/chat_runner.go:561-628`; see /docs/ai/LLM_ARCHITECTURE.md.
- Rewrite rules, tamper hooks, upstream proxy, SOCKS5 and transparent TCP listeners exist in `traffic/` but have no production caller in `cmd/`. Their runtime flow is not documented here.
