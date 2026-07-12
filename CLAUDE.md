# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**NotebookLM MCP Server & CLI** - Provides programmatic access to NotebookLM (notebooklm.google.com) via both a Model Context Protocol server (`notebooklm-mcp`) and a comprehensive command-line interface (`nlm`). Both executables ship from the single `notebooklm-mcp-cli` package.

Tested with Pro/free and Google AI Ultra tier accounts. May work with NotebookLM Enterprise accounts but has not been tested.

This wraps Google's **undocumented internal `batchexecute` API** (the same API the NotebookLM web UI uses). There is no public API — everything is reverse-engineered from captured network requests, which means RPC IDs and payload shapes can change without notice. See `docs/API_REFERENCE.md` for what's been discovered so far.

## Development Commands

```bash
# Fetch latest from remote (run before git operations)
git fetch

# Install dependencies
uv tool install .

# Reinstall after code changes (ALWAYS clean cache first — the MCP server
# keeps code in memory, so a stale cache means you're testing old code)
uv cache clean && uv tool install --force .

# Run the MCP server (stdio)
notebooklm-mcp

# Run with Debug logging
notebooklm-mcp --debug

# Run as HTTP server
notebooklm-mcp --transport http --port 8000

# Run tests (excludes e2e by default via -m "not e2e" in CI; locally just `uv run pytest` runs everything)
uv run pytest

# Run a single test
uv run pytest tests/services/test_notebooks.py::test_function -v

# Lint (CI-enforced)
uv run ruff check .

# Format check (CI-enforced)
uv run ruff format --check .

# Auto-fix formatting
uv run ruff format .

# Type check (configured strict in pyproject.toml, not currently gated in CI)
uv run mypy src/
```

**Python requirement:** >=3.11

After reinstalling, restart any running MCP clients (Claude Code, Claude Desktop, etc.) before testing — they cache the server process.

## Authentication (SIMPLIFIED!)

**You only need to provide COOKIES!** The CSRF token and session ID are now **automatically extracted** when needed.

### Method 1: Chrome DevTools MCP (Recommended)

**Option A - Fast (Recommended):**
Extract CSRF token and session ID directly from network request - **no page fetch needed!**

```python
# 1. Navigate to NotebookLM page
navigate_page(url="https://notebooklm.google.com/")

# 2. Get a batchexecute request (any NotebookLM API call)
get_network_request(reqid=<any_batchexecute_request>)

# 3. Save with all three fields from the network request:
save_auth_tokens(
    cookies=<cookie_header>,
    request_body=<request_body>,  # Contains CSRF token
    request_url=<request_url>      # Contains session ID
)
```

**Option B - Minimal (slower first call):**
Save only cookies, tokens extracted from page on first API call

```python
save_auth_tokens(cookies=<cookie_header>)
```

### Method 2: Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `NOTEBOOKLM_COOKIES` | Yes | Full cookie header from Chrome DevTools |
| `NOTEBOOKLM_CSRF_TOKEN` | No | (DEPRECATED - auto-extracted) |
| `NOTEBOOKLM_SESSION_ID` | No | (DEPRECATED - auto-extracted) |
| `NOTEBOOKLM_BL` | No | Override for build label / bl URL param (auto-extracted from page) |
| `NOTEBOOKLM_HL` | No | Interface language and default artifact language (default: `en`) |
| `NOTEBOOKLM_RPC_OVERRIDES` | No | Hot-patch rotated batchexecute RPC method IDs without a release. JSON object mapping `BaseClient` RPC attribute names to new IDs, e.g. `{"RPC_LIST_NOTEBOOKS": "abc123"}` |
| `NOTEBOOKLM_MCP_CLI_PATH` | No | Override the storage directory (default `~/.notebooklm-mcp-cli`) |

### Resilience: rotated RPC IDs

NotebookLM's internal API uses short RPC "method IDs" (e.g. `wXbhsf`) that Google rotates without notice. When one rotates, calls using the old ID fail. The client now:

- **Detects drift loudly**: raises `RPCDriftError` (instead of returning silently) when the server responds with **other** `wrb.fr` RPC IDs than the one requested. An empty response still returns silently (no comparison points), so use `--debug` to inspect in that case.
- **Discovers the new ID**: run with `--debug` to log `RPC IDs in response: [...]` — the new ID for your call appears there.
- **Hot-patches without a release**: set `NOTEBOOKLM_RPC_OVERRIDES='{"RPC_LIST_NOTEBOOKS": "<new_id>"}'` (use the `RPC_*` attribute name from `core/base.py`) to override the ID for the current session. **Restart the MCP server for the override to take effect** — the env var is read once at client init, not per call. The CLI (`nlm`) picks it up on the next invocation automatically.
- **Auto-retries throttling**: `RESOURCE_EXHAUSTED` (RPC error code 8) responses are retried with exponential backoff.

### Token Expiration

- **Cookies**: Stable for weeks, but some rotate on each request
- **CSRF token**: Auto-refreshed on each client initialization
- **Session ID**: Auto-refreshed on each client initialization
- **Build label (bl)**: Auto-extracted during login and CSRF refresh; stays current with Google's build

When API calls fail with auth errors, re-extract fresh cookies from Chrome DevTools.

## Architecture

```
src/notebooklm_tools/
├── __init__.py          # Package version
├── services/             # Shared business-logic layer (v0.3.0+)
│   ├── errors.py         # ServiceError, ValidationError, NotFoundError, etc.
│   ├── _compat.py        # TypedDict shim for Python 3.11 vs 3.12+
│   ├── auth.py           # AuthHealthChecker + auth business logic (wraps core/auth.py)
│   ├── auth_replay.py    # Auth replay diagnostics (debugging stale/invalid cookies)
│   ├── batch.py          # Multi-notebook batch operations (query/add_source/create/delete/studio)
│   ├── chat.py            # Chat/query logic
│   ├── cross_notebook.py # Query multiple notebooks and aggregate results
│   ├── downloads.py       # Artifact downloading
│   ├── exports.py         # Google Docs/Sheets export
│   ├── labels.py           # Source label management (auto-label, create, rename, move, delete)
│   ├── notebooks.py        # Notebook CRUD + describe
│   ├── notes.py             # Note CRUD
│   ├── pipeline.py          # Multi-step notebook workflow automation
│   ├── research.py          # Research start/poll/import
│   ├── sharing.py            # Public link, invite, status
│   ├── smart_select.py       # Tag management + tag-based notebook selection
│   ├── sources.py             # Source add/list/sync/delete
│   └── studio.py              # Artifact creation, status, rename, delete
├── cli/                  # CLI commands and formatting (thin wrapper)
│   ├── main.py            # Typer app entry point, registers `notebook`/`source`/... command groups
│   ├── commands/           # One module per domain (notebook.py, source.py, studio.py, ...),
│   │                        #   plus verbs.py (see "Verb-first CLI" below)
│   ├── formatters.py       # Rich table / JSON output formatting
│   └── ai_docs.py          # Powers `nlm --ai` (dumps AI-assistant docs to stdout)
├── mcp/                   # MCP server + tools (thin wrapper)
│   ├── server.py           # FastMCP server facade; calls register_all_tools() at startup
│   └── tools/               # One module per domain, mirrors services/ (notebooks.py, sources.py, ...)
│       └── _utils.py         # @logged_tool() decorator + tool registry + register_all_tools()
├── core/                   # Low-level API client (no business logic)
│   ├── base.py              # BaseClient: batchexecute transport, RPC_* ID constants, RPC override loading
│   ├── client.py             # NotebookLMClient = BaseClient + domain mixins (see below)
│   ├── {sources,studio,sharing,notebooks,notes,research,download,exports,
│   │     conversation,labels}.py  # One *Mixin class per domain, composed into NotebookLMClient
│   ├── constants.py          # Code-name mappings (CodeMapper class)
│   ├── auth.py                # AuthManager for profile-based token caching
│   ├── retry.py                # Exponential backoff for 5xx/429 errors
│   ├── cookie_rotation.py       # Best-effort refresh of short-lived Google *PSIDTS cookies
│   └── models.py / data_types.py / errors.py / exceptions.py / alias.py / utils.py
└── utils/
    ├── config.py             # Storage paths (get_storage_dir, get_profile_dir, etc.) and config.toml I/O
    ├── cdp.py                 # Chrome DevTools Protocol for cookie extraction
    ├── auth_browser.py         # Browser/backend selection for interactive + headless auth
    ├── browser.py               # Browser cookie utilities
    ├── env_sanitize.py           # Env sanitization that must run before HTTP clients import
    ├── io_encoding.py             # Normalizes stdio encoding on Windows (avoids UnicodeEncodeError)
    └── wsl.py                     # WSL2 helpers for launching Windows Chrome
```

**`core/client.py`'s `NotebookLMClient`** is not one big class — it's `BaseClient` (low-level `_call_rpc` batchexecute transport + RPC ID constants) with a stack of domain `*Mixin` classes (`SourceMixin`, `StudioMixin`, `SharingMixin`, `NotebookMixin`, `NotesMixin`, `ResearchMixin`, `DownloadMixin`, `ExportMixin`, `ConversationMixin`, `LabelsMixin`) mixed in. When adding a new low-level API method, add it to the relevant mixin file in `core/`, not to `client.py` directly.

**Layering Rules (v0.3.0+):**
- `cli/` and `mcp/` are thin wrappers: they handle UX concerns (prompts, spinners, JSON responses) and delegate to `services/`
- `services/` contains all business logic, validation, and error handling. Returns typed dicts.
- `cli/` and `mcp/` must NOT import from `core/` directly — always go through `services/`
- `services/` raises `ServiceError`/`ValidationError` (from `services/errors.py`) — never raw exceptions. Chain with `raise ServiceError(...) from err` (ruff rule B904)

**Verb-first CLI:** `cli/commands/verbs.py` provides an alternative command surface (`nlm create notebook "Title"`, `nlm list notebooks`) alongside the noun-first surface (`nlm notebook create "Title"`, `nlm notebook list`) — both coexist and call the same underlying command functions. **When adding a new CLI option to a command function in `cli/commands/`, you must also add it to the corresponding wrapper in `verbs.py`** — `tests/cli/test_verbs_parity.py` enforces this in CI and fails the build if a verb wrapper is missing a parameter.

**MCP tool registration:** tools aren't registered with `@mcp.tool()` directly in each module. They're decorated with `@logged_tool()` (in `mcp/tools/_utils.py`), which adds request/response debug logging and appends them to an internal registry; `mcp/server.py` calls `register_all_tools(mcp)` once at startup to bind every registered tool to the FastMCP instance.

**Storage Structure (`~/.notebooklm-mcp-cli/`, overridable via `NOTEBOOKLM_MCP_CLI_PATH`):**
```
├── config.toml                    # CLI settings (default_profile, output format)
├── aliases.json                   # Notebook aliases
├── profiles/<name>/auth.json      # Per-profile credentials and email
├── chrome-profiles/<name>/        # Chrome sessions (multi-profile)
├── firefox-profiles/<name>/       # Firefox sessions (multi-profile, alternative CDP backend)
└── chrome-profile/                # Legacy single-profile Chrome session (pre-multi-profile)
```

**Executables:**
- `nlm` - Command-line interface
- `notebooklm-mcp` - The MCP server

## MCP Tools Provided

**39 tools total.** Several are consolidated action-dispatch tools (`source_add`, `studio_create`, `download_artifact`, `note`, `label`, `batch`, `pipeline`, `tag`) that cover many operations behind one `action`/`source_type`/`artifact_type` parameter — check each tool's docstring for the full list of supported actions.

| Tool | Purpose |
|------|---------|
| `notebook_list` | List all notebooks |
| `notebook_create` | Create new notebook |
| `notebook_get` | Get notebook details |
| `notebook_describe` | Get AI-generated summary of notebook content with keywords |
| `notebook_rename` | Rename a notebook |
| `notebook_delete` | Delete a notebook (REQUIRES confirmation) |
| `source_add` | Add source (url, text, drive, file — file covers PDF/TXT/MD/DOCX/CSV/EPUB/audio/image uploads) |
| `source_list_drive` | List sources with types, check Drive freshness |
| `source_sync_drive` | Sync stale Drive sources (REQUIRES confirmation) |
| `source_rename` | Rename a source in a notebook |
| `source_delete` | Delete a source from notebook (REQUIRES confirmation) |
| `source_describe` | Get AI-generated summary and keyword chips for a source |
| `source_get_content` | Get raw text content from a source (no AI processing). Supports `wait`, `wait_timeout`, `poll_interval` and returns `download_url` when MCP HTTP transport is active. |
| `notebook_query` | Ask questions (AI answers, persists to web UI chat history) |
| `notebook_query_start` / `notebook_query_status` | Async query variant — start a query and poll for the result separately |
| `chat_configure` | Configure chat goal/style and response length |
| `research_start` | Start Web or Drive research to discover sources |
| `research_status` | Check research progress (default: 900s wait, 30s poll). Pass `auto_import=True` to auto-import sources on completion. |
| `research_import` | Import discovered sources into notebook (manual, if `auto_import` not used) |
| `studio_create` | Generate unified content (audio, video, infographic, slides, etc., REQUIRES confirmation) |
| `studio_status` | Check studio artifact generation status |
| `studio_delete` | Delete studio artifacts (REQUIRES confirmation) |
| `studio_revise` | Revise slides in an existing slide deck (creates new artifact, REQUIRES confirmation) |
| `download_artifact` | Download any artifact (audio, video, pdf, markdown, json). Supports `wait`, `wait_timeout`, `poll_interval` and returns `download_url` when MCP HTTP transport is active. |
| `export_artifact` | Export Data Tables to Google Sheets or Reports to Google Docs |
| `note` | Create/list/update/delete notes (`action` param; delete REQUIRES confirmation) |
| `label` | Manage source labels: auto-label, list, reorganize, create, rename, set_emoji, move_source, delete (`action` param; delete and full reorganize REQUIRE confirmation) |
| `tag` | Manage notebook tags and tag-based smart selection: add, remove, list, select (`action` param) |
| `batch` | Cross-notebook batch operations: query, add_source, create, delete, studio (`action` param; delete REQUIRES confirmation) |
| `cross_notebook_query` | Query multiple notebooks with the same question and aggregate results |
| `pipeline` | Run or list multi-step notebook automation pipelines (`action` param) |
| `notebook_share_status` | Get sharing settings and collaborators |
| `notebook_share_public` | Enable/disable public link access |
| `notebook_share_invite` | Invite a single collaborator by email |
| `notebook_share_batch` | Invite multiple collaborators in one request (REQUIRES confirmation) |
| `save_auth_tokens` | Save tokens extracted via Chrome DevTools MCP |
| `refresh_auth` | Reload auth tokens or run headless auth |
| `server_info` | Report server version, check for updates against PyPI, and report auth status (via `AuthHealthChecker`) |

**IMPORTANT - Operations Requiring Confirmation (`confirm=True`):**
- `notebook_delete`, `source_delete`, `studio_delete`, `note` (delete action) — IRREVERSIBLE deletions
- `source_sync_drive` — always show stale sources first via `source_list_drive`
- `studio_create`, `studio_revise` — show settings and get user approval before generating
- `label` (delete action, or reorganize without `unlabeled_only=True`) — destructive relabeling/deletion
- `batch` (delete action) — deletes multiple notebooks at once
- `notebook_share_batch` — inviting multiple collaborators at once

## Testing Conventions

- `tests/core/` — low-level API client tests (RPC handling, retries, cookie rotation, auth)
- `tests/services/` — business logic tests, one file per `services/*.py` module (the primary place to add tests for new features)
- `tests/cli/` — CLI command/formatting tests, including `test_verbs_parity.py` (enforces verb/noun wrapper parity)
- `tests/manual/` — scripts run by hand, not part of the automated suite
- Top-level `tests/*.py` — cross-cutting tests (auth migration, CDP, MCP end-to-end, file upload)
- Pytest markers: `e2e` (requires live authentication, excluded from CI via `-m "not e2e"`) and `integration`

**Automated tests alone are not sufficient** — per `CONTRIBUTING.md`, new features must be manually verified through **both** `nlm <command>` (CLI) and the equivalent MCP tool (restart the MCP client after reinstalling) before being considered done.

## Adding a New Feature

This project wraps an undocumented API, so new features start from a captured network request, not from a spec:

1. Open Chrome DevTools → Network tab, perform the action in the NotebookLM web UI, and copy the `batchexecute` request's `f.req` payload and response body
2. Document the RPC ID and param structure in `docs/API_REFERENCE.md`
3. Add the low-level API method to the relevant mixin in `core/` (e.g. `core/sources.py` for `SourceMixin`)
4. Add business logic, validation, and error handling in the matching `services/*.py` module
5. Add a thin wrapper in `mcp/tools/*.py` (decorated with `@logged_tool()`, and add the import to `mcp/tools/__init__.py`) and in `cli/commands/*.py` — then mirror any new CLI option into `cli/commands/verbs.py` (`test_verbs_parity.py` fails CI otherwise)
6. Think in full circles — create, status, download — a half-implemented feature (e.g. creation without status parsing) creates gaps that are easy to miss
7. Write unit tests in `tests/services/`
8. Manually verify via both `nlm <command>` and the MCP tool
9. Add a test case to `docs/MCP_CLI_TEST_PLAN.md`
10. Update the "Features NOT Yet Implemented" section below if it changes the answer

Validate the core API call works in a standalone Python script before wiring up the MCP tool or CLI command — it isolates whether a bug is in the API call or in the wrapper.

If a user reports a failure you can't reproduce, Google may have rotated the RPC ID for their region/account. Ask for their raw `f.req` payload, compare against the current code, and consider a dual-RPC fallback (try new ID, fall back to old) — see `add_url_source()` in `core/sources.py` for an example.

## Features NOT Yet Implemented

None - all NotebookLM features that can be accessed programmatically are implemented.

## Troubleshooting

### "401 Unauthorized" or "403 Forbidden"
- Cookies or CSRF token expired
- Re-extract from Chrome DevTools

### "Invalid CSRF token"
- The `at=` value expired
- Must match the current session

### Empty notebook list
- Session might be for a different Google account
- Verify you're logged into the correct account

### Rate limit errors
- Free tier: ~50 queries/day
- Wait until the next day or upgrade to Plus

## Documentation

- **[docs/API_REFERENCE.md](./docs/API_REFERENCE.md)** — RPC IDs, param structures, response formats for every discovered endpoint. Read when debugging API issues, adding features, or understanding internal API behavior.
- **[docs/MCP_CLI_TEST_PLAN.md](./docs/MCP_CLI_TEST_PLAN.md)** — Step-by-step manual test cases for all MCP tools and CLI commands. Use after code changes to validate functionality.
- **[docs/GETTING_STARTED.md](./docs/GETTING_STARTED.md)** — Install, login, agent setup, migration from other NotebookLM MCPs
- **[docs/CLI_GUIDE.md](./docs/CLI_GUIDE.md)** — Complete CLI command reference
- **[docs/MCP_GUIDE.md](./docs/MCP_GUIDE.md)** — Full MCP tool reference with examples, server options, HTTP transport, context window management
- **[docs/AUTHENTICATION.md](./docs/AUTHENTICATION.md)** — Auth setup and troubleshooting in depth
- **[docs/REMOTE_MCP.md](./docs/REMOTE_MCP.md)** — Web/mobile connector feasibility, security, and auth limitations for remote deployment
- **[docs/WSL_SETUP.md](./docs/WSL_SETUP.md)** — WSL2-specific setup (launching Windows Chrome from WSL)
- **[docs/KNOWN_ISSUES.md](./docs/KNOWN_ISSUES.md)** — Known limitations and open issues
- **[docs/FILE_UPLOAD_IMPLEMENTATION.md](./docs/FILE_UPLOAD_IMPLEMENTATION.md)** — Internals of the file-upload source type
- **[docs/MULTI_USER_ANALYSIS.md](./docs/MULTI_USER_ANALYSIS.md)** — Analysis of multi-user/profile support

## Security

This is a security-conscious codebase (see `CONTRIBUTING.md` for the full list):

- Never commit cookies, tokens, or credentials — not in code, tests, or examples
- Validate output paths: downloads must not write to sensitive directories (`.ssh`, `.aws`, `.gnupg`, etc.)
- Validate URLs: base URLs must be HTTPS and on the Google domain allowlist
- Auth files and debug output use restrictive permissions (`0o600` / `0o700`)
- Never pass user input to shell commands unsanitized

## Contributing

**Bumping the version:** the `Version Alignment Check` workflow (`.github/workflows/version-check.yml`, plus `release-gate.yml` on publish) requires the **same** version in all 5 of these files — bump them together or CI fails:

- `pyproject.toml` → `version = "X.Y.Z"`
- `src/notebooklm_tools/__init__.py` → `__version__ = "X.Y.Z"`
- `src/notebooklm_tools/data/SKILL.md` → `version: "X.Y.Z"`
- `src/notebooklm_tools/data/AGENTS_SECTION.md` → `<!-- nlm-version: X.Y.Z -->`
- `desktop-extension/manifest.json` → `"version": "X.Y.Z"`

**CHANGELOG.md is also REQUIRED on every release** — add the `[X.Y.Z]` section at the top of `CHANGELOG.md` BEFORE committing the version bump. This is not optional and is not covered by the CI version-alignment check. Include:
- A dated header: `## [X.Y.Z] - YYYY-MM-DD`
- All Added / Fixed / Changed / Removed sections with full descriptions
- Community credits with contributor GitHub handles and PR/issue links (e.g. "Thanks to **@username** for …")
- DO NOT claim CHANGELOG.md was updated without verifying the file was actually modified in the commit

**Don't bump the version yourself unless asked** — per `CONTRIBUTING.md`, the maintainer handles versioning and releases for external contributions. One feature/fix per PR; don't add `Co-authored-by` trailers.

See [CONTRIBUTING.md](./CONTRIBUTING.md) for the full contributor workflow.

## License

MIT License
