# When to Build a Scenario Generation Assistant

```mermaid
flowchart TD
    A[New feature or user story] --> B{Are scenarios missed often?}
    B -->|Yes| C[Use scenario generation assistant]
    C --> D[Read requirement + acceptance criteria]
    D --> E[Suggest positive, negative, edge, API, UI cases]
    E --> F[QA reviews and selects]
    B -->|No| G[Manual scenario design is enough]
```

## Strategy

- Use when requirements are frequent and coverage gaps happen.
- Best for early test design, edge cases, and interview-ready coverage thinking.
- QA still owns final scenario selection.

## Watch-outs

- AI may create duplicate or shallow cases.
- Business rules must be reviewed by QA.
- Generated scenarios are not automatically valid.

## Interview line

I would build this when the team needs faster requirement-to-scenario coverage, but I would keep QA review mandatory.
