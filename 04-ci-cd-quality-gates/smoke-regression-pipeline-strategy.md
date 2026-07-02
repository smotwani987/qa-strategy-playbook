# Smoke and Regression Pipeline Flow

```mermaid
flowchart TD
    A[Pipeline trigger] --> B{Trigger type}
    B --> C[Pull request]
    C --> D[Smoke only]
    B --> E[Nightly]
    E --> F[Full regression]
    B --> G[Release branch]
    G --> H[Smoke + critical regression]
```

## Quick strategy

- Pull requests need fast feedback.
- Nightly runs can afford deeper regression.
- Release branches need critical path confidence.

## Interview line

I choose pipeline scope based on trigger type, speed requirement, and release risk.
