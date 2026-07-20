# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**NotebookLM MCP Server & CLI** - Provides programmatic access to NotebookLM (notebooklm.google.com) via both a Model Context Protocol server and a comprehensive command-line interface. The package wraps Google's undocumented internal `batchexecute` API — there is no public NotebookLM API, so everything here is reverse-engineered from captured browser network traffic.

Tested with Pro/free and Google AI Ultra tier accounts. May work with NotebookLM Enterprise accounts but has not been tested.

## Development Commands

```bash
# Install dependencies (editable, from source)
uv tool install .

# Reinstall after code changes (ALWAYS clean cache first — the MCP server
# keeps code in memory, so stale installs silently test old code)
uv cache clean && uv tool install --force .

# Authenticate (opens Chrome for Google login)
nlm login
nlm login --check

# Run the MCP server (stdio)
notebooklm-mcp

# Run with Debug logging
notebooklm-mcp --debug

# Run as HTTP server
notebooklm-mcp --transport http --port 8000

# Lint / format (both required, run as separate CI steps)
uv run ruff check .
uv run ruff format --check .
uv run ruff format .          # auto-fix formatting

# Type check (configured strict in pyproject.toml; not currently run in CI)
uv run mypy src

# Run tests
uv run pytest

# Run a single test
uv run pytest tests/test_file.py::test_function -v

# Run only unit tests, skipping live-auth e2e tests (what CI runs)
uv run pytest -v --tb=short -m "not e2e"
```

**Python requirement:** >=3.11

After making code changes, you must reinstall (`uv cache clean && uv tool install --force .`) and restart any running MCP clients (Claude Code, Claude Desktop, etc.) before manually testing — otherwise you're exercising the previously installed build.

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

### Resilience: rotated RPC IDs

NotebookLM's internal API uses short RPC "method IDs" (e.g. `wXbhsf`) that Google rotates without notice. When one rotates, calls using the old ID fail. The client now:

- **Detects drift loudly**: raises `RPCDriftError` (instead of returning silently) when the server responds with **other** `wrb.fr` RPC IDs than the one requested. An empty response still returns silently (no comparison points), so use `--debug` to inspect in that case.
- **Discovers the new ID**: run with `--debug` to log `RPC IDs in response: [...]` — the new ID for your call appears there.
- **Hot-patches without a release**: set `NOTEBOOKLM_RPC_OVERRIDES='{"RPC_LIST_NOTEBOOKS": "<new_id>"}'` (use the `RPC_*` attribute name from `core/base.py`) to override the ID for the current session. **Restart the MCP server for the override to take effect** — the env var is read once at client init, not per call. The CLI (`nlm`) picks it up on the next invocation automatically.
- **Auto-retries throttling**: `RESOURCE_EXHAUSTED` (RPC error code 8) responses are retried with exponential backoff.
- **Dual-RPC fallback for rolling rollouts**: when Google gradually migrates an endpoint to a new RPC ID (by region/account), the client tries the new ID first and falls back to the old one. See `add_url_source()` in `core/sources.py` for the reference pattern.

### Token Expiration

- **Cookies**: Stable for weeks, but some rotate on each request
- **CSRF token**: Auto-refreshed on each client initialization
- **Session ID**: Auto-refreshed on each client initialization
- **Build label (bl)**: Auto-extracted during login and CSRF refresh; stays current with Google's build

When API calls fail with auth errors, re-extract fresh cookies from Chrome DevTools.

## Architecture

```
src/notebooklm_tools/
├── __init__.py          # Package version (must stay aligned — see "Bumping the version")
├── core/                 # Low-level API client — no business logic, no validation
│   ├── base.py           # BaseClient: RPC_* method-ID constants, batchexecute plumbing, overrides
│   ├── client.py          # NotebookLMClient: composes the domain mixins below into one client
│   ├── notebooks.py, sources.py, studio.py, research.py, sharing.py, notes.py,
│   │   exports.py, download.py, conversation.py, labels.py   # One mixin per API domain
│   ├── auth.py            # AuthManager: profile-based token caching/refresh
│   ├── cookie_rotation.py # Detects and persists rotated cookies from responses
│   ├── constants.py       # CodeMapper: code<->name mappings for artifact/source types
│   ├── data_types.py, models.py   # Typed request/response shapes
│   ├── retry.py           # Exponential backoff for RESOURCE_EXHAUSTED
│   └── errors.py, exceptions.py   # Low-level exceptions (e.g. RPCDriftError)
├── services/             # Business logic layer — the only thing cli/ and mcp/ may call
│   ├── errors.py          # ServiceError, ValidationError, NotFoundError, CreationError, ExportError
│   ├── notebooks.py, sources.py, studio.py, research.py, sharing.py, notes.py,
│   │   chat.py, downloads.py, exports.py, labels.py   # One module per domain, mirrors core/
│   ├── batch.py           # Multi-notebook query/add_source/create/delete/studio
│   ├── cross_notebook.py  # Query many notebooks at once, aggregated + per-notebook citations
│   ├── pipeline.py         # Multi-step notebook workflows (builtin + user-defined)
│   ├── smart_select.py    # Notebook tagging + tag-based notebook selection
│   ├── auth.py, auth_replay.py   # Auth service + diagnostic replay of failed auth
│   └── _compat.py         # Back-compat shims
├── cli/                  # `nlm` — thin wrapper: prompts, spinners, table/JSON output
│   ├── main.py             # Typer app entry point (`cli_main`)
│   ├── commands/           # One module per command group (notebook, source, studio, research,
│   │   share, note, batch, cross, pipeline, label, tag, download, export, chat, alias,
│   │   config, doctor, setup, skill, repl)
│   ├── commands/verbs.py   # Flat "verb" wrappers (e.g. `create_audio_verb`) called directly,
│   │   not through Typer — see "CLI verb wrapper parity" below
│   ├── formatters.py       # Rich table/JSON output formatting
│   └── ai_docs.py          # Powers `nlm --ai` (machine-readable docs for agents)
├── mcp/                  # `notebooklm-mcp` — thin wrapper, mirrors cli/ one tool per action
│   ├── server.py            # FastMCP server facade / entry point (`main`)
│   └── tools/               # One module per domain; simple tools are one function per action,
│       │                    # complex domains (batch, pipeline, label, tag) use one consolidated
│       │                    # tool with an `action` parameter to keep the tool count manageable
│       └── _utils.py         # ResultDict, error_result, get_client, @logged_tool decorator
├── data/                 # Packaged docs shipped to end users, not just repo docs
│   ├── SKILL.md             # Installed by `nlm skill install` for Claude Code/Cline/etc.
│   ├── AGENTS_SECTION.md    # Snippet merged into agent-specific docs (Codex/AGENTS.md style)
│   └── references/          # Command reference, workflows, studio prompting guide, troubleshooting
└── utils/
    ├── config.py           # Configuration and storage paths
    ├── cdp.py               # Chrome DevTools Protocol cookie extraction
    ├── auth_browser.py, browser.py   # Headless/interactive browser-driven login
    ├── env_sanitize.py, io_encoding.py, wsl.py   # Cross-platform hardening (Windows/WSL)
```

**Layering Rules:**
- `cli/` and `mcp/` are thin wrappers: they handle UX concerns (prompts, spinners, JSON responses) and delegate to `services/`
- `services/` contains all business logic, validation, and error handling. Returns typed dicts (`ResultDict`)
- `cli/` and `mcp/` must NOT import from `core/` directly — always go through `services/`
- `services/` raises `ServiceError`/`ValidationError`/`NotFoundError` — never raw exceptions. Chain the original exception (`raise ServiceError(...) from err`, enforced by ruff rule `B904`)
- Destructive or long-running operations (delete, sync, studio creation, slide revision) require an explicit `confirm=True` from the caller — show the user what will happen first

**CLI verb wrapper parity:** `cli/commands/verbs.py` defines flat wrapper functions (e.g. `create_audio_verb`) that call the underlying command function directly instead of through Typer, so any parameter the wrapper doesn't explicitly pass gets Typer's raw `OptionInfo` default instead of a resolved value. When you add a new option to a command function in `cli/commands/`, you **must** also add it to its verb wrapper — `tests/cli/test_verbs_parity.py` inspects both signatures and fails CI if one is missing.

**Storage Structure (`~/.notebooklm-mcp-cli/`):**
```
├── config.toml                    # CLI settings (default_profile, output format)
├── aliases.json                   # Notebook aliases
├── profiles/<name>/auth.json      # Per-profile credentials and email
├── chrome-profile/                # Chrome session (single-profile/legacy)
└── chrome-profiles/<name>/        # Chrome sessions (multi-profile)
```

**Executables:**
- `nlm` - Command-line interface
- `notebooklm-mcp` - The MCP server

## Adding a New Feature

This project wraps an undocumented API — the only reliable way to implement something new is to capture the real network request the web UI makes, then implement it end-to-end (create, status, download — a half-implemented feature, e.g. creation without status parsing, creates gaps that are easy to miss):

1. Capture the request in Chrome DevTools (Network tab, filter `batchexecute`, copy `f.req` and the response body)
2. Document the RPC ID and param structure in `docs/API_REFERENCE.md`
3. Add the low-level API method in `core/client.py` (or the relevant domain mixin)
4. Validate the raw API call works with a quick standalone Python script before wiring up any wrapper
5. Add business logic/validation in the appropriate `services/*.py` module
6. Add a thin wrapper in `mcp/tools/*.py` and `cli/commands/*.py` — and update `cli/commands/verbs.py` if the CLI command gained a new option
7. Write unit tests for the service function in `tests/services/`
8. Manually verify via **both** `nlm <command>` and the MCP tool (restart the MCP client after reinstalling)
9. Add a test case to `docs/MCP_CLI_TEST_PLAN.md`

For the full contributor workflow (commit conventions, security checklist, PR guidelines), see `CONTRIBUTING.md`.

## MCP Tools Provided

Most tools map one-to-one to an action. A few multi-action domains are consolidated into a single tool with an `action` parameter to keep the total tool count manageable (the server exposes ~39 tools total; disable it when not in use to save context — see README's Context Window Warning).

| Tool | Purpose |
|------|---------|
| `notebook_list` | List all notebooks |
| `notebook_create` | Create new notebook |
| `notebook_get` | Get notebook details |
| `notebook_describe` | Get AI-generated summary of notebook content with keywords |
| `source_describe` | Get AI-generated summary and keyword chips for a source |
| `source_get_content` | Get raw text content from a source (no AI processing). Supports `wait`, `wait_timeout`, `poll_interval` params and returns `download_url` when MCP HTTP transport is active. |
| `source_add_chatgpt_file` | Add a ChatGPT-uploaded file to a notebook (supports `openai/fileParams`). Supports `wait`, `wait_timeout`, `cleanup` params. |
| `notebook_rename` | Rename a notebook |
| `chat_configure` | Configure chat goal/style and response length |
| `notebook_delete` | Delete a notebook (REQUIRES confirmation) |
| `source_add` | Add source (url, text, drive, file) |
| `notebook_query` | Ask questions (AI answers!) |
| `source_list_drive` | List sources with types, check Drive freshness |
| `source_sync_drive` | Sync stale Drive sources (REQUIRES confirmation) |
| `source_rename` | Rename a source in a notebook |
| `source_delete` | Delete a source from notebook (REQUIRES confirmation) |
| `research_start` | Start Web or Drive research to discover sources |
| `research_status` | Check research progress (default: 900s wait, 30s poll). Pass `auto_import=True` to automatically import sources on completion — no separate `research_import` call needed. |
| `research_import` | Import discovered sources into notebook (manual, if `auto_import` not used) |
| `studio_create` | Generate unified content (audio, video, infographic, slides, etc.) |
| `download_artifact` | Download any artifact (audio, video, pdf, markdown, json). Supports `wait`, `wait_timeout`, `poll_interval` params and returns `download_url` when MCP HTTP transport is active. |
| `export_artifact` | Export Data Tables to Google Sheets or Reports to Google Docs |
| `studio_status` | Check studio artifact generation status |
| `studio_delete` | Delete studio artifacts (REQUIRES confirmation) |
| `studio_revise` | Revise slides in an existing slide deck (creates new artifact, REQUIRES confirmation) |
| `notebook_share_status` | Get sharing settings and collaborators |
| `notebook_share_public` | Enable/disable public link access |
| `notebook_share_invite` | Invite collaborator by email |
| `save_auth_tokens` | Save tokens extracted via Chrome DevTools MCP |
| `refresh_auth` | Reload auth tokens or run headless auth |
| `note_create` | Create a note in a notebook |
| `note_list` | List all notes in a notebook |
| `note_update` | Update a note's content or title |
| `note_delete` | Delete a note (REQUIRES confirmation) |
| `label` | Consolidated source-label tool. `action`: `auto`, `list`, `reorganize`, `create`, `rename`, `set_emoji`, `move_source`, `delete` |
| `tag` | Consolidated notebook-tag tool for smart selection. `action`: `add`, `remove`, `list`, `select` |
| `batch` | Multi-notebook operations. `action`: `query`, `add_source`, `create`, `delete` (REQUIRES confirmation), `studio` |
| `cross_notebook_query` | Query multiple notebooks by name/tag/all=True and get an aggregated answer with per-notebook citations |
| `pipeline` | Multi-step notebook workflows. `action`: `run` (executes a named pipeline, e.g. `ingest-and-podcast`), `list` |

**IMPORTANT - Operations Requiring Confirmation:**
- `notebook_delete` requires `confirm=True` - deletion is IRREVERSIBLE
- `source_delete` requires `confirm=True` - deletion is IRREVERSIBLE
- `source_sync_drive` requires `confirm=True` - always show stale sources first via `source_list_drive`
- All studio creation tools require `confirm=True` - show settings and get user approval first
- `studio_delete` requires `confirm=True` - list artifacts first via `studio_status`, deletion is IRREVERSIBLE
- `studio_revise` requires `confirm=True` - creates a new artifact with revisions applied
- `note_delete` requires `confirm=True` - deletion is IRREVERSIBLE
- `label` requires `confirm=True` for `delete`, and for `reorganize` unless `unlabeled_only=True`
- `batch` requires `confirm=True` for `action=delete`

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

### API Reference

**For detailed API documentation** (RPC IDs, parameter structures, response formats), see:

**[docs/API_REFERENCE.md](./docs/API_REFERENCE.md)**

This includes:
- All discovered RPC endpoints and their parameters
- Source type structures (URL, text, Drive)
- Studio content creation (audio, video, reports, etc.)
- Research workflow details
- Mind map generation process
- Source metadata structures

Only read API_REFERENCE.md when:
- Debugging API issues
- Adding new features
- Understanding internal API behavior

### MCP Test Plan

**For comprehensive MCP tool testing**, see:

**[docs/MCP_CLI_TEST_PLAN.md](./docs/MCP_CLI_TEST_PLAN.md)**

This includes:
- Step-by-step test cases for MCP tools and CLI commands
- Authentication and basic operations tests
- Source management and Drive sync tests
- Studio content generation tests (audio, video, infographics, etc.)
- Quick copy-paste test prompts for validation

Use this test plan when:
- Validating MCP server functionality after code changes
- Testing new tool implementations
- Debugging MCP tool issues

### Other user-facing docs

`docs/GETTING_STARTED.md`, `docs/CLI_GUIDE.md`, and `docs/MCP_GUIDE.md` are the install/usage docs referenced from the README — update them alongside code changes that affect setup or the command/tool surface. `docs/AUTHENTICATION.md`, `docs/REMOTE_MCP.md`, `docs/WSL_SETUP.md`, and `docs/KNOWN_ISSUES.md` cover narrower troubleshooting/deployment scenarios.

## Contributing

See **[CONTRIBUTING.md](./CONTRIBUTING.md)** for the full contributor workflow: dev setup, commit message conventions (Conventional Commits), security checklist (no committed credentials, HTTPS/domain-allowlisted URLs, restrictive file permissions, no command injection), and PR guidelines (one feature per PR, don't bump the version yourself, no `Co-authored-by` trailers).

**Bumping the version:** the `Version Alignment Check` workflow (`.github/workflows/version-check.yml`) requires the **same** version in all 5 of these files — bump them together or CI fails:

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

## License

MIT License
