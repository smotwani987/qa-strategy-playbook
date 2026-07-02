# When to Build a Flaky Test Assistant

```mermaid
flowchart TD
    A[Test fails randomly] --> B[Compare pass/fail history]
    B --> C[Check timing, locator, data, environment]
    C --> D[Classify flaky pattern]
    D --> E[Recommend quarantine or fix path]
    E --> F[Track trend until stable]
```

## Strategy

- Use when pipeline trust is damaged by unstable tests.
- Best for repeated random failures, timing issues, data collisions, and environment instability.
- It should recommend action, not silently retry everything.

## Watch-outs

- Retries hide problems if overused.
- Quarantine needs owner and expiry.
- A flaky dashboard is only useful if acted on.

## Interview line

I would invest in flaky-test intelligence when failures are reducing trust in automation results.
