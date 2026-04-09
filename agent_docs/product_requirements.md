# Product Requirements — Cloud2BIM Automator MVP

This document is the **distilled agent-facing view** of the full PRD at `docs/PRD-Cloud2BIM-Automator-MVP.md`. It contains the feature list, user stories, and success metrics that agents reference during implementation. When the full PRD and this distilled view disagree, the full PRD wins and this file must be updated.

---

## Product Identity

**Product:** Cloud2BIM Automator
**One-line:** An offline CLI pipeline that converts raw indoor architectural point cloud scans into BIM-ready USD Stage outputs with full semantic and instance attribution.
**Owner:** Amiee (MEDISC)
**Stakeholders:** Prof. Gong Hyun-jung (PI), 나현 (공간 모델링 운영 효율화), 승재 (객체 트래킹), 서이 (통합·관리 시스템)
**Pilot Target:** MEDISC 연구실 single-building scan

The product eliminates the manual reconstruction bottleneck in MEDISC's spatial modeling workflow by automating the full path from raw scan ingestion to a USD-serialized geometry model queryable in XR deployment contexts. The MVP scope is a **single-building pilot validation** executed within an **air-gapped runtime environment** with no external network dependency at inference time.

---

## Primary User Story

**"As a MEDISC digital twin engineer, I want to run a single CLI command against a raw `.pcd` or `.xyz` scan file and receive a semantically attributed USD Stage, so that I can bypass manual reconstruction and proceed directly to spatial analysis."**

**Acceptance criteria:** `c2b run --stage all --input scan.pcd` completes without manual intervention on a room-scale scan no larger than 10m by 10m; the USD output contains per-Prim `c2b:instance_uuid`, `c2b:semantic_class`, and `c2b:aabb` attributes with 100% coverage; a QA report PDF is auto-generated at pipeline completion with all quantitative gate results.

---

## Supporting User Stories

**Stage re-execution for 나현.** "As 나현, I want to re-run only the mesh reconstruction stage after adjusting `polyfit.yaml`, so that I don't re-execute expensive PTv3 inference." The acceptance criterion is that `c2b run --stage reconstruction` reads from `data/primitives/` without touching `data/semantic/`, with idempotency verified by hash check on interim artifacts.

**Clutter handoff for 승재.** "As 승재, I want the clutter point set to be written to `data/semantic/clutter/` as a PCD file with semantic class labels preserved, so that I can load it directly as object tracking candidates." The acceptance criterion is that `clutter_filter.py` writes separated clutter to `data/semantic/clutter/*.pcd` with the class label attribute present in the PCD header FIELDS section.

**USD schema consumption for 서이.** "As 서이, I want the USD Stage Prim hierarchy to follow a declared schema, so that my integration layer can parse it without runtime field discovery." The acceptance criterion is that `configs/usd_schema.yaml` declares all `c2b:` namespace attributes and their types, and the schema version is embedded as stage-level metadata in the USD file.

**Idempotent re-entry for Amiee.** "As Amiee, I want each stage to serialize its output to `data/interim/` before the next stage reads it, so that a failed run can be resumed from the last successful checkpoint." The acceptance criterion is that the orchestrator skips completed stages if the output artifact hash exists and the `--force` flag is not set.

---

## Must-Have Features (P0)

**Stage 1 — Preprocessing.** `cloud_reader.py` accepts `.xyz` and `.pcd` and normalizes all inputs to PCD binary_compressed as the sole format conversion boundary. `tiler.py` partitions large scans into fixed-memory tiles. `voxel_downsampler.py` applies isotropic VoxelGrid downsampling with default 5cm voxel size via PCL. `gravity_aligner.py` performs Z-up alignment using PCA principal axis plus RANSAC floor plane detection, and when the PCD VIEWPOINT field is present, scanner pose quaternion is used directly. `sor_denoiser.py` applies Statistical Outlier Removal.

**Stage 2 — Semantic Segmentation.** `ptv3_engine.py` wraps Pointcept PointTransformerV3 with sliding window inference, constrained to tile point count 40k–80k, voxel size at least 0.05m, batch size 1, and FP16 mixed precision — mandatory for RTX 3060 Laptop 6GB VRAM compliance. `logits_merger.py` resolves tile-boundary label discontinuities via soft-voting. `class_mapper.py` projects Pointcept vocabulary onto BIM semantic classes per `class_taxonomy.yaml`. `clutter_filter.py` masks out `human / chair / bed / equipment` class points and writes them to `data/semantic/clutter/` as attributed PCD retained for the 승재 interface.

**Stage 3 — Instance Separation.** `euclidean_clusterer.py` and `region_grower.py` decompose each semantic class into spatially discrete object instances via PCL `EuclideanClusterExtraction` and normal-based region growing. `instance_registry.py` assigns a persistent UUID, semantic class label, and axis-aligned bounding box to each instance, and this UUID is the primary join key for all downstream artifacts.

**Stage 4 — Geometric Primitive Extraction.** `ransac_plane.py` applies iterative PCL `SACSegmentation` to extract planar primitives per instance. `plane_merger.py` merges coplanar planes within normal and distance thresholds. `boundary_extractor.py` computes alpha-shape boundaries for each planar primitive. `opening_detector.py` detects door and window candidates from point-density voids in wall face planes.

**Stage 5 — Mesh Reconstruction (Fallback Path).** `mesh_validator.py` enforces 2-manifold integrity, self-intersection ratio at most 1%, and normal consistency before USD handoff. The **MVP fallback path** is boundary extraction plus planar closed-region sweeping (alpha-shape boundary plus normal-direction thickness extrusion), which must complete successfully independent of PolyFit availability. Meshes failing the quality gate are flagged in the QA report but do not halt the pipeline.

**Stage 6 — USD Serialization.** `mesh_writer.py` serializes reconstructed meshes to USD Stage using `pxr.UsdGeom.Mesh`. Each Prim carries `c2b:instance_uuid`, `c2b:semantic_class`, `c2b:confidence`, and `c2b:aabb` as custom attributes under the `c2b:` namespace. USD Stage-level metadata includes pipeline version, processing timestamp, input file hash, and `usd_schema_version`. OBJ serialization is available as a secondary output path via `--format obj`.

**Stage 7 — QA and Reporting.** `topology_checker.py` validates the wall-to-slab connectivity graph (zero isolated components required). `geometry_checker.py` computes wall thickness statistics and verticality deviation. `report_renderer.py` produces a QA PDF using Pretendard and ReportLab, containing per-stage statistics, quantitative gate pass/fail results, and visualization thumbnails.

**CLI and Orchestration.** `c2b run --stage [all | stage_name] --input [path] [--force]` is the primary entry point. `orchestrator.py` executes the DAG with artifact-hash-based skip logic enabling idempotent re-entry. `stage_contracts.py` is the single source of truth for all inter-stage I/O schemas as typed Pydantic models; this file is Amiee-owned and agents must not modify it without explicit instruction. Network calls are blocked at the orchestrator level during pipeline execution.

---

## Should-Have Features (P1, Post-MVP)

`polyfit_runner.py` provides PolyFit BILP-based mesh reconstruction for planar-dominant objects and replaces the fallback path when the PolyFit binary is available and completes within the configurable timeout. `hypothesis_builder.py` together with `primitive_graph.py` provides graph-based candidate face generation to reduce the BILP search space by an order of magnitude for large plane sets exceeding 100 planes. `relation_inferencer.py` labels parallel, orthogonal, and coplanar edges on the primitive graph.

---

## Could-Have Features (P2)

IFC4 output via IfcOpenShell, derived from the USD Stage through a post-conversion path that keeps the MVP core thin. `gnn_refiner.py` provides GNN-based residual correction of PTv3 node-level semantic labels using structural graph context. `dxf_registrar.py` together with `dxf_prior_field.py` and `prior_energy.py` provides DXF floor plan fusion as an optional weak prior, with `configs/dxf_prior.yaml` defaulting to `enabled: false` and activating only when DXF is present, injecting a distance-transform confidence field as an additive energy term in the PolyFit objective. Absent DXF causes graceful degradation with no QA report flags.

---

## Won't-Have Features (This Release)

Real-time streaming reconstruction. Poisson surface reconstruction fallback for curved-surface-dominant objects. Multi-building or multi-floor batch orchestration. Cloud or network-accessible inference endpoints.

---

## Non-Functional Requirements

**Performance.** Single room-scale unit at most 10m by 10m targets end-to-end pipeline duration of 60 seconds, decomposed into PTv3 FP16 tile inference 15–25 seconds, primitive extraction 10–15 seconds, mesh reconstruction 10–20 seconds, and USD serialization under 5 seconds. Building-scale scans run in background batch mode with no E2E time constraint applied. `run_offline.sh` includes GPU temperature monitoring with configurable cooldown threshold (default pause above 83°C).

**Runtime Environment.** WSL2 Ubuntu 22.04 is the primary execution environment. All PCL, CGAL, PolyFit, and `usd-core` dependencies run inside WSL2. The Windows host is reserved for data I/O and Open3D visualization. CUDA passthrough via WSL2 enables PTv3 inference. VRAM budget is a 6GB hard ceiling. The PTv3 checkpoint and all third-party binaries must be pre-staged to `third_party/` via `scripts/stage_weights.py` before the workstation enters air-gapped mode.

**Security and Data Governance.** `data/interim/` resides on a BitLocker or LUKS encrypted volume because room numbers and equipment layout constitute indirect identifiers even though point cloud data is not directly PII. No intermediate artifact is transmitted over a network at any point during pipeline execution. Each pipeline run writes a run manifest (input hash, stage hashes, config snapshot) to `data/qa/run_manifest_{timestamp}.json` as an audit trail.

**Reproducibility.** All stage outputs are deterministic given identical input and config. Randomness in RANSAC and clustering uses seeded RNG with seeds recorded in the run manifest. `data/graphs/` stores primitive graphs in GraphML or Arrow format for independent replay.

---

## Success Metrics

### Quantitative Gates (CI-Automated Pass/Fail)

**Geometric accuracy.** Wall volumetric IoU at least 0.75. Hausdorff distance 95th percentile at most 50mm. Slab normal deviation RMS at most 2°. Thickness estimation error at most 20mm.

**Semantic accuracy.** Clutter removal recall at least 0.90. Clutter removal precision at least 0.85.

**Topology.** 2-manifold mesh ratio at least 0.95. Self-intersecting face ratio at most 1%. Wall-to-slab isolated components exactly zero.

**USD integrity.** Instance UUID preservation 100%. Semantic class attribute coverage 100%.

### Qualitative Acceptance (Pilot Review Meeting)

Gong Hyun-jung 교수 검수 통과. 나현's manual correction time reduced by at least 50% versus baseline workflow — the primary operational value criterion. 승재 confirming `data/semantic/clutter/` is usable as tracking candidate input without additional preprocessing. 서이 confirming the USD Prim schema is parseable by the integration layer without runtime field discovery.

---

## Sprint Plan

**Week 1** executes parallel spikes (PTv3 sanity check, PolyFit fallback feasibility, USD smoke test) and establishes the WSL2 build environment, exiting when all three spikes are resolved with go/no-go decisions.

**Weeks 2–3** implement preprocessing, semantic segmentation, and clutter separation, exiting when a single room scan renders with semantic labels in Open3D — the first end-to-end visualization milestone.

**Weeks 4–5** implement instance separation, primitive extraction via RANSAC, and fallback mesh reconstruction, exiting with the first mesh artifact produced per instance.

**Week 6** implements USD Stage serialization with UUID and semantic attribute preservation, exiting at the "single room as USD" functional milestone.

**Week 7** builds the QA stage (topology and geometry checkers, quantitative gate automation, QA PDF rendering), exiting with automated CI-level pass/fail against the Q7 thresholds.

**Week 8** runs the pilot data end-to-end, conducts Gong Hyun-jung 교수 검수, and performs integration review with 나현, 승재, and 서이, exiting with MVP accepted or scoped for immediate patch.

**Post-MVP Backlog (Week 9+):** PolyFit BILP path, primitive graph construction, GNN refiner, IFC4 output, DXF prior fusion, multi-floor batch orchestration.

---

## Definition of Done

All P0 stages implemented and passing unit tests. `c2b run --stage all` completes on pilot building scan without manual intervention. All quantitative QA gates automated and passing on pilot data. QA PDF generated and reviewed by Gong Hyun-jung 교수. 나현 workflow reduction criterion validated. 승재 clutter PCD interface confirmed usable. 서이 USD schema agreement documented in `usd_schema.yaml`. Run manifest written and reproducibility verified by identical output on second run. AGENTS.md updated with final tier assignment for all implemented files.

---

**Requirements Version:** 1.0
**Last Updated:** 2026-04-09
**Source:** `docs/PRD-Cloud2BIM-Automator-MVP.md`
