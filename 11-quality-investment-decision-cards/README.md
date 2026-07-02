# Quality Investment Decision Cards

This section answers one practical question:

```mermaid
flowchart TD
    A[Project pain point] --> B{What is slowing quality?}
    B --> C[Test design gaps]
    B --> D[Script creation effort]
    B --> E[PR risk]
    B --> F[Repeated failures]
    B --> G[Release uncertainty]
    C --> H[Scenario generation assistant]
    D --> I[Test scripting assistant]
    E --> J[PR quality assistant]
    F --> K[Failure analysis assistant]
    G --> L[Release risk assistant]
```

## How I decide

- First identify the project pain.
- Then choose the smallest useful AI integration.
- Add human review before any risky action.

## Best cards to open

- `ai-investment-decision-map.md`
- `when-to-build-scenario-generation-assistant.md`
- `when-to-build-test-scripting-assistant.md`
- `when-to-build-pr-quality-assistant.md`
- `when-to-build-failure-analysis-assistant.md`
- `which-assistant-to-build-first.md`
- `scale-tested-quality-patterns.md`

## Interview line

I do not start with AI tools. I start with the quality bottleneck and then choose the smallest assistant that improves speed, risk visibility, or release confidence.
