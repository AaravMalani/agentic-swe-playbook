# Agree the rubric and report evidence

## Before scoring

The user chooses the full scoring rubric separately for each scan or goal run. There is no built-in mapping of defect counts, line counts, or test coverage percentages to scores. A goal's repeated assessments use the one rubric agreed for that run; they are not occasions to silently change the scale.

Confirm or ask the user to delegate a proposal for:

| Criterion | Questions to settle |
| --- | --- |
| Code quality | Which standards and structural qualities matter? What concrete evidence distinguishes scores? |
| Code verbosity | What redundancy or indirection harms understanding? What clarity and necessary detail must be preserved? |
| Usability | Whose workflows are assessed, and what counts as minor friction, a recoverable failure, or a blocked task? |
| Functionality | Which requirements define completeness? Which failures or missing agreed capabilities cap the score? |
| Documentation | Which human or AI consumers and public contracts are in scope? What information is missing, misleading, or misplaced? For human-facing text, what counts as excessive detail? |

Keep the audience distinction explicit in the rubric. Human-facing constraints on brevity, verbosity, reading level, sentence length, bullets, and visual style do not apply to AI-facing documentation. Assess AI-facing material against its consumer's operational needs and any actual format or schema constraints. Do not deduct points merely because complete agent instructions would be too long for a human-facing guide.

For human-facing documentation, assess clarity and natural readability rather than minimum word count. Necessary articles, connective words, and context can make a slightly longer sentence better. Do not award concision points for clipped or telegraphic wording; distinguish useful detail from unnecessary verbosity.

For each criterion, settle the meaning of scores on the 1-10 scale, including the target score if this is a goal. Ask about numeric precision, hard caps, allowed exceptions, verification needed, and treatment of inaccessible evidence. Anchored ranges with a clear way to choose within a range are sufficient; a separate essay for every integer is unnecessary. If an aggregate score is wanted, agree weights and calculation; do not substitute an average for five separate goal targets.

Keep requirements and the rubric fixed during comparable assessments. If the user changes either, record the change and re-establish the baseline. Never improve a score by deleting required features, hiding defects, excluding difficult files, weakening tests, or changing what the criterion means.

## Evidence and uncertainty

For every score, name the relevant rubric anchor and provide concrete supporting observations. State tested revision or artifact identity, relevant checks, manual scenarios, and gaps. Reuse still-valid evidence when code and dependencies are unchanged; do not claim it covers later changes.

If evidence is insufficient, mark the criterion unassessed or report the provisional result exactly as the agreed rubric permits. Do not manufacture precision, invent a score for missing evidence, or call an unassessed target achieved. If the user sets an evidence-based target that cannot be verified, explain the limitation and ask how to supply the evidence.

Scoring is a reasoned assessment, not a mathematical proof of the absence of defects. Be candid about confidence and coverage. Treat a suspected issue as a hypothesis until the scenario is supported.

## Compact report shape

Identify the scope, comparison, governing material, rubric, and verified artifact. Then use:

| Criterion | Score / 10 | Rubric anchor and evidence | Remaining gap |
| --- | --- | --- | --- |
| Code quality | User-agreed assessment | Concrete observations | Actionable improvement |
| Code verbosity | User-agreed assessment | Concrete observations | Actionable improvement |
| Usability | User-agreed assessment | Concrete observations | Actionable improvement |
| Functionality | User-agreed assessment | Acceptance evidence | Unmet agreed behavior |
| Documentation | User-agreed assessment | Audience and contract evidence | Missing or excess information |

Follow with a short list of actionable findings, each with the affected location, observed scenario, consequence, and remedy. Close with checks and limits. Adapt this shape to the project's review format rather than forcing a second competing report.
