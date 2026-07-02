# AI Evaluation Strategy

```mermaid
flowchart TD
    A[AI feature added] --> B[Create expected examples]
    B --> C[Run AI output checks]
    C --> D{Useful and grounded?}
    D -->|Yes| E[Keep and monitor]
    D -->|No| F[Improve prompt, retrieval, or rules]
    E --> G[Track accuracy, usefulness, false confidence]
```

## Strategy

- Evaluate AI output like any other product feature.
- Check usefulness, grounding, consistency, and false confidence.
- Keep sample failures to test AI quality after changes.

## Watch-outs

- One good demo is not enough.
- AI accuracy can drift when data changes.
- Human review is still needed for risky actions.

## Interview line

I would not ship AI QA features without evaluation data, sample cases, and a way to measure false confidence.
