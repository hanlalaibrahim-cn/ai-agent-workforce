# Codex Adapter Notes

## Goal

Map this portable architecture to the Codex features actually available in the installed version and configuration.

## Before execution

Inspect current Codex documentation and available runtime instructions for:
- Skills discovery and installation paths.
- Native subagent creation and delegation syntax.
- Agent role/instruction configuration.
- Concurrency limits.
- Workspace isolation or shared filesystem semantics.
- Tool and shell permissions.
- Agent lifecycle events and observability.
- Approval requirements.

Do not assume a particular subagent API, configuration filename, or maximum concurrency. These can change by version and environment.

## Recommended mapping

| MACA role | Codex mapping |
|---|---|
| Captain | Main Codex session / top-level orchestrator |
| Manager | Main session or dedicated planning subagent |
| Resource Allocator | Orchestrator policy component |
| Department Leader | Delegating subagent where supported; otherwise orchestrator-managed role |
| Specialist | Native subagent with focused instructions |
| independent engineering review reviewer | Separate review subagent with independent context where possible |
| OVERSEER | Read-only event recorder using available hooks/logs and structured agent reports |

## Implementation cautions

- A skill provides instructions and reusable procedures; it does not itself guarantee autonomous process creation.
- Native subagents may have restrictions on spawning further subagents. If recursive spawning is unsupported, the Manager or top-level orchestrator creates the next-level agents on behalf of the team leader while preserving that leader's decision authority.
- If all agents share one working tree, enforce file ownership and serialize conflicting edits.
- If the runtime cannot provide true independent contexts, disclose that independent engineering review independence is reduced.
- If no event stream exists, OVERSEER relies on structured reports and available tool logs; disclose observability gaps.
- Confirm all agent actions and test results rather than assuming a requested action succeeded.

## First-run checklist

1. Verify skill discovery.
2. Verify one test subagent can be created.
3. Verify task instructions and handoff return correctly.
4. Verify whether subagents can create subagents.
5. Verify shared or isolated workspace behavior.
6. Verify concurrency limits.
7. Verify event logging sources.
8. Record all findings in `.maca/config/runtime_capabilities.md`.
