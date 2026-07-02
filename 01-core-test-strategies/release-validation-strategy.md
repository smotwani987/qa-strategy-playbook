# Release Validation Strategy

```mermaid
flowchart TD
    A[Release candidate] --> B[Smoke pass]
    B --> C[Critical regression]
    C --> D[Open defects review]
    D --> E[Environment and data check]
    E --> F[Known risks]
    F --> G[Go / No-Go input]
```

## Quick strategy

- Validate the build, critical flows, defects, environment, and known risk.
- Do not call a release safe only because automation passed.
- Share remaining risk clearly.

## Interview line

Release validation is a risk decision supported by evidence, not just a test execution activity.
