# CI/CD Test Execution Flow

```mermaid
flowchart LR
    A[Commit] --> B[Install/build]
    B --> C[Lint/unit checks]
    C --> D[Smoke tests]
    D --> E[Regression/API tests]
    E --> F[Publish artifacts]
    F --> G[Decision]
```

## Quick strategy

- Run fastest checks first.
- Fail early for broken builds.
- Publish artifacts so failures are easy to analyze.

## Interview line

My CI/CD strategy gives quick feedback first and deeper confidence before release.
