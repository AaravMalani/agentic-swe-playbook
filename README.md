<h1 align="center">Agentic SWE Playbook</h1>

<p align="center">
  Ask better questions. Agree on standards. Build with evidence.
</p>

<p align="center">
  <a href="#installation">Installation</a> &nbsp;·&nbsp;
  <a href="#usage">Usage</a> &nbsp;·&nbsp;
  <a href="LICENSE">MIT License</a>
</p>

Three Codex skills for software engineering: implement against agreed standards, review a defined scope, or improve it through a bounded goal. They work across languages and project layouts, with or without version control.

## The skills

| Skill | Use it to |
| --- | --- |
| [`swe`](swe/SKILL.md) | Clarify requirements, challenge harmful tradeoffs, and implement with consistent standards and useful documentation. |
| [`swe-scan`](swe-scan/SKILL.md) | Review a project, folder, branch, or set of changes against a rubric you agree on. |
| [`swe-goal`](swe-goal/SKILL.md) | Use native goal mode to improve the scope toward your targets, with up to **10 iterations** by default. |

Install all three together: the scan and goal workflows share guidance from `swe`.

## Installation

### Through Codex

Ask Codex:

```text
Use $skill-installer to install swe, swe-scan, and swe-goal from
AaravMalani/agentic-swe-playbook. Their repository paths are
swe, swe-scan, and swe-goal.
```

The skills are available on your next turn after installation. If a destination already exists, the installer stops; back up your existing copy before choosing to replace it.

### By hand

Download this repository, or clone it:

```sh
git clone https://github.com/AaravMalani/agentic-swe-playbook.git
```

Copy the complete `swe`, `swe-scan`, and `swe-goal` folders into your Codex skills directory, keeping them side by side. Include their `references` and `agents` folders.

The destination is `$CODEX_HOME/skills` if configured. Otherwise, use `~/.codex/skills` on macOS/Linux or `%USERPROFILE%\.codex\skills` on Windows:

```text
skills/
├── swe/
│   ├── SKILL.md
│   ├── agents/
│   └── references/
├── swe-scan/
│   ├── SKILL.md
│   ├── agents/
│   └── references/
└── swe-goal/
    ├── SKILL.md
    └── agents/
```

`swe-goal` needs native goal tools in the active environment. If those or a requested harness are unavailable, it asks before substituting another workflow.

## Usage

### Implement with `swe`

```text
Use $swe to add cancellation to this import workflow.
Preserve the current file format. Ask about unresolved requirements;
you can choose internal names and helper boundaries.
```

The skill explores requirements thoroughly, reuses previous answers, and respects choices you delegate. Before code edits, it needs an accepted coding standard and an agreed process for architectural decisions. You choose where these live, including outside the code project. If either is missing, it can inspect and help draft the agreement while implementation waits.

It explains concrete design problems and offers alternatives. If you knowingly accept a tradeoff, it records a scoped exception and proceeds. Documentation addresses users, API consumers, and maintainers in the appropriate places.

### Review with `swe-scan`

```text
Use $swe-scan to review my uncommitted changes, including new files.
Help me define the scoring rubric before assigning scores.
```

Every scan agrees its scope, expected behavior, and full rubric with you. It assesses five criteria from **1 to 10**, with higher scores meaning better results:

- **Code quality:** readability, structure, cohesion, coupling, and standards.
- **Code verbosity:** unnecessary complexity and repetition, while preserving clarity.
- **Usability:** friction and bugs in the agreed workflows.
- **Functionality:** delivery of agreed requirements.
- **Documentation:** accurate, sufficient, concise information for each audience.

Findings include evidence and locations. Unassessed areas are disclosed. A scan reviews the code; fixes require an expanded task.

### Improve with `swe-goal`

```text
Use $swe-goal to improve this package to 9/10 in all five criteria.
Use the current agent and at most 10 iterations.
Agree the scope, rubric, and required evidence with me first.
```

The current agent implements and assesses by default. You can request another available agent or harness. Targets and rubrics are yours to define; there is no default target.

An iteration consists of an improvement batch, verification, and reassessment. The baseline scan does not count. The run stops early if every target is met, or stops improvement batches at the limit and reports remaining gaps. An unmet target is not reported as success; the native goal may remain active when the iteration limit is exhausted.

Committing, pushing, publishing, and expanding scope still require your authorization. Scores are evidence-based assessments of the agreed scope, not guarantees that no defects exist.

## Maintaining the playbook

Edit the skill folders in this repository and keep their relative links intact. The `agents` folders provide Codex interface metadata; the `references` folders hold supporting guidance. Consumer installation and usage belong here; each skill's operating rules belong in its `SKILL.md` and references.

Validate each changed skill with Codex's bundled validator, for example:

```sh
python ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py ./swe
```

Adjust the validator path if you use a custom Codex home. Repeat for `swe-scan` and `swe-goal`. For workflow changes, also test realistic scenarios: valid Markdown and metadata alone do not establish good agent behavior.

## License

[MIT](LICENSE) © 2026 Aarav Malani.
