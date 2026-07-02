# Requirement Traceability Flow

```mermaid
flowchart LR
    A[Requirement] --> B[Test scenario]
    B --> C[Test case]
    C --> D[Automation script]
    D --> E[Execution result]
    E --> F[Defect / evidence]
```

## Quick strategy

- Traceability proves what was tested.
- It exposes missing coverage before release.
- It helps explain risk to stakeholders.

## Interview line

Traceability connects business requirements to test evidence and release confidence.
