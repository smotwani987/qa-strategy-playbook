# Strategy Map

```mermaid
flowchart TD
    A[Requirement] --> B[Business risk]
    B --> C[Critical user journeys]
    C --> D[Test design]
    D --> E{Best layer?}
    E --> F[API test]
    E --> G[UI test]
    E --> H[Manual exploratory check]
    F --> I[CI pipeline]
    G --> I
    H --> J[Release notes / risk note]
    I --> K[Reports + artifacts]
    K --> L[Go / No-Go input]
```

## My strategy in 3 lines

- Test the highest business risk first.
- Automate stable, repeatable checks at the lowest useful layer.
- Use reports, traces, screenshots, and logs as release evidence.

## Interview line

I do not start from test cases. I start from risk, then decide the right validation layer and execution strategy.
