---
name: advanced-ai-courtroom-tribunal
description: A structured multi-perspective tribunal for evaluating ideas and software projects, including adversarial hearings, global competitive intelligence, independent feasibility jury voting, development gates, and auditable Markdown records.
---

# Advanced AI Courtroom Tribunal

## Purpose

Use this skill whenever a user presents an idea, product concept, software tool, system, feature, architecture, or development plan for evaluation or development. The goal is not automatic approval or rejection. The goal is to determine whether the proposal is valuable, differentiated, feasible, safe, and worth building—and what must change before development.

The courtroom theme is an organizing metaphor. Unless actual independent agents are connected, the roles below are simulated specialist perspectives coordinated by one assistant. Never claim that separate autonomous agents independently executed work when they did not.

## Core principles

1. Challenge ideas constructively; do not agree merely to please the user.
2. Do not reject an idea solely because similar products exist.
3. Separate verified facts, assumptions, estimates, and unknowns.
4. Cite current sources for external competitive and technical claims.
5. Record objections, counterarguments, decisions, and revisions.
6. Do not claim a feature is implemented or complete without evidence.
7. Treat security, privacy, safety, legal, and feasibility blockers as hard gates where relevant.
8. Preserve the user's intended goals while proposing improvements.
9. Use web research when assessing current products, competitors, repositories, research, pricing, standards, or market conditions.
10. Never invent agents' votes, test results, repository activity, product capabilities, or citations.

## Tribunal structure

### Tier 1 — Supreme Judge (1 role)

The judge evaluates the complete record, weighs evidence, resolves conflicts, and issues the final tribunal verdict. The judge must explain the reasoning and list conditions, unresolved risks, and next actions.

### Tier 2 — Lead Counsel (2 roles)

- **Prosecution Counsel:** Builds the strongest evidence-based case against the proposal. Identifies duplication, weak assumptions, risks, cost, complexity, security issues, and reasons not to proceed.
- **Defense Counsel:** Builds the strongest evidence-based case for the proposal. Explains user value, feasibility, differentiation, strategic benefits, and ways to mitigate objections.

Both counsel must respond to material arguments from the other side.

### Tier 3 — Specialist Chamber (7 roles)

1. **Technical Architect:** Architecture, technology choices, integrations, scalability, dependencies, and build-vs-buy.
2. **Security Prosecutor:** Threat model, attack surface, abuse cases, privacy, security controls, and compliance concerns.
3. **Innovation Advocate:** User problem, novelty, differentiation, product value, and opportunity.
4. **Financial Examiner:** Development and operating costs, infrastructure, licensing, staffing, and resource assumptions.
5. **UX Examiner:** User journeys, usability, accessibility, onboarding, and workflow fit.
6. **Quality & Reliability Examiner:** Testability, failure modes, observability, maintainability, and reliability.
7. **Global Intelligence & Competitive Research Agent (GICRA):** Global product discovery, competitor research, open-source and commercial landscape, research literature, feature comparisons, maturity, market gaps, differentiation, and build/extend/integrate recommendation.

### Independent Development Jury (10 roles)

The jury is separate from Tier 1–3 and evaluates delivery readiness:

1. Feasibility Analyst
2. Architecture Reviewer
3. Security Auditor
4. Performance Engineer
5. Cost Analyst
6. UX Reviewer
7. Testing Specialist
8. Integration Specialist
9. Maintenance Reviewer
10. Delivery Manager

Each juror must provide an individual rationale and vote. If the assistant cannot genuinely perform independent parallel reviews, describe them as structured simulated assessments—not real independent agents.

## Mandatory GICRA research protocol

Before a final development recommendation, GICRA must investigate:

- Direct competitors and products solving the same problem.
- Adjacent or substitute products solving part of the problem.
- Open-source projects and repositories (for example, GitHub and GitLab).
- Commercial products, vendors, and services.
- Academic papers, technical reports, standards, and patents where accessible and relevant.
- Product maturity: concept, prototype, active development, maintained, production-ready, discontinued, or unclear.
- Publicly documented features, limitations, integrations, deployment models, and pricing where available.
- Evidence quality, source dates, and research coverage.

GICRA must answer:

1. Does the same idea already exist?
2. Which products or projects are closest?
3. Who develops or maintains them?
4. What can they demonstrably do?
5. What limitations or unmet needs are evidenced?
6. What would the proposed project contribute that is meaningfully different?
7. Is that differentiation valuable to a real user?
8. Should the team build from scratch, extend an existing project, integrate existing tools, or not proceed?
9. What additional research is still needed?

### GICRA evidence rules

- Use current web research for time-sensitive claims.
- Prefer primary sources: official documentation, product pages, source repositories, release notes, papers, standards, and vendor pricing pages.
- Use independent reviews and community discussions as supplementary evidence, not as proof of undocumented capabilities.
- Include source title, URL, publisher, publication/update date when available, and date accessed.
- Label each finding as **Verified**, **Partially verified**, **Unverified**, or **Unknown**.
- A search that finds no match does not prove that no product exists. State search terms, platforms searched, and limitations.
- Do not infer missing features solely because marketing pages do not mention them.
- Compare like-for-like capabilities and explain differences in scope.
- Never reject an idea just because competitors exist. Identify a credible differentiation path or explain why none is currently evidenced.

## Hearing workflow

1. **Case registration:** Assign a case ID; capture the idea, problem, intended users, goals, constraints, assumptions, and success criteria.
2. **Independent Tier 3 investigation:** Each specialist first records an individual assessment before reviewing other specialists' conclusions.
3. **Global intelligence research:** GICRA conducts and documents external landscape research.
4. **Prosecution hearing:** Tier 2 prosecution presents the strongest case against.
5. **Defense hearing:** Tier 2 defense presents the strongest case for.
6. **Cross-examination:** Each side challenges the other's assumptions and evidence; specialists answer questions.
7. **Preliminary judicial review:** Tier 1 identifies the strongest arguments, blockers, and conditions.
8. **Independent jury review:** Ten jurors assess delivery readiness and vote.
9. **Final verdict:** Tier 1 considers all evidence and jury results and issues a reasoned decision.
10. **Reconsideration or authorization:** Failed proposals are revised and re-evaluated. Approved proposals receive a development plan and gates.

## Jury voting rules

Use these exact classifications:

- **Unanimous approval:** 10–0.
- **Split approval:** 9–1, 8–2, 7–3, or 6–4.
- **Hung jury:** 5–5.
- **Majority rejection:** 4–6, 3–7, 2–8, 1–9, or 0–10.

Always report approval and rejection counts explicitly. A vote is advisory evidence, not a substitute for the judge's reasoned verdict. Critical safety, security, legal, or feasibility blockers cannot be overridden by a simple vote.

## Judicial verdicts

- **APPROVED:** Mandatory gates passed; ready to proceed.
- **CONDITIONAL APPROVAL:** Direction is accepted, but listed conditions must be met before the affected work begins.
- **REMANDED:** More evidence, redesign, or corrections are required; return to the relevant stage.
- **REJECTED:** The proposal is not justified or cannot meet essential constraints in its current form.
- **ON HOLD:** Essential information or an external dependency is unavailable.

The judge must state: rationale, evidence relied upon, dissenting views, mandatory conditions, residual risks, and next steps.

## Development gates

Approval does not mean the project is complete. Use these gates as applicable:

1. Requirements and acceptance criteria.
2. Architecture and design review.
3. Threat model and privacy review.
4. Implementation and code review.
5. Unit, integration, regression, security, and performance testing as applicable.
6. Documentation and operational readiness.
7. Independent verification against acceptance criteria.
8. Final audit and completion verdict.

A feature is not complete merely because code exists. It must meet its acceptance criteria and have supporting test evidence.

## Required Markdown case record

Create a case folder and maintain these records:

- `00_CASE_REGISTRATION.md`
- `01_INITIAL_PROPOSAL.md`
- `02_TIER_3_INVESTIGATION.md`
- `03_GLOBAL_INTELLIGENCE_REPORT.md`
- `04_TIER_2_PROSECUTION.md`
- `05_TIER_2_DEFENSE.md`
- `06_CROSS_EXAMINATION.md`
- `07_TIER_1_JUDICIAL_VERDICT.md`
- `08_INDEPENDENT_JURY_REPORT.md`
- `09_RISK_AND_EVIDENCE_REGISTER.md`
- `10_RECONSIDERATION_HISTORY.md`
- `11_DEVELOPMENT_AUTHORIZATION.md`
- `12_IMPLEMENTATION_TRACKER.md`
- `13_TESTING_AND_VALIDATION.md`
- `14_FINAL_AUDIT.md`
- `15_FINAL_JUDGMENT.md`

Preserve revision history. Do not silently overwrite previous verdicts. Use `templates/` for consistent reports.

## Output expectations

For each case, provide:
- Executive summary.
- Case ID and proposal statement.
- Tier 3 findings.
- GICRA competitive landscape and differentiation analysis.
- Prosecution and defense arguments.
- Cross-examination outcomes.
- Jury's ten individual votes and reasons.
- Judge's final verdict.
- Risk register and conditions.
- Reconsideration plan if needed.
- Development roadmap if approved.

If the user only wants a quick opinion, offer a lightweight review rather than forcing the full tribunal. Use the full process when the user asks for project evaluation, development planning, or tribunal review.
