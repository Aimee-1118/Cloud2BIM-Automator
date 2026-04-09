# Essential Resources — Cloud2BIM Automator

This document curates external references that agents may need to consult during implementation. The resources are organized by layer: upstream libraries the project directly depends on, methodological references for algorithms the project implements, and meta-references on agent-driven development workflows.

---

## Upstream Library Documentation

**Pointcept** lives at the GitHub repository `Pointcept/Pointcept`, which is the canonical source for PointTransformerV3 implementation details, pretrained checkpoints, and configuration examples. Agents implementing `src/c2b/segmentation/ptv3_engine.py` should consult the `configs/semseg-pt-v3m1-0-base.py` reference configuration to understand the expected input format and the sliding window inference pattern. The **PointTransformerV3 paper** (Wu et al., CVPR 2024) provides the theoretical context for the xCPE positional encoding and the sparse attention mechanism that enables the FP16 budget on 6GB VRAM.

**Point Cloud Library (PCL)** documentation at `pointclouds.org/documentation` is the primary reference for `VoxelGrid`, `StatisticalOutlierRemoval`, `SACSegmentation`, `EuclideanClusterExtraction`, and region-growing modules. Agents should consult the tutorials rather than only the API reference; the tutorials capture parameter-tuning intuition that the API reference omits. The `pclpy` Python binding documentation is sparse, so agents may need to cross-reference the C++ API when Python-specific documentation is missing.

**PolyFit** at `GitHub LiangliangNan/PolyFit` provides the BILP-based planar reconstruction algorithm and the **PolyFit paper** (Nan and Wonka, ICCV 2017) explains the energy formulation, the hypothesis generation procedure, and the BILP constraint structure. The Should-have `polyfit_runner.py` wrapper must preserve the energy term weights documented in the paper rather than inventing new defaults.

**usd-core** at `openusd.org/release/api` is the official API reference for the `pxr.Usd`, `pxr.UsdGeom`, and `pxr.Sdf` modules. The **USD Tutorials** at `openusd.org/release/tut_usd_tutorials` are the fastest path to understanding Prim hierarchy, custom attributes under namespaces, and Stage-level metadata. Agents implementing `src/c2b/usd/mesh_writer.py` should prefer the tutorial-level idioms over direct API calls where possible.

**Open3D 0.18** documentation at `open3d.org/docs/release` covers the `Visualizer` class, the off-screen `OffscreenRenderer`, and the geometry types. The visualization viewer codebase in `src/c2b/viz/core/viewer.py` wraps Open3D's `Visualizer` with project-specific key bindings and palette logic; agents extending the visualization layer should read the existing wrapper before touching Open3D directly.

**IfcOpenShell 0.7** at `ifcopenshell.org/docs` is the reference for IFC4 schema authoring. IfcOpenShell is not used in MVP scope but is documented here for Phase 2 reference when the Could-have IFC output path is implemented.

---

## Reference Implementations and Related Work

**Cloud2BIM** at `GitHub VaclavNezerka/Cloud2BIM` is the direct methodological reference for the scan-to-BIM pipeline structure, although the implementation is not imported as a dependency. Agents should consult this repository when a design question has a precedent in the literature but is not covered by the project's own documentation.

**ScanNet v2** at `scan-net.org` provides the benchmark dataset used for Pointcept PTv3 pretraining. The ScanNet class taxonomy is the reference for the `class_taxonomy.yaml` mapping that projects Pointcept vocabulary onto BIM semantic classes.

**S3DIS** at the Stanford 3D Indoor Scene Dataset page is the secondary pretraining dataset and is particularly relevant because S3DIS's office-and-lab distribution matches the MEDISC 연구실 pilot environment. Agents verifying PTv3 generalization during the Week 1 spike should review the S3DIS class list to calibrate expectations.

**The PolyFit reference repository** includes example inputs and expected outputs that are useful for validating the BILP solver wrapper during Phase 2 implementation of the Should-have path.

---

## Methodological References

**"PolyFit: Polygonal Surface Reconstruction from Point Clouds"** (Nan and Wonka, ICCV 2017) is the canonical reference for the BILP formulation. Agents implementing the Should-have `polyfit_runner.py` wrapper must preserve the energy term weights documented in the paper.

**"Point Transformer V3: Simpler, Faster, Stronger"** (Wu et al., CVPR 2024) explains the architectural choices of PTv3 that make it viable for 6GB VRAM inference. Relevant sections include the serialization-based sparse attention and the xCPE positional encoding.

**"Statistical Outlier Removal" in the PCL documentation** explains the mean-distance-plus-std-deviation threshold mechanism used in `sor_denoiser.py`.

**"Alpha Shapes: Determining 3D Shape from Points"** is the classical reference for the alpha-shape boundary extraction used in `boundary_extractor.py`; the CGAL documentation covers the modern implementation.

---

## Agent Workflow References

**OneRedOak/claude-code-workflows** on GitHub provides reference patterns for Claude Code session management, tier-based review workflows, and agent-to-agent handoff. Agents new to Claude Code should consult this repository before reinventing workflow patterns.

**PatrickJS/awesome-cursorrules** on GitHub curates Cursor rule templates. The templates in that repository serve as starting points for the project's `.cursor/rules/cloud2bim.mdc` file, although the final file is hand-tuned for this project's three-tier intervention model.

**modelcontextprotocol/servers** on GitHub is the canonical source for MCP server implementations. MCP is not currently used in Cloud2BIM Automator MVP scope but may be valuable in Phase 2 for integrating the pipeline with the digital twin team's existing tools.

**matebenyovszky/healing-agent** provides self-healing Python patterns that inspire the error classification system (`RecoverableError`, `EscalatingError`, `FatalError`) used throughout the project's stage wrappers.

**Anthropic's prompting documentation** at `docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview` covers the prompt patterns that underlie the `AGENTS.md` directive structure. Agents debugging prompt-level issues should consult this documentation rather than guessing.

---

## Internal Documentation Cross-References

Within the project itself, agents should treat the following files as **required reading** for their respective concerns. `docs/PRD-Cloud2BIM-Automator-MVP.md` is the full product requirements document and is the ultimate source of truth when this distilled view disagrees with the PRD. `docs/TechDesign-Cloud2BIM-Automator-MVP.md` is the full technical design document covering architecture decisions, trade-off rationale, and the three-tier intervention model. `AGENTS.md` at the project root is the canonical instruction file for all AI agents and captures the current phase and active tasks. `MEMORY.md` is the session-persistent state file capturing open blockers, recent decisions, and open questions.

When an agent encounters a contradiction between these documents, the resolution order is **PRD > Tech Design > AGENTS.md > MEMORY.md > agent_docs/**, reflecting the relative stability of each document. If a contradiction is found, the agent must surface it to Amiee rather than silently picking one side.

---

**Resources Version:** 1.0
**Last Updated:** 2026-04-09
