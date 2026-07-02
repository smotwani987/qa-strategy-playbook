# Playwright POM and Component Flow

```mermaid
flowchart TD
    A[UI screen] --> B[Page object]
    B --> C[Reusable component]
    C --> D[Test calls business action]
    D --> E[Assertion in spec]
```

## Quick strategy

- Page objects expose business actions, not raw Selenium-style steps.
- Repeated widgets become components.
- Specs should read like user journeys.

## Interview line

I use POM to make tests readable and maintainable, not just to hide locators.
