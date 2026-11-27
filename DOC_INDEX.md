<!-- This file is the compressed routing layer for repository documentation. -->
<!-- Read this first. Load only what you need for your task. -->
<!-- Full engineering map: /CLAUDE.md -->

# DOC_INDEX.md

## Repository Identity

**Project:** ARTEX-CC (`artex-cc`)
**Purpose:** MCP tool server for autonomous pentesting driven by Claude Code. It holds engagement state, records traffic and stores evidence. The model does the reasoning.
**Stack:** Go (single binary) · PostgreSQL · SQLite traffic index · React web UI (embedded) · Astro docs site
**Architecture:** modular monolith; tool server for an external agent
**AI present:** yes, indirectly. No model API calls. The `claude` CLI is the MCP client or a child process (web chat, eval).

Running a pentest rather than changing code → `/docs/operations/RUNBOOK.md`.
Full map and loading guide → `/CLAUDE.md`. Contributor rules → `/AGENTS.md`.

---

## Documentation Domains

| Domain | Authoritative file(s) |
|---|---|
| System purpose | `/docs/architecture/SYSTEM_OVERVIEW.md` |
| Code layout / ownership | `/docs/architecture/REPOSITORY_MAP.md`, `/docs/architecture/MODULE_OWNERSHIP.md` |
| Coupling / call paths | `/docs/architecture/DEPENDENCY_GRAPH.md`, `/docs/architecture/CALL_GRAPH.md` |
| Runtime behavior | `/docs/architecture/RUNTIME_FLOWS.md`, `/docs/architecture/RUNTIME_DEPENDENCY_TREE.md` |
| Data | `/docs/architecture/DATA_CONTRACTS.md`, `/docs/architecture/DATA_LINEAGE.md` |
| Topology | `/docs/architecture/SERVICE_TOPOLOGY.md` |
| Change impact | `/docs/architecture/CHANGE_BLAST_RADIUS.md`, `/docs/development/SAFE_CHANGE_ZONES.md` |
| AI / agents | `/docs/ai/AI_SYSTEM_MAP.md`, `PROMPTS.md`, `LLM_ARCHITECTURE.md`, `AGENT_WORKFLOWS.md`, `MODEL_GUARDRAILS.md`, `AI_PIPELINE_MAP.md` |
| Operations | `/docs/operations/RUNBOOK.md`, `OBSERVABILITY.md`, `FAILURE_MODES.md`, `DEPLOYMENT.md`, `OPERATIONAL_FAILURE_GRAPH.md` |
| Security | `/docs/security/SECURITY_MODEL.md`, `/docs/security/TRUST_BOUNDARIES.md` |
| Integrations | `/docs/integrations/EXTERNAL_INTEGRATIONS.md` |
| Development | `/docs/development/LOCAL_DEVELOPMENT.md`, `/docs/development/TESTING_STRATEGY.md` |
| Release history | `/CHANGELOG.md` |

---

## Task Routing

Load in order. Stop when you have enough. Paths are under `/docs/` unless they start with `/`.

| Task | Load |
|---|---|
| First look | `/CLAUDE.md` → `architecture/SYSTEM_OVERVIEW.md` |
| Trace architecture | `architecture/REPOSITORY_MAP.md` → `architecture/RUNTIME_FLOWS.md` → `architecture/DEPENDENCY_GRAPH.md` |
| Debug runtime | `architecture/RUNTIME_FLOWS.md` → `operations/OBSERVABILITY.md` → `operations/FAILURE_MODES.md` → `architecture/CALL_GRAPH.md` |
| Change schema / contract | `architecture/DATA_CONTRACTS.md` → `architecture/CHANGE_BLAST_RADIUS.md` → `architecture/DATA_LINEAGE.md` |
| Add / change MCP tool | `/AGENTS.md` → `architecture/CHANGE_BLAST_RADIUS.md` → `ai/PROMPTS.md` → `ai/MODEL_GUARDRAILS.md` |
| Change integration | `integrations/EXTERNAL_INTEGRATIONS.md` → `architecture/SERVICE_TOPOLOGY.md` |
| Security review | `security/SECURITY_MODEL.md` → `security/TRUST_BOUNDARIES.md` → `ai/MODEL_GUARDRAILS.md` |
| Prompt / model change | `ai/AI_SYSTEM_MAP.md` → `ai/PROMPTS.md` → `ai/LLM_ARCHITECTURE.md` → `ai/MODEL_GUARDRAILS.md` → `ai/AI_PIPELINE_MAP.md` |
| Incident | `operations/RUNBOOK.md` → `operations/FAILURE_MODES.md` → `operations/OPERATIONAL_FAILURE_GRAPH.md` |
| Deploy / release | `operations/DEPLOYMENT.md` → `operations/RUNBOOK.md` |
| Local dev / tests | `development/LOCAL_DEVELOPMENT.md` → `development/TESTING_STRATEGY.md` → `/AGENTS.md` |

---

## High-Risk Areas (load docs before changing)

| Zone | Risk | Load |
|---|---|---|
| `tools/evidence_tools.go` (`capture_command_output`) | Model-driven `sh -c`; the denylist is not a sandbox | `ai/MODEL_GUARDRAILS.md`, `security/TRUST_BOUNDARIES.md` |
| `store/scope.go`, enrich, ingest | Scope gaps let the model act out of scope | `ai/MODEL_GUARDRAILS.md` |
| `traffic/` + `traffic_*` tools | Hostile content reaches the model (prompt injection) | `security/TRUST_BOUNDARIES.md` |
| `tools/deps.go` (`tools.Store`) | Five implementations; `store` imports `tools` | `architecture/DEPENDENCY_GRAPH.md` |
| `store/migrations/`, `store/schema.sql` | Checksummed; an edit or downgrade blocks startup | `architecture/DATA_CONTRACTS.md` |
| Tool name strings | Coupled to prompts, `api/events.go`, `api/tools_api.go`, eval | `architecture/CHANGE_BLAST_RADIUS.md` |
| `api/auth.go`, `api/security.go`, `/mcp` bearer | Only barrier in front of shell-capable tools | `security/SECURITY_MODEL.md` |
| `api/chat_runner.go`, `plugin/` | Spawn processes that inherit secrets | `security/SECURITY_MODEL.md`, `ai/LLM_ARCHITECTURE.md` |

---

## Do Not Load Unless Directly Relevant

- `/docs/architecture/RUNTIME_FLOWS.md` in full (~420 lines): load one flow section.
- `/docs/operations/RUNBOOK.md` in full (~310 lines): load the section you need.
- `/docs/architecture/DATA_CONTRACTS.md` in full: jump to the contract you are changing.
- `/docs/EVAL_PLAN.md`, `/docs/HTB_TEST_PLAN.md`, `/docs/MULTI_AGENT_EVAL_PLAN.md`: eval design only.
- `/docs/CLIENT_IDENTITY_PLAN.md`: historical proposal; `identity/` is now implemented.
- `site/`, `web/node_modules`, `CHANGELOG.md` history older than the current release.

---

## Rules for AI Assistants

- This file routes. `/CLAUDE.md` maps. Sub-documents are authoritative.
- Each topic has one canonical home. Link to it; do not duplicate it.
- Load the minimum set of documents for the task.
- After a change, update the sub-document's "Known gaps / uncertainties" if you confirm or refute an item in it.
