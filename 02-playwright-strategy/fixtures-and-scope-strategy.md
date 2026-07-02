# Playwright Fixtures and Scope Flow

```mermaid
flowchart TD
    A[Need reusable setup] --> B{Shared across tests?}
    B --> C[Test-scoped fixture]
    B --> D[Worker-scoped fixture]
    C --> E[Maximum isolation]
    D --> F[Better performance]
    E --> G[Use for page/context/test data]
    F --> H[Use for expensive setup only]
```

## Quick strategy

- Prefer test scope when isolation matters.
- Use worker scope only for expensive setup that is safe to share.
- Never share mutable state blindly in parallel execution.

## Interview line

I choose fixture scope based on isolation risk and setup cost.
