# Ideas Batch — hitl-cli (Batch 577)

## IDEA-703: Mask OAuth Secrets, Authorization Codes, and Protocol Dumps in `OAuthDynamicClient` Output
- **Category**: Security
- **Problem**: `OAuthDynamicClient._register_client()` in `hitl_cli/auth.py` echoes `json.dumps(response_data, indent=2)` (exposing any `client_secret` or registration access token in plaintext) before masking `client_secret` afterward, and `_build_authorization_url()` / `_exchange_authorization_code()` unconditionally print HTTP response headers, PKCE `state`, and authorization code prefixes via `typer.echo()`.
- **Proposed Solution**: Redact `client_secret`, `registration_access_token`, `access_token`, `refresh_token`, and authorization `code` fields in all CLI output helpers, and gate verbose HTTP protocol/header dumps behind `HITL_LOG_LEVEL=DEBUG` or `--verbose`. Print only concise onboarding status lines and the authorization URL fallback during normal `hitl-cli login` runs.
- **Business Value**: Prevents accidental leakage of OAuth client secrets and authorization codes in terminal scrollback, screen shares, and CI logs.
- **Effort Estimate**: S

---

## IDEA-704: Clock-Skew Leeway, Timeout Hardening, and Re-Login Recovery in OAuth Token Lifecycle
- **Category**: Tech Debt
- **Problem**: `is_oauth_token_expired()` in `hitl_cli/auth.py` compares `int(time.time()) >= int(token_data['expires_at'])` with zero leeway buffer, `refresh_oauth_token()` uses httpx's default 5-second timeout, and `hitl-cli login` prints `"✅ Already logged in!"` even when stored tokens are expired without a `refresh_token` or malformed.
- **Proposed Solution**: Add a configurable 60-second expiry leeway to `is_oauth_token_expired()`, enforce a 30-second timeout on `refresh_oauth_token()`, and add a `--force` flag plus token-health validation in `hitl-cli login` so expired/unrefreshable sessions proceed cleanly to re-authentication. Centralize `get_valid_oauth_token()` in `hitl_cli/auth.py` to preserve rotated `refresh_token` values across all callers.
- **Business Value**: Eliminates boundary-second 401 failures and stuck `"Already logged in!"` states without forcing users to run `hitl-cli logout` manually.
- **Effort Estimate**: S

---

## IDEA-705: Verified Key Registration & Re-Sync on Login in `crypto.ensure_agent_keypair()`
- **Category**: Security
- **Problem**: `ensure_agent_keypair()` in `hitl_cli/crypto.py` only calls `register_public_key_with_backend()` when `agent.key` is newly generated (`FileNotFoundError`), silently skipping server registration whenever an existing keypair is found on disk—so a prior transient registration failure or account switch leaves `hitl-cli login` printing `"✅ E2EE keys generated and registered with server"` while the backend lacks the active public key.
- **Proposed Solution**: Add an explicit `verify_registration: bool = False` option to `ensure_agent_keypair()` (enabled during `hitl-cli login`) and persist registration metadata (`registered_agent_id`, `registered_server`) alongside the keypair so stale or unconfirmed keys are re-registered automatically. Propagate `False` registration results with an actionable warning in `hitl_cli/main.py` instead of reporting unconditional success.
- **Business Value**: Prevents silent E2EE encryption and decryption failures caused by unregistered or stale agent public keys after account changes or initial network blips.
- **Effort Estimate**: S

---

## IDEA-706: Interactive Quick-Action `--choice` Support in `notify-completion` & Stop Hook
- **Category**: Feature
- **Problem**: `hitl-cli notify-completion`, `HITL.notify_completion()`, `ApiClient.notify_task_completion*`, and `MCPClient.notify_task_completion*` accept only `--summary` with no `--choice` option, forcing mobile reviewers in `review_and_continue` sessions to manually type `"YOU ARE DONE"` verbatim on a phone keyboard after every agent turn.
- **Proposed Solution**: Add repeatable `--choice` options to `notify-completion` in `hitl_cli/main.py` and forward `choices` consistently across `sdk.py`, `api_client.py`, and `mcp_client.py` (including E2EE payloads). Update `hitl_cli/hooks/review_and_continue.py` to attach configurable quick-reply choices via `HITL_REVIEW_CHOICES` (e.g., `"YOU ARE DONE,Run tests and verify,Explain changes"`).
- **Business Value**: Replaces repetitive mobile typing with one-tap approvals during autonomous coding review loops, accelerating developer response times.
- **Effort Estimate**: S

---

## IDEA-707: Empty-Response, Missing-Transcript & Stop-Phrase Normalization Guard in `review_and_continue` Hook
- **Category**: UX
- **Problem**: `hitl_cli/hooks/review_and_continue.py` allows stopping only on exact case-sensitive `user_response == "YOU ARE DONE"`, so empty/blank outputs from `_extract_human_response()` or natural replies like `"you are done"` fall into the `else:` branch and emit `{"decision": "block", "reason": ""}`; meanwhile, missing-transcript error strings (`"Error: Transcript file not found."`) are forwarded directly to `notify-completion` for a 15-minute mobile wait.
- **Proposed Solution**: Guard `review_and_continue.py` against empty/whitespace-only `user_response` values and transcript-read sentinel errors (exiting cleanly with a `stderr` warning rather than blocking with an empty reason), and normalize stop-phrase matching (whitespace-trimmed, case-insensitive, plus configurable `HITL_STOP_PHRASES`). Add regression tests in `tests/hooks/test_review_and_continue.py` covering blank outputs, lowercase stop replies, and missing transcripts.
- **Business Value**: Prevents autonomous Claude Code and Antigravity sessions from entering token-wasting loops on blank replies or unreadable transcripts.
- **Effort Estimate**: S

---

## IDEA-708: Bounded Timeout, `turn-id` Metadata, and Payload Truncation in `hitl-codex-notify`
- **Category**: Performance
- **Problem**: `hitl_cli/hooks/codex_notify.py` executes `subprocess.run(["hitl-cli", "notify", "--message", message], ...)` with no `timeout=` argument—allowing a stalled network call to block Codex CLI indefinitely—and omits `turn-id` from `format_notification_message()` while forwarding unbounded `input-messages` and `last-assistant-message` strings that can exceed OS `ARG_MAX` or mobile push limits.
- **Proposed Solution**: Enforce a bounded `timeout` (default 15 seconds, configurable via `HITL_CODEX_NOTIFY_TIMEOUT`) with explicit `TimeoutExpired` handling in `codex_notify.py`, include `turn-id` in the formatted turn summary, and truncate oversized `input-messages` and `last-assistant-message` fields cleanly to configurable character budgets before dispatching.
- **Business Value**: Keeps Codex CLI responsive after every turn during relay latency spikes and prevents oversized turn summaries from failing delivery.
- **Effort Estimate**: S

---

## IDEA-709: Real Response Propagation in `notify_human()` & Typed `inspect.Signature` Synthesis in `proxy_handler_v2.py`
- **Category**: Tech Debt
- **Problem**: In `hitl_cli/proxy_handler_v2.py`, `notify_human()` discards the return value of `backend_client.call_tool("notify_human_e2ee", ...)` and hardcodes `"Notification sent successfully"` even when the backend returns an error, while dynamic pass-through tools wrap `async def pass_through_tool(**kwargs)`—causing FastMCP to publish opaque `kwargs` schemas that hide real parameter names and required fields from LLM clients.
- **Proposed Solution**: Inspect and return the actual backend confirmation or error payload in `notify_human()` instead of a hardcoded string, and synthesize typed `inspect.Signature` parameter objects from each backend tool's JSON `inputSchema` (`properties`, `required`, types) when registering pass-through tools in FastMCP.
- **Business Value**: Exposes accurate parameter schemas to MCP-connected LLMs and stops the proxy from falsely reporting notification success on relay failures.
- **Effort Estimate**: M

---

## IDEA-710: Per-Session `--agent-name` / `--agent-id` Binding in `hitl-cli proxy`
- **Category**: Integration
- **Problem**: `hitl-cli proxy <backend_url>` in `hitl_cli/main.py` accepts no `--agent-name` or `--agent-id` option, and `create_fastmcp_proxy_server()` in `hitl_cli/proxy_handler_v2.py` omits agent identity from `request_human_input` and `notify_human` payloads, making concurrent MCP proxy sessions (such as Cursor, Claude Desktop, and parallel worktrees) indistinguishable in the mobile app.
- **Proposed Solution**: Add `--agent-name` and `--agent-id` options (with `HITL_AGENT_NAME` / `HITL_AGENT_ID` environment fallbacks) to `hitl-cli proxy` and `create_fastmcp_proxy_server()`, injecting default agent attribution into encrypted E2EE payloads and pass-through tool calls whenever the LLM does not specify one.
- **Business Value**: Gives developers clear per-workspace and per-IDE attribution on their phone when running multiple concurrent MCP agent sessions.
- **Effort Estimate**: S

---

## IDEA-711: OAuth Dynamic Client Reuse (`--re-register`) & Automatic `invalid_client` Recovery
- **Category**: Performance
- **Problem**: Every `hitl-cli login` invocation unconditionally calls `POST /api/v1/oauth/register` via `OAuthDynamicClient._register_client()`, creating orphaned RFC 7591 client records on the relay server on every re-login, while `MCPClient._get_oauth_token()` fails permanently without clearing stale `oauth_client.json` if the server returns `invalid_client` on token refresh.
- **Proposed Solution**: Reuse existing `oauth_client.json` during `hitl-cli login` when the client name and active server match (adding a `--re-register` opt-out flag), and detect HTTP 400/401 `invalid_client` responses during `refresh_oauth_token()` to clear invalid client state with an actionable prompt to re-authenticate cleanly.
- **Business Value**: Prevents orphaned dynamic OAuth client growth on the relay backend and streamlines recovery when client registrations are revoked.
- **Effort Estimate**: S

---

## IDEA-712: Strict `Content-Type` & Non-JSON Response Guard in `ApiClient._handle_response()`
- **Category**: Tech Debt
- **Problem**: `ApiClient._handle_response()` in `hitl_cli/api_client.py` catches all `json.JSONDecodeError` exceptions on HTTP 2xx responses and returns `{"status": "success"}`, causing downstream callers expecting lists or encrypted envelopes (such as `agents list`, `request_human_input`, or `request_human_input_e2ee`) to misinterpret captive-portal HTML or gateway pages and crash with `AttributeError` or `KeyError`.
- **Proposed Solution**: Check HTTP `204 No Content` and `Content-Type` headers explicitly in `_handle_response()`, returning `{}` only for expected empty responses and raising a descriptive error (with status code, content-type, and truncated body preview) whenever a non-JSON payload is returned for a JSON API endpoint. Add unit tests in `tests/core/test_api_client.py` for HTML 200 and 204 responses.
- **Business Value**: Surfaces proxy, captive-portal, and CDN misroutings immediately with clear diagnostics instead of cryptic downstream `AttributeError` crashes.
- **Effort Estimate**: S

---

## IDEA-713: `MCPClient.validate_agent_exists()` TTL Cache & Error-Distinguishing Lookup
- **Category**: Performance
- **Problem**: `MCPClient.validate_agent_exists()` in `hitl_cli/mcp_client.py` fetches the entire `GET /api/v1/agents` list on every `request`, `notify`, or `notify-completion` call with `--agent-id`, catches all non-`typer.Exit` exceptions as `False` (`"Agent does not exist"`), and leaves `self._mcp_token_cache` as unused dead state in `MCPClient.__init__()`.
- **Proposed Solution**: Replace the unused `_mcp_token_cache` with a short-TTL verified-agent cache in `MCPClient`, add a `GET /api/v1/agents/{agent_id}` fast-path with list fallback, and propagate genuine network/auth failures instead of masking transient outages as `"Agent does not exist"`.
- **Business Value**: Halves per-request round-trip latency for explicit `--agent-id` calls and stops transient relay errors from presenting as missing-agent errors.
- **Effort Estimate**: S

---

## IDEA-714: Date-Boundary & Pagination Fix plus Subprocess Timeouts in `hitl-daily-report`
- **Category**: UX
- **Problem**: `_generate_report()` in `hitl_cli/main.py` passes `merged:>{start_date}` and `closed:>{start_date}` to `gh` (which in GitHub search excludes all activity on `start_date` itself, disagreeing with `git log --since={start_date}`), relies on `gh`'s default 30-item limit, and runs `gh`/`git` subprocesses without `timeout=` or `FileNotFoundError` handling when `gh` is absent.
- **Proposed Solution**: Update GitHub search queries to inclusive `>={start_date}` with explicit `--limit 100` (plus a truncation warning when capped), add 30-second timeouts and `FileNotFoundError` handling so missing `gh` falls back gracefully to local `git` stats, and update `tests/commands/test_daily_report.py` accordingly.
- **Business Value**: Ensures `hitl-daily-report --days 1` returns accurate PR and issue counts matching `git log` without hanging or crashing when `gh` is unavailable.
- **Effort Estimate**: S

---

## IDEA-715: PEP 561 `py.typed` Marker & Clean Public SDK Exports (`hitl_cli.__init__`)
- **Category**: Feature
- **Problem**: `hitl_cli` ships no PEP 561 `py.typed` marker and omits `__version__` and public auth exceptions from `hitl_cli/__init__.py` (`__all__ = ["HITL", "ApiClient", "MCPClient"]`), causing downstream typed Python consumers running `mypy` or `pyright` to treat `from hitl_cli import HITL` as untyped `Any` and forcing imports from internal submodules like `hitl_cli.auth`.
- **Proposed Solution**: Add `hitl_cli/py.typed` (verifying `hatchling` packages it in built wheels), export `__version__` (via `importlib.metadata`) and `NotLoggedInError` in `hitl_cli/__init__.py`, and add a CI wheel-inspection check confirming `py.typed` and top-level SDK imports work cleanly.
- **Business Value**: Unlocks full IDE autocomplete and static type verification for Python SDK adopters with minimal maintenance overhead.
- **Effort Estimate**: S

---

## IDEA-716: Expanded `ruff` Lint Rules (`B`, `UP`, `ASYNC`, `S`) & CI Formatting Gate
- **Category**: Tech Debt
- **Problem**: `pyproject.toml` configures `ruff` with only `select = ["E", "F", "W", "I"]`, omitting flake8-bugbear (`B`), flake8-async (`ASYNC`), pyupgrade (`UP`), and bandit security (`S`) rules—allowing real defects in the repo (such as late-binding loop closures in `proxy_handler_v2.py` and blocking `time.sleep` inside async `auth.py` flows) to pass CI undetected, while `.github/workflows/python-app.yml` runs `ruff check .` without `ruff format --check .`.
- **Proposed Solution**: Expand `[tool.ruff.lint]` in `pyproject.toml` to enable `B`, `UP`, `ASYNC`, and targeted `S` checks (with scoped `per-file-ignores` for legitimate CLI `subprocess.run` and test `assert` calls), resolve existing lint findings, and add `ruff format --check .` to CI.
- **Business Value**: Catches async-blocking calls, closure bugs, and security anti-patterns automatically in CI before human code review.
- **Effort Estimate**: S

---

## IDEA-717: RFC 8252 IPv4/IPv6 Dual-Stack Loopback Binding (`127.0.0.1` / `::1`) in `OAuthDynamicClient`
- **Category**: Integration
- **Problem**: `OAuthDynamicClient._start_callback_server()` in `hitl_cli/auth.py` binds `socketserver.TCPServer(("localhost", 8080), handler)`, which listens only on IPv4 `127.0.0.1` (`AF_INET` default), while modern browsers on dual-stack macOS/Linux hosts frequently resolve `localhost` to IPv6 `::1` first and stall or fail to deliver the OAuth callback.
- **Proposed Solution**: Follow RFC 8252 §7.3 by using an explicit `127.0.0.1` loopback redirect URI or binding dual-stack IPv4 (`127.0.0.1`) and IPv6 (`::1`) callback listeners concurrently, plus allowing `HITL_OAUTH_CALLBACK_PORT` / dynamic fallback port configuration when port `8080` is occupied.
- **Business Value**: Eliminates browser-dependent IPv6-vs-IPv4 `localhost` callback hangs during `hitl-cli login` across macOS and Linux workstations.
- **Effort Estimate**: S
