# MEMORY.md — Cloud2BIM Automator Session State

This file is the **persistent working memory** for all agent sessions. It captures the current phase, active blockers, recent decisions, and open questions that survive across sessions. Agents must read this file at session start and propose updates at session end.

---

## 🏗️ Active Phase & Goal

**Phase:** Week 1 — Parallel Risk Spikes
**Start Date:** 2026-04-09
**Target Exit:** 2026-04-16

The goal of this phase is to resolve three independent technical risks before any production pipeline code is written. Success means three spike reports committed to `docs/spike_reports/` with explicit go/no-go recommendations, and any design adjustments propagated into the Week 2 stage contract definitions.

**Active Spikes:**

**Spike A (PTv3 Sanity Check)** verifies whether the Pointcept PointTransformerV3 **ScanNet200** pretrained checkpoint generalizes to a MEDISC 연구실 scan (Apple RoomPlan/LiDAR source) without fine-tuning. The expected outcome is visually coherent semantic separation of walls, floors, ceilings, and furniture evaluated via a 3-axis go/no-go matrix (structural separation, object/clutter separation, downstream RANSAC viability). The fallback branch — collecting 5 to 10 manually labeled rooms for small-scale fine-tuning — is pre-planned but not yet activated. Owner: Amiee. Status: **in progress** (began 2026-04-09).

**Spike B (USD Smoke Test)** verifies the `usd-core` WSL2 build, the `pxr.Usd` API surface, and custom attribute round-trip preservation under the `c2b:` namespace. The expected outcome is a 10-instance toy USD Stage that survives a serialize-deserialize cycle with 100% attribute fidelity. This spike should complete in under one day. Owner: Amiee (Claude Code-assisted). Status: not started.

**Spike C (PolyFit Fallback Feasibility)** verifies that the alpha-shape plus normal-direction extrusion fallback path can produce a 2-manifold mesh from a single-room primitive set, fully independent of PolyFit binary availability. This de-risks the Must-have mesh reconstruction path. Owner: Amiee. Status: not started.

---

## 🚧 Open Blockers

~~**Pilot scan delivery**~~ — **RESOLVED 2026-04-09.** Three Apple RoomPlan/LiDAR XYZ scans acquired at `C:\Users\82103\Downloads\Scan-to-BIM\source\` (`cloud.xyz` 3.3M pts, `2026. 4. 7.xyz` 2M pts, `4월 7일 오후 12_23 (1).xyz` 4M pts). Format: space-separated X Y Z R G B, no header. Companion files: `4.csv` (RoomPlan metadata), `4.dxf` (floor plan).

**USD schema agreement with 서이** — the `c2b:` namespace custom attribute list must be agreed with 서이's integration layer before Sprint 2 (Week 2) begins. Draft schema is captured in `configs/usd_schema.yaml` (to be created during Spike B) and must be reviewed by 서이 before it hardens into a Tier 1 constraint.

**Clutter PCD interface declaration with 승재** — the PCD field schema for `data/semantic/clutter/*.pcd` must include semantic class as an attributed field. 승재 must confirm that this format is directly loadable by the object tracking module without additional preprocessing. Target confirmation: end of Week 2.

---

## ✅ Recent Decisions

**MVP scan target is MEDISC 연구실, not hospital data.** Rationale: scan repeatability, ground-truth accessibility for quantitative metric baselining, and closer alignment with the S3DIS and ScanNet pretrained checkpoint distribution. Hospital deployment is deferred to Phase 2.

**USD is Must-have; IFC is Could-have.** Rationale: alignment with the existing Blender and XR pipelines, instance hierarchy expressivity via Prim scopes, and direct consumption by the Clinical Environment Simulator. IFC will be derived from USD via a post-conversion path in Phase 2.

**PCD binary_compressed is the internal format standard.** `io/cloud_reader.py` normalizes `.xyz` and `.pcd` at the entry point. Rationale: PCL zero-copy interop, VIEWPOINT field preservation, 4 to 8 times faster I/O versus ASCII XYZ, and runtime type safety via the PCD header.

**DXF prior is optional (Could-have), default-disabled.** Rationale: DXF availability is scanner-platform-dependent (Polycam provides it, Matterport and NavVis typically do not). Hard-wiring DXF as a Must-have would couple the pipeline to a specific acquisition tool. `configs/dxf_prior.yaml` defaults to `enabled: false` with graceful degradation.

**PolyFit BILP is Should-have, not Must-have.** Rationale: BILP scalability risk on plane sets larger than approximately 100 faces. The alpha-shape plus extrusion fallback path is built into the Must-have core, and PolyFit activates only when its binary is available and completes within the configurable timeout.

**WSL2 Ubuntu 22.04 is the canonical runtime.** Rationale: CUDA passthrough for PTv3 inference, apt and conda-forge bindings for PCL, CGAL, PolyFit, and usd-core, and drastically lower build friction compared to native Windows. Open3D visualization runs on the Windows host to preserve native viewer UX.

**Trunk-based Git with short-lived feature branches.** Rationale: one-person-driven project, average PR lifetime measured in days, and natural alignment with Claude Code and Cursor agent-authored stage PRs. GitFlow overhead is not justified at this team size.

**ScanNet200 checkpoint is primary for Spike A; ScanNet20 is fallback.** Rationale: ScanNet200 includes ceiling as a formal class plus office objects (monitor, keyboard, whiteboard, printer) critical for 나현's operational efficiency. Z-height post-processing for ceiling fails on non-planar ceilings (exposed ducts, pipes) common in MEDISC 연구실. ScanNet20 activates only if ScanNet200 checkpoint is unavailable or accuracy is significantly lower. This decision directly informs Tier 1 `class_taxonomy.yaml` design.

**Coordinate system transform for Apple RoomPlan scans: (X, Y, Z)_ARKit → (X, -Z, Y)_ScanNet.** Rationale: ARKit uses right-handed Y-up; ScanNet/PTv3 training data uses Z-up. Validation via seed RANSAC on bottom-Z 5% points with axis-alignment check `|dot(n, ẑ)| ≥ 0.95` and sign normalization. This transform is applied in spike scripts and will propagate to `io/cloud_reader.py` in Week 2.

**RGB normalization for Pointcept PTv3: simple /255.0 (0→1).** Confirmed from Pointcept `transform.py` `NormalizeColor` class. No mean/std standardization applied.

**Spike A/B parallel execution strategy.** Spike A Step 1 (WSL2 setup) and Step 3 (checkpoint download 1.13GB) involve non-trivial wait time during which Spike B (USD smoke test) can run in parallel, compressing Week 1 total duration by approximately 1 day.

---

## ❓ Open Questions

**PTv3 generalization quality on MEDISC 연구실** — unknown until Spike A completes. The cost of the fallback path (5 to 10 manually labeled scans) is bounded but non-trivial and would add approximately one week to the MVP timeline.

**BitLocker or LUKS encryption requirement** — the MEDISC security policy does not yet explicitly require `data/interim/` to reside on an encrypted volume for non-hospital data. Defaulting to encrypted is conservative but adds setup friction. Decision deferred until Week 2.

**Run manifest encryption** — whether run manifests themselves must be encrypted at rest, or whether artifact-level encryption is sufficient. Resolution: ask Gong Hyun-jung 교수 during the Week 4 checkpoint meeting.

**Test fixture size budget** — canonical test scans for `tests/fixtures/` must be small enough for Git storage but large enough to exercise real pipeline behavior. Target: single-room scans under 50MB after binary_compressed PCD encoding at 5cm voxel.

---

## 📊 Metrics Snapshot

No metrics collected yet. Week 1 spike outcomes will populate the baseline.

---

## 🗓️ Session Log

**2026-04-09 — Session 1 (Template Instantiation)**
AGENTS.md, MEMORY.md, REVIEW-CHECKLIST.md, and the full `agent_docs/` folder initialized from the PRD and Tech Design. Tool-specific configuration files (`CLAUDE.md`, `.cursor/rules/cloud2bim.mdc`) generated. Next session should begin Spike B (USD smoke test) since it has the shortest expected duration and immediately validates a Tier 2 dependency.

**2026-04-09 — Session 2 (Spike A Kickoff)**
Spike A plan v3.2 finalized after 4 rounds of review. Key pre-decisions locked: ScanNet200 primary, ARKit→ScanNet coord transform `(X,-Z,Y)`, RGB `/255.0`, in_channels = feature-only (not coord). Pilot scan blocker resolved (3 Apple RoomPlan XYZ files acquired). Coarse taxonomy: 4-bin (wall-like, floor-like, ceiling-like, clutter-object; opening excluded). Go/no-go criteria: 3-axis matrix (structural, object, downstream RANSAC). Spike B parallel execution during Step 1/3 wait time recommended. Next: WSL2 environment setup → checkpoint download → config feature spec verification → script implementation.

---

**Last Updated:** 2026-04-09
**Update Protocol:** Append new entries to the session log at session end. Move resolved blockers to "Recent Decisions." Update "Active Phase & Goal" only on explicit Amiee-approved phase transition.
