# Defect Management Strategy

```mermaid
flowchart TD
    A[Failure observed] --> B[Reproduce]
    B --> C[Collect evidence]
    C --> D[Severity + priority]
    D --> E[Assign and track]
    E --> F[Retest fix]
    F --> G[Regression check]
```

## Quick strategy

- A good defect has steps, data, actual vs expected, logs/screenshots, and impact.
- Severity explains damage; priority explains urgency.
- Retesting is not complete until connected risk is checked.

## Interview line

I write defects so developers can act quickly and release owners can understand the risk.
