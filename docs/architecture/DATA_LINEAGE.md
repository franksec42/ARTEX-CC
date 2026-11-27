# Data Lineage

Parent document: /CLAUDE.md
Related documents:
- /docs/architecture/DATA_CONTRACTS.md
- /docs/architecture/RUNTIME_FLOWS.md
- /docs/architecture/SERVICE_TOPOLOGY.md
- /docs/security/SECURITY_MODEL.md
- /docs/ai/MODEL_GUARDRAILS.md

Read this when:
- You need to know where an asset, finding, credential, traffic exchange, evidence file, intent, goal proof, target change or report comes from and who reads it.
- You change a write path and must find every downstream consumer.
- You assess what data reaches the model, the browser or an export file.

Purpose:
- Origin → transform → storage → consumers for each core entity.

Scope:
- Includes: assets, findings, evidence, traffic exchanges, credentials, intents and claims, goals and proofs, target changes, reports, exports, chat transcripts.
- Excludes: column definitions (see /docs/architecture/DATA_CONTRACTS.md), step ordering (see /docs/architecture/RUNTIME_FLOWS.md), encryption and access policy (see /docs/security/SECURITY_MODEL.md).

## Storage locations at a glance

| Store | Entities | Shared across engagements? |
|---|---|---|
| PostgreSQL | tasks, explorations, graph nodes/edges, assets, findings, credentials, scope, coverage, target changes, activity | Yes: one DB holds every engagement; `assets` rows are shared via `task_ids` |
| `traffic/_index/index.sqlite` + `traffic/_blobs` | HTTP exchanges, stream frames, rewrite traces | Yes: per data dir, not per engagement |
| `evidence/<task_id>/` | evidence files + `.meta.json` | No: keyed by task ID |
| `conversations/`, `settings/`, other api files | web chat and UI settings | Per data dir |
| MCP result text / SSE / REST | transient copies | n/a |

## Assets

| Stage | Detail |
|---|---|
| Origin | `insert_assets` (agent), `ingest_scanner_output` / `ingest_masscan` (scanner text pasted by the agent), plugin `assets[]` (via `insert_assets`), `import_engagement`. `enrich_domain` / `enrich_ip` / `enrich_service` only scope-check and return DNS/HTTP data; they write nothing (`tools/enrich_tools.go`). |
| Validate | `insert_assets` checks `Store.IsInScope` per asset (`tools/asset_tools.go:104`). Ingest tools skip this check (`tools/ingest_tools.go:68`, `:202`). |
| Transform | `store/assets.go:insertAssetReturningID`: `NormalizeAssetURL`, `DomainKey`; upsert on per-type unique keys; merge `task_ids`; bump `last_seen`. URL userinfo is stripped and saved as a credential with `source='asset_url'` (`saveAssetURLCredential`). |
| Store | `assets` (global row), `exploration_anchors` when nodes cite `asset_ids` |
| Consumers | `list_assets`, `list_untested_assets`, `list_changes`, `graph_overview` (indirect), `generate_report`, `export_engagement`, REST `/api/assets*`, SSE `asset_added` |

Hidden coupling: unique indexes are global, not per task. A second engagement inserting the same domain/IP/URL merges into the existing row and appends its task ID. Field updates from one engagement are visible to the other.

## Findings

| Stage | Detail |
|---|---|
| Origin | `report_finding` (agent), plugin `findings[]`, `ingest_scanner_output` (nuclei etc., `worker = scanner:<name>`), `import_engagement` |
| Transform | `Store.AddFinding` (`store/findings.go`) in one transaction: `findings` row, `exploration_nodes` row of kind `finding`, `exploration_anchors` to assets, `yields` edge from the intent when `intent_id` is set. Returns possible duplicates. Claim renewal on `intent_id`. |
| Mutate | `merge_findings` (sets `merged_into`), `dismiss_finding` and `POST /api/findings/{id}/dismiss` (sets `dismissed`, revokes `proves` edges and may reopen goals via `revokeGoalProofsTx`), `bind_finding_traffic` |
| Store | `findings`, `exploration_nodes`, `finding_traffic_bindings` |
| Consumers | `list_findings`, `graph_overview`, `list_changes`, `generate_report` (`ListFindingsForReport`), `export_engagement`, REST `/api/findings*`, SSE `finding_added` / `findings_changed` |

## Evidence

| Stage | Detail |
|---|---|
| Origin | `save_evidence` (base64 content from the agent, size-capped) and `capture_command_output` (runs `sh -c` after `commandRefusal` and per-target scope checks; 30 s timeout) |
| Validate | finding must exist (`Store.FindingExists`); kind in `screenshot, poc_output, request_response, config_file, log_extract, other`; filename sanitized |
| Store | `evidence/<task_id>/<ev id>_<filename>` + `.meta.json` (`evidence/evidence.go:Save`), SHA-256 recorded |
| Consumers | `list_evidence`, `get_evidence`, the agent (command output preview ≤ 500 bytes) |
| Not consumed by | `generate_report`, `export_engagement`, the REST API (no evidence route found) |

## Traffic exchanges

| Stage | Detail |
|---|---|
| Origin | Any client routed through `--proxy` (agent shell tools, plugins given `proxy.url`, a browser), and `traffic_replay` |
| Transform | `sink` addon; optional rewrite rules/hooks (no production setter); header sanitize; body inline (≤ 256 KiB) or spilled to content-addressed blob; FTS trigram index of text bodies |
| Store | `traffic/_index/index.sqlite` (`exchanges`, `exchange_bodies`, `stream_messages`, `exchange_rewrites`, `ex_fts`), `traffic/_blobs/sha256/...` |
| Consumers | `traffic_search`, `traffic_get`, `traffic_blob`, `traffic_messages`, `traffic_hosts`, `traffic_stats`, `traffic_timeline`, `traffic_patterns`, `traffic_har_export`, `traffic_replay`; REST `/api/traffic*`; `bind_finding_traffic` (PG reference by exchange ID); `artex-cc health --data` |
| Delete | `traffic_clear` (`DeleteAll` / `DeleteHost`) with blob GC |

Risks:
- Target-controlled bytes flow verbatim into tool results the model reads (indirect prompt-injection surface; see /docs/ai/MODEL_GUARDRAILS.md).
- No engagement or scope tag on exchanges. Every engagement served from one data dir sees the same traffic.

## Credentials

| Stage | Detail |
|---|---|
| Origin | `save_task_credential` (`source='agent'`), asset URL userinfo (`source='asset_url'`, from `insert_assets`, ingest, import, and `BackfillAssetURLs` at startup), `import_engagement` (keeps exported `source`) |
| Transform | domain normalized (`DomainKey`; migration 0007 normalized old rows); upsert on (`task_id`, `domain`, `username`); password AES-256-GCM encrypted to `enc:<hex>` when `ARTEX_CREDENTIAL_KEY` is set |
| Store | `task_credentials` |
| Consumers (plaintext password) | `list_task_credentials` (model), `export_engagement` (model / any MCP client), REST `GET /api/credentials` (browser) |
| Consumers (no password) | `graph_overview` `task_credentials` |

Risk: export decrypts. An export file holds plaintext passwords even when the DB is encrypted. Importing into a server without a key stores them in plaintext.

## Intents and claims

```mermaid
flowchart LR
    A[add_intent] -->|AddIntents dedupe by summary+assets| N[(exploration_nodes kind=intent state=open)]
    N -->|start_intent ClaimIntent| R[state=running owner claim_expires_at]
    R -->|record_fact / report_finding / record_coverage with intent_id| RN[RenewIntentClaims]
    RN --> R
    R -->|complete_intent| D[state=done owner NULL]
    R -->|cancel_intent| S[state=stopped owner NULL]
    R -->|lease lapses| X[claim_expired: claimable again]
    X -->|start_intent| R
    N --> GO[graph_overview]
    R --> GO
    R --> LC[list_changes + my_claims]
    R --> NT[pg_notify artex_changes]
```

- Holder string: `id:<identity>[/owner:<o>]`, `<session>[/owner:<o>]` or `owner:<o>` (`tools/claim.go:ClaimOwner`). Raw holders never leave the DB; consumers see `OwnerLabel` HMAC labels.
- Consumers: agents through `graph_overview`, `list_changes`, `list_sessions`; web UI graph via REST; eval-runner reads the DB directly for coordination scoring (`eval/cmd/eval-runner/coordination.go`).

## Goals and proofs

| Stage | Detail |
|---|---|
| Origin | `set_goals` (once; later with `append: true`), `import_engagement` |
| Prove | `prove_goal` → tool checks goal kind and evidence kind (fact needs confidence `observed`) → `Store.ProveGoal` inserts a `proves` edge and sets goal `met` |
| Revoke | dismissing or merging a finding removes its `proves` edges and reopens goals with no remaining live proof (`revokeGoalProofsTx`; migration 0006 repaired historical rows) |
| Close | `goal_met` marks the whole task `done` (`Store.CompleteEngagement`) |
| Consumers | `graph_overview`, `list_changes`, REST `/api/tasks/{id}/goals`, `generate_report` (goal text) |

## Target changes

| Stage | Detail |
|---|---|
| Origin | `record_target_change` before an agent modifies a host |
| Transform | `Store.RecordTargetChange` (`store/target_changes.go:67`) finds live changes on the same (`target`, `target_change_resource_key(resource)`); the first one's fingerprint becomes the `baseline`; later ones get a warning and `baseline_change_id` |
| Restore | `record_target_restore` (`:139`) compares the observed fingerprint with the baseline; only a match sets `restored_at`; attempts counted |
| Consumers | `graph_overview.unrestored_target_changes`, `list_changes`, `generate_report` (unrestored section), `export_engagement` |

## Reports and exports

```mermaid
flowchart LR
    PG[(PostgreSQL)] --> GR[generate_report]
    GR -->|report.Markdown| MD[Markdown text in tool result]
    PG --> EX[export_engagement]
    EX -->|decrypt credentials| JS[JSON v1 or CSV in tool result]
    JS -->|agent passes as string| IM[import_engagement]
    IM -->|remap IDs, re-encrypt| PG
    TR[(traffic sqlite)] -.not exported.-> EX
    EV[evidence files] -.not exported.-> EX
```

- Reports are never written to disk by ARTEX. The model or operator saves the text.
- Export/import passes through the model's context as a tool result and a tool argument. Large engagements may not fit (inferred).

## Chat transcripts (web UI)

Origin: browser message and claude CLI stream-json. Transform: `parseClaudeLine` → `ChatEvent`. Store: `conversations/<id>/events.jsonl`, `meta.json` (`session_id` for `--resume`). Consumers: REST `/api/conversations/{id}/messages`, SSE `chat:<id>`, `/api/usage` (inferred from route names). Not in PostgreSQL, not exported.

## Combined lineage

```mermaid
flowchart TB
    subgraph Sources
        AG[Agent via MCP]
        SC[Scanner output]
        PL[Plugins]
        PX[Proxy clients]
        UI[Browser REST]
        IMP[Import JSON]
    end
    subgraph Stores
        PG[(PostgreSQL)]
        SQ[(traffic sqlite + blobs)]
        EVF[evidence dir]
        CHF[conversations dir]
    end
    AG -->|tools| PG
    AG -->|save_evidence, capture_command_output| EVF
    SC -->|ingest_*: no scope check| PG
    PL -->|insert_assets, record_fact, report_finding| PG
    PX -->|sink| SQ
    AG -->|traffic_replay| SQ
    UI -->|hints, constraints, dismiss| PG
    UI -->|chat| CHF
    IMP --> PG
    PG -->|graph_overview, list_*| AG
    SQ -->|traffic_* raw content| AG
    PG -->|REST + SSE| UI
    SQ -->|REST| UI
    PG -->|bindings by exchange id| SQ
```

## Known gaps / uncertainties

- Traffic exchange ID reuse after a restart can overwrite an older exchange (`INSERT OR REPLACE`, `traffic/traffic.go:804`) and change what a finding binding points to (inferred).
- `/api/usage` lineage (chat cost/tokens) was inferred from route names, not read.
- Activity rows (`log_activity`, `activity` table) are not covered in detail.
