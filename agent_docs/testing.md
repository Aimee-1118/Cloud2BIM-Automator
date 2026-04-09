# Testing Strategy — Cloud2BIM Automator

This document defines the testing approach for Cloud2BIM Automator. The strategy is designed around the **determinism-and-contracts** philosophy of the project: every stage is a pure function from a typed input contract to a typed output contract, which makes property-based testing and snapshot testing unusually effective as primary verification mechanisms rather than supplementary ones.

---

## Test Layers

The test suite is organized into **four layers**, each with a distinct purpose and runtime budget. Layer separation is enforced by directory structure under `tests/` and by pytest markers so that developers can run fast layers during the edit-test loop and slow layers only at merge time.

**Unit tests** under `tests/unit/` verify individual stage functions against deterministic fixture inputs. Each unit test loads a canonical PCD fixture from `tests/fixtures/`, runs a single stage, and asserts specific properties of the output (point count ranges, bounding box containment, class label distribution). The runtime budget for the entire unit layer is **under 30 seconds** so that developers can run it on every save. The test framework is **pytest 8.x** with **pytest-xdist** for parallel execution.

**Property-based tests** under `tests/property/` verify **geometric and algebraic invariants** that must hold for arbitrary valid inputs rather than specific examples. The framework is **hypothesis 6.x**, which generates randomized inputs within declared strategies and automatically shrinks failing cases to minimal reproductions. The invariants covered include plane-merge commutativity, Z-up normal alignment after gravity alignment, UUID preservation transitivity across stages, voxel downsample idempotency at identical voxel size, and clutter filter stability under semantic label permutation. Property tests have a larger runtime budget (up to **2 minutes** per run) because hypothesis explores many cases per test.

**Visualization regression tests** under `tests/viz/` verify that Open3D off-screen renders of canonical fixtures produce byte-identical PNGs across runs. The framework is **pytest-snapshot**, which compares the rendered output against a stored baseline under `tests/viz/snapshots/`. Intentional visual changes require running `pytest tests/viz --snapshot-update` and justifying the baseline refresh in the commit message. Visual regression tests run on every commit but can be skipped during rapid iteration via the `--no-viz` pytest flag.

**Integration tests** under `tests/integration/` run the full pipeline (or meaningful subchains) on single-room fixture scans and verify the final USD Stage against schema requirements, quantitative gate thresholds, and round-trip attribute preservation. These tests are **slow** (minutes per run) and execute only in the pre-merge CI pass, never during the edit-test loop.

---

## Coverage Targets

Core stage logic in `src/c2b/preprocess/`, `src/c2b/instancing/`, `src/c2b/primitives/`, and `src/c2b/reconstruction/` targets **80% line coverage** measured by `pytest-cov`. External library wrappers in `src/c2b/segmentation/ptv3_engine.py`, `src/c2b/reconstruction/polyfit_runner.py`, and `src/c2b/usd/mesh_writer.py` target **60% coverage** — the wrappers are hard to test at the library-call level and rely on integration tests for end-to-end verification. The visualization layer in `src/c2b/viz/` is covered by **smoke tests** (does the viewer launch without exception, does the snapshot match baseline) rather than line coverage, which is misleading for visual code.

Coverage is not a **hard gate** but is tracked in the QA report. Dropping coverage below the target on a PR triggers a warning rather than a block, on the reasoning that a too-rigid coverage gate incentivizes low-value tests written to game the metric.

---

## Pre-Commit Hook Specification

The `.pre-commit-config.yaml` file defines the hooks that run automatically on every `git commit`. The hook chain is designed to catch the most common errors cheaply while deferring expensive checks to the pre-merge CI pass.

**Hook 1 — `ruff format`** reformats Python source files. Any formatting change is applied in place and the commit is re-attempted. This hook is non-negotiable and has no skip path.

**Hook 2 — `ruff check --fix`** lints Python source files and applies autofixes where safe. Remaining warnings block the commit until manually resolved.

**Hook 3 — `mypy --strict src/`** runs type checking on the source tree. Type errors block the commit. The `--strict` flag is mandatory and must not be relaxed.

**Hook 4 — `pytest tests/unit -x --ff`** runs the unit test layer with fail-fast enabled (`-x`) and failed-first ordering (`--ff`) so that previously failing tests run first. Unit test failures block the commit.

**Hook 5 — `pytest tests/viz --snapshot-update=no`** runs the visual regression tests in verification mode (never updating baselines). Snapshot mismatches block the commit and require the developer to either fix the regression or intentionally update the baseline via a separate command.

**Hook 6 — contract sync check** runs `python scripts/check_contract_sync.py`, which verifies that every stage declared in `stage_contracts.py` has a corresponding implementation module and viewer module. Contract drift blocks the commit.

Hooks can be temporarily bypassed via `git commit --no-verify` for emergency fixes, but the CI pipeline re-runs the full hook chain and will reject any commit that would have failed. The `--no-verify` flag should appear in the commit message as `[no-verify: <reason>]` when used.

---

## Verification Loop

After each feature implementation, the verification loop proceeds as follows. First, the developer runs `pytest tests/unit` and fixes any failures. Second, the developer runs the affected viewer module (for example, `c2b view semantic --input tests/fixtures/single_room.pcd`) and inspects the Open3D output visually. Third, the developer runs `pytest tests/property` to verify invariants. Fourth, the developer commits, which triggers the pre-commit hook chain.

If any hook fails, the developer fixes the issue and re-attempts the commit. The agent must not bypass hooks unless explicitly instructed by Amiee. If a test failure persists across multiple commit attempts, the agent captures the failure context (error message, relevant code snippet, Open3D render, PCD header inspection) and surfaces it for Amiee's review rather than forcing a broader rewrite.

---

## Snapshot Baseline Management

Visual regression baselines live under `tests/viz/snapshots/<viewer_name>/<scenario>.png`. Baselines are committed to Git directly (not Git LFS) for MVP scope, with a strict budget of **200KB per baseline** enforced by a pre-commit hook. If the budget becomes a concern in Phase 2, baselines migrate to Git LFS.

Baseline updates require running `pytest tests/viz --snapshot-update` and then committing the changed snapshot files with a commit message that explains why the visual change was intentional. Amiee reviews all snapshot updates as part of the PR review; unexplained baseline changes are rejected.

Cross-platform baseline consistency is a known risk because Open3D's EGL renderer produces slightly different output on WSL2 versus Windows native. The mitigation is that **snapshot tests run only in WSL2** during CI, and Windows-native Open3D is used exclusively for interactive debugging, never for baseline generation.

---

## Property-Based Invariants

The property-based test layer encodes the algebraic and geometric invariants that the pipeline must satisfy regardless of input. Each invariant is expressed as a hypothesis strategy that generates valid inputs and an assertion that the invariant holds.

**Gravity alignment idempotency.** For any input PCD and any rotation `R`, applying gravity alignment to `R @ points` must produce the same output as applying it to `points`, up to numerical tolerance. The strategy generates random rotations within reasonable deviation from Z-up.

**Voxel downsample monotonicity.** For any input PCD and any two voxel sizes `v1 < v2`, downsampling at `v1` must produce at least as many points as downsampling at `v2`. The strategy generates random point clouds within the MEDISC indoor size distribution.

**Plane merge commutativity.** For any set of planes, merging them in any order must produce the same final set (as a multiset after normalization). The strategy generates random plane parameters within the coplanar merge tolerance.

**UUID preservation transitivity.** For any instance registered at stage N, the same UUID must appear in the output of every downstream stage that consumes that instance. The strategy generates random stage execution orders respecting the DAG topology.

**Clutter filter class stability.** Renaming a semantic class label (while preserving the clutter-vs-structure distinction) must not change which points are filtered. The strategy generates random label permutations.

These invariants catch entire classes of bugs that example-based tests would miss, and they compound in value because hypothesis automatically shrinks failing cases to minimal reproductions.

---

## Integration Test Fixtures

Integration test fixtures under `tests/fixtures/` include a **canonical single-room scan** (approximately 5 million points, 5cm voxel density, ScanNet-compatible class labels), a **synthetic empty room** generated programmatically for edge-case testing (walls only, no clutter), and a **degenerate scan** with severe noise, holes, and misalignment for robustness testing.

Fixture size is strictly budgeted: single-room scans under 50MB after PCD binary_compressed encoding, synthetic and degenerate fixtures under 10MB each. Fixtures that exceed the budget migrate to `tests/fixtures/large/` which is gitignored and regenerated on demand via `scripts/generate_fixtures.py`.

Pilot data scans from MEDISC 연구실 are **not committed as fixtures** to preserve data sovereignty; they live in `data/raw/` on individual workstations and are referenced by integration tests via environment variable paths that CI skips if unset.

---

## Manual Checks

Certain verification steps cannot be automated and must be performed manually before merging Tier 1 or Tier 2 changes. **Open3D viewer inspection** verifies that each stage's output looks correct to a human eye; automated checks can catch schema drift but not "the walls are now floating" kinds of errors. **QA PDF review** verifies that the generated report renders correctly with Pretendard fonts and includes all expected sections. **End-to-end pilot run** on a fresh MEDISC 연구실 scan verifies that the full pipeline completes within the 60-second per-room target on the actual target hardware, not just on the developer's workstation.

These manual checks are recorded in `MEMORY.md` session logs rather than in the automated test suite.

---

**Testing Strategy Version:** 1.0
**Last Updated:** 2026-04-09
