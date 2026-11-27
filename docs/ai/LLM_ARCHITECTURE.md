# LLM Architecture

Parent document: /CLAUDE.md
Related documents:
- /docs/ai/AI_SYSTEM_MAP.md
- /docs/ai/PROMPTS.md
- /docs/ai/AI_PIPELINE_MAP.md
- /docs/architecture/RUNTIME_FLOWS.md
- /docs/integrations/EXTERNAL_INTEGRATIONS.md

Read this when:
- You change how ARTEX launches `claude` (web chat runner or eval runner).
- You debug a web chat that does not start, does not resume, or shows wrong usage numbers.

Purpose:
- Explain how the model is invoked: providers, models, flags, the stream-json pipeline, session resume, process lifecycle, and token accounting.

Scope:
- Includes: `api/chat_runner.go`, `api/llm_settings.go`, `api/usage.go`, `api/commands.go`, `eval/cmd/eval-runner/instances.go`.
- Excludes: prompt content (see /docs/ai/PROMPTS.md), MCP transport internals (see /docs/architecture/RUNTIME_FLOWS.md), agent coordination (see /docs/ai/AGENT_WORKFLOWS.md).

## Provider and models

- Provider: whatever the `claude` CLI is configured for. ARTEX passes no API key, base URL or provider flag. The child inherits the server's environment (`cmd.Env = append(os.Environ(), env...)`, `api/chat_runner.go:317`), so `ANTHROPIC_API_KEY`, Bedrock/Vertex variables or a logged-in Claude subscription apply as they would in a shell.
- Backend: `LLMSettings.Backend` must be `claude` (`api/llm_settings.go:106`). No other backend exists.
- Binary: `--claude-bin` / `ARTEX_CLAUDE_BIN`, default `claude` (`api/chat_runner.go:90`). `Available()` is `exec.LookPath`. `GET /api/llm/status` also runs `claude --version` with a 5 s timeout (`api/chat.go:35`).
- Model catalog: `api/llm_settings.go:50-75` (`modelCatalog`). Aliases `opus`, `sonnet`, `haiku`, `fable` plus pinned IDs. It is a hand-maintained allowlist used by `validAgentModel`. A new model ID needs a code change before the settings API accepts it.

### Settings (`settings/llm.json`, `api/llm_settings.go:16-27`)

| Field | Default | Valid | Effect in `Runner.Start` |
|---|---|---|---|
| `default_model` | `""` | catalog | `--model` when the conversation has none (`:247`) |
| `master_model` | `opus` | catalog | `--model` when conversation has neither model nor agent (`:244`) |
| `subagent_model` | `sonnet` | catalog | env `CLAUDE_CODE_SUBAGENT_MODEL` (`:283`) |
| `subagent_strategy` | `parallel` | parallel, sequential, per_agent | appended prompt text (`:299-309`) |
| `max_parallel_subagents` | 3 | 1-10 | appended "Limit concurrent subagents to N." Advisory only |
| `max_turns` | 50 | 5-200 | `--max-turns` |
| `max_conversations` | 4 | 1-16 | concurrent `claude` processes (`:229`); runner fallback is 5 (`:26`) |
| `thinking` | `default` | default, off, low, medium, high | `off` -> env `MAX_THINKING_TOKENS=0`; others -> `--effort <v>` (`:286-291`) |
| `global_system_prompt` | see PROMPTS.md | any | `--system-prompt` |

Mismatch: the runner also accepts `xhigh` and `max` for `--effort` (`:289`), but `validateLLMSettings` rejects them (`:132-136`). They can only appear if `settings/llm.json` is edited by hand.

Settings are re-read from disk at every `Start` (`r.settings()` -> `a.llmSettings()`, wired in `api/api.go:68`). Changes apply to the next process start, not to a running conversation. A read error silently falls back to defaults (`llmSettings` discards the error, `:148-151`).

## Web chat request pipeline

```mermaid
sequenceDiagram
  participant B as Browser
  participant API as api/chat.go
  participant R as Runner (chat_runner.go)
  participant C as claude -p (child)
  participant M as artex /mcp
  participant FS as conversations/<id>/events.jsonl
  B->>API: POST /api/conversations/{id}/messages
  API->>R: Start(id, model, agent, systemPrompt) if not running
  R->>R: mint chat/<id> identity, write chat-mcp/<id>.json (0600)
  R->>C: exec with flags, cwd = data dir
  API->>FS: append user event
  API->>R: Send(id, text)
  R->>C: stdin {"type":"user","message":{...}}
  C->>M: tool calls (bearer + X-Artex-Identity)
  M-->>C: tool results
  C-->>R: stdout stream-json lines
  R->>FS: append parsed events
  R-->>B: SSE via Hub topic chat:<id>
```

### Flags (`api/chat_runner.go:263-312`)

```
claude -p --output-format stream-json --verbose --input-format stream-json
  --max-turns N --mcp-config <chat-mcp/<id>.json> --strict-mcp-config
  --allowedTools mcp__artex__*
  [--model M] [--agent A] [--resume SESSION] [--effort E]
  [--system-prompt GLOBAL] [--append-system-prompt P]...
env: CLAUDE_CODE_SUBAGENT_MODEL, MAX_THINKING_TOKENS=0 (thinking=off)
```

- `--strict-mcp-config` loads only the artex server. Extra servers configured in the web UI MCP page (`api/mcp_config.go`, `mcp_servers.json`) are not passed to the runner.
- `--allowedTools mcp__artex__*` pre-approves ARTEX tools. In `-p` mode other tools need permission that nobody can grant interactively. Whether Bash still runs depends on Claude Code settings files the child picks up from its cwd (the data dir) and the user's home (inferred).
- MCP config per conversation: `conversationMCPConfig` (`:151-183`) copies the base `mcp-config.json` and adds `X-Artex-Identity` signed for `chat/<id>` with `identity.DefaultTTL`. It is removed when the process exits (`:430`) or if start fails (`:257-261`). Without a signer the shared config is used.

### Stream-json parsing (`parseClaudeLine`, `:561-610`)

| Line `type` | Handling |
|---|---|
| `system` + `subtype=init` | Captures `session_id` |
| `assistant` | `text` -> `text` event; `thinking` -> `thinking`; `tool_use` -> `tool_use` (id, name, raw input) |
| `user` | `tool_result` -> `tool_result` (flattened text, `is_error`). User `text` blocks are dropped (the API already logged the user message) |
| `result` | `session_id`, turn done, `result` event with usage and cost |
| anything else / bad JSON | Skipped; bad JSON logged at debug (`:455`) |

The scanner buffer is 16 MiB per line (`:416`). A longer line makes `sc.Err()` non-nil; the runner logs it and cancels the process (`:420-423`).

There is no validation of model text. Tool-call validation happens server-side inside each tool (see /docs/ai/MODEL_GUARDRAILS.md#output-validation-of-tool-inputs).

## Session resume

- `session_id` from `init` or `result` is saved to `meta.json` when it changes (`handleLine`, `:458-464`).
- Next `Start` passes `--resume <session_id>` (`:279`). Claude Code restores the transcript from its own store (outside ARTEX).
- The identity `chat/<id>` is stable, so intent claims survive a server restart.
- No code clears `SessionID`. If Claude Code cannot resume it (deleted local session, different machine, different `HOME`), every later start fails the same way until the conversation is deleted (inferred from code; not reproduced).

## Process lifecycle

| Step | Code | Behavior |
|---|---|---|
| Start | `Start` `:212` | Returns nil if already running. Waits for an exited previous pump to finish. Refuses at capacity with `ErrRunnerAtCapacity` -> HTTP 429 (`api/chat.go:164`) |
| Process group | `setProcessGroup`, `api/proc_unix.go` | Child and its subprocesses share a group so they die together |
| Send | `Send` `:354` | One JSON line on stdin; sets status `running` |
| Turn end | `result` line | Status `idle`. Process stays alive for the next message |
| Stop | `Stop` `:378` | SIGINT to group, wait 5 s (`stopGracePeriod`), then cancel (kill group) |
| Exit | `pump` `:414-450` | `Wait`, delete per-conv MCP config, emit `error` event with up to 8 KiB stderr (`maxStderrBytes`) unless stopping, status `idle`, publish `stopped` |
| Shutdown | `StopAll` from `cmd/artex-cc/main.go:479` | Stops every conversation in parallel |

Retries and fallbacks: none. A failed start returns an error to the HTTP caller. A crashed process emits one error event; the next user message starts a new process with `--resume`. There is no model fallback, no backoff, and no turn-level retry in ARTEX. Claude Code's own retry logic applies inside the child.

## Token and usage handling

- Source: only `result` lines. `ChatUsage` (`api/chat_types.go`) stores input, output, cache read, cache creation tokens, `total_cost_usd`, `duration_ms`, `num_turns`.
- Storage: appended to `events.jsonl`. No database table.
- Aggregation: `api/usage.go` `scanUsage` sums every `result` event per conversation; `handleUsageTotals` groups by the conversation's `Model` field (or `default`). It re-reads every conversation's full event log on each request.
- Attribution error: when a conversation has no `Model`, `Runner.Start` uses `master_model`, but usage is filed under `default`. Subagent tokens (run on `subagent_model`) are counted inside the parent's totals, not per model.
- Budget enforcement: none. `max_turns` is the only cap. No cost limit, no token limit.
- Scope: only web chat. External MCP clients and eval runs are not counted here. The eval runner parses its own transcripts (`eval/cmd/eval-runner/coordination.go` `Usage.add`, `parseTranscript`).
- `/api/commands` (`api/commands.go`) is the same scan for `tool_use`/`tool_result` pairs with a 200-rune output preview.

## Eval runner invocation

`claudeArgs` (`eval/cmd/eval-runner/instances.go:296-309`):

```
claude --print --dangerously-skip-permissions --mcp-config <path> --strict-mcp-config
  --output-format stream-json --verbose [--model <scenario.model>] -p "<buildPrompt>"
```

- One-shot: no stdin stream, no resume. stdout goes to `instance-N.jsonl`.
- Per-instance `TMPDIR` under the transcripts dir; scratch scanned for PEM private keys after the run (`scanScratch`, `:146`).
- Timeout: scenario `timeout`; `cmd.WaitDelay` 10 s; process-group kill. Optional `--kill-after INSTANCE:DURATION` for takeover tests.
- No `--allowedTools`: with `--dangerously-skip-permissions` every Claude Code tool is available. See /docs/ai/MODEL_GUARDRAILS.md.

## Known gaps / uncertainties
- Inferred: `total_cost_usd` on a stream-json `result` line may be cumulative for the process rather than per turn. If so, `scanUsage` over-counts multi-turn conversations. Not verified against the CLI.
- Inferred: behavior of `--agent <unknown>` and of `--resume` with a missing session in the installed CLI version.
- Inferred: which Claude Code settings files the child loads with cwd = data dir; this decides whether Bash is usable in web chat.
- `AppendEvent` reads the whole JSONL to compute the next seq (`api/chat_store.go:136`); cost grows with transcript length. Not measured.
