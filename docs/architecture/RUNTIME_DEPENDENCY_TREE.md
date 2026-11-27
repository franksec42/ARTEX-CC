# Runtime Dependency Tree

Parent document: /CLAUDE.md
Related documents:
- /docs/architecture/RUNTIME_FLOWS.md
- /docs/architecture/SERVICE_TOPOLOGY.md
- /docs/operations/RUNBOOK.md
- /docs/operations/FAILURE_MODES.md
- /docs/operations/OPERATIONAL_FAILURE_GRAPH.md

Read this when:
- `artex-cc serve` exits at startup and you need to know which dependency failed.
- A specific flow (tool call, chat, proxy capture) fails and you need the list of components it needs.
- You add a startup step and must decide whether its failure aborts serve or only warns.

Purpose:
- What `serve` needs at startup, in order, what aborts it, and which components each runtime flow needs.

Scope:
- Includes: startup dependency order with abort/warn behaviour, runtime dependencies, per-flow health requirements.
- Excludes: symptom → recovery playbooks (see /docs/operations/FAILURE_MODES.md), propagation graph (see /docs/operations/OPERATIONAL_FAILURE_GRAPH.md), operator commands (see /docs/operations/RUNBOOK.md).

## Startup dependency order

`cmd/artex-cc/main.go:cmdServe`. "Abort" means `os.Exit(1)`. Steps run top to bottom; an abort stops everything below.

| # | Dependency | Check | On failure | Line |
|---|---|---|---|---|
| 1 | Listen address safety (plain HTTP only) | non-loopback `--listen` needs `ARTEX_MCP_TOKEN` | Abort | 256-263 |
| 2 | Identity setting | `ARTEX_REQUIRE_IDENTITY` parses as bool; not combined with `--stdio` | Abort | 265-269 |
| 3 | PostgreSQL DSN | `--pg` or `ARTEX_PG` non-empty | Abort | 273-283 |
| 4 | `.artex.json` | readable and valid JSON if present | Abort (`failed to load engagement config`); missing file is NOT an error | 288-292 |
| 5 | Data dir permissions | `PrepareDataDir` | Warn | 293-295 |
| 6 | PostgreSQL reachable | `store.Open` ping | Abort (`failed to open store`) | 297-301 |
| 7 | Advisory lock + schema + migrations | lock `7337741001`; checksums; append-only order | Abort (`failed to open store`, wrapped `apply schema` / `apply migrations`) | `store/store.go:68-80` |
| 8 | Credential key | `ARTEX_CREDENTIAL_KEY` hex, 32 bytes | Abort if set and invalid; warn if unset | 303-312 |
| 9 | Asset URL backfill | one-time, under the advisory lock | Abort | 314-317 |
| 10 | Intent lease | `ARTEX_INTENT_LEASE` whole minutes | Abort if set and invalid | 319-327 |
| 11 | Owner label key | `owner-label.key` readable/creatable | Warn | 333-337 |
| 12 | Traffic store (`--proxy`) | `traffic.Open`: dirs, SQLite open + schema, mitm proxy init, CA key chmod | Abort | 346-352 |
| 13 | Proxy listener | `t.Start()` in a goroutine | Log only; serve keeps running | 353-357 |
| 14 | Plugins | plugin dir readable; each `--manifest` within 10 s | Warn per dir / per plugin | 364-391 |
| 15 | Web prerequisites (`--web`) | random token; `mcp-config.json` write; `identity.key` load/create | Abort | 409-420 |
| 16 | Setup token (`--web`) | `IssueSetupToken` | Abort | 456-460 |
| 17 | Listener bind | stdio pipes / `ListenAndServe` / `net.Listen` | Abort | 446-489 |
| 18 | Identity key (plain HTTP) | `loadIdentitySigner` | Abort | 482 |
| 19 | Change listener (`--web`) | `LISTEN artex_changes` on its own connection | Retries with 1-30 s backoff, never aborts | 442 |

Not checked at startup:
- The `claude` binary. `--web` starts without it; chat returns 503 later (`api/chat.go:157`).
- Proxy CA trust on clients. Failures appear as client-side TLS errors.
- Target reachability.

```mermaid
flowchart TD
    A[flags and env sanity] --> B[PG DSN present]
    B --> C[.artex.json parse]
    C --> D[store.Open: ping]
    D --> E[advisory lock: schema + migrations]
    E --> F[credential key]
    F --> G[BackfillAssetURLs]
    G --> H[intent lease]
    H --> I[owner-label.key warn]
    I --> J{--proxy?}
    J -->|yes| K[traffic.Open SQLite + mitm]
    J -->|no| L
    K --> L{plugins?}
    L -->|yes| M[plugin discovery warn]
    L -->|no| N
    M --> N{--web?}
    N -->|yes| O[token, mcp-config.json, identity.key, setup token]
    N -->|no| P
    O --> P[bind transport]
    P --> Q[serving]
    K -.goroutine.-> KS[proxy listen: log only]
    O -.goroutine.-> LS[ListenChanges: retry forever]
```

## Runtime dependencies

| Dependency | Needed by | Failure effect at runtime |
|---|---|---|
| PostgreSQL connection pool (max 32) | every non-traffic tool, REST, report, export | Tool returns an error result; serve stays up |
| PostgreSQL for `pg_notify` | notifier after each mutating tool | Logged `publishing change failed`; tool result still returned; up to 2 s added latency |
| PostgreSQL dedicated `LISTEN` connection | `--web` live refresh | Listener reconnects; UI stops refreshing until it does |
| Traffic SQLite | traffic tools, REST traffic, proxy recording | Tool/REST errors; proxy keeps forwarding but recording fails (inferred: logged) |
| Blob directory | large bodies, `traffic_blob` | Falls back to inline preview on write failure (`spillAt`) |
| Data dir writable | evidence, chat events, settings, key creation | Corresponding tool or REST call fails |
| `identity.key` | HTTP identity verification | Rotation invalidates all tokens; unreadable key → 500 `identity verification unavailable` |
| `claude` binary + Anthropic access | web chat | 503 when missing; process exit surfaces stderr as a chat `error` event |
| Plugin executables | plugin tools | Per-call error; 5-minute timeout |
| `sh` | `capture_command_output` | Tool error |
| Target network | proxy, replay, plugins, `sh`, enrich | Tool or proxy error; nothing in serve fails |

## Per-flow requirements

Legend: R = required, O = optional (flow degrades), - = not used.

| Flow | PostgreSQL | `.artex.json` | Traffic store + proxy | `identity.key` | claude CLI | Plugin dir | Data dir writable | Target reachable |
|---|---|---|---|---|---|---|---|---|
| `init` | R | writes it | - (writes CA) | - | - | - | R | - |
| `serve` startup | R | O (missing → task 0) | O (`--proxy`) | R for HTTP and `--web` | - | O | O (warn) | - |
| MCP tool call (graph, findings, assets) | R | R in practice (IDs) | - | O | - | - | - | - |
| Intent claim | R | R | - | R when `--require-identity` | - | - | - | - |
| Evidence tools | R (finding exists) | R | - | - | - | - | R | R for `capture_command_output` |
| Proxy capture | - | - | R | - | - | - | R | R |
| `traffic_*` tools | O (`traffic_replay` scope check, `bind_finding_traffic`) | R for replay scope | R | - | - | - | - | R for replay |
| Plugin tool | R (context + persistence) | R | O (proxy info) | - | - | R | - | plugin-dependent |
| Scanner ingest | R | R | - | - | - | - | - | - |
| Report | R | R | - | - | - | - | - | - |
| Export / import | R | O (`task_id` argument) | - | - | - | - | - | - |
| Web REST / SSE | R | R (fixed IDs) | O (traffic pages) | - | - | - | R (FileStore) | - |
| Web chat | R (tools) | R | O | R | R | - | R | depends on tools used |
| Cross-process refresh | R (NOTIFY + LISTEN) | R (exploration filter) | - | - | - | - | - | - |
| `artex-cc health` | R | - | O (`--data`) | - | - | - | - | - |

```mermaid
flowchart LR
    subgraph WebChat[Web chat turn]
        WC1[REST auth + same-origin] --> WC2[claude binary]
        WC2 --> WC3[Anthropic API]
        WC2 --> WC4[/mcp bearer + identity.key/]
        WC4 --> WC5[(PostgreSQL)]
        WC1 --> WC6[(conversations dir)]
    end
    subgraph ToolCall[MCP tool call]
        TC1[transport + auth] --> TC2[(PostgreSQL)]
        TC2 --> TC3[pg_notify best effort]
    end
    subgraph Capture[Proxy capture]
        PC1[proxy listener] --> PC2[target]
        PC1 --> PC3[(traffic sqlite + blobs)]
    end
```

## Known gaps / uncertainties

- /CLAUDE.md says "failed to load engagement config" means `.artex.json` is missing. The code only fails on unreadable or invalid JSON (`config/config.go:38-52`). A missing file starts a server bound to task 0 without `switch_engagement`.
- Proxy listener failure after `traffic.Open` (for example port in use) does not abort serve. Traffic tools stay registered against a dead listener (inferred from `main.go:353-357`).
- Behaviour when the SQLite index is locked longer than `busy_timeout(5000)` during capture was not traced; recording errors are assumed to be logged, not fatal.
- PostgreSQL restarts mid-run: `database/sql` reconnects lazily (library behaviour, not ARTEX code). In-flight tool calls fail.
- Whether the web UI handles a missing `traffic` store gracefully beyond `GET /api/traffic` returning empty rows was not checked for every route.
