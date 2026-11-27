# Service Topology

Parent document: /CLAUDE.md
Related documents:
- /docs/architecture/SYSTEM_OVERVIEW.md
- /docs/architecture/RUNTIME_FLOWS.md
- /docs/architecture/RUNTIME_DEPENDENCY_TREE.md
- /docs/security/TRUST_BOUNDARIES.md
- /docs/integrations/EXTERNAL_INTEGRATIONS.md
- /docs/operations/DEPLOYMENT.md

Read this when:
- You need to know which processes run, who starts whom, and which ports, files and sockets connect them.
- You deploy ARTEX in a new shape (several Claude sessions, Docker, eval runs).
- You change a listener, a child process launch, or a cross-process channel.

Purpose:
- The process and component map of a running ARTEX installation, with control and data flows and the internal/external boundary.

Scope:
- Includes: `artex-cc serve` modes, PostgreSQL, traffic SQLite and blob files, MITM proxy, browser web UI, claude CLI children, Claude Code as MCP client, plugins, `sh -c` evidence commands, pentest targets, eval-runner.
- Excludes: trust-zone analysis and authN details (see /docs/security/TRUST_BOUNDARIES.md, /docs/security/SECURITY_MODEL.md), Docker/CI build details (see /docs/operations/DEPLOYMENT.md), third-party library notes (see /docs/integrations/EXTERNAL_INTEGRATIONS.md).

## Components

| Component | Kind | Started by | Talks to | Code |
|---|---|---|---|---|
| Claude Code (operator session) | external MCP client process | operator | `artex-cc serve` over stdio (spawns it) or HTTP `/mcp` | n/a |
| `artex-cc serve --stdio` | child process of Claude Code | Claude Code (MCP config) | PostgreSQL; optional proxy; plugins; `sh` | `cmd/artex-cc/main.go:cmdServe` |
| `artex-cc serve` (HTTP, default `localhost:9400`) | long-running server | operator / Docker / eval-runner | MCP clients over HTTP; PostgreSQL | same |
| `artex-cc serve --web` | long-running server | operator / `docker-entrypoint.sh` | browser; claude CLI children; PostgreSQL (+ `LISTEN`) | same + `api/` + `web/` |
| PostgreSQL | external database | operator / compose `postgres:16-alpine` | every `serve`, `init`, `health`, eval-runner | `store/` |
| MITM recording proxy | in-process listener (`--proxy`, e.g. `:8788`) | `serve` goroutine `t.Start()` | proxy clients inbound; targets outbound | `traffic/traffic.go`, go-mitmproxy |
| Traffic index + blobs | local files | proxy | read by traffic tools, REST, `health` | `traffic/_index/index.sqlite`, `traffic/_blobs/` |
| Evidence files | local files | evidence tools | evidence tools | `evidence/` |
| Web UI (React SPA) | browser | operator | `/api/*` REST, `/api/events` SSE | `web/` (embedded via `web/embed.go`) |
| claude CLI child (web chat) | child process, one per running conversation (default max 5) | `api.Runner.Start` | Anthropic API (via claude CLI, external); back to the same `serve` at `http://127.0.0.1:<port>/mcp` | `api/chat_runner.go` |
| Plugins | child processes, one per manifest load and per call | `plugin.Discover`, `plugin.Exec` | stdin/stdout JSON; may use the proxy; may reach targets directly | `plugin/` |
| `sh -c` commands | child process per `capture_command_output` | evidence tool | targets directly (not through the proxy unless the command says so) | `tools/evidence_tools.go` |
| Enrichment probes | in-process DNS and HTTP clients | `enrich_*` tools | DNS resolver, target HTTP(S) with `InsecureSkipVerify` | `enrich/enrich.go` |
| Pentest targets | external hosts | n/a | reached by proxy, replay, plugins, `sh`, enrich, agent's own tools | n/a |
| eval-runner | separate binary | operator / CI | PostgreSQL directly; spawns claude instances; spawns `serve --stdio` per instance or one `serve --listen` | `eval/cmd/eval-runner/` |
| `artex-cc init`, `health`, `identity`, `tools` | short-lived CLI | operator | PostgreSQL (`init`, `health`); data dir files | `cmd/artex-cc/` |

## Topology

```mermaid
flowchart LR
    subgraph Operator host
        CC[Claude Code session]
        BR[Browser web UI]
        subgraph SV[artex-cc serve]
            MCP[/mcp handler/]
            API[/api REST + SSE/]
            PX[MITM proxy :8788]
            RUN[chat Runner]
        end
        CL[claude CLI children]
        PLG[plugin executables]
        SH[sh -c evidence commands]
        DD[(data dir: .artex.json keys evidence conversations)]
        TS[(traffic sqlite + blobs)]
    end
    PG[(PostgreSQL)]
    ANT[Anthropic API]
    TGT[Pentest targets]
    CC -->|stdio or HTTP + bearer + identity| MCP
    BR -->|cookie, same-origin| API
    RUN -->|spawn, stdin/stdout stream-json| CL
    CL -->|HTTP 127.0.0.1 /mcp bearer + chat identity| MCP
    CL --> ANT
    MCP -->|SQL, pg_notify| PG
    API -->|SQL, LISTEN| PG
    MCP -->|spawn, JSON stdin/stdout| PLG
    MCP -->|spawn| SH
    MCP --> DD
    API --> DD
    PX --> TS
    MCP -->|traffic tools read| TS
    PX -->|MITM, no upstream verify| TGT
    PLG -.optional via proxy.-> PX
    PLG --> TGT
    SH --> TGT
    MCP -->|enrich DNS/HTTP| TGT
```

## Deployment shapes

| Shape | Processes | Notes |
|---|---|---|
| Single Claude Code, stdio (README default) | Claude Code → one `serve --stdio` → PG | Proxy and traffic tools only with `--proxy`. No web UI, no change listener. |
| Several Claude Code sessions, stdio | N `serve --stdio` processes → one PG, often one data dir | Each process has its own `stdio-<hex>` session ID. Only one can bind a given `--proxy` port (inferred). They share `owner-label.key` and `identity.key` if they share `--data`. |
| Shared HTTP server | Many MCP clients → one `serve --listen` | Non-loopback listen needs `ARTEX_MCP_TOKEN`. Identity per client via `X-Artex-Identity`. |
| Web UI | Browser → `serve --web`; claude children → same process `/mcp` | `/mcp` bearer token regenerated each start and written to `mcp-config.json`. Change listener on. |
| Docker compose | `postgres` container + `artex` container (`serve --listen :9400 --web --proxy :8788`) | Ports published on host `127.0.0.1` only. `:9400` is non-loopback inside the container, so web auth is forced. `~/.claude` mounted for the claude CLI. |
| Eval run | eval-runner → PG (creates engagement, scores); N claude instances each spawning `serve --stdio`, or one `serve --listen` with per-instance identities | `eval/README.md`. Instances run claude with `--dangerously-skip-permissions`. |

## Control flow (who starts whom)

```mermaid
flowchart TD
    OP[Operator] --> CC[Claude Code]
    OP --> SRV[artex-cc serve --web or --listen]
    OP --> EVR[eval-runner]
    OP --> DOCKER[docker compose]
    DOCKER --> ENT[docker-entrypoint.sh]
    ENT -->|first run| INIT[artex-cc init]
    ENT --> SRV
    CC -->|MCP config command| STDIO[artex-cc serve --stdio]
    SRV --> PROXYG[proxy goroutine]
    SRV --> LIS[ListenChanges goroutine]
    SRV --> RUNNER[chat Runner]
    RUNNER --> CLAUDE[claude -p per conversation]
    STDIO --> PLUG[plugin processes]
    SRV --> PLUG
    STDIO --> SHC[sh -c]
    SRV --> SHC
    EVR --> CLI2[claude instances]
    CLI2 --> STDIO
    EVR --> SRV
```

## Channels

| Channel | Protocol | Direction | Auth / protection | Code |
|---|---|---|---|---|
| MCP stdio | JSON-RPC over pipes | Claude Code ↔ serve | process ownership only | `mcpserver/transport_stdio.go` |
| MCP HTTP `/mcp` | Streamable HTTP | client → serve | optional/forced bearer, optional identity, loopback Host check | `main.go:bearerAuth`, `mcpserver/identity.go` |
| REST `/api/*` | JSON over HTTP | browser → serve | session cookie when auth required, same-origin writes | `api/api.go:Handler`, `api/auth.go`, `api/security.go` |
| SSE `/api/events`, `/api/conversations/{id}/stream`, `/api/logs/stream` | `text/event-stream` | serve → browser | as REST | `api/events.go`, `api/chat.go`, `api/logs.go` |
| claude child stdio | stream-json lines | Runner ↔ claude | process ownership | `api/chat_runner.go` |
| PostgreSQL | pgx, pool max 32 conns | serve → PG | DSN credentials | `store/store.go:Open` |
| `LISTEN/NOTIFY artex_changes` | PG async notify | serve ↔ serve | DSN credentials | `store/notify.go` |
| Plugin stdio | one JSON in, one JSON out | serve ↔ plugin | none (any executable in the plugin dir runs) | `plugin/exec.go` |
| Proxy | HTTP/HTTPS MITM | client → proxy → target | none on the listener (inferred: go-mitmproxy has no auth configured) | `traffic/traffic.go:Open` |
| Data dir files | filesystem | many | file modes 0600/0700/0711 | `config/datadir.go`, `internal/fsperm` |

## Internal vs external boundary

| Internal (ARTEX code, same host) | External (not controlled by ARTEX) |
|---|---|
| `artex-cc` processes, data dir, traffic index, evidence, embedded web assets | PostgreSQL server, Claude Code, claude CLI and the Anthropic API behind it, plugin executables (third-party code run with full serve environment), pentest targets, the browser, scanner binaries whose output is ingested |

Cross-boundary data that ARTEX does not sanitize before it reaches the model: target HTTP content (traffic tools), command output (`capture_command_output` preview), plugin text output, scanner output. Details: /docs/security/TRUST_BOUNDARIES.md.

## Dormant components

Code exists in `traffic/` and `egress/` but no production path in `cmd/artex-cc` starts it:

| Component | Code | Starter |
|---|---|---|
| Rewrite rules / tamper hooks | `traffic/rewrite_flow.go`, `traffic/rewrite_hooks.go`, `traffic/hookvm` | `SetRewriteRules`, `SetTamperHooks` have no non-test caller |
| Upstream egress proxy | `traffic/traffic.go:SetUpstreamProxy` | no non-test caller |
| SOCKS5 TCP/UDP capture | `traffic/socks5*.go` | no non-test caller |
| Linux transparent TCP | `traffic/transparent*.go:StartTransparentTCP` | no non-test caller |
| Egress governor | `egress/` | not imported by any production package |

## Known gaps / uncertainties

- Whether two `serve` processes with `--proxy` on different ports but one `--data` corrupt the shared SQLite index was not tested. WAL + `busy_timeout` allow concurrent writers, but exchange IDs can collide (see /docs/architecture/DATA_CONTRACTS.md).
- The claude child's `/mcp` URL is always `http://127.0.0.1:<port>/mcp` (`api/chat_runner.go:138`). With `--listen` bound to a specific non-loopback IP, the child cannot connect (inferred).
- Plugins, `sh -c` commands and claude children inherit the full serve environment (`cmd.Env` unset in `plugin/exec.go` and `tools/evidence_tools.go`; `os.Environ()` in `api/chat_runner.go:317`), including `ARTEX_PG`, `ARTEX_CREDENTIAL_KEY` and `ARTEX_MCP_TOKEN` when set.
- The proxy listener has no authentication. Anyone who can reach the port can relay through it and fill the traffic index (inferred from `traffic.Open` options).
- Network egress of the claude CLI (Anthropic API endpoint, telemetry) is outside this repo and not documented here.
