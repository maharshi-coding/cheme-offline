# Architecture Baseline — ChemE-as-Code

> Part of the offline-first fork audit (Milestone 1). This records the **upstream
> architecture as observed**, not a proposal. Proposals live in `docs/architecture/`.

| | |
|---|---|
| Upstream | `https://github.com/ChemE-as-Code/core` |
| Base commit | `0e858853e159ded7fc408a98bc294a671cd75c60` (upstream/main, v1.12.0) |
| Fork branch | `develop/offline-first` |
| Audit date | 2026-11-18 |
| License | AGPL-3.0-or-later, © 2026 Artur Schweidtmann (TU Delft / Process Intelligence Research) |

## 1. What the system is

ChemE-as-Code keeps a chemical-plant design as plain, git-tracked files — DEXPI 2.0.1
P&IDs, engineering lists in YAML, design decisions in Markdown — and gives engineers and AI
coding agents a toolkit to validate, format, render and diff them. It is **research-preview**
software (its own README says "research output, not engineering advice").

It is three separable pieces in one repository:

| Piece | Path | Role | Needs an LLM? | Needs network? |
|---|---|---|---|---|
| **`cheme` toolkit** | `src/chemeascode/` | Deterministic engineering engine (the installable package) | **No** | Only two adapters (see §4) |
| **Agent runner** | `agent-cli/` | Runs Claude Agent SDK sessions over a plant repo with a $ cap | **Yes (Anthropic)** | Yes |
| **Viewer** | `viewer/` | Vue/TS web app over the read-only `cheme serve` API | No | localhost API |

The single most important baseline fact for this fork: **the engineering functionality does not
depend on AI inference.** The `cheme` package computes balances, validates, renders and checks
entirely deterministically. The mandatory cloud-AI coupling lives only in `agent-cli/`, which is
*not part of the installable package* (`pyproject.toml` excludes `/agent-cli` and `/viewer` from
the sdist). This substantially narrows the scope of Phases 2–3 (provider-independent engine,
offline-first): the core is already local; the work is concentrated in the authoring agent.

## 2. Core package layout (`src/chemeascode/`)

```
interfaces/      cli (Typer app `cheme`), api (read-only `cheme serve`), mcp
domains/         assessment, chemistry, control, equipment, experiments,
                 piping, process, requirements, safety, spatial
foundation/      units, findings, provenance, reviews, uncertainty, acceptance,
                 workspace, schemas, gitinfo, project_paths, yamlsource, ode, migrate
integrations/    adapters to external tools/services/simulators (see §4)
schemas/         file-format schemas
templates/       what `cheme init` copies into a plant repo (incl. bundled agent skills)
project/         project-level orchestration (run records, etc.)
```

Entry point: `cheme = chemeascode.interfaces.cli:app`. Python ≥ 3.12.

**Import-boundary discipline is already enforced in-tree.** `tests/test_boundaries.py` pins the
import rules; `fastapi`/`uvicorn` are confined to the `serve` extra and the rest of the package
must not import them (AGENTS.md). This is a strong foundation for adding an offline/provider
boundary that is likewise test-enforced.

## 3. Deterministic vs AI-dependent — trust boundaries

```
             ┌─────────────────────────── plant git repo (user data) ───────────────────────────┐
             │  DEXPI P&IDs (.xml) · engineering YAML · DESIGN.md · runs/ · reviews              │
             └──────────────▲───────────────────────────────────────────────▲────────────────────┘
                            │ reads/writes files                             │ reads (read-only)
            ┌───────────────┴───────────────┐                     ┌──────────┴───────────┐
            │  agent-cli/ (Claude Agent SDK) │  ── ANTHROPIC ──►   │  cheme serve (API)   │ ◄── Viewer (localhost)
            │  budget cap · guard hooks      │     cloud           │  read-only, no write │
            └───────────────┬────────────────┘                     └──────────────────────┘
                            │ shells out to
                    ┌───────▼────────┐
                    │  cheme CLI     │  deterministic: validate/fmt/render/diff/process/assess/check
                    └───────┬────────┘
                            │ optional
                    ┌───────▼───────────────────────────────────────────────┐
                    │ integrations/ adapters (thermo, feos, rdkit, dwsim,    │
                    │ idaes, qsdsan, cantera, brightway, pubchem, nist, ...) │
                    └────────────────────────────────────────────────────────┘
```

Trust boundaries that matter for the fork:

1. **Agent → cloud (Anthropic).** The only *mandatory* external AI dependency. Isolated in
   `agent-cli/agent.py`; `ANTHROPIC_API_KEY` is read from the environment only, never printed
   or written. Guard hooks (PreToolUse) already refuse destructive shell commands, writes
   outside `--cwd`, and commands that could leak the key. **This is the Phase 2/4 focus.**
2. **Core → external data services.** Confined to `integrations/` (see §4). Everything else in
   core is offline-pure.
3. **Viewer → `cheme serve`.** `serve` is read-only by contract (AGENTS.md; it never writes to
   the plant repo), talking over a localhost HTTP API. A natural "loopback-only" default for
   Phase 4.

## 4. Network surface (what Phase 3 offline mode must gate)

Outbound-network code in **core** is confined to the integration adapters, not the engine:

- `integrations/http.py` — shared HTTP helper (the choke point to gate).
- `integrations/chemsep.py` — ChemSep IPD data.
- External-data adapters that reach the internet by nature: `pubchem.py`, `nist_webbook.py`,
  `nist_kinetics.py`, `osha.py`, `cactus.py`, `rmg.py`, `prediction_services.py`, `github.py`.
- Simulator/tool adapters that are *local* but external processes: `dwsim.py`/`dwsim_worker.py`
  (DWSIM, .NET/Mono), `idaes.py`/`idaes_worker.py` (IDAES + solver), `qsdsan.py`, `cantera.py`,
  `feos.py`, `thermo.py`, `rdkit.py`, `unifac.py`, `brightway.py`.

`anthropic`/`claude` strings in core appear only in `foundation/schemas/run_record.py` and
`project/run_records.py` — i.e. *recording* the versions/cost of an agent run as provenance,
**not** performing inference. Confirmed: the core does no LLM calls.

`interfaces/mcp/` and `integrations/claude_code.py` exist and should be inspected for Phase 4
(an MCP server is a potential network/trust surface); not yet audited in depth.

## 5. Implications for later phases (observed, not yet built)

- **Phase 2 (provider-independent AI):** target `agent-cli/`. It is already a clean, self-contained
  runner with budget caps, guard hooks and run recording. The question to answer empirically
  (not assume) is whether the Claude Agent SDK can be pointed at a local OpenAI-compatible
  endpoint, or whether a separate provider-independent agent loop is needed. `ollama` is **not
  installed** on this machine — a prerequisite to benchmark local models.
- **Phase 3 (offline-first):** the engine is already offline; the work is (a) a strict mode that
  gates `integrations/http.py` and the online adapters fail-closed, and (b) readiness checks for
  models/assets. `cheme serve` already models a read-only, loopback-friendly surface.
- **Phase 4 (security):** build on the existing guard-hook model in `agent-cli/` and the
  read-only `serve` contract; add default-deny outbound in strict mode.
- **Phase 6 (correctness):** the deterministic engine plus `tests/test_boundaries.py` and the
  `file:line`+rule-id findings model are assets to extend, not replace.

## 6. Open questions to resolve before building

1. Does the Claude Agent SDK in `agent-cli/` support a configurable base URL / non-Anthropic
   provider, or must we fork the agent loop? (inspect `agent-cli/agent.py`)
2. What exactly does `interfaces/mcp/` expose, and over what transport?
3. Which `integrations/` adapters degrade gracefully when offline vs raise? (Phase 3 fail-closed)
4. Canonical baseline test pass rate on **Python 3.12** (see `UPSTREAM_AUDIT.md`).
