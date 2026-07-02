# Pipeline Reporting and Artifacts Flow

```mermaid
flowchart TD
    A[Test run] --> B[HTML report]
    A --> C[Screenshots]
    A --> D[Trace/video/logs]
    B --> E[Publish artifact]
    C --> E
    D --> E
    E --> F[Debug and release evidence]
```

## Quick strategy

- Store reports even when pipeline fails.
- Attach visual artifacts for UI failures.
- Keep enough history to compare repeated failures.

## Interview line

Pipeline artifacts make automation results useful for debugging, not just pass/fail monitoring.
