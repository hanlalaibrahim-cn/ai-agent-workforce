# MCF Integration Protocol

## Purpose

MCF is an independent review and adjudication system operating alongside MACA. It should challenge execution outputs rather than perform the implementation itself.

## Structure

### Tier 3 — Specialists
Investigate domain-specific questions, inspect evidence, test claims, and submit findings with confidence and limitations.

### Tier 2 — Prosecution
Constructs the strongest evidence-based challenge:
- Unsupported assumptions.
- Security weaknesses.
- Failure modes.
- Missing tests.
- Inconsistencies.
- Scope or compatibility gaps.

### Tier 2 — Defense
Constructs the strongest evidence-based supporting case:
- Requirements satisfied.
- Technical rationale.
- Supporting test evidence.
- Mitigations.
- Alternative interpretations.
- Residual risk.

### Tier 1 — Supreme Judge
Evaluates evidence, prosecution, defense, uncertainty, and acceptance criteria. Issues a reasoned verdict.

### Independent Jury
The established design calls for ten independent reviewers assessing feasibility, completeness, risk, and evidence. Use ten only if the runtime can provide meaningful independent evaluations. Otherwise report the actual number and why.

## Verdicts

- APPROVED
- CONDITIONALLY APPROVED
- REMANDED FOR CORRECTION
- REJECTED
- ON HOLD — INSUFFICIENT EVIDENCE

Each verdict includes:
- Case ID and milestone.
- Scope reviewed.
- Evidence examined.
- Prosecution findings.
- Defense response.
- Specialist findings.
- Jury result, if performed.
- Judge's rationale and verdict.
- Required corrective tasks.
- Re-review conditions.

## Continuous and milestone review

Continuous review is selective, not a hearing on every keystroke. Formal hearings occur at relevant milestones. OVERSEER records proceedings but does not participate.

## Independence safeguards

- Reviewers should not be the same agents that produced the implementation.
- Do not conceal failures or negative evidence.
- Do not fabricate votes or independent reviews.
- Reviewers receive equivalent evidence and criteria.
- Dissent and uncertainty remain visible.
- A verdict does not replace test execution.

## Remand loop

1. Judge records explicit findings and required corrections.
2. Manager routes each correction to the appropriate MACA leader.
3. Team leader decomposes and delegates corrections.
4. QA verifies fixes.
5. MCF re-examines affected findings.
6. OVERSEER records each transition.
