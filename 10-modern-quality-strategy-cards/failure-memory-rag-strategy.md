# Failure Memory + RAG Strategy

```mermaid
flowchart TD
    A[New test failure] --> B[Extract error, test name, stack, trace]
    B --> C[Search failure memory]
    C --> D{Similar failure found?}
    D -->|Yes| E[Reuse known root cause + fix pattern]
    D -->|No| F[Create new memory after QA review]
    E --> G[Generate report with history]
    F --> G
```

## Strategy

- Store repeated failures as searchable memory.
- Use similarity to connect new failures with old fixes.
- Improve reports with history: first seen, last seen, known fix.

## Watch-outs

- Memory must be cleaned when fixes become outdated.
- Do not store sensitive data.
- Similar does not always mean same root cause.

## Interview line

I use failure memory so the framework learns from repeated failures instead of analyzing the same issue from zero every time.
