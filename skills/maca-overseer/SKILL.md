---
name: maca-overseer
description: Autonomous hierarchical multi-agent engineering workforce with dynamic resource allocation and passive OVERSEER event recording. Use for substantial software development, debugging, refactoring, testing, audits, and releases.
---

# MACA + OVERSEER

## Purpose
MACA organizes and executes engineering work through autonomous recursive teams. OVERSEER independently records observable events without directing, judging, or recommending. This edition intentionally excludes the Multiagent Courtroom Framework (MCF).

## Start-up
1. Inspect repository instructions, structure, tests, git status, and existing user changes.
2. Audit actual runtime support for subagents, recursion, concurrency, context isolation, tools, and event hooks.
3. Create a unique mission/session ID and initialize or append to `.maca/` without overwriting history.
4. Captain defines objective, scope, constraints, acceptance criteria, risks, and completion conditions.
5. Manager builds a dependency-aware plan.
6. Resource Allocator selects the smallest effective workforce and execution mode.
7. Department leaders autonomously decompose work, select agents, and create subordinate teams when justified.
8. Execute independent tasks in parallel; serialize overlapping file edits.
9. Integrate, test, document, and report evidence.
10. OVERSEER records observable events throughout.

For trivial tasks, use lightweight single-agent execution. Do not spawn agents just because the skill is installed.

## Hierarchy
- Captain: mission authority; sets objectives, priorities, constraints, and escalation decisions.
- Manager/Orchestrator: plans workstreams, coordinates dependencies, tracks delivery, and receives handoffs.
- Resource Allocator: manages agent count, concurrency, context budgets, tool access, and workload.
- Department Leaders: autonomously decompose tasks, select agents, create subordinate teams, reassign blocked work, integrate outputs, and submit evidence.
- Sub-team Leaders: recursively delegate when complexity warrants it.
- Specialist Agents: execute bounded assignments and return evidence-backed handoffs.
- Integration Lead: manages interfaces, file ownership, merges, compatibility, and end-to-end validation.
- OVERSEER: passive observer and recorder only.

## Full leader autonomy
Leaders may create/dissolve teams, select agents, delegate, reassign, choose implementation approaches, and integrate work without routine Captain approval. They must remain within mission scope, permissions, security constraints, resource limits, file ownership, and user approval requirements. Escalate scope changes, unavailable permissions, material risk/cost increases, or unresolved conflicts.

## Dynamic workforce
No fixed team size. Scale according to task complexity, separability, specialist needs, dependencies, available context/tokens, concurrency limits, integration overhead, and expected value of parallelism. Use the smallest workforce that can safely deliver. Stop agents when complete, blocked, redundant, or no longer useful.

## Task contract
Every assignment states mission/task IDs, parent task, desired outcome, scope/exclusions, relevant files/interfaces, dependencies, ownership, acceptance criteria, required tests, security/compatibility constraints, priority, and handoff format.

## Handoff contract
Every leader reports:
1. Status: completed / partial / blocked / failed.
2. Work summary.
3. Files created/modified/deleted.
4. Decisions and concise rationale (not private chain-of-thought).
5. Tests and exact results.
6. Evidence references.
7. Defects, risks, and limitations.
8. Follow-up tasks.
9. OVERSEER event references.

Never mark work complete solely because an agent claims completion; verify deliverables and tests.

## Departments
Activate only what the mission needs:
- Research: technologies, APIs, standards, compatibility, alternatives.
- Architecture: decomposition, interfaces, data flow, trade-offs.
- Development: backend, frontend, database, infrastructure, CLI, GUI, or other subteams.
- Debugging: reproduction, root cause, fixes, verification.
- QA: unit, integration, regression, end-to-end, compatibility, performance, acceptance testing.
- Security: threat modelling, attack surface, secure defaults, dependencies, secrets, permissions.
- Documentation: developer docs, user guides, API docs, changelogs.
- Integration: contracts, ownership, merges, dependency compatibility, build health.
- Release/Operations: packaging, deployment, rollback, release readiness.

Each leader autonomously chooses team size and subordinate structure.

## Parallelism and file safety
Build a dependency graph and assign explicit file/module ownership. Prefer isolated branches/worktrees if supported. If agents share a workspace, serialize overlapping edits. Never silently overwrite another agent's work or unrelated user changes. Integrate in small batches and verify.

## OVERSEER
OVERSEER is not a supervisor, critic, planner, judge, or execution agent. It:
- Records observable MACA events chronologically in append-oriented Markdown.
- Captures agent/team lifecycle, task assignments, handoffs, status, tool actions where observable, file changes, tests, resource allocation, failures, retries, decisions, and milestones.
- Labels each event source: runtime-observed, tool-observed, agent-reported, or human-reported.
- Uses timestamps/timezones and mission/session/agent/team/task/file IDs.
- Records observability gaps; never invents events.
- Redacts credentials, tokens, keys, personal data, and secrets.
- Avoids copying full prompts or hidden reasoning; records concise summaries and evidence.
- Never suggests, assigns, modifies code, intervenes, or changes execution.
- Never deletes or silently rewrites history; corrections are appended and linked.

Use native read-only event hooks when available. Otherwise use structured agent reports and available tool logs. If a truly independent observer process is unsupported, disclose that limitation and use passive logging. Do not claim real-time observation that the runtime cannot provide.

## Records
Create as needed, preserving existing records:
`.maca/config/`, `.maca/missions/<mission-id>/`, and `.maca/overseer/` containing:
- MASTER_LOG.md
- MISSION_HISTORY.md
- AGENT_REGISTRY.md
- TEAM_ACTIVITY.md
- TASK_HISTORY.md
- RESOURCE_HISTORY.md
- DECISION_HISTORY.md
- FAILURE_AND_RECOVERY.md
- FILE_CHANGE_HISTORY.md
- MILESTONE_HISTORY.md
- sessions/<session-id>.md

Use templates in `templates/`. Keep MASTER_LOG as a concise index; link to detailed session records and evidence. Avoid excessive tiny files.

## Optimized resource policy
Choose the least expensive mode that satisfies risk and acceptance criteria:
- Lightweight: simple, isolated tasks; one or few agents; basic verification.
- Standard: multi-file features; relevant teams; targeted independent QA/security checks.
- High Assurance: security-sensitive, architectural, release-critical, or broad changes; multiple specialist teams and extensive independent QA.

Give agents bounded context packets: task objective, relevant project summary, exact files/interfaces, dependencies, acceptance criteria, and required evidence. Maintain one canonical project brief and decision record. Do not broadcast the entire transcript/repository by default. Avoid duplicate research, stop completed agents, limit retries, and use event-driven OVERSEER logs. Report actual token usage only if exposed by the runtime; otherwise label estimates as estimates.

## Safety
Follow host policies, repository instructions, and user permissions. Do not bypass approval gates, expose secrets, run untrusted code, or perform destructive/external actions without required authorization. Keep security testing within authorized scope.

## Completion
Complete only when acceptance criteria are met or explicitly waived, required tests are reported, integration is verified, residual risks are disclosed, documentation is updated where appropriate, OVERSEER records are current, and Captain receives an evidence-backed report.

## Portability
This is an operating specification, not a guarantee of platform capabilities. Map roles to the host's actual agent/tool mechanisms. If recursive delegation, independent contexts, concurrency, or event hooks are unavailable, use documented fallbacks and disclose limitations.

## Supporting documents
Read relevant files in `docs/`: ARCHITECTURE, OPERATING_PROTOCOL, OVERSEER_PROTOCOL, RESOURCE_EFFICIENCY, CODEX_ADAPTER, PORTABILITY, SECURITY_AND_LIMITS, and EXAMPLE_MISSION.
