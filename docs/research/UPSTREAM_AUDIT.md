# Upstream Audit — ChemE-as-Code (reproducible baseline)

> Milestone 1 deliverable. Records the upstream state **as actually reproduced** on this machine.
> No result here is aspirational; sections not yet verified are marked PENDING/BLOCKED.

## A. Repository status

| | |
|---|---|
| Upstream URL | `https://github.com/ChemE-as-Code/core.git` |
| Base commit (upstream/main) | `0e858853e159ded7fc408a98bc294a671cd75c60` |
| Version | 1.12.0 (tags `v1.0.0` … `v1.12.0`) |
| Commits in history | 296 |
| Working branch (fork) | `develop/offline-first` (clean, no commits yet) |
| Remote | `upstream` → ChemE-as-Code/core (no fork remote created; none authorized yet) |
| License | AGPL-3.0-or-later, © 2026 Artur Schweidtmann; TU Delft disclaims interest |
| Created / last push | 2026-10-28 / 2026-11-18 (actively developed) |
| Size | ~15 MB |

Clone preserved full history and tags. `origin` was renamed to `upstream`; no pushes made.

## B. Environment reproduced

| Tool | Present | Note |
|---|---|---|
| git | 2.54.0 | |
| uv | yes | used to build the env |
| python3 | 3.15.2 (uv-selected) | **project targets 3.12** — see §D.1 |
| node / npm | yes | for `viewer/` |
| cargo, go, docker | yes | |
| **ollama** | **NO** | needed for Phase 2 local inference benchmarks |

## C. How it installs, builds and runs (verified)

- **Install:** `uv sync` → **exit 0** (environment built successfully). Package is `cheme-as-code`,
  console script `cheme`, build backend hatchling.
- **Run smoke test:** `uv run cheme --version` → `cheme 1.12.0 (pyDEXPI 2.1.0)`; `import chemeascode`
  succeeds. Both **verified**.
- **Dev workflow (from AGENTS.md):** `uv run pytest -n auto` (parallel, as CI), then
  `uv run ruff format && uv run ruff check` before every commit. ruff pinned `0.17.4`, line length 100.
- **Core commands:** `cheme init|validate|fmt|render|diff|process|layout|assess|check|status|safety|serve`.
- **Agent runner (`agent-cli/`):** separate project; `uv sync` there, `export ANTHROPIC_API_KEY`,
  `./run.sh --task-file … --cwd … --budget N`. Hard USD cap enforced by the SDK; PreToolUse guard
  hooks; appends cost/tokens/session to `runs.jsonl`.
- **Viewer (`viewer/`):** Node/Vue/TS, reads the read-only `cheme serve` API; Playwright e2e tests.

## D. Dependency analysis

Core runtime deps (small, all have 3.15 wheels): `pydexpi==2.1.0` (pinned, ADR 0004), `typer`,
`pyyaml`, `pydantic`, `lxml`, `numpy>=2.0`.

Optional extras: `serve` (fastapi/uvicorn), `png` (resvg-py), `props` (thermo==0.6.1,
chemicals==1.5.2, CoolProp==8.0.0), `saft` (feos==0.10.5), `units` (pint), `cantera`,
`chemistry` (rdkit), `lca` (bw2data/bw2calc).

### D.1 PLATFORM FINDING — Python 3.15 vs the 3.12 target

`uv` selected **Python 3.15.2**. Two optional dependency sets are explicitly marker-gated
`python_version < '3.15'` in `pyproject.toml` and are therefore **NOT installed** here:

- **cantera** (`cantera>=3.2; python_version < '3.15'`) — microkinetics cross-check, furnace.
- **Brightway LCA** (`bw2data`, `bw2calc; python_version < '3.15'`) — `cheme assess lca` brightway backend.

The pyproject comments confirm this is deliberate: *"No wheels for Python 3.15 yet."* CI and the
project target **3.12**. Implications:

1. This machine's baseline run (3.15) will **skip** cantera- and brightway-dependent tests, and the
   strict `filterwarnings = error` setting may turn 3.15-only stdlib deprecations into failures that
   are **not** real upstream defects.
2. The **canonical** reproducible baseline must be taken on **Python 3.12** (`uv sync --python 3.12`).
   → tracked as the next action; results in §E.

## E. Baseline test results

Collection: **4846 tests collected in 12.7 s, no collection errors.**

### E.1 Python 3.15.2 run (forward-compat data point)
`uv run pytest -n auto -q` — **STATUS: RUNNING** (launched in background). Results (passed/failed/
skipped/xfailed/errors, wall time, and the specific failures with root-cause classification) to be
filled verbatim from the run log when it completes. Any failure will be classified as:
(a) real upstream defect, (b) 3.15-portability artefact, or (c) missing-optional-dependency skip.

### E.2 Python 3.12 canonical run
**STATUS: PENDING** — to run after E.1 on a 3.12 env to match CI. This is the authoritative baseline.

### E.3 Known environment limits (mark BLOCKED, do not fake)
- External simulators **DWSIM, Aspen Plus, HYSYS, IDAES** not available → their adapter/integration
  tests are expected to skip or be blocked.
- Network-dependent adapter tests (PubChem, NIST, OSHA, …) depend on connectivity policy.
- `ollama`/local models absent → agent-cli local-inference paths untestable until Phase 2 setup.

## F. Static-quality baseline
- `ruff` config present (pinned 0.17.4). A `ruff check` baseline is PENDING (will record clean/dirty).
- Upstream #20 reports **pyright: 546 errors on `src/`** (no type checker in CI yet). Recorded as the
  starting type-health metric; not re-run here yet.

## G. Licensing implications (for LICENSE_COMPLIANCE deliverable)

- The whole repo (toolkit, `viewer/`, `agent-cli/`) is **AGPL-3.0-or-later**. The AGPL §13
  network-use clause means **any modified version offered to users over a network (e.g. a hosted
  `cheme serve` / Viewer) must offer its corresponding source.** A hosted offering of this fork
  triggers that obligation.
- **No proprietary closed-source fork** is permissible without meeting AGPL obligations. The spec's
  commercial-deployment goal must be reconciled with this (dual-licensing would require the
  copyright holder's agreement; TU Delft/Schweidtmann hold copyright).
- Preserve `LICENSE`, `NOTICE`, `CITATION.cff` and the TU Delft disclaimer. Do not misrepresent
  authorship. Fork branding must not imply endorsement by PI Research/TU Delft.
- **Bundled third-party data** keeps its own terms (recorded in adjacent `LICENSE`/`SOURCE.md`).
  Open upstream issues flag unsettled provenance: **#6** (ChemSep `srk.ipd` licence confirmation),
  **#15** (credit prior work), **#110** (LLM4ChemE solvent/polymer dataset licences). These must be
  resolved before redistributing those datasets in a fork.

## H. Key findings (summary)

1. The repo is **real, mature and active** (v1.12.0, 296 commits, 136 open issues mostly roadmap).
2. **AI dependence is isolated to `agent-cli/`; the `cheme` engine is deterministic and offline-capable
   already.** This is the central lever for Phases 2–3.
3. Outbound network in core is confined to `integrations/` (choke point: `integrations/http.py`).
4. **Python 3.15 vs 3.12** is the first real portability caveat; canonical baseline must be 3.12.
5. Verified *defects* are a small set (see `ISSUE_MATRIX.md` bucket A); most backlog is new capability.
6. AGPL §13 governs any hosted offering; bundled-dataset provenance has open questions.

## I. Next actions (Milestone 1 → 2)
- [ ] Fill §E.1 from the 3.15 run log.
- [ ] Run and record the canonical §E.2 Python-3.12 baseline.
- [ ] Record `ruff check` status (§F).
- [ ] Inspect `agent-cli/agent.py` + `interfaces/mcp/` for the Phase 2 provider question.
- [ ] Reproduce one bucket-A defect end-to-end (candidate: #92/#153 silent Pint-gate failure).
