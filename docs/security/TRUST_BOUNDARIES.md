# Trust Boundaries

Parent document: /CLAUDE.md
Related documents:
- /docs/security/SECURITY_MODEL.md
- /docs/ai/MODEL_GUARDRAILS.md
- /docs/architecture/SERVICE_TOPOLOGY.md
- /docs/integrations/EXTERNAL_INTEGRATIONS.md

Read this when:
- You add a tool, REST route, listener, or outbound network call.
- You assess what hostile target content can reach.
- You deploy ARTEX somewhere other than a single-user laptop.

Purpose:
- Map trust zones, every ingress and egress point, privileged modules, and where identity and secrets cross zones.
- Mark the indirect prompt-injection path explicitly.

Scope:
- Includes: zones, ingress, egress, privileged modules, identity and secret boundaries, prompt-injection path.
- Excludes: authN/authZ mechanics and secret storage detail (see /docs/security/SECURITY_MODEL.md); guardrail design (see /docs/ai/MODEL_GUARDRAILS.md); process topology (see /docs/architecture/SERVICE_TOPOLOGY.md).

## Trust zones

| Zone | Trust level | Contents | Notes |
|---|---|---|---|
| Z0 Operator machine | Trusted | OS user running ARTEX, data dir (`--data`, default `.`), env vars, `~/.artex/plugins`, `~/.claude` | Everything else is judged relative to this user. |
| Z1 ARTEX process | Trusted | `artex-cc serve`: MCP server, REST API, recording proxy, tool code | Runs as the operator. Its children inherit the full env. |
| Z2 PostgreSQL | Trusted store | Engagement graph, findings, credentials (plaintext unless `ARTEX_CREDENTIAL_KEY`) | Any DB user with access reads everything. |
| Z3 MCP clients | Trusted once connected | Claude Code (stdio or HTTP), web-chat `claude` processes, eval runner instances, other MCP clients | No per-client authorization. Bearer token or loopback is the only gate. |
| Z4 Model (Claude via `claude` CLI) | **Semi-trusted** | Decides every tool call | Steerable by target content. Can widen scope and run shell through tools. |
| Z5 Browser | Trusted after login | Web UI from the embedded `web/dist` | Same-origin and Host checks guard against other sites. |
| Z6 Plugins | **Fully trusted, unverified** | Executables in the plugin dir | Run at startup with no signature or owner check. |
| Z7 Pentest targets | **Hostile** | Everything reached through the proxy, replay, enrich, shell commands, scanner output | All data from here is attacker-controlled. |
| Z8 Anthropic API | External | Reached by the `claude` CLI, not by ARTEX | Receives every tool result the model reads, including credentials and captured traffic. |
| Z9 Local network | Untrusted | Other hosts on the LAN | Reaches any listener bound to a non-loopback address. |

## Zone diagram

```mermaid
flowchart LR
  subgraph Z0["Z0 Operator machine"]
    subgraph Z1["Z1 artex-cc serve"]
      MCP["/mcp (stdio or HTTP)"]
      API["/api/* REST"]
      TOOLS["tools/*"]
      PROXY["recording proxy :8788"]
      SHELL["capture_command_output sh -c"]
    end
    DATA[("data dir: traffic, evidence, keys, auth.json")]
    PLUG["Z6 plugins"]
    CLI["claude CLI (web chat / eval)"]
  end
  PG[("Z2 PostgreSQL")]
  CC["Z3 Claude Code / MCP clients"]
  BR["Z5 Browser"]
  ANT["Z8 Anthropic API"]
  TGT["Z7 Targets (hostile)"]
  LAN["Z9 LAN"]

  CC -->|tool calls| MCP
  CLI -->|bearer + X-Artex-Identity| MCP
  BR -->|cookie| API
  API -->|spawn| CLI
  CLI <-->|prompts + tool results| ANT
  CC <-->|prompts + tool results| ANT
  MCP --> TOOLS
  TOOLS --> PG
  TOOLS --> DATA
  TOOLS --> SHELL
  TOOLS -->|exec + stdin JSON| PLUG
  SHELL --> TGT
  PROXY --> TGT
  PLUG --> TGT
  LAN -.->|":8788 binds all interfaces"| PROXY
```

## Ingress points

| Ingress | Who can reach it | Gate | Source |
|---|---|---|---|
| MCP stdio | Parent process only | Process ownership | `mcpserver/transport_stdio.go`, `cmd/artex-cc/main.go:446` |
| MCP HTTP `/mcp` (plain `--listen`) | Anyone who can connect to the address | Loopback: **none** unless `ARTEX_MCP_TOKEN`. Non-loopback: bearer required. Host check on loopback. | `main.go:146`, `main.go:189`, `main.go:201` |
| MCP HTTP `/mcp` (`--web`) | Anyone who can connect | Generated bearer, then identity middleware | `main.go:183`, `main.go:404-415` |
| `X-Artex-Identity` header | Any `/mcp` caller | HMAC verification if present; absent passes | `mcpserver/identity.go:46` |
| REST `/api/*` | Browser or any local process | `sameOriginWrites` (browsers only), `authMiddleware` (only with `--auth` or non-loopback) | `api/api.go:99`, `api/auth.go:93` |
| Static web UI `/` | Anyone who can connect | None (static assets) | `web/embed.go` |
| Recording proxy | Any client that can connect to `--proxy` | **None.** `:port` binds all interfaces. | `traffic/traffic.go:367`, `traffic/traffic.go:531-538` |
| SOCKS5 listener (opt-in) | Loopback by default | No-auth accepted for loopback clients | `traffic/socks5.go:81`, `traffic/socks5.go:441` |
| Proxied responses from targets | Targets (Z7) | None. Recorded verbatim. | `traffic/traffic.go:1-4` |
| `ingest_scanner_output`, `ingest_masscan` | MCP caller, content from scanners run against targets | Parser validation; inserted assets scope-checked | `tools/ingest_tools.go:17-160`, `ingest/` |
| `import_engagement` | MCP caller (JSON string) | Parser validation | `tools/export_tools.go:71` |
| Plugin output | Plugin stdout (JSON) | Output capped; results replayed through registry tools, which scope-check inserts | `plugin/exec.go`, `plugin/register.go:102-140` |
| Plugin directory | Anyone who can write `~/.artex/plugins` | Executable bit | `plugin/discovery.go:41-59` |
| Data dir files | Anyone with write access to `--data` | File modes (0600/0700 for ARTEX files) | `config/datadir.go`, `internal/fsperm` |
| Env vars | Operator shell | None | `main.go` `Getenv` calls |

## Egress points

| Egress | Initiator | Scope-checked | Through proxy | Source |
|---|---|---|---|---|
| Proxy upstream | Any client of the proxy | **No** (records everything) | n/a | `traffic/traffic.go` |
| Upstream egress proxy | Operator config | n/a | Chains to configured proxy | `traffic/traffic.go:541` `SetUpstreamProxy` |
| `traffic_replay` | Model | Yes, final URL; redirects not followed | Yes | `tools/traffic_tools.go:290-300`, `traffic/replay.go:335-341` |
| `enrich_domain`, `enrich_ip` (DNS) | Model | Yes | No (system resolver) | `tools/enrich_tools.go:45`, `:90`, `enrich/enrich.go:43` |
| `enrich_service` (HTTP) | Model | Initial host only; **up to 5 redirects not re-checked**; TLS verification off | **No** | `tools/enrich_tools.go:154`, `enrich/enrich.go:174-190` |
| `capture_command_output` | Model | Hosts named in the string, regex-extracted | No | `tools/evidence_tools.go:240-262` |
| Plugins | Model (tool call) or startup (`--manifest`) | **Not by ARTEX**; plugin receives scope list | Proxy URL and CA passed when `--proxy` is set | `plugin/context.go`, `main.go:362-395` |
| `claude` CLI → Anthropic API | Web chat runner, eval runner | n/a | No | `api/chat_runner.go:315`, `eval/cmd/eval-runner/instances.go:296` |
| PostgreSQL | ARTEX | n/a | No | `store/store.go` |

## Indirect prompt-injection path

**This is the main attack path against the operator.** Target-controlled bytes reach the model unmarked, and the model holds tools that execute on the operator's machine.

```mermaid
flowchart LR
  T["Hostile target response<br/>(HTML, headers, JSON, banners)"] --> P["recording proxy<br/>stores verbatim"]
  P --> TT["traffic_get / traffic_search /<br/>traffic_blob / traffic_messages"]
  T --> E["enrich_service / scanner output /<br/>capture_command_output stdout"]
  TT -->|raw content, no untrusted-data framing| M["Model (Z4)"]
  E --> M
  M -->|"add_task_scope (widen scope)"| S["scope rules"]
  M -->|"sh -c naming an in-scope host"| X["capture_command_output<br/>runs on operator host"]
  M -->|"model-chosen URL/headers/body"| R["traffic_replay"]
  M -->|"list_task_credentials"| C["plaintext credentials<br/>into model context"]
  X --> O["Operator machine (Z0):<br/>files, env incl. ARTEX_CREDENTIAL_KEY"]
```

Why each hop is open:
- Traffic tools return raw target content as tool results with no "untrusted" framing (`tools/traffic_tools.go`).
- The model can add scope entries itself (`add_task_scope`, `tools/asset_tools.go:273`). An empty scope allows every target (`store/scope.go:261-263`).
- `capture_command_output` runs any shell line that also names an in-scope host. The denylist blocks host obfuscation, not local side effects (`tools/evidence_tools.go:354`).
- Child processes inherit the operator environment.

The only mitigations today are the denylist in `commandRefusal`, the scope checks, and the operator watching the session. See /docs/ai/MODEL_GUARDRAILS.md for the guardrail inventory.

## Privileged modules

Modules that execute code, hold keys, or gate access. Changes here need security review.

| Module | Privilege | Source |
|---|---|---|
| `tools/evidence_tools.go` | Shell execution (`sh -c`) | `makeCaptureCommandOutput`, `commandRefusal` |
| `plugin/` | Executes arbitrary binaries | `discovery.go`, `exec.go` |
| `api/chat_runner.go` | Spawns `claude` with MCP bearer and identity | `Runner.Start`, `WriteMCPConfig`, `conversationMCPConfig` |
| `eval/cmd/eval-runner` | Spawns `claude --dangerously-skip-permissions` | `instances.go:296` |
| `cmd/artex-cc/main.go` | Chooses auth mode, middleware order, token generation | `cmdServe`, `bearerAuth`, `loopbackHostOnly` |
| `api/auth.go`, `api/security.go` | Web authN and CSRF/rebinding protection | |
| `identity/`, `config/identitykey.go` | Token signing key | |
| `store/crypto.go`, `store/credentials.go` | Credential encryption | |
| `store/scope.go` | Scope decision for every guarded tool | `IsInScope` |
| `traffic/` | MITM CA private key, plaintext capture of all proxied traffic | `traffic.go`, `replay.go`, `socks5.go` |
| `api/workspace.go` | File read/write under `<data>/workspace` | Uses `os.OpenRoot` to block traversal and symlink escape |

## Identity boundaries

- The `/mcp` bearer proves "can reach ARTEX". It does not identify a client.
- `X-Artex-Identity` names a client for intent claims only. Names under `chat/` and `eval/` come from built-in issuers (`identity/identity.go:46`).
- Web sessions identify "the operator". There is one password per data dir.
- stdio clients have no identity; `--require-identity` refuses to start with `--stdio` (`main.go:105-117`).
- Every process sharing a data dir shares `identity.key`, so tokens are valid across those processes.

## Secret boundaries

| Secret | Crosses into | How |
|---|---|---|
| Target credentials | Model context, Anthropic API, browser | `list_task_credentials`, `GET /api/credentials` |
| Captured cookies and auth headers | Model context, Anthropic API, HAR exports | `traffic_get`, `traffic_har_export` |
| `ARTEX_CREDENTIAL_KEY`, `ARTEX_PG` | Every child process | Inherited env (shell, plugins, `claude`) |
| `/mcp` bearer (web) | `claude` child processes | `mcp-config.json`, `chat-mcp/<id>.json` (0600) |
| `~/.claude` | ARTEX container (Docker) | `docker-compose.yml` mounts `${HOME}/.claude:/root/.claude` read-write |
| Setup token | Operator terminal only | stderr, not the `/api/logs` buffer (`main.go:461-463`) |

## Known gaps / uncertainties
- Reachability of the loopback REST API through the open recording proxy is inferred, not tested.
- No egress allowlist at the network level. Scope is an application check and is model-writable.
- Plugin egress is entirely the plugin's responsibility.
- `enrich_service` redirect handling lets an in-scope host send ARTEX to an out-of-scope or internal address (inferred from `CheckRedirect` allowing 5 hops with no scope callback).
- The Docker image runs ARTEX with the operator's `~/.claude` mounted read-write; the impact depends on what the container user can do, which was not audited.
