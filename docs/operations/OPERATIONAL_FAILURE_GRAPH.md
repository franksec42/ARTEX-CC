# Operational Failure Graph

Parent document: /CLAUDE.md
Related documents:
- /docs/operations/FAILURE_MODES.md
- /docs/architecture/RUNTIME_DEPENDENCY_TREE.md
- /docs/architecture/SERVICE_TOPOLOGY.md
- /docs/ai/AI_PIPELINE_MAP.md

Read this when:
- You need to predict what else breaks when one dependency fails.
- You are deciding whether a failure is fatal, degraded, or silent.

Purpose:
- Show how failures in PostgreSQL, the proxy, the claude CLI / Anthropic, plugins, targets and disk propagate through ARTEX, and where propagation stops.

Scope:
- Includes: propagation paths, blast radius per root failure, silent-failure points, the absence of a queue.
- Excludes: per-symptom recovery steps (see /docs/operations/FAILURE_MODES.md), startup dependency ordering (see /docs/architecture/RUNTIME_DEPENDENCY_TREE.md).

## Is there a queue?

No. ARTEX has no job queue, no worker pool, no retry scheduler, and no durable message bus.

- Tool calls run synchronously inside the MCP request handler (`mcpserver/handler.go` `makeHandlerWithNotifier`). A failure returns an MCP error result to the model; nothing is retried by ARTEX.
- The only inter-process channel is PostgreSQL `LISTEN/NOTIFY` on `artex_changes` (`store/notify.go`). It carries cache-invalidation hints for the web UI only. It is not durable: notifications sent while a listener is disconnected are dropped. No correctness depends on it.
- The in-process hub (`api/hub.go`) drops messages for slow subscribers.
- Retry and backoff exist in exactly two places: the LISTEN reconnect loop (1 s → 30 s) and the Docker entrypoint's 30 × 1 s `init` loop.
- The "scheduler" is the agent: Claude Code's `/loop` or the web chat. When a dependency fails, the agent sees errors and decides what to do. Retry behavior is therefore model behavior, not code.

## Propagation graph

```mermaid
flowchart TD
  PG["PostgreSQL down"]
  PX["Proxy fails / port taken"]
  CA["Proxy CA untrusted"]
  CL["claude CLI missing / Anthropic down"]
  PL["Plugin broken"]
  TG["Target unreachable"]
  DK["Disk full"]

  PG --> ST["All store-backed tools error"]
  PG --> NB["NOTIFY publish + LISTEN fail"]
  PG --> WEB["Web REST 500s"]
  NB --> UI["Web UI stale (silent)"]
  ST --> AG["Agent turns wasted on errors"]

  PX --> NOCAP["Traffic not captured (silent: tools registered)"]
  CA --> PASS["MITM fails -> passthrough, unrecorded"]
  PASS --> NOCAP
  NOCAP --> EV["No traffic evidence for findings"]

  CL --> CHAT["Web chat 503 / error event"]
  CL --> HF["Hands-free loop stops"]
  HF --> LEASE["Held intents lapse -> takeover"]

  PL --> PLT["Plugin tool error or absent"]
  TG --> TOOLERR["Tool / command errors, enrich facts 'probe failed'"]
  TOOLERR --> AG

  DK --> EVF["Evidence save fails"]
  DK --> REC["Exchange record fails (silent to model)"]
  DK --> PGW["PG writes fail (if same volume)"]
  REC --> EV
  PGW --> ST
```

## Root failures

### PostgreSQL fails

| Phase | Effect | Fatal? |
|---|---|---|
| Startup | `store.Open` ping fails → `failed to open store`, exit 1 | Yes |
| Runtime | Every tool that touches `tools.Store` returns an error result; the MCP server stays up. Web REST handlers return 500. `PublishChange` warns per mutating call (2 s timeout each, adds latency). `ListenChanges` disconnects and backs off. | No (degraded to useless) |
| Recovery | `database/sql` pool reconnects on next use; listener reconnects. No restart. Writes attempted during the outage are lost unless the agent retries. | |

Blast radius: total. PostgreSQL holds all engagement state; there is no local cache or write buffer. Traffic capture keeps working on disk. `save_evidence` calls `store.FindingExists` before writing the file (`tools/evidence_tools.go:68-85`), so it fails cleanly with no file written; evidence metadata itself lives in a `.meta.json` sidecar, not in PG.

### Proxy fails

| Cause | Effect | Visibility |
|---|---|---|
| Port in use at start | `traffic.Open` succeeds, `t.Start()` fails in a goroutine, logged once as `traffic proxy failed` (`main.go:353-357`). Traffic tools stay registered and query an empty or stale index. | Log line only. The model sees no error. |
| CA not trusted by client tools | Client TLS errors (client-side). For hosts where interception failed, go-mitmproxy falls back to passthrough for a TTL (`traffic/traffic.go:666`); traffic flows but is not recorded. | Warn log; client tool errors. |
| Index write error (disk, lock) | Request still forwarded; record dropped (`failed to record exchange`). | Error log only. |

Containment: the proxy failure never blocks the MCP server or the store. The cost is silent evidence loss: findings bound to traffic (`bind_finding_traffic`) cannot reference exchanges that were never recorded.

### claude CLI / Anthropic fails

ARTEX never calls Anthropic directly. The dependency is indirect in two forms:

| Form | Failure effect |
|---|---|
| Claude Code drives ARTEX (stdio/HTTP) | Nothing breaks in ARTEX. Tool calls stop arriving. Intents the agent held stay `running` until the lease (default 30 min) lapses; then other sessions MAY take them over. |
| Web UI chat (`api/chat_runner.go`) | Missing binary → 503 on send. Auth/rate-limit/outage → `claude` exits non-zero, its stderr becomes a chat `error` event, status goes `idle`. No automatic retry. Other conversations and the MCP server are unaffected. |
| Eval harness | Instance fails; scored as such by `eval-runner` (see `eval/README.md`). |

### Plugin fails

- Discovery (`plugin/discovery.go`): each executable runs with `--manifest` under a 10 s timeout. A failure skips that plugin only (Warn). A directory read error skips all plugins (Warn). Neither stops startup.
- Invocation (`plugin/exec.go`): per-call 5 min timeout, output cap, JSON parse. Failure becomes the tool's error result. Persisting plugin-reported assets, facts and findings uses `PersistTimeout` (1 min, `plugin/register.go:97`); a PG failure there propagates as in the PG section.
- A hanging plugin blocks only the MCP request that called it, for up to 5 min. A plugin that never exits on `--manifest` delays startup by 10 s per plugin.
- Propagation stops at the tool boundary, except: a plugin runs with the server's privileges and environment (including `ARTEX_PG`, `ARTEX_CREDENTIAL_KEY`) and can damage anything the server can (inferred: `exec.CommandContext` without `cmd.Env` inherits the environment).

### Target unreachable

- Tools that touch targets (`enrich_*`, `traffic_replay`, `capture_command_output`, plugins) return errors or record "probe failed" facts (`enrich/enrich.go` `probeHTTP`).
- No circuit breaker. The `egress` governor (rate limits, backoff on 429/503) exists in `egress/` but nothing imports it on this branch, so no ARTEX code paces or backs off against targets.
- Propagation: only to the agent's plan. Coverage and intents stay open; the agent may loop on a dead target until a human intervenes with `add_hint`.

### Disk full

| Writer | Location | Effect |
|---|---|---|
| Evidence | `<data>/evidence/<task>/` | Save fails; partial file removed; error returned to the model. |
| Traffic index / blobs | `<data>/traffic/_index`, `_blobs` | Record fails silently to the model (logged). Search may fail. |
| Web state, chat logs | `<data>/conversations`, `settings`, ... | REST/chat errors. |
| Identity / label keys, `mcp-config.json` | `<data>/` | Startup fails if they cannot be created. |
| PostgreSQL | its own volume | If shared with the data volume (default Docker host disk), PG write failures → total outage as above. |

No disk-space check or quota exists anywhere in the code.

## Silent-failure points (highest operational risk)

| Point | Why silent | Source |
|---|---|---|
| Proxy start failure | Logged once; tools still registered | `cmd/artex-cc/main.go:353-357` |
| Exchange record failure | Logged; request still forwarded | `traffic/traffic.go:783-786` |
| MITM passthrough fallback | Logged Warn; traffic unrecorded for TTL | `traffic/traffic.go:666` |
| NOTIFY loss | Not durable by design | `store/notify.go` |
| Hub drop | `select default` with no counter | `api/hub.go:42-45` |
| Malformed scanner lines | Skipped with `continue` during ingest | `ingest/nuclei.go:37-39` and similar |
| Export of undecryptable credentials | Keeps ciphertext without error | `store/export.go:375-379` |

## Known gaps / uncertainties
- `capture_command_output`'s PG interactions during an outage (scope check before execution) are not traced line by line here.
- Plugin environment inheritance is inferred from `exec.CommandContext` defaults.
- Behavior of go-mitmproxy on mid-run listener failure (not start failure) is not verified.
- No fault-injection tests exist for any of these paths.
