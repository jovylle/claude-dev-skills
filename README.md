# claude-dev-skills

A collection of Claude Code skills for structured, spec-first development workflows.

## Skills

- **[discover](skills/discover/SKILL.md)** — Product discovery: expands a vision into a scored, starred list of candidate features via a short (≤5 question) interview, tracked in `.graph/discovery-log.yaml` so re-runs skip answered questions and rejected features. Repeatable as the product evolves. Run before `/dag`.
- **[dag](skills/dag/SKILL.md)** — Creates and maintains a project's Feature Dependency Graph (`.graph/feature-dag.yaml`): the features that exist, how they depend on each other, and the order they can be implemented in. Typically run after `/discover` and before `/feature`.
