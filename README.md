# AI Agent Workforce

A collection of reusable AI-agent skills for evaluating ideas, managing development work, and reviewing project decisions.

## Skills

| Skill | Purpose |
|---|---|
| **Advanced AI Courtroom Tribunal** | Evaluates ideas and project plans through specialist reviews, arguments, research, and a final verdict. |
| **MACA + OVERSEER 1.0** | Organizes development work using a hierarchical team and records project activity. It does not include MCF. |
| **MACA + MCF + OVERSEER 1.1** | Combines hierarchical development, independent review, decision-making, and activity recording. |

## Installation

1. Clone or download this repository.
2. Choose the skill you want to use from the `skills/` folder.
3. Copy its complete folder into your AI coding agent's supported skills directory.
4. Make sure `SKILL.md` remains inside the skill folder.
5. Restart or refresh your agent if required, then check that the skill is available.

For **Codex**, project-level skills can be placed in your project's `.agents/skills/` directory:

```text
YourProject/
└── .agents/
    └── skills/
        └── maca-overseer/
            └── SKILL.md
```

For other AI agents, use the skill or custom-instructions location supported by that platform. The exact installation method may differ.

## How to invoke

After installing a skill, ask your AI agent to use it by name.

**Courtroom Tribunal**

```text
Invoke Advanced AI Courtroom Tribunal.
Evaluate my project idea, identify its strengths and weaknesses,
review similar projects, and provide a reasoned verdict.

My idea: [Describe your idea]
```

**MACA + OVERSEER 1.0**

```text
Invoke MACA + OVERSEER.
Organize the development work, assign suitable tasks to available agents,
coordinate implementation and testing, and maintain the project activity records.

My task: [Describe what you want to build or fix]
```

**MACA + MCF + OVERSEER 1.1**

```text
Invoke MACA + MCF + OVERSEER.
Coordinate the development work, use independent reviews at important stages,
record decisions and project activity, and verify the completed work.

My task: [Describe your project or task]
```

## Important

Agent capabilities depend on the AI platform being used. These skills do not guarantee that the platform supports separate agents, parallel work, recursive delegation, or automatic activity logging. The agent should explain any limitations instead of claiming unsupported actions were performed.

## Repository structure

```text
.
├── README.md
├── docs/
└── skills/
    ├── advanced-ai-courtroom-tribunal-skill/
    ├── maca-overseer/
    └── maca-mcf-overseer/
```

See each skill's own `README.md` and `SKILL.md` for its instructions and supporting files.

## Contributing

Suggestions and improvements are welcome. Please preserve the purpose of each skill and document any changes to its behavior.

## License

The repository does not have one shared license. Check [LICENSES.md](LICENSES.md) for the licensing status of each skill before reusing or redistributing its files.
