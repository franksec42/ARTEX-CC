# Observability

Parent document: /CLAUDE.md
Related documents:
- /docs/operations/RUNBOOK.md
- /docs/operations/FAILURE_MODES.md
- /docs/architecture/MODULE_OWNERSHIP.md
- /docs/security/SECURITY_MODEL.md

Read this when:
- You need to know what ARTEX logs, where, and what it redacts.
- You want to check health from a script or container orchestrator.
- You are debugging the web UI live log, SSE events, chat usage, or the activity timeline.

Purpose:
- Inventory every observability surface that exists in code, and state plainly what does not exist.

Scope:
- Includes: slog logging and `--debug`, log redaction, `artex-cc health`, `/api/logs`, `/api/logs/stream`, `/api/system`, `/api/events` SSE and the hub, cross-process change notifications, chat usage tracking, activity log tools, `list_changes`.
- Excludes: operator procedures (see /docs/operations/RUNBOOK.md), failure recovery (see /docs/operations/FAILURE_MODES.md), web auth on these endpoints (see /docs/security/SECURITY_MODEL.md).

## Summary

| Surface | Exists | Where |
|---|---|---|
| Structured process logs (text) | Yes | stderr, `log/slog` TextHandler (`cmd/artex-cc/main.go:154` `initLogging`) |
| In-memory log ring + live stream | Yes, `--web` only | `api/logs.go` |
| CLI health check | Yes | `cmd/artex-cc/health.go` |
| HTTP health endpoint (`/healthz`) | **No** | none |
| Metrics (Prometheus, OTel, StatsD) | **No** | none |
| Distributed tracing | **No** | none |
| Alerting | **No** | none |
| UI change events (SSE) | Yes, `--web` only | `api/events.go`, `api/hub.go` |
| Cross-process change bus | Yes | PostgreSQL `LISTEN/NOTIFY` on `artex_changes` (`store/notify.go`) |
| LLM token/cost usage | Yes, web chat only | `api/usage.go` |
| Engagement activity timeline | Yes, agent-written | `activity` table, `log_activity` / `list_activity` tools |

There is no persistent log file. Logs go to stderr only. For stdio servers the MCP client owns stderr (Claude Code captures it in its MCP logs). For Docker, use `docker compose logs artex`.

## Logging

- Handler: `slog.NewTextHandler(os.Stderr)`, level Info, or Debug with `--debug` (`main.go:154-160`). `init` always logs at Info.
- Format: logfmt-style `time=... level=... msg=... key=value`. No JSON log option.
- `--web` wraps the default handler in `logTee` (`api/logs.go:98-201`), which copies every record into a 1000-entry ring buffer and the hub topic `logs`, then forwards to stderr.

### What is logged (non-exhaustive, by grep of `slog.` calls)

| Event | Level | Source |
|---|---|---|
| Every MCP tool call: `tool called tool=<name>` (name only, no arguments, no result) | Info | `mcpserver/handler.go:40` |
| Store opened (`dsn_host` only, not the DSN), schema applied | Info | `store/store.go:81-82` |
| Plaintext credential warning | Warn | `main.go:311` |
| Recording proxy started (`addr`, `ca_cert`) | Info | `main.go:359` |
| Proxy runtime failure | Error | `main.go:355` |
| MITM failure → passthrough for host | Warn | `traffic/traffic.go:666` |
| Failed to record exchange / write blob | Error | `traffic/traffic.go:783-786, 930-936` |
| FTS index unavailable | Warn | `traffic/traffic.go:461` |
| Plugin skipped / bad schema / loading failed | Warn | `plugin/discovery.go`, `plugin/register.go`, `main.go:388` |
| Change publish failed (`tool`, `err`) | Warn | `main.go:435` |
| Change listener disconnected (`retry_in`) | Warn | `store/notify.go:117` |
| MCP session registered / unregistered (label, not raw ID) | Debug | `mcpserver/server.go:88-92` |
| Claude chat output read errors, unparseable lines, store errors | Error/Debug | `api/chat_runner.go` |

Tool arguments and results are never logged by the MCP handler. Target data reaches logs only through error strings (for example plugin stderr in `plugin/exec.go` errors, or URLs in `failed to record exchange`).

### Redaction

| Secret | Protection | Source |
|---|---|---|
| MCP session IDs (`mcp-session-<uuid>`) in mcp-go transport logs | Replaced with the HMAC owner label (`tools.OwnerLabel`); `session`/`sessionID` attributes always labeled | `mcpserver/redact_log.go` |
| Identity tokens (`ai1.<payload>.<mac>`) | Replaced with `ai1.[redacted]` | `mcpserver/redact_log.go:16-23` |
| DSN password | Only the host is logged; `init` snippets mask the password with `***` (`store.RedactDSN`) | `store/store.go:81`, `main.go:628` |
| Web setup token | Written with `fmt.Fprintf(os.Stderr)`, bypassing slog, so it stays out of `/api/logs` | `main.go:462-464` |

Limits:
- `sessionRedactingHandler` is installed only as the mcp-go streamable-HTTP logger (`mcpserver/transport_http.go:16`). Application `slog` calls elsewhere are not filtered; they are safe only because they avoid logging secrets.
- The setup token still appears on stderr, so it lands in `docker logs` and any captured stderr.
- `/api/logs` exposes every log record, including target URLs and error text, to any authenticated web user (or anyone on loopback when auth is off).

## `artex-cc health`

```sh
artex-cc health --pg DSN [--data DIR] [--format text|json] [--timeout 5s]
```

Checks, in order (`cmd/artex-cc/health.go` `runHealthChecks`), stopping at the first failure:

| Check | Pass condition | JSON key |
|---|---|---|
| PG configured | `--pg` or `ARTEX_PG` set | `pg` |
| PG ping | `PingContext` within timeout; reports `latency_ms` | `pg` |
| Schema | table `tasks` exists; reports `MAX(version)` of `schema_migrations` | `schema` |
| Engagements | `COUNT(*) FROM tasks` (informational) | `engagements` |
| Traffic index (only with `--data`) | `<data>/traffic/_index/index.sqlite` absent (ok) or opens read-only and counts `exchanges` | `traffic_db` |

Exit code 0 when `status` is `ok`, 1 otherwise. It does not check: the running server, the proxy port, the web listener, the `claude` binary, plugins, disk space, or migration checksums. It opens its own connection, so it works while `serve` runs.

Use it as a container or systemd probe for database reachability only. The compose file defines no healthcheck for the `artex` service.

## Web UI endpoints (`--web` only)

All are under `/api/`, behind `authMiddleware` and `sameOriginWrites` (`api/api.go:104`).

| Endpoint | Returns | Source |
|---|---|---|
| `GET /api/logs?after=N&level=info\|warn\|error` | JSON array of `{seq, level, time, message, attrs}` from the 1000-entry ring | `api/logs.go:208` |
| `GET /api/logs/stream?after=N&level=` | SSE, `id: <seq>`; honors `Last-Event-ID`; 15 s keepalive | `api/logs.go:213` |
| `GET /api/system` | `version` (from Go build info), `go_version`, `os`, `arch`, `data_dir` | `api/logs.go:273` |
| `GET /api/events` | SSE of `{type, data:{count}}`; 15 s keepalive | `api/events.go:127` |
| `GET /api/usage`, `GET /api/usage/totals` | Token and cost sums per conversation / overall | `api/usage.go` |
| `GET /api/activity?limit=&kind=&node_id=` | Rows of the `activity` table for the startup exploration | `api/activity.go` |

`/api/system` `version` comes from `debug.ReadBuildInfo`, not the `-X main.version` ldflag, so release builds can report `(devel)` or a module version that differs from `artex-cc version` (inferred from code; not tested).

## SSE event stream and hub

- `api/hub.go`: in-process pub/sub keyed by topic. Each subscriber has a 32-message buffer. `Publish` drops the message for a subscriber whose buffer is full (non-blocking `select default`). Slow browsers silently miss events.
- `api/events.go`: `NotifyChange(tool)` maps the tool name to an event type (`finding_added`, `findings_changed`, `asset_added`, `graph_changed`, `traffic_changed`, `store_changed`, or `refresh` for unmapped tools such as plugins). Changes are coalesced for 250 ms and broadcast without payload, so clients refetch.
- Event sources:
  1. Local: the MCP notifier after any successful non-read-only tool call (`main.go:427-437`).
  2. Remote: `store.ListenChanges` on the `artex_changes` channel, started only with `--web` (`main.go:440-445`).
- Chat runners publish per-conversation topics (`chatTopic`) and a global status topic (`api/chat_runner.go:494-510`).

### Cross-process change bus

Every `serve` process, any transport, publishes one `pg_notify('artex_changes', json)` per successful mutating tool call, with a 2 s timeout (`main.go:432-436`, `store/notify.go:94`). Payload: `{tool, task_id, exploration_id, node_id, origin}`, under 8000 bytes. Only `--web` processes LISTEN. A listener filters out its own origin and other explorations. The listener reconnects with 1 s → 30 s exponential backoff and logs each disconnect at Warn.

NOTIFY is fire-and-forget. Notifications sent while a listener is disconnected are lost; the UI shows stale data until the next local event or a page reload.

## LLM usage tracking

- Source data: each `result` line of `claude --output-format stream-json` carries usage; `parseClaudeLine` copies input/output/cache tokens, `cost_usd`, `duration_ms`, `num_turns` into a `ChatEvent` (`api/chat_runner.go:541-605`).
- Storage: the chat event log on disk under `<data>/conversations/` (`api/chat_store.go`).
- Aggregation: `api/usage.go` rescans every conversation's events on each request; no index.
- Coverage: web UI chat only. Claude Code sessions that drive ARTEX over stdio or HTTP are invisible to ARTEX usage tracking. Cost figures are whatever the `claude` CLI reports.

## Activity timeline

- `log_activity` (MCP tool) inserts `activity` rows with `action` as `kind`, optional `node_id`, `summary`, `detail` (`tools/activity_tools.go:71`, `store/activity.go:12`).
- `list_activity` reads them, newest first, filters `limit` (≤ 500), `node_id`, `kind`, `since`, `format json|csv`.
- The only server-written row is `engagement_complete` when a task is marked done with a summary (`store/tasks.go:103`).
- Tool calls are **not** auto-recorded in `activity`, despite the `list_activity` description mentioning "tool calls". The activity table is only as complete as the agent's discipline.

## Change feed for agents

`list_changes` (`tools/changes_tools.go:79`) returns findings, fact/intent/goal/hint nodes and assets changed after a cursor, ordered by `updated_at` (`store/changes.go`). It is a polling API for multi-agent coordination, not an operator tool. Rows from a transaction still uncommitted when a later row is read can be skipped (documented at `store/changes.go:11-14`).

## Debugging hooks

| Need | How |
|---|---|
| Verbose server logs | `serve --debug` |
| MCP session lifecycle | `--debug` shows `session registered/unregistered` with labels |
| Live logs in browser | Web UI logs view, or `curl -N http://localhost:9400/api/logs/stream?level=warn` (with session cookie if auth on) |
| Database reachability and schema version | `artex-cc health --format json` |
| Tool catalog actually registered | `artex-cc tools --json` (built-ins only; plugins and traffic tools depend on `serve` flags) |
| Chat process stderr | Surfaced as a chat `error` event when `claude` exits non-zero (`api/chat_runner.go:432-438`) |
| Traffic index state | `traffic_stats` tool, `health --data` |

## Known gaps / uncertainties
- No metrics, tracing, or alerting exist. Long-running hands-free sessions have no external signal for stalls, error rates, or cost.
- No HTTP health or readiness endpoint; orchestrators cannot probe a running `serve`.
- Log ring is in memory (1000 entries) and lost on restart; there is no log persistence or rotation.
- Hub drops events for slow subscribers with no counter or log.
- Whether `/api/system` reports the release version is inferred from `debug.ReadBuildInfo` behavior, not verified on a release build.
- mcp-go's own log volume and fields at Debug are not inventoried here.
