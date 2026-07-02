# Selenium Strategy

```mermaid
flowchart TD
    A[Selenium framework] --> B[ThreadLocal driver]
    A --> C[POM]
    A --> D[Explicit waits]
    A --> E[Grid/cloud execution]
    A --> F[Extent/Allure reports]
    B --> G[Parallel safety]
    C --> H[Readable maintenance]
    D --> I[Stability]
    E --> J[Scalability]
    F --> K[Evidence]
```

## My Selenium approach

- Use `ThreadLocal<WebDriver>` for parallel execution safety.
- Use explicit waits and stable locator strategy instead of sleeps.
- Use POM and reports so failures are easier to maintain and explain.

## Interview line

My Selenium strategy is stability-first: thread-safe drivers, explicit waits, clean POM layers, and reporting that helps debug failures quickly.
