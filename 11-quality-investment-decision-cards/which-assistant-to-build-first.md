# Which Assistant Should Be Built First?

```mermaid
flowchart TD
    A[Project stage] --> B{Early requirement phase?}
    B -->|Yes| C[Scenario generation assistant]
    B -->|No| D{Automation backlog high?}
    D -->|Yes| E[Test scripting assistant]
    D -->|No| F{Failures repeated?}
    F -->|Yes| G[Failure analysis assistant]
    F -->|No| H{PR defects leaking?}
    H -->|Yes| I[PR quality assistant]
    H -->|No| J[Release risk assistant]
```

## Strategy

- Early project: improve scenario coverage.
- Automation-heavy phase: speed up script creation.
- Mature pipeline: improve failure analysis and release risk signals.

## Watch-outs

- Wrong assistant at wrong stage wastes effort.
- Do not automate weak test strategy.
- Keep each assistant connected to one project metric.

## Interview line

I choose the AI assistant based on the project stage: requirements, automation growth, pipeline maturity, or release risk.
