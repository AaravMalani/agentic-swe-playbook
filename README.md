<h1 align="center">Agentic SWE Playbook</h1>

<p align="center">Ask first. Agree on standards. Build with evidence.</p>

<p align="center">
  <a href="#features">Features</a> &nbsp;·&nbsp;
  <a href="#installation">Installation</a> &nbsp;·&nbsp;
  <a href="#examples">Examples</a> &nbsp;·&nbsp;
  <a href="CONTRIBUTING.md">Contributing</a> &nbsp;·&nbsp;
  <a href="LICENSE">MIT License</a>
</p>

- Three [Agent Skills](https://agentskills.io/specification) help an agent plan software changes, review code, and improve existing code.
- The skills work across languages and project layouts. A project does not need version control.
- The agent uses the tools its host supplies. You can also supply the skill files directly.

## Features

### [`swe`](swe/SKILL.md) — Build against an agreement

- **Requirements first.** The agent asks questions until the task is clear. It reuses previous answers and respects choices you delegate.
- **Standards before edits.** You choose the coding standard and the process for design decisions. These can live outside the code project.
- **Help with missing agreements.** The agent can inspect files and draft an agreement. Code edits wait until you accept the standard and decision process.
- **Design feedback.** The agent explains design problems and proposes alternatives. If you accept a tradeoff, it records a scoped exception and proceeds.
- **Documents for each audience.** Human-facing documents use skimmable lists and natural sentences. AI-facing instructions retain the detail their consumer needs.

### [`swe-scan`](swe-scan/SKILL.md) — Review the scope you choose

- **Your scope.** You select a project, folder, branch, revision, or set of uncommitted changes.
- **Your rubric.** You agree on the score rules and expected behavior before each scan. The agent does not invent missing features.
- **Five scores.** Each score uses a scale from **1 to 10**. A higher score means a better result under your rubric.
- **Evidence with findings.** The report identifies source locations, test results, and work that the agent cannot assess.
- **Review before fixes.** A scan does not change the code. You must expand the task before the agent makes fixes.

| Criterion | What the scan assesses |
| --- | --- |
| Code quality | Readability, structure, cohesion, coupling, and standards |
| Code verbosity | Repetition and complexity that do not help the reader |
| Usability | Friction and bugs in the workflows you agree to assess |
| Functionality | Delivery of the requirements you agree on |
| Documentation | Accuracy and completeness; concise, skimmable text for human readers |

### [`swe-goal`](swe-goal/SKILL.md) — Improve within a limit

- **Your targets.** You set the target for each criterion and agree on the full rubric. There is no default target.
- **Ten iterations by default.** Each iteration contains one batch of edits, verification, and reassessment. The baseline scan does not count.
- **Honest limits.** A batch still counts as an iteration if it fails or its changes are reverted. The agent stops early when all targets are met. It stops further edits when it reaches the iteration limit.
- **Tools your host supports.** The agent uses native goal tools when available. Otherwise, it uses a bounded loop and a persistent progress record.
- **Progress across sessions.** The progress record preserves the iteration count when a session is interrupted. Your host must support session continuation or background execution for those features to work.
- **Your choice of agent.** The current agent edits and assesses by default. You can choose another available agent or harness.
- **Your approval still applies.** A goal does not grant permission to commit, push, publish, merge, or expand the scope.

## Version control

- If a project has no version control, all three skills recommend it and ask whether you want to use it.
- The recommendation explains how recorded history helps you compare changes, recover earlier versions, and coordinate shared work.
- The agent offers detected CLI tools, such as Git, SVN, Mercurial, or Fossil. Your team's existing preference takes priority.
- **Help me choose** includes tool selection and setup assistance. You can also install another tool or continue without version control.
- The agent reuses your project's previous choice. It does not ask again on every task or iteration.
- Before the first commit or equivalent server operation, the agent shows the proposed files and asks for your approval.

## Installation

### With `npx skills`

1. If Node.js or npm is unavailable, install the missing software.
2. From your project directory, run the [Skills CLI](https://github.com/vercel-labs/skills) command below.

```sh
npx skills add AaravMalani/agentic-swe-playbook --skill swe swe-scan swe-goal
```

3. Choose the agents you want to use when the CLI prompts you.

- The CLI installs into the current project by default.
- To make the skills available across projects, add `-g`.
- To select an agent explicitly, add its identifier. For example, use `--agent claude-code`.
- Keep all three skills together. The scan and goal skills use guidance from `swe`.
- From a local clone, replace `AaravMalani/agentic-swe-playbook` with `.`.

### List available skills

- This command lists the available skills. It does not install them.

```sh
npx skills add AaravMalani/agentic-swe-playbook --list
```

<details>
<summary><strong>Manual installation and agent locations</strong></summary>

1. Download a copy of the repository, or clone it with this command:

```sh
git clone https://github.com/AaravMalani/agentic-swe-playbook.git
```

2. Before you replace existing skills, make a backup.
3. Copy the complete `swe`, `swe-scan`, and `swe-goal` folders into a supported directory below.
4. Keep the folders side by side, with their supporting files.
5. If your host does not discover them automatically, reload its skills or start a new session.

| Agent | Project directory | User directory | Setup guide |
| --- | --- | --- | --- |
| Codex | `.agents/skills/` | `~/.agents/skills/` | [Documentation](https://developers.openai.com/codex/skills/) |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` | [Documentation](https://code.claude.com/docs/en/skills) |
| Cursor / Grok Build | `.cursor/skills/` | `~/.cursor/skills/` | [Documentation](https://cursor.com/docs/context/skills) |
| Gemini CLI | `.gemini/skills/` | `~/.gemini/skills/` | [Documentation](https://geminicli.com/docs/cli/skills/) |
| OpenCode | `.opencode/skills/` | `~/.config/opencode/skills/` | [Documentation](https://opencode.ai/docs/skills/) |
| GitHub Copilot | `.github/skills/` | `~/.copilot/skills/` | [Documentation](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) |

- The guides document these paths. This bundle has not been tested live in every agent.
- Support can differ by version, host, and organization settings.
- Codex, Gemini CLI, and OpenCode also read `.agents/skills/`.
- Before you choose a shared directory, read your host's setup guide.
- On Windows, `~` means your user home, such as `%USERPROFILE%`.
- The `agents/openai.yaml` files supply optional Codex interface metadata. Other hosts can ignore or omit them.

</details>

### Without a skill loader

1. Put the bundle in a folder the agent can read.
2. Ask the agent to read the skill and its linked references.

```text
Read ./agentic-swe-playbook/swe/SKILL.md and its linked references.
Follow that workflow for the task below.
If a necessary file or tool is unavailable, ask me for it.
```

- For a scan, also supply `swe-scan` and its references.
- For a goal, also supply `swe-scan`, its references, and `swe-goal`.
- Manual loading does not add tools, file access, persistence, or background execution to your agent.

## Examples

- Use your host's skill picker or mention syntax. Examples include `$swe` in Codex and `/swe` in Claude Code.
- Ask the agent to identify the skill it loaded.
- For manual use, supply the files before the task prompt.

### Change code

```text
Use the swe skill to add cancellation to this import workflow.
Preserve the current file format.
Ask about unresolved requirements.
You can choose internal names and helper boundaries.
```

### Review changes

```text
Use the swe-scan skill to review my uncommitted changes, including new files.
Help me define the scoring rubric before assigning scores.
```

### Improve a package

```text
Use the swe-goal skill to improve this package to 9/10 in all five criteria.
Use the current agent and at most 10 iterations.
Agree the scope, rubric, and required evidence with me first.
```

- Scores express an assessment of the agreed scope. They do not prove that the code has no defects.
- At the iteration limit, the agent reports unmet targets and work it cannot assess.
- A native goal can remain active when the iteration limit is reached. The agent does not report an incomplete objective as complete.

## Contributing

- See [CONTRIBUTING.md](CONTRIBUTING.md) for maintenance, validation, and documentation guidance.

## License

- [MIT](LICENSE) © 2026 Aarav Malani.
