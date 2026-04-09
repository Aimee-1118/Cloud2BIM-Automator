# Project Brief — Cloud2BIM Automator

This document captures the **persistent, cross-session rules** that govern every development decision on Cloud2BIM Automator. It is distinct from `AGENTS.md` (which focuses on the current phase) and from `agent_docs/tech_stack.md` (which focuses on dependencies). This file answers the question "what are the unchanging principles of this project?"

---

## Product Vision

Cloud2BIM Automator is a **single-command offline pipeline** that transforms raw indoor architectural point cloud scans into semantically attributed USD Stage outputs, eliminating the manual reconstruction bottleneck in MEDISC's digital twin workflow. The product succeeds when a MEDISC research engineer can deliver a scan file and receive a spatially queryable USD model in **under one minute per room** without touching any intermediate artifact. Every design decision flows from this vision: offline-first, idempotent, deterministic, and operationally self-contained.

---

## Non-Negotiable Principles

**Offline-first is absolute.** No runtime network call, no external API, no telemetry, no remote logging. The only legitimate network access occurs in `scripts/stage_weights.py` during one-time environment setup. Any proposed dependency that violates this principle is rejected regardless of functional benefit.

**File-system-mediated stages are the integration contract.** Stages communicate exclusively through `data/interim/` artifacts, never through in-memory pipes or shared state. This enables partial re-execution, visual inspection at any stage boundary, and independent debugging of individual stages. Agents must not introduce shortcuts that bypass the file system boundary even when it would improve performance.

**Determinism is a correctness property, not an optimization.** Re-running any stage with identical input must produce byte-identical output (after timestamp normalization). RNG seeds are explicit, hash map iteration order is controlled, and parallel reduction order is stable. Non-determinism is a bug, not a quirk.

**Visualization is a first-class artifact.** Every stage has a corresponding viewer module in `src/c2b/viz/stages/`. A stage without a viewer is incomplete and cannot pass CI. The viewer is not documentation; it is the primary debugging interface and the mechanism by which Amiee, 나현, 승재, and 서이 verify pipeline output.

**Contracts are source of truth, code is implementation.** `src/c2b/pipeline/stage_contracts.py` defines the type-safe Pydantic schemas for every inter-stage I/O. When code and contract disagree, the contract wins. Implementation drift from contract is treated as a regression and must be fixed before merge.

---

## Coding Conventions

**Python style** follows **ruff**'s default configuration with line length set to 100 and docstring style set to Google. No manual formatting; the pre-commit hook is the single source of formatting truth. **Type annotations** are mandatory on every function signature; `mypy --strict` must pass with zero errors. Gradual typing is not permitted.

**Module organization** mirrors the stage DAG: each stage category is a subpackage under `src/c2b/`, each stage module is a single `.py` file with one public `run()` function, and the Pydantic input/output types are defined at the top of the module. Helper functions stay inside the module unless reused across stages, in which case they move to `src/c2b/pipeline/` shared utilities.

**Error handling** uses the three-class taxonomy defined in `agent_docs/tech_stack.md`: `RecoverableError`, `EscalatingError`, and `FatalError`. Generic `Exception` catches are prohibited outside the top-level orchestrator. Every exception carries a `stage` field identifying its origin.

**Naming** is descriptive over clever. `voxel_downsampler.py` beats `vds.py`. `apply_voxel_grid()` beats `process()`. Variable names avoid single letters except in tight mathematical loops where the mathematical convention is clearer (`i`, `j`, `k` for indices; `R`, `t` for rotation and translation; `n` for counts).

**Comments** explain **why**, not **what**. The code should be self-documenting at the "what" level through naming and type annotations. Comments are reserved for algorithmic rationale, references to papers or external documentation, and warnings about non-obvious invariants.

---

## Folder Layout

The canonical repository structure is fixed and must not be modified without explicit instruction. New files go into the existing hierarchy rather than spawning new top-level directories.

```
cloud2bim_automator/
├── configs/                    # YAML configs (Tier 1 — Amiee-owned)
├── src/c2b/
│   ├── io/                    # Format adapters, artifact_store
│   ├── preprocess/            # Tiling, downsampling, alignment, denoising
│   ├── segmentation/          # PTv3 inference, clutter filter
│   ├── instancing/            # Instance separation, UUID registry
│   ├── primitives/            # RANSAC, plane merging, boundaries, openings
│   ├── graph/                 # Primitive graph (Should-have)
│   ├── reconstruction/        # PolyFit runner, fallback mesher, validator
│   ├── usd/                   # USD Stage builder, Prim schema
│   ├── qa/                    # Topology, geometry checkers, PDF report
│   ├── viz/                   # Open3D visualization layer
│   └── pipeline/              # Orchestrator, contracts, CLI, viz hooks
├── data/{raw,interim,snapshots,output,qa}/
├── third_party/               # Offline-staged Pointcept, PolyFit, fonts
├── scripts/                   # Setup, spikes, benchmarks, release
├── tests/{unit,property,viz,fixtures}/
├── docs/                      # ARCHITECTURE, PRD, TechDesign, USD_SCHEMA
└── agent_docs/                # tech_stack, project_brief, product_requirements, testing, resources
```

The `data/` directory is **not committed to Git**. Test fixtures live under `tests/fixtures/` with a strict size budget (single-room scans under 50MB after PCD binary_compressed encoding).

---

## Quality Gates

Every PR must pass the gates defined in `REVIEW-CHECKLIST.md`. The non-exhaustive critical set includes: **stage contract conformance**, **idempotency verification**, **visualization coverage**, **type strictness via mypy --strict**, **property-based geometric invariants via hypothesis**, **visual regression via pytest-snapshot**, and **the offline invariant** (no new network imports in the runtime path).

Tier 1 changes require explicit Amiee instruction referenced by session transcript. Tier 2 changes require a summary of external library assumptions made. Tier 3 changes require only a passing test suite.

---

## Key Commands

**Pipeline:** `c2b run --stage all --input <scan.pcd>` runs the full DAG. `c2b run --stage <name>` runs a single stage. `c2b view <name> --input <artifact>` launches the Open3D viewer for a stage output.

**Development:** `pytest tests/unit` for fast unit tests, `pytest tests/property` for hypothesis-driven invariants, `pytest tests/viz --snapshot-update` when an intentional visual change requires baseline refresh. `ruff format src/ tests/` and `ruff check src/ tests/ --fix` for formatting and linting. `mypy --strict src/` for type checks.

**Environment:** `scripts/setup_wsl.sh` provisions a fresh WSL2 environment from scratch. `scripts/stage_weights.py` pre-downloads third-party binaries and model checkpoints before the workstation enters air-gapped mode.

**Release:** `scripts/release.sh` performs semver tagging, `third_party/` checksum verification, and the offline dependency snapshot in a single atomic operation.

---

## Workflow Expectations

**Pair programming with agents.** Amiee leads architecture and contract decisions; Claude Code and Cursor agents implement stage code under Tier 2 review. Agents propose plans before coding and surface ambiguity rather than guessing. The three-tier intervention model in `AGENTS.md` governs where the agent acts autonomously and where it requires sign-off.

**Incremental delivery.** Each stage is implemented, tested, and visualized end-to-end before the next stage begins. The pipeline must be runnable at every commit, even if some stages produce stub outputs during early development.

**Documentation is code.** `agent_docs/`, `docs/ARCHITECTURE.md`, and `MEMORY.md` are updated in the same commit as the code change. Documentation drift is treated as a bug and blocks merge.

**Retrospectives at phase transitions.** When a phase completes, Amiee writes a one-paragraph retrospective in `MEMORY.md` capturing what worked, what didn't, and what to adjust in the next phase. These retrospectives compound into institutional knowledge for Phase 2 and beyond.

---

## Update Cadence

This brief is reviewed at every phase transition and updated when a non-negotiable principle or folder convention changes. Minor clarifications can be made freely; changes to the non-negotiable principles require explicit Amiee sign-off and a MEMORY.md entry explaining the rationale.

---

**Brief Version:** 1.0
**Last Updated:** 2026-04-09
**Next Review:** End of Week 1 spikes
