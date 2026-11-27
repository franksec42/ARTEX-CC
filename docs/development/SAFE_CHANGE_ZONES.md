# Safe Change Zones

Parent document: /CLAUDE.md
Related documents:
- /docs/architecture/CHANGE_BLAST_RADIUS.md
- /docs/development/TESTING_STRATEGY.md
- /docs/security/SECURITY_MODEL.md
- /docs/architecture/DATA_CONTRACTS.md
- /AGENTS.md

Read this when:
- You are about to modify code and want to know how careful to be.
- You touch the Store interface, migrations, tool names or descriptions, scope checks, auth, or the chat runner.
- You review a PR from a human or an AI agent.

Purpose:
- Separate low-risk areas from high-risk ones, with reasons and paths.
- List the checks that MUST pass before changing a critical module.

Scope:
- Includes: safe and risky areas, mandatory pre-change checks, hidden coupling that breaks silently.
- Excludes: per-module impact ranking (see /docs/architecture/CHANGE_BLAST_RADIUS.md); how to run tests (see /docs/development/TESTING_STRATEGY.md); security rationale (see /docs/security/SECURITY_MODEL.md).

## Safer areas

Changes here have local effect and good test or type coverage. Normal review is enough.

| Area | Paths | Why it is safer |
|---|---|---|
| Report rendering | `report/` | Pure Markdown generation from tool types. No I/O beyond its callers. Tested in `report/`. |
| Scanner parsers (adding a parser) | `ingest/` | Imports no internal package. Output goes through scope-checked tool inserts. Adding a format does not touch existing ones. |
| Web UI pages and components | `web/src/pages`, `web/src/components` | Type-checked in CI. Talks only to `/api/*`. No server-side effect. Run `npm test` locally since CI does not. |
| Demo fixtures | `web/src/demo/`, `scripts/web-screenshots/` | Used only by the demo build and asset scripts. |
| Docs site | `site/` | Separate build and deploy. |
| Eval scenarios | `eval/scenarios/*.yml` | Read only by the eval runner. |
| Read-only tools that wrap existing Store reads | `tools/*` with `ReadOnly: true` | No state change, mock-testable. Still counted by the catalog test. |
| New REST GET endpoints inside `api.Handler()` | `api/*.go` | Wrapped by auth and same-origin middleware automatically. |
| Log messages, slog fields | anywhere | Do not log secrets. See /docs/operations/OBSERVABILITY.md. |

## High-risk areas

| Area | Paths | Risk |
|---|---|---|
| Store interface | `tools/deps.go`, `store/*.go`, `tools/tools_test.go` | Central contract between every tool and the database. `store` imports `tools` for types, so a type change in `tools` ripples into persistence. |
| Schema and migrations | `store/schema.sql`, `store/migrations/` | Checksummed. A wrong edit bricks startup for every existing database. No down-migrations. |
| Tool names and descriptions | `tools/*_tools.go`, `mcpserver/server.go`, `mcpserver/switch.go` | Names are string-coupled across packages, the web UI, eval scorer and user permission configs. Descriptions are prompts: editing them changes model behavior. |
| Scope enforcement | `store/scope.go` (`IsInScope`), call sites in `tools/asset_tools.go`, `tools/enrich_tools.go`, `tools/traffic_tools.go`, `tools/evidence_tools.go` | The only guard between the model and out-of-scope systems. A false positive here means an unauthorized attack. |
| `capture_command_output` | `tools/evidence_tools.go` (`makeCaptureCommandOutput`, `commandRefusal`, `extractTargets`) | Runs `sh -c` on the operator's machine. The denylist is the only control. |
| Auth and transport wiring | `cmd/artex-cc/main.go` (`cmdServe`, `bearerAuth`, `mcpListenToken`, `listenMiddleware`, `loopbackHostOnly`, `webHandler`), `api/auth.go`, `api/security.go`, `api/api.go` `Handler` | Middleware order is the security boundary. A route mounted outside `api.Handler()` skips auth. |
| Identity | `identity/`, `mcpserver/identity.go`, `config/identitykey.go`, `tools/claim.go` | Claim ownership and takeover rules. Concurrency-sensitive. |
| Chat runner | `api/chat_runner.go` | Builds the `claude` command line, writes bearer-bearing MCP configs, manages process groups. |
| Plugin loader | `plugin/discovery.go`, `plugin/exec.go`, `plugin/register.go` | Executes arbitrary binaries at startup. |
| Recording proxy | `traffic/traffic.go`, `traffic/replay.go`, `traffic/socks5*.go` | Holds the CA private key, writes every request to disk, runs on its own SQLite index. Large file (2000+ lines). |
| Credential crypto | `store/crypto.go`, `store/credentials.go` | Format `enc:<hex>` is a stored contract. Changing it orphans existing ciphertext. |
| Data dir permissions | `config/datadir.go`, `internal/fsperm/` | Runs on the operator's directories. `--data` defaults to cwd, which may be `$HOME`. |
| Intent claims and leases | `tools/intent_tools.go`, `tools/claim.go`, store intent code | Multi-agent coordination. Bugs cause duplicate work or lost claims; covered by eval coordination metrics, not by CI. |

## Mandatory checks before modifying critical modules

### Store interface (triple update)

1. Add the method to `tools.Store` in `tools/deps.go`.
2. Implement it on `*store.Store` in `store/`. `var _ tools.Store = (*Store)(nil)` (`store/store.go:26`) fails the build if you forget.
3. Add it to `mockStore` in `tools/tools_test.go`. `var _ Store = (*mockStore)(nil)` (`tools/tools_test.go:266`) fails the test build if you forget.
4. Add a store test that calls `testDB(t)` and run it with `ARTEX_TEST_PG` set. Without it, CI's `store-tests` job is the first real check.
5. If the method returns a type with a JSON tag, check `api/` handlers and `web/src` types that serialize it.

### Migrations (append-only, checksummed)

- MUST add a new file `store/migrations/NNNN_slug.sql` with the next number. Current last: `0008`.
- MUST NOT edit or rename an applied migration. `applyMigrations` (`store/store.go:255`) fails startup with "checksum changed" or "database records X but binary has Y".
- MUST NOT insert a number below the highest applied one. Startup fails with "migrations must be appended".
- An older binary refuses a database migrated by a newer one ("applied but missing from this binary"). There is no downgrade path. Say so in the CHANGELOG when you add a migration.
- `store/schema.sql` is re-run in full whenever its SHA-256 changes (`applySchema`, `store/store.go:163`). Every statement in it MUST be idempotent (`IF NOT EXISTS`, `CREATE OR REPLACE`). It runs under a PG advisory lock but its DDL can block live servers on the same DB.
- Each migration runs in its own transaction.

### Tool names (string coupling)

Renaming or removing a tool breaks these silently. Grep for the old name everywhere before changing it.

| Coupled site | Path | Failure mode |
|---|---|---|
| Web SSE invalidation map | `api/events.go:38` `changeEvents` | Unknown names fall back to a generic refresh. UI updates degrade silently. |
| Seeded intercept rules | `api/intercept.go:68-80` | Patterns like `mcp__artex__dismiss_finding` stop matching (rules are not enforced today anyway). |
| Agent presets | `api/agents.go:76-100` | Prompts and `allowed_tools` name tools. **Already broken:** the Recon Specialist references `insert_asset` and `mcp__artex__insert_asset`, but the tool is `insert_assets` (`tools/asset_tools.go:21`). |
| Chat runner allowlist | `api/chat_runner.go:271` `mcp__artex__*` | Server name `artex` is hard-coded; renaming the MCP server name breaks every allowlist. |
| Eval scorer | `eval/cmd/eval-runner/coordination.go` (e.g. `:441`, `:605`, `:725`, `:796`) | Coordination metrics stop counting the renamed tool. |
| Catalog count | `mcpserver/catalog_test.go` `want = 65` | Fails on purpose. Update docs (README and site say 65; CLAUDE.md and SYSTEM_OVERVIEW.md say ~65) in the same PR. |
| Other tools' descriptions | e.g. `add_task_scope` description lists `insert_assets`, enrich tools, `traffic_replay`, `capture_command_output` | The model is told about a tool that no longer exists. |
| User configs | operators' `.claude/settings*.json` permission rules `mcp__artex__<name>` | Out of repo. Renames break users' allowlists. |
| Site docs and demo fixtures | `site/src/content/docs/docs/*`, `web/src/demo/fixtures/*.json` | Docs drift. |

### Tool registration sites (three places)

A tool group is registered in three places. They MUST stay in sync.

1. `cmd/artex-cc/main.go` `cmdServe`: `RegisterAll`, `RegisterEvidenceTools`, `RegisterTrafficTools` (with `--proxy`), plugins.
2. `mcpserver/switch.go` `switch_engagement`: rebuilds the registry with `RegisterAll`, `RegisterEvidenceTools`, `RegisterTrafficTools`. `addTool` only replaces tools by name. A group registered in (1) but not here keeps its **old engagement IDs** after a switch, so it reads and writes the wrong engagement.
3. `mcpserver/catalog.go` `Catalog`: drives `artex-cc tools` and the catalog test.

Tools capture `taskID`/`explorationID` as constructor arguments. Never read engagement IDs from globals.

### Tool descriptions

- Treat every `Description` and schema `description` string as a prompt. Changing wording changes agent behavior.
- `start_intent`'s description is built from `IntentLease` and `RequireIdentity` at registration time (`tools/intent_tools.go:19-26`, `:201`; `tools/claim.go:41-45`). `serve` MUST set those before `RegisterAll`.
- After description edits, run at least one eval scenario (/eval/README.md). CI has no signal for this.

### Scope enforcement

- Any tool that reaches the network or runs a process MUST call `Store.IsInScope(ctx, taskID, target)` on every target it contacts and return `errResult` when out of scope.
- Do not loosen `IsInScope`'s empty-scope behavior or company rules without reading `store/scope.go:215-266` and the `add_task_scope` description that documents it.
- Redirects, DNS rebinding and secondary requests count as targets. `enrich_service` currently follows up to five redirects without re-checking (`enrich/enrich.go:181-190`). Do not copy that pattern.
- Changes to `commandRefusal` or `extractTargets` MUST add cases to `tools/evidence_tools_test.go`. Removing a denylist entry needs an explicit security reason in the PR.

### Auth middleware

- New REST routes MUST be registered inside `api.(*API).Handler()` (`api/api.go:76-100`), which wraps them in `sameOriginWrites(authMiddleware(...))`.
- Do not add routes to the top-level mux in `webHandler` (`cmd/artex-cc/main.go:212`) except static content.
- Adding an unauthenticated path to the `authMiddleware` allowlist (`api/auth.go:99-103`) needs a security review.
- Keep `bearerAuth` constant-time. Keep the setup token on stderr, not slog.
- Preserve middleware order for plain `--listen` (`main.go:189-197`, `main.go:482-483`); tests: `cmd/artex-cc/listen_auth_test.go`, `web_handler_test.go`, `identity_mount_test.go`, `api/security_test.go`, `api/auth_test.go`.

### Chat runner arguments

- `--strict-mcp-config` and `--allowedTools mcp__artex__*` (`api/chat_runner.go:263-272`) are the only limits on what web chat can do. Do not remove them. Do not add `--dangerously-skip-permissions` or `Bash` to the runner.
- Settings from REST (`GlobalSystemPrompt`, model, agent, thinking, subagent strategy) flow straight into argv (`api/chat_runner.go:273-312`). They are passed as separate args, never through a shell. Keep it that way.
- MCP config files carry the bearer token and identity. Keep them 0600 under `chat-mcp/` (dir 0700) and remove them on failed start (`api/chat_runner.go:256-261`).
- Child processes inherit `os.Environ()`. Adding secrets to ARTEX's env exposes them to `claude`.
- Tests: `api/chat_test.go`, `api/mcp_config_test.go`.

### Plugins

- Do not widen discovery beyond executable regular files in one directory.
- Plugin results MUST go through registry tools (`plugin/register.go:102`) so scope checks and validation apply.

## Fragile spots to know before editing

| Spot | Why it is fragile | Path |
|---|---|---|
| `web/dist/index.html` | Tracked placeholder so `go:embed all:dist` compiles. `make clean` deletes it. | `web/embed.go`, `Makefile` `clean` |
| Tool count 65 | Hard-coded in a test and in docs. | `mcpserver/catalog_test.go` |
| `config/datadir.go` path lists | New files in the data dir must be added to `artexPaths`/`ownedPaths` or upgrades will not tighten them. | `config/datadir.go:18-41` |
| `.golangci.yml` gosec exclusions | G204 (exec) and G306 (file mode) are excluded globally, so new exec or 0644 writes get no lint warning. The G306 rationale is stale. | `.golangci.yml` |
| UI-only controls | Intercept rules, agent `allowed_tools`, stored extra MCP servers are not enforced. Wiring any of them in changes the security model. | `api/intercept.go`, `api/agents.go`, `api/mcp_config.go` |
| `egress` package | Tested but unused. Do not assume rate limiting is active. | `egress/` |

## Known gaps / uncertainties
- The `insert_asset` reference in agent presets was found by grep; its effect on agent behavior was not tested.
- Whether a plugin tool added before `switch_engagement` resolves the new engagement relies on `ActiveRegistry` (`plugin/context.go`); covered by `mcpserver/plugin_switch_test.go`, not re-verified here.
- Lock contention from `schema.sql` re-application on a busy shared database was inferred from the code comment at `store/store.go:163-165`, not measured.
