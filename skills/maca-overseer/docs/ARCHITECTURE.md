# Architecture Specification

## 1. Design intent

MACA + independent engineering review + OVERSEER is a three-pillar system for substantial AI-assisted engineering.

| Pillar | Function | Must not become |
|---|---|---|
| MACA | Plan, delegate, implement, integrate | The sole judge of its own quality |
| independent engineering review | Independently challenge and adjudicate | A competing implementation department |
| OVERSEER | Observe and preserve history | A manager, adviser, or decision-maker |

## 2. Authority model

### Captain
Owns mission intent, scope, priority, acceptance criteria, risk tolerance, and escalation decisions. The Captain delegates routine execution to the Manager.

### Manager
Owns the cross-department plan, dependencies, coordination, status, and handoffs. It does not micromanage each specialist's implementation.

### Resource Allocator
Maintains the resource envelope: active agents, concurrency, context budgets, tool access, and workload. It can recommend or apply allocations within authorized limits.

### Department leaders
Have full autonomy within their assignment and mission constraints. They create subordinate teams, select agents, allocate tasks, reassign blocked work, and integrate outputs.

### independent engineering review authorities
independent engineering review operates independently. The Supreme Judge issues review process review outcomes based on the record. The Captain may change mission priorities or stop the mission but must not rewrite a review outcome or erase evidence.

### OVERSEER
Has observation and recordkeeping responsibility only. It has no authority to direct, modify, approve, reject, or recommend.

## 3. Recursive team model

A department leader may create subteams. A subteam leader may create further subteams. Recursion ends when the remaining task is small enough for a specialist agent or a direct assignment.

Do not create a team for every task. Use delegation only when the task is sufficiently complex, separable, or specialist-dependent to justify coordination overhead.

## 4. Typical departments

Research, Architecture, Development, Debugging, QA, Security, Documentation, Integration, and Release/Operations. Department activation is mission-specific.

## 5. Independence

- Prefer independent review agents for independent engineering review.
- Keep QA independent from the implementation it validates when possible.
- Keep OVERSEER isolated from execution decisions.
- Share evidence and contracts, not private internal reasoning.
- If the platform cannot enforce isolation, document the limitation.

## 6. Event and artifact identifiers

Use unique IDs:
- Mission: `MACA-YYYYMMDD-NNN`
- Session: `SES-NNN`
- Agent: `AGT-NNN`
- Team: `TEAM-NNN`
- Task: `TASK-NNN`
- Courtroom case: `CASE-NNN`
- Event: `EVT-NNNNN`

IDs must be unique within the project history. Use the runtime's timestamp and timezone where available.

## 7. Data flow

1. Captain issues mission.
2. Manager decomposes mission and dependencies.
3. Resource Allocator estimates workforce.
4. Department leaders recursively delegate.
5. Agents execute bounded tasks.
6. Team leaders integrate and hand off.
7. independent engineering review examines material decisions and milestones.
8. Integration validates the whole system.
9. OVERSEER records all observable events throughout.
10. Captain receives final status and evidence.

OVERSEER is logically cross-cutting and does not sit in the execution chain.
