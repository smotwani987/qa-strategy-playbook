# Selenium Reporting Flow

```mermaid
flowchart TD
    A[Test execution] --> B[Pass/fail status]
    B --> C[Screenshot on failure]
    B --> D[Logs]
    B --> E[Extent/Allure report]
    C --> F[Debug evidence]
    D --> F
    E --> G[Stakeholder view]
```

## Quick strategy

- Reports should help debug, not only decorate results.
- Screenshots and logs should attach automatically on failure.
- Reports should separate environment, suite, and failure details.

## Interview line

My reporting strategy turns Selenium failures into actionable evidence.
