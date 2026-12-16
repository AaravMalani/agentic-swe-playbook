---
name: swe-scan
description: Review a user-selected software scope against an agreed 1-10 rubric for code quality, verbosity, usability, functionality, and documentation. Use for scored engineering scans of projects, branches, changes, or snapshots; does not implement fixes or start goal mode.
---

# SWE scan

## Agree the scan

Read the sibling [swe skill](../swe/SKILL.md) and its project-agreement reference. Reuse known answers and exhaustively clarify unresolved requirements, allowing explicit delegation. This bundle requires swe alongside swe-scan; if it is missing, report the missing dependency rather than inventing its instructions.

Resolve sibling skills through the host's skill registry or the relative paths in this bundle, then read their required references. A hyperlink is not proof that its target was loaded. For manual use, the user can provide the bundle's files directly. No particular vendor's skill loader or review tool is required.

Agree the exact scope and comparison. Examples include an entire project, selected folders, a branch, uncommitted work, or changes against a named baseline. Ask what terms such as "current changes" include when ambiguous. Establish the applicable standards, decision process, expected behavior, and documentation audiences. Let the user choose where these live.

If version-control use is unknown or absent, apply swe's [version-control workflow](../swe/references/version-control.md). Establish existing coverage before offering adoption. Offer installed CLI choices and guided setup with the team's preference first, reusing prior answers. Keep the scan read-only unless the user expands its scope; declining version control does not prevent a file-based scan.

Inspect only as needed to understand dependencies and affected behavior. In a version-control system, resolve references to concrete revisions and distinguish working, staged, and untracked content where supported. Without one, use the agreed files or snapshots. Report missing comparison material. Never assume a default branch, repository provider, language, or version-control tool.

Read [rubric-and-report.md](references/rubric-and-report.md). **The user defines or explicitly accepts the full rubric for every independently requested scan.** Ask for the five criteria's scoring anchors, evidence expectations, and any caps or aggregation. Help draft a proposal if asked or if the user delegates drafting; obtain agreement before issuing scores. An earlier rubric is a candidate to confirm, not a silent default. Do not invent numbers while waiting.

The missing-standard gate permits read-only inspection and reporting of gaps. It blocks implementation, not diagnosis. A score that depends on unavailable standards or evidence must be marked unassessed under the agreed rubric. Ask permission appropriate to the operation before commands that alter data outside disposable verification output. A scan does not authorize writing a new standard, posting a review, committing, or fixing code.

## Inspect and substantiate

Review the scope independently against the confirmed requirements and swe principles. Trace concrete behaviors and dependencies. Run proportionate checks where available; record their scope and limitations. Do not equate a passing linter with design quality or passing tests with complete functionality.

Separate inherited defects from regressions introduced by a comparison. Explain which are scored under the agreed scope. Deduplicate issues by cause and remedy. Include actionable findings backed by locations and scenarios, not speculative violations or stylistic preferences masquerading as defects.

Apply all five criteria with higher meaning better:

1. **Code quality:** correctness-related structure, readability, cohesion, coupling, changeability, and applicable standards.
2. **Code verbosity:** unnecessary repetition, ceremony, indirection, and complexity. Reward concise understandable code; do not penalize useful checks, explicit contracts, tests, or descriptive names for being longer.
3. **Usability:** friction and minor failures in the agreed user or developer workflows, including error handling and recovery where relevant.
4. **Functionality:** delivery of agreed capabilities and acceptance criteria. Do not invent features to justify deductions or fixes.
5. **Documentation:** accurate, sufficient information for the intended consumer, valid markup, documented public contracts, and discoverable decision records. Assess human-facing text for concision and skimmability. AI-facing documentation is exempt from human-facing style and verbosity constraints; assess its accuracy, complete operating context, and the consuming agent's format or schema needs instead.

Keep the user-agreed boundaries between criteria; explain a shared defect's impact rather than silently counting it several times. Label unverified behavior and distinguish direct evidence from inference.

## Report

Give the resolved scope, applicable standard and rubric references, five scores or unassessed entries, supporting evidence, material findings, and verification limits. Explain what would improve each score under this rubric. Use a concise table and prioritized findings; avoid a long generic checklist.

Use source locations and the project's review-comment format when applicable. Do not publish comments or reviews without authorization. Offer fixes only as a proposed next task; a scan remains a review unless the user expands its scope.
