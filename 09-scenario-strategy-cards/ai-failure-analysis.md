# AI Failure Analysis Strategy

```mermaid
flowchart TD
    A[Playwright/Selenium report] --> B[Parse failed tests]
    B --> C[Classify failure type]
    C --> D[Check memory for similar failures]
    D --> E[Suggest root cause]
    E --> F[Generate HTML report]
    F --> G[QA/developer action]
```

## Strategy

- AI reads test output, not guesses from thin air.
- Classify before suggesting a fix.
- Use memory for repeated failure patterns.

## Watch-outs

- AI suggestions need QA review.
- Avoid hiding original logs and artifacts.
- Confidence should be visible where possible.

## Interview line

I use AI as a failure analysis assistant that summarizes evidence, classifies failures, and speeds up debugging.
