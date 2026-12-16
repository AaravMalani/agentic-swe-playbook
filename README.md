<h1 align="center">Agentic SWE Playbook</h1>

<p align="center">Ask first. Agree on standards. Build with evidence.</p>

<p align="center">
  <a href="#features">Features</a> &nbsp;·&nbsp;
  <a href="#installation">Installation</a> &nbsp;·&nbsp;
  <a href="#examples">Examples</a> &nbsp;·&nbsp;
  <a href="LICENSE">MIT License</a>
</p>

- Three [Agent Skills](https://agentskills.io/specification) guide software changes, code reviews, and repeated improvements.
- The skills work across languages and project layouts. A project does not need version control.
- The agent uses the tools its host supplies. You can also supply the skill files directly.

## Features

### [`swe`](swe/SKILL.md) — Build against an agreement

- **Requirements first.** The agent asks questions until the task is clear. It reuses previous answers and respects choices you delegate.
- **Standards before edits.** You choose the coding standard and the process for design decisions. These can live outside the code project.
- **Help with missing agreements.** The agent can inspect files and draft an agreement. Code edits wait until you accept the standard and decision process.
- **Design feedback.** The agent explains design problems and proposes alternatives. If you accept a tradeoff, it records a scoped exception and proceeds.
- **Documents for each audience.** Human-facing documents use skimmable lists. AI-facing instructions can contain the detail their consumer needs.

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
- **Honest limits.** Failed or reverted batches count. The agent stops early when all targets are met, or stops edits at the iteration limit.
- **Tools your host supports.** The agent uses native goal tools when available. Otherwise, it uses a bounded loop and a persistent progress record.
- **Progress across sessions.** Interrupted work keeps its iteration count. Continuation and background work need support from your host.
- **Your choice of agent.** The current agent edits and assesses by default. You can choose another available agent or harness.
- **Your approval still applies.** A goal does not grant permission to commit, push, publish, merge, or expand the scope.

## Installation

### With `npx skills`

1. If Node.js or npm is unavailable, install the missing software.
2. From your project directory, run the [Skills CLI](https://github.com/vercel-labs/skills) command below.

```sh
npx skills add AaravMalani/agentic-swe-playbook --skill swe swe-scan swe-goal
```

3. Select the agents when the CLI prompts you.

- The CLI installs into the current project by default.
- To make the skills available across projects, add `-g`.
- To select an agent explicitly, add its identifier. For example, use `--agent claude-code`.
- Keep all three skills together. The scan and goal skills use guidance from `swe`.
- From a local clone, replace `AaravMalani/agentic-swe-playbook` with `.`.

### List available skills

- This command lists the skills. It does not install them.

```sh
npx skills add AaravMalani/agentic-swe-playbook --list
```

<details>
<summary><strong>Manual installation and agent locations</strong></summary>

1. Download the repository, or run this command.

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

## For maintainers

- Edit the skill folders in this repository.
- Keep relative links intact.
- Use portable `name` and `description` frontmatter.
- Keep vendor-specific metadata optional.
- Put consumer setup and usage here. Put agent instructions in the skill files and their references.
- To assess packaging, use the [Agent Skills specification](https://agentskills.io/specification) and its [reference validator](https://github.com/agentskills/agentskills/tree/main/skills-ref).

With the reference validator installed, run:

```sh
skills-ref validate ./swe
skills-ref validate ./swe-scan
skills-ref validate ./swe-goal
```

- Test links and workflow scenarios with and without native goal tools.
- Record the host and version before claiming tested support.
- Packaging tests alone do not establish agent behavior or compatibility.

<details>
<summary><strong>Writing notes</strong></summary>

- This README uses STE writing guidance and software terminology. The skills do not depend on STE or its tools.
- Technical terms retain their software meanings. Examples include *agent*, *skill*, *rubric*, *harness*, *iteration*, and *native goal*.
- A **rubric** defines how the agent assigns scores. A **harness** supplies tools and controls execution.
- The README rewrite preserves commands, identifiers, URLs, and the MIT license.
- Vocabulary was checked against known rulings and high-risk patterns only, not against the official ASD-STE100 Part 2 dictionary. Full compliance requires verification against the official standard.
- Final approval rests with the human writer.

</details>

## License

- [MIT](LICENSE) © 2026 Aarav Malani.
