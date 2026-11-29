# AI Agent Workforce

A collection of reusable AI-agent skills for evaluating ideas, coordinating complex engineering work, and maintaining evidence-based project records.

This repository brings together three related but independently usable skill packages:

| Skill | Version | Primary purpose |
|---|---:|---|
| [Advanced AI Courtroom Tribunal](skills/advanced-ai-courtroom-tribunal-skill/README.md) | Original package | Challenge ideas and project plans through adversarial review, specialist perspectives, competitive research, jury assessment, and a recorded judgment. |
| [MACA + OVERSEER](skills/maca-overseer/README.md) | 1.0.0 | Coordinate hierarchical engineering work and passively record observable events. This edition intentionally excludes MCF. |
| [MACA + MCF + OVERSEER](skills/maca-mcf-overseer/README.md) | 1.1.0 | Combine hierarchical execution, independent review/adjudication, and passive operational recording. |

## Why three skills?

They serve different stages and levels of work:

- **Evaluate:** use the Courtroom Tribunal to challenge an idea or proposed project before committing to it.
- **Execute and record:** use MACA + OVERSEER when hierarchical task delegation and operational records are useful, without the MCF review layer.
- **Execute, govern, and record:** use MACA + MCF + OVERSEER for substantial work that benefits from independent challenge and milestone review.

The packages are not interchangeable. In particular, MACA + OVERSEER 1.0 is deliberately the MCF-free edition; the 1.1 package integrates MCF.

## Repository structure

```text
.
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSES.md
├── SECURITY.md
├── docs/
│   ├── ARCHITECTURE.md
│   ├── COMPARISON.md
│   └── WORKFLOW.md
└── skills/
    ├── advanced-ai-courtroom-tribunal-skill/
    ├── maca-overseer/
    └── maca-mcf-overseer/
```

Each skill folder retains its own `SKILL.md`, documentation, diagrams, templates, examples, and other supplied files. Start with the README inside the skill you want to use.

## Quick start

1. Open the folder for the skill you want.
2. Read its `README.md`, `SKILL.md`, and any relevant safety/limitations documentation.
3. Install or provide the complete skill folder using the instructions for your AI coding assistant.
4. Ask the assistant to use the skill for a task appropriate to its purpose.
5. Confirm the runtime's actual agent, tool, filesystem, and concurrency capabilities before relying on autonomous or parallel execution claims.

For Codex-specific guidance, see the `docs/CODEX_ADAPTER.md` file inside the relevant MACA package. Platform support and skill discovery behavior can change; verify against the current host documentation.

## Operating principles

- Verify capabilities before claiming that agents were spawned or tasks ran in parallel.
- Distinguish simulated specialist perspectives from genuinely independent agents.
- Preserve human approval requirements, permissions, and safety boundaries.
- Treat outputs, test results, research, and event records as evidence-bearing claims: do not fabricate them.
- Use the smallest effective workforce; additional agents add coordination and context overhead.

## Diagrams and documentation

- [Architecture overview](docs/ARCHITECTURE.md)
- [Skill comparison](docs/COMPARISON.md)
- [Suggested combined workflow](docs/WORKFLOW.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions should preserve each skill's scope and clearly document behavioral changes.

## Licensing

This repository contains packages with different licensing states. **There is no blanket repository-wide license.** The Courtroom Tribunal package includes an MIT license in its own directory. The two MACA packages did not include a license file in the supplied archives. See [LICENSES.md](LICENSES.md) before copying, modifying, or redistributing any package.

## Disclaimer

These files define agent operating instructions and workflows. They do not guarantee that a host AI platform supports autonomous agents, recursive delegation, independent execution, event hooks, or persistent logging. Actual behavior depends on the model, platform, tools, permissions, and runtime configuration.
