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


## AI extension

```mermaid
flowchart LR
    A[Automation evidence] --> B[RAG memory]
    B --> C[LangGraph workflow]
    C --> D[AI HTML report]
    D --> E[Human release decision]
```

Open `10-modern-quality-strategy-cards/README.md` for the AI strategy cards.
