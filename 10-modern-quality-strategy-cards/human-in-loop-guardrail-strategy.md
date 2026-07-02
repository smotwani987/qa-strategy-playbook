# Human-in-the-Loop Guardrail Strategy

```mermaid
flowchart TD
    A[AI recommendation] --> B{Low-risk or high-risk?}
    B -->|Low-risk| C[Show suggestion in report]
    B -->|High-risk| D[Require QA approval]
    D --> E[Create Jira/comment only after review]
    C --> F[Keep audit log]
    E --> F
```

## Strategy

- Low-risk AI output can appear in reports.
- High-risk actions need human approval.
- Every AI decision should leave evidence.

## Watch-outs

- Do not auto-close defects.
- Do not auto-change tests without review.
- Do not hide uncertainty.

## Interview line

My AI strategy keeps humans in control while still reducing analysis and reporting effort.
