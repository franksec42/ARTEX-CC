# AI System Map

Parent document: /CLAUDE.md
Related documents:
- /docs/ai/PROMPTS.md
- /docs/ai/LLM_ARCHITECTURE.md
- /docs/ai/AGENT_WORKFLOWS.md
- /docs/ai/MODEL_GUARDRAILS.md
- /docs/ai/AI_PIPELINE_MAP.md
- /docs/architecture/SYSTEM_OVERVIEW.md

Read this when:
- You need to know which parts of ARTEX depend on model judgement and which are deterministic code.
- You change a tool, a prompt, or anything the model's output feeds (findings, goals, reports).

Purpose:
- Locate every place a language model participates in ARTEX, why it is there, and what downstream code trusts its output.

Scope:
- Includes: AI touchpoints, the deterministic/AI boundary, downstream consumers of model-written data.
- Excludes: prompt text (see /docs/ai/PROMPTS.md), CLI invocation details (see /docs/ai/LLM_ARCHITECTURE.md), guardrails (see /docs/ai/MODEL_GUARDRAILS.md).

## The one fact to remember

ARTEX calls no model API. No Go package imports an Anthropic SDK or makes an HTTP request to a model endpoint. The model is always Claude Code (the `claude` CLI). It reaches ARTEX in one of two shapes:

| Shape | Who starts `claude` | How it talks to ARTEX | Code |
|---|---|---|---|
| External MCP client | The operator (terminal, `/loop`, IDE) | stdio (`serve --stdio`) or HTTP `/mcp` | `cmd/artex-cc/main.go`, `mcpserver/` |
| Web chat child process | `artex-cc serve --web` | HTTP `/mcp` with a per-conversation bearer + identity | `api/chat_runner.go` `Runner.Start` |
| Eval child processes | `eval-runner` | stdio or HTTP, one `claude` per instance | `eval/cmd/eval-runner/instances.go` `runInstance` |

ARTEX is the "hands": tools, storage, proxy, evidence. Claude is the "brain": planning, target interaction, judgement.

## AI touchpoints

| # | Touchpoint | What the model decides | Where it enters ARTEX |
|---|---|---|---|
| 1 | Engagement planning | Goals, intents (what to test next), priorities | `set_goals`, `add_intent` (`tools/exploration_tools.go`) |
| 2 | Work claiming | Which intent to take, when to renew/complete/cancel | `start_intent`, `complete_intent`, `cancel_intent` (`tools/intent_tools.go`) |
| 3 | Target interaction | Every request, scan and exploit against the target | Claude's own tools (Bash, WebFetch) outside ARTEX; through ARTEX only via `capture_command_output`, `traffic_replay`, enrich tools, plugins |
| 4 | Asset discovery | What exists and its type | `insert_assets` (`tools/asset_tools.go`) |
| 5 | Vulnerability judgement | Whether something is a vulnerability, its vulnclass, severity, summary, evidence text | `report_finding` (`tools/finding_tools.go:17`) |
| 6 | Fact confidence | Whether a fact is `observed` | `record_fact` |
| 7 | Goal proof | That a fact/finding proves a goal | `prove_goal` (`tools/exploration_tools.go:520`), `goal_met` (`tools/engagement_tools.go:97`) |
| 8 | Dedup | Whether two findings are the same issue | `merge_findings` |
| 9 | Scope | Whether to widen scope | `add_task_scope`, `add_company_scope` (`tools/asset_tools.go:223`, `:274`) |
| 10 | Steering | Hints for later planning, constraints | `add_hint`, `set_constraints` |
| 11 | Coverage | What surface/risk area was tested and its outcome | `record_coverage` (`tools/scope_tools.go:46`) |
| 12 | Target changes | Fingerprints before/after modifying a host | `record_target_change`, `record_target_restore` |
| 13 | Credentials | Accounts it created on the target | `save_task_credential` (`tools/credential_tools.go`) |
| 14 | Subagent dispatch | How many subagents, which intent each gets | Inside Claude Code; ARTEX only sees their tool calls |

## Deterministic vs AI-driven boundary

```mermaid
flowchart LR
  subgraph AI["Model-driven (Claude Code)"]
    P[Plan: goals, intents]
    J[Judge: finding, severity, confidence]
    X[Act on target: Bash, curl, scanners]
    G[Prove goals]
  end
  subgraph DET["Deterministic (ARTEX Go code)"]
    S[Scope check store.IsInScope]
    C[Claim leases, dedup by normalized summary]
    V[Input parsing, length/batch limits]
    DB[(PostgreSQL graph)]
    PX[Recording proxy]
    R[report.Markdown]
    E[Eval scoring]
  end
  P --> C --> DB
  J --> V --> DB
  X -->|only via ARTEX tools| S
  X -->|HTTP via proxy| PX
  G --> DB
  DB --> R
  DB --> E
```

Deterministic in ARTEX:
- Scope matching (`store/scope.go:215` `IsInScope`) for the tools that call it. See /docs/ai/MODEL_GUARDRAILS.md.
- Claim leases and ownership (`store/exploration.go:126` `ClaimIntent`, `tools/claim.go`).
- Intent dedup by normalized summary + asset ids; goal dedup by text (`add_intent`, `set_goals`).
- Duplicate-finding hints (`possible_duplicates`) and vulnclass normalization.
- Report rendering (`report/report.go:31` `Markdown`): a template over stored rows. No model writes the report at generation time, but most of the text it renders is model-written.
- Eval scoring (`eval/cmd/eval-runner/main.go:345` `score`, `coordination.go` `scoreCoordination`): string/type matching against scenario expectations.

AI-driven, with no deterministic check:
- Whether a finding is real. `report_finding` validates only lengths and the severity enum. Nothing re-tests the vulnerability.
- Whether a fact is `observed`. `prove_goal` accepts a fact only when its stored confidence is `observed` (`tools/exploration_tools.go:558`), but the model wrote that label.
- Whether a goal is met. `prove_goal` and `goal_met` mark state on the model's word.
- Everything the model does with its own Bash/WebFetch tools. ARTEX never sees those calls unless traffic goes through the recording proxy.

## Downstream dependencies on AI output

| Model output | Stored in | Consumed by | Risk if wrong |
|---|---|---|---|
| Finding (vulnclass, severity, summary, evidence) | findings nodes (PG) | `generate_report`, web UI Findings/Report, `export_engagement`, eval scorer | False positives ship in reports; eval scores inflate |
| Fact confidence `observed` | fact node | `prove_goal` gate | A guessed fact can prove a goal |
| Goal proof | goal state + proof edge | `graph_overview`, report, "engagement complete" | Engagement stops early |
| Hints | hint node, origin `human` (`tools/exploration_tools.go:382`) | Every later `graph_overview` reader; description says hints "must be incorporated" | One compromised session steers all others |
| Intents / claims | intent nodes, claim columns | Other sessions, eval coordination metrics | Work skipped or duplicated |
| Assets | assets table | Coverage denominators (`list_untested_assets`), report | Coverage % misleads |
| Credentials | `task_credentials` | `list_task_credentials`, export | Plaintext secrets flow back to every model session |
| Coverage | `coverage_ledger` | Coverage gaps, report | Claims of "tested" without testing |
| Target change journal | target changes table | `graph_overview`, report "Target changes" | Host reported restored when it is not; restore only checks fingerprint the model observed |
| Chat transcript | `conversations/<id>/events.jsonl` | Web UI chat, `/api/commands`, `/api/usage` | Usage/commands pages show only web-chat activity |

Human checkpoints on these outputs: the web UI can dismiss a finding (`api/findings.go:102`). That is post hoc. No code path requires human approval before a finding, goal proof, scope change, or report exists. See /docs/ai/AGENT_WORKFLOWS.md#human-approval-points.

## Non-AI components that look like AI

- "The planner" in `add_hint` and `graph_overview` descriptions (`tools/exploration_tools.go:31`, `:353`) is the model itself. ARTEX has no planner process.
- Web UI "Agents" and "Skills" pages (`api/agents.go`, `api/skills.go`) store JSON. Nothing passes skill content or agent preset prompts to `claude`. See /docs/ai/PROMPTS.md#web-ui-stored-prompts-that-never-reach-the-model.
- Web UI "Intercept" approvals (`api/intercept.go`) are not enforced. See /docs/ai/MODEL_GUARDRAILS.md#intercept-rules-are-not-enforced.

## Known gaps / uncertainties
- Inferred: Claude Code does not read MCP resources on its own, so the orchestration guide (`artex://engagement`) reaches the model only if it chooses to read it. Not verified against the CLI.
- Model behavior (quality of findings, false-positive rate) is measured only by the eval harness on local vulnerable apps. No production quality metric exists in code.
- Plugins (`plugin/`) can register arbitrary tools; their AI-facing behavior is outside this map.
