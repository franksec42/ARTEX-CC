# Model Guardrails

Parent document: /CLAUDE.md
Related documents:
- /docs/ai/AI_SYSTEM_MAP.md
- /docs/ai/AGENT_WORKFLOWS.md
- /docs/security/SECURITY_MODEL.md
- /docs/security/TRUST_BOUNDARIES.md
- SECURITY.md

Read this when:
- You add or change a tool that touches a target, runs a command, or returns target-controlled data.
- You assess what stops the model from going out of scope, leaking secrets, or being hijacked by target content.

Purpose:
- State what ARTEX enforces on the model, what it only asks the model to do, and where nothing exists.

Scope:
- Includes: scope enforcement, `capture_command_output`, tool allowlists and permission bypass, prompt injection exposure, tool input validation, secrets returned to the model, privacy.
- Excludes: web/API authentication and credential encryption at rest (see /docs/security/SECURITY_MODEL.md), network trust zones (see /docs/security/TRUST_BOUNDARIES.md).

## Bottom line

ARTEX is not a sandbox. The model normally has a shell (Claude Code's Bash) that ARTEX never sees. ARTEX guardrails apply only to the few ARTEX tools that touch targets. Everything else is prompt text the model may ignore.

| Guardrail | Type | Enforced by code? |
|---|---|---|
| Scope check on `insert_assets`, enrich tools, `traffic_replay`, `capture_command_output` | Deterministic | Yes, per call |
| Scope for Claude's own Bash/WebFetch/scanners | none | No |
| Recording proxy scope | none | No. The proxy records traffic to any host |
| Constraints (`set_constraints`) | Prompt text | No. Not even shown in `graph_overview` |
| "Stay within scope/constraints" in prompts | Prompt text | No |
| Claims (`start_intent`) | Coordination | Only for claim/complete/cancel |
| Intercept rules / approvals (web UI) | UI only | No |
| `--allowedTools mcp__artex__*` (web chat) | Claude Code permission | Yes, by the CLI |
| `--strict-mcp-config` (web chat, eval) | Claude Code | Yes, by the CLI |

## Scope enforcement

`store.IsInScope(ctx, taskID, target)` (`store/scope.go:215`):
1. Parses host from URL or `host:port` (`extractScopeTarget`, `:373`).
2. Loads task rules (`task_scope`) and company rules for company entries.
3. IP: CIDR containment. Name: domain suffix match (`matchesDomain`).
4. A company entry with no domain/IP/CIDR lines fails closed (`companiesWithoutHostScope`).
5. No rules at all: returns true, "permissive default" (`:263`).

Callers (all non-test):

| Tool | Code | What is checked |
|---|---|---|
| `insert_assets` | `tools/asset_tools.go:104` | Asset's target per item |
| `enrich_domain`, `enrich_ip`, `enrich_service` | `tools/enrich_tools.go:45`, `:90`, `:154` | Domain / IP / host |
| `traffic_replay` | `tools/traffic_tools.go:293` | Original or `modify_url` target |
| `capture_command_output` | `tools/evidence_tools.go:249` | Every host extracted from the command |
| `check_scope` | `tools/scope_tools.go:33` | Advisory lookup for the model |
| Plugin results | `plugin/register.go` `persistResults` | Plugin assets go through `insert_assets`; the plugin's own network activity is not checked |

Rules:
- Operators MUST add scope before starting the model. With zero rules every target passes.
- Operators MUST NOT rely on scope to stop the model's own Bash, curl, nmap or browser. Those never call ARTEX.
- The model can widen scope itself with `add_task_scope` / `add_company_scope` (`tools/asset_tools.go:223`, `:274`). No approval. Treat scope as a guard against mistakes, not against a hijacked model.
- Scope matches names, not resolved addresses. An in-scope domain that resolves to an out-of-scope IP passes.

## capture_command_output

`tools/evidence_tools.go:200-301` runs `sh -c <command>` in the ARTEX server process (`:261`), as the server's OS user, with the server's environment and working directory, a 30 s timeout, and no sandbox. Combined output is saved as evidence and a 500-byte preview is returned.

Order of checks:
1. `finding_id` must exist.
2. `commandRefusal` (`:354-373`), a regex denylist:
   - shell expansion outside single quotes (`$VAR`, `${}`, `$()`, backticks, `<()`, `$'...'`, `$"..."`);
   - `eval`, `xargs`, `exec sh`, nested shells at command position, `python -c`/`perl -e`/`node -e`/`awk` etc., `base64 -d`, `xxd -r`;
   - numeric, hex or IPv6 hosts after `://`;
   - dotted quads that are not valid IPv4.
3. `extractTargets` (`:308-335`) pulls dotted IPv4 (skipping loopback/unspecified) and domain-shaped tokens. Zero targets: refused.
4. Every target must pass `IsInScope`.

Limits (this is the branch `fix/capture-command-scope` working tree):
- It checks that an in-scope host is named, not what the command does. `cat ~/.ssh/id_rsa; echo example.com` passes when `example.com` is in scope. So does `env; echo example.com`, which prints `ARTEX_PG`, `ARTEX_CREDENTIAL_KEY` and `ARTEX_MCP_TOKEN` if set, into evidence and into the model's context.
- Hosts not written literally are invisible: `nmap -iL file`, `curl -K config`, `curl -L` redirects, `/etc/hosts` aliases, `--resolve` with a domain, DNS that points an in-scope name elsewhere.
- Scheme-less numeric hosts (`curl 134744072`, `ping 0x08080808`) are not refused by `numericHostRe` (it needs `://`) and are not extracted as targets. Alone they fail the zero-target rule; with any in-scope decoy name in the command they run.
- Loopback targets are skipped, so `curl http://localhost:8083` names no target and is refused, while `curl http://127.0.0.2` is extracted and checked.
- Tokens like `out.txt` match the domain regex and are scope-checked, which refuses harmless commands (false positives).

Rules:
- You MUST treat `capture_command_output` as arbitrary local code execution as the ARTEX user.
- You MUST NOT run `serve` with secrets in its environment that the model should not read, if this tool is registered. It is always registered: `cmd/artex-cc/main.go:343` calls `tools.RegisterEvidenceTools` unconditionally, and `switch_engagement` re-registers it (`mcpserver/switch.go:46`).
- You SHOULD scrub `cmd.Env` and run it in a restricted user or container before calling it safe.
- When you extend the denylist, add a test in `tools/evidence_tools_test.go`. Do not describe the denylist as a sandbox.

## Tool allowlist and permission bypass

| Context | Flags | Effect |
|---|---|---|
| Web chat | `--strict-mcp-config --allowedTools mcp__artex__*` (`api/chat_runner.go:270-271`) | Only the artex MCP server loads. ARTEX tools are pre-approved. Other tools need permission that `-p` mode cannot ask for (inferred: denied unless settings allow) |
| Eval | `--dangerously-skip-permissions --strict-mcp-config` (`eval/cmd/eval-runner/instances.go:296-309`) | Every Claude Code tool runs without prompts: Bash, file edit, WebFetch, as the operator's user |
| Repo dev | `.claude/settings.json:8` allows `Bash(claude --print --dangerously-skip-permissions:*)` | Any Claude session working in this repo may launch a fully unrestricted nested `claude` without asking |
| External client | Operator's choice | ARTEX has no say |

Rules:
- Eval runs MUST target only local vulnerable apps on an isolated host. The model has an unrestricted shell for the whole timeout.
- Contributors SHOULD remove the `.claude/settings.json` allow rule or narrow it; it lets an agent in this repo spawn a permission-free agent.
- Agent preset `AllowedTools` (`api/agents.go`) MUST NOT be read as a control. They are never passed to `claude`. See /docs/ai/PROMPTS.md#web-ui-stored-prompts-that-never-reach-the-model.

## Intercept rules are not enforced

`api/intercept.go` seeds rules ("Bash: ask", "dismiss_finding: deny", "mcp__artex__*: allow") and exposes approve/deny endpoints. No code creates a pending approval and no code consults the rules before a tool runs. `store.CheckIntercept` (`store/intercept.go:81`) has only test callers. The site docs claim approval gating. Until wired, operators MUST NOT rely on it.

## Indirect prompt injection

The model reads target-controlled content through ARTEX with no "untrusted data" framing. No tool marks its output as data, and no description warns the model.

| Channel | Code | Content origin |
|---|---|---|
| `traffic_get`, `traffic_blob`, `traffic_messages`, `traffic_search` results | `tools/traffic_tools.go`, descriptions in `traffic/traffic.go:253-258` | Raw HTTP from targets |
| `traffic_replay` response | `tools/traffic_tools.go:251` | Target |
| `capture_command_output` preview, `get_evidence` | `tools/evidence_tools.go` | Command output, often target data |
| Enrich results (DNS, HTTP titles/headers) | `tools/enrich_tools.go` | Target / DNS |
| Ingested scanner output | `tools/ingest_tools.go` | Scanner output with target banners |
| Plugin output and plugin tool descriptions | `plugin/register.go` | Any executable in the plugin dir |
| Claude's own Bash/WebFetch | outside ARTEX | Target |

Persistence makes injection spread. A hijacked session can:
- `add_hint` text that `graph_overview` tells every later reader it "must" incorporate (`tools/exploration_tools.go:31`). Hints from MCP are stored with origin `human` (`:382`), so a reader cannot tell them from operator hints.
- Widen scope (`add_task_scope`), add constraints, plant intents, prove goals, `delete_engagement` with `confirm: true`, `export_engagement` any task including plaintext passwords.
- Write finding text that renders in `generate_report` Markdown and the web UI.

Rules:
- New tools that return target content SHOULD say so in their description and SHOULD wrap content in a clearly delimited block.
- Hints added through MCP SHOULD record the true origin (session/identity), not `human`.
- Operators SHOULD review hints and scope changes in the web UI during long hands-free runs.

## Output validation of tool inputs

The model's tool arguments are its output. ARTEX validates them inside each tool only.

- No JSON Schema validation. `makeHandlerWithNotifier` (`mcpserver/handler.go:38-58`) marshals raw arguments and calls `Tool.Run`. The schema is advice to the model.
- Each tool `json.Unmarshal`s into a struct. Unknown fields are ignored. IDs accept number or numeric string (`pid`, `tools/helpers.go`).
- Limits: `maxTextLen` 10,000 bytes on finding text fields, `maxBatchLen` 500 items (`tools/helpers.go:81-82`); evidence 50 MiB (`tools/evidence_tools.go:195`).
- Enums are enforced only where the tool body re-checks them. `report_finding` does (`tools/finding_tools.go:58-62`, lower-cased, critical/high/medium/low). Do not assume the same for other enum fields.
- Semantic checks: node kinds/states for intents and goals; `prove_goal` requires evidence confidence `observed` (`tools/exploration_tools.go:558`) — a label the model set.
- Tool errors go back as `isError` results; the model decides whether to retry.

## Secret handling

| Secret | Exposure to the model | Code |
|---|---|---|
| Target passwords (`task_credentials`) | `list_task_credentials` returns decrypted plaintext | `store/credentials.go:68-90`, `tools/credential_tools.go` |
| Same | `export_engagement` returns decrypted plaintext for any `task_id` | `store/export.go:362-384` |
| Same | `graph_overview` omits passwords | `store/exploration.go:471-481` |
| Eval scenario credentials | In the eval prompt text | `eval/cmd/eval-runner/instances.go:105-107` |
| Identity tokens, MCP session IDs | Redacted in logs only | `mcpserver/redact_log.go` |
| Server env (`ARTEX_PG`, `ARTEX_CREDENTIAL_KEY`, `ARTEX_MCP_TOKEN`) | Inherited by the web chat child (`api/chat_runner.go:317`) and by `capture_command_output` | see above |
| Bearer token, identity key | Files in the data dir, which is the chat child's cwd (`api/chat_runner.go:316`) | `mcp-config.json`, `identity.key` |

`ARTEX_CREDENTIAL_KEY` protects passwords at rest in PostgreSQL only. Every model call that lists or exports credentials sends them to the model provider in clear text, and they land in web chat transcripts (`conversations/<id>/events.jsonl`, 0600) and `/api/commands` previews.

Rules:
- Operators MUST assume every credential stored in ARTEX is visible to the model provider.
- Log redaction (`redact_log.go`) covers identity tokens and session IDs. It MUST NOT be described as redacting passwords or tool results.

## Privacy

- All tool results, target data, and credentials pass through the model provider configured in the `claude` CLI. ARTEX adds no data-handling layer.
- Web chat stores full transcripts (thinking, tool inputs, tool outputs) in the data dir with no retention limit.
- Eval transcripts (`instance-N.jsonl`) hold the same, plus the scenario credentials.

## Known gaps / uncertainties
- Inferred: exact Claude Code behavior for non-allowed tools in `-p` mode, and which settings files apply with cwd = data dir.
- Not checked: whether every tool other than `report_finding` re-validates its schema enums in its body.
- The `capture_command_output` behavior described is the uncommitted working tree on `fix/capture-command-scope`; `main` may differ.
- No test asserts that any tool returning target content frames it as untrusted, because none does.
