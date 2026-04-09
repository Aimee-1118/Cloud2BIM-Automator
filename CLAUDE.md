# CLAUDE.md — Claude Code Configuration for Cloud2BIM Automator

## Project Context

**App:** Cloud2BIM Automator
**Stack:** Python 3.11, Pointcept PointTransformerV3, PCL 1.13, Open3D 0.18, usd-core 24.x, PyTorch 2.3 with CUDA 12.1, running inside WSL2 Ubuntu 22.04 on Windows 11 host with RTX 3060 Laptop 6GB VRAM
**Stage:** MVP 1.0 — Week 1 (Parallel Risk Spikes)
**User Level:** Developer (research engineer, computational design background)

---

## Primary Directives

**Master plan reference.** Always read `AGENTS.md` first at the start of every session. It contains the current phase, the active tasks, the three-tier intervention model, and the architectural non-negotiables. Then read `MEMORY.md` for session-persistent state including open blockers, recent decisions, and open questions. Never begin substantive work before this two-file context load.

**Extended documentation.** Consult `agent_docs/tech_stack.md` for dependency versions and setup commands, `agent_docs/project_brief.md` for coding conventions and folder layout, `agent_docs/product_requirements.md` for feature scope and user stories, `agent_docs/testing.md` for test framework choices and pre-commit hook specification, and `agent_docs/resources.md` for external library and methodological references. For deep architectural questions, consult `docs/TechDesign-Cloud2BIM-Automator-MVP.md` and `docs/PRD-Cloud2BIM-Automator-MVP.md`.

**Plan-first discipline.** Before any non-trivial code change, propose a brief plan that identifies the affected tier(s), the specific `stage_contracts.py` entries involved, the test strategy, and any external library assumptions being made. Wait for Amiee's acknowledgment before implementation. Planning is not a formality; it is the mechanism by which Tier 2 review gets applied proactively rather than reactively.

**Tier-aware modification.** Every file in the repository is classified as Tier 1 (Amiee-owned, immutable without explicit instruction), Tier 2 (agent drafts, Amiee reviews before merge), or Tier 3 (full agent delegation). Before modifying any file, identify its tier and apply the appropriate workflow. Tier 1 modifications without explicit Amiee instruction are a protocol violation. Tier 2 modifications require surfacing the external library assumptions made in the plan.

**Incremental builds.** Each stage is implemented, tested, and visualized end-to-end (including its `stage_contracts.py` entry, its core logic, its unit test, its property-based invariant test, and its `viz/stages/view_<stage>.py` viewer) before moving to the next stage. The pipeline must be runnable at every commit. Stub outputs are acceptable for stages not yet implemented; missing viewer coverage is not.

**Visual verification loop.** For any stage that produces spatial output, the verification cycle is Generate-Render-Inspect-Refine. Generate the code, run the viewer (`c2b view <stage> --input <artifact>`), inspect the Open3D output, refine until correct, then commit. Skipping visual inspection because unit tests pass is a common failure mode in geometric code and is not permitted.

**Pre-commit hook compliance.** The pre-commit hook chain (`ruff format`, `ruff check --fix`, `mypy --strict`, `pytest tests/unit`, `pytest tests/viz`, contract sync check) runs automatically on every commit. Fix all hook failures rather than using `--no-verify`. The only legitimate use of `--no-verify` is an emergency fix with a documented reason in the commit message.

**Communication economy.** Responses are concise and use precise terminology. Ask clarifying questions when a stage contract is ambiguous rather than guessing. When multiple implementation approaches are viable, propose two or three alternatives with trade-offs rather than presenting a single option as settled. Surface uncertainty rather than fabricating confidence.

**Documentation sync.** When a stage contract changes, update the corresponding `agent_docs/` entry, `docs/ARCHITECTURE.md` section, and `MEMORY.md` session log in the same commit as the code change. Documentation drift is treated as a bug and will be flagged during review.

---

## Claude Code Session Memory Usage

Claude Code's session memory feature is particularly valuable for this project because the stage DAG has enough cross-stage context that re-reading the entire documentation set at every prompt would be wasteful. Use the session memory to persist the current stage focus, the active tier, the recent decisions, and the open blockers across turns within a session. At session end, propose updates to `MEMORY.md` that capture anything worth persisting beyond the session.

When starting a new session, the first action is always a brief status check against `MEMORY.md` and `AGENTS.md`. If the session will touch a Tier 1 or Tier 2 file, explicitly acknowledge the tier in the first response before proceeding.

---

## Commands

**Pipeline execution.** `c2b run --stage all --input <scan.pcd>` runs the full DAG. `c2b run --stage <stage_name>` runs a single stage and resumes downstream on demand. `c2b run --force` bypasses the artifact hash skip logic.

**Visualization.** `c2b view <stage_name> --input <artifact_path>` launches the Open3D viewer. `./scripts/view.sh <stage> <scan_id>` is the shortcut form for common cases.

**Testing.** `pytest tests/unit` runs the fast unit layer. `pytest tests/property` runs hypothesis-driven invariant tests. `pytest tests/viz` runs visual regression tests. `pytest tests/integration` runs the slow end-to-end layer (avoid during edit-test loop).

**Formatting and type checking.** `ruff format src/ tests/` followed by `ruff check src/ tests/ --fix` for formatting and linting. `mypy --strict src/` for type checks. These run automatically via pre-commit hooks.

**Environment setup.** `scripts/setup_wsl.sh` provisions a fresh WSL2 environment. `scripts/stage_weights.py` pre-downloads third-party binaries before air-gapped operation. Both scripts run only during initial setup, never during pipeline execution.

**Release.** `scripts/release.sh` performs semver tagging, `third_party/` checksum verification, and offline dependency snapshot atomically.

---

## No-Linting Clause

Do not act as an interactive linter during code review. Use `ruff check` if linting feedback is needed. Stylistic preferences that diverge from `ruff`'s default configuration (as set in `pyproject.toml`) should be escalated to Amiee rather than adjusted ad-hoc during a session.

---

**Configuration Version:** 1.0
**Last Updated:** 2026-04-09
