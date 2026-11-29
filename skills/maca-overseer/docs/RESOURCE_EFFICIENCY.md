\
# Resource and Token Efficiency — Optimized Operating Policy

## Objective

Maximize verified engineering value per unit of token, time, tool usage, and cost. Minimize unnecessary context duplication and coordination overhead without weakening safety, correctness, or required governance.

This document contains design hypotheses and operating rules, not benchmark guarantees.

## 1. Select an execution mode before spawning agents

| Mode | Use when | Suggested organization | Governance |
|---|---|---|---|
| Lightweight | Small, isolated fix; simple question; one or two files | One agent, optionally one reviewer | Basic verification; log key events |
| Standard | Multi-file feature; moderate dependencies; several specialties | Manager plus only relevant department teams | Continuous focused reviews; milestone review where meaningful |
| High Assurance | Security-sensitive, architectural, release-critical, broad refactor, or high-impact change | Multiple independent specialist teams and dedicated QA/security | Continuous independent engineering review oversight plus formal milestone hearings and independent jury when runtime supports it |

The mode is a policy choice, not a fixed agent count. Scale within the selected mode based on actual task decomposition.

## 2. Spawn agents only when parallelism has positive expected value

Before spawning an agent, ask:
- Is there a distinct deliverable?
- Can it proceed independently?
- Does it require a different specialization?
- Is the expected time or quality gain greater than context, handoff, and integration costs?
- Can file ownership be separated?

Do not spawn an agent for a task that is faster and safer to complete directly. Avoid multiple agents researching the same question unless independent confirmation is explicitly valuable.

## 3. Context packet design

Every agent receives a bounded packet containing:
1. Mission and task IDs.
2. A concise objective and acceptance criteria.
3. Relevant project conventions and architecture summary.
4. Exact relevant files, symbols, interfaces, or evidence references.
5. Dependencies and ownership boundaries.
6. Constraints, risks, and required tests.
7. Expected handoff format.

Do not give every agent the full transcript or repository by default. Agents may request additional context with a reason. The Manager or team leader supplies only the additional material needed.

## 4. Canonical knowledge, not repeated rediscovery

Maintain a small canonical project knowledge set:
- `mission_brief.md`
- `architecture_summary.md` or existing architecture docs
- `decision_log.md`
- `task_graph.md`
- `runtime_capabilities.md`

Store verified research and decisions once. Handoffs link to these records and add only new findings. Do not copy large documents into every agent prompt.

## 5. Dynamic workforce controls

- Start with the smallest viable workforce.
- Add specialists when new independent workstreams or risk areas are discovered.
- Increase concurrency only when tasks do not contend for the same files or resources.
- Rebalance when an agent is overloaded or blocked.
- Stop agents as soon as their assigned deliverable is complete.
- Do not keep idle agents alive just in case.
- Prefer one team leader coordinating several bounded tasks over many agents independently exploring the same code.
- When recursive delegation is unsupported by the host, have the top-level orchestrator instantiate agents according to the team leader's plan.

## 6. Courtroom cost controls without weakening governance

Use a review ladder:
1. **Local verification:** the producing agent runs relevant checks and supplies evidence.
2. **Focused independent review:** one or more specialists examine the highest-risk aspects.
3. **Formal independent engineering review hearing:** use for designated milestones, high-risk decisions, unresolved disputes, security-sensitive changes, and release readiness.

Continuous oversight means review is triggered by meaningful events; it does not mean every keystroke is sent to a full review process.

For a formal high-assurance hearing, preserve the established independent engineering review structure. Use ten independent jury reviewers only when the runtime can actually support ten meaningful independent assessments. Otherwise disclose the actual number. Never fabricate votes.

## 7. OVERSEER efficiency and fidelity

- Prefer native event hooks or structured event callbacks when available.
- Otherwise require concise event reports from agents and capture available tool/file/test logs.
- Record each event once, with IDs and source labels.
- Keep `MASTER_LOG.md` as a compact index; put detailed event records in session logs.
- Link to diffs, test reports, and artifacts instead of copying their contents.
- Summarize completed sessions once; do not repeatedly summarize the full historical log.
- Query relevant event IDs or time windows when investigating.
- Clearly mark unobserved activity. Do not infer that an action occurred merely because it was requested.

OVERSEER remains non-interventionist. Efficiency does not grant it permission to direct work or suppress events.

## 8. Integration and file-conflict controls

- Define file/module ownership before parallel edits.
- Prefer isolated branches/worktrees when supported.
- If workspace is shared, serialize overlapping file edits.
- Agree interfaces before independent components are implemented.
- Integrate in small batches and run targeted tests after each batch.
- Run full regression at appropriate milestones, not after every trivial edit.
- Record merge conflicts and rework as cost signals for future allocation.

## 9. Retry and failure policy

- Retry only when a specific correction or new evidence makes success more likely.
- Avoid repeating identical failed prompts or commands.
- After repeated failure, stop the attempt, capture evidence, and escalate to the leader.
- Reassign only after preserving the failed attempt's findings.
- Keep failure logs concise and link to full traces where safe.

## 10. Measurement and hypothesis testing

For comparable tasks, measure:
- Total tokens across all agents, if exposed by the runtime.
- Tokens or context consumed per agent, if exposed.
- Elapsed wall-clock time.
- Tool calls and test runs.
- Defects found after integration.
- Rework and merge conflicts.
- Acceptance criteria achieved.
- Human interventions.
- independent engineering review and OVERSEER overhead.

Compare against a single-agent baseline on tasks of similar scope. If token metrics are unavailable, report that and use observable proxies; do not invent token counts.

### Hypotheses

- Per-agent context load may decrease because responsibilities are bounded.
- Total token consumption will often increase, especially on small tasks, due to multiple contexts and handoffs.
- Elapsed time may decrease on separable parallel work but increase when coordination dominates.
- Independent QA and independent engineering review review may catch more defects, but agreement among agents is not proof of correctness.
- OVERSEER improves traceability, while its cost can remain modest if event-driven and concise.
- The best configuration is task-dependent; no fixed number of agents is optimal for every project.

### Evaluation experiment

Run three comparable tasks in each configuration:
A. Single-agent baseline.
B. MACA with targeted QA.
C. MACA + independent engineering review + OVERSEER.

Record scope, difficulty, acceptance criteria, total token usage if available, elapsed time, defects, rework, test outcomes, and quality review. Use repeated trials where feasible. Avoid drawing conclusions from one task.

## 11. Default recommendation

- Small change: Lightweight.
- Multi-file feature: Standard.
- High-risk or release-critical change: High Assurance.
- Always use bounded context packets, explicit file ownership, structured handoffs, and event-driven OVERSEER logging.
- Let the Resource Allocator revise the mode if risk or complexity changes during execution.
