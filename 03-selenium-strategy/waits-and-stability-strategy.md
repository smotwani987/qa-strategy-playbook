# Selenium Waits and Stability Flow

```mermaid
flowchart TD
    A[Element interaction] --> B[Explicit wait]
    B --> C[Expected condition]
    C --> D[Action]
    D --> E[Assertion]
    E --> F{Failure?}
    F --> G[Capture screenshot/log]
    F --> H[Continue]
```

## Quick strategy

- Prefer explicit waits over `Thread.sleep`.
- Wait for the condition that matters: visible, clickable, present, or URL/state change.
- Treat flaky waits as framework design problems.

## Interview line

I stabilize Selenium tests by waiting for application conditions, not by adding random sleeps.
