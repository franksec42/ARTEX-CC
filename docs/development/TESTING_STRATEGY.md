# Testing Strategy

Parent document: /CLAUDE.md
Related documents:
- /docs/development/LOCAL_DEVELOPMENT.md
- /docs/development/SAFE_CHANGE_ZONES.md
- /docs/operations/DEPLOYMENT.md
- /eval/README.md
- /docs/EVAL_PLAN.md
- /docs/MULTI_AGENT_EVAL_PLAN.md
- /docs/HTB_TEST_PLAN.md

Read this when:
- You add or change code and need to know which tests cover it and how to run them.
- A CI job fails and you need to know what it checks.
- You want to know what is not tested before you rely on it.

Purpose:
- Inventory every test layer, how each is gated, what CI runs, and what the tests reveal about intended behavior.
- Name the gaps.

Scope:
- Includes: Go unit tests and mocks, PostgreSQL store tests, `cmd/` tests, web unit/e2e tests, screenshot scripts, eval harness, CI jobs, gaps.
- Excludes: environment setup (see /docs/development/LOCAL_DEVELOPMENT.md); CI and release pipeline mechanics beyond test jobs (see /docs/operations/DEPLOYMENT.md); eval scenario authoring (see /eval/README.md).

## Test layers at a glance

| Layer | Location | Needs | Run with | In CI |
|---|---|---|---|---|
| Go unit tests | `*_test.go` in every Go package | Nothing | `go test ./...` | Yes (`build-and-test`) |
| Tool tests with mocks | `tools/*_test.go` | Nothing | `go test ./tools/...` | Yes |
| Store integration tests | `store/*_test.go`, `api/hints_test.go` | PostgreSQL via `ARTEX_TEST_PG` | `ARTEX_TEST_PG=… go test ./store/...` | Yes (`store-tests`, Postgres 16 service) |
| CLI tests | `cmd/artex-cc/*_test.go` | Nothing; some re-exec the test binary | `go test ./cmd/...` | Yes |
| MCP transport tests | `mcpserver/*_test.go` | Nothing (httptest) | `go test ./mcpserver/...` | Yes |
| Eval runner unit tests | `eval/cmd/eval-runner/*_test.go` | Nothing (fixture `testdata/claude-stream.jsonl`) | `go test ./eval/...` | Yes (part of `./...`) |
| Web type-check | `web/` | Node | `make lint` | Yes |
| Web unit tests | `web/src/**/__tests__/*.test.ts(x)` (8 files) | Node | `cd web && npm test` | **No** |
| Web lint | `web/` | Node | `cd web && npm run lint` (oxlint) | **No** |
| Web e2e smoke | `web/e2e/smoke.spec.ts` | Docker, Playwright Chromium | `scripts/web-e2e/run.sh` | **No** |
| Web demo e2e | `web/e2e/demo/demo.spec.ts` | Playwright | `cd web && npm run test:e2e:demo` | **No** |
| Screenshots / demo video | `scripts/web-screenshots/` | Docker, python3, ffmpeg, Playwright | `scripts/web-screenshots/run.sh` | **No** (manual asset generation) |
| Eval harness | `eval/` | Docker targets, `claude` CLI, API spend | `go run ./eval/cmd/eval-runner …` | **No** |
| Vulnerability scan | whole module | Network | govulncheck | Yes (`govulncheck`) |
| Cross-compile | whole module | Nothing | `GOOS/GOARCH go build && go vet` | Yes (5 targets, `CGO_ENABLED=0`) |

Test file counts per package (Go): store 43, tools 22, api 19, traffic 16, mcpserver 14, cmd/artex-cc 9, config 5, plugin 5, eval-runner 4, traffic/rewrite 3, evidence 2, enrich 2, egress 2, traffic/hookvm 2, identity 1, report 1, ingest 1, internal/fsperm 0.

## Go unit tests and mocks

### `mockStore` and per-file mocks

- `tools/tools_test.go:11` defines `type mockStore struct{}` with about 60 methods returning canned zero or success values. `var _ Store = (*mockStore)(nil)` (`tools/tools_test.go:266`) makes the build fail when `tools.Store` (`tools/deps.go`) gains a method the mock lacks.
- Each tool test file embeds `mockStore` in its own struct and overrides only what it needs: `assetMockStore`, `findingMockStore`, `credentialMockStore`, `intentMockStore`, `evidenceMockStore`, `scopeMockStore`, and so on.
- `tools/integration_test.go:13` defines `statefulMock`, an in-memory Store that keeps assets, findings, nodes and edges across calls. It runs multi-tool workflows without a database.
- Rule from /AGENTS.md: adding a Store method means updating the interface, `store.Store`, and `mockStore`. The compile-time assertions enforce two of the three; nothing checks that the mock's canned behavior is realistic.

Consequence: tool tests prove argument parsing, validation and result shape. They do **not** prove SQL, scope matching, or encryption. Those live only in store tests that need PostgreSQL.

### Store integration tests

- Gate: `testDB(t)` in `store/store_test.go:23` skips when `ARTEX_TEST_PG` is empty. Same pattern in `store/target_change_case_db_test.go` and `api/hints_test.go`.
- One shared `*Store` per test binary (`sync.Once`). Tests run in parallel and create their own tasks; there is no per-test schema or truncation. Use a throwaway database.
- `go test ./...` without the variable passes and silently skips all DB coverage. A green local run says nothing about the store.
- Pure store tests that need no DB: migration loading and naming (`store/migration_test.go`), DSN redaction (`store/dsn_test.go`), crypto (`store/crypto_test.go`), and other `*_test.go` files without the `_db_` infix. The `_db_test.go` naming is a convention, not a gate; the gate is the `testDB` call.

### `cmd/artex-cc` tests

| File | What it enforces |
|---|---|
| `cmd_coverage_test.go` | DSN resolution order (flag over `ARTEX_PG`), version output (plain and JSON), completion scripts contain the subcommands `serve init health version completion` and the flags `--pg --data`, health-check text on schema failure, CA generation is valid PEM and idempotent, build vars exist. **`TestServeFlagParsing`, `TestInitFlagParsing`, `TestHealthFlagParsing`, `TestVersionFlagParsing` declare their own `flag.FlagSet` and parse it.** They test the standard library, not `cmdServe`. Renaming or removing a real `serve` flag does not fail them. |
| `main_cov_test.go` | `envEnabled`, `isLoopbackAddr` cases, `bearerAuth` accept/reject/missing, `init --dry-run` text and JSON, existing config and CA handling. Re-execs the test binary via `ARTEX_TEST_INIT_ARGS`. |
| `listen_auth_test.go` | Non-loopback `--listen` requires `ARTEX_MCP_TOKEN`; bearer applied on plain listen. |
| `require_identity_test.go` | `--require-identity` rejected with `--stdio`; env parsing. Re-execs via `ARTEX_TEST_SERVE_ARGS`. |
| `identity_test.go`, `identity_mount_test.go` | `identity issue/rotate/show`; identity middleware mounted on `/mcp`. |
| `web_handler_test.go` | Routing of `/mcp`, `/api/`, `/` and the Host check. |
| `health_test.go`, `tools_test.go` | `health` and `tools` subcommands output. |

### Other notable Go tests

- `mcpserver/catalog_test.go`: `TestCatalogCount` hard-codes **65** tools. Adding or removing a tool fails it on purpose, with a message to update docs. It also checks unique names, known categories, non-empty descriptions, and object schemas.
- `mcpserver/session_leak_test.go`: `list_sessions` output cannot be replayed to steal another session's claim; debug logs omit raw session IDs.
- `mcpserver/identity_http_test.go`, `require_identity_http_test.go`, `claim_http_test.go`: identity header handling and claim ownership over real HTTP.
- `api/security_test.go`: cross-origin writes refused, security headers present. `api/auth_test.go`: password init with setup token, login, session.
- `tools/evidence_tools_test.go`: `capture_command_output` validation and the `commandRefusal` denylist (this branch adds cases).
- `tools/require_identity_test.go`, `tools/intent_tools_test.go`: assert that `start_intent`'s description text mentions the identity requirement and lease. These are the only tests that check tool description content.

## Web tests

- Vitest config: `web/vitest.config.ts` (jsdom, globals, setup `src/test-setup.ts`, excludes `e2e/`).
- 8 unit test files under `web/src/**/__tests__/`, covering hooks (`useSSERefresh`, `useUnreadFindings`, `useDocumentTitle`), `lib/utils`, and pages such as `RunningIntents`.
- Playwright smoke (`web/e2e/smoke.spec.ts`): dashboard loads, sidebar navigation, findings page, graph page, 404 route, command palette (Ctrl+K), dark mode. Default target is the Vite dev server (`web/playwright.config.ts`); with `E2E_BASE_URL` it logs in via `web/e2e/login.setup.ts`.
- `scripts/web-e2e/run.sh` builds a throwaway Docker stack from the checkout (`scripts/web-e2e/compose.yml`, port 19410), scrapes the setup token from container logs with a 32-hex regex, and runs the smoke suite against it. This is the only automated test of the real auth flow plus embedded UI.
- `scripts/web-screenshots/run.sh` seeds a demo stack (`seed.py`, `demo_fixtures.py`, `target.py`) and regenerates `docs/screenshots/` and `docs/web-demo.*`. It is an asset generator, not a test.

## Eval harness

- Runner: `eval/cmd/eval-runner` (scenario YAML in `eval/scenarios/`, targets in `eval/docker-compose.yml` bound to 127.0.0.1: DVWA 8081, Juice Shop 8082, VulnApp 8083, Postgres 5433).
- It launches real `claude` processes with `--dangerously-skip-permissions --strict-mcp-config` (`eval/cmd/eval-runner/instances.go:296`), one or many instances, stdio or shared HTTP, optional per-instance identity and kill-after takeover tests.
- It scores findings against expected vulnerabilities, using the product's vulnclass normalizer (recent commit `e89c6b8`), and coordination metrics for multi-instance runs.
- It costs API money and runs real attacks against local vulnerable apps. It is not part of CI.
- Usage and flags: /eval/README.md. Design and pass criteria: /docs/EVAL_PLAN.md, /docs/MULTI_AGENT_EVAL_PLAN.md. Manual HackTheBox validation: /docs/HTB_TEST_PLAN.md.

## CI jobs

From `.github/workflows/ci.yml` (push and PR to `main`):

| Job | Steps |
|---|---|
| `lint` | golangci-lint v1.64.8 (`.golangci.yml`: errcheck, gosimple, govet, ineffassign, staticcheck, unused, gosec with exclusions). |
| `build-and-test` | `gofmt -s -l` empty, `go build ./...`, `go vet ./...`, `go test -coverprofile … ./...`, Codecov upload (flag `unit`, non-blocking), `npm ci && npx tsc -b --noEmit` in `web/`. |
| `govulncheck` | `golang/govulncheck-action` on `./...`. |
| `cross-compile` | Build and vet for darwin/amd64, darwin/arm64, windows/amd64, windows/arm64, linux/arm64 with `CGO_ENABLED=0`. |
| `store-tests` | Postgres 16 service; `go test ./store/...` with `ARTEX_TEST_PG`; Codecov upload (flag `store`). |

Codecov uploads use `fail_ci_if_error: false`, so a failed upload never fails CI. `codecov.yml` sets project status `auto` with 2% threshold and patch target 80%, and **ignores `cmd/`, `eval/`, `web/`, `docs/`, `scripts/`**. Whether those statuses block merges depends on branch protection, which is not in the repo. Because `cmd/` is ignored, `cmd/artex-cc/cmd_coverage_test.go` does not move the reported coverage at all.

Note: `store-tests` runs only `./store/...`. `api/hints_test.go` and the `cmd/artex-cc` tests that read `ARTEX_TEST_PG` skip in CI.

## What the tests reveal about expected behavior

- Scope: tools must refuse out-of-scope targets with an error result, not a Go error (`errResult`); an empty scope allows everything (store scope tests and `add_task_scope` description).
- Tool errors are returned as `Result` with an error flag, never as transport errors. Tests assert on result text.
- Identity: missing header is allowed; malformed or invalid header is a 400; with `--require-identity`, claims without identity fail with `ErrIdentityRequired`.
- Session IDs and identity tokens must never appear raw in logs.
- Migrations: loaded in numeric order, names match `NNNN_slug.sql`, checksums stable.
- Tool count is a documented number (65) that docs depend on.

## Gaps

| Gap | Impact |
|---|---|
| Web unit tests, oxlint and Playwright are not in CI. | UI regressions and broken auth flow can merge. |
| `cmd_coverage_test.go` flag tests test `flag`, not `cmdServe`/`cmdInit`. | Flag renames and default changes are untested. |
| No fuzz tests (`func Fuzz` absent). | Parsers that take hostile input are untested against fuzzed input: `ingest/` (nmap XML, nuclei, httpx, ffuf, masscan), HAR import (`traffic/har.go`), `import_engagement`, `commandRefusal`/`extractTargets`, `identity.parse`, `traffic/rewrite` and `traffic/hookvm`. |
| No tests of tool descriptions as prompts beyond `start_intent`. | Description edits change model behavior with no signal except the eval harness. |
| No prompt-injection tests. | Nothing checks how traffic content flows into tool results. |
| No test asserts that intercept rules or agent `allowed_tools` are enforced. | They are not enforced; see /docs/security/SECURITY_MODEL.md. |
| `capture_command_output` tests cover the denylist, not real sandboxing. | Bypasses (scheme-less numeric hosts, local commands next to an in-scope host) are by design untested. |
| `enrich_service` redirect scope is untested. | Redirects to out-of-scope hosts go unnoticed. |
| Store tests share one DB with no cleanup. | Order-dependent failures are possible on reused databases. |
| `internal/fsperm` has no tests of its own. | Covered indirectly by `config` and `traffic` tests only. |
| `egress` has tests but no callers. | Tests pass for code that never runs. |
| Eval harness is manual and costs money. | End-to-end agent behavior is unverified per PR. |

## Known gaps / uncertainties
- The exact content of each `web/src` unit test was not reviewed line by line.
- Whether Codecov status checks are required on `main` is set in GitHub branch protection, not in the repo.
- Whether `scripts/web-e2e/run.sh`'s setup-token regex can pick up another 32-hex string from the logs (for example a key ID) was not checked.
- Coverage numbers per package were not measured for this document.
