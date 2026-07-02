# Regression Selection Flow

```mermaid
flowchart TD
    A[Release change] --> B[Impacted module]
    B --> C[Connected modules]
    C --> D[Critical journeys]
    D --> E[Previous defect areas]
    E --> F[Regression pack]
    F --> G[Automated execution]
    F --> H[Manual targeted checks]
```

## Quick strategy

- Full regression is not always practical.
- I select regression using impact analysis and critical journey coverage.
- Stable repeated flows move into automation.

## Interview line

My regression strategy is impact-based, so the suite stays useful instead of becoming a slow checklist.
