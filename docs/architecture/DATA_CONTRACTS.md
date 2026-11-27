# Data Contracts

Parent document: /CLAUDE.md
Related documents:
- /docs/architecture/RUNTIME_FLOWS.md
- /docs/architecture/DATA_LINEAGE.md
- /docs/architecture/MODULE_OWNERSHIP.md
- /docs/security/SECURITY_MODEL.md
- /docs/ai/PROMPTS.md
- /docs/operations/OBSERVABILITY.md

Read this when:
- You add or change a table, column, migration, MCP tool schema, REST payload, SSE event, plugin field, or file in the data directory.
- You need to know who produces and who consumes a structure before changing it.
- You worry about backward compatibility with an existing database, export file, plugin or token.

Purpose:
- The critical schemas in ARTEX, with producers, consumers, validation and compatibility rules.

Scope:
- Includes: PostgreSQL schema and migrations, MCP tool input/output conventions, `graph_overview` and `list_changes` output, `pg_notify` payload, REST and SSE payloads, `.artex.json` and other data-dir files, plugin JSON, identity token, traffic SQLite index, evidence files, export format, tool catalog JSON.
- Excludes: runtime ordering (see /docs/architecture/RUNTIME_FLOWS.md), where each entity flows (see /docs/architecture/DATA_LINEAGE.md), tool descriptions as prompts (see /docs/ai/PROMPTS.md), credential encryption and auth policy (see /docs/security/SECURITY_MODEL.md).

## Contract inventory

| Contract | Defined in | Producer | Consumers | Format |
|---|---|---|---|---|
| PostgreSQL schema | `store/schema.sql`, `store/migrations/*.sql` | `store.Open` | `store` package only | SQL |
| `tools.Store` interface | `tools/deps.go` | `store.Store` implements | `tools`, `api`, `mcpserver`, `plugin`, eval-runner | Go interface |
| MCP tool input schema | `tools/helpers.go` (`obj`, `str`, `intp`, `arr`, `enm`) + each `make*` | `tools` | MCP clients (Claude Code), `artex-cc tools --json` | JSON Schema |
| MCP tool result | `tools/tool.go:Result`, `mcpserver/handler.go` | tools | MCP clients | one text block, JSON string by convention |
| `graph_overview` | `tools/deps.go:Overview` | `store/exploration.go:GraphOverview` | agents | JSON |
| change cursor | `tools/changes_tools.go:ChangeCursor` | `graph_overview`, `list_changes` | agents | string `c<micros>.<kind>.<id>` |
| change notification | `store/notify.go:Change` | notifier in `main.go` | `store.ListenChanges` in `--web` processes | JSON in `pg_notify` |
| REST API | `api/*.go` structs | `api` | web UI (`web/src`) | JSON over HTTP |
| SSE events | `api/events.go`, `api/chat_runner.go`, `api/chat.go` | `api` | web UI `useSSERefresh`, `useConversationStream` | `text/event-stream` |
| `.artex.json` | `config/config.go:EngagementConfig` | `init`, eval-runner, Docker entrypoint | `serve` | JSON |
| key files | `config/identitykey.go`, `config/labelkey.go` | `serve`, `identity rotate` | identity signer, owner labeler | 64 hex chars + newline |
| `mcp-config.json` | `api/chat_runner.go:WriteMCPConfig` | `serve --web` | claude CLI child | Claude Code MCP config JSON |
| plugin manifest / invocation / result | `plugin/types.go` | plugin binary / `plugin.Exec` | `plugin` package | JSON on stdout/stdin |
| identity token | `identity/identity.go` | `artex-cc identity issue`, web runner, eval-runner | `mcpserver.IdentityMiddleware` | `ai1.<b64url payload>.<b64url mac>` |
| traffic index | `traffic/traffic.go:indexSchema`, `ftsSchema` | proxy sink | traffic tools, REST traffic, `health` | SQLite + blob files |
| evidence | `evidence/evidence.go` | `save_evidence`, `capture_command_output` | evidence tools | file + `.meta.json` |
| export | `tools/deps.go:EngagementExport` | `export_engagement` | `import_engagement` | JSON `version: 1` |
| tool catalog | `mcpserver/catalog.go:CatalogEntry` | `artex-cc tools --json` | eval-runner `serverRenewsClaims`, docs | JSON array |

## PostgreSQL schema

`store/schema.sql` creates everything with `CREATE ... IF NOT EXISTS`. Key columns only.

| Table | Key columns | Constraints worth knowing |
|---|---|---|
| `companies` | `id`, `name`, `nkey` UNIQUE, `logo` | `nkey` is the normalized name used for import upsert |
| `assets` | `id`, `type`, `task_ids BIGINT[]`, `company_id`, `domain`, `root_domain`, `ip`, `port`, `url`, `service_type`, `method`, `technologies[]`, `open_ports JSONB[]`, `extra JSONB`, `last_seen` | `type IN (root_domain, ip, subdomain, app, service, endpoint)`; partial unique indexes per type (domain, ip, url, url+method, ...). Assets are global; engagement membership is `task_ids` |
| `company_scope` | `company_id`, `kind`, `domain`, `net CIDR`, `value` | `kind IN (domain, ip, cidr, icp, keyword)`; payload check per kind |
| `explorations` | `id`, `description`, `goal`, `status` | `status IN (open, achieved, failed)` |
| `exploration_nodes` | `id`, `exploration_id`, `kind`, `payload JSONB`, `priority`, `state`, `origin`, `owner`, `claim_expires_at` (0002) | `kind IN (begin, goal, intent, fact, finding, hint)`; state set per kind (intent: open, running, paused, done, blocked, exhausted, stopped, deleted) |
| `exploration_edges` | PK (`exploration_id`, `src_id`, `rel`, `dst_id`) | `rel IN (spawns, derived_from, yields, proves)`; no self edges |
| `exploration_anchors` | (`node_id`, `asset_id`) | links graph nodes to assets |
| `task_constraints` | `exploration_id`, `kind`, `text` | `kind IN (allow, deny)` |
| `activity` | `exploration_id`, `node_id`, `worker`, `kind`, `tool`, `tool_use_id`, `summary`, `metadata` | append-only log |
| `tasks` | `id`, `goal`, `description`, `exploration_id` UNIQUE, `status`, `company_id` | one task per exploration; `status IN (created, running, paused, done, failed)` |
| `task_scope` | `task_id`, `kind`, `domain`, `net`, `value`, `source` | `kind IN (company, root_domain, subdomain, ip, cidr, icp, keyword)`; `source IN (auto, agent, manual)` |
| `intercept_rules`, `intercept_pending` | rule match/action, pending decisions | see Known gaps: no production reader or writer outside `store/intercept.go` |
| `findings` | `id`, `task_id`, `node_id`, `vulnclass`, `name`, `severity`, `summary`, `evidence`, `asset_ids JSONB`, `status`, `report`, `merged_into`, `dismissed`, `dismiss_reason` (0001), `updated_at` (0003) | `node_id` links to a `finding` graph node |
| `finding_traffic_bindings` | `finding_id`, `snapshot_id TEXT`, `role`, `position` | `snapshot_id` is a traffic SQLite exchange ID; no FK across stores |
| `task_credentials` | `task_id`, `domain`, `username`, `password`, `source`, `note` | UNIQUE (`task_id`, `domain`, `username`); `source IN (user, agent, asset_url)` (0004); `password` is `enc:<hex>` when `ARTEX_CREDENTIAL_KEY` is set |
| `coverage_ledger` | `task_id`, `surface`, `risk_area`, `outcome`, `intent_id` | UNIQUE (`task_id`, `surface`, `risk_area`); `outcome IN (reported, no_issue_found, ruled_out, not_applicable, needs_follow_up)` |
| `coverage_ledger_history` | same plus `recorded_at` | append-only |
| `target_changes` (0005) | `exploration_id`, `target`, `resource`, `kind`, `intent_id`, `original_fingerprint`, `baseline`, `baseline_change_id`, `backup`, `restored_at`, `last_observed`, `restore_attempts` | `kind IN (modify, create, delete, other)`; live-change index keyed by `target_change_resource_key(resource)` (0008) |

Store-internal bookkeeping tables:

| Table | Created by | Purpose |
|---|---|---|
| `schema_state` | `store/store.go:applySchema` | single row, SHA-256 of the last applied `schema.sql` |
| `schema_migrations` | `store/store.go:applyMigrations` | `version`, `name`, `checksum`, `applied_at` |
| `store_backfills` | `store/backfill.go` | one-shot Go backfills (`asset_url_normalize`) |

## Migrations 0001–0008

| File | Change | Type |
|---|---|---|
| `0001_finding_triage.sql` | `findings.merged_into`, `dismissed`, `dismiss_reason` + indexes | additive |
| `0002_intent_claims.sql` | `exploration_nodes.claim_expires_at` | additive |
| `0003_findings_updated_at.sql` | `findings.updated_at` backfilled, NOT NULL, trigger | additive + data |
| `0004_credential_source_asset_url.sql` | widen `task_credentials.source` check to `asset_url` | constraint change |
| `0005_target_changes.sql` | new `target_changes` table + live index | additive |
| `0006_backfill_dead_goal_proofs.sql` | move `proves` edges from merged findings to their root; delete proofs from dismissed/merged findings; reopen goals left unproven | data fix |
| `0007_backfill_credential_domains.sql` | normalize credential `domain` (trim Unicode space, lowercase, drop trailing dot), merge colliding rows, delete losers | destructive data fix |
| `0008_target_change_resource_case.sql` | `target_change_resource_key()` (fold case for Windows paths and registry keys), replace live index | function + index |

## Schema evolution rules

Enforced by `store/store.go:applyMigrations`:

- File names MUST match `^[0-9]{4}_[a-z0-9_]+\.sql$`, version > 0, unique.
- An applied migration MUST NOT change. Name or SHA-256 mismatch aborts `store.Open` (`checksum changed`), so `serve` exits.
- An applied migration MUST stay in the binary. Missing aborts startup.
- New migrations MUST be appended. A missing version lower than the highest applied one aborts startup.
- Each migration runs in its own transaction with its `schema_migrations` row.
- Schema and migrations run under `pg_advisory_lock(7337741001)`; `BackfillAssetURLs` takes the same lock.

Consequences:
- `schema.sql` re-runs as a whole whenever its bytes change. It only creates missing objects. Changing a column inside an existing `CREATE TABLE` does nothing on an existing database. Column changes MUST go into a new migration.
- Downgrade is not supported: an older binary refuses a database with migrations it lacks.
- 0007 deletes rows. Re-running is impossible by design; a restore needs a backup.

## MCP tool input schema conventions

From `tools/helpers.go` and the tool constructors:

| Convention | Rule |
|---|---|
| Top level | Always `{"type":"object","properties":{...},"required":[...]}` via `obj`; blank required names are dropped |
| Types | `str`, `intp` (`integer`), `arr(items)`, `enm(values)`; nested items often only `{"type":"object"}` (no deep schema) |
| IDs | Parsed with `pid`: accepts a JSON number or a numeric string; anything else becomes 0 |
| Batch vs single | Many write tools accept an array (`intents`, `facts`, `assets`) or top-level single fields (`batchOrSingle`) |
| Limits | `maxTextLen` 10,000 bytes per text field (`validateTextLen`), `maxBatchLen` 500 items |
| Severities | `critical`, `high`, `medium`, `low` |
| Validation | Done in Go after `json.Unmarshal`. mcp-go does not validate against the schema (inferred: `convertTool` only passes the raw schema). |
| Read-only | `Tool.ReadOnly` maps to MCP `readOnlyHint` and suppresses the change notifier |

Plugin tool schemas come from the plugin manifest unchanged (`plugin/register.go:schemaToMap`).

## MCP tool result envelope

- `tools.Result{Content string, IsError bool}`.
- Success → `mcp.NewToolResultText(Content)`. Error → `mcp.NewToolResultError(Content)`. Go errors from `Run` also become tool errors, never JSON-RPC errors.
- `Content` is usually JSON from `jsonResult`. Batch writes return `{"ids":[...],"errors":{"<index>":"msg"}}` (`formatBatchResult`). Some tools return plain text (`generate_report`, `switch_engagement`).

## graph_overview output

`tools/deps.go:Overview`, built by `store/exploration.go:GraphOverview`. Most-consumed output: every agent loop starts here.

| Field | Content |
|---|---|
| `task` | task row summary |
| `goals`, `hints` | node maps |
| `open_intents`, `running_intents`, `recent_done_intents` | running intents carry `claimed_by` (label) and `claim_expires_at`, or `claim_expired` |
| `done_intents_total`, `frontier_open` | counts |
| `findings_total`, `findings_dismissed`, `findings_merged`, `finding_list` | finding summaries |
| `facts`, `recent_facts` | count and last 10 facts |
| `coverage` | `entries`, `gaps` counts |
| `task_credentials` | `id`, `domain`, `username`, `source`, `note` (no password) |
| `changes_cursor` | first cursor for `list_changes` |
| `unrestored_target_changes` | live target changes |

Compatibility: fields use `omitempty`. Agents MUST treat a missing list as empty.

`list_changes` cursor: `c<unix micros>.<kind>.<id>` or an RFC 3339 timestamp (`tools/changes_tools.go:ParseChangeCursor`). Rows are keyed on `updated_at`, so an uncommitted write that is stamped earlier than a later-read row can be missed (`store/changes.go:11-14`).

## Change notification payload

`store/notify.go:Change`, channel `artex_changes`:

```json
{"tool":"record_fact","task_id":1,"exploration_id":1,"node_id":0,"origin":"<16 hex>"}
```

- `node_id` is set only for tools whose name contains `intent`, from the `node_id` argument.
- Payload MUST stay under 7,999 bytes (`maxChangePayload`).
- Consumers ignore malformed payloads and rows whose `origin` equals their own or whose `exploration_id` differs.

## REST API payloads

All routes are under `/api/` and registered in `api/api.go:Handler`. Common rules:

- Responses: `writeJSON`; errors are `{"error":"<msg>"}` (`api/json.go`).
- Request bodies: `decodeBody` caps at 1 MiB. Some handlers (for example `api/hints.go`) use `json.NewDecoder` directly without the cap.
- Writes (non GET/HEAD/OPTIONS) MUST pass `sameOriginWrites` (`Sec-Fetch-Site` not cross/same-site; `Origin` host equals `Host`, or no `Origin`).
- Auth: `artex-session` cookie when auth is required (`api/auth.go`).

Key structs:

| Struct | File | Notes |
|---|---|---|
| `Conversation` | `api/chat_types.go` | `id`, `title`, `model`, `agent`, `system_prompt`, `session_id`, `status` (`idle`/`running`), timestamps |
| `CreateConversationRequest`, `UpdateConversationRequest`, `SendMessageRequest` | `api/chat_types.go` | `message` required on send |
| `ChatEvent` | `api/chat_types.go` | `seq`, `kind` (`user`, `text`, `thinking`, `tool_use`, `tool_result`, `result`, `error`), `text`, `tool_name`, `tool_id`, `input`, `is_error`, `usage`, `time` |
| `LLMSettings` | `api/llm_settings.go` | `backend`, `default_model`, `master_model`, `subagent_model`, `subagent_strategy`, `max_parallel_subagents`, `max_turns`, `max_conversations`, `thinking`, `global_system_prompt` |
| `MCPServerConfig` | `api/mcp_config.go` | stored in `mcp_servers.json`; name `artex` reserved |
| `InterceptRule`, `Approval` | `api/intercept.go` | stored in `intercept_rules.json`, `approvals.json` |
| `AuthConfig` | `api/auth.go` | `password_hash` (bcrypt), `hmac_key`; stored in `auth.json` |
| `tools.Credential` | `tools/deps.go` | `GET /api/credentials` returns decrypted `password` |
| `traffic.ExchangeMeta` | `traffic/traffic.go:1161` | traffic list rows; bodies only via detail route |

## SSE events

Global stream `GET /api/events`: each message is `data: {"type":"<event>","data":<any>}`, no `event:` or `id:` line, keepalive comment every 15 s.

| Event | Producer | Data |
|---|---|---|
| `finding_added`, `findings_changed`, `asset_added`, `graph_changed`, `traffic_changed`, `store_changed`, `refresh` | `api/events.go:flushChanges` (tool → event map `changeEvents`; unknown tools → `refresh`) | `{"count":n}` |
| `graph_changed` | `POST /api/constraints` | `{"action":"add_constraint","id":..}` |
| `findings_changed` | `POST /api/findings/{id}/dismiss` | `{"action":"dismiss","finding_id":..}` |
| `node_added` | `POST /api/hints` | `{"id","kind":"hint","label"}` |
| `conversation_created`, `conversation_updated`, `conversation_deleted` | `api/chat.go` | conversation or `{"id"}` |
| `conversation_status` | `api/chat_runner.go:publishStatus` | `{"id","status"}` (`started`, `running`, `idle`, `stopped`) |

Per-conversation stream `GET /api/conversations/{id}/stream`: `id: <seq>` + `data: <ChatEvent>`; supports `Last-Event-ID` backfill from `events.jsonl`.

Consumer: `web/src/hooks/useSSERefresh.ts:invalidations` maps each event to React Query keys. Adding an event name without updating that map means the UI ignores it.

## Data-directory files

All relative to `--data`.

| Path | Writer | Reader | Mode / note |
|---|---|---|---|
| `.artex.json` | `config.SaveEngagement` (init) | `config.LoadEngagement` (serve) | 0600; `{"task_id","exploration_id","goal","description"}` |
| `identity.key` | `config.IdentityKey`, `RotateIdentityKey` | `identity.Signer` (reloads on inode/mtime/size change, ≤ 1/s) | 64 hex chars |
| `owner-label.key` | `config.OwnerLabelKey` | `tools.OwnerLabeler` | 64 hex chars; created with `os.Link` to win first-start races |
| `.perms-tightened` | `config.PrepareDataDir` | same | marker |
| `mcp-config.json` | `api.WriteMCPConfig` (every `--web` start) | claude child | 0600; contains the `/mcp` bearer token |
| `chat-mcp/<id>.json` | `Runner.conversationMCPConfig` | claude child | 0600; bearer + identity token; deleted on exit |
| `conversations/<id>/meta.json`, `events.jsonl` | `ChatStore` | REST, SSE backfill | |
| `settings/llm.json`, `agents/`, `skills/`, `workspace/`, `auth.json`, `mcp_servers.json`, `intercept_rules.json`, `approvals.json` | `api` FileStore | `api` | |
| `evidence/<task_id>/<evid>_<name>` + `.meta.json` | `evidence.Store.Save` | evidence tools | 0700 dir |
| `traffic/_ca/mitmproxy-ca.pem` / `mitmproxy-ca-cert.pem` | `init` or go-mitmproxy | proxy; plugins and tools trust the cert | key chmod 0600 by `traffic.Open` |
| `traffic/_index/index.sqlite`, `traffic/_blobs/sha256/<2>/<hash>.bin` | proxy sink | traffic tools, REST, `health` | 0700 dirs |

`config.Config` and `config.LoadOrDefault` (JSON/TOML) have no non-test caller. They are not a live contract.

## Plugin contract

`plugin/types.go`. Full author guide: `site/src/content/docs/docs/plugins.md`.

| Message | Direction | Shape |
|---|---|---|
| Manifest | plugin stdout on `--manifest` (10 s) | `{"name","description","version","tools":[{"name","description","schema"}]}` |
| Invocation | stdin per call (5 min timeout) | `{"tool","input":<args>,"config":{"engagement":{"id","exploration_id","name"},"in_scope":[{"kind","value","reason"}],"data_dir","proxy":{"url","ca_cert"}}}` |
| Result | plugin stdout | `{"content":[{"type","text"}],"isError":bool,"assets":[..],"facts":[..],"findings":[..]}` |

Rules: tool name becomes `<manifest.name>_<tool.name>`; result items must match one `insert_assets` asset, one `record_fact` fact, or a `report_finding` input; more than 500 items persists nothing; a non-zero exit is an error and nothing persists.

## Identity token

`identity/identity.go`.

- Format: `ai1.<base64url(payload)>.<base64url(HMAC-SHA256)>`, max 2,048 bytes.
- Payload: `{"n":<name>,"k":<key id>,"iat":<unix>,"exp":<unix>}`.
- MAC: HMAC-SHA256 over `"artex-identity-v1\x00" + <payload b64>` with `identity.key`.
- Key ID: first 8 hex chars of SHA-256(key).
- Name: `^[a-z0-9][a-z0-9._/-]{0,63}$`. Prefixes `chat/` and `eval/` are reserved for built-in issuers (`identity.Reserved`).
- TTL: default 7 days, max 30 days; 60 s clock skew on verify.
- Rotation: `identity rotate` replaces the key file; all tokens fail with `unknown_key`.
- Transport: HTTP header `X-Artex-Identity`. Logs redact tokens to `ai1.[redacted]` (`mcpserver/redact_log.go`).

## Traffic index (SQLite)

`traffic/traffic.go:indexSchema`, file `traffic/_index/index.sqlite`, WAL, `busy_timeout(5000)`, `auto_vacuum=incremental` on new files.

| Table | Key columns |
|---|---|
| `exchanges` | `id` (`<unix seconds>-<seq mod 10000>`), `ts`, `host`, `method`, `url_template`, `url`, `status`, `content_type`, `req_len`, `resp_len`, `path` |
| `exchange_bodies` | `req_head`, `req_body`, `req_blob`, `resp_head`, `resp_body`, `resp_blob` |
| `blob_refs` | (`hash`, `exchange_id`) for blob GC |
| `stream_messages` | WebSocket/SSE frames per exchange, `direction`, `payload`/`payload_blob`, `truncated` |
| `exchange_rewrites` | rewrite/hook trace per exchange |
| `raw_tcp_streams`, `raw_udp_datagrams` | SOCKS5 / transparent capture (no production caller starts them) |
| `ex_fts` | FTS5 trigram, contentless |

Limits: inline body ≤ 256 KiB, else blob + preview; stream payload ≤ 1 MiB, ≤ 10,000 messages or 32 MiB per stream.

Schema evolution: no version table. `initIndex` uses `IF NOT EXISTS` plus `ensureExchangeRewritesHookColumns` (ad hoc `ALTER TABLE ADD COLUMN`). New columns SHOULD follow that pattern.

## Export / import format

`tools/deps.go:EngagementExport`: `version` (1), `exported_at`, `goal`, `description`, `nodes`, `edges`, `constraints`, `assets`, `findings`, `credentials`, `coverage`, `scope`, optional `company_id`, `companies`, `target_changes`. Entities are `map[string]any`, not typed.

- Producer: `store/export.go:ExportEngagementData` (passwords decrypted to plaintext).
- Consumer: `store/export.go:ImportEngagementData` rejects only `version < 1`. A future `version: 2` file is accepted and parsed as v1.
- IDs are remapped on import. Companies upsert by `nkey`.
- Excluded: traffic, evidence, bindings, activity, coverage history, chat data.

## Known gaps / uncertainties

- `intercept_rules` / `intercept_pending` (PG) and `intercept_rules.json` / `approvals.json` (files) are two parallel intercept models. `store.CheckIntercept` has no caller, and nothing creates approvals. Rules are stored but, as far as the Go code shows, never enforced.
- `mcp_servers.json` is editable through REST, but `Runner.Start` passes only the artex config with `--strict-mcp-config`. Added servers appear unused by chat (inferred from `api/chat_runner.go:247-266`).
- Traffic exchange IDs reset their sequence on each process start and are written with `INSERT OR REPLACE` (`traffic/traffic.go:804`). A restart within the same second, or >10,000 exchanges in one second, can overwrite an earlier exchange and silently repoint `finding_traffic_bindings` (inferred, not reproduced).
- `finding_traffic_bindings.snapshot_id` has no referential link to the traffic DB. `traffic_clear` or `DeleteHost` leaves dangling bindings (inferred).
- Whether mcp-go validates tool input against the schema was not verified in the vendored library.
- The full JSON shape of each map inside `Overview` and `EngagementExport` is built ad hoc in `store/*.go`. It is not frozen by a type. Treat it as best-effort.
- REST payloads for assets, findings, graph, coverage, activity and search were not enumerated field by field.
