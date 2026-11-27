# Prompt Inventory

Parent document: /CLAUDE.md
Related documents:
- /docs/ai/AI_SYSTEM_MAP.md
- /docs/ai/LLM_ARCHITECTURE.md
- /docs/ai/MODEL_GUARDRAILS.md
- /docs/architecture/DATA_CONTRACTS.md

Read this when:
- You edit any text the model reads: a system prompt, an agent preset, a tool `Description`, the orchestration guide, an eval prompt.
- You need to know where a phrase the model follows comes from.

Purpose:
- List every prompt ARTEX ships or forwards, where it lives, what it expects, and how it is tested.

Scope:
- Includes: system prompts, appended prompts, agent presets, MCP tool descriptions, the MCP resource guide, eval prompts, hints, plugin descriptions.
- Excludes: how prompts are passed on the command line (see /docs/ai/LLM_ARCHITECTURE.md), injection risk (see /docs/ai/MODEL_GUARDRAILS.md).

## Versioning

No prompt versioning exists. Prompts are Go string literals or JSON files in the data directory. They change with the binary (git history is the only record). Nothing stamps a prompt version into chat events, findings, or eval scorecards, so you cannot tell which prompt produced a given finding or score.

## Inventory

| Name | Location | Purpose | Inputs | Output expectation | Contract | Reaches the model? |
|---|---|---|---|---|---|---|
| Global system prompt (default) | `api/llm_settings.go:101` `defaultLLMSettings` | Replaces Claude Code's system prompt in web chat | None (static); operator can override via `PUT /api/llm/settings` (stored in `settings/llm.json`) | Model calls `graph_overview` first, then asks for focus | Passed as `--system-prompt` (`api/chat_runner.go:292`). Replaces, not appends | Yes, web chat only |
| Conversation system prompt | `api/chat_types.go` `Conversation.SystemPrompt`, set by `POST /api/conversations` | Per-conversation extra instructions | Free text from API caller | Free | `--append-system-prompt` (`api/chat_runner.go:296`). Web UI never sets it (`web/src/pages/Chat.tsx:50` sends only `model`) | Only via raw API |
| Subagent strategy prompts | `api/chat_runner.go:299-309` | Steer subagent parallelism | `LLMSettings.SubagentStrategy`, `MaxParallelSubagents` | Model dispatches in parallel / sequentially | One `--append-system-prompt` each. `per_agent` text tells the model to use "each agent preset's configured model", but presets never reach the model | Yes, web chat only |
| Agent presets (Pentest Lead, Recon Specialist, Web Tester) | `api/agents.go:76-100` `defaultAgents`, seeded into `agents/*.json` | Role prompts with model and allowed tools | Editable via `/api/agents` | Role behavior | Stored only. `SystemPrompt`, `Model`, `AllowedTools` are never read by `Runner.Start` | No (see below) |
| Skills | `api/skills.go` (`skills/*.json`) | Named reusable content | Editable via `/api/skills` | n/a | Stored only. No code passes them to `claude` | No |
| Orchestration guide | `mcpserver/server.go:259-406` `orchestrationGuide` | Full workflow: orient, plan, execute, loop; multi-agent rules; target change journal; stop conditions | Appended engagement goal, description, IDs, constraints (`handleReadEngagement`, `:224`) | Model follows the loop | Served as MCP resource `artex://engagement`, not as server instructions. `server.NewMCPServer` gets no `WithInstructions` (`:95`) | Only if the client reads the resource (inferred) |
| Require-identity guide | `mcpserver/server.go:408-418` | Tells model to stop claiming and ask operator for a token | `tools.RequireIdentity` | Model stops claiming | Appended to the resource when `--require-identity` | Same as above |
| MCP tool descriptions | `tools/*.go`, `mcpserver/server.go:142`, `mcpserver/switch.go:13`, `traffic/traffic.go:253-258` | Per-tool usage instructions | Some are computed at registration (lease, identity) | Correct tool use | `Tool.Description` -> `mcp.NewToolWithRawSchema` (`mcpserver/handler.go:13`) | Yes, every client |
| Tool input schemas | `Tool.Schema` in each tool (`tools/helpers.go` `obj/str/intp/arr/enm`) | Argument names, types, field descriptions | Static | Valid arguments | Advisory only: the server never validates arguments against the schema (`mcpserver/handler.go:38`) | Yes |
| Plugin tool descriptions | `plugin/register.go:44-47` (from plugin `--manifest` output) | Third-party tool docs | Whatever the plugin binary prints | Plugin-defined | Copied verbatim, no length or content check | Yes, when plugins load |
| Hints | `tools/exploration_tools.go:349` `add_hint`, `api/hints.go` | Steering for later planning | Model or web UI text | Incorporated into intents | Stored as hint nodes; returned in `graph_overview.hints` and `list_changes` | Yes, on next read |
| Constraints | `tools/exploration_tools.go:470` `set_constraints`, `api/constraints.go` | Allow/deny operation rules | Model or web UI text | Model obeys | Stored in `task_constraints`. Returned only in the `artex://engagement` resource. Not in `graph_overview`, no tool lists them | Only via resource |
| Eval instance prompt | `eval/cmd/eval-runner/instances.go:96` `buildPrompt` | Whole-run task for each eval instance | Scenario `target`, `goal`, `credentials`; instance index; `askOwner` | Pentest, `report_finding`, coverage, `generate_report` | Passed with `-p` (`:308`). Includes scenario credentials in clear text | Yes, eval only |
| Hands-free loop prompt | `mcpserver/server.go:405`, `site/src/content/docs/docs/hands-free.md` | Recurring prompt for `/loop 5m` | None | One planning cycle per tick | Documentation only; the operator types it | Yes, if operator uses it |
| LLM settings defaults (not a prompt, shapes the call) | `api/llm_settings.go:91-103` | Defaults: master `opus`, subagent `sonnet`, strategy `parallel`, 3 subagents, 50 turns | n/a | n/a | See /docs/ai/LLM_ARCHITECTURE.md | Indirectly (flags/env) |

## Web UI stored prompts that never reach the model

`Runner.Start(ctx, id, model, agent, systemPrompt)` (`api/chat_runner.go:212`) receives only the conversation's `Model`, `Agent` and `SystemPrompt`. It passes `agent` as `--agent <id>`, which Claude Code resolves against its own agent definitions, not against `agents/*.json`. ARTEX never writes presets to `.claude/agents/` or passes `--agents`. Consequences:

- Editing an agent preset's prompt, model or allowed tools in the web UI changes nothing the model sees.
- The Recon preset lists `mcp__artex__insert_asset` (`api/agents.go:90`), a tool that does not exist (the tool is `insert_assets`). Nobody notices because the list is never applied.
- Skills (`api/skills.go`) are stored and listed, never injected.

## Prompt text defects found while reading

| Location | Defect |
|---|---|
| `api/llm_settings.go:101` | Names `insert_asset` and `insert_finding`. Neither tool exists. Real names: `insert_assets`, `report_finding`. |
| `api/agents.go:88` | Recon prompt says "Record every discovery with insert_asset". Wrong name. |
| `mcpserver/server.go:314`, `:387` | Guide says claims last "30 minutes". The real lease is `tools.IntentLease`, set from `ARTEX_INTENT_LEASE` (`cmd/artex-cc/main.go:319`). `start_intent`'s own description is computed from the real lease (`tools/intent_tools.go:26`); the guide is not. |
| `tools/exploration_tools.go:31`, `:353` | Refer to "the planner". There is no planner; the reader is the model. |
| `tools/exploration_tools.go:382` | Hints added by the model through MCP are stored with origin `human`. |
| `api/chat_runner.go:308` | `per_agent` strategy prompt references preset models the model cannot see. |
| `traffic/traffic.go:250-252` | Comment says the description "is persisted into the tool catalog" by a migration. No migration stores tool descriptions. |

## Tool descriptions as prompts

Tool descriptions are the largest prompt surface: every MCP client, including ones ARTEX does not launch, sees them on `tools/list`. They carry workflow rules the model must follow (claim before work, check duplicates before reporting, journal target changes).

How they are written:
- Plain Go string concatenation in each `make<Tool>` function. Shared fragments are constants: `ownerArgDesc`, `renewOwnerArgDesc` (`tools/claim.go`), `TrafficSearchDescription`, `TrafficGetDescription` (`traffic/traffic.go:253-258`).
- Some are computed at registration time from globals. `start_intent` embeds the lease in minutes and the identity requirement (`tools/intent_tools.go:17-30`, `identityRequiredDesc` at `:200`). `cmd/artex-cc/main.go:319-329` sets `tools.IntentLease` and `tools.RequireIdentity` before tools are registered. Registering earlier would bake in the defaults.
- Style: imperative, names sibling tools, states batch limits and return shapes. `[Prefer this]` / `[single]` prefixes on schema field descriptions mark batch vs single forms.
- `ReadOnly` maps to the MCP `readOnlyHint` annotation (`mcpserver/handler.go:16`).

How they are tested:
- `mcpserver/catalog_test.go:34` asserts every catalog entry has a non-empty description.
- `tools/intent_tools_test.go:81` `TestStartIntentLeaseDescription` checks the lease text.
- `tools/renew_test.go:139` checks the renewal sentence.
- `tools/require_identity_test.go:68` checks the identity sentence.
- `plugin/register_test.go:42-51` checks plugin descriptions are copied.
- Nothing checks that tool names cited inside descriptions or prompts exist. That gap let the `insert_asset` / `insert_finding` defects in.
- No eval measures the effect of a description change; the eval harness (`eval/`) measures end-to-end outcomes only.

`artex-cc tools` (`cmd/artex-cc/main.go:53`) prints the catalog (`mcpserver/catalog.go` `Catalog`), which is the fastest way to read every description as the model sees it.

## Rules for changing prompts

- You MUST grep for every tool name you mention in a prompt and confirm it exists in `mcpserver.Catalog()`.
- You MUST NOT hard-code values the operator can configure (lease length, identity requirement). Compute them at registration as `start_intent` does.
- You SHOULD add a `strings.Contains` test for any sentence that encodes a protocol rule (claims, renewal, dedup).
- You SHOULD record prompt changes in CHANGELOG.md, since nothing else versions them.

## Known gaps / uncertainties
- Inferred: Claude Code's `--agent <name>` looks up its own agent definitions (`.claude/agents/` or `--agents`). If the name is unknown the CLI behavior (error vs ignore) was not verified.
- Inferred: Claude Code does not auto-read MCP resources, so the orchestration guide may be unseen in most sessions.
- Plugin descriptions are untrusted text from any executable in the plugin dir; their content is not inventoried here.
