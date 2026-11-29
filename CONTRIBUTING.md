# Contributing

Thanks for considering a contribution.

## Before making changes

1. Identify which skill package the change belongs to.
2. Read that package's `SKILL.md` and supporting documentation.
3. Preserve the package's intended scope. In particular, keep the MCF-free MACA + OVERSEER edition distinct from the MCF-integrated edition.
4. Avoid silently changing role authority, approval boundaries, safety constraints, or logging semantics.

## Pull request expectations

Include:

- The problem the change addresses.
- The exact package and files changed.
- Any behavior or workflow changes.
- Compatibility implications for host runtimes.
- Updated examples, templates, diagrams, or version metadata where applicable.
- A note distinguishing verified runtime behavior from proposed instructions or simulated roles.

## Quality checklist

- [ ] `SKILL.md` frontmatter remains valid and the skill name is unique.
- [ ] Internal links and referenced files exist.
- [ ] Mermaid diagrams render and match the written workflow.
- [ ] Examples do not claim unperformed tool calls, tests, or agent execution.
- [ ] Security, human-approval, and capability limitations remain explicit.
- [ ] Version and changelog are updated when behavior changes.
- [ ] Licensing implications are addressed; do not copy a license between packages without authorization.

## Reporting issues

Please include the package name, host platform/model if relevant, expected behavior, actual behavior, and a minimal reproducible example. Remove secrets, credentials, private data, and sensitive project information before posting logs.
