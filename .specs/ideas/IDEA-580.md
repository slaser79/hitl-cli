# Ideas Batch — hitl-cli (Batch 580)

## IDEA-748: Runtime `get_backend_base_url()` Resolution Eliminating Import-Time `HITL_SERVER_URL` Freezing
- **Category**: Tech Debt
- **Problem**: `hitl_cli/config.py` evaluates `BACKEND_BASE_URL = os.environ.get("HITL_SERVER_URL", "https://hitlrelay.app")` once at module import time, and `api_client.py`, `auth.py`, `main.py`, `mcp_client.py`, `crypto.py`, and `proxy_handler_v2.py` capture that string by value. Any Python SDK caller, embedded worker, or test that updates `os.environ["HITL_SERVER_URL"]` after importing `hitl_cli` silently continues hitting the stale default relay URL.
- **Proposed Solution**: Add a `get_backend_base_url() -> str` helper in `hitl_cli/config.py` that reads `HITL_SERVER_URL` dynamically (falling back to `"https://hitlrelay.app"`), and update `ApiClient`, `OAuthDynamicClient`, `refresh_oauth_token()`, `MCPClient`, `register_public_key_with_backend()`, `get_device_public_keys()`, and `main.py` commands to call it at request time. Keep `BACKEND_BASE_URL` exported as a backward-compatible module attribute for existing external callers.
- **Business Value**: Prevents subtle wrong-environment routing bugs for SDK integrators and multi-environment automated test suites.
- **Effort Estimate**: S

---

## IDEA-749: Fail-Fast 30s Timeout for Fire-and-Forget `notify_human` and `notify_human_e2ee` Calls
- **Category**: Performance
- **Problem**: `ApiClient.notify_human()`, `ApiClient.notify_human_e2ee()`, and `MCPClient.call_tool()` (when invoking `notify_human`) all reuse the 900-second interactive human-response timeout (`timeout=900.0`). Because fire-and-forget notifications do not wait for a human reply, a stalled relay socket hangs CI jobs, shell scripts, and agent notify hooks for 15 full minutes instead of failing fast.
- **Proposed Solution**: Define distinct `INTERACTIVE_TIMEOUT = 900.0` and `NOTIFICATION_TIMEOUT = 30.0` constants in `hitl_cli/config.py`. Apply `NOTIFICATION_TIMEOUT` to `ApiClient.notify_human()`, `ApiClient.notify_human_e2ee()`, and `MCPClient.notify_human*()` tool calls while preserving the 900-second default for `request_human_input` and `notify_task_completion`.
- **Business Value**: Eliminates 15-minute silent stalls in CI pipelines and agent hooks during transient relay slowdowns or outages.
- **Effort Estimate**: S

---

## IDEA-750: Null-Safe and Structured-Input Parsing in `hitl-codex-notify`
- **Category**: Tech Debt
- **Problem**: In `hitl_cli/hooks/codex_notify.py`, `format_notification_message()` crashes with `TypeError: 'NoneType' object is not subscriptable` when Codex sends `"thread-id": null` (`thread_id[:8]`), crashes or joins characters (`"f o o"`) if `input-messages` contains structured dicts or a plain string, renders `"last-assistant-message": null` literally as `✅ Result: None`, and throws `AttributeError` when the JSON argument is a non-object (e.g., list or scalar).
- **Proposed Solution**: Validate `isinstance(notification, dict)` in `main()` before formatting, coerce `thread-id` and `last-assistant-message` safely to strings with `"unknown"` / `"(empty)"` fallbacks, and normalize `input-messages` whether it is a `list[str]`, `list[dict]`, bare `str`, or `None`. Add unit tests covering null fields, structured message dicts, scalar JSON payloads, and string inputs.
- **Business Value**: Prevents Codex CLI turn-complete notifications from crashing silently whenever upstream JSON schemas evolve or contain nullable fields.
- **Effort Estimate**: S

---

## IDEA-751: RFC 7591 Public-Client Auth Method and OAuth Callback `error_description` Fallback Fix
- **Category**: Security
- **Problem**: `OAuthDynamicClient._register_client()` in `hitl_cli/auth.py` hardcodes `"token_endpoint_auth_method": "client_secret_post"` even though the client explicitly supports public clients without a secret, conflicting with OAuth 2.1 native-app guidance. In addition, `OAuthCallbackHandler.do_GET()` initializes `error_description` to `""`, so `callback_data.get('error_description', callback_data['error'])` evaluates to an empty string and hides the actual OAuth error code (e.g., `access_denied`), while token exchange indexes `token_response['access_token']` and casts `expires_in` without guarding against missing or non-integer values.
- **Proposed Solution**: Default dynamic registration to `"token_endpoint_auth_method": "none"` for PKCE public CLI clients (keeping `client_secret_post` strictly as an explicit opt-in or server-issued fallback), change error extraction to `callback_data.get('error_description') or callback_data['error']`, and validate `access_token` presence plus HTTP-200 `error` payloads and integer `expires_in` parsing before saving tokens.
- **Business Value**: Aligns OAuth 2.1 registration with RFC 7591/8252 native-app security standards and eliminates blank, undiagnosable authentication failure messages.
- **Effort Estimate**: S

---

## IDEA-752: Strict `dict` Type-Guard Validation for Persisted Credential/Key Files and Hook `stdin`
- **Category**: Security
- **Problem**: `load_token()`, `load_oauth_token()`, and `load_oauth_client()` in `hitl_cli/auth.py`, `load_agent_keypair()` in `hitl_cli/crypto.py`, and `main()` in `hitl_cli/hooks/review_and_continue.py` catch `json.JSONDecodeError` but never verify `isinstance(data, dict)`. Valid non-object JSON such as `null`, `[]`, `42`, or `"text"` bypasses error handling and triggers unhandled `AttributeError` or `TypeError` crashes downstream.
- **Proposed Solution**: Validate `isinstance(data, dict)` (and string types for required fields like `access_token`, `public_key`, and `private_key`) in every JSON credential loader, returning `None` or raising a clear `ValueError` with the offending file path and remediation command. Add an equivalent `isinstance(input_data, dict)` guard after `json.load(sys.stdin)` in `review_and_continue.py` and emit a structured error to `stderr`.
- **Business Value**: Prevents corrupt or tampered local config/token files and malformed hook payloads from crashing CLI commands with raw Python tracebacks.
- **Effort Estimate**: S

---

## IDEA-753: Whitespace/Newline Sanitization and Control-Character Guard for `HITL_API_KEY`
- **Category**: Security
- **Problem**: `is_using_api_key()` and `get_api_key()` in `hitl_cli/auth.py` read the raw `HITL_API_KEY` environment variable without stripping whitespace or validating header safety. Docker/Kubernetes secret mounts and `.env` files frequently append a trailing `\n` or `\r`, and blank values like `"   "` return `True` from `is_using_api_key()`, causing opaque `httpx.LocalProtocolError` failures or accidental OAuth bypasses.
- **Proposed Solution**: Normalize `get_api_key()` by stripping surrounding whitespace, returning `None` for empty/whitespace-only values so `is_using_api_key()` falls through cleanly, and rejecting embedded control characters (`\r`, `\n`, non-printable ASCII) with an actionable error message before issuing HTTP requests. Add regression tests for trailing newlines, whitespace-only env vars, and invalid header characters.
- **Business Value**: Eliminates one of the most common headless CI/container authentication misconfigurations without exposing raw secrets in error logs.
- **Effort Estimate**: S

---

## IDEA-754: Tilde Expansion, Regular-File Guard, and Stderr-Only Read Errors in `review_and_continue` Hook
- **Category**: UX
- **Problem**: `hitl_cli/hooks/review_and_continue.py` passes `transcript_path` from stdin JSON straight into `open()` without `os.path.expanduser()` or verifying the path is a regular file (failing awkwardly on `~/...` paths, directories, or FIFOs). Worse, when reading fails, `get_last_assistant_messages()` returns the literal string `"Error: Transcript file not found."` and `main()` sends that error straight to the user's phone via `notify-completion --summary` as if it were an assistant turn.
- **Proposed Solution**: Resolve `transcript_path` via `Path(transcript_path).expanduser()` and verify `is_file()` before entering the stabilization loop. Separate read failures from assistant text using a typed exception or `(ok, text)` tuple so hook errors print cleanly to `stderr` and exit non-zero instead of dispatching bogus review prompts to the mobile app.
- **Business Value**: Stops noisy false-positive mobile notifications during hook path errors and makes `~/...` transcript configurations work seamlessly.
- **Effort Estimate**: S

---

## IDEA-755: Eliminate `E2BIG` (`MAX_ARG_STRLEN`) Crashes and `cmdline` Exposure in Agent Hook Subprocess Calls
- **Category**: Security
- **Problem**: `hitl_cli/hooks/review_and_continue.py` passes the full assistant response as `["hitl-cli", "notify-completion", "--summary", last_messages]` and `hitl_cli/hooks/codex_notify.py` passes `["hitl-cli", "notify", "--message", message]` via `argv`. On Linux, single arguments exceeding `MAX_ARG_STRLEN` (128 KiB) crash the hook with `OSError: [Errno 7] Argument list too long`, and every response containing code or sensitive context is world-readable in `/proc/<pid>/cmdline` and `ps aux`.
- **Proposed Solution**: Add explicit stdin-sentinel support (`--summary -` / `--message -` or `input=` pipe) between `main.py` and the hook subprocess calls (or invoke the SDK/client in-process) so large prompts stream over private anonymous pipes rather than process `argv`. Keep backward compatibility with direct CLI string arguments for interactive users.
- **Business Value**: Prevents hook crashes on large autonomous-coding responses while eliminating local process-table leakage of confidential assistant outputs.
- **Effort Estimate**: S

---

## IDEA-756: Harden `HITL_HOOK_DEBUG_FILE` Against Symlink Clobbering and Unbounded Log Growth
- **Category**: Security
- **Problem**: Both `hitl_cli/hooks/review_and_continue.py` and `hitl_cli/hooks/codex_notify.py` default `HITL_HOOK_DEBUG_FILE` to `/tmp/hitl_hook_daemon_skip.log` and open it with plain `open(marker_path, "a")` when `HITL_DAEMON_SESSION=1` and `HITL_HOOK_DEBUG=1`. On multi-user machines, a predictable world-writable `/tmp` path opened without `O_NOFOLLOW` enables symlink-overwrite attacks, and long-running daemon fleets append lines indefinitely without rotation.
- **Proposed Solution**: Default the debug marker path to a user-private directory (`CONFIG_DIR / "hook_daemon_skip.log"` with `0o700` parent permissions), open it with `os.open(..., os.O_WRONLY | os.O_CREAT | os.O_APPEND | os.O_NOFOLLOW, 0o600)`, and truncate/rotate once the file exceeds a small cap (e.g., 1 MiB) before writing.
- **Business Value**: Closes a local symlink-clobber security hazard in shared environments and prevents runaway `/tmp` disk consumption in unattended daemon deployments.
- **Effort Estimate**: S

---

## IDEA-757: Cross-Platform CI Test Matrix (Linux, macOS, Windows) in `python-app.yml`
- **Category**: Tech Debt
- **Problem**: `.github/workflows/python-app.yml` runs tests exclusively on `ubuntu-latest` even though `hitl-cli` targets desktop developers running Claude Desktop, Codex CLI, and Cursor on macOS and Windows. Platform-specific behavior—`os.chmod` semantics, `Path.home()` layout, `subprocess.run(["hitl-cli", ...])` executable resolution, and line-ending/encoding defaults—goes completely untested prior to PyPI release.
- **Proposed Solution**: Expand the CI test workflow matrix to include `macos-latest` and `windows-latest` on Python 3.12 (keeping the 3.10–3.12 sweep on `ubuntu-latest` for CI speed). Guard any POSIX-only assertions (such as strict `0o600` mode bits) with platform-aware markers so Windows tests validate real runtime behavior cleanly.
- **Business Value**: Catches macOS and Windows regressions before they reach PyPI users, broadening reliable adoption across all major developer operating systems.
- **Effort Estimate**: S

---

## IDEA-758: Automated Dependency Vulnerability Scanning (`pip-audit`) and `uv.lock` Freshness Gate in CI
- **Category**: Security
- **Problem**: Neither `.github/workflows/python-app.yml` nor `.github/workflows/publish-to-pypi.yml` audits `uv.lock` packages (`pynacl`, `httpx`, `fastmcp`, `pyjwt`, `authlib`, and transitive deps) for known CVEs or checks that `uv.lock` stays synchronized with `pyproject.toml`. Vulnerable transitive dependencies can ship silently inside PyPI releases.
- **Proposed Solution**: Add a CI job in `python-app.yml` running `uv lock --check` and `uvx pip-audit --strict` (or `pip-audit` against exported requirements) on every PR and `main` push, and gate `publish-to-pypi.yml` on the audit passing. Configure a weekly scheduled scan so newly disclosed CVEs surface promptly even during quiet commit windows.
- **Business Value**: Reduces supply-chain security risk for a PyPI-distributed security/E2EE CLI with minimal ongoing maintenance.
- **Effort Estimate**: S

---

## IDEA-759: Non-UTF8 Terminal Output Resilience and Explicit `encoding="utf-8"` for Credential File I/O
- **Category**: UX
- **Problem**: `hitl_cli/main.py`, `hitl_cli/auth.py`, `hitl_cli/hooks/codex_notify.py`, and `hitl_cli/hooks/review_and_continue.py` emit emoji prefixes (`✅`, `❌`, `🔐`, `🤖`, `📤`) via `typer.echo()`/`print()` and open JSON config/token files without explicit `encoding="utf-8"`. Under Windows `cp1252` consoles, piped CI runners, or `LC_ALL=C` POSIX locales, simple commands like `hitl-cli login` or `hitl-cli notify` crash with `UnicodeEncodeError`.
- **Proposed Solution**: Pass `encoding="utf-8"` explicitly on all `open()`, `read_text()`, and `write_text()` calls across `hitl_cli/auth.py`, `hitl_cli/crypto.py`, and hooks, and add a small `safe_echo()` helper that detects non-UTF-8 stdout encodings and degrades emoji glyphs to clean ASCII tags (`[OK]`, `[ERR]`, `[INFO]`) automatically.
- **Business Value**: Eliminates locale-driven crashes for Windows, Docker, and CI users who run `hitl-cli` outside UTF-8 terminals.
- **Effort Estimate**: S

---

## IDEA-760: Nix Flake `pytest-timeout` / `ruff` Parity and Runtime Dependency Verification
- **Category**: Tech Debt
- **Problem**: `flake.nix` omits `pytest-timeout` (configured globally in `pyproject.toml`) and `ruff` from its check/dev inputs and sets `dontCheckRuntimeDeps = true`, allowing Nix builds and `nix develop` shells to silently drift from `uv` CI checks and run tests without the 30-second per-test hang protection.
- **Proposed Solution**: Add `pytest-timeout` and `ruff` to `flake.nix` (`nativeCheckInputs` / `devShells.default.buildInputs`), remove `dontCheckRuntimeDeps = true` (or narrow it with documented overrides if nixpkgs lags), and run a lightweight `nix flake check` smoke step in CI or release validation.
- **Business Value**: Restores parity between the documented canonical Nix dev environment and GitHub Actions CI, reducing "works on my machine" build surprises.
- **Effort Estimate**: S

---

## IDEA-761: Non-Blocking `--no-wait` Mode for `hitl-cli notify-completion`
- **Category**: Feature
- **Problem**: `hitl-cli notify-completion` in `hitl_cli/main.py` always blocks up to 900 seconds waiting for a human reply. Automated pipelines, cron jobs, and batch scripts that want to emit a completion summary (distinct from a generic `notify` alert) without tying up a runner slot for 15 minutes have no non-blocking option.
- **Proposed Solution**: Add a `--no-wait` flag to `hitl-cli notify-completion` (and a matching `wait: bool = True` parameter on `HITL.notify_completion()` and `ApiClient.notify_task_completion*()`) that sends the completion summary with `NOTIFICATION_TIMEOUT` (30s), prints delivery confirmation plus any returned request ID, and exits immediately without polling for a response.
- **Business Value**: Saves CI compute minutes and lets unattended workflows report structured task completions without 15-minute runner stalls.
- **Effort Estimate**: S

---

## IDEA-762: Graceful `SIGTERM`/`SIGINT` Shutdown and Stdio Drain for `hitl-cli proxy`
- **Category**: Performance
- **Problem**: `proxy()` in `hitl_cli/main.py` runs `await server.run_stdio_async()` with no signal handlers or in-flight task shutdown coordination. When MCP hosts (Claude Desktop, Cursor, Antigravity) restart or send `SIGTERM` to rotate the proxy subprocess, pending backend HTTP requests and sockets abort with noisy tracebacks rather than closing cleanly.
- **Proposed Solution**: Register `asyncio` loop signal handlers for `SIGTERM` and `SIGINT` in `proxy()` (with `KeyboardInterrupt` fallback on Windows) that cancel pending relay calls cleanly within a short grace window (e.g., 3 seconds), emit a single clean shutdown message to `stderr` (never `stdout`, protecting MCP JSON-RPC framing), and exit with status `0` for planned termination.
- **Business Value**: Eliminates spurious crash logs and dangling backend relay sessions whenever IDE MCP hosts reload or exit.
- **Effort Estimate**: S
