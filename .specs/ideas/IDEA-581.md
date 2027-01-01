# Ideas Batch — hitl-cli (Batch 581)

## IDEA-763: Purge Tracked Agent Settings Secrets (`.gemini/settings.json`, `.qwen/settings.json`) and Remove Stray `.` Rule from `.gitignore`
- **Category**: Security
- **Problem**: Although `.gitignore` lists `.gemini/` and `.qwen/`, `git ls-files` confirms both `.gemini/settings.json` and `.qwen/settings.json` are tracked in this public MIT-licensed repository and contain literal `HITL_API_KEY` credentials. In addition, the `# Project specific` section of `.gitignore` contains a stray bare `.` rule that creates confusing ignore semantics alongside the already-tracked settings files (Batch 575 IDEA-675 covered only the root Antigravity scripts and missed both settings files and `.gitignore`).
- **Proposed Solution**: Rotate all exposed API keys, remove `.gemini/settings.json` and `.qwen/settings.json` from git tracking (`git rm --cached`) with `.example` templates using `${HITL_API_KEY}` placeholders, and delete the stray `.` entry from `.gitignore`. Add a lightweight pre-commit/CI secret-pattern check specifically covering `mcp_pk_` tokens and tracked agent config JSON files so future commits cannot reintroduce live keys.
- **Business Value**: Eliminates active API key exposure in a public MIT-licensed repository and prevents accidental credential leaks from future commits.
- **Effort Estimate**: S (days)

---

## IDEA-764: Route All CLI Error Output to `stderr` (`err=True`) Across `main.py` and `api_client.py`
- **Category**: UX
- **Problem**: Every error `typer.echo(...)` call in `hitl_cli/main.py`—including `proxy()` (lines 413, 422, 434), `request`, `notify`, `notify-completion`, `agents`, `login`, and `admin`—as well as `hitl_cli/api_client.py` (lines 38, 83, 94) writes to `stdout` instead of `stderr`. In MCP stdio `proxy` mode any non-JSON-RPC line on `stdout` breaks host framing, and in shell scripts `resp=$(hitl-cli request ...)` captures error banners as if they were human responses.
- **Proposed Solution**: Pass `err=True` on all error, warning, and diagnostic `typer.echo()` calls across `hitl_cli/main.py` and `hitl_cli/api_client.py`, keeping `stdout` strictly reserved for command outputs (and JSON-RPC frames in `proxy` mode). Add regression tests with `CliRunner` asserting that failed commands emit error messages on `stderr` and leave `stdout` clean.
- **Business Value**: Prevents MCP stdio proxy crashes and stops automation pipelines from silently treating CLI error messages as valid human approvals.
- **Effort Estimate**: S (days)

---

## IDEA-765: Verify Public/Private Keypair Correspondence in `crypto.py` and Enforce Strict Base64 & `dict` Checks on Decryption
- **Category**: Security
- **Problem**: `load_agent_keypair()` in `hitl_cli/crypto.py` (lines 105-106) parses `public_key` and `private_key` independently without asserting that `PrivateKey(priv).public_key == PublicKey(pub)`, and `save_agent_keypair()` performs no validation at all. Meanwhile, `decrypt_payload()` (`crypto.py:276-280`) skips strict base64 validation and never checks that decrypted JSON is a `dict`, and `decrypt_response()` (`proxy_handler_v2.py:240`) calls `base64.b64decode()` without `validate=True`.
- **Proposed Solution**: Add a correspondence check in `save_agent_keypair()` and `load_agent_keypair()` verifying `bytes(private_key.public_key) == bytes(public_key)` and raising `ValueError` on mismatch. Switch base64 decoding in both `decrypt_payload()` and `decrypt_response()` to `base64.b64decode(..., validate=True)`, validate `isinstance(decrypted, dict)` in `decrypt_payload()`, and add targeted unit tests for swapped keypairs, corrupted base64 padding, and non-dict JSON payloads.
- **Business Value**: Prevents silent E2EE breakage from mismatched `agent.key` files and hardens decryption against malformed or tampered relay payloads.
- **Effort Estimate**: S (days)

---

## IDEA-766: Add Explicit `hatchling` Sdist & Wheel Allowlist in `pyproject.toml`
- **Category**: Security
- **Problem**: `pyproject.toml` defines no `[tool.hatch.build.targets.sdist]` or `[tool.hatch.build.targets.wheel]` inclusion rules, while the repository holds 60 tracked files under `.specs/` (880 KB), `spikes/`, `docs/`, tracked agent settings files, and ad-hoc root scripts (`review_and_continue_wrapper.sh`, `review_and_continue_antigravity.py`). Running `python -m build` risks bundling internal governance specs, research notes, and root scripts directly into public PyPI source tarballs.
- **Proposed Solution**: Add explicit `[tool.hatch.build.targets.wheel]` (`packages = ["hitl_cli"]`) and `[tool.hatch.build.targets.sdist]` (`include = ["hitl_cli", "tests", "README.md", "LICENSE", "CHANGELOG.md", "pyproject.toml"]`) sections to `pyproject.toml`. Add a CI check inspecting the built `.tar.gz` and `.whl` archive member lists to fail if `.specs/`, `spikes/`, `settings.json`, or ad-hoc root wrapper scripts ever appear.
- **Business Value**: Prevents internal specs, research artifacts, and accidental local secrets from leaking into public PyPI releases while shrinking published package artifacts.
- **Effort Estimate**: S (days)

---

## IDEA-767: Enforce `HITL_API_KEY` REST Routing Inside `MCPClient.call_tool()` and Prune Unused `*_api_key` Helpers
- **Category**: Tech Debt
- **Problem**: Although Issue #28 established that setting `HITL_API_KEY` must always route through the REST API, `MCPClient.call_tool()` in `hitl_cli/mcp_client.py` (lines 99-130) still connects to the remote MCP endpoint via `StreamableHttpTransport` with `X-API-Key` headers when called directly. At the same time, `request_human_input_api_key()`, `notify_task_completion_api_key()`, and `notify_human_api_key()` in `mcp_client.py` have zero callers in `main.py` or `sdk.py`, duplicating `ApiClient` dispatch logic.
- **Proposed Solution**: Either fail fast with a clear guidance error or delegate directly to `ApiClient` REST endpoints when `is_using_api_key()` is true inside `MCPClient.call_tool()` for `request_human_input`, `notify_human`, and `notify_human_completion`. Remove or consolidate the unused `*_api_key` wrapper methods onto a single documented entry point and add unit tests enforcing the `HITL_API_KEY`-always-uses-REST invariant across `MCPClient`.
- **Business Value**: Closes a subtle regression vector against the Issue #28 REST-routing contract and shrinks duplicated auth-dispatch code inside `mcp_client.py`.
- **Effort Estimate**: S (days)

---

## IDEA-768: Zero-Copy `stdin` (`-`) and `@file` Payload Input for `request`, `notify`, and `notify-completion`
- **Category**: Feature
- **Problem**: `hitl_cli/main.py` accepts `--prompt`, `--summary`, and `--message` only as literal inline flag strings, forcing developers and scripts to use fragile `$(cat file)` shell substitution when forwarding git diffs, build logs, or Markdown summaries. Shell expansion breaks quoting on untrusted text and fails with `ARG_MAX` errors on large payloads (PR #107 IDEA-755 addressed hook subprocesses only, not user-facing CLI flags).
- **Proposed Solution**: Add a small `_resolve_text_arg(value: str)` helper in `hitl_cli/main.py` shared by `request`, `notify`, and `notify-completion` that reads UTF-8 from `sys.stdin` when `value == "-"` and from disk when `value` starts with `@` (rejecting empty reads, missing files, and non-UTF-8 bytes with clear `stderr` errors). Document examples such as `git diff --stat | hitl-cli request --prompt -` and `hitl-cli notify-completion --summary @report.md` in `--help` and README.
- **Business Value**: Eliminates shell-quoting bugs and `ARG_MAX` failures for CI/CD and power-user Unix pipelines, increasing daily CLI adoption and script reliability.
- **Effort Estimate**: S (days)

---

## IDEA-769: Validate OAuth Token Responses (`access_token`, `token_type`, Numeric `expires_in > 0`) in `auth.py`
- **Category**: Security
- **Problem**: `OAuthDynamicClient.perform_dynamic_oauth_flow()` (`hitl_cli/auth.py:429-436`) indexes `token_response['access_token']` directly without verifying it is a non-empty string and computes `expires_at` with raw `int(token_response['expires_in'])`, which crashes on non-numeric values or silently accepts booleans and non-positive durations. Similarly, `is_oauth_token_expired()` (`auth.py:494-499`) and `refresh_oauth_token()` (`auth.py:510-532`) lack strict type validation on `expires_at` and refreshed `access_token` fields.
- **Proposed Solution**: Introduce a shared `normalize_token_response(payload)` helper in `hitl_cli/auth.py` that asserts `isinstance(payload, dict)`, requires a non-empty string `access_token`, verifies `token_type` (when present) equals `"bearer"` case-insensitively, and converts `expires_in` to `expires_at` only when it is a real positive integer or numeric string (explicitly rejecting `bool`). Reuse the helper in both initial token exchange and `refresh_oauth_token()`, and guard `is_oauth_token_expired()` against malformed `expires_at` values.
- **Business Value**: Prevents corrupt or malformed OAuth token responses from bricking local credentials or bypassing expiration checks with unexpected runtime errors.
- **Effort Estimate**: S (days)

---

## IDEA-770: Validate `--name` Against HTTP Header Injection & Non-ASCII Crashes on `X-MCP-Agent-Name`
- **Category**: Security
- **Problem**: `OAuthDynamicClient._exchange_authorization_code()` (`hitl_cli/auth.py:306-309`) inserts the user-supplied `--name` (`agent_name`) directly into the HTTP request header `"X-MCP-Agent-Name": agent_name` without sanitization. Any `\r`/`\n` control character triggers header-injection errors, and non-ASCII names (e.g., `"Café Agent"` or emoji) cause `httpx` to crash with `UnicodeEncodeError` or `LocalProtocolError` only *after* the user has already completed browser OAuth login.
- **Proposed Solution**: Validate and normalize `--name` upfront in `login` and `_exchange_authorization_code()` by stripping leading/trailing whitespace, rejecting empty names, control characters (`\r`, `\n`, `\x00`), and overlong strings, and either rejecting or RFC 2047 / URL-encoding non-ASCII characters for the `X-MCP-Agent-Name` header while preserving Unicode display names in JSON registration payloads. Add unit tests covering newlines, null bytes, empty strings, and Unicode agent names.
- **Business Value**: Eliminates post-login `httpx` crashes for international users and prevents HTTP header injection through `--name`.
- **Effort Estimate**: S (days)

---

## IDEA-771: Multi-Device E2EE Candidate-Key Decryption and Deduplicated Key-Fetch Helper
- **Category**: Feature
- **Problem**: `ApiClient` duplicates the same key-fetch/encrypt sequence across `request_human_input_e2ee()`, `notify_human_e2ee()`, and `notify_task_completion_e2ee()` (`hitl_cli/api_client.py:169-259`) while hardcoding `user_keys[0]['public_key']`, and `proxy_handler_v2.py` (lines 201, 316) hardcodes `device_keys[0]`. Users with more than one registered mobile device (e.g., phone plus tablet or a newly upgraded phone) hit silent delivery gaps or immediate decryption failures whenever a non-first device replies.
- **Proposed Solution**: Extract a shared `_encrypt_for_user_devices()` helper in `hitl_cli/crypto.py` (reused by `ApiClient` and `proxy_handler_v2.py`) that validates fetched device keys, deduplicates keys while preserving order, and supports trying each candidate device public key during response decryption (returning the matching key fingerprint for diagnostics). Extend the payload envelope design when backend multi-recipient fan-out is enabled so secondary devices can seamlessly read and respond to encrypted prompts.
- **Business Value**: Eliminates single-device E2EE lockout for power users running multiple mobile devices and removes 3x duplicated crypto boilerplate from `ApiClient`.
- **Effort Estimate**: M (1-2 weeks)

---

## IDEA-772: ANSI & OSC Escape-Sequence Sanitization for Untrusted Responses, Agent Names, and GitHub Titles
- **Category**: Security
- **Problem**: `hitl_cli/main.py` prints untrusted remote strings directly to the terminal via `typer.echo()`—including human responses (`request`, `notify-completion`), agent names (`agents list`), client registration metadata (`admin register-client`), and GitHub PR/issue titles (`daily-report`). Malicious or accidental CSI/OSC escape sequences (such as OSC 52 clipboard overwrites, window-title hijacking, or cursor-rewind spoofing) execute directly in the user's terminal emulator.
- **Proposed Solution**: Add a tiny `sanitize_terminal_text(text: str) -> str` helper (stripping ANSI CSI/OSC/DCS control sequences and non-printable C0/C1 characters while preserving `\n` and `\t`) and apply it whenever rendering remote strings in `main.py` when output is a TTY or by default unless `--raw` is explicitly requested. Add unit tests verifying OSC 52, CSI cursor-movement, and BEL payloads are stripped while normal Markdown/Unicode text remains intact.
- **Business Value**: Protects developer workstations from terminal spoofing and clipboard-hijacking attacks via crafted remote payloads, PR titles, or agent names.
- **Effort Estimate**: S (days)

---

## IDEA-773: Add `params` Support, `User-Agent` Header, `timeout is None` Check, and `httpx` Error Wrapping in `ApiClient`
- **Category**: Integration
- **Problem**: `ApiClient` (`hitl_cli/api_client.py:16-77`) sends no `User-Agent` header (leaving the relay blind to CLI version distribution), accepts no `params` dict on `get`/`put`/`delete` (forcing callers into manual query-string concatenation), evaluates `timeout or self.timeout` (silently converting `timeout=0` to `30.0`), and allows raw `httpx.TimeoutException`/`ConnectError` tracebacks to escape directly to users.
- **Proposed Solution**: Resolve package version via `importlib.metadata.version("hitl-cli")` to attach `User-Agent: hitl-cli/<version>` on all requests, add optional `params: dict[str, Any] | None = None` to `get`/`put`/`delete`, switch timeout resolution to `self.timeout if timeout is None else timeout` (raising `ValueError` for non-positive values), and wrap `httpx.TimeoutException`/`httpx.RequestError` into concise, actionable error messages.
- **Business Value**: Improves relay observability for safe version deprecations, prevents URL-encoding bugs on new endpoints, and turns cryptic network tracebacks into actionable messages.
- **Effort Estimate**: S (days)

---

## IDEA-774: Warn on Ignored `--agent-id`/`--agent-name` Flags and Validate `client_type` & Response Schema in `admin register-client`
- **Category**: UX
- **Problem**: In `hitl_cli/main.py` (`notify-completion` lines 306-310 and `notify` lines 364-370), passing `--agent-id` or `--agent-name` prints those values in the confirmation banner even when `--e2ee` or `HITL_API_KEY` silently discards them. Separately, `admin register-client` (`main.py:156`) accepts any arbitrary string for `--client-type` despite documenting `(desktop, mobile, web)`, and directly indexes `result['client_id']`, `result['client_type']`, and `result['agent_name']` (lines 200-203) without checking response shape.
- **Proposed Solution**: Emit a concise warning on `stderr` whenever `--agent-id` or `--agent-name` cannot be honored by the active auth mode (instead of echoing them as if active). Type `client_type` in `admin register-client` as a `Literal["desktop", "mobile", "web"]` or Typer enum choice and use validated `.get()` lookups with clear error handling when formatting the server registration response.
- **Business Value**: Eliminates misleading agent-attribution output during debugging and prevents avoidable typo/KeyError failures in OAuth client administration.
- **Effort Estimate**: S (days)

---

## IDEA-775: Consolidate Legacy `[tool.uv] dev-dependencies` into PEP 735 `[dependency-groups]` and Add `flake.nix` CI Build Check
- **Category**: Tech Debt
- **Problem**: `pyproject.toml` (lines 53-68) duplicates all five dev packages (`pytest`, `pytest-asyncio`, `pytest-cov`, `pytest-timeout`, `ruff`) across both PEP 735 `[dependency-groups]` and the deprecated `[tool.uv] dev-dependencies` table. Meanwhile, `.github/workflows/python-app.yml` runs zero Nix checks against `flake.nix`, letting Nix `propagatedBuildInputs`, versions, and check inputs silently drift out of sync with `pyproject.toml`.
- **Proposed Solution**: Remove the deprecated `[tool.uv] dev-dependencies` table from `pyproject.toml` once verified against the pinned `uv` version in CI so `[dependency-groups].dev` is the single source of truth. Add a lightweight non-blocking (or scheduled/PR) `nix flake check --no-build` / `nix build` job using `DeterminateSystems/nix-installer-action` and a cache action to `.github/workflows/python-app.yml` so Nix regressions are caught before users hit broken dev shells.
- **Business Value**: Eliminates duplicate dependency maintenance in `pyproject.toml` and keeps the repo's recommended Nix development environment continuously verified.
- **Effort Estimate**: S (days)

---

## IDEA-776: Stat-Based Transcript Stabilization Guard in `review_and_continue` Hook
- **Category**: Performance
- **Problem**: `get_last_assistant_messages()` in `hitl_cli/hooks/review_and_continue.py` (lines 55-96) unconditionally sleeps `0.5s` upfront and then executes up to six full file-read loops even when the transcript file's size and modification timestamp have not changed since the previous read. On every Claude Code or Antigravity stop event, this adds 1.5-3.0 seconds of avoidable blocking latency and repeated disk I/O.
- **Proposed Solution**: Capture `os.stat(transcript_path)` `(st_size, st_mtime_ns)` on each iteration, only re-read and re-parse the JSONL file when the stat signature changes, and exit early after one short confirmation poll when valid assistant text is already present and the file signature is unchanged. Keep a configurable `delay`/`retries` contract so existing unit tests and slow-flush files remain safe.
- **Business Value**: Cuts 1-2+ seconds of wasted stop-hook latency and redundant disk reads on every turn of long coding sessions.
- **Effort Estimate**: S (days)

---

## IDEA-777: Accept HTTP `201 Created` in `register_public_key_with_backend()` and Validate `repo`/`days` Inputs in `daily-report`
- **Category**: Integration
- **Problem**: `register_public_key_with_backend()` in `hitl_cli/crypto.py:210` checks `if response.status_code == 200:` strictly, treating a standard REST `201 Created` (or `204 No Content`) response as a key-registration failure. Separately, `_generate_report()` in `hitl_cli/main.py` validates neither `--repo` (allowing malformed slugs) nor `--days` (`days <= 0` produces a future date query like `merged:>2027-01-05` returning silently empty reports), and runs `git log origin/main` against the local checkout even when `--repo` targets a different repository.
- **Proposed Solution**: Update `register_public_key_with_backend()` to accept `response.status_code in (200, 201, 204)` with explicit regression tests. In `daily-report`, enforce `days >= 1` (`typer.Option(..., min=1)`), validate `repo` against `^[A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+$`, and skip/warn on local `git log origin/main` when the local git remote does not match `--repo`.
- **Business Value**: Prevents false E2EE key-registration failures against REST-compliant relay deployments and eliminates silently wrong `daily-report` output for bad inputs or cross-repo queries.
- **Effort Estimate**: S (days)
