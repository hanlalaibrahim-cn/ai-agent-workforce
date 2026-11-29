# Architecture overview

The collection has three distinct operating packages, with a natural progression from evaluation to execution.

```mermaid
flowchart TD
    A[Idea or project proposal] --> B[Advanced AI Courtroom Tribunal]
    B --> C{Proceed, revise, or stop?}
    C -->|Proceed / revise| D[Choose execution model]
    C -->|Stop| E[Record decision and rationale]
    D --> F[MACA + OVERSEER 1.0]
    D --> G[MACA + MCF + OVERSEER 1.1]
    F --> H[Engineering work and event records]
    G --> I[Engineering work]
    I --> J[Independent MCF review and adjudication]
    J --> K[OVERSEER operational records]
```

## Responsibility boundaries

- **Courtroom Tribunal:** evaluates a proposal through adversarial and specialist perspectives, competitive intelligence, jury readiness assessment, and a reasoned judgment.
- **MACA:** organizes execution through a hierarchy of mission leadership, resource allocation, department leaders, and specialist workers.
- **MCF:** challenges and adjudicates important work independently of the development execution teams, as specified in the integrated package.
- **OVERSEER:** records observable operational events; it is not the execution manager or adjudicator.

## Runtime boundary

The architecture is an operating specification. The host platform determines whether roles can run independently, whether parallelism is available, what tools can be used, and whether records persist. Each mission should begin by checking those capabilities.
