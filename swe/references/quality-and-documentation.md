# Documentation and maintainability

## Identify the audience first

Classify documentation as human-facing, AI-facing, or mixed before applying style rules. Human-facing audiences include end users, developers consuming an API, and maintainers reading explanatory documentation. AI-facing material includes agent instructions, skill procedures, harness context, and machine-consumed records.

The human-facing presentation rules below do not apply to AI-facing documentation. In particular, AI-facing documentation has no human-facing brevity, verbosity, reading-level, sentence-length, bullet-list, or visual-format requirement. Use as much detail and structure as the agent or harness needs. Preserve factual accuracy, consistent instructions, and any format or schema that its consumer requires. Do not shorten an AI instruction or remove an operational constraint merely to make it skim like a README.

For mixed audiences, separate or label the sections and apply the human-facing constraints only to the human-facing sections. An API reference intended for developers is human-facing even when agents can also read it.

## Make human-facing documentation skimmable

- Use short, descriptive headings so readers can find the task or feature they need.
- Present features and explanations as concise bullet points, with one main point per bullet.
- Prefer natural, complete sentences over the fewest words. A slightly longer sentence can be clearer or easier to read without becoming verbose. Keep necessary articles, connective words, and context; do not make prose clipped or telegraphic merely to shorten it.
- Use numbered steps when order matters, with one action per step.
- Use tables for comparisons or mappings that are easier to scan side by side.
- Start a feature bullet with its user-visible purpose or benefit. Put implementation details in maintainer material.
- Put copyable commands and examples in labelled code fences. Keep necessary conditions and limitations next to the action they affect.
- Keep formatting light and accessible. Avoid deep nesting, decorative noise, and long blocks of prose.

## Write human-facing text for its audience

Use simple, precise English without dropping conditions, limitations, or failure behavior. Put the answer first, explain terms when needed, and keep examples runnable and relevant. Keep documentation consistent with the resulting behavior, including removals and migrations.

Separate these audiences where they exist, using the project's chosen structure:

| Audience | Needs | Appropriate content |
| --- | --- | --- |
| End user | Complete a task | Workflows, visible behavior, recovery steps, limitations |
| Developer as user/integrator | Consume an API, library, service, CLI, or extension | Contracts, setup, examples, compatibility, failures |
| Developer as maintainer | Change or operate the implementation | Structure, invariants, build/test process, design rationale, decision references |

One short document can serve a small project if its audience sections stay clear. Do not create three empty manuals. Internal file moves, refactors, and implementation tradeoffs belong in maintainer material; user-visible effects and necessary migration steps belong in consumer material. Link rather than duplicate substantial explanations.

Use the full conventions supported by the actual documentation toolchain. Write valid Markdown in Markdown documents, valid tags and supported prose markup in JSDoc/TSDoc, and the project's Javadoc, Python docstring, Rustdoc, or equivalent format elsewhere. Do not assume every Javadoc toolchain accepts Markdown or every Python project uses the same docstring style. Resolve ambiguity with the user and add the concise convention to the standard. Use applicable parameter, return, error, example, and cross-reference syntax where it communicates a contract; do not add empty or tautological tags just to fill a template. Validate links, examples, and rendering with available tooling when relevant.

## Document public contracts

A public-equivalent entity is intended for consumers beyond its owning module or package, regardless of its language keyword. This can include functions, types, components and their props, commands, endpoints, configuration, extension points, and protocols. An internal export is not automatically a consumer API; respect the agreed boundary.

Document purpose and observable contract before implementation details. The first paragraph of an API comment explains what the entity offers and when to use it. Put necessary implementation notes or decision references after the contract, clearly labelled when the format supports it.

Explain applicable units, valid ranges, defaults, nullability, invariants, side effects, errors, async/cancellation behavior, and examples to the degree callers need them. Do not expose internal detail that consumers cannot use to make a decision.

Omit prose only when the complete contract is extremely obvious from the name, signature, and established conventions, such as a trivial accessor with no hidden units, mutation, failure, or lifecycle behavior. Keep this exception concise in the coding standard. Do not scatter comments explaining that each getter was exempted. Update existing API documentation when changing the contract.

## Keep comments minimal and sufficient

First improve naming, structure, cohesion, and abstraction level. A comment is warranted when it supplies a necessary invariant, constraint, reason, workaround, or warning that readable code cannot communicate economically. Remove stale, misleading, commented-out, and code-narrating text. Minimal comments must still preserve non-obvious constraints and public contracts.

Keep durable architectural choices and alternatives in the project's agreed decision system rather than code comments. A short link to a decision is useful where maintainers need the constraint. Record implementation details only at the level where they matter, and do not turn every helper extraction into an architectural decision.
