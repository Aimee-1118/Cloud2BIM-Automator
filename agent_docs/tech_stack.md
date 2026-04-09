# Tech Stack & Tools — Cloud2BIM Automator

This document enumerates every runtime dependency, build tool, and developer environment component required to work on the Cloud2BIM Automator pipeline. It is the **authoritative reference** for version constraints and setup commands. Agents encountering an unfamiliar import should consult this file before guessing.

---

## Runtime Environment

**Host OS:** Windows 11 (native) with **WSL2 Ubuntu 22.04 LTS** as the canonical execution environment. All pipeline code runs inside WSL2; the Windows host is reserved for data ingestion and the Open3D visualization layer.

**GPU:** NVIDIA RTX 3060 Laptop, 6GB VRAM, driver 565.90, CUDA 12.7. The 6GB ceiling is a **hard architectural constraint** that propagates into `configs/ptv3_inference.yaml` as immutable defaults.

**Python:** **3.11** exclusively. Earlier versions lack the typing features used in `stage_contracts.py`; 3.12 is untested against `pclpy` and `usd-core` bindings and is not permitted without a migration spike.

---

## Core Dependencies

**Pointcept** (pinned to the commit containing the PointTransformerV3 reference implementation) provides the semantic segmentation engine. The **ScanNet v2 pretrained checkpoint** is pre-staged to `third_party/pointcept/checkpoints/` by `scripts/stage_weights.py` before the workstation enters air-gapped mode. The runtime wrapper lives in `src/c2b/segmentation/ptv3_engine.py` and must be treated as a Tier 2 file due to its direct coupling with Pointcept internals.

**PyTorch 2.3** with CUDA 12.1 wheels. Mixed-precision inference via `torch.amp.autocast(dtype=torch.float16)` is mandatory for RTX 3060 Laptop compatibility. The `torch.multiprocessing` module is used for tile-level parallelism where GIL contention would otherwise dominate.

**PCL 1.13** is the low-level geometry engine, accessed through **`pclpy`** (primary) with a fallback to **`python-pcl`** if `pclpy` wheels are unavailable on the target Python version. PCL provides `VoxelGrid` downsampling, `StatisticalOutlierRemoval`, `SACSegmentation` for RANSAC plane extraction, `EuclideanClusterExtraction`, and region-growing primitives. PCL is installed via **conda-forge**, not pip, because the conda-forge binaries bundle the correct Eigen and FLANN versions without source compilation.

**CGAL 5.6** is the transitive dependency for PolyFit and for some advanced primitive extraction operations. Installed via conda-forge alongside PCL.

**PolyFit** is used for planar-dominant mesh reconstruction and is invoked via a Python subprocess wrapper in `src/c2b/reconstruction/polyfit_runner.py`. PolyFit is **Should-have** in MVP scope; the Must-have mesh reconstruction path is the alpha-shape plus extrusion fallback in `src/c2b/reconstruction/fallback_mesher.py`, which depends only on PCL and CGAL.

**Open3D 0.18** powers the visualization layer. Open3D is installed in two environments: the WSL2 environment for off-screen EGL rendering during snapshot tests, and the Windows host environment for the interactive viewer. Both environments read the same PCD files via the mounted `data/` directory.

**usd-core 24.x** provides the `pxr.Usd`, `pxr.UsdGeom`, and `pxr.Sdf` modules for USD Stage authoring and serialization. Installed via conda-forge. The mesh writer in `src/c2b/usd/mesh_writer.py` uses `pxr.UsdGeom.Mesh` for geometry and `pxr.Usd.Prim.CreateAttribute` for `c2b:` namespace custom attributes.

**IfcOpenShell 0.7** is installed but remains unused in MVP scope. It exists as an interface stub for the Could-have IFC4 output path and must not be invoked from any Must-have stage.

**ezdxf 1.3** provides DXF reading for the Could-have weak prior fusion path. Like IfcOpenShell, it exists but must not be imported from any Must-have stage module.

---

## Supporting Libraries

**Pydantic v2** is the single source of truth for stage contract type definitions in `src/c2b/pipeline/stage_contracts.py`. All inter-stage I/O schemas are expressed as Pydantic models with strict validation enabled.

**NumPy 1.26** and **SciPy 1.13** for array manipulation and numerical primitives. **trimesh 4.x** for lightweight mesh operations in the fallback path and in test fixtures. **pyarrow 15.x** for Parquet serialization of instance registries and primitive graph artifacts. **networkx 3.x** for primitive graph construction in the Should-have path (Week 9+).

**ReportLab 4.x** with **Pretendard** font assets (pre-staged in `third_party/fonts/`) for QA PDF rendering via `src/c2b/qa/report_renderer.py`. This stack matches the existing MEDISC reporting standard used in prior Amiee projects.

**hypothesis 6.x** for property-based tests. **pytest 8.x** and **pytest-snapshot** for the test framework. **pytest-xdist** for parallel test execution on multi-core test runs.

**click 8.x** for the `c2b` CLI entry point in `src/c2b/pipeline/cli.py`. **rich 13.x** for structured console output and progress bars during long-running stages.

---

## Developer Tooling

**uv** (Rust-based Python package manager) is the primary dependency resolver for the Python-only layer defined in `pyproject.toml`. uv's speed advantage over pip is significant enough to matter during the tight edit-test loop of the 8-week MVP sprint.

**mamba** (conda-forge installer) manages the native dependency layer defined in `environment.yml`. The hybrid uv-plus-mamba arrangement exists because PCL, CGAL, PolyFit, and usd-core have strong native binary dependencies that pip resolution cannot handle reliably on WSL2.

**ruff 0.6** is the single linter and formatter, replacing the traditional black-plus-isort-plus-flake8 combination. Configured in `pyproject.toml` with project-specific rules for line length (100), docstring style (Google), and import sorting.

**mypy 1.11** with `--strict` enabled. No gradual typing; every function signature in `src/c2b/` is fully annotated.

**pre-commit 3.x** runs `ruff format`, `ruff check --fix`, `mypy --strict`, `pytest tests/unit`, and `pytest tests/viz` on every commit. Hook definitions live in `.pre-commit-config.yaml`.

**Git** with **trunk-based branching**. Feature branches named `stage/<n>`, `fix/<issue>`, or `chore/<task>` live no longer than three days before merging to `main`.

---

## Setup Commands

The canonical first-time setup on a fresh Windows 11 workstation proceeds as follows. Commands marked `[WSL2]` run inside the WSL2 Ubuntu 22.04 shell; commands marked `[Windows]` run in PowerShell on the host.

```bash
# [Windows] Install WSL2 Ubuntu 22.04
wsl --install -d Ubuntu-22.04

# [WSL2] Install miniforge (conda-forge bootstrap)
curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
bash Miniforge3-$(uname)-$(uname -m).sh -b -p ~/miniforge3
source ~/miniforge3/etc/profile.d/conda.sh

# [WSL2] Create the native dependency environment
mamba env create -f environment.yml
mamba activate c2b

# [WSL2] Install uv inside the conda environment
pip install uv

# [WSL2] Install Python-only dependencies via uv
uv pip install -e ".[dev]"

# [WSL2] Stage third-party weights and binaries (requires network)
python scripts/stage_weights.py

# [WSL2] Install pre-commit hooks
pre-commit install

# [WSL2] Verify installation with the full test suite
pytest tests/unit tests/property
```

The `scripts/setup_wsl.sh` script automates this sequence and is the preferred path for agents setting up a fresh environment. After `stage_weights.py` completes, the workstation can enter air-gapped mode permanently; no subsequent network access is required for pipeline execution.

---

## Example Stage Wrapper Pattern

Every stage module follows the same structural pattern: a Pydantic contract for input and output schemas, a stateless function for the core transformation, and a CLI-compatible entry point registered via the orchestrator. The example below is a simplified shape that all stages in `src/c2b/` must follow.

```python
from pathlib import Path
from pydantic import BaseModel, Field
from c2b.pipeline.stage_contracts import StageOutput, StageInput

class VoxelDownsampleInput(StageInput):
    source_pcd: Path
    voxel_size_m: float = Field(ge=0.01, le=0.2, default=0.05)

class VoxelDownsampleOutput(StageOutput):
    downsampled_pcd: Path
    point_count_before: int
    point_count_after: int

def run(inp: VoxelDownsampleInput) -> VoxelDownsampleOutput:
    """Voxel-grid downsample a PCD file via PCL binding.

    Idempotent: identical input produces byte-identical output after
    timestamp normalization. Deterministic seed not required (no RNG).
    """
    cloud = load_pcd(inp.source_pcd)
    filtered = apply_voxel_grid(cloud, inp.voxel_size_m)
    out_path = write_pcd_binary_compressed(filtered, derive_output_path(inp))
    return VoxelDownsampleOutput(
        downsampled_pcd=out_path,
        point_count_before=len(cloud),
        point_count_after=len(filtered),
    )
```

---

## Error Handling Pattern

Errors in the pipeline are categorized into three classes: **recoverable** (stage can retry with adjusted parameters), **escalating** (stage must record the error in the QA report but allow the pipeline to continue), and **fatal** (stage aborts the pipeline and writes a diagnostic bundle to `data/qa/failures/`). Every stage must classify its errors explicitly rather than letting exceptions bubble uncaught.

```python
from c2b.pipeline.errors import RecoverableError, EscalatingError, FatalError

def run(inp: PlaneExtractionInput) -> PlaneExtractionOutput:
    try:
        planes = sac_segment(load_pcd(inp.source_pcd), inp.ransac_params)
    except InsufficientInliersError as e:
        # Recoverable: retry with relaxed threshold
        raise RecoverableError(
            stage="primitives.ransac_plane",
            reason="inlier_count_below_threshold",
            retry_hint={"distance_threshold": inp.ransac_params.distance_threshold * 1.5},
        ) from e
    if len(planes) == 0:
        # Escalating: no planes found, but downstream stages can skip this instance
        raise EscalatingError(
            stage="primitives.ransac_plane",
            reason="no_planes_extracted",
            instance_id=inp.instance_id,
        )
    return PlaneExtractionOutput(planes=planes, ...)
```

---

## Naming Conventions

**Module names** are lowercase, underscore-separated, and describe the operation (`voxel_downsampler.py`, `clutter_filter.py`, `mesh_validator.py`). **Class names** are PascalCase and suffixed with their role (`VoxelDownsampleInput`, `PTv3Engine`, `PrimitiveGraphBuilder`). **Function names** are lowercase with underscores and start with a verb (`run`, `load_pcd`, `apply_voxel_grid`, `derive_output_path`).

**Stage contract types** are always `<StageName>Input` and `<StageName>Output`, and they must inherit from `StageInput` and `StageOutput` respectively. **Configuration keys** in YAML files use lowercase with underscores, never camelCase. **USD custom attributes** use the `c2b:` namespace prefix with lowercase underscore-separated local names (`c2b:instance_uuid`, not `c2b:instanceUuid`).

**Test module names** mirror the source module name with a `test_` prefix (`test_voxel_downsampler.py`). **Test function names** follow the pattern `test_<behavior>_<condition>` (`test_downsample_preserves_point_density`, `test_downsample_raises_on_empty_cloud`). **Snapshot test baselines** live in `tests/viz/snapshots/<viewer_name>/<scenario>.png` and are committed to Git (Git LFS if binary size becomes a concern in Phase 2).

---

**Stack Version:** 1.0
**Last Updated:** 2026-04-09
