# AI HTML Reporting Flow

```mermaid
flowchart TD
    A[Failure analysis result] --> B[Summary]
    B --> C[Category]
    C --> D[Root cause]
    D --> E[Suggested fix]
    E --> F[HTML report]
    F --> G[Team review]
```

## Quick strategy

- Keep reports readable for QA, developers, and leads.
- Highlight category, root cause, confidence, and fix suggestion.
- Make patterns visible across failures.

## Interview line

A good AI report should help the team act faster, not just produce more text.
