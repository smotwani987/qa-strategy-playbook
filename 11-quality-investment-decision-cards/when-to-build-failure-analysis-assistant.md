# When to Build a Failure Analysis Assistant

```mermaid
flowchart TD
    A[Test failed] --> B[Collect error, screenshot, trace, logs]
    B --> C[Classify failure]
    C --> D{Known pattern?}
    D -->|Yes| E[Use memory/RAG fix suggestion]
    D -->|No| F[Generate likely root cause]
    E --> G[HTML report for QA review]
    F --> G
```

## Strategy

- Use when teams spend time reading repeated failures.
- Best for flaky tests, locator issues, API failures, timeout patterns, and release reports.
- Works well after automation already exists.

## Watch-outs

- Do not hide raw evidence.
- Root cause must show confidence.
- Final defect decision stays with QA/dev team.

## Interview line

I would build failure analysis after automation is running regularly, because that is when failure noise becomes expensive.
