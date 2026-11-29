# Example Mission: Add a Secure Authentication Module

## Mission brief

Objective: implement login, registration, password recovery, and session management.

Acceptance criteria:
- Requirements are clarified.
- Architecture and API contracts are documented.
- Secure password handling and session controls are implemented.
- Unit and integration tests pass.
- Security review findings are addressed or explicitly accepted.
- Documentation is updated.
- independent engineering review milestone review outcomes are recorded.
- OVERSEER records the observable lifecycle.

## Example delegation

Captain -> Manager:
- Define plan, risks, and milestones.

Manager -> Research Leader:
- Research framework-specific authentication patterns and current project conventions.

Manager -> Architecture Leader:
- Define API, data model, session lifecycle, and security boundaries.

Manager -> Development Leader:
- Implement approved interfaces.

Development Leader may create:
- Backend team: routes, services, validation.
- Database team: schema, migrations, persistence.
- Frontend team: forms, state, error handling.
- Integration subteam: connect components and contracts.

Manager -> Security Leader:
- Threat model, password/session review, dependency review.

Manager -> QA Leader:
- Functional, negative, regression, and integration testing.

## Courtroom

Continuous review:
- Architecture choices with security impact.
- Authentication/session implementation handoffs.
- Failed security or integration tests.

Milestone hearings:
- Design approval.
- Implementation readiness.
- Release readiness.

## Overseer

Record mission, team creation, assignments, handoffs, changed files, test outcomes, security findings, review process arguments/review outcomes, remediations, and completion.

## Completion

Do not claim completion until acceptance criteria and required verification are satisfied. List residual risks.
