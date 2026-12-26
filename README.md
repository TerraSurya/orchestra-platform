# Orchestra Platform

Local MCP (`stdio`) execution bridge, SQLite WAL task ledger, and stack-agnostic Git worktree isolation engine designed for **Google Antigravity** as the single orchestrator over **Codex CLI** and **OpenCode CLI**.

## Architecture Principles

- **Single Orchestrator, Thin Bridge:** Google Antigravity handles planning, worker selection, native parameter tuning, diff review, and `git merge`. The Python MCP server provides deterministic execution primitives with zero hidden LLM routing.
- **Native Worker Ergonomics:**
  - **Codex CLI (`codex exec`):** Controlled via `sandbox` (`workspace-write` / `read-only`), `reasoning_effort` (`low`..`ultra`), and `model`, isolated with `--ignore-user-config` and `-c approval_policy="never"`.
  - **OpenCode CLI (`opencode run`):** Controlled via `agent` (`build` / `plan` / `explore` / `general`) and `$0` free-tier catalog models (`opencode/*-free`, `opencode/big-pickle`), isolated with `--standalone --archived` and explicit permission denies (`*.env*`, `git push`).
- **Non-Blocking Execution:** `task_dispatch` returns immediately; `task_wait` short-polls (`<= 25s`) so long-running workers never hit MCP client timeouts.
- **Stack-Agnostic Worktrees:** Every worker runs in a locked `orchestra/*` Git worktree outside the main repository, gated by mandatory `worktree_diff` (`stat`, `patch`, `conflict_check`) before integration.

## Repository Layout

- `src/orchestra_platform/` — Core config, security guardrails, SQLite WAL `StateStore`, Git worktree manager, worker adapters, process supervisor, model catalog, `orchestra-mcp` stdio server, and `orchestra-ui-sidecar` Aux Pane backend.
- `plugin/` — Antigravity plugin (`plugin.json`, `mcp_config.json`, `assets/logo.svg`, `rules/AGENTS.md`, `skills/orchestra-*`, and `sidecars/orchestra_board/` Swarm-style Aux Pane UI).
- `shared-skills/` — Canonical worker skills (`orchestra-worker-protocol`, `orchestra-worktree-hygiene`) synced to `~/.agents/skills/` and `~/.codex/skills/`.
- `.agents/skills/` — Repository developer skill (`onboard-orchestra-platform`).
- `scripts/` — `sync_skills.py` (worker skill symlink sync for OpenCode/Codex) and `sync_free_models.py`.
- `config/` — `orchestra.example.toml` and `systemd/` user timer units.
- `tests/` — Unit and integration test suites.

## Quick Start

Use Python 3.12 and uv from the repository root. Run the last check with Antigravity installed.

```bash
uv sync --locked
uv run --locked ruff check .
uv run --locked python -m pytest -q -m 'not live_cli'
output="$(mktemp -d)/orchestra-platform"
uv run --locked python scripts/render_antigravity_plugin.py "$output"
agy plugin validate "$output" --strict
```

Install the rendered directory only. Follow the [installation guide](docs/SKILLS_AND_PLUGIN_GUIDE.md) after moving a checkout or changing the configuration. Worker skill sync and live CLI tests are opt-in.

## Documentation

| Document | Focus |
| :--- | :--- |
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | System topology, module map, SQLite WAL schema, task lifecycle, and security invariants |
| [MCP_TOOLS_REFERENCE.md](docs/MCP_TOOLS_REFERENCE.md) | Complete specification for all 10 atomic `orchestra-mcp` tools |
| [WORKER_ADAPTERS.md](docs/WORKER_ADAPTERS.md) | `WorkerAdapter` contract, Codex & OpenCode native CLI options, and verified host baseline |
| [SKILLS_AND_PLUGIN_GUIDE.md](docs/SKILLS_AND_PLUGIN_GUIDE.md) | Antigravity plugin installation, orchestrator/shared/repo skills, and collision rules |
| [OPERATIONS_AND_TROUBLESHOOTING.md](docs/OPERATIONS_AND_TROUBLESHOOTING.md) | Runtime directory layout, `config.toml`, `systemd` timer, crash recovery, and failure fixes |
| [PLATFORM_ONBOARDING.md](docs/PLATFORM_ONBOARDING.md) | 6-phase AI Agent playbook for adding future worker platforms + official technical references |

## Versioned artifacts

PR and main checks build `orchestra-platform-assets` after the native tests pass. The [workflow](.github/workflows/ci.yml) pins a shared archive validator by commit. A `vX.Y.Z` tag must match the manifest version. These checks upload temporary artifacts only. Tags and publication require separate approval.

Check `COMMIT_SHA` against the checked-out revision (the test merge commit for a PR), run `sha256sum --check --strict SHA256SUMS` and unpack `orchestra-platform-vX.Y.Z.tar.gz` into an empty directory. The version in `plugin/plugin.json` must match `pyproject.toml` and the locked project. Extract to a permanent location. Run the Quick Start there to install the locked runtime and render a fresh plugin. Only install the rendered directory. The archive includes the template, code, documentation, tests and licenses. Virtual environments and machine-specific rendered files stay local.

## Source and licensing

Imported from [Plugin Agent at `2faf592`](https://github.com/TerraSurya/plugin-agent/tree/2faf592ca6110263b069e1de532ca02f926b2765/platforms/antigravity/orchestra-platform). See the [original commit history](https://github.com/TerraSurya/plugin-agent/commits/2faf592ca6110263b069e1de532ca02f926b2765/platforms/antigravity/orchestra-platform) and [migration issue](https://github.com/TerraSurya/plugin-agent/issues/176). Submit future changes here.

The project code is available under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE). External dependencies retain their own licenses.
