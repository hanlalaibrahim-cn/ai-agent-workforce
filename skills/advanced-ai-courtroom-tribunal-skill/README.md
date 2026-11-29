# Advanced AI Courtroom Tribunal

A reusable skill for rigorous idea and software-project evaluation using adversarial review, global competitive intelligence, independent development-readiness assessments, UFC-style jury voting, and auditable Markdown records.

## What it does

- Simulates a three-tier courtroom review: one judge, prosecution and defense counsel, and seven specialist roles.
- Adds a dedicated **Global Intelligence & Competitive Research Agent (GICRA)** to find existing products, open-source projects, competitors, research, gaps, and differentiation opportunities.
- Uses a separate ten-member development jury.
- Classifies votes as unanimous approval, split approval, hung jury, or majority rejection.
- Produces a reasoned verdict and development gates.
- Keeps a structured Markdown record for every case.

## Installation / use

This is a portable skill package. Copy `SKILL.md` into the skill directory supported by your AI assistant, or provide the file as the skill's instruction document. Exact installation steps depend on the platform.

## Repository layout

```text
advanced-ai-courtroom-tribunal/
├── SKILL.md
├── README.md
├── LICENSE
├── .gitignore
├── agents/
│   ├── GICRA.md
│   ├── TIER_ROLES.md
│   └── JURY.md
├── templates/
│   ├── CASE_REGISTRATION.md
│   ├── GLOBAL_INTELLIGENCE_REPORT.md
│   ├── JURY_REPORT.md
│   ├── FINAL_JUDGMENT.md
│   └── RISK_REGISTER.md
└── examples/
    └── SAMPLE_CASE.md
```

## Important transparency note

Unless the host platform actually runs separate agents, the roles are simulated analytical perspectives coordinated by one assistant. Do not represent simulated roles as independent autonomous agents.

## Publish on GitHub

1. Create a new **public** repository on GitHub, for example `advanced-ai-courtroom-tribunal`.
2. Extract this ZIP.
3. Upload the contents of the extracted folder to the repository root (not the ZIP itself).
4. Commit the files.
5. Add a short repository description and topics such as `ai-agent`, `project-review`, `competitive-intelligence`, `decision-framework`, and `skill`.
6. In the repository, use **Code → Download ZIP** to let visitors download the package.

Suggested repository description:

> A multi-perspective AI tribunal skill for evaluating ideas and software projects through adversarial hearings, global competitive research, independent feasibility voting, and auditable development governance.

## License

MIT. See `LICENSE`.
