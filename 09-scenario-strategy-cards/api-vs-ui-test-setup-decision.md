# API vs UI Test Setup Decision

```mermaid
flowchart TD
    A[Test needs precondition] --> B{Is setup behavior under test?}
    B --> C[Yes]
    C --> D[Use UI setup]
    B --> E[No]
    E --> F[Use API/database-safe setup]
    F --> G[Run UI validation]
```

## Strategy

- Use UI setup only when UI setup itself is the behavior being tested.
- Use API setup for speed, reliability, and clean data control.
- Validate the final user journey through UI where required.

## Watch-outs

- Do not bypass business rules incorrectly.
- Keep setup and cleanup traceable.
- Avoid direct DB changes unless the team approves it.

## Interview line

I use API setup to make UI tests faster, but I still validate the user-facing journey through the UI.
