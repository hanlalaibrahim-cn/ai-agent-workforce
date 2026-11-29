# Operating Protocol

## Phase 0 — Runtime and repository reconnaissance

Inspect:
- Repository instructions and project documentation.
- Git status, branch, uncommitted user changes.
- Build/test commands and supported platforms.
- Runtime agent/subagent capabilities and limits.
- Tool access, workspace isolation, concurrency and approval requirements.

Write discovered capabilities to `.maca/config/runtime_capabilities.md`. Do not infer unsupported features.

## Phase 1 — Mission definition

Captain establishes:
- Objective.
- Scope and exclusions.
- Acceptance criteria.
- Constraints and compatibility requirements.
- Risk level.
- Required approvals.
- Milestones and completion criteria.

Create mission brief and unique IDs.

## Phase 2 — Planning

Manager creates:
- Work breakdown structure.
- Dependency graph.
- Critical path.
- Department assignments.
- Integration points.
- Risk register.
- Review gates.

Resource Allocator proposes the smallest effective workforce.

## Phase 3 — Autonomous team formation

Each department leader:
1. Understands its assigned outcome.
2. Breaks it into independently deliverable tasks.
3. Identifies dependencies and shared-file risks.
4. Chooses agents by demonstrated capability.
5. Creates subordinate teams only when justified.
6. Assigns file/module ownership.
7. Defines acceptance criteria and handoff format.
8. Reports its plan to Manager and records the event.

Team leaders do not need Captain approval for ordinary internal delegation.

## Phase 4 — Execution

Agents:
- Work only within task scope.
- Use assigned tools and permissions.
- Report blockers early.
- Keep changes focused.
- Run relevant tests.
- Return evidence and known limitations.

Leaders monitor, rebalance, replace, or stop agents as needed.

## Phase 5 — Continuous governance

Trigger focused independent engineering review review for:
- Material architecture decisions.
- Security-sensitive changes.
- Disputed research claims.
- Significant scope deviations.
- Major team handoffs.
- Persistent test failures.
- High-risk dependency or deployment changes.

## Phase 6 — Milestone hearings

Possible gates:
1. Requirements and architecture.
2. Implementation readiness.
3. Integration readiness.
4. Release readiness.

Do not force unnecessary hearings for trivial work.

## Phase 7 — Integration and validation

Integration Lead:
- Checks contracts and ownership.
- Integrates isolated work.
- Resolves conflicts transparently.
- Runs build and test suites.
- Checks regressions and compatibility.
- Records unresolved issues.

## Phase 8 — Completion

Captain receives:
- Outcome against acceptance criteria.
- Changed files and key design decisions.
- Tests and results.
- Courtroom review outcomes.
- Remaining risks.
- OVERSEER record locations.
- Any work not completed.

## Escalation

Escalate when:
- Mission scope or acceptance criteria must change.
- A safety or permission boundary is reached.
- Material cost/resource limits are exceeded.
- A critical dependency is unavailable.
- Teams cannot resolve a conflict.
- independent engineering review rejects or remands a material deliverable.
- Evidence is insufficient for a high-risk decision.
