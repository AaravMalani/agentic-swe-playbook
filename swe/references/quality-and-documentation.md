# Documentation and maintainability

## Write for the audience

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
