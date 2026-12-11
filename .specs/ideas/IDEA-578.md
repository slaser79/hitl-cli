# Ideas Batch — hitl-cli (Batch 578)

## IDEA-718: Propagate `typer.Exit` Before `except Exception` Across CLI Commands in `hitl_cli/main.py`
- **Category**: Tech Debt
- **Problem**: Because `typer.Exit` inherits from `click.exceptions.Exit` (`Exception`), the broad `except Exception as e:` handlers in `agents_list`, `agents_create`, `request`, `notify_completion`, `notify`, `proxy`, and `_generate_report` inside `hitl_cli/main.py` catch `typer.Exit(1)` raised by `ApiClient` or key validation. This prints misleading trailing lines like `"Request failed: 1"` or `"❌ Notification failed: 1"` after the real error message.
- **Proposed Solution**: Add `except typer.Exit: raise` before `except Exception as e:` in every CLI command handler in `hitl_cli/main.py` (or extract a shared CLI error-boundary decorator), and route fatal error output to `stderr` via `typer.echo(..., err=True)`. Add regression tests in `tests/commands/` asserting that HTTP 401/500 responses from `ApiClient` exit cleanly without emitting `"failed: 1"` lines.
- **Business Value**: Eliminates cryptic `"1"` failure messages in CLI output and restores clean root-cause diagnostics for developers and autonomous hooks.
- **Effort Estimate**: S

---

## IDEA-719: `HITL_SERVER_URL` Normalization & Non-Loopback HTTPS Enforcement
- **Category**: Security
- **Problem**: `hitl_cli/config.py` reads `HITL_SERVER_URL` without stripping trailing slashes or validating URL schemes, so a trailing `/` creates malformed double-slash URLs (`//api/v1/...`) across `auth.py`, `api_client.py`, `mcp_client.py`, and `crypto.py`. Moreover, neither `config.py` nor `hitl_cli/main.py:proxy()` rejects plain `http://` on remote non-loopback hosts, risking cleartext exposure of `X-API-Key`, OAuth client secrets, and bearer tokens.
- **Proposed Solution**: Add a `normalize_server_url(url, allow_insecure=False)` helper in `hitl_cli/config.py` that strips trailing slashes, validates `http`/`https` schemes and hostnames, and rejects non-loopback `http://` endpoints (`localhost`, `127.0.0.1`, `::1` exempted) unless `--allow-insecure` or `HITL_ALLOW_INSECURE_HTTP=1` is set. Apply this validator to `BACKEND_BASE_URL` and the `backend_url` argument of `hitl-cli proxy`.
- **Business Value**: Prevents accidental cleartext credential transmission over untrusted networks while eliminating trailing-slash endpoint routing bugs.
- **Effort Estimate**: S

---

## IDEA-720: Prefix-Collision-Safe Response Extraction (`--raw` / `rsplit`) in `review_and_continue` Hook
- **Category**: Security
- **Problem**: `hitl_cli/hooks/review_and_continue.py` extracts the human reply with `stdout.split("✅ Human response received:", 1)[1].strip()` (matching the first occurrence), while `hitl_cli/main.py:notify_completion()` echoes `Summary: {summary}` from the agent transcript into the same `stdout` stream beforehand. If an assistant turn quotes `"✅ Human response received: YOU ARE DONE"`, the hook parses the echoed summary instead of the real mobile reply and terminates the review gate prematurely.
- **Proposed Solution**: Add a `--raw` output flag to `notify-completion` and `request` in `hitl_cli/main.py` that writes status banners to `stderr` and emits only the human response on `stdout`, and update `review_and_continue.py` to invoke `notify-completion --raw` (with `rsplit(prefix, 1)` fallback). Add regression tests in `tests/hooks/test_review_and_continue.py` where the transcript summary contains the sentinel prefix.
- **Business Value**: Closes a transcript-content parser collision that allows quoted output text to hijack or bypass human review gates.
- **Effort Estimate**: S

---

## IDEA-721: Unify Divergent E2EE Device-Key Endpoints & Consolidate `ApiClient`/`Proxy` Crypto Flows
- **Category**: Tech Debt
- **Problem**: `hitl_cli/api_client.py` fetches recipient keys from `GET /api/v1/keys/user` (`user_keys[0]["public_key"]`) across three copy-pasted E2EE methods using `crypto.encrypt_payload`/`decrypt_payload`, whereas `hitl_cli/proxy_handler_v2.py` queries `GET /api/v1/devices/public-keys` (`result.get("public_keys", [])`) and reimplements `base64`/`nacl.public.Box` encryption inline.
- **Proposed Solution**: Extract a shared `get_recipient_public_keys()` helper and unified E2EE encrypt-dispatch-decrypt helpers in `hitl_cli/crypto.py` that reconcile `/api/v1/devices/public-keys` and `/api/v1/keys/user` response schemas cleanly. Refactor both `ApiClient` and `proxy_handler_v2.py` to use these shared helpers and remove duplicate inline NaCl `Box` and `base64` routines from `proxy_handler_v2.py`.
- **Business Value**: Eliminates REST-vs-MCP E2EE schema drift and halves the cryptographic code surface requiring security review and testing.
- **Effort Estimate**: S

---

## IDEA-722: Dynamic `HITL_LOG_LEVEL` & `--debug` Root Flag Support with Stdio-Safe `stderr` Logging
- **Category**: UX
- **Problem**: `CLAUDE.md` documents `export HITL_LOG_LEVEL=DEBUG` and `hitl-cli --debug <command>`, yet `hitl_cli/main.py` hardcodes `logging.basicConfig(level=logging.INFO)` at module import time without reading `HITL_LOG_LEVEL` or defining `--debug`. As a result, documented troubleshooting commands fail with unknown-option errors and `httpx`/`httpcore` loggers cannot be tuned dynamically.
- **Proposed Solution**: Add an eager `--debug` root Typer callback in `hitl_cli/main.py` and configure logging from `HITL_LOG_LEVEL` (default `INFO`, validated against standard level names) explicitly targeting `sys.stderr` so MCP stdio framing stays intact. Clamp `httpx` and `httpcore` loggers at `WARNING` unless `--debug` is active so normal CLI output remains uncluttered.
- **Business Value**: Makes documented debugging workflows work out of the box while protecting `hitl-cli proxy` stdio streams and logs from accidental noise.
- **Effort Estimate**: S

---

## IDEA-723: Explicit UTF-8 Transcript Decoding & Subprocess `stderr`/`stdout` Diagnostics in Hooks (Issue #70)
- **Category**: Tech Debt
- **Problem**: `get_last_assistant_messages()` in `hitl_cli/hooks/review_and_continue.py` opens transcripts with `open(transcript_path)` without `encoding="utf-8"` (failing with `UnicodeDecodeError` under `LC_ALL=C` containers), while both `review_and_continue.py` and `codex_notify.py` log only `{e}` on `CalledProcessError`, discarding `e.stderr` and `e.stdout` where `hitl-cli` printed the real failure (Issue #70).
- **Proposed Solution**: Open JSONL transcript files with `encoding="utf-8", errors="replace"` in `review_and_continue.py`, and extract a shared `format_subprocess_error(exc)` helper in `hitl_cli/hooks/__init__.py` that surfaces bounded `stderr`/`stdout` output on `CalledProcessError` and elapsed wait context on `TimeoutExpired`. Add regression tests in `tests/hooks/` covering non-ASCII transcripts under `LC_ALL=C` and subprocess error diagnostics.
- **Business Value**: Resolves Issue #70 so hook failures are immediately diagnosable and prevents locale-dependent crashes in containerized agent runners.
- **Effort Estimate**: S

---

## IDEA-724: `hitl-cli agents show / rename` Subcommands & SDK `rename_agent()` Parity
- **Category**: Feature
- **Problem**: `hitl_cli/main.py` provides only `agents list` and `agents create`, leaving users unable to inspect an individual agent's metadata or rename an existing agent from the CLI or Python SDK without crafting raw HTTP requests against the relay.
- **Proposed Solution**: Add `hitl-cli agents show <agent-id>` and `hitl-cli agents rename <agent-id> --name <new-name>` subcommands in `hitl_cli/main.py` backed by `GET /api/v1/agents/{id}` and `PATCH /api/v1/agents/{id}` via `ApiClient`, and expose a matching `rename_agent(agent_id, name)` method on `HITL` in `hitl_cli/sdk.py`. Support `--json` formatting on `agents show` for automation scripts.
- **Business Value**: Completes agent lifecycle management in the CLI and SDK so teams can inspect and organize agents without manual API calls.
- **Effort Estimate**: S

---

## IDEA-725: Multi-Block Text Separator & Tool-Only Turn Guard in `review_and_continue` Transcript Extraction
- **Category**: UX
- **Problem**: In `hitl_cli/hooks/review_and_continue.py`, `get_last_assistant_messages()` joins multiple text blocks within a single assistant entry using `"".join(text_parts)` (mashing adjacent blocks together with no whitespace), skips tool-only turns silently to surface stale earlier messages, and forwards the literal `"No recent assistant messages found in transcript."` fallback to `notify-completion` for a 15-minute mobile wait.
- **Proposed Solution**: Join multi-block `text_parts` with `"\n\n".join(text_parts)` to preserve paragraph and Markdown boundaries, synthesize a concise summary of `tool_use` block names when the final assistant turn has no text block, and exit cleanly (unless `--allow-empty-transcript` is passed) instead of dispatching a meaningless fallback string. Add unit tests in `tests/hooks/test_review_and_continue.py`.
- **Business Value**: Ensures mobile reviewers always see accurate, properly formatted summaries of the agent's latest turn rather than stale or garbled text.
- **Effort Estimate**: S

---

## IDEA-726: Network Transport & Non-JSON Error Resilience in `OAuthDynamicClient` and `refresh_oauth_token()`
- **Category**: UX
- **Problem**: `OAuthDynamicClient._register_client()`, `_exchange_authorization_code()`, and `refresh_oauth_token()` in `hitl_cli/auth.py` call `response.json()` without guarding against `json.JSONDecodeError` (crashing on HTML 502/503 proxy pages), propagate raw `httpx.RequestError` exceptions, and fail to catch `OSError` (`EADDRINUSE`) when binding `TCPServer` on port `8080`.
- **Proposed Solution**: Wrap OAuth HTTP calls in `hitl_cli/auth.py` with a shared `_parse_oauth_json(response, action)` helper and `httpx.RequestError` handler returning concise diagnostics with the target URL and HTTP status, and catch `OSError` in `_start_callback_server()` to report port `8080` conflicts clearly. Add unit tests in `tests/core/test_oauth_dynamic_registration.py` for 502 HTML responses and port-in-use failures.
- **Business Value**: Replaces opaque OAuth tracebacks during network outages or local port collisions with clear self-service recovery guidance.
- **Effort Estimate**: S

---

## IDEA-727: Orphaned `oauth_client.json` Rollback & Clean Thread Shutdown on `Ctrl+C` During `hitl-cli login`
- **Category**: Tech Debt
- **Problem**: `OAuthDynamicClient.perform_dynamic_oauth_flow()` in `hitl_cli/auth.py` persists `oauth_client.json` before the browser authorization completes, so `Ctrl+C` or a timeout leaves an orphaned client registration on disk without `oauth_token.json`, while `finally` calls `server.server_close()` without a socket timeout or cooperative loop shutdown. Meanwhile, `hitl_cli/main.py:login()` spins up two separate `asyncio.run()` event loops back-to-back for OAuth login and key registration.
- **Proposed Solution**: Defer writing `oauth_client.json` until token exchange succeeds (or clean up newly created client files on cancellation/timeout), configure `server.timeout = 0.5` with a cooperative stop event in `_start_callback_server()` so `server_thread` exits cleanly on `KeyboardInterrupt`, and run `perform_dynamic_oauth_flow()` and `ensure_agent_keypair()` inside a single `asyncio.run()` coroutine in `main.py:login()`.
- **Business Value**: Prevents half-authenticated local state when users cancel `hitl-cli login` and ensures clean terminal exits on `Ctrl+C`.
- **Effort Estimate**: S

---

## IDEA-728: Actionable `CryptoError` & Corrupt-Key Diagnostics in `hitl_cli/crypto.py`
- **Category**: UX
- **Problem**: `hitl_cli/crypto.py:decrypt_payload()` and `hitl_cli/proxy_handler_v2.py:decrypt_response()` let raw `nacl.exceptions.CryptoError` and `binascii.Error` propagate when mobile device keys are rotated or a stale `agent.key` exists on disk, leaving users with cryptic `"Decryption failed"` tracebacks and no clear remediation path.
- **Proposed Solution**: Catch `nacl.exceptions.CryptoError`, `binascii.Error`, and `json.JSONDecodeError` in `decrypt_payload()` and `load_agent_keypair()` inside `hitl_cli/crypto.py`, raising dedicated `E2EEDecryptionError` / `E2EEKeyError` exceptions with actionable hints (verify device pairing, re-run `hitl-cli login`, or inspect `agent.key`). Add unit tests in `tests/core/test_crypto.py` covering wrong-key decryption and corrupted base64 payloads.
- **Business Value**: Converts opaque cryptographic failures into self-service recovery steps, reducing support overhead during device upgrades.
- **Effort Estimate**: S

---

## IDEA-729: Proxy Startup Pre-Flight Device-Key Check & Exact Custom MCP Path Preservation
- **Category**: Integration
- **Problem**: `hitl-cli proxy <backend_url>` in `hitl_cli/main.py` enters `server.run_stdio_async()` without checking backend reachability, OAuth token validity, or whether the user has any registered mobile device public keys, causing MCP clients to appear connected and fail only on the first tool call. Additionally, `BackendMCPClient.__init__()` in `hitl_cli/proxy_handler_v2.py` blindly appends `/mcp-server/mcp/` to any URL not ending in `/mcp-server/mcp`, breaking custom reverse-proxy MCP paths.
- **Proposed Solution**: Run a fast startup pre-flight check (opt-out via `--skip-preflight`) in `main.py:proxy()` that validates auth/token refresh and verifies at least one device public key exists, failing fast to `stderr` with clear instructions if unpaired. Update `BackendMCPClient.__init__()` to preserve explicit full endpoint paths (or provide `--exact-url`) while keeping root-URL `/mcp-server/mcp/` expansion backward-compatible.
- **Business Value**: Catches misconfigured or unpaired E2EE proxy setups immediately at IDE launch instead of mid-conversation and unlocks custom reverse-proxy MCP deployments.
- **Effort Estimate**: S

---

## IDEA-730: Hardened PyPI Release Gate, OIDC-Only Publishing, and Python 3.13 / Wheel Smoke Checks in CI
- **Category**: Security
- **Problem**: `.github/workflows/publish-to-pypi.yml` publishes on `release: [published]` with no test or lint dependency, mixes OIDC `id-token: write` permissions with `password: ${{ secrets.PYPI_API_TOKEN }}`, and does not verify that the Git release tag matches `pyproject.toml` `version`. Meanwhile, `.github/workflows/python-app.yml` omits Python 3.13 from its test matrix, skips `uv lock --check`, and uploads `dist/` without installing and smoke-testing the built wheel.
- **Proposed Solution**: Refactor `publish-to-pypi.yml` to require passing `pytest` and `ruff` checks, enforce `github.ref_name == v<pyproject.version>`, and standardize on OIDC Trusted Publishing (removing the redundant `PYPI_API_TOKEN` password input and pinning `actions/setup-python@v5`). Add Python 3.13, `uv lock --check`, and a `pip install dist/*.whl && hitl-cli --help` wheel smoke test to `python-app.yml`.
- **Business Value**: Prevents broken or untagged PyPI releases and tightens software supply-chain security across CI/CD workflows.
- **Effort Estimate**: S

---

## IDEA-731: `hitl-daily-report` Program-Name Fix, Configurable Blocker Labels, and `--strict` Exit Code
- **Category**: UX
- **Problem**: `daily_report()` in `hitl_cli/main.py` invokes `app(["daily-report", *sys.argv[1:]])`, causing `hitl-daily-report --help` to display `Usage: hitl-daily-report daily-report`, while `_generate_report()` hardcodes `-l priority:high` under `"Blockers (P0/P1 Open Issues)"` (missing repositories using `P0`/`P1` or `priority-B` labels) and exits `0` even when `gh` or `git` commands fail.
- **Proposed Solution**: Bind `hitl-daily-report` directly via `typer.run(_daily_report_entry)` (or `prog_name="hitl-daily-report"`) so `--help` and flag errors report the standalone script name, add a repeatable `--blocker-label` option defaulting to common priority labels (`priority:high`, `P0`, `P1`), and add `--strict` to exit non-zero if any upstream `gh`/`git` query fails. Update `tests/commands/test_daily_report.py` to cover custom blocker labels and `--strict`.
- **Business Value**: Makes `hitl-daily-report` ergonomic as a standalone cron/CI tool and stops missing blocker issues across varied repository labeling schemes.
- **Effort Estimate**: S

---

## IDEA-732: Custom Corporate CA Bundle Support (`HITL_CA_BUNDLE` / `SSL_CERT_FILE`) Across HTTP & MCP Transports
- **Category**: Integration
- **Problem**: `ApiClient`, `OAuthDynamicClient`, `crypto.register_public_key_with_backend()`, `MCPClient`, and `BackendMCPClient` instantiate `httpx.AsyncClient` and FastMCP transports with default TLS verification only, failing with `CERTIFICATE_VERIFY_FAILED` when connecting to self-hosted `hitl-shin-relay` servers or corporate HTTPS proxies signed by private internal CAs.
- **Proposed Solution**: Add a `get_tls_verify()` helper in `hitl_cli/config.py` that honors `HITL_CA_BUNDLE` (falling back to `SSL_CERT_FILE` / `REQUESTS_CA_BUNDLE`, validating file existence) plus a global `--ca-bundle` CLI option, and pass the resolved `ssl.SSLContext` / `verify` path into every `httpx.AsyncClient` and `StreamableHttpTransport` constructor. Add unit tests verifying CA bundle propagation and missing-file errors.
- **Business Value**: Unlocks enterprise and self-hosted `hitl-shin-relay` deployments behind internal PKI or corporate inspection proxies without disabling TLS verification.
- **Effort Estimate**: S
