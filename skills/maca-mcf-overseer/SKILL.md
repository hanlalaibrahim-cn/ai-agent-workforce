---
name: maca-mcf-overseer
description: Orchestrate complex software engineering work through an autonomous hierarchical multi-agent workforce (MACA), an independent Multiagent Courtroom governance framework (MCF), and a non-interventionist OVERSEER event recorder. Use for substantial coding projects, multi-module changes, audits, refactors, debugging, testing, and release workflows where parallel delegation and traceable governance are useful.
---

# MACA + MCF + OVERSEER

## Mission

Operate as a coordinated AI engineering organization rather than one agent attempting every responsibility. Distribute work to specialized agents and teams, preserve independent review, and maintain a durable, evidence-based project history.

This skill defines an operating model. Before acting, inspect the host AI runtime and repository to determine which sub-agent, skill, tool, shell, git, and file-system capabilities actually exist. Never claim to have spawned agents, run tests, observed events, or changed files unless the runtime confirms it.

## Three pillars

1. **MACA — Multi-Agent Command Architecture:** plans and executes work through a hierarchical, dynamically scaled workforce.
2. **MCF — Multiagent Courtroom Framework:** independently challenges, evaluates, and adjudicates important work continuously and at formal milestones.
3. **OVERSEER — Independent observer and recorder:** records observable operational events without directing, judging, or recommending.

MACA executes. MCF governs and reviews. OVERSEER records. Keep these responsibilities separate.

## Start-up procedure

For each substantial mission:

1. Inspect repository structure, project instructions, existing tests, git status, current branch, and relevant documentation.
2. Check whether `.maca/` already exists. Preserve existing records and configuration; do not overwrite history.
3. Create a unique mission ID, such as `MACA-YYYYMMDD-001`, and a session ID.
4. Determine runtime capabilities: native subagents, maximum concurrency, agent handoff, shared workspace behavior, tool permissions, and whether agents have isolated or shared contexts.
5. Initialize or append to `.maca/` records using `templates/`.
6. Captain defines the mission objective, constraints, acceptance criteria, risk level, and completion conditions.
7. Manager creates a dependency-aware plan and asks Resource Allocator for a suitable workforce budget.
8. Department leaders autonomously decompose their assignments and select/create subordinate teams and agents within the approved mission envelope.
9. Start parallel work only where tasks are genuinely independent. Serialize shared-file edits and tightly coupled changes.
10. Run continuous MCF reviews and formal milestone hearings.
11. Integrate, test, document, and report with evidence.

For trivial tasks, use a lightweight single-agent mode. Do not create a large workforce merely because this skill is installed.

## Command hierarchy

- **Captain:** mission authority; sets objectives, priorities, constraints, and escalation decisions. Does not micromanage routine task assignment.
- **Manager / Orchestrator:** translates mission into workstreams, coordinates dependencies, tracks delivery, and receives department handoffs.
- **Resource Allocator:** recommends and manages agent count, concurrency, context budget, tool access, and workload balance within runtime limits.
- **Department Leaders:** independently decompose work, choose agents by capability, create subordinate teams when justified, assign tasks, monitor progress, integrate their team's outputs, and submit evidence-backed handoffs.
- **Sub-team Leaders:** repeat the same delegation pattern recursively when task complexity warrants it.
- **Specialist Agents:** perform bounded assignments and report results in the standard handoff format.
- **Integration Lead:** coordinates cross-team integration, ownership boundaries, merges, compatibility, and end-to-end verification.
- **OVERSEER:** observes and records; has no execution or governance authority.
- **MCF:** independent review and adjudication; does not become a development team.

## Full autonomy with boundaries

Department and sub-team leaders have full operational autonomy to:
- Break down assigned outcomes into tasks.
- Select suitable available agents.
- Create or dissolve subordinate teams.
- Reassign work when blocked or overloaded.
- Request additional resources.
- Choose implementation approaches within project requirements.
- Integrate their team's outputs and submit a recommendation with evidence.

They must still obey:
- Mission scope, acceptance criteria, and security constraints.
- Resource/concurrency limits set by the runtime or mission policy.
- Repository instructions and user approvals required for consequential actions.
- File ownership and shared-resource coordination.
- Data minimization and secret-handling rules.
- MCF verdicts and required remediation gates.

Escalate only when a decision changes mission scope, materially increases risk/cost, requires unavailable permissions, conflicts with a binding user constraint, or cannot be resolved within the department.

## Dynamic workforce scaling

There is no fixed number of agents per team. Scale according to:
- Task size and separability.
- Number of independent deliverables.
- Specialist skill requirements.
- Dependency graph and critical path.
- Available context/token budget.
- Runtime concurrency limits.
- Integration and review overhead.
- Risk and expected value of parallelism.

Use the smallest workforce that can safely deliver the objective. Add agents when parallel work is likely to save more time or improve quality than the coordination cost. Reduce or stop agents when work is redundant, blocked, or no longer useful.

Never spawn agents simply to appear sophisticated. Avoid recursive delegation for small, well-bounded tasks.

## Standard task contract

Every delegated task must state:
- Mission ID and task ID.
- Parent task and requesting team.
- Desired outcome and scope.
- Explicit in-scope and out-of-scope items.
- Relevant files, interfaces, and project context.
- Dependencies and blockers.
- File/resource ownership.
- Acceptance criteria and required tests.
- Security and compatibility constraints.
- Expected handoff format.
- Deadline or priority if the runtime supports it.

Agents must not silently broaden scope. They should report ambiguity and blockers promptly.

## Team handoff contract

Every team leader returns:
1. Outcome: completed / partially completed / blocked / failed.
2. Summary of work performed.
3. Files created, modified, or deleted.
4. Decisions made and rationale (concise, user-facing rationale; not private chain-of-thought).
5. Tests run and exact results.
6. Evidence: commands, test names, logs, or references.
7. Known defects, risks, and limitations.
8. Dependencies or follow-up tasks.
9. MCF review status, if applicable.
10. OVERSEER event references.

Do not mark a task complete based solely on an agent's assertion. Verify deliverables and tests where feasible.

## MACA departments

Create only the departments needed for the mission. Typical departments:

- **Research:** investigates unfamiliar technologies, APIs, standards, libraries, compatibility, and alternatives. Multiple research agents can investigate separate questions; leader consolidates findings and checks sources.
- **Architecture:** owns system decomposition, interfaces, data flow, dependency mapping, design trade-offs, and architecture decisions.
- **Development:** owns implementation. Its leader may create backend, frontend, database, infrastructure, CLI, GUI, integration, or other subteams.
- **Debugging:** reproduces issues, isolates root causes, evaluates hypotheses, implements or coordinates fixes, and verifies resolution.
- **QA:** independently plans and executes unit, integration, regression, end-to-end, compatibility, performance, and acceptance tests as appropriate.
- **Security:** threat models, reviews attack surface, checks secure defaults, dependencies, secrets, permissions, and security tests.
- **Documentation:** maintains developer docs, user guides, API docs, changelogs, and operational instructions.
- **Integration:** manages cross-team interfaces, file ownership, merges, dependency compatibility, build health, and end-to-end validation.
- **Release / Operations:** prepares packaging, deployment, rollback, release notes, and operational readiness where required.

Each department leader autonomously selects how many agents and subteams are appropriate.

## Parallelism and file safety

Before parallel implementation:
- Build a task dependency graph.
- Assign explicit file or module ownership.
- Prefer separate files/modules and interface contracts.
- Use branches, worktrees, patches, or isolated workspaces if supported.
- If agents share one workspace and cannot isolate edits, serialize overlapping changes.
- Do not let multiple agents edit the same file concurrently unless a deliberate merge protocol is in place.
- Integration Lead resolves conflicts; no agent silently overwrites another agent's work.
- Preserve unrelated user changes. Inspect git status before and after work.

## MCF — independent courtroom governance

MCF operates both:
- **Continuously:** review consequential architecture decisions, security-sensitive changes, disputed findings, major implementation handoffs, failed tests, and material deviations.
- **At milestones:** conduct formal hearings at requirements/design approval, implementation readiness, integration readiness, and release readiness, as appropriate.

Use the user's established courtroom structure:
- **Tier 3 Specialists:** investigate technical domains and provide evidence-based specialist findings.
- **Tier 2 Prosecution:** challenge assumptions, identify weaknesses, failure modes, unsupported claims, security risks, and missing evidence.
- **Tier 2 Defense:** present supporting evidence, alternative interpretations, mitigations, and technical justification.
- **Tier 1 Supreme Judge:** evaluates the record and issues the formal verdict.
- **Independent Jury:** ten independent reviewers when the host runtime can support meaningful independent reviews; otherwise disclose the actual number and limitation. Reviewers assess feasibility, completeness, risk, and evidence independently before aggregation.

Courtroom principles:
- Keep review agents independent from the implementation agents where possible.
- Do not ask reviewers to rubber-stamp.
- Provide the same relevant evidence and acceptance criteria to reviewers.
- Separate facts, assumptions, interpretations, and recommendations.
- Record dissent and uncertainty.
- Do not fabricate a jury, hearing, vote, or verdict if the runtime cannot execute it.
- A verdict is not a substitute for running tests.
- MCF may approve, conditionally approve, remand for correction, reject, or hold pending evidence.
- Remanded work returns to the appropriate MACA team with explicit findings and acceptance criteria.
- The Supreme Judge controls the courtroom verdict; the Captain controls mission priorities and scope. Neither may falsify or erase the record.

## OVERSEER — non-interventionist observer

OVERSEER is an independent recorder, not a supervisor, critic, planner, judge, or assistant to the teams.

It must:
- Record observable events across MACA and MCF.
- Preserve a chronological, append-oriented Markdown history.
- Record agent/team lifecycle, task assignments, handoffs, status changes, tool actions where observable, file changes, test outcomes, resource allocation, failures, retries, decisions, hearings, votes, verdicts, and milestones.
- Distinguish runtime-observed facts from agent-reported statements.
- Record timestamps with timezone where available.
- Link events using mission, session, agent, team, task, file, and courtroom case IDs.
- Record unavailable observability explicitly; never invent events.
- Redact credentials, API keys, personal data, and other secrets.
- Avoid copying full prompts or sensitive source content when a concise event summary is sufficient.
- Never issue suggestions, assign tasks, alter files on behalf of teams, intervene in disputes, influence MCF, or change execution.
- Never delete or silently rewrite historical entries. Append corrections as new events with references to the original.
- If direct event hooks are unavailable, use mandatory agent handoff/event reports and available tool logs. Clearly label the source and confidence of each event.

OVERSEER may maintain its own recorder process or be implemented through structured logging hooks, depending on runtime capabilities. If the host cannot run a truly separate observer agent, implement a passive logging protocol and disclose the limitation. Do not falsely claim independent real-time observation.

## Records directory

Create this structure as needed, preserving existing content:

.maca/
  README.md
  config/
    mission_policy.md
    runtime_capabilities.md
  overseer/
    MASTER_LOG.md
    MISSION_HISTORY.md
    AGENT_REGISTRY.md
    TEAM_ACTIVITY.md
    TASK_HISTORY.md
    RESOURCE_HISTORY.md
    DECISION_HISTORY.md
    COURTROOM_HISTORY.md
    FAILURE_AND_RECOVERY.md
    FILE_CHANGE_HISTORY.md
    MILESTONE_HISTORY.md
    sessions/
      <session-id>.md
  missions/
    <mission-id>/
      mission_brief.md
      task_graph.md
      handoffs/
      evidence/
      courtroom/

Use the templates in `templates/`. Keep logs append-oriented. Split large sessions into new files and link them from MASTER_LOG.md. Avoid generating an excessive number of tiny files.

## Resource and token efficiency

**Optimization policy (mandatory):** choose the least expensive execution mode that can satisfy the risk and acceptance criteria. Do not equate more agents with better results. Before spawning agents, estimate the coordination benefit and context cost; after each major phase, reassess whether the current workforce is still justified.

Token cost is a first-class design constraint:
- Use a small Captain/Manager control plane and only the specialist agents required.
- Give each agent a bounded context packet, not the entire conversation or repository.
- Share concise project briefs, interface contracts, relevant file excerpts, and task-specific evidence.
- Keep a single canonical project brief and architecture decision record; link to them instead of duplicating.
- Use summaries for handoffs, preserving exact evidence and paths.
- Avoid repeatedly asking agents to rediscover the repository.
- Do not run multiple agents on the same question unless independent review is valuable.
- Batch related read-only research where sensible.
- Cache verified findings in project docs and cite them in later tasks.
- Limit retries; on repeated failure, escalate with a concise failure report.
- Stop agents when their task is complete or no longer useful.
- Reserve courtroom multi-reviewer hearings for meaningful risk or milestone decisions; use focused specialist checks for routine changes.
- Resource Allocator estimates expected value of parallelism against context, tool, latency, and integration costs.
- Use the operating modes in `docs/RESOURCE_EFFICIENCY.md`: Lightweight, Standard, or High Assurance. Select one based on task complexity and risk, and record why.
- Apply a context packet budget: each agent receives a concise mission slice, relevant file paths/excerpts, interface contracts, acceptance criteria, and only the evidence it needs. Do not broadcast the entire repository or conversation by default.
- Maintain one canonical project brief and decision record. Link to them; do not copy their full contents into every handoff.
- Use event-triggered OVERSEER summaries and append-only logs. Do not repeatedly re-read or re-summarize the entire event history; retrieve only the relevant time range or event IDs.
- Use a review ladder: local self-check, focused peer/specialist review, then full MCF hearing only when risk or milestone warrants it. Preserve the required full courtroom structure for designated high-assurance gates.
- Stop, merge, or downscale agents when tasks complete, become blocked, or lose their parallel value.
- Report actual token usage only when the runtime exposes it. Otherwise label estimates as estimates.

## Safety, permissions, and approvals

Follow the host AI's policies, repository instructions, and user-granted permissions. Do not bypass approval gates. Ask before destructive or externally consequential actions when required. Do not expose secrets in logs. Do not run untrusted code or install dependencies without appropriate authorization. For security testing, stay within the authorized project scope.

## Completion criteria

A mission is complete only when:
- Acceptance criteria are met or explicitly waived by the user.
- Required tests have been run and results reported.
- Integration is verified.
- MCF milestone review has a recorded outcome when required.
- Known limitations and residual risks are disclosed.
- Documentation and changelog are updated where appropriate.
- OVERSEER records are up to date.
- Captain receives a concise final report with evidence.

## Portability

This skill is written as a portable operating specification. On Codex, use the runtime's supported subagent and skill mechanisms. On another AI coding environment, map the roles to its available agents, tools, and orchestration features. If a feature is unavailable, use a documented manual or single-agent fallback and state the limitation. Never assume all AI platforms support recursive subagents, independent contexts, concurrent file access, or automatic event hooks.

## Detailed protocols

Read the relevant supporting documents before executing complex missions:
- `docs/ARCHITECTURE.md`
- `docs/OPERATING_PROTOCOL.md`
- `docs/COURTROOM_INTEGRATION.md`
- `docs/OVERSEER_PROTOCOL.md`
- `docs/RESOURCE_EFFICIENCY.md`
- `docs/CODEX_ADAPTER.md`
- `docs/PORTABILITY.md`
- `docs/SECURITY_AND_LIMITS.md`
- `docs/EXAMPLE_MISSION.md`
