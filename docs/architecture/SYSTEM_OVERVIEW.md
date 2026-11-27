# System Overview

Parent document: /CLAUDE.md
Related documents:
- /docs/architecture/REPOSITORY_MAP.md
- /docs/architecture/MODULE_OWNERSHIP.md
- /docs/architecture/DEPENDENCY_GRAPH.md
- /docs/architecture/CALL_GRAPH.md
- /docs/architecture/SERVICE_TOPOLOGY.md
- /docs/ai/AI_SYSTEM_MAP.md

Read this when:
- You are new to ARTEX and need to know what it is, who uses it, and how the parts fit.
- You need to explain the system to someone before they touch code.

Purpose:
- State what ARTEX does, for whom, and the architecture style it uses.
- Give one component diagram that the other architecture docs refine.

Scope:
- Includes: purpose, users, capabilities, architecture style, component diagram.
- Excludes: package-by-package detail (see /docs/architecture/REPOSITORY_MAP.md), call paths (see /docs/architecture/CALL_GRAPH.md), step-by-step flows (see /docs/architecture/RUNTIME_FLOWS.md), schemas (see /docs/architecture/DATA_CONTRACTS.md), security model (see /docs/security/SECURITY_MODEL.md).

## What ARTEX is

ARTEX (`artex-cc`) is a single Go binary that gives an LLM agent the "hands" for a penetration test. It exposes 65 MCP tools (53 always, plus 12 that need `--proxy`; verified with `artex-cc tools --json`). The agent (normally Claude Code) supplies the reasoning. ARTEX supplies:

- A durable engagement record in PostgreSQL: assets, scope, an exploration graph of goals/intents/facts, findings, credentials, coverage, activity, target-change journal.
- A recording MITM proxy that captures target traffic into a local SQLite index plus blob files.
- An evidence store on disk.
- Report generation, scanner-output ingestion, DNS/HTTP enrichment.
- Optional web UI and REST API that can launch and drive `claude` CLI sessions itself.

ARTEX does not contain an LLM client. Every AI decision happens in an external `claude` process. See /docs/ai/AI_SYSTEM_MAP.md.

## Users and systems served

| Consumer | How it reaches ARTEX | Notes |
|---|---|---|
| Pentester using Claude Code | MCP over stdio (`serve --stdio`) or HTTP `/mcp` | Primary user. Claude calls tools; the human steers with `add_hint` or chat. |
| Multiple Claude Code instances on one engagement | HTTP `/mcp` against one server, or several servers sharing one PostgreSQL | Coordinate through intent claims (`start_intent`, leases) and `list_changes`. Cross-process change fan-out uses PostgreSQL `LISTEN/NOTIFY` (`store/notify.go`). |
| Operator in a browser | `serve --web` serves the React SPA (`web/`) and REST API (`api/`) | The web chat launches `claude -p` child processes (`api/chat_runner.go`). |
| Other MCP clients | HTTP `/mcp` with bearer token | See site doc `site/src/content/docs/docs/mcp-clients.md`. |
| Plugins | Executables in `~/.artex/plugins` run as subprocesses | Become extra MCP tools named `<plugin>_<tool>` (`plugin/register.go`). |
| Eval harness | `eval/cmd/eval-runner` starts `artex-cc serve` and N `claude` instances, then scores the DB | See `eval/README.md`. |
| Targets | Outbound traffic from tools, the agent's own Bash, and the proxy | ARTEX does not sandbox the agent's shell. |

## Business and technical role

- Business role: make autonomous or semi-autonomous pentests resumable, auditable, and reportable. The PostgreSQL record is the source of truth that survives agent restarts (`graph_overview` re-orients a fresh agent).
- Technical role: a stateful tool server. It enforces structure (scope checks, dedupe, claim leases, validation) on what the model writes. It does not plan.

## Major capabilities

| Capability | Main tools / surface | Owning code |
|---|---|---|
| Engagement lifecycle | `create_engagement`, `switch_engagement`, `update_engagement`, `export_engagement`, `import_engagement` | `tools/engagement_tools.go`, `tools/export_tools.go`, `mcpserver/switch.go` |
| Exploration graph and coordination | `graph_overview`, `set_goals`, `add_intent`, `start_intent`, `complete_intent`, `record_fact`, `prove_goal`, `list_changes` | `tools/exploration_tools.go`, `tools/intent_tools.go`, `tools/claim.go`, `tools/changes_tools.go`, `store/exploration.go` |
| Assets and scope | `insert_assets`, `list_assets`, `check_scope`, `add_task_scope`, `add_company_scope` | `tools/asset_tools.go`, `tools/scope_tools.go`, `store/assets.go`, `store/scope.go` |
| Findings | `report_finding`, `merge_findings`, `dismiss_finding`, `list_findings` | `tools/finding_tools.go`, `store/findings.go` |
| Credentials | `save_task_credential`, `list_task_credentials` | `tools/credential_tools.go`, `store/credentials.go`, `store/crypto.go` |
| Evidence | `save_evidence`, `capture_command_output`, `get_evidence`, `list_evidence` | `tools/evidence_tools.go`, `evidence/evidence.go` |
| Traffic capture and replay | 11 `traffic_*` tools + `bind_finding_traffic` | `tools/traffic_tools.go`, `traffic/` |
| Enrichment and ingestion | `enrich_domain`, `enrich_ip`, `enrich_service`, `ingest_scanner_output`, `ingest_masscan` | `tools/enrich_tools.go`, `enrich/`, `tools/ingest_tools.go`, `ingest/` |
| Reporting | `generate_report` | `tools/report_tools.go`, `report/` |
| Target-change journal | `record_target_change`, `record_target_restore` | `tools/target_change_tools.go`, `store/target_changes.go` |
| Web UI, REST, chat runner | `/api/*` (69 routes), SSE `/api/events` | `api/`, `web/` |
| Client identity | `X-Artex-Identity` signed tokens, `artex-cc identity` | `identity/`, `mcpserver/identity.go`, `cmd/artex-cc/identity.go` |
| Plugins | `<plugin>_<tool>` tools | `plugin/` |

## Architecture style

- **Modular monolith, one process.** `cmd/artex-cc/main.go` wires every package by hand. No DI framework, no service split.
- **Ports-and-adapters around one interface.** `tools.Store` (`tools/deps.go:14`) is the data-layer port. `store.Store` is the only production adapter (`store/store.go:26`). Tools depend on the interface; the adapter imports `tools` for its types. This inverts the usual direction: the persistence package depends on the tool package.
- **Tool registry as the application layer.** Each tool is a `tools.Tool{Name, Description, Category, Schema, ReadOnly, Run}` (`tools/tool.go`). `tools.Registry` is an ordered slice. `mcpserver` adapts each tool to mcp-go (`mcpserver/handler.go`).
- **Engagement binding by closure.** Tools capture `taskID`/`explorationID` at registration time. `switch_engagement` rebuilds the whole registry rather than changing a variable (`mcpserver/switch.go:44`).
- **Process-local mutable globals for policy.** `tools.IntentLease`, `tools.RequireIdentity`, and the owner labeler are package variables set once in `cmdServe` (`cmd/artex-cc/main.go:319-337`).
- **Event notification, not event sourcing.** Mutating tool calls trigger a notifier that (a) batches SSE events to the web UI and (b) publishes a `pg_notify` on channel `artex_changes` so other processes refresh (`cmd/artex-cc/main.go:427-437`, `store/notify.go`). State lives in normal tables; there is no event log replay.
- **Two storage engines.** PostgreSQL for engagement data. SQLite (`modernc.org/sqlite`) plus blob files for traffic (`traffic/traffic.go`). Plain files for evidence, chat history, agent presets, settings (`evidence/`, `api/filestore.go`).
- **AI outside the process.** The web chat and eval runner shell out to `claude`. See /docs/ai/LLM_ARCHITECTURE.md.

## Component diagram

```mermaid
flowchart LR
  subgraph Clients
    CC[Claude Code / MCP client]
    BR[Browser]
  end
  subgraph artex["artex-cc serve (one process)"]
    MAIN[cmd/artex-cc main]
    MCP[mcpserver<br/>stdio / HTTP /mcp]
    API[api<br/>REST + SSE]
    RUN[api.Runner<br/>chat runner]
    WEB[web<br/>embedded SPA]
    REG[tools.Registry<br/>65 tools]
    PLG[plugin]
    TRF[traffic proxy]
    EVD[evidence store]
    ST[store.Store]
  end
  CLAUDE[claude CLI child]
  PG[(PostgreSQL)]
  SQL[(traffic SQLite + blobs)]
  FS[(data dir files)]
  TGT[Targets]
  PEXE[plugin executables]

  CC --> MCP
  BR --> API
  BR --> WEB
  API --> RUN --> CLAUDE --> MCP
  MCP --> REG
  REG --> ST --> PG
  REG --> TRF --> SQL
  REG --> EVD --> FS
  PLG --> PEXE
  REG --> PLG
  TRF --> TGT
  API --> ST
  MAIN --> MCP
  MAIN --> API
```

Process boundaries and ports are in /docs/architecture/SERVICE_TOPOLOGY.md.

## Known gaps / uncertainties
- The "65 tools" count includes the two server-added tools (`list_sessions`, `switch_engagement`) and excludes plugin tools. It comes from `mcpserver.Catalog()` (`mcpserver/catalog.go`), not a live server. A live server without `--proxy` exposes 53 plus plugins; `switch_engagement` only appears when an engagement is bound (`mcpserver/server.go:108`).
- `egress/` describes itself as the governor for platform-owned HTTP requests, but no package in this repo imports it (verified by grep). Its runtime role here is unclear; inferred to be shared or not yet wired.
- The web UI has its own client-side report generator (`web/src/lib/report.ts`) separate from `report/`; whether both are meant to stay is not documented.
