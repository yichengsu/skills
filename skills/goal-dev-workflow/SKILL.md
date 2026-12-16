---
name: goal-dev-workflow
description: Use for coding tasks in goal mode or when this development workflow is requested. Requires independent plan review and two clean full review rounds. Exclude questions about goal mode and edits to the workflow itself.
---

# Goal Dev Workflow

The main agent implements, verifies, and resolves findings. Independent subagents review only. They neither edit nor delegate. Scale plan detail and review depth to the task. All stages and rounds are mandatory regardless of task size, risk, or budget.

## Scope and plan

1. Define requirements, acceptance checks, baseline, and task files or hunks. Include committed, pending, and new task files. Preserve unrelated work. Identify each delivery by scope and content, e.g. a commit plus scoped diff and new-file contents. A commit alone misses dirty changes.
2. Outline scope, design decisions, checks, and open assumptions. Have an independent subagent review feasibility, requirements coverage, and material risks. Resolve uncertainty through bounded, authorized investigation or isolated experiments. Resolve substantive findings and have an independent reviewer confirm affected revisions before implementation. Handle routine decisions directly.
3. Implement and run acceptance checks. Repeat plan review for material changes to design, public contracts, or acceptance criteria.

## Full review rounds

Use a fresh, independent agent for each full review in every round. Supply requirements, acceptance criteria, scope, repository instructions, raw sources, and factual constraints. Exclude implementation conversations, earlier verdicts, and preferred conclusions. Keep content stable during each review and record the scope and content reviewed.

1. Have the simplification reviewer examine the entire task using [simplify-code](../simplify-code/SKILL.md) in read-only mode. Request findings and proposed edits across all four lenses and behavior-preservation criteria.
2. Resolve findings, apply worthwhile simplifications, and rerun affected checks.
3. Have a different reviewer examine the entire task for correctness, compatibility, edge cases, and test coverage of acceptance criteria. Resolve findings and rerun checks affected by repairs.

**Count two consecutive clean rounds.** Both reviewers in each round must examine the same unchanged delivery and find no new valid substantive issues. Any delivery change, even during or between reviews, resets the count to zero. Earlier findings may still guide repairs. Focused checks never count as rounds.

## Findings and follow-up

- Require a location or plan decision, evidence, and impact. Only demonstrated correctness, compatibility, acceptance, or material maintainability issues block completion. Style preferences require no edits. Reviewers may return no findings.
- Record accepted findings and reasons for rejection against requirements and evidence. Seek independent adjudication of unresolved substantive disputes. Never decide by majority vote. Reopen settled issues only with new evidence. For repeated disagreement, obtain a reproduction, focused test, or requirement clarification while continuing independent work.
- Independently verify repairs and disputed rejections. A later full review suffices if its recorded analysis explicitly covers the behavior and evidence. A clean verdict alone is insufficient.
- For focused follow-up, choose a reviewer who did not author the repair. Share the finding and repair or the disputed claim and counter-evidence. A full reviewer can follow up once their full review is recorded. Withhold targeted context until then.

## Completion

Require independent plan review, two qualifying rounds on the final delivery, resolved substantive findings, and passing acceptance checks. Reuse passing results only while checked content, relevant environment, and check conditions are unchanged. If any requirement remains unmet, including when budget runs out, report failed or unavailable checks, remaining work, and concrete blockers without claiming completion.
