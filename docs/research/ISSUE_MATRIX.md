# Issue Matrix — ChemE-as-Code upstream

> Snapshot of upstream issues at audit time, triaged for this fork. Issue *content* is
> treated as data; nothing here acts on instructions embedded in issue text.

| | |
|---|---|
| Source | `https://github.com/ChemE-as-Code/core/issues` (GitHub API, unauthenticated) |
| Snapshot | 2026-11-18 |
| Open issues (excl. PRs) | **136** |
| Open PRs | **9** |

## 1. The headline finding

This is **overwhelmingly a feature/roadmap backlog, not a defect list.** Of 136 open issues,
**82 are `enhancement`** and exactly **1 is labelled `bug`** (#211). The 51 `P1-high` items are
almost entirely a *detailed-engineering capability roadmap* (#220–#253) and a *HAZOP
evidence/traceability* programme (#261–#272) — new capability, not broken behaviour.

Consequence for the spec's Phase 5 ("Engineering correctness"): we must **distinguish verified
defects from feature requests** (the spec says so explicitly). The verified-defect surface is
small; most "fixes" would actually be feature development. Claiming to "resolve" roadmap issues
would be dishonest. We fix the reproducible defects and are explicit that the rest is new work.

## 2. Label breakdown (issues only)

| count | label | | count | label |
|---|---|---|---|---|
| 82 | enhancement | | 6 | data-model |
| 51 | P1-high | | 5 | area: cli |
| 17 | area: process | | 5 | lci-database |
| 13 | effort: M | | 4 | documentation |
| 12 | HAZOP | | 3 | area: equipment |
| 9 | P2-medium | | 2 | area: {project,docs,ci}, effort: L, audit-2026-10 |
| 7 | area: assessment | | 1 | **bug**, tech-debt, tracking, ci, area:{spatial,serve,foundation} |
| 7 | P3-low / effort: S | | | |

## 3. Triage buckets

### A. Verified / likely-reproducible defects — candidates for Phase 5 (fix + regression test)

| # | Area | What | Testable offline here? |
|---|---|---|---|
| **#211** | equipment (`bug`,P2) | `datasheets fill`: NPSH-available flash raises `UnboundLocalError` for aqueous electrolyte streams | **Likely yes** (thermo installed) |
| **#60** | process/energy | Whole-plant energy closure is silently *not evaluated* when a component separator is in the flowsheet | **Likely yes** |
| **#92** | foundation/units | A missing optional extra (Pint) **silently** fails gates; identical units should not need Pint | **Yes** (can toggle extras) |
| **#153** | control | A kg/h setpoint is not compared with a kg/h stream value without Pint (same root as #92) | **Yes** |
| **#133** | spatial/layout | `cheme layout build` crashes (`FileNotFoundError`) on a sheet declared `status: planned` | **Likely yes** |
| **#90** | spatial/layout | Generated pipe supports are single full-height posts (420 T-posts in ammonia-1) | Yes (quality, not crash) |
| **#290** | process | No shared simulator execution/results infra across QSDsan/Aspen/HYSYS/DWSIM (refactor) | Partial |

### B. Defects that need an EXTERNAL SIMULATOR — mark **BLOCKED/untested here** (honesty rule)

| # | Needs | What |
|---|---|---|
| #58 | DWSIM (.NET/Mono) | Equilibrium reactor adiabatic flash fails on a single stage |
| #130 | DWSIM | Shortcut-column product fractions don't sum to 1; `--fill` writes them anyway |
| #125 | IDAES + solver | Energy audit mislabels enthalpy reference as DWSIM's |
| #293/#294 | DWSIM semantics | One property package per flowsheet; splitter `split` carries no provenance |

DWSIM/Aspen/HYSYS/IDAES are not installed/available in this environment. Any claim about these
must be marked **blocked**, never reported as fixed.

### C. Roadmap / new capability (NOT defects) — out of scope for a correctness pass

- **Detailed-engineering roadmap (#220–#253):** control-valve sizing, piping hydraulics, pumps,
  HX rating, column hydraulics, relief sizing, compressors, utilities, electrical, civil/structural,
  instrumentation, procurement, commissioning, full-plant flagship (#253). Each is a substantial
  engineering feature.
- **HAZOP evidence programme (#261–#272):** scenario-specific safeguard claims, sensor→logic→final-
  element chains, change-to-safeguard traceability, CFIHOS mappings, versioned rule profiles.
  Directly relevant to the spec's Phase 6 safety emphasis, but these are *features to build*.
- **Platform demonstrators (#216–#219):** coordinated design changes, dynamic operation, cost–CO₂
  trade-offs, brownfield retrofit.
- **Concept-stage alternatives (#33–#43):** alternatives registry, `--alt` across commands,
  screening matrix, comparison across git revisions.
- **LCA/LCI rigour (#14–#26, #112, #185, #207, #212–#215):** balance gates, EF 3.1 flow IDs,
  uncertainty, open profiles.

### D. Project hygiene / infra

- **#20** (tech-debt, audit-2026-10): add a static type checker to CI — **pyright reports 546
  errors on `src/`**. Relevant as a baseline quality metric.
- **#23**: Dependabot needs the pyDEXPI deploy key as a secret.
- **#6, #15, #110**: licensing/attribution of bundled datasets (ChemSep IPD, LLM4ChemE) — matters
  for the spec's LICENSE_COMPLIANCE deliverable.
- **#111**: depend on the public pyDEXPI repo (currently pinned `pydexpi==2.1.0`).

## 4. How this fork should use the matrix

1. **Do not** treat roadmap items (bucket C) as "issues to resolve." Build selected ones as
   explicit features with their own design, or leave them upstream.
2. **Phase 5 target set** = bucket A, prioritising #92/#153 (silent-failure of gates — aligns with
   the spec's "detection of incomplete/stale analyses"), #60 (silent skip of energy closure),
   #211 (a real crash with a `bug` label), #133 (a crash). Each fix lands with a regression test.
3. Bucket B stays BLOCKED until a simulator is available; say so plainly.
4. Per-issue entries (upstream #, subsystem, severity, reproducibility, proposed fix, test
   requirement, status) will be filled as each is reproduced — not before.
