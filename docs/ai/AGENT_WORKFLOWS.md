# Agent Workflows

Parent document: /CLAUDE.md
Related documents:
- /docs/ai/AI_SYSTEM_MAP.md
- /docs/ai/LLM_ARCHITECTURE.md
- /docs/ai/MODEL_GUARDRAILS.md
- /docs/architecture/RUNTIME_FLOWS.md
- /docs/MULTI_AGENT_EVAL_PLAN.md
- site/src/content/docs/docs/hands-free.md

Read this when:
- You run or change hands-free mode, multi-instance engagements, web chat, or the eval harness.
- You change claim, lease, or identity behavior.

Purpose:
- Describe each agent workflow: trigger, steps, outputs, and where a human can (or cannot) intervene.

Scope:
- Includes: hands-free `/loop`, intents/claims/leases, subagent dispatch, web chat conversations, eval multi-instance runs.
- Excludes: CLI flags and stream parsing (see /docs/ai/LLM_ARCHITECTURE.md), identity token format (see /docs/architecture/DATA_CONTRACTS.md), user-facing walkthrough (see site/src/content/docs/docs/walkthrough.md).

## Workflow summary

| Workflow | Trigger | Who runs the model | Coordination primitive | Output |
|---|---|---|---|---|
| Interactive | Operator prompt in Claude Code | Operator's `claude` | MCP session (stdio or HTTP) | Graph state |
| Hands-free | `/loop 5m <prompt>` in Claude Code | Operator's `claude`, re-prompted on a timer | Graph + claims | Graph state, findings |
| Subagents | Model decides (orchestration guide, strategy prompt) | Same `claude` process | Shared MCP session; optional `owner` per subagent | Facts/findings per intent |
| Multi-instance | Several clients on one engagement | Several `claude` processes | Claims, `list_changes`, identities | Graph state, no duplicates (goal) |
| Web chat | `POST /api/conversations/{id}/messages` | `serve --web` child process | Identity `chat/<id>` | Chat events + graph state |
| Eval | `eval-runner <scenario.yml>` | `eval-runner` child processes | Claims; per-instance identity in HTTP mode | Scorecard JSON + transcripts |

## Hands-free loop

Trigger: the operator types the loop prompt (`mcpserver/server.go:405`):

```
/loop 5m Continue the pentest: call graph_overview, assess progress, dispatch subagents for open intents, prove goals when evidence exists.
```

`/loop` is a Claude Code feature. ARTEX has no scheduler. Each tick is one prompt in the same Claude Code conversation. State survives because it lives in PostgreSQL, not in the context window.

```mermaid
sequenceDiagram
  participant Op as Operator
  participant CC as Claude Code (/loop)
  participant A as ARTEX MCP
  participant T as Target
  Op->>CC: /loop 5m Continue the pentest...
  loop every 5 minutes
    CC->>A: graph_overview
    A-->>CC: goals, intents, hints, findings, coverage
    CC->>A: add_intent (new directions)
    CC->>A: start_intent (claim)
    CC->>T: test (Bash, curl, scanners)
    CC->>A: record_fact / report_finding / record_coverage (renews claim)
    CC->>A: complete_intent
    CC->>A: prove_goal (when it judges evidence sufficient)
  end
  Op-->>A: add_hint / set_constraints / add_task_scope (steer, optional)
```

Stop condition: model-judged. The guide says to call `prove_goal` when evidence proves a goal and stop when all goals are met or directions are exhausted (`mcpserver/server.go:396-400`). `/loop` keeps firing until the operator stops it.

## Intents, claims and leases

| Item | Code | Behavior |
|---|---|---|
| Claim | `start_intent` -> `store.ClaimIntent` (`store/exploration.go:126`) | Single SQL `UPDATE ... FOR UPDATE`. Succeeds if intent is open, or running with expired/null lease, or held by the same owner (renewal) |
| Lease | `tools.IntentLease` (`tools/claim.go:26`); `ARTEX_INTENT_LEASE` parsed by `ParseIntentLease` (`:30`), whole minutes, >= 1m | Default 30m |
| Renewal | `record_fact`, `report_finding`, `record_coverage` with `intent_id` -> `renewHeldIntents` (`tools/claim.go:217`) -> `RenewIntentClaims` (`store/exploration.go:176`); or `start_intent` again | Extends the lease for the holder only |
| Owner resolution | `ClaimOwner` (`tools/claim.go:110`) | identity name (+`/owner:`) > MCP session (+`/owner:`) > `owner:` arg > error `ErrNoClaimOwner` |
| Identity | `X-Artex-Identity` header, `identity/` package | Claims survive reconnects and restarts |
| Require identity | `--require-identity` / `ARTEX_REQUIRE_IDENTITY` (`cmd/artex-cc/main.go:265`, `:329`); `CheckIdentity` (`tools/claim.go`) | Claim tools refuse callers without a verified identity. HTTP only; rejected with `--stdio` |
| Release | `complete_intent`, `cancel_intent` | Refused if another holder has a live claim; on an open intent they claim then close |
| Expiry | Lease passes | Intent shows as open with `claim_expired`; any session may take it. Not reported by `list_changes` (guide `:349-350`) |
| Labels | `OwnerLabeler` (`tools/claim.go:136`) | Keyed hashes; raw session IDs/owners never shown |

```mermaid
sequenceDiagram
  participant A1 as Agent 1
  participant A2 as Agent 2
  participant S as ARTEX
  participant DB as PostgreSQL
  A1->>S: start_intent(42)
  S->>DB: UPDATE state=running, owner=A1, expires=now+lease
  DB-->>S: ok
  S-->>A1: claimed until T
  A2->>S: start_intent(42)
  S->>DB: UPDATE (no row: held by A1)
  S-->>A2: error, held by <label>
  A2->>S: list_changes(cursor)
  S-->>A2: other open intents
  A1->>S: report_finding(intent_id=42)
  S->>DB: insert finding, renew A1 lease
  A1->>S: complete_intent(42)
```

Coordination is advisory. Claims gate `start_intent`, `complete_intent` and `cancel_intent` only. Nothing stops an agent from testing an intent it does not hold, or from recording facts/findings against it. The guide warns about this (`mcpserver/server.go:324-325`); the eval measures it (`unclaimedWork`, `concurrentWork` in `eval/cmd/eval-runner/coordination.go`).

## Subagent dispatch

- Trigger: the model. The orchestration guide (`mcpserver/server.go:282-298`) and the web chat strategy prompt (`api/chat_runner.go:299-309`) suggest one subagent per intent, 2-4 in parallel.
- Subagents run inside the parent Claude Code process and share its MCP session (and identity in web chat). Their claims are the parent's unless each passes its own `owner`.
- Subagent model: `CLAUDE_CODE_SUBAGENT_MODEL` from `subagent_model` (web chat only). External clients use their own settings.
- `max_parallel_subagents` is a sentence in the prompt. Nothing enforces it.
- ARTEX cannot tell parent and subagent calls apart; both log as the same session.

## Web chat conversations

```mermaid
sequenceDiagram
  participant U as User (browser)
  participant API as REST API
  participant R as Runner
  participant C as claude child
  participant A as ARTEX /mcp
  U->>API: POST /api/conversations {model}
  API-->>U: conversation id
  U->>API: POST .../messages {message}
  API->>R: Start (if not running) + Send
  R->>C: spawn with chat/<id> identity, --resume if session_id
  C->>A: graph_overview, tool calls
  C-->>R: stream-json
  R-->>U: SSE events (text, tool_use, tool_result, result)
  U->>API: POST .../stop
  API->>R: Stop (SIGINT, 5s, kill)
```

- One process per conversation, kept alive between messages; capacity `max_conversations` (default 4).
- First message sets the title (first 60 chars).
- Restart: on next message the runner resumes with `--resume <session_id>` and the same `chat/<id>` identity, so claims carry over.
- Deleting a conversation stops its process and deletes its events (`api/chat.go` `handleDeleteConversation`).

## Eval multi-instance coordination

- Trigger: `eval-runner --instances N [--transport stdio|http] [--identity] [--lease 45m] [--kill-after 2:3m] scenario.yml` (`eval/cmd/eval-runner/main.go:92-107`).
- Setup: creates an engagement, adds scenario scope (`main.go:177-179`), writes MCP config(s).
  - stdio: one `serve --stdio` per instance (separate sessions, one DB).
  - http: one shared `serve --listen 127.0.0.1:<random>`; with `--identity` (default true) each instance gets `eval/<run>/i<N>` identity in its own 0600 config (`instances.go:205`); without it the prompt tells the model to pick a random owner (`buildPrompt`, `:113-116`).
- Run: N `claude --print --dangerously-skip-permissions` processes in parallel, each with its own `TMPDIR`.
- Score: deterministic. `score` (`main.go:345`) matches findings to expected types via the vulnclass normalizer; `scoreCoordination` (`coordination.go:404`) reports double claims, unclaimed work, concurrent work, duplicate findings, redundant recon, takeovers after a kill.
- Details and rationale: /docs/MULTI_AGENT_EVAL_PLAN.md, eval/README.md.

## Human approval points

State of the code as read:

| Action | Human approval required? | Where a human can act |
|---|---|---|
| Model runs Bash/curl/exploits against target (external client) | Only Claude Code's own permission prompts, if the operator has not pre-approved or bypassed them | Claude Code permission UI |
| Same, in web chat | No ARTEX approval. Non-ARTEX tools are not in `--allowedTools`; effect depends on Claude Code settings (inferred) | None in ARTEX |
| Same, in eval | No. `--dangerously-skip-permissions` | None |
| `capture_command_output` runs `sh -c` | No. Scope check only | None |
| `report_finding`, `prove_goal`, `goal_met` | No | Dismiss finding in web UI afterwards (`api/findings.go:102`) |
| `add_task_scope`, `add_company_scope` (widen scope) | No | None |
| `delete_engagement` (irreversible) | No. Model passes `confirm: true` itself | None |
| `import_engagement`, `create_engagement`, `switch_engagement` | No | None |
| `record_target_change` / modifying target hosts | No | None |
| Web UI "Intercept" rules and approvals | Not enforced. Nothing creates pending approvals or consults rules (`api/intercept.go`; `store.CheckIntercept` has no non-test caller) | The UI shows rules that do nothing |

There is no human-in-the-loop gate in ARTEX. Steering is asynchronous: `add_hint`, `set_constraints`, scope tools, and stopping the process.

## Known gaps / uncertainties
- Inferred: what tools a web chat child can use beyond `mcp__artex__*` depends on Claude Code settings files in the data dir and the user's home.
- `/loop` behavior (interval drift, overlap when a tick runs long) is Claude Code's and not specified here.
- Lease expiry does not emit a change event, so `list_changes`-only pollers miss reopened intents until they re-read `graph_overview`.
- The site docs (`site/src/content/docs/docs/hands-free.md`) say intercept rules "can require your approval for specific tool calls". The code does not do this.
