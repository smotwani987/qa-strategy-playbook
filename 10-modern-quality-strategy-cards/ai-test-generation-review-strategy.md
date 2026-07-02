# AI Test Generation Review Strategy

```mermaid
flowchart TD
    A[Requirement or user story] --> B[AI drafts scenarios]
    B --> C[QA reviews risk + coverage]
    C --> D[Convert stable cases to automation]
    D --> E[Run in pipeline]
    E --> F[Track defects and gaps]
```

## Strategy

- Use AI to draft test ideas faster.
- QA owns final coverage, edge cases, and business risk.
- Only stable and valuable cases become automation.

## Watch-outs

- Do not blindly automate AI-generated cases.
- Keep test data and assertions realistic.
- Remove duplicate or low-value scenarios.

## Interview line

I use AI as a test design assistant, but QA judgment decides what is valid, risky, and worth automating.
