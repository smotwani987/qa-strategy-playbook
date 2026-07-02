# Playwright Trace and Reporting Flow

```mermaid
flowchart TD
    A[Test failure] --> B[Trace]
    A --> C[Screenshot]
    A --> D[Video]
    A --> E[HTML report]
    B --> F[Debug root cause]
    C --> F
    D --> F
    E --> G[Share evidence]
```

## Quick strategy

- Trace is my first debugging artifact in Playwright.
- Screenshots/videos help explain failure visually.
- HTML reports make results easier for non-technical stakeholders.

## Interview line

I treat Playwright reports and traces as debugging evidence, not just execution output.
