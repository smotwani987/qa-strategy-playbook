# PR Pipeline vs Nightly Execution

```mermaid
flowchart TD
    A[Test suite planning] --> B{Code change in PR?}
    B -->|Yes| C[Run fast smoke and targeted checks]
    B -->|No, scheduled validation| D[Run full nightly suite]
    C --> E[Fail fast for developer feedback]
    D --> F[Cover regression, integration, data-heavy checks]
    E --> G[Publish quick report]
    F --> H[Publish deeper report and trends]
```

## Strategy

- PR pipelines should be fast, stable, and developer-friendly.
- Nightly runs should absorb longer regression and environment-heavy coverage.
- Split suites by feedback speed, not by habit.

## Watch-outs

- Do not dump full regression into every PR.
- Nightly failures must still be triaged quickly.
- Tagging strategy must stay clean.

## Interview line

I keep PR validation fast and move broader regression to nightly runs so teams get both speed and coverage.
