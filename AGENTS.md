# AGENTS.md — Cloud2BIM Automator

**Universal instruction file for all AI coding agents** (Claude Code, Cursor, Gemini CLI, GitHub Copilot). This file is the **single source of truth** for the current development phase, task boundaries, and review gating. Every agent session must begin by reading this file in full before any other action.

---

## 🎯 Project Identity

**Product:** Cloud2BIM Automator
**One-line:** An offline CLI pipeline that converts raw indoor point cloud scans into semantically attributed USD Stage outputs for MEDISC digital twin workflows.
**Owner:** Amiee (MEDISC, Prof. Gong Hyun-jung lab)
**Stage:** MVP 1.0 — 8-week pilot targeting MEDISC 연구실 단일 건물
**Runtime:** Air-gapped WSL2 Ubuntu 22.04 on Windows 11 host, RTX 3060 Laptop 6GB VRAM hard ceiling

---

## 🏗️ Active Phase & Goal

**Current Phase:** **Week 1 — Parallel Risk Spikes**

The Week 1 objective is to resolve three independent technical risks before any production pipeline code is written. All three spikes run in parallel and must produce go/no-go decisions before Week 2 implementation begins.

**Spike A — PTv3 Sanity Check:** `scripts/ptv3_sanity_check.py` runs Pointcept PointTransformerV3 with the ScanNet v2 pretrained checkpoint against a single-room MEDISC 연구실 scan and verifies semantic label quality via Open3D visual inspection. Success criterion is **visually coherent wall/floor/ceiling/furniture separation** without fine-tuning. Failure branches to a small fine-tuning data collection path (5–10 manually labeled rooms).

**Spike B — USD Smoke Test:** `scripts/usd_smoke_test.py` creates a 10-instance toy USD Stage with full `c2b:` namespace custom attributes, serializes it, deserializes it, and verifies round-trip attribute preservation. Validates `usd-core` WSL2 build, `pxr.Usd` API assumptions, and custom attribute persistence in under one day.

**Spike C — PolyFit Fallback Feasibility:** Verifies that the **alpha-shape + extrusion fallback path** can produce a 2-manifold mesh from a single-room primitive set independently of PolyFit binary availability. This de-risks the Must-have mesh reconstruction path from the PolyFit BILP dependency.

**Exit criterion:** Three spike reports committed to `docs/spike_reports/`, each with a go/no-go recommendation and any design adjustments to propagate into Week 2 stage contracts.

---

## 📐 Architectural Non-Negotiables (Amiee-Owned)

The following decisions are **immutable constraints** delivered to agents. Agents must not modify these without an explicit instruction from Amiee in the session transcript.

**Stage DAG monolith** — single Python process, file-system-mediated stage boundaries, re-entrant via artifact hash skip logic in `orchestrator.py`. No microservices, no message queues, no inter-process RPC.

**PCD binary_compressed as internal standard** — `io/cloud_reader.py` is the anti-corruption layer that normalizes `.xyz` and `.pcd` inputs to PCD binary_compressed at the entry point. All downstream stages consume PCD only. This boundary is non-negotiable even when a stage's logic would technically work with raw NumPy arrays.

**USD Must-have, IFC Could-have** — `mesh_writer.py` produces USD Stage via `pxr.UsdGeom` as the primary output. IFC4 via IfcOpenShell is explicitly deferred to post-MVP and exists in the codebase only as an interface stub.

**PTv3 inference budget** — `configs/ptv3_inference.yaml` fixes **voxel size ≥ 0.05m**, **tile point count 40k–80k**, **batch size 1**, **FP16 mixed precision**. Any agent-proposed change to these constraints is an automatic Tier 1 escalation.

**USD Prim schema** — the `c2b:` namespace attributes (`c2b:instance_uuid`, `c2b:semantic_class`, `c2b:confidence`, `c2b:aabb`, `c2b:source_stage`) are declared in `configs/usd_schema.yaml` and must not be renamed or restructured without agreement from 서이's integration layer.

**Offline-only** — `orchestrator.py` blocks network calls at runtime. No agent-generated code may introduce `requests`, `httpx`, `urllib`, or any outbound network dependency in the runtime path. Package downloads occur only during initial environment setup, never during pipeline execution.

---

## 🔐 Three-Tier Intervention Model

Every file in the repository is classified by the tier of review it requires. Agents must check a file's tier before committing changes and trigger a PR review request on Tier 1 or Tier 2 modifications.

**Tier 1 — Amiee-Owned (immutable without explicit instruction):** `src/c2b/pipeline/stage_contracts.py`, `configs/*.yaml` default values, `configs/usd_schema.yaml`, any file defining the clutter PCD interface for 승재's module or the USD Prim schema for 서이's integration layer. Agents reading these files is allowed; modifying them without an explicit Amiee instruction is a violation.

**Tier 2 — Agent Drafts, Amiee Reviews Before Merge:** `src/c2b/segmentation/ptv3_engine.py`, `src/c2b/reconstruction/polyfit_runner.py`, `src/c2b/reconstruction/mesh_validator.py`, `src/c2b/usd/mesh_writer.py`, `src/c2b/pipeline/orchestrator.py`. These files sit at external library boundaries where **silent accumulation of incorrect API assumptions** is the dominant failure mode. Agent-authored changes must trigger an explicit PR review request with a summary of library-level decisions made.

**Tier 3 — Full Delegation (Amiee confirms merge commit only):** `src/c2b/io/artifact_store.py`, `src/c2b/viz/core/palette.py`, `tests/fixtures/`, all boilerplate utility modules, visualization stage viewers that derive from `viz/core/viewer.py`, documentation generators. Agents own these files end-to-end.

Tier enforcement is expressed via `.github/CODEOWNERS` for GitHub-backed workflows and by explicit mention in this file for any agent that does not parse CODEOWNERS natively.

---

## 🧪 Quality Gates (Blocking)

Before any stage is marked complete, it must pass the following automated checks. Failing any gate blocks the merge regardless of functional correctness.

**Stage contract conformance** — every stage output must validate against its `stage_contracts.py` Pydantic model. Schema drift is treated as an API break.

**Idempotency check** — re-running a completed stage with identical input must produce byte-identical output (after normalizing timestamps). This is verified by `tests/test_idempotency.py` running each stage twice and hashing the results.

**Visualization coverage** — `tests/test_viz_coverage.py` asserts that every stage declared in `stage_contracts.py` has a corresponding viewer module in `src/c2b/viz/stages/`. A new stage without a viewer fails CI.

**Type strictness** — `mypy --strict` on `src/c2b/` must pass with zero errors. Gradual typing is not permitted; every function signature is fully annotated.

**Property-based invariants** — `hypothesis`-driven tests must pass for geometric invariants (plane merge commutativity, Z-up normal alignment after gravity alignment, UUID preservation transitivity across stages).

**Visual regression** — `pytest-snapshot` compares Open3D off-screen renders of canonical test fixtures against stored baselines. Intentional visual changes require explicit snapshot update with a justification in the commit message.

---

## 🛠️ Primary Commands

The following commands are the canonical interaction surface for the pipeline and its development workflow. Agents should use these exactly as written and should not reinvent wrappers.

**Pipeline execution:** `c2b run --stage all --input <path/to/scan.pcd>` runs the full DAG. `c2b run --stage <stage_name>` runs a single stage and resumes downstream on demand. `c2b run --force` bypasses the artifact hash skip logic.

**Visualization:** `c2b view <stage_name> --input <artifact_path>` launches the Open3D viewer for a stage output. `./scripts/view.sh <stage> <scan_id>` is the shortcut form.

**Testing:** `pytest tests/unit` for unit tests, `pytest tests/viz --snapshot-update` for intentional visual regression updates, `pytest tests/property` for hypothesis-driven invariant checks.

**Formatting and linting:** `ruff format src/ tests/` followed by `ruff check src/ tests/ --fix`. `mypy --strict src/` for type checks. These run automatically via `pre-commit` hooks on every commit.

**Environment setup:** `scripts/setup_wsl.sh` provisions the WSL2 conda environment (PCL, CGAL, PolyFit, usd-core) and the `uv`-managed Python dependency layer. Run once on a fresh workstation.

**Offline dependency staging:** `scripts/stage_weights.py` pre-downloads the PTv3 checkpoint and all third-party binaries to `third_party/` before the workstation enters the air-gapped environment. This script is the only legitimate network-touching code path in the project.

---

## 🗂️ Repository Layout Reference

The canonical folder structure is documented in `agent_docs/project_brief.md`. Agents must respect the existing layout and must not introduce new top-level directories without explicit instruction. New stage modules go under `src/c2b/<stage_category>/` with a corresponding viewer in `src/c2b/viz/stages/view_<stage>.py` and a contract entry in `src/c2b/pipeline/stage_contracts.py`.

---

## 🔄 Agent Workflow Directives

**Plan-first:** Before any non-trivial code change, the agent must propose a plan that references the affected tier(s), the specific contract(s) involved, and the test strategy. Implementation begins only after Amiee acknowledges the plan.

**Incremental builds:** Each stage is implemented and verified end-to-end (including its viewer and contract entry) before moving to the next stage. The pipeline should be runnable at every commit, even if some stages produce stub outputs.

**Visual verification loop:** UI and visualization changes follow a **Generate-Render-Inspect-Refine** cycle. The agent generates the viewer code, runs the off-screen renderer to capture a PNG, compares against the snapshot baseline, and refines before committing.

**Self-healing test pattern:** When a test fails, the agent captures the error, the relevant code snippet, and any diagnostic output (Open3D render, PCD header inspection, PTv3 confidence histogram), then proposes a targeted fix rather than a broad rewrite.

**Communication economy:** Concise plans, terse status updates, and precise terminology. The agent asks clarifying questions when a contract is ambiguous rather than guessing; ambiguity at Tier 1 or Tier 2 is a blocking question.

**Documentation updates:** When a stage contract changes, the corresponding `agent_docs/` entry and `docs/ARCHITECTURE.md` section must be updated in the same commit. Documentation drift is treated as a bug.

---

## 📚 Supporting Documentation

All agents must treat the following documents as **extended context** and read them as needed during a session.

`agent_docs/tech_stack.md` — full dependency list, versions, and setup commands.
`agent_docs/project_brief.md` — persistent project rules, conventions, folder layout, and update cadence.
`agent_docs/product_requirements.md` — feature list and user stories from the PRD.
`agent_docs/testing.md` — testing strategy, framework choices, and pre-commit hook specification.
`agent_docs/resources.md` — curated external references.
`docs/TechDesign-Cloud2BIM-Automator-MVP.md` — the full Technical Design Document.
`docs/PRD-Cloud2BIM-Automator-MVP.md` — the full Product Requirements Document.
`MEMORY.md` — session-persistent state: current phase, open blockers, recent decisions.
`REVIEW-CHECKLIST.md` — the manual review checklist applied before every PR merge.

---

## 🚦 Phase Transition Protocol

When a phase completes, the agent proposes an update to the `## 🏗️ Active Phase & Goal` section of this file along with a one-paragraph retrospective appended to `MEMORY.md`. Amiee reviews and commits the phase transition. Agents must not auto-advance phases without this explicit handoff.

---

**Last Updated:** 2026-04-09
**Current Phase Owner:** Amiee
**Next Phase Trigger:** Week 1 spike reports committed to `docs/spike_reports/`
