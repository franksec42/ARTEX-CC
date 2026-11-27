# Failure Modes

Parent document: /CLAUDE.md
Related documents:
- /docs/operations/RUNBOOK.md
- /docs/operations/OPERATIONAL_FAILURE_GRAPH.md
- /docs/operations/OBSERVABILITY.md
- /docs/architecture/RUNTIME_DEPENDENCY_TREE.md
- /docs/ai/AI_PIPELINE_MAP.md

Read this when:
- `serve` will not start, or a running engagement degrades.
- You need containment and recovery steps for a specific symptom.

Purpose:
- Catalogue known failure scenarios with symptom, probable cause, containment, and recovery, grounded in the code paths that produce them.

Scope:
- Includes: startup failures, runtime degradation of PostgreSQL, proxy, claude CLI, plugins, disk, keys, leases.
- Excludes: propagation analysis (see /docs/operations/OPERATIONAL_FAILURE_GRAPH.md), AI-quality failures such as hallucinated findings (see /docs/ai/AI_PIPELINE_MAP.md), security incidents (see /docs/security/SECURITY_MODEL.md).

## Startup failures (process exits)

`cmdServe` exits with status 1 on each of these (`cmd/artex-cc/main.go:255-425`). Nothing is partially served.

| Symptom (stderr) | Probable cause | Containment | Recovery |
|---|---|---|---|
| `error: PostgreSQL connection string is required` | No `--pg`, no `ARTEX_PG` | None needed | Pass `--pg` or set `ARTEX_PG`. In MCP configs prefer `env.ARTEX_PG` to keep the password out of args. |
| `failed to open store ... ping:` | PG down, wrong host/port/credentials, TLS mismatch | Stop clients that respawn the server in a loop | Start PG (`docker compose up -d postgres`), verify with `artex-cc health --pg DSN`. |
| `failed to open store ... advisory lock` / hangs at startup | Another process holds advisory lock `7337741001` (long schema apply or a stuck session) | Do not start more servers | Find the holder in `pg_locks` (`locktype='advisory'`), let it finish or terminate that backend. |
| `apply schema: ... deadlock detected` | `schema.sql` changed in this version and was re-executed while other servers ran queries (`store/store.go:163-165`) | Stop all other `serve` processes on the DB | Retry the start alone. |
| `migration NNNN (name): checksum changed (database X, file Y)` | Binary embeds an edited migration file; or DB was migrated by a dev build | Do not edit `schema_migrations` blindly | Run the binary that applied it. If the DB came from a dev build, restore a dump taken before that build. Never ship edited migrations (see /docs/development/SAFE_CHANGE_ZONES.md). |
| `migration NNNN (...) is applied but missing from this binary` | Downgrade | Stop | Upgrade back, or restore the pre-upgrade dump. Downgrade is unsupported. |
| `migration ... is older than applied ...; migrations must be appended` | A branch added a migration numbered below one already applied | Stop | Renumber the new migration above the max applied version (dev issue). |
| `migration NNNN (...): <SQL error>` | Data violates a migration (for example 0007 dedupe of credentials) | That migration's transaction rolled back; earlier ones stay applied | Fix the data by hand from the error, restart. Back up first. |
| `failed to backfill asset urls` | Asset URL normalization collided or failed (`store/backfill.go`) | Whole backfill transaction rolled back, marker not written | Fix the offending row named in the error, restart. Load `ARTEX_CREDENTIAL_KEY` first: the backfill writes credentials. |
| `invalid credential key` | `ARTEX_CREDENTIAL_KEY` not hex or not 32 bytes | None | Fix or unset. `openssl rand -hex 32`. |
| `invalid intent lease` | `ARTEX_INTENT_LEASE` not whole minutes or < 1m | None | Use for example `45m`. |
| `ARTEX_REQUIRE_IDENTITY="..." is not a boolean` / `--require-identity ... needs an HTTP transport` | Typo, or identity requirement with `--stdio` | None | Fix value or drop it for stdio. |
| `--listen X is not a loopback address, so /mcp needs a bearer token` | Non-loopback `--listen` without `--web` and without `ARTEX_MCP_TOKEN` | Intentional guard | Set `ARTEX_MCP_TOKEN`, or listen on `localhost`. |
| `failed to load engagement config` | `.artex.json` exists but is unreadable (other user; 0600) or invalid JSON | None | Run `serve` as the `init` user; fix the JSON. A missing file does not fail (task ID 0). |
| `failed to open traffic proxy` | `traffic/` not writable, SQLite index cannot open/initialize, CA key chmod failed (`traffic/traffic.go:321-385`) | Start without `--proxy` to keep the MCP server up | Fix permissions or disk; see disk full. |
| `loading identity key failed` | `identity.key` unreadable or malformed (HTTP and `--web` only) | None | Fix permissions, or `artex-cc identity rotate` (revokes all tokens). |
| `writing mcp config failed` / `generating mcp token failed` | Data dir not writable; `--listen` has no port | None | Fix permissions; use `host:port`. |
| `http server failed ... address already in use` | Port 9400 taken (another `serve`, Docker) | None | Choose another `--listen` or stop the other process. |

## Runtime failures (process keeps running)

| Scenario | Symptom | Probable cause | Containment | Recovery |
|---|---|---|---|---|
| PostgreSQL down mid-engagement | Every store-backed tool returns an error result; `publishing change failed` and `change listener disconnected` warnings; web UI 500s | PG restart, network, `max_connections` (pool is 32 per process, `store/store.go:56`) | Pause the agent loop (`/loop` stop) so it does not burn turns on errors | Restore PG. `database/sql` reconnects on next use; the change listener reconnects with backoff. No restart needed. |
| Proxy port conflict | `serve` starts; log shows `traffic proxy failed`; traffic tools are registered but capture nothing | Port 8788 bound by another process. `t.Start()` runs in a goroutine and its error is only logged (`main.go:353-357`) | Point tools away from the dead proxy | Restart with a free `--proxy` port, or `127.0.0.1:0` for secondary processes. |
| Proxy CA not trusted | HTTPS through the proxy fails (`certificate signed by unknown authority`); `MITM failed, falling back to passthrough` for hosts that rejected the MITM | CA not installed in the OS/tool trust store | Use `curl --cacert <data>/traffic/_ca/mitmproxy-ca-cert.pem` | Trust the CA (`init` output). Passthrough hosts are tunneled unrecorded for a TTL. |
| Traffic record failure | `failed to record exchange` / `failed to write blob` errors; request still reaches the target | Disk full, SQLite busy beyond 5 s `busy_timeout`, permissions | Requests are not blocked, so evidence silently goes missing | Free disk, restart. Re-run the requests you need as evidence. |
| `claude` CLI missing | Web chat send returns 503 `claude binary not found` (`api/chat.go:158`) | Not on `PATH` of the `serve` process; wrong `--claude-bin` | MCP and REST keep working | Install Claude Code or pass `--claude-bin /abs/path`. |
| `claude` CLI not logged in / API failure | Chat shows an `error` event with claude's stderr; conversation goes `idle` | Expired login, rate limit, Anthropic outage | Nothing is retried automatically | Re-login (`claude` interactively as the same user / mounted `~/.claude` in Docker); resend. |
| Chat at capacity | 429 on send | 5 concurrent conversations (`api/chat_runner.go:26`) | | Stop idle conversations. |
| Lease takeover | Agent A's `complete_intent` / `record_fact` refused: `intent N is claimed by <label> until ...`; duplicate work on one intent | A's claim lapsed (default 30 min without renewal) and agent B claimed it (`store/exploration.go:126-169`); or A's stdio server restarted and got a new session ID | Raise `ARTEX_INTENT_LEASE`; make agents renew by passing `intent_id` on writes | A must pick another intent. Facts and findings already written remain. Use stable `owner` or identity tokens so restarts keep claims. |
| `--require-identity` refusals | `this server requires a verified identity for intent claims` | Client sends no `X-Artex-Identity`, token expired (TTL ≤ 30 d) or key rotated | | `artex-cc identity issue` a fresh token, update client headers. |
| 401 on `/mcp` after restart | External HTTP clients fail | `--web` regenerated the bearer token | | Re-read `<data>/mcp-config.json`. |
| Plugin manifest failure | `skipping plugin path=... err=...` at startup; plugin tools absent | Non-zero exit, timeout (10 s), invalid JSON, empty `name` (`plugin/discovery.go`) | Other plugins and built-ins load normally | Run `<plugin> --manifest` by hand, fix, restart `serve`. Discovery runs only at startup. |
| Plugin invocation failure | Tool error `plugin <path> failed: ... stderr: ...` or `wrote more than N bytes` | Crash, 5 min timeout (`plugin/exec.go:15`), oversized stdout, invalid JSON | Error is returned to the model; server unaffected | Fix the plugin. `--no-plugins` to disable all. |
| Plugin name collision | A built-in tool behaves like plugin code | Plugin `name`+`_`+tool equals a built-in name (for example plugin `graph`, tool `overview`) and the MCP server keeps the last `AddTool` (inferred from mcp-go) | `--no-plugins` | Rename the plugin. Audit `~/.artex/plugins`. |
| Disk full (evidence) | `save_evidence` / `capture_command_output` errors `write evidence: no space left on device` | Data volume full | Partial file is removed (`evidence/evidence.go:105-108`) | Free space; `traffic_clear` or host deletes reclaim traffic space (index shrinks only with incremental vacuum). |
| Disk full (traffic index) | Record errors (above); `traffic_search` may fail | Same | | Free space; one storage compaction converts old indexes to incremental vacuum (warning at `traffic/traffic.go:452`). |
| Credential key changed or lost | `list_task_credentials` and `GET /api/credentials` (both call `ListCredentials`) fails with `decrypt credential N: cipher: message authentication failed` | Different `ARTEX_CREDENTIAL_KEY` than the one that encrypted the rows | Restore the old key immediately | With the old key: export (plaintext), switch key, import (new task ID). Without it: delete or overwrite the `enc:` rows; the secrets are gone. Export silently keeps undecryptable values as ciphertext (`store/export.go:375-379`). |
| Key unset after encrypted use | Encrypted rows returned as `enc:<hex>` strings, new rows stored plaintext | Env var missing on this start | Restart with the key | Rows saved while unset stay plaintext; re-save them after restoring the key. |
| Change bus loss | Web UI does not refresh for changes made by other processes | Listener disconnected; NOTIFY is not durable | | Reload the page. Self-heals on reconnect for new events only. |
| Data directory permission tightening failed | Warn `failed to restrict data directory permissions` | Files owned by another user | Server still starts | Fix ownership; tightening retries next start until `.perms-tightened` is written. |

## Docker-specific

| Symptom | Cause | Recovery |
|---|---|---|
| `[artex] failed to initialize after 30s` | PG not reachable within 30 retries, or `init` failing for another reason (its stderr is discarded by `2>/dev/null` in `docker-entrypoint.sh:16`) | `docker compose logs postgres`; run `docker compose run --rm artex /app/artex-cc init --pg "$ARTEX_PG" --data /app/data` to see the real error. |
| Web chat cannot authenticate to Anthropic | `${HOME}/.claude` not mounted or not logged in on the host | Log in on the host; check the volume mount in `docker-compose.yml:31`. |
| Old engagement after changing `ARTEX_GOAL` | `.artex.json` exists in the `data` volume, so init is skipped | Remove `.artex.json` from the volume or use `switch_engagement`. |

## Known gaps / uncertainties
- Plugin-overrides-built-in behavior depends on mcp-go `AddTool` replacing by name; inferred, not tested here.
- No test simulates PG loss mid-session; the "reconnects on next use" behavior is `database/sql` default, not ARTEX code.
- Exact error text for disk-full in SQLite and go-mitmproxy paths is not verified.
- There is no supported procedure or tooling for credential key rotation; the export/import route is inferred.
- Whether a `traffic proxy failed` error leaves the proxy goroutine retrying is not verified; code shows a single `Start()` call.
