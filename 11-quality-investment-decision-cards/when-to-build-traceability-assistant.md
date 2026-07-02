# When to Build a Traceability Assistant

```mermaid
flowchart TD
    A[Requirement changes] --> B[Read story and acceptance criteria]
    B --> C[Map tests to requirement]
    C --> D{Coverage gap found?}
    D -->|Yes| E[Suggest missing scenario]
    D -->|No| F[Mark coverage healthy]
    E --> G[QA reviews before updating ADO]
```

## Strategy

- Use when teams must prove requirement-to-test coverage.
- Best for ADO-heavy projects, regulated releases, or UAT-heavy delivery.
- Assistant suggests mapping; QA approves final traceability.

## Watch-outs

- Traceability should not become fake documentation.
- Map meaningful tests only.
- Do not auto-update test plans without review.

## Interview line

I would build traceability support when the project needs clear coverage evidence across requirements, automation, and release scope.
