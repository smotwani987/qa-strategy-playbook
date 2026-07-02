# Smoke and Sanity Strategy

```mermaid
flowchart TD
    A[New build] --> B[Smoke tests]
    B --> C{Build usable?}
    C --> D[Continue testing]
    C --> E[Reject build]
    D --> F[Targeted sanity]
    F --> G[Changed area confidence]
```

## Quick strategy

- Smoke tells whether the build is testable.
- Sanity tells whether a specific fix or change is behaving correctly.
- Both should be small, fast, and stable.

## Interview line

Smoke protects the team from wasting time on a broken build; sanity protects the changed area from quick regression risk.
