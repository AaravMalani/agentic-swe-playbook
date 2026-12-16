---
name: swe
description: Implement or refactor software using agreed engineering standards, exhaustive requirements clarification, explicit design tradeoffs, and audience-appropriate documentation. Apply to software changes; use swe-scan for scored reviews and swe-goal for bounded improvement runs.
---

# Software engineering

Work against an agreed contract. Keep this workflow independent of language, repository layout, version-control system, and documentation platform. A folder without version control is a valid project.

Use the host agent's available tools for questions, file access, execution, and verification; no vendor-specific tool or invocation syntax is required. Ask in ordinary chat if there is no question tool. Read linked supporting files explicitly rather than assuming the host loads them. If needed artifacts or capabilities are unavailable, explain the limitation and ask for access or supplied content before dependent work. Optional files under `agents/` are interface metadata, not required workflow instructions.

## Agree before implementing

Read [project-agreement.md](references/project-agreement.md) for each new user task. Exhaustively resolve material requirements in short rounds of questions. Reuse known answers. The user may explicitly delegate choices or a class of choices; record that discretion and exercise it. Do not invent questions when all relevant answers are already known. Shell commands and test runs are not new user tasks.

If the project's version-control setup is unknown or absent, follow [version-control.md](references/version-control.md). Establish existing coverage first; recommend adoption only when absent. Offer installed CLI tools and guided setup, and give the team's existing preference priority. Reuse a prior choice or decline; lack of version control is not an implementation gate.

Before code edits, identify an accepted coding standard covering the affected scope and an agreed process for architectural decisions. These may live outside the code project. Ask the user where authoritative material lives; follow verified project links without assuming a filename, platform, or Git repository. Explain which standard applies.

**If the standard or decision process is missing, inaccessible, contradictory, or materially unclear, inspect and gather requirements, but block dependent code edits.** Help draft the missing agreement in a user-chosen place. A proposed draft is not accepted merely because the agent wrote it. Existing accepted guidance need not be approved again. Ask about unresolved rules, record the answer concisely, then proceed when the applicable agreement is settled. Allow independent work whose requirements are settled.

Store conventions in the coding standard, product behavior in requirements or acceptance criteria, and architectural rationale in the agreed decision system. Ask where these belong when the project has no established destinations. A short agent instruction file may point to human-facing documentation, but do not silently create AGENTS.md or a preferred docs directory.

## Build for understanding and change

- Use a single level of abstraction within a function (SLAP). Extract cohesive operations with meaningful names; avoid chains of trivial wrappers and excessive fragmentation.
- Give each unit a clear responsibility. Keep related behavior together, reduce unnecessary coupling, and direct dependencies toward stable contracts. Do not impose layers or interfaces without a concrete benefit.
- Keep one authoritative representation of shared knowledge (DRY). Similar-looking code with different reasons to change need not share an abstraction. Prefer the simplest design that meets confirmed requirements (KISS/YAGNI).
- Make state ownership, transitions, side effects, and boundary validation clear. Represent an implicit state machine explicitly when ambiguous transitions or invalid states cause real difficulty, rather than converting every conditional into a framework.
- Prefer descriptive names, shallow control flow, and a visible normal path. Replace unexplained domain literals with meaningful concepts. Remove dead code and handle failures deliberately. Optimize based on relevant evidence.
- Follow the accepted naming, formatting, API, dependency, testing, and error-handling rules. Change only the agreed scope, including necessary integration points; disclose dependencies that prevent a scoped fix.

Apply readability, consistent standards, SLAP, clear naming, and minimal but sufficient comments directly. Use these as reasoning principles, not a pretext for unrelated rewrites or rigid line-count limits. Let the project's accepted standard define its language conventions.

## Challenge harmful choices

When a requested change or existing code in scope conflicts with a principle, identify the exact behavior or dependency, explain its practical cost, and offer a concrete alternative. Distinguish a correctness defect, an agreed-rule violation, and a design preference. Push back candidly without treating every tradeoff as a defect or repeating the same argument after an informed decision.

If the user knowingly chooses the tradeoff, proceed within their authority. Record a concise scoped exception with the applicable rule, reason, consequences, and scope in the project's agreed record system. Do not silently weaken the general standard. If the user delegates the choice, choose and explain the tradeoff. An informed exception need not become a universal rule.

## Document and verify

Read [quality-and-documentation.md](references/quality-and-documentation.md) when changing code or documentation. Keep public contracts documented, comments necessary, and architectural history in the decision system.

Verify confirmed acceptance criteria using the project's supported commands and relevant tests, static checks, documentation builds, or manual evidence. Report failures, unavailable checks, and residual uncertainty honestly. Do not delete tests, lower validation, or remove required behavior to make checks pass.

Finish with the result, important tradeoffs, verification, and remaining gaps. Committing, pushing, publishing, opening reviews, and changing shared standards follow the user's actual authorization; this skill alone does not authorize them.
