# RAG Strategy for QA Knowledge

```mermaid
flowchart TD
    A[Question or failure] --> B[Search QA knowledge]
    B --> C[Retrieve similar test cases, bugs, logs, fixes]
    C --> D[Give context to LLM]
    D --> E[Generate grounded suggestion]
    E --> F[Show source + confidence]
    F --> G[QA reviews before action]
```

## Strategy

- Use RAG when answers must come from project knowledge.
- Best for failure analysis, past defect lookup, test strategy notes, and reusable fixes.
- Keep output grounded with source links, confidence, and human review.

## Watch-outs

- Bad documents create bad answers.
- Retrieval must be evaluated, not assumed.
- Never let AI silently invent fixes.

## Interview line

I use RAG when the AI needs project memory instead of guessing from general model knowledge.
