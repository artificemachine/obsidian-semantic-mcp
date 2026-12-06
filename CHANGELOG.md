# Changelog

All notable changes to this project will be documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

- 2026-10-07: fix(tests): install locked runtime dependencies before installing the built wheel in isolated artifact fixtures, avoiding offline registry-metadata assumptions on clean CI runners.

- 2026-10-07: feat(setup): preserve the saved retrieval backend across Docker rebuild/update, reject missing Caasiopeia credentials before deployment changes, and retain unrelated environment settings during removal. Version 0.20.0 adds installed-wheel regression coverage for both retrieval backends.

- 2026-10-07: feat(setup): offer explicit local or Caasiopeia retrieval selection in every setup mode; validate connectivity before provisioning, preserve non-secret settings, and keep the Caasiopeia API key environment-only.

- 2026-10-07: feat(cli): add `osm open --vault` for existing Markdown desktop tabs through encoded Obsidian URIs, with explicit `--base`, batch path validation, containment checks, content hashes, dry-run, and native macOS/Linux/Windows dispatch. The optional desktop CLI is not required; dispatch success is reported separately from tab selection.

- 2026-08-26: fix(dashboard): serve requests with `ThreadingHTTPServer` so one slow client cannot block health checks or other dashboard users. Added a concurrent-request regression test.
- 2026-07-21: docs(agents): add GEMINI.md agent home for Gemini CLI. Completes the agent-instruction-files trio (CLAUDE.md, AGENTS.md, GEMINI.md) per global rule 19.
- 2026-07-21: docs(audit): record 2026-07-21 production-ready audit (docs/audits/2026-07-21-production-ready.md). Verdict: READY → strict READY once the 4 follow-up PRs in this release land.
- 2026-07-21: feat(osm-init): auto-generate DASHBOARD_TOKEN into .env so Docker installs no longer get an invisible ephemeral container-side token. `_generate_dashboard_token()` mirrors `config.resolve_dashboard_token()` precedence (env > `~/.config/obsidian-semantic-mcp/dashboard_token` > `secrets.token_urlsafe(32)`); `write_env()` takes an optional `dashboard_token=` kwarg. Closes the install gap surfaced during the v0.15.0 upgrade on this machine. TDD: 2 new tests in TestWriteEnv. Suite 444→446, 0 fail. (v0.15.1)
- 2026-07-21: chore(shipguard): suppress known PY-007 / SC-004 false positives via `.shipguard.yml` `exclude_paths`. Findings 12→7. `src/dashboard.py` (vault_clause hardcoded literal) + generated caches (`.ruff_cache/`, `.pytest_cache/`, `__pycache__/`, `.coverage`). Replaced the misleading `rule_config.PY-007.skip_paths` block with a documented no-op + note: verified by reading shipguard 0.5.2 source that knob isn't honored; the working mechanism is `exclude_paths`. (v0.15.1)
- 2026-07-21: chore(coverage): enforce `fail_under = 50` in `[tool.coverage.report]`. Suite 446 pass / 0 fail / 0 skip, 58.28% total. Replaces the stale comment ("set a floor once a stable baseline is established") — the baseline IS established. (v0.15.1)
- 2026-07-21: test(dashboard): update stale smoke test `test_unknown_post_path_returns_404` to expect 401 (was 404). Since v0.15.0, `do_POST` calls `_require_auth()` before routing — auth-first is intentional design (no path enumeration without a token). Closes the last remaining test-suite defect from the 2026-07-21 HIRE-READY audit. (v0.15.1)
- 2026-07-21: chore(lint): resolve 20 ruff F401/E701 findings across 8 files (7 test files + `src/server.py` unused `import json`); `tests/test_unit.py:835-838` split 4 multi-statement lines into idiomatic Python. Suite 443→444 pass, 0 fail. (v0.15.1)
- 2026-07-21: docs: align CODE_OF_CONDUCT.md with concise 5-line CoC (replaces Contributor Covenant boilerplate with internal style)

## [0.8.0] — 2026-04-28

### Added
- **PollingObserver fallback for network filesystem vaults.** The native watchdog `Observer` relies on OS-level filesystem events (`inotify` on Linux, `ReadDirectoryChangesW` on Windows) that don't fire for writes made by remote clients on NFS/SMB network mounts, so new/changed notes were silently missed. Added a `PollingObserver` fallback controlled by `VAULT_WATCH_POLLING` (auto/true/false, default: auto) and `VAULT_POLL_INTERVAL` (seconds, default: 10). Auto-detection uses UNC path detection, `GetDriveTypeW` → `net use` → `wmic` on Windows, and `/proc/mounts` fstype check on Linux. Contributed by @yjjoeathome-byte in #14.

### Fixed
- `osm init` wrote the OpenCode MCP config entry to `~/.opencode.json` (standard MCP format), but OpenCode v1.14+ reads from `~/.config/opencode/opencode.json` using its own native format (`mcp` key, `command` as a flat array, `type: "local"`, `enabled: true`). Fixed `_opencode_cfg_path()` to target the correct path, `update_opencode_config()` to convert the standard entry to OpenCode's native format, and `remove_opencode_config()` / `osm status` to read from the `mcp` key instead of `mcpServers`. OpenCode now correctly sees `obsidian-semantic` as connected.

## [0.7.1] — 2026-04-20

### Fixed
- `osm update` was a silent no-op for the default install. The command previously ran only `docker compose pull mcp-server dashboard`, but those two services use `build: .` in `docker-compose.yml` — `pull` does nothing for build-based services, so no local code was ever refreshed. Fixed by running `compose pull postgres ollama` (refreshes image-based services) followed by `compose build --pull mcp-server dashboard` (pulls the latest base image and rebuilds the two custom services from the current source tree), then `compose up -d mcp-server dashboard`. Covers both the default source-build install and a hypothetical image-based install without branching logic.

## [0.7.0] — 2026-04-20

### Added
- **OpenCode support.** `osm init` now writes the obsidian-semantic MCP entry into `~/.opencode.json` (cross-platform) alongside Claude Desktop and the Claude Code CLI. `osm status` reports OpenCode registration; `osm remove` cleans it up. New helper `register_with_clients()` fans out to every supported MCP client in one call, so adding a fourth (Continue / Cursor / Codex CLI) is a one-line change.

### Changed
- `_docker_entry()` now resolves the actual `mcp-server` container name via `docker compose ps` instead of guessing `<dir>-mcp-server-1`. The generated MCP client entries stay correct when users set `COMPOSE_PROJECT_NAME`, run `docker compose -p custom`, or cloned the repo into a renamed directory. Falls back to the previous behavior if docker is unreachable.

## [0.6.0] — 2026-04-20

### Added
- `osm version` — print installed CLI version and check the latest GitHub release tag, with a one-line hint when a newer release is available.
- `osm update` — pull the latest `mcp-server` and `dashboard` Docker images and restart only those services (matches `osm rebuild`'s scope so non-full-docker installs aren't disturbed). Reports CLI drift and prints the reinstall one-liner when the CLI itself is behind.

### Changed
- Consolidated the `celstnblacc/obsidian-semantic-mcp` repo identifier into a single `_GITHUB_REPO` constant; `_INSTALL_URL` and the generated launcher scripts now derive from it.

## [0.5.13] — 2026-04-20

### Changed
- `index_vault` now batches embeddings via Ollama's `/api/embed` endpoint (Ollama 0.4+) — `EMBED_BATCH_SIZE` items (default 16) per HTTP call instead of one request per note. Eliminates ~14 of every 15 round-trips during a full rebuild and dramatically reduces the surface area for Ollama timeouts under load.
- On batch failure (older Ollama, network blip, or empty embedding for an item), each chunk transparently falls back to per-item `embed()` so no notes are silently dropped.

### Added
- `EMBED_BATCH_SIZE` env var (default 16) to tune the per-call batch size.
- `prune_orphans()` deletes DB rows whose `path` no longer exists on disk — fixes the slow drift between `indexed_count` and `vault_file_count` that builds up after files are deleted, vault paths change, or `OBSIDIAN_IGNORE_PATHS` is updated. Exposed as `POST /api/prune` on the dashboard.

## [0.5.12] — 2026-04-19

### Added
- `--vault-fs <auto|local|nfs|cifs>` flag for `osm init`. With `nfs` / `cifs`, the generated `docker-compose.override.yml` backs each vault with a Docker named volume using NFS or CIFS driver_opts instead of a bind mount — the path that finally works for Windows + NAS setups where bind-mounts of network drives silently mount empty directories.
- `--vault-cifs-user` / `--vault-cifs-pass` flags for SMB credentials.
- `osm remove` now drops `obsidian_vault_*` named volumes referenced by the generated override, so a teardown after `--vault-fs=nfs|cifs` doesn't leak Docker volume references that re-attach on next install.
- README "Alternative: native NFS / CIFS named volumes" section documenting the new flag, syntax, and v1 limitations (no Kerberos, no credential files).

## [0.5.11] — 2026-04-19

### Fixed
- `osm init` now surfaces `docker compose ps -a` and per-container logs immediately when `docker compose up` exits non-zero, instead of letting the postgres health check time out 90 s later. On Windows, a UNC / drive-letter bind-mount failure now points the user at the WSL2 workaround.

### Added
- README "Windows + network vault" section covering the WSL2 mount recipe for NFS / SMB vaults.

## [0.5.10] — 2026-04-19

### Fixed
- `index_vault` now retries failed embeds once and surfaces persistent failures via `get_last_rebuild_failures()`, exposed as `last_rebuild_failed_count` / `last_rebuild_failed_sample` in `/api/stats` — prevents silent data loss when Ollama wedges mid-rebuild

## [0.5.9] — 2026-04-17

### Fixed
- `osm status` now probes Ollama embeddings in addition to daemon reachability, so it reports the "daemon is up but inference is broken" failure mode directly

### Changed
- `docs/RUNBOOK.md` and `README.md` now document the Ollama inference probe and the macOS/Homebrew recovery path: `brew services restart ollama`

## [0.5.8] — 2026-04-15

### Changed
- Add `nul` to `.gitignore` to prevent accidental Windows/Git-Bash redirection artifact from being tracked

---

## [0.5.7] — 2026-04-15

### Changed
- Clarify `osm` CLI terminology in `CLAUDE.md` and `AGENTS.md` to avoid confusion with OpenStreetMap
- Expand `README.md` with full `osm` command reference and flag documentation
- Add `CONTRIBUTING.md` guidelines

---

## [0.5.6] — 2026-04-14

### Changed
- Installer wizard and help banner now display the release version so users can verify the tagged build they are running

---

## [0.5.5] — 2026-04-14

### Added
- `osm dashboard` command — opens the monitoring dashboard (http://localhost:8484) in the default browser; warns if the stack is not running
- `osm init` now offers to install Docker Desktop automatically when missing (`brew` on macOS, `winget` on Windows, `get.docker.com` on Linux)
- `osm init` offers to start Docker Desktop when the daemon is not running and waits for it to become ready
- `[build-system]` added to `pyproject.toml` so `uv` registers the `osm` console script entry point

### Fixed
- Unicode output (box-drawing, checkmarks) no longer crashes on Windows cp1252 consoles — stdout/stderr are wrapped with UTF-8 encoding

### Changed
- Docker Hub CI workflow now runs tests before publishing and builds multi-arch images (amd64 + arm64)
- Tests workflow is now callable as a reusable workflow

---

## [0.5.4] — 2026-04-13

### Fixed
- `osm_init.py` Windows launcher parity: `_link_osm_to_path()` now writes `osm.cmd` (batch wrapper → `scripts\osm.ps1`) on Windows and a bash script on macOS/Linux; `_osm_launcher_path()` returns the platform-correct path; `cmd_remove()` deletes the right file on every platform
- Dashboard `_get_vault_stats()` now uses `_should_skip_path()` instead of a hand-rolled dotfile filter, so `archive/` and `OBSIDIAN_IGNORE_PATHS` are respected; counts now span all `VAULT_PATHS` in multi-vault mode
- Dashboard `_get_db_stats()` recent-notes paths are now relativized against the correct vault root in multi-vault mode
- `test_e2e.py` harness now validates `DATABASE_URL` or `POSTGRES_PASSWORD` is present before spawning the server subprocess, with a clear actionable error if missing
- CI `shipguard` scanner pinned as a dev dependency in `pyproject.toml` (managed via `uv.lock`) and removed from the workflow install step

### Changed
- `src/dashboard.py` imports `_should_skip_path` from `server` — vault stats and indexer now share a single exclusion code path
- `tests/test_unit.py` extended with 21 new tests covering launcher platform parity, dashboard archive exclusion, multi-vault stat counting, multi-vault recent-note relativization, E2E harness env validation, and CI pinning governance
- README native test commands updated to include the required `DATABASE_URL` env var
- README test count and osm Windows launcher description updated
- `docs/RUNBOOK.md` Install/Repair section now documents the platform-specific launcher shape (`osm` bash script vs `osm.cmd` batch wrapper)
- `docs/ARCHITECTURE.md` dashboard extension note updated to reflect that stats span all configured vaults via the shared skip filter

---

## [0.5.3] — 2026-04-06

### Added
- `OBSIDIAN_IGNORE_PATHS` support for vault-relative exclusion segments, with `archive` excluded by default and opt-in override support for archived notes

### Changed
- `src/server.py` now skips `archive/` content during indexing and watcher handling by default
- `README.md` and `docs/RUNBOOK.md` now document the archive exclusion behavior and override

### Fixed
- `osm_init.py` now resolves the osm launcher path through a helper so `cmd_remove()` is testable without touching the real home directory
- `tests/test_osm_commands.py` now redirects launcher deletion to a temp path during tests

---

## [0.5.1] — 2026-03-22

### Added
- `scripts/osm.ps1` — PowerShell CLI wrapper for Windows users

### Changed
- README updated to document both `scripts/osm` (macOS/Linux) and `scripts/osm.ps1` (Windows) wrappers

---

## [0.5.0] — 2026-03-22

### Added
- Multi-vault support in setup wizard — collect multiple vault paths interactively
- `docker-compose.override.yml` auto-generated for multi-vault Docker volume mounts
- `OBSIDIAN_VAULTS` env var written to `.env` when multiple vaults selected

---

## [0.4.0] — 2026-03-22

### Added
- Windows support in setup wizard — Docker-only modes with WSL2 backend detection
- Claude Desktop config path detection for Windows (`%APPDATA%\Claude\`)
- Windows uv installer in README Quick Start section
- `Dockerfile.dashboard` — dedicated Docker image for the dashboard (enables Docker Hub publish)
- ShipGuard SAST scan step in GitHub Actions CI pipeline
- `docs/RUNBOOK.md` — operational runbook for incident response, recovery, and monitoring

### Changed
- Dockerfile runs as non-root `appuser` (was root)
- `.dockerignore` expanded with IDE dirs, `.claude/`, `.superharness/`, secret file patterns
- `.gitignore` now excludes `.claude/` and `.superharness/` session directories

### Fixed
- README Quick Start now shows platform-specific uv install commands (macOS/Linux + Windows)

---

## [0.3.4] — 2026-03-20

### Changed
- Vault volume mounts no longer forced read-only (`:ro` removed) — enables write-back features

### Fixed
- README multi-vault example now matches docker-compose.yml (removed stale `:ro` flags)

---

## [0.3.3] — 2026-03-18

### Fixed
- Dashboard JS completely broken by bare `\n` in Python triple-quoted string (`s.db_error.split('\n')`) — caused silent JS parse failure on every page load (regression in 0.3.2)
- Dashboard stats stuck on `—` / "Fetching…" forever when PostgreSQL is unreachable — DB connection pool now has `connect_timeout=5`
- Dashboard fetch hangs indefinitely when services are down — `AbortController` timeout (15s) added; footer now shows `"Service unreachable — run: osm status"`
- `osm init` wizard loops forever on invalid input — typing `q`, `quit`, `exit`, or `skip` now exits cleanly; prompt hints show `(q to quit)`

### Added
- Status indicator dots now start grey on page load (visible before first fetch completes)
- `tests/test_dashboard_smoke.py` — offline JS/DOM static analysis + live HTTP smoke tests for the dashboard

---

## [0.3.2] — 2026-03-18

### Fixed
- Dashboard: PostgreSQL status now shows the actual error message (e.g. "authentication failed") instead of just "DOWN"

---

## [0.3.1] — 2026-03-18

### Fixed
- `osm init` no longer shows a false warning when `obsidian-semantic` MCP server is already registered — re-running from any project is now fully idempotent
- Claude Desktop config skips update if `obsidian-semantic` already present

### Changed
- `obsidian-semantic` is treated as a single global server shared across all projects — re-running `osm init` detects existing registration and informs the user instead of failing

---

## [0.3.0] — 2026-03-15

### Added
- LRU search cache (256-entry, 10-min TTL) — repeated queries skip Ollama entirely
- `min_similarity` parameter on `search_vault` — filter low-relevance results
- Embedding retry with exponential backoff (3 attempts, 1s → 2s)
- Configurable `EMBED_TIMEOUT` env var (default 15s)
- Structured search logging: query hash, result count, duration_ms
- IVFFlat `lists` auto-tuned from vault size (10–500 range)
- Search testing UI panel in dashboard — test queries without leaving the browser
- `/api/search` endpoint with `min_similarity` support
- Orphaned embeddings count in dashboard stats
- Ollama health check: 5s timeout, 10s result cache
- SSH tunnel connectivity test before launching tunnel (mode 4/3)
- Vault health check during `osm init` — warns if path has no `.md` files
- Ollama model verification after pull
- Docker pull progress streamed in real-time during setup
- `CONTRIBUTING.md` — dev setup, code style, commit conventions, PR checklist
- `ARCHITECTURE.md` — component map, design decisions, DB schema, data flows
- GitHub issue templates (bug report, feature request)
- CI workflow: run unit tests on push/PR (`.github/workflows/tests.yml`)
- CI workflow: publish Docker images on version tags (`.github/workflows/docker-hub.yml`)

### Changed
- Ollama and PostgreSQL ports restricted to `127.0.0.1` (localhost only)
- Resource limits added to all containers (postgres: 1GB, ollama: 4GB, server: 512MB, dashboard: 256MB)
- Log rotation enabled: 100MB max, 3 files per service
- Dashboard port configurable via `DASHBOARD_PORT` env var
- Internal bridge network (`obsidian-internal`) isolates container traffic
- All dependencies pinned to exact versions
- Python minimum bumped to 3.11
- `_get_db_stats` uses `db_conn()` pool (was calling `psycopg2.connect()` directly)
- Type hints added throughout `server.py` and `dashboard.py`

### Fixed
- Vault validation warns without blocking in `--vault`, `$OBSIDIAN_VAULT`, and interactive paths

---

## [0.2.0] — 2026-03-14

### Added
- 183 unit tests covering server, osm CLI wizard, and all user-facing decision paths
- `tests/test_osm_commands.py` — 129 tests for every osm command and install mode
- `tests/conftest.py` — shared `_reset()` helper extracted from both test suites
- Non-interactive `osm init` flags (`--mode`, `--vault`, `--pg-password`, `--persistent`, etc.) for script/agent use
- `--dry-run` flag — preview all actions without making any changes
- `osm remove` command — stop services, wipe volumes and config
- README "Using with Claude" section — example prompts and osm CLI command reference

### Fixed
- README test count updated to reflect current suite (183 tests)
- README Quick Start now mentions `--dry-run` tip
- Path containment check uses `Path.is_relative_to()` instead of `str.startswith()`
- LIMIT clamping assertion checks parameterized query tuple, not SQL string

---

## [0.1.0] — 2026-01-01

### Added
- Initial release
- Semantic search MCP server for Obsidian vaults (pgvector + Ollama)
- PostgreSQL connection pool (`ThreadedConnectionPool(1,5)`)
- Vault file watcher with debounce (watchdog)
- Full CRUD MCP tools: `search_vault`, `simple_search`, `list_files`, `get_file`, `get_files_batch`, `append_content`, `write_file`, `recent_changes`, `list_indexed_notes`, `reindex_vault`
- Monitoring dashboard at `http://localhost:8484`
- Docker Compose full-stack setup (postgres, ollama, mcp-server, dashboard)
- `osm init` interactive wizard — macOS modes 1–4, Linux modes 1–3
- SSH tunnel support for remote Ollama hosts (mode 4)
- sshfs vault mounting for remote vaults
- Persistent bind-mount volumes option (`--persistent`, `--data-dir`)
- Graceful shutdown handling
- Apache 2.0 license
- 2026-04-29: Add wikilink graph augmentation (Path A) — note_links table, extract_wikilinks, expand_via_links, graph_expand param on search_vault, get_note_connections tool
- 2026-04-29: Bump version to 0.9.0 (feat: wikilink graph augmentation)

- 2026-04-30: docs: add Example Output section and bootstrap installer warning to README

## [0.9.1] — 2026-04-30
### Changed
- docs: added Example Output section to README with ranked search results
- docs: bootstrap installer warns about uncommitted-changes failure at ~/.local/share/obsidian-semantic-mcp

## [0.9.2] — 2026-05-04
### Fixed
- `osm init` MCP client entries now route through `scripts/obsidian-semantic-mcp`, a runtime-agnostic wrapper that auto-detects a running `mcp-server` Docker container and falls back to the local `.venv` Python. Replaces the inline `docker compose exec` and `.venv/bin/python3` invocations that broke on container restarts and venv path changes. See `docs/mcp_startup_incident_2026-04-30.md` for context.
- Pin `.python-version` to `3.11.6` (was `3.14`, which was unintended and unavailable on the install host).

## [0.9.3] — 2026-05-04
### Fixed
- MCP server auto-loads `.env` on startup (searches `~/.local/share/obsidian-semantic-mcp/.env` then repo root, with `override=False` so shell env wins). Fixes startup when spawned by an MCP client (OpenCode, Claude Desktop) that doesn't inherit shell env vars.
- Imports inside `src/server.py` and `src/dashboard.py` try relative form first (`from .config import build_dsn`) and fall back to absolute, so the package works both when installed via `uv tool install` and when run directly from `src/` during development.

### Added
- `obsidian-semantic-mcp` console script entry point (`src.server:run_server`) for global `uv tool install`.

## [0.9.4] — 2026-05-06
### Fixed
- MCP wrapper script now waits up to 30 seconds (configurable via `OSM_DOCKER_WAIT`) for the `mcp-server` Docker container to enter the running state before falling back to the local venv. Eliminates the startup race where Claude Code spawns the wrapper while Docker is still warming up the container, the wrapper sees no running container, falls through to a not-yet-ready local fallback, and the MCP gets marked failed for the entire session. Adds a `docker info` short-circuit so the wait is skipped when the daemon is intentionally off. See `docs/mcp_startup_race_2026-05-06.md` for the full analysis.
- 2026-05-06: v0.9.5 — Python launcher entry point (path-agnostic, OSM_DOCKER=1 opt-in); docker-compose.yml switches from local build to Docker Hub images (OSM_VERSION pin)

## [0.9.6] — 2026-05-06
### Added
- Project root discovery via ~/.config/obsidian-semantic-mcp/project_root (written by osm init).
- Launcher now automatically enables Docker mode if the project root is discovered and OSM_DOCKER is not "0".
- Launcher now automatically loads .env from the project root.
### Fixed
- MCP stdio transport: replaced `mcp.server.stdio.stdio_server` with raw `sys.stdin.buffer` feeding anyio memory streams. Fixes "-32000: Connection closed" when the MCP client reconnects between sessions (anyio.wrap_file EOF bug).
### Changed
- MCP client configurations are now zero-config (empty env block, path-agnostic obsidian-semantic-mcp command).
- 2026-05-07: pi agent support — osm init now registers obsidian-semantic in ~/.pi/agent/mcp.json (heartbeat: true) and patches mcp-bridge.ts to start heartbeat at spawn time, fixing permanent deadlock on initialize
- 2026-05-08: fix(transport): stdin reader uses anyio.to_thread.run_sync for sys.stdin.buffer.readline — prevents event-loop freeze that caused 30s initialize timeout when MCP client (Claude Code) spawns over anonymous pipes with stdin held open. Preserves the May 7 raw-stdin transport's no-EOF-death property by treating empty readline as idle-retry, not exit. (v0.10.1)
- 2026-05-08: detect MCP-host Stop-hook kill regressions — log clear diagnostic on SIGTERM/SIGHUP within 60s of startup (points at `verify-mcp-stop-hook` and the Stop hook entry in $HOME/.claude/settings.json)
- 2026-05-08: chore: bump version to 0.10.2 (patch — external-kill diagnostic for Stop-hook regression detection)
- 2026-05-08: feat!(init): drop KEYLOGGER_MCP coupling. Remove `_with_keylogger` helper and `_KEYLOGGER_ENABLED` env-var read from osm_init.py. `_docker_entry` and `_native_entry` now return `{"command": "obsidian-semantic-mcp", "args": [], "env": {}}` directly. Tests updated. Migration: install keylogger-mcp v0.2.0+ and run `keylogger-mcp wrap claude-code obsidian-semantic` per host. Aligns with tilth v0.7.0 and token-diet v1.9.0. Bumps 0.10.2 → 0.11.0.
- 2026-05-21: fix: persist COMPOSE_PROFILES=full-docker to .env (full-docker installs) so the Ollama embeddings container survives a bare `docker compose up -d`; mcp-server healthcheck now pings Ollama (fails loud instead of green-but-search-dead); register_pi_agent mkdirs its config dir before writing. (v0.11.1)
- 2026-05-21: ci: move `:latest` on every release tag (was gated to a never-true is_default_branch condition); add PyPI Trusted Publishing workflow (publish-pypi.yml).
- 2026-05-21: feat: repo-independent install. PROJECT_ROOT resolves config-first (OSM_PROJECT_ROOT, then ~/.config/.../project_root, then co-located compose, then $XDG_DATA_HOME/obsidian-semantic-mcp) instead of __file__; the wheel now force-includes osm_init.py, obsidian_semantic_mcp.py and docker-compose.yml; osm init provisions the compose stack into the deploy dir when not co-located. pip/uv-tool installs are now self-contained and decoupled from the source checkout. (v0.12.0)
- 2026-05-21: fix: drop the `./src/server.py` bind mount from docker-compose.yml. The published image already carries the anyio transport patch, so the dev-only override was vestigial; removing it lets a pip-provisioned deploy dir run without co-located src/, and keeps pinned deploys version-consistent. (v0.12.0)
- 2026-05-21: fix(build): the Dockerfile copied the force-included files (osm_init.py, obsidian_semantic_mcp.py, docker-compose.yml) after `uv sync --no-editable`, so the wheel build failed and v0.12.0 published no Docker image. Copy them before uv sync. Also make publish-pypi.yml manual-only (workflow_dispatch) until a PyPI Trusted Publisher is registered, so release tags do not trigger a failing publish job. (v0.12.1)
- 2026-05-21: fix(build): apply the same force-include copy-order fix to Dockerfile.dashboard. v0.12.1 fixed only the main Dockerfile, so the dashboard image build still failed with `Forced include not found: /app/docker-compose.yml`. Both images now build (verified locally for server + dashboard). (v0.12.2)

- 2026-06-25: chore: remove personal workspace path from tracked files
- 2026-06-25: chore: remove personal workspace path from tracked files
- 2026-07-06: feat: write_file now auto-injects mandatory frontmatter (aliases, tags, category, session, nas-path, related + created/updated) via _ensure_frontmatter; created is set once and never overwritten, updated always reflects the write, existing caller values and extra keys are preserved. Adds pyyaml dependency. (v0.13.0)
- 2026-07-06: fix(tests): test_all_services_healthy now skips (not fails) when Ollama/Postgres are unreachable due to a connection-level failure (DNS resolution, connection refused, timeout) rather than a real application-level error — added _is_unreachable_error() classifier + 5 offline unit tests (TestUnreachableErrorClassification). Root cause of the prior failure: the dashboard backend's OLLAMA_URL pointed at a Docker-Compose-internal hostname (`ollama`) that only resolves inside that network, so any pytest run outside it always saw a NameResolutionError — an environment mismatch, not a code regression. This was the one previously-failing test that required --no-verify on the mandatory-frontmatter commit; full suite is now 315 passed, 1 skipped, 0 failed with no hook bypass needed. (v0.13.1)
- 2026-07-09: feat: add `osm vaults` command — lists the configured Obsidian vault(s) from `.env` (`OBSIDIAN_VAULTS` or `OBSIDIAN_VAULT`), flagging any path that no longer exists. (v0.14.0)
- 2026-07-09: fix: correct canonical repo identifier from `celstnblacc/obsidian-semantic-mcp` (stale personal-account repo, last pushed 2026-06-25) to `artificemachine/obsidian-semantic-mcp` (active org repo) across `osm_init.py` `_GITHUB_REPO`, `pyproject.toml` repository field, `install.sh`, `install.ps1`, `README.md`, `CONTRIBUTING.md`, `docs/DESIGN-install-decoupling.md`, `docs/RUNBOOK.md`. Fixes `osm version` update-check comparing against the wrong repo's stale releases (was reporting 0.12.2 as latest while artificemachine had already shipped 0.14.0). Historical PR/release links in CHANGELOG.md and docs/HANDOFF.md left untouched — they're accurate records of what was true at the time. (v0.14.1)
- 2026-07-10: fix: `osm rebuild` now builds from local source when a Dockerfile/Dockerfile.dashboard checkout is present, instead of a no-op `docker compose --build` against services that only declare `image:` (no `build:` context) — it silently just recreated the container from whatever was already pulled from Docker Hub. Added `_compose_image_name()` to resolve the exact image tag docker-compose.yml expects (respecting `.env`'s `OSM_VERSION`), so the local build lands under the same tag Compose will use and no pull is attempted. Falls back to the old compose --build behavior when no local Dockerfile is found (pip-only/packaged installs unaffected). Root cause traced from a stale v0.12.2 dashboard banner despite `osm rebuild` reporting success — Docker Hub publish has been broken since before v0.13.1 (separate open issue: missing DOCKERHUB_USERNAME/DOCKERHUB_TOKEN repo secrets), so pull-based rebuild was pulling nothing new. Adds 8 tests (TestCmdRebuild, TestComposeImageName). (v0.14.2)
- 2026-07-10: fix: `OSM_VERSION` in `.env` was dead — no code path ever wrote it, so it stayed pinned to whatever value was manually set at some point (0.12.2), permanently mismatching the installed CLI. `osm rebuild`/`osm update` now persist `OSM_VERSION=<current CLI version>` via new `_update_env_var()` helper whenever they build from local source, so the cosmetic image tag stays accurate. Also fixed `osm update`'s identical no-op bug that `osm rebuild` had (v0.14.2 fix only covered `cmd_rebuild`) — `compose(["build", "--pull", ...])` against `image:`-only services was a silent no-op per a since-corrected stale comment claiming they had a `build:` context. Both commands now share `_build_or_pull_custom_services()`. Adds 4 tests (TestUpdateEnvVar) + rewrites TestCmdUpdate for the new branching. (v0.14.3)
- 2026-07-10: fix: Docker Hub images published to `celestinmax/*` — a stale, unrelated account, same class of drift as the GitHub repo fix in v0.14.1 — while `docker-compose.yml` pull references matched. Root cause found by actually publishing: after wiring `DOCKERHUB_USERNAME`/`DOCKERHUB_TOKEN` repo secrets and re-running the workflow, the image landed at `newblacc/obsidian-semantic-mcp` (from the secret's username), not `celestinmax/obsidian-semantic-mcp` (hardcoded in `docker-compose.yml`) — confirmed via `docker manifest inspect` that the pulled image was still the stale one. Updated `docker-compose.yml`, `.github/workflows/docker-hub.yml` (`images:` now hardcoded to `newblacc/*` instead of derived from the username secret), and `_compose_image_name()`'s docstring/tests to the correct account. `_GITHUB_REPO` (a separate identifier, GitHub org `artificemachine`) is unrelated and untouched. Live-verified: publish workflow succeeded end-to-end, `docker manifest inspect newblacc/obsidian-semantic-mcp:latest` confirmed fresh digest. (v0.14.4)
- 2026-07-10: chore: annotate the 7 `cur.execute(f"""...""")` call sites in `dashboard.py`/`server.py` flagged by shipguard's PY-007 (SQL injection) rule. Verified each: `vault_clause` is always one of two hardcoded literals chosen by a boolean, never request input, and every real value (query, vector, limit, vault_ids) is properly `%s`-parameterized — the f-string only splices a fixed clause fragment. One site (`init_db`'s `vector({embed_dim})`) splices an int from embedding-model config into DDL, which pgvector's type syntax requires (can't be a `%s` param). No suppression mechanism fits without either disabling the rule repo-wide or excluding these files entirely (both would hide a real future SQLi) — comments document the triage instead so it doesn't cost re-review time on every scan. No behavior change.
- 2026-07-10: fix: `EMBED_WORKERS` default (4) outran Ollama's actual single-slot serving capacity on CPU-only deployments (`-np 1`, no GPU passthrough) — 3 of 4 concurrent embed threads always queued behind the 1 active slot, exceeded `EMBED_TIMEOUT` (15s), failed, and the exponential-backoff retry resubmitted at the same concurrency, refilling the queue it just drained. Self-reinforcing thrash loop, not transient: observed live, `obsidian-semantic-mcp-ollama-1` pegged 949-1223% CPU for 14h40m during a full vault reindex, driving the host OrbStack VM to 747% CPU and system load average to 191 on a 10-core Mac. A container restart did not clear it — mcp-server resumed hammering at full concurrency within seconds of the healthcheck passing again. Changed defaults: `EMBED_WORKERS` 4 → 1, `EMBED_TIMEOUT` 15s → 30s (both still env-overridable for GPU/multi-slot deployments). Root-caused via `sentinel-macos`'s `overheat` correlator; full trace in `handoff-osm.md`. Adds 3 tests (`TestEmbedConcurrencyDefaults`). (v0.14.5)
- 2026-07-17: docs: add RUNBOOK entry "Ollama container exited and is not auto-restarted by `docker compose up -d`" — captures the v0.11.1 `COMPOSE_PROFILES=full-docker` design in operator-facing language with symptom/cause/verify/fix, plus a paragraph on why `restart: unless-stopped` alone doesn't bridge a profile-filtered gap. Triggered by a real 2026-07-17 incident where `obsidian-semantic-mcp-ollama-1` exited cleanly 2026-07-14 14:04 (restart_count=0 = manually stopped) and a subsequent `up -d` silently skipped ollama because `.env` was missing `COMPOSE_PROFILES=full-docker`. Fix applied to the live `.env`; no source-code change.
- 2026-07-17: chore: remove obsolete `Status: v0.6.0` line from `AGENTS.md` — it had drifted 8 minor versions stale (deployed image is v0.14.5). Replaced with a pointer to the canonical sources (`pyproject.toml` + deployed image tag) so the same drift trap can't recur in agent homes. Adds `.backups/` and `*.bak-to-agents-*` to `.gitignore` so future `/to-agents` backups stay off-tree.
- 2026-07-17: chore: ship v0.14.6 — bundle the two 2026-07-17 doc fixes (RUNBOOK entry "Ollama container exited and is not auto-restarted by `docker compose up -d`" + AGENTS.md version-line removal) into a versioned release. No code change, no new dependencies, no behavior change. (v0.14.6)
- 2026-07-20: test(collection): run every tests/ file, not the four named in testpaths. `[tool.pytest.ini_options] testpaths` is now directory-based (`["tests"]`); registers the `pg` marker used by iterations 5-8. Repairs `tests/test_stdin_pipe_response.py` so its live-Postgres liveness probe only runs inside the test body (never at collection time) and is gated by the `pg` marker. Adds `tests/test_collection_contract.py`. Measured baseline coverage: 48% (config.py 100%, launcher.py 88%, dashboard.py 44%, server.py 44%) — the plan's "unmeasured baseline" assumption is corrected here.
- 2026-07-20: fix(dashboard): bind loopback by default and stop printing the DSN. Adds `DASHBOARD_BIND` (default `127.0.0.1`) and `config._redact_dsn()`; Docker Compose sets `DASHBOARD_BIND=0.0.0.0` explicitly since the container's loopback isn't the host's. Adds `tests/test_dashboard_security.py`.
- 2026-07-20: feat(dashboard): require a bearer token for all mutating endpoints (`/api/reindex`, `/api/reindex/full`, `/api/prune`, `/api/ollama/start`). Adds `config.resolve_dashboard_token()` (env override, else `~/.config/obsidian-semantic-mcp/dashboard_token` mode 0600, generated on first run), `DashboardHandler._require_auth()` using `hmac.compare_digest`, and a `{{TOKEN}}`-injected bearer header on every mutating fetch in the dashboard UI. GET endpoints stay unauthenticated (read-only, loopback-bound). Closes the CSRF-shaped HIGH finding on the destructive endpoints.
- 2026-07-20: fix(watcher): guard `delete_note` so a DB outage cannot kill the observer thread. Adds `_safe_delete_note()`, used by `on_deleted`/`on_moved`, and fixes the same defect class in `_handle_upsert`'s `FileNotFoundError` recovery branch (previously called `delete_note` unguarded). Adds `tests/test_watchdog_resilience.py`.
- 2026-07-20: chore(deps): drop unused `starlette` and `uvicorn` pins from `pyproject.toml`. Note: both remain in `uv.lock` as legitimate transitive dependencies of the `mcp` SDK itself (`uv pip show mcp` lists them as hard, non-extra requirements) — this removes only obsidian-semantic-mcp's own redundant explicit pin, not the packages from the dependency tree. Adds `tests/test_dependency_contract.py` (`test_no_unimported_runtime_dependencies` permanently blocks a future phantom dependency; `httpx`/`pyjwt` are allowlisted as known transitive-only pins).
- 2026-07-20: fix(reindex): use a Postgres advisory lock so mutual exclusion spans processes and containers, not just threads within one process. Adds `server.reindex_lock()` (session-level `pg_try_advisory_lock`/`pg_advisory_unlock` on a dedicated pooled connection) and `config.REINDEX_LOCK_KEY`; replaces `dashboard.py`'s process-local `_reindex_lock` at all three call sites (`/api/reindex/status`, `/api/stats`'s `reindex_busy`, and `do_POST`'s reindex handler) and wraps the `reindex_vault` MCP tool the same way. Adds the `pg` pytest marker's live-database fixture (`tests/conftest.py`) and a `postgres` service to `.github/workflows/tests.yml`. Adds `tests/test_advisory_lock.py` (pg-marked integration tests written but not executed in this session — see HANDOFF).
- 2026-07-20: feat(observability): persist indexing state in Postgres (`index_state` table, one row per vault) so the dashboard's rebuild-failure panel reports real data across process/container boundaries instead of being structurally always empty. Adds `server.set_index_state()`/`get_index_state()`; rewrites `get_last_rebuild_failures()` to read from the table (signature unchanged, so `dashboard.py` needed no change); removes the module-global `_LAST_REBUILD_FAILED` list. Adds `tests/test_index_state.py` and repairs `tests/test_unit.py::TestIndexVaultFailureTracking` (its two tests relied on the removed in-process list; now use an in-memory fake `index_state` store via monkeypatch).
- 2026-07-20: feat(schema): add a versioned, idempotent migration mechanism (`src/migrations.py` — no Alembic). `schema_version` table records one row per applied migration; migration 1 is a baseline that stamps an existing database without rebuilding it (creates `note_links` + its two indexes only `IF NOT EXISTS`); migration 2 moves `index_state`'s DDL out of `init_db` (added inline in the previous entry) into the versioned list. `init_db()` now creates the dimension-parameterized `notes` table inline, then calls `migrations.apply_pending()`, then runs the IVFFlat auto-tune. Adds `tests/test_migrations.py`; updates `docs/ARCHITECTURE.md`.
- 2026-07-20: feat(schema): add `osm migrate --embedding-dim` for non-destructive embedding-dimension changes. Boot now only *detects* a mismatch (records `dimension_mismatch` in `index_state` per vault, logs the exact operator command, keeps serving on the existing column) — it never migrates automatically, so a container restart can't begin an hours-long re-embed. `migrations.py` gains `add_embedding_column()`/`backfill_embedding_column()`/`cutover_embedding_column()`/`migrate_embedding_dimension()`: adds `embedding_<N>`, backfills in batches (progress reported at least every 100 notes), and cuts over (drop old column + rename) only once every row is backfilled — refuses otherwise. If re-embedding fails (e.g. Ollama unreachable), the old column and old model stay untouched and authoritative. Registers the `migrate` subcommand in `osm_init.py` (`--embedding-dim`, reuses the existing global `--dry-run`); the Docker-mode delegation path (`docker compose exec -T mcp-server python3 -c ...`) is unverified against a live container — see HANDOFF before relying on it. Adds `tests/test_dimension_migration.py`; updates `docs/RUNBOOK.md`. Deferred: the one-line `CLAUDE.md` fix ("Starlette monitoring dashboard" → accurate description) is excluded from this session by orchestrator guardrail (CLAUDE.md is protected) — still outstanding.
- 2026-07-20: test(collection): run every tests/ file, not the four named in testpaths; ignore .coverage
- 2026-07-20: chore(deps): drop the unused starlette/uvicorn pins and add a dependency contract test. Correction to the 2026-07-20 audit: both are unconditional requirements of the mcp SDK, so removing our pins closes zero CVEs — it only stops us claiming ownership of a version we never import or audit.
- 2026-07-20: feat(security+coordination): dashboard loopback bind + bearer-token auth on all mutating endpoints; guarded delete_note so a DB outage cannot kill the watchdog observer; Postgres advisory lock replacing the process-local threading.Lock; indexing state persisted in the DB; versioned schema migrations; and operator-triggered osm migrate --embedding-dim. Implements docs/PLAN-security-correctness.md iterations 1-3 and 5-8.
- 2026-07-20: docs: append build outcome to PLAN-security-correctness.md
- 2026-07-20: fix(schema): bound every ALTER TABLE with lock_timeout so DDL fails fast instead of stalling behind an open reader and queueing all subsequent readers behind it; fix(index): index_vault now raises on a missing vault path instead of silently reporting success over zero notes. Both found by running the pg suite against a real Postgres for the first time.
- 2026-07-20: docs: record pg-suite execution results and the two production bugs it found
- 2026-07-21: fix(deps+onboarding): ship .env.example (`.gitignore`'s `.env.*` had silently swallowed it, so no cloner ever received the template the README tells them to copy) and bump mcp 1.26.0->1.28.1, cryptography 46.0.5->49.0.0, urllib3 2.6.3->2.7.0, idna 3.11->3.18. Closes the two remaining hard gates from the 2026-07-20 audit: known vulnerabilities 38->25 across 12->8 packages, with no HIGH/CRITICAL remaining.
- 2026-07-21: chore(release): bump to 0.15.0; withhold the `osm migrate` subcommand from the CLI until its Docker-exec delegation is verified against a live container (the migrations.py logic beneath it ships and is covered by the pg suite).
- 2026-07-21: fix(sast): compose dynamic SQL identifiers via psycopg2.sql.Identifier instead of f-string interpolation, clearing 7 shipguard PY-007 findings that were failing CI. Injection-safe by construction rather than by argument; no new scanner exclusions.
- 2026-07-21: docs(recruiter): add README badges (tests/license/python/docker) + dashboard-demo placeholder; fix stale README test count 230->439; add SECURITY.md, CODE_OF_CONDUCT.md, .github/PULL_REQUEST_TEMPLATE.md, .github/dependabot.yml; gitignore .hablatone-project. Closes the community-standards + quality-signal findings from Stage 1 of the 2026-07-20 audit.
- 2026-07-21: chore(job-ready): close remaining audit findings — .gitleaks.toml allowlists test fixtures (repo no longer trips its own scanner); dry-run marks every simulated success '[dry-run]' (was fabricating '✓ Setup complete!'); real coverage in CI (--cov + [tool.coverage]); removed dead publish-pypi.yml; README quickstart uses the recommended Docker mode with a per-OS table (was hardcoding the not-recommended --mode 1); honest platform-support note (CI is Linux-only); docs/README.md index + tracked the two portfolio explainers; removed session-artifact docs (docs/HANDOFF.md, plan_launcher, repo_audit_fix_plan, archive_exclusion_plan, docs/SOUL.md, handoff-osm.md) carrying a personal path + stale celestinmax refs; untracked+gitignored the active HANDOFF.md.
- 2026-07-21: docs(audit): record session-close verdict — HIRE-READY with two owner-action residuals (dashboard GIF capture; 47 unattributed commits, only fixable by a prohibited history rewrite). v0.15.0 released, 22 tags backfilled, gitleaks/coverage/dry-run/community-files/README all closed.
- 2026-07-21: feat(init): add OSM_SKIP_PI to skip configuring the optional pi MCP client during osm init even when pi is installed; the 'MCP client configuration' heading now names pi only when it will actually be configured. Lets a pi user run/record a clean setup matching what the pi-less majority sees. Documents DASHBOARD_BIND/DASHBOARD_TOKEN/OSM_SKIP_PI in the README env table. Adds 5 tests (TestPiEnabled).
- 2026-07-21: feat(release): wire the native (non-Docker) branch of `osm migrate --embedding-dim`, closing the last gap noted when `cmd_migrate` was registered in COMMANDS (PR #31). `_run_migration_snippet()` now detects Docker vs native via `_migrate_target_is_docker()` (checks for a running mcp-server container) and runs the migration through `uv run` locally against `PROJECT_ROOT/src` when native, instead of `docker compose exec`; `DATABASE_URL` falls back to the fixed native default (`postgresql://localhost/obsidian_brain`) since `mode_native_macos` never writes a `.env`. Adds 8 tests (TestMigrateNativeBranch in tests/test_osm_commands.py) and updates the stale withheld-pending-native-path note in tests/test_dimension_migration.py. Also deletes 9 merged branches from origin (chore/job-ready-polish, docs/agents-md-no-version, docs/job-ready-final, docs/recruiter-polish, docs/runbook-ollama-profile-fix, feat/osm-skip-pi, feat/security-correctness, fix/embed-concurrency-cpu-only-thrash, fix/test-launcher-stdin-isolation) per the 2026-07-21 portfolio-ready audit cleanup plan; the other 8 branches it flagged are open Dependabot PRs, left alone. Bump to 0.16.0.
- 2026-07-21: fix(osm-init): native install (`osm init --mode 1`) registered a Claude Desktop/Code MCP entry that could never launch. `_native_entry(vault, db_url)` accepted both params and silently discarded them, returning `env: {}`; `mode_native_macos()` never writes a `.env`, so `src/launcher.py`'s `_validate_env()` found `OBSIDIAN_VAULT`/`DATABASE_URL` set nowhere and exited immediately on every launch attempt. Found by this session's `/arch-audit` run (Stage 6 of the 2026-07-21 portfolio-ready re-audit). `_native_entry()` now populates `env` from its own parameters, using `OBSIDIAN_VAULTS` (comma-separated) for multi-vault installs and `OBSIDIAN_VAULT` for the single-vault case, matching `server.py`'s own `_parse_vault_paths()` convention. Adds a regression test (`tests/test_launcher.py::test_native_entry_env_is_launchable`) that feeds the registered entry's env into `launcher._validate_env()` as the *only* environment, exactly reproducing how an MCP client launches a configured command — this is the test that was missing and let the bug ship undetected through PR #31's dispatch-registration hardening and every prior fresh-clone audit. Also fixes `tests/test_osm_commands.py::test_native_entry_env_vars`, which had pinned the empty-env bug as expected behavior.
- 2026-07-21: chore(dashboard): add structured logging. `src/dashboard.py` (972 lines, bearer-token auth + mutating endpoints `/api/reindex`, `/api/reindex/full`, `/api/prune`, `/api/ollama/start`) had zero `log.*` calls — `log_message()` explicitly suppresses even the default HTTP request-line logging. Found by this session's `/arch-audit` (Stage 6, HIGH). Adds `log = logging.getLogger(__name__)` (reuses `server.py`'s `logging.basicConfig()`, which importing `server` already triggers) and logs: unauthorized requests (client IP + method + path, security-relevant), search failures, reindex start/busy/finish/failure, prune results, ollama-start failures. Incidentally also catches and logs the reindex background thread's previously-unhandled exception path (was a bare try/finally, an exception would silently kill the thread with only a raw Python traceback to stderr). Adds `test_unauthorized_request_is_logged` to `tests/test_dashboard_security.py`.
- 2026-07-21: docs(readme): add Troubleshoot section (top-3 first-install failures + link to docs/RUNBOOK.md) and a Native Install (macOS) section (fixes the README's own broken `#native-install-macos` anchor link, which pointed at a heading that never existed). Fixes `CONTRIBUTING.md`'s stale claims: "All 183 unit tests must pass" (now points to the README test badge instead of a number that will drift again) and "Python 3.11+" (pyproject.toml/README badge both say 3.10+). Fixes `docs/README.md`'s Audits section, which described the folder as holding only `<date>-job-ready.md` files though it now also contains `production-ready`/`portfolio-ready` naming. All 4 findings from Stage 1/3 of the 2026-07-21 portfolio-ready re-audit.
- 2026-07-21: chore(deps): sync `uv.lock` — the 3 Dependabot PRs merged this session (#13 psycopg2-binary, #19 requests, #20 pyyaml) only touched `pyproject.toml`'s version specifiers, never regenerated `uv.lock`, leaving it silently out of sync (`uv lock --check` failed on `main`). CI's `uv sync` resolves fresh at build time so this never broke a build, but a committed stale lockfile defeats reproducible installs for anyone using `uv sync --frozen` or auditing the exact pinned tree. `uv lock` regenerates it to match.
- 2026-07-22: docs(portfolio): stop the README test-count claim from drifting (was "446 tests"; now "400+ tests, see the Tests badge" plus a qualitative without-DB / pg-marker split) and add a "Status: historical/speculative, not current-state" banner to the three undated design docs (PLAN-portable-mcp-config, PLAN-security-correctness, proposed-rename-mnemosyne) so a reviewer landing on the raw file cannot mistake them for the live roadmap. Findings from the 2026-07-22 portfolio-ready audit Stage 3/8 (test-count drift) and Stage 3 (stale planning docs). No code change.
- 2026-07-22: docs(audit): record the 2026-07-22 full portfolio-ready re-audit (all 9 stages, Opus 4.8, none condensed) — verdict NEEDS POLISH, 0 blockers, all 6 hard gates pass; capped only by the cosmetic README test-count drift since fixed in #39. Also records the two 2026-07-21 audit reports (portfolio-ready + arch-audit) that were left untracked at the time.
- 2026-07-22: fix(coordination): route the first-boot full index through reindex_lock(). background_init() called index_vault() directly, bypassing the advisory lock that the reindex tool and dashboard /api/reindex acquire — so an operator re-index firing during a long first-boot index (large vault, CPU-only Ollama) could run a second concurrent index_vault against the shared DB. Non-corrupting (idempotent ON CONFLICT upsert + hash-skip) but wasteful (2x embedding CPU) and a hole in the advertised re-index mutual-exclusion invariant. Boot now indexes under the lock; if held, it skips its own index (the holder is already doing it) and still starts the watcher. Found by the 2026-07-22 portfolio-ready Stage 6 arch-audit (server.py:1185). Adds 2 tests (TestBackgroundInit lock coupling) to tests/test_advisory_lock.py.
- 2026-07-22: chore(release): bump pyproject.toml version 0.16.0 -> 0.16.1 for the boot-index/reindex-lock coordination fix (#41), which had landed on main since v0.16.0 was tagged. uv.lock regenerated to match.
- 2026-07-22: docs(golive): close the 2 findings from the same-day /golive re-audit. docs/README.md audits-folder description now mentions <date>-golive.md (was still describing the pre-rename job-ready/production-ready/portfolio-ready naming only). README.md + CONTRIBUTING.md test-count wording no longer claims the Tests badge shows a count (it only shows pass/fail) — points to CI logs instead. No code change.
- 2026-07-22: fix(coordination): record watcher-detected pgvector column-dimension-mismatch write failures into index_state (dashboard-visible), not just a log.warning. The boot-time dimension_mismatch check in init_db() only runs once at startup; an edit made afterward that fails with the same "expected N dimensions, not M" error was previously silent beyond a per-file log line. Adds _record_watcher_dimension_failure() (read-merge-write against failed_paths, never clobbers an unrelated idle/indexing status) and wires it into VaultEventHandler._handle_upsert, matched narrowly against the specific column-mismatch error phrasing so it does not misfire on the unrelated "vector must have at least 1 dimension" (empty-embedding) DataException. 2 new tests. Found by the 2026-07-22 golive Stage 6 arch-audit.
- 2026-07-22: test(coordination): add a multi-vault regression test for the #41 boot-index/reindex_lock fix — proves reindex_lock() is acquired independently per vault (not hoisted outside the per-vault loop) across a 3-vault list with a free/held/free lock sequence, and that the watcher still starts for every vault regardless of that vaults lock outcome. Closes the "no multi-vault test" gap noted in the 2026-07-22 golive Stage 6 re-audit.
- 2026-07-22: test(perf): add tests/test_unit.py::TestIndexVaultPerf, a stress/perf test for index_vault() bulk-indexing 300 notes with embed()/DB calls mocked out — isolates and times the file-walk/hash/link-index-build orchestration, asserting no scaling blowup. Registers a new "perf" pytest marker. Closes the zero-stress-coverage gap the 2026-07-22 golive Stage 4 test-gate pass flagged as this repos one genuine test-completeness finding.
- 2026-07-22: chore(docker): pin ghcr.io/astral-sh/uv (Dockerfile + Dockerfile.dashboard COPY --from=) and ollama/ollama (docker-compose.yml, both service definitions) to a digest instead of the mutable :latest tag, for reproducible builds. Adds a docker package-ecosystem entry to .github/dependabot.yml so the pins get bumped by PR rather than going stale-by-design, same rationale already documented there for the SHA-pinned GitHub Actions. Closes the 2 LOW findings carried since the 2026-07-21/22 gauntlet passes.
- 2026-07-22: feat(dashboard): restyle the monitoring dashboard with the Cobalt Grid design language (warm-neutral paper + navy-blue ink palette, permanent graph-paper grid background, Newsreader serif headings, Hanken Grotesk body/labels, DM Mono for numeric values). Style-only change: all element IDs, JS logic, fetch/auth behavior, and HTML text content are byte-identical to before. Semantic status colors (green/red/yellow dots, red danger button) intentionally kept for accessibility rather than forced into a strict two-color scheme. Design reference saved to ../semblar/design_references/max_graphic_design_mood/cobalt_grid_01.{html,json}. 55 dashboard-specific tests + full suite (437 passed) unaffected.
- 2026-07-22: fix(dashboard): remove the permanent graph-paper grid background added in the Cobalt Grid restyle (same PR, pre-merge follow-up) — kept the warm-neutral/navy-blue palette and fonts, dropped the grid overlay per feedback that it read as visual noise on a data-dense monitoring page.
- 2026-07-22: fix(dashboard): remove the dark-navy borders on .card/.status/.recent/.search-panel from the Cobalt Grid restyle (same PR, pre-merge follow-up) — flat paper-2 backgrounds instead, palette/fonts unchanged.
- 2026-07-22: fix(dashboard): shift the Cobalt Grid dashboard palette from warm-neutral (cream) to a cool blue-grey paper (#E4E9F2/#D3DCEC), deepened ink to #1F3868 for contrast (same PR, pre-merge follow-up) — per feedback that the beige tone should be more blueish. Fonts/layout unchanged.
- 2026-07-22: chore(release): bump pyproject.toml version 0.16.1 -> 0.16.2, packaging the 3 unreleased commits since v0.16.1: docs golive-naming fixes (#43), the dimension-mismatch/perf/docker-pin polish batch (#44), and the Cobalt Grid dashboard theme (#46). uv.lock regenerated to match.
- 2026-07-22: docs(readme): add a dashboard screenshot above the fold (images/osm-dashboard-ui.png, resized 5084x2572 -> 1600x809 / 289KB), closing the last open finding from the 2026-07-22 golive audit (Stage 1: no visual demo). Adds .allow-binary-paths (images/**) so the pre-commit binary guard permits future README screenshots without a one-shot override.
- 2026-07-22: feat(dashboard): make the "Recently Indexed" panel collapsible — clicking its heading toggles the list via a new toggleRecent() JS function and a rotating arrow indicator, no new dependency. 55 dashboard tests still green.
- 2026-07-22: docs(readme): replace the dashboard screenshot with a sanitized retake — the original exposed real personal vault content (crypto research notes, a third-party name in a filename) in the "Recently Indexed" panel, flagged as a MED finding by the 2026-07-22 golive audit. New screenshot shows self-referential search results (Obsidian setup/naming-convention notes about the tool itself) and demonstrates the new collapsible Recently Indexed panel. Resized 5102x2456 -> 1600x770 (203KB).
- 2026-07-22: fix(coordination): serialize _record_watcher_dimension_failure with an in-process threading.Lock, closing the read-merge-write race the 2026-07-22 golive arch-audit found — two watcher threads recording a dimension-mismatch failure for the same vault at the same time could lose one path via a last-write-wins overwrite. TDD: test_concurrent_dimension_failures_do_not_lose_a_path forces the interleave deterministically via a threading.Event handshake, confirmed RED (lost /b.md) before the fix.
- 2026-07-22: docs(readme): mention the Recently Indexed panel is collapsible — a real, shipped, tested feature (#48) that was only documented in CHANGELOG until now.
- 2026-07-22: chore(release): bump pyproject.toml version 0.16.2 -> 0.16.3, packaging the 3 unreleased commits since v0.16.2: collapsible dashboard panel (#48), sanitized README screenshot (#49), and the dimension-failure race fix + README collapsible-panel doc (#50). uv.lock regenerated to match.
- 2026-08-20: chore: default OSM_DOCKER to 0 (opt-in) in the osm launcher wrapper and cd into PROJECT_ROOT before exec, ignore /to-agents backup files in .gitignore, add tessera-mcp CaaS static review and 2026-07-22 golive audit docs.
- 2026-08-20: chore(release): bump pyproject.toml version 0.16.3 -> 0.16.4, packaging the OSM_DOCKER opt-in default, to-agents gitignore rule, and audit docs from #54. uv.lock regenerated to match.
- 2026-08-20: fix(mcp): migrate to mcp 2.0.0 decorator-to-callback API and fix a stdin JSON-RPC parse regression it introduced. server.py list_tools/call_tool are now wired via Server(on_list_tools=, on_call_tool=) adapters instead of @server.list_tools()/@server.call_tool() decorators (removed in 2.0.0). Also found and fixed a second, independent break: JSONRPCMessage is now a bare Union type alias with no .model_validate_json(), so every incoming stdin line was silently failing to parse and the server never responded to initialize — switched to the jsonrpc_message_adapter TypeAdapter mcp's own stdio transport uses. TDD: reproduced the initialize hang directly against Server.run() with in-memory streams before fixing. Full suite: 439 passed, 0 failed, 31 skipped (same as pre-migration baseline).
- 2026-08-20: chore(release): bump pyproject.toml version 0.16.4 -> 0.16.5, packaging the mcp 2.0.0 migration from #56 (constructor-callback API adapters + JSONRPCMessage parse fix). uv.lock regenerated to match.
- 2026-09-21: fix(compose): raise mcp-server memory limit 512m -> 2g. Every MCP client session runs its own server.py via docker compose exec inside the one shared container, so concurrent sessions hit the cgroup limit and the OOM killer SIGKILLed a session's server (exit 137), dropping its MCP connection. Verified OOMKilled=true, then OOMKilled=false and healthy after recreate. No version bump.
- 2026-09-29: feat(caasiopeia): opt-in Caasiopeia retrieval backend for search_vault (OSM_RETRIEVAL_BACKEND=caasiopeia). Adds src/caasiopeia_client.py (typed POST /v1/context client: x-caas-trace-id, bearer auth, bounded response, distinct timeout/unauthorized/unavailable/invalid-response errors), startup-validated CAASIOPEIA_* configuration in src/config.py, mode mapping hybrid/semantic/keyword -> hybrid/dense/lexical, per-vault source scoping, and wikilink expansion seeded only from external_ids that resolve to an existing note inside the mapped vault. No fallback to local ranking on failure. Default stays local; the default cutover (plan iteration 4) is deferred pending owner-approved corpus validation. Compose passes the new variables through. Full suite: 506 passed, 11 skipped, coverage 61.64%. No version bump.
- 2026-09-29: fix(caasiopeia): add CAASIOPEIA_SOURCE_ROOTS so graph expansion resolves seeds when a source was synced from a vault subfolder
- 2026-09-30: chore(caasiopeia): add scripts/caasiopeia-cutover.sh operator helper (sources, key, apply, rollback, status); API key stays in the macOS Keychain, never in a file or argv
- 2026-10-04: docs: record the working relationship with caasiopeia and tessera-mcp (docs/ARCH-caasiopeia-obsidian-tessera-relations.md, Related projects block in CLAUDE.md, AGENTS.md and GEMINI.md).
- 2026-10-05: feat(caasiopeia): fall back to local pgvector and Ollama retrieval when the Caasiopeia backend has a temporary outage (connection failure, timeout, HTTP 429 or 5xx); configuration, authorization and invalid-response failures remain explicit. Adds unit and stdio coverage. Bump to 0.17.0.
- 2026-10-06: chore(delivery): add a self-contained VM740 bundle delivery script that validates bundle ancestry, runs the mandatory gitleaks range scan, pushes an explicit commit to its feature branch, and verifies the remote SHA without storing credentials.
- 2026-10-06: fix(delivery): stop after the mandatory secret scan with an actionable error when the VM740 account has no GitHub HTTPS credential helper, before any push is attempted.
- 2026-10-06: fix(delivery): recognize GitHub CLI's host-specific `credential.https://github.com.helper` configuration as well as a global Git credential helper.
- 2026-10-06: feat(search): show the effective retrieval backend in every `search_vault` result, distinguishing Caasiopeia, direct local ranking, and automatic Caasiopeia fallback to local retrieval.

- 2026-10-07: feat(metrics): persist bounded privacy-safe hourly search rollups, expose dashboard and Prometheus gauges, and prepare 0.18.0; no query, note path, passage, or result content is stored in metrics.

- 2026-10-07: feat(mcp): add preserving shared Codex CLI/ChatGPT Desktop registration, private native runtime configuration, explicit Docker mode precedence, and paired targeted removal; prepare 0.19.0.

- 2026-10-07: docs(mcp): record merged 0.19.0 installation and reproduced validation; distinguish unverified Desktop UI acceptance and owner-deferred Langfuse.

- 2026-10-07: feat(setup): persist native retrieval settings without credentials, retain legacy runtime compatibility and validate effective retrieval configuration before launch.
- 2026-10-07: test: isolate the suite from the host's installed stack, saved retrieval selection and config pointers (#81).
- 2026-10-08: test: guard that every module-level constant derived from the user's home is isolated in tests/conftest.py (follow-up to #81).
- 2026-10-08: test: name the scanned-only guard test for what it checks and state that the guard's module lists are hand-written.
- 2026-10-08: test: the live-stack docker exec smoke test runs only with OSM_LIVE_STACK_TESTS=1 (follow-up to #81).
- 2026-11-05: docs(setup): credit Nous Research Hermes Agent as inspiration for the interactive setup wizard.

- 2026-11-05: docs: align setup mode guidance, retrieval architecture and diagnostic examples with the implementation.

- 2026-12-06: Keep operator plans and audit reports local, use neutral network examples, and add ShipGuard pre-push checks.

- CI: Check every incoming commit with ShipGuard and Gitleaks before merging.
- CI: Put the verified Gitleaks binary on the runner path for ShipGuard.
