# Product Requirements Document: Cloud2BIM Automator MVP

**Product:** Cloud2BIM Automator  
**Version:** MVP 1.0  
**Document Status:** Draft  
**Owner:** Amiee (MEDISC)  
**Stakeholders:** Gong Hyun-jung (PI), 나현, 승재, 서이  
**Last Updated:** 2026-04-09  

---

## Executive Summary

Cloud2BIM Automator is an **offline CLI pipeline** that converts raw indoor architectural point cloud data into **BIM-ready USD Stage outputs** with full semantic and instance attribution. It eliminates the manual reconstruction bottleneck in MEDISC's spatial modeling workflow by automating the full path from raw scan ingestion to a USD-serialized geometry model queryable in XR deployment contexts. The MVP scope is a single-building pilot validation on MEDISC infrastructure, executed within an air-gapped runtime environment with no external network dependency at inference time.

---

## Problem Statement

Existing scan-to-BIM workflows require significant manual intervention at every stage — coordinate alignment, semantic labeling, mesh reconstruction, and IFC/USD authoring — creating a throughput ceiling that scales with headcount rather than compute. For MEDISC's digital twin program, this means that each new scan acquisition translates into days of labor before a spatially queryable model is available for downstream tasks (객체 트래킹, 통합 관리, XR 배포). Cloud2BIM Automator closes this gap by making the reconstruction path **fully automated, reproducible, and offline-safe**.

### Why Existing Solutions Fall Short

| Solution | Gap |
|---|---|
| CloudCompare + manual segmentation | No semantic inference; operator-dependent quality |
| Commercial scan-to-BIM (Matterport Digital Twin) | Cloud-dependent; no MEDISC data sovereignty |
| Cloud2BIM (reference) | Dependency-coupled; not designed for offline CLI reuse |
| Raw PolyFit | No semantic front-end; no USD output |

---

## Target Audience

### Primary Persona: MEDISC Digital Twin Team (나현, 승재, 서이)

**Role:** Research engineers executing spatial model pipelines on MEDISC-internal workstations.  
**Technical Level:** Proficient with CLI tools, Python environments, and point cloud viewers; not expected to modify core algorithm code.  
**Jobs to Be Done:** (1) Convert a delivered scan file into a USD model with minimal intervention. (2) Verify geometric quality against defined thresholds before downstream handoff. (3) Integrate USD output into respective subsystems (공간 모델링, 객체 트래킹 입력, 통합 관리).

### Interface Boundaries Between Team Members

- **나현** is the primary consumer of the USD Stage output for spatial modeling operations. The pipeline's success criterion of ≥50% reduction in manual correction time is defined relative to her current workflow.
- **승재**'s object tracking module consumes `data/semantic/clutter/` — the separated clutter point set — as a tracking-candidate input. This inter-pipeline interface must be declared in `stage_contracts.py` from the outset.
- **서이**'s integration and management system consumes the USD Stage as its upstream source. The **USD Prim hierarchy schema** (`c2b:` namespace attributes) must be agreed with 서이 before Sprint 1 begins.

### Architecture Authority

**Amiee** retains sole authority over stage interface contracts (`stage_contracts.py` type definitions), `configs/*.yaml` default values, USD Prim schema, and PCD channel composition. These are immutable constraints delivered to Claude Code/Cursor agents, not subjects for agent-level discretion.

---

## User Stories

### Epic: Automated Indoor Reconstruction

**Primary Story:**  
"As a MEDISC digital twin engineer, I want to run a single CLI command against a raw `.pcd` or `.xyz` scan file and receive a semantically attributed USD Stage, so that I can bypass manual reconstruction and proceed directly to spatial analysis."

**Acceptance Criteria:**
- [ ] `c2b run --stage all --input scan.pcd` completes without manual intervention on a ≤10m×10m room-scale scan
- [ ] USD output contains per-Prim `c2b:instance_uuid`, `c2b:semantic_class`, and `c2b:aabb` attributes with 100% coverage
- [ ] QA report PDF is auto-generated at pipeline completion with all quantitative gate results

**Supporting Stories:**

1. "As 나현, I want to re-run only the mesh reconstruction stage after adjusting `polyfit.yaml`, so that I don't re-execute expensive PTv3 inference."  
   AC: `c2b run --stage reconstruction` reads from `data/primitives/` without touching `data/semantic/`; idempotency verified by hash check on interim artifacts.

2. "As 승재, I want the clutter point set to be written to `data/semantic/clutter/` as a PCD file with semantic class labels preserved, so that I can load it directly as object tracking candidates."  
   AC: `clutter_filter.py` writes separated clutter to `data/semantic/clutter/*.pcd`; class label attribute present in PCD header FIELDS.

3. "As 서이, I want the USD Stage Prim hierarchy to follow a declared schema, so that my integration layer can parse it without runtime field discovery."  
   AC: `ifc_profile.yaml` (repurposed as `usd_schema.yaml`) declares all `c2b:` namespace attributes and their types; schema version is embedded as stage-level metadata in the USD file.

4. "As Amiee, I want each stage to serialize its output to `data/interim/` before the next stage reads it, so that a failed run can be resumed from the last successful checkpoint."  
   AC: Orchestrator skips completed stages if output artifact hash exists and `--force` flag is not set.

---

## Functional Requirements (MoSCoW)

### Must-Have — MVP Core (P0)

#### Stage 1: Preprocessing
- **`cloud_reader.py`** accepts `.xyz` and `.pcd` at the pipeline entry point and normalizes all inputs to **PCD binary_compressed** before any downstream stage reads the data. This is the sole format conversion boundary (anti-corruption layer); all subsequent stages are PCD-only.
- **`tiler.py`** partitions large scans into fixed-memory tiles; tile size is configurable via `pipeline.yaml`.
- **`voxel_downsampler.py`** applies isotropic VoxelGrid downsampling (default 5cm voxel size, configurable down to 2cm) via PCL binding.
- **`gravity_aligner.py`** performs Z-up alignment using PCA principal axis + RANSAC floor plane detection. When PCD VIEWPOINT field is present, scanner pose quaternion is used directly, bypassing PCA heuristics.
- **`sor_denoiser.py`** applies Statistical Outlier Removal before segmentation.

#### Stage 2: Semantic Segmentation
- **`ptv3_engine.py`** wraps Pointcept PointTransformerV3 with sliding window inference. `configs/ptv3_inference.yaml` fixes tile point count at 40k–80k, voxel size ≥ 0.05m, batch size 1, FP16 mixed precision — mandatory constraints for RTX 3060 Laptop 6GB VRAM compliance.
- **`logits_merger.py`** resolves tile-boundary label discontinuities via softmax averaging (soft-voting).
- **`class_mapper.py`** projects Pointcept vocabulary onto BIM semantic classes per `class_taxonomy.yaml`.
- **`clutter_filter.py`** mask-outs `human / chair / bed / equipment` class points and writes them to `data/semantic/clutter/` as attributed PCD (retained for 승재 interface, not discarded).

#### Stage 3: Instance Separation
- **`euclidean_clusterer.py`** and **`region_grower.py`** decompose each semantic class into spatially discrete object instances via PCL `EuclideanClusterExtraction` and normal-based region growing respectively.
- **`instance_registry.py`** assigns a persistent UUID, semantic class label, and AABB to each instance. This UUID is the primary join key for all downstream artifacts.

#### Stage 4: Geometric Primitive Extraction
- **`ransac_plane.py`** applies iterative PCL `SACSegmentation` to extract planar primitives per instance.
- **`plane_merger.py`** merges coplanar planes within normal/distance thresholds.
- **`boundary_extractor.py`** computes alpha-shape boundaries for each planar primitive.
- **`opening_detector.py`** detects door/window candidates from point-density voids in wall face planes.

#### Stage 5: Mesh Reconstruction (Fallback Path, Must-Have)
- **`mesh_validator.py`** enforces 2-manifold integrity, self-intersection ratio ≤ 1%, and normal consistency before USD handoff.
- **MVP fallback path:** boundary extraction + planar closed-region sweeping (alpha-shape boundary + normal-direction thickness extrusion). This path must complete successfully independent of PolyFit availability.
- **`mesh_validator.py`** gates mesh quality against Q7 thresholds; meshes failing the gate are flagged in the QA report but do not halt the pipeline.

#### Stage 6: USD Serialization
- **`mesh_writer.py`** serializes reconstructed meshes to USD Stage using `pxr.UsdGeom`.
- Each Prim carries `c2b:instance_uuid` (string), `c2b:semantic_class` (token), `c2b:confidence` (float), and `c2b:aabb` (VtArray) as custom attributes under the `c2b:` namespace.
- USD Stage-level metadata includes pipeline version, processing timestamp, input file hash, and `usd_schema_version`.
- OBJ serialization is available as a secondary output path via `--format obj` flag.

#### Stage 7: QA & Reporting
- **`topology_checker.py`** validates wall–slab connectivity graph (zero isolated components required).
- **`geometry_checker.py`** computes wall thickness statistics and verticality deviation.
- **`report_renderer.py`** produces a QA PDF (Pretendard + ReportLab, matching MEDISC reporting standard) containing per-stage statistics, quantitative gate pass/fail results, and visualization thumbnails.

#### CLI & Orchestration
- `c2b run --stage [all | stage_name] --input [path] [--force]` is the primary entrypoint.
- **`orchestrator.py`** executes the DAG with artifact hash-based skip logic (idempotent re-entry).
- **`stage_contracts.py`** is the single source of truth for all inter-stage I/O schemas (typed Pydantic models). This file is Amiee-owned; agents do not modify it without explicit instruction.
- Network calls are blocked at the orchestrator level during pipeline execution.

---

### Should-Have (P1, Post-MVP)

- **`polyfit_runner.py`**: PolyFit BILP-based mesh reconstruction for planar-dominant objects (walls, slabs). Replaces fallback path when PolyFit binary is available and completes within configurable timeout.
- **`hypothesis_builder.py`** + **`primitive_graph.py`**: Graph-based candidate face generation (neighbors-only hypothesis) to reduce BILP search space by an order of magnitude for large plane sets (>100 planes).
- **`relation_inferencer.py`**: Parallel/orthogonal/coplanar edge labeling on the primitive graph.

### Could-Have (P2)

- **IFC4 output** via IfcOpenShell, derived from USD Stage via post-conversion path (keeps MVP core thin).
- **`gnn_refiner.py`**: GNN-based residual correction of PTv3 node-level semantic labels using structural graph context.
- **`dxf_registrar.py`** + **`dxf_prior_field.py`** + **`prior_energy.py`**: DXF floor plan as optional weak prior. `configs/dxf_prior.yaml` defaults to `enabled: false`; activates only when DXF is present, injecting a distance-transform confidence field as an additive energy term in the PolyFit objective. Absent DXF causes graceful degradation with no QA report flags.

### Won't-Have (This Release)

- Real-time streaming reconstruction
- Poisson surface reconstruction fallback for curved-surface-dominant objects
- Multi-building or multi-floor batch orchestration (deferred to post-pilot)
- Cloud or network-accessible inference endpoints

---

## Non-Functional Requirements

### Performance
- **Single room-scale unit (≤10m×10m):** End-to-end pipeline ≤ 60 seconds target. Decomposition: PTv3 FP16 tile inference 15–25s, primitive extraction 10–15s, mesh reconstruction 10–20s, USD serialization ≤5s.
- **Building-scale scans:** Background batch mode via `scripts/run_offline.sh`; no E2E time constraint applied.
- `run_offline.sh` includes GPU temperature monitoring with configurable cooldown threshold (default: pause if >83°C) to mitigate RTX 3060 Laptop thermal throttling.

### Runtime Environment
- **Execution environment:** WSL2 Ubuntu 22.04 (primary). All PCL, CGAL, PolyFit, and USD Python API (`usd-core` via conda-forge) dependencies run in WSL2.
- **Windows host role:** Data I/O and Open3D visualization only. WSL2 exposes `data/` directory to Windows host via mount.
- **GPU:** CUDA passthrough via WSL2 for PTv3 inference. VRAM budget: 6GB hard ceiling.
- **PTv3 checkpoint and all third-party binaries** must be pre-staged to `third_party/` via `scripts/stage_weights.py` before the workstation enters the air-gapped environment.

### Security & Data Governance
- `data/interim/` must reside on a BitLocker (Windows) or LUKS (WSL2 volume) encrypted volume. Rationale: while point cloud data is not directly PII, room numbers and medical equipment layout constitute indirect identifiers.
- No intermediate artifact is transmitted over a network at any point during pipeline execution.
- Audit trail: each pipeline run writes a run manifest (input hash, stage hashes, config snapshot) to `data/qa/run_manifest_{timestamp}.json`.

### Reproducibility
- All stage outputs are deterministic given identical input and config. Randomness in RANSAC and clustering uses seeded RNG; seeds are recorded in run manifest.
- `data/graphs/` stores primitive graphs in GraphML or Arrow format for independent replay.

---

## Success Metrics

### Quantitative Gates (CI-automated pass/fail)

| Axis | Metric | Threshold |
|---|---|---|
| Geometric accuracy | Wall volumetric IoU | ≥ 0.75 |
| Geometric accuracy | Hausdorff distance p95 | ≤ 50mm |
| Geometric accuracy | Slab normal deviation RMS | ≤ 2° |
| Geometric accuracy | Thickness estimation error | ≤ 20mm |
| Semantic accuracy | Clutter recall | ≥ 0.90 |
| Semantic accuracy | Clutter precision | ≥ 0.85 |
| Topology | 2-manifold mesh ratio | ≥ 0.95 |
| Topology | Self-intersecting face ratio | ≤ 1% |
| Topology | Wall–slab isolated components | 0 |
| USD integrity | Instance UUID preservation | 100% |
| USD integrity | Semantic class attribute coverage | 100% |

### Qualitative Acceptance (Pilot Review Meeting)
- Gong Hyun-jung 교수 검수 통과
- 나현: manual correction time ≥50% reduction vs. baseline workflow (primary operational value criterion)
- 승재: `data/semantic/clutter/` usable as tracking candidate input without additional preprocessing
- 서이: USD Prim schema parseable by integration layer without runtime field discovery

---

## Risk Assessment & Mitigation

| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| PTv3 generalization failure on non-ScanNet/S3DIS indoor environments | Medium | Critical | **Week 1 spike:** `scripts/ptv3_sanity_check.py` — single room inference + Open3D visual QC. Branch to fine-tuning path (5–10 manually labeled scans) if insufficient. |
| PolyFit BILP timeout/OOM on large plane sets | Medium | High | Must-have fallback path (alpha-shape + extrusion) activated on PolyFit timeout. BILP is Should-have, not a blocker. |
| `usd-core` build incompatibility in WSL2 | Low | High | **Week 1 spike:** `scripts/usd_smoke_test.py` — 10-instance toy USD Stage create/deserialize round-trip. Validates build, API, and attribute preservation in <1 day. |
| RTX 3060 thermal throttling during long inference | Medium | Medium | GPU temp monitoring in `run_offline.sh`; FP16 + small tile size reduces sustained load. |
| DXF floor plan unavailability for target building | N/A | None | DXF prior is `enabled: false` by default; pipeline degrades gracefully with no flags. |

---

## Sprint Plan (8-Week MVP)

| Week | Focus | Milestone |
|---|---|---|
| 1 | Parallel spikes: PTv3 sanity check · PolyFit fallback feasibility · USD smoke test · WSL2 build environment | All three spikes resolved; go/no-go decision on algorithm paths |
| 2–3 | Preprocessing · semantic segmentation · clutter separation · first E2E visualization | Single room scan rendered with semantic labels in Open3D |
| 4–5 | Instance separation · primitive extraction (RANSAC) · fallback mesh reconstruction | First mesh artifact produced per instance |
| 6 | USD Stage serialization · UUID + semantic attribute preservation | "Single room as USD" functional milestone |
| 7 | QA stage: topology/geometry checkers · quantitative gate automation · QA PDF rendering | Automated CI-level pass/fail against Q7 thresholds |
| 8 | Pilot data end-to-end run · Gong Hyun-jung 교수 검수 · 나현·승재·서이 integration review | MVP accepted or scoped for immediate patch |

**Post-MVP Backlog (Week 9+):** PolyFit BILP path, primitive graph construction, GNN refiner, IFC4 output, DXF prior fusion, multi-floor batch orchestration.

---

## Agent Collaboration Model (AGENTS.md Reference)

Amiee's intervention is structured across three tiers to maximize agent autonomy while preserving architectural integrity.

**Tier 1 — Amiee-owned (immutable constraints delivered to agents):** `stage_contracts.py` type definitions, `configs/*.yaml` defaults, USD Prim schema (`usd_schema.yaml`), PCD channel composition, inter-pipeline interface declarations (clutter PCD schema for 승재, USD schema for 서이).

**Tier 2 — Agent drafts, Amiee reviews before merge:** `ptv3_engine.py`, `polyfit_runner.py`, `mesh_writer.py` (USD serialization), `orchestrator.py`. These files sit at external library boundaries where incorrect API assumptions accumulate silently.

**Tier 3 — Full agent delegation (Amiee confirms merge commit only):** `io/artifact_store.py`, `viz/core/palette.py`, `tests/fixtures/`, all boilerplate utility modules.

Agents must trigger a PR review request on any Tier 1 or Tier 2 file modification. This policy is enforced via `.github/CODEOWNERS` or equivalent AGENTS.md directive.

---

## Open Questions & Assumptions

- **Assumption:** PTv3 ScanNet v2 / S3DIS pretrained checkpoint generalizes adequately to MEDISC pilot building scan; verified by Week 1 spike.
- **Assumption:** Pilot building scan is deliverable as `.pcd` or `.xyz` within Week 1.
- **Open question:** USD Prim schema version agreement with 서이 — must be resolved before Sprint 2 begins.
- **Open question:** Does MEDISC security policy require run manifests themselves to be encrypted, or is artifact-level encryption sufficient?
- **Assumption:** `data/interim/` disk space budget is unconstrained for single-building pilot (estimated <20GB for binary_compressed PCD intermediates at 5cm voxel).

---

## Definition of Done — MVP

- [ ] All P0 stages implemented and passing unit tests
- [ ] `c2b run --stage all` completes on pilot building scan without manual intervention
- [ ] All quantitative QA gates automated and passing on pilot data
- [ ] QA PDF generated and reviewed by Gong Hyun-jung 교수
- [ ] 나현 workflow reduction criterion validated
- [ ] 승재 clutter PCD interface confirmed usable
- [ ] 서이 USD schema agreement documented in `usd_schema.yaml`
- [ ] Run manifest written and reproducibility verified (identical output on second run)
- [ ] AGENTS.md updated with final tier assignment for all implemented files

---

*PRD Version: 1.0*  
*Status: Ready for Technical Design Document (TDD)*  
*Next: Generate TDD — stage-level interface contracts, data schemas, dependency resolution*
