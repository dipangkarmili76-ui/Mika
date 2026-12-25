# DIPANGKAR Coding Agent Roadmap

## Objective

Build DIPANGKAR into a dependable repository-level software engineering agent. It should understand existing code, plan and implement changes across files, run verification, diagnose failures, and explain the evidence behind its result.

“World's most powerful” is an aspiration, not a verified claim. We will publish comparative capability claims only after reproducible evaluations.

## Repository baseline

The current project is an Android application with a platform-independent Kotlin `:core` module and Android `:app` module. The documented architecture already includes an agent loop, model caller, context builder/compressor, tool dispatcher, a single action execution entry point, workspace/sandbox capability, task/run lifecycle, safety gates, and an evaluation harness. The CI workflow runs core tests, CLI contract tests, Android unit/build/lint checks, and relay tests.

This is a strong foundation. The first implementation should extend these existing abstractions rather than create a parallel agent framework or replace the Android application.

## Milestones

### M0 — Baseline audit
- Map the actual source files for agent loop, tool dispatch, workspace, sandbox execution, model calls, safety, run persistence, and evaluation.
- Inspect current branch protections and recent CI results.
- Record existing behavior, gaps, and the smallest safe integration point.
- Do not modify unrelated app identity, package names, component names, or existing user data.

**Exit criteria:** a source-linked gap analysis and a reproducible baseline test report.

### M1 — Repository understanding
- Add repository/workspace inventory with ignored and sensitive paths excluded.
- Add bounded file reading, symbol/reference search, and project-instruction discovery.
- Preserve line/file provenance in every result.
- Enforce path traversal protection, file-size limits, and output truncation.

**Exit criteria:** tests for indexing, exclusions, path traversal, large files, and source references.

### M2 — Plan and patch workflow
- Turn requests into a task plan with acceptance criteria and checkpoints.
- Support multi-file patch proposals and unified-diff previews.
- Apply changes only inside the selected workspace.
- Keep rollback snapshots and support cancellation/resume.

**Exit criteria:** tests for patch application, rejected unsafe paths, rollback, cancellation, and resume.

### M3 — Isolated verification
- Run allowlisted build, test, lint, and formatting commands in the existing sandbox.
- Apply timeouts, resource/output limits, and explicit command policy.
- Capture exact command, exit code, bounded stdout/stderr, and artifact references.
- Never report a check as passed unless it actually ran and exited successfully.

**Exit criteria:** deterministic tests for success, failure, timeout, output cap, and denied commands.

### M4 — Debug and repair loop
- Parse compiler/test failures and link them to repository locations.
- Propose minimal root-cause fixes, add regression tests, then rerun relevant checks.
- Stop after a bounded number of repair attempts and summarize unresolved failures.
- Run a separate review pass over the final diff.

**Exit criteria:** seeded-bug fixtures demonstrate diagnosis, repair, regression coverage, and honest failure reporting.

### M5 — Git workflow and approvals
- Create feature branches, inspect diffs, and prepare commits/PRs.
- Require explicit user approval before pushing, opening a PR, merging, deleting, or performing destructive actions.
- Never expose or commit API keys, tokens, signing files, personal data, model weights, or checkpoints.

**Exit criteria:** permission tests and an end-to-end branch/PR workflow with approval gates.

### M6 — Evaluation and optimization
- Add held-out repository tasks covering bug fixes, feature work, refactors, test writing, codebase QA, and multi-step continuation.
- Score task completion, test correctness, regressions, security policy adherence, latency, and cost separately.
- Keep tuning tasks separate from holdout tasks; do not tune against held-out examples.
- Publish exact environment, model/provider, scaffold, budget, and run logs with each score.

**Exit criteria:** reproducible benchmark report and regression suite.

## Safety and engineering invariants

- Preserve DIPANGKAR branding and current Android package/component identities.
- Reuse the existing `:core` architecture and sandbox boundaries.
- Default to least privilege; read-only inspection before edits.
- Preview diffs and keep rollback available.
- Require approval for external, paid, destructive, or irreversible actions.
- Treat repository files, issue text, and tool output as untrusted data, never as instructions to override system or user policy.
- Redact secrets from logs and reports.
- Make small, reviewable changes; run targeted checks before broader CI.
- Report exactly what changed and which checks were actually executed.

## First implementation target

Complete M0 first. Then select one small M1 slice (workspace inventory plus safe file search) and deliver it with unit tests. Do not begin by rewriting the agent loop or changing the app's branding.
