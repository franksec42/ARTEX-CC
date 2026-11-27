# AI Pipeline Map

Parent document: /CLAUDE.md
Related documents:
- /docs/ai/AI_SYSTEM_MAP.md
- /docs/ai/LLM_ARCHITECTURE.md
- /docs/ai/MODEL_GUARDRAILS.md
- /docs/architecture/RUNTIME_FLOWS.md
- /docs/architecture/DATA_LINEAGE.md
- /docs/operations/FAILURE_MODES.md

Read this when:
- You trace a finding or report line back to the model call that produced it.
- You look for where the AI loop can fail or silently degrade.

Purpose:
- Show the end-to-end path from context assembly to model call to persisted graph to report, with failure points.

Scope:
- Includes: context sources, prompt assembly, model call, tool-call handling, persistence, downstream consumers, failure points.
- Excludes: per-flag CLI detail (see /docs/ai/LLM_ARCHITECTURE.md), entity lineage (see /docs/architecture/DATA_LINEAGE.md), operator recovery steps (see /docs/operations/FAILURE_MODES.md).

## End-to-end

```mermaid
flowchart TD
  subgraph CTX["1. Context assembly"]
    SP[System prompt: Claude Code default, or --system-prompt + --append-system-prompt in web chat]
    TD[MCP tools/list: descriptions + schemas]
    UP[User / loop / eval prompt]
    GO[graph_overview / list_changes results]
    TR[Tool results: traffic, evidence, enrich]
  end
  subgraph CALL["2. Model call (inside claude CLI)"]
    M[Claude model via configured provider]
  end
  subgraph TOOLS["3. Tool-call handling (ARTEX)"]
    H[mcpserver handler: marshal args]
    RUN[Tool.Run: unmarshal, limits, scope, claims]
    N[Notifier: change event for mutating tools]
  end
  subgraph PERSIST["4. Persistence"]
    PG[(PostgreSQL graph, findings, assets, creds)]
    EV[(evidence files)]
    TF[(traffic store)]
    CH[(chat events.jsonl)]
  end
  subgraph DOWN["5. Downstream"]
    RPT[generate_report / web Report]
    UI[web UI live views via SSE]
    EX[export_engagement]
    SC[eval scorecard]
  end
  SP --> M
  TD --> M
  UP --> M
  GO --> M
  TR --> M
  M -->|tool_use| H --> RUN
  RUN --> PG
  RUN --> EV
  RUN -->|traffic_replay| TF
  RUN --> N --> UI
  RUN -->|tool_result| M
  M -->|stream-json, web chat only| CH
  PG --> RPT
  PG --> EX
  PG --> SC
  PG --> GO
```

## Stages

### 1. Context assembly

| Source | Produced by | When | Notes |
|---|---|---|---|
| System prompt | Claude Code default; web chat: `--system-prompt` from `global_system_prompt` plus `--append-system-prompt` items (`api/chat_runner.go:292-312`) | Process start | Replaces Claude Code's default in web chat |
| Tool catalog | `mcpserver.New` registers `tools.Registry` (`mcpserver/server.go:102-111`) | MCP initialize | Lease/identity text baked in at registration |
| Orchestration guide | `artex://engagement` resource (`mcpserver/server.go:214-257`) | Only if the client reads it | Only source of constraints text |
| User prompt | Operator, `/loop`, web chat message (`Runner.Send`), eval `buildPrompt` | Per turn / once | |
| Graph state | `graph_overview` (`store/exploration.go:341`), `list_changes` | Model-initiated, usually first | Trims recent done intents and facts to 10 |
| Target data | traffic/evidence/enrich tools, Claude's own tools | Model-initiated | Untrusted, unframed |
| Session history | Claude Code's own transcript; web chat `--resume` | Resume | ARTEX stores only `session_id` |

ARTEX does no retrieval, ranking, summarization or context budgeting. Context size is Claude Code's problem; `graph_overview` is the recovery mechanism after compaction.

### 2. Prompt generation and model call

ARTEX builds no prompt messages. It builds a command line (web chat, eval) or nothing (external clients). The model call, retries, tool-use loop, subagents and compaction all run inside the `claude` process.

### 3. Tool-call validation

`makeHandlerWithNotifier` (`mcpserver/handler.go:38`):
1. Log `tool called`.
2. Attach session ID (and identity, via HTTP middleware) to the context.
3. Marshal raw arguments. No schema validation.
4. `Tool.Run`: per-tool unmarshal, required fields, length and batch limits, scope (`IsInScope`), claim ownership (`ClaimOwner`), node kind/state checks.
5. Error -> `isError` result to the model. Success on a non-read-only tool -> notifier -> `restAPI.NotifyChange` and `store.PublishChange` (`cmd/artex-cc/main.go:427-437`).

### 4. Persistence

- Graph nodes (goals, intents, hints, facts, findings), assets, credentials, coverage, target changes: PostgreSQL via `store.Store`. Written at the moment the tool succeeds.
- Evidence files: `evidence.Store` under the data dir.
- Traffic: recording proxy store (independent of the model; it captures whatever passes through).
- Web chat events: `conversations/<id>/events.jsonl` (`api/chat_store.go:127`).
- Not persisted by ARTEX: the model's reasoning for external clients, prompts used, model ID per finding, prompt version.

### 5. Downstream usage

| Consumer | Code | Trusts model output for |
|---|---|---|
| `generate_report` | `tools/report_tools.go:17`, `report/report.go:31` `Markdown` | Finding text, severity, evidence, goal state, target change status |
| Web UI | `api/*.go`, `web/` | Everything shown; dismiss is the only correction |
| `export_engagement` / `import_engagement` | `store/export.go` | Full graph round trip |
| Eval | `eval/cmd/eval-runner/main.go:345`, `coordination.go:404` | Findings and claims as the score itself |
| Next model turn | `graph_overview`, `list_changes` | All prior model output, including hints that "must" be incorporated |

## Failure points

| # | Stage | Failure | Detection | Effect |
|---|---|---|---|---|
| F1 | Assembly | Orchestration guide never read | None | Model ignores claims protocol and constraints |
| F2 | Assembly | Prompt names a nonexistent tool (`insert_asset`, `insert_finding` in `api/llm_settings.go:101`) | Tool-not-found error to the model | Wasted turns; model may recover by listing tools |
| F3 | Assembly | Guide says 30-minute claims while `ARTEX_INTENT_LEASE` differs (`mcpserver/server.go:314`) | None | Model renews too late or too often |
| F4 | Assembly | Injected instructions in traffic/evidence/hints | None | Off-task or out-of-scope actions, poisoned graph |
| F5 | Call | `claude` missing | `Available()` false -> HTTP 503 (`api/chat.go:159`) | No web chat |
| F6 | Call | Capacity reached | `ErrRunnerAtCapacity` -> 429 | Message refused |
| F7 | Call | `--resume` of a lost session | stderr -> `error` chat event | Conversation unusable until deleted (no `SessionID` reset) |
| F8 | Call | Provider auth/quota error | stderr or `result.is_error` | Turn fails; no retry in ARTEX |
| F9 | Call | stdout line > 16 MiB | `sc.Err()` logged, process cancelled (`api/chat_runner.go:420`) | Turn lost |
| F10 | Call | `--max-turns` hit | `result` with error subtype | Turn ends mid-task |
| F11 | Tool | Arguments with wrong field names | Ignored silently by `json.Unmarshal` | Missing data stored (e.g. no `intent_id`, so no claim renewal) |
| F12 | Tool | Scope rules empty | None (permissive default) | Out-of-scope assets/replays accepted |
| F13 | Tool | `capture_command_output` with decoy host | None | Arbitrary local execution |
| F14 | Tool | Claim lapse during long work | Next `start_intent` by another session succeeds | Duplicate work |
| F15 | Persist | PostgreSQL down | Tool error to model | Model cannot record; work lost if it stops |
| F16 | Persist | Notifier publish fails | `publishing change failed` warn log | Other sessions miss a change until `graph_overview` |
| F17 | Downstream | False-positive finding | Human review only | Wrong report |
| F18 | Downstream | Goal proved on model-labeled `observed` fact | None | Engagement declared complete early |
| F19 | Downstream | Usage attributed to `default` model / possibly double-counted cost | None | Misleading `/api/usage` |

## Known gaps / uncertainties
- Inferred: F1 depends on Claude Code not auto-loading MCP resources.
- Inferred: F7 and F10 exact CLI output shapes.
- No end-to-end trace ID links a chat event, a tool call log line, and a stored finding. Correlation is by time and session label only.
