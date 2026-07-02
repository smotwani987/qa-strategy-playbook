# When to Build a Release Risk Assistant

```mermaid
flowchart TD
    A[Release candidate] --> B[Collect automation results]
    B --> C[Collect open defects and flaky trends]
    C --> D[Map failures to risk areas]
    D --> E{Any blocker risk?}
    E -->|Yes| F[Recommend no-go or conditional go]
    E -->|No| G[Recommend go with evidence]
```

## Strategy

- Use when leadership needs release confidence, not just pass/fail count.
- Best for combining automation, defects, flaky trend, and business risk.
- Output should support Go/No-Go discussion.

## Watch-outs

- Do not convert quality into only a percentage.
- Critical area failure matters more than total pass rate.
- Keep recommendation explainable.

## Interview line

I would build this when the team needs a clear quality signal for release decisions.
