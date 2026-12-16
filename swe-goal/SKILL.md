---
name: swe-goal
description: Improve an agreed software scope toward user-defined targets across five engineering criteria using native goals when available or a bounded improvement loop otherwise, with a user-selected agent or harness and a default limit of 10 iterations. Use when iterative improvement is requested; does not start goals during ordinary coding or review.
---

# SWE goal

Use the installed sibling [swe](../swe/SKILL.md) and [swe-scan](../swe-scan/SKILL.md) skills. Read their linked references as needed. They supply the standards gate, exhaustive requirements interview, documentation rules, and scoring procedure. If either is missing, report that dependency before starting implementation.

Resolve these skills through the host's skill registry or the bundle's relative paths and explicitly read the required files. Manually supplied files are sufficient when the host has no skill loader. Use available tools rather than assuming vendor-specific API names.

## Agree the run

Resolve the following before implementation, reusing known answers and accepting explicit delegation:

- Exact scope, requirements, acceptance criteria, applicable coding standard, and the project's architectural decision process and locations.
- The full user-defined rubric for all five criteria and the target for each. A user may give one target for all five, such as 9/10, but there is no default target or default scoring rubric. All five matter; an average cannot hide a failed target.
- Iteration cap: **10 unless the user supplies another positive integer**. Define one iteration as selecting a scoped improvement batch, implementing it, checking it, and reassessing it. The initial baseline scan does not consume an iteration. A failed or reverted batch does consume one.
- Agent or harness: use the current agent for both implementation and assessment by default. Let the user supply another available agent, model, tool harness, or separate reviewer. Verify its capabilities; do not fabricate a harness, silently substitute one, spawn agents by default, or claim self-review is independent.
- Verification environment, permitted changes, protected work, and any requested time or token limits. Goal mode is not authorization to commit, push, publish, merge, send messages, or widen the scope.
- A user-chosen persistent run-record location or supported harness record that preserves the baseline, accepted agreements, iteration count, evidence, and unresolved work across continuations. Do not put run history into coding comments or the coding standard.

An existing accepted project standard and decision process can be reused. Otherwise follow swe's bootstrap process and block dependent code changes until agreement. For this run, have the user define or accept the full scan rubric; do not silently inherit one from a different run.

If version-control use is unknown or absent, follow swe's [version-control workflow](../swe/references/version-control.md) during the project agreement. Establish existing coverage before offering adoption. Give the team's preference priority and offer installed CLI choices, guided setup, or continuation without it. Reuse that decision across iterations; native goals and a persistent run record do not require a repository.

## Choose the execution mode

Explicit invocation of this skill to run an improvement goal is a goal request. Ordinary use of swe or swe-scan is not. After clarifying the objective, choose and disclose the supported mode:

- **Native goals:** when the host exposes goal-management tools, use their documented operations and lifecycle constraints. If another unfinished goal exists, inspect it and ask how to proceed rather than replacing it. Tool names, statuses, and budget capabilities are host-specific; do not assume a particular API.
- **Bounded loop:** otherwise, carry out the improvement batches with the current agent and a persistent run record. Native goal tools are not a prerequisite. Report this mode accurately; do not claim a native goal or background worker exists. If the agent cannot persist progress, ask for a writable location or another agreed durable record before implementing. Resume only when the host or user continues the session; do not promise autonomous execution beyond the host's capabilities.

If a specifically requested agent or harness is unavailable, ask before substituting it. The absence of native goals alone uses the bounded-loop mode without a separate fallback approval. There is no dependency on a separate goal skill.

Record scope, targets, rubric reference, required evidence, chosen mode, and the iteration cap in the run record and, when available, the native objective. Set a native token budget only when explicitly requested and supported. Take a baseline assessment through swe-scan and record it before making changes. Preserve work already present in the scope.

## Improve and reassess

For each authorized iteration:

1. Read the run record and any actual goal/harness state. If the cap is reached, do not begin another batch, including after automatic continuations or context compaction. Reserve the next iteration number and record its intended batch before edits. An interrupted iteration keeps its slot: reconcile and resume it, or record it as aborted; never reset the count on restart.
2. Choose a concrete, reviewable batch with the highest expected benefit under the frozen rubric. State the targeted gap and acceptance evidence. Resolve new material ambiguities or architectural decisions through the agreed process; explicit delegated discretion remains valid.
3. Implement within scope using swe. Preserve required behavior, public contracts, sufficient documentation, and useful checks. Do not make code opaque to raise the verbosity score or add invented features to raise functionality.
4. Verify proportionately, review the resulting artifacts, and reassess all five criteria under the same rubric using the selected agent or harness. Show evidence for changed scores and identify regressions. Fix or revert regressions within the authorized scope; never discard unrelated user work.
5. Persist the completed iteration number, changes, five assessments, verification, exceptions or decisions, and next gap. Keep the user informed without repeating the full interview or report each time.

Do not award points for effort, line reduction alone, an intended fix that failed verification, or a changed rubric. Reuse still-valid evidence; rerun checks affected by changes. If requirements, scope, or rubric change at the user's request, record and rebaseline explicitly without resetting the iteration count or increasing the cap unless authorized.

## Finish honestly

Stop early when every target is met with the agreed evidence. Recheck the final artifacts and required integration checks before declaring success; mark a native goal complete only when its actual objective is achieved. In bounded-loop mode, record completion in the run record. Report final scores, evidence, remaining limitations, chosen mode, and iterations used.

At the iteration cap, stop improvement batches and report any unmet targets, unassessed criteria, remaining work, and the actual execution state. In bounded-loop mode, record that the iteration limit was reached with work remaining. Do not silently start another run, relax the rubric, or mark an incomplete goal complete. The iteration limit is not a token budget. Use a native iteration limit if supported; otherwise enforce it through the run record even on automatic continuations. Do not invent a native status for exhausted iterations: follow the host's documented status and permission rules. If a native goal remains active, say so clearly. In either mode, do not perform more iterations without a user-authorized extension.

When progress needs user input or an unavailable dependency, preserve the run record and state the exact requirement. Do not spend the remaining iterations repeating a known blocker. Honor user interruption, applicable budget limits, and the selected harness's stopping rules.
