# CI/CD Quality Gates

```mermaid
flowchart LR
    A[Code commit] --> B[Build]
    B --> C[Smoke tests]
    C --> D{Smoke pass?}
    D --> E[Run regression/API tests]
    D --> F[Block pipeline]
    E --> G[Publish reports/artifacts]
    G --> H[Release confidence]
```

## My CI/CD approach

- Keep smoke tests fast and reliable.
- Run heavier regression based on branch, release, or schedule.
- Always publish reports, screenshots, traces, and logs for failed runs.

## Interview line

I use CI/CD gates to stop bad builds early and give the team evidence instead of just pass/fail status.
