# Contributing

## Edit the skills

- Edit the skill folders in this repository.
- Keep the relative links between skills and references intact.
- Keep the `name` and `description` fields in each skill's frontmatter portable.
- Keep vendor-specific metadata optional.
- Put the consumer setup and usage instructions in [README.md](README.md). Put agent instructions in the skill files and their references.

## Validate changes

- To assess packaging, use the [Agent Skills specification](https://agentskills.io/specification) and its [reference validator](https://github.com/agentskills/agentskills/tree/main/skills-ref).

After you install the reference validator, run these commands:

```sh
skills-ref validate ./swe
skills-ref validate ./swe-scan
skills-ref validate ./swe-goal
```

- Test links and workflow scenarios with and without native goal tools.
- Test version-control discovery with an existing repository, a missing client, a team preference, and a user who declines adoption.
- Record the host and version before claiming tested support.
- Packaging tests alone do not establish agent behavior or compatibility.

## Documentation style

- Identify the intended audience before editing documentation.
- For human-facing text, use feature bullets, numbered procedures, and comparison tables.
- Prefer natural, complete sentences over the lowest word count.
- Keep articles and context when they help readers understand a sentence.
- Remove unnecessary repetition without making the text sound clipped or telegraphic.
- AI-facing instructions are exempt from human-facing style and verbosity constraints.
- Keep the detail, accuracy, and format that the AI consumer needs.
