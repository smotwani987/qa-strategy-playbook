# AI Investment Decision Map

```mermaid
flowchart TD
    A[Should we add AI to QA?] --> B{Is there repeated manual thinking?}
    B -->|No| C[Do not add AI]
    B -->|Yes| D{Is input data available?}
    D -->|No| E[Fix process and data first]
    D -->|Yes| F{Can output be reviewed?}
    F -->|No| G[Keep it as recommendation only]
    F -->|Yes| H[Build small assistant]
    H --> I[Measure time saved + quality improved]
```

## Strategy

- AI is useful when work is repetitive, evidence-based, and reviewable.
- Start small: one assistant, one pain point, one measurable outcome.
- Scale only after accuracy and usefulness are proven.

## Watch-outs

- Do not build AI where normal automation is enough.
- Do not skip data quality.
- Do not let AI perform risky actions without review.

## Interview line

I decide AI investment by checking repetition, data availability, reviewability, and measurable quality value.
