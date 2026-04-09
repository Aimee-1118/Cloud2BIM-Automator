# REVIEW-CHECKLIST.md — Cloud2BIM Automator

This checklist is applied manually before every PR merge. Agents proposing a PR must run through the checklist in their commit description and flag any item that does not apply with a one-line justification. Amiee uses this checklist as the final gate before merging Tier 1 and Tier 2 changes.

---

## 🔐 Tier Classification Check

Has the changed file's tier been identified and acknowledged in the PR description? Tier 1 changes require explicit Amiee instruction referenced by session transcript or issue number. Tier 2 changes require a summary of external library assumptions made. Tier 3 changes require only a passing test suite.

Has the `.github/CODEOWNERS` file been updated if a new Tier 1 or Tier 2 file was added to the codebase?

---

## 📐 Stage Contract Conformance

Does every new or modified stage output validate against its `stage_contracts.py` Pydantic model? Contract drift without a corresponding model update is a blocking failure.

If a contract was intentionally modified, does the PR include the corresponding updates to all downstream stages that consume the changed contract, along with the viewer modules in `src/c2b/viz/stages/` and the documentation in `agent_docs/` and `docs/ARCHITECTURE.md`?

---

## 🔁 Idempotency and Determinism

Does the changed stage produce byte-identical output on a second run with identical input, after normalizing timestamps? Non-determinism introduced by unseeded RNG, hash map iteration order, or parallel reduction must be fixed before merge.

Are all RNG seeds explicit and recorded in the run manifest? RANSAC, clustering, and any stochastic primitive extraction must read seeds from `configs/pipeline.yaml` or the stage-specific config.

---

## 🧪 Test Coverage

Does every new stage have a corresponding unit test in `tests/unit/`? Does every new stage have a corresponding property-based invariant test in `tests/property/` if the stage produces geometric output?

Does every new viewer module have a snapshot test in `tests/viz/` with a baseline PNG? Does `pytest-snapshot` pass without update flags?

Does `tests/test_viz_coverage.py` still pass after the change? A new stage without a viewer is a blocking failure.

Does `tests/test_idempotency.py` still pass for the affected stages?

---

## 🧮 Type Strictness and Linting

Does `mypy --strict src/` pass with zero errors on the changed files? Gradual typing is not permitted.

Does `ruff format src/ tests/` produce no diff? Does `ruff check src/ tests/` pass with zero warnings, or with documented exceptions committed to `pyproject.toml`?

---

## 🎨 Visualization Parity

If the change affects a stage that has a viewer, has the viewer been updated in the same PR to reflect the new output schema? Viewer drift from stage output is a blocking failure.

If the change affects color assignment, has `src/c2b/viz/core/palette.py` been updated to preserve deterministic class-to-color and UUID-to-color mapping? Non-deterministic color changes invalidate all existing snapshot baselines and require an explicit acknowledgment in the PR description.

---

## 🔒 Offline and Security Invariants

Does the changed code introduce any outbound network call? Any import of `requests`, `httpx`, `urllib`, `socket`, or equivalent in the runtime path is a blocking failure. The only permitted network access is in `scripts/stage_weights.py`, which runs during initial setup and never during pipeline execution.

Does the changed code read any credentials, environment variables, or external API keys? Credentials must never appear in the codebase.

If the change touches `data/interim/` write paths, does it preserve the encrypted volume assumption? Writing outside the configured `data_root` is a blocking failure.

---

## 📝 Documentation Sync

Does the PR update `agent_docs/` entries for any contract or stack change? Documentation drift is treated as a bug.

Does the PR update `MEMORY.md` with a session log entry describing the change and any new open questions or blockers?

Does the PR update `docs/ARCHITECTURE.md` if the stage DAG topology or data flow changed?

---

## 🚀 Performance Budget Check

For changes affecting the PTv3 inference path, does the change preserve the **6GB VRAM hard ceiling**, the **voxel size ≥ 0.05m** constraint, the **tile point count 40k–80k** range, and the **FP16 batch size 1** configuration? Any deviation is an automatic Tier 1 escalation.

For changes affecting a stage on the critical E2E path, has the single-room (≤10m×10m) end-to-end budget of **60 seconds** been verified via the `scripts/benchmark.py` harness?

---

## 🤝 Inter-Pipeline Interface Integrity

If the change touches the clutter PCD output path, does it preserve the semantic class field in the PCD header as required by 승재's object tracking module interface?

If the change touches the USD Stage Prim schema, has 서이 confirmed the change in writing? Unilateral schema changes are a blocking failure for Tier 1.

---

## 📋 Final Merge Sign-Off

Has Amiee confirmed the merge for any Tier 1 or Tier 2 change? Agent self-approval is never sufficient for these tiers.

Is the commit message written in the imperative mood, under 72 characters for the subject line, and referencing the affected stage and tier (for example, `segmentation: add PTv3 sliding window wrapper [Tier 2]`)?

---

**Checklist Version:** 1.0
**Last Updated:** 2026-04-09
