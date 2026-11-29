# MACA + MCF + OVERSEER

A portable AI coding-agent skill for autonomous hierarchical teamwork, independent courtroom governance, and durable operational recordkeeping.

## Install in Codex

1. Extract this ZIP.
2. Copy the `maca-mcf-overseer` folder into the repository's `.agents/skills/` directory, or into the user-level skills directory supported by your Codex installation.
3. Ensure the folder contains `SKILL.md` at its root.
4. Start Codex in the target repository and ask it to use the `maca-mcf-overseer` skill for a substantial task.
5. Review the generated `.maca/` records and confirm runtime capabilities before trusting claims of parallel execution.

Typical repository layout:

```text
your-project/
  .agents/
    skills/
      maca-mcf-overseer/
        SKILL.md
        docs/
        templates/
        diagrams/
```

Skill discovery and subagent capabilities can vary by Codex version and configuration. Check the current Codex documentation and runtime settings. This package is an operating specification, not a guarantee that every runtime supports every feature.

## Use with other AI coding agents

Provide the extracted folder to the other AI environment as a project instruction/skill, then ask it to:
- Read `SKILL.md` and the relevant docs.
- Map MACA roles to its actual agent capabilities.
- Report unsupported capabilities.
- Use a safe fallback rather than pretending unavailable features exist.

## Three pillars

- MACA executes through autonomous departments and recursive teams.
- MCF independently examines and adjudicates important work.
- OVERSEER passively records observable events.

## Optimized recommendations

This revision includes a mandatory execution-mode selector (Lightweight / Standard / High Assurance), bounded context packets, positive-value parallelism checks, canonical shared knowledge, event-driven OVERSEER logging, a review ladder for MCF, explicit agent shutdown, and a measurement plan for testing token/time/quality trade-offs. See `docs/RESOURCE_EFFICIENCY.md` and `docs/OPTIMIZATION_CHECKLIST.md`.

## Included

- `SKILL.md`: main skill entrypoint.
- `docs/`: architecture, operating, governance, logging, resource, portability and safety specifications.
- `templates/`: mission, task, handoff, event and courtroom record templates.
- `diagrams/`: Mermaid architecture and workflow diagrams.

## Important limitations

- Token usage depends on model, context size, tool calls, agent count, retries, and platform billing. More agents do not automatically mean better results.
- A passive observer can only record events the runtime exposes or agents report.
- Recursive agent spawning and parallel work depend on the host platform.
- Human approval and safety constraints remain in force.
