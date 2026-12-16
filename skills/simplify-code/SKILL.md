---
name: simplify-code
description: Simplify code changes while preserving observable behavior. Use for cleanup, refactoring, reducing complexity or duplication, and read-only reviews of simplification opportunities.
---

# Simplify Code

Favor fewer concepts, clearer ownership, and lower cognitive load. Leave code unchanged when simplification offers no meaningful benefit.

## Choose the role

- **Read-only reviewer** — When asked only to review, follow the user or parent workflow's scope and completion rules. Apply the criteria below, return findings and proposed edits, then stop. Never edit, stage, or delegate.
- **Main agent** — Own edits and verification. Review small changes directly. For nontrivial changes, delegate read-only reviews when available and useful for coverage or speed. Otherwise cover all lenses yourself. Match reviewer count and assignments to scope and risk. One reviewer can cover multiple lenses.

## Establish scope

Follow applicable repository instructions. Use the scope supplied by the user or parent workflow. Otherwise identify current task changes, including commits and new files. Without task context, treat pending changes as candidates. Ask if ownership or scope remains ambiguous.

Identify the comparison baseline and task hunks. Compare task commits to the baseline. For pending work, `git status --short` lists paths and `git diff HEAD` covers tracked changes. Read in-scope untracked files separately. An edited path may include unrelated hunks. Read callers, surrounding code, and tests as needed without expanding edit scope.

If delegating, share the baseline, scope, instructions, and sources. Keep content stable until findings arrive. Exclude prior verdicts and preferred conclusions from fresh contexts.

## Review criteria

- **Reuse** — Use existing helpers or platform features when appropriate. Extract only to clarify ownership or remove meaningful duplication without coupling unrelated responsibilities.
- **Clarity** — Simplify branching, mutable state, wrappers, conversions, and hidden control flow. Prefer explicit idioms. Keep comments explaining rationale, constraints, or invariants.
- **Efficiency** — Address demonstrated waste in computation, allocation, I/O, queries, or traversal. Require evidence of equivalence for changes to ordering, concurrency, caching, lifetimes, or error timing.
- **Abstraction** — Remove premature generalization and shallow layers. Correct misplaced responsibilities. Preserve useful boundaries, test seams, and stable interfaces even with one caller.

Preserve public APIs, exposed types, compatibility, results, serialization, validation, observable exceptions and messages, side effects, state transitions, concurrency, cancellation, retries, resource lifetimes, security checks, and required performance and resource bounds. Internal representations and types may change. Demonstrated efficiency gains are welcome within these contracts.

For each finding give location, evidence, proposed edit, benefit, and behavioral risk. Omit stylistic preferences and speculation. Report pre-existing bugs separately, even within scope. Route task defects to the parent workflow's main agent when applicable.

## Main agent only — edit and verify

- Reconcile findings, dropping duplicates and invalidated suggestions. Prefer small, coherent, low-risk edits consistent with repository conventions. Investigate uncertainty with focused checks. Skip changes if equivalence remains unclear. Fix existing bugs only when authorized.
- Edit the working tree. Preserve unrelated work and the index, including partial staging. Stage or commit only with user authorization and only within scope. Follow the appropriate update process for generated, vendored, lock, snapshot, and migration files.
- Choose repository checks that cover actual risks. Consider a before/after baseline for risky edits. Rerun affected checks after changes and broaden only for new evidence or unresolved risk. Reuse passing results only when checked content, relevant environment, and check conditions remain unchanged. Fix any defects you introduce or undo only the responsible simplification.
- Inspect the final diff and status for scope and behavior changes. Check staged and unstaged diffs as needed to protect staging boundaries.
- Summarize edits and verification results, including required checks that failed or could not run. Avoid claims of unverified equivalence. Mention unstaged edits on staged paths or skipped risky changes when useful.
