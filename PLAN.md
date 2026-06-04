# PLAN — Hermes Agent Rust Acceleration via PyO3

This branch (`thoon`) tracks the design and rollout of Rust-accelerated
hot paths for the Hermes Agent codebase via PyO3 + maturin, shipped as
optional plugins that the existing Hermes plugin system discovers.

The Python tree in this repository remains a fork of
[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent).
All new work lives under `thoon/` and is structured so that upstream
can cherry-pick any individual crate or plugin on its own schedule.

## Goal

3–10× throughput on the agent's hot paths while preserving 100% API
compatibility with the upstream Python interfaces.

## Two-Layer Architecture

| Layer            | Brand          | What it is                                       | Audience              |
| ---------------- | -------------- | ------------------------------------------------ | --------------------- |
| **`thoon-*`**    | `thoon`        | Generic Rust primitives with PyO3 bindings       | Any Python LLM agent  |
| **`hermes-thoon-*`** | `hermes-thoon` | Hermes plugin glue adapting a `thoon-*` primitive | Hermes specifically  |

The `thoon-*` crates are framework-agnostic and publishable independently
to crates.io and PyPI. The `hermes-thoon-*` packages are small Python
shims that register via Hermes' existing `hermes_agent.plugins`
entry-point group and adapt a `thoon-*` primitive to a specific Hermes
contract.

### Why two layers

1. **Decoupling.** Generic primitives can be adopted by other agents
   (gilabot, drake-pool's hermes worker, other Python LLM frameworks)
   without taking a Hermes dependency.
2. **Cherry-pick clarity.** The Hermes-facing surface is a small Python
   plugin; the Rust complexity lives behind a framework-neutral library
   boundary. Upstream sees "an optional plugin that registers a faster
   ToolRegistry implementation," not a fork-wide Rust intrusion.
3. **Reviewability.** Hermes maintainers reviewing a cherry-pick can
   focus on the plugin glue (50–100 lines of Python) and trust the
   primitive's behaviour from its own test suite.

## Leverage, don't reinvent: reuse the Gilamonster Rust stack

The original `thoon-*` scaffold was written as a **clean-room
reimplementation** of fast primitives (dashmap tool registry,
grep-regex/globset file ops, rusqlite FTS5). But the sibling
projects in the Gilamonster agent line have already **built, tested,
and shipped to PyPI** most of what these phases need:

- **[newt-agent](https://github.com/Gilamonster-Foundation/newt-agent)**
  ships `newt-agent-py` (a maturin PyO3 wheel) exposing `newt_agent.core`,
  `.tools`, `.inference`, `.coder`, `.eval`, `.acp_worker`, `.mcp`. Notably it
  has a tokio/`reqwest`-pooled **inference client with streaming** — a hot path
  this plan originally omitted.
- **[agent-bridle](https://github.com/Gilamonster-Foundation/agent-bridle)**
  is the line-wide tool/capability layer: a Caveats-confined (Landlock L3)
  tool registry + shell/web/fs tools, with three frontends (in-proc PyO3,
  `agent-bridle-mcp` server, subprocess).
- **[agent-mesh](https://github.com/Gilamonster-Foundation/agent-mesh)**
  is the canonical `Caveats` ocap lattice (`agent-mesh-protocol` 0.6).

**Decision (extract shared crates).** Rather than make `thoon-*` depend on the
newt *application*, and rather than keep duplicating its primitives, we converge
newt and `thoon-*` onto small **framework-neutral primitive crates** that both
consume. One fast implementation per primitive, shared by the whole line — no
duplication, no app-level coupling, still crates.io-publishable and
upstream-cherry-pickable.

| Primitive | Shared crate (home) | Replaces the planned greenfield | Also consumed by |
| --- | --- | --- | --- |
| Tool registry / dispatch + ocap | `agent-bridle-core` + `agent-mesh-protocol` Caveats | `thoon-toolreg`'s from-scratch dashmap/schemars | `newt-tools` |
| File ops (search/read/write/patch) | **new** shared fileops primitive (home in `agent-bridle`) | `thoon-fileops` | `newt-tools` fs ops |
| SQLite pool / FTS5 | `thoon-sqlite` — **genuinely new** (newt has no equivalent) | — keep as the one new neutral primitive | — |
| **Inference client (new target)** | reuse `newt-agent-py` wheel now; extract `inference-core` from `newt-inference` later | (was missing from this plan) | `newt-inference` |

`thoon-*` and `newt-tools` become thin adapters over the shared crate; the
`hermes-thoon-*` Python shims are unchanged in shape (they still wrap a wheel and
claim a plugin slot).

**Immediate, arms-length reuse (no new Rust, ships first).** Because Hermes
already speaks MCP as a **client** (`tools/mcp_tool.py`), pointing it at the
prebuilt `agent-bridle-mcp` (or `newt-mcp-server`) binary via `config.yaml`
`mcp_servers` registers the confined Rust shell/web/fs tools with **zero Python
code** — a config-only offload of the most-used tool paths, with ocap
confinement for free. An optional capability-gated `newt-agent-py` vLLM provider
gives the same for local inference.

**Publishability guardrail.** Keep the shared crates crates.io-clean: the
`brush` git-dep stays isolated to the shell tool, consumed only via the
`agent-bridle-mcp` *binary*, never as a `thoon-*` Cargo dependency. The
MIT-cherry-pickable surface stays the thin Python shim depending on an
Apache-2.0 wheel — no Rust enters upstream's tree.

**Status.** B0 (align the `thoon/` workspace to pyo3 0.28, matching newt-agent +
agent-bridle on agent-mesh-protocol 0.6) is the prerequisite that lets `thoon-*`
link these shared crates without ABI skew. Tracked alongside this plan's Phases
0–4 below.

## Contribution Posture

`hermes-thoon` is **not a long-term divergent fork.** Every package in
`thoon/` is designed so that upstream NousResearch/hermes-agent can
cherry-pick the work on their own schedule, with no obligation to take
it.

That posture imposes hard discipline on how commits are shaped:

1. **Pure additions when possible.** New work goes under `thoon/` and
   ships as standalone pip-installable packages. The upstream Python
   tree stays untouched.
2. **No new flag system.** We reuse Hermes' existing
   `plugins.enabled` / `plugins.disabled` config knobs. Users
   enable / disable a `thoon-*` accelerator by installing or
   uninstalling its `hermes-thoon-*` plugin, or by listing it in
   their `config.yaml`.
3. **One-line wire-ins if needed at all.** If a Hermes Python file
   must change to consume an accelerator, the change is a **single
   `invoke_hook(...)` call** at the slot point, with the existing
   in-file implementation as the default. No reformatting, no
   refactoring, no behavioural drift bundled in.
4. **Atomic per-package commits.** One package = one cherry-pickable
   commit (or a small ordered series). No mixing packages.
5. **Match upstream conventions.** Commit message format, code style,
   license headers, line endings — follow whatever upstream uses.

The acceptance test for any change on `thoon` is: *could we open a PR
to NousResearch/hermes-agent with just this one commit, and would it
stand alone?* If no, the commit is malformed.

## Branch Model

- **`main`** — curated mirror of `NousResearch/hermes-agent`. Tracks
  the **newest upstream commit on `main` whose entire CI is green**
  (every check run on the SHA finished `success`, `skipped`, or
  `neutral`; any `failure`/`cancelled`/`action_required`/`timed_out`/
  `stale`/`startup_failure` disqualifies the commit). Auto-synced
  daily by `.github/workflows/upstream-sync.yml`. **Never edited
  directly.**
- **`thoon`** — stable mainline of this fork. Default branch.
  Periodically merges from `main` (or rebases in short-lived phase
  branches).
- **Phase branches** — short-lived (hours to days) off `thoon`, one
  per package's implementation work.

### Why "newest all-green commit" instead of "upstream head" or "latest release tag"

Upstream's `main` head is frequently in a transiently broken state.
Tagging-only filtering proved too lossy in the other direction —
when upstream's release cadence slows down we'd lag arbitrarily,
and even tagged releases sometimes carry red CI.

"All checks green on this SHA" is the closest available signal to
"this commit is healthy" without us having to judge individual
workflows. It catches commits where every CI gate upstream has set
up (tests, lint, security, supply-chain, docs) cleared without
failure. It includes legitimate skips (path-filtered workflows) as
green.

The lag is typically hours-to-days — upstream commits land in
bursts of partial CI completion, and we just pick up the most
recent clean one each day. If upstream's CI is unhealthy long
enough that no green commit exists in our 300-commit search window,
the workflow fails loudly rather than silently advancing.
We never auto-rewind.

A drift check (`.github/workflows/target-lib-check.yml`) runs after
each successful `upstream-sync` and opens an issue when any target
Python file in upstream has changed.

## Phases

### Phase 0 — Upstream Plugin Contract for Accelerators (prerequisite)

Before any Rust ships, we propose a small upstream PR that establishes
the plugin contract for accelerator-style plugins:

- Add `"accelerator"` plugin kind to `_VALID_PLUGIN_KINDS` in
  `hermes_cli/plugins.py` (or extend `backend` semantics).
- Add slot hooks at three call sites:
  - `tools/registry.py` — slot for `tool_registry`
  - `tools/file_operations.py` — slot for `file_operations`
  - `hermes_state.py` — slot for `session_db`
- Each slot uses `plugins.invoke_hook("provide_<slot>")` and takes the
  first non-`None` result; defaults to the existing in-file
  implementation when no plugin claims the slot.

This is itself useful to upstream even without our Rust — it opens
Hermes to alternative backends generically (Cython, Go via cgo,
alternate SQLite wrappers, anyone). Total surface: ~50 lines of
indirection across three Python files.

If upstream declines the slot hooks, we maintain the same indirection
on `thoon` and the cherry-pick discipline still applies, just to fewer
files.

### Phase 1 — `thoon-toolreg` + `hermes-thoon-toolreg`

`thoon-toolreg` (Rust):
- `ToolRegistry` primitive — concurrent hash map via `dashmap`.
- JSON Schema generation via `schemars`.
- Direct function-pointer dispatch.
- Argument validation via `jsonschema`.
- Framework-neutral API; no Hermes types.

`hermes-thoon-toolreg` (Python):
- Imports `thoon_toolreg`.
- `register(ctx)` adapts thoon's primitive to Hermes' ToolRegistry
  contract (`tools/registry.py::ToolRegistry`).
- Provides the `provide_tool_registry` hook.

Targets: 10× faster tool discovery, 2× faster dispatch.

### Phase 2 — `thoon-fileops` + `hermes-thoon-fileops`

`thoon-fileops` (Rust):
- `search_content` — regex search via `grep-regex` + `ignore`.
- `search_files` — glob search via `globset`.
- `read_file` — mmap-backed reading with offset / limit.
- `write_file` — atomic write with optional backup.
- `patch_file` — unified-diff application via `diffy`.

`hermes-thoon-fileops` (Python):
- Adapts thoon's primitives to `tools/file_operations.py`'s API.

Targets: 5× faster search, 3× faster I/O.

### Phase 3 — `thoon-sqlite` + `hermes-thoon-sessiondb`

`thoon-sqlite` (Rust):
- Connection pool (sync + async).
- Prepared-statement cache.
- FTS5 conveniences.
- WAL mode with safe fallback.
- Framework-neutral; no Hermes schema.

`hermes-thoon-sessiondb` (Python):
- Adapts thoon-sqlite to Hermes' `SessionDB` contract in
  `hermes_state.py`. Owns the Hermes-specific schema and FTS5 layout.

Targets: 3× faster writes, 5× faster FTS5 search.

### Phase 4 — `hermes-thoon-msgproc` (deferred, glue-only)

- `sanitize_surrogates` — SIMD UTF-8 validation.
- `repair_message_sequence` — state machine for role alternation.
- `sanitize_tool_call_arguments` — JSON repair via `serde_json`.
- `IterationBudget` — lock-free atomic counters.

No generic `thoon-*` primitive — the Hermes message shape is specific
enough that a generic layer adds no value. Revisit only after Phases
1–3 ship and benchmarks confirm message-loop overhead is the next
real bottleneck.

## Build & Compatibility Strategy

- **Maturin + PyO3** for `thoon-*` Rust crates.
- **Setuptools** for `hermes-thoon-*` Python packages.
- **MSRV: Rust 1.75+.**
- **Plugin enablement** through Hermes' existing `plugins.enabled` /
  `plugins.disabled` config knobs. No new env var system.
- **Fallback** is the existing pure-Python implementation when no
  `hermes-thoon-*` plugin claims a slot.

## CI Strategy

- **Behavioural parity** — same test suite must pass with and without
  each `hermes-thoon-*` plugin installed. Add per-plugin matrix entries
  as plugins ship.
- **Cherry-pick smoke test** — verify each `hermes-thoon-*` package
  can be `pip install`ed against an unmodified upstream checkout.

### Push hook governance

Per the workspace rule "hooks must mirror pipelines":

- `.githooks/pre-push` runs `cargo fmt --check`, `cargo clippy -- -D warnings`,
  and `cargo check --all` from `thoon/`.
- `.github/workflows/thoon-ci.yml` runs the same checks on push to
  `thoon` and on PR.
- Both files carry cross-reference comments so any edit to one signals
  the need to update the other.

Install the hook once per clone:

```bash
git config core.hooksPath .githooks
```

### Automation

- **`upstream-sync.yml`** (daily 06:00 UTC) — walks
  `NousResearch/hermes-agent:main` newest-first (up to 300 commits)
  and picks the first SHA whose check runs all completed without
  failures. Verifies the SHA is reachable from `upstream/main` and
  a descendant of our `origin/main`, then fast-forwards. Quiet
  no-op when no newer green SHA exists; aborts loudly if no green
  SHA is found in the search window.
- **`target-lib-check.yml`** (triggered by completed `upstream-sync`) —
  diffs target Python files and opens/updates a drift issue.
- **`thoon-ci.yml`** (push to `thoon` or PR touching `thoon/**`) —
  validates the `thoon/` Rust workspace and Python plugins.

## Workspace Layout

```
thoon/
├── Cargo.toml                       # Rust workspace (thoon-* members only)
├── README.md                        # layer overview + quickstart
├── .gitignore
│
├── thoon-core/                      # Rust: shared types + errors
├── thoon-toolreg/                   # Rust: tool registry primitive  (Phase 1, hello-world)
├── thoon-fileops/                   # Rust: file ops primitives      (Phase 2 placeholder)
├── thoon-sqlite/                    # Rust: sqlite + FTS5 helpers    (Phase 3 placeholder)
│
├── hermes-thoon-toolreg/            # Python plugin                  (Phase 1 stub)
├── hermes-thoon-fileops/            # Python plugin                  (Phase 2 placeholder)
├── hermes-thoon-sessiondb/          # Python plugin                  (Phase 3 placeholder)
└── hermes-thoon-msgproc/            # Python plugin (deferred)
```

## Phase 1 Quickstart

```bash
cd thoon/thoon-toolreg
maturin develop
python -c "import thoon_toolreg; print(thoon_toolreg.version())"
```

## Risk & Mitigation

| Risk                                | Mitigation                                                |
| ----------------------------------- | --------------------------------------------------------- |
| Upstream rejects Phase 0 hooks      | Maintain the indirection on `thoon` only; cherry-picks of `hermes-thoon-*` plugins still apply (with a small wire-in patch) |
| PyO3 version drift                  | Pin `pyo3` in workspace `Cargo.toml`; CI matrix Python 3.10–3.12 |
| Memory safety bugs                  | `#![forbid(unsafe_code)]` except at the explicit FFI boundary |
| `thoon-*` API churn breaks plugins  | Each `thoon-*` crate has its own `0.x` semver track; `hermes-thoon-*` pins to compatible versions |
| Behavioural divergence              | Per-plugin parity test in CI                              |
