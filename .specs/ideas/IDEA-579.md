# Ideas Batch — hitl-cli (Batch 579)

## IDEA-733: Derive Device-Key API Origin from `backend_url` in `hitl-cli proxy`
- **Category**: Security
- **Problem**: In `hitl_cli/proxy_handler_v2.py`, `BackendMCPClient` connects to the `backend_url` argument passed to `hitl-cli proxy <backend_url>`, yet `get_device_public_keys()` ignores `backend_url` completely and always queries `BACKEND_BASE_URL` (`https://hitlrelay.app`) from `hitl_cli/config.py`. When running the proxy against a local or staging relay without overriding `HITL_SERVER_URL`, tool calls and E2EE key lookups hit different servers and fail or encrypt against the wrong environment.
- **Proposed Solution**: Pass `backend_url` into `get_device_public_keys(base_url)` inside `create_fastmcp_proxy_server()`, deriving the `scheme://netloc` origin via `urllib.parse.urlparse()` for the `/api/v1/devices/public-keys` request. Retain `BACKEND_BASE_URL` only as a fallback when `get_device_public_keys()` is invoked directly without an explicit URL.
- **Business Value**: Eliminates silent split-environment E2EE failures when developers or CI harnesses launch `hitl-cli proxy` against local, staging, or self-hosted relays.
- **Effort Estimate**: S

---

## IDEA-734: Fail-Fast Removal of Broken `get_mcp_token()` Path Preventing Orphaned Agent Creation
- **Category**: Tech Debt
- **Problem**: When `HITL_API_KEY` and `oauth_token.json` are absent, the `else:` fallback in `hitl_cli/main.py` (`request`, `notify`, `notify-completion`) and `hitl_cli/sdk.py` calls `MCPClient.request_human_input()`, `notify_human()`, or `notify_task_completion()`. Those methods first mutate backend state via `create_agent_for_mcp("hitl-cli-<hex>")` before `call_tool()` invokes `get_mcp_token()`, which unconditionally raises `"Traditional OAuth flow is no longer supported"`.
- **Proposed Solution**: Remove the dead `get_mcp_token()` fallback from `MCPClient`, `main.py`, and `sdk.py`, failing fast with `NotLoggedInError` and an actionable `"Please run 'hitl-cli login'"` message before any `POST /api/v1/agents` call occurs. Route explicit legacy `token.json` users cleanly to `ApiClient` or prompt them to re-authenticate with OAuth 2.1.
- **Business Value**: Stops unauthenticated or legacy-token invocations from polluting the backend with orphaned agents and replaces confusing deprecation errors with clear onboarding guidance.
- **Effort Estimate**: S

---

## IDEA-735: Remove Unused Legacy Dependencies (`google-auth`, `google-auth-oauthlib`, `authlib`) from Package & Nix Closure
- **Category**: Performance
- **Problem**: `pyproject.toml` and `flake.nix` declare `google-auth>=2.40.3`, `google-auth-oauthlib>=1.2.2`, and `authlib>=1.3.0` as core runtime dependencies, even though a codebase-wide search confirms zero imports of those three packages anywhere in `hitl_cli/` or `tests/`. Every `pip install hitl-cli` and ephemeral `uvx --from hitl-cli hitl-hook-review-and-continue` execution pays unnecessary download, resolution, and dependency-audit overhead.
- **Proposed Solution**: Remove `google-auth`, `google-auth-oauthlib`, and `authlib` from `pyproject.toml`, `uv.lock`, and `flake.nix`, leaving `httpx`, `pyjwt`, `pynacl`, `typer`, and `fastmcp` as the minimal runtime dependency set. Add a CI import/dependency check verifying `pyproject.toml` runtime dependencies stay strictly aligned with actual package imports.
- **Business Value**: Shrinks installation footprint and accelerates `uvx` hook cold-start times while cutting transitive third-party supply-chain exposure.
- **Effort Estimate**: S

---

## IDEA-736: `hitl-cli login --force` Stale-Token Bypass & `logout` Active `HITL_API_KEY` Override Warning
- **Category**: UX
- **Problem**: `login()` in `hitl_cli/main.py` immediately exits with `"✅ Already logged in!"` whenever `token.json` or `oauth_token.json` exists, blocking re-authentication when a stored token is expired without a refresh token, belongs to a deprecated legacy `token.json`, or needs a new `--name`. Conversely, `logout()` prints `"Not logged in."` when token files are absent even if `HITL_API_KEY` is set in the environment and still authenticating every CLI call.
- **Proposed Solution**: Add a `--force` / `-f` flag to `hitl-cli login` to overwrite existing credentials cleanly, and automatically allow re-login (with a clear notice) when `oauth_token.json` is expired without a `refresh_token` or only legacy `token.json` exists. Update `logout()` to inspect `is_using_api_key()` and warn the user that `HITL_API_KEY` remains active in their shell environment.
- **Business Value**: Eliminates frustrating `login`/`logout` dead-ends when rotating accounts, recovering expired sessions, or switching between OAuth and API-key workflows.
- **Effort Estimate**: S

---

## IDEA-737: Missing `expires_in` & JWT `exp`-Claim Fallback in OAuth Token Lifecycle
- **Category**: Performance
- **Problem**: `is_oauth_token_expired()` in `hitl_cli/auth.py` treats any token lacking an `expires_at` field as expired, while `perform_dynamic_oauth_flow()` and `refresh_oauth_token()` only populate `expires_at` when `"expires_in"` is present in the server response. If an OAuth server omits `expires_in` (valid per RFC 6749) or encodes expiry solely in a JWT `exp` claim, every subsequent CLI/MCP call treats the token as expired and triggers a redundant refresh or failure.
- **Proposed Solution**: Fall back to decoding the JWT `exp` claim from `access_token` via `pyjwt` (`options={"verify_signature": False}`) when `expires_in` is absent, and validate positive numeric `expires_in` values before computing `expires_at`. When neither `expires_in` nor a JWT `exp` claim is provided, omit forced expiry unless a 401 occurs so non-expiring tokens do not trigger refresh storms.
- **Business Value**: Prevents unnecessary OAuth token-refresh round-trips and false expiration failures across standards-compliant OAuth 2.1 servers.
- **Effort Estimate**: S

---

## IDEA-738: Multi-Block `TextContent` Aggregation & Duplicated Result-Parser Removal in `MCPClient.call_tool()`
- **Category**: Tech Debt
- **Problem**: `MCPClient.call_tool()` in `hitl_cli/mcp_client.py` duplicates an identical 19-line `result.content` extraction block across its API-key and Bearer-auth branches, and extracts only `result.content[0]`. If an MCP tool returns multiple `TextContent` items or prefixes a non-text metadata block before a text item, `call_tool()` silently drops trailing chunks or falls back to `str(result)`.
- **Proposed Solution**: Extract a shared `_extract_text_content(result)` helper in `hitl_cli/mcp_client.py` that collects and joins all text blocks from `result.content` (supporting both `TextContent` objects and dicts), with clean fallback for scalar `result.text` or string responses. Replace both inline extraction blocks in `call_tool()` with this single helper and add multi-block unit tests in `tests/core/test_mcp_client.py`.
- **Business Value**: Guarantees complete multi-part MCP tool output delivery to CLI and SDK callers while cutting duplicated parsing code in half.
- **Effort Estimate**: S

---

## IDEA-739: Forward `agent_name` Attribution in REST & E2EE Payloads (`ApiClient`, `main.py`, `sdk.py`)
- **Category**: Feature
- **Problem**: Both the CLI (`request`, `notify`, `notify-completion` via `--agent-name`) and the `HITL` Python SDK (`agent_name=...`) accept an agent name, yet all API-key and `--e2ee` branches in `hitl_cli/main.py`, `hitl_cli/sdk.py`, and `hitl_cli/api_client.py` silently discard it. Parallel CI workers and multi-worktree agents sharing a single `HITL_API_KEY` appear unattributed on the user's mobile device.
- **Proposed Solution**: Add an optional `agent_name: str | None = None` parameter to `ApiClient.request_human_input()`, `notify_human()`, `notify_task_completion()`, and their `_e2ee` counterparts, forwarding it in JSON/encrypted payloads and the `X-MCP-Agent-Name` header when provided. Thread `agent_name` from `main.py` and `HITL` SDK into `ApiClient` consistently with the OAuth MCP path.
- **Business Value**: Enables clear per-worker and per-pipeline agent attribution in the mobile app for teams running automated services under `HITL_API_KEY` or `--e2ee`.
- **Effort Estimate**: S

---

## IDEA-740: Unify `crypto.py` Key Path with `config.CONFIG_DIR` & Enforce `0o700` Directory Permissions
- **Category**: Security
- **Problem**: `get_agent_keys_path()` in `hitl_cli/crypto.py` hardcodes `Path.home() / ".config" / "hitl-cli"` and calls `mkdir(parents=True, exist_ok=True)` under the process default umask (`0o755`), ignoring `CONFIG_DIR` in `hitl_cli/config.py` and `ensure_secure_storage()` (`0o700`) in `hitl_cli/auth.py`. Overriding `config.CONFIG_DIR` leaves `agent.key` targeting the real home directory, and newly created key directories can be world-readable on multi-user hosts.
- **Proposed Solution**: Define `AGENT_KEY_FILE` / derive `get_agent_keys_path()` from `config.CONFIG_DIR` in `hitl_cli/crypto.py`, and ensure the parent directory is created and `chmod`-hardened to `0o700` via shared storage initialization. Update `tests/core/test_crypto.py` to verify both `CONFIG_DIR` override honoring and `0o700` parent directory permissions.
- **Business Value**: Closes a multi-user directory permission gap around E2EE key storage and eliminates path divergence between auth and crypto configuration.
- **Effort Estimate**: S

---

## IDEA-741: Validate `code` Presence & CSRF `state` Inside `OAuthCallbackHandler.do_GET()` Before Rendering Success HTML
- **Category**: Security
- **Problem**: `OAuthCallbackHandler.do_GET()` in `hitl_cli/auth.py` responds with HTTP `200` and `"<h1>Authentication Successful</h1>"` to the browser whenever the `error` query parameter is absent—even if `code` is missing or `state` fails CSRF validation (which is only checked afterward in `perform_dynamic_oauth_flow()`). It also allows subsequent stray browser requests to overwrite `callback_data`.
- **Proposed Solution**: Pass the expected `state` into `OAuthCallbackHandler` so `do_GET()` verifies both non-empty `code` and `hmac.compare_digest(state, expected_state)` before acknowledging success, returning HTTP `400` `"Authentication Failed"` on malformed or mismatched callbacks. Guard `callback_data` so once a terminal callback is recorded, duplicate requests cannot overwrite it.
- **Business Value**: Prevents misleading "Authentication Successful" browser confirmations during CSRF mismatches or malformed OAuth redirects and hardens callback state integrity.
- **Effort Estimate**: S

---

## IDEA-742: Stop-Hook Recursion Safety Cap (`HITL_STOP_MAX_TURNS`) & Global `HITL_HOOK_DISABLED` Kill-Switch
- **Category**: Security
- **Problem**: `hitl_cli/hooks/review_and_continue.py` intentionally ignores `stop_hook_active` to support continuous review loops, but provides neither a maximum turn/recursion cap nor a general user kill-switch outside `hitl-channel`'s `HITL_DAEMON_SESSION=1`. If remote mobile replies fail to match `"YOU ARE DONE"` or an agent enters a non-daemon automated batch run, the stop hook can trap the agent in an unbounded token-burning loop.
- **Proposed Solution**: Support `HITL_HOOK_DISABLED=1` (and an optional `.hitl-hook-disabled` workspace sentinel) across both `review_and_continue` and `codex_notify` for instant opt-out, plus a session-keyed `HITL_STOP_MAX_TURNS` counter stored in temp state keyed by `session_id` / `transcript_path`. Once the cap is reached, emit a clear `stderr` warning and allow the session to stop cleanly.
- **Business Value**: Protects users from runaway API token spend and stuck agent sessions while giving developers an immediate kill-switch for automated runs.
- **Effort Estimate**: S

---

## IDEA-743: `agents list` Envelope Normalization, Active-Agent Highlight, & Dynamic Column Layout
- **Category**: UX
- **Problem**: `agents_list()` in `hitl_cli/main.py` assumes `GET /api/v1/agents` always returns a raw `list`, crashing with `AttributeError` if an API version returns a paginated or wrapped object (`{"agents": [...]}` or `{"items": [...]}`). The fixed `f"{agent_id:<36} {agent_name:<20}"` table also omits whether an agent matches `get_current_agent_id()` or has an E2EE public key registered.
- **Proposed Solution**: Normalize list and dict envelopes (`agents` / `items` / `data`) in `agents_list()`, compute dynamic column widths from agent names, and display an active-agent marker (`*`) alongside E2EE key status when present in the API payload. Add `--json` output support on `agents list` and unit tests covering wrapped API responses.
- **Business Value**: Prevents `agents list` crashes on paginated responses and lets developers verify active agent binding and E2EE readiness at a glance.
- **Effort Estimate**: S

---

## IDEA-744: Configurable Multi-Turn Context & Tool-Action Digest in `review_and_continue` Hook
- **Category**: UX
- **Problem**: Although `get_last_assistant_messages()` in `hitl_cli/hooks/review_and_continue.py` supports `num_messages > 1`, `main()` hardcodes `num_messages=1` and skips all `tool_use` blocks in the transcript. When an agent closes a turn with a terse message like `"Done, tests pass."`, the human reviewer on mobile sees no record of which files were edited or which commands executed.
- **Proposed Solution**: Expose `HITL_HOOK_CONTEXT_MESSAGES` (default `1`) and `HITL_HOOK_INCLUDE_TOOLS=1` environment options in `review_and_continue.py` so users can pull multiple recent assistant messages and append a compact bulleted digest of recent `tool_use` calls (tool name and target path/command). Keep the digest bounded cleanly to fit mobile notification cards.
- **Business Value**: Gives mobile reviewers concrete visibility into files touched and checks run before approving or redirecting an autonomous agent turn.
- **Effort Estimate**: S

---

## IDEA-745: Event-Type Filtering (`HITL_CODEX_EVENTS`) & Structured Formatters in `hitl-codex-notify`
- **Category**: Integration
- **Problem**: `format_notification_message()` in `hitl_cli/hooks/codex_notify.py` only formats `type == "agent-turn-complete"` and falls back to dumping raw `json.dumps(notification)` for every other event type. As Codex emits additional lifecycle or approval events, users either receive noisy raw JSON blobs on their phone or have no way to filter out non-actionable event types.
- **Proposed Solution**: Add an optional `HITL_CODEX_EVENTS` comma-separated allowlist (defaulting to `agent-turn-complete` or `*` for all) in `codex_notify.py` so unsubscribed event types exit `0` without dispatching a push notification. Add readable mobile formatters for common non-turn events (e.g., `approval-requested`, `task-failed`) when subscribed.
- **Business Value**: Keeps mobile Codex notifications concise and signal-rich as Codex CLI expands its hook event taxonomy.
- **Effort Estimate**: S

---

## IDEA-746: MCP `ToolAnnotations` Metadata & Typed `Field` Descriptions in `proxy_handler_v2.py`
- **Category**: Integration
- **Problem**: The primary E2EE tools exposed in `hitl_cli/proxy_handler_v2.py` (`request_human_input`, `notify_human`) lack MCP `ToolAnnotations` (`readOnlyHint`, `destructiveHint`, `openWorldHint`) and Pydantic `Field(description=...)` parameter metadata. As a result, MCP hosts such as Claude Desktop, Cursor, and Antigravity receive minimal argument schemas and cannot distinguish fire-and-forget notifications from blocking human-input requests.
- **Proposed Solution**: Attach FastMCP `ToolAnnotations` (`openWorldHint=True`, `destructiveHint=False`, `readOnlyHint=False`) and `Annotated[..., Field(description=...)]` parameter schemas to `request_human_input`, `notify_human`, and E2EE completion tools in `proxy_handler_v2.py`. Add schema assertions in `tests/core/test_fastmcp_proxy_server.py` verifying published tool schemas and annotations.
- **Business Value**: Improves LLM tool-call accuracy and enables MCP host UIs to classify HITL proxy tools accurately without extra configuration.
- **Effort Estimate**: S

---

## IDEA-747: Remove Dead `get_backend_tools()` Stub & Double-Patched Mocks in Proxy Test Suite
- **Category**: Tech Debt
- **Problem**: `hitl_cli/proxy_handler_v2.py` ships a dead test-only helper `get_backend_tools()` in production source, while `tests/core/test_fastmcp_proxy_server.py` patches that unused stub instead of exercising `BackendMCPClient.list_tools()` / `register_backend_tools()` and retains stale `"This test MUST FAIL initially"` TDD comments. Meanwhile, `tests/commands/test_proxy_command.py` double-patches identical targets via both `@patch` decorators and nested `with patch(...)` blocks.
- **Proposed Solution**: Delete `get_backend_tools()` from `hitl_cli/proxy_handler_v2.py`, rewrite `tests/core/test_fastmcp_proxy_server.py` to test real `BackendMCPClient` tool filtering (`_e2ee` exclusion) and encryption/decryption behavior, and clean up redundant patches and stale TDD-red docstrings in `tests/commands/test_proxy_command.py`.
- **Business Value**: Eliminates misleading green tests that mock dead helpers and gives the E2EE proxy suite genuine regression coverage against protocol drift.
- **Effort Estimate**: S
