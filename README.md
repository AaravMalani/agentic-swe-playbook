<h1 align="center">Agentic SWE Playbook</h1>

<p align="center">
  Ask better questions. Agree on standards. Build with evidence.
</p>

<p align="center">
  <a href="#installation">Installation</a> &nbsp;·&nbsp;
  <a href="#usage">Usage</a> &nbsp;·&nbsp;
  <a href="LICENSE">MIT License</a>
</p>

Three portable [Agent Skills](https://agentskills.io/specification) for software engineering: implement against agreed standards, review a defined scope, or improve it through a bounded goal. They work across languages and project layouts, with or without version control.

The core workflows are Markdown instructions. They use the host agent's available tools and can also be loaded manually. Native goal mode is optional.

## The skills

| Skill | Use it to |
| --- | --- |
| [`swe`](swe/SKILL.md) | Clarify requirements, challenge harmful tradeoffs, and implement with consistent standards and useful documentation. |
| [`swe-scan`](swe-scan/SKILL.md) | Review a project, folder, branch, or set of changes against a rubric you agree on. |
| [`swe-goal`](swe-goal/SKILL.md) | Improve toward your targets using native goals or a bounded loop, with up to **10 iterations** by default. |

Install all three together: the scan and goal workflows share guidance from `swe`.

## Installation

### Install with `npx skills`

With Node.js and npm installed, use the [Skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add AaravMalani/agentic-swe-playbook --skill swe swe-scan swe-goal
```

The CLI prompts you to choose agents and installs into the current project by default. Add `-g` for a user-wide installation, or `--agent claude-code` (for example) to select an agent explicitly. Keep all three skills installed together.

Preview the available skills without installing them:

```sh
npx skills add AaravMalani/agentic-swe-playbook --list
```

From a local clone, replace `AaravMalani/agentic-swe-playbook` with `.`. If you prefer to copy the files yourself, use the locations below.

### Manual installation

Download this repository, or clone it:

```sh
git clone https://github.com/AaravMalani/agentic-swe-playbook.git
```

Copy the complete `swe`, `swe-scan`, and `swe-goal` folders into a supported skills directory, keeping them side by side. Include their supporting files. Back up existing copies before replacing them.

| Agent | In a project | For your user account | Setup guide |
| --- | --- | --- | --- |
| Codex | `.agents/skills/` | `~/.agents/skills/` | [Documentation](https://developers.openai.com/codex/skills/) |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` | [Documentation](https://code.claude.com/docs/en/skills) |
| Cursor / Grok Build | `.cursor/skills/` | `~/.cursor/skills/` | [Documentation](https://cursor.com/docs/context/skills) |
| Gemini CLI | `.gemini/skills/` | `~/.gemini/skills/` | [Documentation](https://geminicli.com/docs/cli/skills/) |
| OpenCode | `.opencode/skills/` | `~/.config/opencode/skills/` | [Documentation](https://opencode.ai/docs/skills/) |
| GitHub Copilot | `.github/skills/` | `~/.copilot/skills/` | [Documentation](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) |

These are documented discovery locations, not a claim that this bundle has been tested in every agent. Support can vary by version, host, and organization settings; use the linked guide for your setup. Several hosts also support `.agents/skills/` as a shared location. On Windows, `~` means your user home, such as `%USERPROFILE%`.

For example, a shared project installation can look like this:

```text
.agents/skills/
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

The `agents/openai.yaml` files are optional Codex interface metadata. Other hosts can ignore or omit them; the workflows do not depend on them. Reload the skill list or start a fresh session if your host does not discover the new folders automatically.

### Without a skill loader

Keep the bundle in an accessible folder and ask your agent to read the relevant `SKILL.md` and the supporting files it references. Supply those files as attachments if the agent cannot read local paths:

```text
Read ./agentic-swe-playbook/swe/SKILL.md and its linked references.
Follow that workflow for the task below. Ask if any required file
or execution capability is unavailable.
```

For scans and goals, also provide `swe-scan` and, for goals, `swe-goal`. Manual loading does not add file editing, command execution, persistence, or background execution to an agent that lacks those capabilities.

## Usage

Use your host's skill picker or supported mention syntax: for example, `$swe` in Codex or `/swe` in Claude Code. The prompts below use plain skill names so they can also accompany manually loaded files. Ask the agent to confirm which workflow it loaded.

### Implement with `swe`

```text
Use the swe skill to add cancellation to this import workflow.
Preserve the current file format. Ask about unresolved requirements;
you can choose internal names and helper boundaries.
```

The skill explores requirements thoroughly, reuses previous answers, and respects choices you delegate. Before code edits, it needs an accepted coding standard and an agreed process for architectural decisions. You choose where these live, including outside the code project. If either is missing, it can inspect and help draft the agreement while implementation waits.

It explains concrete design problems and offers alternatives. If you knowingly accept a tradeoff, it records a scoped exception and proceeds. Documentation addresses users, API consumers, and maintainers in the appropriate places.

### Review with `swe-scan`

```text
Use the swe-scan skill to review my uncommitted changes, including new files.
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
Use the swe-goal skill to improve this package to 9/10 in all five criteria.
Use the current agent and at most 10 iterations.
Agree the scope, rubric, and required evidence with me first.
```

The current agent implements and assesses by default. You can request another available agent or harness. Targets and rubrics are yours to define; there is no default target.

The workflow uses native goal tools when available. Otherwise, it runs a bounded improvement loop with a persistent progress record in a location you agree on. It does not require Codex or a particular goal API. Continuation and background execution depend on your host's capabilities.

An iteration consists of an improvement batch, verification, and reassessment. The baseline scan does not count. The run stops early if every target is met, or stops improvement batches at the limit and reports remaining gaps. Interrupted runs retain their iteration count. An unmet target is not reported as success; when native tools are used, a native goal may remain active when the iteration limit is exhausted.

Committing, pushing, publishing, and expanding scope still require your authorization. Scores are evidence-based assessments of the agreed scope, not guarantees that no defects exist.

## Maintaining the playbook

Edit the skill folders in this repository and keep their relative links intact. Use the portable `name` and `description` frontmatter and keep vendor-specific configuration optional. The `references` folders hold supporting guidance. Consumer installation and usage belong here; each skill's operating rules belong in its `SKILL.md` and references.

Validate each changed skill against the [Agent Skills specification](https://agentskills.io/specification). With its [reference validator](https://github.com/agentskills/agentskills/tree/main/skills-ref) installed:

```sh
skills-ref validate ./swe
skills-ref validate ./swe-scan
skills-ref validate ./swe-goal
```

Also check linked files and test realistic scenarios with and without native goal tools. Valid Markdown and metadata establish packaging, not good agent behavior or compatibility with every host. Record actual host/version testing before claiming verified support.

## License

[MIT](LICENSE) © 2026 Aarav Malani.
