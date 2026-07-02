# When to Build a Test Data Assistant

```mermaid
flowchart TD
    A[Test failures or delays] --> B{Is test data the bottleneck?}
    B -->|Yes| C[Test data assistant]
    C --> D[Identify required data pattern]
    D --> E[Create or reserve test data]
    E --> F[Clean up after execution]
    B -->|No| G[Do not add data automation yet]
```

## Strategy

- Use when tests fail because data is missing, reused, expired, or polluted.
- Best for parallel execution, environment validation, and repeatable regression.
- Data should be created through API or controlled setup layer.

## Watch-outs

- Do not expose sensitive data.
- Avoid shared mutable data in parallel tests.
- Cleanup must be part of the design.

## Interview line

I would invest in test data automation when data instability becomes a bigger problem than script creation.
