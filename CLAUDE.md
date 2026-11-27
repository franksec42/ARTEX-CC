> For minimal context usage, read `/DOC_INDEX.md` first, then load only the documents needed for your task.

**Running a pentest with ARTEX (not changing its code)?** Setup, MCP client config, flags, hands-free `/loop` mode and common errors are in `/docs/operations/RUNBOOK.md`. Start with its "Quick setup" and "Start a pentest" sections.

# CLAUDE.md

Engineering navigation map. All detail lives in sub-documents. `/DOC_INDEX.md` is the compressed router above this file. Contributor rules for AI agents (build, test, Store interface, tool registration, code style) are in `/AGENTS.md`.

---

## 1. System Overview

**Project:** ARTEX-CC (`github.com/SREsAreHumanToo/ARTEX-CC`), binary `artex-cc`.
**One-liner:** An MCP tool server that gives Claude Code ~65 pentest tools backed by PostgreSQL, a recording MITM proxy and an evidence store.

ARTEX holds the state of a pentest engagement: assets, findings, evidence, credentials, coverage, intents, goals, captured traffic. The model (Claude Code) holds the reasoning and decides what to do. ARTEX itself never calls a model API. The LLM is either the external MCP client, or a `claude` CLI child process that the optional web UI or the eval runner launches.

→ `/docs/architecture/SYSTEM_OVERVIEW.md`

---

## 2. Repository Ownership and Boundaries

**This repo owns:** the `artex-cc` binary (CLI, MCP server, REST API, embedded React web UI), the PostgreSQL schema and migrations, the recording proxy and traffic index, evidence storage, scanner-output parsers, report generation, the plugin protocol, the eval harness (`eval/`) and the docs site (`site/`).

**This repo does NOT own:** the model and its reasoning (Claude Code / Anthropic), the PostgreSQL server, the pentest targets (hostile input), scanners themselves (nmap, nuclei, httpx, ffuf, masscan only produce files ARTEX parses), third-party plugins, the MITM engine (`go-mitmproxy`), the MCP protocol library (`mcp-go`).

→ `/docs/architecture/MODULE_OWNERSHIP.md`, `/docs/integrations/EXTERNAL_INTEGRATIONS.md`

---

## 3. High-Level Architecture

**Style:** single-binary modular monolith; tool server for an external agent. No queue. PostgreSQL `LISTEN/NOTIFY` only refreshes the web UI.

```mermaid
graph TD
  CC[Claude Code / MCP client] -->|stdio or HTTP /mcp| MCP[mcpserver]
  Browser[Web UI browser] -->|REST + SSE| API[api]
  API -->|spawns| CLI[claude CLI child]
  CLI -->|/mcp| MCP
  MCP --> TOOLS[tools registry]
  TOOLS --> STORE[store]
  STORE --> PG[(PostgreSQL)]
  TOOLS --> TRAFFIC[traffic proxy + SQLite index]
  TOOLS --> EVID[evidence files]
  TOOLS --> PLUG[plugins - external executables]
  TRAFFIC <-->|HTTP/S| TGT[Targets - hostile]
  TOOLS -->|sh -c, enrich, replay| TGT
```

→ Full diagrams: `/docs/architecture/SYSTEM_OVERVIEW.md`, `/docs/architecture/SERVICE_TOPOLOGY.md`, `/docs/architecture/DEPENDENCY_GRAPH.md`

---

## 4. Entry Points

| Entry point | Path | Purpose |
|---|---|---|
| `artex-cc serve` | `cmd/artex-cc/main.go` | MCP server (stdio or HTTP), optional `--web` and `--proxy` |
| `artex-cc init` | `cmd/artex-cc/main.go` | Creates engagement, `.artex.json`, proxy CA |
| `artex-cc health / tools / identity / completion / version` | `cmd/artex-cc/*.go` | Ops and inspection subcommands |
| MCP tool handlers | `tools/*.go`, registered in `tools/register.go` + `cmd/artex-cc/main.go` | All model-facing behavior |
| REST API | `api/api.go` | Web UI backend (`--web` only) |
| Web chat runner | `api/chat_runner.go` | Launches `claude` child processes |
| Eval runner | `eval/cmd/eval-runner/` | Multi-instance benchmark harness |
| Docker | `docker-entrypoint.sh` | `init` on first run, then `serve --web --proxy` |

→ `/docs/architecture/RUNTIME_FLOWS.md`, `/docs/architecture/CALL_GRAPH.md`

---

## 5. Core Runtime Flow Summaries

| Flow | Summary | Detail |
|---|---|---|
| Server startup | Open PG → run checksummed migrations and backfills → load `.artex.json` → build tool registry → plugins → proxy → web → transport. | `RUNTIME_FLOWS.md#2-server-startup` |
| MCP tool call | Transport → identity middleware → registry lookup → `Tool.Run` → store → change notification. | `RUNTIME_FLOWS.md#4-mcp-tool-call` |
| Intent claim | `start_intent` takes a lease (`ARTEX_INTENT_LEASE`, default 30m), renewed by passing the intent id when recording results. | `RUNTIME_FLOWS.md#5-intent-claim-and-lease` |
| Proxy capture | MITM proxy records exchanges to SQLite + blob files. `traffic_*` tools read them back to the model. | `RUNTIME_FLOWS.md#6-proxy-capture` |
| Web chat turn | REST → `chat_runner` spawns `claude -p --output-format stream-json` → parsed and fanned out over SSE. | `RUNTIME_FLOWS.md#8-web-chat-turn` |
| Ingest / report / export | Scanner files → assets. Store → Markdown report. Engagement → JSON export/import. | `RUNTIME_FLOWS.md` §9, §11, §12 |

(Paths relative to `/docs/architecture/`.)

---

## 6. High-Risk Areas

| Area | Why | Detail |
|---|---|---|
| `capture_command_output` (`tools/evidence_tools.go`) | Runs `sh -c` from model input. The scope check is a regex denylist, not a sandbox, and local commands still run. | `/docs/ai/MODEL_GUARDRAILS.md#capture_command_output` |
| Indirect prompt injection | Target-controlled traffic reaches the model unframed. The model can run shell, replay, widen scope and read decrypted credentials. | `/docs/security/TRUST_BOUNDARIES.md#indirect-prompt-injection-path` |
| Scope enforcement (`store/scope.go`) | Empty scope allows everything. The model can widen scope. Ingest and enrich redirects skip it. | `/docs/ai/MODEL_GUARDRAILS.md#scope-enforcement` |
| `tools.Store` interface (`tools/deps.go`) | Five implementations must change together. `store` imports `tools`. | `/docs/architecture/DEPENDENCY_GRAPH.md#hidden-coupling` |
| Migrations (`store/migrations/`) | Append-only and checksummed. An edit or a downgrade makes `serve` refuse to start. | `/docs/architecture/DATA_CONTRACTS.md#schema-evolution-rules` |
| Tool names as strings | Referenced in prompts, `api/events.go`, `api/tools_api.go` and the eval runner. Renames break things silently. | `/docs/architecture/CHANGE_BLAST_RADIUS.md` |
| Web auth + `/mcp` bearer (`api/auth.go`, `api/security.go`, `cmd/artex-cc/main.go`) | The only barrier in front of shell-capable tools. | `/docs/security/SECURITY_MODEL.md#authentication` |
| Child-process environment | `claude`, plugins and `sh -c` inherit `ARTEX_PG` / `ARTEX_CREDENTIAL_KEY`. | `/docs/security/SECURITY_MODEL.md#secrets-handling` |

→ Ranked impact: `/docs/architecture/CHANGE_BLAST_RADIUS.md`. Safe vs risky zones: `/docs/development/SAFE_CHANGE_ZONES.md`.

---

## 7. Documentation Map

| File | Covers |
|---|---|
| `docs/architecture/SYSTEM_OVERVIEW.md` | Purpose, capabilities, architecture style |
| `docs/architecture/REPOSITORY_MAP.md` | Package-by-package map, where to start reading |
| `docs/architecture/MODULE_OWNERSHIP.md` | Which package owns API, logic, persistence, AI, config, observability |
| `docs/architecture/DEPENDENCY_GRAPH.md` | Import graph, hidden coupling |
| `docs/architecture/CALL_GRAPH.md` | Call paths from entry points |
| `docs/architecture/RUNTIME_FLOWS.md` | 13 step-by-step flows with sequence diagrams |
| `docs/architecture/DATA_CONTRACTS.md` | DB schema, migrations, tool/REST/SSE/plugin/identity/export contracts |
| `docs/architecture/DATA_LINEAGE.md` | Origin → storage → consumers per entity |
| `docs/architecture/SERVICE_TOPOLOGY.md` | Processes, channels, deployment shapes, dormant components |
| `docs/architecture/RUNTIME_DEPENDENCY_TREE.md` | What must be healthy at startup and per flow |
| `docs/architecture/CHANGE_BLAST_RADIUS.md` | Change impact ranking, per-change checklist |
| `docs/ai/AI_SYSTEM_MAP.md` | Where AI is used, deterministic vs AI boundary |
| `docs/ai/PROMPTS.md` | Prompt inventory, including tool descriptions and known prompt defects |
| `docs/ai/LLM_ARCHITECTURE.md` | How `claude` is invoked, stream-json, sessions, usage |
| `docs/ai/AGENT_WORKFLOWS.md` | Hands-free loop, intents/leases, subagents, web chat, eval |
| `docs/ai/MODEL_GUARDRAILS.md` | Scope, shell tool, allowlists, injection, secrets |
| `docs/ai/AI_PIPELINE_MAP.md` | End-to-end AI pipeline and failure points |
| `docs/operations/RUNBOOK.md` | Install, setup, flags, env vars, backups, upgrades, common issues |
| `docs/operations/OBSERVABILITY.md` | Logging, health, SSE, usage, debugging |
| `docs/operations/FAILURE_MODES.md` | Symptom → cause → recovery |
| `docs/operations/DEPLOYMENT.md` | Docker, compose, release, Homebrew, CI, docs site |
| `docs/operations/OPERATIONAL_FAILURE_GRAPH.md` | Failure propagation, silent failures |
| `docs/security/SECURITY_MODEL.md` | AuthN/Z, identity, secrets, sensitive flows |
| `docs/security/TRUST_BOUNDARIES.md` | Trust zones, ingress/egress, injection path |
| `docs/integrations/EXTERNAL_INTEGRATIONS.md` | PG, SQLite, mitmproxy, mcp-go, claude CLI, scanners, plugins, CI services |
| `docs/development/LOCAL_DEVELOPMENT.md` | Dev setup, make targets, pitfalls |
| `docs/development/TESTING_STRATEGY.md` | Test layers, mocks, PG tests, web tests, eval, gaps |
| `docs/development/SAFE_CHANGE_ZONES.md` | Safe vs risky areas, mandatory checks |

Existing docs kept as-is and linked: `/README.md`, `/AGENTS.md`, `/CONTRIBUTING.md`, `/SECURITY.md` (disclosure), `/CHANGELOG.md` (upgrade notes), `/eval/README.md`, `/docs/*_PLAN.md` (eval plans; `CLIENT_IDENTITY_PLAN.md` is a historical proposal), and the user docs site `site/src/content/docs/docs/`.

---

## 8. Documentation Loading Guide

Load in order. Stop when you have enough.

- **General understanding:** `/DOC_INDEX.md` → `/CLAUDE.md` → `architecture/SYSTEM_OVERVIEW.md`
- **Architecture tracing:** + `architecture/REPOSITORY_MAP.md` → `architecture/RUNTIME_FLOWS.md` → `architecture/DEPENDENCY_GRAPH.md`
- **Runtime debugging:** `architecture/RUNTIME_FLOWS.md` → `operations/OBSERVABILITY.md` → `operations/FAILURE_MODES.md` → `architecture/CALL_GRAPH.md`
- **Schema or contract change:** `architecture/DATA_CONTRACTS.md` → `architecture/CHANGE_BLAST_RADIUS.md` → `architecture/DATA_LINEAGE.md`
- **Adding or changing an MCP tool:** `/AGENTS.md` → `architecture/CHANGE_BLAST_RADIUS.md` → `ai/PROMPTS.md#tool-descriptions-as-prompts` → `ai/MODEL_GUARDRAILS.md`
- **Integration change:** `integrations/EXTERNAL_INTEGRATIONS.md` → `architecture/SERVICE_TOPOLOGY.md`
- **Security review:** `security/SECURITY_MODEL.md` → `security/TRUST_BOUNDARIES.md` → `ai/MODEL_GUARDRAILS.md`
- **AI prompt / model change:** `ai/AI_SYSTEM_MAP.md` → `ai/PROMPTS.md` → `ai/LLM_ARCHITECTURE.md` → `ai/MODEL_GUARDRAILS.md` → `ai/AI_PIPELINE_MAP.md`
- **Production incident:** `operations/RUNBOOK.md` → `operations/FAILURE_MODES.md` → `operations/OPERATIONAL_FAILURE_GRAPH.md`
- **Deploy / release:** `operations/DEPLOYMENT.md` → `operations/RUNBOOK.md#upgrades-and-migrations`
- **Local dev / tests:** `development/LOCAL_DEVELOPMENT.md` → `development/TESTING_STRATEGY.md` → `/AGENTS.md`

(Paths without a leading `/` are under `/docs/`.)

---

## 9. Recommended Reading Order

1. `/DOC_INDEX.md`, then this file
2. `/docs/architecture/SYSTEM_OVERVIEW.md`
3. `/docs/development/LOCAL_DEVELOPMENT.md` (run it)
4. `/docs/architecture/REPOSITORY_MAP.md` and `/AGENTS.md`
5. `/docs/architecture/RUNTIME_FLOWS.md` §2 and §4 (startup, tool call)
6. `/docs/security/TRUST_BOUNDARIES.md` (targets are hostile)
7. `/docs/architecture/DATA_CONTRACTS.md` (what must not break)

---

## 10. Rules for Safe Changes

- MUST run `make ci` (gofmt, vet, golangci-lint, test) before pushing. Store tests need `ARTEX_TEST_PG`.
- MUST update every `tools.Store` implementation when the interface changes (see `DEPENDENCY_GRAPH.md#hidden-coupling`).
- MUST add schema changes as a new `store/migrations/NNNN_slug.sql`. MUST NOT edit an applied migration.
- MUST grep for a tool's name string across `api/`, `eval/`, `mcpserver/` and the prompts before renaming or removing it.
- MUST NOT weaken scope checks, `commandRefusal`, auth middleware or the Host/Origin checks without a security review (`/docs/security/SECURITY_MODEL.md`).
- MUST treat all target-derived data as untrusted when it can reach a prompt or a shell.
- SHOULD add a `CHANGELOG.md` entry, with Upgrade notes for behavior changes.
- Full checklist: `/docs/development/SAFE_CHANGE_ZONES.md#mandatory-checks-before-modifying-critical-modules`

---

## 11. Known Unknowns

- Whether Claude Code reads the orchestration-guide MCP resource without being asked. If it does not, "stay within constraints" may never reach the model. → `/docs/ai/PROMPTS.md` Known gaps
- Web UI controls that are stored but not enforced: intercept rules, preset `allowed_tools`, extra MCP servers. Intent or bug? → `/docs/ai/MODEL_GUARDRAILS.md#intercept-rules-are-not-enforced`
- Traffic exchange id collisions across restarts (`INSERT OR REPLACE`) are inferred, not reproduced. → `/docs/architecture/DATA_LINEAGE.md` Known gaps
- Dormant code with no non-test caller: `egress/`, TOML `config.LoadOrDefault`, traffic rewrite, upstream proxy, SOCKS5. → `/docs/architecture/SERVICE_TOPOLOGY.md#dormant-components`
- Whether the open proxy listener (`--proxy :8788` binds all interfaces) can reach the unauthenticated loopback REST API. → `/docs/security/TRUST_BOUNDARIES.md` Known gaps
