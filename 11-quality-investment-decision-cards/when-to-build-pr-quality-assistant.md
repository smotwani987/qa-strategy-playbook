# When to Build a PR Quality Assistant

```mermaid
flowchart TD
    A[Pull request opened] --> B[Read changed files]
    B --> C{Does change affect tests, locators, API, config?}
    C -->|Yes| D[Suggest impacted test suite]
    D --> E[Check missing tests or risky changes]
    E --> F[Comment as recommendation]
    C -->|No| G[No QA action needed]
```

## Strategy

- Use when defects leak from code changes or PR review is rushed.
- Best for impacted-test suggestion, missing test hints, config risk, and locator changes.
- Keep it advisory unless team trusts the signal.

## Watch-outs

- Avoid noisy PR comments.
- Do not block PRs without strong confidence.
- Track whether suggestions were useful.

## Interview line

I would build a PR quality assistant when the team needs faster impact analysis before code reaches the pipeline.
