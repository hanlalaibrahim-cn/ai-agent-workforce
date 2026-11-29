# Portability Guide

This package is an operating specification intended for Codex and other AI coding environments.

## Adaptation procedure

1. Read `SKILL.md`.
2. Identify the platform's native skill/instruction mechanism.
3. Identify agent spawning, delegation, concurrency, context isolation, and tool permissions.
4. Map roles to native agents or orchestration steps.
5. Map OVERSEER to passive event hooks, tool logs, or mandatory event reports.
6. Map independent engineering review reviewers to independent review agents where possible.
7. Record unsupported capabilities and fallbacks.
8. Run a small dry-run mission before using it on production code.

## Fallbacks

- No subagents: emulate roles sequentially with bounded task briefs and explicit handoffs.
- No recursive subagents: let the top-level orchestrator instantiate agents according to team leader plans.
- No independent contexts: mark review process independence as limited and use separate review passes.
- No event hooks: use structured event reports and available execution logs.
- No concurrent isolated workspaces: serialize shared-file changes.
- No persistent memory: use `.maca/` records as the canonical project state.

## Portability principle

Never claim a platform has a capability because this skill describes it. The runtime capability audit determines what can actually be executed.
