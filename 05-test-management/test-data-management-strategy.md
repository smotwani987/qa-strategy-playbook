# Test Data Management Flow

```mermaid
flowchart TD
    A[Test needs data] --> B{Data type}
    B --> C[Static reference data]
    B --> D[Generated test data]
    B --> E[API-created data]
    C --> F[Use carefully]
    D --> G[Unique per test]
    E --> H[Setup and cleanup]
```

## Quick strategy

- Avoid shared mutable data in parallel tests.
- Generate unique test data where possible.
- Use API setup/cleanup for reliable state.

## Interview line

Good test data strategy prevents flaky tests and false failures, especially in parallel execution.
