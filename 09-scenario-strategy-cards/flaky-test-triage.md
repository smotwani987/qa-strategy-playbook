# Flaky Test Triage Strategy

```mermaid
flowchart TD
    A[Test fails randomly] --> B[Check failure pattern]
    B --> C[Timing issue]
    B --> D[Test data issue]
    B --> E[Environment issue]
    B --> F[Real product issue]
    C --> G[Fix wait/state handling]
    D --> H[Fix data isolation]
    E --> I[Stabilize env or mark blocker]
    F --> J[Log defect]
```

## Strategy

- Reproduce and categorize before fixing blindly.
- Look for wait, data, environment, and dependency causes.
- Do not hide flaky tests by increasing timeouts randomly.

## Watch-outs

- Retries can hide real issues.
- Sleeps are usually a symptom, not a solution.
- Parallel data collision is a common root cause.

## Interview line

I treat flaky tests as signals; first classify the cause, then fix the right layer.
