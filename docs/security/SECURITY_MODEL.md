# Security Model

Parent document: /CLAUDE.md
Related documents:
- /docs/security/TRUST_BOUNDARIES.md
- /docs/ai/MODEL_GUARDRAILS.md
- /docs/operations/RUNBOOK.md
- /docs/architecture/DATA_CONTRACTS.md
- /SECURITY.md (vulnerability disclosure policy)

Read this when:
- You change anything in `cmd/artex-cc/main.go` serve wiring, `api/auth.go`, `api/security.go`, `identity/`, `mcpserver/identity.go`, `store/crypto.go`, `store/credentials.go`, `config/datadir.go` or `internal/fsperm/`.
- You expose ARTEX beyond loopback, or run it on a shared host.
- You triage a security report against ARTEX itself.

Purpose:
- State who can call what, how they prove it, where secrets live, and which flows run code or leak secrets.
- State plainly where there is no control.

Scope:
- Includes: authentication (MCP bearer, web password, setup token, sessions), authorization, identity tokens, secrets handling, file permissions, trust assumptions, sensitive flows.
- Excludes: trust zone diagram and ingress/egress inventory (see /docs/security/TRUST_BOUNDARIES.md); scope enforcement and prompt-injection guardrails in depth (see /docs/ai/MODEL_GUARDRAILS.md); flags and env vars (see /docs/operations/RUNBOOK.md); disclosure process (see /SECURITY.md).

## Summary

- ARTEX is a **single-operator, local tool**. Every authenticated caller is fully trusted. There is no role model.
- Any caller that reaches `/mcp` can run shell commands on the operator's machine through `capture_command_output`. Treat `/mcp` access as equal to a local shell as the ARTEX user.
- Any caller that reaches the REST API (`/api/*`) can read every stored credential in plaintext and drive the `claude` CLI.
- The default loopback HTTP mode has **no authentication on `/mcp`** and, without `--auth`, **none on `/api/*`**. Loopback is the only control. On a multi-user host that is not a control.
- Scope enforcement is model-writable (`add_task_scope`) and defaults to allow-all. It is a safety rail against model mistakes, not a security boundary.

## Authentication

### Transport modes

| Mode | How selected | `/mcp` auth | `/api/*` auth | Source |
|---|---|---|---|---|
| stdio | `serve --stdio` | None. The parent process owns the pipe. | No REST API. | `cmd/artex-cc/main.go:446-451` |
| HTTP, loopback | default, `--listen localhost:9400` | None unless `ARTEX_MCP_TOKEN` is set. | No REST API. | `main.go:255-263`, `main.go:146` `mcpListenToken` |
| HTTP, non-loopback | `--listen 0.0.0.0:…` without `--web` | Bearer `ARTEX_MCP_TOKEN`. Startup fails without it. | No REST API. | `main.go:146-152`, `main.go:189` `listenMiddleware` |
| `--web`, loopback | `--web` | Bearer, random 32-byte token generated per start. | Password only with `--auth` / `ARTEX_AUTH`. | `main.go:404-415`, `main.go:183` `webMCPHandler` |
| `--web`, non-loopback | `--web --listen :9400` | Generated bearer token. | Password forced on. | `main.go:404` |

Notes:
- `isLoopbackAddr` (`main.go:120`) only accepts literal `localhost` and loopback IPs. A bare `:9400` or a hostname counts as exposed. Hostnames are not resolved.
- Under `--web`, `ARTEX_MCP_TOKEN` is ignored. The token is regenerated on every start and written to `<data>/mcp-config.json` (mode 0600, `api/chat_runner.go:115-146`). External MCP clients that use `--web` must re-read that file after each restart.

### `/mcp` bearer token

- `bearerAuth` (`main.go:162`) compares the full `Authorization` header with `subtle.ConstantTimeCompare`. Wrong or missing header: 401.
- One shared secret. No per-client tokens, no expiry, no revocation except restart (`--web`) or changing `ARTEX_MCP_TOKEN`.
- Middleware order under plain `--listen` (outermost first): `SecurityHeaders`, `loopbackHostOnly`, bearer, identity. `Serve` wraps in slice order, so the last appended runs first (`main.go:189-197`, `main.go:482-483`, `mcpserver/transport_http.go:33-36`).

### Web UI password (`--web`)

| Item | Behavior | Source |
|---|---|---|
| Storage | `<data>/auth.json`: bcrypt hash (default cost) + random 32-byte HMAC key. | `api/auth.go:24-27`, `api/auth.go:134` |
| First password | `POST /api/auth/init`. When auth is required, the body MUST carry the one-time setup token. | `api/auth.go:146-177` |
| Setup token | 16 random bytes, hex. Printed to **stderr** at startup (kept out of the `/api/logs` buffer). Cleared after a successful init. Not persisted: a restart issues a new one. | `api/auth.go:180-195`, `main.go:456-464` |
| Minimum length | 8 characters. No other policy. | `api/auth.go:21` |
| Session cookie | `artex-session` = `<unix expiry>.<HMAC-SHA256(expiry)>`. `HttpOnly`, `SameSite=Lax`, **no `Secure` flag**. TTL 7 days, renewed on every authenticated request. | `api/auth.go:54-91`, `api/auth.go:110` |
| Logout | Clears the cookie in the browser only. The server keeps no session list, so a copied cookie stays valid until expiry. | `api/auth.go:266` |
| Revoke all sessions | Change the password. `storeAuth` writes a new HMAC key, which invalidates every cookie. | `api/auth.go:197` |
| Brute force | No rate limit or lockout on `/api/auth/login`. bcrypt cost is the only throttle. | `api/auth.go:213` (no limiter found in `api/`) |
| Unauthenticated routes | `/api/auth/status`, `/api/auth/init`, `/api/auth/login`. | `api/auth.go:99-103` |

When auth is **not** required (loopback `--web` without `--auth`), `authMiddleware` passes everything and `/api/auth/init` needs no setup token.

### Browser-side protections

- `sameOriginWrites` (`api/security.go:27`) rejects non-GET requests whose `Sec-Fetch-Site` is `cross-site`/`same-site` or whose `Origin` host differs from `Host`. Requests with neither header pass: **non-browser local processes are not blocked**.
- `loopbackHostOnly` (`main.go:201`) returns 421 when a request arrives on a loopback socket with a non-loopback `Host`. This blocks DNS rebinding.
- `SecurityHeaders` (`api/security.go:12`): `nosniff`, `X-Frame-Options: DENY`, `frame-ancestors 'none'`, `Referrer-Policy: no-referrer`. No script-src CSP.
- Handler order: `loopbackHostOnly(SecurityHeaders(mux))`, and `/api/` is `sameOriginWrites(authMiddleware(routes))` (`main.go:212`, `api/api.go:99`).

## Authorization

There is **no authorization model**. Verified:
- No roles, scopes, or per-tool permissions exist in `api/`, `mcpserver/` or `tools/`.
- Every MCP caller can call every registered tool, including `capture_command_output`, `traffic_replay`, `list_task_credentials`, `traffic_clear`, `import_engagement`.
- Every logged-in web user can do everything the REST API offers, including writing the global system prompt (`PUT /api/llm/settings`), workspace files, skills, agent presets and MCP server entries.

### Controls that look like authorization but are not enforced

| Control | What it looks like | What the code does | Source |
|---|---|---|---|
| Intercept rules | Seeded rules "ask" for `Bash`, "deny" `mcp__artex__dismiss_finding`. | Stored and editable via REST. **Nothing evaluates them.** No code outside `api/intercept.go` reads `intercept_rules.json`, and nothing creates approvals. | `api/intercept.go:68-80` |
| Agent preset `allowed_tools` | Presets list e.g. `mcp__artex__*`, `Bash`, `Read`. | Stored only. The chat runner always passes `--allowedTools mcp__artex__*` and the preset name via `--agent`. | `api/agents.go:76-100`, `api/chat_runner.go:263-278` |
| Extra MCP servers | `POST /api/mcp/servers` stores stdio commands. | Stored in `mcp_servers.json`. The runner does not read it (`--strict-mcp-config` with only `artex`). If someone wires it in, the REST API becomes a direct command-execution endpoint. | `api/mcp_config.go:95-147` |
| Identity tokens | `X-Artex-Identity` | Attribution for intent claims only. Absent header passes. See below. | `mcpserver/identity.go:53-57` |

Do not describe any of these as security controls in UI or docs until they are enforced.

## Identity tokens

| Item | Behavior | Source |
|---|---|---|
| Format | `ai1.<base64 payload>.<HMAC-SHA256>`, domain-separated, max 2048 bytes. Claims: name, key ID, expiry. | `identity/identity.go:25-34` |
| Key | `<data>/identity.key`, 32 random bytes, created 0600 via temp file + link. Shared by every process on the same data dir. | `config/identitykey.go`, `config/labelkey.go:22-54` |
| TTL | Default 7 days, max 30 days, 60 s clock skew. | `identity/identity.go:26-31` |
| Names | `^[a-z0-9][a-z0-9._/-]{0,63}$`. Prefixes `chat/` and `eval/` are reserved for built-in issuers. | `identity/identity.go:44-63` |
| Issuers | `artex-cc identity issue|rotate|show` (`cmd/artex-cc/identity.go`); web chat mints `chat/<conversation id>` per conversation (`api/chat_runner.go:151`); eval runner mints `eval/…`. |
| Revocation | `identity rotate` replaces the key and invalidates every token. No per-token revocation. | `config/identitykey.go:25` |
| Verification | `IdentityMiddleware`: header absent → request continues anonymously; present but invalid → 400; valid → name stored in context. | `mcpserver/identity.go:46-81` |
| Enforcement | Only intent claims check it, and only with `--require-identity` (`tools/claim.go:45-70`). `--require-identity` is rejected with `--stdio` (`main.go:105-117`). |
| Logging | Tokens and MCP session IDs are redacted from transport logs. | `mcpserver/redact_log.go` |

Identity is **attribution, not authentication**. Anyone who can read `identity.key` can mint any name. Anyone who reaches `/mcp` without a token still gets full tool access; they just cannot claim intents when `--require-identity` is on.

## Secrets handling

| Secret | Where it lives | Protection | Source |
|---|---|---|---|
| Target credentials (`task_credentials.password`) | PostgreSQL | AES-256-GCM with random nonce, stored as `enc:<hex>`, **only when `ARTEX_CREDENTIAL_KEY` is set**. Otherwise plaintext with a startup warning. | `store/crypto.go`, `store/credentials.go:45-52`, `main.go:303-312` |
| `ARTEX_CREDENTIAL_KEY` | Process env | Must be 64 hex chars. Invalid key aborts startup. | `store/crypto.go` `ParseCredentialKey` |
| PostgreSQL DSN password | `--pg` / `ARTEX_PG` | Masked as `***` in `init` output and dry-run JSON. | `store/dsn.go` `RedactDSN`, `main.go:628`, `main.go:694` |
| `/mcp` bearer (web) | `<data>/mcp-config.json`, `<data>/chat-mcp/<id>.json` | Files 0600, dir 0700. | `api/chat_runner.go:115-182` |
| Web password hash + HMAC key | `<data>/auth.json` | 0600 via `FileStore`. | `api/filestore.go:61-65` |
| Identity / owner-label keys | `<data>/identity.key`, `<data>/owner-label.key` | 0600. | `config/labelkey.go` |
| Proxy CA private key | `<data>/traffic/_ca/mitmproxy-ca.pem` | Chmod 0600 after go-mitmproxy writes it. | `traffic/traffic.go:375-380` |
| Captured traffic (cookies, auth headers, bodies) | `<data>/traffic/` file tree + SQLite index | 0600/0700. **No redaction** by design. | `traffic/traffic.go:1-4`, `traffic/traffic.go:929-935` |
| Evidence | `<data>/evidence/` | 0600/0700. | `evidence/evidence.go:88-128` |

Encryption gaps:
- Enabling the key later does **not** re-encrypt existing plaintext rows. Rows written before stay plaintext (`store/credentials.go:82` only decrypts values with the `enc:` prefix).
- Running without the key against a database that holds `enc:` rows returns the raw `enc:<hex>` string as the password. Running with the wrong key fails the whole list with a decrypt error.
- Decryption happens on every read. `list_task_credentials` (`tools/credential_tools.go:58`) returns plaintext passwords to the model, and `GET /api/credentials` (`api/credentials.go`) returns them to the browser. Encryption protects the database at rest only.
- `ARTEX_CREDENTIAL_KEY` and `ARTEX_PG` are inherited by every child process: `capture_command_output` shells, plugins, and the `claude` CLI (no `cmd.Env` set in `tools/evidence_tools.go:261` or `plugin/exec.go`; the runner appends to `os.Environ()` at `api/chat_runner.go:317`). A command like `curl https://in-scope.example; env` passes the scope check and prints both to the model.

### File permissions

- `config.PrepareDataDir` (`config/datadir.go:49`) creates a missing data dir with 0711 so other users can reach the public CA cert only.
- On the first start after an upgrade, it strips group/other bits from known ARTEX paths (`ownedPaths`, `config/datadir.go:34-41`) using `fsperm.Tighten`, then writes `.perms-tightened`. It touches only ARTEX-owned names because `--data` defaults to the working directory.
- `traffic/` tightens its own tree once (`fsperm.TightenOnce`, `traffic/traffic.go:332`), skipping `_ca`.
- `fsperm.Tighten` skips symlinks and special files (`internal/fsperm/fsperm.go:38`).
- An existing data dir keeps its own mode. If you point `--data` at a world-readable directory, ARTEX does not fix it.
- `.golangci.yml` still excludes gosec G306 with the comment "evidence/report files are intentionally world-readable". That comment is stale: evidence is written 0600.

## Trust assumptions

ARTEX is secure only if all of these hold. None are enforced in code.

1. One operator per data directory and per database. Every MCP client, web user and local process that can reach the listener acts as that operator.
2. The host is single-user, or the operator sets `ARTEX_MCP_TOKEN` and `--auth` even on loopback.
3. The model is semi-trusted. It can widen scope (`add_task_scope`), run shell (`capture_command_output`), and read credentials. Prompt injection from target content can steer it (see /docs/security/TRUST_BOUNDARIES.md).
4. The plugin directory (`~/.artex/plugins`) is writable only by the operator. Every executable in it runs at startup.
5. PostgreSQL is reachable only by the operator. The DB holds plaintext credentials unless the key is set.
6. The `claude` binary on `PATH` (or `--claude-bin`) is the real CLI.

## Sensitive flows

| Flow | What runs | Controls | Residual risk | Source |
|---|---|---|---|---|
| `capture_command_output` | `sh -c <model string>` as the ARTEX user, 30 s timeout, inherited env and cwd. | Must name at least one in-scope host; every extracted host must be in scope; regex denylist refuses expansion, `eval`, `xargs`, nested shells, inline interpreters, base64/xxd decode, numeric URL hosts. | Not a sandbox. Any local command runs if the string also names an in-scope host. Loopback IPs are skipped by target extraction. Scheme-less integer hosts (`curl 134744072`) pass. With no scope rules, every host is in scope. | `tools/evidence_tools.go:200-298`, `:354-376` |
| Plugins | Every executable file in the plugin dir runs with `--manifest` at startup, then with JSON on stdin per call. 5 min timeout. | Executable bit only. `--no-plugins` disables. | No signature, owner or mode check. Inherited env. ARTEX does not enforce scope on plugin egress; plugins get the scope list and must self-enforce. Results go back through registry tools, which do scope-check inserts. | `plugin/discovery.go:26-72`, `plugin/exec.go:61`, `plugin/context.go` |
| Web chat runner | `claude -p … --strict-mcp-config --allowedTools mcp__artex__*` in `<data>` as cwd. | Only ARTEX MCP tools are pre-allowed. `-p` mode cannot prompt for others. | ARTEX tools include shell (`capture_command_output`). The global system prompt and agent are REST-writable. Inherited env. | `api/chat_runner.go:212-330` |
| `traffic_replay` | HTTP request through the recording proxy with model-chosen URL, method, headers, body. | `IsInScope` on the final URL. Redirects not followed. | Scope skipped when `store` is nil (tests only). Model-chosen headers are sent unchanged. | `tools/traffic_tools.go:253-350`, `traffic/replay.go:316-341` |
| `enrich_service` | Direct HTTP GET from ARTEX, `InsecureSkipVerify`, follows up to 5 redirects. | Initial host scope-checked. | **Redirect targets are not scope-checked**, and the request bypasses the proxy. An in-scope host can redirect ARTEX to an internal address. | `tools/enrich_tools.go:154`, `enrich/enrich.go:174-190` |
| Credential tools | `list_task_credentials` and `GET /api/credentials` return plaintext. | None beyond transport auth. | Secrets enter model context and the Anthropic API transcript. | `tools/credential_tools.go:58-75`, `api/credentials.go` |
| Recording proxy | MITM of all traffic sent to it. | None. No proxy auth. | `--proxy :8788` binds **all interfaces** (go-mitmproxy binds `Options.Addr` as given; only `ProxyAddr()` maps `:port` to 127.0.0.1 for clients). Anyone on the network can use it as an open proxy that records into the engagement. | `traffic/traffic.go:367`, `traffic/traffic.go:531-538` |
| Eval runner | `claude --print --dangerously-skip-permissions`. | `--strict-mcp-config`. | The model has unrestricted Bash. Run it only against the bundled local targets. | `eval/cmd/eval-runner/instances.go:296-309` |

## Mandatory rules for changes

- Any new tool that executes processes, opens sockets, or reads files MUST scope-check its target with `Store.IsInScope` and MUST document the check in its description.
- New REST routes MUST be registered inside `api.Handler()` so `sameOriginWrites` and `authMiddleware` wrap them (`api/api.go:76-100`). Do not mount handlers on the top-level mux in `main.go`.
- New secret files in the data dir MUST be written 0600 and MUST be added to `artexPaths`/`ownedPaths` in `config/datadir.go`.
- Do not log secrets. Use the stderr-direct pattern for one-time tokens (`main.go:461-463`).
- Do not add a second bearer comparison. Reuse `bearerAuth`.

## Known gaps / uncertainties
- No authorization model, no per-client MCP credentials, no audit log of who called which tool beyond the activity log and identity name.
- Intercept rules, agent preset `allowed_tools`, and stored extra MCP servers are UI-only. Verified by grep: no reader outside their own handlers.
- Login has no rate limit. Session cookie lacks `Secure`. Logout does not revoke server-side.
- Loopback `/mcp` without `ARTEX_MCP_TOKEN` grants shell to any local user via `capture_command_output`. Inferred from code paths. Not exploited in a test.
- Whether a request through the open recording proxy to `127.0.0.1:9400` reaches the unauthenticated loopback REST API is **inferred**, not tested. If true, a network peer can reach `/api/*` when `--web` runs without `--auth`.
- Whether `traffic_replay` honors a model-supplied `Host` header that differs from the scope-checked URL was not verified.
- `--debug` logging of tool arguments (which can contain passwords from `save_task_credential`) was not audited.
- The `egress` package (rate governor, `ARTEX_NOISE_PROFILE`, `ARTEX_TARGET_USER_AGENT`) is not imported by any other package. Those env vars have no effect today.
