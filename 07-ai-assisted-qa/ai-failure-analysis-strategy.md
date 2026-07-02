# AI Failure Analysis Flow

```mermaid
flowchart TD
    A[Failed test] --> B[Parse report]
    B --> C[Classify failure]
    C --> D[Analyze root cause]
    D --> E[Suggest fix]
    E --> F[Generate readable report]
```

## Quick strategy

- Parse machine-readable test reports.
- Classify failures like locator, timeout, assertion, API, or environment.
- Generate readable root-cause summaries.

## Interview line

AI failure analysis helps reduce debugging time by turning raw failures into categorized explanations.
