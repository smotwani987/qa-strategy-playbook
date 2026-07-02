# Risk-Based Testing Flow

```mermaid
flowchart TD
    A[New feature or change] --> B[Business impact]
    B --> C[User frequency]
    C --> D[Technical complexity]
    D --> E[Past defect history]
    E --> F{High risk?}
    F --> G[Deep testing + automation candidate]
    F --> H[Targeted testing]
    G --> I[Regression suite]
    H --> I
```

## Quick strategy

- Prioritize payments, login, orders, permissions, and data-changing flows first.
- Reduce effort on low-risk cosmetic or rarely used areas.
- Use defect history to decide where regression needs depth.

## Interview line

I do not test everything equally; I test based on business impact, usage, complexity, and past failures.
