# When to Use Containerized Test Execution

```mermaid
flowchart TD
    A[Test stability issue] --> B{Need same environment everywhere?}
    B -->|Yes| C[Package framework in container]
    C --> D[Install exact browser and dependencies]
    D --> E[Run in CI and local debug]
    E --> F[Publish reports from consistent runtime]
    B -->|No| G[Native runner may be enough]
```

## Strategy

- Use containers when local vs CI mismatch causes failures.
- Best for predictable browser, Java, Node, and dependency setup.
- Very useful for Playwright, API tests, and repeatable CI jobs.

## Watch-outs

- Keep image lean.
- GUI or network-heavy tests may need extra tuning.
- Do not hide flaky tests behind containerization.

## Interview line

I containerize test execution when I want one consistent runtime across laptops, CI agents, and cloud pipelines.
